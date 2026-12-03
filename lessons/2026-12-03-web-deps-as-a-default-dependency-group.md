---
address: guides/python/tooling.md
origin: samthorold/py-minimax-games#242
signal: gap
---

The Python Guide has no convention for dependencies that only part of a project needs but its tests do, such as a small local web page inside a research library. One way that works: put them in a dependency group (`[dependency-groups] play = [...]`, pinned exactly), listed in `[tool.uv] default-groups`. Then `uv run --locked`, the hooks and CI install them, and the package itself doesn't depend on them. Starlette 1.x's TestClient wants `httpx2`, not `httpx`, in the test group.
