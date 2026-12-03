---
address: guides/web-apps/responses-and-routing.md
origin: samthorold/py-minimax-games#242
signal: gap
---

"htmx is vendored" doesn't say that the vendored file must be excluded from the file-hygiene hooks. Without the exclusion, `end-of-file-fixer` (and potentially `trailing-whitespace`) rewrites the minified file. It is then no longer byte for byte the published release, and a later check against the release's hash or diff fails. The Convention should say to add the vendored path to `.pre-commit-config.yaml`'s `exclude` when it is added.
