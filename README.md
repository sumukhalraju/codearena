# CodeArena

CodeArena is a headless, real-time, one-on-one competitive coding platform. Two players get the same four-round battle, play under a server-owned clock, and leave with a winner and a rating change.

It is the coding counterpart of a Matiks duel: short rounds, a shared opponent, a visible rating, and a path back to the dashboard to play again. It is not a long-form online judge. The round order is fixed by the Phase-1 flowchart:

1. Find the syntax error, by editing code.
2. Predict the output, by choosing an answer.
3. Find the logical error, by choosing an answer.
4. Fix the code, by editing code.

Languages are C, C++, Python, and JavaScript. Difficulties are Easy, Medium, and Hard. A player enters through Quick Match, Create Lobby, or Join Lobby.

The web client and the API are separate Git repositories nested here as submodules. Both are implemented. Free hosting steps are in [docs/18-free-deploy.md](docs/18-free-deploy.md).

| Path | Repository | What it is |
| --- | --- | --- |
| this repo | `codearena` | Product rules, architecture, HTTP and WebSocket contracts, database, deployment |
| `frontend/` | `codearena-frontend` | Next.js client |
| `backend/` | `codearena-backend` | API, match authority, and judge worker |

Nothing in `frontend/` or `backend/` is allowed to invent a rule that contradicts this repository. If a rule needs to change, change it here first and then implement it.

## Read this first

1. [docs/00-start-here.md](docs/00-start-here.md)
2. [docs/01-product.md](docs/01-product.md)
3. [docs/02-decisions.md](docs/02-decisions.md)
4. [docs/04-match-engine.md](docs/04-match-engine.md)
5. The build manual for the repo you are changing: [docs/09-frontend.md](docs/09-frontend.md) or [docs/10-backend.md](docs/10-backend.md)
6. [docs/18-free-deploy.md](docs/18-free-deploy.md) to put the site on Vercel and the API on Render

The full reading order is in [docs/00-start-here.md](docs/00-start-here.md).

## What “production” means here

A production build of CodeArena has all of the following. A demo may land them in the order in [docs/14-delivery.md](docs/14-delivery.md), but the finished system is not missing any of them.

- The server is the only authority for the clock, scores, verdicts, and rating.
- The web app is one client. A later phone or terminal client can play the same match through the same HTTP and WebSocket contracts.
- Untrusted code runs in a single-use container with no network, a read-only root filesystem, a dropped capability set, and a hard timeout.
- Match rows, scores, and rating changes commit in PostgreSQL. Redis holds the queue, presence, and fan-out, and can be rebuilt.
- Quick Match is rated. A private lobby is unrated.
- Login uses an email and a password. Access tokens stay in memory. Refresh tokens are rotated `HttpOnly` cookies.
- The API is stateless and can run as more than one process. The judge is a separate process.
- TLS, structured logs, backups, and a restore drill exist before the service is called production.

## Clone

Teammates need access to all three private repositories. Access to this parent repo does not grant access to the nested ones.

```powershell
git clone --recurse-submodules https://github.com/sumukhalraju/codearena.git
cd codearena
```

If the clone was made without submodules:

```powershell
git submodule update --init --recursive
```

## Run locally

Install Node.js 22, pnpm 9, and Docker Desktop. Start the PostgreSQL and Redis data services from the repository root:

```powershell
docker compose -f deploy/docker-compose.data.yml up -d postgres redis
```

Run the API in one terminal:

```powershell
cd backend
Copy-Item .env.example .env
corepack enable
corepack prepare pnpm@9.15.9 --activate
pnpm install --frozen-lockfile
pnpm sandbox:build
pnpm db:migrate
pnpm dev
```

Run the web client in another terminal:

```powershell
cd frontend
Copy-Item .env.example .env.local
corepack enable
corepack prepare pnpm@9.15.9 --activate
pnpm install --frozen-lockfile
pnpm dev
```

Open `http://localhost:3000`. The API and WebSocket endpoints use `http://localhost:4000`; the readiness endpoint is `/health/ready`. The local API runs the worker in-process and uses CodeArena's isolated Docker judge. `pnpm sandbox:build` builds the four language images. MinIO is optional and can be started separately when testing object storage. More details are in [docs/17-local-dev.md](docs/17-local-dev.md).

Day to day, the parent pins a commit of each child. After a child repository moves forward:

```powershell
git submodule update --remote frontend
git add frontend
git commit -m "Pin frontend to the latest contract implementation"
```

Work that changes a product rule happens on a branch of this repo. Work that implements the client happens on a branch of `codearena-frontend`. Work that implements the server happens on a branch of `codearena-backend`.

## Layout

```text
codearena/
  docs/                     prose specification
  contracts/
    constants.json          numeric rules (wins if prose disagrees on a number)
    schema.sql              PostgreSQL shape
    openapi.yaml            HTTP shape
    problem-pack.example.json
  deploy/                   reference data-plane and environment template
  scripts/                  team admin helpers
  frontend/                 submodule → codearena-frontend
  backend/                  submodule → codearena-backend
  DOC-20261027-WA0002.pptx  original Phase-1 deck
```

## Normative order

When two files disagree, use this order:

1. `contracts/constants.json` for every duration, cap, penalty, and rating number.
2. `contracts/schema.sql` for stored columns and constraints.
3. `contracts/openapi.yaml` for HTTP paths and JSON field names.
4. `docs/07-realtime.md` for WebSocket event names and payloads.
5. `docs/04-match-engine.md` for scoring, winner, forfeit, and void rules.
6. Other docs for everything else.

A pull request that changes a rule updates every artifact that states that rule. Reviewers reject a partial update.

## Team

Phase-1, V Semester, Department of CSE, RNS Institute of Technology, 2026–2027.

- Srujan BM (1RN24CS261)
- Sujan Sagar G (1RN24CS263)
- Sumukha L Raju (1RN24CS266)
- Tejas K Gowda (1RN24CS275)
- Internal guide: Ms. Vinutha A Patil

Invite a GitHub account to all three repositories:

```powershell
./scripts/invite-collaborator.ps1 -Username their-github-login
```

## Deployment status

The frontend and backend applications are implemented. The four language sandbox image definitions live in `backend/sandbox/images` and build locally with `pnpm sandbox:build`. The repository does not yet include production application Dockerfiles or a production Compose stack; the root `docker-compose.yml` is not the supported way to run the current application. The managed-service constraints are in [docs/18-free-deploy.md](docs/18-free-deploy.md).
