# Benchmarks

Machine: primo, 13th Gen Intel Core i7-13620H, 16 threads, 62 GiB RAM; cargo 1.100.0 (Arch rust 1:1.100.0-1).
Harness: hand-rolled on `std::time` (`benches/hot_paths.rs`, `harness = false`), zero new dependencies. Benches run in the bench (release) profile; examples run in the dev profile.
Load caveat: primo was under heavy multi-lane load when these numbers were measured (2026-11-27 night). Treat every number as a baseline, not a peak figure.


Workload definitions (the crate's canonical measured fixture, `run_measured_fixture`: Watch grant, stop, two focused girls, resume audit, nav cycle, second stop/resume):

- `measured_fixture`: one fixture run = 11 steps, repeated 201 times.
- `twin_run_determinism`: two fixture runs plus a trajectory-hash compare.

Measured (2026-11-27):

- measured_fixture: 201 reps in 13.7 ms — **68.0 µs/rep**
- twin_run_determinism: 2 runs in 133.9 µs, hashes equal

Example (`examples/headless_run.rs`): `steps=11 hash=4523bce1978eea49`, identical on re-run.
