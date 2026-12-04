---
address: guides/python.md#testing
origin: samthorold/py-minimax-games#263
signal: trap
---

When pytest runs as a pre-commit hook during `git commit`, git sets `GIT_INDEX_FILE` (and in some setups `GIT_DIR`) in the hook's environment, and every subprocess inherits them. A test, or the code under test, that runs `git` against another repository (a temporary repo in `tmp_path`, or a directory the program computes) then reads or writes the outer repo's index instead, so it passes under plain `pytest` and fails or corrupts state only during a commit. Clear the `GIT_*` variables from the environment of any git subprocess aimed at a repo other than the one being committed.
