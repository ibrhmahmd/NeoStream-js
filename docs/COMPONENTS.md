# Component Catalog

This document describes all components available in the StreamJS MVP.

## Component Structure

Each component has:
- **Type**: Unique identifier (e.g., `title`, `textInput`)
- **ID**: Unique instance identifier (for stateful components)
- **Props**: Configuration object

## Available Components

### 1. Title

**Purpose:** Display a large heading

**API:**
```javascript
title(text: string): void
```

**Example:**
```javascript
title('My StreamJS App');
```

**Props:**
```javascript
{
  text: string
}
```

**Renders as:**
```html
<h1>My StreamJS App</h1>
```

---

### 2. Text

**Purpose:** Display body text (supports markdown in future)

**API:**
```javascript
text(content: string): void
```

**Example:**
```javascript
text('Welcome to the app!');
text('You can use **markdown** later.');
```

**Props:**
```javascript
{
  content: string
}
```

**Renders as:**
```html
<p>Welcome to the app!</p>
```

---

### 3. Text Input

**Purpose:** Single-line text input field

**API:**
```javascript
textInput(id: string, label: string, defaultValue?: string): string
```

**Example:**
```javascript
const name = textInput('name', 'Your Name', 'John Doe');
text(`Hello, ${name}!`);
```

**Props:**
```javascript
{
  id: string,
  label: string,
  value: string
}
```

**Renders as:**
```html
<div class="input-group">
  <label for="name">Your Name</label>
  <input type="text" id="name" value="John Doe" />
</div>
```

**Returns:** Current input value (string)

**Events:**
- `input` - Fired on every keystroke
- `change` - Fired on blur/enter

---

### 4. Number Input

**Purpose:** Numeric input field with validation

**API:**
```javascript
numberInput(id: string, label: string, defaultValue?: number, options?: object): number
```

**Example:**
```javascript
const age = numberInput('age', 'Your Age', 25, { min: 0, max: 120 });
text(`You are ${age} years old.`);
```

**Props:**
```javascript
{
  id: string,
  label: string,
  value: number,
  min?: number,
  max?: number,
  step?: number
}
```

**Renders as:**
```html
<div class="input-group">
  <label for="age">Your Age</label>
  <input type="number" id="age" value="25" min="0" max="120" />
</div>
```

**Returns:** Current input value (number)

---

### 5. Button

**Purpose:** Clickable button that triggers actions

**API:**
```javascript
button(id: string, label: string): boolean
```

**Example:**
```javascript
if (button('submit', 'Submit Form')) {
  text('Form submitted!');
}
```

**Props:**
```javascript
{
  id: string,
  label: string
}
```

**Renders as:**
```html
<button id="submit">Submit Form</button>
```

**Returns:** `true` if button was clicked in the last interaction, `false` otherwise

**Behavior:**
- Returns `true` for exactly one render cycle after click
- Then resets to `false`

---

### 6. Image

**Purpose:** Display an image from URL or data URI

**API:**
```javascript
image(src: string, caption?: string, options?: object): void
```

**Example:**
```javascript
image('https://example.com/photo.jpg', 'A beautiful sunset');
image('data:image/png;base64,...', 'Generated chart');
```

**Props:**
```javascript
{
  src: string,
  caption?: string,
  width?: number,
  height?: number
}
```

**Renders as:**
```html
<figure>
  <img src="https://example.com/photo.jpg" alt="A beautiful sunset" />
  <figcaption>A beautiful sunset</figcaption>
</figure>
```

---

### 7. Chart [Optional]

**Purpose:** Display simple data visualizations

**API:**
```javascript
chart(data: Array, options?: object): void
```

**Example:**
```javascript
chart([
  { x: 1, y: 10 },
  { x: 2, y: 20 },
  { x: 3, y: 15 }
], {
  type: 'line',
  title: 'Sales Over Time'
});
```

**Props:**
```javascript
{
  data: Array,
  type: 'line' | 'bar' | 'scatter',
  title?: string,
  xLabel?: string,
  yLabel?: string
}
```

**Implementation Note:** 
MVP may use Canvas API or defer to simple HTML table. Full charting library (Chart.js, D3) can be added later.

---

### 8. Write (Generic Output)

**Purpose:** Generic output method (auto-detects type)

**API:**
```javascript
write(content: any): void
```

**Example:**
```javascript
write('Simple text');
write({ name: 'John', age: 30 }); // JSON
write(['Item 1', 'Item 2']); // List
```

**Behavior:**
- Strings → text component
- Objects → formatted JSON
- Arrays → list
- Numbers → text

---

## Component JSON Format

Components are sent to the client as JSON:

```javascript
{
  type: 'textInput',
  id: 'name',
  props: {
    label: 'Your Name',
    value: 'John Doe'
  }
}
```

## Adding New Components

To add a new component:

1. **Define API in `mystream.mjs`:**
```javascript
export function newComponent(id, ...args) {
  getCurrentRenderer().createComponent('newComponent', id, { ...props });
  return getCurrentState()[id] || defaultValue;
}
```

2. **Add renderer case in `client.js`:**
```javascript
function renderComponent(component) {
  switch(component.type) {
    case 'newComponent':
      return createNewComponent(component.props);
  }
}
```

3. **Document in this file**

4. **Add example to `examples/`**

## Styling Components

Components use CSS classes for styling:

```css
.streamjs-title { }
.streamjs-text { }
.streamjs-input-group { }
.streamjs-button { }
```

See `public/styles.css` for full stylesheet.

## Component State

### Stateless Components
- `title`, `text`, `image`, `chart`
- No ID required
- Rendered as-is each cycle

### Stateful Components
- `textInput`, `numberInput`, `button`
- Require unique ID
- State persists across reruns
- Previous values available in next render

## Event Handling

Components send events to server:

```javascript
// Client → Server
{
  type: 'event',
  event: {
    component_id: 'name',
    component_type: 'textInput',
    event_type: 'change',
    value: 'John Doe'
  }
}
```

Server updates state and reruns script with new values.

## Future Components

See [ROADMAP.md](ROADMAP.md) for planned components:
- `selectBox` - Dropdown selection
- `multiSelect` - Multiple selection
- `slider` - Range input
- `checkbox` - Boolean toggle
- `radio` - Radio button group
- `fileUpload` - File upload
- `dataTable` - Interactive table
- `markdown` - Rich markdown rendering
- `code` - Syntax highlighted code
- `container` - Layout component
- `columns` - Multi-column layout
