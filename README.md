# ALP-ttbar Toy MC v3.4 — Pre-Registration

**Measured-Quantity Fit Term on an Extended Threshold Grid**

- DOI: [10.5281/zenodo.24772514](https://doi.org/10.5281/zenodo.24772514)
- Predecessor: v3.3 post-registration, [10.5281/zenodo.24750810](https://doi.org/10.5281/zenodo.24750810)
- Date: 2026-12-03
- Author: W. S. Paik (Independent Researcher, Auckland, New Zealand)

A toy Monte Carlo study (displaced ALP → e⁺e⁻ in tt̄), not a detector simulation.

## Why v3.4

v3.3 recomputed the longitudinal fit term from the measured, pile-up-smeared vertex position. Its registered verdict was NOT SUPPORTED, but it disclosed a design flaw: the registered threshold grid ends at λ = 25. With the measured fit term, the best full-tag cut at x = 0 sat on that ceiling in all 50 seeds and left background. That inflated the x = 0 reference for the full-tag degradation ratios in arms M and M0.

v3.4 repeats the test on an extended threshold grid with a pre-registered ceiling check:

- the new grid is λ = −4 … 80 (step 1), then 82 … 100 (step 2);
- a ceiling criterion is checked in the registered run (gate G3);
- the reference point is stated (x = 0), with x = 50 as a second reference.

## Pre-freeze grid scan and pilot (disclosed)

The grid was chosen on pre-freeze seeds i = 0–19. The registered analysis uses i = 50–99.

On the pre-freeze seeds:

- The best full-tag cut never exceeded λ = 29.
- No arm, x or tag had its best cut at λ = 100 with B > 0.
- On the v3.4 grid (pilot means): D_full^M(200) − D_full^T(200) = +0.0042, D_full^M(200) − D_pos(200) = −0.0157, and R_UL^M(0) = 1.0340.

The predictions were written after this pilot. They test whether it replicates on the registered seeds.

**Seed 50 disclosure.** The v3.3 post-registration (Section 5.1) already examined registered seed 50 at x = 0 (arms T and M) as a single-seed exploratory check, with the registered grid extended by 30, 35, 40, 50, 60, 80 and 100 (arm-M cut 25 → 30). The registered v3.4 run is performed after publication, on the v3.4 grid; no v3.4-grid output for seeds 50–99 exists at the time of freezing.

## Gates and predictions

| ID | Tier | Criterion |
|---|---|---|
| G0 | Gate | Arm I equals arm T exactly (registered grid) |
| G1 | Gate | Arm T reproduces the 500 archived v3.2 rows (relative 1e-9) |
| G2 | Gate | The vectorised scan equals the original scan on the registered grid (relative 1e-9, same thresholds) |
| G3 | Gate | For every arm, x and tag, the best cut is at λ = 100 with B > 0 in ≤ 5% of seeds |
| C1 | Core | mean[D_full^M(200) − D_full^T(200)] < +0.01 (one-sided; reference x = 0) |
| C2 | Core | mean[D_full^M(200) − D_pos(200)] < −0.005 (reference x = 0) |
| C3 | Core | mean R_UL^M(0) > 1 |
| S1 | Secondary | C1 and C2 also hold with reference x = 50 |
| S2 | Secondary | R_UL^M does not decrease with x: each step ≥ −0.0005 (a step of exactly −0.0005 passes) |
| S3 | Secondary | mean R_UL^M(400) > 1 |
| S4 | Secondary | C1 and C2 also hold in arm M0 |
| D1 | Diagnostic | mean[UL_full^M(0) / UL_full^T(0)] < 1.02 |
| D2 | Diagnostic | \|R_UL^T(0) on the v3.4 grid − R_UL^T(0) on the registered grid\| < 0.01 |

The overall verdict is decided in this order:

- NOT EVALUATED if G0, G1 or G2 fails.
- INDETERMINATE if G3 fails, or if any of C1–C3 is not evaluable.
- NOT SUPPORTED if C2 is refuted.
- SUPPORTED if C1, C2 and C3 are all confirmed.
- PARTIAL otherwise.

## Pre-freeze checks

- **Phase 1 (arms T and I, registered seeds):** G0 and G1 both PASS, with 0 mismatches and maximum relative deviation 0. These are v3.3's gates and reveal no new outcome.
- **Smoke test (pre-freeze seed 0):** PASS.
- **Decision-logic tests:** all 22 synthetic cases PASS.
- **Data at freeze:** no output on the v3.4 grid exists for seeds 50–99.

## Files

| File | Content |
|---|---|
| `ALP-ttbar_Toy-MC_v3.4_Pre-Registration_..._2026-12-03.pdf` | Pre-registration document |
| `run_v34_prereg.py` | Registered runner (`--closure`, `--smoke`) |
| `prefreeze_grid_scan_v34.py`, `prefreeze_grid_scan_v34.json`, `prefreeze_run.log` | Pre-freeze grid scan, seeds 0–19 |
| `analyze_prefreeze_v34.py`, `prefreeze_analysis_output.txt` | Best-cut and ceiling analysis |
| `pilot_metrics_v34.py`, `pilot_metrics_output.txt` | Pilot metrics (Table 3) |
| `logic_tests_v34.py`, `logic_tests_v34_output.txt` | Decision-logic tests |
| `v34_prefreeze_closure.json`, `closure_run.log`, `smoke_run.log` | Pre-freeze gate run and smoke test |
| `generate_v34_prereg.py` | PDF generator |
| `run_v33_prereg.py`, `fitterm_v33.py` | Unchanged v3.3 modules (MD5-verified) |
| `run_v32_prereg.py`, `pileup_v32.py`, `v32_prereg_per_seed.csv` | Unchanged v3.2 modules and reference data (MD5-verified) |
| `frozen/` | `endcap_sim.py`, `mtag_v24.py`, `mtag_v22.py` (MD5-verified, unchanged since v3.0) |

## Reproduce

```
pip install numpy scipy matplotlib reportlab
python run_v34_prereg.py --closure   # gates G0, G1 only
python run_v34_prereg.py             # full registered run (after publication)
```

## MD5

```
7daa81b2723a1c13df68ee69b428c2d0  frozen/endcap_sim.py
39451a2189d71ec4a9d5990eacb54c6e  frozen/mtag_v24.py
a687701efe4476a999e27b32341c8c39  frozen/mtag_v22.py
67444f7365bf1d6f2375a4cae515c9a1  run_v33_prereg.py
c80d86b3a01469ac8c8edd3104b2f4f2  fitterm_v33.py
c6b7c539ffcaa6fa348953913330dfe4  run_v32_prereg.py
86c676c5600ce758d711be87b880bb4a  pileup_v32.py
51e2c30b8e1def3406c2d1864024d42a  run_v34_prereg.py
```

PDF SHA-256: `a3954f9d345e1b676bf32a987abad468e3996628e8430e2b760496a7ddef6444`

## License

Text and figures: CC BY 4.0. Code: MIT.
