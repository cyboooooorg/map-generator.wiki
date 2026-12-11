# Study: a seasonal energy balance profile for the climate solver

> Written 2026-11-29 for W3, the spatial climate (design
> `docs/superpowers/specs/2026-11-28-w3-spatial-climate-design.md`, issue
> #795, roadmap track #602). The system PR (#796) replaces the fixed
> 42 K pole-to-equator contrast of `science::surface::cover`
> (`ICE_LINE_CONTRAST`) with a diffusive energy balance model (EBM) that
> gives each planet its own latitude and season profile, solved inside the
> albedo fixed point. This study settles every law, constant and range
> that model needs before any code. The reader's article will be
> `docs/science/energy-balance-climate.md`; the sections *Ice weighted by
> sunlight* and *Calibration of the ice line* of
> `docs/science/planet-atmospheres.md`, *How it computes them* of
> `axial-tilt-climate.md` and *No seasons from the orbit* of
> `eccentric-orbits.md` change with it.
>
> **Revised 2026-11-29**, after mapgen1's review of #796
> ([comment](https://github.com/cyboooooorg/map-generator/issues/796#issuecomment-7261571472))
> and the reviews of the reader's page. The first version fitted `D₀`
> and ν on NCC81's parameters instead of the model that will run, gave
> Earth's two derived temperatures as today's 254 K and 296 K, and took
> the ice-edge root as unique. Sections 1 to 5, 7, 8, 10 and 12 are
> corrected; the scripts are `refit.py` and `nu2.py` (session
> scratchpad, not committed).

## Purpose and method

The design fixes the frame (its section *How the model meets the
solver*): the global solver's mean wins; the EBM gives a zero-mean shape;
the radiative damping `B` is the solver's own `dOLR/dT` at its mean; the
ice line is where the profile crosses the ice-edge temperature; the
seasonal profile is solved once after convergence and published by band
and season step, over sea and over land. The user decided on 2026-11-29
that the diffusion coefficient `D` is the physical quantity held by the
scaling law, with its Earth value (`D_E`, section 4) fitted on Earth
with the solver's own `B` (not
`D/B` fixed).

Questions: (1) the model and why mean and shape separate; (2) Earth's
numbers, and whether the 42 K is reproduced; (3) `B`; (4) `D` against
pressure, heat capacity, molar mass, rotation and radius; (5) the ice edge
and the two derived temperatures; (6) the albedo's shape in latitude;
(7) the seasons: land and sea, heat capacities, the solution method;
(8) eccentric seasons; (9) where the model stops being valid (slow and
locked rotators, thin air); (10) what it gives for Earth, Mars and high
obliquity; (11) cost. The rule of the project applies: no value from
memory; a value no source sets is a labelled calibration with what was
searched.

What "reached" means here, per source:

- **Read, full text**: North, Cahalan & Coakley 1981 (scanned copy, OCR
  text checked against the notation list for every number quoted);
  Williams & Kasting 1997 (sections 2 and the appendices); Spiegel, Menou
  & Scharf 2008 (arXiv:0711.4856); Spiegel et al. 2010
  (arXiv:1002.4877); Dressing et al. 2010 (arXiv:1002.4875); Vladilo et
  al. 2013 (arXiv:1302.4566, with Appendix A); Rose, Cronin & Bitz 2017
  (accepted manuscript); Showman et al. 2013 (arXiv:1306.2418);
  Bhatnagar et al. 2026 (Gen-EBM, arXiv:2610.12267); Battisti, *The
  Energy Balance Model* (lecture notes, cross-check only).
- **Read, in part**: Haqq-Misra et al. 2018 (arXiv:1710.00435, abstract
  and § 4.1–4.2); Koll & Abbot 2016 (arXiv:1605.01066, abstract,
  introduction, § 6); Ferreira et al. 2014 (abstract and § 5.3).
- **Not reached**: North 1975a and 1975b (*J. Atmos. Sci.* 32, 1301 and
  2033: the publisher's site refuses scripts and no other copy was
  found; North, Cahalan & Coakley 1981 is the same author's review and
  reproduces the solution); North & Coakley 1979 (known through the two
  papers above); North, Mengel & Short 1983 (abstract only); Williams &
  Pollard 2002; de Boyer Montégut et al. 2004.

The numerical checks of this study are short scripts (pure Python,
kept in the session's scratchpad, not committed); each result below
says "derived" and gives its inputs.

## 1. The model, and why the mean and the shape separate

North, Cahalan & Coakley 1981 (NCC81 below), eq. 22, p. 96, write the
annual-mean diffusive model in `x = sin φ`:

```text
−d/dx [ D (1 − x²) dT/dx ] + A + B T(x) = Q S(x) a(x, x_s)
```

with `A + B T` the outgoing longwave radiation (Budyko's linear form,
eq. 7), `Q` the global-mean insolation, `S(x)` its distribution of mean 1,
`a` the co-albedo (1 − albedo), discontinuous at the ice edge `x_s`, and
zero heat flux at the equator and the pole (eq. 23). Expanding in even
Legendre polynomials, `T = Σ Tₙ Pₙ(x)` (eq. 25), each mode solves
`Lₙ Tₙ = Q Hₙ` with

```text
Lₙ = n(n + 1) D + B                       (eq. 28)
Hₙ(x_s) = (2n + 1) ∫₀¹ Pₙ(x) S(x) a(x, x_s) dx   (eq. 29)
Tₙ = Q Hₙ / Lₙ,   T₀ = (Q H₀ − A) / B      (eqs. 30, 31)
```

"The form of (31) holds not only for the diffusive transport (21) but
also for any term that is the divergence of a flux which itself
satisfies a zero condition at the endpoints" (p. 96). So the global mean
depends only on the mean absorbed light, never on `D`, and the shape
(every `n ≥ 2`) is a zero-mean anomaly. This is what the design needs:
the solver keeps its mean `T₀` (its own non-linear longwave, not `A + BT`),
and the EBM adds `Σₙ≥₂ Q Hₙ / Lₙ Pₙ(x)`. Linearising the longwave about
the solver's mean is the only approximation, and NCC81 name the slope as
the one that matters: "B₁ = dI₀/dT₀ is the only parameter … that would
affect the sensitivity" (p. 103).

The anomaly of mode `n` is damped by `n(n + 1) D + B`: diffusion weighs
three times more on `P₂` (`6D`) than on `P₁` (`2D`), which is why the
seasons (mostly `P₁`, section 7) feel the heat capacity more than the
transport.

## 2. Earth's numbers and the 42 K

NCC81's Earth (p. 92, 96, notation list p. 118): `A = 203.3 W m⁻²`,
`B = 2.09 W m⁻² °C⁻¹` (a fit of the observed outgoing longwave against
the surface temperature, northern hemisphere, from North & Coakley
1979), `Q = 1340/4 W m⁻²`, `S₂ = −0.477`, an observed co-albedo
`a = 0.681 − 0.202 P₂(x)` (eq. 18), so `H₂ = −0.500`. "By taking the
observed value for T₂ (−28.0 °C) we compute D = 0.649 W m⁻² °C⁻¹, or,
in dimensionless form, D/B = 0.310" (p. 96–97).

Derived from these: `Q H₂ / (6D + B) = 335 × (−0.500) / 5.98 = −28.0 °C`;
the equator-to-pole contrast of the two modes is
`T(0) − T(1) = −1.5 T₂ = 42.0 K`. The 42 K of `ICE_LINE_CONTRAST` is
therefore the observed `T₂` times −1.5: the two-mode contrast of Earth's
observed profile, which the model reproduces by construction once `D` is
fitted to `T₂`.
Adding the modes 4 and 6 with the same albedo gives 41.2 K (derived).
NCC81 note the limit: "the model gives T₄ = 0.5 °C; the observed value
is T₄ = −3.5 °C": the real tropics are flatter, "probably due to mean
motions in the tropical atmosphere (Hadley cell)" (p. 97). Spiegel et
al. 2008 (eq. 4) quote the fit `T = 302.3 K − 45.3 K sin² φ` (North &
Coakley 1979), a contrast of 45.3 K, and their own EBM is "within 5 K"
of it at every latitude; Vladilo et al. 2013 reach an area-weighted
r.m.s. of 2.2 K.

## 3. The damping B is the solver's slope

The design takes `B = dOLR/dT` of the solver at its mean, one code path
for the longwave. On Earth's column that slope is 1.98 W m⁻² K⁻¹ from
284 to 290 K (cloudy sky; `planet-atmospheres.md`, *Earth's longwave
against CERES*, study 32), against NCC81's 2.09.

The two are not the same quantity: NCC81's `B` is the slope of the
outgoing longwave *across latitudes* at today's climate, the solver's is
the slope of the *global* longwave as the whole planet warms (with its
water vapour). Both are what the EBM linearisation needs at its own
scale; the gap is 5 %. The calibration of `D_E`
(section 4) is made with the solver's 1.98, so Earth's `T₂` holds
with the slope the model runs.

For an airless body the solver's slope is `4 ε σ T³` (its longwave is
the surface's), and `D = 0` (section 9), so the profile is the local
linearised radiative equilibrium, `Tₙ = Q Hₙ / B`.

**How the solver gives it.** No function returns `dOLR/dT` today (none
in `science` or `system`). The 1.98 is the column's cloudy-sky slope
with the vapour at the solver's relative humidity, so it carries the
water-vapour feedback. #796 takes `B` the same way: a finite difference
of `outgoing_longwave` about the mean, relative humidity held, on the
air the solve uses (for the frozen branch, its own CO₂: section 5). A
test pins Earth's 1.98.

## 4. The diffusion coefficient

**The scaling** (`Source:`). Williams & Kasting 1997 (WK97), eq. 9, from
the baroclinic eddy flux of Stone 1972:

```text
D / D₀ = (p / p₀) (c_p / c_p₀) (m / m₀)⁻² (Ω / Ω₀)⁻²
```

with `c_p₀ = 1.0 J g⁻¹ K⁻¹`, `m₀ = 28.0` (molar mass) and
`Ω₀ = 7.27 × 10⁻⁵ s⁻¹` (p. 262). The text layer of the copy read lost
the exponents; Vladilo et al. 2013 quote the same form as their eq. A4
("as proposed by WK97"), and Spiegel et al. 2008 state "D proportional
to Ω⁻²" after Farrell 1990. WK97's own worked case (p. 263): "At 1.4
AU, pCO₂ = 2.12 bars, P = 3.12 bars, c_p = 0.91 c_p0, m = 1.35 m₀, so,
from Eq. (9), D = 1.56 D₀", which the form above reproduces
(`3.12 × 0.91 / 1.35² = 1.56`, derived), confirming the exponents.

**Its domain.** WK97 assume a 24 h day for all their planets and test
pressures to about 3 bar; Vladilo et al. 2013 run 1/3 to 3 bar with a
1 d rotation. Spiegel et al. 2008 warn: "There is currently no first
principle theory allowing reliable estimates of how much transport
would be reduced on a faster rotating Earth-like planet … detailed GCM
experiments for slow-rotating Earths do not necessarily support the
extreme simplicity of the above scaling". Ferreira et al. 2014 fit
`D` to a GCM: 0.7–0.8 W m⁻² K⁻¹ at 23° and 90° of obliquity, "0.15 W
m⁻² K⁻¹" at 54°: "the transport efficiency, D … is not a constant, but
is itself a function of the climate". The scaling is kept outside its
tested domain as a departure (section 12), with the limits of section 9.

**Radius.** No source gives an exponent. In the units used here
(`D` per unit area, on the sphere of unit radius) radius does not appear
in WK97's form; a physical eddy diffusivity `K` (m² s⁻¹) would give
`D ∝ K / a²` (Rose et al. 2017 write their non-dimensional `δ = K /
(R² B)`, eq. 11b), and Kaspi & Showman (as summarised by Showman et al.
2013, § 2.3) find the contrast "increases with … planetary radius" with
no formula. Searched and not found: a scaling of `D` with radius. The
model keeps WK97's form, which has none (departure).

**Earth's value of D₀** (`Calibration:`). Every source fits `D₀` to
Earth: "The diffusion coefficient, D, is commonly adjusted until models
comfortably reproduce Earth's present latitudinal temperature gradient
(see North et al. 1981)" (WK97, p. 257). Published values: 0.649
(NCC81, with the observed co-albedo), 0.58 (WK97, to the gradient and
the 72° ice line), 0.5394 (Spiegel et al. 2008, "93 % of that used by
WK97"), 0.600 (Vladilo et al. 2013, after Pierrehumbert 2010). Each
depends on that model's `B` and albedo. Ours is fitted the same way, in
the model that will run.

- *Reference state: Earth's own air.* WK97's `p₀ = 1 bar`,
  `c_p₀ = 1.0`, `m₀ = 28.0`, `Ω₀ = 7.27 × 10⁻⁵` are not Earth's air
  (1.013 bar, 1.004, 28.97, 7.292 × 10⁻⁵): through eq. 9 Earth would get
  `0.945 D₀` (derived, mapgen1). The law is a ratio, so the model writes
  it against Earth's own air, `D = D_E (p/p_E)(c_p/c_pE)(m/m_E)⁻²(Ω/Ω_E)⁻²`,
  and fits `D_E` on Earth: Earth then gets `D_E` exactly.
- *The fit.* `D_E` such that Earth's `T₂` is NCC81's observed
  −28.0 °C at its 288 K mean, with `Q = 1361/4 = 340.25 W m⁻²` (the
  solar irradiance of the NASA Earth fact sheet, the solver's), the
  solver's `B = 1.98` and the solver's own co-albedos: Earth's Bond
  albedo at 288 K under its clouds is 0.2796 with no ground ice and
  0.5271 with ice everywhere (the climate's cover and
  `shortwave_budget`, the helpers of `earth_keeps_its_bond_albedo`;
  derived), so co-albedos 0.720 ice-free and 0.473 under ice. The edge
  of a −28 °C `T₂` at 288 K and −5 °C is `x_s = 0.898`. Then
  `H₂ = −0.407` and `D_E = 0.495 W m⁻² K⁻¹` with two modes and the `P₂`
  insolation. With modes 2 to 6 and the exact annual insolation the edge
  moves with the fit, and fitting both together (the edge where the
  profile crosses −5 °C at 288 K, and `T₂ = −28 °C`) gives `x_s = 0.893`,
  `H₂ = −0.407` and `D_E = 0.494` (0.4937 before rounding to three
  decimals; derived; #796, Task 3). An earlier
  revision gave 0.489: it kept the two-mode edge 0.898 for modes 2 to 6,
  so `T₂` was not −28 °C in the model that runs.
- *Against the published values.* 0.494 to 0.495 is 8 % below the
  lowest published value (Spiegel et al.'s 0.539): our `B` is lower
  (1.98 against 2.09 for NCC81), and the step co-albedo carries less of
  the albedo's latitude shape than NCC81's observed `a₂` (section 6), so
  less transport is needed for the same `T₂`.
- *A check it was not fitted on.* With modes 2 to 6 the model gives
  `T₄ = −2.99 °C` at Earth's edge (derived), against the observed
  −3.5 °C (NCC81, p. 97; their smooth-albedo model gave +0.5 °C): the
  ice step produces the flat tropics of the observed profile. The
  equator-to-pole contrast is then 44.5 K (42.0 K with two modes),
  between the two-mode 42 K and the 45.3 K of North & Coakley's fit
  (section 2).

## 5. The ice edge and the two derived temperatures

NCC81 put the edge at the annual-mean isotherm "T(x_s) = T_s = −10 °C"
(eq. 15, after Budyko 1969). With the solver's mean `T₀` the edge solves

```text
T₀ + Σₙ≥₂ Q Hₙ(x_s) Pₙ(x_s) / Lₙ = T_ice
```

(the form of NCC81 eq. 37 with the mean given instead of `Q`), a root in
`x_s` on `[0, 1]`. The step albedo makes a cusp near `x_s = 1`: "the
appearance of the twig or cusp near x_s = 1 in the simple models is
probably unphysical and merely an artifact of the mathematically
convenient but physically unrealistic step function albedo" (p. 99);
Spiegel et al. 2008 smooth the albedo "over the range 263–273 K with a
hyperbolic tangent" for the same reason.

**The root is not unique.** The mean at which the edge sits at `x_s`,
for Earth (`D_E`, `B = 1.98`, `Q = 340.25`, the solver's co-albedos,
`T_ice = 268.15 K`; derived):

| x_s | 0 | 0.1 | 0.2 | 0.25 | 0.3 | 0.5 | 0.7 | 0.9 | 0.95 | 0.98 | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T₀, 2 modes, K | 260.40 | 258.11 | 256.91 | 256.89 | 257.32 | 263.83 | 276.12 | 288.10 | 290.19 | 291.20 | 291.77 |
| T₀, modes 2–6, K | 260.64 | 256.97 | 255.71 | 256.19 | 257.29 | 264.89 | 275.96 | 288.46 | 291.47 | 292.60 | 292.62 |

`T₀` falls from `x_s = 0` to a minimum near `x_s ≈ 0.2` (256.85 K at
0.228 with two modes, 255.70 K at 0.192 with modes 2–6), then rises.
Between that minimum and 260.4 K two edges solve the same mean: the
large ice cap branch (`dT₀/dx_s < 0`), the unstable branch of every
Budyko–Sellers model (NCC81 § 2), not an artefact of the step, so
smoothing does not remove it. With modes 2 to 6 the maximum is
292.71 K at `x_s = 0.991`, 0.10 K above `T₀(1)` (the cusp NCC81
describe). **Branch rule** (`Definition:`): the edge is the root on the
branch where `dT₀/dx_s > 0`; below that branch's minimum the planet has
no partial-ice state and is white, above its maximum it has no ice. A
test pins Earth's root and the turning points.

**The ice-edge temperature.** `ICE_LINE_TEMPERATURE` (−5 °C) is a
calibration made with the 42 K so that Earth keeps about a tenth of its
disc under ice, permanent and seasonal together (*Calibration of the ice
line*, `planet-atmospheres.md`); NCC81's −10 °C gives the permanent ice
only (3.8 % with 42 K). With the profile the calibration is redone on the
same target, not kept by habit. With the profile, Earth at 288 K puts
the edge at `x_s = 0.898` with two modes (by construction of `D_E`,
section 4) and 0.893 with modes 2–6 (derived), 10.2 % and 10.7 % of the
disc under ice, against 10.2 % today. The page's sources give no single target (Antarctica 2.7 %, the
ocean that has sea ice at some time of the year 6.7 %, the seasonal
snow on land not found), so the target is today's calibration itself:
#796 prints Earth's share and keeps −5 °C while it stays within one
point of 10.2 % (9.2 % to 11.2 %, a `Calibration:` band, since no
source sets one); outside, it refits `ICE_LINE_TEMPERATURE` on 10.2 %.
The seasonal
profile (section 7) could instead carry the seasonal ice explicitly (NCC81
p. 102: an ice cap at the annual −10 °C isotherm and "a seasonally moving
snow line on land whose edge is at the instantaneous 0 °C isotherm"); that
is left to a later step, since the albedo fixed point solves only the
annual mean (cost, design).

**The two derived temperatures** (user's decision of 2026-11-29).
`ICE_COVERED_TEMPERATURE` and `ICE_FREE_TEMPERATURE` become the planet's
own: the turning points of the branch rule above, the minimum and the
maximum of `T₀` on the branch `dT₀/dx_s > 0` (`Definition:`), not the
values at `x_s = 0` and 1. For Earth: 256.9 K and 291.8 K with two
modes, 255.7 K and 292.7 K with modes 2–6 (derived), against 254 K and
296 K today (254.15 K and 296.15 K): with modes 2–6, the truncation #796
runs, Earth's snowball threshold rises by 1.6 K and its ice-free
threshold falls by 3.4 K (2.8 K and 4.4 K with two modes). They are functions of the
body and of the air the solve uses, since `D` and `B` follow the air:
the frozen branch (`frozen_at`, `settle.rs`) swaps the CO₂, so its
threshold is computed with that air, `B` taken at the threshold itself
(a small root) or at `T_ice` (left to the plan). The frozen branch and
the ice line then agree on every planet.

## 6. The albedo's shape in latitude

`H₂` is the whole forcing of the shape, and NCC81's observed
`a₂ = −0.202` (clouds, the low sun's reflection and the ice together) is
an Earth observation that cannot be carried to another planet. The
solver knows the Bond albedo of the disc with and without its ground ice
(`science::radiation::albedo` mixing `science::surface::cover`), so the
co-albedos ice-free and ice-covered come from it, one code path; the
latitude shape of the clouds and of the sun's angle is then missing.

Searched for a transferable law (the co-albedo against the sun's
zenith angle or against latitude, for a planet other than Earth): Lian &
Cess 1977, Cess 1976 and Briegleb et al. 1986 were not reached; Graves,
Lee & North 1993 (not reached) give, as quoted by Paul 1996 (*Ann.
Glaciol.* 23, 174, Table I and eq. 7, read), an ice-free co-albedo
"a smooth function of latitude", `a₀ = 0.679, a₁ = −0.012, a₂ = −0.241`,
"derived from present-day satellite observations": another Earth fit,
not a law. Not found, then. The model takes the step at the ice edge
alone, with the solver's own co-albedos (0.720 and 0.473 for Earth,
section 4), and `D_E` absorbs the shape of Earth's clouds and low sun.
Consequence, a departure: an ice-free planet's contrast comes from the
insolation alone (`H₂ = a_f S₂`, −0.343 for Earth's tilt at
`a_f = 0.720`, against −0.407 with Earth's cap; derived), so a warm
planet is somewhat flatter than it would be with its clouds. Follow-up
issue #801 carries the search.

## 7. The seasons

**Land and sea, two columns** (`Source:`). NCC81 § 3 (p. 100–101)
separate "the continent from the oceans because C(x, φ) is only about
0.16 B years (C_L) over land and about 4.7 B years (C_W) over the ocean
mixed layer (75 m)", two equations per band coupled by "ν > 0 … a new
adjustable parameter that accounts for the land-sea interaction"
(eqs. 54–59), the zonal mean being `f_L T_L + f_W T_W` (eq. 56). The
other EBMs (WK97 eq. A17, Spiegel 2008, Dressing 2010, Vladilo 2013,
Gen-EBM) average the heat capacity over the band and get one
temperature, which WK97 say makes them "underestimate the amplitude of
the seasonal cycle over the continents" (p. 262). The design publishes
sea and land apart, so the two-column form is taken. Both columns share
the band's co-albedo (NCC81: "For simplicity we have assumed the
co-albedos for land and ocean areas to be the same"), so their annual
means are equal and the solver's mean holds for any land share.

**Heat capacities.**

- *Land: the air column* (`Definition:` of a column's capacity, sourced
  form). NCC81's `C_L = 0.16 B years` is 1.06 × 10⁷ J m⁻² K⁻¹ (derived,
  `B = 2.09`): the heat capacity of the air, `c_p p / g`, which Vladilo et
  al. 2013 give as "C_atm = 10.1 × 10⁶ J m⁻² K⁻¹" (eq. A1, scaled with
  `p` and `c_p`). Vladilo's eq. A2 adds the ground: `C_l = C_solid +
  C_atm`, with "a layer of rock or ice with Δl = 0.5 m" giving
  `C_solid ≈ 1 × 10⁶ J m⁻² K⁻¹`. So land is `c_p p / g + C_solid`, which
  keeps a finite capacity on an airless body. (WK97's 5.25 × 10⁶, taken
  from North, Mengel & Short 1983, is half NCC81's; its basis was not
  reached; Paul 1996, Table I, following North et al. 1983 and Hyde
  et al. 1989, gives `C_l = 0.165 W a m⁻² °C⁻¹`, 5.2 × 10⁶ J m⁻² K⁻¹
  (derived), the same value. The full column of NCC81 and Vladilo is
  kept because it is derived from the planet's own air; ν was fitted
  with it.)
- *Sea: the mixed layer plus the air*. NCC81 and North et al. 1983 take
  75 m ("C_o = 60 C_l … a wind-mixed ocean layer 75 m deep", WK97
  p. 265); WK97 take 50 m "to better match the observed latitudinal
  distribution of seasonal cycle amplitudes", a fit. `ρ c_w h` of
  seawater over 75 m is 3.1 × 10⁸ J m⁻² K⁻¹ (NCC81's 4.7 B years,
  derived). The depth is a modelling choice in every source
  (`Calibration:` 75 m, NCC81's, the value with which their seasonal mode
  is reproduced; searched and not reached: the observed global mean
  depth, de Boyer Montégut et al. 2004).
- *Sea ice*. North et al. 1983 introduced `C_i = 9.2 C_l` "and adjusted
  [it] to raise the amplitudes of seasonal cycles in the high latitudes"
  (WK97 p. 265); WK97 add 2.0 `C_l` over a stable cap. Both are fits. The
  model treats ice-covered sea as land (air column plus a solid layer:
  ice is a solid), which needs no new constant; a frozen ocean (#794)
  takes the same.

**The land–sea coupling ν** (`Calibration:`). NCC81 give no number
("ν very nearly zero"; North et al. 1983 not reached). Searched further:
Paul 1996, Table I (read), lists every parameter of its seasonal model
and has no land–sea exchange, since it resolves longitude; North &
Kim 2017 (*Energy Balance Climate Models*, Wiley, chapter "Two
horizontal dimensions and seasonality", pp. 203–227) was not reached
(no open copy). *First fit, on NCC81's parameters.* With ν = 0 our
closed form (below) gives the northern hemisphere's `P₁` seasonal mode
at 19.6 °C lagging the sun by 37 days (`f_L = 0.40`, `D = 0.649`,
`B = 2.09`, co-albedo 0.681, `Q = 340`, NCC81's capacities; derived),
against the observed 15.5 °C and 32 days (NCC81 Table I:
`−13.2 cos 2πt − 8.1 sin 2πt`, so `√(13.2² + 8.1²) = 15.5` and
`arctan(8.1/13.2)` = 32 days, derived; the text: "the model yields the
correct phase and amplitude for the seasonal mode"). ν = 0.5 W m⁻² K⁻¹
(in NCC81's form `(ν / f)(T₁L − T₁W)`) gives 15.5 °C; the phase then
comes out at 33 days and the southern hemisphere (`f_L = 0.20`) at
7.4 °C, against NCC81's "about 8 °C, in rough agreement with the
symmetrized southern hemisphere data" (derived).

*The fit in the model that will run* (the one that counts). With
`D_E = 0.495`, `B = 1.98`, `Q = 340.25`, the step co-albedo at
`x_s = 0.898` (`H₁ = 0.796 (a_f x_s³ + a_i (1 − x_s³)) = 0.519`, with
NCC81's seasonal `P₁` insolation 0.796, which the daily-mean formula
reproduces: derived), land `c_p p/g + C_solid = 1.14 × 10⁷` and sea
NCC81's 75 m layer plus the air, `3.20 × 10⁸ J m⁻² K⁻¹`, one uniform sea
capacity: ν = 0 gives 20.0 °C at 42 days, ν = 0.5 gives 15.8 °C, and
the fit on 15.5 °C is ν = 0.54 W m⁻² K⁻¹, with a lag of 36 days and
7.2 °C south. *That fit left out the sea-ice step below* (found by
#796, Task 4): with the ice-covered sea as land, the polar sea loses
its inertia and ν = 0.54 gives 17.65 °C at 38.5 days and 9.9 °C south.

*Refit with the sea-ice step* (the model that runs; `D_E = 0.494`,
modes 2–6, edge `x_s = 0.893`, 36 bands with a Galerkin capacity
matrix, land `1.12 × 10⁷` with the model's 0.99 bar of dry air, sea
`ρ₀ c_p0 h` plus the air, `3.20 × 10⁸`, TEOS-10; derived): ν = 0 gives
21.75 °C at 42.0 days, ν = 0.80 gives 16.26 °C, and the fit on 15.5 °C
is **ν = 0.97 W m⁻² K⁻¹** (0.972; re-derived independently by mapgen1,
same values). The capacity steps at the ice edge `x_s` itself, where the
co-albedo steps, so that ν is not tied to the band grid: a step on the
band edge below, `8/9`, would give 1.019, and on the one above, `17/18`,
0.612. The checks: the southern hemisphere 8.7 °C
against "about 8 °C", and the lag 38.1 days against the observed 32. No
ν brings the lag below 38 days (mapgen1's scan: 42.0 days at ν = 0,
38.6 at 0.5, 38.1 at 1.0, 38.9 at 1.5, 40.1 at 2.0, 43.0 at 3.0): it
fails by 6 days, a departure: with the solver's co-albedos and its lower `D`
and `B`, the `P₁` mode is less damped than NCC81's, and one coupling
cannot fix both the amplitude and the phase. (mapgen1's 0.40 and
37 days kept NCC81's 0.70/0.38 co-albedos; in the first fit, with a
uniform sea, a 50 m sea, WK97's, gave ν = 0.64 and 39 days, worse; not
recomputed with the sea-ice step.) NCC81's "ν very nearly zero" suggests
that ν absorbs the model's simplifications: one land share for the
whole hemisphere, and no seasonal co-albedo term `a₁(t)` (snow,
NCC81 eq. 61), which the model omits.

**The solution: closed form, no time stepping.** With the albedo held at
the annual ice edge the seasonal problem is linear, and NCC81 solve it
mode by mode ("Linearity is suggested by the absence of higher
harmonics in both the forcing and the response fields"). Each Legendre
mode `n` and each harmonic `k` of the year responds as a slab:

```text
T̂ₙₖ = Q Ĥₙₖ / ( n(n + 1) D + B + i k ω C )
```

(the slab response of Battisti eq. 34–36, `|T| = F / √(B² + (Cω)²)`,
lag `arctan(Cω / B)`, with NCC81's damping per mode, eq. 58). With `K`
equal-time season steps a discrete Fourier transform over the steps is
exact for the discrete periodic problem: no spin-up (the EBMs that step
in time spin up for tens to hundreds of model years: Spiegel 2008 "at
least 130 years", Vladilo "fewer than 100 orbits", Gen-EBM "at least
200 model years"),
and no stability condition. With the coupling ν the two columns of a
band form a 2 × 2 complex system per mode and harmonic while the
capacity is uniform. With the sea-ice step the capacity varies with
`x`, so it becomes a Galerkin matrix per column,
`Cₙₘ = (2n+1)/2 ∫ Pₙ C(x) Pₘ dx`, split at `x_s`: the modes couple for
`k ≥ 1`, and each harmonic is one complex solve over both columns and
all modes (14 × 14 with modes 0–6).

## 8. Eccentric seasons

Vladilo et al. 2013, appendix A.5, give the recipe: flux
`q = q₀ / (r/a)²` (A23), `r/a = 1 − e cos E` (A24), Kepler's equation
`E − e sin E = M` (A28) with `M` uniform in time (A29), true anomaly
`tan(ν/2) = √((1 + e)/(1 − e)) tan(E/2)` (A27), the star's declination
`sin δ = sin ε sin λ` with `λ = ν + λ_P` (A25–A26, `λ_P` the longitude
of perihelion from the northern spring equinox), and the daily mean
(A19, A22, the formula of `axial-tilt-climate.md`). The orbit mean is
`L / (4π a² √(1 − e²))` (eq. 10), the factor the solver already uses.

**Equal-time steps recover it.** Averaging over steps uniform in `M`
(the midpoint rule) against the exact `1/√(1 − e²)` (derived):

| e | 8 steps | 12 | 24 | 48 | 96 |
| --- | --- | --- | --- | --- | --- |
| 0.0167 | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| 0.1 | 1.000000 | 1.000000 | 1.000000 | 1.000000 | 1.000000 |
| 0.3 | 0.999238 | 0.999981 | 1.000000 | 1.000000 | 1.000000 |
| 0.5 | 0.967655 | 0.994731 | 0.999977 | 1.000000 | 1.000000 |
| 0.7 | 0.753773 | 0.873386 | 0.985114 | 0.999814 | 1.000000 |

So the number of steps follows the eccentricity: the design's test
(the steps' mean equals the solver's flux) passes to 2 × 10⁻⁵ with 12
steps up to `e = 0.3`, 48 to `e = 0.5` (24 give 2.3 × 10⁻⁵), 96 at
`e = 0.7`. The published
profile keeps a fixed number (12, the calendar's months, for `world`),
computed from more internal steps when `e` asks for them.

**Bands.** With few bands the per-band insolation must be the band's
mean over `x`, not its centre value: at 9 equal-`x` bands the centre
values miss the global mean by up to 1.1 %, at 18 by 0.4 % (derived).

## 9. Where the model holds

**Slow and locked rotators.** The diffusive form is a down-gradient
picture of baroclinic eddies, valid at small Rossby number. Showman et
al. 2013: "terrestrial planets with rotation periods longer than ~10
Earth days may represent 'all tropics' worlds", with "near-global
Hadley cells, minimal equator-pole temperature differences" (§ 2,
fig. 1). Haqq-Misra et al. 2018 (synchronous rotators) put the slow
regime at "λ_R/a > 1", which "requires that slow rotators must have a
rotational period of ~5 days or greater" for an Earth-sized planet,
with an intermediate regime from 5 to 20 days. `D ∝ Ω⁻²` already sends
a slow rotator towards a near-uniform profile, the right direction; the
zonal, diurnally averaged insolation is the part that fails: Spiegel et
al. 2008, § 2.2.1: "this simplification will not be generally valid".
Locked rotators keep today's behaviour until #604 brings the lock flag
(design). For a slow rotator that is not locked, searched and not found:
a published criterion for diurnal averaging against the solar day.
Spiegel et al. 2008 give none; Koll & Abbot 2016 write the radiative
time `t_rad = c_p p_s / (g σ T_eq³)` and put the onset of large
day-night contrasts at `t_wave / t_rad ~ 10⁻²`, for locked planets only;
Kaspi & Showman 2015 (arXiv:1407.6349, read) find the contrast small at
slow rotation and growing with the rotation rate, with no number in the
text. The solver's page already decided the same for its ice weighting
("the insolation averaged over whole solar days is zonal for any
non-locked rotator, so the flag is 'locked' only", *Tidally locked
rotators*): the model keeps the zonal form for every unlocked rotator,
and `D ∝ Ω⁻²` flattens a slow one (departure: no guard).

**Thin air.** `D ∝ p` goes to 0 with the air, and the profile tends to
local radiative equilibrium (sections 1 and 3, derived from WK97's form;
no source states the limit). Below 1/3 bar the scaling is untested
(section 4). Mars at 6 mbar: `D ≈ 0.0023 D_E` (derived, against
Earth's air: `p = 0.006 bar`, `c_p ≈ 0.84 J g⁻¹ K⁻¹`, `m = 44`,
`Ω ≈ 0.97 Ω_E`).

## 10. What it gives

- **Earth**: `T₂ = −28 °C` by construction of `D_E`, so 42.0 K with
  two modes and 44.5 K with modes 2–6; `T₄` −3.0 against −3.5 °C as a
  check (section 4). The seasonal mode 15.5 °C by construction of ν; the
  southern hemisphere 8.7 against about 8 °C passes, the lag 38 against
  32 days fails by 6 days (section 7). The ice thresholds 256.9 and
  291.8 K (two modes) instead of 254 and 296 K (section 5).
- **High obliquity**: Rose et al. 2017 (eq. 21) with `δ = 0.31`, "an
  ice-free climate is possible for q ≥ 1.2 for β = 23.5° … for β = 90°
  the condition is q ≥ 1.06" (p. 8); at 54° and above the poles receive
  more light in the annual mean (Ferreira et al. 2014), and the shape
  `s₂ = −(5/8) P₂(cos β)` changes sign at 54.7°: the ice forms at the
  equator (ice belts). The root of section 5 must then search an
  equatorial belt, not a polar cap: a case for the plan of #796.
  In Rose et al.'s form (`δ = D/B = 0.31`) the model reproduces eq. 21
  read as the existence of an ice-free state: `q = 1.208` at 23.5° and
  1.061 at 90° (derived; #796, Task 3). The maximum of the stable
  branch sits higher, at `q = 1.209` and 1.084: between the two an
  ice-free state and a belt of 17 % or more both balance (at 90°, from
  275.3 to 277.8 K at `δ = 0.31`, and from 276.4 to 279.2 K with Earth's
  `D_E` and `B`), and smaller belts are unstable, Rose et al.'s small
  ice-belt instability. Earth's cap has the same overlap at its cusp,
  0.10 K wide. The engine keeps the ice there (the branch rule, user's
  decision of 2026-11-30): a departure, since a planet that came from a
  warmer past would stay ice-free.

- **Mars**: the scaling gives `D ≈ 0.0011 W m⁻² K⁻¹` (section 9,
  with `D_E = 0.495`; derived). James & North 1982 (*JGR* 87, 10271, not
  reached), as quoted by Hoffert 1984 (NASA grant NAGW-573 final report,
  NTRS 19870002240, read), used a "'clear sky' diffusion coefficient
  D = 0.004 W m⁻² K⁻¹", raised during dust storms; Hoffert took a
  constant 0.015. The scaling lands within a factor of 4 of James &
  North's clear sky: both make Mars a near-radiative-equilibrium planet
  in latitude, two to three orders below Earth. Its capacities check
  too: Hoffert's air column "Ca = ps cp / g = 0.16 MJ m⁻² K⁻¹" is the
  form of section 7, and his ground, 1.30 MJ m⁻² K⁻¹ from a thermal
  inertia of 300, is the order of Vladilo's `C_solid` (1 MJ m⁻² K⁻¹).
  Mars's caps are CO₂ frost (Hoffert: "Tc = 150 K assumed over carbon
  dioxide icecaps"), which the water-ice edge of this model does not
  draw; the frosts stay in `science::surface::cover`. Searched and not
  found: an observed zonal-mean surface temperature of Mars by latitude
  as numbers (TES, the Mars Climate Database, Kieffer 2013), so Mars is
  checked on `D` and `C`, not on its profile.

## 11. Cost

Per solve: the modes `n = 2, 4, …` up to a truncation (NCC81: "the
series (25) converges rapidly"; their `T₄` is 0.5 °C), the projections
`Hₙ(x_s)` (closed form for a step albedo on `P₂` insolation), a root in
`x_s`. Inside the fixed point only the annual mean is solved, re-solved
when the ice edge moved past a tolerance (design). After convergence the
seasonal profile is solved once: per band count and step count a
complex Galerkin solve per harmonic (both columns, modes 0–6), then
the inverse transform.
No time stepping, no spin-up.

## 12. Decisions for #796, calibrations and departures

**Laws** (`Source:` unless said): the mode solution (NCC81 eqs. 28–31,
37); `D` scaling (WK97 eq. 9); two columns per band (NCC81 eqs. 54–56);
land capacity `c_p p / g + C_solid` (Vladilo eqs. A1–A2); Kepler and
declination (Vladilo A19–A29); the slab response per mode (NCC81 eq. 58,
Battisti eq. 34–36), coupled through the Galerkin capacity matrix where
the capacity steps at the ice edge (section 7).

**Calibrations** (each gets its `Calibration:` doc comment and a section
in the reader's page):

1. `D_E`, against Earth's own air, fitted so Earth's `T₂` is −28.0 °C
   (NCC81's observation) with the solver's `Q`, `B` and co-albedos:
   0.495 W m⁻² K⁻¹ with two modes, 0.494 with modes 2–6 and the exact
   insolation, the edge fitted with it; #796 runs modes 2–6 (section 4).
2. ν, fitted on the northern hemisphere's seasonal amplitude, 15.5 °C,
   in the model that runs, ice-covered sea as land: 0.97 W m⁻² K⁻¹
   (section 7; 0.54 without the sea-ice step).
3. The mixed layer, 75 m (NCC81, North et al. 1983), with which ν was
   fitted.
4. `C_solid`, Vladilo's 0.5 m of rock or ice (their order of magnitude,
   `≈ 1 × 10⁶`).
5. `ICE_LINE_TEMPERATURE`, refitted on 10.2 % only if Earth's ice share
   leaves 9.2 % to 11.2 %, itself a calibration band (section 5).

**Departures** (the reader's page lists them):

- `D` outside 1/3–3 bar and 1 d, and with no radius (section 4).
- The seasonal lag on Earth: 38 days against the observed 32
  (section 7).
- No Hadley cell: the tropics are flattened only by the ice step. On
  Earth that is enough (modes 2–6 give `T₄` = −2.99 °C against the
  observed −3.5 °C, section 4), but a planet with no ice keeps the
  rounder tropics of NCC81's smooth model (`T₄` = 0.5 °C, section 2).
- No seasonal snow in the albedo (ν absorbs it on Earth).
- One co-albedo for land and sea; ice-covered sea as land.
- Slow unlocked rotators keep the zonal form (no published guard).
- No latitude shape of the clouds' and low sun's albedo (section 6;
  follow-up issue).
- Mars's CO₂ caps are not part of the profile.
- Hysteresis near the turning points: where an ice-free state and a cap
  or belt at the stable branch's end both balance (a belt of 17 % or
  more at 90°, over 2.5 to 2.9 K; Earth's cusp, 0.1 K; section 10), the
  engine keeps the ice (the branch rule), whatever the planet's
  history.

**Left to the plan of #796** (its plan has since chosen modes 2–6 and
`D_E = 0.494`): the number of modes and bands (and `D_E` fitted in that
truncation), the branch rule's test and the ice-belt
search at high obliquity, the internal step count against `e`, the
mean at which `B` is taken for the thresholds; what the albedo fixed
point does where the branch rule has no root: at the minimum the ice
share jumps from about 78 % with two modes (`x_s` ≈ 0.22) or 80.8 %
with modes 2–6 (`x_s` = 0.192, derived) to 100 %, so a planet whose mean sits near 256.9 K
may have no fixed point between the two branches; the plan says which
branch it falls to and tests a case near the threshold (mapgen1's
re-review, #796). From mapgen1's review of
the contract against engine 5 (same comment): the rotation period
drawn in the chain and reused by `spin()`; the ocean share recorded in
the chain and reused by `state_of`; only the published climate solve
computing the seasonal profile, and none in the compact slope's probes;
the thresholds as functions of the body and the air; the co-albedos
from the body's own albedo model, pinned by a test; the step-mean test
summed over several stars.

## 13. What #796 built (2026-11-30)

The engine differs from this study's numbers where it takes its own
inputs; the science page (`energy-balance-climate.md`) holds the values.

- *Earth's thresholds.* The engine's climate tests give
  `T_cov` = 255.082 K and `T_free` = 291.876 K, against § 5's 255.7 and
  292.7 K. Two causes. The engine takes `B` and the co-albedos at each
  threshold rather than at 288 K: at 255.082 K, `B` = 1.64 W m⁻² K⁻¹ and
  the co-albedos 0.692 and 0.418, against 1.98, 0.720 and 0.473. And the
  test fixture turns in 86 400 s rather than the sidereal day, so its `D`
  is 1.0055 `D_E`. Against the fixed 42 K profile (254.15 and 296.15 K)
  the snowball threshold rises by 0.93 K and the ice-free one falls by
  4.27 K, not by § 12's "2 to 3 K" and "3 to 4 K".
- *The cap at the branch's coldest end.* 80.13 % of the disc at the
  engine's `T_cov` (`x_s` = 0.1987), against § 12's 80.8 % at fixed law
  inputs.
- *The snowball's icy start.* The frozen branch starts from global ice
  at its own `T_cov`, 248.924 K for Earth's snowball (a 79.34 % cap at
  that mean, `x_s` = 0.2066). Its inventory air holds no vapour: with the
  288 K vapour the same air gives 253.309 K, so the vapour's clouds
  account for 4.4 K (ice-free co-albedo 0.677 wet, 0.838 dry) and the
  different air (more CO₂, no ozone, argon) for the remaining 1.8 K.
  `SNOWBALL_WARM_BAR` is refitted on it (study 25, "Seasonal profile in
  #796").
- *Thresholds as a bracketed root.* `T_cov` and `T_free` are solved by
  regula falsi (Illinois rule) to 0.1 K in at most 60 probes. A search
  that brackets nothing keeps its last finite probe, not converged; only
  a search with no finite probe fails, with
  `system.interior.threshold-unbracketed`.
- *Where the poles overtake the equator.* 53.896° (derived: where the
  pole's sin β / π equals the equator's (2/π²) E(sin β)); Nadeau &
  McGehee print "about the same" at 54°. 54.7° is only where `s₂` changes
  sign; the engine picks caps or a belt from the full profile.
- *The published ice.* `Surface.zonal` publishes the ice the albedo
  used: none on a body that keeps no water, and the extent's share
  times the water's reach.
- *Earth's rotation.* `D_E` holds for 2π / ω with IERS 2010's
  ω = 7.292115 × 10⁻⁵ rad/s (about 86 164.10 s).

## 14. The reference air of `D_E` (#1229, 2026-12-10)

The ratio's reference air of § 4, "Earth's own air", was legacy's
0.78/0.21 bar without argon. It is now the CIPM-2007 air at the weight
of Earth's dry air, 0.98731 bar ([study 77](77-earth-reference-air)),
the dry air the model's own Earth weighs, so that the model's Earth
gets `D_E` in pressure to 0.03 %. `D_E` itself, fitted with no air,
stays 0.494; every body's `D` rises by 1.644 %.

## 15. Out of its domain (#1145, 2026-12-11)

Where `B + 6D` is one to two orders of magnitude below Earth's (a
column at a shoulder or plateau of its outgoing flux, a fast rotator),
the modal profile runs below 0 K: super-earth seed 174 at −6 to −10 K in
its polar bands, venus-like seed 79 at −1 334 K. More modes make it colder
(the truncation to modes 0–6 is not the cause). With #1145 the
seasonal balance publishes no profile with a temperature (band or band
edge) at or below 0 K, as for a locked rotator; a
nonlinear outgoing flux on a latitude grid is left to a track of its
own ([study 78](78-zonal-balance-out-of-its-domain)).

## Sources

1. North, G. R., Cahalan, R. F. & Coakley, J. A. 1981, "Energy balance
   climate models", *Rev. Geophys. Space Phys.* 19(1), 91–121,
   doi:10.1029/RG019i001p00091. Read, full text (scanned copy).
2. Williams, D. M. & Kasting, J. F. 1997, "Habitable planets with high
   obliquities", *Icarus* 129, 254.
   Read, full text (sections 2, 3 and appendices).
3. Spiegel, D. S., Menou, K. & Scharf, C. A. 2008, "Habitable climates",
   *ApJ* 681, 1609, arXiv:0711.4856. Read, full text.
4. Spiegel, D. S. et al. 2010, "Generalized Milankovitch cycles and long-term
   climatic habitability", *ApJ* 721, 1308, arXiv:1002.4877. Read, full
   text.
5. Dressing, C. D. et al. 2010, "Habitable climates: the influence of eccentricity", *ApJ*
   721, 1295, arXiv:1002.4875. Read, full text.
6. Vladilo, G. et al. 2013, "The habitable zone of Earth-like planets with
   different levels of atmospheric pressure", *ApJ* 767, 65,
   arXiv:1302.4566. Read, full text with Appendix A.
7. Rose, B. E. J., Cronin, T. W. & Bitz, C. M. 2017, "Ice caps and ice
   belts: the effects of obliquity on ice-albedo feedback", *ApJ* 846,
   28. Read, accepted manuscript.
8. Showman, A. P. et al. 2013,
   "Atmospheric circulation of terrestrial exoplanets",
   arXiv:1306.2418. Read, full text (§ 1–2.3).
9. Haqq-Misra, J. et al. 2018, "Demarcating circulation regimes of synchronously rotating
   terrestrial planets within the habitable zone", *ApJ* 852, 67,
   arXiv:1710.00435. Read, abstract and § 4.1–4.2.
10. Koll, D. D. B. & Abbot, D. S. 2016, "Temperature structure and
    atmospheric circulation of dry tidally locked rocky exoplanets",
    *ApJ* 825, 99, arXiv:1605.01066. Read, in part.
11. Ferreira, D. et al. 2014,
    "Climate at high-obliquity", *Icarus* 243, 236. Read, abstract and
    § 5.3.
12. Bhatnagar, S. et al. 2026, "Gen-EBM: an energy balance model for
    terrestrial planets", *A&A* (in press), arXiv:2610.12267. Read, full
    text.
13. Battisti, D. S., *The Energy Balance Model*, lecture notes
    (University of Bergen copy). Read, full text; a textbook cross-check.
14. North, G. R. 1975a, "Analytical solution to a simple climate model
    with diffusive heat transport", *J. Atmos. Sci.* 32, 1301; 1975b,
    "Theory of energy-balance climate models", *J. Atmos. Sci.* 32,
    2033. Not reached; known through source 1.
15. North, G. R., Mengel, J. G. & Short, D. A. 1983, "Simple energy
    balance model resolving the seasons and the continents", *JGR* 88,
    6576. Abstract only; known through sources 1 and 2.
16. Budyko, M. I. 1969, *Tellus* 21, 611 (read for study 24).
17. Paul, A. 1996, *Annals of Glaciology* 23, 174. Read, full text
    (scanned): a secondary source for North et al. 1983 and Graves, Lee
    & North 1993.
18. Hoffert, M. I. 1984, final report of NASA grant NAGW-573, NTRS
    19870002240. Read, full text: a secondary source for James & North
    1982.
19. James, P. B. & North, G. R. 1982, *JGR* 87, 10271. Not reached.
20. Kaspi, Y. & Showman, A. P. 2015, *ApJ* 804, 60, arXiv:1407.6349.
    Read, full text.
21. Graves, C. E., Lee, W.-H. & North, G. R. 1993, *JGR* 98, 5025. Not
    reached; known through source 17.
22. North, G. R. & Kim, K.-Y. 2017, *Energy Balance Climate Models*,
    Wiley-VCH, doi:10.1002/9783527698844. Not reached (no open copy);
    searched for a land–sea coupling value.
23. NASA Space Science Data Coordinated Archive, Earth fact sheet: solar
    irradiance 1361.0 W m⁻².
