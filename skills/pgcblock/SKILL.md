---
name: pgcblock
description: Encode/decode BCBLK2 columnar micro-blocks for PostgreSQL STORAGE EXTERNAL slicing and compute canonical H128 BLAKE3 multiset hashes with pgcblock.
---

# pgcblock

Pure-Blood, zero-FFI (`caps: []`) BCBLK2 columnar ZSTD micro-block codec for PostgreSQL STORAGE EXTERNAL slicing plus 128-bit additive BLAKE3 multiset hashing (H128).

Install:
```sh
blood pkg add github:tedin7/pgcblock@v0.1.1 --name=pgcblock
```

Verify:
```sh
blood check && blood test
```

## When to use
- Compressing columnar batches (`I64Delta`, `DictStr`, etc.) into byte-identical `BCBLK2` blocks with an inline column directory for `substring(payload FROM off FOR len)`.
- Computing order-independent 128-bit additive BLAKE3 hashes via `CanonicalRow` and `MultisetHash128` (including JCS RFC 8785 JSON canonicalization).
- Checking raw byte equality across PG-to-PG transfers with `RawBitExactHash`.

## Key rules
- Keep `caps: []`, zero FFI, and zero `unsafe`.
- Respect safety bounds (`DEFAULT_MAX_ROWS`, `DEFAULT_MAX_COLS`, `DEFAULT_MAX_UNCOMPRESSED_BYTES`, `DEFAULT_MAX_JSON_DEPTH`).
- Run `blood check && blood test` after edits.

