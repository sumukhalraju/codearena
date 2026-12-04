# Free deploy

This path is for a class demo without managing a server. The website goes on Vercel. The API goes on Render. Postgres is Neon. Redis is Upstash. Check current provider limits before relying on free plans. This setup is not a production substitute for the isolated Docker judge described in `12-infrastructure.md` and `05-judge-and-sandbox.md`.

## What you get, and what you do not

| Piece | Free host | Limit you will feel |
| --- | --- | --- |
| Next.js client | Vercel | The URL is `*.vercel.app` until you add a domain |
| API + worker in one process | Render web service | Free instances sleep after 15 minutes without inbound traffic; waking can take about a minute |
| PostgreSQL 16 | Neon | Use the **direct** connection string, not the pooler |
| Redis | Upstash | TLS URL (`rediss://`). The free quota is enough for a class demo |
| Code execution | Self-hosted Piston endpoint | Source is sent to that service; this is not the CodeArena Docker sandbox |

Set `SANDBOX_DRIVER=piston` and `PISTON_URL` to a reachable Piston instance you operate or are authorized to use. [Piston's current README](https://github.com/engineer-man/piston#public-api) says the public `https://emkc.org` API requires authorization; this backend client does not send an authorization token, so that URL returns `401 Unauthorized`. Render cannot mount the Docker socket required by this backend's Docker judge. Piston receives submitted source code and does not provide the same isolation as the CodeArena single-use Docker sandbox. Use this path for a demo with that tradeoff understood, not for untrusted production workloads.

`EMBED_WORKER=true` is required for this single Render web service. The API process runs the matcher, delayed timers, and judge jobs. On a production host set `EMBED_WORKER=false` and run `node dist/worker-main.js` as a separate worker process.

### Redis connection requirements

The backend currently uses `REDIS_URL` with its Redis TCP client for matchmaking, realtime fan-out, and BullMQ queues. For Upstash, set this to the database's TLS Redis connection URL (`rediss://...`), not the REST URL. BullMQ requires the Redis protocol connection.

The backend also contains a lazy `getUpstashRedis()` REST-client helper, but the current application has no call sites for it. `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` are therefore not required to deploy the currently pinned backend. If a future code change starts calling this helper, add both values as server-side secrets and update this guide and the environment examples in the same change.

The current lobby and Redis changes do not add a database migration. Lobby state remains in PostgreSQL; Redis/BullMQ handles expiry and match timers. The job service converts generated colon-containing job IDs to BullMQ-compatible IDs, so no provider-side job or Redis setting is needed.

## 1. Neon Postgres

1. Create a project at [neon.tech](https://neon.tech). Pick PostgreSQL 16 if it is offered.
2. Open **Connection details** and choose the **direct** host. The host looks like `ep-something.region.aws.neon.tech`. It must **not** contain `-pooler`.
3. Copy the URI. It already includes `sslmode=require`.
4. That value is `DATABASE_URL`.

Prisma migrations and `pg_advisory_xact_lock` fail through Neon’s transaction-mode pooler. Do not put the pooler URL in `DATABASE_URL`. This schema has no Prisma `directUrl`.

## 2. Upstash Redis

1. Create a database at [upstash.com](https://upstash.com).
2. Copy the **Redis URL** that starts with `rediss://`.
3. That value is `REDIS_URL`.

## 3. Render API

The backend repo is [codearena-backend](https://github.com/sumukhalraju/codearena-backend). `render.yaml` in that repo is a starting point. You can also click through the dashboard.

1. New **Web Service**, connect the `codearena-backend` repository, branch `main`.
2. Runtime **Node**. Plan **Free**.
3. Build command:

```text
corepack enable && corepack prepare pnpm@9.15.9 --activate && pnpm install --frozen-lockfile && pnpm exec prisma migrate deploy && pnpm build
```

4. Start command: `node dist/main.js`
5. Health check path: `/health/live`
6. Environment:

| Key | Value |
| --- | --- |
| `NODE_VERSION` | `22` |
| `DATABASE_URL` | Neon direct URI |
| `REDIS_URL` | Upstash `rediss://` URI |
| `WEB_ORIGIN` | The Vercel URL from step 4, for example `https://codearena.vercel.app`. Commas are allowed if you also use a preview URL |
| `JWT_ACCESS_SECRET` | At least 32 random characters. Generate one and do not commit it |
| `COOKIE_SAMESITE` | `none` |
| `COOKIE_SECURE` | `true` |
| `EMBED_WORKER` | `true` |
| `SANDBOX_DRIVER` | `piston` |
| `PISTON_URL` | Your reachable self-hosted Piston API base URL |
| `SEED_DEMO_PACK` | `true` |
| `MAIL_MODE` | `log` |
| `REQUIRE_EMAIL_VERIFICATION` | `false` |

For the default Vercel and Render hostnames, `COOKIE_SAMESITE=none` and `COOKIE_SECURE=true` are required because the frontend and API are cross-site. With custom HTTPS subdomains under the same registrable domain, they are generally same-site, but remain cross-origin and still need the exact `WEB_ORIGIN` CORS setting. Keep `none` for this guide's default provider domains. `SameSite=Lax` is used for localhost.

Leave `BOOTSTRAP_ADMIN_EMAIL`, `BOOTSTRAP_ADMIN_USERNAME`, and `BOOTSTRAP_ADMIN_PASSWORD` unset unless you want the first empty database to create an admin. They are read only when `users` is empty.

Deploy. The first build runs `prisma migrate deploy`, which creates the tables from `prisma/migrations/0001_init`. On boot, `SEED_DEMO_PACK=true` inserts 48 original problems (4 languages × 3 difficulties × 4 round types) if those slugs are missing. They are not copied from LeetCode or any other judge.

Open `https://<your-service>.onrender.com/health/live`. A cold start can take a minute. `{"ok":true}` means the process is up. `/health/ready` also checks Postgres and Redis.

## 4. Vercel website

The frontend repo is [codearena-frontend](https://github.com/sumukhalraju/codearena-frontend).

1. Import that repository into Vercel. Framework preset: Next.js. Root directory: the repo root.
2. Environment variables, available to Production and Preview:

| Key | Value |
| --- | --- |
| `NEXT_PUBLIC_API_BASE_URL` | `https://<your-service>.onrender.com` (no trailing slash) |
| `NEXT_PUBLIC_WS_BASE_URL` | `wss://<your-service>.onrender.com` |

3. Deploy.
4. Copy the Vercel URL (`https://something.vercel.app`).
5. Put that exact origin into Render’s `WEB_ORIGIN` and redeploy the API. A mismatch is a CORS failure and a rejected refresh cookie.

`next.config.ts` turns on `output: "standalone"` only when `VERCEL` is unset. Do not force standalone on Vercel.

## 5. Play a match

1. Open the Vercel URL and create two accounts (two browsers, or a normal window and a private window).
2. Both choose Quick Match, the same language, and Easy.
3. The first request after a nap wakes Render. Wait for it. The queue then pairs the two players.
4. Sample runs and graded code go to your configured Piston host. If it is unavailable or rejects the request, the verdict is `internal_error` and does not spend the graded quota.

Also check a private lobby end to end: create one account as host, join with a second account, verify the automatic countdown and realtime lobby state, then leave during countdown and confirm the remaining player can wait in the reopened lobby. Lobbies are unrated. The same lobby flow is used for rematch invites.

Password reset links are printed in the Render logs while `MAIL_MODE=log`. Add SMTP variables from `deploy/env.example` when you have a mail provider.

## Other free hosts

- **Railway** can replace Render for the API. Use the same start command, the same env, and a health check on `/health/live`. The free credit is smaller and expires.
- **Fly.io** can run the API container. The Docker sandbox still needs a volume and Docker socket access. Configure a self-hosted Piston endpoint if the host cannot provide that.
- **Koyeb** and **Cyclic** are the same shape as Render: one Node process, `EMBED_WORKER=true`, and a reachable self-hosted Piston endpoint.

## When you outgrow the free tier

Use `deploy/docker-compose.data.yml` as the data half, then:

- `EMBED_WORKER=false`
- `SANDBOX_DRIVER=docker`
- API and `node dist/worker-main.js` as two processes
- For the default Vercel/Render domains, keep `COOKIE_SAMESITE=none` and `COOKIE_SECURE=true`. If both services use HTTPS subdomains of one registrable domain, `SameSite=Lax` can be used for same-site requests, while CORS must still allow the exact frontend origin.

Images for the Docker judge are `codearena-lang-c`, `codearena-lang-cpp`, `codearena-lang-python`, and `codearena-lang-javascript`, with the flags in `docs/05-judge-and-sandbox.md`.

The backend includes four local language Dockerfiles under `backend/sandbox/images`. The repositories still do not contain application Dockerfiles or a production Compose file. The root `docker-compose.yml` references build contexts that do not yet have Dockerfiles. Do not use it as a cloud deployment recipe. Pin and review the sandbox base images, then provide Docker socket access and required volumes before switching a public deployment to `SANDBOX_DRIVER=docker`.

## Deploying code changes

The parent repository pins exact commits of `frontend/` and `backend/`. Vercel and Render deploy the child repositories directly, so pushing only a new parent gitlink does not deploy the child code. For a code change, push the changed child repository first, advance and push its submodule pointer in the parent, and verify that the provider deployed the intended child commit. For a documentation-only change in this parent repository, push the parent commit. Never commit provider secrets or populated `.env` files.

## Local run before you deploy

Postgres and Redis:

```powershell
docker compose -f deploy/docker-compose.data.yml up -d postgres redis
```

API, from `backend/`:

```powershell
Copy-Item .env.example .env
pnpm install
pnpm sandbox:build
pnpm db:migrate
pnpm dev
```

Website, from `frontend/`:

```powershell
Copy-Item .env.example .env.local
pnpm install
pnpm dev
```

`EMBED_WORKER=true` in the backend `.env` is the default, so you do not start a second terminal for the worker. Local judging uses Docker and requires the four images built with `pnpm sandbox:build`. The `piston` driver requires a reachable authorized Piston endpoint.
