# Architecture

## High-Level Overview

StreamJS uses a client-server architecture where the server executes user scripts and pushes UI updates to the browser via WebSocket.

```
┌──────────────────┐         WebSocket/HTTP         ┌─────────────────┐
│   Developer's    │ <----- edits/app.mjs --------> │   Server (Node) │
│   Script (app)   │                                │  - Express      │
│ imports mystream |                                │  - Renderer     │
└──────────────────┘                                │  - ScriptRunner │
                                                    │  - Cache (opt)  │
                                                    └────────┬────────┘
                                                             │
                                                   JSON UI (deltas) over WS
                                                             │
                                                     ┌────────▼─────────┐
                                                     │  Browser Client  │
                                                     │  - plain JS UI   │
                                                     │  - event -> WS   │
                                                     └──────────────────┘
```

## Core Components

### 1. MyStream API (`mystream.mjs`)

**Purpose:** User-facing API that developers import in their scripts

**Functions:**
- `title(text)` - Display heading
- `text(content)` - Display text/markdown
- `textInput(id, label, defaultValue)` - Text input field
- `numberInput(id, label, defaultValue)` - Number input field
- `button(id, label)` - Clickable button
- `image(src, caption)` - Display image
- `chart(data, options)` - Display chart
- `write(content)` - Generic output

**Internal Behavior:**
- Each function call records a component definition
- Components are sent to the current Renderer instance
- Returns values from the previous state (for inputs)

### 2. Renderer (`renderer.mjs`)

**Purpose:** Accumulates component definitions during script execution

**Methods:**
- `createComponent(type, id, props)` - Register a component
- `getRenderedComponents()` - Get all components as JSON
- `clear()` - Reset for next render cycle
- `setState(state)` - Set input values from previous run

**State Management:**
- Maintains a list of component objects
- Each component has: `{ type, id, props }`
- State is passed between render cycles

### 3. Script Runner (`scriptRunner.mjs`)

**Purpose:** Loads and executes user scripts safely

**Features:**
- Dynamic ESM import with cache-busting
- Error capture and reporting
- Renderer lifecycle management
- State injection before execution

**Flow:**
1. Clear renderer
2. Set state from previous run
3. Import script (with timestamp for reload)
4. Execute script
5. Extract rendered components
6. Handle errors gracefully

### 4. Server (`server.mjs`)

**Purpose:** Main entry point that coordinates everything

**Responsibilities:**
- Serve static files from `public/`
- Establish WebSocket connections
- Run scripts on initial load and events
- Push UI updates to clients
- Receive and process user events

**WebSocket Messages:**
```javascript
// Server -> Client
{ type: 'render', components: [...] }
{ type: 'error', message: '...' }

// Client -> Server
{ type: 'event', event: { component_id, value } }
{ type: 'init' }
```

### 5. Client (`public/client.js`)

**Purpose:** Browser-side UI renderer and event handler

**Functions:**
- Connect to WebSocket server
- Convert JSON components to DOM elements
- Bind event handlers (input, click, etc.)
- Send events back to server
- Handle reconnection

**Rendering:**
```javascript
function renderComponent(component) {
  switch(component.type) {
    case 'title': return createTitle(component.props);
    case 'text': return createText(component.props);
    case 'textInput': return createInput(component.props);
    // ... etc
  }
}
```

### 6. Cache Module (`cache.mjs`) [Optional]

**Purpose:** In-memory caching for expensive operations

**API:**
- `cache.get(key)`
- `cache.set(key, value, ttl)`
- `cache.clear()`

**Use Cases:**
- API responses
- Heavy computations
- Data transformations

## Execution Flow

### Initial Load

```
1. Browser requests http://localhost:3000
2. Server serves index.html + client.js
3. Client establishes WebSocket connection
4. Client sends 'init' message
5. Server runs app.mjs
6. MyStream API records components in Renderer
7. Server sends 'render' message with components
8. Client renders components to DOM
```

### User Interaction

```
1. User types in input field
2. Client sends 'event' message { type: 'event', event: { id: 'name', value: 'John' } }
3. Server receives event
4. Server updates state with new value
5. Server reruns app.mjs with updated state
6. MyStream API records new components
7. Server sends 'render' message with updated components
8. Client re-renders entire UI
```

## State Management

### Current Approach (MVP)

- **Single shared state** - All users see the same state
- **Full re-render** - Entire UI rebuilds on each interaction
- **State lives in memory** - Lost on server restart

### State Flow

```
User Input → Event → State Update → Script Rerun → New Components → UI Update
     ↑                                                                  ↓
     └──────────────────────────────────────────────────────────────────┘
```

## Reloading Strategy

### Script Hot Reload

To support file changes without server restart:

```javascript
// Cache-busting import
const timestamp = Date.now();
const module = await import(`./app.mjs?t=${timestamp}`);
```

**Trade-offs:**
- ✅ Simple implementation
- ✅ No complex file watching
- ❌ Creates new module instances
- ❌ May cause memory leaks in long sessions

**Future:** Consider proper module cache invalidation

## Component Lifecycle

```
1. Developer calls mystream.textInput('name', 'Enter name')
2. MyStream API calls renderer.createComponent('textInput', 'name', { label: 'Enter name', value: currentState.name })
3. Renderer adds component to list
4. Server sends component JSON to client
5. Client creates <input> element and binds events
6. User types in input
7. Client sends event back to server
8. Process repeats from step 1
```

## Error Handling

### Script Errors

- Caught by try-catch in scriptRunner
- Error message sent to client
- Previous UI state preserved
- Error displayed in browser console/UI

### WebSocket Errors

- Client attempts reconnection with exponential backoff
- Queued events sent after reconnection
- User notified of connection status

### Runtime Errors

- Server logs errors
- Sends error message to client
- Client displays user-friendly error

## Performance Considerations

### Current MVP Approach

- Full DOM re-render on each interaction
- No virtual DOM or diffing
- Acceptable for small UIs (<100 components)

### Future Optimizations

- Component diffing (only update changed components)
- Virtual DOM (React integration)
- Partial renders (only affected components)
- Memoization (skip unchanged branches)

## Security Considerations

### MVP Limitations

⚠️ **Warning:** MVP executes user code directly on server

**Current Approach:**
- Single trusted developer
- Local development only
- No user-submitted code execution

**Not Suitable For:**
- Production deployments
- Multi-tenant environments
- User-submitted scripts

### Future Security Measures

See [SECURITY.md](SECURITY.md) for:
- Code sandboxing
- Input validation
- XSS prevention
- CORS configuration
- Rate limiting
