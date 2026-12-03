---
address: guides/rust/checks.md
origin: samthorold/rinsanity#63
signal: gap
---

In a Rust repo, which has no Python lock file, `astral-sh/setup-uv` with caching on warns on every CI run that the cache will never be invalidated. Setting `cache-dependency-glob: .pre-commit-config.yaml` on it silences that and keys the cache on what uv actually installs (pre-commit and its hook environments). The Rust *pre-commit and CI* Convention should say so. Separately, the Rust Guide's named reference implementation runs its hooks through `uv run` (it is a Python+Rust repo), which doesn't fit a pure Rust repo; a pure Rust Adopter that already has the Convention's shape is the better reference for that cell.
