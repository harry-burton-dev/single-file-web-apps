# single-file-web-apps

Trellis: the framework for small team apps that run from a shared folder with no server. This repository is the framework and its example app, nothing else. A standalone HTML app or game gets its own repository.

# Commands

Run from the repo root with Node 22.18 or later.

- `npm run ci`: installs from the lockfile, then typecheck, tests and build. CI runs the same script, so it must pass before a PR.
- `npm run build` and `npm run ci` need a public signing key. For a local check any key will do:
  `export TRELLIS_PUBLIC_KEY="$(npm run --silent keygen | sed -n 's/^TRELLIS_PUBLIC_KEY=//p')"`
- CI also runs `npm run probes`, `npm run check:no-test-key`, `npm run two-users` and `npm run rubric`. Run the ones your change touches.
- `npm run two-users`, `npm run smoke` and three rubric gates need Playwright, which is not a dependency of the project.

# Where work happens

- One branch and one PR per Linear issue (team OUT). Commit and PR titles use `<EPIC> · <OUT-NNN> · <what>`, for example `TR6 · OUT-31 · Quickstart and cold-start run`.
- Claude may squash-merge its own PRs here once CI is green.

# Conventions

- `npm run create` copies this repository to start a new project, so anything added here ships in every created project.
- `app/` imports only from `@trellis/framework`, and no app table or field name appears under `framework/` (`framework/test/boundary.test.js`).
- The user docs are checked by `npm test`: every export needs a heading in `docs/reference/api.md`, every link must resolve, and the code samples are compiled. Change the docs in the same PR as the code.

# Gotchas

- The build fails over the size budgets: bootstrap 50,000 bytes, bundle 500,000, with about 33,000 bytes of bundle headroom left.
