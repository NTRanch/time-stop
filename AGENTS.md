# AGENTS.md — time-stop (torogao-timestop)

## What this repo is

A clean-room, from-measurement reimplementation of the systems core of
**Time Stop** (Unity 2022.1.23f1, Mono), built for the Torogao remake
programme by Nice Thoughts Ranch. No assets, text, or code from the
studied game are included: every table in `data/timestop-dynamics.ron`
was measured from the original's behaviour and rebuilt as estate-authored
data and Rust systems, with estate-original placeholder content only.

The crate is `torogao-timestop` (workspace version 0.5.0, edition 2024,
Rust 1.85, BSD-2-Clause per `Cargo.toml`).

## What the crate models

- Two layered per-girl state machines carried as data tables: the
  6-transition reaction graph and the 9-row navigation table (exact row
  wins over the Any-state wildcard). One measured transition is declared
  but unreachable; it is carried as measured and its unreachability is
  proven by an exhaustive test, not repaired.
- The time-stop gate as an event-subscription boolean — not a timescale.
  Characters are interactable only while stopped; the toggle is refused
  without the required item or while paused.
- A consequence audit that runs exactly once per stop→resume edge.
- The seven-field save record in deterministic RON, round-trip
  byte-equal under test.
- The reduced-first roster as data: 13 members (12 walking + 1
  stationary cashier), validated at load; unknown spellings, fields, or
  row counts are typed refusals.

## Layout

- `src/` — the Rust systems; `src/main.rs` is the `timestop-smoke` bin.
- `data/` — `timestop-dynamics.ron`, the measured data tables.
- `tests/` — the test suite, including the determinism fixture.
- `docs/` — `PHORGE-PLAN.md`.
- `flake.nix` / `flake.lock` — reproducible dev environment (fleet pin).

## Build, test, run

```sh
cargo build
cargo test
cargo run --bin timestop-smoke   # scripted cycle; prints the smoke line
```

Dependencies per `Cargo.toml`: `ron = "0.8"` and workspace `serde`.

## Conventions the evidence states

- Dual-target law: the programme ships every title on native Linux and
  Android from this one crate plus its data file. Platform shells bind
  to the crate; the systems and data live here only.
- Determinism: a fixed input stream replays to a fixed trajectory hash
  (FNV-1a 64 over per-step state words). The fixture is exercised by the
  test suite, and the same hash must match on Linux and Android (the
  programme's S7 gate).
- Clean-room discipline: measured behaviour only — do not add studied-game
  assets, text, or code.

## Memory and skills

- No `.agents/memory/` directory, roadmap, or skills directory is shown
  in this repo's root listing. Do not invent one; if you learn something
  durable, ask where it should be recorded.
