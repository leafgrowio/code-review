# AGENTS.md

This repo is the pull request review that every Leaf repository calls. Callers follow `main`, so a merge here reaches every repo at its next review: treat each merge as a release, and revert here to undo one.

- **Changes go through a pull request.** `main` is protected; the repo reviews its own pull requests with the workflow it ships.
- **`plugins/code-review/` is Anthropic's plugin, unchanged.** Don't edit it. Leaf's instructions go in `rules/REVIEW.md` or the prompt in `.github/workflows/review.yml`. To update the plugin, follow `plugins/code-review/UPSTREAM.md`.
- **Pin by commit.** Third-party actions in `review.yml` are pinned to a commit SHA with the tag in a comment. Change a pin in its own pull request and say why.
- **Least privilege.** The workflow asks only for `contents: read`, `pull-requests: write` and `issues: read`, and posts with the job's own token. Never add `id-token: write`: a caller's cloud sign-in (Workload Identity Federation) could then trust a job that runs Claude on pull request content. Adding a permission or an allowed tool needs a reason in the pull request.
- **No secrets, client data or personal data,** in any file or example. This repo is public.
- **Keep `README.md` in step** with what a repo has to do to add the review.
