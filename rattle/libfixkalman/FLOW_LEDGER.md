# FLOW_LEDGER — `libfixkalman` (`sunsided/libfixkalman`)

- **Slug**: `libfixkalman`
- **Upstream**: `https://github.com/sunsided/libfixkalman` @ `fda184f12e4207efbdf8cea2a5deb7a5e4884b2b` (MIT; `libfixmath` @ `9318ccd`, `libfixmatrix` @ `a8d583e`)
- **Domain**: Control Systems & State Estimation (Q16.16 Fixed-Point Discrete Kalman Filter + Joseph-Form Covariance + Cholesky Inversion)
- **GUI in scope**: No (headless DSP library + GEDK pure-Rust workspace pinning `gedk` with `default-features = false`)
- **Locked Contract**:
  - **Regime A** (`0 LSB` exact `i32` Q16.16 `fix16_t` parity across `[x_pred, P_pred, x_corr, P_corr]` at every step on all 7 frozen scenarios built with `-DKALMAN_JOSEPH_FORM=ON`: `gravity_exact15`, `gravity` 100 steps, `silence` 256, `impulse` 256, `extreme` 256, `long_horizon` 10,000, `controlled_2x1` 256).
  - **Formal algebraic theorems (0 axioms)**: `ZRing` reflection proving exact **symmetry** and **positive-semidefiniteness (PSD) preservation** of Joseph-form covariance update $P^+ = (I - KH)P(I - KH)^T + K R K^T$, plus Cholesky positive-diagonal / invertibility guards and Q16.16 arithmetic exactness.
- **Oracle**: Frozen in `dsp_flow/libfixkalman/oracle/` (`ctest` 2/2 passed, `sha256sums.txt` verified twice, all 7 scenarios zero error flags and strictly positive `P_min`).
- **Subsystems**:
  1. `fix16_arith` — Exact `fix16_mul`, `fix16_div`, `fix16_sqrt`, `fa16_dot` (matching upstream rounding/overflow semantics bit-for-bit)
  2. `fixmatrix_chol` — Fixed-point matrix multiply/transpose, `mf16_cholesky`, and `mf16_invert_lt`
  3. `kalman_joseph` — `kalman_predict` (`x`, `P`) + `kalman_correct` (Joseph-form covariance update + symmetry/PSD AnTT theorems)
  4. `opt_kalman` — Roofline-optimized unrolled fixed-dimension 3×1 / 2×1 specialized block kernel with zero scratch allocations & fused Q16.16 dot products

## Stage Status
- Stage 1 (Oracle & Contract): **DONE** ([stage1-oracle: libfixkalman](t3-thread://v2/1b5c15e2-c8bc-4fd4-a262-ad855a7ed409/thread:delegated-task:command%3Amcp%3A96770c81-b5c7-41b6-8bb0-f05d99b43fa3%3Adelegate-task%3Aoracle-libfixkalman-1))
- Stage 2–6: **DONE** ([rattle-dsp-flow: libfixkalman (Stages 2-6)](t3-thread://v2/1b5c15e2-c8bc-4fd4-a262-ad855a7ed409/thread:delegated-task:command%3Amcp%3A96770c81-b5c7-41b6-8bb0-f05d99b43fa3%3Adelegate-task%3Aimpl-libfixkalman-flow-1); Lead-audited via `./dsp_flow/libfixkalman/check` exit `0`, 0 axioms confirmed)

## Proved Crates, Formal Theorems & Planted-Bug Audit
All 4 crates are `proved = True`, `#![total]` / `#[total]`, **0 axioms**:
- `//libfixkalman/fix16_arith:fk_fix16` — `fix16_add`, `fix16_sub`, `round_i64_q16`, `fix16_mul`, `fix16_div`, `fix16_sqrt`, `fa16_dot_{contiguous,strided}`.
- `//libfixkalman/kalman_joseph:fk_kalman` — `mat_{add,sub,mul,mul_bt,mul_add,mul_sub,cholesky,invert_lt}`, `kalman_predict`, `kalman_correct_joseph`, plus arbitrary-dimension `(n, m : Nat)` 0-axiom `ZRing` theorems in `proofs/JosephTheorems.antt` (`joseph_symmetric_general`, `predict_cov_symmetric_general`, `joseph_quad_form_identity_general`, `joseph_psd_general`, `predict_cov_psd_general`).
- `//libfixkalman/opt_kalman:fk_opt_kalman` — `dot1`/`dot2`/`dot3`, `fix16_div_fast`, `fix16_sqrt_nonneg_fast` (`vsqrtsd` + integer certificate), `step_block_{3x1,2x1}_opt{,_recorded}`.
- `//libfixkalman:fk_bridge` + `libfixkalman_rattle.so` (`o3 = True, whole_program = True`, `-fuse-ld=bfd`).

**Planted-bug rejections verified (all restored & re-passed)**:
- `fk_fix16`: `fix16_add` `overflowing_add -> overflowing_sub` -> Bazel exit `1` (`has goals that its tactic doesn't prove`).
- `fk_kalman`: `mat_cholesky` upper-triangle `0 -> v` -> Bazel exit `1`.
- `fk_opt_kalman`: `dot3` dropping `a2 * b2` -> Bazel exit `1`.

**`objdump -d` Audit (`libfixkalman_rattle.so`)**:
- `0` `ud2` traps and `0` leaf `call`s across all 4 `step_block_*` kernels (`vsqrtsd = 1` each); `step_block_3x1_opt` = 2,259 insns, `step_block_2x1_opt` = 1,298 insns.

## Bucket A vs. Bucket B Triage
- **Bucket A (backported to zero-Rattle pure Rust)**: Unrolled row-streamed 3×1 & 2×1 block steppers, branch-reduced `fix16_{add,sub}` / `round_i64_q16`, single-divide `fix16_div_fast`, `vsqrtsd` + integer-certified `fix16_sqrt_nonneg_fast`, pre-sized output buffers.
- **Bucket B (Rattle-only)**: Proof-discharged bounds/panic elision (`0` `ud2`, `0` calls in hot loops) + 0-axiom AnTT machine-checked totality, Q16.16 arithmetic exactness, and arbitrary-dimension Joseph symmetry & PSD theorems.

## 3-Way Pinned Benchmark (`taskset -c 0`, 15 Seeded-Shuffled Rounds, Seed 42)
Raw data: `dsp_flow/libfixkalman/bench/{timings.csv,run.json}`. All 3 builds matched all 7 frozen goldens (`1,057,056` B, `0` differing bytes).

| Case | `gedk-rust-orig` med (p99) ns/op | `gedk-rattle-opt` med (p99) ns/op | `gedk-rust-backport` med (p99) ns/op | `opt` vs `orig` | `backport` vs `orig` | Capture % |
|---|---:|---:|---:|---:|---:|---:|
| `fix16_arith` (200k ops) | 24.02 (24.29) | 18.92 (19.21) | 17.68 (17.87) | 1.27× | 1.36× | 124.4% |
| `step_3x1` (200k steps) | 352.46 (384.79) | **82.94** (84.04) | 85.75 (91.97) | **4.25×** | **4.11×** | **99.0%** |
| `step_2x1` (102.4k steps) | 255.58 (287.30) | **49.07** (49.95) | 50.35 (58.28) | **5.21×** | **5.08×** | **99.4%** |
| `e2e_all7` (111,390 steps) | 371.51 (445.31) | **95.41** (96.39) | 95.60 (147.27) | **3.89×** | **3.89×** | **99.9%** |

- **Gap attribution**: Backport captures **99.0%–99.9%** of Rattle's speedup on Kalman workloads; `gedk-rattle-opt` retains a `2.6%–3.4%` lead (`2.81 ns/step` on `step_3x1`, `1.28 ns/step` on `step_2x1`, tighter p99) from Bucket B (proof-discharged bounds/panic elision, zero `ud2`, `whole_program = True, o3 = True`).

## Stage 6 Verification
- `./dsp_flow/libfixkalman/check` exited `0` (Bazel 3/3 tests, `cargo fmt --check`, default pure-Rust + `--features rattle` tests, `cmp` parity across pure-Rust + `LIBFIXKALMAN_RATTLE={rust,fix16,kalman,all,opt}`).
