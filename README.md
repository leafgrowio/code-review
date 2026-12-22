# Leaf code review

The pull request review every Leaf repository uses. One reusable workflow runs Anthropic's `code-review` plugin with Claude, on Leaf's Claude API account, and holds it to each repo's own rules.

## What a repo gets

- A review when a pull request is opened, reopened or marked ready for review. Drafts are skipped, and so are Dependabot's pull requests, which GitHub runs without secrets: comment `@claude review` on one to review it.
- The same review on pull requests opened by Leaf's own `leaf-signal-ops` app. The review fails on any other bot's; adding one to `allowed_bots` in `review.yml` needs a reason in the pull request.
- A fresh review whenever someone in the org comments `@claude review` on the pull request.
- Inline comments on the lines that matter, each starting with **Important** or **Nit**, and a summary comment, posted by `github-actions[bot]`. Only findings the review has verified are posted.
- No `id-token` permission: the job uses its own GitHub token, so a repo's Google Cloud or other cloud sign-in never trusts it.

## Add it to a repo

1. Copy [`examples/caller.yml`](examples/caller.yml) to `.github/workflows/code-review.yml` in the repo as it is: it follows `main` (see Versions).
2. Give the repo access to the `CODE_REVIEW_ANTHROPIC_API_KEY` organisation secret: in the org's Settings › Secrets and variables › Actions, add the repo to the secret's selected repositories (ask Gilbert). It's a Console key used only for reviews, never a personal key or another job's key.
3. Optional, recommended: add a `REVIEW.md` at the repo root saying what counts as **Important** in that repo and what to always check. Without one, the review uses [`rules/REVIEW.md`](rules/REVIEW.md), Leaf's defaults. The repo's `AGENTS.md` or `CLAUDE.md` is read either way.
4. Merge it. GitHub only runs the review once the caller file is on the default branch, so the pull request that adds it won't be reviewed. Test it by commenting `@claude review` on the next pull request.

## What's in here

| Path | What it is |
| --- | --- |
| `.github/workflows/review.yml` | The reusable workflow. Pins `claude-code-action` and `actions/checkout` to commits. |
| `plugins/code-review/` | Anthropic's `code-review` plugin, copied unchanged (Apache 2.0). [`UPSTREAM.md`](plugins/code-review/UPSTREAM.md) says from which commit and how to update it. |
| `.claude-plugin/marketplace.json` | Makes this repo a plugin marketplace (`leaf-code-review`), which is how the workflow installs the plugin. |
| `rules/REVIEW.md` | Leaf's default review rules, for repos without their own. |
| `examples/caller.yml` | The file each repo copies. |
| `.github/workflows/code-review.yml` | This repo reviewing its own pull requests with the workflow it ships. |

## Versions

Callers use `@main`, so a change merged here reaches every repo on its next review, with no pull request in the callers. The workflow reads the plugin and the default rules from this repo at the same commit as itself, so one review never mixes versions.

That makes `main` the release, and a bad change reaches every repo at once, in a job that holds the API key and can read the caller's code. So:

- `main` takes pull requests only, with the review check passing and an approval from a code owner (`.github/CODEOWNERS`).
- Third-party actions in `review.yml` stay pinned to a commit SHA.
- **To undo a change,** revert it here. Every repo is back on the old version at its next review.

A caller's own file changes only when what it grants changes: its triggers, its `permissions` or the secret. GitHub doesn't let this workflow take more than the caller gives it. If a repo has to stay on one version, it can pin a commit SHA instead of `main`.

## Using the plugin locally

The plugin works in Claude Code too:

```
/plugin marketplace add leafgrowio/code-review
/plugin install code-review@leaf-code-review
```

Then `/code-review:code-review` reviews the current branch's pull request; add `--comment` to post the findings on it.
