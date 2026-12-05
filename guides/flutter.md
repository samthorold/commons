# Flutter Guide

**Scope:** Stack = Flutter (Dart), any Archetype, including pure Dart packages in a Flutter repo.

The default setup for every Flutter project. When starting or touching a Flutter repo, bring it in line with this, and record the project's own specifics (commands, members, traps) in that repo's `CLAUDE.md`. The reference implementation is the Flutter game repo named in the Portfolio. Changes to this Guide are Revisions of the Commons: see the commons `README.md`.

Conventions used for one job live in files under `~/.claude/commons/guides/flutter/`, and each section says when to read its file. Links are relative to this file.

## Tooling

Decides the exactly pinned Flutter (`.fvmrc`, through FVM), the `tool/` wrappers every command goes through, the committed `pubspec.lock`, the pub workspace layout (pure Dart packages beside Flutter apps), the lint sets with infos failing, and how tests run per member.
Before setting up a Flutter repo, or changing its Flutter version, dependencies, workspace members or lint settings, read [tooling](flutter/tooling.md).

## Testing

How Flutter Adopters carry out the Agentic development Guide's test-first Stance (the `/tdd` Skill is the Procedure).

- **Randomness is a parameter**: code takes a `Random`. Content generated from a seed and committed (levels, puzzle packs) uses a PRNG defined in the project that `implements Random`. *Why:* `dart:math` says its stream "can change between releases of the library", so an SDK upgrade can change what a seed makes.
- **A widget test that depends on layout sets a named phone size** (`tester.view.physicalSize`, `devicePixelRatio = 1`, `addTearDown(tester.view.reset)`), and text scale through `tester.platformDispatcher.textScaleFactorTestValue`. *Why:* the default surface is 800×600, landscape, a screen no phone has. A criterion about size ("targets at least 48 dp") names the width it holds at.
- **Scroll to something you will tap with `scrollUntilVisible(finder.hitTestable(), …)`.** *Why:* it stops scrolling once the finder matches a built element, and a list builds items off screen, so the tap can miss.
- **A restart test over `shared_preferences` uses `SharedPreferencesAsync`** against `InMemorySharedPreferencesAsync` (from `shared_preferences_platform_interface`, a dev dependency), with a fresh adapter after the "restart". *Why:* the legacy `SharedPreferences` caches, so the test can pass without re-reading storage.
- **A search or generation loop takes an attempt cap and throws past it**, and its tests set the cap. *Why:* a test timeout fires only when the code yields to the event loop, so a synchronous loop that can't succeed hangs the run instead of failing.

## pre-commit and CI

Decides how pre-commit runs (`uvx` at an exact version), the Dart hooks (format, analyze, tests) and how the `pre-commit` CI job gets the pinned Flutter.
On a fresh clone, or before setting up or changing a repo's hooks or CI workflow, read [pre-commit and CI](flutter/checks.md).

## Releases

No Flutter Adopter publishes yet, so there is no release Convention. The first to publish settles it, starting from the Python Guide's.

## Lessons

If something in this Guide proves wrong or incomplete while you work (a Contradiction, a Deviation, a Gap or a Trap that another Flutter project would also hit), record a Lesson addressed to this Guide (to the section's detail file, where the Lesson is about one job), as described in `~/.claude/commons/lessons/README.md`. Trouble specific to one project stays in that project's own docs.
