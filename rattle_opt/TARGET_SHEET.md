<!-- SPDX-License-Identifier: BSD-3-Clause -->
# SUNDIALS Rattlecage Target Sheet (`rattle_opt/TARGET_SHEET.md`)

## 1. Repository & Upstream Policy
- **Upstream URL:** `https://github.com/LLNL/sundials` (`v7.9.0`, commit `312fc0f`)
- **Root License:** `BSD-3-Clause` (`sundials/LICENSE`, LLNS / UMBC / SMU / SUNDIALS contributors; `sundials/NOTICE` records DOE Contract `DE-AC52-07NA27344`)
- **Per-File License Audit:**
  - `src/nvector/serial/nvector_serial.c`: `SPDX-License-Identifier: BSD-3-Clause`
  - `include/nvector/nvector_kokkos.hpp`: `SPDX-License-Identifier: BSD-3-Clause`
  - `test/unit_tests/nvector/test_nvector.c`: `SPDX-License-Identifier: BSD-3-Clause`
- **Upstream Style & Contribution Policy (`CONTRIBUTING.md`, `AGENTS.md`, `.clang-format`):**
  - C standard: C99 (`CMAKE_C_STANDARD=99`); C++ standard: C++14+ (`C++20` with Kokkos `5.3.99`).
  - Precision/index options: `SUNDIALS_PRECISION` ∈ `{SINGLE, DOUBLE, EXTENDED}` (`sunrealtype`), `SUNDIALS_INDEX_SIZE` ∈ `{32, 64}` (`sunindextype`).
  - Warning gate: `SUNDIALS_ENABLE_ALL_WARNINGS=ON` (`-Wall -Wpedantic -Wextra -Wshadow -Wwrite-strings -Wcast-align -Wdisabled-optimization -Wvla -Walloca -Wduplicated-cond -Wduplicated-branches -Wunused-macros -Wunused-local-typedefs -Wundef -Wmissing-declarations -Wcast-qual`).
  - Commits require Developer Certificate of Origin sign-off (`git commit -s`).
- **Verdict:** **PASS** — permissive `BSD-3-Clause` throughout root license and target files; clean-room Rattle implementation under `rattle_opt/` and standalone native C/C++ backport on `perf/rattle-opt` (`a6fbeba`) with zero Rattle dependencies.

## 2. Target Kernels, Upstream Line Map & Numerical Contract
All five kernels operate on `sunrealtype` = `double` (`f64`), primary workload `N = 65536` (and small cache-resident `N = 1000`).

| Kernel | Upstream Symbols & Locations (`v7.9.0`, `312fc0f`) | Regime | Contract | Workload |
|---|---|---|---|---|
| `wrms_norm_f64` | `N_VWSqrSumLocal_Serial` (`src/nvector/serial/nvector_serial.c:650–669`) + `N_VWrmsNorm_Serial` (`:641–648`) + `N_VWrmsNormVectorArray_Serial` (`:1232–1266`); `N_VWSqrSumLocal_Kokkos` (`include/nvector/nvector_kokkos.hpp:107–125`) + `N_VWrmsNorm_Kokkos` (`:463–468`) | **Regime C** (FP reassociation) | `sqrt(sum_i ((x[i]*w[i])^2) / n)`, `0.0` if `n == 0`. Rattle `opt` uses 4× unrolled AVX2 `f64x4` FMA (16 doubles/iter + 4-wide + scalar FMA tail). Native C uses 8-accumulator pairwise sum (`v_wsqr_sum_serial`). Parity gate: `rel < 1e-13` vs sequential oracle. | `N = 65536`, `N = 1000` |
| `wl2_norm_f64` | `N_VWL2Norm_Serial` (`src/nvector/serial/nvector_serial.c:725–744`); `N_VWL2Norm_Kokkos` (`include/nvector/nvector_kokkos.hpp:457–460`) | **Regime C** (FP reassociation) | `sqrt(sum_i ((x[i]*w[i])^2))`, reusing `wsqr_sum_f64_{base,opt}` / `v_wsqr_sum_serial`. Parity gate: `rel < 1e-13` vs sequential oracle. | `N = 65536`, `N = 1000` |
| `max_norm_f64` | `N_VMaxNorm_Serial` (`src/nvector/serial/nvector_serial.c:622–639`); `N_VMaxNorm_Kokkos` (`include/nvector/nvector_kokkos.hpp:354–370`) | **Regime B** (exact `opt ≡ base`) | Exact `0 ULP` IEEE-754 absmax monoid (`dsp_core::FloatMinMax`): `max(0.0, max_i |x[i]|)`; maps all-`-0.0` / empty input to `+0.0`; ignores `NaN`. | `N = 65536`, `N = 1000` |
| `min_quotient_f64` | `N_VMinQuotient_Serial` (`src/nvector/serial/nvector_serial.c:833–863`); `N_VMinQuotient_Kokkos` (`include/nvector/nvector_kokkos.hpp:392–422`) | **Regime B** (exact `0 ULP`) | Exact `0 ULP` vs sequential oracle: skips `denom[i] == 0.0` (including `-0.0`); returns `SUN_BIG_REAL` (`DBL_MAX = 0x7fefffffffffffff`) when `n == 0` or every `denom[i] == 0.0`; preserves `+Inf` if all nonzero quotients overflow. Rattle `opt` uses 4× unrolled branchless `+inf` sentinel. | `N = 65536` (`6616` exact `0.0` = `10.10%`), `N = 1000` |
| `constr_mask_f64` | `N_VConstrMask_Serial` (`src/nvector/serial/nvector_serial.c:800–831`); `N_VConstrMask_Kokkos` (`include/nvector/nvector_kokkos.hpp:214–239`) | **Regime B** (exact `0 bit diff`) | Exact `0 bit diff` on `m[]` (`1.0` on violation, `0.0` otherwise) and exact `all_ok` (`1`/`SUNTRUE` if 0 violations, `0`/`SUNFALSE` if any violated) across all 5 codes `c[i] ∈ {-2, -1, 0, +1, +2}` and `x[i] < 0, == 0, > 0` (including `c = ±2, x = 0` violating and `c = ±1, x = 0` passing). | `N = 65536`, `N = 1000` |

## 3. Frozen Oracle & Independent Reference (`oracle/SHA256SUMS.txt`)
- All 10 original oracle `.bin` files (`wrms_norm`, `min_quotient`, `constr_mask`) remain **byte-identical** (verified via `sha256sum -c oracle/SHA256SUMS.txt`).
- Appended 3 deterministic `.bin` files (`ref_wl2_norm.bin`, `in_maxnorm_x.bin`, `ref_max_norm.bin`) for the newly proved `wl2_norm_f64` and `max_norm_f64` kernels.
- Independent 80-digit Python `decimal.Decimal` reference verified all 5 kernels (see `FLOW_LEDGER.md` §7).

## 4. C ABI Surface (`include/sundials_rattle.h`, `src/lib.rt`)
- `double sundials_rattle_wrms_norm_f64_{base,opt}(const double* x, size_t x_len, const double* w, size_t w_len);`
- `double sundials_rattle_wl2_norm_f64_{base,opt}(const double* x, size_t x_len, const double* w, size_t w_len);`
- `double sundials_rattle_max_norm_f64_{base,opt}(const double* x, size_t x_len);`
- `double sundials_rattle_min_quotient_f64_{base,opt}(const double* num, size_t num_len, const double* denom, size_t denom_len);`
- `uint32_t sundials_rattle_constr_mask_f64_{base,opt}(const double* c, size_t c_len, const double* x, size_t x_len, double* m, size_t m_len);`

## 5. Execution Matrix, Stack Budget & Branches
- **Host:** Linux x86-64, AMD Ryzen 9 7900X3D (AVX2 + AVX-512), GCC 16.2.1, Clang 23.1.5, Zig 0.17.1, `qemu-aarch64-static` 11.1.3, Kokkos `5.3.99` (`OPENMP;SERIAL`, C++20, `ZEN4`).
- **Proved Rattle crate (`feature/rattle-opt`):** 0-axiom `#![total]` proved `x86_64-linux` AVX2 kernels built into `libsundials_rattle.so` (`rattle_join`, `o3 = True, whole_program = True`), `0 B` static stack frame across all 10 kernels, `0 ud2` traps.
- **Native C/C++ backport (`perf/rattle-opt`, commit `a6fbeba` off `main` `312fc0f`):** standalone portable C99 + Kokkos C++ with zero `rattle_opt/` files and zero Rattle dependencies; tested on GCC 16 (Release double/64-bit, single/32-bit, extended), Clang 23 (ASan+UBSan, Release), Kokkos OpenMP (1 & 4 threads), and ARM64 (`aarch64-linux-musl` under both default FMA, `-ffp-contract=fast`, and `-ffp-contract=off`).
- **Stack Budget:** `<= 256 B` static frame per kernel (all 10 Rattle kernels: `0 B`; all native C kernels: `0–8 B` on Clang `-O3 -march=znver4`, `8–96 B` on GCC `-O3`, `8–192 B` on GCC `-O3 -march=znver4`).
