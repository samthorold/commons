# Flutter Guide: tooling

The *Tooling* Conventions of [the Flutter Guide](../flutter.md#tooling), which says when to read them.

- **Flutter is pinned exactly** in `.fvmrc` at the repo root (`{"flutter": "X.Y.Z"}`) and installed locally with [FVM](https://fvm.app) (`fvm install` in the clone); `.fvm/` is gitignored. CI reads the same file (*pre-commit and CI*). Each pubspec's `environment: sdk:` is `^` the Dart that Flutter ships. Upgrade it deliberately in its own PR. *Why:* the analyzer's lints and the formatter's style move with the SDK, so an unpinned Flutter fails `--fatal-infos` or the format check on a PR that changed nothing about it.
- **Every command goes through two wrappers**, `tool/flutter.sh` and `tool/dart.sh`: `fvm flutter` / `fvm dart` when `fvm` is on the PATH, otherwise the `flutter` / `dart` on the PATH (CI's, set up from `.fvmrc`). Hooks, scripts and `CLAUDE.md` call the wrappers, never a bare `flutter`. *Why:* a machine's global Flutter is whatever was installed last, not the pin.
- **`pubspec.lock` is committed**, and CI gets packages with `flutter pub get --enforce-lockfile`, so local runs, hooks and CI resolve the same versions.
- **A second package makes the repo a pub workspace** (Dart 3.6 or later). The root `pubspec.yaml` has `publish_to: none`, `environment` and `workspace:` listing every member; each member has `resolution: workspace` and `publish_to: none`; there is one `pubspec.lock` and one `.dart_tool/`, at the root. Members live in two folders:
  - `packages/<name>`: pure Dart (a domain, shared ports and their fakes), with no Flutter import, tested with `package:test`.
  - `apps/<name>`: a Flutter app, whose `main.dart` wires adapters into the packages' ports, tested with `flutter_test`.

  *Why:* pure Dart tests run without the Flutter binding, and code with no Flutter import can't reach a plugin or the UI by accident.
- **Lints**: each member's `analysis_options.yaml` includes `package:lints/recommended.yaml` (pure Dart) or `package:flutter_lints/flutter.yaml` (apps; excluding `build/**`, `android/**`, `ios/**`). `flutter analyze --fatal-infos` runs from the root, and infos fail. The formatter runs at its defaults (`dart format --set-exit-if-changed`).
- **Tests run per member, from the member's directory**: `flutter test` where the member depends on the Flutter SDK, the `test` package otherwise. `tool/test.sh` runs every member's tests; `tool/test.sh <member> [args…]` runs one (the inner loop), with test files and flags relative to the member. *Why:* both runners take test paths and load assets relative to the working directory, and there is no single command for a mixed workspace.
