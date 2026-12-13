# AGENTS.md

A private library for 3D-printable models - upload the STLs and the slicer
project that made them, keep them together, find them later. A SvelteKit SPA
compiled into a single Go binary, with Postgres behind it.

Auth, sessions, and web push come from [`go-home-server`][foundation], imported
as a Go module rather than vendored, so behaviour you cannot find here probably
lives in that dependency. What this repo owns is `internal/library` (models,
files, uploads), the frontend, the embed, and the build.

[foundation]: https://github.com/robert-crandall/go-home-server

This file is the source of truth for working in this repo.
[`README.md`](README.md) is for people running the app;
[`docs/tech-stack.md`](docs/tech-stack.md) records *why* each decision was made
(ADRs D1-D11). Neither is a task list - this is.

## Setup

Needs Go 1.26+, Bun 1.3+, and a Postgres you already run. Node is not required
and is not used (see the bunfig gotcha below).

```sh
make setup        # bun install, ./uploads, .env from .env.example, first frontend build
createdb app      # matches DATABASE_URL in .env.example
```

The two test suites want their own databases, and this repo does not create
them:

```sh
createdb 3d-library_test    # the DB-backed Go tests
```

`UPLOAD_DIR` is **required** - unlike the template this came from, where it was
optional. `make setup` creates `./uploads` and `.env.example` points at it.

## Commands

Most workflows go through the Makefile. All of these were run in this repo; the
times are measured on a warm cache and nothing here is slow.

| Command | What it does | Time |
| --- | --- | --- |
| `make build` | frontend, then `bin/3d-library` | ~3s |
| `make test` | `go test ./...` (builds the frontend first if missing) | ~8s |
| `make check` | `svelte-check` over the frontend | ~3s |
| `cd web && bun run test` | Vitest component and unit tests | ~3s |
| `make spec` | regenerate the API contract - **commit both outputs** | ~3s |
| `make install-mcp` | install the module-named MCP binary into `~/.local/bin` | ~1s |
| `make mcp-token` | mint an MCP token and write its app config | ~1s |
| `make mcp-config` | print the MCP client `mcpServers` JSON | <1s |
| `make dev` | Vite on `:5173` proxying to the Go API on `:8080` | - |
| `go vet ./...` | CI runs this; `make` has no target for it | - |

Narrower forms, which are usually what you want:

```sh
go test ./internal/app/ -run TestSpecIsByteStable   # one Go test
cd web && bun run test src/routes/login/page.test.ts # one frontend test file
```

There is no linter or formatter beyond `go vet` and `svelte-check`. Keep Go
`gofmt`-clean.

## Layout

| Path | What's there |
| --- | --- |
| `cmd/server` | the binary that ships; wiring, config, migrations |
| `cmd/openapi` | spec generator - runs with nil DB pools, on purpose |
| `cmd/mcp` | MCP server, deliberately zero tools |
| `internal/app/routes.go` | **every route is registered here**, by both entry points |
| `internal/library` | models, files, and the upload path - the app's own domain |
| `migrations/` | embedded `.sql`, applied at startup; append, never edit |
| `internal/cicd` | no code - table-tests the shell scripts under `scripts/ci/` |
| `web/src/lib/` | API client, auth store, upload helper, formatting |
| `web/src/lib/components/` | shared Svelte components |
| `web/src/lib/mesh/` | STL and 3MF parsing, camera framing, the three.js scene |
| `web/src/routes/(app)/` | signed-in pages; the auth guard wraps this group |
| `web/src/**/*.test.ts` | Vitest component and unit tests |
| `scripts/ci/` | the decisions `.github/workflows/publish.yml` and `notify.yml` make |

Do not edit, and do not read for intent:

- `docs/openapi.json` and `web/src/lib/api/schema.d.ts` - generated **and**
  committed. Change routes, then run `make spec`. CI fails on any diff.
- `web/build`, `web/.svelte-kit`, `bin/`, `.bin/`, `web/node_modules` - output.

## Conventions

Each of these has a worked example already in the tree. Read the exemplar rather
than inventing a second pattern.

- **Adding a route** - `registerAppState` in `internal/app/routes.go` is the
  full example: `huma.Register` with an explicit `OperationID`, `Errors`, and
  `Security` from `apisec`. `RegisterRoutes` may only *describe* routes; it must
  never query. CI's `spec` job runs it with nil pools and no `DATABASE_URL`, so
  a query during registration panics there. Then `make spec` and commit both
  generated files.
- **Adding a page** - a `+page.svelte` under `web/src/routes/(app)/`, and that
  is the whole procedure. There is no navigation array and no shell component to
  register it with; `(app)` is a `+layout.ts` guard with no `+layout.svelte`
  beside it, so a page in the group inherits a session and nothing else.
- **Auth guards live in a `load`, not a component** -
  `web/src/routes/(app)/+layout.ts`. A component-level guard flashes the page
  before redirecting.
- **API errors are the server's words** - `web/src/lib/api/errors.ts`. There is
  no status-code-to-message table in the frontend and adding one is a
  regression.
- **Colours are named once, in `web/src/app.css`.** The palette is Tailwind v4
  `@theme` variables with a `.dark` block overriding the same names, so markup
  says `bg-surface`, never `bg-white dark:bg-neutral-900`. A `dark:` variant in
  a component means a colour escaped the palette.
- **Uploads do not use the generated API client.** The upload operations
  declare an opaque binary request body so huma streams them instead of
  buffering; `openapi-typescript` renders that as `string`, which the client
  cannot express. `web/src/lib/upload.ts` uses raw `fetch` with `FormData` for
  that reason and no other.
- **Go tests** are stdlib `testing` only - no assertion library - and usually
  table-driven with the table inlined in the `range`. `TestProbeURL` in
  `cmd/server/healthcheck_test.go` is the exemplar; match the shape of the
  nearest existing test rather than importing a new style. Tests here carry a
  comment saying what a weaker version of the test would fail to catch; that is
  a real convention, not decoration.

## Gotchas

These are the things that waste an hour.

- **The frontend must be built before the Go compile.** `web/dist.go` does
  `//go:embed all:build`, so on a clean checkout `go build ./...` fails with
  `pattern all:build: no matching files found`. `make test` and `make build`
  handle the ordering; a bare `go test ./...` after `make clean` does not.
- **`web/bunfig.toml` is load-bearing and fails silently.** `[run] bun = true`
  is what stops `bun run` from honouring vite's `#!/usr/bin/env node` shebang
  and building under Node. Missing, moved, or typo'd, Bun reports no error - it
  just uses Node. CI asserts it explicitly. Do not "tidy" that file.
- **jsdom is pinned to 30.0.1 in `web/`.** With Bun 1.3.14 and Vitest 5.x,
  jsdom `>=30.1.0` (including 31.0.0) fails before any tests run with an
  invalid `EventTarget` receiver because its WebIDL `#impl` private field does
  not cross Bun's `DONT_CONTEXTIFY` VM global proxy. Dependabot ignores
  `>=30.1.0`; recheck `bun run test` before advancing the pin, and do not
  switch to Node.
- **TypeScript is held below 7 in `web/`.** TS7 drops `ts.factory`, which breaks
  both `svelte-check` and `openapi-typescript` (so it takes out `make spec`).
  Dependabot ignores `>=7.0.0`.
- **`TEST_DATABASE_URL` unset means the DB-backed test skips**, so a green
  `make test` can mean "it did not run". To actually run it:
  `TEST_DATABASE_URL=postgres://localhost:5432/3d-library_test?sslmode=disable go test ./internal/app/ -run TestAuthRefusalStrings`
- **`web/src/app.css` holds the palette and nothing else.** D5's rule was "no
  component library", and that still holds: there is no daisyUI, no
  `tailwind.config.js`, and no house style. What this app added on top is an
  `@theme` block naming the design's colours, plus a `.dark` block overriding
  the same names - because two themes with the colours inline in markup means
  every element carries its own `dark:` twin, and one of them eventually gets
  missed. A fork that wants daisyUI back runs `cd web && bun add -d daisyui`
  *and* adds a `@plugin` block - the package is gone from `package.json`, so the
  CSS on its own fails the build. D5 records the two cascade facts that bit us
  when we shipped it.
- **Tailwind's preflight makes an unstyled form control invisible.** It sets
  `border: 0 solid` on `*` and `background-color: transparent` on
  `button, input, select, textarea`, so a class-free `<input>` is a box you
  cannot see. Both screens therefore carry a few *structural* classes: border,
  padding and rounded corners on the controls, plus a max width on `/login`. The
  only two that aren't structural are `text-2xl font-bold` on the home page's
  heading and `font-bold` on `/login`'s selected mode button (the sighted-user
  half of its `aria-pressed`). Nothing picks a colour, a font family or a
  breakpoint. Keep new template markup to that line.
- **Render conditional markup only when it is needed.** Keeping closed or
  collapsed UI in the DOM makes component assertions ambiguous and adds
  accessibility noise.
- `make docker-smoke` needs Docker and takes minutes. It is deliberately not in
  CI. Run it when you touch the Dockerfile, the healthcheck, or the upload wiring.

## Pull requests

CI (`.github/workflows/ci.yml`) runs five jobs and all must pass: `web`
(bunfig assertion, `bun install --frozen-lockfile`, `bun run check`,
`bun run test`, `bun run build`), `go` (`go build`, `go vet`, `go test`),
`spec` (`make spec`, then `git diff --exit-code` on the two generated files),
`integration` (all Go tests against real Postgres), and `docker-build` (a
cache-only image build).

Local preflight - a subset of CI, not an equivalent:

```sh
make build && make check && (cd web && bun run test) && go vet ./... && make test && make spec
```

The Docker build has no cheap local equivalent; `make docker-smoke` is the
heavyweight one, and CI's version only builds.

Tests are required for behaviour changes. Browser tests are deliberately not
used in this template: integration tests cover the real HTTP and database
boundary, Vitest covers rendered components and pure frontend logic, and Go
artifact tests cover the shippable embedded build. Manual use of a running app
is the substitute for browser-only behavior such as viewport interaction.

Commit subjects are imperative and
sentence case with no Conventional Commits prefix ("Close the drawer when the
viewport crosses lg"). The body explains *why*, and says what was measured -
including that the new test was confirmed to fail without the change.
