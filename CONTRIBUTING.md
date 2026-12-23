# Contributing

Most changes in this organization are written by AI coding agents and reviewed by a person. The same steps apply to
both.

## Before you start

- Work from an issue or a written brief. It says what "done" means and how that will be checked. If there is neither, open an
  issue first.
- Read the repository's `AGENTS.md` and `README.md`. `AGENTS.md` holds the rules an agent must follow.

## Making a change

1. Create a branch from `main` named `<type>/<short-topic>`, for example `feat/plant-search` or `fix/sync-dry-run`.
   Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`, `research`, `plan`.
2. Keep the change to one topic. A second topic is a second branch.
3. Write commit messages as Conventional Commits: `<type>(<optional scope>): <what changed>`, in the imperative, 72
   characters at most. Types are the branch types plus `build`, `perf` and `style`. Say why in the body when it is
   not obvious.
4. Run the repository's checks before pushing. The README names the command.
5. Open a pull request and fill in the template. Link the issue with `Closes #<number>`, or name the brief.

## Review and merge

- Every pull request is reviewed by a person before it is merged. Nobody merges their own work unreviewed. An agent
  merges only a pull request a person has approved, and only when that person has allowed it to.
- Checks must pass before a merge. Fix a failing check; do not skip it.
- Pull requests are squash-merged, so `main` has one commit per change.
- Nothing is pushed straight to `main`.

## What never goes in a commit

- Passwords, tokens, keys, or files that hold them.
- Personal data about customers or anyone else.
- Paths that only exist on one person's machine.

## For agents

- Say in the pull request which model wrote the change and what you verified yourself.
- If the issue is unclear or needs a decision, comment on the issue and stop. Do not guess at scope.
- Anything that costs money, publishes something, or deletes something needs a person's approval first.
