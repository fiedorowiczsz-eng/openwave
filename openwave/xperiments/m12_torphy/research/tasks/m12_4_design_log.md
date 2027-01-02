# M12.4 | Development exposures and choices

**Design fixed on 2026-12-31 UTC.** The [prospective card](m12_4_task_details.md) asks for Row 29 review. All observations here are development evidence. No reserved trajectory contributes to them. The [pinned copy](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/m12_4_design_log.md) uses links relative to the implementation repository.

## Prior evidence

The [v2 canonical](../m12_theory_canonical.md) derives the tangent from the compact product. The [previous design log](https://github.com/fiedorowiczsz-eng/torus-physics/blob/34a0142595295b6cef38762e62ab3faedf780d79/openwave/m12_v2/m12_3_design_log.md) already disclosed exploratory transverse waves. The author knew the lattice dispersion and the need for two polarizations, including earlier short tests in two volumes. A development alternating-link oscillation at electric amplitude 0.8 had the nonlinear target frequency about 1.959591794. Time-step refinement there was consistent with second order. Earlier moving textures exposed the sensitivity of the magnetic connection to omission while Gauss could remain small. The decision to test the full texture with a zero initial clock field, the volume pair and the negative control reflect that information. Earlier particle-test states and histories are excluded.

The argument starts from a conditional face law. Algebraic work on channel access, junctions, the positive ground, loop products and the weak tangent motivated the test. Some implications use additional hypotheses. An isolated rotation conserves its electric coordinate. No complete microscopic derivation is claimed by this numerical protocol. The test stresses the nonlinear clock law as well as its tangent so that simply inserting a linear dispersion relation would miss part of the target.

## Separation of samples

- **S physical development.** Sides 11 and 13, both steps, 40 arms and 508 saved snapshots. Its modal indices in order are (0,0,1), (0,1,-1), (1,-1,1), (0,0,2), (0,2,-2), (2,-2,2), (0,0,3), (1,-2,2), (1,0,0), (0,1,0). The phase offset and increment are 0.391 and 0.617. The X and Y propagation axes are 1 and 2, the front weights are (1,0.53,0.19) and the origins are 0.15 and 0.44 of the side. The texture center is (0.41,0.63,0.54) times the side, width 1.27. The Q seed is 63017 plus 17 times the side. The same amplitudes and units as in R are deliberate. The full physical wavevectors, phases and launch files are different. Some axes and small integer indices recur.
- **S-rate timing.** Four other starts on 19 and 23 with integer vector (3,-2,1), two quadratures, amplitude 0.00055 and phases 0.476 plus 0.36 times the zero-based trial index. The purpose was timing under four concurrent workers. They are outside the decision data. No performance trial used either R size.
- **D synthetic.** Arithmetic checks, classifier tables and invalid mutations, forced worker failure through a mock child and artificial modal traces. No executable process is launched by qualification. The mock identities never serve as approvals.
- **R prospective.** The side pair 18 and 24, modal phases, texture preparation, packet indices and broadband seed are pinned in the card and static manifest. All 20 files were prepared only after the selection of rules. The static check used neither a solver invocation nor an equation-of-motion probe. This includes the L control, the two refinements and the empty-field source. Launch hashes, charge-plane exclusions and the polarizations are public in the kit.

## What S showed

A single four-worker call took 102.971 s for 26,548 steps. The separate timing call took 24.960 s for 1,000 steps. No S arm stopped. Per-arm output bytes and execution timestamps were archived before selection. The initial cadence for M and the crossing arms was half a time unit. We compared it with retaining integer times on the **same** S trajectories. The largest relative squared-frequency error remained about 1.46e-5. The minimum conversion became 0.98334 at integer times. The worst beat-position residual remained 2.80e-5 cells. All 508 frames are read for integrity, step comparisons and invariants. The integer-time frequency and crossing reductions were chosen to lower the R record from 844,756,992 to 530,565,120 binary bytes. No change was made to the engine or physical end times.

| Side and step | Max squared-frequency relative error | Absolute fitted intercept | Max fundamental speed error | Packet speed | Superposition residual |
|---|---:|---:|---:|---:|---:|
| 11, 0.01 | 1.46254e-5 | 7.12787e-6 | 0.0135411 | 0.882703 | 6.99746e-8 |
| 11, 0.005 | 3.66464e-6 | 1.78184e-6 | 0.0135397 | 0.882707 | 6.99751e-8 |
| 13, 0.01 | 1.08097e-5 | 3.80693e-6 | 0.0097064 | 0.915074 | 6.31470e-8 |
| 13, 0.005 | 2.71098e-6 | 9.51644e-7 | 0.0097053 | 0.915077 | 6.31474e-8 |

1. The lowest singular value of the two six-component columns exceeded 0.99999999. A surviving electric component alone would miss the quarter-cycle exchange. Both magnetic conversion and the signed trace are required. The coarse equal-length speed differences were about 0.06896 and 0.05008. These are measurable cubic-lattice effects. The anisotropy gate uses the predicted difference. The long-wave gate also uses uncorrected speeds, with no free normalization.
2. On the weakest Q fields the worst raw local curl-law relative residual was 1.93e-4. Ratios on amplitude halving were at least 3.62 before extrapolation and nearly four after extrapolation. Residuals are relative, so cubic corrections enter at second order in amplitude. This informed the ratio interval and the lower bound on nonlinear response. The two signed curl laws, each tested in real space, are independent of fitting a single normal mode.
3. Peak U energy drifts at the coarse step were 2.95643e-5 and 3.04947e-5. Fine drifts were 7.39109e-6 and 7.62369e-6. Their ratios were 3.999995 on each side. The 5e-5 U bound is specific to this driven-by-initial-momentum texture, with a required order check. Applying the old particle-window 1e-5 limit to this development U would invalidate it. Other arms are held to 1e-6. The smaller of the two observed magnetic RMS peaks was 3.53e-6 and the transverse electric peak exceeded 3.41e-6. The emitted quadratic fraction reached about 1.83e-7 or more. These motivate a resolved source gate without a radiation-efficiency claim.
4. The L omission changed momentum by 3.50126e-7 and 3.40526e-7, although both branches obeyed Gauss to numerical accuracy. The higher-order independent ordinary step agreed within 7e-18. The switch is a reader discrimination check. The ordinary coupled U source remains a physical requirement.
5. The maxima over the main S suite were 7.78e-16 for Gauss and 6.67e-16 for Bloch as conservative upper roundings. The fixed tolerance on the vacuum longitudinal component is a relative physical limit above the observed noise. An injected mode violating the absolute Gauss guard first invalidates a record. A controlled modal residual below the gross guard can independently fail the polarization gates.
6. Development qualification initially classified seven direct in-memory synthetic traces as INVALID because a NumPy scalar reached a strict native-number check. Explicit scalar conversion in the estimator corrected the interface. No limit changed in that repair. The two-column, wrong-sign, mass, missing-flux and longitudinal negatives now discriminate as intended. Later additions cover dispatch shutdown, deterministic journal assembly and launch eligibility. A successful synthetic campaign never predicts that R will succeed.

## Run ledger

Every line below corresponds to one actual invocation of the pinned solver. Peak drift uses independently recomputed energies. The [run list](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/S_runs.json) supplies times, commands and full per-arm receipt hashes. The S-rate records have separate provenance.

### S

| Arm | Step | Steps | Frames | Worker | Seconds | Max drift | Max Gauss | Exit |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| M0_11_h | 0.01 | 1100 | 23 | 1 | 13.292 | 2.731e-14 | 6.122e-18 | 0 |
| M0_11_half | 0.005 | 2200 | 23 | 2 | 22.487 | 5.491e-13 | 8.342e-18 | 0 |
| M1_11_h | 0.01 | 1100 | 23 | 2 | 13.186 | 3.009e-14 | 6.98e-18 | 0 |
| M1_11_half | 0.005 | 2200 | 23 | 3 | 22.442 | 4.232e-13 | 8.951e-18 | 0 |
| X_11_h | 0.01 | 600 | 13 | 2 | 6.395 | 5.507e-14 | 0 | 0 |
| X_11_half | 0.005 | 1200 | 13 | 3 | 12.974 | 3.975e-14 | 0 | 0 |
| Y_11_h | 0.01 | 600 | 13 | 3 | 6.357 | 5.773e-14 | 0 | 0 |
| Y_11_half | 0.005 | 1200 | 13 | 0 | 13.812 | 4.086e-14 | 0 | 0 |
| XY_11_h | 0.01 | 600 | 13 | 3 | 6.355 | 5.773e-14 | 9.555e-18 | 0 |
| XY_11_half | 0.005 | 1200 | 13 | 3 | 13.215 | 3.952e-14 | 1.419e-17 | 0 |
| U_11_h | 0.01 | 200 | 9 | 2 | 2.553 | 2.956e-05 | 3.439e-19 | 0 |
| U_11_half | 0.005 | 400 | 9 | 1 | 5.589 | 7.391e-06 | 2.897e-19 | 0 |
| L_11_h | 0.01 | 1 | 2 | 1 | 0.197 | 1.386e-08 | 4.161e-19 | 0 |
| L_11_omit | 0.01 | 1 | 2 | 0 | 0.197 | 1.386e-08 | 3.702e-19 | 0 |
| Q1_11_h | 0.01 | 8 | 9 | 2 | 0.296 | 6.19e-10 | 5.551e-16 | 0 |
| Q1_11_half | 0.005 | 16 | 9 | 1 | 0.346 | 1.547e-10 | 6.661e-16 | 0 |
| Q2_11_h | 0.01 | 8 | 9 | 0 | 0.253 | 1.561e-10 | 2.498e-16 | 0 |
| Q2_11_half | 0.005 | 16 | 9 | 0 | 0.339 | 3.903e-11 | 3.747e-16 | 0 |
| Q4_11_h | 0.01 | 8 | 9 | 2 | 0.289 | 3.912e-11 | 1.145e-16 | 0 |
| Q4_11_half | 0.005 | 16 | 9 | 1 | 0.336 | 9.779e-12 | 1.804e-16 | 0 |
| M0_13_h | 0.01 | 1300 | 27 | 2 | 26.157 | 1.843e-14 | 7.21e-18 | 0 |
| M0_13_half | 0.005 | 2600 | 27 | 0 | 47.085 | 2.891e-13 | 9.887e-18 | 0 |
| M1_13_h | 0.01 | 1300 | 27 | 3 | 25.422 | 2.365e-14 | 7.549e-18 | 0 |
| M1_13_half | 0.005 | 2600 | 27 | 1 | 46.473 | 2.869e-13 | 9.189e-18 | 0 |
| X_13_h | 0.01 | 600 | 13 | 1 | 10.489 | 2.598e-14 | 0 | 0 |
| X_13_half | 0.005 | 1200 | 13 | 1 | 21.872 | 1.621e-14 | 0 | 0 |
| Y_13_h | 0.01 | 600 | 13 | 0 | 10.355 | 2.287e-14 | 0 | 0 |
| Y_13_half | 0.005 | 1200 | 13 | 2 | 21.241 | 1.887e-14 | 0 | 0 |
| XY_13_h | 0.01 | 600 | 13 | 3 | 11.674 | 2.531e-14 | 9.354e-18 | 0 |
| XY_13_half | 0.005 | 1200 | 13 | 0 | 21.986 | 1.71e-14 | 1.623e-17 | 0 |
| U_13_h | 0.01 | 200 | 9 | 0 | 4.691 | 3.049e-05 | 1.304e-19 | 0 |
| U_13_half | 0.005 | 400 | 9 | 2 | 8.759 | 7.624e-06 | 3.21e-19 | 0 |
| L_13_h | 0.01 | 1 | 2 | 1 | 0.205 | 1.445e-08 | 3.752e-19 | 0 |
| L_13_omit | 0.01 | 1 | 2 | 0 | 0.198 | 1.446e-08 | 3.415e-19 | 0 |
| Q1_13_h | 0.01 | 8 | 9 | 0 | 0.343 | 6.698e-10 | 5.551e-16 | 0 |
| Q1_13_half | 0.005 | 16 | 9 | 1 | 0.549 | 1.675e-10 | 7.772e-16 | 0 |
| Q2_13_h | 0.01 | 8 | 9 | 1 | 0.347 | 1.688e-10 | 2.776e-16 | 0 |
| Q2_13_half | 0.005 | 16 | 9 | 0 | 0.505 | 4.219e-11 | 3.331e-16 | 0 |
| Q4_13_h | 0.01 | 8 | 9 | 0 | 0.352 | 4.227e-11 | 1.18e-16 | 0 |
| Q4_13_half | 0.005 | 16 | 9 | 1 | 0.457 | 1.057e-11 | 1.804e-16 | 0 |

### S-rate

| Arm | Step | Steps | Frames | Worker | Seconds | Max drift | Max Gauss | Exit |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| rate0_19_h | 0.01 | 300 | 7 | 2 | 21.544 | 1.521e-14 | 7.318e-18 | 0 |
| rate1_19_half | 0.005 | 300 | 7 | 3 | 21.027 | 2.309e-14 | 8.674e-18 | 0 |
| rate2_23_h | 0.01 | 200 | 5 | 0 | 24.712 | 1.166e-14 | 8.836e-18 | 0 |
| rate3_23_half | 0.005 | 200 | 5 | 1 | 24.039 | 5.107e-15 | 1.06e-17 | 0 |

## Selection and future deviations

The four-worker estimate uses measured seconds per cell-step and a greedy schedule weighted by the number of cell-steps plus 1.5 cell-passes per saved frame. The median timing rate gives 987 seconds on the longest lane. The slowest observed rate with a 40 percent allowance gives 1,421 seconds. This is a projection for comparable load. It excludes the separate read, independent audit and upload. The future job must not be killed at an estimated time.

The first use of any reserved state for dynamics requires public registration and a separate author release. Report every departure, abort and adverse result by date. A stop after arming consumes the sole attempt. New launches would need a new plan. No maintainer action is requested on the basis of S or D alone.
