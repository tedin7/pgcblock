<p align="center">
  <a href="https://tedin7.github.io/pgcblock/">
    <img src="site/headline.png" alt="pgcblock" width="838">
  </a>
</p>

<p align="center">
  <a href="https://tedin7.github.io/pgcblock/"><strong>Website</strong></a> ·
  <a href="#install">Install</a> ·
  <a href="skills/pgcblock/SKILL.md">Agent Skill</a> ·
  <a href="JOIN.md">Join</a> ·
  <a href="docs/ROADMAP.md">Roadmap</a> ·
  <a href="llms.txt">llms.txt</a>
</p>

# pgcblock

[![BloodPkg](https://bloodpkg.org/badge/tedin7/pgcblock.svg)](https://bloodpkg.org/pkg/tedin7/pgcblock/)

<p align="center">
  <a href="https://tedin7.github.io/pgcblock/">
    <picture>
      <source srcset="site/demo.webp" type="image/webp">
      <img src="site/headline.png" width="800" alt="pgcblock live demo preview">
    </picture>
  </a>
</p>

Pure-Blood, zero-FFI, capability-free (`caps: []`) library implementing:

1. **`BCBLK2` per-column ZSTD micro-block codec** (`codec.blood`) with an inline column directory designed for PostgreSQL `STORAGE EXTERNAL` single-column slicing (`SELECT substring(payload FROM off FOR len)` / `detoast_attr_slice`).
2. **`CanonicalRow` deterministic binary encoder & `MultisetHash128`** (`h128.blood`): 128-bit additive BLAKE3 multiset hash modulo `2^128` with mandatory NULL tags, canonical IEEE-754 floats, microsecond `timestamptz`, and RFC 8785 (JCS) key-sorted whitespace-free JSON canonicalization, plus **`RawBitExactHash`** (256-bit BLAKE3 over exact raw bytes with zero normalization for PG-to-PG `BCBLK2` block identity checks).

Independent project, not part of Blood.

## Install

```sh
blood pkg add github:tedin7/pgcblock@v0.1.1 --name=pgcblock
```

## Usage

```blood
let ids = Vec.new<i64>()
ids.push(100i64)
ids.push(101i64)

let cols = Vec.new<pgcblock.BlockColumn>()
cols.push(pgcblock.BlockColumn { col_id: 1u16, data: .I64Delta { values: ids } })

let enc = pgcblock.encode_block(cols.view_of())?
let dec = pgcblock.decode_block(enc.payload.view_of(), enc.col_directory.view_of())?

let row = pgcblock.CanonicalRow.new()
row.push_i64(.Some(100i64))
let h = pgcblock.MultisetHash128.zero()
h.update_row(row)
```

## Capabilities & Safety

- `caps: []` — no capabilities and no `grants` required (pure computation; zero I/O, zero network, zero filesystem).
- Zero `unsafe`, zero FFI.
- Explicit `Limits` enforced on untrusted inputs (`max_rows`, `max_cols`, `max_uncompressed_bytes`, `max_dict_entries`, `max_string_bytes`, `max_json_depth`).
- Typed `Error` enum with no panics on malformed or truncated payloads.

## Supported `BCBLK2` Column Types

| Kind | Encoding |
|---|---|
| `I64Delta` | First `i64` LE + ZigZag LEB128 deltas (monotonic IDs) |
| `I64Delta2` | First `i64` LE + first delta + ZigZag LEB128 delta-of-deltas (microsecond timestamps) |
| `DictStr` | UTF-8 string dictionary + optional LSB-first NULL bitmap + varint indices |
| `BoolBitmap` | Bitpacked LSB-first booleans with zero-checked padding |
| `I32Delta` | First `i32` LE + ZigZag LEB128 deltas |
| `OptI32` | LSB-first NULL bitmap + delta-encoded non-NULL `i32` values |
| `F64Raw` | Optional NULL bitmap + bit-exact IEEE-754 `u64` LE values |

Each column stream is compressed independently with `std.compress.zstd` (checksum + content size enabled) and carries its own `row_count: u32` LE header, so `decode_column(slice, col_kind)` decodes a single sliced column without touching the rest of the block.

## Limits & Notes

- Default `max_rows = 65_536`, `max_cols = 1_024`, `max_uncompressed_bytes = 64 MiB`.
- `CanonicalRow.push_f64` normalizes `-0.0` to `+0.0` and all NaNs to `0x7ff8_0000_0000_0000`; `F64Raw` in the columnar codec preserves exact IEEE-754 bit patterns.
- JSON canonicalization (`canonicalize_json`) follows RFC 8785 UTF-16 key ordering and deduplicates object keys (last wins) for PostgreSQL `jsonb` parity.

## Development

```sh
blood check --all-errors .
blood test --dev .
blood test --release .
blood lint .
```

## License

MIT — see [LICENSE](LICENSE).

Developed with AI assistance.

---

## Agent Skill

Give your coding agent exact knowledge of `pgcblock`:

```sh
npx skills add tedin7/pgcblock
```

## Help build it

Pick an open issue at [https://github.com/tedin7/pgcblock/issues](https://github.com/tedin7/pgcblock/issues) or read [JOIN.md](JOIN.md), then send your agent:

> Clone `https://github.com/tedin7/pgcblock`, install the skill (`npx skills add tedin7/pgcblock`), read `AGENTS.md`, pick an open `good first issue`, implement the smallest tested fix (`blood check && blood test`), and open a PR summary.
