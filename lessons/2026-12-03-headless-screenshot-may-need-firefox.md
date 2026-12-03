---
address: guides/web-apps.md#testing
origin: samthorold/py-minimax-games#242
signal: trap
---

The Testing section names only headless Chromium for a PR's screenshots, but the machine may have no Chrome. Its only Chromium-based browser (Brave) hung in headless mode with CVDisplayLink errors, even with `--virtual-time-budget` and `--timeout`. Headless Firefox (`firefox --headless --screenshot <file> <url>`, run from a wrapper script because the app bundle's path has a space) worked first time. The section could name Firefox as the fallback, and a brief shouldn't assume Chrome is installed.
