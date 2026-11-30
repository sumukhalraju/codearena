# Free deploy

This path runs CodeArena without a paid server. The website goes on Vercel. The API goes on Render. Postgres is Neon. Redis is Upstash. All four have a free tier as of 2026. None of them is a substitute for the VPS layout in `12-infrastructure.md` once the judge must use Docker.

## What you get, and what you do not

| Piece | Free host | Limit you will feel |
| --- | --- | --- |
| Next.js client | Vercel | The URL is `*.vercel.app` until you add a domain |
| API + worker in one process | Render web service | Sleeps after about 15 minutes idle. The first request then takes 30–60 seconds |
| PostgreSQL 16 | Neon | Use the **direct** connection string, not the pooler |
| Redis | Upstash | TLS URL (`rediss://`). The free quota is enough for a class demo |
| Code execution | Public Piston at `https://emkc.org` | Weaker isolation than the Docker sandbox. Source is sent to that service |

Set `SANDBOX_DRIVER=piston` on Render. Render cannot mount a Docker socket, so `SANDBOX_DRIVER=docker` will not run there. A later VPS can switch the same build to `docker` and the separate worker process.

`EMBED_WORKER=true` is required on the free tier. Render’s free plan does not keep a second background service awake. The API process runs the matcher, the timers, and the judge. On a VPS set `EMBED_WORKER=false` and run `node dist/worker-main.js` beside the API.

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
| `PISTON_URL` | `https://emkc.org` |
| `SEED_DEMO_PACK` | `true` |
| `MAIL_MODE` | `log` |
| `REQUIRE_EMAIL_VERIFICATION` | `false` |

`COOKIE_SAMESITE=none` and `COOKIE_SECURE=true` are required because the site and the API are different sites. `SameSite=Lax` is correct only for localhost, where both ports are the same site. Without `None`, the refresh cookie is dropped and every reload sends the player back to login.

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
4. Sample runs and graded code go to Piston. A public Piston outage shows up as `internal_error` and does not spend the graded quota.

Password reset links are printed in the Render logs while `MAIL_MODE=log`. Add SMTP variables from `deploy/env.example` when you have a mail provider.

## Other free hosts

- **Railway** can replace Render for the API. Use the same start command, the same env, and a health check on `/health/live`. The free credit is smaller and expires.
- **Fly.io** can run the API container. The Docker sandbox still needs a volume and a privileged socket, which the free allowance does not give you. Keep Piston there too.
- **Koyeb** and **Cyclic** are the same shape as Render: one Node process, `EMBED_WORKER=true`, `SANDBOX_DRIVER=piston`.

## When you outgrow the free tier

Use `deploy/docker-compose.data.yml` as the data half, then:

- `EMBED_WORKER=false`
- `SANDBOX_DRIVER=docker`
- API and `node dist/worker-main.js` as two processes
- `COOKIE_SAMESITE=lax` only if the site and the API share a site (for example `codearena.example` and `api.codearena.example` are **not** the same site; that pair still needs `none`)

Images for the Docker judge are `codearena-lang-c`, `codearena-lang-cpp`, `codearena-lang-python`, and `codearena-lang-javascript`, with the flags in `docs/05-judge-and-sandbox.md`.

## Local run before you deploy

Postgres and Redis:

```powershell
docker compose -f deploy/docker-compose.data.yml up -d
```

API, from `backend/`:

```powershell
Copy-Item .env.example .env
pnpm install
pnpm db:migrate
pnpm dev
```

Website, from `frontend/`:

```powershell
Copy-Item .env.example .env.local
pnpm install
pnpm dev
```

`EMBED_WORKER=true` in the backend `.env` is the default, so you do not start a second terminal for the worker. Docker is not required for judging while `SANDBOX_DRIVER=piston`.
