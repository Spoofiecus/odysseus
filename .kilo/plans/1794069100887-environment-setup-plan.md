# Odysseus Environment Setup — Implementation Plan

**Repo**: `odysseus-dev/odysseus` (branch `dev`) | **License**: AGPL-3.0-or-later

## Goal
Deploy a working Odysseus instance following the project's documented rules from `CONTRIBUTING.md`, `website/setup.md`, `ci.yml`, and `.env.example`.

## Decision Summary (from CONTRIBUTING.md + user input)
| Decision | Value | Source |
|----------|-------|--------|
| Deployment | Docker Compose (recommended) | CONTRIBUTING.md Setup |
| GPU | CPU-only (default) | No overlay needed |
| Network | Loopback `127.0.0.1:7000` | docker-compose.yml defaults |
| Database | SQLite (default) | `sqlite:///./data/app.db` |
| Extras | Core only | Default image |

## Ordered Task List

### 1. Clone & Configure
- [ ] `git clone https://github.com/odysseus-dev/odysseus.git && cd odysseus`
- [ ] `cp .env.example .env`
- [ ] Verify `.env` has: `AUTH_ENABLED=true`, `LOCALHOST_BYPASS=false`, `APP_BIND=127.0.0.1`, `APP_PORT=7000`

### 2. Deploy (Docker Compose)
- [ ] `docker compose up -d --build`
- [ ] Wait for healthchecks: `docker compose ps` → all services `healthy`/`running`
- [ ] Get admin password: `docker compose logs odysseus | grep -i password`

### 3. Validate
- [ ] UI accessible at `http://localhost:7000`
- [ ] Admin login works
- [ ] Settings → Models / Search / Memory show connected (ChromaDB, SearXNG)

### 4. Post-Boot Security (per SECURITY.md)
- [ ] Review `data/auth.json`: disable open signup, single admin account
- [ ] Confirm non-admin users lack shell/Python/file access by default
- [ ] Keep `.env`, `data/`, `logs/` out of Git

### 5. CI Checks (run locally before any PR)
- [ ] `python -m compileall -q app.py core routes src services scripts tests`
- [ ] `node --check static/app.js static/js/**/*.js`
- [ ] `mkdir -p data && python -m pytest -q`

## GPU Upgrade Path (if needed later)
```bash
# NVIDIA
scripts/check-docker-gpu.sh --install-nvidia-toolkit --enable-nvidia-overlay
# Adds COMPOSE_FILE=docker-compose.yml:docker/gpu.nvidia.yml to .env

# AMD
scripts/check-docker-amd-gpu.sh
# Adds COMPOSE_FILE=docker-compose.yml:docker/gpu.amd.yml + RENDER_GID to .env
```

## Network Exposure Upgrade Path (if needed later)
- LAN/Tailscale: set `APP_BIND=0.0.0.0` in `.env`, recreate container
- Public HTTPS: reverse proxy (Caddy/nginx) → `http://127.0.0.1:7000` with `X-Forwarded-Proto: https`, set `OAUTH_REDIRECT_BASE_URL`, `GOOGLE_OAUTH_REDIRECT_URI`

## Common Pitfalls to Avoid
- UTF-8 BOM in `.env` → re-save as UTF-8 without BOM
- macOS AirPlay on 7000 → use `start-macos.sh` (port 7860) or disable AirPlay
- `chromadb-client` + `chromadb` conflict → `pip uninstall chromadb-client && pip install --force-reinstall chromadb`

## Verification
All items in **Section 4 (Post-Boot Security)** and **Section 3 (Validate)** must pass before considering deployment complete.

## Out of Scope
- LLM backend configuration (done in-app via Settings)
- Optional extras installation (`INSTALL_OPTIONAL=true`)
- PostgreSQL migration
- Windows native deployment