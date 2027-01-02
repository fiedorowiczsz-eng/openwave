# M12.4 · Do compact link clocks recover transverse electromagnetic waves?

**Prospective registration for [Row 29, EM waves (Maxwell)](https://github.com/openwave-labs/openwave/blob/beb281975f4fc0866a070ebbcb19e8950d0f475d/MODELS.md#L137).** The question is whether the [v2 candidate](../m12_theory_canonical.md) recovers both source-free Maxwell curl equations, propagates two transverse, gapless modes at unit long-wave speed and couples the clock field to a moving texture. This author-run test seeks a full decision on the intrinsic lattice. A valid PASS would support ✅ and a valid FAIL would support ❌. INVALID carries no physical conclusion. The maintainers assign the cell at results review.

## 1. Scope and prior information

The lattice, oriented faces, exchange channels, common junction generators, additive energy readout, positivity of the empty field, background, inertia, geometric coupling and the units of time and field are inputs. Sections 2 to 4 of the canonical specify these assumptions. The junction constraints relate the four mixing amplitudes of an oriented face. The common coefficient is independent of each pair in turn. Opposite small fluxes at the energy floor remove its imaginary part. The time convention fixes the remaining positive scale. The solver advances the resulting nonlinear square product. Its quadratic tangent and the transverse modes below follow conditionally. This task does not derive a spatial lattice from an isolated rotation, evolve a microscopic population, measure the value of the speed of light in SI units or establish exact isotropy at finite spacing.

The model and all five constants ($`q=1/2`$, $`\kappa=1`$, $`J=S=4`$, $`\alpha=1/16`$) are unchanged from the [TorPhy v2 specification](../m12_theory_canonical.md) and its [frozen implementation](https://github.com/fiedorowiczsz-eng/torus-physics/tree/34a0142595295b6cef38762e62ab3faedf780d79/openwave/m12_v2) at `34a01425`. We used the [development sample S](m12_4_design_log.md) on $`11^3`$ and $`13^3`$ only to choose the sampling schedule and test thresholds. For U we set the energy drift limit at `5e-5` with a mandatory coarse-to-fine ratio in `[3.7, 4.3]` to check second-order convergence. The limit for all other arms is `1e-6`.

The [design log](m12_4_design_log.md) also records prior wave observations, a separate timing sample and synthetic tests D. The author knew the earlier results. The prospective test uses only the reserved launches R.

| Public identity | Binding |
|---|---|
| Unchanged candidate | [`openwave/m12_v2/`](https://github.com/fiedorowiczsz-eng/torus-physics/tree/34a0142595295b6cef38762e62ab3faedf780d79/openwave/m12_v2) at `34a0142595295b6cef38762e62ab3faedf780d79`, tag `openwave-m12-v2-freeze` |
| Candidate inventory SHA-256 | `fe7b8afa7407a9bd73b3d4a4174e8ee636123f1ed09ed5f9882408220b080684` |
| `solver_v2.cpp` SHA-256 | `7641caddc1433788650543033de7fcb9d2f00238ca84da4905b7bd7af9ed6f98` |
| Additional protocol only | [`openwave/m12_4/`](https://github.com/fiedorowiczsz-eng/torus-physics/tree/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4) at [`d24f1548562e922dc0e6492b6bfd92e349730cc5`](https://github.com/fiedorowiczsz-eng/torus-physics/commit/d24f1548562e922dc0e6492b6bfd92e349730cc5), tag [`openwave-m12-4-registration`](https://github.com/fiedorowiczsz-eng/torus-physics/tree/openwave-m12-4-registration) |
| Protocol [`SOURCE_SHA256SUMS`](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/SOURCE_SHA256SUMS) SHA-256 | `4d7b06518725655a2f4aaa36fded7de7921b96d8fa2e575d6d8ffe5a42913406` |
| [Schedule](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/plan.json) SHA-256 | `9824b147140da066bf39e776fe6d541fd19ea5f67b806553649f22c117e9fdf6` |
| Inputs and development receipt | [static coordinates](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/inputs/static.json) and [qualification](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/qualification.json) |

The [original inventory](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/DESIGN_SHA256SUMS) covers 39 unchanged files. The public inventory additionally covers that inventory, the serialized schedule, an overview, the design log, the list of development runs and a checker for the published card. The 259 qualification checks use S and D. They include deliberate failures and invalid records. Section 9 gives all launch digests.

## 2. Predicted weak-field law

The scalar texture charge density is $`B_i`$. Reserve $`\mathcal B`$ for the magnetic flux. Take $`J=S=4`$, $`q=1/2`$, $`\alpha=1/16`$, $`\kappa=1`$, unit spacing and a periodic cube. Opposite traversals conjugate the link clock. A face has two positive and two negative traversals in cyclic coordinates. The clock energy is

**F01**

```math
w_e=\sqrt{1-E_e^2/S^2}\exp(i\theta_e),\qquad W=J\sum_f(1-\operatorname{Re} W_f),\qquad W_f=\prod_{e\in\partial f}w_e^{\mathrm{or}}.
```

Put $`A=\theta/q`$ on the tested lift and use forward differences in the curl. Each link belongs to four faces. The quadratic term at the empty field is

**F02**

```math
W_2=\frac{2J}{S^2}\sum_e E_e^2+\frac{Jq^2}{2}\sum_f (CA)_f^2=\frac12\left(\|E\|^2+\|CA\|^2\right).
```

For cyclic $`(a,b,c)`$ let $`C`$ be the link-to-face map, $`D`$ the link-to-vertex divergence with outgoing sign, and $`D_3`$ the face-to-cube divergence. The two divergence identities are distinct.

**F03**

```math
(CA)_a=\Delta_b^+ A_c-\Delta_c^+ A_b,\qquad DE=\sum_a\Delta_a^- E_a,\qquad D C^T=0,\qquad D_3 C=0.
```

Use $`\Delta^+f(x)=f(x+1)-f(x)`$ and $`\Delta^-f(x)=f(x)-f(x-1)`$ along the indicated axis. The momentum conjugate to the lift is $`-E/q`$. For the regular zero-degree texture, $`d B=-D j`$ gives

**F04**

```math
\dot E=qJ C^T\operatorname{Im}W_f-q j(\dot U),\qquad G=DE/q-B,\qquad\dot G=0.
```

The reference vacuum is $`U=(1,0,0,0)`$ and $`P=0`$. Linearization there makes both independent curl laws necessary.

**F05**

```math
\mathcal B=CA,\qquad\dot A=-E,\qquad\dot E=C^T\mathcal B,\qquad\dot{\mathcal B}=-CE,\qquad DE=D_3\mathcal B=0.
```

Use the negative-sign DFT divided by volume, with each complex amplitude shifted to the physical center of its link or face. For integer vector $`m`$, link offsets are half their axis. Face offsets are half the sum of the two in-plane axes.

**F06**

```math
k=2\pi m/n,\qquad d_a=2\sin(k_a/2),\qquad \widehat C v=i d\times v,\qquad K=d^T d.
```

For nonzero momentum the symbol acts on a two-dimensional transverse plane. A longitudinal phase is gauge. Gauss removes its longitudinal electric partner in vacuum. The harmonic sector at zero momentum is measured separately.

**F07**

```math
\widehat{C^T C}=K I-dd^T,\qquad \operatorname{spec}(\widehat{C^T C})=(0,K,K),\qquad c=2qJ/S=1.
```

Both half-duration midpoint field steps rotate the oscillator. The following prediction is a diagnostic. All dispersion gates use the uncorrected frequency inferred from the recorded electric field.

**F08**

```math
\omega^2=K,\qquad \Omega_h=\frac4h\arctan\left(\frac{h\sqrt K}{4}\right).
```

## 3. Fixed launches and recording

All 20 inputs under `inputs/` remain reserved at $`t=0`$. They have had zero steps, substeps, derivative probes or solver calls. Only generation, hashing and static checks at time zero are permitted until the merged registration, explicit author release and independent author digest. The embargo covers every refinement, phase variant of a reserved launch, derivative, probe, substage, impulse, trial update, control and replay. Even one early evaluation of motion invalidates the plan. The restriction applies to reviewers. Use the pinned binary bytes for all arms. The generator is an explanation and a static reproduction aid.

Use periodic cubes of side 18 and 24 at unit lattice spacing. The change of side tests volume and the accessible long wavelengths. Use identical input bytes at time steps $`0.01`$ and $`0.005`$ for each preparation except L. The two L arms use the same bytes and time step. Every run has sector zero. No external forcing, projection or energy correction is allowed. All reported times are physical. Include both endpoints.

| Launch per side | Steps at coarse and fine | Save spacing in time | Purpose |
|---|---:|---:|---|
| M0 and M1 | $`100n`$ and $`200n`$ each | 1 | Standing electric waves without an imposed oscillation rate |
| X, Y and XY | 600 and 1200 each | 1 | Two traveling fronts and their crossing |
| Q1, Q2 and Q4 | 8 and 16 each | 0.01 | Broadband local field equations at three amplitudes |
| U | 200 and 400 | 0.25 | Texture with initially empty clocks |
| L | 1 and 1, both at 0.01 | 0.01 | Ordinary and `--control-no-L` |

The modal vectors in order are (1,0,0), (1,1,0), (1,1,1), (2,0,0), (2,2,0), (2,2,2), (3,0,0), (2,2,1), (0,1,0), (0,0,1). Choose the first coordinate vector $`e`$ minimizing the absolute projection on $`\hat d=d/|d|`$. For each vector construct

**F09**

```math
p_0=\frac{\hat d\times e}{|\hat d\times e|},\qquad p_1=\hat d\times p_0,\qquad
E_a(x)=0.00015\sum_{j=0}^9(p_s)_{j,a}\cos(k_j\cdot x+k_{j,a}/2+0.719+1.073j+0.27s).
```

Here $`s=0,1`$ selects the launch. The initial link phase vanishes. All 10 complex amplitudes must have magnitude $`0.000075`$ to absolute tolerance $`10^{-15}`$ with off-polarization norm below $`10^{-15}`$.

X moves along axis 0 with polarization 1. Y moves along axis 1 with polarization 2. XY is their exact sum in the two link variables. For propagation coordinate $`x`$ use $`o/n=0.21,0.43`$ respectively, $`k_j=2\pi j/n`$, $`a=(1,0.64,0.25)`$ and $`\epsilon=0.00065`$. The nonzero components are

**F10**

```math
E(x)=\epsilon\sum_{j=1}^3 a_j\cos(k_j(x-o)),\qquad
A(x)=\epsilon\sum_{j=1}^3 \frac{a_j\sin(k_j(x-o))}{2\sin(k_j/2)}.
```

Q uses NumPy PCG64 seeded by $`78091+17n`$. Draw two consecutive component-major uniform arrays $`a,b`$ on $`[-1,1)`$. For $`s=1,2,4`$ use the same coordinates scaled as follows.

**F11**

```math
A_s=\frac{0.32a}{s\|Ca\|_\infty},\qquad E_s=\frac{0.32 C^T b}{s\|C^T b\|_\infty}.
```

For U and L take periodic dual-site offsets from $`(0.49,0.42,0.55)n`$, angles $`z_i=2\pi x_i/n`$, $`r=n/(2\pi\cdot1.62)`$, $`(a,b,c)=r\sin z`$ and $`g=\exp(r^2\sum_i(\cos z_i-1))`$. Normalize the following four-vector and keep the tangent momentum as written.

**F12**

```math
U=\operatorname{unit}(1,0.42g(a+0.19c),0.34g(b-0.17a),0),\qquad
P=(0,0,0,0.27\alpha g(1+0.29c)).
```

The initial charge determinants vanish in this three-plane. Initially $`E=0`$ in both. All phases vanish in U. Only $`\theta_0=0.064g(b+0.37)`$ is supplied in L. The L branches share identical initial bytes.

## 4. Independent measurement and eligibility

Read every full state. Recompute the quaternion star and use stable logarithms for the face products. Compare both density maps with the engine. Use the two paired-edge quadrature orders of the pinned `measure_m12_3.py`, tolerances $`2\cdot10^{-8}`$ and $`3\cdot10^{-13}`$. Require their density agreement within $`10^{-9}`$ and integrated agreement within $`10^{-7}`$. An exact zero last coordinate permits zero volume order only with a zero map. Every recorded vertex must have scalar coordinate above 0.70. This open hemisphere contracts to the reference point, certifying degree zero for all four splits. The stricter scalar launch floor is 0.80. Use the pinned `window_m12_4.py` for endpoint consistency, all subflow extrema and iteration bounds.

Apply these numerical rules to **all** frames and both L arms. The engine's chart is mandatory throughout. Require recorded and window neighbor dots above $`\sqrt{3}/2+10^{-12}`$, unit and tangent errors below $`10^{-11}`$, momentum at most 0.1, electric magnitude below 1 and lifted curl magnitude below $`\pi/3-0.08`$ at samples. Impose Gauss and absolute total texture charge at most $`10^{-10}`$, Bloch and cube divergence at most $`10^{-11}`$, vacuum electric divergence at most $`5\cdot10^{-11}`$, exact vacuum texture in all M, X, Y, XY and Q records, and positive total energy. Require both per-site map discrepancies at most $`10^{-10}`$, total energy discrepancy at most $`10^{-9}`$ and recorded map totals within $`10^{-10}`$ of their summaries. Initial Gauss and both longitudinal RMS components must be at most $`10^{-12}`$, initial cube divergence at most $`2\cdot10^{-13}`$. Verify the initial phases, membership, contrast, overlap, harmonic and longitudinal bounds, U isolation and Q and XY identities against the pinned launches. Any ineligible launch is INVALID.

For the peak relative energy drift on each arm use

**F13**

```math
\delta_h=\max_t |H_h(t)/H_h(0)-1|,\qquad 3.7\le\delta_{0.01}^{U}/\delta_{0.005}^{U}\le4.3.
```

Require $`\delta_h\le5\cdot10^{-5}`$ for U and $`\delta_h\le10^{-6}`$ elsewhere including L. U has a resolved texture splitting error. Tiny vacuum drifts have no universal ratio requirement. Compare **every** common frame by the absolute component suprema of $`(U,P,\theta,E)`$, including the launch. For M and the three crossing arms the limits are (0, 0, 2e-7, 2e-7), for Q (0, 0, 2e-6, 5e-6), and for U (2e-5, 5e-6, 2e-8, 5e-8). Require the paired frequency difference divided by $`\sqrt K`$ at most $`2\cdot10^{-5}`$ per mode and polarization. All paired Q gains and residuals and both packet speeds must differ by at most $`10^{-4}`$. Exceedance anywhere is INVALID.

**Fault control.** Only after closure, calculate the independent ordinary L step using `reference.py` with time, segment and triangle orders (6,10,12) and (8,12,14). Require maximum component difference at most $`10^{-12}`$ and ordinary agreement with the higher order at most $`10^{-11}`$. Require a positive magnetic impulse on the ordinary arm, exactly zero on the omitted arm, an omitted momentum error against the higher order above $`10^{-11}`$ and an ordinary versus omitted momentum difference above $`10^{-10}`$. A broken fault control gives INVALID.

## 5. Physical measurements and prospective limits

All limits are inclusive. Use the two steps separately. A maximum or minimum over a time series below defines a single statistic on the indicated series. Frame-specific tests use their own indices. Report all ungated diagnostics too.

### 5.1 Polarizations, frequency and isotropy

Rephase the Fourier components to the centers in section 2. For the selected polarization $`p`$ set $`x=p^T\widehat E`$, $`y=(\hat d\times p)^T\widehat{\mathcal B}`$, $`a=|x_0|`$ and $`\Delta=1`$. The estimator uses all interior electric samples, clips its real cosine estimate to $`[-1,1]`$ and takes the principal branch. A vanishing response has frequency zero and unit recurrence error. The tested weak branch is below Nyquist. The observations alone do not rule out aliases outside it.

**F14**

```math
c_*=\frac{\operatorname{Re}\sum_j\bar x_j(x_{j-1}+x_{j+1})}{2\sum_j|x_j|^2},\qquad \omega_*=\arccos(c_*)/\Delta .
```

Check the recurrence norm divided by the interior electric norm. Check the two signed complex traces against the following oscillator, using only the measured frequency and initial complex amplitude.

**F15**

```math
x(t)=x_0\cos(\omega_* t),\qquad y(t)=-i x_0\sin(\omega_* t).
```

Correct the centered difference by the measured sinusoidal response only for this modal curl test. The separate Q test has no spectral correction.

**F16**

```math
D_*x_j=\frac{\omega_*\Delta}{\sin(\omega_*\Delta)}
\frac{x_{j+1}-x_{j-1}}{2\Delta},\qquad
D_*x=-i\sqrt K\,y,\qquad D_*y=-i\sqrt K\,x .
```

The curl error is the larger complex RMS residual divided by $`a\sqrt K`$. For each vector at each time, normalize the two six-component field columns by their own $`a`$. Compute the singular values of this complex matrix.

**F17**

```math
Z=\left[\frac{(\widehat E_0,\widehat{\mathcal B}_0)^T}{a_0}\quad
\frac{(\widehat E_1,\widehat{\mathcal B}_1)^T}{a_1}\right],\qquad
0.999\le\sigma_{\min}(Z)\le\sigma_{\max}(Z)\le1.001.
```

| Statistic | Requirement |
|---|---|
| Per vector and polarization | $`\lvert\omega_*^2/K-1\rvert\le5\cdot10^{-5}`$, recurrence at most 2e-6, signed curl error at most 5e-5 |
| Conversion and traces | $`\max \lvert y\rvert/a\ge0.90`$, both trace errors divided by $`a`$ at most 1e-5, maximum drift of $`(\lvert x\rvert^2+\lvert y\rvert^2)/a^2`$ from unity at most 1e-5 |
| Unwanted polarization | Combined off-axis norm in the electric and magnetic vectors divided by $`a`$ at most 1e-5, combined longitudinal norm divided by $`a`$ at most 1e-8 |
| Independent columns | Equation F17 and frequency splitting divided by $`\sqrt K`$ at most 1e-5 for each vector |
| Spectrum | Maximum outside-band RMS share across both arms at most 1e-5, retaining both signs of each vector. Unweighted affine fit of all 20 squared frequencies versus $`K`$ on each side must give absolute intercept at most 2e-5 and absolute slope error from unity at most 5e-5 |

At every vacuum frame, sum the longitudinal powers of both fields excluding zero momentum. Require its square root divided by the total six-component RMS at most $`10^{-8}`$. Require the same bound on the combined zero-mode RMS fraction.

**F18**

```math
L^2=\sum_{k\ne0}\frac{|d^T\widehat E|^2+|d^T\widehat{\mathcal B}|^2}{K}.
```

For the three fundamental axes, the face fundamental and the body fundamental, impose $`|v-1|\le0.015`$ for $`v=\omega_*/|k|`$, with within-side spread at most $`10^{-5}`$ over all five directions and both polarizations. At these momenta the exact linear lattice ratio is $`\sin(\pi/n)/(\pi/n)`$. For each direction and polarization, use $`a=18,b=24`$ as box labels in the following distinct limits.

**F19**

```math
\left|\frac{b^2v_b-a^2v_a}{b^2-a^2}-1\right|\le 2\cdot10^{-4},\qquad
\left|n^2(1-v_n)-\pi^2/6\right|\le 0.01 .
```

Also compare the axial (3,0,0) mode to (2,2,1) at equal continuum length. The difference of their measured phase speeds must reproduce the finite-spacing anisotropy to $`10^{-5}`$ for each polarization.

**F20**

```math
v_{221}-v_{300}=\frac{\sqrt{K_{221}}-\sqrt{K_{300}}}{6\pi/n}.
```

### 5.2 Broadband field equations

For Q, evaluate at time 0.04 using the nine measured configurations, $`\Delta=0.01`$. The antisymmetric weights from indices -4 to 4 give the centered derivative

**F21**

```math
D_8 f=\frac{3f_{-4}-32f_{-3}+168f_{-2}-672f_{-1}+672f_1-168f_2+32f_3-3f_4}{840\Delta}.
```

Use $`u=D_8E,v=C^T\mathcal B`$ and separately $`u=D_8\mathcal B,v=-CE`$ on all sites, including the relative signs.

**F22**

```math
g=\frac{\langle u,v\rangle}{\|v\|^2},\qquad R=\frac{\|u-v\|}{\|v\|}.
```

For each law require $`0.0003\le R_1\le0.01`$, $`R_4\le0.0005`$, $`|g_4-1|\le0.0005`$, and both ratios $`R_1/R_2,R_2/R_4`$ between 3.10 and 4.50. The lower bound at finite amplitude tests the nonlinear W1 response. A quadratic replacement could reproduce the tangent while missing that response. Report the same diagnostics after extrapolating each vector as $`(4v_{h/2}-v_h)/3`$ and likewise for $`u`$, without using extrapolation to rescue a miss.

### 5.3 Crossing and texture source

For each isolated front take the complex first circular moment of $`E^2+\mathcal B^2`$ at the physical positions along the propagation axis, normalized by that sum. Its magnitude must stay at least 0.25. Unwrap the phase, subtract the initial phase and divide by $`2\pi/n`$. The final displacement divided by 6 must reach 0.85. Require the displacement to track the following three-band beat to within 0.002 cell at all samples. Put $`\omega_j=2\sin(\pi j/n)`$.

**F23**

```math
s(t)=\frac{n}{2\pi}\operatorname{unwrap}\arg\left(\sum_{j=1}^2 a_j a_{j+1}\exp(i(\omega_{j+1}-\omega_j)t)\right).
```

For $`F=(E,\mathcal B)`$ take the spatial Euclidean norm of the six fields. In XY average each link component onto a vertex from the two adjacent links and each flux component from the four adjacent faces, denoting these fields by primes. The mixing signal prevents a vacuous superposition test.

**F24**

```math
\max_t\frac{\|F_{XY}-F_X-F_Y\|}{\|F_X+F_Y\|}\le10^{-5},\qquad
\min_t\frac{\sum_x|E'(x)\cdot\mathcal B'(x)|}{\|E'\|\,\|\mathcal B'\|}\ge0.10.
```

In U, require all of the following maxima at positive sample times. The electric transverse RMS excludes the harmonic and the longitudinal parts. The quadratic field fraction is a weak-signal diagnostic. The full nonlinear energy controls the drift.

**F25**

```math
E_{T,\mathrm{rms}}^2=n^{-3}\sum_x|E|^2-|\bar E|^2-\sum_{k\ne0}|d^T\widehat E|^2/K,\qquad
f=\frac{\|E\|^2+\|\mathcal B\|^2}{2H(0)} .
```

Require peak magnetic and transverse electric RMS each at least 1e-7, peak absolute local texture density at least 1e-6 and peak $`f`$ at least 1e-9. Divide the recorded peak subflow impulses by the full step size. Require at least 1e-6 for the current and 1e-11 each for the electric and magnetic reactions. These bounds test a resolved coupled signal from empty clocks. They do not measure an outgoing far-field radiation law.

## 6. Ordered verdict

1. **INVALID** on any early access, missing or unbound evidence, interruption, audit failure, ineligible input, guard, failed L discrimination, step disagreement, numerical failure or nonfinite value, anywhere. Preserve the full partial record. This rule takes precedence even after a confirmed physical miss.
2. **FAIL** if a section 5 statistic misses on both steps for the same key. The key includes the side or joint comparison, test, inequality, mode, polarization, amplitude pair, front or sample index as applicable. Aggregated quantities use the stated series and reduction. Separate isolated misses cannot combine across keys.
3. **INVALID** on any remaining single-step miss. An additional isolated miss cannot erase a confirmed one.
4. **PASS** if every requirement holds. Submit the data for Row 29 review. The maintainers decide the evaluation.

## 7. Cost and one-attempt rule

Four independently scheduled workers run 40 arms and 37,348 steps. A complete record has 412 paired state and map snapshots. The uncompressed binary budget is exactly

**F26**

```math
128\left(194\cdot18^3+218\cdot24^3\right)=530565120\ \mathrm{bytes}.
```

The timing scouts suggest about 17 minutes for collection with four similar physical cores. Reserve 30 minutes or more under contention, time for independent reading and audit, and at least 12 GiB free before launch. The estimate is never a kill timer. Journal starts and ends durably in per-arm files and assemble them in prescribed arm order. Timestamps, duration and the resulting hashes are specific to the attempt. A failed arm stops dispatch. Already active outputs are retained as evidence. **No retry or replacement is permitted for any reason.** Loss of power or a broken session after the attempt lock gives a permanent INVALID under this plan.

## 8. Release, audit and submission

Follow the pinned [procedure](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/README_m12_4.md). Require the merged public task bytes and merge hash, external qualification, explicit author and architect release after the merge, the author's separately computed SHA-256, the exact executable identity and flags. No release is part of the development package. A different author-side reviewer checks the raw evidence and supplies the review receipt and a separately hashed statement of scope. The maintainers issue no receipt, following the [review of M12.3](https://github.com/openwave-labs/openwave/pull/869#pullrequestreview-6576154138). Explain who checked which copies, programs, frames and exceptions, how the chronology was inspected and what the evidence cannot establish about unrecorded access. Neither local times nor a digest establishes the absence of other trials.

Submit the method, immutable artifacts, deviations, build and event records, independent reading, review scope, verdict and raw evidence or verifiable retrieval path in a separate results submission even for FAIL or INVALID. No thresholds change after access. Include the specific reasons and margins. This registration leaves the scorecard unchanged.

## 9. Reserved file identities

All paths in the table are relative to the [pinned directory](https://github.com/fiedorowiczsz-eng/torus-physics/tree/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4). Each pair of arms uses one file. The [static record](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/inputs/static.json) has SHA-256 `1255c563a637266c562b35882fcff3fb8614d44fb1036494e7adfaa439c2f87b`. The [qualification report](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/qualification.json) has SHA-256 `1806a352abc4d5a3f88e5c0531b3f40f6e5966b08f6f052e21b373e4854702ba`.

| Reserved input | SHA-256 |
| --- | --- |
| `inputs/L_18.bin` | `b62ea793da1ea50d1e978acac16bf47000ed3ac911e5bc3d5f367eaaaee54a2f` |
| `inputs/L_24.bin` | `9d54aef5e5672f42ab90ace30c25ee1040a828cfccc2853ac07c11ed9162615f` |
| `inputs/M0_18.bin` | `46140ef0bc0d7896eaaf5c086b84b91df0ef3c5e1a19bc224824687c1c4b45af` |
| `inputs/M0_24.bin` | `01b4c16bcd78c8287ba921191c57ce89d542dbf368ebb06a30ff748f165e8988` |
| `inputs/M1_18.bin` | `d6ac761622d33c4ae71c449c0e9810adf607b4a2e88f1a6c906b056b09ab9443` |
| `inputs/M1_24.bin` | `5c5136b6e571313daaff914f9d054b334c391fe2e6790214d31288f5006e2fcd` |
| `inputs/Q1_18.bin` | `7c6a7ac99e5f3ba1dc2f23547e08ba1f05e261e5ae0f2485a49e3796035d6791` |
| `inputs/Q1_24.bin` | `82491b67851ab538a7541c630bbd7fadf7ad43f211c66ccb5d45d193ce700169` |
| `inputs/Q2_18.bin` | `7281c593036e2dd1b6f08a5248ea8a8ebd8299c7a161c51e34bb4dfac3b02f79` |
| `inputs/Q2_24.bin` | `24d9df130e96d5297ed534bbed627c9f4798c1ec1fe9746eb9b9c4b7599d8957` |
| `inputs/Q4_18.bin` | `dca10c2b008ef134bb0177e38472719d87c5d07ed805f0ed65ffa93b2e2383ba` |
| `inputs/Q4_24.bin` | `971191429fa3b85ed4f468657b17191925ffacbcaf9d843870fe12662eec5238` |
| `inputs/U_18.bin` | `0cc624e492b7ce0e2731e4c5a96f429299a0f7a0129fe892b00229799cf26ccc` |
| `inputs/U_24.bin` | `e20591d577a7838c171dce13f90cd3ea6d1d2ee5f30d901400ec38e2bc5c9f76` |
| `inputs/XY_18.bin` | `679c119435795716d3c7cb282b6a33cb725cf7c16f3a469ac3584d1076b924e7` |
| `inputs/XY_24.bin` | `ab7b280f9a6a97ea6eb34f399c1ae828c6f9a56265ca87e2f2c79dcbddaae290` |
| `inputs/X_18.bin` | `d5c16a9ebc4f4b8eeae5a4634b67b30479d56fd94e7e21f503c25a6c88a09c34` |
| `inputs/X_24.bin` | `9bb910a102edf0a331be00fef8c5364e58472e58315ec29ef6eeddef61e28736` |
| `inputs/Y_18.bin` | `1a846f70bd0040676f352f17a238adbd1b3806907d82baf11f135a3192d1c9fd` |
| `inputs/Y_24.bin` | `e50f0ececf67270d36e99f8b301c9ca87bd19ca8d965436e5ae312efba34dd65` |

To check the [file inventory](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/SOURCE_SHA256SUMS), schedule, launch hashes and all 26 displayed equations, use the [offline checker](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/check_registration_m12_4.py) as described in the [README](https://github.com/fiedorowiczsz-eng/torus-physics/blob/d24f1548562e922dc0e6492b6bfd92e349730cc5/openwave/m12_4/README.md). It uses synthetic examples for the equations. No simulation is needed for review.

## 10. Deviations log

| Date (UTC) | Event |
| --- | --- |
| 2027-01-02 | Proposed registration. The 20 launches have only static checks. No execution release has been issued. |
