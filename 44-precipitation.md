# Study: precipitation, from the zonal water cycle to the map

> Written 2026-11-30 for W3b, the precipitation (issue #798; design
> `docs/superpowers/specs/2026-11-28-w3-spatial-climate-design.md`;
> studies issue #795, roadmap track #602). W3a (#797, study 43) lays
> out the temperature; W3b gives each cell of a solid-surface world a
> precipitation with its seasons. This study settles what sets the
> global intensity, the zonal pattern and its seasons, the width of the
> Hadley cell and the wind belts, the orographic rain, the fall of rain
> inland and the land against the sea. The reader's article will be
> `docs/science/precipitation.md`, and the departures of
> `docs/science/rain-shadows.md` change with it.
>
> The user chose the frame on 2026-11-30, after the literature notes
> and before this draft (five decisions, given as decided below). The
> draft then listed twelve choices that neither those decisions nor a
> source settled (O1 to O12); the user chose all twelve the same day,
> and they are given as decided too (section 8 keeps their numbers and
> the options set aside). After mapgen1's two reviews and a second
> search on orographic rain, the user chose the orographic law (O11,
> one continuous weight, O13, O14; O15 superseded) the same day.
>
> Revised 2026-12-01 after the implementation (#858, #856): the moist
> lapse rate `Γ_m` is the engine's column's (5.889, 5.629, 5.285, 4.750
> and 3.724 K km⁻¹ at 273, 280, 283, 288 and 300 K, for 5.92, 5.69,
> 5.35, 4.82 and 3.83 from a lost script); the available share is
> 0.500, refit in the model that runs (was 0.510); `x₀` is the exact
> global maximum of `T̄`, the north winning a tie; `h` takes `L_v` at
> all temperatures, and the Earth check's 66.4° and 76.5° rows are the
> engine's (were 0.63, −1.16, 1.80 and 0.38, −0.85, 1.22); `η` at 2 and
> 10 bar on the engine's air beside the study's; the energy-flux
> equator's seasonal swing is a departure (#854); the clamp can
> evaporate in a dry band-step; the width law's pressure is clamped
> to the paper's 0.5-30 bar before the ratio to 1 atm (Mars-like and
> Venus-like rows 0.17 % wider).
>
> Revised 2026-12-01 after W3b PR 2 (#798, the map; #869, the windward
> rise): `H_m` follows from the formula with sublimation's `L` at 273 K
> and the engine's `Γ_m` (2.155, 2.727, 2.977, 3.450 and 4.843 km at
> 273, 280, 283, 288 and 300 K; the earlier "about 2.45 km" took `L_v`
> and was wrong); `k` is refit on them, 0.570 (was 0.578); the windward
> rise `h_w` is measured from a local base, the lowest height within
> 40 km, not from the upwind low within 600 km (section 5); the census
> asserts the land to sea ratio at equal latitude, with Earth's values
> derived from GPCP v2.3 (section 11); section 10 is settled.
>
> Revised again 2026-12-01 after the oracle (W3b PR 2): the shadow is
> reset at the sea (section 12, variant B′); the law and `k` = 0.570 of
> section 5 are unchanged, and the reach is read at the top of the land
> run, `h + h_r`. A two-part lee with a near term (model B, `k` =
> 0.161) was tried and dropped.

## Purpose and method

The design listed rain as "spatial, W3b": `world` would compute it,
and the timeline would publish no humidity, wind or rain. **The user's
choice of 2026-11-30 changes that** (decision 1): the zonal water
cycle, evaporation `E` and `P − E` per band and season step, is
computed in the system engine next to the temperature profile, from
the same energy transport, and published in the timeline. `world` only
spreads it over the cells, with the relief and the coast. The reason
is the project's rule of one code path per value: the water cycle is a
partition of the energy flux the engine's energy balance already
computes (section 2); a second model of that flux in `world` would be
a second code path, and `world` must not read the engine's internals.

What the timeline would publish, per band and season step (the plan
names them): the evaporation, and the precipitation or `P − E` (the
other follows); the latitude of the Hadley cell's descending branch
(section 3), which `world` needs for the wind belts; the latitude of
the energy-flux equator (section 4), if the plan wants the ITCZ on the
map. The design's sentence "Not published: winds, humidity, rain"
becomes "not published: winds and humidity".

Sources were searched in three passes (notes in the session
scratchpad, not committed): the zonal pattern and the global
intensity, the spatial variation, and a second pass on the global law,
the evaporation closure and the circulation against rotation and
obliquity. Every DOI was checked against Crossref. The read level of
each source is under Sources; a value not read in a source is "not
reached" and nothing is quoted from it. The numerical checks are one
pure-Python script, `precip_check.py` (session scratchpad,
`study44/check/`, not committed); every number it gives is marked
"derived" with its inputs.

**What the legacy rain becomes.** The legacy rain was a set of
calibrations without source (`rain-shadows.md`, "Where it departs from
the science"): a tuned shadow depth, an 80 % humidity of sea air, a
power law of the lapse rate with pressure, a steady annual wind. The 80
% is now sourced as a model assumption (section 2); the shadow comes
from a sourced drying of the air over the range, and the windward rain
from a measured gradient with height (section 5); the wind belts move
with the Hadley cell (section 3). The lapse-rate power law is gone
(study 43). What stays a calibration is listed in section 8.

## 1. The global intensity

### What is known: the global intensity

Earth's mean: "GPCP values ... for 2000 to 2004 the global mean is
2.63 mm/day, equivalent to 76.2 W m⁻² latent heat flux ... we somewhat
arbitrarily increase the GPCP values by 5% ... Hence the global value
assigned is 80.0 W m⁻² (2.76 mm/day)" (Trenberth, Fasullo & Kiehl
2009, author manuscript p. 18–19). Their conversion implies
`L = 2.503 × 10⁶ J kg⁻¹` (derived, 76.2 W m⁻² over 2.63 mm/day); with
the latent heat of the science crate's curve at 288 K,
`2.469 × 10⁶ J kg⁻¹`, 80 W m⁻² is 2.80 mm/day (derived). The 5 %
uplift is the authors' stated judgment.

No source gives a law `P(T_s, S, p_s)` (searched in all three passes).
The sourced pieces:

- **The shape of `P(T)` at 1 bar** (O'Gorman & Schneider 2008, an
  aquaplanet GCM at a fixed 1000 hPa): precipitation "increases
  linearly with temperature at a rate of 0.12 mm day⁻¹ K⁻¹" at the
  cold end and saturates, "reaching 5.90 mm day⁻¹ in the warmest
  simulation"; "2.5% K⁻¹" near their 288 K reference (p. 3819).
- **The hot cap** (their Eq. 6): `P_max = (1 − a) S_sfc / L`, "all
  shortwave radiation absorbed at the surface being used to evaporate
  water", 5.85 mm day⁻¹ in their model. Not exact: "the surface
  sensible heat flux becomes directed into the surface", and with a
  spectral window the maximum was "significantly lower" (p. 3819).
- **The Penman form** (Siler, Roe, Armour & Feldl 2018, Eqs. 10–13):
  from the bulk formulas of evaporation and sensible heat and the
  surface budget `LE + H = R_s − G`,

  ```text
  L E ≈ η (R_s − G + κ)                      (Eq. 10)
  η = 1 / (1 + β₀)                            (Eq. 11)
  κ = (1 − r) c_p ρ C_H u / α                 (Eq. 12)
  β₀ = c_p / (α L q*(T_a))                    (Eq. 13)
  ```

  with `α = L / (R_v T²)`. Eq. 10 "is equivalent to the
  Penman-Monteith equation ... from a saturated surface". Their global
  closed form, `L P ≈ η(T_a) × 197 W m⁻²` (Eq. 24), takes the 197 W m⁻²
  from O'Gorman & Schneider's reference (4.3 mm/day, `η ≈ 0.63` at
  288 K; Appendix 2): a fit to one GCM. The limits: "At the cold
  extreme, β₀ ≫ 1 as q* approaches 0 ... at very warm temperatures,
  β₀ ≪ 1 ... the change in global precipitation with warming is
  limited by net radiation at the surface" (section 4).
- **The radiative constraint** (Jeevanjee & Romps 2018; Allen & Ingram
  2002; O'Gorman et al. 2012): `L P ≈ Q_net`, the free troposphere's
  radiative cooling. It gives a slope (3 % K⁻¹ at 300 K), not an
  absolute value, and "Outside the 290 ≤ T_s ≤ 310 K range, additional
  physics must be invoked" (Jeevanjee & Romps). Not used.

### The law (user's choice of 2026-11-30, decision 2)

```text
L E(x, t) = η(T̄(x, t), p_s) · A(x, t)
A(x, t) = A_E · Q Ĥ(x, t) a(x) / ⟨Q Ĥ a⟩_Earth
L P_global ≤ L P_max = (1 − a) S_sfc       (O'Gorman & Schneider Eq. 6)
```

- `η` is a `Definition:` through Eqs. 11 and 13, evaluated with the
  planet's own air: `q* = μ e_s / (p_s − (1 − μ) e_s)` (the saturation
  mixing ratio at the surface pressure, "evaluated at surface
  pressure", Pierrehumbert's notes § 4.8), `μ = M_w / M_air` and `c_p`
  of the dry air from the published gas weights
  (`Weights::partial_pressures`, as in study 43), `e_s` and `L` from
  `science::water` (the IAPWS curves and the latent heat from their
  slope: one code path with the rest of the engine), `α = L / (R_v T²)`.
- `T̄ = f_L T_L + f_W T_W` is the band's mean temperature, NCC81's
  zonal mean (eq. 56), the same in `η` and in the transport of section 2
  (user's choice of 2026-11-30, O2).
- `A` is a `Calibration:` (Siler et al.'s `R_s − G + κ`, with `κ`
  folded in, as their 197 W m⁻² is; user's choice O8): fitted so that
  Earth's global mean is 80 W m⁻² (Trenberth et al. 2009). It follows
  each band's absorbed sunlight at the top of the atmosphere, the
  energy balance's own insolation times its co-albedo, `Q Ĥ(x, t) a(x)`
  (user's choice O7): `A_E` = 122.1 W m⁻² is its global annual mean on
  Earth. A band in polar night has `A` = 0 and no evaporation.
- No evaporation where water cannot stay liquid at the surface,
  `e_s ≥ p_s`, where `q*` has no value (user's choice O6): the engine
  publishes no surface liquid there either.
- `P_max` takes the engine's own surface share of the light,
  `1 − bond_albedo − absorbed_by_air` of `shortwave_budget`, times the
  mean flux.

**Checks** (derived, `precip_check.py` § 1–3):

- `η(288 K, 1000 hPa)` = 0.626 (`q*` = 0.01057, `β₀` = 0.597), against
  Siler et al.'s "η ≈ 0.63 at T_a = 288 K"; 0.623 at 1013.25 hPa. The
  difference from their value is the curve: the crate's IAPWS `e_s`
  and `L(288 K)` = 2.469 × 10⁶ J kg⁻¹ against their 2.5 × 10⁶.
- `η` against temperature and pressure:

  | `p_s` | 260 K | 273 K | 288 K | 300 K | 310 K |
  | --- | --- | --- | --- | --- | --- |
  | 0.5 bar | 0.385 | 0.640 | 0.771 | 0.866 | 0.914 |
  | 1.013 bar | 0.236 | 0.466 | 0.623 | 0.759 | 0.837 |
  | 2 bar | 0.135 | 0.307 | 0.455 (engine 0.45445) | 0.613 | 0.720 |
  | 10 bar | 0.030 | 0.081 | 0.143 (engine 0.14250) | 0.239 | 0.338 |

  The table's values are the study's air, with argon (`M` =
  28.97 g mol⁻¹, `c_p` ≈ 1004 J kg⁻¹ K⁻¹: 0.45512 and 0.14283 at 288 K
  and 2 and 10 bar). The engine reads its dry air (`EARTH_DRY_AIR`),
  which gives 0.45445 and 0.14250 there, half a unit of the last digit
  apart: a convention of the air, not of the law.

- Its slope at a fixed `A`: 2.9 % K⁻¹ at 280 K, 2.1 % K⁻¹ at 288 K,
  1.2 % K⁻¹ at 300 K (derived), inside the 1.4–3.4 % K⁻¹ of climate
  models near Earth (O'Gorman et al. 2012) at 280 and 288 K, against
  O'Gorman & Schneider's 2.5 % K⁻¹ and Held & Soden's median
  1.7 % K⁻¹. Not fitted on.
- `A_E`, the way chosen (O7) and the two set aside: one global
  `η(288 K, 1 atm)`: 128.4 W m⁻²; `η` per band on Earth's annual
  profile (`T = 288 + T₂P₂ + T₄P₄`, NCC81's observed `T₂ = −28.0`,
  `T₄ = −3.5 °C`, study 42 § 2; 300.7 K at the equator, 256.5 K at the
  pole) with a uniform `A`: `⟨η⟩` = 0.613, 130.4 W m⁻²; `A` per band
  in proportion to the annual absorbed sunlight (NCC81's
  `S₂ = −0.477`, the step co-albedo 0.720 and 0.473 at `x_s = 0.893`,
  study 42 § 4; 239.6 W m⁻² globally): sunlight-weighted `⟨η⟩` = 0.655,
  **122.1 W m⁻², the one taken** (all derived). The engine refits it in
  the model that runs, with its own profile and seasons, as #796 refit
  `D_E`: the share of the absorbed sunlight available at the surface,
  `A / (Q Ĥ a)`, is **0.500** there (the fit gives 0.499946, kept to
  three decimals; 80.009 W m⁻² on Earth's seasonal profile), where
  122.1 over 239.6, 0.510, gives 81.6 W m⁻² and not 80. Against
  O'Gorman & Schneider's 197 W m⁻²
  for a GCM whose global mean is 4.3 mm/day, not Earth's.
- The cap does not bind on Earth as long as the engine's surface share
  of the light is at least 80 / 340.25 = 0.235 (derived); the plan's
  tier-2 test prints the reference Earth's share.

**What it does off Earth, and what is not known.**

- *Pressure.* At a fixed temperature, `η` falls with `p_s` (more air
  per unit of vapour: larger `β₀`), so a thick atmosphere evaporates
  less of the same energy: 0.143 at 10 bar and 288 K (0.14250 on the
  engine's air). This is the
  definition's dependence; whether the other terms (`R_s`, and `κ` through
  `ρ C_H u`) scale with `p_s` "is not in any source read" (second
  pass). No GCM with precipitation against surface pressure was found
  (Chemke, Kaspi & Halevy 2016 and Guendelman & Kaspi 2019 vary the
  atmospheric mass and report no precipitation).
- *Thin air, boiling.* `q*` is undefined where `e_s ≥ p_s`: at 0.006
  bar, `e_s(273.16 K)` = 611.7 Pa already exceeds `p_s` (derived). A
  Mars-like surface is at the triple point; its evaporation is free
  convection in a heavier gas (Kling et al. 2020, quoting Ingersoll
  1971, not reached), a different law. The model gives no evaporation
  there (O6).
- *Hot.* As the air warms the Penman share tends to 1 and the cap can
  bind; O'Gorman & Schneider warn the cap is not exact in hot air
  with a window. A runaway or boiled planet has no sea; the engine's
  `Water::runaway` and `Water::boiled` say so.
- *Net surface radiation.* Siler's `R_s − G` is a surface quantity
  the engine does not compute (it has the top of the atmosphere and the
  surface shortwave share, not the downward longwave). Scaling `A` with
  the absorbed sunlight is the calibration of decision 2 for that
  reason; it keeps Earth's ratio of surface available energy to
  absorbed sunlight, 0.500 (refit in the model that runs; 0.510,
  122.1 over 239.6, on Earth's observed annual profile), for every
  planet.

## 2. The zonal pattern and P − E

### What is known: the zonal pattern

Siler, Roe & Armour 2018 (J. Climate 31, 7481) is a moist energy
balance model in `x = sin φ` (their Eqs. 1–3, p. 7482):

```text
Q_net(x) = (1 / (2π a²)) dF/dx                       (Eq. 1)
F(x) = −2π (p_s / g) D (1 − x²) dh/dx,  h = c_p T + L q   (Eq. 2)
```

"Typically, relative humidity is assumed to be fixed at 80%, making h
a single-valued function of T ... While unrealistic over land, this
value is close to the observed near-surface relative humidity over the
oceans, where most eddy heat transport occurs" (p. 7482). Hwang &
Frierson 2010 and Frierson, Held & Zurita-Gotor 2007 make the same
choice ("we choose 80% as an approximation to the model simulations
and observed surface humidities"). `D` = 1.16 × 10⁶ m² s⁻¹ is "the best
agreement" with Earth's zonal temperature (p. 7483), a fit (Hwang &
Frierson: 1.06 × 10⁶, also tuned).

The Hadley cell takes a share of the flux (p. 7483–7484):

```text
F_HC = w F,  F_eddy = (1 − w) F,  w(x) = exp(−x² / σ_x²)   (Eqs. 4–6)
F_HC = ψ g_ms,  g_ms ≈ h_T − h(x)                        (Eqs. 7–8)
F_HC,q = −ψ L q                                          (Eq. 9)
```

`σ_x = 0.3` is chosen ("eddies account for essentially all energy
transport poleward of 45 degrees latitude, while the Hadley cell
accounts for most energy transport inside of 15 degrees latitude");
`h_T = 1.06 h(0)` "results in the best agreement with observed
moisture transport". The Hadley cell's moisture moves in its lower,
moist branch, equatorward; the eddies diffuse `q` with the same `D` as
`h` (Table 1). "The divergence of F_q(x) gives E − P" (p. 7484). The
model reproduces the ITCZ, the storm-track minimum of `E − P` and the
latitudes where `E − P = 0` against ERA-Interim (p. 7485). It does not
give `E`: "if E′ can be determined independently, the solution for P′
can then be found as the difference" (p. 7490). Section 1's
evaporation is that `E`.

### The model (user's choice of 2026-11-30, decision 3)

Siler, Roe & Armour's partition with their Earth values, kept as such
(`Calibration:` `σ_x = 0.3` before section 3's scaling,
`h_T = 1.06 h(0)`, both fitted or chosen on Earth by the authors;
`Source:` the 80 % relative humidity as their model assumption):
latent transport in the lower branch, eddy moist static energy
diffusion, `P = E − (E − P)` per band and season step.

The user's choices of 2026-11-30 complete it:

- *The band's temperature* (O2): `h` and `q` are taken at the band's
  mean `T̄ = f_L T_L + f_W T_W` (NCC81 eq. 56). It is also the
  temperature the engine's flux diffuses: both columns share `D`, so
  `f_L F_L + f_W F_W = −2π a² D (1 − x²) dT̄/dx`.
- *The seasons* (O3): the Hadley share is centred on the energy-flux
  equator `x₀(t)`, the exact global argmax of `T̄` on `[−1, 1]` at the
  step (section 4),
  `w = exp(−(x − x₀)² / σ_x²)`, and `h_T = 1.06 h(x₀)`. In the annual
  mean of a symmetric planet `x₀ = 0`, Siler's form.
- *No negative rain* (O5): where `E − P` would exceed `E`, the band's
  `P` is set to 0 and its `E` is raised by the same amount (to
  `E − P`). The band's `E − P`, which the transport fixes, is
  unchanged, so the transport still balances every band and the
  global balance `⟨E⟩ = ⟨P⟩` still holds (raising `E` and `P` by the
  same amount in one band adds as much to both means). The raised `E`
  exceeds what the Penman share of section 1 allows from the band's
  energy: a departure. It also acts where nothing may evaporate (polar
  night, `A` = 0, or past boiling, `e_s ≥ p_s`): there `E` is raised
  from 0.

### How D relates to #796's D: one code path, no new number

The engine's energy balance (#796, `science::energy_balance`, NCC81's
units) carries

```text
F(x) = −2π a² D (1 − x²) dT/dx,   D in W m⁻² K⁻¹ (D_E = 0.494 on Earth)
```

Siler's Eq. 2 carries the same flux with `(p_s / g) D_S dh/dx`. Equal
fluxes at a latitude need

```text
D_S = (g a² / p_s) · D / (dh/dT),   dh/dT = c_p + RH · L · dq*/dT
```

and `dh/dT` grows with temperature: 1253, 1709, 2342 and
3565 J kg⁻¹ K⁻¹ at 260, 273, 288 and 300 K at 1 atm (derived), so the
`D_S` equivalent to Earth's `D_E` is 1.55, 1.14, 0.83 and
0.54 × 10⁶ m² s⁻¹ (derived; 1.93 × 10⁶ for dry air at all
temperatures), against Siler's 1.16 × 10⁶. **No constant `D_S` follows
from `D` without picking a reference temperature**, a new choice; and
Siler's own `D_S` would be a second Earth fit of the same transport, a
second code path for `F`.

None is needed. In Siler's Table 1, `D_S` multiplies every eddy term
and nothing else; the eddy latent flux over the eddy total flux is

```text
F_eddy,q / F_eddy = L dq/dx / (dh/dx) = L RH dq*/dT / (dh/dT)
```

(both diffused by the same `D_S`), and the Hadley terms need only
`F_HC = w F` and `g_ms`. So, with the engine's `F`:

```text
F_q(x) = (1 − w) F · L RH (dq*/dT) / (dh/dT)  −  w F · L q / (h_T − h)
E − P  = (1 / (2π a² L)) dF_q/dx
```

`D_S` cancels: the energy transport has one code path (the engine's
`F`, from `D`), and the water cycle only partitions it. The eddy latent
share is 0.571 at 288 K (derived). The water cycle has no number of
its own beyond decision 3's.

What this gives up (departures): the engine's `F` is the shape of a
dry diffusion of `T` fitted on `T₂` (study 42 § 4), not of a diffusion
of `h`; the two differ most in the tropics, where the Hadley partition
carries the flux anyway. And the engine's `D` carries the whole
transport, ocean included, where Siler's `Q_net` subtracts the ocean's
uptake; the water cycle takes all of `F` as the atmosphere's. The
atmosphere's share of Earth's transport (Trenberth & Caron 2001) was
not reached in an open copy, so the sign of the resulting error on the
moisture flux is not established here.

### The Earth check (derived, `precip_check.py` § 7)

Annual mean, Earth's observed profile (`T₂`, `T₄` above) as `T̄`, the
engine's `D_E` = 0.494, 1 atm, RH 0.8, `σ_x = 0.3`, `x₀ = 0`,
`h_T = 1.06 h(0)`, `E` from section 1 with `A` following the annual
absorbed sunlight (`A_E` = 122.1 W m⁻²), 36 bands. Re-run after the
user's choices of O1–O12 (the first draft's uniform `A` gave 5.50 mm/day
at the equator and a subtropical minimum of 1.56):

| Latitude | `E` (mm/day) | `E − P` | `P` |
| --- | --- | --- | --- |
| 1.6° | 4.13 | −2.01 | 6.14 |
| 8.0° | 4.06 | −0.12 | 4.18 |
| 17.8° | 3.78 | 1.81 | 1.97 |
| 21.2° | 3.63 | 1.64 | 1.98 |
| 28.2° | 3.25 | 0.87 | 2.38 |
| 39.7° | 2.48 | −0.22 | 2.71 |
| 48.6° | 1.84 | −0.79 | 2.63 |
| 66.4° | 0.62 | −1.22 | 1.84 |
| 76.5° | 0.37 | −0.87 | 1.24 |

The script is lost; the engine reproduces the table, with `E`
converted to mm/day at one `L(288 K)` as the study did, within
0.017 mm/day, except in the two bands below the triple point, given
here as the engine gives them: `E` 0.623, `E − P` −1.218 and `P`
1.841 at 66.4°, `E` 0.373 and `P` 1.240 at 76.5° (`E − P` there is
their difference). The engine's `h` takes `L_v` at all temperatures,
so that `h` grows with `T` (section 4). Sublimation's latent heat in
`h` matched the earlier rows (within 0.014: −1.163 and 1.786 at
66.4°), so the lost script likely took it, but it makes `h` fall at
the triple point. The engine stores `E` as a mass flux at the local
latent heat, sublimation's over ice, so its `E` in water depth is
14 % and 15 % below the table at 66.4° and 76.5°.

The structure is Earth's: a wet equator (the ITCZ), a dry subtropical
band where `E > P`, a wet storm track. `E − P` changes sign near 9.6°
and 37.7° (band edges; `E − P` does not depend on `A`); the
subtropical minimum of `P` is near 18–21°, the storm-track maximum
near 40°; no band has `P < 0` before the clamp (smallest `P` 1.24
mm/day, at 76.5°), so O5's clamp does not act; the global
means of `E` and `P` are 80.00 W m⁻² with the study's air (with
argon) and 79.945 W m⁻² on the engine's, whose `η` is 0.2 % lower,
and `E − P` integrates to zero. `F` peaks at 3.97 PW at 42.3°. At 15°N
the latent flux is −0.58 PW (eddies +0.70, the Hadley branch −1.28,
equatorward); at 45°N it is +1.93 PW, all eddies (`w` = 0.0039). The
gross moist stability `h_T − h` stays at or above 20.8 kJ kg⁻¹. No
observed zonal profile of `P` was read in a source (Adler et al. 2018
gives none by latitude), so this is a check of structure, not of
values. The evaporation falls fast poleward of 60°: less sunlight,
the ice's co-albedo past `x_s = 0.893` (63.3°), and the saturation
curve switching to ice at 273.16 K.

## 3. The Hadley width and the wind belts

### What is known: the Hadley width

The axisymmetric theory (Held & Hou 1980, not reached; through Walker
& Schneider 2006, Eq. 2, and Guendelman & Kaspi 2018) gives a width
`∝ R_t^(1/2)` at equinox, `R_t = 2 g H ΔH / (Ω² a²)` (Guendelman &
Kaspi 2018), so `Ω⁻¹`. GCMs find weaker
dependences: the extent "roughly as Ω^-1/5 for smaller and Ω^-1/3 for
larger rotation rates" (Walker & Schneider 2006, dry, p. 3344);
downdraft width `~Ω^-1/3` (Mitchell & Hill 2021, dry and moist);
`Ω^-2/3` for the solsticial extent (Caballero et al. 2008 through
Faulk et al. 2017). "At slow rotation rates, the Hadley cells are
nearly global" (Kaspi & Showman 2015). The cell widens 0.2–0.25° per
kelvin of mean warming in an Earth-like model (Frierson, Lu & Chen
2007).

Guendelman & Kaspi 2019 (ApJ 881, 67) fit power laws over a sweep of
an idealised moist aquaplanet GCM, `Ω` = 1/16 to 1, obliquity 10° to
90°, `p_s` = 0.5 to 30 (× Earth), orbital period 1/8 to 4 (× 360
days), "all saturated points were left out" (section 4.4). Their symbols are
`γ` for the obliquity and `ω` for the orbital period; this study writes
`ε` and `P_orb`, since `γ` is study 43's lapse share and the engine's
`ω` (`seasonal.rs`) is the orbital frequency `2π / year`, whose use
would flip the exponent's sign:

```text
Φ₁ ~ p_s^−0.13 ε^0.71 Ω^−0.62 P_orb^0.28  (ascending, R² = 0.87, Eq. 20)
Φ_w ~ p_s^−0.13 ε^0.14 Ω^−0.44 P_orb^0.13 (descending, R² = 0.93, Eq. 21)
```

"Although this fit is for a specific model in a specific
configuration, it gives a first order approximation". No prefactor is
given: absolute latitudes need an anchor.

### The law (user's choice of 2026-11-30, decision 4)

`Φ_w = 30° × (p_s/p_E)^−0.13 (ε/ε_E)^0.14 (Ω/Ω_E)^−0.44
(P_orb/P_orb,E)^0.13`,
each ratio against Earth's own values (as study 42 writes WK97's law),
each input first clamped to Guendelman & Kaspi's tested range (`Ω/Ω_E`
1/16 to 1, `p_s/p_E` 0.5 to 30, `ε` 10° to 90°, `P_orb` 1/8 to
4 × 360 days). `Calibration:` the Earth anchor, `σ_x = 0.3` with an edge near
30°.

`σ_x = 0.6 sin Φ_w`, scaled in `x` (user's choice of 2026-11-30, O4):
it keeps the anchor's pair, 0.3 for `sin 30° = 0.5`, in the variable
`w` is written in. `Φ_w` is capped at 90° (`σ_x` = 0.6) where the fit
passes the pole. Scaling in latitude (`σ_x = 0.3 Φ_w / 30°`) was set
aside; the two differ by 12 % at 55°.

**Why the descending branch.** `w(x)` is the Hadley cell's share of
the poleward energy flux, which ends where the cell's sinking branch
ends: the descending branch is the cell's poleward edge, and (an
inference; no source read ties the two) the boundary between the
trade easterlies and the westerlies. The
ascending branch is where the rising air sits at solstice, the ITCZ's
excursion (section 4), not the width. Eq. 21 also fits better
(R² = 0.93 against 0.87), and its weak obliquity exponent (0.14
against 0.71) keeps a planet's width from riding on a parameter that
mostly moves the ITCZ.

**The checks** (derived, `precip_check.py` § 5; the Mars-like and
Venus-like inputs are round illustrative values, not data of the
engine):

| Case | Factor, unclamped | Clamped | `Φ_w` | `σ_x` | Set aside, in `φ` |
| --- | --- | --- | --- | --- | --- |
| Earth | 1.000 | 1.000 | 30.0° | 0.300 | 0.300 |
| Mars-like¹ | 2.164 | 1.218 | 36.5° | 0.357 | 0.365 |
| Venus-like² | 4.398 | 1.817 | 54.5° | 0.489 | 0.545 |
| Earth, Ω/4 | 1.840 | 1.840 | 55.2° | 0.493 | 0.552 |
| Earth, Ω/16 | 3.387 | 3.387 | 101.6°, capped 90° | 0.600 | 1.016 |
| Earth, 2Ω | 0.737 | 1.000 | 30.0° | 0.300 | 0.300 |
| Earth, 10 bar | 0.743 | 0.743 | 22.3° | 0.227 | 0.223 |

¹ 0.006 bar, a 1.03 d rotation, 25° of obliquity, a 687 d year.
² 92 bar, a 243 d rotation, 3° of obliquity, a 225 d year.

Three things the table shows. The clamps decide the Mars-like and
Venus-like cases (pressure to 0.5 and 30 bar, the paper's tested range,
then divided by 1 atm; Venus's rotation to 1/16,
its 3° obliquity to 10°). A planet faster than Earth gets Earth's
width (the sweep stops at Earth's rotation), a departure. And at 1/16
of Earth's rotation the fit gives an edge past the pole: Guendelman &
Kaspi left those saturated points out, so the law says nothing there;
the cap at 90° is the model's choice (O4), and such a rotator is near
the slow rotators that wait for #604.

**The wind belts** (decision 5): easterlies equatorward of `Φ_w`,
westerlies poleward. This is the qualitative picture of every source
read ("Hadley cells reaching nearly latitude 30° with a generally weak
westward zonal flow, and mid-latitudes ... dominated by an eastward
jet", Kaspi & Showman 2015 at Earth's rotation); no source read gives
the latitude of the surface easterly-westerly boundary against
rotation, and at high obliquity Ferreira et al. 2014 find the
westerlies "confined to the summer hemisphere". Departures: no
polar easterlies, no monsoon reversal.

## 4. The ITCZ and the seasons

**Where the ITCZ is** (`Source:`, decision 3). "The zonal-mean ITCZ is
located close to the latitude δ at which the atmospheric energy flux
⟨vh⟩ changes sign" (Bischoff & Schneider 2014, p. 4938, Eq. 3, "to
within 1-2 degrees accuracy" in the annual and zonal mean, "as long as
the ITCZ remains close to the equator"). In the model of section 2 it
falls out: where `F` changes sign, `ψ` does, and the two lower branches
converge their moisture there. The engine's seasonal `F` moves with
the season steps, so the ITCZ does. Caveats: "The location of the
zonal-mean precipitation maximum and the location where the
atmospheric energy flux changes sign may not exactly coincide, and
their separation may change with climate or seasons" (Bischoff &
Schneider, after Donohoe et al. 2013); at slow rotation, the predictors
"overestimate off-equatorial ITCZ locations" (Faulk et al. 2017), and
for `Ω_E/8` and slower "the ITCZ ... lies at ~60 degrees" while the
cell reaches 75–80°.

**A check, and a departure** (not fitted on): Earth's observed zonal
ITCZ "varies from 5.3 S in the boreal winter to 7.2 N in the boreal
summer" (Donohoe et al. 2013, abstract only). On symmetric Earth
inputs the engine's energy-flux equator swings to about ±9.9° through
the year, too far: a departure of the transport (issue #854).

**What the excursion depends on.** The heat capacity: with a 50 m slab
"the maximum precipitation remains within 3 degrees of the equator
during all seasons"; with 2.4 m it "extends to approximately 30
degrees" (Donohoe, Frierson & Battisti 2014). The engine's sea is
75 m and its land the air column plus 0.5 m of rock (study 42 § 7), so
the excursion comes from the engine's columns; nothing is added.

**How the seasons enter the Hadley share** (user's choice of
2026-11-30, O3). Siler, Roe & Armour's model is annual: `w` centred on
the equator and `h_T` set by `h(0)`. When the energy-flux equator
moves to `x₀` in a season step, a `w` still centred on the equator
would hand most of the flux near `x₀` to the eddies (on Earth's
profile, `w` at 20° is 0.273, derived), and a summer subtropical `h`
above `1.06 h(0)` would make `g_ms` zero or negative. So the share
follows the energy-flux equator: `w = exp(−(x − x₀)² / σ_x²)`,
`h_T = 1.06 h(x₀)`. No source read gives a seasonal form; this one
keeps Siler's at `x₀ = 0`.

`x₀(t)` is the latitude of the warmest band-mean temperature, the
global argmax of `T̄` on `[−1, 1]` at the step:
`F = −2π a² D (1 − x²) dT̄/dx` vanishes there, and it is the zero of
`F` from which the flux runs both ways
(`F` also vanishes at the poles and at every other extremum of `T̄`,
for example a second maximum at the summer pole at high obliquity).
Since `h` grows with `T` at a fixed RH and `p_s`, `h(x) ≤ h(x₀) < h_T`
everywhere, so `g_ms > 0` by construction.

The maximum is exact, not a band's: `T̄ = Σ aₙ Pₙ(x)` is a polynomial
in `x` (the step's Legendre modes), so its global maximum is the
warmest of the two poles and of every real root of `dT̄/dx` in
`[−1, 1]`. The roots are found without the band edges (the roots of
the next derivative split `[−1, 1]` into pieces where the polynomial
is monotone, each bisected for its root, from the highest derivative
down), and `T̄(x₀)` is read from the modes at `x₀` itself, so no band
edge is warmer than `x₀`. A tie goes to the north (a flat `T̄`: the
north pole), the engine's choice where no source speaks. Where
`T̄(x₀)` is past boiling (`e_s ≥ p_s`), `h_T` is read at the boiling
point of `p_s`, the limit of `1.06 h(x₀)`.

**Which latent heat in `h`.** `h = c_p T + L_v RH q*` takes the latent
heat of vaporisation over ice as over liquid, the usual definition
(AMS Glossary of Meteorology, "moist static energy"); below the triple
point `L_v` is the liquid curve's latent heat read past its end. With
sublimation's below the triple point, `h` would drop by
`(L_s − L_v) RH q*` going warmer through 273.16 K, 0.4 % of `h` at
1 atm but past the 6 % margin of `h_T` under air thinner than about
0.04 bar, and `g_ms > 0` would no longer hold by construction.
Sublimation's heat matched the earlier rows of the Earth check
(section 2) but makes `h` fall at the triple point. The evaporation
keeps the latent heat of the condensate at the surface, sublimation's
over ice (section 1).

When `x₀` is at a pole (`x₀ = ±1`, the summer pole warmest), the same
forms hold: `w = exp(−(x ∓ 1)² / σ_x²)` is half a Gaussian reaching
from that pole, `h_T = 1.06 h(±1)`, and the Hadley branch carries
moisture toward the pole from the whole cell. No source read checks
that case (Faulk et al. 2017 find the precipitation maximum
equatorward of the MSE maximum at solstice).

## 5. Orographic rain

### What is known: orographic rain

The upslope model (Smith 1979, not reached; Roe 2005, Eqs. 5–6): the
condensation of saturated air forced up a slope,

```text
S = ρ₀ q_sat0 (u · ∇z_s) exp(−z_s / H_m)
```

with `H_m` the scale height of the saturated vapour density, "approximately
4 km in the tropics and 2 km at high latitudes". Roe's example,
`|u| ~ 10 m/s`, slope 2/50, `ρ₀ ~ 1.2`, `q_sat0 = 8 g/kg`, gives
"S = 14 mm/h ... very heavy precipitation" (13.8 mm/h, derived).
"Precipitation rates tend to maximize down on the windward slopes."
Smith & Barstad's linear theory (the authors' conference paper; the
2004 journal paper not reached) adds the air's dynamics and two delays,
`τ_c` (cloud conversion) and `τ_f` (fall-out); "When m = τ_c = τ_f = 0,
(2) reduces to the standard upslope model", and negative values are
truncated (`P = max(P, 0)`), which is how the lee dries.

The delays: "values ranging from 100 to 2000 s are necessary to match
observations" (Roe 2005, quoting five studies); in Oregon "a broad
range from about 500 to 5000 seconds", "1800 to 2400s would give the
best fit", isotopes need "τ = 600 seconds" or more, and "800 to 1500
seconds appear reasonable" (Smith, Barstad & Bonneau). Validity: "At
spatial scales greater than approximately 40 km, and for mountain
ranges exceeding approximately 1.5 km in height, the forced upslope
ascent model generally gives a good basic description" (Roe 2005);
scales under 1 km "have little influence", over 15 km "are increasingly
efficient" (Smith et al.). Roe's caveats: "prevailing winds and a
mountain are, on their own, generally not enough to generate orographic
precipitation" (a passing disturbance is needed); "the amplitude of
the rain shadow ... much more complex"; the models are "calibrated for
a limited data set".

### What is known: from storms to the climate

A second search (2026-11-30, after mapgen1's review; notes in the
session scratchpad) asked how an orographic model becomes a long-term
mean.

- **The upslope rate overestimates the rain.** In the Alps, "the same
  water molecules condense over and over": an upslope estimate of the
  cloud water generated "(~100*10^11 kg) is roughly double the incoming
  water vapor flux (~55*10^11 kg)", so the rain is only 20 % or 11 %
  of that condensation (Smith et al. 2003, conference paper, Table 1
  row i). Used as the rain, `S` is 5 to 9 times too large there
  (derived, 1/0.20 and 1/0.11).
- **Drying ratios are storm-time numbers.** The drying ratio, the
  share of the incoming vapour that falls over a range, is "DR = P/F",
  where "the time integral covers only the time when precipitation
  occurred" (Eidhammer et al. 2018, Eq. 1, p. 2576). Measured on large
  ranges: 0.43 in the Oregon Cascades (Smith, Barstad & Bonneau,
  isotopes), "near to 50%" in the southern Andes (Smith & Evans,
  conference paper), 0.45 in Patagonia (Mayr et al. 2018), 48 % ± 2 in
  the Sierra Nevada and Cascades (Smith 2020, abstract); 0.03 to 0.12
  on narrow Colorado ranges (Eidhammer et al. 2018).
- **The duty factor is not sourced.** No source gives the share of the
  time saturated air flows upslope. The climatological studies avoid
  it: Smith & Evans run their model on rainy-day wind classes weighted
  by duration; Minder 2010 runs it "storm by storm" on soundings.
- **Precipitation grows with height on windward slopes.** Sauter 2020
  (HESS 24, 2003) spreads Patagonia's precipitation, fixed by its
  drying ratio, over the western slopes as `P = P₀ + γ h`, `P₀` "the
  background precipitation at sea level" and `h` "the terrain height"
  (Eq. 1), and finds "a vertical precipitation gradient of ~0.056 %
  m⁻¹" (p. 2007), close to Schaefer et al.'s 0.05 % m⁻¹
  (cited there). Daly et al.
  2008 (PRISM, Table V) find "about 70–75% of the estimated cell value
  per kilometre elevation in the western and central United States,
  and about 50% in the eastern" over "3D terrain" (75.45, 71.02 and
  50.71 % km⁻¹); their gradient is computed from pixel to neighbours on
  the final grids, both flanks included.
- **The drying of the air by a range.** "A formula for drying ratio
  DR=1-exp(h/H) where h is the mountain height and H is the saturation
  scale height" (Smith 2020, AMS abstract only, no paper found; the
  printed exponent lacks its minus sign, since `1 − exp(+h/H)` is
  negative: the formula is `DR = 1 − exp(−h/H)`).
- **A warning.** "Schemes that automatically make mean climatological
  precipitation amount proportional to terrain height are likely to be
  in error in regions of high terrain" (Houze 2012): the Alps' mean
  maximum lies "midway up the slope".
- **Observed rain shadows** (lee over windward, annual): the Olympics,
  "Forks ... 3.0 m ... Sequim ... 0.4 m" (Minder et al. 2008), 0.13;
  the Southern Alps, 11–12 m/yr near the divide against "less than
  1 m/year over the eastern plains" (Wratt et al. 2000 through Roe
  2005), under 0.09; the southern Andes, "6000 mm per year on the
  Chilean coast to less than 300 mm in Argentina" (Smith & Evans), under
  0.05 (derived ratios).

### The law (user's choice of 2026-11-30, decisions 5, O11, O13, O14)

The band's precipitation, already spread by the inland decay
(section 6), is weighted per cell by the relief along the band's
prevailing wind (section 3), then renormalised over the band so that
the band keeps the engine's `P` (as O12). One continuous weight
applies to every cell, with no windward or lee test (the form mapgen1
proposed in a second review and the user adopted on 2026-11-30):

```text
W   = (1 + g · h_w) · exp(−h_r / (k · H_m(T_c)))
h_w = h − (lowest cell within 40 km)               g = 0.56 km⁻¹
h_r = (highest cell upwind within 600 km) − h      k = 0.570
```

"Upwind" is along the band's wind; the window and the disc include
the cell itself, so `h_w ≥ 0` and `h_r ≥ 0` (`h_r` = 0 when nothing
upwind is higher). The first draft measured `h_w` from the lowest
cell upwind within 600 km (user's choice of 2026-11-30); #869
replaced it with the local base (below).

- **The rise from the local base, `1 + g h_w`** (#869, settled
  2026-12-01; the first draft measured it from the lowest cell upwind
  within 600 km). `g` = 0.56 per km is
  Sauter 2020's 0.056 % m⁻¹, a gradient relative to the precipitation
  at the base (`P = P₀ + γ h`, Eq. 1): the law follows that linear form.
  Daly et al. 2008's 51–75 % km⁻¹ over "3D terrain" is relative to each
  cell's own value, an exponential growth counted over both flanks; it
  is quoted only as a comparison (at 2.5 km the linear form gives 2.40,
  Daly's rates compounded 2.80 to 4.08, derived). On a slope rising
  from the sea `h_w` is the height above sea level, Sauter's `h`; on a
  plateau the absolute height no longer counts: `h_w` is 0 in the
  interior of a plateau wider than 40 km. `Calibration:` only in
  that it is applied off the regions where it was measured.
- **The fall behind the crest, `exp(−h_r / (k H_m))`.** It borrows the
  shape of Smith 2020's drying ratio, `DR = 1 − exp(−h / H)` (abstract
  only), and assumes that the lee's rain follows the vapour left
  after the crossing. It is not Smith's law: `k` converts that remaining
  vapour into a ratio of lee rain to windward rain, absorbing the
  difference in efficiency between the two flanks; it is not a
  correction to the scale height. With `k` = 0.570 (0.578 in the first draft) the factor at the
  Olympics would read as a drying ratio of 0.87, against the measured
  0.43–0.50 on large ranges; with `k` = 1 it reads 0.68 at the crest's
  temperature, and 0.56 with `H_m` at an illustrative 283 K base
  (derived, `precip_check.py` § 13).
  - *The range crossed and its height* (O13, O14): the highest cell
    upwind within 600 km, less the cell's own height.
  - *The scale height* (O14): `H_m = 1 / ((α − 1/T) Γ_m)` at the crest's
    temperature `T_c`, the band's air followed up the saturated adiabat
    `Γ_m` from the datum to the crest (the engine's `radiation::column`,
    one code path). `H_m` is Roe's saturation scale height
    ("approximately 4 km in the tropics and 2 km at high latitudes"):
    at 1 atm and the surface, the engine's column gives `Γ_m` 5.889,
    5.629, 5.285, 4.750 and 3.724 K km⁻¹ at 273, 280, 283, 288 and
    300 K (`radiation::column`'s `moist_lapse_rate`, with the moist
    mean molar mass the column uses for its level heights; 273 K is on
    the ice curve, below the triple point). The AMS Glossary's closed
    form, `Γ_m = g (1 + L r_s / (R_d T)) / (c_pd + L² r_s ε / (R_d T²))`
    with the engine's own `L`, `e_s` and dry `c_p`, gives 4.785 K km⁻¹
    at 288 K, near the column's (no source gives a tolerance). `H_m`
    2.15, 2.70, 2.94, 3.40 and 4.71 km at 273, 280, 283, 288 and 300 K
    came with an earlier `Γ_m` from a script that is lost. They follow
    from the formula with sublimation's `L` at 273 K (the ice curve,
    as the study's `Γ_m` there) within 0.006 km; the "about 2.45 km"
    found in PR 1 took `L_v` and was wrong. With the engine's `Γ_m`
    the values are **2.155, 2.727, 2.977, 3.450 and 4.843 km**
    (W3b PR 2, #798).
  - *The factor* `k` is a `Calibration:` against data, fitted on the
    Olympics' rain shadow (below), as study 43 fits its coastal reach.
- **Why the base is local** (#869). Measured from the upwind low
  within 600 km, a plateau counted as one long slope: on the first
  generated Earth-like planet the land's mean windward gain was 1.52,
  its mean rise 922 m and its land wetter than its sea at the same
  latitude. The sources that measure the enhancement tie it to local
  relief or slope, not to the height above the sea: PRISM fits the
  precipitation-elevation slope locally from an effective terrain
  height above the lowest height within about 40 km, and switches it
  off where the terrain does not rise above it (Daly et al. 2002; Daly
  2002's white paper; Daly et al. 2008); on the eastern Andes the
  rainfall peak's elevation "is controlled by base-level conditions (or
  minimum elevation)" (Bookhagen & Strecker 2008), and on the Himalaya
  the rain tracks the relief within a few kilometres (Bookhagen &
  Burbank 2006); the upslope and linear models put the rain on the
  slope, with less vapour higher up (Roe 2005; Smith & Barstad 2004;
  Anders et al. 2006). High plateaus are dry: the Tibetan Plateau gets
  about 20 mm (northwest) to about 1900 mm (southeast), the Altiplano
  100 to 400 mm (Ding et al. 2021; Garreaud et al. 2010), the
  Ethiopian highlands' rain is "almost independent from elevation"
  (Nyssen et al. 2005), and PRISM's gradient over the central plains
  is 7 % per kilometre (Daly et al. 2008). This answers Houze 2012's
  warning against a weight proportional to the height. The lee's
  shadow and crest keep the 600 km upwind window: the lee is what the
  air has crossed. PRISM's gating of the slope by the effective height
  (75 m and 250 m) is not taken: its thresholds are empirical for a
  2.5 arc-minute grid, and the base alone already removes the
  plateau's gain.
- **The 40 km radius** (`BASE_RADIUS`) is a `Calibration:`: Daly et
  al. 2002's "within about 40 km", which PRISM calls "subjectively
  chosen" and "might not be transferable" (Daly et al. 2008 use 22, 11
  and 15 km on an 800 m grid; at 15 km cells those are about one cell,
  too close to the grid scale, and 40 km is 2.7 cells). *Searched and
  not found:* a radius independent of the resolution, a threshold at
  which a range counts as a barrier, and the coast-to-crest distance
  in Sauter's domain. A long gentle ramp (the eastern Andean flank,
  150 km) is a departure: every cell more than 40 km up gets the same
  rise (the slope times 40 km), a flat gain, not the lower or middle
  slope maximum observed.
- **The 600 km window** is a `Calibration:`: Makarieva & Gorshkov's
  inland decay length (section 6), reused here as the radius of the
  upwind search, a use no source makes.
- **Why one weight.** The first split (a windward weight `1 + g h`
  with `h` above sea level where the local slope rises into the wind,
  a lee weight elsewhere, and O15's rules for cells in both cases)
  turned a plateau into a checkerboard: on noisy 15 km relief the sign
  of the micro-slope flips from cell to cell, and a cell at 4.5 km got
  3.5 while its neighbour got at most 1. The local minimum and the upwind maximum
  vary continuously with the relief. Behind a higher range the lee
  factor dominates (a Tibet-like plateau behind a 3.5 km higher range
  gets `exp(−3.5 / 1.2)` ≈ 0.05, derived with the Olympics' `H` of
  1.21 km); with nothing higher upwind, a plateau's weight is uniform.
  O15 is superseded: the product covers a windward cell behind a
  range.
- **What the law no longer needs.** No upslope rate `S`, so no wind
  speed and no cloud delay: the `u` = 10 m s⁻¹ (O9) and `τ` = 1000 s
  (O10) of an earlier version are withdrawn as calibrations. The
  wind's direction (the belts of section 3) stays: it sets what is
  upwind.

**The fit of `k`, and the check** (derived, `precip_check.py` § 12,
rechecked with the continuous weight in § 13: the stations' `h_w` and
`h_r` give the same ratios as the earlier split, to four decimals).
Each observed ratio is computed the same way in the model:

| Range | Observed | Crest | Base `T` | `T_c` | `H_m(T_c)` | Windward weight |
| --- | --- | --- | --- | --- | --- | --- |
| Olympics | 0.133 | 2.43 km | 283 K | 269.3 K | 2.11 km | 1 |
| Southern Alps | < 0.091 | 2.5 km | 283 K | 268.9 K | 2.09 km | 2.40 |
| Southern Andes | < 0.050 | 2.0 km | 280 K | 268.3 K | 2.00 km | 1 |

The table is the engine's (W3b PR 2): `T_c` is the base's saturated
air lifted to the crest up the column's moist adiabat
(`radiation::column::moist_ascent`, Earth's air at 1 atm), and
`H_m(T_c)` the engine's scale height there, at the crest's pressure
(0.752 bar over the Olympics). The first draft had 269.2, 268.7 and
268.2 K and 2.09, 2.06 and 1.98 km, with its own `Γ_m`; the fit
below was `k` = 0.578 on those.

The observed ratios: the Olympics', Sequim's 0.4 m over Forks' 3.0 m,
lee lowland over windward lowland; the Southern Alps', the eastern
plains' "less than 1 m/year" over the windward maximum's "11-12 m/year",
a bound (1/11); the southern Andes', Argentina's "less than 300 mm"
over the Chilean coast's 6000 mm, lee lowland over windward lowland, a
bound.

The crests: the Olympics' "maximum elevation of 2.43 km" (Minder et
al. 2008), the southern Andes' 2000 m (Eidhammer et al. 2018,
Table 2); the Southern Alps' 2.5 km is illustrative (no height in the
notes). The base temperatures are illustrative, the lee and windward
lowlands are taken at sea level (illustrative), and the Southern Alps'
windward maximum is taken at the crest, where the model's weight
peaks (`h_w` = 2.5 km, `h_r` = 0: `1 + g h_w` = 2.40; the lowlands
have `h_w` = 0, the lee lowlands `h_r` equal to the crest), though
the observed maximum lies "approximately 20 km upwind of the divide".

- **The fit.** The Olympics' ratio is a measurement, an equality:
  `exp(−2.43 / (k · 2.112)) = 0.133` gives, on the engine's `H_m`,
  **`k` = 0.570** (fitted 0.5704), so `k H_m` = 1.20 km there (the
  first draft's 0.578 on 2.09 km gave 1.21 by its rounding; the reach
  the fit sets does not depend on `H_m`). The first draft's value was
  `k` = 0.578.
- **The Southern Alps.** The model gives 0.051 with that `k`
  (`exp(−2.5 / (0.570 · 2.09)) / 2.40`), under the bound 0.091: it
  holds. It holds for any `k ≤ 0.787` (derived; 0.796 in the first
  draft). With the eastern plains at an illustrative 0.3 km: 0.066,
  still under.
- **The southern Andes.** The model gives 0.173 (0.175 in the first
  draft), above the bound 0.050: **it does not hold**. It would need
  `k ≤ 0.333` (derived; 0.337 in the first draft), below the
  Olympics' 0.570. With the Argentine lee at an illustrative 0.5 km
  the model gives 0.269, further off.
- **The user's choice of 2026-11-30:** `k` = 0.578 (0.570 on the
  engine's `H_m`), fitted on the only
  measured equality (the Olympics), the Andes' failed bound kept as a
  departure (the census asserts the ratios of section 11, not it); `k` = 0.337 (every bound
  held, the Olympics' lee about four times too dry) was set aside.
- **No single `k` satisfies the three**: the Olympics fix `k` = 0.578
  (0.570 on the engine's `H_m`), the Andes need `k ≤` 0.337 (0.333). The fit removes the Olympics' and the
  Southern Alps' mismatch (the uncalibrated `k` = 1 gave 0.316 and
  0.126 against them, with `H_m` at the crest's temperature), not the Andes': the southern Andes' lee is
  3.5 times too wet (derived, 0.173 against 0.050), with a 2.0 km crest
  that is lower than the other two, while its shadow is the deepest.
  The width of the range, the wind's strength and its constancy
  (Smith & Evans: "Sixty percent of the time the wind direction fell
  in the range WSW to WNW" on rainy days) are not in the law.

**Departures.**

- `k` is fitted on one range; the southern Andes' shadow is 3.5 times
  deeper than the law gives (above).
- The windward gradient is one region's (Patagonia), applied to every
  planet, every temperature and every range width; Eidhammer et al.
  find the drying ratio falls about 4 % per K and depends on width.
- The weight grows with height to the crest; Houze 2012 warns the
  mean maximum lies midway up high slopes (the Alps), and Roe 2005's
  Southern Alps maximum is "approximately 20 km upwind of the divide".
- The wind is zonal only: "upwind" is east or west along the band, so
  a range running east-west is never crossed and gets no orographic
  rain.
- No spillover: the rain falls off past the crest by the upwind
  maximum alone, with no explicit lee-slope maximum.
- An isolated high plateau rising straight from the sea gets the
  windward gain only within 40 km of its edge (the local base), and
  none in its interior.
- The 600 km window is the inland decay's length, reused (a
  calibration).
- One wind direction per belt, no storms, no seasons of the wind; the
  Alps' "maxima on both flanks" are not reproduced.
- 15 km cells are under Roe's 40 km scale of the upslope description.

## 6. Inland decay

What is known. Makarieva & Gorshkov 2007 (HESS 11, 1013) fit
`ln P(x) = ln P(0) − x / l` (Eq. 3) on non-forested transects: North
Australia `l` = 650 km, NE China 800, West Africa 400, North America
870, Argentina 93 (Andes) and 220 km; "the mean value of l is about 600
km". Forested transects (Amazon, Congo, Yenisey) show no decay
(r² 0.05–0.13). The source is weak (decision 5 flags it): an advocacy
paper for the biotic pump, five or six transects, `x` measured from
chosen isohyets rather than the coast, mixing orography, monsoon and
forest. Hergarten & Robl 2022 quote Makarieva et al. 2009's "decay
length of about 600 km" (2009 not reached) and choose 500 km for
their own model ("a formal fit would not be very useful"). Van der Ent
& Savenije 2011's 500–7000 km are recycling scales, the share of rain
from land evaporation, "different from actual travel distances": not
a decay of precipitation.

The law (decision 5): a weight `exp(−d / 600 km)`, `d` the distance to
the nearest sea cell (`stats::distance_to`, the one study 43 uses).
`Calibration:` the 600 km, flagged weak.

How it meets the band's total (user's choice of 2026-11-30, O12): the
weight is spread over all the band's cells, the sea at weight 1, and
renormalised so that the band keeps the timeline's value (by a scale
continuous across the band edges, see O12). The decay
alone then sets the land-to-sea ratio: for a strip of land with one
coast, the mean weight is `(l/W)(1 − e^(−W/l))`: 0.68 for 500 km, 0.29
for 2000 km, 0.12 for 5000 km; Adler et al.'s global ratio 0.78 is
matched by a 315 km strip (derived, `precip_check.py` § 9). Earth's
continents are wider, so on its own this spreading makes Earth's land
drier than observed; the orographic weight (section 5) wets the
windward slopes again and dries the lee further. The check of section
7 measures the
result; nothing is fitted to it.

## 7. Land against sea

Adler et al. 2018 (GPCP V2.3, checked in the paper's PDF): "Table 1.
Global mean precipitation (P, mm day−1) ... from 1979–2013": land and
ocean 2.69, land 2.25, ocean 2.89 (p. 5 of 14); "Table 4. Mean
precipitation (P, mm day−1) between 40° N and 40° S ... from
1979–2013": 2.95, 2.81 and 3.00 (p. 6); Table 7, 1979–2016: 2.69, 2.24
and 2.90 (p. 9). With Trenberth's latent heat the global values are
77.9, 65.2 and 83.7 W m⁻²; land over ocean is 0.779 globally and 0.937
between 40° N and 40° S (derived). The paper gives no land and ocean
values per latitude band, so the ratios are of means over different
latitude mixes.

The use (decision 5): a check of the generated Earth-like worlds, not
a fit. It is a tier-3 census (it needs a world). What counts as
passing was settled in W3b PR 2 (section 11): the land to sea ratio
at equal latitude under 1, globally and between 40° S and 40° N; the
raw ratios are printed beside Adler et al.'s, not asserted.

**Evaporation over land** (user's choice of 2026-11-30, O1): the
Penman form of section 1, as over the sea, a departure, checked (not
fitted) against Adler et al.'s land-to-ocean ratios above. A supply
limit is left to a later issue. Why it stays a gap: Siler et al.'s
Eq. 10 is for "a saturated surface"; over land the supply limits it. The Budyko
curves (Moussa & Lhomme 2016, Table 1) give the long-term `E/P` of a
catchment from its aridity, with a shape parameter `ω` that "varies
with catchment characteristics and vegetation dynamics"; the value 2.6
for Budyko's curve came from a search snippet, not a source; and the
curves are annual, for catchments, not for zonal bands or seasons.
Byrne & O'Gorman 2015 show that the ocean scaling of `P − E` "does not
hold over land". With one band temperature (O2) and one `A` per band,
land and sea cells of a band evaporate alike, and the land's lower
rain comes from the inland decay and the relief only.

## 8. Decisions for the plan, calibrations and departures

**Decided, the frame (the user's choices of 2026-11-30):**

1. The system engine computes `E` and `P − E` per band and season
   step from its own energy flux `F` and its temperature profile, and
   the timeline publishes them (with `Φ_w`, and the energy-flux
   equator if the plan wants it). `world` spreads them over the cells.
2. `L E = η(T, p_s) · A`, `η` by Siler et al. 2018 Eqs. 11 and 13 with
   `q*` at the surface pressure; `A` fitted to Earth's 80 W m⁻² and
   scaled with the absorbed sunlight; `P_global ≤ (1 − a) S_sfc / L`.
3. Siler, Roe & Armour 2018's partition, RH 80 %, `h_T = 1.06 h`; the
   ITCZ at the zero of `F`.
4. `σ_x` from Earth's anchor scaled by Guendelman & Kaspi 2019's Eq. 21
   (the descending branch, section 3), inputs clamped to their range.
5. Orographic rain along the belt's wind (its form settled by O11),
   an inland decay over 600 km, Adler et al. 2018 as a check.

**Decided, the details (the user's choices of 2026-11-30, O1 to O12,
put to the user as open items of the first draft):**

- **O1.** Penman evaporation over land as over the sea; a departure,
  checked (not fitted) against Adler et al.'s land-to-ocean ratio. Set
  aside: a Budyko supply limit (`ω` not sourced: 2.6 came from a search
  snippet; annual catchment curves), for a later issue.
- **O2.** `h`, `q` and `η` at the band's mean temperature
  `f_L T_L + f_W T_W` (NCC81 eq. 56). Set aside: the sea column, each
  column apart.
- **O3.** The Hadley share centred on the energy-flux equator `x₀(t)`,
  the exact global argmax of `T̄` on `[−1, 1]`, the north winning a tie
  (so `g_ms > 0` by construction, `h` taking `L_v`), `h_T = 1.06
  h(x₀)`. Set aside: Siler's equator-centred `w` at each
  step (singular `ψ` where a summer `h` passes `h_T`), the annual `w`.
- **O4.** `σ_x = 0.6 sin Φ_w`, `Φ_w` capped at 90°. Set aside: scaling
  in latitude; a Hadley share of 1 past the cap.
- **O5.** Where `P` would be negative, `P = 0` and the band's `E` is
  raised by as much; the band's `E − P` and `⟨E⟩ = ⟨P⟩` hold, and `E`
  exceeds the Penman share there (a departure). It does not act on
  Earth's check (no band below 0 before the clamp).
- **O6.** No evaporation where `e_s ≥ p_s`, where the engine publishes
  no surface liquid; `E` jumps there from the Penman value (`η` near 1)
  to 0. Set aside: `η = 1` (the definition's limit).
  Ingersoll's free-convection law for Mars was not reached.
- **O7.** `A` in proportion to each band's absorbed sunlight at the top
  of the atmosphere (the energy balance's `Q Ĥ a`), zero in polar
  night; `A_E` = 122.1 W m⁻² on Earth's annual profile. Set aside: one
  global value (128.4), a uniform `A` (130.4).
- **O8.** `κ` folded into `A`, as Siler et al.'s 197 W m⁻² is. Set
  aside: a separate `κ` (`r`, `C_H`, `u` have no sourced values;
  Pierrehumbert's notes' "C_D = .001, U = 5 m/s" are illustrations).
- **O9.** Withdrawn: `u` = 10 m s⁻¹ was chosen for the upslope rate,
  which the orographic law of O11 no longer uses.
- **O10.** Withdrawn: `τ` = 1000 s, for the same reason.
- **O11.** One continuous orographic weight on every cell (section 5):
  `W = (1 + g h_w) exp(−h_r / (k H_m(T_c)))`, `h_w` the height above
  the lowest cell within 40 km, `h_r` the highest cell upwind
  within 600 km above the cell; `g` = 0.56 km⁻¹ (Sauter 2020's linear
  gradient; Daly et al. 2008's exponential rates only a comparison),
  `k` = 0.570 fitted on the Olympics (0.578 on the first draft's
  `H_m`; refit in W3b PR 2 on the engine's); `h_w` taken from the local base (#869; the first draft took the lowest
  cell upwind within 600 km); renormalised so that the band
  keeps the engine's `P`. The lee factor borrows the shape of Smith
  2020's drying ratio; `k` makes it a ratio of lee to windward rain
  (it would read as a drying ratio of 0.87, against the measured
  0.43–0.50). Set aside: the first form `1 + S / P̄` (an event rate
  against a climatological mean: a weight near 120 at Roe's slope,
  every lee at 0 past a 0.03 % downslope); the windward/lee split by
  the sign of the local slope (a checkerboard on plateaus).
- **O12.** The inland decay over all the band's cells (sea weight 1),
  renormalised so that the band keeps the engine's `P`. The scale is
  continuous in `x` (user's choice of 2026-12-01, W3b PR 2): per step,
  on each maximal run of consecutive bands with rain and their full
  weight, linear between the band centres and constant beyond the run's
  outermost ones (no extrapolation), its node values solved so that
  every band keeps its `P` exactly (a tridiagonal system per run), since
  one factor per band made the sea's rain step at every band edge
  (37 mm/yr on average across an edge against 0.4 mm/yr elsewhere on
  15 c). A band outside the runs (dry, or on a fallback weight) keeps
  one factor of its own. When a run's solve meets a zero or non-finite
  pivot, or gives a negative or non-finite node, only that band is
  peeled off (its own factor, as a dry band) and the sub-runs on each
  side are solved again, until every node is valid (37 passes at most:
  36 peels and a final one). A one-off measurement on 15 c (seed 15,
  map-generator commit 2dec7a99): the polar night splits off two dry
  bands at eight of the twelve steps and one band is peeled over the
  twelve steps (a temporary trace); an analysis of the stored annual
  mean field gives steps of 1.2 mm/yr at the edges against 1.0 mm/yr
  elsewhere.
- **O13.** The window of the upwind search: 600 km along the band's
  wind, the inland decay's length reused (a calibration).
- **O14.** `h_r` = the upwind crest's height minus the cell's; `H_m` at
  the crest's temperature, the band's air followed up the saturated
  adiabat.
- **O15.** Superseded by O11's continuous weight: the rules for cells
  both windward and lee, or neither, belonged to the split, which made
  plateaus a checkerboard; the product of the two factors covers a
  windward cell behind a range.

**Derived here** (no new number): the water cycle partitions the
engine's `F` and needs no diffusion coefficient of its own
(section 2); `H_m` from the saturation curve and the moist adiabat
(section 5).

**Calibrations:** `A_E` = 122.1 W m⁻² (on Earth's 80 W m⁻², Trenberth
et al. 2009; refit in the engine's own model as an available share of
0.500); `σ_x = 0.3` and its 30°
anchor; `h_T = 1.06 h`; the windward gradient `g` = 0.56 km⁻¹ (off
the regions measured); the lee factor `k` = 0.570 (fitted on the
Olympics' shadow on the engine's `H_m`, 0.578 on the first draft's;
the southern Andes' bound fails); the 40 km base of the windward rise
(#869); the 600 km decay
(weak), reused as the 600 km window of the orographic weight (a
second calibration of the same number). RH 80 % is a model
assumption of the sources, not a fit.

**Later issues** (for the main session to file): a supply limit on
land evaporation (O1).

**Departures** (the reader's page lists them):

- No law `P(T, S, p_s)` is sourced; the Penman share carries the
  pressure by definition only. Nothing checks it off Earth.
- `A` keeps Earth's ratio of surface available energy to absorbed
  sunlight (0.500 in the model that runs); the downward longwave and
  the ocean's storage are
  not modelled.
- The transport is the engine's dry-diffusive `F`, ocean included,
  all taken as the atmosphere's (section 2).
- Where `P` is clamped to 0, the band's `E` is raised past the
  Penman share of its energy (O5), from 0 in a band-step that cannot
  evaporate.
- The energy-flux equator swings to about ±9.9° on symmetric Earth
  inputs, against Donohoe et al.'s 5.3°S–7.2°N (issue #854).
- `h` takes `L_v` below the triple point too (section 4): the Earth
  check's 66.4° and 76.5° rows move by up to 0.06 mm/day.
- `σ_x` and `h_T` are Earth's; the width law is one GCM's fit, clamped,
  with Earth's width for faster rotators.
- The ITCZ is the energy-flux equator; slow rotators break it (Faulk
  et al.).
- Belts of easterlies and westerlies only; no polar easterlies, no
  monsoon, no storms.
- The orographic weight: `k` fitted on one range, and the southern
  Andes' shadow 3.5 times deeper than the law gives; one region's
  linear gradient everywhere; no spillover; an isolated plateau
  rising from the sea stays wet;
  the maximum at the crest, not midway up (Houze 2012); a zonal wind
  only, so an east-west range gets no orographic rain (section 5).
- Land evaporates as the sea does (O1); the land's lower rain comes
  from the inland decay and the relief only.
- A polar night evaporates nothing, though the sea's stored heat does
  on Earth (O7); no source sets how much.
- The inland decay is one weak fit, the same in every direction (no
  wind), with no forest effect.
- The Venus-like planet sits at or past every clamp; the Mars-like
  one reaches only the pressure clamp.

## 9. Relied on from #796 and #819

Issue #796 merged as #819 (`ec5d3346`, engine 6). The water cycle
relies on:

- *The flux `F`.* The engine's seasonal energy balance
  (`science::energy_balance::seasonal`) is solved in Legendre modes 0
  to 6 per column, so `F = −2π a² D (1 − x²) dT/dx` is analytic per
  mode and step; the transport is `f_L F_L + f_W F_W` with the global
  sea share `f_W` (`seasonal`, argument `ocean`). The timeline
  publishes band means, not `F`: the water cycle must run in the
  engine, next to the solve (decision 1), not from the published
  profile.
- *`D`* (`diffusion::diffusion`, WK97's scaling from `D_E` = 0.494):
  the water cycle reads it through `F` only.
- *The two columns and their equal annual means* (study 43 § 5;
  `land_and_sea_annual_means_are_equal`): the land and sea temperatures
  of O2.
- *The mean.* Mode 0 is the solver's global mean, so the temperature
  of `η` is the climate's.
- *The air.* `Atmosphere` publishes weights in bar
  (`Weights::partial_pressures` converts; study 43 § 5); a body
  without air has `p_s = 0`, outside `η`'s domain (O6).
- *The light.* `shortwave_budget` gives `bond_albedo` and
  `absorbed_by_air`, so the surface share for `P_max`.
- *Locked rotators.* `Surface.zonal` is `None` (#604): no water cycle
  either.
- *Constants.* `science::water`'s IAPWS curves and latent heat (for
  `q*`, `α`, `L`); `radiation::column`'s moist adiabat (for `H_m`).

## 10. Left to the plan (settled by W3b PR 2, 2026-12-01)

All settled. PR 1 (#858) settled the names, units and codes of the
published fields, the bump of `ENGINE_VERSION`, which of `E`, `P`,
`P − E` is stored (`P` is derived), the numerical derivative of `F_q`
at the band edges, the refit of `A_E` on 80 W m⁻² in the model that
runs and the tier-2 prints. PR 2 settled the interpolation of the band
values on the map (study 43's scheme), the world's wind direction from
`Φ_w` per cell, the weights of the decay and of the relief (with the
local base of #869), the stored fields (mean, wettest and driest step),
the refit of `k` on the engine's `H_m` (0.570), and the tier-3 census
and what counts as passing (section 11). The energy-flux equator by
step against Donohoe et al.'s 5.3°S–7.2°N stays a departure of the
transport: issue #854.

What `world` must not do: publish or use a per-cell `E` or `P − E`.
The engine's `E` and `P − E` are band values; land evaporates as its
band's sea does (O1) while the inland decay lowers its `P`, so a
per-cell `P − E` would be negative inland, which is not a water budget
of the cell. `world` publishes `P` per cell only. Note also that `E`
jumps to 0 where `e_s` reaches `p_s` (O6): a band or step that crosses
it is discontinuous by design.

## 11. The census at equal latitude (W3b PR 2, #869)

The raw land to sea ratio mixes the model with the geography: a
planet whose land lies in the wet latitudes passes or fails for that
reason alone (the first generated planet's raw ratio was 1.165, 1.186
with no weight at all). The census asserts instead the ratio **at
equal latitude**: per band with both land and sea, the land mean over
the sea mean, weighted by the band's land area, globally and between
40° S and 40° N. Criterion B of the user: both under 1. The raw ratios
are printed beside Adler et al.'s (0.779 and 0.937), not asserted. No
source sets a tolerance.

**Earth's values, derived here** from GPCP v2.3 (monthly long-term
mean 1991–2020, 2.5°, NOAA PSL `precip.mon.ltm.1991-2020.nc`) and the
land share of each 2.5° cell from the NOAA OISST 0.25° land mask
(`lsmask.oisst.nc`). With this mask the global land share is 0.286,
land 2.16 and ocean 2.90 mm a day, near Adler et al. "Equal latitude"
is the land mean over the ocean mean sampled at the land's own
latitudes: per 2.5° row, the ocean row mean weighted by the row's land
area; rows without ocean are excluded.

| Band | Land/ocean, plain | Land/ocean, equal latitude |
| --- | --- | --- |
| 90° S–90° N | 0.745 | 0.783 |
| 60° S–60° N | — | 0.803 |
| 40° S–40° N | 0.893 | 0.916 |
| 30° S–30° N | 0.989 | 1.038 |
| 25° S–25° N | 1.049 | 1.090 |

Per 10° band, plain: 0.66 at 40–30° S, 0.84 at 30–20° S, 1.39 at
20–10° S, 1.57 at 10–0° S, 0.90 at 0–10° N, 0.75 at 10–20° N, 0.81 at
20–30° N, 0.49 at 30–40° N, 0.47 at 40–50° N and 0.60 at 50–60° N.
Published, for comparison: Adler et al. 2012, Table 1, 25° S–25° N,
1998–2007 (GPCP): land 3.28, ocean 3.13 (1.048); Table 2, global: 2.12
and 2.87 (0.739); Adler et al. 2018 (Atmosphere 9, 138), Table 7, global
1979–2016: 2.24 and 2.90 (0.772). No published per-band table was
found; Adler et al. 2017 (Surv. Geophys.) shows zonal profiles in
figures only. Criterion B agrees with Earth poleward of about 30°; in
the deep tropics Earth's land gets more than its ocean (1.04 to 1.09
within 30°), where the census does not ask for it. Earth's ratio also
embeds its continents' sizes, coasts, deserts and monsoons.

**The census result** (W3b PR 2, 15 km, MGS 20230 b, the only reference
with a water cycle, with the windward rise from the local base):

| Ratio | Planet | Reference |
| --- | --- | --- |
| Equal latitude, global | 0.802 | Earth 0.783 |
| Equal latitude, 40° S–40° N | 0.805 | Earth 0.916 |
| Raw, global | 0.964 | Adler 0.779 |
| Raw, 40° S–40° N | 0.841 | Adler 0.937 |

Nothing was tuned to pass. With the rise from the upwind low within
600 km, the diagnostic of the same planet gave a raw global ratio of
1.149 (decay and relief together; the decay alone 0.829, the relief
alone 1.647, the band rain alone 1.186), the land's mean windward gain
1.52 and mean rise 922 m.

**The script** (`gpcp_zonal.py`; arguments: the GPCP file, then the
land mask file; needs `numpy` and `netCDF4`), kept here so that it
survives:

```python
import sys, numpy as np, netCDF4 as nc
P = nc.Dataset(sys.argv[1]); M = nc.Dataset(sys.argv[2])
pr = P['precip'][:].astype(float).filled(np.nan) if np.ma.isMA(P['precip'][:]) else P['precip'][:].astype(float)
lat = P['lat'][:]; lon = P['lon'][:]
print('precip shape', pr.shape, 'lat', lat[0], lat[-1], 'lon', lon[0], lon[-1], 'units', getattr(P['precip'],'units',''))
ann = np.nanmean(pr, axis=0)
mk = M['lsmask'][0].astype(float); mlat = M['lat'][:]; mlon = M['lon'][:]
print('mask', mk.shape, mlat[0], mlat[-1], mlon[0], mlon[-1], 'mean', mk.mean())
# land fraction per 2.5 deg cell: mask 1=ocean 0=land
land = np.zeros_like(ann)
for i,la in enumerate(lat):
    si = np.where(np.abs(mlat-la) < 1.25)[0]
    for j,lo in enumerate(lon):
        d = (mlon - lo + 180) % 360 - 180
        sj = np.where(np.abs(d) < 1.25)[0]
        land[i,j] = 1 - mk[np.ix_(si,sj)].mean()
w = np.cos(np.deg2rad(lat))[:,None]*np.ones_like(ann)
def stats(lo,hi):
    s = (lat>=lo)&(lat<=hi)
    a = ann[s]; f = land[s]; ww = w[s]
    L = np.nansum(a*f*ww)/np.nansum(f*ww); O = np.nansum(a*(1-f)*ww)/np.nansum((1-f)*ww)
    T = np.nansum(a*ww)/np.nansum(ww)
    return T,L,O,L/O, np.nansum(f*ww)/np.nansum(ww)
print('global land frac check', stats(-90,90))
print('band  all  land  ocean  land/ocean  landfrac')
for b in [(-90,90),(-40,40),(-25,25),(-30,30)]:
    print(b, ' '.join(f'{x:.3f}' for x in stats(*b)))
for lo in range(-90,90,10):
    print(f'{lo:4d}..{lo+10:4d}', ' '.join(f'{x:.3f}' for x in stats(lo+0.01,lo+9.99)))
# equal-latitude ratio: land mean / ocean zonal mean sampled at land's latitudes (per 2.5 deg row)
def eqlat(lo,hi, exclude_no_ocean=True):
    num=den=0.0; numl=0.0
    for i,la in enumerate(lat):
        if not (lo<=la<=hi): continue
        f=land[i]; a=ann[i]; ww=np.cos(np.deg2rad(la))
        lw=np.nansum(f)*ww; ow=np.nansum(1-f)
        if lw==0: continue
        if ow < 1e-6:
            if exclude_no_ocean: continue
        Lrow=np.nansum(a*f)/np.nansum(f); Orow=np.nansum(a*(1-f))/ow
        num+=Lrow*lw; den+=Orow*lw
    return num/den
for b in [(-90,90),(-60,60),(-40,40),(-30,30),(-25,25)]:
    print('equal-latitude land/ocean', b, f'{eqlat(*b):.3f}')
```

## 12. How a shadow fades downwind (W3b PR 2, after the oracle)

**What the oracle showed.** The 15 km render of seed 15 c drew rain
shadows as rectangles the full width of an ocean, with straight edges
along the parallels. § 5's lee factor `exp(−h_r/(k H_m))` took `h_r`
from the highest ground within 600 km upwind, sea included, at full
strength: a cell 590 km downwind of a crest got the same factor as one
10 km downwind, over the water too. The fit of `k` (Sequim's 0.133) was
made 58 km downwind of the crest (measured below), and applied over the
whole window, sea included.

**What the sources say.** A shadow has two parts.

- *The near lee: descent, drift and lee evaporation.* Smith & Barstad
  2003 (the AMS conference paper, 10th Conference on Mesoscale
  Processes, p. 2; the journal paper, JAS 61, 1377–1391, 2004, was not
  reached, HTTP 403): "There is downstream
  condensation in a lee wave, but lee-side descent, drift and
  evaporation prevent precipitation." Their Olympics example (p. 3):
  "a southwest wind with speed 15m/s", "The cloud time delays are each
  1000 seconds", "mostly the northeast lee slopes are dry". The drift
  `U (τ_c + τ_f)` is 15 × 2000 s = 30 km (the product is mine). The
  delays lie inside the 200 to 2000 s Hergarten & Robl 2022 quote from
  the journal paper (p. 2068) and Barstad & Smith 2005's "0–1000 s"
  (abstract). Roe & Baker 2006 (p. 866): the lee rain of their standard
  ridge falls off "becoming negligible for x_s ≳ 20 km".
- *The far field: the vapour removed.* Smith 2020's drying ratio
  `1 − e^{−h/H}` (abstract) is carried downstream: far behind a range
  the lee gets `e^{−h/H}`. Over land nothing read recovers it:
  Hergarten & Robl's long-range length `L_l` is a transport length,
  "the ability to transport moisture over large distances" (119 to
  1191 km for β = 10 at 50 m/s, p. 2068; 500 km chosen, p. 2074), not a
  recovery of a shadow, and their model without transverse dispersion
  "causes an infinite precipitation shadow" (p. 2070, Fig. 3). Over the
  sea it recovers at once:
  "Ocean areas were considered to be boundaries, where a uniform
  influx was assumed" (p. 2074), as § 6's inland decay does from the
  nearest sea.

**The law (variant B′, the user's choice of 2026-12-01).**

```text
h_r = max (h_j − h) over the land upwind since the first sea sample,
      within UPWIND_WINDOW (600 km); 0 on a sea cell
T_c = the band's sea row carried up Γ_m to h + h_r, the top of that run
W   = (1 + g · h_w) · exp(−h_r / (k · H_m(T_c)))      k = 0.570
```

§ 5's law and its fit at the Olympics are unchanged; only the sea
resets the shadow (Hergarten & Robl, p. 2074), and the reach is read at
the crest that casts it, `h + h_r`, as § 5's fit does: a higher crest
across the sea no longer sets `T_c`. The windward term and
the 40 km base are unchanged, and the bands keep their rain.

**Model B, tried and dropped.** A two-part lee,
`exp(−h_far/H_m) · exp(−h_near (1/k − 1)/H_m)` with
`h_near = max (h_j − h) e^{−d_j/L_n}` and `L_n = U (τ_c + τ_f)` = 15 m/s
× 2000 s = 30 km, gave § 5's law just behind a crest and the drying
ratio far downwind. It needs `k` refitted where the ratio is measured.
Sequim's distance from the crest was read on Minder et al. 2008's
Figure 1a (rendered from the PDF; graticule at 125, 124.5 and 123° W
and 48.5, 48 and 47.5° N, 600 pixels a degree of latitude; 40 km scale
bar, 5.40 pixels a km): the Sequim COOP station at 48.08° N, 123.04° W;
the darkest relief, the map's stated maximum of 2.43 km (Mount Olympus,
2428 m in Smith & Barstad's example), at 47.80° N, 123.70° W. Sequim
lies 32.0 km north and 48.6 km east of it, **58 km**, at 57° east of
north, 12° off the southwesterly wind. With the crest as both heights
and the engine's `H_m` (2.112 km):

```text
exp(−2.43/2.112) · exp(−2.43 e^{−58/30} (1/k − 1) / 2.112) = 0.133
k = 0.161 (fitted 0.16110)
```

The user dropped it: the lee just behind a crest becomes 0.0008 of the
windward rain, and the fit hangs on the distance (0.185 at 53 km, 0.140
at 63 km; a second summit nearly as dark lies 32 km south-southwest of
Sequim, at about 47.81° N, 123.23° W, height not given). The one-part
lee is fitted at Sequim, 58 km downwind, so it already carries the
shadow there. The near lee's scale (Smith & Barstad's 30 km, Roe &
Baker's 20 km) and the drying-ratio limit far downwind are recorded as
a departure: no decay of the shadow over land.

**Not taken: a spread across latitude (option C, issue #883).** Hergarten & Robl's
transverse dispersion (Eq. 4, `D = L_d v`; Eqs. 40–41, a mode of
half-wavelength `L_y` decays as `exp(−π² L_d x / L_y²)`; `L_d` = 25 km
chosen, p. 2074) would blur the shadow's edges across the parallels
(`σ = √(2 L_d d)`, 71 km at 100 km downwind, my derivation from Eq. 41).
The authors too ran one wind direction at a time, and no source found
gives a fan of wind directions by belt. Over the sea the reset removes
the streaks; over land a shadow keeps straight edges along the
parallels (a departure).

**Searched and not found.** A measured e-folding length for the
recovery of a shadow over the sea (Xie et al. 2001 describe a wind wake
of 3000 km behind Hawaii, not a rain deficit, abstract only; Kidd &
McGregor 2007's TRMM figures were not reached) or over land downstream
of a range (Makarieva & Gorshkov's 93 km Argentine transect is measured
from an isohyet, not from the crest); a climatology of the steadiness
of the surface wind's direction by latitude.

**The census with B′** (tier 3, MGS 20230 b; in brackets the branch's
values with the shadow over the sea, after the perf commits, then model
B's): land to sea at equal latitude 0.757 (0.802, 0.771) globally and 0.758 (0.805, 0.773) between
40° S and 40° N, both under 1; raw 0.917 (0.963, 0.932) and 0.799
(0.841, 0.813). The 15 km render of seed 15 c loses the ocean's
rectangles and streaks; the world takes no longer to build (10.1 s
user time, against 11.0 s before).

## 13. The engine's air and its two fits (#1229, 2026-12-10)

The engine's Earth air became the CIPM-2007 air, argon included
([study 77](77-earth-reference-air)), close to this study's script's
air (`M` 28.97, `c_p` about 1004). On it the engine gives the study's
own η at 2 and 10 bar (0.45512 and 0.14283, now asserted) and
`L⟨E⟩` 80.015 W m⁻² on the Earth check's inputs (79.945 before). Its
moist lapse rate at 1 atm is 5.918, 5.656, 5.309, 4.771 and
3.739 K/km at 273, 280, 283, 288 and 300 K, and its `H_m` 2.145,
2.714, 2.964, 3.435 and 4.823 km. The two fits made in the engine are
re-measured: `AVAILABLE_SHARE` 0.578 (fit 0.578222, 79.983 W m⁻²; was
0.579) and `k` 0.574 (fit 0.5743; was 0.570). With it the southern
Andes give 0.174 (bound `k` ≤ 0.336) and the Southern Alps 0.051
(`k` ≤ 0.792).

## Sources

Read levels: *full* (the parts used read in full), *in part* (the
parts named), *abstract* (abstract or snippet only).

1. Siler, N., Roe, G. H. & Armour, K. C. 2018, "Insights into the
   zonal-mean response of the hydrologic cycle to global warming from a
   diffusive energy balance model", *J. Climate* 31, 7481–7493,
   doi:10.1175/JCLI-D-18-0081.1. Full (author copy).
2. Siler, N., Roe, G. H., Armour, K. C. & Feldl, N. 2018, "Revisiting
   the surface-energy-flux perspective on the sensitivity of global
   precipitation to climate change", *Clim. Dyn.* 52, 3983–3995,
   doi:10.1007/s00382-018-4359-0. Full (author copy).
3. O'Gorman, P. A. & Schneider, T. 2008, "The hydrological cycle over a
   wide range of climates simulated with an idealized GCM", *J. Climate*
   21, 3815–3832, doi:10.1175/2007JCLI2065.1. Full text; figures not
   readable.
4. Trenberth, K. E., Fasullo, J. T. & Kiehl, J. 2009, "Earth's global
   energy budget", *Bull. Amer. Meteor. Soc.* 90, 311–324,
   doi:10.1175/2008BAMS2634.1. Full (NCAR author manuscript, its own
   pages).
5. Bischoff, T. & Schneider, T. 2014, "Energetic constraints on the
   position of the intertropical convergence zone", *J. Climate* 27,
   4937–4951, doi:10.1175/JCLI-D-13-00650.1. Full.
6. Guendelman, I. & Kaspi, Y. 2019, "Atmospheric dynamics on
   terrestrial planets: the seasonal response to changes in orbital,
   rotational, and radiative timescales", *ApJ* 881, 67,
   doi:10.3847/1538-4357/ab2a06. Full (arXiv 1906.05748).
7. Guendelman, I. & Kaspi, Y. 2018, "An axisymmetric limit for the
   width of the Hadley cell on planets with large obliquity and long
   seasonality", *Geophys. Res. Lett.* 45, doi:10.1029/2018GL080752.
   Full (arXiv 1903.11656).
8. Hwang, Y.-T. & Frierson, D. M. W. 2010, "Increasing atmospheric
   poleward energy transport with global warming", *Geophys. Res.
   Lett.* 37, L24807, doi:10.1029/2010GL045440. Full (preprint).
9. Frierson, D. M. W., Held, I. M. & Zurita-Gotor, P. 2007, "A
   gray-radiation aquaplanet moist GCM. Part II: energy transports in
   altered climates", *J. Atmos. Sci.* 64, 1680–1693,
   doi:10.1175/JAS3913.1. In part (section 3).
10. Held, I. M. & Soden, B. J. 2006, "Robust responses of the
    hydrological cycle to global warming", *J. Climate* 19, 5686–5699,
    doi:10.1175/JCLI3990.1. In part (sections 1–5).
11. O'Gorman, P. A., Allan, R. P., Byrne, M. P. & Previdi, M. 2012,
    "Energetic constraints on precipitation under climate change",
    *Surv. Geophys.* 33, 585–608, doi:10.1007/s10712-011-9159-6. In
    part (sections 1–4).
12. Allen, M. R. & Ingram, W. J. 2002, "Constraints on future changes in
    climate and the hydrologic cycle", *Nature* 419, 224–232,
    doi:10.1038/nature01092. Full.
13. Jeevanjee, N. & Romps, D. M. 2018, "Mean precipitation change from
    a deepening troposphere", *PNAS* 115, 11465–11470,
    doi:10.1073/pnas.1720683115. Full.
14. Pierrehumbert, R. T., lecture notes "A first course in climate"
    (precursor of *Principles of Planetary Climate*, 2010). In part
    (§ 4.8).
15. Wordsworth, R. D. & Pierrehumbert, R. T. 2013, "Water loss from
    terrestrial planets with CO₂-rich atmospheres", *ApJ* 778, 154,
    doi:10.1088/0004-637X/778/2/154. Full (searched; no precipitation
    law).
16. Chemke, R., Kaspi, Y. & Halevy, I. 2016, "The thermodynamic effect
    of atmospheric mass on early Earth's temperature", *Geophys. Res.
    Lett.* 43, doi:10.1002/2016GL071279. Full (no precipitation).
17. Donohoe, A. et al. 2013, *J. Climate* 26, 3597–3618,
    doi:10.1175/JCLI-D-12-00467.1. Abstract (through Crossref).
18. Donohoe, A., Atwood, A. R. & Byrne, M. P. 2019, "Controls on the
    width of tropical precipitation and its contraction under global
    warming", *Geophys. Res. Lett.*, doi:10.1029/2019GL082969. Full.
19. Donohoe, A., Frierson, D. M. W. & Battisti, D. S. 2014, "The effect
    of ocean mixed layer depth on climate in slab ocean aquaplanet
    experiments", *Clim. Dyn.* 43, 1041–1055,
    doi:10.1007/s00382-013-1843-4. In part (section 4).
20. Faulk, S., Mitchell, J. & Bordoni, S. 2017, "Effects of rotation
    rate and seasonal forcing on the ITCZ extent in planetary
    atmospheres", *J. Atmos. Sci.* 74, 665–678,
    doi:10.1175/JAS-D-16-0014.1. Full.
21. Mitchell, J. L. & Hill, S. A. 2021, *J. Atmos. Sci.* 78, 1445–1463,
    doi:10.1175/JAS-D-20-0191.1. Full (arXiv 1911.05860).
22. Walker, C. C. & Schneider, T. 2006, "Eddy influences on Hadley
    circulations: simulations with an idealized GCM", *J. Atmos. Sci.*
    63, 3333–3350, doi:10.1175/JAS3821.1. Full.
23. Kaspi, Y. & Showman, A. P. 2015, "Atmospheric dynamics of
    terrestrial exoplanets over a wide range of orbital and atmospheric
    parameters", *ApJ* 804, 60, doi:10.1088/0004-637X/804/1/60. In part
    (section 3, arXiv 1407.6349).
24. Frierson, D. M. W., Lu, J. & Chen, G. 2007, "Width of the Hadley
    cell in simple and comprehensive general circulation models",
    *Geophys. Res. Lett.* 34, L18804, doi:10.1029/2007GL031115. Full.
25. Ferreira, D., Marshall, J., O'Gorman, P. A. & Seager, S. 2014,
    "Climate at high-obliquity", *Icarus* 243, 236–248,
    doi:10.1016/j.icarus.2014.09.015. In part (abstract, section 3).
26. Byrne, M. P. & O'Gorman, P. A. 2015, *J. Climate* 28, 8078–8092,
    doi:10.1175/JCLI-D-15-0369.1. In part (abstract, introduction).
27. Moussa, R. & Lhomme, J.-P. 2016, "The Budyko functions under
    non-steady-state conditions", *HESS* 20, 4867–4879,
    doi:10.5194/hess-20-4867-2016. In part (Table 1, introduction).
28. Kling, A. M. et al. 2020, *Icarus* 339, 113495,
    doi:10.1016/j.icarus.2019.113495. In part (appendix A; secondary
    for Ingersoll's Mars evaporation).
29. Roe, G. H. 2005, "Orographic precipitation", *Annu. Rev. Earth
    Planet. Sci.* 33, 645–671,
    doi:10.1146/annurev.earth.33.092203.122541. In part (the sections
    cited; author copy).
30. Smith, R. B. & Barstad, I., "A linear theory of orographic
    precipitation", AMS conference paper 6.4
    (<https://ams.confex.com/ams/pdfpapers/62756.pdf>). Full; the
    equation numbers are the conference paper's, not the 2004 journal
    paper's.
31. Smith, R. B., Barstad, I. & Bonneau, L., "Orographic precipitation
    and Oregon's climate transition", AMS 11th Conference on Mountain
    Meteorology, J14.2
    (<https://ams.confex.com/ams/pdfpapers/76934.pdf>). Full.
32. Hergarten, S. & Robl, J. 2022, "The linear feedback precipitation
    model (LFPM 1.0)", *Geosci. Model Dev.* 15, 2063,
    doi:10.5194/gmd-15-2063-2022. Full (the PDF, for § 12: pp. 2065,
    2068, 2070 and 2074).
33. Makarieva, A. M. & Gorshkov, V. G. 2007, "Biotic pump of
    atmospheric moisture as driver of the hydrological cycle on land",
    *HESS* 11, 1013–1033, doi:10.5194/hess-11-1013-2007. In part
    (sections 2–3, Table 1). Weak (see section 6).
34. van der Ent, R. J. & Savenije, H. H. G. 2011, "Length and time
    scales of atmospheric moisture recycling", *Atmos. Chem. Phys.* 11,
    1853–1863, doi:10.5194/acp-11-1853-2011. Full.
35. Adler, R. F. et al. 2018, "The Global Precipitation Climatology
    Project (GPCP) monthly analysis (new version 2.3) and a review of
    2017 global precipitation", *Atmosphere* 9, 138,
    doi:10.3390/atmos9040138. In part: Tables 1 to 7 in the paper's own
    PDF (mdpi.com, open access; pp. 5, 6 and 9 of 14).
36. Showman, A. P., Wordsworth, R. D., Merlis, T. M. & Kaspi, Y. 2013,
    "Atmospheric circulation of terrestrial exoplanets", arXiv
    1306.2418. In part (Hadley and eddy sections).
37. Schneider, T. & Bordoni, S. 2008, *J. Atmos. Sci.* 65, 915–934,
    doi:10.1175/2007JAS2415.1. Full (dry GCM; no precipitation).
38. Sauter, T. 2020, "Revisiting extreme precipitation amounts over
    southern South America and implications for the Patagonian
    Icefields", *Hydrol. Earth Syst. Sci.* 24, 2003–2016,
    doi:10.5194/hess-24-2003-2020. Full (sections 2–3).
39. Daly, C. et al. 2008, "Physiographically sensitive mapping of
    climatological temperature and precipitation across the
    conterminous United States", *Int. J. Climatol.* 28, 2031,
    doi:10.1002/joc.1688. In part (section 5, Table V; author copy).
40. Eidhammer, T., Grubišić, V., Rasmussen, R. et al. 2018,
    "Winter precipitation efficiency of mountain ranges in the Colorado
    Rockies under climate change", *J. Geophys. Res. Atmos.* 123,
    2573–2590, doi:10.1002/2017JD027995. Full.
41. Smith, R. B. 2020, "Orographic precipitation, drying ratio and
    isotope fractionation", 19th AMS Conference on Mountain
    Meteorology. Abstract only (no paper found).
42. Smith, R. B., Jiang, Q., Fearon, M. G. et al., "Orographic
    precipitation and airmass transformation: an Alpine example", AMS
    conference paper 8.1. Full (the journal paper of 2003 not reached).
43. Smith, R. B. & Evans, J. P., the southern Andes conference paper
    (2006) of their *J. Hydrometeor.* 8, 3 (2007),
    doi:10.1175/JHM555.1. The conference paper full; the journal paper
    not reached.
44. Mayr, C. et al. 2018, "Atmospheric controls on hydrogen and oxygen
    isotope composition of meteoric and surface waters in Patagonia",
    *Hydrol. Earth Syst. Sci. Discuss.*, doi:10.5194/hess-2018-431.
    Abstract and section 4.1 (preprint).
45. Minder, J. R., Durran, D. R., Roe, G. H. & Anders, A. M. 2008, "The
    climatology of small-scale orographic precipitation over the
    Olympic Mountains: patterns and processes", *Q. J. R. Meteorol.
    Soc.* 134, 817–839, doi:10.1002/qj.258. Full.
46. Minder, J. R. 2010, "The sensitivity of mountain snowpack
    accumulation to climate warming", *J. Climate* 23, 2634,
    doi:10.1175/2009JCLI3263.1. In part (section 3a, appendix A).
47. Houze, R. A. 2012, "Orographic effects on precipitating clouds",
    *Rev. Geophys.* 50, RG1001, doi:10.1029/2011RG000365. Searched in
    full (author copy).
48. Cannon, D. J., Kirshbaum, D. J. & Gray, S. L. 2014, "A mixed-phase
    bulk orographic precipitation model with embedded convection",
    *Q. J. R. Meteorol. Soc.*, doi:10.1002/qj.2269. In part (section
    2.2, Table 2).
49. Studies 42 ([seasonal energy balance](42-seasonal-energy-balance))
    and 43 ([spatial temperature](43-spatial-temperature)).
50. Not reached: Held & Hou 1980 (*J. Atmos. Sci.* 37, 515); Smith 1979
    (*Adv. Geophys.* 21); Smith & Barstad 2004 (*J. Atmos. Sci.* 61,
    1377, the journal paper); Pierrehumbert 2002
    (*Nature* 419, 191; abstract only) and the 2010 book; Donohoe et al.
    2013 full text; Del Genio & Suozzo 1987; Pendergrass & Hartmann 2014
    (abstract snippet only); Bordoni & Schneider 2008; Caballero et al.
    2008 (through Faulk et al.); Chemke & Kaspi 2017 (through
    Guendelman & Kaspi); Ingersoll 1970 and 1971, Hecht 2002 (Mars
    evaporation); Makarieva et al. 2009; Eltahir & Bras 1996 and
    Trenberth 1999 (recycling); Adler et al. 2003; Kleidon & Renner
    2013; Walker & Schneider 2005 (abstract only); Trenberth & Caron
    2001 (*J. Climate* 14, 3433; no open copy); Jiang & Smith 2003;
    Smith, Barstad & Bonneau 2005 (the journal paper); Crochet et al.
    2007; Barstad & Smith 2005 beyond its abstract (listed below);
    Frei & Schär 1998; Wratt et al. 2000 (through Roe 2005).
51. American Meteorological Society, *Glossary of Meteorology*,
    "Saturation-adiabatic lapse rate" and "moist static energy". The
    closed form of `Γ_m` (section 5), and `h` with the latent heat of
    vaporisation (section 4).

Added 2026-12-01 (W3b PR 2, #869). Read levels as in the study's
notes: reached unless stated.

- Daly, C., Gibson, W. P., Taylor, G. H., Johnson, G. L. & Pasteris, P.
  2002, "A knowledge-based approach to the statistical mapping of
  climate", *Clim. Res.* 22, 99–113. The effective terrain height above
  the lowest height within about 40 km.
- Daly, C. 2002 (written 1998), "Variable influence of terrain on
  precipitation patterns: delineation and use of effective terrain
  height in PRISM", Oregon State University white paper.
- Bookhagen, B. & Strecker, M. R. 2008, "Orographic barriers,
  high-resolution TRMM rainfall, and relief variations along the
  eastern Andes", *Geophys. Res. Lett.* 35, L06403,
  doi:10.1029/2007GL032011.
- Bookhagen, B. & Burbank, D. W. 2006, "Topography, relief, and
  TRMM-derived rainfall variations along the Himalaya", *Geophys. Res.
  Lett.* 33, L08405, doi:10.1029/2006GL026037.
- Anders, A. M., Roe, G. H., Hallet, B., Montgomery, D. R., Finnegan,
  N. J. & Putkonen, J. 2006, "Spatial patterns of precipitation and
  topography in the Himalaya", *GSA Special Paper* 398, 39–53,
  doi:10.1130/2006.2398(03).
- Ding, Z. et al. 2021, "Annual and seasonal precipitation and their
  extremes over the Tibetan Plateau and its surroundings in
  1963–2015", *Atmosphere* 12, 620.
- Garreaud, R. D., Molina, A. & Farias, M. 2010, "Andean uplift, ocean
  cooling and Atacama hyperaridity: a climate modeling perspective",
  *Earth Planet. Sci. Lett.* 292, 39–50.
- Nyssen, J. et al. 2005, "Rainfall erosivity and variability in the
  Northern Ethiopian Highlands", *J. Hydrol.* 311, 172–187.
- Adler, R. F., Gu, G. & Huffman, G. J. 2012, "Estimating
  climatological bias errors for the Global Precipitation Climatology
  Project (GPCP)", *J. Appl. Meteor. Climatol.* 51, 84–99,
  doi:10.1175/JAMC-D-11-052.1 (Tables 1–2).
- Data: GPCP v2.3 monthly long-term mean 1991–2020 and the NOAA OISST
  v2 0.25° land mask, NOAA PSL (downloads.psl.noaa.gov).
- Barstad, I. & Smith, R. B. 2005, "Evaluation of an orographic
  precipitation model", *J. Hydrometeor.* 6, 85–99,
  doi:10.1175/JHM-404.1. Abstract: the cloud delay "constrained … to
  0–1000 s" (§ 12).
- Roe, G. H. & Baker, M. B. 2006, "Microphysical and geometrical
  controls on the pattern of orographic precipitation", *J. Atmos.
  Sci.* 63, 861–880, doi:10.1175/JAS3619.1. In part: the lee rain
  negligible past about 20 km (§ 12).
- Minder et al. 2008 (source 45): Figure 1a and Table III read again
  for § 12, Sequim's distance from the crest.
- Roe 2005, Figure 1b (Wratt et al. 2000's gauges against the distance
  from the crest line), read for § 12.
- Xie, S.-P., Liu, W. T., Liu, Q. & Nonaka, M. 2001, *Science* 292,
  2057–2060, doi:10.1126/science.1059781. Abstract only.
- Kidd, C. & McGregor, G. 2007, *Int. J. Climatol.* 27, 541–553,
  doi:10.1002/joc.1414. Not reached.
- Not reached: Alpert 1986, Frei & Schär 1998, Schaefer et al.
  2013/2015 (through Sauter), Adler et al. 2017 (Surv. Geophys.).
