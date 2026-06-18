## 👋 BizMark Platform — Deployment & Infrastructure

Automated deployment account for the **BizMark.ID** ecosystem.

### Repositories

| Repository | Description |
|------------|-------------|
| [bizmark-platform](https://github.com/tanerizawa-dev/bizmark-platform) | Laravel 12 monolith — permit consulting ERP, SEO automation, AI services |
| [hermes-agent](https://github.com/tanerizawa-dev/hermes-agent) | Fork of NousResearch/hermes-agent — WhatsApp AI agent with custom MCP bridge for BizMark |

### Tech Stack

`Laravel` `PHP` `PostgreSQL` `Redis` `Docker` `Coolify` `GitHub Actions` `GHCR`

### Deployment

- Docker images built via GitHub Actions → pushed to `ghcr.io/tanerizawa-dev`
- Deployed to VPS via Coolify API
- Hermes agent runs as Docker container with custom MCP bridge to Laravel backend
- CI pipeline: PHPUnit + Pint + English Content Consistency checks

---

*Part of the [BizMark.ID](https://bizmark.id) platform — mitra strategis legalitas & pengembangan bisnis di Indonesia.*
