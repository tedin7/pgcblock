# AGENTS.md — pgcblock

## Purpose
Pure-Blood, zero-FFI (`caps: []`) BCBLK2 columnar ZSTD micro-block codec for PostgreSQL STORAGE EXTERNAL slicing plus 128-bit additive BLAKE3 multiset hashing (H128).

## Commands
- Install / setup: `blood pkg add github:tedin7/pgcblock@v0.1.1 --name=pgcblock`
- Verify: `blood check && blood test`

## Rules for Coding Agents
- Read `README.md`, `CONTRIBUTING.md`, and `skills/pgcblock/SKILL.md` before editing.
- Make minimal, surgical changes; do not refactor unrelated code.
- Preserve safety constraints (bounds checks, privacy headers, `caps: []` where declared).
- Run `blood check && blood test` after edits and report exact pass/fail results.
- Never commit secrets, credentials, or local machine paths.
