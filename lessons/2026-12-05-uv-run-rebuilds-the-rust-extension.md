---
address: guides/python/rust-extensions.md
origin: samthorold/py-minimax-games#266
signal: trap
---

In a maturin mixed project installed editable through uv, every `uv run` rebuilds the extension when any Rust source has changed. So while a Rust edit doesn't compile yet, `uv run python helper.py` fails, even for a helper that never touches the extension, and when it does compile each call pays a rebuild. Mid-edit, run Python helpers with the virtualenv's interpreter directly (`.venv/bin/python`), which uses the last built extension, and keep `uv run` for the checks.
