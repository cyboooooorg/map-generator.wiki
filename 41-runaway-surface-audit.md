# Study: runaway surfaces past the published profiles, audit for issue #775

> Written 2026-11-27, on the user's request ("science debt first"), on
> the branch `fix/climate-runaway-surface` (from `main` 85c92921). Planet
> PR 2d-4 (branch `feat/planet-model-2d-4`, 488712d7) pins the tier-2
> reference planets; seven rocky placements settle as runaway
> greenhouses or steam worlds at 2297 to 10 334 K, and the 40-seed
> census of develop 6489b5a5 has 20 of 55 surfaces above 3000 K, all
> runaways, up to 25 631 K (seed 25 b). Legacy never exceeds 1483 K.
> The user's decision: a full study before any code, then the fix as
> its own pull request. This study stops at the options; the reader's
> account is the paragraph *Runaway surfaces past the published
> profiles (study 41, #775)* of `docs/science/planet-atmospheres.md`.
> The user chose A and B on 2026-11-27 (see Decision); C is #781.

## Purpose and method

1. **Where the temperatures come from** in the code: the runaway
   branch of `crates/system/src/planet/climate`, the balance
   `science::balance::surface_temperature`, the column
   `science::radiation::column`, on the reference planets and seed 25 b.
2. **What bounds a runaway surface** in the literature.
3. **The options**, and the numbers each gives on the same bodies.

Every number below comes from scratch code, none of it committed:

- **The inputs.** A detached worktree of 2d-4 (488712d7) with an
  `eprintln!` behind an environment variable at the end of
  `branches::solve_with`, run as `map-generator system --seed 25`,
  `--seed 6 --host-mass 2.0 --metallicity 0` and `--seed 8 --metallicity
  0 --archetype hot-neptune=2` (the requests of the reference systems 6
  and 8). It dumps each `ClimateInputs` and the settled climate.
- **The balance.** An example binary on `main` calling
  `science::balance::surface_temperature` with the dumped `T_eq`
  (`starlight = σ T_eq⁴`, the albedo already in it), the air's weights
  (`Weights::partial_pressures`), no ozone (no O₂ in these airs), the
  internal heat, an emissivity of 1 and the body's gravity. On the
  inputs rounded to the printed digits it reproduces the pinned
  surfaces within 3 K (8276 against 8274.0, 10 336 against 10 333.8,
  5314 against 5316.6, 3515 against 3517.4, 2296 against 2297.2, 8757
  against 8760.5, 5504 against 5502.6, 25 631 against 25 631.0).
- **The near infrared.** A test module inside
  `science::radiation::shortwave` (for its private `LevelAbsorption`),
  with the tail of `column::radiate` set to zero so that
  `outgoing_longwave` sums the 250 bins of 0-5000 cm⁻¹ only, plus a
  `levels_with_skin` copy of `column::levels`: past 5000 cm⁻¹ it sums
  the bins of `shortwave.bin` (to 14 364 cm⁻¹) on the column's own
  levels, CO₂'s and water's g-points overlapping at random as in the
  longwave, MT_CKD's continua and the CO₂ pairs added, in a
  non-scattering two-stream emission (diffusivity 1.66, layers'
  arithmetic-mean depths, linear Planck means). Past 14 364 cm⁻¹
  (0.7 µm) the light is either closed, or leaves the ground through
  Rayleigh scattering alone, `B(T_s) / (1 + 0.83 τ_R)` in 250 cm⁻¹
  bands to 60 000 cm⁻¹, `τ_R` from `rayleigh::cross_section_cm2` on the
  column's surface gases. The skin is the absorbed light's; the root is
  bisected in `ln T` from `max(T_eq, 400 K)` to 40 000 K.
- **A transparent tail.** The same balance with the tail of `radiate`
  sending out the ground's whole Planck flux past 5000 cm⁻¹: a bound on
  any spectral fix, not physics.

The probes are kept in the session's scratchpad (`runaway/probes`):
`runaway_probe.rs`, `runaway_cases.rs`, `probe_tests.rs` and the
temporary `patch.diff`.

## 1. Where the temperatures come from

### The path

A body in a water runaway that keeps water is not wet
(`ClimateBody::wet` is `!runaway && water > 0`), so
`settle::climate_of` sends it to `science::balance::surface_temperature`:
the root of `ε OLR(T) − absorbed`, the column `Profile::CLIMATE` (dry
adiabat from the surface, water's pseudo-adiabat once saturated, the
stratosphere at the skin of the light absorbed), from the larger of the
grey body and the boiling point of the steam, bracketed upwards by
`bracket_up` to `HOTTEST`, 10⁶ K. The Bond albedo is the derived one
blended to `A_rg` by `steam_share` (`ClimateBody::runaway_albedo`); the
moist plateau only sets `A_rg`. Nothing bounds the surface but the
column's own radiation.

### The bodies

| Planet | `T_eff` (K) | Flux (S⊕) | `T_eq` (K) | H₂O (bar) | CO₂ (bar) | N₂ (bar) | g (m/s²) | Heat (W/m²) | Surface (K) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Reference 6 b | 9134 | 1315 | 1509 | 29.16 | 95.48 | 3.29 | 13.61 | 2.45 | 8274.0 |
| Reference 6 c | 9134 | 713 | 1295 | 207.93 | 1193.84 | 31.02 | 16.65 | 0.68 | 10 333.8 |
| Reference 6 d | 9134 | 382 | 1107 | 8.16 | 76.94 | 0.43 | 8.31 | 0.12 | 5316.6 |
| Reference 6 e | 9134 | 112 | 814 | 4.67 | 56.65 | 2.81 | 8.70 | 0.63 | 3517.4 |
| Reference 6 f | 9134 | 51 | 668 | 4.24 | 3.00 | 0.18 | 4.83 | 0.28 | 2297.2 |
| Reference 8 d | 7272 | 802 | 1333 | 125.53 | 317.27 | 3.85 | 14.17 | 0.22 | 8760.5 |
| Reference 8 e | 7272 | 228 | 974 | 734.55 | 128.71 | 4.90 | 11.33 | 0.25 | 5502.6 |
| Seed 25 b | 11 313 | 23 649 | 3107 | 404.53 | 229.05 | 2.92 | 8.30 | 4.34 | 25 631.0 |

All take the Bond albedo 0.343 (0.347 for 6 e and 6 f): the three hosts
lie above `runaway_flux`'s fit (2600-7200 K, clamped), so they share
`A_rg`. Every one converged.

Three of them, reference 6 c, reference 8 d and seed 25 b, settle hotter
than their star's photosphere with an internal heat of 0.2 to 4.3 W/m².
In a steady state, a body heated by a star's light cannot have any part
hotter than the star: the hottest element would lose heat to every
other one, the star included (the second law). These three are not
physics.

### The column's OLR far up

Pure steam (270 bar, the column holds 70 of it) on 1 g, and seed 25 b's
air, the skin taken from the OLR itself (the example `runaway_probe`):

| Surface (K) | Pure steam OLR (W/m²) | Seed 25 b's air (W/m²) | Seed 25 b, transparent tail (W/m²) | `σT⁴` (W/m²) |
| --- | --- | --- | --- | --- |
| 1500 | 300.5 | 277.3 | 143 462 | 2.871e5 |
| 1640 | 348.1 | 285.1 | 240 175 | 4.102e5 |
| 2000 | 1307 | 419.7 | 670 795 | 9.073e5 |
| 3000 | 11 628 | 2694 | 4.17e6 | 4.593e6 |
| 3510 | 25 379 | 5209 | 8.09e6 | 8.607e6 |
| 5000 | 139 082 | 22 655 | 3.47e7 | 3.544e7 |
| 10 000 | 2.64e6 | 269 628 | 5.65e8 | 5.670e8 |
| 25 000 | 1.06e8 | 4.87e6 | 2.21e10 | 2.215e10 |

Seed 25 b absorbs 5.28e6 W/m²: its air sends that out at 25 600 K,
2 × 10⁻⁴ of its surface's black body. Its 229 bar of CO₂ alone send out
1.25e6 W/m² at 10 000 K.

### The diagnosis: a column used far past its range

The root is found; the column is extrapolated in five ways.

1. **The spectrum stops at 5000 cm⁻¹, and its tail is the last bin.**
   `SPECTRUM_TOP_CM` was chosen for "a black body at 640 K, the hottest
   steam column the legacy climate solved" (0.4 % past it). The tail
   band (`TAIL`) "takes the absorption of the last bin", 4980-5000 cm⁻¹,
   on CO₂'s 2.0 µm band and the wing of water's 1.9 µm band. The share
   of a black body past 5000 cm⁻¹ (Planck's law, derived) is 6.7 % at
   1000 K, 27.3 % at 1500 K, 57.9 % at 2300 K, 73.8 % at 3000 K, 87.8 %
   at 4300 K, 98.6 % at 10 000 K and 99.9 % at 25 000 K: past about
   2000 K the surface's emission is mostly in the tail, and the tail
   copies an absorption band. With the tail transparent instead, the
   eight bodies settle at 1048 to 3171 K (table in section 3).
   Lichtenberg et al. 2021, whose k-tables run over 1-30 000 cm⁻¹ and
   100-4000 K, find their molten planets cooling through water "in
   regions of 4000-6000 cm⁻¹" and through CO₂ "in several distinct
   regions from ≈4000-15000 cm⁻¹"; Boukrouche et al. 2021, whose
   SOCRATES spectrum reaches 40 500 cm⁻¹, find that "at Ts = 2300 K and
   3000 K, the shortwave contribution near the ground becomes dominant,
   overcoming the contribution of the infrared region".
2. **The opacity table ends at 900 K and 100 bar** (`OPACITY.md`,
   Grid): past it the science crate "clamps the temperature, and scales
   `k` as `p`". Its lines are HITRAN2024's, built for the terrestrial
   atmosphere: the hot bands of a 3000 K column are HITEMP's (not
   searched further here).
3. **The steam is capped at 70 bar** (`STEAM_MAX_BAR`, a calibration on
   the end of the moist plateau at 1800 K). Past the plateau it makes a
   thick steam column too clear: 270 bar of pure steam send out
   25 379 W/m² at 3510 K where Selsis et al. 2023's convective column of
   270 bar sends out 10 000 W/m² (their Fig. 1). The CO₂ has no cap
   (1194 bar on reference 6 c).
4. **The profile is imposed.** Selsis et al. 2023 (Methods 2.1): for a
   convective steam column of 270 bar at 2000 K under the Sun, "only
   12, 0.3 and 0.025 Wm⁻² of solar radiation reach a depth of 10 and
   100 and 270 bars", so that "balancing the net radiative flux would
   require an unphysical downward convective flux", which they find
   "systematically observed for Tsurf >700K for Psurf=270 bars".
5. **Smaller ones.** `runaway_flux` clamps the star to 2600-7200 K;
   `steam_cp` holds its 6000 K value above (Shomate's top).

So the surfaces are not a solver defect (no table overrun in the root
search, no unbounded branch), nor the physics as published: they are a
column built for temperate and Venus-like airs, read on airs it was
never built for, with a profile the sources reject past the runaway.

### Legacy

`legacy-final` has the same balance (`surface_temperature_k`), the same
tail and the same 70 bar cap, and no ceiling (`bracket` to 10⁶ K). Its
maximum of 1483 K is its population: of its 35 runaways in the 40-seed
census, none kept water (`kept_kg` = 0, no H₂O in the air); its hottest
runaway greenhouse, 1077 K, holds 474.6 bar of CO₂ and no steam.

## 2. What bounds a runaway surface

### Convective (inverse) profiles

- **Selsis et al. 2023** (Fig. 1): 270 bar of steam on 1 g send out
  274 W/m² at a surface of 1640 K and 10 000 W/m² at 3510 K.
- **Turbet et al. 2020** fit the surface of their convective steam
  profiles (LMD Generic, Leconte et al. 2013's opacities), Eq. 1 and
  Table 1 (v3), valid "for irradiation from ∼1 to 30 S⊕ ..., surface
  gravity from 0.2 to 6 g⊕, and water vapor pressure from 2.7 bar to
  27 kbar, and as far as surface temperature remains between 300 and
  4300 K"; their runs covered "surface temperatures (from 300 to
  4300 K), irradiations (roughly from 1 to 40× ...)". Derived from Eq. 1:
  1627 K for 270 bar on 1 g at 1 S⊕, 2484 K at 10 S⊕, 2942 K at 30 S⊕,
  and 1768 K for 10 bar at 30 S⊕. Table 1's coefficients as read:
  `k₁` to `k₆` 2.688, 1.019, 1.099, 0.4683, 0.7664, 0.4224; `c₁` to
  `c₁₀` 3.401, 0.1501, −0.03146, 0.04702, −0.004911, 0.008519,
  −0.01467, −0.007091, −0.007627, 0.008348 (`k₃` to `k₆` equal Table
  2's `α₃` to `α₆`, which `science::steam` already holds).
- **Boukrouche et al. 2021**: the plateau ends at about 1800 K from
  295 bar of steam up, 1050 K under 10 bar.
- **Nicholls et al. 2024**: the surfaces of their radiative-convective
  model AGNI are "∼2000 K lower than those predicted by JANUS", the
  pseudo-adiabatic model.

No published steam or CO₂ profile reaches 5000 K: Turbet's grid stops
at 4300 K, Lichtenberg et al.'s tables at 4000 K, Boukrouche's runs at
3000 K.

### Radiative-convective profiles

- **Selsis et al. 2023**: a runaway's steam is not convective over most
  of "surface pressure between 0.1 and 270 bars, stellar effective
  temperature between 2600 and 7000 K, OTR between 274 and 10⁵ Wm⁻²
  and internal heat flux between 0 and 1000 Wm⁻²". The convective
  structures "overestimate Tsurf by 400 K (Sun) to 1100 K (T-1) at the
  exit of the runaway greenhouse (OTR=274 Wm⁻²), and by 1500 K (Sun)
  to 2300 K (T-1) for an OTR of 10,000 Wm⁻²" (270 bar). Under solar
  forcing "the runaway phase ends at a surface temperature around
  1250 K", and a 40 % melt (1620 K) "requires Seff >7". Around stars
  under 3000 K "surface magma oceans cannot form by stellar forcing
  alone, whatever the water content".
- **Nicholls et al. 2024**: HD 63433 d (`T_eq` 1040 K at a Bond albedo
  of 0.3, about 400 to 630 bar from H₂- to CO₂-dominated, "with little
  atmospheric H₂O due to its favourable dissolution into the large
  amount of melt") keeps a surface of 2000 to 2200 K (Fig. 3) over a
  permanent magma ocean; its deep layers are radiative and isothermal.
- **Guillot 2010**, the grey irradiated atmosphere averaged over the
  planet (Eq. 49): with no internal heat its deep temperature is
  `T⁴ = (3/4) T_eq⁴ (2/3 + 2/(3γ))`, `γ = κ_v / κ_th`: `T_eq` at `γ` = 1,
  1.53 `T_eq` at 0.1, 2.67 `T_eq` at 0.01 (derived). The deep isotherm
  is hot when the light goes deep before it is absorbed (small `γ`).
  Nicholls et al. find their spectral results "in line with
  expectations from grey analytic solutions".

### The rock

- **Melting.** A mantle's low-pressure solidus and liquidus are 1400 and
  1950 K (Andrault et al. 2018, as Selsis et al. quote them); the model's
  lava starts at 1673 K (`LAVA_TEMPERATURE`, Kite et al. 2016).
- **Water in the melt.** Bower et al. 2019 (abstract): "more H₂O can be
  retained by the interior during the later stages of magma ocean
  crystallisation"; Nicholls et al. 2024 find little H₂O left in the
  air over a melt. The model keeps all of a runaway's water in its air.
- **Rock vapour.** A volatile-free rocky surface's vapour (Na, O₂, O,
  SiO) is ~10⁻⁷ bar at 1500 K and ~10⁻¹ bar at 3000 K (Schaefer &
  Fegley 2009). Forsterite boils at 1 bar near 3300 ± 300 K and silica
  at 3127 K (Davies et al. 2020, § 3.1). The model has no rock vapour.
- **Searched and not found:** a published surface of a runaway or
  steam atmosphere past 100 S⊕, or round a star hotter than 7000 K
  (Selsis's F1 at 7000 K is the hottest); the visible absorption of
  steam at hundreds of bar (Selsis et al.: "the current lack of
  experimental constraints, in particular for H₂O high-pressure
  far-wing opacities, thus becomes a critical issue").

### Upstream

Seed 25 b keeps 404 bar of steam at 23 649 S⊕ round an 11 313 K star.
Kite et al. 2016 (§ 1): a lava planet's melt-coated dayside "is
exposed to intense EUV irradiation, sufficient to remove H₂". Whether
these bodies keep their volatiles is the escape's question, not the
climate's (#685 holds the moist greenhouse's loss).

## 3. The options and their numbers

All in K, on the rounded inputs of the table of section 1.

| Planet | Now | A: at most the star | B: near infrared, past 0.7 µm closed | B: near infrared, past 0.7 µm Rayleigh only | Transparent tail (bound) | D: at most 3300 K | Turbet Eq. 1, pure steam, at 30 S⊕ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Reference 6 b | 8274 | 8274 | 4518 | 3495 | 1701 | 3300 | 2039 |
| Reference 6 c | 10 334 | 9134 | 5243 | 4306 | 1526 | 3300 | 2719 |
| Reference 6 d | 5317 | 5317 | 3266 | 2879 | 1378 | 3300 | 1735 |
| Reference 6 e | 3517 | 3517 | 2525 | 2347 | 1158 | 3300 | 1578 |
| Reference 6 f | 2297 | 2297 | 2099 | 1951 | 1048 | 2297 | 1634 |
| Reference 8 d | 8761 | 7272 | 4977 | 3797 | 1556 | 3300 | 2553 |
| Reference 8 e | 5503 | 5503 | 4035 | 3016 | 1277 | 3300 | 3378 |
| Seed 25 b | 25 631 | 11 313 | 10 871 | 8125 | 3171 | 3300 | 3151 |

What the near infrared carries at the balance (W/m², bins 0-5000 cm⁻¹ /
shortwave table's bins past 5000 cm⁻¹), past 0.7 µm closed: reference 6 b
125 944 / 168 073; 6 c 72 932 / 86 543; 6 d 42 784 / 42 370; 6 e
14 222 / 10 674; 6 f 8946 / 2345; 8 d 82 573 / 96 460; 8 e 28 594 /
22 439; seed 25 b 910 748 / 4 373 426.

On pure steam (270 bar, 70 in the column, 1 g, the skin of 10⁴ W/m²),
the same probe: at 3510 K the bins send out 21 289 W/m² and the
table's near infrared 13 042, against Selsis et al.'s 10 000 W/m² in
all; with Rayleigh-only visible the total is 218 334 W/m². The visible
past 0.7 µm is where the numbers are least known.

### A. The second law as a guard

No surface above its hottest star's effective temperature, a
`Definition:`. It removes the three impossible values only; reference 8
d at 7272 K and seed 25 b at 11 313 K remain far past every source.

### B. Open the near infrared

Sum the column past 5000 cm⁻¹ on `shortwave.bin`'s 147 bins (2000 to
14 364 cm⁻¹; those past 5000 cm⁻¹), the same HITRAN2024 lines of water
and CO₂, MT_CKD 4.3's continua and the CO₂–CO₂ pairs, in the longwave's
emission; past 0.7 µm, Rayleigh scattering (`rayleigh.rs`). All sourced
and in the crate. It roughly halves the hottest surfaces and leaves
them at about 1950 to 10 900 K; the visible's treatment moves them by up
to 2750 K. What stays: the table's 900 K top (HITEMP for hot lines),
the 70 bar cap of the steam, the imposed profile; MT_CKD's water
continuum past 5000 cm⁻¹ is in its file (`absco-ref_wv-mt-ckd.nc`,
binned into `shortwave.bin` but not past 14 364 cm⁻¹). Cost: each
runaway solve sums the shortwave table's levels too.

### C. A radiative-convective column for runaways

The profile the sources use: each level in balance between its
infrared, the light it absorbs (the shortwave column already computes
it level by level) and convection only where the radiative lapse rate
exceeds the adiabat (Selsis et al. 2023; Nicholls et al. 2024), with
Guillot 2010 as its grey check; then the melt's water (Bower et al.
2019) where the surface is lava. Expected some 1000 to 2000 K under the
convective column at the fluxes the sources cover; not computed, since
it is a project of its own, near track T11's (#757) column work (study
40 built an RCE probe of Earth's stratosphere). It needs B's windows:
"radiative-convective profiles are sensitive to opacities" (Selsis et
al.).

### D. A ceiling at the end of the sources' range

Hold the surface at the rock's 1-bar boiling point, 3300 K (Davies et
al. 2020), or at Turbet et al.'s 4300 K, with a code in the cause tree.
A calibration: the balance is then not met, and no source sets the
ceiling (forsterite's boiling point at 1 bar is not the boiling point
under hundreds of bar of steam and CO₂).

### E. Upstream

The volatiles these bodies keep at hundreds to tens of thousands of S⊕
(escape, #685): out of the climate's scope.

## Summary

- The temperatures come from one balance on a column used past its
  range: a tail that closes the near infrared and the visible with
  CO₂'s 2.0 µm band, a table that stops at 900 K and 100 bar, a steam
  cap fitted on the plateau, and a convective profile the sources
  reject past the runaway.
- Three surfaces (reference 6 c, reference 8 d, seed 25 b) are hotter
  than their star.
- The published surfaces stop at about 4300 K (convective) and 2200 K
  (radiative-convective, at `T_eq` ≈ 1000 K); none exists past 100 S⊕
  or round a star over 7000 K.
- Legacy has the same column and no ceiling; its runaways kept no water.

## Recommendation

A and B in the fix of #775 (B's visible through Rayleigh scattering,
the variant nearer the sources' radiative-convective surfaces), with
the surfaces past 4300 K, outside every published profile, marked by a
code in the cause tree; C as a track of its own (with the melt's
water); E for the escape's owner. The tier-2 pins of the seven
placements move by up to 6000 K under A and B: the fix updates them
with a before-and-after table. The user decides.

## Decision (2026-11-27)

The user chose A and B, B's visible through Rayleigh scattering, with a
code in the cause tree for the surfaces past 4300 K; C became
issue #781, and E (the volatiles' retention) a comment on #685. Built on
`fix/climate-runaway-surface` (after `main` 568ebfc1):

- **B.** The longwave column's tail no longer copies its last bin
  (`science::radiation::column`, module `beyond`): from 5000 to
  14 364 cm⁻¹ the column emits and absorbs on `shortwave.bin`'s bins
  (CO₂'s and water's lines, random overlap, MT_CKD 4.3's continua and
  the CO₂–CO₂ pairs, log-mean depths, no scattering); past 0.7 µm each
  of the star's 93 bands lets the ground's Planck flux out through
  `1/(1 + 0.83 τ_R)`, `τ_R = τ_R(550) (550/λ)⁴` (the conservative
  two-stream layer of Meador & Weaver 1980), the light past 0.2 µm with
  the bluest band's. The parts split the black body exactly; water
  clouds cover the tail as they cover the bins (a grey layer at their
  top). The 900 K and 100 bar top of both tables stays, and so do the
  70 bar steam cap and the imposed profile.
- **A.** `science::balance::second_law_ceiling` (a `Definition:`): the
  surface search stops at the effective temperature of the hottest star
  that lights the body. It holds for the starlight alone; it holds in
  the model because the internal heat (0.2 to 4.3 W/m² on these bodies)
  is tiny against the light absorbed (10³ to 10⁶ W/m²): a strongly
  tidally heated body under a cool star would be clipped.
- **The code** `planet.climate.past-published-profiles`, from the
  surface temperature, true past `science::steam::PUBLISHED_SURFACE_TOP`
  (Turbet et al. 2020's 4300 K, `Source:`).

The eight bodies under the built column (this study's probe on 2d-4's
inputs, its albedo held, K):

| Planet | 2d-4 | B, as built | A and B |
| --- | --- | --- | --- |
| Reference 6 b | 8274.0 | 3560.5 | 3560.5 |
| Reference 6 c | 10 333.8 | 4376.8 | 4376.8 |
| Reference 6 d | 5316.6 | 2927.8 | 2927.8 |
| Reference 6 e | 3517.4 | 2383.6 | 2383.6 |
| Reference 6 f | 2297.2 | 1972.8 | 1972.8 |
| Reference 8 d | 8760.5 | 3873.4 | 3873.4 |
| Reference 8 e | 5502.6 | 3113.7 | 3113.7 |
| Seed 25 b | 25 631.0 | 7935.6 | 7935.6 |

B alone brings every surface under its star; A binds none of these and
stays as the guard. Reference 6 c and seed 25 b lie past 4300 K and
carry the code. The built numbers sit 22 to 98 K above the probe's
Rayleigh column of section 3 and seed 25 b 189 K under it (the probe's
near infrared was clear-sky with arithmetic-mean depths). On the
solver's reference planets only Venus moves, 579.58 to 579.28 K.

Validation in tier 1: a transparent air sends out past 2 µm the black
body's share of Incropera et al. 2007's Table 12.1 (within 5e-5) and
`σT⁴` in all; past 0.7 µm 10 bar of N₂ lets the ground's light out by
the conservative two-stream transmission; under 260 bar of steam at
2300 and 3000 K the ground's own light that reaches space past 2 µm is
6.13e3 and 6.45e4 W/m² (6.26e3 and 6.73e4 with the air's) against
Boukrouche et al. 2021's escaping surface light (`SCFF`, 3.8e4 and
3.3e5 W/m², § 4.2 and Appendix A), within a calibrated decade, where
the copied tail sent 1.5 and 53 W/m² in all; a 3000 K star holds a
runaway's balance at 3000 K. When the ceiling binds the balance is
unmet and no node says so yet (#782). In the near infrared the k-table's
lines are read at 900 K at most, while MT_CKD's continua take the
level's own temperature, extrapolated.

## Correction (2026-12-06): the steam window and Boukrouche's surface light

Found while building #955 (the shortwave table reaches 0.6 µm instead of
0.7 µm, on 9 g-points, and takes O₂, CH₄ and ozone's lines). The
validation above compared the ground's light under steam with
Boukrouche et al. 2021's surface contribution (`SCFF`) within a
calibrated decade. That reference does not hold, and the window it
asked for is closed by the line lists.

- **What moved.** With water's lines from 0.6 µm, the 70 bar steam
  column over a 2300 K ground lets 1.22e3 W/m² of the ground's light out
  past 2 µm (6.13e3 before), 1.85e4 W/m² at 3000 K (6.45e4 before): 0.13 %
  and 0.54 % of the ground's black-body flux past 2 µm (9.19e5 and
  3.39e6 W/m²). The test's floor, a tenth of `SCFF`, asks for 3.8e3 and
  3.3e4 W/m².
- **`SCFF` is not a measure of the ground's light.** It is
  `I⁺(0) e^−τ∞` (their eq. 10, Appendix A) through one grey band from
  0.25 to 0.8 µm (Table 1), whose opacity, the mean of the band's
  Rosseland and Planck means of POKAZATEL, Table 2 scales by 4.6e-2
  (10 bar) and 4.23e-3 (260 bar) so that the band-grey model matches
  SOCRATES' outgoing radiation, not any surface flux. At 10 bar their
  `SCFF` (1.5e5 and 1.4e6 W/m² at 2300 and 3000 K, § 4.2) is 2.1 times
  the ground's whole black-body flux in that band (7.02e4 and
  6.44e5 W/m², this correction's integral): one grey band cannot hold an
  open blue beside a closed red. The test also set a 70 bar column (the
  `STEAM_MAX_BAR` cap) against their 260 bar values.
- **The line-by-line literature closes the window.** Goldblatt et al.
  2013 (line by line, HITEMP2010 from 0 to 30 000 cm⁻¹): past a surface
  of about 1600 K "No surface radiation escapes directly to space"; they
  add that the water continuum has "no measurements in the visible
  region". Lichtenberg et al. 2021 (SOCRATES, 260 bar of steam): the
  outgoing radiation holds at 282.5 W/m² from about 300 to 2000 K, while
  the ground at 2000 K emits 1.79e4 W/m² from 0.25 to 0.8 µm (this
  correction's integral): at most about 1.6 % of it gets out.
- **Hot water closes it further.** ExoMol POKAZATEL's cross-sections
  (Polyansky et al. 2018, zero pressure, 1 cm⁻¹ bins, ExoMol's
  cross-section service) in 0.6-0.7 µm: the band's means grow 3 to 7
  times from 900 to 2300 K (0.667-0.69 µm: 3.5e-26 to 2.5e-25
  cm²/molecule), its weakest bin 18 times (2.9e-27 to 5.2e-26); 70 bar
  of steam holds 2.39e27 molecules/cm², an optical depth of at least
  11.5 at 900 K's cross-sections. HITRAN2024's lines lack these hot
  bands, and `shortwave.bin` reads them at 900 K at most and holds no
  water lines below 0.6 µm (the 0.59 and 0.54 µm bands): through
  POKAZATEL at 2300 K (an isothermal column, absorption only, no
  pressure broadening: an upper bound) 4.5 W/m² would get out at 2300 K
  and 155 W/m² at 3000 K. The column lets out more, not less; that
  stays with #781.
- **MT_CKD 4.3's self continuum** in the visible (1.5e-29 at
  14 000 cm⁻¹, 1.0e-31 at 15 000, 6.4e-32 cm²/molecule at 16 000, 296 K,
  falling with temperature) gives an optical depth well under 1 at
  70 bar: it does not matter here.

**The test's new bound.** The test
`a_hot_steam_column_keeps_its_surface_light_in_past_2_um` (renamed from
`a_hot_steam_column_lets_its_surface_out_past_2_um`) keeps its two
grounds and becomes an upper bound: the ground's light that reaches
space past 2 µm stays under 1 % of the ground's black body past 2 µm.
Calibration, and a loose one: a guard against the window reopening,
not a fit to the literature. It catches the old open window at 3000 K
(1.9 %), not at 2300 K (0.67 %). The literature lets out far less:
Goldblatt et al. none past about 1600 K; Lichtenberg et al.'s whole
outgoing light, 282.5 W/m² at 2000 K under 260 bar, is about 0.065 %
of the ground's black body past 2 µm (`F(0→4000 µm K)` = 0.4809 of
`σT⁴`). The column lets out more than that (1.22e3 W/m² at 2300 K),
for want of water's hot lines and of its lines below 0.6 µm (#781); the
bound tightens when #781 lands. No published transmission of a 70 bar
column exists (searched: Boukrouche et al. 2021, Goldblatt et al. 2013,
Lichtenberg et al. 2021, Selsis et al. 2023, Nicholls et al. 2024). The
mechanism the old floor guarded (the column's tail summed on the
shortwave table, not copied) stays tested by the transparent air's
black-body share (above).

(This paragraph corrected on 2026-12-06, before the pull request: it
first said the 1 % lies under Lichtenberg et al.'s 1.6 %, a share of
the ground's light from 0.25 to 0.8 µm only, not of the test's
denominator.)

## Sources

- Andrault, D. et al. 2018, *Nature Geosci.* 11, 139,
  doi:10.1038/s41561-017-0053-9 (as Selsis et al. 2023 quote it; not
  read).
- Boukrouche, R., Lichtenberg, T., Pierrehumbert, R. T. 2021, *ApJ* 919,
  130, doi:10.3847/1538-4357/ac1345, arXiv:2107.14150 (§ 2-3, § 4.2 and
  Appendix A read).
- Bower, D. J. et al. 2019, *A&A* 631, A103,
  doi:10.1051/0004-6361/201935710, arXiv:1904.08300 (abstract read).
- Davies, E. J. et al. 2020, *J. Geophys. Res. Planets* 125,
  e2019JE006227, doi:10.1029/2019JE006227, arXiv:2002.00998 (§ 3.1
  read).
- Goldblatt, C., Robinson, T. D., Zahnle, K. J., Crisp, D. 2013,
  *Nature Geosci.* 6, 661, doi:10.1038/ngeo1892 (accepted manuscript,
  the radiation limit and the solar calculations read).
- Guillot, T. 2010, *A&A* 520, A27, doi:10.1051/0004-6361/200913396,
  arXiv:1006.4702 (§ 2, Eqs. 27, 29 and 49 read).
- Incropera, F. P., DeWitt, D. P., Bergman, T. L., Lavine, A. S. 2007,
  *Fundamentals of Heat and Mass Transfer*, 6th ed., Wiley, Table 12.1.
- Kite, E. S., Fegley, B., Schaefer, L., Gaidos, E. 2016, *ApJ* 828, 80,
  doi:10.3847/0004-637X/828/2/80, arXiv:1606.06740 (abstract and § 1
  read).
- Lichtenberg, T. et al. 2021, *J. Geophys. Res. Planets* 126,
  e2020JE006711, doi:10.1029/2020JE006711, arXiv:2101.10991 (§ 2-3
  read).
- Meador, W. E., Weaver, W. R. 1980, *J. Atmos. Sci.* 37, 630,
  doi:10.1175/1520-0469(1980)037<0630:TSATRT>2.0.CO;2.
- Nicholls, H., Pierrehumbert, R. T., Lichtenberg, T., Soucasse, L.,
  Smeets, S. 2024, *MNRAS* 536, 2957, doi:10.1093/mnras/stae2772,
  arXiv:2412.11987 (§ 3 read).
- Polyansky, O. L., Kyuberis, A. A., Zobov, N. F., Tennyson, J.,
  Yurchenko, S. N., Lodi, L. 2018, *MNRAS* 480, 2597,
  doi:10.1093/mnras/sty1877 (POKAZATEL; cross-sections at 296, 900,
  1500, 2300 and 3000 K from ExoMol's cross-section service, 5000 to
  25 000 cm⁻¹, 1 cm⁻¹ bins, used).
- Schaefer, L., Fegley, B. 2009, *ApJ* 703, L113,
  doi:10.1088/0004-637X/703/2/L113, arXiv:0906.1204 (read).
- Selsis, F., Leconte, J., Turbet, M., Chaverot, G., Bolmont, E. 2023,
  *Nature* 620, 287, doi:10.1038/s41586-023-06258-3, arXiv:2311.08444
  (read in full).
- Turbet, M. et al. 2020, *A&A* 638, A41,
  doi:10.1051/0004-6361/201937151, arXiv:1911.08878v3 (§ 2 and Table 1
  read).
