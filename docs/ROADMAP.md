# Roadmap

## Version 0.1.0 - MVP (Current)

**Goal:** Prove the core concept with minimal features

### Features
- ✅ Basic component set (title, text, input, button, image)
- ✅ Single shared state (no sessions)
- ✅ WebSocket communication
- ✅ Script hot reload
- ✅ Simple caching
- ✅ Vanilla JS client

### Success Criteria
- Developer can build simple app in < 10 minutes
- Real-time updates work reliably
- Code is readable and maintainable

---

## Version 0.2.0 - Session Management

**Goal:** Support multiple concurrent users

### Features
- [ ] Per-user session isolation
- [ ] Session storage (Redis optional)
- [ ] Session timeout and cleanup
- [ ] Multi-tab support for same user
- [ ] Session state persistence

### Technical Changes
- Session middleware
- State keyed by session ID
- WebSocket message routing
- Cookie or token-based sessions

### Migration Path
- Backward compatible
- Single-user mode still works
- Sessions opt-in via config

---

## Version 0.3.0 - Enhanced Components

**Goal:** Richer component library

### New Components
- [ ] `selectBox` - Dropdown selection
- [ ] `multiSelect` - Multi-select
- [ ] `slider` - Range input
- [ ] `checkbox` - Boolean toggle
- [ ] `radio` - Radio group
- [ ] `fileUpload` - File upload
- [ ] `dataTable` - Sortable table
- [ ] `markdown` - Rich markdown
- [ ] `code` - Syntax highlighting

### Component Improvements
- Validation support
- Custom styling props
- Accessibility (ARIA)
- Mobile responsive

---

## Version 0.4.0 - Performance & Scaling

**Goal:** Handle larger apps efficiently

### Features
- [ ] Component diffing (update only changed)
- [ ] Virtual DOM or React integration
- [ ] Partial reruns (memoization)
- [ ] Async component loading
- [ ] Lazy rendering

### Optimizations
- Delta updates instead of full render
- Debounced event handling
- Connection pooling
- Memory leak prevention

---

## Version 0.5.0 - Developer Experience

**Goal:** Make development faster and easier

### Features
- [ ] TypeScript support
- [ ] Hot module replacement
- [ ] Component inspector/devtools
- [ ] Error overlay in browser
- [ ] Auto-save state during dev

### Tooling
- [ ] CLI tool (`npx create-streamjs-app`)
- [ ] Component generator
- [ ] Project templates
- [ ] VS Code extension

---

## Version 0.6.0 - Theming & Styling

**Goal:** Beautiful UIs out of the box

### Features
- [ ] Theme system (dark/light)
- [ ] Custom CSS injection
- [ ] Component style props
- [ ] Pre-built themes
- [ ] Layout components (columns, containers)

### UI Frameworks
- [ ] Tailwind CSS integration
- [ ] Bootstrap option
- [ ] Material Design
- [ ] Custom design system

---

## Version 0.7.0 - Authentication & Security

**Goal:** Production-ready security

### Features
- [ ] Built-in auth providers
- [ ] OAuth integration
- [ ] Role-based access control
- [ ] API key management
- [ ] Rate limiting

### Security
- [ ] Code sandboxing
- [ ] Input sanitization
- [ ] XSS prevention
- [ ] CORS configuration
- [ ] CSP headers

---

## Version 1.0.0 - Production Ready

**Goal:** Stable, documented, production-grade framework

### Requirements
- [ ] Comprehensive test coverage (>80%)
- [ ] Full documentation
- [ ] Example gallery
- [ ] Deployment guides
- [ ] Performance benchmarks

### Infrastructure
- [ ] CI/CD pipeline
- [ ] Automated releases
- [ ] Docker images
- [ ] Kubernetes configs
- [ ] Monitoring integrations

---

## Future Considerations

### React/Vue Frontend
- Optional React renderer for complex UIs
- Component library compatibility
- Next.js/Nuxt integration

### Plugin System
- Custom component plugins
- Middleware plugins
- Storage plugins
- Auth plugins

### Advanced Features
- Real-time collaboration
- Undo/redo
- State time travel
- Version control integration

### Language Bindings
- Python bindings (call from Python)
- Go bindings
- Rust bindings

### Cloud Platform
- Hosted version (StreamJS Cloud)
- One-click deploy
- Collaboration features
- App marketplace

---

## Community Requests

Track feature requests from users:

| Feature | Votes | Status | Target Version |
|---------|-------|--------|----------------|
| Dark mode | 42 | Planned | 0.6.0 |
| File upload | 38 | Planned | 0.3.0 |
| Data tables | 35 | Planned | 0.3.0 |
| TypeScript | 30 | Planned | 0.5.0 |

---

## Breaking Changes Policy

- Major versions (1.0, 2.0) may have breaking changes
- Minor versions (0.x) maintain compatibility when possible
- Deprecation warnings given one version in advance
- Migration guides provided for all breaking changes

---

## Release Cadence

- **MVP (0.1):** Initial release
- **0.2-0.7:** Monthly releases
- **1.0:** When production-ready
- **Post-1.0:** Quarterly major releases

---

## How to Influence Roadmap

1. Open GitHub issue with feature request
2. Join Discord community discussion
3. Contribute pull request
4. Sponsor development

Priority given to:
- Most requested features
- Contributors
- Sponsors
- Security fixes
