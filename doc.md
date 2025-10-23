# StreamJS — Original Design Document

> **Note:** This document has been reorganized into smaller, purpose-oriented files for better readability.
> See [docs/INDEX.md](docs/INDEX.md) for the complete documentation structure.
>
> **Quick Links:**
> - [README.md](README.md) - Start here
> - [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) - Project vision
> - [docs/GETTING_STARTED.md](docs/GETTING_STARTED.md) - Build your first app
> - [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) - Technical details
> - [docs/INDEX.md](docs/INDEX.md) - Full documentation index

---

# Original Document (Historical Reference)

> **Purpose:** A compact design document (.md) summarizing the conversation context and a minimal blueprint for building a Streamlit‑like framework in Node.js. This is the *simplest* MVP version: **no session management**, **no React** — only simple components and required files.

---

## 1. Project context

You are building a lightweight Node.js framework (working name: **StreamJS**) that lets developers write small scripts that produce interactive UIs without writing HTML/React. The goal is to create a minimal, easily extensible prototype that demonstrates the core concept (script → renderer → browser UI) with a tiny set of components.

Key constraints for the first iteration (MVP):

* Run on Node.js (Express + WebSocket).
* No per-user session isolation (single shared state for MVP).
* No React or heavy frontend frameworks — plain HTML/vanilla JS for the client.
* Minimal component set: `title`, `text`, `textInput`, `button`, `image`, `chart` (optional).
* A tiny `mystream` API that script authors import and call.

---

## 2. Tech stack (recommended for MVP)

* **Runtime:** Node.js (>=16)
* **Server:** Express.js (static serving) + `ws` or `socket.io` for realtime
* **Frontend:** Plain HTML + vanilla JavaScript (WebSocket client)
* **Bundler / Module:** ESM (`.mjs`) modules for simplicity
* **Optional utilities:** `node-cache` (for simple caching), `lru-cache`, `esbuild` for fast builds if needed
* **Dev tools:** nodemon (dev reload), prettier / eslint (style)

---

## 3. Project brief (MVP scope)

**Objective:** Provide a tiny runtime where a developer writes a script file (`app.mjs`) using `mystream` API calls. When the server runs the script, the renderer collects component definitions (JSON) and pushes them to a simple browser client over WebSocket. The client renders elements and sends user events back to the server which triggers a rerun.

**Primary user flows (MVP):**

1. Developer authors `app.mjs` using `mystream` API.
2. Start server: `node server.mjs` → serves `public/` and opens WebSocket.
3. Server loads `app.mjs`, `mystream` collects rendered components and sends JSON to the browser.
4. Browser renders components. On user input/interaction, events are sent to server which re-executes `app.mjs` and sends the new UI JSON.

**Non-goals for MVP:**

* Multi-user session isolation, authentication, advanced caching strategies, component library styling system, plugin system.

---

## 4. Proposed architecture (high level)

```
+-----------------+         WebSocket/HTTP         +-----------------+
|   Developer's   | <----- edits/app.mjs --------> |   Server (Node) |
|   Script (app)  |                                |  - Express      |
|  imports mystream                                |  - Renderer     |
+-----------------+                                |  - ScriptRunner |
                                                   |  - Cache (opt)  |
                                                   +--------+--------+
                                                           |
                                                JSON UI (deltas) over WS
                                                           |
                                                  +--------v--------+
                                                  |  Browser Client  |
                                                  |  - plain JS UI   |
                                                  |  - event -> WS   |
                                                  +------------------+
```

**Core runtime components:**

* **mystream API** (server-side module): user-facing functions (`title`, `textInput`, `button`, `write`, etc.) that record component definitions into the current renderer.
* **Renderer**: accumulates component objects (id, type, props) and exposes `getRenderedComponents()` and `clear()` for reruns.
* **Script runner / loader**: loads (and reloads) the user script, wiring mystream to the renderer before execution. Uses ESM dynamic import with query param or cache-busting to reload.
* **WebSocket layer**: forwards UI JSON to client and receives event messages from the client (input values, button clicks) to feed into the next script run.
* **Client (public/**) minimal UI**: vanilla JS that converts component JSON into DOM nodes, binds event handlers to send events via WebSocket.
* **(Optional) Cache module**: simple in-memory cache for expensive operations accessible from `mystream` (e.g., `mystream.cache.get/set` or decorator style).

---

## 5. Minimal components to support (MVP)

Start with a short, practical set — each component should be defined by a `type`, unique `id`, and `props`:

1. **title** — large heading.
2. **text** — rich/plain text (supports markdown later).
3. **textInput** — single-line input with `id`, `label`, `value`.
4. **numberInput** — optional variant for numeric input.
5. **button** — clickable control, returns boolean on press.
6. **image** — display image by URL or data URI.
7. **chart** — optional; a simple data array that the frontend can plot (or defer to browser later).

Each component should be minimal and expressive enough for demos (forms, simple dashboards, toy ML demos).

---

## 6. Blueprint — required files (MVP; **no file content**)

> The user requested just filenames and short purpose notes — **no file content** included here.

**Top-level files**

* `package.json` — project metadata and dependencies
* `README.md` — high-level project overview and quick start
* `.gitignore` — ignore node_modules, logs, cache

**Server / runtime**

* `server.mjs` — entry point: starts Express server, serves `public/`, attaches WebSocket, coordinates runs
* `renderer.mjs` — Renderer class: createComponent(), clear(), getRenderedComponents()
* `mystream.mjs` — public API functions for script authors (`title`, `textInput`, `button`, `write`, cache helpers)
* `scriptRunner.mjs` — loads and executes `app.mjs`, handles cache-busting reloads and error capture
* `cache.mjs` — simple in-memory cache wrapper (TTL, get/set) — optional but recommended

**Client (public)**

* `public/index.html` — minimal shell to load `client.js` and host the UI
* `public/client.js` — WebSocket client, renderer for JSON → DOM, event wiring
* `public/styles.css` — minimal styles for components (themes to be added later)

**Example / dev**

* `examples/app.mjs` — example script(s) users can try (hello world, form example)
* `dev/nodemon.json` or `dev/run-dev.sh` — development helper for autoreload

**Docs & design (supporting docs)**

* `docs/ARCHITECTURE.md` — expanded architecture description and sequence diagrams
* `docs/COMPONENTS.md` — component catalog (props, events, examples)
* `docs/PROTOC0L.md` — WebSocket message shapes (render, event, ping, error)
* `docs/ROADMAP.md` — short roadmap (sessions, themes, React integration, auth)

---

## 7. Additional recommended documents (for team handoff)

These will help the team pick up, contribute, and operate the project:

1. **Design spec / architecture diagram** (`docs/ARCHITECTURE.md` + image): sequence diagram showing script run → renderer → client event → rerun.
2. **Component catalog** (`docs/COMPONENTS.md`): for each component: `type`, `props`, `events`, `example usage` and expected JSON.
3. **WebSocket protocol spec** (`docs/PROTOC0L.md`): exact message payloads, example payloads, error handling and reconnection strategy.
4. **Developer onboarding** (`CONTRIBUTING.md`): how to run locally, coding style, how to add a new component.
5. **Testing plan** (`docs/TESTING.md`): unit tests to write, integration tests (script → render → client event), and manual QA checklist.
6. **Deployment guide** (`docs/DEPLOYMENT.md`): hosting options, environment variables, production WebSocket considerations, reverse proxy (nginx) example.
7. **Security & privacy checklist** (`docs/SECURITY.md`): warnings about executing user code, sandbox recommendations, CORS and XSS mitigations.
8. **Roadmap & prioritization** (`docs/ROADMAP.md`): next milestones (session management, React frontend, themes, caching upgrade, auth).
9. **Release checklist / changelog** (`CHANGELOG.md`): versioning and release process for team releases.

---

## 8. Suggested next steps (practical)

1. Create the skeleton repository with the listed files and folders.
2. Implement `renderer.mjs` + `mystream.mjs` + `examples/app.mjs` and test `node examples/app.mjs` to ensure JSON output.
3. Build `server.mjs` to serve `public/` and push renderer output to `public/client.js` via WebSocket.
4. Iterate on component set and write `docs/COMPONENTS.md` as you add components.

---

If you want, I can now create this .md as a file (so you can download it), or I can generate the *skeleton file list* as a git-friendly `tree` output or `package.json` next. Which do you prefer?
