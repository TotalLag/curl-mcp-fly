# Pre-Deployment Checklist

Use this checklist before deploying to production to ensure all requirements are met.

## ✅ Environment Setup

### Node.js Version
- [ ] Node.js 22.x LTS installed
- [ ] Verify: `node --version` shows v22.x.x
- [ ] npm 10.x or higher installed
- [ ] Verify: `npm --version` shows 10.x.x

### Dependencies
- [ ] Run `npm install` successfully
- [ ] `supergateway` is in `dependencies` (not `peerDependencies`)
- [ ] Verify: `npm list supergateway` shows ^3.4.3
- [ ] All npm binaries are accessible
- [ ] Verify: `which supergateway` returns a path

---

## ✅ Docker Configuration

### Dockerfile
- [ ] Uses `node:22-alpine3.23` base image
- [ ] Uses `npm install --omit=dev` (not deprecated `--only=production`)
- [ ] Includes `ENV PATH="/app/node_modules/.bin:$PATH"` after npm install
- [ ] Creates non-root user (nodejs:nodejs)
- [ ] Includes HEALTHCHECK directive
- [ ] Build completes without warnings
- [ ] Verify: `docker build -t test-build .`

### Docker Build Test
- [ ] Image builds successfully
- [ ] Image size is reasonable (<200MB for Alpine)
- [ ] Container starts without errors
- [ ] Health check passes
- [ ] Verify: `docker run --rm -e MCP_COMMAND="echo test" test-build`

---

## ✅ Fly.io Configuration

### fly.toml Structure
- [ ] Uses modern V2 format
- [ ] Includes `[[vm]]` section with size and memory
- [ ] Includes `[http_service]` section
- [ ] Includes `[[services]]` section with `processes = ['web']`
- [ ] No `[env.production]` sections (use CLI secrets instead)
- [ ] Health check path is `/healthz` (matches server.js)
- [ ] Verify: Compare with `fly.example.toml`

### Secrets Configuration
- [ ] `MCP_COMMAND` is set via `flyctl secrets set`
- [ ] `BEARER_TOKEN` is set via `flyctl secrets set`
- [ ] Tool-specific credentials are set (e.g., `GITHUB_TOKEN`)
- [ ] No secrets are hardcoded in fly.toml
- [ ] Verify: `flyctl secrets list`

---

## ✅ Environment Variables

### Required Variables
- [ ] `MCP_COMMAND` is configured
- [ ] Command is valid and tested locally
- [ ] Verify: `eval $MCP_COMMAND --help` works

### Production Security
- [ ] `BEARER_TOKEN` is set for production
- [ ] Token is cryptographically secure (32+ bytes)
- [ ] Generate: `openssl rand -base64 32`
- [ ] Token is stored securely (not in version control)

### Tool-Specific Variables
- [ ] All required credentials for MCP server are set
- [ ] Credentials are valid and tested
- [ ] Credentials have minimal required permissions

---

## ✅ Local Testing

### Basic Functionality
- [ ] Server starts successfully: `npm start`
- [ ] Health endpoint responds: `curl http://localhost:8080/health`
- [ ] Gateway spawns successfully (check logs)
- [ ] MCP server is accessible via gateway

### Authentication
- [ ] Bearer token authentication works (if enabled)
- [ ] Unauthorized requests are rejected (401)
- [ ] Authorized requests succeed (200)

### MCP Protocol
- [ ] SSE endpoint is accessible: `curl http://localhost:8080/sse`
- [ ] MCP tools are listed correctly
- [ ] Tool calls execute successfully
- [ ] Errors are handled gracefully

---

## ✅ Deployment Process

### Pre-Deploy
- [ ] All checklist items above are complete
- [ ] Code is committed to version control
- [ ] No secrets in committed files
- [ ] Verify: `git grep -i "token\|key\|secret" | grep -v ".example"`

### Deploy
- [ ] Deploy with remote builder: `flyctl deploy --remote-only`
- [ ] Deployment completes without errors
- [ ] App status shows "running": `flyctl status`
- [ ] Logs show successful startup: `flyctl logs`

### Post-Deploy
- [ ] Health endpoint returns 200: `curl https://your-app.fly.dev/healthz`
- [ ] Gateway is ready (check logs for "Gateway is ready")
- [ ] MCP server responds to requests
- [ ] Bearer token authentication works
- [ ] Monitor logs for errors: `flyctl logs --follow`

---

## ✅ Security Review

### Secrets Management
- [ ] No secrets in fly.toml
- [ ] No secrets in .env files committed to git
- [ ] All secrets set via `flyctl secrets set`
- [ ] Secrets are rotated regularly (document rotation schedule)

### Access Control
- [ ] Bearer token is required in production
- [ ] Token is shared only with authorized clients
- [ ] HTTPS is enforced (force_https = true in fly.toml)
- [ ] Logs don't expose sensitive data

### Dependencies
- [ ] All dependencies are up to date
- [ ] Verify: `npm outdated`
- [ ] No known vulnerabilities
- [ ] Verify: `npm audit`

---

## ✅ Monitoring Setup

### Health Checks
- [ ] Fly.io health checks are configured
- [ ] Health check interval is appropriate (30s recommended)
- [ ] Grace period allows for startup (10s recommended)

### Logging
- [ ] Structured logging is enabled
- [ ] Log level is appropriate (INFO for production)
- [ ] Debug logging is disabled in production
- [ ] Logs are accessible via `flyctl logs`

### Alerts
- [ ] Set up alerts for deployment failures
- [ ] Set up alerts for health check failures
- [ ] Set up alerts for high error rates
- [ ] Document alert response procedures

---

## ✅ Documentation

### Project Documentation
- [ ] README.md is up to date
- [ ] .env.example has all required variables
- [ ] fly.example.toml matches production structure
- [ ] VERIFICATION.md reflects current implementation

### Deployment Documentation
- [ ] Deployment process is documented
- [ ] Rollback procedure is documented
- [ ] Troubleshooting guide is available
- [ ] Contact information for support is documented

---

## Common Issues and Solutions

### "supergateway: command not found"
**Cause**: npm binaries not in PATH
**Solution**: Ensure Dockerfile includes `ENV PATH="/app/node_modules/.bin:$PATH"`

### "MCP_COMMAND environment variable is required"
**Cause**: MCP_COMMAND not set
**Solution**: Set via `flyctl secrets set MCP_COMMAND="your-command"`

### "BEARER_TOKEN is required in production"
**Cause**: BEARER_TOKEN not set in production environment
**Solution**: Set via `flyctl secrets set BEARER_TOKEN="$(openssl rand -base64 32)"`

### "Gateway startup timeout"
**Cause**: MCP server fails to start or takes too long
**Solution**: Test MCP_COMMAND locally, check logs for errors, verify all required env vars are set

### "processes = ['web'] missing"
**Cause**: Outdated fly.toml format
**Solution**: Update fly.toml to V2 format, add `processes = ['web']` to [[services]] section

---

## Final Verification

Before marking deployment as complete:

- [ ] All checklist items are checked
- [ ] Application is accessible at production URL
- [ ] Health checks are passing
- [ ] Logs show no errors
- [ ] MCP functionality is verified end-to-end
- [ ] Team is notified of deployment
- [ ] Documentation is updated with any deployment-specific notes

---

**Deployment Date**: _________________
**Deployed By**: _________________
**App URL**: _________________
**Notes**: _________________