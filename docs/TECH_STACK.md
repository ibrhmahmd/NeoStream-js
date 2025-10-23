# Technology Stack

## Overview

StreamJS MVP uses a minimal technology stack focused on simplicity and fast development.

## Core Technologies

### Runtime
- **Node.js** (>= 16.0.0)
  - ESM modules (`.mjs`)
  - Native WebSocket support
  - No transpilation needed

### Server Framework
- **Express.js** (~4.18.0)
  - Static file serving
  - Minimal middleware
  - Lightweight HTTP server

### Real-time Communication
- **ws** (~8.0.0) or **socket.io** (~4.5.0)
  - WebSocket server
  - Event-based messaging
  - Automatic reconnection (socket.io)

**Recommendation:** Start with `ws` for simplicity, migrate to `socket.io` if advanced features needed.

### Frontend
- **Vanilla JavaScript**
  - No framework dependencies
  - Native WebSocket API
  - Direct DOM manipulation

- **Plain HTML/CSS**
  - No build step
  - Simple styling
  - Fast loading

## Optional Dependencies

### Caching
- **node-cache** (~5.1.0) or **lru-cache** (~7.0.0)
  - In-memory caching
  - TTL support
  - Simple API

### Development Tools
- **nodemon** (~2.0.0)
  - Auto-restart on file changes
  - Dev-only dependency

- **prettier** (~2.8.0)
  - Code formatting
  - Consistent style

- **eslint** (~8.0.0)
  - Code linting
  - Error detection

## Why These Choices?

### Node.js ESM
- ✅ Native module system
- ✅ No build step required
- ✅ Clean imports/exports
- ✅ Future-proof

### Express
- ✅ Minimal and unopinionated
- ✅ Large ecosystem
- ✅ Easy to understand
- ✅ Production-ready

### Vanilla JS (No React)
- ✅ Zero dependencies
- ✅ Fast initial load
- ✅ Simple debugging
- ✅ Can add React later

### WebSocket
- ✅ Real-time bidirectional
- ✅ Low latency
- ✅ Native browser support
- ✅ Efficient protocol

## Future Considerations

### Frontend Framework (Post-MVP)
- React for complex UIs
- Vue for progressive enhancement
- Svelte for minimal bundle

### Build Tools (If Needed)
- esbuild for fast builds
- Vite for development
- Rollup for production

### Database (Multi-user)
- Redis for session storage
- SQLite for simple persistence
- PostgreSQL for production

## Package.json Example

```json
{
  "name": "streamjs",
  "version": "0.1.0",
  "type": "module",
  "dependencies": {
    "express": "^4.18.0",
    "ws": "^8.0.0",
    "node-cache": "^5.1.0"
  },
  "devDependencies": {
    "nodemon": "^2.0.0",
    "prettier": "^2.8.0",
    "eslint": "^8.0.0"
  }
}
```

## Browser Support

- Chrome/Edge 90+
- Firefox 90+
- Safari 14+
- WebSocket API required
