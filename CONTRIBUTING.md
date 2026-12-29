# Contributing

Thanks for taking an interest. This file applies to every repository in this organization that does not have its own `CONTRIBUTING.md`.

## Before you start

- For anything beyond a small fix, open an issue first and wait for a maintainer to reply. A PR for a change nobody agreed to may be closed without review.
- Check that the problem exists on the default branch and give a reproduction in the issue.
- Do not report security problems in a public issue. Contact the maintainer privately instead.

## Making a change

- Fork the repository and work on a branch in your fork.
- One change per pull request. Link the issue it fixes.
- Keep the change small. Do not mix in refactors, formatting changes or unrelated fixes.
- Do not change existing behavior (defaults, flags, output, names, exit codes) unless the issue asks for it. If the fix needs a behavior change, say so in the PR description.
- Add or update a test for a fix. Do not edit or remove an existing test to make it pass.
- If the repository has a `Makefile`, run `make check` and fix what it reports before opening the PR.
- Use [Conventional Commits](https://www.conventionalcommits.org/) for the PR title and commit messages, for example `fix: reject mismatched label names`.

## Pull requests

- Describe what changed and why. State exactly what you ran to verify it, and what you did not run.
- An automated review runs on every PR and posts its findings. Resolve each finding by fixing it or replying with the reason you disagree.
- A maintainer reviews and merges. Reviews are done by hand when time allows; there is no response-time promise.

## Licensing

By submitting a contribution you agree that it is licensed under the license of the repository you submit it to.
