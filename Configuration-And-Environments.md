# Configuration & Environments

Single reference for how FatturaFacile is built, released and deployed today: environments, branches, pipelines,
images, secrets (names only) and server layout. Keep this page in sync whenever a workflow or the server changes.

> No secret values ever go in this wiki or in the repositories. Secrets live in GitHub (org secrets / Environments)
> or in `.env` files on the server.

---

> The `web-api` repository is now an ASP.NET Core (.NET 11) solution. The deployed environments described on this page still run the legacy PHP backend: backend commands and settings below refer to it unless stated otherwise.

## 🌍 Environments

| Environment | Branch / trigger | Frontend | API | Database |
| :--- | :--- | :--- | :--- | :--- |
| **Production / Demo** | tag `vX.Y.Z` on `main` | https://demo.fatturafacile.eu (GitHub Pages, `production` build, `demoMode`) | https://api.fatturafacile.eu | PostgreSQL `erp_postgres`, kept across deploys (migrations only) |
| **Dev** | every push to `dev` | https://dev.fatturafacile.eu | https://dev-api.fatturafacile.eu (also same-origin under `dev.fatturafacile.eu/api/v1`) | own PostgreSQL `ffdev_postgres`, kept across deploys |
| **Inglorious** (preview) | every push to `main` of `web-frontend-inglorious` | https://inglorious.fatturafacile.eu (Vite build, served by the dev stack) | dev API, same-origin under `/api/v1` | dev database |
| **Local** | any branch | `pnpm start` / `pnpm run start:local` (proxy to `localhost:8000`) | `dotnet run --project src/FatturaFacile.Api` | SQLite or PostgreSQL |

Demo data: the production API runs with `DEMO_RESET_ENABLED=true`, so the scheduler runs `demo:reset` every 30 minutes
(empties storage disks, `migrate:fresh`, full `erp:bootstrap` with demo data). The login page of the demo build is
prefilled with the demo account (`environment.demoMode`). `demo:reset` refuses to run unless the flag is set.

---

## 🌿 Branches & release flow

```mermaid
flowchart LR
    F[feature/* fix/* ci/*] -->|PR, squash| D[dev]
    F -->|PR, squash| M[main]
    D -->|push| DEV[CI → deploy dev.fatturafacile.eu]
    M -->|push| CI[CI only: tests, Sonar, Qodana]
    M -->|tag vX.Y.Z| REL[CI → images → GitHub release → prod deploy after approval]
```

- **`dev`** — integration branch for everyone. Every push runs the full CI and, if green, deploys to the dev environment.
- **`main`** — release branch. A push to `main` runs only the checks; it never deploys by itself.
- **Release** — create a tag `vX.Y.Z` on `main` (e.g. `git tag v0.2.0 && git push origin v0.2.0`, or a GitHub release):
  - **web-api**: CI → build image → push to GHCR and Docker Hub → GitHub release with generated notes → production
    deploy, which **waits for approval** in the GitHub Environment `prod`.
  - **web-frontend**: publishing the GitHub release builds the Docker image (GHCR + Docker Hub), attaches the build
    archives to the release and publishes the demo build to GitHub Pages (no approval gate).
- **Rulesets** — "Protect main" is identical on all 8 repositories: PR required, squash merge only, 1 approval
  (code owner), signed commits, CodeQL results, code coverage ≥ 85%. Admins on the bypass list can merge directly.

---

## ⚙️ Pipelines per repository

### `web-api` (deployed legacy PHP backend)

| Workflow | Trigger | What it does |
| :--- | :--- | :--- |
| `erp-ci.yml` — *Enterprise ERP CI Pipeline* | push / PR on `main`, `dev`; `workflow_call` | Architecture tests + full Pest suite in parallel (4 processes) on PostgreSQL 17 (tmpfs) |
| `sonar.yml` | `workflow_run` after CI on `main` / `dev` | SonarCloud analysis (does not block deploys) |
| `qodana.yml` | `workflow_run` after CI on `main` / `dev` | Qodana static analysis (does not block deploys) |
| `deploy-dev.yml` | push on `dev` | CI (`workflow_call`) → image `ghcr.io/fatturafacile/web-api:dev` + `:sha-<commit>` → SSH deploy of the dev stack |
| `deploy.yml` — *Release & Deploy Production* | tag `v*.*.*` | CI → image `X.Y.Z` + `latest` on GHCR and Docker Hub → GitHub release → production deploy (Environment `prod`) |
| `telegram.yml` | push / PR on `main`, issues | Telegram notifications to the team chat (skipped for Dependabot) |
| `auto-merge.yml` | `pull_request_target` | Dependabot auto-merge |

Production deploy (over SSH, in the app directory on the VPS): pull `app`, `queue_worker`, `scheduler` → stop them
(PostgreSQL keeps running) → wait for PostgreSQL → start `app` → `config:clear`, `cache:clear`,
**`migrate --force`** (never `migrate:fresh` / seeding), `config:cache`, `route:cache`, `view:cache`,
`l5-swagger:generate` → start workers → prune images older than 24 h.

### `web-frontend` (Angular 22, pnpm)

| Workflow | Trigger | What it does |
| :--- | :--- | :--- |
| `ci.yml` | push on `main`, every PR; `workflow_call` | `pnpm run lint`, tests with coverage, `production` build |
| `deploy-dev.yml` | push on `dev` | CI → `pnpm run build --configuration dev` (API same-origin `/api/v1`) → upload to the dev stack (atomic swap of the `fe` directory) |
| `deploy.yml` — *Deploy to Pages & Release Assets* | release published, manual | CI → image `ghcr.io/fatturafacile/web-frontend` + `docker.io/fatturafacile/web` (`X.Y.Z` + `latest`, nginx SPA from `Dockerfile` + `docker/nginx.conf`) → release archives → GitHub Pages (`demo.fatturafacile.eu`) |
| `auto-merge.yml` | `pull_request_target` | Dependabot auto-merge |

### `web-frontend-inglorious` (Inglorious, Vite, pnpm)

| Workflow | Trigger | What it does |
| :--- | :--- | :--- |
| `deploy.yml` | push on `main`, manual | lint, typecheck, tests, `pnpm build` → upload to the dev stack (`~/fatturafacile-dev/inglorious`) |
| `auto-merge.yml` | `pull_request_target` | Dependabot auto-merge |

### Shared (`FatturaFacile` central repository)

Reusable workflows that the other repositories can call: `reusable-telegram.yml`, `reusable-qodana.yml`,
`reusable-dependabot-automerge.yml`.

### Conventions for all workflows

- Third-party actions pinned to a full commit SHA, with the version in a comment.
- `permissions: {}` at the top, then the minimum per job.
- Registry names lowercase (`ghcr.io/${GITHUB_REPOSITORY,,}`), because the organization is `FatturaFacile`.
- Qodana and Telegram jobs skip when `github.actor == 'dependabot[bot]'` (no secrets available there).
- CodeQL default setup enabled on every repository (required by the "Protect main" ruleset).

---

## 📦 Images

| Image | Tags | Built by |
| :--- | :--- | :--- |
| `ghcr.io/fatturafacile/web-api` | `X.Y.Z`, `latest` (production), `dev`, `sha-<commit>` | web-api `deploy.yml` / `deploy-dev.yml` |
| `docker.io/fatturafacile/api` | `X.Y.Z`, `latest` | web-api `deploy.yml` |
| `ghcr.io/fatturafacile/web-frontend` | `X.Y.Z`, `latest` | web-frontend `deploy.yml` |
| `docker.io/fatturafacile/web` | `X.Y.Z`, `latest` | web-frontend `deploy.yml` |

---

## 🔐 Secrets (names only)

| Where | Name | Used for |
| :--- | :--- | :--- |
| Org secrets | `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN` | Push of release images to Docker Hub (access token, Read & Write) |
| Repository secrets | `SONAR_TOKEN`, `QODANA_TOKEN`, `TELEGRAM_TOKEN`, `TELEGRAM_CHAT_ID` | Analysis and notifications |
| Environment `prod` (web-api) | `SERVER_HOST`, `SERVER_USER`, `SERVER_SSH_KEY`, `SERVER_PORT` | Production deploy over SSH. Required reviewers: any one maintainer approves. Deployment tags: `v*.*.*` only |
| Environment `dev` (web-api, web-frontend) | `DEV_SSH_HOST`, `DEV_SSH_USER`, `DEV_SSH_KEY`, `DEV_SSH_KNOWN_HOSTS` | Dev deploy over SSH with a CI-only key. Deployment branch: `dev` only |
| Environment `inglorious` (web-frontend-inglorious) | `DEPLOY_SSH_HOST`, `DEPLOY_SSH_USER`, `DEPLOY_SSH_KEY`, `DEPLOY_SSH_KNOWN_HOSTS` | Deploy over SSH; the key is restricted on the server to `deploy/server-deploy.sh` (replaces the site files only). Deployment branch: `main` only |
| Server `.env` | see `deploy/dev/env.example` (dev) | Application settings (`APP_KEY`, DB password, …) — file mode `600`, never committed |

`GITHUB_TOKEN` is used to push to GHCR and to let the server pull images during a deploy.

---

## 🖥️ Server layout (VPS)

Production and dev run on the same VPS, fully isolated from each other.

| Stack | Containers | Notes |
| :--- | :--- | :--- |
| Production | `erp_app`, `erp_queue_worker`, `erp_scheduler`, `erp_postgres` (16), `erp_redis`, `erp_nginx`, `erp_certbot` | `erp_nginx` is the public edge for every name (ports 80/443) |
| Dev | `ffdev_app`, `ffdev_queue_worker`, `ffdev_scheduler`, `ffdev_postgres`, `ffdev_web` | Own network, volumes and `.env`; only `ffdev_web` joins the production network so that `erp_nginx` can reach it. Defined in web-api `deploy/dev/` |

- **Dev stack**: `compose.yml`, `nginx.conf`, `deploy.sh` are copied from `web-api/deploy/dev/` at every deploy.
  `deploy.sh` runs migrations only; demo data are seeded once, on the first deploy (marker file `.seeded`).
  Manual redeploy: `cd ~/fatturafacile-dev && ./deploy.sh` (optionally `API_TAG=sha-xxxxxxx`).
- Dev uses database drivers for cache, sessions and queue (the image has no `phpredis`).
- **TLS**: Let's Encrypt via `erp_certbot`. The dev certificate covers `dev.fatturafacile.eu` and
  `dev-api.fatturafacile.eu`, a second one covers `inglorious.fatturafacile.eu`; the vhost is `deploy/dev/edge-dev.conf`, installed in the production nginx `conf.d` as `dev.conf`.
- **DNS**: `api`, `dev`, `dev-api`, `inglorious` point to the VPS; `demo` points to GitHub Pages.

---

## ⚠️ Known open points

- `certbot renew` does not reload `erp_nginx`: renewed certificates are picked up only after a manual
  `nginx -s reload`.
- `dev` is not merged back automatically after a release: keep it aligned with `main` when needed.
- The production `queue_worker` runs `queue:work redis`, while the API image has no `phpredis` extension: worth checking.
