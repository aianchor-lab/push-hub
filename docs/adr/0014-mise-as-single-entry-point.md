# ADR-0014: Use mise as the Single Entry Point for Tools, Tasks, and Git Hooks

* **Status:** Accepted
* **Date:** 2026-11-21

## Context

Development is done by people and by AI coding agents with different tools ([Roadmap](../ROADMAP.md#p1-in-detail)). Both need one way to install the right tool versions and one set of commands to build, test, and check the code, locally and in CI. The roadmap first listed `make` targets, a devcontainer, and lefthook, but nothing that pins tool versions on the host or ties the three together.

## Decision

* **mise is the single entry point.** A `mise.toml` in the repository root declares:
  * **Tools** with pinned versions: Go, golangci-lint, gitleaks, lychee, lefthook, and the other command-line tools the tasks need. Node.js is listed for maintainers only, to update vendored UI files ([ADR-0005](0005-no-build-admin-ui.md)).
  * **Tasks** for every routine command: `mise run setup`, `mise run test`, `mise run e2e`, `mise run lint`, `mise run dev`, and `mise run vendor`. There is no Makefile; the `make vendor` target in ADR-0005 is the `vendor` task.
  * **Development environment variables** under `[env]`, with local overrides read from an untracked `.env` file.
* **Lockfile:** `lockfile = true`, and `mise.lock` is committed, so local machines and CI install the same versions and verify checksums where the backend provides them.
* **Git hooks:** lefthook, installed by mise, manages the hooks: `pre-commit` (formatting, linting, and secret scanning on staged files, in parallel, re-staging files it fixes) and `commit-msg` (DCO `Signed-off-by` check). Each hook command calls a mise task, so the commands are defined once. `mise run setup` runs `lefthook install`.
* **CI** uses `jdx/mise-action` with a pinned mise version and runs the same tasks. Hooks can be skipped locally, so CI remains the enforcement point.
* **No devcontainer.** mise installs the tools on the host; services such as PostgreSQL run in containers started by `mise run dev`. A devcontainer is reconsidered if contributors ask for one.
* `AGENTS.md` lists the tasks; AI agents run `mise run …` like everyone else.

## Alternatives Considered

* **Make:** does not install tools, and differences between GNU and BSD Make and shells cause surprises.
* **A devcontainer:** reproducible, but every contributor and agent needs a container runtime and an editor that supports devcontainers.
* **Task (Taskfile) with asdf:** two tools for what mise does alone.
* **`mise generate git-pre-commit` instead of lefthook:** one hook per generated script, running one task with the staged files in `STAGED`. Filtering files by pattern, running checks in parallel, re-staging fixed files, and a `commit-msg` hook would all be written by hand.
* **hk as the git hook manager:** made by the author of mise, but younger and less widely used than lefthook.

## Consequences

* Contributors install mise once; everything else comes from `mise.toml`.
* The project depends on mise, which changes quickly and removes deprecated settings on announced dates (for example top-level `env_file`, removed in 2027.4.0). CI pins the mise version, and upgrades are made deliberately.
* `govulncheck` is not in the mise registry and is installed through the `go` backend.
* Windows support has not been checked.

## Evidence

* Tasks, dependencies, and `mise run` installing missing tools first: [Tasks](https://mise.jdx.dev/tasks/), [TOML tasks](https://mise.jdx.dev/tasks/toml-tasks.html)
* Lockfile with versions, URLs, and checksums; `lockfile = true`; `mise install --locked`: [mise.lock](https://mise.jdx.dev/dev-tools/mise-lock.html)
* Hook that runs `mise run <TASK>` with staged files in `STAGED`: [`mise generate git-pre-commit`](https://mise.jdx.dev/cli/generate/git-pre-commit.html)
* lefthook: [configuration](https://lefthook.dev/configuration/) (`glob`, `parallel`, `stage_fixed`, `{staged_files}`)
* `jdx/mise-action` installs the declared tools and runs `mise install --locked` when `mise.lock` exists: [Continuous integration](https://mise.jdx.dev/continuous-integration.html)
* `[env]` and `_.file = ".env"`, and the deprecation of `env_file`: [Environments](https://mise.jdx.dev/environments/)
* Registry entries in [jdx/mise `registry/`](https://github.com/jdx/mise/tree/main/registry): `go` and `node` (core), `golangci-lint`, `gitleaks`, `lychee`, and `lefthook` (aqua). No entry for `govulncheck`.
