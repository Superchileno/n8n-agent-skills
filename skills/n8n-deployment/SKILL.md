---
name: n8n-deployment
description: Deploy, configure, and maintain n8n instances. Use when setting up n8n on Cloud or self-hosted, configuring environment variables, managing databases, scaling, security, licensing, or troubleshooting deployment issues. Covers Docker, Docker Compose, npm, cloud providers, queue mode, task runners, and monitoring.
---
# n8n Deployment & Configuration

Expert guidance for deploying, configuring, and maintaining n8n instances.

---

## Deployment Options

### n8n Cloud (Recommended for Most)
- **Try free**: Start trial → choose plan (Starter/Pro/Enterprise)
- **Admin dashboard**: Manage instance, updates, users
- **Gateway credits**: Run AI models without provider accounts
- **Zero maintenance**: n8n handles infrastructure

### Self-Hosted Options
| Method | Best For | Complexity |
|--------|----------|------------|
| One-line setup | Quick start, testing | Low |
| Docker Compose | Production, scaling | Medium |
| npm | Development, customization | Medium |
| Cloud providers (AWS, Azure, GCP, DigitalOcean) | Enterprise, managed infra | High |

---

## Configuration via Environment Variables

### Core Categories
- **Database** - PostgreSQL, MySQL, SQLite configuration
- **Security** - Encryption keys, SSO, SSL, SSRF protection
- **Executions** - Timeout, retention, queue mode
- **AI** - n8n Assistant, LLM providers
- **Binary data** - Storage modes, external storage (S3, GCS)
- **Logging** - Levels, OpenTelemetry, Grafana
- **License** - Activation, auto-renewal, OEM

### Key Environment Variables
```bash
# Database
DB_TYPE=postgresdb
DB_POSTGRESDB_HOST=localhost
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=secret

# Security
N8N_ENCRYPTION_KEY=your-32-char-key
N8N_SSRF_PROTECTION_ENABLED=true
N8N_BLOCK_ENV_ACCESS_IN_NODE=true

# Scaling
EXECUTIONS_MODE=queue
QUEUE_BULL_REDIS_HOST=redis
N8N_TASK_RUNNERS_ENABLED=true

# AI
N8N_AI_ASSISTANT_ENABLED=true
```

### Configuration Examples
- **Custom encryption key**: `N8N_ENCRYPTION_KEY`
- **Webhook URLs with reverse proxy**: `N8N_WEBHOOK_URL`, `N8N_EDITOR_BASE_URL`
- **External storage**: `N8N_BINARY_DATA_STORAGE=s3`, `S3_BUCKET=my-bucket`
- **Queue mode**: `EXECUTIONS_MODE=queue`, configure Redis
- **Prometheus metrics**: `N8N_METRICS_ENABLED=true`

---

## Docker Compose Production Setup

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=${DB_PASSWORD}
      - N8N_ENCRYPTION_KEY=${ENCRYPTION_KEY}
      - EXECUTIONS_MODE=queue
      - QUEUE_BULL_REDIS_HOST=redis
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - postgres
      - redis
  
  postgres:
    image: postgres:15
    environment:
      - POSTGRES_DB=n8n
      - POSTGRES_USER=n8n
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    volumes:
      - redis_data:/data

volumes:
  n8n_data:
  postgres_data:
  redis_data:
```

---

## Scaling & Performance

### Queue Mode (Required for Production)
```bash
EXECUTIONS_MODE=queue
QUEUE_BULL_REDIS_HOST=redis
QUEUE_BULL_REDIS_PORT=6379
```

### Concurrency Control
```bash
# Limit concurrent executions
N8N_CONCURRENCY_LIMIT=10

# Per-workflow limits
N8N_WORKFLOW_CONCURRENCY_LIMIT=5
```

### Task Runners (n8n 1.0+)
```bash
# Internal runners
N8N_TASK_RUNNERS_ENABLED=true
N8N_TASK_RUNNERS_MODE=internal

# External runners (for isolation)
N8N_TASK_RUNNERS_MODE=external
N8N_TASK_RUNNERS_EXTERNAL_ENDPOINT=http://runner:3001
```

### Binary Data Handling
```bash
# External storage for large files
N8N_BINARY_DATA_STORAGE=s3
S3_BUCKET=n8n-binary-data
S3_REGION=us-east-1

# Or filesystem with custom path
N8N_BINARY_DATA_MODE=filesystem
N8N_BINARY_DATA_BASE_PATH=/data/binary
```

---

## Security Hardening

### SSL/TLS
```bash
# Custom SSL certificates
N8N_SSL_CERT=/path/to/cert.pem
N8N_SSL_KEY=/path/to/key.pem

# Or Let's Encrypt via reverse proxy (nginx/Traefik)
```

### SSO Configuration
```bash
# SAML
N8N_SSO_SAML_ENABLED=true
N8N_SSO_SAML_ENTRY_POINT=https://idp.example.com/sso
N8N_SSO_SAML_CERT=certificate

# OIDC
N8N_SSO_OIDC_ENABLED=true
N8N_SSO_OIDC_ISSUER_URL=https://accounts.google.com
N8N_SSO_OIDC_CLIENT_ID=client-id
N8N_SSO_OIDC_CLIENT_SECRET=client-secret
```

### Security Policies
```bash
# MFA enforcement
N8N_SECURITY_MFA_ENFORCE=true

# Block specific nodes
N8N_BLOCKED_NODES=n8n-nodes-base.executeCommand,n8n-nodes-base.ssh

# Rotate encryption keys
N8N_ENCRYPTION_KEY_ROTATION_ENABLED=true
```

### SSRF Protection
```bash
N8N_SSRF_PROTECTION_ENABLED=true
N8N_SSRF_PROTECTION_ALLOWLIST=10.0.0.0/8,192.168.0.0/16
```

---

## Monitoring & Maintenance

### Logging
```bash
N8N_LOG_LEVEL=info
N8N_LOG_OUTPUT=console,file
N8N_LOG_FILE_LOCATION=/var/log/n8n.log
```

### OpenTelemetry Tracing
```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://jaeger:4318
OTEL_SERVICE_NAME=n8n
OTEL_TRACES_SAMPLER=always_on
```

### Grafana Visualization
- Import n8n dashboard: https://grafana.com/dashboards/19031
- Metrics: execution duration, queue depth, memory, errors

### Updates
```bash
# Check current version
docker exec n8n n8n --version

# Update (Docker Compose)
docker compose pull
docker compose up -d

# Backup before update!
docker exec postgres pg_dump -U n8n n8n > backup.sql
```

---

## License Management

### Activation
```bash
# Via CLI
n8n license:activate --key=YOUR_LICENSE_KEY

# Or environment variable
N8N_LICENSE_KEY=your-license-key
```

### Editions Comparison
| Feature | Community | Registered | Business | Enterprise |
|---------|-----------|------------|----------|------------|
| Users | 1 | Unlimited | Unlimited | Unlimited |
| Projects | 1 | 1 | Multiple | Multiple |
| SSO | ❌ | ❌ | ✅ | ✅ |
| Source Control | ❌ | ❌ | ✅ | ✅ |
| Audit Logs | ❌ | ❌ | ❌ | ✅ |
| OEM | ❌ | ❌ | ❌ | ✅ |

---

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| "Database connection failed" | Check DB_HOST, credentials, network |
| "Encryption key invalid" | Ensure 32-char key, same across replicas |
| "Webhook not accessible" | Check N8N_WEBHOOK_URL, reverse proxy |
| "Out of memory" | Increase container memory, enable queue mode |
| "License not recognized" | Verify key, check internet access for validation |

### Health Checks
```bash
# API health
curl http://localhost:5678/healthz

# Database connectivity
n8n db:check

# License status
n8n license:info
```

---

## OEM Deployment

For embedding n8n in your product:
- Requires OEM agreement
- Use `N8N_CANVAS_ONLY=true` for iframe embedding
- Configure token exchange for SSO
- Manage workflows across tenants via API

---

## Quick Reference Checklist

### Pre-Deployment
- [ ] Choose deployment method (Cloud vs self-hosted)
- [ ] Plan database (PostgreSQL recommended for production)
- [ ] Generate encryption key (`openssl rand -hex 16`)
- [ ] Configure SSL/TLS
- [ ] Plan backup strategy

### Post-Deployment
- [ ] Activate license
- [ ] Configure SSO (if needed)
- [ ] Set up monitoring (Grafana/OpenTelemetry)
- [ ] Configure log rotation
- [ ] Test webhook accessibility
- [ ] Enable queue mode for production
- [ ] Set up automated backups

### Ongoing
- [ ] Monitor disk space (binary data, DB)
- [ ] Review execution logs
- [ ] Apply security updates
- [ ] Rotate encryption keys periodically
- [ ] Review user access

---

## Related Skills

- **n8n-workflow-patterns** - Build workflows on your deployed instance
- **n8n-node-configuration** - Configure nodes after deployment
- **n8n-security** - Advanced security configuration
- **n8n-mcp-integration** - Connect AI agents via MCP

---

## Documentation Links

- Deploy Overview: https://docs.n8n.io/deploy/
- Self-hosted: https://docs.n8n.io/deploy/host-n8n/
- Environment Variables: https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/
- Scaling: https://docs.n8n.io/deploy/host-n8n/configure-n8n/scaling/
- Security: https://docs.n8n.io/deploy/host-n8n/configure-n8n/security/