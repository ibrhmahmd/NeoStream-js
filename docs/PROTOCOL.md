# WebSocket Protocol

This document specifies the WebSocket message format and protocol between the StreamJS server and client.

## Connection

**Endpoint:** `ws://localhost:3000` (default)

**Client Behavior:**
1. Establish WebSocket connection on page load
2. Send `init` message after connection
3. Listen for `render` and `error` messages
4. Send `event` messages on user interaction
5. Implement reconnection with exponential backoff

## Message Types

### 1. Initialize (Client → Server)

Sent by client immediately after connection to request initial render.

**Format:**
```json
{
  "type": "init"
}
```

**Server Response:** Sends `render` message with initial UI

---

### 2. Render (Server → Client)

Sends complete UI state to client for rendering.

**Format:**
```json
{
  "type": "render",
  "components": [
    {
      "type": "title",
      "id": null,
      "props": {
        "text": "My App"
      }
    },
    {
      "type": "textInput",
      "id": "name",
      "props": {
        "label": "Your Name",
        "value": "John"
      }
    },
    {
      "type": "button",
      "id": "submit",
      "props": {
        "label": "Submit"
      }
    }
  ]
}
```

**Fields:**
- `type`: Always `"render"`
- `components`: Array of component objects

**Component Object:**
- `type`: Component type (string)
- `id`: Unique identifier (string or null for stateless)
- `props`: Component properties (object)

**Client Behavior:**
- Clear current UI
- Render each component in order
- Bind event handlers to stateful components

---

### 3. Event (Client → Server)

Sent when user interacts with a component.

**Format:**
```json
{
  "type": "event",
  "event": {
    "component_id": "name",
    "component_type": "textInput",
    "event_type": "change",
    "value": "Jane Doe"
  }
}
```

**Event Object Fields:**
- `component_id`: ID of the component that fired the event
- `component_type`: Type of component (for validation)
- `event_type`: Type of event (`change`, `click`, `input`, etc.)
- `value`: New value (type depends on component)

**Component-Specific Values:**

| Component | event_type | value type | Example |
|-----------|------------|------------|---------|
| textInput | change, input | string | `"Hello"` |
| numberInput | change, input | number | `42` |
| button | click | boolean | `true` |

**Server Behavior:**
- Update state with new value
- Rerun user script
- Send new `render` message

---

### 4. Error (Server → Client)

Sent when script execution or other server-side error occurs.

**Format:**
```json
{
  "type": "error",
  "message": "ReferenceError: foo is not defined",
  "stack": "at app.mjs:15:3\nat ScriptRunner.run...",
  "timestamp": 1698765432000
}
```

**Fields:**
- `type`: Always `"error"`
- `message`: Human-readable error message
- `stack`: Stack trace (optional, dev mode only)
- `timestamp`: Unix timestamp (milliseconds)

**Client Behavior:**
- Display error in UI or console
- Preserve previous UI state
- Don't clear existing components

---

### 5. Ping/Pong (Bidirectional)

Keep-alive messages to detect disconnection.

**Client → Server:**
```json
{
  "type": "ping"
}
```

**Server → Client:**
```json
{
  "type": "pong"
}
```

**Timing:**
- Client sends ping every 30 seconds
- Server responds with pong
- If no pong within 5 seconds, assume disconnected

---

## Connection Lifecycle

### Initial Connection

```
Client                          Server
  |                               |
  |--- WebSocket Connect -------->|
  |<-- Connection Accepted -------|
  |                               |
  |--- { type: "init" } --------->|
  |                               | [Run script]
  |<-- { type: "render", ... } ---|
  |                               |
```

### User Interaction

```
Client                          Server
  |                               |
  |     [User types in input]     |
  |--- { type: "event", ... } --->|
  |                               | [Update state]
  |                               | [Rerun script]
  |<-- { type: "render", ... } ---|
  |                               |
```

### Error Handling

```
Client                          Server
  |                               |
  |--- { type: "event", ... } --->|
  |                               | [Script error]
  |<-- { type: "error", ... } ----|
  |                               |
  [Display error to user]         |
  [Preserve current UI]           |
  |                               |
```

### Reconnection

```
Client                          Server
  |                               |
  [Connection lost]               |
  |                               |
  [Wait 1s]                       |
  |--- Reconnect attempt 1 ------>| [Failed]
  |                               |
  [Wait 2s]                       |
  |--- Reconnect attempt 2 ------>| [Failed]
  |                               |
  [Wait 4s]                       |
  |--- Reconnect attempt 3 ------>| [Success]
  |<-- Connection Accepted -------|
  |--- { type: "init" } --------->|
  |<-- { type: "render", ... } ---|
  |                               |
```

**Backoff Strategy:**
- Attempt 1: 1 second
- Attempt 2: 2 seconds
- Attempt 3: 4 seconds
- Attempt 4: 8 seconds
- Max: 30 seconds
- After 10 failed attempts: Give up and show error

---

## State Synchronization

### State Flow

```
1. Client sends event with new value
2. Server updates state dictionary:
   state['component_id'] = value
3. Server reruns script with updated state
4. Components read their values from state
5. Server sends new render with all component values
```

### State Dictionary Example

```javascript
// Server-side state
{
  "name": "John Doe",
  "age": 30,
  "submit": false,  // Button clicked
  "slider": 50
}
```

### Component Value Resolution

When a component is created:

```javascript
// In mystream.mjs
export function textInput(id, label, defaultValue = '') {
  const renderer = getCurrentRenderer();
  const state = getCurrentState();
  
  // Use state value if exists, otherwise use default
  const value = state[id] !== undefined ? state[id] : defaultValue;
  
  renderer.createComponent('textInput', id, { label, value });
  
  return value;  // Return to script
}
```

---

## Message Validation

### Server-Side Validation

```javascript
function validateEvent(event) {
  if (!event.component_id) {
    throw new Error('Missing component_id');
  }
  if (!event.component_type) {
    throw new Error('Missing component_type');
  }
  if (!event.event_type) {
    throw new Error('Missing event_type');
  }
  if (event.value === undefined) {
    throw new Error('Missing value');
  }
}
```

### Client-Side Validation

```javascript
function validateRender(message) {
  if (message.type !== 'render') {
    throw new Error('Invalid message type');
  }
  if (!Array.isArray(message.components)) {
    throw new Error('Components must be an array');
  }
  for (const component of message.components) {
    if (!component.type) {
      throw new Error('Component missing type');
    }
    if (!component.props) {
      throw new Error('Component missing props');
    }
  }
}
```

---

## Error Codes

| Code | Message | Cause |
|------|---------|-------|
| 1000 | Normal Closure | Clean disconnect |
| 1001 | Going Away | Server shutting down |
| 1002 | Protocol Error | Invalid message format |
| 1003 | Unsupported Data | Unknown message type |
| 1006 | Abnormal Closure | Connection lost |
| 1011 | Internal Error | Server-side error |

---

## Security Considerations

### Message Size Limits

- Max message size: 1 MB
- Max components per render: 1000
- Max event queue size: 100

### Rate Limiting

- Max events per second: 10
- Max renders per second: 5
- Burst allowance: 20

### Input Validation

- All string values are HTML-escaped
- Number values must be valid numbers
- Component IDs must match `[a-zA-Z0-9_-]+`
- Component types must be in allowed list

---

## Future Protocol Extensions

See [ROADMAP.md](ROADMAP.md) for planned additions:

- **Delta updates** - Send only changed components
- **Binary data** - Support binary payloads for images/files
- **Multiplexing** - Multiple script instances per connection
- **Session tokens** - Authentication and session management
- **Compression** - Gzip/Brotli for large payloads
