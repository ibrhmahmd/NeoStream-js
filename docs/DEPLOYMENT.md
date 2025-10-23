# Deployment Guide

## Overview

StreamJS can be deployed to various hosting platforms. This guide covers production deployment.

## ⚠️ Security Warning

**The MVP is NOT production-ready.**

Current limitations:
- No authentication
- No session isolation
- Executes arbitrary code on server
- Single shared state

**Use only for:**
- Personal projects
- Internal tools
- Trusted environments

See [SECURITY.md](SECURITY.md) for hardening steps.

## Local Production Test

```bash
# Set environment
export NODE_ENV=production

# Run server
node server.mjs
```

## Environment Variables

```bash
# Server
PORT=3000
HOST=0.0.0.0
NODE_ENV=production

# WebSocket
WS_PORT=3000

# App
APP_SCRIPT=./app.mjs

# Caching
CACHE_TTL=300
```

## Docker Deployment

### Dockerfile

```dockerfile
FROM node:16-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application
COPY . .

# Expose port
EXPOSE 3000

# Run server
CMD ["node", "server.mjs"]
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  streamjs:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - PORT=3000
    volumes:
      - ./app.mjs:/app/app.mjs
    restart: unless-stopped
```

### Build and Run

```bash
# Build image
docker build -t streamjs .

# Run container
docker run -p 3000:3000 streamjs

# Or with compose
docker-compose up -d
```

## Heroku Deployment

### Procfile

```
web: node server.mjs
```

### Deploy

```bash
# Login to Heroku
heroku login

# Create app
heroku create my-streamjs-app

# Deploy
git push heroku main

# Open app
heroku open
```

## DigitalOcean App Platform

### app.yaml

```yaml
name: streamjs
services:
  - name: web
    github:
      repo: youruser/streamjs
      branch: main
    build_command: npm install
    run_command: node server.mjs
    envs:
      - key: NODE_ENV
        value: production
    http_port: 3000
```

## AWS Elastic Beanstalk

### .ebextensions/nodecommand.config

```yaml
option_settings:
  aws:elasticbeanstalk:container:nodejs:
    NodeCommand: "node server.mjs"
```

### Deploy

```bash
# Install EB CLI
pip install awsebcli

# Initialize
eb init

# Create environment
eb create production

# Deploy
eb deploy
```

## Nginx Reverse Proxy

For running behind nginx:

```nginx
# /etc/nginx/sites-available/streamjs

upstream streamjs {
    server 127.0.0.1:3000;
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://streamjs;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # WebSocket timeouts
        proxy_read_timeout 86400;
    }
}
```

## SSL/HTTPS

### Let's Encrypt with Certbot

```bash
# Install certbot
sudo apt install certbot python3-certbot-nginx

# Get certificate
sudo certbot --nginx -d example.com

# Auto-renewal
sudo certbot renew --dry-run
```

### Update Server for HTTPS

```javascript
// server.mjs
import https from 'https';
import fs from 'fs';

const server = https.createServer({
  key: fs.readFileSync('privkey.pem'),
  cert: fs.readFileSync('fullchain.pem')
}, app);
```

## Process Management

### PM2

```bash
# Install PM2
npm install -g pm2

# Start server
pm2 start server.mjs --name streamjs

# Configure startup
pm2 startup
pm2 save

# Monitor
pm2 monit

# Logs
pm2 logs streamjs

# Restart
pm2 restart streamjs
```

### ecosystem.config.js

```javascript
module.exports = {
  apps: [{
    name: 'streamjs',
    script: './server.mjs',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    },
    error_file: './logs/err.log',
    out_file: './logs/out.log',
    time: true
  }]
};
```

## Monitoring

### Health Check Endpoint

```javascript
// server.mjs
app.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    uptime: process.uptime(),
    timestamp: Date.now()
  });
});
```

### Logging

```javascript
import winston from 'winston';

const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});
```

## Scaling Considerations

### Horizontal Scaling

For multiple instances:

1. **Use Redis for state** - Shared state across instances
2. **Sticky sessions** - Route user to same instance
3. **Load balancer** - Distribute traffic

### Vertical Scaling

- Increase server resources (CPU, RAM)
- Optimize Node.js (--max-old-space-size)
- Profile and optimize hot paths

## Backup and Recovery

### State Backup

```javascript
// Periodic state backup
setInterval(() => {
  const state = renderer.getState();
  fs.writeFileSync('state-backup.json', JSON.stringify(state));
}, 60000); // Every minute
```

### Restore

```javascript
// On startup
if (fs.existsSync('state-backup.json')) {
  const state = JSON.parse(fs.readFileSync('state-backup.json'));
  renderer.setState(state);
}
```

## Performance Optimization

### Enable Compression

```javascript
import compression from 'compression';
app.use(compression());
```

### Caching Headers

```javascript
app.use(express.static('public', {
  maxAge: '1d',
  etag: true
}));
```

### Connection Pooling

For database connections (future):

```javascript
const pool = new Pool({
  max: 20,
  idleTimeoutMillis: 30000
});
```

## Troubleshooting

### Server Won't Start

```bash
# Check port availability
lsof -i :3000

# Check logs
tail -f logs/error.log

# Test manually
node server.mjs
```

### WebSocket Connection Issues

- Check firewall rules
- Verify proxy configuration
- Test with wscat: `wscat -c ws://localhost:3000`

### High Memory Usage

- Monitor with `pm2 monit`
- Check for memory leaks
- Restart periodically if needed

## Checklist

Before deploying:

- [ ] Set NODE_ENV=production
- [ ] Configure environment variables
- [ ] Enable HTTPS
- [ ] Set up monitoring
- [ ] Configure logging
- [ ] Test health checks
- [ ] Set up backups
- [ ] Document rollback process
- [ ] Load test application
- [ ] Review security (see SECURITY.md)
