# Maintenance log

> Cross-project maintenance notes. Entries here capture **structural** changes
> that apply to any project sharing this repo's shape — a self-contained library
> vendored as a git submodule, bundled upstream via `pinliner`, using relative
> imports and Python-module-embedded assets.
>
> Repo-specific changes do **not** belong here; they stay in the commit history
> and `docs/project-context.md`. Anything recorded here is meant to be repeatable
> in other projects of the same structure.
>
> Entries are ordered **newest first**.

## How to read an entry

Each entry is a section whose heading reads like a commit subject: it states the
**intent** of the change and **where** the change happens (component/module).
Inside, answer the questions needed to repeat the same update elsewhere:

- **When** — date/time requested and implemented.
- **What & why** — the request and the reasoning behind the chosen approach.
- **Input** — a sample of the code/file **before** the change.
- **Output** — a sample of the code/file **after** the change.
- **Repeat** — a checklist of the exact steps to apply the same convention in
  another project.

---

## webserve bumped to v2.001.000: adopt `config['logging']` / `config['error']` buckets

- **Requested:** 2026-11-27
- **Implemented:** 2026-11-27
- **Where:** `src/input.py` (server construction); vendored `src/lib/webserve` bumped `dfeb0b9` → `6871572`.

### What & why

webserve replaced the single `logging_enabled` switch with a `config['logging']`
bucket (`to_stdout`, `to_event_queue`) and split error delivery out of
`security['deliver_exception']` into a new `config['error']` bucket
(`show_handler_errors`, `show_any_errors`, `show_errors_full_stacktrace`). It
also renamed `WebserveInternalError` → `ErrorWebserveInternalError` and moved its
own test suite into the submodule.

webinput keeps its caller-side pattern — console logging re-implemented by
subscribing `WebserveLogger` to webserve events — so `src/input.py` now sets:

- `config['logging'] = {'to_stdout': False, 'to_event_queue': True}` — no console
  output from webserve itself; everything flows through events (print-only).
- `config['error'] = {'show_handler_errors': True, 'show_any_errors': True,
  'show_errors_full_stacktrace': False}` — error delivery in the 503 body stays on.

### Input (before)

```python
config['is_threading'] = CONFIG_WEBSERVER_MULTITHREADED
config['logging_enabled'] = False
server = Webserver(config)
```

### Output (after)

```python
config['is_threading'] = CONFIG_WEBSERVER_MULTITHREADED
config['logging'] = {
    'to_stdout': False,
    'to_event_queue': True,
}
config['error'] = {
    'show_handler_errors': True,
    'show_any_errors': True,
    'show_errors_full_stacktrace': False,
}
server = Webserver(config)
```

### Repeat

1. Logging switches are `config['logging']['to_stdout']` / `['to_event_queue']`;
   error delivery switches are `config['error']`.
2. Keep webserve's own console output off (`to_stdout=False`) and route logging
   through events (`to_event_queue=True`) to the caller-side `WebserveLogger`.
3. When bumping the vendored webserve submodule, re-check the config keys that
   `src/input.py` sets against the new webserve's `_resolve_*_config` docstrings.

---

## webserve: single config arg + `(net_request_handler, event_data)` handler contract

- **Requested:** 2026-11-27
- **Implemented:** 2026-11-27
- **Where:** `src/lib/webserve` (bumped to `dfeb0b9` / v2.000.000), `src/input.py`,
  `src/endpoints/make_handlers.py`, `src/endpoints/handle_assets.py`,
  `src/endpoints/html_templates/vue/endpoints.py`.

### What & why

webserve changed its contract in two ways:

1. It no longer passes the app config to endpoint handlers. Handlers are called as
   `renderer(net_request_handler, event_data)` — `event_data` is an empty dict for a
   plain request, and a 404/403 status-code renderer receives the caught exception
   as `event_data['msg']` (replacing the old `msg=` kwarg).
2. The `Webserver` constructor takes a single config argument: `is_threading` and
   `logging_enabled` moved from separate constructor flags into config keys.

### Input (before)

```python
def handle_schema(net_request_handler, config=None, added_data=None):
    ...
server = Webserver(config, is_threading=True, logging_enabled=False)
```

### Output (after)

```python
def handle_schema(net_request_handler, event_data=None, config=None):
    ...
config['is_threading'] = True
config['logging_enabled'] = False
server = Webserver(config)
```

Handlers that need app config bind it with `functools.partial` (the Vue skin's
`/schema`); closures (the root handler) keep their captured `config`.

### Repeat

1. Bump the vendored `webserve` submodule to `dfeb0b9` (v2.000.000).
2. Change every endpoint handler to `(net_request_handler, event_data)`; read the
   404/403 message from `event_data['msg']`.
3. Set `config['is_threading']`/`config['logging_enabled']` and call `Webserver(config)`.
4. Bind app config to handlers that need it with `functools.partial`.

---

## Skin registry + dual-run Vue serving path

- **Requested:** 2026-11-19
- **Implemented:** 2026-11-19
- **Where:** `src/endpoints/html_templates/` (registry + `vue/` skin),
  `src/frontend/app_js/`, `build_assets.py`, `src/input.py`,
  `src/endpoints/make_handlers.py`.

### What & why

The rendering layer became a pluggable **skin** registry so a caller can pick
`'html'` (server-rendered) or `'vue'` (client-rendered) — or supply its own skin
object. The Vue skin mirrors the parent repo's dual-run setup: the bundle is
produced by `py_js_bundler` (no Node) into `GENERATED/ASSETS.py` and served as
`/assets/app.js` with an import map mapping bare `vue` to the vendored
`vue.esm-browser.js`; the dev loop is Vite (`npm run dev`) proxying `/schema`,
`/submit`, `/health`, `/assets` to a headless keep-alive backend.

### Repeat

1. Add a skin registry mapping names to `{render(json_schema, config), endpoints}`.
2. In core, dispatch `GET /` to the selected skin and merge `skin.endpoints()`
   below core endpoints and caller `config['endpoints']`.
3. For a client-rendered skin, expose the schema as a skin endpoint (`/schema`)
   and alias the submit path (`/submit`) so a Vite dev page can post without
   colliding with the page itself.
4. Bundle the client app with py_js_bundler into the shared `GENERATED/ASSETS.py`.

---

## Dev backend + keep-alive + POST body reader fix

- **Requested:** 2026-11-19
- **Implemented:** 2026-11-19
- **Where:** `dev_webinput.py`, `src/input.py`, `src/endpoints/make_handlers.py`.

### What & why

webinput is one-shot, so it has no naturally-running backend; the Vite dev loop
needs one. `dev_webinput.py` (a sister of the parent's `dev_backend.py`) starts
webinput headlessly with `config['keep_alive']=True` on a fixed port; keep-alive
skips the browser and the auto-shutdown-after-POST. Also fixed the POST body
read to use `net_request_handler.request_body` (the webserver's body reader)
instead of `rfile.read()` directly, so the reader's cleanup no longer blocks
waiting on an already-consumed body.

### Repeat

1. Add `keep_alive` to the server run loop (skip browser + auto-shutdown).
2. In POST handlers, read the body via the webserver's `request_body`, never
   `rfile` directly.
3. Copy the `dev_backend.py` pid/log/health pattern for a library's dev backend.

---

## Caller-side webserve logging: subscribe to events (print-only)

- **Requested:** 2026-11-08
- **Implemented:** 2026-11-08
- **Where:** `src/input.py`, new `src/helper_webserve_logging.py`.

### What & why

webserve now emits structured events instead of printing. To keep the same
console output while keeping webserve itself side-effect-free, the caller creates
`Webserver(..., logging_enabled=False)` and subscribes a small logger
(`WebserveLogger.handle_event`) to `server.events`. webinput keeps **no in-memory
log** — the helper only prints (the parent gitgui project keeps a capped log for
a future `/logs` endpoint).

### Input (before)

```python
server = Webserver(config, is_threading=CONFIG_WEBSERVER_MULTITHREADED)
server.assign_handlers(endpoints)
```

### Output (after)

```python
server = Webserver(config, is_threading=CONFIG_WEBSERVER_MULTITHREADED, logging_enabled=False)
server.assign_handlers(endpoints)
webserve_logger = WebserveLogger(config)
server.events.subscribe(webserve_logger.handle_event)
```

### Repeat

1. Update the vendored `webserve` submodule to a version that emits events.
2. Add a caller-side logger that subscribes `listener(event_name, payload)` and
   prints start/stop/request/error with the same colors and streams.
3. Construct the server with `logging_enabled=False` and subscribe the logger.

---

## Webinput: serve static assets from a generated `GENERATED/` module

- **Requested:** 2026-11-07
- **Implemented:** 2026-11-07
- **Where:** `src/endpoints/` (handler + registration), `build_assets.py`, `build.sh`.

### What & why

`webinput` needed to serve static, non-importable files (e.g. `.txt`) over its
self-written webserver without depending on separate files at runtime (which
would clash with pinliner's single-file bundle). The parent project's pattern is
reused: static sources live in a `assets_static/` folder (no `__init__.py` — not
importable), a build-time script turns them into an importable
`GENERATED/ASSETS.py` Python module, and a handler imports that module and serves
it. `GENERATED/` is gitignored and recreated on every build.

### Repeat

1. Put static files under `<pkg>/assets_static/` (no `__init__.py`).
2. Add a stdlib-only build script that scans `assets_static/` and writes
   `<pkg>/GENERATED/ASSETS.py` with `ASSETS = {relpath: content}` plus an empty
   `__init__.py` (so `GENERATED/` is a package pinliner will bundle).
3. Add a handler module that does `from .GENERATED.ASSETS import ASSETS` and
   serves a matching path (raise `HTTP404` for unknown names).
4. Register it in the `endpoints` dict with a `re.compile(r'/assets/.+')` key
   (the webserver's endpoint matcher supports regex keys).
5. Call the build script from `build.sh` — both the library's own `build.sh`
   and the outer bundler's `build.sh` (before pinliner runs).

---

## Project bootstrap: adopt `.clinerules/`, `docs/` and a stub `build.sh`

- **Requested:** 2026-11-07
- **Implemented:** 2026-11-07
- **Where:** repo root (`webinput/`).

### What & why

`webinput` previously carried no machine rules, no context docs, and no build
entry point. To match the parent project's shape, the same overall patterns are
adopted: a `.clinerules/` directory with the *relevant* subset of the parent's
rules (adapted to a library/submodule rather than a standalone app), a `docs/`
folder with `project-context.md`, `roadmap.md` and `maintenance-log.md`, and a
temporary `build.sh` that only prepares the dev environment.

### Input (before)

```
webinput/
  __init__.py
  README.md
  requirements.txt
  src/
  tests/           # empty
  # no .clinerules/, no docs/, no build.sh
```

### Output (after)

```
webinput/
  __init__.py
  README.md
  requirements.txt
  build.sh                 # temporary dev-env helper
  .clinerules/             # adapted subset of the parent's rules
  docs/
    project-context.md
    roadmap.md
    maintenance-log.md
  src/
  tests/
```

### Repeat

1. Copy the parent project's `.clinerules/` files that apply; adapt any that
   reference parent-specific paths (entry points, bundle names, asset locations).
2. Seed `docs/project-context.md` from the actual source tree (layout, decisions,
   gotchas), `docs/roadmap.md` from the "Exact plans / Things to consider"
   template, and `docs/maintenance-log.md` from this header + guide.
3. Add a `build.sh` that is a minimal dev-environment helper (venv + deps +
   submodules) until real bundling is needed.
