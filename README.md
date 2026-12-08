# full-stack-rubric

`full-stack-rubric` is a private Nuxt 4 documentation site (`package.json` name `nuxt-ui-template-docs`)
started from the Nuxt UI docs template and repurposed as a full-stack interview-preparation workbook:
the content tree carries a "Cracking the Qualia Interview" cookbook (`content/cookbook/index.md`), the
source interview brief (`RUBRIC.md`), a project plan (`PRD.md`), and a typing-tutor page that renders a
plain `<textarea>` (`app/pages/typing.vue`). Monaco Editor is a dependency (`monaco-editor`,
`nuxt-monaco-editor`) used only by `app/components/TypingMonacoEditor.vue`, which no page imports.
Alongside the site sits a BDD test suite under `tests/` (`vitest` with `@amiceli/vitest-cucumber`,
Gherkin features in `tests/features/`) and a vendored copy of the `nuxt-bdd-testing` library under
`vendors/nuxt-bdd/`. `FORWARD_DEPLOYMENT.md` places the repository in the author's Forward Deployment
portfolio and states that the existing README remains authoritative.

## What is in the tree

| Path | Role (from the files at the tip) |
| --- | --- |
| `app/` | Nuxt application: `app.vue`, `error.vue`, `layouts/docs.vue`, catch-all `[...slug].vue`, `typing.vue`, components, composables, utils |
| `content/` | Nuxt Content pages: `index.md` landing page, `1.getting-started/`, `2.essentials/`, `cookbook/` (11 cookbook sections) |
| `content.config.js` | Two page collections: `landing` (from `index.md`) and `docs` (everything else) |
| `server/routes/raw/[...slug].md.get.js` | Nitro route that returns a docs page as raw markdown |
| `nuxt.config.js` | Modules: `@nuxt/eslint`, `@nuxt/image`, `@nuxt/ui`, `@nuxt/content`, nuxt-og-image, nuxt-llms, nuxt-mcp, nuxt-monaco-editor |
| `tests/` | Test suite: unit, integration, e2e, performance, BDD features and step definitions, `tests/framework/` helpers |
| `vendors/nuxt-bdd/` | A copy of the `nuxt-bdd-testing` 1.0.0 package source, docs, examples and tests (`vendors/nuxt-bdd/package.json`) |
| `docs/` | Design notes: framework architecture, migration strategy, config system, BDD validation summaries |
| `scripts/migrate-framework-imports.sh` | Migration helper behind the `migrate:framework` and `migrate:dry-run` scripts |
| `.claude/`, `.claude-flow/`, `.hive-mind/`, `memory/` | Claude Code agent, command and memory configuration (claude-flow) |
| `RUBRIC.md`, `PRD.md`, `FORWARD_DEPLOYMENT.md` | Interview brief, project plan, portfolio context |

## Getting started

Requirements come from the CI workflow (`.github/workflows/ci.yml`): pnpm and Node 22. From the repository
root run `pnpm install` (the `postinstall` script runs `nuxt prepare`), then `pnpm dev` for the development
server on `http://localhost:3000`. Use `pnpm build` for a production build, `pnpm generate` for static
generation and `pnpm preview` to preview the production build locally.

`.npmrc` sets `shamefully-hoist=true`; `package.json` allows the `better-sqlite3` build script and ignores
the `vue-demi` build script under `pnpm.onlyBuiltDependencies` / `ignoredBuiltDependencies`.

## Scripts (from `package.json` at the tip)

| Script | Command |
| --- | --- |
| `dev` | `nuxt dev` |
| `build` | `nuxt build` |
| `generate` | `nuxt generate` |
| `preview` | `nuxt preview` |
| `postinstall` | `nuxt prepare` |
| `lint` | `eslint .` |
| `test` | `vitest` |
| `test:bdd` | `vitest` over `tests/**/*.steps.js` |
| `test:watch` | `vitest` in watch mode |
| `test:coverage` | `vitest` with `--coverage` |
| `test:migration` | `vitest` over `tests/migration-validation.test.js` |
| `migrate:framework` | `./scripts/migrate-framework-imports.sh` |
| `migrate:dry-run` | `./scripts/migrate-framework-imports.sh --dry-run` |

The root `vitest.config.js` uses the `jsdom` environment, setup files under `tests/setup/`, and includes
`tests/**/*.test.js`, `tests/**/*.spec.js` and `tests/**/*.steps.js`. CI runs `pnpm install`, `pnpm run lint`
and `pnpm run typecheck` on every push; at this tip `package.json` has no `typecheck` script.

## Content notes

- The landing page (`content/index.md`) and the pages under `content/1.getting-started/` and
  `content/2.essentials/` still carry the upstream Nuxt UI docs template text and links to
  `github:nuxt-ui-templates/docs`; the owner's own material lives in `content/cookbook/`.
- `tests/README.md` lists its test files with a `.ts` extension; at this tip the files under `tests/` are
  not `.ts` (`git ls-tree -r --name-only <tip> -- tests/` shows 94 `.js` files, 29 `.feature` files and
  no `.ts` files).
- The former README (the template's "Nuxt Docs Template", unchanged since the initial commit
  `f61a679`) told readers to run `npx nuxi init -t github:nuxt-ui-templates/docs`; that scaffolds a new
  upstream template project and is not a step for working on this repository.

## Repository status

All facts below are read from the remote tip `6cf98994de` (`T` in the commands), not from a local checkout.

| Field | Value | How it was derived |
| --- | --- | --- |
| As-of commit | `6cf98994de` | `git -C /Users/sac/full-stack-rubric rev-parse --verify '6cf98994de1fab7a23c05ad6416c37a8c8d4dcaf^{commit}'` |
| Branch | `main` (remote `https://github.com/seanchatmangpt/full-stack-rubric.git`) | task brief; tip verified by the command above |
| Files at tip | 623 | `git -C /Users/sac/full-stack-rubric ls-tree -r --name-only $T \| wc -l` |
| Primary language | JavaScript: 54,605 lines (52,792 `.js` + 1,813 `.vue`) against 52,950 `.md` lines under the same exclusion filter (95,421 `.md` lines tree-wide, 36,668 of them under `.claude/`) | JS/Vue: `git -C /Users/sac/full-stack-rubric ls-tree -r --name-only $T \| grep -E '\.(js\|vue)$' \| grep -vE '^(\.claude/\|\.claude-flow/\|\.hive-mind/\|\.swarm/\|memory/\|vendors/)' \| while read -r f; do git show "$T:$f"; done \| wc -l`; Markdown: same command with `grep -E '\.md$'`; tree-wide and `.claude/` figures: same command without the `grep -vE` filter, with and without `grep -E '^\.claude/'` |
| Active source lines | 54,605 (`.js` + `.vue`, excluding `vendors/`, `.claude/`, `.claude-flow/`, `.hive-mind/`, `.swarm/`, `memory/`) | same JS/Vue command as the row above; `.js` alone: 52,792, `.vue` alone: 1,813 |
| Last commit date | 2026-08-23T16:13:01-07:00 ("docs: document Forward Deployment portfolio context") | `git -C /Users/sac/full-stack-rubric log -1 --format=%cI $T` |
| Status word | dormant | last commit is 107 days before 2026-12-08, inside the 30-365 day window |
| Status evidence | Code has not moved since 2025-09-07: the last commit touching `app/`, `tests/`, `vendors/` or `package.json` is 2025-09-07T21:55:21-07:00, and `README.md` since 2025-09-05T20:03:23-07:00. The two 2026 commits (`093e112`, `6cf9899`) each add only 7 lines to `FORWARD_DEPLOYMENT.md`. | `git -C /Users/sac/full-stack-rubric show --stat --format=%h 093e112 $T`; `git -C /Users/sac/full-stack-rubric log -1 --format=%cI $T -- <path>` for `app/ tests/ vendors/ package.json` and `README.md` |
