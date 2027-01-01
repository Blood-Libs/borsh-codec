# `borsh_codec` — Pure Blood Zero-Alloc Borsh 1.0 Binary Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/borsh-codec/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/borsh-codec/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/borsh-codec@v0.1.0 --name borsh_codec`
> **Docs & Benchmarks:** [blood-libs.github.io/borsh-codec/](https://blood-libs.github.io/borsh-codec/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Data, Formats & Docs

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.335 ms | 0.520 ms | **Blood 1.55× faster** |
| WASM32 `Oz` gz | 6.6 KiB | 13.5 KiB | -51% |
| Native ELF / RSS | 154.3 KiB / 1860 KiB | 321.0 KiB / 2224 KiB | -52% ELF |
| LLVM Tests | 52/52 passed (1.13s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **Borsh 1.0** (Binary Object Representation Serializer for Hashing)
binary codec in pure **Blood `v0.0.26`**, interoperable byte-for-byte with
[`near/borsh-rs`](https://github.com/near/borsh-rs) (`borsh 1.9.0`) across NEAR, Solana,
and deterministic RPC wire payloads.

Core capabilities:

- **Zero-Allocation `BorshReader` (`reader.blood`, `@derive(Copy)` over `[u8]`):**
  - All Borsh 1.0 little-endian fixed primitives: `bool` (strictly `0`/`1`), `u8..u64`,
    `i8..i64`, 128-bit `U128`/`I128` (`int128.blood`), `NonZeroU8`/`u32`/`u64`, and IEEE-754
    `f32`/`f64` strictly rejecting all `NaN` bit patterns.
  - Zero-copy `read_fixed_bytes`, `read_fixed_array_16`, `read_fixed_array_32`,
    `read_bytes_view`, and SIMD UTF-8 `read_str_view` (`std.bytes.is_valid_utf8`, `0` heap
    allocations even for strings `> 23` bytes), plus owned `read_string` and `read_bytes_vec`.
  - Strict discriminant readers matching `borsh 1.9.0`: `read_option_tag` (`0 = None`,
    `1 = Some`), `read_result_tag` (`0 = Err`, `1 = Ok`), `read_enum_tag` /
    `read_enum_tag_checked`, anti-DoS `read_len` (`BorshLimits`), and `finish()` rejecting
    trailing bytes (`borsh::from_slice` semantics).
  - Anti-DoS bulk primitive vector readers (`read_u16_vec`, `read_u32_vec`, `read_i32_vec`,
    `read_u64_vec`, `read_i64_vec`, `read_f32_vec`, `read_f64_vec`) that verify remaining
    wire bytes before allocating.
- **Canonical Writers & Size Calculator (`writer.blood`):**
  - `SliceBorshWriter` (`@derive(Copy)`, 100% zero-allocation into `mut [u8]`) using SIMD
    `std.slice.copy_bytes` and intrinsic LE stores.
  - `BorshWriter` (growable `std.bytes.Bytes` with `with_capacity` and `clear` reuse).
  - `BorshSizeCalc` (`@derive(Copy)` zero-allocation wire-size calculator, parity with
    `borsh::object_length`).
  - Both writers reject `NaN` floats and lengths `> u32::MAX` (`LengthOverflow`).
- **Dynamic Schema & Value Codec (`schema.blood`):**
  - Runtime `BorshType` schema (`Unit`, `Bool`, `U8..U128`, `I8..I128`, `F32`, `F64`, `String`,
    `Bytes`, `FixedArray`, `Vec`, `Option`, `Result`, `Tuple`, `Struct`, `Enum`, `Map`, `Set`)
    and `BorshValue` AST (`Eq`, `compare_borsh_value`, `borsh_value_eq`).
  - Zero-allocation `BorshReader.skip_by_schema`, `validate_dynamic`, and
    `validate_dynamic_strict` (enforcing strictly ascending `Map`/`Set` keys without heap
    allocations).
  - `decode_dynamic`, `decode_dynamic_strict`, and `encode_dynamic` (sorting `Map`/`Set` keys
    in canonical ascending order to match `BTreeMap`/`BTreeSet`).

Design highlights:

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, zero external
  dependencies (`std` only) — compiles identically to native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` with **0 host imports**.
- **Proven zero allocations:** Verified with `@budget(max_heap_allocs: 0)` across
  `BorshReader`, `SliceBorshWriter`, `BorshSizeCalc`, `validate_dynamic`,
  `validate_dynamic_strict`, `skip_by_schema`, error paths, and full compound
  `SignedBlockChunk` stack round-trips.
- **Zero lint findings:** Passes `blood check`, `blood test --engine vm` (`52` tests), and
  `blood lint` (`0 lint findings`).

## Installation

Add `borsh_codec` to your `package.blood`:

```blood
Package {
    name: "my_rpc_node"
    src: "."
    deps: [
        Dep { name: "borsh_codec", git: "https://github.com/Blood-Libs/borsh-codec", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Decode + Re-Encode (`0` Heap Allocations)

```blood
let r: borsh_codec.BorshReader = borsh_codec.BorshReader.new(wire)
let height: u64 = r.read_u64()?
let hash: [u8] = r.read_fixed_bytes(32u64)?
let producer: [u8] = r.read_str_view()?
let has_gas_price: bool = r.read_option_tag()?
let gas_price: borsh_codec.U128 = if has_gas_price { r.read_u128()? } else { borsh_codec.U128.ZERO }
let fee_ratio: f64 = r.read_f64()?
r.finish()?

let out: [u8; 256] = [0u8; 256]
let w: borsh_codec.SliceBorshWriter = borsh_codec.SliceBorshWriter.new()
w.write_u64(mut out, height)?
w.write_fixed_bytes(mut out, hash)?
w.write_str_bytes(mut out, producer)?
if has_gas_price {
    w.write_option_some(mut out)?
    w.write_u128(mut out, gas_price)?
} else {
    w.write_option_none(mut out)?
}
w.write_f64(mut out, fee_ratio)?
let encoded: [u8] = out[0u64..w.written_len()]
```

### Zero-Alloc Dynamic Schema Validation (`validate_dynamic`)

```blood
let schema: borsh_codec.BorshType = .Struct {
    fields: [
        borsh_codec.BorshField { name: "height", ty: .U64 },
        borsh_codec.BorshField { name: "producer", ty: .String },
        borsh_codec.BorshField { name: "scores", ty: borsh_codec.BorshType.map(.String, .I64) },
    ],
}
borsh_codec.validate_dynamic_strict(schema, payload, borsh_codec.BorshLimits.default())?
let val: borsh_codec.BorshValue = borsh_codec.decode_dynamic(schema, payload)?
let canon: Vec<u8> = borsh_codec.encode_dynamic(schema, val)?
```

## Parity & Coverage vs Upstream (`borsh 1.9.0` / Borsh 1.0)

| Feature / Area | `borsh_codec` `v0.1.0` | Upstream `borsh 1.9.0` | Notes |
|---|---|---|---|
| Integers `u8..u128`, `i8..i128` (LE) | Complete (`U128`/`I128` 16B `Copy`) | Complete | Identical little-endian wire layout |
| `NonZero*` integer validation | Complete (`read_nonzero_u8`/`u32`/`u64`) | Complete | Rejects `0` with `InvalidZeroValue` |
| IEEE-754 `f32`/`f64` & `NaN` rejection | Complete (read & write) | Complete (read & write) | Preserves `-0.0`, `+0.0`, subnormals, `±Inf`; rejects all `NaN` |
| Strict `bool`, `Option`, `Result` tags | Complete (`Option: 0/1`, `Result: 0=Err/1=Ok`) | Complete | Rejects all `2..=255` tags identically |
| Strings & Bytes (UTF-8 validation) | Zero-copy SIMD `read_str_view` + owned `read_string` | Owned `String` / `Vec<u8>` | `read_str_view` performs `0` heap allocs |
| Trailing bytes rejection | Complete (`BorshReader.finish()`) | Complete (`borsh::from_slice`) | Exact remaining byte count reported |
| Anti-DoS length & depth limits | Complete (`BorshLimits` + pre-alloc checks) | `cautious` hint + `unstable__bounded` | Rejects `u32::MAX` length attacks without OOM |
| Zero-sized collection guard | Complete (`InvalidSchema` on ZST `Vec`/`Map`/`Set`) | Complete (`ENCODES_TO_ZERO_BYTES`) | Prevents unbounded zero-byte loops |
| `BTreeMap` / `BTreeSet` canonical order | Complete (`encode_dynamic` + `validate_dynamic_strict`) | Complete (`BTreeMap`/`BTreeSet` + `de_strict_order`) | Zero-alloc strict ascending key check in validator |
| Dynamic schema & validation | Complete (`BorshType`, `BorshValue`, zero-alloc `validate_dynamic`) | `unstable__schema` (`BorshSchemaContainer`) | Self-contained runtime AST & validator |
| Wire size counter | Complete (`BorshSizeCalc`, `0` alloc) | Complete (`borsh::object_length`) | Exact byte count before encoding |
| Compile-time `#[derive]` macros | Out of scope (Blood has no Rust proc-macros) | `borsh-derive` | Manual `BorshReader`/`SliceBorshWriter` enables `0`-alloc streaming |

## Known Limitations

- Blood does not use Rust-style procedural derive macros; strongly typed structs and enums
  read/write fields directly through `BorshReader`, `SliceBorshWriter`, and `BorshWriter`
  (enabling zero-allocation streaming and in-place stack round-trips), or dynamically through
  `BorshType` / `BorshValue`.
- Optional third-party Rust crate integrations from `borsh` (`ascii`, `bson`, `bytes`,
  `indexmap`, `uuid`, `rc`) are outside the zero-dependency core (`read_fixed_array_16` covers
  raw 16-byte UUID wire payloads).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `borsh` 1.9.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`10608522705421998731`), ABBA interleaving, and `5×` liveness gates. Full harness and all 270 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 267-borsh-codec Benchmark Workload (Borsh 1.0 Decode + Re-Encode Round-Trip)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.335 ms/call | 0.520 ms/call | **Blood 1.55× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1860 KiB | 2224 KiB | -16% |
| **Native ELF binary** (stripped release) | 154.3 KiB | 321.0 KiB | -52% |
| **Release build time** (cold) | 2.8s | 4.2s | 1.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.354 ms/call | 0.773 ms/call | **Blood 2.18× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 19.1 KiB / **7.3 KiB** | 38.8 KiB / 14.3 KiB | -49% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 15.7 KiB / **6.6 KiB** | 31.1 KiB / 13.5 KiB | -51% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=52 executed=52 passed=52 failed=0 skipped=0 refused=0` (1.13s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.55× faster natively** (`0.335 ms` vs `0.520 ms`) and **Blood is 2.18× faster in WASM32** (-51% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -16% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
Upstream attribution (`near/borsh-rs` `borsh 1.9.0`) and Borsh 1.0 specification details are
documented in [`NOTICE.md`](NOTICE.md).
