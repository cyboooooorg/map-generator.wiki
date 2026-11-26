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
  (eScholarship copy, `39b7b69a…fe6914d5`; Tables S1-S2 not reached).
- **Read, the sections used:** IPCC AR6 WG1 chapters 2 (§2.2.3.2-3,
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
  and Roberson et al. 2011 (through Schwieterman et al. 2018).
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
- **No N₂O.** `PartialPressures` holds N₂, CO₂, H₂O, CH₄, NH₃, SO₂ and
  O₂; `timeline::Gas` has no N₂O.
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
| Abundance, 1750 (ice cores, global mean) | 729.2 ± 9.4 ppb | 270.1 ± 6.0 ppb | AR6 WG1 §2.2.3.2.2-3 |
| Abundance, 1850 | 807.6 ± 13.8 ppb | 272.1 ± 5.7 ppb | same |
| Range 0-1850 CE | 625 to 807 ppb | multi-centennial 5-10 ppb | same |
| Abundance, 2019 | 1866.3 ± 3.3 ppb | 332.1 ± 0.4 ppb | same |
| Abundance, 1750, tropospheric mean (old scale) | 700 ± 25 ppb | 270 ± 7 ppb | Prather et al. 2012, Table 1 |
| Lifetime, 1750 | 9.5 ± 1.3 yr | 142 ± 14 yr | same |
| Natural emissions, 1750 | 202 ± 28 Tg CH₄/yr | 9.1 ± 1.0 Tg N/yr | same |
| Lifetime, today | 9.1 ± 0.9 yr (chemistry 9.7 ± 1.1, soils 135 ± 44) | 116 ± 9 yr (Prather et al. 2015) | AR6 WG1 Table 6.2, §5.2.3.1 |
| Burden per ppb | 2.75 Tg CH₄ | 4.79 Tg N | Prather et al. 2012, as AR6 Table 6.2 and Tian et al. 2024 cite it |
| Natural sources today | 215 (183-248) top-down, 371 (245-488) bottom-up Tg/yr, wetlands 180 / 149 | 9.7 (8.0-12.0) Tg N/yr: soils 5.6, ocean 3.4, rivers 0.3, chemistry 0.4 | AR6 WG1 Tables 5.2, 5.3 |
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
hosts send little 200-300 nm light, so OH falls by up to 10⁵ and
methane lasts about 200 years. Methane itself consumes OH, so below some
ultraviolet no steady state exists ("methane runaway"). N₂O is lost
mostly to photolysis below 220 nm, which O₂ shields, and second to
O(¹D) around F and G hosts; late K dwarfs give the least loss; around M
dwarfs the far-ultraviolet continuum, not Lyman α, sets it.

**O₂ and the stage.**

| Stage | CH₄ | N₂O | Source |
| --- | --- | --- | --- |
| Archean, no O₂ | 10² to 10⁴ times today's; > 20 ppm (S-MIF); > about 5000 ppm near 3.5 Ga (xenon, preliminary); 10³-10⁴ ppm warm 10-15 K; haze past CH₄:CO₂ ≈ 0.1 | "a few ppbv" (lightning) | Catling & Zahnle 2020 |
| Proterozoic, O₂ 10⁻⁵ to 10⁻¹ of today's | < about 10 ppm (sulfate-driven oxidation in the sea); 2.5-37.4 ppm in sensitivity runs; > 100 ppm only at O₂ 1-10 % and sulfate ≪ 1 mM | (not modelled) | Olson et al. 2016 |
| 2.0 Ga (1 % O₂), 0.8 Ga (10 %) | 1650, 415 ppm (Sun) | 8.4, 92 ppb (Sun) | Rugheimer & Kaltenegger 2018 |
| 1 % O₂, all denitrification as N₂O | | 1 to 100 ppb, every host | Schwieterman et al. 2022 |
| Modern | as § 1 | as § 1 | |

### 3. Inputs, options and what must be calibrated

The options, with what each rests on:

| Option | Law | Earth (Sun) | Other hosts | Gaps |
| --- | --- | --- | --- | --- |
| 1. Status quo | none | 0 | 0 | Earth misses 2.0-2.8 W/m² |
| 2. Earth's abundance × host ratio | x = 729.2 ppb (270.1) × R(T) | measured by construction | R from one grid | the abundance is imposed on every planet, whatever its gravity |
| 3. Flux × lifetime (recommended) | p = Φ_A τ g by weight; Φ_A Earth's 1750 natural flux per m², τ Earth's 1750 lifetime × R(T) | 681 ppb CH₄, 263 ppb N₂O in the app's air (derived) | R from one grid (calibration 1) | flux of another biosphere |
| 4. Option 3 + feedback | burden ∝ Φ^1.30 | same | same | needs a flux other than Earth's |
| 5. τ from the app's 200-310 nm light | fit R to the photospheric spectra | same | fitted | no published law; grids used observed spectra with chromospheres |

Derived for option 3: 202 Tg/yr over 5.10e14 m² is 1.25e-11 kg m⁻²
s⁻¹ (4.7e10 molecules cm⁻² s⁻¹); × 9.5 yr × 9.81 m/s² = 3.69e-7 bar by
weight, 681 ppb in the app's reference air (0.746 bar N₂, 0.228 bar O₂)
and 657 ppb in a 1.013 bar air. N₂O: 9.1 Tg N/yr × 142 yr gives
3.90e-7 bar, 263 ppb. Both inside Prather et al.'s 1σ (700 ± 25,
270 ± 7); the step from their tropospheric value is their fill factor.

By stage (recommended): `Modern` option 3; `Oxidising` zero as now
(the app's O₂ is none, #717; the literature differs by 100);
`Anoxic` unchanged pending its own study; `Lifeless` none.

### 4. Effect on Earth

Estimated from study 36 (clear-sky removal at pre-industrial amounts,
derived there; all-sky at the N₂ pairs' 0.83 ratio; 2.0 W/m²/K from
study 32), on the 285.82 K of the reference Earth at 280 ppm:

| Change | Clear-sky OLR | All-sky OLR | Settled temperature | Kind |
| --- | --- | --- | --- | --- |
| CH₄ law + methane's lines (about 680-730 ppb) | −0.85 to −1.26 W/m² | −0.71 to −1.05 | +0.35 to +0.52 K | estimated |
| N₂O law + N₂O's lines (about 260-270 ppb) | −1.3 to −1.68 | −1.08 to −1.39 | +0.54 to +0.70 K | estimated |
| Both | −2.0 to −2.8 | about −1.7 to −2.3 | +0.8 to +1.2 K | estimated (study 36) |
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
| Earth's surface area, to make the flux per m² | 4π R², R the app's nominal 6378.1 km (5.11e14 m²; the mean 6371 km gives 5.10e14, 0.2 % less) | `Definition:` | IAU 2015 B3, `EARTH_EQUATORIAL_RADIUS` |
| Steady state by weight | p = Φ_A τ g | `Definition:` | burden = flux × lifetime |
| Host factor R(T) | ratios of Table 2, log-interpolated, held at the ends | `Calibration:` | Rugheimer & Kaltenegger 2018 |
| Flux per m² carried to every `Modern` planet | Earth's | `Definition:` (scope) or `Calibration:` | none (user's choice) |
| Several stars | loss rates add by light share | declared simplification | none |
| Methane feedback (not used now) | f = 1.30 ± 0.07 | `Source:` | AR6 WG1 §6.3.1 |
| Validation | Earth's 1750 abundances | test values | AR6 WG1 §2.2.3.2; Prather et al. 2012 |

## New calibrations

1. **The host factor `R(T)`** (both gases). What: Rugheimer &
   Kaltenegger 2018's Table 2 modern abundances over their Sun's at nine
   hosts (7000, 6250, 5772, 5500, 5000, 4250, 3600, 3200, 2400 K; the M
   temperatures from Rugheimer et al. 2015a's Table 1), interpolated in
   the logarithm, held past the ends. Searched and not found: a law of
   either lifetime against a star's ultraviolet; a grid from another
   family of codes; runs at pre-industrial fluxes; a 3-D model around
   another host. Faults: the 243-fold step between 5772 and 5500 K
   (τ Ceti's measured ultraviolet); F0V above the Sun for methane; the
   M8V value fixed by the authors.
2. **Earth's flux per m² on every `Modern` planet**: decided a
   `Definition:` of scope (2026-11-26), not a calibration.
   Searched and not found: any flux of CH₄ or N₂O from a planet's ocean,
   land, temperature or productivity.
3. **Several hosts:** no source treats two stars; loss rates adding by
   light share is a choice.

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

Taken on 2026-11-26; the user followed every recommendation:

1. **`Modern`: option 3.** Partial pressure by weight = Earth's 1750
   natural flux per m² × its 1750 lifetime × host factor × gravity
   (Prather et al. 2012, `Source:`). No methane feedback for now.
   Earth's flux per m² on every `Modern` planet is a `Definition:` of
   scope, as `O2_PER_N2`.
2. **Host factor:** Rugheimer & Kaltenegger 2018's ratios, interpolated
   in the logarithm, held past the ends: a `Calibration:` with its cliff
   (243× between 5772 and 5500 K) and its known faults written down.
3. **Methane with its lines** (study 36's second pull request). N₂O
   later, with its lines and the `FORMAT` change of a new gas.
4. **`Oxidising`** stays at zero until #717, then a study. **`Anoxic`**
   gets its own study and issue. **Several stars:** the loss rates add,
   each star weighted by its share of the light. A "later" issue covers
   fluxes derived from the planet and the methane feedback. The issues
   are filed by the main session.

## Implementation outline

- **Data:** none to download. The nine ratios (two gases) in
  `science` as a table, each row `Calibration:` with its source; the
  fluxes and lifetimes `Source:` (Prather et al. 2012, Table 1).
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
- **Tests (tier 1, sourced):** the law around the Sun on Earth (Earth's
  gravity, 5.10e14 m²) gives 3.69e-7 bar of CH₄ by weight, within the
  combined 1σ of Prather et al.'s flux and lifetime (about ±20 %)
  around AR6's 729.2 ppb; `R` at each grid temperature equals the
  table's ratio; zero for `Lifeless`, `Anoxic`, `Oxidising`. **Tier 2:**
  the reference Earth's air holds its methane (a regression net).
- **Rebase:** study 36's lines branch (`feat/climate-longwave-gases`)
  and planet PR 2d-4 (`feat/planet-model-2d-4`, where `oxygenate` and
  `Stage` live).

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

1. Canadell, J. G. et al. 2021, IPCC AR6 WG1 chapter 5,
   doi:10.1017/9781009157896.007.
2. Catling, D. C., Zahnle, K. J. 2020, *Sci. Adv.* 6, eaax1420,
   doi:10.1126/sciadv.aax1420.
3. Gulev, S. K. et al. 2021, IPCC AR6 WG1 chapter 2,
   doi:10.1017/9781009157896.004.
4. Kharecha, P., Kasting, J. F., Siefert, J. 2005, *Geobiology* 3, 53,
   doi:10.1111/j.1472-4669.2005.00049.x (not reached).
5. Olson, S. L., Reinhard, C. T., Lyons, T. W. 2016, *PNAS* 113, 11447,
   doi:10.1073/pnas.1608549113.
6. Ozaki, K., Thompson, K. J., Simister, R. L., Crowe, S. A., Reinhard,
   C. T. 2019, *Nat. Commun.* 10, 3026, doi:10.1038/s41467-019-10872-z.
7. Prather, M. J., Holmes, C. D., Hsu, J. 2012, *Geophys. Res. Lett.* 39,
   L09803, doi:10.1029/2012GL051440.
8. Prather, M. J. et al. 2015, *J. Geophys. Res. Atmos.* 120, 5693,
   doi:10.1002/2015JD023267 (not reached).
9. Rugheimer, S. et al. 2013, *Astrobiology* 13, 251,
   doi:10.1089/ast.2012.0888.
10. Rugheimer, S. et al. 2015a, *ApJ* 809, 57,
    doi:10.1088/0004-637X/809/1/57.
11. Rugheimer, S., Kaltenegger, L. 2018, *ApJ* 854, 19,
    doi:10.3847/1538-4357/aaa47a.
12. Saunois, M. et al. 2020, *Earth Syst. Sci. Data* 12, 1561,
    doi:10.5194/essd-12-1561-2020.
13. Schwieterman, E. W. et al. 2018, *Astrobiology* 18, 663,
    doi:10.1089/ast.2017.1729.
14. Schwieterman, E. W. et al. 2022, *ApJ* 937, 109,
    doi:10.3847/1538-4357/ac8cfb.
15. Segura, A. et al. 2003, *Astrobiology* 3, 689,
    doi:10.1089/153110703322736024 (not reached).
16. Segura, A. et al. 2005, *Astrobiology* 5, 706,
    doi:10.1089/ast.2005.5.706.
17. Szopa, S. et al. 2021, IPCC AR6 WG1 chapter 6,
    doi:10.1017/9781009157896.008.
18. Tian, H. et al. 2020, *Nature* 586, 248,
    doi:10.1038/s41586-020-2780-0 (through AR6).
19. Tian, H. et al. 2024, *Earth Syst. Sci. Data* 16, 2543,
    doi:10.5194/essd-16-2543-2024.
