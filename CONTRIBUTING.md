# Contributing

This file applies to every repository in this organization that has no `CONTRIBUTING.md` of its own. Follow the [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities as described in [SECURITY.md](SECURITY.md), never in a public issue.

## Before you start

- Search open and closed issues first.
- A bug report needs steps to reproduce on the default branch.
- Open an issue and wait for a maintainer to agree before you write a change. A PR nobody asked for may be closed without review. Issues are not the place for questions: see [SUPPORT.md](SUPPORT.md).

## Making a change

- Fork, and work on a branch in your fork.
- One change per PR, linked to its issue. Keep it small: no drive-by refactors or formatting.
- Do not change existing behavior (defaults, flags, output, names, exit codes) unless the issue asks for it. If the fix needs it, say so in the PR.
- Add a test for a fix. Never edit or remove an existing test to make it pass.
- If the repository has a `Makefile`, run `make check` and fix what it reports.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for the PR title and commits, e.g. `fix: reject mismatched label names`.

## Pull requests

- Say what changed and why, exactly what you ran to verify it, and what you did not run.
- An automated review posts findings on every PR. Answer each one with a fix or a stated reason.
- A maintainer reviews and merges by hand when time allows. No response-time promise.

## AI-assisted contributions

AI tools are welcome. The maintainers use them too. The rules protect reviewer time:

1. Disclose it in the PR: which tool, and for what part.
2. A human must understand every line and be able to explain and defend it without the tool. If you cannot, do not submit it.
3. You ran it. State what you verified; do not paste unverified tool output as a verification.
4. Write issue and PR text yourself or edit it down. Do not post raw generated reports.
5. No bulk or unrequested PRs, and no mass PRs across repositories.

Maintainers may close a PR or issue that fails these rules, without detailed review.

## Licensing

By submitting a contribution you agree that it is licensed under the license of the repository you submit it to, and that you have the right to submit it.
