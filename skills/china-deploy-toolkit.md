---
name: docker-wsl-china-deployment
description: Deploy Docker Compose projects from GitHub in WSL under China network conditions — mirror cloning, Docker Desktop WSL integration, compose deployment.
---

# Docker WSL China Deployment

Deploying Docker Compose projects in WSL2 Ubuntu under China's network constraints (GitHub blocked, Docker Hub throttled).

## Prerequisites

Docker Desktop installed on Windows host, with WSL2 integration enabled.

## Workflow

### 1. Ensure Docker Desktop is running

```bash
# Start Docker Desktop from WSL (Windows executable)
'/mnt/c/Program Files/Docker/Docker/Docker Desktop.exe'

# Wait ~15-30 seconds for daemon to initialize
sleep 15

# Verify Docker is available in WSL
docker info --format '{{.ServerVersion}}'
```

Docker Desktop's WSL integration creates `/var/run/docker.sock` and `/usr/bin/docker` in the WSL distro. No separate Docker Engine installation needed.

### 2. Clone the repository (China mirror)

GitHub.com is blocked. Use mirrors:

**Primary: ghproxy.net (git clone)**
```bash
git clone https://ghproxy.net/https://github.com/<org>/<repo>.git
```

**Fallback: wget zip from ghproxy**
```bash
wget -q "https://ghproxy.net/https://github.com/<org>/<repo>/archive/refs/heads/main.zip" -O repo.zip
unzip -q repo.zip
mv <repo>-main /path/to/target
```

**Other mirrors to try (in order):**
- `https://ghproxy.net/https://github.com/...` (git clone or zip)
- `https://gh.llkk.cc/https://github.com/...` (git clone)
- `https://gitclone.com/github.com/...` (git clone)

### 3. Inspect docker-compose.yml

```bash
head -100 docker-compose.yml
```

Check for:
- Required config files mounted as volumes (e.g., `./project/.../config.js:ro`)
- Required scripts (e.g., `./scripts/init.mjs`)
- Docker Hub images (pulled automatically)
- Environment variables that need values

### 4. Start services

```bash
docker compose up -d
```

Monitor progress:

```bash
# Check container status
docker ps -a --format "table {{.Names}}\t{{.Status}}"

# Watch logs if something fails
docker compose logs <service-name>
```

### 5. Verify

```bash
# Health check endpoints
curl http://localhost:8080/_nhealth     # if nginx provides health endpoint
curl http://localhost:<port>            # main web interface

# Check all containers healthy
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"

# Check backend logs for errors
docker logs <server-container> --tail 20
docker logs <ai-container> --tail 10
```

**Browser verification** (for web UIs): Navigate to `http://localhost:8080` and click through main pages to confirm routing, API calls, and JS work. Check browser console for errors. 307 redirect on first load is normal (Next.js login redirect).

### 6. Post-deployment reality check

Most self-hosted Docker Compose projects ship with **placeholder API keys** (`***` or empty strings). The UI and routing will work, but AI generation, OAuth, and third-party integrations require real keys. Check the `environment:` section in `docker-compose.yml` for services that need credentials filled in.

## Pitfalls

- Docker Hub image pulls work through Docker Desktop **without VPN** — Docker Desktop uses its own network stack with better connectivity than raw WSL.
- `ghproxy.net` zip downloads are more reliable than git clone when the repo is large or the connection is unstable.
- Docker Desktop must be started from Windows side. The WSL `docker` CLI is a thin client that talks to the Windows Docker daemon.
- A stale clone directory that can't be read but also can't be removed may indicate a WSL filesystem cache issue. `rm -rf` the directory and retry from a different base path (e.g., `/tmp/` then `mv`).
- Alpine-based images may not include `bash`. The compose file may use `/bin/sh` for entrypoints.
- **`docker compose restart` does NOT pick up env var changes** — use `stop && rm -f && up -d` to recreate the container with new environment variables. Then restart dependent services too.
- **Self-hosted AI apps may have internal credit/points systems** stored in the DB that block features even when API keys are configured. Check MongoDB/PostgreSQL for `score`, `credits`, `balance` fields and manually top up if needed.

## Reference Deployments

- `references/aitoearn.md` — AiToEarn (10-service Compose, MongoDB replica set, RustFS S3, auto-login init)

## Common Docker Compose Patterns

Most Docker Compose projects with health checks follow this startup order:
1. Databases (MongoDB, Redis, PostgreSQL) — start first
2. Storage (MinIO, RustFS) — depend on nothing
3. Init containers — run once after DB is healthy, then exit
4. Backend services — depend on DB + storage healthy
5. Frontend — depends on backend healthy
6. Reverse proxy (nginx) — depends on all services healthy
