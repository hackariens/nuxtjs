# AGENTS.md

Template repo for scaffolding a NuxtJS app. The app itself lives in `apps/`
and is **generated, not committed** (`.gitignore` ignores `/apps`).
`taskfiles/` is a git submodule.

## Setup

- Clone recursively: `git clone --recursive ...` (or
  `git submodule update --init --recursive`).
- `cp .env.example .env` (or `task env:init`); edit values.
- Prereqs: `go-task`, Node (`.nvmrc` = 24), Docker with Swarm enabled,
  and the `lampy` infra (separate clone).

## Commands

- Generate app: `task create:apps` — deletes `apps/`, scaffolds via
  `create-nuxt-app` (TS, no UI/features/modules), then injects
  `vite.server.allowedHosts` into `apps/nuxt.config.ts` using `SERVERNAME`.
- Full launch: `task exec` — pulls images, runs `create:apps`,
  deploys swarm stack, waits for `www`, lists. Requires lampy infra first:
  `cd lampy && task exec` (CI uses lampy 6.1.1; older 4.4.0 used
  `task lampy:exec`).
- Shell in container: `task shell` (`www` service).
- Lint all: `task lint:all` (yml + md + actionlint + docker compose
  config). Ignores `taskfiles/`, `apps/`.
- Single file: `npx yaml-lint <file>`, `npx markdownlint-cli <file>`,
  `actionlint <file>`, `docker compose -f <file> config`.
- Release: `npm run release` (release-it; branch must be `main`; runs
  `task lint:all` before init).
- Git hooks: `task git:hooks:install` (uses `.githooks/`: pre-commit runs
  `task lint:all`, commit-msg enforces Conventional Commits).

## Architecture

- Dev server runs inside `node:26.8` container:
  `npm install && npm run dev --host=0.0.0.0` on port 3000, exposed via
  Traefik at `SERVERNAME` (default `nuxtjs.traefik.me`). Requires
  external docker network `proxylampy` (created by lampy).
- `.nvmrc` (24) vs container image (node 26.8): host Node in CI uses
  `.nvmrc`; app runs on 26.8 in container.
- Cypress e2e (`cypress/e2e/spec.cy.js`) visits `https://${SERVERNAME}`;
  `cypress.config.js` loads `.env` into `config.env`. No npm test script —
  run `npx cypress run` / `npx cypress open`. CI runs via
  `cypress-io/github-action`.
- Branches: `main`, `develop`; CI on both.

## Gotchas

- `task create:apps` does `rm -rf apps` and skips dependency install
  (`--no-install`); the container runs `npm install` on launch — never put
  uncommitted work in `apps/`.
- `taskfiles/` is a submodule; missing it breaks every task.
- Task names are unprefixed: `task exec`, `task shell`, `task ls`,
  `task waiting`, `task remove`, `task getpull-image`.
- `release-it` requires `main` branch.
- `apps/` edits are ephemeral unless encoded in `create:apps`.
