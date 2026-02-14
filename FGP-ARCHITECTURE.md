# FGP Architecture

How the Fast Gateway Protocol works under the hood.

---

## Part 1: The Engine

### The Problem

MCP (Model Context Protocol) stdio servers spawn a new process for every tool call. Each spawn carries ~2.3 seconds of cold-start overhead: process creation, runtime initialization, dependency loading, authentication. For a workflow with 20 sequential tool calls, that's 46 seconds of pure overhead before any real work happens.

FGP replaces this with **persistent daemons** that stay warm between requests. A UNIX socket connection to a running daemon takes single-digit milliseconds. The daemon has already initialized, authenticated, and is ready to execute immediately.

### Protocol: NDJSON over UNIX Sockets

FGP communicates via **newline-delimited JSON** (NDJSON) over **UNIX domain sockets**. Each message is a single JSON line terminated by `\n`.

**Request:**
```json
{"id":"a1b2c3","v":1,"method":"browser.open","params":{"url":"https://example.com"}}
```

| Field    | Type   | Description                                   |
|----------|--------|-----------------------------------------------|
| `id`     | string | Unique request ID (UUID), echoed in response  |
| `v`      | u8     | Protocol version (currently `1`)              |
| `method` | string | Method name, e.g. `browser.open`, `health`    |
| `params` | object | Key-value parameters (can be `{}`)            |

**Response:**
```json
{"id":"a1b2c3","ok":true,"result":{"url":"https://example.com","title":"Example"},"meta":{"server_ms":8.2,"protocol_v":1}}
```

| Field   | Type   | Description                                |
|---------|--------|--------------------------------------------|
| `id`    | string | Echoed request ID                          |
| `ok`    | bool   | Success flag                               |
| `result`| object | Data returned (present when `ok: true`)    |
| `error` | object | Error info (present when `ok: false`)      |
| `meta`  | object | `server_ms` execution time + `protocol_v`  |

Error objects carry a `code` (e.g. `INVALID_REQUEST`, `NOT_FOUND`, `TIMEOUT`, `INTERNAL_ERROR`), a `message`, and optional `details`.

**Why UNIX sockets?** Zero network overhead, file-based permissions (0600 owner-only), automatic OS cleanup, and microsecond-latency IPC. No authentication layer needed because file permissions handle access control.

**Why NDJSON?** Human-readable for debugging (`echo '...' | nc -U socket`), trivial to implement in any language, streaming-friendly, and easy to pipe through CLI tools.

### The Daemon SDK (`fgp-daemon` crate)

Every FGP daemon is built on the same Rust SDK. The SDK provides the server, protocol types, and lifecycle management. You implement the `FgpService` trait:

```rust
pub trait FgpService: Send + Sync {
    fn name(&self) -> &str;        // e.g. "browser"
    fn version(&self) -> &str;     // e.g. "1.0.0"

    // Core: receives method name + params, returns JSON result
    fn dispatch(&self, method: &str, params: HashMap<String, Value>) -> Result<Value>;

    // Optional hooks
    fn method_list(&self) -> Vec<MethodInfo> { vec![] }
    fn on_start(&self) -> Result<()> { Ok(()) }
    fn on_stop(&self) -> Result<()> { Ok(()) }
    fn health_check(&self) -> HashMap<String, HealthStatus> { HashMap::new() }
}
```

The `FgpServer` wraps your service and handles everything else:

```rust
let server = FgpServer::new(MyService, "~/.fgp/services/myservice/daemon.sock")?;
server.serve()?; // Blocks, handling requests
```

When `serve()` is called, the server:
1. Calls `service.on_start()` for initialization
2. Removes any stale socket file, binds a new `UnixListener`
3. Sets socket permissions to `0600`
4. For each incoming connection, spawns a **dedicated thread**
5. Each thread reads NDJSON lines in a loop, dispatches to the service, and writes responses back
6. On shutdown: calls `service.on_stop()`, removes the socket file

### Built-in Methods

The server automatically handles three methods before they reach your `dispatch()`:

- **`health`** - Returns `status` (healthy/degraded/unhealthy), PID, uptime, version, and per-dependency health from `health_check()`
- **`methods`** - Returns the list from `method_list()` plus the three built-ins, with JSON Schema parameter descriptions
- **`stop`** - Sets the running flag to `false`, server completes in-flight requests, then exits
- **`schema`** - Returns JSON Schema for methods, with format conversion support (`openai`, `anthropic`, `mcp`)

### Method Namespacing

Methods can be called with or without a service prefix. For a service named `"browser"`:
- `browser.open` and `open` both route to dispatch with method `"browser.open"`
- A namespaced method for a *different* service (e.g. `gmail.list` sent to the browser daemon) is rejected

### Request Flow

```
CLI / Agent
    |
    v
FgpClient connects to ~/.fgp/services/{name}/daemon.sock
    |
    v
NDJSON request line written to socket
    |
    v
FgpServer (thread-per-connection)
    |-- Parses JSON, validates protocol version
    |-- Checks built-in methods (health, methods, stop, schema)
    |-- Falls through to service.dispatch(method, params)
    |
    v
Service implementation does the actual work
    |
    v
NDJSON response line written back (with server_ms timing)
    |
    v
Client reads response, connection stays open for more requests
```

A single connection can send multiple requests sequentially (the thread reads in a loop until the client disconnects). This avoids reconnection overhead for multi-step workflows.

### Directory Structure

```
~/.fgp/
  services/
    browser/
      daemon.sock       # UNIX socket (mode 0600)
      user-data/        # Chrome profile data
      auth/             # Saved auth states
    gmail/
      daemon.sock
    github/
      daemon.sock
    ...
  auth/                 # Shared auth store
    google/
    github/
```

Each daemon gets its own subdirectory. Socket, data, and auth files are co-located per service.

---

## Part 2: The Browser Package

The browser daemon (`browser-gateway`) provides headless Chrome automation over the FGP protocol. It uses Chrome DevTools Protocol (CDP) directly through the `chromiumoxide` Rust crate -- no Playwright, no Puppeteer, no abstraction layers in between.

### Architecture

```
FgpServer (thread-per-connection, UNIX socket)
    |
    v
BrowserService (FgpService impl, method dispatch)
    |
    |-- CDP methods ----> BrowserClient ----> chromiumoxide ----> Chrome (CDP)
    |
    |-- Extension methods --> ExtensionBridge --> WebSocket --> Chrome Extension
```

**`BrowserService`** owns a Tokio runtime and an `Arc<RwLock<Option<Arc<BrowserClient>>>>`. Since `FgpService::dispatch()` is synchronous (called from a thread), each handler uses `runtime.block_on()` to bridge into async code.

**`BrowserClient`** wraps `chromiumoxide::Browser` and manages a `HashMap<String, BrowserSession>` of active sessions. Each session is an isolated browser context with its own page.

### Connection Modes

**Launch mode** (`BrowserService::new()`):
Spawns a fresh Chrome process with an isolated user-data directory at `~/.fgp/services/browser/user-data/`. Applies ~20 performance flags (`--headless=old`, `--disable-gpu`, `--disable-dev-shm-usage`, etc.). Chrome is launched during `on_start()` and stays running for the lifetime of the daemon.

Chrome executable search order:
1. Playwright cache (`~/Library/Caches/ms-playwright/chromium_headless_shell-*/`)
2. System Chrome (`/Applications/Google Chrome.app`, `/usr/bin/google-chrome`, etc.)

**Connect mode** (`BrowserService::new_connect(url)`):
Attaches to an already-running Chrome instance via its debugging port (e.g. `http://localhost:9222`). The user's existing sessions, cookies, and localStorage are all preserved. Useful for automating against logged-in accounts.

### Pre-Warming

On startup, the daemon immediately launches Chrome and creates a default page on `about:blank`. This means the first request pays zero browser startup cost. The sequence:

1. `BrowserService::new()` creates a Tokio runtime
2. `runtime.block_on(BrowserClient::new(...))` launches Chrome via CDP
3. `browser.new_page("about:blank")` creates the default page
4. The daemon is now ready: first `browser.open` call just navigates an already-warm page

This is the primary reason for the performance difference: MCP browser tools launch Chrome per invocation (~2.3s), while FGP keeps it warm (~8ms for navigation).

### Sessions

Each session is a `BrowserSession`:

```rust
pub struct BrowserSession {
    pub id: String,
    pub context_id: Option<BrowserContextId>,  // None = default context
    pub page: Page,
}
```

- **Default session**: Created at startup, uses the browser's default context
- **Named sessions**: Created via `browser.session.new`. Each gets an isolated `BrowserContext` (separate cookies, localStorage, cache) and its own page. Ideal for parallel workflows that shouldn't interfere with each other.
- **All methods accept an optional `session_id` parameter** -- if omitted, the default session is used

Session lifecycle:
- `create_session(id)` -> `CreateBrowserContextParams` -> new page in that context
- `close_session(id)` -> `dispose_browser_context` -> removes from sessions map
- The default session cannot be closed

### ARIA Snapshot Extraction

The snapshot system produces an accessibility tree optimized for LLM consumption. Each interactive element gets a stable reference ID (`@e1`, `@e2`, ...) that can be passed back to `browser.click`, `browser.fill`, etc.

**Dual extraction strategy** (`aria.rs`):

1. **Primary: CDP Accessibility Tree**
   - Calls `GetFullAxTreeParams` to get Chrome's accessibility tree
   - Single-pass filter: keeps nodes with interactive roles (button, link, textbox, checkbox, radio, combobox, tab, heading, img, etc.) or focusable elements
   - Pre-allocates output at 1/4 the input size (most nodes are filtered out)
   - Extracts role, name, value, focusable/focused state per node
   - Flattens the tree (no nested children) for easier LLM parsing

2. **Fallback: DOM Traversal** (used when CDP tree is empty, e.g. on macOS)
   - Injects JavaScript that queries interactive elements (`a`, `button`, `input`, `select`, `textarea`, `[role]`, `img`, `h1-h6`, `[contenteditable]`)
   - Maps HTML elements to ARIA roles (e.g. `<a>` -> `link`, `<input type="checkbox">` -> `checkbox`)
   - Derives accessible names from `aria-label`, `alt`, `title`, or `textContent`

**Output format:**
```json
{
  "url": "https://example.com",
  "title": "Example",
  "nodes": [
    {"ref_id": "@e1", "role": "link", "name": "Home", "focusable": true},
    {"ref_id": "@e2", "role": "textbox", "name": "Search", "value": "", "focusable": true},
    {"ref_id": "@e3", "role": "button", "name": "Submit", "focusable": true}
  ],
  "element_count": 3
}
```

### Element Targeting

All interaction methods accept either a CSS selector or an `@eN` reference from the snapshot. During snapshot extraction, the ARIA module injects `data-fgp-ref` attributes onto the corresponding DOM elements. Then `resolve_selector` converts refs to CSS attribute selectors:

```rust
fn resolve_selector(selector: &str) -> String {
    if selector.starts_with("@e") {
        format!("[data-fgp-ref='{}']", &selector[1..])  // @e5 -> [data-fgp-ref='e5']
    } else {
        selector.to_string()  // Pass CSS selectors through
    }
}
```

The attribute injection happens differently per extraction path:
- **CDP path:** After extraction, each node's `backend_dom_node_id` is resolved to a DOM `NodeId` via `DOM.describeNode`, then `DOM.setAttributeValue` sets the `data-fgp-ref` attribute.
- **DOM fallback path:** The JavaScript sets `el.setAttribute('data-fgp-ref', 'eN')` in the same loop that discovers elements, guaranteeing the refs match.

Old `data-fgp-ref` attributes are cleared at the start of each snapshot to prevent stale refs.

### Core Actions

Each action is a method on `BrowserClient` that gets a page for the target session and executes via CDP:

| Method | Implementation |
|--------|---------------|
| **`browser.open`** | `page.goto(url)` + `wait_for_navigation()`. Returns final URL and title. |
| **`browser.snapshot`** | `extract_aria_tree(page)` as described above. |
| **`browser.screenshot`** | `page.screenshot(full_page: true)`. Returns base64 or saves to file path. |
| **`browser.click`** | `page.find_element(selector)` then `element.click()`. |
| **`browser.fill`** | `element.click()` then `element.type_str(value)`. Clicks first to focus. |
| **`browser.press`** | `DispatchKeyEventParams` with KeyDown + KeyUp. Supports Enter, Tab, Escape, arrows, etc. |
| **`browser.press_combo`** | Same as press but with modifier flags: Ctrl=1, Shift=2, Alt=4, Meta=8. |
| **`browser.select`** | JavaScript: sets `el.value` and dispatches a `change` event. |
| **`browser.check`** | JavaScript: compares `el.checked` to desired state, clicks if different. |
| **`browser.hover`** | `element.hover()` via CDP. |
| **`browser.scroll`** | With selector: `scrollIntoView({block: 'center'})`. Without: `window.scrollBy(x, y)`. |
| **`browser.upload`** | Validates file input element, then uses CDP `DOM.setFileInputFiles`. |

### Auth State Persistence

The daemon can save and restore browser authentication state (cookies + localStorage) to disk:

- **`browser.state.save`** - Exports all cookies via CDP `getCookies` and localStorage via JavaScript `Object.entries(localStorage)`. Writes to `~/.fgp/services/browser/auth/{name}.json`.
- **`browser.state.load`** - Reads the JSON file, restores cookies via CDP `SetCookiesParams`, and restores localStorage via JavaScript.
- **`browser.state.list`** - Lists saved states with their domains and timestamps.

This enables workflows like: log in once, save the state, then reload it in future sessions without re-authenticating.

### Extension Bridge

Some Chrome features are only accessible through the Chrome Extension API, not CDP. The extension bridge provides access to these via an optional WebSocket server:

```
Chrome Extension <-- WebSocket (ws://127.0.0.1:9223) --> ExtensionBridge --> BrowserService
```

**Extension-only methods** (routed via WebSocket, not CDP):
- `browser.tabs.group` / `browser.tabs.ungroup` -- tab grouping (CDP can't do this)
- `browser.tabGroups.update` / `browser.tabGroups.query` -- group properties (title, color, collapsed)
- `browser.cookies.getAll` / `browser.cookies.set` -- cleaner cookie API than CDP
- `browser.notifications.create` -- desktop notifications
- `browser.storage.get` / `browser.storage.set` -- extension storage

The bridge is opt-in: start the daemon with `--extension-bridge` to enable it. When a method like `browser.tabs.group` arrives, `is_extension_method()` checks a static list and routes it to `dispatch_to_extension()` instead of the normal CDP path. The bridge sends a JSON request over WebSocket, the Chrome extension executes the API call, and the response flows back.

The `call_blocking()` method bridges between the synchronous `FgpService::dispatch()` and the async WebSocket communication using `tokio::task::block_in_place()`.

### Key Source Files

| File | Purpose |
|------|---------|
| `daemon/src/server.rs` | `FgpServer` -- UNIX socket listener, thread-per-connection, built-in methods |
| `daemon/src/service.rs` | `FgpService` trait, `MethodInfo`, `HealthStatus` types |
| `daemon/src/protocol.rs` | `Request`, `Response`, `ErrorInfo` -- NDJSON serialization |
| `daemon/src/client.rs` | `FgpClient` -- connects to daemon sockets, sends requests |
| `browser/src/service.rs` | `BrowserService` -- `FgpService` impl, method dispatch routing |
| `browser/src/browser/client.rs` | `BrowserClient` -- Chrome CDP wrapper, session management, all actions |
| `browser/src/browser/aria.rs` | ARIA tree extraction (CDP primary, DOM fallback) |
| `browser/src/models.rs` | Data types: `AriaNode`, `AriaSnapshot`, `NavigationResult`, `AuthState`, etc. |
| `browser/src/extension_bridge.rs` | WebSocket server for Chrome Extension API access |
