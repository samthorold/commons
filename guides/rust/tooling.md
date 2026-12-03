# Rust Guide: tooling

The *Tooling* Conventions of [the Rust Guide](../rust.md#tooling), which says when to read them.

- **Edition 2024, resolver 3.**
- **The toolchain is pinned exactly** in `rust-toolchain.toml` at the repo root: `channel = "X.Y.Z"`, `profile = "minimal"`, `components = ["clippy", "rustfmt"]`. rustup installs it on first use, locally and in CI. Upgrade it deliberately in its own PR, fixing whatever new clippy lints it brings. *Why:* stable moves every six weeks and each release adds clippy lints, so an unpinned toolchain fails `-D warnings` on a PR that changed nothing about it.
- **`Cargo.lock` is committed**, libraries included, so local runs, hooks and CI build the same dependency versions.
- **One crate until there's a second.** Then a virtual workspace (no root package) with members under `crates/`, and dependency versions shared through `[workspace.dependencies]`.
- **rustfmt and clippy at their defaults**: no `rustfmt.toml`, clippy's default lint set, and warnings fail (`-D warnings`). Adopting this in a repo that has never enforced clippy is one cleanup PR; after it, warnings can't accumulate.
- **A root `clippy.toml` bans `std::collections::HashMap` and `HashSet`** through `disallowed_types`, with a reason pointing to the Guide's *Testing* (output never depends on their order). Containers whose iteration reaches output become `BTreeMap`/`BTreeSet`; lookup-only ones become `rustc_hash::FxHashMap`/`FxHashSet`. The Fx aliases pass the ban only because clippy matches the alias's path: the same type written `HashMap<K, V, FxBuildHasher>` is flagged. A fixed hasher's order is stable from run to run but set by insertion history, so a new loop over an Fx container that reaches output is reproducible but arbitrary, and the ban doesn't see it: sort first.
- **cargo is the task runner.** A Taskfile (Python Guide, *Tooling*) only when the project has commands beyond cargo's.
- **Compute-heavy tests build optimised.** Where tests run the code for long (simulations, search), set `[profile.dev.package."*"] opt-level = 3` (dependencies compile once and rarely change), and raise `opt-level` on the hot crate only, so the other crates keep fast debug builds.
