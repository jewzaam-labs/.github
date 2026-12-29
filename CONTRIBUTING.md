# Contributing

This file applies to every repository in this organization that has no `CONTRIBUTING.md` of its own. See the [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities as described in [SECURITY.md](SECURITY.md), never in a public issue.

## Before you start

- Search open and closed issues first.
- Issues are not the place for questions: see [SUPPORT.md](SUPPORT.md).
- A maintainer may close any issue or PR without explanation.

## Making a change

- Fork, and work on a branch in your fork.
- Do not change existing behavior (defaults, flags, output, names, exit codes) unless the change is meant to. If it is, say so in the PR.
- Add a test for a fix. Never edit or remove an existing test to make it pass.
- If the repository has a `Makefile`, run `make check` and fix what it reports.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for the PR title and commits, e.g. `fix: reject mismatched label names`.

## Pull requests

- Say what changed and why, exactly what you ran to verify it, and what you did not run.
- Respond to review comments with a fix or a stated reason.
- A maintainer reviews and merges when time allows. No response-time promise.

## AI-assisted contributions

AI tools are welcome. The maintainers use them too.

1. Disclose it in the PR: which tool, and for what part.
2. You ran it. State what you verified; do not paste unverified tool output as a verification.
