# Odysseus Environment Setup Plan

**Project**: odysseus-dev/odysseus (Self-hosted AI Workspace)  
**Branch**: `dev` (default, latest changes) — use `main` for curated stable releases  
**License**: AGPL-3.0-or-later

---

## Executive Summary

This plan defines the correct environment setup for the Odysseus project based on the GitHub repository's documented rules, regulations, and best practices from:
- `CONTRIBUTING.md` — contribution guidelines and setup procedures
- `website/setup.md` — comprehensive setup guide
- `.github/workflows/ci.yml` — CI validation requirements
- `README.md` — quick start and project overview
- `Dockerfile` / `docker-compose.yml` — container configuration
- `.env.example` — environment variable reference

---

## 1. Recommended Setup: Docker Compose (Primary)

**Reference**: README.md Quick Start, website/setup.md Docker section, CONTRIBUTING.md Setup

### Prerequisites
- Docker Engine + Docker Compose v2
- Git

### Steps
```bash
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
cp .env.example .env          # optional but recommended
docker compose up -d --build
```

### Validation
- Containers healthy: `docker compose ps`
- Access UI: `http://localhost:7000` (or `APP_PORT` from `.env`)
- Admin password: `docker compose logs odysseus | grep -i password`

### Key Defaults (from docker-compose.yml)
| Variable | Default | Notes |
|----------|---------|-------|
| `APP_BIND` | `127.0.0.1` | Change to `0.0.0.0` only for intentional LAN/reverse-proxy access |
| `APP_PORT` | `7000` | Change if port conflicts (macOS AirPlay often uses 7000) |
| `AUTH_ENABLED` | `true` | **Must remain true** for network-accessible deployments |
| `LOCALHOST_BYPASS` | `false` | Keep false outside local development |
| `DATABASE_URL` | `sqlite:///./data/app.db` | Use PostgreSQL for production via `DATABASE_URL` |
| `SEARXNG_INSTANCE` | `http://searxng:8080` | Internal Docker network |
| `CHROMADB_HOST` | `chromadb` | Internal Docker network |

### Persistence
Volumes created automatically:
- `./data` → `/app/data` (app database, auth, uploads, settings, ChromaDB, etc.)
- `./logs` → `/app/logs`
- Named volumes: `searxng-data`, `chromadb-data`, `ntfy-cache`

---

## 2. Native Development Setup (Linux/macOS)

**Reference**: CONTRIBUTING.md Setup, website/setup.md Native Linux/macOS

### Prerequisites
- Python 3.11+
- `tmux` (required for Cookbook background downloads/serves)
- Git

### Steps
```bash
git clone https://github.com/odysseus-dev/odysseus.git
cd odysseus
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python setup.py
python -m uvicorn app:app --host 127.0.0.1 --port 7000
```

### Key Notes
- `setup.py` creates data directories, initializes DB, creates admin user
- Admin password: printed in terminal (or set `ODYSSEUS_ADMIN_PASSWORD` in `.env`)
- Use `--host 0.0.0.0` only for intentional LAN/reverse-proxy access
- **Windows is not actively tested** — use WSL2 or Docker

### Apple Silicon (M-series) Special Case
**Reference**: website/setup.md Apple Silicon

Docker on macOS **cannot use Metal GPU**. For GPU-accelerated Cookbook:
```bash
./start-macos.sh          # launches at http://127.0.0.1:7860
# or with LAN exposure:
ODYSSEUS_HOST=0.0.0.0 ./start-macos.sh
```
- `start-macos.sh` installs Homebrew deps, creates venv, runs setup, starts uvicorn
- Uses llama.cpp/Ollama for Metal; vLLM/SGLang are CUDA/ROCm-only
- MLX-only models not served by Odysseus

---

## 3. GPU Support (Docker)

**Reference**: website/setup.md Docker GPU overlays, docker/gpu.nvidia.yml, docker/gpu.amd.yml

### NVIDIA
```bash
# Diagnostic (read-only):
scripts/check-docker-gpu.sh

# Install NVIDIA Container Toolkit + enable overlay:
scripts/check-docker-gpu.sh --install-nvidia-toolkit --enable-nvidia-overlay

# Manual .env edit:
COMPOSE_FILE=docker-compose.yml:docker/gpu.nvidia.yml
```
Requires: `nvidia-container-toolkit`, `nvidia-ctk runtime configure --runtime=docker`

### AMD/ROCm
```bash
scripts/check-docker-amd-gpu.sh
# Add reported values to .env:
COMPOSE_FILE=docker-compose.yml:docker/gpu.amd.yml
RENDER_GID=989  # replace with host's render group GID
```

### Verification
```bash
docker compose exec odysseus nvidia-smi -L           # NVIDIA
docker compose exec odysseus sh -lc 'test -e /dev/kfd && test -d /dev/dri && ls -l /dev/kfd /dev/dri/renderD*'  # AMD
```

**Important**: GPU passthrough ≠ CUDA/ROCm userspace. If Cookbook logs show `Unable to find cudart library`, reinstall serve engine via **Cookbook → Dependencies**.

---

## 4. Environment Configuration (.env)

**Reference**: .env.example, website/setup.md Configuration

### Critical Security Variables (never commit real values)
| Variable | Purpose | Default |
|----------|---------|---------|
| `AUTH_ENABLED` | Enable authentication | `true` |
| `LOCALHOST_BYPASS` | Dev-only auth bypass for loopback | `false` |
| `SECURE_COOKIES` | Mark session cookies Secure on HTTPS | derived from request scheme |
| `ODYSSEUS_ADMIN_PASSWORD` | Pre-seed first admin password | generated |
| `OPENAI_API_KEY` | OpenAI API key | — |
| `GOOGLE_OAUTH_CLIENT_ID/SECRET` | Google OAuth for email | — |

### LLM & Search
| Variable | Purpose | Default |
|----------|---------|---------|
| `LLM_HOST` | Primary LLM server | `localhost` |
| `OLLAMA_BASE_URL` | Ollama endpoint (Docker) | `http://host.docker.internal:11434/v1` |
| `SEARXNG_INSTANCE` | SearXNG URL | `http://localhost:8080` (Docker overrides) |
| `EMBEDDING_URL` | Embeddings endpoint | `http://{LLM_HOST}:11434/v1/embeddings` |

### Production Overrides
```bash
APP_BIND=0.0.0.0              # only for LAN/reverse-proxy
APP_PORT=7001                 # if 7000 taken
DATABASE_URL=postgresql://... # external Postgres
COMPANION_BASE_URL=http://<tailscale-ip>:7000  # mobile pairing
ALLOWED_ORIGINS=https://your-domain.com
OAUTH_REDIRECT_BASE_URL=https://your-domain.com  # remote MCP OAuth
```

### Optional Extras (Docker build arg)
```bash
docker compose build --build-arg INSTALL_OPTIONAL=true
docker compose up -d
```
Installs: PyMuPDF (AGPL), faster-whisper, kokoro, ddgs, markitdown

---

## 5. CI Validation Requirements

**Reference**: .github/workflows/ci.yml

Any change must pass these checks locally before PR:

### Python Syntax
```bash
python -m compileall -q app.py core routes src services scripts tests
```

### JavaScript Syntax
```bash
node --check static/app.js static/js/**/*.js
```

### Python Tests (pytest)
```bash
mkdir -p data
python -m pytest -q
```
- Docs-only changes (`.md`, `.github/*.md`) skip pytest automatically in CI
- Test taxonomy markers in `pyproject.toml`: `area_security`, `area_routes`, `area_services`, etc.

---

## 6. Code Conventions & Best Practices

**Reference**: CONTRIBUTING.md Code conventions, CONTRIBUTING.md Style and visual changes

### Filesystem Paths
- **Never** build writable paths from `Path(__file__)...`, hardcode `/app/...`, or use relative `"data/..."`
- Use named constants from `src/constants.py` (e.g., `AUTH_FILE`, `DATA_DIR`, `CHROMA_DIR`)
- If a data file/directory has no constant, add one to `src/constants.py`
- Source tree is read-only in Docker; guard directory creation for graceful degradation

### Internal API URLs
- **Never** hardcode `http://localhost:7000`
- Use `internal_api_base()` from `src.constants` (honors `ODYSSEUS_INTERNAL_BASE` / `APP_PORT`)

### Constants
- Reuse existing constants for ports, limits, model lists
- If a value has no constant and is used >1 place, add to `src/constants.py`

### Visual/UI Changes (MANDATORY for any rendering change)
1. **Run the app locally** and view in browser — type-checks/unit tests insufficient
2. **Attach screenshot or short clip** (mobile too if affected)
3. **Match existing visual language**:
   - Reuse CSS variables (`--red`, `--fg`, `--bg`, `--card`, `--border`, …)
   - Reuse button/input/card/border classes
   - **No Unicode emoji** — use inline SVG (monochrome style from `static/index.html`) or plain text
   - Monospaced font (`Fira Code`) for primary UI text
   - Dark theme default; light-mode through existing theme system
4. **No parallel components** — extend existing widgets

### Commits
- Conventional Commits: `type(scope): summary`
- Types: `fix`, `feat`, `refactor`, `docs`, `test`, `chore`, `ci`
- Short imperative subject; "why" in body when not obvious

---

## 7. Security Requirements

**Reference**: SECURITY.md, website/setup.md Security Notes, CONTRIBUTING.md Security

### Deployment
- `AUTH_ENABLED=true` for any network-accessible deployment
- `LOCALHOST_BYPASS=false` outside local development
- Do not expose directly to public internet without HTTPS + trusted reverse proxy
- Keep `.env`, `data/`, `logs/`, databases, uploads, auth files, API keys out of Git

### Post-Boot Review
- Check `data/auth.json`: disable open signup unless intentional, make only your account admin
- Non-admin users: no shell/Python/file read/write by default
- Admin-only routes: MCP management, API tokens, webhooks, model/cookbook serving, backup/vault, app settings

### Proxy/HTTPS
- Terminate HTTPS at reverse proxy (Caddy, nginx, Traefik, Cloudflare Access, Tailscale)
- Proxy to `http://127.0.0.1:7000` with `X-Forwarded-Proto: https`
- Set `SECURE_COOKIES=true` only if proxy cannot expose scheme
- Set `OAUTH_REDIRECT_BASE_URL=https://your-domain.com` for remote MCP OAuth
- Set `GOOGLE_OAUTH_REDIRECT_URI` explicitly for HTTPS/proxy deployments

---

## 8. Verification Checklist

After setup, verify:

- [ ] `docker compose ps` shows all services healthy (or native uvicorn running)
- [ ] UI accessible at expected URL (`http://localhost:7000` or configured port)
- [ ] Admin login works with generated/set password
- [ ] Settings → Models shows LLM endpoints (configure if needed)
- [ ] Settings → Search shows SearXNG connected
- [ ] Settings → Memory shows ChromaDB connected
- [ ] No errors in `docker compose logs odysseus` (or terminal output)
- [ ] Python syntax check passes: `python -m compileall -q app.py core routes src services scripts tests`
- [ ] JS syntax check passes: `node --check static/app.js static/js/**/*.js`
- [ ] Pytest passes: `python -m pytest -q` (in native venv with `data/` dir)

---

## 9. Common Pitfalls & Fixes

| Issue | Cause | Fix |
|-------|-------|-----|
| `AUTH_ENABLED=false` ignored | UTF-8 BOM in `.env` (Notepad) | Re-save `.env` as UTF-8 without BOM |
| macOS not at `:7000` | AirPlay Receiver holds port 7000 | Use `:7860` (default for `start-macos.sh`) or disable AirPlay |
| Copy buttons fail on HTTP | Browser blocks clipboard API on non-secure origins | Use HTTPS (mkcert + Caddy) or `localhost` |
| ntfy reminders don't reach phone | ntfy binds to loopback | Set `NTFY_BIND` to host/Tailscale IP + `NTFY_BASE_URL` |
| ChromaDB silent fallback | `chromadb-client` + `chromadb` both installed | `pip uninstall chromadb-client && pip install --force-reinstall chromadb` |
| GPU not detected in Docker | Host runtime not configured | Run `scripts/check-docker-gpu.sh` diagnostic |

---

## 10. Rollback / Migration

### Backup
```bash
# All user data in data/ (gitignored)
tar -czf odysseus-backup-$(date +%F).tar.gz data/
```

### Restore
```bash
tar -xzf odysseus-backup-YYYY-MM-DD.tar.gz
docker compose up -d
```

### Upgrade
```bash
git pull
docker compose up -d --build    # or rebuild native venv + pip install -r requirements.txt
```

---

## Open Questions / Decisions Needed

1. **Target deployment**: Docker (recommended) or native? → Affects GPU setup, paths, service management
2. **GPU requirement**: NVIDIA, AMD, or CPU-only? → Determines compose overlay
3. **Network exposure**: Loopback-only (dev), LAN/Tailscale, or public HTTPS? → Determines `APP_BIND`, `SECURE_COOKIES`, `OAUTH_REDIRECT_BASE_URL`, proxy config
4. **Database**: SQLite (default) or PostgreSQL? → Set `DATABASE_URL` for Postgres
5. **Optional extras needed**: PyMuPDF, faster-whisper, kokoro, ddgs, markitdown? → Build with `INSTALL_OPTIONAL=true`
6. **LLM backend**: Ollama (local), vLLM, SGLang, llama.cpp, LM Studio, OpenAI API? → Configure in Settings after boot or pre-seed via `.env`

---

## Plan Exit

This plan is implementation-ready. An implementation-capable agent can execute the setup by following the steps in Sections 1-4 based on the answers to Section 10.