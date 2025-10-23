# Security Considerations

## ⚠️ Critical Warning

**The MVP is NOT secure for production use with untrusted code.**

Current vulnerabilities:
- Executes arbitrary Node.js code on server
- No sandboxing or isolation
- Shared state between all users
- No authentication or authorization
- No rate limiting
- No input validation

## Current Threat Model

### Acceptable Use Cases
- ✅ Single developer, local machine
- ✅ Internal tools in trusted network
- ✅ Prototypes and demos (non-production)

### Unacceptable Use Cases
- ❌ Public-facing applications
- ❌ Multi-tenant platforms
- ❌ User-submitted scripts
- ❌ Sensitive data handling
- ❌ Production applications

## Security Roadmap

### Phase 1: Basic Hardening (v0.2)
- Input validation
- Rate limiting
- CORS configuration
- CSP headers
- XSS prevention

### Phase 2: Sandboxing (v0.3)
- VM2 or isolated-vm for code execution
- Resource limits (CPU, memory, time)
- Filesystem access restrictions
- Network access restrictions

### Phase 3: Authentication (v0.7)
- User authentication
- Session management
- API key support
- OAuth integration

### Phase 4: Production Ready (v1.0)
- Full code audit
- Penetration testing
- Security monitoring
- Incident response plan

## Immediate Mitigations

If you must deploy the MVP:

### 1. Network Isolation

```bash
# Run on localhost only
HOST=127.0.0.1 node server.mjs

# Use firewall
sudo ufw allow from 10.0.0.0/8 to any port 3000
```

### 2. Reverse Proxy

```nginx
# nginx with rate limiting
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

server {
    location / {
        limit_req zone=api burst=20;
        proxy_pass http://localhost:3000;
    }
}
```

### 3. Basic Authentication

```javascript
// server.mjs
import basicAuth from 'express-basic-auth';

app.use(basicAuth({
  users: { 'admin': process.env.ADMIN_PASSWORD },
  challenge: true
}));
```

### 4. CORS Restrictions

```javascript
import cors from 'cors';

app.use(cors({
  origin: 'https://trusted-domain.com',
  credentials: true
}));
```

## Input Validation

### Server-Side

```javascript
function validateEvent(event) {
  // Validate component_id
  if (!/^[a-zA-Z0-9_-]+$/.test(event.component_id)) {
    throw new Error('Invalid component ID');
  }
  
  // Validate component_type
  const allowedTypes = ['textInput', 'numberInput', 'button'];
  if (!allowedTypes.includes(event.component_type)) {
    throw new Error('Invalid component type');
  }
  
  // Validate value based on type
  if (event.component_type === 'numberInput') {
    if (typeof event.value !== 'number') {
      throw new Error('Invalid number value');
    }
  }
  
  // String length limits
  if (typeof event.value === 'string' && event.value.length > 10000) {
    throw new Error('Value too long');
  }
}
```

### Client-Side

```javascript
// HTML escape to prevent XSS
function escapeHtml(text) {
  const div = document.createElement('div');
  div.textContent = text;
  return div.innerHTML;
}

function renderText(props) {
  const p = document.createElement('p');
  p.textContent = props.content; // Safe - uses textContent
  return p;
}
```

## Rate Limiting

### Express Rate Limit

```javascript
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // Limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP'
});

app.use(limiter);
```

### WebSocket Rate Limit

```javascript
const eventCounts = new Map();

function checkRateLimit(clientId) {
  const now = Date.now();
  const count = eventCounts.get(clientId) || { count: 0, reset: now + 60000 };
  
  if (now > count.reset) {
    count.count = 0;
    count.reset = now + 60000;
  }
  
  count.count++;
  eventCounts.set(clientId, count);
  
  if (count.count > 100) {
    throw new Error('Rate limit exceeded');
  }
}
```

## Content Security Policy

```javascript
import helmet from 'helmet';

app.use(helmet({
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'"],
      imgSrc: ["'self'", "data:", "https:"],
      connectSrc: ["'self'", "ws:", "wss:"]
    }
  }
}));
```

## Code Sandboxing

### VM2 (Isolated Execution)

```javascript
import { VM } from 'vm2';

const vm = new VM({
  timeout: 5000, // 5 second timeout
  sandbox: {
    // Provide safe APIs only
    console: { log: (...args) => logger.info(args) }
  },
  eval: false,
  wasm: false
});

try {
  const result = vm.run(userCode);
} catch (error) {
  // Handle timeout or error
}
```

### Resource Limits

```javascript
// CPU time limit
import { Worker } from 'worker_threads';

const worker = new Worker('./scriptRunner.mjs');
const timeout = setTimeout(() => {
  worker.terminate();
  console.error('Script exceeded time limit');
}, 5000);

worker.on('message', (result) => {
  clearTimeout(timeout);
  // Process result
});
```

### Memory Limit

```javascript
// Start with limited heap
node --max-old-space-size=512 server.mjs
```

## Filesystem Security

### Restrict Access

```javascript
import path from 'path';

function validatePath(filePath) {
  const resolved = path.resolve(filePath);
  const allowed = path.resolve('./allowed-directory');
  
  if (!resolved.startsWith(allowed)) {
    throw new Error('Access denied');
  }
  
  return resolved;
}
```

## Secrets Management

### Never Hardcode

```javascript
// ❌ Bad
const apiKey = 'sk_live_1234567890';

// ✅ Good
const apiKey = process.env.API_KEY;
```

### Use Environment Variables

```bash
# .env (never commit)
API_KEY=sk_live_1234567890
DATABASE_URL=postgresql://user:pass@host/db
```

### Vault Integration (Production)

```javascript
import vault from 'node-vault';

const client = vault({
  endpoint: 'https://vault.example.com',
  token: process.env.VAULT_TOKEN
});

const secrets = await client.read('secret/data/streamjs');
```

## Database Security

### Parameterized Queries

```javascript
// ❌ Bad - SQL injection
const query = `SELECT * FROM users WHERE id = ${userId}`;

// ✅ Good - Parameterized
const query = 'SELECT * FROM users WHERE id = $1';
const result = await db.query(query, [userId]);
```

## Logging and Monitoring

### Security Events

```javascript
function logSecurityEvent(event, details) {
  logger.warn('SECURITY', {
    event,
    details,
    timestamp: Date.now(),
    ip: req.ip,
    userAgent: req.get('user-agent')
  });
}

// Usage
logSecurityEvent('RATE_LIMIT_EXCEEDED', { clientId });
logSecurityEvent('INVALID_INPUT', { component_id });
logSecurityEvent('AUTH_FAILED', { username });
```

### Audit Trail

```javascript
function auditLog(action, user, resource) {
  auditLogger.info({
    action,
    user,
    resource,
    timestamp: Date.now(),
    ip: req.ip
  });
}
```

## HTTPS Only

### Force HTTPS

```javascript
app.use((req, res, next) => {
  if (req.header('x-forwarded-proto') !== 'https' && process.env.NODE_ENV === 'production') {
    res.redirect(`https://${req.header('host')}${req.url}`);
  } else {
    next();
  }
});
```

### Secure Cookies

```javascript
app.use(session({
  secret: process.env.SESSION_SECRET,
  cookie: {
    secure: true, // HTTPS only
    httpOnly: true, // No JS access
    sameSite: 'strict', // CSRF protection
    maxAge: 3600000 // 1 hour
  }
}));
```

## Dependency Security

### Regular Updates

```bash
# Check for vulnerabilities
npm audit

# Fix vulnerabilities
npm audit fix

# Update dependencies
npm update
```

### Lock Files

```bash
# Commit package-lock.json
git add package-lock.json
```

## Security Checklist

### Development
- [ ] No secrets in code
- [ ] Input validation everywhere
- [ ] Error messages don't leak info
- [ ] Logging configured
- [ ] Dependencies up to date

### Deployment
- [ ] HTTPS enabled
- [ ] Firewall configured
- [ ] Rate limiting enabled
- [ ] Monitoring active
- [ ] Backups configured

### Ongoing
- [ ] Regular security updates
- [ ] Log review
- [ ] Incident response plan
- [ ] Security training
- [ ] Third-party audit (v1.0)

## Reporting Security Issues

**Do not open public issues for security vulnerabilities.**

Email: security@streamjs.example.com

Include:
- Description of vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

We will respond within 48 hours.

## Additional Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Node.js Security Best Practices](https://nodejs.org/en/docs/guides/security/)
- [Express Security Best Practices](https://expressjs.com/en/advanced/best-practice-security.html)
- [WebSocket Security](https://datatracker.ietf.org/doc/html/rfc6455#section-10)
