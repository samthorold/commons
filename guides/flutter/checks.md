# Flutter Guide: pre-commit and CI

The *pre-commit and CI* Conventions of [the Flutter Guide](../flutter.md#pre-commit-and-ci), which says when to read them.

## pre-commit

The shape is the Global Guide's *Checks and CI*; the Flutter specifics are:

- **pre-commit runs as `uvx pre-commit@X.Y.Z`**, locally and in CI: a Flutter repo has no Python project, so this is the form of the Global Guide's bullet for a Stack without a Guide. That version is the pin, so `CLAUDE.md` and `ci.yml` change it together. Once per clone: `uvx pre-commit@X.Y.Z install`.
- The Global Guide's hooks come from their remote hook repos pinned by `rev`, and the `actionlint` hook gets `additional_dependencies: [shellcheck-py==<version>]`, as that bullet says.
- Local hooks, `language: system`, run the pinned Flutter through the wrappers (*Tooling*):
  - `tool/dart.sh format --set-exit-if-changed`, `types: [dart]` (it takes filenames).
  - `tool/flutter.sh analyze --fatal-infos`, `types_or: [dart, yaml]`, `pass_filenames: false`.
  - `tool/test.sh`, `types_or: [dart, yaml]`, `pass_filenames: false`. Where a full run takes minutes, it moves to `stages: [manual]` as the Global Guide says, and its `files:` then also names the assets the tests load.

## CI (GitHub Actions)

- The runner is `ubuntu-latest`.
- The `pre-commit` job: `actions/checkout`, `subosito/flutter-action` with `flutter-version-file: .fvmrc` and `cache: true` (the same Flutter FVM gives locally), `flutter pub get --enforce-lockfile`, `astral-sh/setup-uv` with `enable-cache: true` and `cache-dependency-glob: .pre-commit-config.yaml`, `actions/cache` on `~/.cache/pre-commit` keyed on the hash of `.pre-commit-config.yaml`, then `uvx pre-commit@X.Y.Z run --all-files --show-diff-on-failure`.
- The `push` to `main` paths are `.pre-commit-config.yaml`, `.fvmrc` and `pubspec.lock`, which keep the caches warm.
