# 78. The zonal energy balance out of its domain

Issue #1145: `map-generator system --seed 174 --archetype super-earth=1`
fails with `contract.not-finite: code=surface.zonal.water`. The seasonal
energy balance (study 42, `science::energy_balance::seasonal`) gives its
two polar bands negative absolute temperatures; `water_cycle` then
divides 0 by 0. This study measures where the negative temperatures come
from, reads what the published energy balance models say about their
domain and what they do to stay physical, tries the published remedy (a
nonlinear outgoing flux on a latitude grid) on the model's own column,
and records the rule #1145 adopts.

Measured on main 98ef2924 (system engine 65), with a diagnostic print in
a throw-away worktree; no file of the repository changed.

## 1. The case

The planet of seed 174 (super-earth), as the climate solver hands it to
the zonal balance:

| Quantity | Value |
| --- | --- |
| Global mean surface temperature | 282.6 K |
| Air | 13.98 bar CO₂, 2.36 bar N₂, 0.04 bar Ar, 0.009 bar H₂O |
| Gravity | 21.5 m s⁻² |
| Rotation period | 6 614 s (1.84 h, 13 times Earth's rate) |
| Global-mean insolation `Q` | 163.9 W m⁻² |
| Longwave slope `B = dOLR/dT` at the mean | 0.072 W m⁻² K⁻¹ |
| Diffusion `D` | 0.0196 W m⁻² K⁻¹ |
| Sea share | 0.105 |
| Ice edge | polar caps from `x = 0.925` |

The profile, zonal mean of land and sea (K), step 0:

| Band | 0 (south pole) | 1 | 2 | 9 | 17 (equator) | 34 | 35 (north pole) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T | −5.7 | 57.5 | 111.6 | 336.9 | 418.3 | 54.2 | −8.9 |

Every step is negative at both poles (−5.6 to −9.5 K). The seasonal
amplitude is a few kelvin: the profile is the annual one. Its Legendre
coefficients are `a₀ = 283.6`, `a₂ = −287.8`, `a₄ = −30.4`,
`a₆ = −7.7` K.

## 2. Not the truncation

The hypothesis of the issue was that cutting a steep profile at modes 0
to 6 undershoots at the poles. Raising the modes to 0–20 (and the
annual shape to the even modes 2–20) in the throw-away build:

| Modes | `a₂` | `a₈` to `a₂₀` | South pole band | North pole band |
| --- | --- | --- | --- | --- |
| 0–6 | −287.8 | — | −5.7 to −9.4 | −5.6 to −9.1 |
| 0–20 | −289.4 | each below 2 K | −8.0 to −11.5 | −8.0 to −11.0 |

The series converges (NCC81, p. 99: "series (25) converges rapidly"), and
the converged profile is colder at the poles, not warmer. The
truncation is not the cause: the linear model's own solution is below
0 K.

## 3. The cause: a tangent slope stretched over 400 K

Each even mode of the annual balance is `Tₙ = Q Hₙ aₙ / (n(n+1) D + B)`
(NCC81 eq. 25; `Annual::mode`). The pole-to-equator contrast grows as
`Q / (B + 6D)` for the dominant mode 2:

| Planet | `Q` | `B` | `D` | `Q / (B + 6D)`, K |
| --- | --- | --- | --- | --- |
| Earth (NCC81: `B = 2.09`, `D_E = 0.494`) | 340 | 2.09 | 0.494 | 67 |
| Seed 174 super-earth | 164 | 0.072 | 0.0196 | 865 |

(derived). Both terms of the denominator are 25 to 30 times Earth's:

- **`B`** is the centred difference of the column's outgoing flux at the
  global mean (`ClimateBody::longwave_slope`, ±1 K). The column of this
  planet, computed by the model at 20 K steps of surface temperature,
  is far from a line:

  | T (K) | OLR (W m⁻²) |
  | --- | --- |
  | 20 | 39.1 |
  | 100 | 38.8 |
  | 160 | 41.9 |
  | 200 | 55.4 |
  | 240 | 80.4 |
  | 280 | 84.5 |
  | 320 | 97.7 |
  | 360 | 137.1 |
  | 400 | 247.5 |
  | 420 | 340.4 |

  At the mean the curve is at a shoulder (`B = 0.07`); over the 0–420 K
  of the profile the secant slope is about 0.7 (derived). The linear
  balance extrapolates the tangent 280 K away from where it was taken.
  Study 42, § 3, chose this slope ("one code path for the longwave")
  and noted it is not NCC81's, a slope across latitudes; on Earth the
  two differ by 5 %. Here they differ by an order of magnitude.
- **`D`** is `D_E (p/p_E)(c_p/c_pE)(m/m_E)⁻²(Ω/Ω_E)⁻²` (Williams &
  Kasting 1997; `science::energy_balance::diffusion`). At 13 times
  Earth's rotation `Ω⁻²` divides it by about 170. The page already says
  the law was "tested by its authors from about 1/3 to 3 bar under a
  24 h day only"; this planet has 16 bar and a 1.84 h day.

## 4. It is not one seed

A census of the band temperatures of every zonal profile drawn on main
(seeds 1–100 of six rocky archetypes, 1–122 of earth-like; every planet
of each system, 1 597 profiles):

| Archetype | Profiles | Coldest band, K | Below 150 K | Below 0 K |
| --- | --- | --- | --- | --- |
| earth-like | 312 | 60.8 | 5 | 0 |
| lava-world | 247 | 54.5 | 6 | 0 |
| mars-like | 260 | 60.8 | 2 | 0 |
| mercury-like | 239 | 60.8 | 4 | 0 |
| ocean-world | 250 | 58.4 | 3 | 0 |
| super-earth | 231 | 54.1 | 25 | 0 |
| venus-like | 258 | **−1 334.2** | 4 | 1 |

Venus-like seed 79 has a planet with an 80 bar steam atmosphere (79.7
bar H₂O, 0.55 bar CO₂), a 3.7 h day, `Q = 1005`, `B = 0.136`,
`D = 0.0034`: its bands run from −1 334 K to +1 378 K, and the system
**succeeds**: its JSON holds 192 negative temperatures under
`surface/zonal/profile`. It has no sea, so `water_cycle` does not run
and nothing stops it. Seed 174 fails only because its sea makes the
water cycle read the profile. The defect is the profile, not the water
cycle.

## 5. What the literature says

### The linear outgoing flux is an Earth fit

NCC81, § 2, eq. 7: "Budyko [1969] suggested that the infrared radiation
to space can be represented as a linear function of the surface
temperature … `I = A + BT` … where A and B are constants deduced from
observations", `A = 203.3 W m⁻²`, `B = 2.09` from the northern
hemisphere. § 4 ("Infrared parameterization"): Cess (1976) "applied (66)
to climatological records of zonal mean surface temperatures, cloud
cover, and satellite-observed emitted fluxes … For each 10° latitude
zone … the parameterization fits the northern hemisphere data with a
maximum error of 1.2 % of the emitted flux." `B` is thus a fit across
the zones of Earth's climate, the range of temperatures the observed
zones span; NCC81 give no wider range, and add (§ 9, "Discussion")
that "changes in the infrared formula due, for example, to lapse rate
changes ought to be included. As such feedbacks remain largely
unknown, they were not treated extensively in this review."

### Published models that leave Earth drop the line

- **Williams & Kasting 1997** (Icarus 129, 254; the source of our `D`),
  appendix E: "Because we sought a numerical, rather than analytic,
  solution to the energy-balance equation, Eq. (1), we did not require
  the form of I to be the simple linear function of T (e.g., A + BT)
  used in similar models (Caldeira and Kasting 1992, North et al.
  1981). We thereby used a higher-order polynomial in T to obtain a low
  rms error (4.56 W m⁻²) over a larger range (190 K ≤ T ≤ 380 K) of
  temperatures". "Our model divides Earth into 18 latitudinal zones,
  each 10° wide." The fit "may be applied in the range 10⁻⁵ ≤ p ≤ 10
  bars".
- **Spiegel, Menou & Scharf 2008** (ApJ 681, 1609), § 2.2: "solved on a
  grid uniformly spaced in latitude … 1.25° in latitude (145 grid points
  pole–to–pole)". Their fiducial cooling (§ 2.1, Table 1, read in a
  summary) is `I = σT⁴ / (1 + ¾ τ_IR)` with `τ_IR = 0.79 (T/273 K)³`;
  the linear North & Coakley form is their model 3, kept for comparison.
- **Vladilo et al. 2015** (ApJ 804, 50, the ESTM), § 2.2.1: tables
  `OLR(T, p, g, pCO₂, pCH₄)` from a column model, "interpolated at the
  zonal and instantaneous value of T". Abstract: "The parameterization
  is valid for rotating terrestrial planets with shallow atmospheres and
  moderate values of axis obliquity (ϵ ≲ 45°)"; tested over
  `0.5 ≲ Ω/Ω⊕ ≲ 2`, `0.3 ≲ p ≲ 10 bar`; § 2.2.3: "we limit the surface
  pressure at p ≲ 10 bar"; § 3.1.1: the `Ω⁻²` law of earlier models "is
  not supported by the 3D model", which gives `Ω^(−4/5)`. Runs stop at
  the boiling point and on a runaway test (appendix A, read in a
  summary).

### Fast rotation and thick CO₂ make cold poles, then CO₂ caps

Turbet et al. 2017 (EPSL 476, 11), 3D model, § 3.4.2: "A high rotation
rate reduces the latitudinal transport and thus increases the
equator-to-pole surface temperature gradient …, favoring CO₂
condensation at the poles." § 3.1, regime 3: "atmospheric CO₂
collapses … with two permanent CO₂ ice polar caps." The direction of
our `D` is right; its size at 13 Ω⊕ is untested. And the poles of seed
174 cannot reach what the profile gives: CO₂ at 13.98 bar condenses
near 242.5 K (`volatiles::co2_saturation_pressure`, Span & Wagner,
derived), so the six bands nearest each pole (about |φ| > 50°) sit
below CO₂'s condensation curve. The model holds no CO₂ condensation by
latitude.

### How the published models stay above 0 K

None of the papers read uses a temperature floor. They stay physical in
two ways:

1. **An outgoing flux that falls with T on a grid** (Spiegel et al.,
   Vladilo et al., Williams & Kasting): where the flux tends to 0 with
   T, as `σT⁴ / (1 + ¾τ)` does, a cold zone emits less and cannot fall
   below 0 K (derived: at a minimum of T the diffusion term is
   non-negative, so `I(T_min) ≥ absorbed ≥ 0`).
2. **A declared domain, and runs outside it refused** (Williams &
   Kasting's 190–380 K and `p ≤ 10 bar`; Vladilo et al.'s `p ≲ 10 bar`,
   `Ω` range, the boiling point and the runaway test).

Our column does not satisfy the condition of item 1 at seed 174: its
flux levels at 39 W m⁻² below 160 K (the stratosphere is held at the
skin temperature of the light whatever the ground), so a gridded model
reading this column would not be bound above 0 K either (derived from
the table of § 3).

## 6. The published remedy, tried

A prototype, outside the repository: the annual balance
`−d/dx[D(1 − x²) dT/dx] + I(T) = S(x)` on the 36 bands of the profile
(finite volumes, no flux at the poles, Newton on the tridiagonal
system), with `S` the band means of the absorbed sunlight the seasonal
solve already computes (annual mean; ice sheets held where the solver
put them) and `I(T)` the planet's own column, tabulated every
10 K from 10 to 600 K (for the bodies above 300 K, at 80 equal steps up
to `2T₀`) and interpolated linearly. Two versions:

- **The tangent** `I = S̄ + B (T − T₀)`, the mean held at the solver's,
  checks the grid: it gives the modal profile within 0.5 K (2–3 K at
  the equator of the Earth-like planets, the modal truncation).
- **The column** `I(T)`: the published practice (Williams & Kasting
  1997, Spiegel et al. 2008, Vladilo et al. 2015).

Pole and equator are band means, K; "grid mean" is the grid's global
mean, the solver's in parentheses. All values are derived.

| Planet | Modal pole / eq. | Grid pole / eq. | Grid mean |
| --- | --- | --- | --- |
| Seed 174 super-earth | −7.5 / 416.9 | 152.8 / 330.6 | 277.2 (282.6) |
| Earth-like 1–4 | 219–223 / 318–321 | 200–205 / 311–313 | 279–280 (288) |
| Hot bodies, 400–900 K, `D ≈ 0` | | modal ± a few K | ± 1–3 K |
| A 614 K body (a) | 466 / 674 | **−1 013** / 665 | 504 (614) |
| Venus-like seed 79, steam | −1 281 / 1 354 | no solution | |

(a) In the system of ocean-world seed 6, `D = 0.008`.

Three findings:

1. On seed 174 the grid gives a physical profile; its poles remain
   below CO₂'s condensation (242.5 K, § 5).
2. The global mean moves: about −9 K on the Earth-like planets, because
   `I(T)` is convex (the mean of `I(T(x))` exceeds `I` of the mean) and
   the band forcing sits about 2 W m⁻² under `I(T₀)`. With the column,
   the contrast grows, which the calibration of `D_E` on NCC81's `T₂`
   (study 42) did not see. Who sets the global mean is a design
   question of its own.
3. The grid does not keep every planet above 0 K with this column: its
   flux does not vanish at low surface temperature (it levels at the
   emission of an atmosphere held at its skin temperature), so a
   weakly diffusive body with polar bands absorbing less than that
   floor still runs below 0 K (the 614 K body: its column sends out
   1 085–1 100 W m⁻² over a ground at 15–140 K, its polar band absorbs
   780 W m⁻²). And a steam column at its plateau
   (about 282 W m⁻² from 380 to over 1 000 K for venus-like seed 79,
   against about 430 W m⁻² absorbed on average by its bands) has no
   balance at all, as in a runaway.

## 7. The rule adopted for #1145

The user's choice of 2026-12-11, from §§ 5–6: the seasonal balance does
not publish a profile with a temperature at or below 0 K, at any step:
a band of land or sea, or the zonal mean at a band edge, the poles
included (the water cycle reads the edges; at seed 174 the pole point,
`Σ aₙ Pₙ(1)`, is near −42 K against −9 K for its band, derived). The
planet then has no zonal climate, as a tidally locked rotator has none.
No temperature is clamped.

- It follows the published practice of § 5, item 2: a declared domain,
  runs outside it refused, no floor.
- 0 K needs no calibration: below it a temperature is not one. Every
  tighter bound found here would be fitted (the tangent's error against
  the column) or would refuse planets a grid can describe (the
  condensation of the air's gases by latitude, seed 174 at 153–331 K on
  the grid).
- The grid of § 6 is the right model and is left to its own track, with
  the global mean pinned by the solver, `D_E` and `ν` refitted, the ice
  and the condensation solved by band, and `D`'s rotation law at fast
  rotation; it does not by itself remove the need for a domain (§ 6,
  item 3).

## 8. Findings

1. The negative temperatures are the linear modal balance's own
   solution, not its truncation.
2. They appear where `B + 6D` is one to two orders of magnitude below
   Earth's: a column at a shoulder or plateau of its outgoing flux
   (thick CO₂, a steam atmosphere) and a fast rotator. The linear
   flux is a fit across Earth's zones (NCC81 § 4); every published
   model that leaves Earth drops it for a nonlinear `I(T)` on a
   latitude grid, and declares a domain it refuses to leave.
3. The defect is wider than #1145: a system can succeed today with
   bands at −1 334 K (venus-like seed 79).
4. Below some band temperature the zonal climate is out of physics we
   model anyway (CO₂ condensing by latitude, Turbet et al. 2017).
5. The published remedy, a nonlinear `I(T)` on a grid, gives seed 174 a
   physical profile but moves the global mean of every planet and, with
   the model's column, still leaves some bodies below 0 K or without a
   balance (§ 6). #1145 adopts the domain of § 7; the grid is a track
   of its own.

## Not reached

- North 1975 (J. Atmos. Sci. 32, 2033) and North 1975b: quoted only
  through NCC81.
- Rose, Cronin & Bitz 2017 (ApJ 846, 28): the repository copy refused
  the fetch.
- Koll & Cronin 2018 (PNAS 115, 10293), on the range over which Earth's
  outgoing flux is linear in the surface temperature: neither the
  journal page nor the repository copy could be read.

## Sources

- North, G. R., Cahalan, R. F., & Coakley, J. A. (1981). Energy balance
  climate models. *Reviews of Geophysics and Space Physics*, 19(1),
  91–121.
- Williams, D. M., & Kasting, J. F. (1997). Habitable planets with high
  obliquities. *Icarus*, 129, 254–267.
- Spiegel, D. S., Menou, K., & Scharf, C. A. (2008). Habitable climates.
  *The Astrophysical Journal*, 681, 1609–1623. arXiv:0711.4856.
- Vladilo, G., Silva, L., Murante, G., Filippi, L., & Provenzale, A.
  (2015). Modeling the surface temperature of Earth-like planets. *The
  Astrophysical Journal*, 804, 50. arXiv:1504.07474.
- Turbet, M., Forget, F., Leconte, J., Charnay, B., & Tobie, G. (2017).
  CO₂ condensation is a serious limit to the deglaciation of Earth-like
  planets. *Earth and Planetary Science Letters*, 476, 11–21.
  arXiv:1703.04624.
- Study 42 (the seasonal energy balance) and
  `docs/science/energy-balance-climate.md`.
