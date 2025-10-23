# StreamJS

> A lightweight Node.js framework for building interactive UIs without writing HTML or React

## What is StreamJS?

StreamJS is a Streamlit-like framework for Node.js that lets developers write simple scripts to create interactive web applications. Write your app logic in JavaScript, and StreamJS handles the UI rendering and user interactions automatically.

## Quick Start

```bash
# Install dependencies
npm install

# Run the example app
node server.mjs

# Open your browser to http://localhost:3000
```

## Example

```javascript
// app.mjs
import { title, text, textInput, button } from './mystream.mjs';

title('Hello StreamJS');
text('Enter your name below:');

const name = textInput('name', 'Your Name');

if (button('greet', 'Say Hello')) {
  text(`Hello, ${name}! 👋`);
}
```

## Features

- 🚀 **Simple API** - Write UIs with function calls, no JSX or templates
- ⚡ **Real-time Updates** - WebSocket-powered reactivity
- 🎯 **Minimal Setup** - No build tools or complex configuration
- 🧩 **Extensible** - Easy to add custom components

## Documentation

- [Project Context](docs/PROJECT_CONTEXT.md) - Vision and goals
- [Architecture](docs/ARCHITECTURE.md) - Technical design
- [Components](docs/COMPONENTS.md) - Available UI components
- [Getting Started](docs/GETTING_STARTED.md) - Developer guide
- [Contributing](docs/CONTRIBUTING.md) - How to contribute

## Project Status

This is an MVP (Minimum Viable Product) focused on:
- ✅ Core component rendering
- ✅ Basic interactivity
- ✅ Single-user mode
- ⏳ Session management (planned)
- ⏳ Multi-user support (planned)

See [ROADMAP.md](docs/ROADMAP.md) for future plans.

## License

MIT
