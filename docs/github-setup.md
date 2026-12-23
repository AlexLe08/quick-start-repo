# GitHub setup

Settings a template can't carry: GitHub copies a template's files into a
new repository, but not its settings. Do these once, right after creating
the repository and pushing the first commit from `scripts/init-project.sh`.
All of them are free for public repositories; private ones on a free plan
can't enforce rulesets.

## General (Settings → General)

Under **Pull Requests**:

- Untick **Allow merge commits** and **Allow rebase merging**, leaving
  **Allow squash merging** on, with the default commit message set to
  **Pull request title and description**
  ([decision 0001](decisions/0001-small-prs-squash-only.md)).
- Tick **Always suggest updating pull request branches**.
- Tick **Automatically delete head branches**.

## Rulesets (Settings → Rules → Rulesets)

**New ruleset → Import a ruleset**, once for each file:

- [`.github/rulesets/main.json`](../.github/rulesets/main.json): `main`
  can't be deleted or force-pushed, changes go through a PR merged by
  squash, and the `check` (`ci.yml`), `pr-title`, `gitleaks`
  (`security.yml`) and `typos` (`spelling.yml`) jobs must pass on a
  branch that is up to date with `main`. No approval is required, since
  one person owns the repository. Who merges is the `Merges:` line in
  `AGENTS.md` (Agent workflow, Merging): the owner by default, or the
  main session for a project the owner doesn't review PR by PR.
- [`.github/rulesets/tags.json`](../.github/rulesets/tags.json): a pushed
  `v*` tag can't be moved or deleted. Only needed for a project that
  publishes releases.

A required check is named by its job id. Renaming a CI job means updating
the ruleset, or every PR waits for a check that never comes.

## Labels

Issues meant for an AI agent carry a label saying which one takes them
([decision 0005](decisions/0005-agent-handoff-through-status-file.md)).
Labels aren't copied from a template, so create them once, from the new
repository's folder:

```sh
gh label create agent:claude --color 7057ff --description "For Claude Code"
gh label create agent:codex --color 0e8a16 --description "For Codex CLI"
gh label create agent:free --color c5def5 --description "For a free agent (Antigravity CLI, Ollama)"
```

The owner marks a PR he has deep-read with a `deep-read` label, which the
weekly status report counts
([decision 0007](decisions/0007-deep-reads-drawn-from-candidates.md)):

```sh
gh label create deep-read --color 1d76db --description "The owner deep-read this PR"
```

`pr-title.yml` creates the type labels it sets the first time it needs
one. Agents add `accessibility` to a PR that changes how a UI works
with a keyboard or assistive technology, so create it too
([decision 0008](decisions/0008-prs-labelled-by-type-docs-and-accessibility.md)):

```sh
gh label create accessibility --color 5319e7 --description "Barrier affecting people with disabilities"
```

## Security (Settings → Code security)

- **Dependabot alerts** and **Dependabot security updates**: on.
- **Secret scanning** and **Push protection**: on (free for public
  repositories).
- **Private vulnerability reporting**: on. `SECURITY.md` asks people to
  report problems that way, and the new-issue page links to it.
- **Code scanning**: nothing to set up; `.github/workflows/codeql.yml`
  uploads its results. It needs a public repository (or paid Advanced
  Security), so delete that workflow in a private one. zizmor in
  `security.yml` prints its findings in the job log instead, so it works
  either way.

## Actions (Settings → Actions → General)

- **Workflow permissions**: **Read repository contents and packages
  permissions**. Each workflow asks for anything more itself.
- Leave **Allow GitHub Actions to create and approve pull requests**
  unticked.
