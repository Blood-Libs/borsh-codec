# NOTICE

`borsh_codec` (`Blood-Libs/borsh-codec`) is an independent, clean-room pure Blood
implementation of the **Borsh 1.0 (Binary Object Representation Serializer for Hashing)**
wire specification (<https://borsh.io/>), providing zero-allocation `@derive(Copy)`
decoding (`BorshReader`), zero-allocation slice encoding (`SliceBorshWriter`), growable
encoding (`BorshWriter`), exact wire-size calculation (`BorshSizeCalc`), and dynamic
schema validation/encoding/decoding (`BorshType` / `BorshValue`).

## Upstream Reference Studied

- **Project:** `near/borsh-rs` (crate `borsh` `1.9.0`)
  - **Repository:** <https://github.com/near/borsh-rs>
  - **Crates.io `borsh 1.9.0` VCS SHA (`.cargo_vcs_info.json`):** `ebb66bd6b1ff60fa480ad8b945fb4222016af2c8`
  - **Upstream Git `HEAD` inspected:** `5dd442c91cf8452ff37ec41ea644be4debec2abf`
  - **Original Authors / Copyright:** Near Inc `<hello@near.org>` and `borsh-rs` contributors
  - **Original License:** `MIT OR Apache-2.0`

## Specification & Wire Invariants Verified Against `borsh 1.9.0`

- **Borsh 1.0 Specification (<https://borsh.io/>):**
  - Fixed-width little-endian integers: `u8`, `i8`, `u16`, `i16`, `u32`, `i32`, `u64`, `i64`,
    `u128` (`U128`), `i128` (`I128`), plus `NonZeroU8` / `NonZeroU32` / `NonZeroU64` zero
    rejection (`InvalidZeroValue`).
  - IEEE-754 little-endian `f32` and `f64` strictly disallowing all `NaN` bit patterns on both
    serialization and deserialization (`NanNotAllowed`), while preserving `-0.0`, `+0.0`,
    subnormals, and `±Infinity` bit-for-bit.
  - Strict 1-byte `bool` (`0 = false`, `1 = true`; `2..=255` rejected with `InvalidBool`).
  - Strict 1-byte `Option` tag (`0 = None`, `1 = Some`; `2..=255` rejected with
    `InvalidOptionTag`).
  - Strict 1-byte `Result` tag matching `borsh 1.9.0` (`src/de/mod.rs` & `src/ser/mod.rs`):
    **`0 = Err`**, **`1 = Ok`** (`2..=255` rejected with `InvalidResultTag`).
  - 1-byte enum variant discriminants (`u8`) with checked variant-count validation
    (`InvalidVariantTag`).
  - Fixed-size arrays `[T; N]` encoded without length prefix; dynamic vectors, byte blobs, and
    UTF-8 strings prefixed with `u32` little-endian element/byte count (`LengthOverflow` above
    `u32::MAX`).
  - Zero-copy SIMD UTF-8 validation (`std.bytes.is_valid_utf8`) for `read_str_view` and
    `std.bytes.to_str` for owned `read_string` (`InvalidUtf8`).
  - Exact trailing-byte rejection via `BorshReader.finish()` (`TrailingBytes`, matching
    `borsh::from_slice`).
  - Anti-DoS length and nesting depth bounds (`BorshLimits`) plus zero-sized-element collection
    rejection (`Vec<()>`, `Map<(), V>`, `Set<()>` -> `InvalidSchema`, matching
    `ENCODES_TO_ZERO_BYTES` / `check_zst_*` in `borsh 1.9.0`).
  - Canonical strictly ascending key ordering for `Map` (`BTreeMap`) and `Set` (`BTreeSet`) on
    dynamic encoding (`encode_dynamic`) and optional strict-order validation
    (`validate_dynamic_strict` / `decode_dynamic_strict`, matching `de_strict_order`).

## Upstream Compatibility Notes (`borsh 1.9.0`)

- `borsh 1.9.0` supports `#![no_std]` with `default-features = false, features = ["derive"]`,
  using `extern crate alloc` and its internal `nostd_io` module (`Read` for `&[u8]`, `Write`
  for `Vec<u8>` and `&mut [u8]`), compiling cleanly to Linux x86_64 and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- `borsh_codec` achieves full wire parity in pure Blood (`caps: []`, `0 unsafe`, `0` external
  dependencies) with zero-allocation `@derive(Copy)` `BorshReader`, `SliceBorshWriter`,
  `BorshSizeCalc`, `validate_dynamic`, and `skip_by_schema` proven under
  `@budget(max_heap_allocs: 0)`.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
