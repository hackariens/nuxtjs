# @hackariens/nuxtjs

![Version](https://img.shields.io/github/v/tag/hackariens/nuxtjs)

Templates for creating a new NuxtJS project.

## Need

Software:

- [task](https://taskfile.dev/)
- [nodejs](https://nodejs.org/) (see `.nvmrc`)
- [lampy](https://github.com/koromerzhin/lampy)

Config:

- docker swarm

Hosts:

- `nuxtjs.traefik.me`

## Download

```sh
git clone --recursive git@github.com:hackariens/nuxtjs.git nuxtjs
cd nuxtjs
```

## Environment

```sh
cp .env.example .env
# or: task env:init
```

Edit `.env` to adjust `STACK`, `SERVERNAME`, etc.

## Create the app

```sh
task create:apps
```

Generates `apps/` (gitignored) from the Nuxt minimal template
(TypeScript) and injects `vite.server.allowedHosts` using `SERVERNAME`.
The step is non-interactive and skips dependency install; the container
installs dependencies on launch.

## Launch

Start the lampy infrastructure first (separate clone):

```sh
cd lampy && task exec
```

Then launch this project:

```sh
task exec
```

This pulls images, creates the app, deploys the swarm stack, waits for
the `www` service, and lists services.

Useful commands:

```sh
task shell      # shell in the www container
task ls         # list stack services
task waiting    # wait for containers to be ready
task remove     # remove the stack
```

The app is served by Traefik at `https://$SERVERNAME`
(default `https://nuxtjs.traefik.me`) on port 3000.

## Lint

```sh
task lint:all
```

Runs YAML, Markdown, actionlint, and `docker compose config`.
Single-file checks:

```sh
npx yaml-lint <file>
npx markdownlint-cli <file>
actionlint <file>
docker compose -f <file> config
```

## Tests

Cypress end-to-end tests visit `https://$SERVERNAME`:

```sh
npx cypress run
# or: npx cypress open
```

`cypress.config.js` loads `.env` into Cypress env. CI runs via
`cypress-io/github-action`.

## Git hooks

```sh
task git:hooks:install
```

Enables `.githooks/` (pre-commit runs `task lint:all`, commit-msg
enforces Conventional Commits).

## Release

```sh
npm run release
```

Uses `release-it` on the `main` branch and runs `task lint:all` before
init.

## Notes

- `apps/` is generated and gitignored; never commit uncommitted work
  there.
- `taskfiles/` is a git submodule; clone with `--recursive`.
- Branches: `main`, `develop`.
