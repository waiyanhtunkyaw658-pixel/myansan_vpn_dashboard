# AGENTS.md

Guidance for AI agents working in this repository.

## Project status

`myansan_vpn_dashboard` is currently a **stub repository**. The only tracked file besides this document is `README.md` (title only). There is no application source, dependency manifest, Docker configuration, or CI workflow yet.

End-to-end development (lint, test, build, run) is **not possible** until application code and tooling are added.

## Intended product (from naming)

A VPN dashboard for monitoring or managing VPN connections/users ("Myansan VPN"). Typical future stack might include a web frontend, API backend, database, and optional VPN control-plane integration — none of this exists in the repo today.

## Available VM tooling

The cloud development VM includes:

| Tool | Notes |
|------|--------|
| Node.js | v22.x via nvm (`node`, `npm`, `pnpm`, `yarn`) |
| Python | 3.12 (`python3`, `pip`) |
| Git | Standard git workflow against `origin` |

Docker is not pre-installed on the VM. Add a `Dockerfile` or `docker-compose.yml` to the repo if containerized services are required.

## When application code is added

Update this section with concrete commands. Until then, use these placeholders:

| Task | Command (TBD) |
|------|----------------|
| Install deps | e.g. `pnpm install` or `pip install -r requirements.txt` |
| Lint | e.g. `pnpm lint` |
| Test | e.g. `pnpm test` |
| Dev server | e.g. `pnpm dev` |

Document required services (database, VPN API, etc.) and ports in `README.md` when they are introduced.

## Cursor Cloud specific instructions

- **No services to start.** There is no backend, frontend, or database in this repository yet.
- **No dependency install step.** The VM update script is a no-op (`true`) until a lockfile or requirements file is committed.
- **Git is the only verified workflow.** Agents can branch, commit, and push; `origin/main` currently contains only the initial commit.
- **Do not assume Docker.** Install Docker in the environment or add devcontainer/Docker docs if the project later requires it.
- After adding `package.json`, `requirements.txt`, or similar, update the VM update script (via `SetupVmEnvironment`) and replace the placeholder table above with real lint/test/dev commands.
