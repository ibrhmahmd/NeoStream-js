# StreamJS Documentation Index

## Quick Start
- [README](../README.md) - Project overview and quick start
- [Getting Started](GETTING_STARTED.md) - Your first StreamJS app

## Core Documentation

### Understanding StreamJS
- [Project Context](PROJECT_CONTEXT.md) - Vision, goals, and philosophy
- [Architecture](ARCHITECTURE.md) - How StreamJS works internally
- [Tech Stack](TECH_STACK.md) - Technologies and why we chose them

### Development
- [Components](COMPONENTS.md) - Complete component reference
- [Protocol](PROTOCOL.md) - WebSocket message specification
- [File Structure](FILE_STRUCTURE.md) - Project organization

### Contributing
- [Contributing Guide](CONTRIBUTING.md) - How to contribute
- [Testing](TESTING.md) - Testing strategy and guidelines

## Operations

### Deployment
- [Deployment Guide](DEPLOYMENT.md) - Production deployment
- [Security](SECURITY.md) - Security considerations and best practices

## Planning
- [Roadmap](ROADMAP.md) - Future plans and milestones

---

## Documentation by Role

### For New Users
1. Start with [README](../README.md)
2. Follow [Getting Started](GETTING_STARTED.md)
3. Explore [Components](COMPONENTS.md)
4. Try examples in `/examples`

### For Contributors
1. Read [Project Context](PROJECT_CONTEXT.md)
2. Review [Architecture](ARCHITECTURE.md)
3. Follow [Contributing Guide](CONTRIBUTING.md)
4. Check [Roadmap](ROADMAP.md) for what's needed

### For Operators
1. Review [Security](SECURITY.md) - **Critical!**
2. Follow [Deployment Guide](DEPLOYMENT.md)
3. Set up monitoring and logging

### For Architects
1. Study [Architecture](ARCHITECTURE.md)
2. Review [Tech Stack](TECH_STACK.md)
3. Read [Protocol](PROTOCOL.md)
4. Check [Roadmap](ROADMAP.md) for evolution

---

## By Topic

### Components
- [Component Catalog](COMPONENTS.md)
- [Component Structure](ARCHITECTURE.md#core-components)
- [Adding Components](CONTRIBUTING.md#adding-a-component)

### State Management
- [State Flow](ARCHITECTURE.md#state-management)
- [State Persistence](DEPLOYMENT.md#backup-and-recovery)

### WebSocket
- [Protocol Spec](PROTOCOL.md)
- [Connection Lifecycle](PROTOCOL.md#connection-lifecycle)
- [Message Types](PROTOCOL.md#message-types)

### Performance
- [Performance Considerations](ARCHITECTURE.md#performance-considerations)
- [Optimization](DEPLOYMENT.md#performance-optimization)
- [Load Testing](TESTING.md#performance-testing)

### Security
- [Security Overview](SECURITY.md)
- [Threat Model](SECURITY.md#current-threat-model)
- [Hardening](SECURITY.md#immediate-mitigations)

---

## Quick Reference

### API
```javascript
import { 
  title, text, textInput, 
  numberInput, button, image 
} from './mystream.mjs';
```
See [Components](COMPONENTS.md) for details.

### Running
```bash
npm start              # Production
npm run dev           # Development
npm test              # Tests
```

### Deployment
```bash
docker build -t streamjs .
docker run -p 3000:3000 streamjs
```
See [Deployment Guide](DEPLOYMENT.md) for details.

---

## Need Help?

- **Questions?** Check [Getting Started](GETTING_STARTED.md)
- **Bugs?** See [Contributing Guide](CONTRIBUTING.md#bug-reports)
- **Features?** See [Roadmap](ROADMAP.md)
- **Security?** Read [Security](SECURITY.md)

---

## Document Versions

| Document | Last Updated | Version |
|----------|--------------|---------|
| PROJECT_CONTEXT.md | 2024-10-24 | 1.0 |
| ARCHITECTURE.md | 2024-10-24 | 1.0 |
| COMPONENTS.md | 2024-10-24 | 1.0 |
| PROTOCOL.md | 2024-10-24 | 1.0 |
| TECH_STACK.md | 2024-10-24 | 1.0 |
| FILE_STRUCTURE.md | 2024-10-24 | 1.0 |
| ROADMAP.md | 2024-10-24 | 1.0 |
| GETTING_STARTED.md | 2024-10-24 | 1.0 |
| CONTRIBUTING.md | 2024-10-24 | 1.0 |
| TESTING.md | 2024-10-24 | 1.0 |
| DEPLOYMENT.md | 2024-10-24 | 1.0 |
| SECURITY.md | 2024-10-24 | 1.0 |
