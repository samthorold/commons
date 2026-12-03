---
address: guides/rust/tooling.md
origin: samthorold/rinsanity#62
signal: gap
---

*Compute-heavy tests build optimised* says to raise `opt-level` under `[profile.dev.package.*]`. That also optimises `cargo build` and `cargo run` for every debug build, which a single-crate binary pays on each edit. `[profile.test.package."*"]` and `[profile.test.package.<crate>]` target only test builds: `cargo test` gets the speed (a simulation lane went from ~72s to ~8s) while debug builds stay quick. The Convention should probably name the `test` profile, keeping `dev` only where debug runs of the binary are themselves slow.
