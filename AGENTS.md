# Agent instructions

These instructions apply to work in this repository and its `frontend/` and `backend/` submodules.

## Keep documentation and contracts current

Every code, configuration, infrastructure, or behavior change must include a review of its relevant documentation and information in the same task. Update the affected material before calling the work complete; documentation updates are part of the implementation, not optional follow-up work.

Before editing, identify which of these may be affected:

- Product rules and decisions: `docs/01-product.md`, `docs/02-decisions.md`, `docs/04-match-engine.md`, `contracts/constants.json`.
- HTTP, WebSocket, and persisted data: `contracts/openapi.yaml`, `docs/06-http-api.md`, `docs/07-realtime.md`, `contracts/schema.sql`, `backend/prisma/schema.prisma`, and the vendored `contracts/` copies in both submodules.
- Build, run, and deploy: `README.md`, `docs/09-frontend.md`, `docs/10-backend.md`, `docs/12-infrastructure.md`, `docs/17-local-dev.md`, `docs/18-free-deploy.md`, `deploy/env.example`, `frontend/DEPLOY.md`, `backend/README.md`, and `backend/render.yaml`.
- Delivery and verification: `docs/13-testing.md`, `docs/14-delivery.md`, and relevant child-repository READMEs or scripts.

Update only the files that the change actually affects, but check the related files for stale or contradictory instructions. When a contract or product rule changes, update the parent source of truth first, then synchronize the vendored child copies and implementations. When environment variables, commands, host requirements, secrets, migrations, service boundaries, or deployment behavior change, update the environment examples and deployment instructions as applicable.

Before finishing, summarize which docs/contracts were reviewed and updated. If no documentation change is needed, state which relevant docs were checked and why they remain accurate. Never leave known contradictory deployment or implementation instructions behind.

## Repository and submodule workflow

- The parent repo owns product rules, architecture, shared contracts, and deployment guidance. The frontend and backend submodules own their implementations and repo-specific build instructions.
- If a task changes a child repository, update its parent submodule pointer after the child change is committed. Do not claim the parent includes an unpinned child change.
- Keep generated or vendored contract copies synchronized when their source changes.
- Do not commit secrets, populated environment files, credentials, or user data.

## Keep local and remote branches synchronized

- Before editing a repository, fetch its configured remote and inspect the current branch, upstream branch, and worktree. Preserve any existing uncommitted changes.
- Integrate the latest upstream commits before or as part of the task. Use a fast-forward when possible. If local and remote histories diverged, resolve conflicts by preserving the intent of both sides, then inspect the resulting diff and run the relevant checks.
- After completing the task, commit and push the changes to the corresponding remote branch. For submodules, push the child commit first, then update and push the parent pointer.
- Verify the worktree is clean and the local branch commit matches its upstream remote after pushing. Do not force-push or discard remote changes. If access controls, branch protection, or conflicts prevent a safe push, explain the specific blocker and leave the changes on a pushed review branch when possible.
