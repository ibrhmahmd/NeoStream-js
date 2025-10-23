# Project Context

## Vision

StreamJS aims to make interactive web application development as simple as writing a script. Inspired by Streamlit (Python), it brings the same developer experience to the Node.js ecosystem.

## The Problem

Building interactive web applications typically requires:
- Learning multiple frameworks (React, Vue, etc.)
- Writing HTML/CSS
- Managing state and reactivity manually
- Setting up build tools and bundlers
- Handling client-server communication

This creates a high barrier to entry for developers who just want to create simple interactive tools, dashboards, or demos.

## The Solution

StreamJS provides a simple API where developers:
1. Write a script using intuitive function calls
2. Run the script with Node.js
3. Get an interactive web UI automatically

The framework handles:
- UI rendering
- State management
- Real-time updates
- Event handling

## Core Philosophy

### Simplicity First
The MVP focuses on the absolute essentials. Complex features are deferred until the core concept is proven.

### Progressive Enhancement
Start with basic HTML/JavaScript, add React/Vue later if needed. Begin with single-user mode, add sessions when necessary.

### Developer Experience
The API should be intuitive and require minimal boilerplate. If a developer can write a function, they can build a UI.

## MVP Constraints

The first iteration intentionally limits scope to validate the concept:

### What's Included
- Node.js runtime (Express + WebSocket)
- Minimal component set (title, text, input, button, image, chart)
- Plain HTML/vanilla JS frontend (no React)
- Single shared state (no per-user sessions)
- Simple `mystream` API

### What's Excluded (For Now)
- Multi-user session isolation
- Authentication/authorization
- Advanced caching strategies
- Component library styling system
- Plugin architecture
- React/Vue integration

## Target Users

1. **Data Scientists** - Build quick dashboards and ML demos
2. **Backend Developers** - Create admin tools without learning frontend frameworks
3. **Prototypers** - Rapidly test ideas and concepts
4. **Educators** - Build interactive teaching tools

## Success Metrics

The MVP is successful if:
1. A developer can create a working interactive app in < 10 minutes
2. The code is readable and maintainable
3. Adding new components is straightforward
4. The architecture supports future enhancements (sessions, auth, etc.)

## Design Principles

1. **Convention over Configuration** - Sensible defaults, minimal setup
2. **Explicit over Implicit** - Clear API, predictable behavior
3. **Incremental Adoption** - Works alongside existing tools
4. **Zero Build Step** - Run directly with Node.js (ESM modules)
