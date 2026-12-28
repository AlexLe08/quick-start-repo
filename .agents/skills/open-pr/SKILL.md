---
name: open-pr
description: Opens the pull request for a finished task branch, with the title and body this project expects, then posts a comment on each changed file and has the reviewer review the open PR. Use when a task's branch is committed and `scripts/check.sh` passes, and it's time for the PR.
---

# Open a pull request

Opens the PR for one task branch. Never approve it or post a GitHub
review; whether the main session then merges it is set under Merging in
`AGENTS.md`.

1. Check the branch is ready: everything committed (`git status` is
   clean) and `scripts/check.sh` passes.
2. Push it: `git push -u origin <branch>` (never `--force`, never
   `main`).
3. Write the title as a commit subject in Conventional Commits form, the
   type matching the branch's (`claude/feat-dark-mode` → `feat: dark mode`). It
   becomes the squash commit on `main`.
4. Write the body to `.logs/pr-body.md`, following
   `.github/pull_request_template.md`: what changes and why in a few
   lines, screenshots (or "None: no visible change."), the checklist
   ticked only where true, and what wasn't verified (or "Nothing"). Name
   any test removed with the code it tested.
5. Open it: `gh pr create --title "<type>: …" --body-file .logs/pr-body.md`,
   adding `--label documentation` or `--label accessibility` where
   `AGENTS.md`'s Labels say so. The type's label comes from
   `pr-title.yml`; never add `deep-read`.
6. Post the file comments (`AGENTS.md`, Workflow, Review). Re-read the
   diff, then post one comment on each changed file: what changed and
   why it had to change this way, a few sentences, split into short
   paragraphs when longer:

   ```sh
   gh api repos/{owner}/{repo}/pulls/<n>/comments -f body=… -f path=<file> \
     -f commit_id="$(git rev-parse HEAD)" -f subject_type=file
   ```

   Fix anything found that shouldn't be there.

7. Have the reviewer review the open PR, given the worktree and the PR
   number, on the stronger model for a deep-read candidate (`AGENTS.md`,
   Workflow, Review). Fix what it finds, or say why not; push the fixes,
   rewrite the file comments they made stale, and fill in the PR body's
   Review section: the model that reviewed, each finding, its severity,
   and what was done about it.
   Under `Merges: agents`, have the
   reviewer review the new head again before merging.
8. Report the PR's link and what it waits on: CI, then the owner's
   review and merge, or, with `Merges: agents`, the merge as `AGENTS.md`
   describes it.
