# Dispatch & Size Report (`zenravif` / `cavif-rs`, 2026-11-23)

Baseline commit: `ad8618d` (`Merge pull request #11 from imazen/animation-avif-complete`).

## Change Summary
- **`ravif/src/av1encoder.rs`:** Changed internal helper `encode_to_av1<P>` parameter `init` from generic `impl FnOnce(&mut Frame<P>) -> core::result::Result<(), Error>` to type-erased `init: &mut dyn FnMut(&mut Frame<P>) -> core::result::Result<(), Error>`, wrapping the 3 single-use `planes` / `alpha` iterators in `Option::take()` with non-panicking `None => Ok(())` handling. Preserves all public APIs, pixel behavior, and Cargo default features.
- **`ravif/benches/encode_dispatch.rs`:** Added `zenbench` microbenchmark exercising `Encoder::encode_rgba` (YCbCr + alpha, 96x64, speed 10, 1 thread) and `Encoder::encode_gray8` on deterministic textured images.

## Before vs After (`ad8618d` vs working tree)

| Metric | Target / Config | Before | After | Delta |
|---|---|---:|---:|---:|
| `encode_to_av1` symbols (`nm -CS`, `-C strip=none`) | `x86_64` no-asm (`encode_dispatch`) | 14 (`5` u8, `9` u16) | 2 (`encode_to_av1::<u8>`, `::<u16>`) | **-12 monos** |
| Attribution ELF `.text` (`-C strip=none`) | `i265`, `--no-default-features --features threading` | `4,005,714 B` | `3,988,665 B` | `-17,049 B` |
| Stripped `encode_dispatch` ELF | `r5600g`, `--no-default-features --features threading` | `4,206,368 B` | `4,177,808 B` | **`-28,560 B`** |
| Stripped `encode_dispatch` `.text` | `r5600g`, `--no-default-features --features threading` | `4,123,300 B` | `4,094,744 B` | **`-28,556 B`** |
| Wasm32 probe raw `.wasm` (`+simd128`) | `--no-default-features`, `opt-level="s", lto=true` | `1,344,688 B` | `1,317,936 B` | **`-26,752 B`** |
| Wasm32 stripped (`wasm-tools strip --all`) | `--no-default-features`, `opt-level="s", lto=true` | `1,336,771 B` | `1,310,019 B` | **`-26,752 B` (-2.00%)** |
| Wasm32 stripped `gzip -n -9` | `--no-default-features`, `opt-level="s", lto=true` | `488,814 B` | `483,148 B` | **`-5,666 B`** |
| `zenravif_encode_96x64/rgba_ycbcr_alpha_s10` | `r5600g`, `taskset -c 4`, `--rounds=30` | `14.5 ±0.4 ms` (`422 Kpx/s`, `CV=27%`) | `13.8 ±0.3 ms` (`446 Kpx/s`, `CV=22%`) | Within noise (`-4.8%` mean) |
| `zenravif_encode_96x64/gray8_s10` | `r5600g`, `taskset -c 4`, `--rounds=30` | `3.5 ±0.1 ms` (`1.73 Mpx/s`, `CV=24%`) | `3.4 ±0.2 ms` (`1.79 Mpx/s`, `CV=25%`) | Within noise |

*Notes:* `r5600g` lacks `nasm`, so `r5600g` size/bench runs used `--no-default-features --features threading` (disclosed rather than silently dropping `asm`), `taskset -c 4`, `CARGO_BUILD_JOBS=6`, and no `-C target-cpu=native`. Native test gates on `i265` ran with default features (`asm` + `threading`). Both BEFORE and AFTER `encode_dispatch` ELFs contain `0` `vmaskmov` instructions.

## Verification (`i265`, default features)
- `cargo fmt --check -p zenravif`: pass
- `cargo clippy -p zenravif --all-targets -- -D warnings`: pass
- `cargo test --release -p zenravif --lib --tests`: `52 passed, 0 failed, 0 ignored` (`23` unit + `2` `animation_cancellation` + `1` `animation_timing` + `3` `gray_encode` + `5` `pixel_cap` + `18` `validate`)
- `ZEN_API_DOC=check cargo test --manifest-path apidoc/Cargo.toml`: pre-existing baseline (`ad8618d`) drift in `docs/public-api/zenravif.txt` (`TimedAnimFrame`, `encode_animation_*_timed`, `Error::SerializationError`); untouched by this commit, which adds or modifies zero public items.
