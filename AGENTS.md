# Agent Notes

## Repo Layout

```
crates/valence-core/   Pure Evidence IR core (no I/O, no filesystem, no process)
crates/valence-cli/    CLI shell (arg parsing, file reads, stdout/stderr, exit codes)
cairn/                 Native Cairn lifecycle (specs, changes, archive)
```

## Build Environment

- Rust nightly (`nightly-2026-03-21`, pinned in `rust-toolchain.toml`)
- Enter the devshell: `nix develop`
- Build: `cargo build --workspace`
- Test: `cargo test --workspace`
- Clippy: `cargo clippy --workspace --all-targets -- -D warnings`
- Format: `cargo fmt --check`

## Functional Core / Imperative Shell Boundary

`valence-core` is pure deterministic core only. It MUST NOT contain:
filesystem reads, environment reads, process execution, clocks, async,
`println!`, `eprintln!`, or JSON rendering helpers beyond canonical
serialization for hashing.

`valence-cli` owns the imperative shell: argument parsing, file reads,
stdout/stderr, and exit codes. All core logic lives in `valence-core`.

Core purity smoke:

```bash
rg 'std::fs|fs::|std::env|std::process|println!|eprintln!|read_dir|read_to_string|std::time|tokio::|async' crates/valence-core/src
```

Expected result: no matches (except in `#[cfg(test)]` blocks).

## Cairn Lifecycle

This repo uses native Cairn lifecycle under `.cairn/`. The legacy `cairn/`
tree is retained historical material; do not add new changes to it.

Cairn is an external lifecycle tool, not a Valence build input. Point
`CAIRN_SOURCE` at a Cairn checkout that supports the native layout (public
repository: <https://github.com/OnixResearch/cairn>). Nothing depends on a
machine-specific home directory:

```bash
CAIRN_SOURCE=${CAIRN_SOURCE:-../cairn}
nix run "path:$(realpath "$CAIRN_SOURCE")#cairn" -- validate --root .
nix run "path:$(realpath "$CAIRN_SOURCE")#cairn" -- change list --root .
nix run "path:$(realpath "$CAIRN_SOURCE")#cairn" -- gate proposal <change> --root .
nix run "path:$(realpath "$CAIRN_SOURCE")#cairn" -- gate design <change> --root .
nix run "path:$(realpath "$CAIRN_SOURCE")#cairn" -- gate tasks <change> --root .
```

Requirements use EARS-style shape: `MUST`/`SHALL`/`SHOULD`/`MAY` normative
strength, `GIVEN`/`WHEN`/`THEN` scenario blocks, stable `r[...]` IDs.

## Non-Claims

Valence supports bounded local evidence replay. It does not claim behavioral
correctness, semantic equivalence, exhaustive Rust coverage, pure-cache
eligibility, cross-machine determinism, cross-toolchain determinism, external
consumer compatibility, mechanized language soundness, or general HIR/THIR/MIR
extraction. Every artifact carries an explicit `non_claims` boundary; the
checker fails closed if the boundary is missing or weakened.

## VCS

This repo uses Jujutsu (`jj`). Use `jj` for all version control operations.
The colocated `.git/` directory is maintained by jj.

## Hashing

BLAKE3 for all content hashing, canonical identity, and evidence artifact
hashes. No SHA-256 for new valence-owned surfaces (existing v1 contract
strings from octet retain their identifiers for compatibility).

## Cross-Repo Rising-Tide Mandate

- **Never work around upstream bugs locally — fix them upstream:** Whenever an experiment, workflow, or integration uncovers a bug, missing primitive, performance bottleneck, or ergonomic gap in any of our repositories (`OnixResearch/*`, `onixcomputer/*`, `brittonr/*` — including `lattice`, `kiln`, `mneme`, `cairn`, `vein`, `octet`, `noble-lang`, `onix-core`, `OnixOS`, `rsi-lab`, and all `*-lab` repos), spawn a dedicated swarm worker (with a narrow Kiln claim) to fix it upstream in that repository with regression tests and merge to `main`, then immediately update the consuming repository and verify end-to-end.
- **No silent local workarounds:** Do not leave permanent monkey-patches or copy-pasted fallbacks in one repo for defects that belong in another owned repo; every improvement compounds across the entire ecosystem (*rising tides raise all ships*).

## Lattice-First Orchestration Mandate

- **Orchestrate multi-step & multi-lab workflows in Lattice (`*.ncl`), not Python or Bash glue:** Whenever a workflow chains two or more stages, invokes multiple `OnixResearch/*-lab` or fleet binaries, fans out parallel checks/arms, or branches on pass/fail/promotion gates, author and run it as a typed **Lattice Nickel DAG (`*.ncl`)** via `lattice` (calling compiled Rust CLIs directly from Lattice nodes, using native `Condition`, `Merge(All)`, and `Merge(First)` edges) rather than writing sequential Python or Bash orchestrator scripts.
- **Keep leaf helpers thin and atomic:** Python or shell scripts are strictly for single-node atomic compute/adapters (e.g., thin JSON formatting, GPU worker kernels, or single-stage unit logic), never for multi-stage pipeline orchestration, ad-hoc retry loops, or stringing together multiple lab tools.
- **Fix Lattice upstream when orchestration hits a gap:** If a workflow cannot be expressed cleanly in Lattice (e.g., missing node policy, timeout/resume behavior, or conditional merge edge case), apply the **Cross-Repo Rising-Tide Mandate** — fix it upstream in `OnixResearch/lattice` with regression tests and merge to `main` instead of falling back to Python/Bash orchestration.
