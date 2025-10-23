# Project File Structure

## Directory Layout

```
streamjs/
├── package.json              # Project metadata and dependencies
├── README.md                 # Project overview and quick start
├── .gitignore               # Git ignore patterns
├── server.mjs               # Main entry point
├── renderer.mjs             # Component renderer
├── mystream.mjs             # Public API for developers
├── scriptRunner.mjs         # Script loader and executor
├── cache.mjs                # Optional caching module
│
├── public/                  # Static client files
│   ├── index.html          # Main HTML shell
│   ├── client.js           # WebSocket client + renderer
│   └── styles.css          # Component styles
│
├── examples/                # Example applications
│   ├── app.mjs             # Hello world example
│   ├── form.mjs            # Form example
│   └── dashboard.mjs       # Dashboard example
│
├── docs/                    # Documentation
│   ├── PROJECT_CONTEXT.md  # Vision and goals
│   ├── ARCHITECTURE.md     # Technical architecture
│   ├── COMPONENTS.md       # Component catalog
│   ├── PROTOCOL.md         # WebSocket protocol
│   ├── TECH_STACK.md       # Technology choices
│   ├── FILE_STRUCTURE.md   # This file
│   ├── ROADMAP.md          # Future plans
│   ├── GETTING_STARTED.md  # Developer onboarding
│   ├── CONTRIBUTING.md     # Contribution guidelines
│   ├── TESTING.md          # Testing strategy
│   ├── DEPLOYMENT.md       # Deployment guide
│   └── SECURITY.md         # Security considerations
│
└── dev/                     # Development tools
    ├── nodemon.json        # Nodemon configuration
    └── run-dev.sh          # Development helper script
```

## Core Files

### `package.json`
Project metadata, dependencies, and scripts.

**Key Scripts:**
- `npm start` - Run production server
- `npm run dev` - Run with nodemon
- `npm test` - Run tests (future)

### `server.mjs`
Main entry point that coordinates everything:
- Express server setup
- Static file serving
- WebSocket server
- Script execution coordination
- Event handling

### `renderer.mjs`
Renderer class that accumulates components:
- `createComponent(type, id, props)`
- `getRenderedComponents()`
- `clear()`
- `setState(state)`

### `mystream.mjs`
Public API for script authors:
- `title(text)`
- `text(content)`
- `textInput(id, label, defaultValue)`
- `button(id, label)`
- etc.

### `scriptRunner.mjs`
Handles script loading and execution:
- Dynamic ESM imports
- Cache-busting
- Error capture
- State injection

### `cache.mjs` [Optional]
Simple caching utilities:
- `get(key)`
- `set(key, value, ttl)`
- `clear()`

## Client Files

### `public/index.html`
Minimal HTML shell:
- Loads client.js
- Container for rendered UI
- Basic meta tags

### `public/client.js`
Browser-side logic:
- WebSocket connection
- Component rendering
- Event handling
- DOM manipulation

### `public/styles.css`
Component styles:
- Layout classes
- Component themes
- Responsive design

## Documentation

### Core Docs
- `PROJECT_CONTEXT.md` - Why and what
- `ARCHITECTURE.md` - How it works
- `COMPONENTS.md` - Available components
- `PROTOCOL.md` - WebSocket messages

### Developer Docs
- `GETTING_STARTED.md` - Setup and first app
- `CONTRIBUTING.md` - How to contribute
- `TESTING.md` - Testing approach

### Operations Docs
- `DEPLOYMENT.md` - Production deployment
- `SECURITY.md` - Security best practices

### Planning Docs
- `ROADMAP.md` - Future features
- `TECH_STACK.md` - Technology choices

## Example Apps

### `examples/app.mjs`
Hello world - simplest possible app.

### `examples/form.mjs`
Form with inputs and validation.

### `examples/dashboard.mjs`
Data visualization dashboard.

## Development Tools

### `dev/nodemon.json`
Nodemon configuration for auto-reload.

### `dev/run-dev.sh`
Helper script for development environment.

## Future Additions

### Tests
```
tests/
├── unit/
│   ├── renderer.test.mjs
│   ├── mystream.test.mjs
│   └── scriptRunner.test.mjs
├── integration/
│   └── fullFlow.test.mjs
└── e2e/
    └── browser.test.mjs
```

### Plugins
```
plugins/
├── auth/
├── themes/
└── custom-components/
```
