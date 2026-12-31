# Changelog

All notable changes to `borsh_codec` (`Blood-Libs/borsh-codec`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **128-Bit Integers (`int128.blood`):**
  - `@derive(Copy, Eq, Hash, Default)` `U128` and `I128` (`Ord`, `Show`, `from_le_bytes`,
    `to_le_bytes`, `from_be_bytes`, `to_be_bytes`, `from_halves`, `wrapping_add`, `wrapping_sub`)
    for complete Borsh 1.0 `u128`/`i128` little-endian parity.
- **Constants, Limits & Error Taxonomy (`error.blood`):**
  - Borsh 1.0 constants (`BORSH_OPTION_NONE=0`, `BORSH_OPTION_SOME=1`, `BORSH_RESULT_ERR=0`,
    `BORSH_RESULT_OK=1`, `BORSH_MAX_U32_LEN`), anti-DoS `BorshLimits` (`default`, `strict`,
    `unlimited`), and `@derive(Copy, Eq, Show)` `BorshError`.
- **Zero-Allocation Reader (`reader.blood`):**
  - `@derive(Copy)` `BorshReader` over `[u8]` with strict `read_bool`, `read_u8..read_u128`,
    `read_i8..read_i128`, `read_nonzero_u8`/`u32`/`u64`, NaN-rejecting `read_f32`/`read_f64`,
    zero-copy `read_fixed_bytes`, `read_fixed_array_16`, `read_fixed_array_32`,
    `read_bytes_view`, SIMD UTF-8 `read_str_view`, owned `read_string`/`read_bytes_vec`,
    strict `read_option_tag`/`read_result_tag`/`read_enum_tag_checked`, anti-DoS `read_len`,
    trailing-byte check `finish()`, and bulk primitive vector readers (`read_u16_vec`,
    `read_u32_vec`, `read_i32_vec`, `read_u64_vec`, `read_i64_vec`, `read_f32_vec`,
    `read_f64_vec`).
- **Canonical Writers & Size Calculator (`writer.blood`):**
  - Zero-allocation `SliceBorshWriter` (`mut [u8]`), growable `BorshWriter` (`std.bytes.Bytes`),
    and zero-allocation `BorshSizeCalc` (`borsh::object_length` parity), all strictly rejecting
    `NaN` floats and `> u32::MAX` lengths.
- **Dynamic Schema & Value Codec (`schema.blood`):**
  - `BorshType` (`Unit`, `Bool`, `U8..U128`, `I8..I128`, `F32`, `F64`, `String`, `Bytes`,
    `FixedArray`, `Vec`, `Option`, `Result`, `Tuple`, `Struct`, `Enum`, `Map`, `Set`),
    `BorshValue` (`Eq`, `compare_borsh_value`, `borsh_value_eq`), zero-allocation
    `skip_by_schema` / `skip_by_schema_strict` / `validate_dynamic` / `validate_dynamic_strict`,
    plus `decode_dynamic` / `decode_dynamic_strict` / `encode_dynamic` (with canonical ascending
    `Map`/`Set` sorting and ZST collection rejection).
- **Verification Suite (`codec_tests.blood`, `schema_tests.blood`, `budget_property_tests.blood`):**
  - 52 BIR VM tests covering all primitives, `U128`/`I128`, `NaN` rejection, exhaustive
    `2..=255` invalid `bool`/`Option`/`Result` checks, UTF-8 errors, trailing bytes, anti-DoS
    `u32::MAX` length attacks, NEAR/Solana compound transaction structs, dynamic schemas,
    5 `@budget(max_heap_allocs: 0)` zero-allocation proofs, `std.Tape` property tests, and
    zero-trap fuzzing.
