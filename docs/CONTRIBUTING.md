# Contributing to StreamJS

Thank you for your interest in contributing! This guide will help you get started.

## Development Setup

### 1. Fork and Clone

```bash
git clone https://github.com/youruser/streamjs.git
cd streamjs
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run in Development Mode

```bash
npm run dev
```

## Project Structure

See [FILE_STRUCTURE.md](FILE_STRUCTURE.md) for detailed layout.

**Key files:**
- `mystream.mjs` - Public API
- `renderer.mjs` - Component renderer
- `server.mjs` - Main server
- `public/client.js` - Browser client

## Adding a Component

### 1. Define API in `mystream.mjs`

```javascript
export function newComponent(id, label, options = {}) {
  const renderer = getCurrentRenderer();
  const state = getCurrentState();
  
  const value = state[id] || options.defaultValue;
  
  renderer.createComponent('newComponent', id, {
    label,
    value,
    ...options
  });
  
  return value;
}
```

### 2. Add Renderer in `public/client.js`

```javascript
function renderComponent(component) {
  switch(component.type) {
    case 'newComponent':
      return createNewComponent(component.props);
    // ...
  }
}

function createNewComponent(props) {
  const div = document.createElement('div');
  div.className = 'new-component';
  
  const label = document.createElement('label');
  label.textContent = props.label;
  
  const element = document.createElement('input');
  element.value = props.value;
  element.addEventListener('change', (e) => {
    sendEvent({
      component_id: props.id,
      component_type: 'newComponent',
      event_type: 'change',
      value: e.target.value
    });
  });
  
  div.appendChild(label);
  div.appendChild(element);
  return div;
}
```

### 3. Add Styles in `public/styles.css`

```css
.new-component {
  margin: 10px 0;
}

.new-component label {
  display: block;
  margin-bottom: 5px;
}
```

### 4. Document in `docs/COMPONENTS.md`

Add component documentation with:
- Purpose
- API signature
- Props
- Example usage
- Return value

### 5. Create Example in `examples/`

```javascript
// examples/new-component-demo.mjs
import { title, newComponent } from '../mystream.mjs';

title('New Component Demo');

const value = newComponent('demo', 'Try it out');
```

### 6. Test Thoroughly

- Test with different values
- Test edge cases
- Test error handling
- Test in different browsers

## Code Style

### JavaScript

```javascript
// Use ESM imports
import { something } from './module.mjs';

// Use const/let, not var
const value = 10;

// Arrow functions for callbacks
items.map(item => item.value);

// Descriptive names
function createTextInput(id, label) { }

// Early returns
if (!value) return null;
```

### Formatting

```bash
# Format code
npm run format

# Lint code
npm run lint
```

### Naming Conventions

- **Files:** camelCase (e.g., `scriptRunner.mjs`)
- **Functions:** camelCase (e.g., `createComponent`)
- **Classes:** PascalCase (e.g., `Renderer`)
- **Constants:** UPPER_CASE (e.g., `MAX_COMPONENTS`)

## Commit Messages

Follow conventional commits:

```
feat: add slider component
fix: resolve input state bug
docs: update architecture diagram
refactor: simplify renderer logic
test: add unit tests for cache
chore: update dependencies
```

## Pull Request Process

### 1. Create Branch

```bash
git checkout -b feature/new-component
```

### 2. Make Changes

- Write code
- Add tests
- Update docs
- Test thoroughly

### 3. Commit

```bash
git add .
git commit -m "feat: add new component"
```

### 4. Push

```bash
git push origin feature/new-component
```

### 5. Open PR

- Describe changes
- Reference issues
- Add screenshots if UI changes
- Request review

### PR Checklist

- [ ] Code follows style guide
- [ ] Tests pass
- [ ] Documentation updated
- [ ] Examples added
- [ ] No breaking changes (or documented)
- [ ] Commit messages follow convention

## Testing

### Manual Testing

```bash
npm start
# Test in browser
```

### Unit Tests (Future)

```bash
npm test
```

### Integration Tests (Future)

```bash
npm run test:integration
```

## Documentation

Update relevant docs:
- `docs/COMPONENTS.md` for new components
- `docs/ARCHITECTURE.md` for architecture changes
- `README.md` for user-facing changes
- `docs/ROADMAP.md` for feature planning

## Bug Reports

### Before Reporting

1. Check existing issues
2. Try latest version
3. Reproduce in clean environment

### Report Template

```markdown
**Description:**
Clear description of the bug

**To Reproduce:**
1. Step one
2. Step two
3. See error

**Expected Behavior:**
What should happen

**Actual Behavior:**
What actually happens

**Environment:**
- Node.js version:
- OS:
- Browser:

**Code Sample:**
```javascript
// Minimal reproduction
```
```

## Feature Requests

### Before Requesting

1. Check roadmap
2. Search existing issues
3. Consider if it fits project scope

### Request Template

```markdown
**Problem:**
What problem does this solve?

**Proposed Solution:**
How would you implement it?

**Alternatives:**
Other approaches considered?

**Use Cases:**
Real-world examples?
```

## Community Guidelines

- Be respectful and inclusive
- Help others learn
- Give constructive feedback
- Credit contributions
- Follow code of conduct

## Getting Help

- **Discord:** Real-time chat
- **GitHub Issues:** Bug reports
- **Discussions:** Feature ideas
- **Stack Overflow:** Usage questions

## Recognition

Contributors are recognized in:
- `CONTRIBUTORS.md`
- Release notes
- Project documentation

## License

By contributing, you agree your contributions will be licensed under the MIT License.
