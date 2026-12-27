<!-- SPDX-License-Identifier: BSD-3-Clause -->
# SUNDIALS Rattlecage Flow Ledger (`rattle_opt/FLOW_LEDGER.md`)

## 1. License & Upstream Policy Audit
- **Target Repository:** `LLNL/sundials` (`v7.9.0`, `main` = `312fc0f`)
- **Branches:**
  - `feature/rattle-opt`: proved Rattle crate, FFI harness, frozen oracle, and verification gates (`rattle_opt/` only; zero edits to upstream SUNDIALS files).
  - `perf/rattle-opt` (`a6fbeba`, branched off `main` `312fc0f`): standalone portable C99/C++ native backport touching only `src/nvector/serial/nvector_serial.c`, `include/nvector/nvector_kokkos.hpp`, and `test/unit_tests/nvector/test_nvector.c` (verified `0` `rattle_opt/` files and `0` Rattle references).
- **Upstream License:** `BSD-3-Clause` (`LICENSE`, `src/nvector/serial/nvector_serial.c`, `include/nvector/nvector_kokkos.hpp`, `test/unit_tests/nvector/test_nvector.c`).
- **Verdict:** **PASS** — clean-room Rattle implementation & proofs licensed `BSD-3-Clause`; native backport is standalone C/C++ (never claimed formally verified) with DCO sign-off (`git commit -s`).

## 2. Shared `@rattle_dsp_proofs//dsp_core` Reuse (`3721009d4`, 2026-12-27)
- **Rattle primitives imported directly from `dsp_core`:** `add64`, `div64`, `mul64`, `sub64` (tests), `fir_mac_fma64`, `fir_mac_fma_f64x4`, `hsum4_f64x4`, `load_f64x4`, `store_f64x4`, `sqrt64_total`.
- **AnTT specs & lemmas imported directly from `Rattle.dsp_core.specs`:**
  - `Lanes.{lane_f64, clane_f64, zero64, one64}`
  - `Dot.{dot_seq_q, dot_lane4_q, fir_mac_fma64}`
  - `Geom.{aabb_max_spec, hsum4_f64}`
  - `Lemmas.InterpAlgebra.three_halves64`
  - `Lemmas.Canon.{canon, canon_cond}`
  - `Lemmas.DotAlgebra.{dot_4way_eq_seq_q, dot16_eq_seq_q}`
  - `Lemmas.FloatMinMax.{is_nonneg_float, float_nonneg_eq, float_nonneg_eq_refl, float_nonneg_eq_sym, float_nonneg_eq_trans, absmax_step, absmax_step_nonneg, amax_nonneg, eq_absmax_step_congr, eq_absmax_step_swap, eq_amax_assoc, eq_amax_comm, eq_amax_congr}`
  - `Lemmas.SqrtMono.sqrt64_mono_le`
  - `Lemmas.ErrorExamples.hsum4_f64_near`
  - `Lemmas.SimdLanes.{get_or-map-lt, splat_lane_eq}`
  - `Lemmas.SimdLanes64.{elem_lane_f64, lane_f64_set_same, lane_f64_set_other, simd_abs64, simd_add64_cc, simd_cmp64, simd_div64, simd_le64, simd_lt64, simd_mul64, simd_op64, simd_select64}`
  - `Lemmas.{ErrorFloats, ErrorLinear, Estimate, Near}`
- **Cross-repo & `dsp_core` duplicate scan (`dup_scan.py --min 2`):**
  - Eliminated prior cross-repo collisions (`add_f64x4-returns`, `mul_f64x4-returns`, `splat_f64x4-returns`) by reusing `dsp_core::SimdLanes64` / `SimdLanes::splat_lane_eq` and replacing local `hsum_f64x4`, `sd_f64_one`, `sd_f64_three_halves`, and `sd_get_or_*` with `dsp_core`.
  - Result: **0 `DUPLICATE OF dsp_core`** and **0 cross-repo collisions** across `zokkos-13/*/rattle_opt`.

## 3. Formal Proof Inventory (`//sundials_kernels:sundials_kernels`)
- **Crate posture:** `#![total]`, `proved = True`, **0 axioms**, **0 `unproved`**, **0 `unsafe`** in `sundials_kernels/src/lib.rt` and `dsp_core`.

### 3.1 Regime B — Exact IEEE-754 Binary64 Functional & Equivalence Proofs
| Symbol / Theorem | Contract / Property |
|---|---|
| `wrms_norm_f64_base` & `wrms_norm_f64_opt` | `canonicalize result ≡ wrms_norm_{base,opt}_f64 x w n` (`0.0` if `n == 0`, else `sqrt(wsqr_sum / of_int n)`) |
| `wl2_norm_f64_base` & `wl2_norm_f64_opt` | `canonicalize result ≡ wl2_norm_{base,opt}_f64 x w n` (`sqrt(wsqr_sum)`), sharing `wsqr_sum_f64_{base,opt}` |
| `max_norm_f64_base` & `max_norm_f64_opt` | **Exact IEEE-754 `opt ≡ base` (`float_nonneg_eq result (max_norm_seq_f64 x n)`):** 4× unrolled AVX2 `f64x4` absmax proved equivalent to sequential scalar for ALL lengths and ALL IEEE-754 values (including `±0.0`, `±Inf`, `NaN`) directly via `dsp_core::FloatMinMax` |
| `min_quotient_f64_base` & `min_quotient_f64_opt` | `canonicalize result ≡ canonicalize (min_quot_{seq,opt}_f64 num denom n)` — 4× unrolled branchless `f64x4` `+inf` sentinel (16 doubles/iter + 4-wide + scalar tail) |
| `min_quot_{base,opt}_all_zero_eq_dbl_max` | If `∀ k < n, denom[k] == 0.0` (including `n == 0`), both `base` and `opt` return exact `sd_dbl_max` (`0x7fefffffffffffff`) |
| `constr_mask_f64_base` & `constr_mask_f64_opt` | **Exact lane-for-lane `opt ≡ base`:** identical postconditions `length m.new ≡ n`, `∀ k < n, lane_f64 m.new k ≡ constr_mask_elem_f64 c[k] x[k]`, and `result ≡ constr_all_ok_u32 c x n` (4× unrolled AVX2) |
| `wl2_norm_mono_le` | IEEE-754 monotonicity `s1 ≤ s2 → sqrt(s1) ≤ sqrt(s2)` via `dsp_core::SqrtMono::sqrt64_mono_le` |

### 3.2 Exact `ℚ` Mathematical & Algebraic Theorems (0 axioms)
| Theorem | Statement |
|---|---|
| `wrms_sq_nonneg_q` | `𝟘 ≤ℚ wrms_sq_q x w n` |
| `wrms_sq_scale_q` | `wrms_sq_q (λ k. α * x k) w n ≡ α² * wrms_sq_q x w n` |
| `wrms_4way_eq_seq_q` | 4-way striped `wrms_sq_lane4_q` sum equals sequential `wrms_sq_q x w (b * 4)` (via `dsp_core::DotAlgebra::dot_4way_eq_seq_q`) |
| `wrms_opt_eq_seq_q` | Full arbitrary-length `16`-wide + `4`-wide + tail `wrms_sq_opt_q x w n ≡ wrms_sq_q x w n` (via `dsp_core::DotAlgebra::dot16_eq_seq_q`) |
| `min_quotient_le_elem_q` | `∀ k < n, den k ≢ 𝟘 → min_quot_q num den init n ≤ℚ num k * inv (den k)` |
| `min_quotient_scale_pos_q` | `𝟘 <ℚ k → min_quot_q (λ i. k * num i) den (k * init) n ≡ k * min_quot_q num den init n` |
| `constr_mask_sound_q` | Exact soundness across all 5 SUNDIALS codes `c ∈ {0, +1, -1, +2, -2}` |

### 3.3 Regime C `ℝ` Forward Rounding-Error Bounds (`Near`/`Estimate`, 0 axioms)
| Theorem | Bound |
|---|---|
| `wrms_mac_fma64_near` | `Near (s_acc + (s_x * s_w)²) (ulp binary64 * (s_acc + 4 * (s_x * s_w)²)) (fma(x*w, x*w, acc)) (acc + (x*w)²)` |
| `wrms_hsum4_near` | 4-lane horizontal combine bound reused directly from `dsp_core::ErrorExamples::hsum4_f64_near` |
| `constr_prod_near` | `Near (s_c * s_x) (ulp binary64 * (s_c * s_x)) (mul binary64 c x) (real c * real x)` |
| `min_quotient_div_near` | `Near s_q (ulp binary64 * s_q) (div binary64 num den) z` |

## 4. Planted-Bug Verification (RED → GREEN)

### 4.1 Proved Rattle Crate (`//sundials_kernels:all`)
| Check | Planted Mutation | Verdict | Revert Verdict |
|---|---|---|---|
| **Rattle Bug 1** | `absmax_step_f64x4`: drop `.abs()` (`let ax = vx;`) | **RED (Exit 1)** — `absmax_step_f64x4` theorem rejected (`no field abs-ax`) | **GREEN (Exit 0)** |
| **Rattle Bug 2** | `min_quot_step_f64x4`: replace `vinf` with `vzero` | **RED (Exit 1)** — `min_quot_step_f64x4` theorem rejected (`expected vinf, found vzero`) | **GREEN (Exit 0)** |
| **Rattle Bug 3** | `constr_mask_step_f64x4`: flip `prod.simd_le(vzero)` → `prod.simd_lt(vzero)` | **RED (Exit 1)** — `constr_mask_step_f64x4` theorem rejected (`no field simd_le`) | **GREEN (Exit 0)** |
| **Rattle Bug 4** | `wrms_mac_fma64_near`: tighten `whole 4` → `whole 2` | **RED (Exit 1)** — `ErrorLinear.linear` rejected (`NotByTheseFacts`) | **GREEN (Exit 0)** |

### 4.2 Native C/C++ Backport (`perf/rattle-opt`, `a6fbeba`)
| Check | Planted Mutation | Initial Upstream Test Result | Catching Test & Final Verdict |
|---|---|---|---|
| **Native Bug 1** | `nvector_serial.c` `N_VConstrMask_Serial`: `prod <= ZERO` → `prod < ZERO` | **Survived upstream (`rc=0`)** — upstream `Test_N_VConstrMask` Case 2 only tested `i % 5`, omitting `c = ±2, x = 0`! | Added `c = -2, x = 0` & `c = +2, x = 0` to `Test_N_VConstrMask` Case 2 in `test_nvector.c` → **RED (`rc=1`, `FAILED test -- N_VConstrMask Case 2`)** → **GREEN** |
| **Native Bug 2** | `nvector_serial.c` `N_VMinQuotient_Serial`: drop `any_nz ? min : SUN_BIG_REAL` fallback | Caught | `test_nvector_serial 1000 0` → **RED (`rc=2`, `N_VMinQuotient Case 2` + `Local Case 2`)** → **GREEN** |
| **Native Bug 3** | `nvector_serial.c` `N_VMaxNorm_Serial`: drop `SUNRabs` in 8-way loop | Caught | `test_nvector_serial 1000 0` → **RED (`rc=2`, `N_VMaxNorm Case 2` + `Local`)** → **GREEN** |
| **Native Bug 4** | `nvector_serial.c` `v_wsqr_sum_serial`: drop tail loop | Not caught by `N=1000` (multiple of 8) | `test_nvector_serial 1003 0` → **RED (`rc=6`, `N_VWrmsNorm`, `N_VWL2Norm`, `N_VWrmsNormVectorArray`)** → **GREEN** |
| **Native Bug 5** | `nvector_kokkos.hpp` `N_VConstrMask_Kokkos`: `prod <= 0.0` → `prod < 0.0` | **Survived upstream (`rc=0`)** | New `Test_N_VConstrMask` Case 2 in `test_nvector.c` → `test_nvector_kokkos.OPENMP 1000 0` **RED (`rc=2`)** → **GREEN** |

## 5. Binary Audit (`build/libsundials_rattle.so`)
- **Exported C ABI `T` symbols (`nm -D`):** all 10 `sundials_rattle_{wrms_norm,wl2_norm,max_norm,min_quotient,constr_mask}_f64_{base,opt}` present.
- **Disassembly audit (`objdump -d`):** **0 `ud2`** and **0 B static stack frame** (`sub $..., %rsp` absent) across all 10 internal `sundials_kernels::*` bodies and export wrappers:
  - `wrms_norm_f64_opt`: `101` `%ymm`, `15` `vfmadd`, `0` `ud2`, `0 B` stack.
  - `wl2_norm_f64_opt`: `101` `%ymm`, `15` `vfmadd`, `0` `ud2`, `0 B` stack.
  - `max_norm_f64_opt`: `176` `%ymm`, `28` `vmaxpd`, `0` `ud2`, `0 B` stack.
  - `min_quotient_f64_opt`: `139` `%ymm`, `6` `vdivpd`, `0` `ud2`, `0 B` stack.
  - `constr_mask_f64_opt`: `224` `%ymm`, `0` `ud2`, `0 B` stack.

## 6. Native Backport (`perf/rattle-opt`, `a6fbeba`) Build Matrix, Cost, Stack & Cross-Arch Verification
- **Bucket A (shipped in `perf/rattle-opt`):**
  - `src/nvector/serial/nvector_serial.c`: 8-accumulator pairwise `v_wsqr_sum_serial` shared by `N_VWSqrSumLocal_Serial`, `N_VWL2Norm_Serial`, and `N_VWrmsNormVectorArray_Serial` (eliminating duplicate loops and repeated `xd[j]*wd[j]` in `N_VWrmsNormVectorArray_Serial`); 8-accumulator `N_VMaxNorm_Serial`; branchless integer-accumulator `N_VConstrMask_Serial`; 4-lane `+INFINITY` sentinel `N_VMinQuotient_Serial` eliminating per-element `notEvenOnce` branch and `SUNMIN` double-division while preserving `SUN_BIG_REAL` (all-zero) and `+Inf` (all-overflow).
  - `include/nvector/nvector_kokkos.hpp`: 2-mul `prodi = xdata(i) * wdata(i)` in `N_VWSqrSumLocal_Kokkos` & `N_VWSqrSumMaskLocal_Kokkos`; hoisted `std::abs` in `N_VMaxNorm_Kokkos`; hoisted branchless safe-denominator guard in `N_VMinQuotient_Kokkos`; hoisted branchless `Kokkos::BOr<int>` reduction in `N_VConstrMask_Kokkos` (removing redundant loads, `abs`/`mul`, load-after-store from `mdata`, and FP sum reduction).
  - `test/unit_tests/nvector/test_nvector.c`: added `c = -2, x = 0` and `c = +2, x = 0` cases to `Test_N_VConstrMask` Case 2.
- **Bucket B (documented, not backported into portable C):**
  - GCC 16 under default `-ftrapping-math` refuses to auto-vectorize guarded FP divisions in `N_VMinQuotient_Serial` (`1.15×` on GCC vs `3.72×` on Clang `-O3 -march=znver4` and `3.55×` in proved Rattle AVX2 `min_quotient_f64_opt`); achieving GCC `vdivpd` vectorization would require architecture-specific SIMD intrinsics or `-fno-trapping-math`, so it stays in Bucket B / Rattle.
- **Build & Test Matrix (all PASS, 0 new warnings under `SUNDIALS_ENABLE_ALL_WARNINGS=ON`):**
  - GCC 16 Release (`DOUBLE`, 64-bit index, `SUNDIALS_ENABLE_KOKKOS=ON` against Kokkos `5.3.99`): `test_nvector_serial_1000_0`, `test_nvector_serial_10000_0`, `test_nvector_manyvector_*`, `test_nvector_kokkos.OPENMP_1000_0` (**5/5 CTest PASS**), plus odd tails `N = 7, 13, 17, 1003, 1007` and Kokkos OpenMP `OMP_NUM_THREADS=1, 4` at `N = 1003`. *(Note: `test_nvector_kokkos.SERIAL` fails to compile on unmodified upstream `v7.9.0` `312fc0f` when Kokkos enables both `OPENMP` and `SERIAL` because upstream `nvector_kokkos.hpp:501` binds `exec_space = MemorySpace::execution_space = Kokkos::OpenMP`.)*
  - Clang 23 RelWithDebInfo + ASan + UBSan (`-fno-sanitize-recover=all`): `test_nvector_serial` (`1000`, `10000`, `1003`) & `test_nvector_manyvector` **PASS**.
  - GCC 16 Release `SUNDIALS_PRECISION=SINGLE` + `SUNDIALS_INDEX_SIZE=32`: `test_nvector_serial` (`1000`, `10000`, `1003`) **PASS**.
  - GCC 16 Release `SUNDIALS_PRECISION=EXTENDED` (`long double`): `test_nvector_serial` (`1000`, `10000`, `1003`) **PASS**.
- **Stack Usage (`-fstack-usage`, static bytes; baseline `main` = `8 B` per function):**
  - Clang 23 `-O3 -march=znver4`: `N_VMaxNorm`/`v_wsqr_sum`/`N_VWSqrSumLocal`/`N_VMinQuotient` = **`0 B`**, `N_VWrmsNorm`/`N_VWL2Norm`/`N_VConstrMask` = **`8 B`**, `N_VWrmsNormVectorArray` = **`56 B`**.
  - GCC 16 `-O3` generic: `8–96 B` (`N_VMaxNorm` `96 B`, `N_VMinQuotient` `80 B`, `N_VWrmsNormVectorArray` `64 B`, `N_VConstrMask`/`N_VWrmsNorm`/`N_VWL2Norm` `16 B`, `v_wsqr_sum`/`N_VWSqrSumLocal` `8 B`).
  - GCC 16 `-O3 -march=znver4`: `8–192 B` (all `<= 256 B` stack budget).
- **Complete Cost (`size` & `nm -u` on minimal static caller, GCC 16 `-O3`):**
  - `nvector_serial.o`: `.text` `25,096 B` → `26,640 B` (`+1,544 B`, `+6.15%`), `.data` `168 B` → `168 B`, `.bss` `0 B` → `0 B`.
  - Linked minimal binary: `.text` `52,863 B` → `54,423 B` (`+1,560 B`, `+2.95%`), **0 new undefined/runtime helper symbols**.
- **ARM64 Cross-Architecture Check (`zig cc -target aarch64-linux-musl -O3` + `qemu-aarch64-static`, correctness/contraction only):**
  - Tested default FMA (`-O3`), `-ffp-contract=fast`, and `-ffp-contract=off` for both upstream `main` and `perf/rattle-opt` across all 5 oracle workloads (`N=65536`), odd tails `N=0..19`, all-zero `denom` (`DBL_MAX`), `-0.0` `denom`, and `+Inf` quotient overflow.
  - Result: **100% PASS** and **bit-identical** across x86-64 `-ffp-contract=off`, ARM64 `-ffp-contract=off`, ARM64 default FMA, and ARM64 `-ffp-contract=fast` (`WRMS=0x400ff0437e257481`, `WL2=0x408ff0437e257481`, `MAX=0x4045600000000000`, `MQ=0xc062a00000000000`, `CM` `0/65536` bit diffs).

## 7. Compatibility & Independent Accuracy Report (`-ffp-contract=off` vs Oracle & 80-Digit Python `Decimal`)
| Kernel | Exact 80-Digit `Decimal` Truth | Upstream `main` vs `Decimal` | Native `perf/rattle-opt` (x86 & ARM64) vs `Decimal` | Native vs Frozen Oracle |
|---|---|---|---|---|
| `wrms_norm_f64` | `3.9923162322216399...` | `rel = 5.326e-15` (`abs = 2.126e-14`) | **`rel = 9.822e-17`** (`abs = 3.921e-16`, **54× more accurate**) | `rel = 5.228e-15` (PASS `< 1e-13`) |
| `wl2_norm_f64` | `1022.0329554487398...` | `rel = 5.326e-15` (`abs = 5.444e-12`) | **`rel = 9.822e-17`** (`abs = 1.004e-13`, **54× more accurate**) | `rel = 5.228e-15` (PASS `< 1e-13`) |
| `max_norm_f64` | `42.75` | `0.000e+00` (`0` diffs) | **`0.000e+00`** (`0` diffs, bit-exact) | **0 ULP bit-exact** |
| `min_quotient_f64` | `-149` | `0.000e+00` (`0` diffs) | **`0.000e+00`** (`0` diffs, bit-exact) | **0 ULP bit-exact** |
| `constr_mask_f64` | `ok=0`, `0/65536` diffs | `0/65536` diffs, `ok=0` | **`0/65536` diffs**, `ok=0` | **0 bit diff** |

## 8. Pinned Multi-Arm Benchmarks (`taskset -c 0`, 25 rounds, median `ns/elem`)
> **Host load note:** Measured on AMD Ryzen 9 7900X3D with concurrent background host load (`loadavg` `12.6–18.6`). All 4 Serial/Rattle arms were interleaved round-by-round inside one process (`-Wl,-Bsymbolic`) so every arm experienced identical CPU/load conditions.

### 8.1 Serial & Rattle 4-Arm Interleaved (`N = 65536`, `ns/elem`)
| Kernel | Compiler / Arch | Shipped C (`main`) | Native C (`perf/rattle-opt`) | Rattle `base` | Rattle `opt` (AVX2) | Native vs Shipped | Rattle `opt` vs Shipped |
|---|---|---:|---:|---:|---:|---:|---:|
| `wrms_norm_f64` | GCC 16 `-O3` | `0.6350` | **`0.2259`** | `0.6374` | **`0.1640`** | **2.81×** | **3.87×** |
| `wrms_norm_f64` | GCC 16 `-O3 -march=znver4` | `0.6353` | **`0.1567`** | `0.6410` | **`0.1643`** | **4.05×** | **3.87×** |
| `wrms_norm_f64` | Clang 23 `-O3 -march=znver4` | `0.8350` | **`0.1312`** | `0.6262` | **`0.1317`** | **6.37×** | **6.34×** |
| `wl2_norm_f64` | GCC 16 `-O3` | `0.6300` | **`0.2398`** | `0.6338` | **`0.1702`** | **2.63×** | **3.70×** |
| `wl2_norm_f64` | GCC 16 `-O3 -march=znver4` | `0.6338` | **`0.1535`** | `0.6439` | **`0.1594`** | **4.13×** | **3.98×** |
| `wl2_norm_f64` | Clang 23 `-O3 -march=znver4` | `0.8319` | **`0.1576`** | `0.6241` | **`0.1699`** | **5.28×** | **4.90×** |
| `max_norm_f64` | GCC 16 `-O3` | `0.4596` | **`0.2775`** | `0.1877` | **`0.1022`** | **1.66×** | **4.50×** |
| `max_norm_f64` | GCC 16 `-O3 -march=znver4` | `0.4417` | **`0.0881`** | `0.1818` | **`0.0996`** | **5.01×** | **4.44×** |
| `max_norm_f64` | Clang 23 `-O3 -march=znver4` | `0.4175` | **`0.0659`** | `0.1101` | **`0.0645`** | **6.33×** | **6.47×** |
| `min_quotient_f64` | GCC 16 `-O3` | `1.2706` | **`1.1049`** | `1.1472` | **`0.3769`** | **1.15×** | **3.37×** |
| `min_quotient_f64` | GCC 16 `-O3 -march=znver4` | `1.3082` | **`1.1365`** | `1.2289` | **`0.3687`** | **1.15×** | **3.55×** |
| `min_quotient_f64` | Clang 23 `-O3 -march=znver4` | `0.8999` | **`0.2422`** | `0.9151` | **`0.2571`** | **3.72×** | **3.50×** |
| `constr_mask_f64` | GCC 16 `-O3` | `3.2001` | **`0.7406`** | `2.7268` | **`0.4086`** | **4.32×** | **7.83×** |
| `constr_mask_f64` | GCC 16 `-O3 -march=znver4` | `3.4743` | **`0.3267`** | `2.8249` | **`0.3853`** | **10.63×** | **9.02×** |
| `constr_mask_f64` | Clang 23 `-O3 -march=znver4` | `0.6470` | **`0.2445`** | `0.7655` | **`0.2975`** | **2.65×** | **2.17×** |

### 8.2 Cache-Resident (`N = 1000`, `ns/elem`, GCC 16 `-O3 -march=znver4` / Clang 23 `-O3 -march=znver4`)
- `wrms_norm_f64`: GCC `0.6211` → native **`0.1095`** (**5.67×**), Rattle opt **`0.1215`**; Clang `0.7959` → native **`0.0816`** (**9.76×**), Rattle opt **`0.0807`**.
- `wl2_norm_f64`: GCC `0.6153` → native **`0.1090`** (**5.65×**), Rattle opt **`0.1238`**; Clang `0.7898` → native **`0.0802`** (**9.85×**), Rattle opt **`0.0859`**.
- `max_norm_f64`: GCC `0.4392` → native **`0.0734`** (**5.98×**), Rattle opt **`0.0929`**; Clang `0.4000` → native **`0.0486`** (**8.22×**), Rattle opt **`0.0544`**.
- `min_quotient_f64`: GCC `0.9421` → native `0.9628` (`0.98×`), Rattle opt **`0.3620`** (**2.60×**); Clang `0.9774` → native **`0.2758`** (**3.54×**), Rattle opt **`0.3906`**.
- `constr_mask_f64`: GCC `1.2853` → native **`0.2567`** (**5.01×**), Rattle opt **`0.3447`**; Clang `0.4053` → native **`0.1985`** (**2.04×**), Rattle opt **`0.2433`**.

### 8.3 Kokkos OpenMP (`N = 65536`, GCC 16 `-O3 -march=znver4 -fopenmp`, `ns/elem`)
| Threads | Arm | `wrms` | `wl2` | `max` | `min_quot` | `constr_mask` |
|---|---|---:|---:|---:|---:|---:|
| `1` (CPU0) | Shipped `main` | `0.7018–1.3710` | `0.7172–0.8240` | `0.7597–0.8030` | `2.7251–2.8830` | `5.2191–6.1311` |
| `1` (CPU0) | Backport `perf/rattle-opt` | **`0.6716–0.6835`** | **`0.6728–0.7029`** | `0.7979–0.8184` | `1.0072–2.9404` | **`0.2447–0.3234`** (**~16–21×**) |
| `4` (CPU0–3) | Shipped `main` | `0.2189` | `0.2126` | `0.2256` | `0.3437` | `0.7040` |
| `4` (CPU0–3) | Backport `perf/rattle-opt` | **`0.1938`** (**1.13×**) | **`0.1901`** (**1.12×**) | **`0.2214`** (**1.02×**) | **`0.3365`** (**1.02×**) | **`0.0961`** (**7.33×**) |

## 9. Full Gate Script
- `bash scripts/check.sh` verifies all 8 gates (oracle SHA-256, 0 axioms / 0 `unsafe` across `sundials_kernels` & `dsp_core`, `dup_scan.py`, `bazel test --jobs=4` on `@rattle_dsp_proofs//dsp_core:dsp_core_test` + `//sundials_kernels:all`, `bazel build --jobs=4` `libsundials_rattle.so`, `nm -D` all 10 C ABI exports, `objdump -d` 0 `ud2` + `%ymm` across all 5 `*_opt` kernels, and C++ FFI parity + benchmark harness) and exits `0`.
