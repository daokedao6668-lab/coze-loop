# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

Coze Loop is a developer-oriented platform for AI agent lifecycle management (prompt development, evaluation, observability). It has a **Go backend** (Hertz framework) and a **React/TypeScript frontend** (Rush monorepo with ~50 packages).

### Running the Application

The application runs via Docker Compose. All infrastructure services (MySQL, Redis, ClickHouse, MinIO, RocketMQ, FaaS) plus the app and nginx are orchestrated together.

- **Dev mode** (builds from source, for development): `make compose-up-dev`
- **Release mode** (pre-built images): `make compose-up`
- **Stop**: `make compose-down-dev` / `make compose-down`
- **Stop + remove volumes**: `make compose-down-v-dev` / `make compose-down-v`
- **App URL**: http://localhost:8082
- **API port**: 8888 (also exposed)

See `Makefile` for all available targets.

#### Important: rush purge before Docker build

If you have run `rush install` locally (for frontend lint/test), you **must** run `rush purge` before `make compose-up-dev`. Otherwise the Docker build will fail with a PNPM store path mismatch error because local `common/temp/` artifacts get copied into the container at a different path.

### Test Account

Register via API or the UI login page (registration is open by default):
```bash
curl -X POST http://localhost:8082/api/foundation/v1/users/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@cozeloop.dev","password":"Test123456!","name":"TestUser"}'
```

### Backend Development

- **Language**: Go 1.24+ (go.mod specifies `go 1.24.6`)
- **Framework**: Hertz (CloudWeGo)
- **Lint**: `cd backend && go vet ./...`
- **Tests**: `cd backend && go test -gcflags="all=-N -l" ./...`
- **Dependencies**: `cd backend && go mod download`

### Frontend Development

- **Toolchain**: Rush 5.147.1 + pnpm 8.15.8 (managed by Rush)
- **Node.js**: >= 16.13.0 (22.x works)
- **Install deps**: `rush install --bypass-policy` (use `--bypass-policy` to skip git hooks check in cloud environments)
- **Build all**: `rush build --to @cozeloop/community-base`
- **Lint (cozeloop app)**: `cd frontend/apps/cozeloop && npx eslint ./ --cache --quiet`
- **Tests (cozeloop app)**: `cd frontend/apps/cozeloop && npx vitest --run --passWithNoTests`

### Model Configuration

To use Prompt Playground or LLM-based evaluators, configure at least one model in `release/deployment/docker-compose/conf/model_config.yaml` with a valid API key. Without this, the core UI still works but LLM features will not function.

### Docker-in-Docker Gotchas

The cloud VM runs inside a Firecracker VM. Docker requires:
- `fuse-overlayfs` storage driver (configured in `/etc/docker/daemon.json`)
- `iptables-legacy` (not nftables)
- `sudo dockerd` must be started manually before `make compose-up-dev`
