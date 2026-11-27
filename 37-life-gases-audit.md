# Study: the methane and N₂O that life makes, audit for issue #719

> Written 2026-11-26 for issue #719 (branch `docs/science-life-gases`,
> track #602, after study 36). Study 36 (#703) found that the model's
> Earth holds no methane and no N₂O, so the lines it adds to the column
> change nothing on the reference Earth until a law makes them; the user
> chose a study first, never an imposed value (2026-11-25). This study
> reads the literature on the steady state of biogenic CH₄ and N₂O
> against the host star, oxygen and the stage of life. The reader's
> article is `docs/science/life-gases.md` (*How much methane and nitrous
> oxide does life keep in the air?*). No code.

## Purpose and method

Four questions, from the brief of issue #719:

1. **Earth's pre-industrial CH₄ and N₂O** and their budgets: surface
   fluxes, lifetimes, sinks.
2. **How the steady state scales** with the host's ultraviolet and with
   O₂ at the same fluxes, and with the stage of the biosphere.
3. **Which inputs the app has**, which law or calibration could give
   the abundance from them, what is missing, what must be calibrated.
4. **The effect on Earth's longwave** once study 36's methane lines
   land, and on the CERES test of PR #711.

The project's rule applies: no value from memory, nothing fitted on the
code's output. "Derived" marks a number computed here from read values;
"estimated" one carried from study 36's derived values. No probe was
run.

What "reached" means, per source (SHA-256, first and last eight hex
digits):

- **Read, full text:** Segura et al. 2005 (arXiv:astro-ph/0510224,
  `7bd7519c…18462fa0`); Catling & Zahnle 2020 (PMC7043912 XML,
  `91108e61…67ac5ec3`); Olson, Reinhard & Lyons 2016 with its supporting
  text (PMC5068276 page, `f7d66937…465dce44`); Prather, Holmes & Hsu 2012
  (eScholarship copy, `39b7b69a…fe6914d5`; its supplement not reached:
  its Table A2 fill factors as the review of this study read them).
- **Read, the sections used:** IPCC AR6 WG1 chapters 2 (§2.2.3.2.2 and §2.2.3.2.3,
  `1ed0ebc9…7b61710c`), 5 (§5.2.2-5.2.3, Tables 5.2-5.3,
  `0ba0d477…a09d4131`) and 6 (§6.3.1, Table 6.2, `0602a68d…22c59f6e`);
  Rugheimer et al. 2013 (arXiv:1212.2638, §2.4, §3, Table 2,
  `f6d06a10…db22dc5b`); Rugheimer et al. 2015a (arXiv:1506.07202, §2.3,
  Tables 1 and 3, `0280e4dc…11ad936c`); Rugheimer & Kaltenegger 2018
  (arXiv:1712.10027, §2-3, Tables 1-2, `6a533792…47ec81fc`); Schwieterman
  et al. 2022 (arXiv:2210.01669, abstract, model and results,
  `36bbcca2…21056b5a`); Schwieterman et al. 2018 (arXiv:1705.05791,
  §4.2.3-4.2.4, `2e2f8c42…6cdd4ef2`); Saunois et al. 2020 (ESSD, §1,
  §3.3.5, `1e3c0487…5d48726b`); Tian et al. 2024 (ESSD, abstract,
  natural soils, lifetime trend, `9ef4a22f…db57b96c`); Ozaki et al. 2019
  (PMC6616575, `e95d1e11…c4b44ef8`: no methane abundance in it).
- **As quoted:** Prather et al. 2015 (N₂O lifetime, through AR6); Tian
  et al. 2020 (through AR6 Table 5.3); Kharecha et al. 2005, Catling et
  al. 2001 and Ozaki et al. 2018 (through Catling & Zahnle 2020); Segura
  et al. 2003 (its fluxes, through Segura et al. 2005); Goldblatt et al.
  2006's methane oxidation fit (through Olson et al. 2016); Buick 2007
  and Roberson et al. 2011 (through Schwieterman et al. 2018); Prather
  et al. 2023 (through Tian et al. 2024); Wong et al. 2017 (through
  Schwieterman et al. 2022); Etminan et al. 2016 (Table 1, as study 36
  read it).
- **Not reached:** Segura et al. 2003, Kharecha et al. 2005, Goldblatt
  et al. 2006, Claire et al. 2006, Gregory et al. 2021, Daines & Lenton
  2016, Prather et al. 2015 (publishers' copies only, refused);
  Rugheimer et al. 2015b (downloaded, not read: Rugheimer & Kaltenegger
  2018 correct its Proterozoic fluxes).

## Diagnosis

Code read on `main` (4caeb4f2) and on planet PR 2d-4
(`feat/planet-model-2d-4`, not merged):

- **No biogenic gas.** `science::life::oxygenate` gives a `Modern` air
  O₂ at `O2_PER_N2` (0.306) of its N₂ by weight and sets its CH₄ to zero;
  an `Oxidising` air loses its CH₄ and keeps no O₂ (#717); `Anoxic` and
  `Lifeless` airs pass through. Its doc calls the zero a `Definition:`
  of the model's scope: "OH destroys it within about nine years in an
  oxygenated air, and the model has no flux that would keep its steady
  state". `system::planet::life::oxygenated` records
  `planet.life.air.ch4` from the life node alone.
- **No N₂O.** `PartialPressures` holds N₂, CO₂, H₂O, CH₄, NH₃, SO₂, O₂
  and Ar; `timeline::Gas` has no N₂O (#737).
- **A grey methane stand-in.** On `main`, `radiation::methane` (Titan's
  pairs, `CH4_OPACITY` 15.1, a calibration) absorbs in any air holding
  methane. Study 36's first pull request (not merged) replaces it by
  the N₂-CH₄ and CH₄-CH₄ pairs; methane's lines pull request, which this
  law joins, must not count methane twice.
- **Abiotic methane gated at 150 K.** `photochemistry::METHANE_SURVIVES`
  (a calibration, Titan 82 K to Mars 207 K) removes outgassed methane
  from any body whose equilibrium temperature is 150 K or more, whatever
  its O₂; `methane_left` destroys the rest by Lyman α photolysis.
- **What a law can read:** the stage, the O₂ (none or `O2_PER_N2`), each
  star's effective temperature, its photospheric spectrum from 0.2 µm
  (`stellar-spectra.tsv`, PHOENIX, no chromosphere), its Lyman α history
  (`xuv::History`), its metallicity, the planet's gravity and surface
  pressure. Nothing gives a biosphere's productivity, its land or its
  wetlands.

## Findings

### 1. Earth's pre-industrial CH₄ and N₂O

| Quantity | CH₄ | N₂O | Source |
| --- | --- | --- | --- |
| Abundance, 1750 (ice cores, global mean) | 729.2 ± 9.4 ppb | 270.1 ± 6.0 ppb | AR6 WG1 §2.2.3.2.2 and §2.2.3.2.3 |
| Abundance, 1850 | 807.6 ± 13.8 ppb | 272.1 ± 5.7 ppb | same |
| Range 0-1850 CE | 625 to 807 ppb | multi-centennial 5-10 ppb | same |
| Abundance, 2019 | 1866.3 ± 3.3 ppb | 332.1 ± 0.4 ppb | same |
| Abundance, 1750, tropospheric mean (old scale) | 700 ± 25 ppb | 270 ± 7 ppb | Prather et al. 2012, Table 1 |
| Lifetime, 1750 | 9.5 ± 1.3 yr | 142 ± 14 yr | same |
| Natural emissions, 1750 | 202 ± 28 Tg CH₄/yr | 9.1 ± 1.0 Tg N/yr | same |
| Lifetime, today | 9.1 ± 0.9 yr (chemistry 9.7 ± 1.1, soils 135 ± 44) | 116 ± 9 yr (Prather et al. 2015) | AR6 WG1 Table 6.2, §5.2.3.1 |
| Burden per ppb | 2.75 Tg CH₄ | 4.79 Tg N | Prather et al. 2012, as AR6 Table 6.2 and Tian et al. 2024 cite it |
| Fill factor (burden over a column uniformly at the tropospheric mean) | 0.971 | 0.969 | Prather et al. 2012, supplement Table A2, as the review read it |
| Natural sources today | 215 (183-248) top-down, 371 (245-488) bottom-up Tg/yr, wetlands 180 / 149 | 9.7 (8.0-12.0) Tg N/yr: soils 5.6, ocean 3.4, rivers 0.3, chemistry 0.4 | AR6 WG1 Tables 5.2, 5.3 |
| Natural soils, model baseline | | 6.4 (3.9-8.6) Tg N/yr, the 2010-2019 mean of runs with pre-industrial (1850) land cover; all natural sources 11.8 (7.3-15.9) | Tian et al. 2024 |
| Sinks | troposphere OH 90 %, soils 5 %, stratosphere (OH, O(¹D), Cl) 5 % | stratospheric photolysis and O(¹D), 13.1 (12.4-13.6) Tg N/yr | AR6 WG1 §5.2.2, §5.2.3.1 |
| Methane feedback factor | f = 1.30 ± 0.07 (perturbation lifetime 11.8 ± 1.8 yr) | small, negative | AR6 WG1 §6.3.1, §5.2.3.1 |

The steady state: burden = flux × lifetime. Derived checks: 729.2 ×
2.75 / 9.5 = 211 Tg/yr; 270.1 × 4.79 / 9.7 Tg N/yr gives a lifetime of
133 years against AR6's natural sources, inside Prather et al.'s
142 ± 14 and above today's 116 ± 9.

### 2. The steady state against the star, O₂ and the stage

**The star.** Every published grid holds Earth's fluxes and moves the
planet to another host at the same total light, in one family of 1-D
codes (Kasting's photochemistry: EXO-P, EXO-Prime, Atmos):

| Source | Hosts | CH₄ at Earth's flux | N₂O at Earth's flux |
| --- | --- | --- | --- |
| Segura et al. 2005 | Sun, AD Leo, GJ 643, three model M dwarfs | > 300 ppm (active M), "nearly a factor of 200"; runaway (no steady state) for quiescent ones, fixed at 500 ppm | ×3, about 1 ppm (active M) |
| Rugheimer et al. 2013 | F0V-K7V | rises as the host cools (Fig. 7 only) | flat below 20 km (Fig. 7 only) |
| Rugheimer et al. 2015a, Table 3 | M0-M9 active and inactive, six MUSCLES stars | 330-910 ppm (active M0-M4), 490-650 (inactive M0-M2), then fixed at 1000 ppm; MUSCLES 330-3400 ppm | 0.70-3.5 ppm (active), 34 ppm to a 1.5 % cap (inactive) |
| Rugheimer & Kaltenegger 2018, Table 2 | F0V, F7V, Sun, G8V, K2V, K7V, M1V, M3V, M8V | 3.58, 2.46, 1.73, 420, 453, 125, 371, 145, 1000 (fixed) ppm | 0.163, 0.298, 0.303, 0.308, 0.310, 0.840, 0.704, 0.818, 3.09 ppm |
| Schwieterman et al. 2022 | F4V, Sun, K2V, K6V, M0V-M8V, N₂O 0.01-100 Tmol/yr, O₂ 1-100 % | (CH₄ flux fixed) | Earth's 0.4 Tmol/yr: about 330 ppb (Sun), about 3 ppm (HD 85512, K2-3); 10-100 Tmol/yr: 5-50 ppm (Sun), 90-1600 ppm (late K) |

Mechanism (Segura et al. 2005; Schwieterman et al. 2022): methane's
sink is OH from O₃ + hν (λ < 310 nm) → O(¹D) and O(¹D) + H₂O; cool
hosts send little 200-300 nm light, so OH falls "by a factor of 10⁵"
(the paper's about 1 against 10⁶ cm⁻³ make 10⁶) and methane lasts about
200 years. Methane itself consumes OH, so below some
ultraviolet no steady state exists ("methane runaway"). N₂O is lost
mostly to photolysis below 220 nm, which O₂ shields, and second to
O(¹D) around F and G hosts; late K dwarfs give the least loss; around M
dwarfs the far-ultraviolet continuum, not Lyman α, sets it.

**O₂ and the stage.**

| Stage | CH₄ | N₂O | Source |
| --- | --- | --- | --- |
| Archean, no O₂ | 10² to 10⁴ times today's; > 20 ppm (S-MIF); > about 5000 ppm near 3.5 Ga (xenon, preliminary); 10³-10⁴ ppm warm 10-15 K; haze past CH₄:CO₂ ≈ 0.1 | "a few ppbv" (lightning) | Catling & Zahnle 2020 |
| Proterozoic, O₂ 10⁻⁵ to 10⁻¹ of today's | < about 10 ppm (sulfate-driven oxidation in the sea); 2.5-37.4 ppm in sensitivity runs; > 100 ppm only at O₂ 1-10 % and sulfate ≪ 1 mM; from 0.1 to 1 % O₂ the flux falls by more than 20 % and methane rises by more than 200 % | (not modelled) | Olson et al. 2016 |
| 2.0 Ga (1 % O₂), 0.8 Ga (10 %) | 1650, 415 ppm (Sun) | 8.4, 92 ppb (Sun) | Rugheimer & Kaltenegger 2018 |
| Modern | as § 1 | as § 1 | |
| No life (a false positive): Wong et al. 2017's largest lightning NOₓ, 6.5e8 cm⁻² s⁻¹ (about 0.2 Tmol/yr), all as N₂O | | 1 to 100 ppb, every host, even at 1 % O₂; less without O₂ | Schwieterman et al. 2022 |

### 3. Inputs, options and what must be calibrated

The options, with what each rests on:

| Option | Law | Earth (Sun) | Other hosts | Gaps |
| --- | --- | --- | --- | --- |
| 1. Status quo | none | 0 | 0 | Earth misses 2.0-2.8 W/m² |
| 2. Earth's abundance × host ratio | x = 729.2 ppb (270.1) × R(T) | measured by construction | R from one grid | the abundance is imposed on every planet, whatever its gravity |
| 3. Flux × lifetime (recommended) | p = Φ_A τ g by weight; Φ_A Earth's 1750 natural flux per m², τ Earth's 1750 lifetime × R(T) | 673 ppb CH₄, 259 ppb N₂O in the app's air (column means, derived) | R from one family of runs (calibration 1) | flux of another biosphere |
| 4. Option 3 + feedback | burden ∝ Φ^1.30 (derived from f) | same | same | needs a flux other than Earth's |
| 5. τ from the app's 200-310 nm light | fit R to the photospheric spectra | same | fitted | no published law; grids used observed spectra with chromospheres |

Derived for option 3, as the code will compute it: 202 Tg/yr over
5.112e14 m² (4π R², R = `EARTH_EQUATORIAL_RADIUS`) is 1.25e-11 kg m⁻²
s⁻¹; × 9.5 yr × 9.798 m/s² (`EARTH_MASS_PARAMETER` over R²) = 3.68e-7
bar by weight, 673 ppb in the app's reference air (0.746 bar N₂,
0.228 O₂, 0.01294 Ar). N₂O: 9.1 Tg N/yr × 142 yr gives 3.89e-7 bar,
259 ppb. These are column means. Prather et al.'s 700 ± 25 and 270 ± 7
are tropospheric means; like for like, times their fill factors,
680 ± 24 and 262 ± 7 ppb (derived): the law is inside both.

Which mean the uniform column should hold (the column's 673, the
troposphere's 693, the surface's 729 ppb) was not tested radiatively.
The future tier-1 test compares the law's column mean with Prather et
al.'s tropospheric mean times its fill factor (680 ± 24, 262 ± 7 ppb):
the same source as the flux and the lifetime, so a check of units and of
the fill factor; AR6's 729.2 ppb is a surface value on a corrected
scale.

By stage (recommended): `Modern` option 3; `Oxidising` zero as now
(the app's O₂ is none, #717; the literature differs by 100);
`Anoxic` unchanged pending its own study; `Lifeless` none.

### 4. Effect on Earth

Derived from study 36's clear-sky removals (CH₄ 0.84 to 1.26 W/m²,
N₂O 1.28 to 1.68, for RFMIP's 808 and 273 ppb), rescaled to the law's
673 and 259 ppb with Etminan et al. 2016's square-root term alone
(0.043 (√808 − √673) = 0.107 W/m², 0.117 (√273 − √259) = 0.049; overlap
and mean-abundance terms left out); all-sky at the N₂ pairs' 0.83
ratio; 2.0 W/m²/K from study 32; on the 285.82 K of the reference Earth
at 280 ppm:

| Change | Clear-sky OLR | All-sky OLR | Settled temperature | Kind |
| --- | --- | --- | --- | --- |
| CH₄ law + methane's lines (673 ppb) | −0.73 to −1.15 W/m² | −0.61 to −0.96 | +0.30 to +0.48 K | derived |
| N₂O law + N₂O's lines (259 ppb) | −1.23 to −1.63 | −1.02 to −1.35 | +0.51 to +0.68 K | derived |
| Both | a little under −1.96 to −2.78 (overlap) | a little under −1.63 to −2.31 | about +0.8 to +1.15 K | derived |
| CH₄'s sunlight | | | under 0.0005 of Bond albedo | estimated (study 36) |

With the thermostat on (the reference Earth's 906 ppm), the warming
becomes less CO₂ rather than a warmer Earth; not measured.

**The CERES test of PR #711** (merged 2026-11-25,
`earths_clear_sky_column_is_ceres_like_for_like`) runs on a fixed test
air, `EARTH_MEASURED_AIR`, and adds back what the column lacks
(`MINOR_GASES_W_M2`, methane's 1.5 W/m² of it). It reads no law, so
this law does not move it. When methane's lines land, the test air can
carry the measured methane of CERES's years (2005-2015, a test input)
and the term drops methane's 1.5 W/m², as study 36 laid out; feeding the
law's pre-industrial value into a present-day test would be wrong.

## Summary

| Item | Value or law | Tag | Source |
| --- | --- | --- | --- |
| CH₄ natural flux, 1750 | 202 ± 28 Tg/yr | `Source:` | Prather et al. 2012, Table 1 |
| CH₄ lifetime, 1750 | 9.5 ± 1.3 yr | `Source:` | same |
| N₂O natural flux, 1750 | 9.1 ± 1.0 Tg N/yr | `Source:` | same |
| N₂O lifetime, 1750 | 142 ± 14 yr | `Source:` | same |
| Earth's surface area, to make the flux per m² | 4π R², R the app's nominal 6378.1 km (5.112e14 m²; the mean 6371 km gives 5.10e14, 0.2 % less) | `Definition:` | IAU 2015 B3, `EARTH_EQUATORIAL_RADIUS` |
| CH₄ and N₂O natural flux per m², 1750 | 1.25e-11 and 8.86e-13 kg m⁻² s⁻¹ (derived) | `Source:` (a measured number) | Prather et al. 2012 |
| Steady state by weight | p = Φ_A τ g | `Definition:` | burden = flux × lifetime |
| Host factor R(T) | ratios to each model's Sun: F to K from RK2018 Table 2, M from 2015a's active models (Table 3); log-interpolated, held at the ends | `Calibration:` | Rugheimer & Kaltenegger 2018; Rugheimer et al. 2015a |
| Flux per m² carried to every `Modern` planet | Earth's | a departure (#738) | none |
| Several stars | loss rates add by light share | declared simplification | none |
| Methane feedback (not used now) | f = 1.30 ± 0.07 | `Source:` | AR6 WG1 §6.3.1 |
| Validation | the column mean against Prather et al.'s tropospheric mean × fill factor, 680 ± 24 and 262 ± 7 ppb | test values | Prather et al. 2012 |

## New calibrations

1. **The host factor `R(T)`** (both gases). What: a model's surface
   abundance around a host over the same model's around the Sun, at
   Earth's fluxes. F to K hosts: Rugheimer & Kaltenegger 2018's Table 2
   (F0V 7000, F7V 6250, Sun 5772, G8V 5500, K2V 5000, K7V 4250 K) over
   their Sun's 1.73 and 0.303 ppm. M dwarfs: Rugheimer et al. 2015a's
   active models (Table 3; M1 370, M3 570, M8 1000 ppm of CH₄; 0.70,
   0.82, 3.1 ppm of N₂O; 3600, 3200, 2400 K from its Table 1) over the
   1.6 and 0.30 ppm of their Sun. Ratios (derived): CH₄ 2.07, 1.42, 1,
   243, 262, 72.3, 231, 356, 625; N₂O 0.538, 0.983, 1, 1.02, 1.02, 2.77,
   2.33, 2.73, 10.3. Interpolated in the logarithm, held past the ends.
   Searched and not found: a law of either lifetime against a star's
   ultraviolet; a grid from another family of codes; runs at
   pre-industrial fluxes; a 3-D model around another host. Faults:
   - the 243-fold cliff between 5772 and 5500 K (τ Ceti's measured
     ultraviolet);
   - F0V above F7V and the Sun; K2V's 262 above K7V's 72.3, then 231 at
     M1;
   - M8's 1000 ppm is fixed by the authors (it needs 24 % of Earth's
     flux; Earth's whole flux has no steady state): 625 is a lower bound;
   - RK2018's own M column (214, 83.8, 578 over its Sun) zigzags, and its
     M3V's 145 ppm disagrees with the 570 ppm of 2015a's active M3 that
     it says it uses: not used, which avoids the zigzag;
   - RK2018's GJ 581, GJ 832 and GJ 1214 (3498, 3620, 3250 K; 1350, 546
     and 1630 ppm) are single observed stars with their own activity,
     inside the grid's temperatures: not used, they would zigzag again;
   - two Suns: over RK2018's Sun the M ratios would be 8 % lower (214,
     329, 578);
   - active M dwarfs here, quiescent ones (Segura et al. 2005) for the
     ozone column (#739).
2. **Several hosts:** no source treats two stars; loss rates adding by
   light share is a choice.

Departures, not calibrations: Earth's flux per m² (`Source:`, Prather
et al. 2012) applied to every `Modern` planet, and no methane feedback
(#738); no CH₄ or N₂O for `Oxidising` (#736) and no biogenic methane for
`Anoxic` (#735); no N₂O until its lines (#737). Searched and not found:
any flux of CH₄ or N₂O from a planet's ocean, land, temperature or
productivity.

## Contradictions found

- **`METHANE_SURVIVES` against the Archean.** The 150 K gate removes
  methane from every body warmer than that, an oxygen-free one
  included, on the ground that water's OH destroys it. Catling & Zahnle
  2020 put Archean (anoxic, temperate) methane at 10² to 10⁴ times
  today's, "1000 s of ppmv" for a biological flux like today's. The gate
  is fine for abiotic outgassing on today's model bodies, but an
  `Anoxic` living planet with methanogens would contradict it.
- **The gate's reason on an oxygen Earth.** On today's Earth the OH
  that destroys methane comes from ozone's photolysis to O(¹D) and its
  reaction with water (Segura et al. 2005); the doc of
  `METHANE_SURVIVES` gives water vapour's own photolysis.
- **Proterozoic methane.** Olson et al. 2016 (< 10 ppm) against
  Rugheimer & Kaltenegger 2018 (1650 ppm at 1 % O₂): a factor of about
  a hundred, from the fluxes each assumes.
- **Within one grid.** Rugheimer & Kaltenegger 2018's F0V holds more
  methane than their Sun (3.58 against 1.73 ppm) where Rugheimer et al.
  2013 write that methane rises as the host cools.
- **Model fluxes.** Segura et al. 2003/2005 need 9.54e14 g CH₄/yr for
  1.7 ppm, Rugheimer et al. 2013 5.3e14 for 1.6 ppm, 2015a 5.65e14 in its
  table: only ratios within one model carry over.
- **`life.rs` doc.** "OH destroys it within about nine years" holds for
  today's air (9.1 yr); the 1750 air's lifetime is 9.5 ± 1.3 yr.
- **Rugheimer & Kaltenegger 2018 against Rugheimer et al. 2015a.** The
  former's M3V, called 2015a's active model, holds 145 ppm of methane;
  2015a's Table 3 gives its active M3 570 ppm (M1 and M8 agree).
- **Segura et al. 2005's OH.** "Lower by a factor of 10⁵", with about 1
  against 10⁶ cm⁻³: a factor of 10⁶ as printed.
- **Not denitrification.** Schwieterman et al. 2022's 0.2 Tmol/yr giving
  1 to 100 ppb of N₂O is lightning NOₓ (Wong et al. 2017), an abiotic
  false positive; this study's first version read it as a biological
  flux.

## Open questions for the user

1. **Which law for a `Modern` planet?** Options 1 to 5 of § 3.
   *Recommendation:* option 3 (Earth's 1750 natural flux per m² times
   its 1750 lifetime times a host factor, by weight with the planet's
   gravity): Earth's values come out of a measured flux and a measured
   lifetime, not an imposed abundance, and the law keeps the flux (life)
   apart from the lifetime (the air and the star).
2. **The host factor: Rugheimer & Kaltenegger 2018's ratios with their
   cliff, or the Sun's values for every host?** With the ratios, an
   Earth around a G8 to M dwarf holds 50 to 450 ppm of methane (derived:
   729 ppb × 72 to 578), likely several kelvin warmer, and its
   climate changes in the censuses. *Recommendation:* the ratios, as for
   ozone (calibration 1 of `ozone.md`), since every grid agrees cool
   hosts keep far more; interpolate in the logarithm; name the cliff in
   the calibration.
3. **N₂O now or with its lines?** The user decided methane's lines now,
   N₂O's later. *Recommendation:* the CH₄ law ships with methane's
   lines; N₂O (a new gas in `PartialPressures` and `timeline::Gas`,
   a `FORMAT` change) ships with N₂O's lines, so no gas sits in the air
   without absorbing.
4. **The `Oxidising` stage.** *Recommendation:* keep zero CH₄ and N₂O
   until #717 gives it O₂; then a study of the Proterozoic (Olson et al.
   against Rugheimer & Kaltenegger).
5. **The `Anoxic` stage.** *Recommendation:* a separate study and issue
   for Archean biogenic methane (Kharecha et al. 2005, Ozaki et al. 2018,
   Catling & Zahnle 2020), which must also settle `METHANE_SURVIVES` for
   oxygen-free airs and the organic haze.
6. **Calibration 2's tag.** *Recommendation:* `Definition:` of the
   model's scope, as `O2_PER_N2`, with the flux and lifetime themselves
   `Source:`.
7. **Several stars.** *Recommendation:* add the loss rates, each star
   weighted by its share of the planet's light; one star gives its own
   factor back.

## Decisions (user)

Taken on 2026-11-26; the user followed every recommendation, then ruled
on two points after the review:

1. **`Modern`: option 3.** Partial pressure by weight = Earth's 1750
   natural flux per m² × its 1750 lifetime × host factor × gravity. The
   flux and the lifetime are `Source:` (Prather et al. 2012, measured
   numbers). Applying Earth's flux per m² to every `Modern` planet is a
   departure (#738), not a `Definition:`. No methane feedback for now
   (#738).
2. **Host factor:** Rugheimer & Kaltenegger 2018's ratios for F, G and
   K hosts, Rugheimer et al. 2015a's active M models for M dwarfs (one
   family of runs, monotonic among the M dwarfs), interpolated in the
   logarithm, held past the ends: a `Calibration:` with its cliff (243×
   between 5772 and 5500 K) and its known faults written down. The
   activity mismatch with the ozone column is #739.
3. **Methane with its lines** (study 36's second pull request). N₂O
   later, with its lines and the `FORMAT` change of a new gas (#737).
4. **`Oxidising`** stays at zero until #717, then a study (#736).
   **`Anoxic`** gets its own study (#735). **Several stars**
   (calibration 2): the loss rates add, each star weighted by its share
   of the light. Fluxes derived from the planet and the methane feedback
   come later (#738).

## Implementation outline

- **Data:** none to download. The nine ratios (two gases) in
  `science` as a table, each row `Calibration:` with its source (RK2018
  for F to K, 2015a for M); the fluxes and lifetimes `Source:` (Prather
  et al. 2012, Table 1).
- **Law (`science`):** next to `life::oxygenate`, a function such as
  `biogenic_methane(stage, star_teff, gravity) -> Bar` (later
  `biogenic_n2o`), zero but for `Modern`; `host_factor(gas, teff)`.
- **Engine (`system`):** `oxygenate` takes the stars' temperatures and
  the planet's gravity; `planet.life.air.ch4` records from the life
  node, the stars' temperature nodes and the gravity node, instead of
  the life node alone. The second climate solve then reads the methane.
- **Order:** with or after study 36's lines pull request (the law
  changes nothing before the column absorbs), and after #717 for the
  `Oxidising` stage.
- **Versions:** `ENGINE_VERSION` rises (the reference Earth's air and
  climate change); `FORMAT` rises only with N₂O (a new `Gas`).
- **Tests (tier 1, sourced):** the law around the Sun on Earth (its
  gravity, 5.112e14 m²) gives a column mean within Prather et al.'s 1σ
  of their tropospheric mean times the fill factor (680 ± 24 ppb of CH₄
  in the reference air); `R` at each grid temperature equals the
  table's ratio; zero for `Lifeless`, `Anoxic`, `Oxidising`. The test
  must not count methane twice with the grey stand-in. **Tier 2:**
  the reference Earth's air holds its methane (a regression net).
- **Rebase:** study 36's lines branch (`feat/climate-longwave-gases`)
  and planet PR 2d-4 (`feat/planet-model-2d-4`, where `oxygenate` and
  `Stage` live).

## After the implementation (methane, 2026-11-27)

The `Modern` methane law is the first commit (`89840514`) of study 36's
second pull request (branch `feat/climate-methane-ozone-lines`, issue
#704), in a module of its own so that planet PR 2d-4's `life.rs` does
not conflict:

- **Law.** `science::life_gases::modern_methane(stars: &[(Kelvin,
  EarthFlux)], gravity: MetrePerSecondSquared) -> Bar`, bar by weight:
  202 Tg/yr (`Source:` Prather et al. 2012, Table 1) over
  `4π R²` of the IAU radius (5.112e14 m²), times
  `methane_lifetime(stars)` (9.5 yr, `Source:`, times the host factor,
  the stars' loss rates added by their share of the light), times the
  gravity. None without gravity.
- **Calibrations in the code.** `RK2018_CH4_PPM` (F0V, F7V, G8V, K2V,
  K7V) and `RUGHEIMER_2015A_CH4_PPM` (M1, M3, M8) are `Calibration:`,
  their Suns' 1.73 and 1.6 ppm `Source:`; `methane_host_factor`
  interpolates the logarithm of the ratio linearly in temperature and
  holds it past 2400 and 7000 K.
- **Tests (tier 1, sourced).** Around the Sun on 9.798 m/s²: 3.6782e-7
  bar, 672.8 ppb by moles in the reference air (0.746 N₂, 0.228 O₂,
  0.01294 Ar by weight), inside Prather et al.'s 680 ± 24 like for
  like; the factor at all nine grid points within 0.5 % of the ratios
  above and held past both ends; log-linear between points; two equal
  Suns give 9.5 yr, a Sun and a K2V of equal light `1/(0.5/9.5 +
  0.5/(9.5 × 262))`; an unlit star counts for nothing. Six tests, under
  a millisecond.
- **Not wired.** No engine calls it: planet PR 2d-4 calls
  `modern_methane` from its `Modern` stage (`life::oxygenate`) with each
  star's effective temperature and flux and the planet's gravity, and
  records its cause from the life, star and gravity nodes. The
  reference bodies are unchanged.
- **Found: weights read as moles.** The chain's partial pressures are
  weights, but the infrared column reads `p_i / p` as a share of the
  moles. The law's 3.678e-7 bar is 672.8 ppb by moles in Earth's air; the
  column would read 373 ppb (16.04 / 28.96 of it), so methane's lines
  would take about half their due once 2d-4 wires the law. The same
  reading applies to argon (radiative-transfer.md) and every chain air.
  Left for its own issue, #749 (filed 2026-11-27): it moves every air
  the column reads. The tests build their airs from mole fractions, so
  they are not affected. Fixed by #749's pull request: the climate keeps
  its air in weights and converts it at each law it calls
  (`Weights::partial_pressures`), so the column reads the law's methane
  at 672.8 ppb of the moles (`docs/science/planet-atmospheres.md`,
  "Weights and partial pressures").

## Wired by planet PR 2d-4 (2026-11-27)

The law merged with #762, and planet PR 2d-4 wires it as the outline
planned:

- `science::life::oxygenate(air, stage, stars, gravity)` gives a
  `Modern` air `modern_methane(stars, gravity)` of CH₄, bar by weight,
  besides its O₂. `Oxidising` keeps none (#717), and `Anoxic` and
  `Lifeless` pass through. The diagnosis above ("sets its CH₄ to
  zero", "from the life node alone") describes the code before 2d-4.
- `planet.life.air.ch4` is recorded from the life node, the gravity
  and each source's orbit-mean flux and effective temperature.
- The reference Earth's second solve stays at 288.000 K. Its
  thermostat's CO₂ falls from 3.135e-4 to 2.406e-4 bar by weight, as
  methane's lines take part of the warming.
- **Not delivered: the tier-2 net.** The outline planned "the reference
  Earth's air holds its methane" in tier 2. No reference planet is alive
  today: reference 7's earth-like drew `lifeless`. The tier-1 tests
  `life::tests::a_modern_air_keeps_the_methane_of_its_stars` (science)
  and `planet::life_tests::a_modern_air_keeps_the_methane_of_its_stars`
  (system, on the reference Earth's bare planet) cover the law and its
  wiring instead.

## Searched and not found

- A formula for methane's or N₂O's lifetime against a star's spectrum.
- A grid of host stars from a code outside the Kasting family, or a 3-D
  model around a host other than the Sun.
- Runs at pre-industrial (rather than present-day) fluxes around other
  hosts.
- A biogenic flux from planetary properties (ocean, land, temperature,
  productivity).
- CH₄ or N₂O against the host's metallicity.
- Rugheimer et al. 2013's CH₄ and N₂O as numbers (figures only).

## Sources

1. Buick, R. 2007, *Geobiology* 5, 97,
   doi:10.1111/j.1472-4669.2007.00110.x (through Schwieterman et al.
   2018).
2. Canadell, J. G. et al. 2021, IPCC AR6 WG1 chapter 5,
   doi:10.1017/9781009157896.007.
3. Catling, D. C., Zahnle, K. J., McKay, C. P. 2001, *Science* 293, 839,
   doi:10.1126/science.1061976 (through Catling & Zahnle 2020).
4. Catling, D. C., Zahnle, K. J. 2020, *Sci. Adv.* 6, eaax1420,
   doi:10.1126/sciadv.aax1420.
5. Etminan, M., Myhre, G., Highwood, E. J., Shine, K. P. 2016,
   *Geophys. Res. Lett.* 43, 12614, doi:10.1002/2016GL071930 (as study 36
   read it).
6. Gulev, S. K. et al. 2021, IPCC AR6 WG1 chapter 2,
   doi:10.1017/9781009157896.004.
7. Kharecha, P., Kasting, J. F., Siefert, J. 2005, *Geobiology* 3, 53,
   doi:10.1111/j.1472-4669.2005.00049.x (not reached).
8. Olson, S. L., Reinhard, C. T., Lyons, T. W. 2016, *PNAS* 113, 11447,
   doi:10.1073/pnas.1608549113.
9. Ozaki, K., Thompson, K. J., Simister, R. L., Crowe, S. A., Reinhard,
   C. T. 2019, *Nat. Commun.* 10, 3026, doi:10.1038/s41467-019-10872-z.
10. Ozaki, K., Tajika, E., Hong, P. K., Nakagawa, Y., Reinhard, C. T.
    2018, *Nat. Geosci.* 11, 55, doi:10.1038/s41561-017-0031-2 (through
    Catling & Zahnle 2020).
11. Prather, M. J., Holmes, C. D., Hsu, J. 2012, *Geophys. Res. Lett.* 39,
    L09803, doi:10.1029/2012GL051440.
12. Prather, M. J. et al. 2015, *J. Geophys. Res. Atmos.* 120, 5693,
    doi:10.1002/2015JD023267 (not reached).
13. Prather, M. J., Froidevaux, L., Livesey, N. J. 2023, *Atmos. Chem.
    Phys.* 23, 843, doi:10.5194/acp-23-843-2023 (through Tian et al. 2024).
14. Roberson, A. L., Roadt, J., Halevy, I., Kasting, J. F. 2011,
    *Geobiology* 9, 313, doi:10.1111/j.1472-4669.2011.00286.x (through
    Schwieterman et al. 2018).
15. Rugheimer, S. et al. 2013, *Astrobiology* 13, 251,
    doi:10.1089/ast.2012.0888.
16. Rugheimer, S. et al. 2015a, *ApJ* 809, 57,
    doi:10.1088/0004-637X/809/1/57.
17. Rugheimer, S., Kaltenegger, L. 2018, *ApJ* 854, 19,
    doi:10.3847/1538-4357/aaa47a.
18. Saunois, M. et al. 2020, *Earth Syst. Sci. Data* 12, 1561,
    doi:10.5194/essd-12-1561-2020.
19. Schwieterman, E. W. et al. 2018, *Astrobiology* 18, 663,
    doi:10.1089/ast.2017.1729.
20. Schwieterman, E. W. et al. 2022, *ApJ* 937, 109,
    doi:10.3847/1538-4357/ac8cfb.
21. Segura, A. et al. 2003, *Astrobiology* 3, 689,
    doi:10.1089/153110703322736024 (not reached).
22. Segura, A. et al. 2005, *Astrobiology* 5, 706,
    doi:10.1089/ast.2005.5.706.
23. Szopa, S. et al. 2021, IPCC AR6 WG1 chapter 6,
    doi:10.1017/9781009157896.008.
24. Tian, H. et al. 2020, *Nature* 586, 248,
    doi:10.1038/s41586-020-2780-0 (through AR6).
25. Tian, H. et al. 2024, *Earth Syst. Sci. Data* 16, 2543,
    doi:10.5194/essd-16-2543-2024.
26. Wong, M. L., Charnay, B. D., Gao, P., Yung, Y. L., Russell, M. J.
    2017, *Astrobiology* 17, 975, doi:10.1089/ast.2016.1473 (through
    Schwieterman et al. 2022).
