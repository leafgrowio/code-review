# Upstream

This plugin is Anthropic's `code-review` plugin, copied unchanged from
[`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official)
at commit `c9308d8f85c0dd11919e9c9620743e5246980241` (`plugins/code-review`,
version 1.0.1). It is licensed under the Apache License 2.0 (`LICENSE`).

Leaf's own instructions are not edited into it. They live in
`rules/REVIEW.md` and in the prompt of `.github/workflows/review.yml`, so an
update from upstream stays a clean diff.

To update: copy `plugins/code-review` from a newer upstream commit over this
folder, keep this file, change the commit above, and open a pull request. Say
in it what changed upstream.
