# ADR-0016: Auto-Merge Low-Risk Documentation Changes, and Widen the Scope by Evidence

* **Status:** Accepted
* **Date:** 2026-11-28

## Context

AI agents open pull requests, and deterministic checks and AI review gate them ([ADR-0015](0015-deterministic-checks-first-then-ai-review.md)). If a person must merge every pull request, people remain the bottleneck; if everything merges automatically from the start, there is no evidence yet that the checks are good enough. The test proposed in the talk cited in ADR-0015 is whether you would let an agent merge while you sleep.

## Decision

* **Code and configuration:** a person merges after every required check passes, including AI review. When everything is green, the person may skim instead of reading line by line.
* **Low-risk documentation:** auto-merge when every required check passes. A change is low-risk when every changed file is documentation prose, such as files under `docs/` and `README.md`, except:
  * ADRs (`docs/adr/`), which record decisions
  * `AGENTS.md`, skills, `CONTRIBUTING.md`, `SECURITY.md`, and `LICENSE`, which change rules or terms
  * anything under `.github/` and tool configuration
* Pull requests from forks are never auto-merged.
* The repository requires the checks with a branch ruleset, and auto-merge is enabled per pull request by a workflow that classifies the changed files.
* **Widening the scope:** merged pull requests are tracked for reverts and follow-up fixes. The auto-merge scope grows only by a new ADR, based on that record.

## Alternatives Considered

* **A person merges everything:** safe, but keeps people in every loop.
* **Auto-merge everything that passes:** there is no evidence yet that the checks catch enough.

## Consequences

* Documentation fixes from agents land without waiting for a person.
* Path classification is itself a check that must be correct; a wrong pattern would auto-merge a rule change. It is covered by tests.
* **Not yet verified:** whether a workflow using `GITHUB_TOKEN` can enable auto-merge, and how a required check skipped by a path filter is treated. Checked when the workflow is built.

## Evidence

* Auto-merge requires required reviews or status checks, people with write access can enable it, and it is disabled when someone without write access pushes: [Automatically merging a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request)
* "Would you let an agent merge while you sleep": [talk page](https://www.ai.engineer/code/2026/talks/lauren-tan)
