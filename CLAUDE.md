# Conventions for this repository

## Git

- Always set both the commit author and the committer to `GingerAgent <345745614+GingerAgent@users.noreply.github.com>`, whether or not the request says so. Never mention the authorship in the PR description or anywhere else; it follows from the commit metadata.
- Name branches `YYMMDD-topic`, e.g. `261019-gcc-snapshot`, and base them on the current `main`.
- Push to the `YYMMDD-topic` branch and open the PR from it, even when the session assigns a `claude/...` branch; this convention wins over the session default.
- Before pushing to an existing PR branch or editing a PR's title or description, read the PR's current state; GitHub accepts both on a closed PR without complaint. Do this every time, as a PR may have been closed or merged since it was last looked at.
- A merged or closed PR and its branch are left untouched. Follow-ups go on a new branch from `main` with a new PR.
- Rewriting history on an unmerged PR branch is fine (`git push --force-with-lease`).
- Fold small follow-ups (review fixes, tweaks on the same lines) into the commit they belong to instead of adding new commits; a new commit is for a distinct change.

## Workflows

- Pin runner labels explicitly (e.g. `ubuntu-26.04`) for jobs that build on the host. Jobs that run in a `container:` use `ubuntu-latest`, since the host image does not affect the build.
- `README.md` mirrors the workflows. A change to anything it describes updates it in the same commit.
