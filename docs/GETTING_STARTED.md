# Getting Started with StreamJS

## Prerequisites

- Node.js >= 16.0.0
- npm or yarn
- Text editor (VS Code recommended)

## Installation

### 1. Clone or Download

```bash
git clone https://github.com/youruser/streamjs.git
cd streamjs
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run Example

```bash
npm start
```

Open browser to `http://localhost:3000`

## Your First App

### Create app.mjs

```javascript
// app.mjs
import { title, text, textInput, button } from './mystream.mjs';

// Display title
title('My First StreamJS App');

// Add some text
text('Welcome! Enter your name below.');

// Get user input
const name = textInput('name', 'Your Name');

// Show button and respond to click
if (button('greet', 'Say Hello')) {
  text(`Hello, ${name}! 👋`);
  text('Thanks for trying StreamJS!');
}
```

### Run Your App

```bash
node server.mjs
```

### What Just Happened?

1. **Script executes** - `app.mjs` runs on the server
2. **Components render** - Each function call creates a component
3. **UI appears** - Browser receives and displays components
4. **User interacts** - Typing or clicking sends event to server
5. **Script reruns** - Server executes script again with new values
6. **UI updates** - Browser receives and displays updated components

## Core Concepts

### Components are Functions

```javascript
title('Hello');        // Displays heading
text('Some text');     // Displays paragraph
```

### Inputs Return Values

```javascript
const name = textInput('name', 'Name');
// name contains current input value
```

### Buttons Return Boolean

```javascript
if (button('submit', 'Submit')) {
  // This runs when button was clicked
}
```

### State Persists

```javascript
const count = textInput('count', 'Count', '0');
const num = parseInt(count) || 0;

if (button('increment', 'Add 1')) {
  // Update the input value
  // (Next render will show new value)
}

text(`Current: ${num}`);
```

## Example: Counter App

```javascript
import { title, text, button } from './mystream.mjs';

title('Counter App');

// Initialize state in a simple way
let count = 0;

// Buttons update count
if (button('increment', '➕ Add 1')) {
  count++;
}

if (button('decrement', '➖ Subtract 1')) {
  count--;
}

if (button('reset', '↺ Reset')) {
  count = 0;
}

// Display current count
text(`Count: ${count}`);
```

## Example: Simple Form

```javascript
import { title, textInput, numberInput, button, text } from './mystream.mjs';

title('Contact Form');

const name = textInput('name', 'Your Name');
const email = textInput('email', 'Email');
const age = numberInput('age', 'Age', 25, { min: 0, max: 120 });

if (button('submit', 'Submit Form')) {
  text('---');
  text('**Form Submitted!**');
  text(`Name: ${name}`);
  text(`Email: ${email}`);
  text(`Age: ${age}`);
}
```

## Example: Image Gallery

```javascript
import { title, text, image } from './mystream.mjs';

title('Photo Gallery');

const photos = [
  { url: 'https://example.com/photo1.jpg', caption: 'Sunset' },
  { url: 'https://example.com/photo2.jpg', caption: 'Mountain' },
  { url: 'https://example.com/photo3.jpg', caption: 'Ocean' }
];

photos.forEach(photo => {
  image(photo.url, photo.caption);
});
```

## Development Workflow

### 1. Edit Script

Edit `app.mjs` in your text editor.

### 2. Save File

Changes are detected automatically (if using nodemon).

### 3. Reload Browser

Browser updates automatically via WebSocket.

### Alternative: Manual Reload

```bash
# Stop server: Ctrl+C
# Start again:
node server.mjs
```

## Using Cache

For expensive operations:

```javascript
import { title, text, button, cache } from './mystream.mjs';

title('Cached Data Example');

// Check cache first
let data = cache.get('myData');

if (!data) {
  text('Loading data... (expensive operation)');
  // Simulate expensive operation
  data = { timestamp: Date.now(), value: Math.random() };
  // Cache for 60 seconds
  cache.set('myData', data, 60);
}

text(`Cached value: ${data.value}`);
text(`Timestamp: ${new Date(data.timestamp).toLocaleString()}`);

if (button('refresh', 'Clear Cache')) {
  cache.clear();
}
```

## Project Structure

```
your-app/
├── app.mjs              # Your application script
├── server.mjs           # Server (from StreamJS)
├── mystream.mjs         # API (from StreamJS)
├── renderer.mjs         # Renderer (from StreamJS)
├── scriptRunner.mjs     # Script runner (from StreamJS)
└── public/              # Client files (from StreamJS)
```

## Debugging

### View Server Logs

```bash
node server.mjs
# Logs appear in terminal
```

### View Browser Console

Open DevTools (F12) → Console tab

### Common Issues

**Port already in use:**
```bash
# Change port in server.mjs
const PORT = 3001;  // Use different port
```

**Module not found:**
```bash
# Check file path
import { title } from './mystream.mjs';  // Correct
import { title } from 'mystream.mjs';     // Wrong
```

**State not updating:**
- Ensure component IDs are unique
- Check button returns boolean
- Verify input IDs match

## Next Steps

- Read [COMPONENTS.md](COMPONENTS.md) for all available components
- See [ARCHITECTURE.md](ARCHITECTURE.md) to understand internals
- Check [examples/](../examples/) for more examples
- Read [CONTRIBUTING.md](CONTRIBUTING.md) to add features

## Getting Help

- GitHub Issues: Report bugs
- Discord: Chat with community
- Stack Overflow: Tag `streamjs`
- Documentation: [docs/](.)
