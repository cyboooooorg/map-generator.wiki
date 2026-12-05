# Study: the upper column's heating over the sunlit hemisphere, for issue #954

> Written 2026-12-05 for issue #954 (track T11, #757). The upper
> column's heating (`upper_shortwave`) is lit by diffuse light at the
> top. Study 54 § 3 measured that the sunlight integrated over the sunlit
> hemisphere, `2 ∫ μ F(μ) dμ` over 24 beam cosines, settles Earth's
> 0.01 bar 1.70 K warmer, 0.1 bar 0.75 K warmer and 1 hPa 0.25 K warmer.
> 24 beams cost 24 shortwave sweeps. This study looks for a quadrature
> of a few angles that holds the 24 beams' heating, measures its cost,
> and settles how the heating meets the albedo, which stays on the
> diffuse light. Probes on main `b9d24da9` (appendix); #978, merged
> since as `33ae751a`, does not touch the radiation or the climate.

## Summary

- **Why the diffuse light is not the hemisphere's mean.** In an exact
  radiative transfer, diffuse light from every direction is the
  hemisphere's mean of the beams, weighted by `μ dμ`. The code's
  two-stream layers do not carry that identity: diffuse light crosses
  each layer at one slant (the diffusivity factor, an effective cosine
  of 1/1.66), while the beams' mean transmits `2 E₃(τ)`. On Earth's
  ozone the two agree at 1 hPa and part at 10 hPa, deeper in the
  Hartley band (study 54 § 3; § 2 here).
- **The reference.** 24 beam cosines at the midpoints of [0, 1] hold
  the heating of 96 within 0.11 % and Earth's equilibrium within
  0.04 K: they are the reference (§ 1).
- **The rule.** Four Gauss-Legendre points on `[0, 1]` of the
  integrand `2 μ F(μ)`, under the budget below, hold the 24 beams'
  equilibrium within 0.06 K from 0.2 bar to 1 hPa on both loops, and
  their heating's shape within 0.22 % at 10⁻³, 10⁻² and 10⁻¹ of the
  surface pressure on every reference column (§§ 2-3). Gauss points
  with the weight `μ` on `[0, 1]` (whose one-point rule is the beam at
  `μ₀ = 2/3`) converge more slowly (§ 2).
- **The budget** (§ 4, the user's decision of 2026-12-05). The beams'
  air absorbs 0.0022 more of the light than the diffuse light's
  (Earth's skin column), and their albedo is 0.0010 higher. The albedo
  and the air's total stay the diffuse light's (`Paths::budget`, the
  Bond albedo's set-up); the beams give the heating's shape, scaled to
  the diffuse light's total, and the haze's slab keeps the diffuse
  light's share. The budget closes as before.
- **What it moves.** Earth settles at 203.86 K at 0.1 bar on the tests'
  loop (203.15 K on `system`'s), 225.75 K at 0.01 bar and 262.17 K at
  1 hPa (RFMIP 205.59, 228.49 and 262.18 K): +0.57, +1.28 and −0.41 K
  from main. Every test of tiers 1 and 2 passes; `CLOUD_EMISSIVITY`
  (0.845) and `CLOUD_ALBEDO` (0.317) hold.
- **The cost.** Four sweeps more per heating; the upper-air census takes
  21.8 s against 21.3 to 21.6 s on main (§ 6).

## 1. The light and its reference

The heating per unit of the light at the top, global mean over the
sunlit hemisphere, is `2 ∫₀¹ μ F(μ) dμ`, `F(μ)` the heating under a beam
at `μ` per unit of flux on a horizontal plane (`TopLight::Beam`,
`Paths::fluxes`): the area of the hemisphere lit at a cosine `μ` grows as
`dμ`, and each unit of it takes `μ` of the beam. For a single absorbing
layer of optical depth `τ`, the transmission is `2 ∫₀¹ μ e^{−τ/μ} dμ =
2 E₃(τ)` (substitute `t = 1/μ` in the exponential integral `E_n(τ) =
∫₁^∞ e^{−τ t} t^{−n} dt`), which the two-stream diffuse light replaces
by `e^{−1.66 τ}`.

The reference follows study 46 § 10 and study 54 § 3: `n` beams at the
midpoints `μ_k = (k − ½)/n` with weights `2 μ_k / n`. On Earth's skin
column (the census's oxygenated Earth, the first pass of `system`'s
loop), against 24 points:

| Points | Air's total | 1 hPa | 10 hPa | 100 hPa |
| --- | --- | --- | --- | --- |
| 48 | −0.03 % | −0.02 % | −0.07 % | −0.09 % |
| 96 | −0.03 % | −0.03 % | −0.11 % | −0.09 % |

Earth's equilibrium under 96 points lies within 0.04 K of 24 at every
level (§ 3). The study compares with the 24 points, as study 54 did.

## 2. The rules

The candidates, each `Σ wᵢ F(μᵢ)` with `Σ wᵢ = 1`:

- **Gauss with the weight μ** on `[0, 1]` (Gauss-Jacobi, `α = 0`,
  `β = 1`, shifted), integrand `F(μ)`: `N = 1` is `μ = 2/3`, the
  insolation-weighted cosine (Cronin 2014) and the code's
  `TopLight::Beam`; `N = 2` is `μ = (6 ± √6)/10`.
- **Gauss-Legendre** on `[0, 1]`, integrand `2 μ F(μ)`: the nodes
  `(1 + xᵢ)/2` and weights `μᵢ aᵢ` of the Gauss-Legendre abscissas `xᵢ`
  and weights `aᵢ` on `[−1, 1]` (Abramowitz & Stegun 1964, § 25.4.29).
  For `N = 4`:

| μ | Weight |
| --- | --- |
| 0.0694318442 | 0.0241522034 |
| 0.3300094782 | 0.2152140823 |
| 0.6699905218 | 0.4369310726 |
| 0.9305681558 | 0.3237026417 |

The nodes and weights were computed here from the orthogonal
polynomials' exact moments (appendix): `xᵢ = ±0.3399810436`,
`±0.8611363116` and `aᵢ = 0.6521451549`, `0.3478548451`. The handbook's
table was not consulted for this study.

Why the weight `μ` does worse was not tested. A likely reason: a layer
at depth `τ` under a beam at `μ` absorbs about `(Δτ/μ) e^{−τ/μ}`, which
grows as `1/μ` toward the horizon where `τ` is small; `F(μ)` then
follows no polynomial near `μ = 0`, while `2 μ F(μ)` stays bounded.

**The heating, beams alone** (no scaling), against 24 points, on each
reference column's skin column at 10⁻³, 10⁻² and 10⁻¹ of its surface
pressure (1, 10 and 100 hPa on Earth), with the air's total first:

| Rule | Earth, O₂ | Earth, 3300 K host | Earth, no O₂ | Mars | 52 bar CO₂ |
| --- | --- | --- | --- | --- | --- |
| Diffuse (main) | −1.26 / +0.26 / −5.04 / −3.74 | −0.34 / −4.05 / −5.03 / −2.27 | −0.41 / −2.90 / −1.93 / −1.57 | −1.03 / −1.79 / +0.09 / +0.22 | +0.17 / −0.90 / +0.51 / +3.23 |
| Weight μ, 1 (`μ₀ = 2/3`) | −3.89 / −6.46 / −8.11 / −7.95 | −2.40 / −10.11 / −10.48 / −6.64 | −2.68 / −6.41 / −5.42 / −4.80 | −3.39 / −6.16 / −2.83 / −2.34 | +0.86 / −3.61 / −2.14 / +2.53 |
| Weight μ, 2 | −0.98 / +0.04 / −3.36 / −2.30 | −0.46 / −2.34 / −3.33 / −1.70 | −0.49 / −2.18 / −1.17 / −1.05 | −0.86 / −1.16 / −1.00 / −0.70 | +0.11 / −0.73 / −0.23 / +0.84 |
| Weight μ, 3 | −0.37 / +0.04 / −1.68 / −0.89 | −0.15 / −0.95 / −1.58 / −0.77 | −0.15 / −0.66 / −0.39 / −0.48 | −0.36 / −0.44 / −0.50 / −0.37 | +0.03 / −0.23 / −0.06 / +0.14 |
| Weight μ, 4 | −0.18 / −0.18 / −0.99 / −0.38 | −0.07 / −0.58 / −0.88 / −0.41 | −0.06 / −0.23 / −0.20 / −0.29 | −0.20 / −0.27 / −0.22 / −0.19 | +0.01 / −0.11 / 0.00 / 0.00 |
| Legendre, 2 | +0.58 / +1.09 / +0.48 / +1.19 | +0.40 / +1.52 / +0.97 / +0.77 | +0.47 / +1.26 / +0.95 / +0.57 | +0.44 / +0.97 / +0.13 / +0.07 | −0.15 / +0.66 / +0.39 / −0.84 |
| Legendre, 3 | +0.19 / −0.43 / +0.25 / +0.55 | +0.09 / +0.15 / +0.39 / +0.28 | +0.11 / +0.57 / +0.19 / +0.10 | +0.11 / +0.09 / +0.22 / +0.10 | −0.02 / +0.14 / +0.06 / −0.28 |
| Legendre, 4 | +0.07 / −0.16 / +0.11 / +0.26 | +0.02 / 0.00 / +0.17 / +0.16 | +0.03 / +0.07 / +0.05 / +0.10 | +0.03 / 0.00 / +0.09 / +0.08 | 0.00 / +0.03 / 0.00 / 0.00 |

(%, total / 10⁻³ / 10⁻² / 10⁻¹ of the surface pressure.) Titan is left
out: its layers take 2 × 10⁻⁸ of the light, the haze's slab on top 0.64
of it (#750), and no rule moves its equilibrium (§ 4 for the haze).

## 3. Earth's equilibrium

Earth of the RCE tests (`rce_tests`), settled on the tests' loop (the
heating fixed on the skin column) and on a loop recomputing the heating
on each pass's profile until a pass takes no step (`system`'s, four
passes), K. The tests' loop gives back study 54 § 3 within 0.01 K
for the diffuse light and the 24 beams (`CLOUD_EMISSIVITY` 0.845 since
study 55 § 4), and `system`'s loop its recomputed diffuse row within
0.01 K.

**Beams alone:**

| Rule, loop | 0.2 bar | 0.1 bar | 0.05 bar | 0.02 bar | 0.01 bar | 1 hPa |
| --- | --- | --- | --- | --- | --- | --- |
| Diffuse, fixed | 206.60 | 203.29 | 206.93 | 215.98 | 224.47 | 262.58 |
| 24 points, fixed | 206.97 | 204.04 | 208.11 | 217.65 | 226.17 | 262.83 |
| 96 points, fixed | 206.96 | 204.02 | 208.08 | 217.61 | 226.13 | 262.81 |
| Weight μ, 2, fixed | 206.74 | 203.58 | 207.40 | 216.61 | 225.06 | 262.35 |
| Weight μ, 3, fixed | 206.88 | 203.85 | 207.81 | 217.16 | 225.63 | 262.58 |
| Weight μ, 4, fixed | 206.93 | 203.95 | 207.96 | 217.39 | 225.86 | 262.66 |
| Weight μ, 5, fixed | 206.95 | 203.99 | 208.03 | 217.49 | 225.97 | 262.72 |
| Legendre, 2, fixed | 207.07 | 204.22 | 208.37 | 217.91 | 226.39 | 263.14 |
| Legendre, 3, fixed | 207.02 | 204.13 | 208.24 | 217.79 | 226.28 | 262.81 |
| Legendre, 4, fixed | 206.99 | 204.08 | 208.17 | 217.72 | 226.22 | 262.84 |
| Legendre, 5, fixed | 206.98 | 204.05 | 208.13 | 217.68 | 226.20 | 262.83 |
| Diffuse, recomputed | 206.04 | 202.49 | 206.23 | 215.49 | 224.09 | 262.82 |
| 24 points, recomputed | 206.41 | 203.23 | 207.41 | 217.17 | 225.81 | 263.10 |
| 96 points, recomputed | 206.40 | 203.22 | 207.38 | 217.13 | 225.77 | 263.08 |
| Legendre, 4, recomputed | 206.43 | 203.28 | 207.48 | 217.24 | 225.87 | 263.10 |

**The beams' shape, scaled to the diffuse light's total (§ 4):**

| Rule, loop | 0.2 bar | 0.1 bar | 0.05 bar | 0.02 bar | 0.01 bar | 1 hPa |
| --- | --- | --- | --- | --- | --- | --- |
| 24 points, fixed | 206.85 | 203.83 | 207.83 | 217.27 | 225.72 | 262.20 |
| 96 points, fixed | 206.85 | 203.82 | 207.81 | 217.24 | 225.70 | 262.20 |
| Legendre, 2, fixed | 206.90 | 203.91 | 207.95 | 217.34 | 225.72 | 262.20 |
| Legendre, 3, fixed | 206.88 | 203.89 | 207.91 | 217.34 | 225.76 | 262.09 |
| **Legendre, 4, fixed** | 206.87 | **203.86** | 207.88 | 217.32 | **225.75** | **262.17** |
| Weight μ, 4, fixed | 206.83 | 203.77 | 207.72 | 217.06 | 225.47 | 262.12 |
| 24 points, recomputed | 206.41 | 203.11 | 207.20 | 216.82 | 225.38 | 262.46 |
| Legendre, 2, recomputed | 206.34 | 203.11 | 207.25 | 216.86 | 225.35 | 262.46 |
| **Legendre, 4, recomputed** | 206.43 | **203.15** | 207.25 | 216.88 | 225.41 | 262.44 |
| RFMIP, mean of T | | 205.59 | | | 228.49 | 262.18 |

**The criterion** (the user's, 2026-12-05): the fewest points whose
Earth settles within 0.1 K of the 24 points' at 0.1 bar, 0.01 bar and
1 hPa on both loops, and whose heating lies within 2 % of theirs at 1,
10 and 100 hPa on every reference column. Scaled, two Legendre points
pass it (+0.08 K at 0.1 bar at most, 1.12 % of shape at most), but
leave +0.12 K at 0.05 bar and move the census's cold point (§ 5); four
pass it with +0.06 K at most from 0.2 bar to 1 hPa and 0.22 % of shape
at most:

| Shape against 24 points, scaled | Earth, O₂ | 3300 K host | No O₂ | Mars | 52 bar CO₂ |
| --- | --- | --- | --- | --- | --- |
| Diffuse | +1.54 / −3.83 / −2.51 | −3.72 / −4.71 / −1.94 | −2.50 / −1.53 / −1.16 | −0.77 / +1.13 / +1.26 | −1.07 / +0.34 / +3.05 |
| Legendre, 2 | +0.50 / −0.10 / +0.65 | +1.12 / +0.56 / +0.37 | +0.79 / +0.48 / +0.10 | +0.53 / −0.30 / −0.37 | +0.81 / +0.51 / −0.70 |
| Legendre, 3 | −0.62 / +0.07 / +0.39 | +0.07 / +0.29 / +0.16 | +0.47 / +0.09 / 0.00 | −0.01 / +0.11 / −0.01 | +0.15 / +0.11 / −0.28 |
| **Legendre, 4** | −0.22 / +0.04 / +0.22 | −0.03 / +0.15 / +0.12 | +0.05 / +0.02 / +0.10 | −0.02 / +0.06 / +0.05 | +0.03 / +0.06 / 0.00 |

(%, 10⁻³ / 10⁻² / 10⁻¹ of the surface pressure; the diffuse light's
row is the shape main has.) Four Legendre points were chosen with the
user (2026-12-05) over two: about the same cost (§ 6), the margin
everywhere.

## 4. The budget: the beams' shape, the diffuse light's total

On Earth's skin column of `rce_tests`, under 24 beams and under diffuse
light:

| Light | Albedo | Air (layers) |
| --- | --- | --- |
| 24 beams | 0.28448 | 0.16867 |
| Diffuse | 0.28347 | 0.16649 |

Heating the layers by the beams while the climate keeps the diffuse
light's albedo and air (`Paths::budget`) would count 0.0022 of the light
(0.74 W/m² under 340.25 W/m²) both in the air and at the ground, and break
`the_upper_light_closes_on_its_budget`. Three ways were weighed with the
user:

- **A.** The beams' layers, the diffuse budget: the budget does not
  close.
- **B.** The beams' shape, scaled to the diffuse light's layers' total,
  the haze's slab the diffuse light's: the budget closes, the albedo
  stays the Bond albedo's set-up (#851; study 34's exact column, #727).
- **C.** Everything from the beams, the albedo too: against #954's
  scope and #851's choice; `CLOUD_ALBEDO` would need a refit.

**B was chosen** (the user, 2026-12-05). It keeps 1.25 K of study 54's
+1.70 K at 0.01 bar (225.72 against 226.17 K for 24 points) and moves
1 hPa onto RFMIP (262.20 against 262.18 K). Which total is nearer an
exact column, the diffuse light's or the beams', was not measured.
Issue #727 compared study 34's exact column (scalar adding-doubling, 12
Gauss streams per hemisphere) with the code's diffuse light (0.0028 of
clear-sky albedo under it) and with one beam at `μ₀ = 2/3` (0.0075
under it), not with the hemisphere's beams; the beams' 0.0010 over the
diffuse light here is on Earth's cloudy column, not that clear sky.

The haze's slab is computed under each light from that light's fluxes
at the top; B keeps the diffuse light's. A first probe scaled the
layers with the haze still in the top layer and took the haze off under
the beams: Titan, whose layers take 2 × 10⁻⁸ against the haze's 0.64,
then failed to settle (60 iterations at its second pass). Scaling the
layers once the diffuse haze is off, as B does, settles Titan in five
passes, as on main.

## 5. What it moves

Probes with Legendre's four points, scaled (B).

**Tiers 1 and 2**: 1435 tests pass (the two budget closure tests
included). The pinned digests of the reference systems do not move:
they pin the draw, not the climate. The drawn systems' climates change,
so `system`'s engine version moves (to 25).

**The checks the change could move:**

| Test | Main | B, 4 points |
| --- | --- | --- |
| `earths_clouds_take_what_ceres_measures`: effect | 25.726 W/m² | 25.722 W/m² |
| Same: clear sky | 259.873 W/m² | 260.171 W/m² |
| Same: tropopause | 0.2556 bar, 211.71 K | 0.2556 bar, 211.87 K |
| Same: cold point | 0.0907 bar, 203.28 K | 0.1018 bar, 203.84 K |
| `earth_keeps_its_bond_albedo` | 0.29295 | 0.29295 |
| `earths_ozone_takes_what_the_sources_find` | 8.048 W/m² | 8.048 W/m² |
| `earth_snowballs_as_often_as_hoffman_dates` | 0.011007 / 0.119768 bar, 0.01366 | unchanged |
| `a_runaways_ozone_lowers_its_plateau` | passes | passes (the plateau not printed) |

`CLOUD_EMISSIVITY` refitted by its own method (study 55 § 4) gives
0.845 × 25.7 / 25.722 = 0.8443, rounded up so that the effect does not
fall under CERES's: **0.845, unchanged**. `CLOUD_ALBEDO` holds (the Bond
albedo does not move: the albedo stays the diffuse light's).

**The upper air census** (`the_upper_air_census`, the carbon cycle
holding 288 K):

| Air | CO₂ held, main | B, 24 points | B, 4 points | B, 2 points |
| --- | --- | --- | --- | --- |
| Earth, 0.21 bar O₂ | 3.730e-4 bar | 3.938e-4 | 3.946e-4 | 3.953e-4 |
| Earth, 0.21 bar O₂, 3300 K host | 7.302e-6 bar | 7.283e-6 | 7.428e-6 | 7.303e-6 |
| Earth, no O₂ | 1.29557e-3 bar | 1.29758e-3 | 1.29761e-3 | 1.29789e-3 |

| Air | Cold point, main | B, 24 points | B, 4 points | B, 2 points |
| --- | --- | --- | --- | --- |
| Earth, 0.21 bar O₂ | 0.1166 bar, 204.2 K | 0.1166 bar, 204.7 K | 0.1166 bar, 204.8 K | 0.1468 bar, 205.9 K |
| Earth, 0.21 bar O₂, 3300 K host | 0.0926 bar, 199.6 K | 0.0926 bar, 199.4 K | 0.0926 bar, 199.9 K | 0.0926 bar, 199.4 K |

The carbon cycle magnifies small heating differences: under the 3300 K
host, four points hold 2.0 % more CO₂ than 24 points, two points 0.3 %;
on the oxygenated Earth, 0.2 % and 0.4 %. Mars and Titan settle within
0.1 K of main; #850's 52 bar Earth still fails to settle at its first
pass, as its test asks.

## 6. Cost

`the_upper_air_census` in release: 21.3 and 21.6 s on main (two runs),
21.3 s with two points, 21.8 s with four, 25.7 s with 24 (one run each,
under B). Each heating takes four beam sweeps besides the diffuse one
(the albedo's); the census settles six airs in 3 to 5 passes each. The
tiers' budgets are measured on the branch.

## Calibrations

None. The rule is a quadrature (a definition); the choice of four
points and of B is the user's.

## Searched and not found

- A published accuracy of few-point zenith-angle quadratures for the
  global-mean heating of a stratosphere. Hogan & Hirahara (2016) study
  the zenith angle's sampling within a model's time step and its
  stratospheric bias, not a global-mean column (from a search; not
  read).
- A published use of Gauss points with the weight `μ` for the sunlit
  hemisphere's mean.
- Whether the diffuse light's total or the beams' lies nearer an exact
  column (§ 4).

## Sources

- Abramowitz, M., Stegun, I. A. (1964). *Handbook of Mathematical
  Functions*, NBS Applied Mathematics Series 55, § 25.4.29 and Table
  25.4 (Gauss-Legendre abscissas and weights).
- Cronin, T. W. (2014). *Journal of the Atmospheric Sciences* 71, 2994.
  [doi:10.1175/JAS-D-13-0392.1](https://doi.org/10.1175/JAS-D-13-0392.1).
  The insolation-weighted cosine, 2/3.
- Hogan, R. J., Hirahara, S. (2016). *Geophysical Research Letters* 43,
  482. [doi:10.1002/2015GL066868](https://doi.org/10.1002/2015GL066868).
  Found by a search; not read.
- Pincus, R., Forster, P. M., Stevens, B. (2016). *Geoscientific Model
  Development* 9, 3447.
  [doi:10.5194/gmd-9-3447-2016](https://doi.org/10.5194/gmd-9-3447-2016).
  RFMIP's mean temperatures, as study 54 § 1.
- Study 34 ([34-ozone-oxygen-aerosols-audit](34-ozone-oxygen-aerosols-audit))
  through issue #727: the exact column, against which the diffuse light
  and one beam were compared; issue #851: the diffuse light as the Bond
  albedo's set-up.
- Study 46 ([46-column-upper-atmosphere](46-column-upper-atmosphere)),
  § 10: the 24 midpoints.
- Study 54 ([54-lower-stratosphere-rfmip](54-lower-stratosphere-rfmip)),
  § 3: the variants this study starts from.
- Study 55 ([55-ozone-global-shape](55-ozone-global-shape)), § 4: the
  cloud emissivity's refit.

## Appendix: the probes

An uncommitted patch on main `b9d24da9` (4 files, 101 lines added and
15 removed):

- `albedo.rs`: `upper_shortwave`'s heating lit by a rule of beams
  (`μ, w` pairs from a variable), the albedo and the budget diffuse; a
  switch for B's scaling, the haze kept from the diffuse light;
- `shortwave.rs`: `TopLight::Beam` out of test-only code;
- `rce_loop.rs`: each rule's heating on the first pass's skin column,
  at 10⁻³, 10⁻² and 10⁻¹ of the surface pressure (`c_p` 1004 J/kg/K for
  every air: the comparisons are relative);
- `rce_tests.rs`: `study_probe_rules`, Earth settled on both loops per
  rule.

The nodes and weights: a scratch script building the orthogonal
polynomials from their exact moments (`1/(k + 2)` for the weight `μ`,
`1/(k + 1)` for Legendre's), their roots by bisection, the weights from
the moments. Run in release with `--ignored --test-threads 1`.

(Corrected 2026-12-05, after review: the exact column the single beam
was compared with is study 34's, through issue #727, as
`docs/science/radiative-transfer.md` cites it; the first version
attributed the comparison to #851 alone. § 4 now also gives #727's
diffuse light against that column. No conclusion changes.)
