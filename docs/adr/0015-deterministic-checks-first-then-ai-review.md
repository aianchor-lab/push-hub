# ADR-0015: Prefer Deterministic Checks, and Use AI Review for Judgment

* **Status:** Accepted
* **Date:** 2026-11-28

## Context

Most changes are written by AI coding agents ([Roadmap](../ROADMAP.md#p1-in-detail)), and the goal is that people rarely need to read a pull request line by line. Agents repeat the same mistakes, and instructions in `AGENTS.md` are context, not enforcement: adding a line does not guarantee the mistake stops. A check that a machine decides gives the same result every time; an AI review does not.

## Decision

### Order of defenses

1. **Deterministic checks first.** Anything a machine can decide is a lint rule, a test, or a CI check, not a sentence in `AGENTS.md` or a review point. Examples: layer boundaries with golangci-lint `depguard`, forbidden calls such as direct `time.Now()` or `math/rand` with `forbidigo` (needed for deterministic simulation testing, [ADR-0012](0012-v1-quality-bar-and-test-strategy.md)), link checks, and the DCO.
2. **Error messages say how to fix the problem.** Each custom rule's message names the alternative (for example "use the `clock` package"), so an agent can fix the violation without help.
3. **Verification by running the code.** Agents can start the application (`mise run dev`, [ADR-0014](0014-mise-as-single-entry-point.md)) and check the result, not only read the code.
4. **AI review for what needs judgment:** whether a design fits the ADRs and ARCHITECTURE, security reasoning, behavior changed without tests, and whether documentation is clear.
5. **A few written rules** in `AGENTS.md` for the rest.

**Second-occurrence rule:** when an AI review or a person reports the same kind of problem a second time, an issue is opened to turn it into a deterministic check before a line is added to `AGENTS.md`.

### AI review

* **Criteria live in the repository**, in a review skill under `.agents/skills/`. The reviewing tool reads it, so the tool can be replaced without rewriting the criteria.
* **One vendor at first:** `anthropics/claude-code-action@v1` runs on every pull request. A second reviewer from another vendor is added if reviews are found to miss problems.
* **A required check, not only comments.** The review returns structured output (`--json-schema`): a verdict and its findings. A following step fails the check when there is a blocking finding, **or when there is no output at all**. The action skips pull requests from forks and still succeeds, so a check that trusted the step alone would pass without a review.
* **Pull requests from forks** therefore fail the AI review check and are reviewed by a maintainer. Running AI review on fork pull requests is decided separately when external contributions start.
* **Least privilege:** the review job can read the repository and write pull request comments only. Workflows never check out a pull request's code in a `pull_request_target` workflow.
* **Fixes go back to the author agent.** A maintainer or the author agent asks for fixes with a comment; the agent pushes them, and the review runs again. After three rounds without passing, the pull request is labeled for a person.
* **Leak check:** a CI job scans the diff for patterns kept in a repository secret, so the patterns themselves are not public. It runs only where the secret is available.

## Alternatives Considered

* **AI review for everything, including mechanical points:** non-deterministic, slower, and costs tokens for questions a linter answers.
* **Two vendors from the start:** fewer missed problems, but more setup and cost before there is evidence that one is not enough.
* **Review as comments only:** nothing stops a pull request with a serious finding.
* **Hosted review services:** not evaluated; the criteria file keeps this option open.

## Consequences

* Every pull request costs AI usage. Review quality is watched through the revert rate and problems found after merge ([ADR-0016](0016-merge-policy.md)).
* AI review is not a security boundary. Prompt injection through pull request content is limited by the job's permissions, not by the model.
* Custom lint rules arrive with the Go code in P2.
* Whether review comments can be posted without granting the job more than comment permissions is checked when the workflow is built.

## Evidence

* Talk "All Code Is Slop (Except Mine)", Lauren Tan, AI Engineer CODE 2026: [talk page](https://www.ai.engineer/code/2026/talks/lauren-tan), [video](https://www.youtube.com/watch?v=ZZ19zhYnDKY&t=3662s). Deterministic checks first, verification second, a few written rules last; lint messages that tell agents how to fix. Summary in Japanese (secondary): [せとうちAI](https://ai-setouchi.com/articles/lauren-tan-agent-guardrails)
* `claude-code-action`: [usage](https://github.com/anthropics/claude-code-action/blob/main/docs/usage.md) (`--json-schema` and the `structured_output` output), [security](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md) (skips fork pull requests by default and "the step succeeds without Claude's outputs"; only users with write access can trigger it; hidden markdown in untrusted content)
* `pull_request_target` with a checkout of untrusted code is dangerous: [GitHub Security Lab](https://securitylab.github.com/resources/github-actions-preventing-pwn-requests/)
* Secrets are not passed to workflows for pull requests from forks: [Events that trigger workflows](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows) (read from a summary of the page; verify when building the workflow)
