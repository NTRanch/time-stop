# CLAUDE.md — time-stop

Read `AGENTS.md` first — it is the primary instruction file for this repo.
Do not assume another instruction file was auto-loaded. If anything here
conflicts with `AGENTS.md`, surface the conflict instead of silently
weakening the repo rules in `AGENTS.md`.

## Claude Code notes

- Skills: no skills directory is shown in this repo's root listing, and
  no `.claude/skills/` slot is evidenced. Do not assume one exists.
- Memory: no `.agents/memory/` or roadmap location is evidenced in this
  repo. Do not invent one.
- Preferred verification: `cargo test` — the suite carries the
  determinism fixture (fixed trajectory hash) and the exhaustive test
  proving the one unreachable measured transition, as `AGENTS.md`
  describes. `cargo run --bin timestop-smoke` runs the scripted cycle.
