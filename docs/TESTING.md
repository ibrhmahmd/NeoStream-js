# Testing Strategy

## Overview

StreamJS testing approach covers unit, integration, and end-to-end testing.

## Testing Layers

### 1. Unit Tests

Test individual modules in isolation.

**Target Files:**
- `renderer.mjs`
- `mystream.mjs`
- `scriptRunner.mjs`
- `cache.mjs`

**Example: Renderer Tests**

```javascript
// tests/unit/renderer.test.mjs
import { describe, it, expect, beforeEach } from 'vitest';
import { Renderer } from '../../renderer.mjs';

describe('Renderer', () => {
  let renderer;
  
  beforeEach(() => {
    renderer = new Renderer();
  });
  
  it('creates a component', () => {
    renderer.createComponent('title', null, { text: 'Hello' });
    const components = renderer.getRenderedComponents();
    
    expect(components).toHaveLength(1);
    expect(components[0].type).toBe('title');
    expect(components[0].props.text).toBe('Hello');
  });
  
  it('clears components', () => {
    renderer.createComponent('title', null, { text: 'Hello' });
    renderer.clear();
    
    expect(renderer.getRenderedComponents()).toHaveLength(0);
  });
  
  it('manages state', () => {
    renderer.setState({ name: 'John' });
    renderer.createComponent('textInput', 'name', { value: 'John' });
    
    const state = renderer.getState();
    expect(state.name).toBe('John');
  });
});
```

### 2. Integration Tests

Test multiple modules working together.

**Example: Script Execution**

```javascript
// tests/integration/scriptExecution.test.mjs
import { describe, it, expect } from 'vitest';
import { ScriptRunner } from '../../scriptRunner.mjs';
import { Renderer } from '../../renderer.mjs';

describe('Script Execution', () => {
  it('executes script and produces components', async () => {
    const renderer = new Renderer();
    const runner = new ScriptRunner(renderer);
    
    await runner.run('./tests/fixtures/simple-app.mjs');
    
    const components = renderer.getRenderedComponents();
    expect(components.length).toBeGreaterThan(0);
  });
  
  it('handles script errors gracefully', async () => {
    const renderer = new Renderer();
    const runner = new ScriptRunner(renderer);
    
    const result = await runner.run('./tests/fixtures/error-app.mjs');
    
    expect(result.error).toBeDefined();
    expect(result.error.message).toContain('ReferenceError');
  });
});
```

### 3. End-to-End Tests

Test full user workflows in the browser.

**Example: User Interaction**

```javascript
// tests/e2e/userFlow.test.mjs
import { test, expect } from '@playwright/test';

test('user can interact with form', async ({ page }) => {
  await page.goto('http://localhost:3000');
  
  // Wait for initial render
  await page.waitForSelector('h1');
  
  // Fill input
  await page.fill('input[id="name"]', 'John Doe');
  
  // Click button
  await page.click('button:has-text("Submit")');
  
  // Check result
  await expect(page.locator('text=Hello, John Doe')).toBeVisible();
});

test('real-time updates work', async ({ page }) => {
  await page.goto('http://localhost:3000');
  
  // Type in input
  await page.type('input[id="search"]', 'test');
  
  // Wait for update
  await page.waitForTimeout(100);
  
  // Verify UI updated
  const text = await page.textContent('.result');
  expect(text).toContain('test');
});
```

## Test Configuration

### Vitest (Unit/Integration)

```javascript
// vitest.config.js
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    environment: 'node',
    coverage: {
      reporter: ['text', 'html'],
      exclude: ['tests/', 'examples/']
    }
  }
});
```

### Playwright (E2E)

```javascript
// playwright.config.js
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  use: {
    baseURL: 'http://localhost:3000',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure'
  },
  webServer: {
    command: 'node server.mjs',
    port: 3000,
    reuseExistingServer: true
  }
});
```

## Manual Testing Checklist

### Component Rendering
- [ ] Title displays correctly
- [ ] Text displays correctly
- [ ] Text input accepts input
- [ ] Button is clickable
- [ ] Image loads and displays
- [ ] Chart renders (if implemented)

### User Interactions
- [ ] Typing in input updates state
- [ ] Button click triggers rerun
- [ ] Multiple inputs work independently
- [ ] Form submission works

### WebSocket
- [ ] Initial connection established
- [ ] Messages sent on interaction
- [ ] UI updates on message received
- [ ] Reconnection works after disconnect

### Error Handling
- [ ] Script errors displayed
- [ ] Network errors handled
- [ ] Invalid input handled
- [ ] Missing component graceful

### Performance
- [ ] Initial load < 1 second
- [ ] Interaction response < 100ms
- [ ] No memory leaks
- [ ] Multiple reruns stable

### Browser Compatibility
- [ ] Chrome
- [ ] Firefox
- [ ] Safari
- [ ] Edge

## Coverage Goals

- **Unit Tests:** > 80%
- **Integration Tests:** Key workflows covered
- **E2E Tests:** Critical user paths

## Running Tests

```bash
# All tests
npm test

# Unit tests only
npm run test:unit

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e

# Watch mode
npm run test:watch

# Coverage report
npm run test:coverage
```

## Test Fixtures

```
tests/
├── fixtures/
│   ├── simple-app.mjs      # Basic app
│   ├── error-app.mjs       # App with errors
│   ├── form-app.mjs        # Form example
│   └── complex-app.mjs     # Complex state
└── mocks/
    ├── websocket.js        # WebSocket mock
    └── renderer.js         # Renderer mock
```

## Continuous Integration

```yaml
# .github/workflows/test.yml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 16
      - run: npm install
      - run: npm test
      - run: npm run test:e2e
```

## Performance Testing

### Load Testing

```javascript
// tests/performance/load.test.mjs
import { describe, it } from 'vitest';
import WebSocket from 'ws';

describe('Load Tests', () => {
  it('handles 100 concurrent connections', async () => {
    const connections = [];
    
    for (let i = 0; i < 100; i++) {
      const ws = new WebSocket('ws://localhost:3000');
      connections.push(ws);
    }
    
    // Wait and verify
    await new Promise(resolve => setTimeout(resolve, 5000));
    
    connections.forEach(ws => ws.close());
  });
});
```

### Memory Testing

```javascript
// Check for memory leaks
it('does not leak memory on reruns', async () => {
  const initialMemory = process.memoryUsage().heapUsed;
  
  for (let i = 0; i < 1000; i++) {
    await runner.run('./app.mjs');
    renderer.clear();
  }
  
  global.gc(); // Force garbage collection
  const finalMemory = process.memoryUsage().heapUsed;
  
  expect(finalMemory - initialMemory).toBeLessThan(10 * 1024 * 1024); // 10MB
});
```

## Debugging Tests

```bash
# Debug with Node inspector
node --inspect-brk node_modules/.bin/vitest run

# Debug Playwright
PWDEBUG=1 npm run test:e2e

# Verbose output
npm test -- --reporter=verbose
```

## Future Testing Improvements

- Visual regression testing
- Accessibility testing
- Security testing
- Cross-browser automated tests
- Performance benchmarking
