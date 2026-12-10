# Study: the climate solver, audit for planet PR 2d-3a

> Written 2026-11-24 for planet model PR 2d-3a, "the solver" (design
> `docs/superpowers/specs/2026-11-23-planet-model-pr2d-design.md`,
> section "2d-3", track #602). PR 2d-3a ports from `legacy-final`
> (`planet/climate.rs` l.1-2423, `planet/atmosphere.rs` `condense`) the
> wet balance, the albedo and emissivity fixed point, `condense`, the
> collapse, the carbonate thermostat, the maximum greenhouse, the
> snowball branches and their draw, and the reducing-air fallback, with
> the refits of #646 and #673. Boiling and the steam envelope are PR
> 2d-3b and have their own study. The reader's article is
> `docs/science/planet-atmospheres.md`, section *Climate and surface
> liquid*, sub-section *The climate solver of the rewrite (study 25)*.

## Purpose and method

Twelve questions from the brief of 2d-3a: the outer edge, `condense`,
the Triton pair of #673, the snowball calibration, the runaway branch,
the solver constants under the rule of #648, the methane opacity
of #646, ices III and V (#671), tidally locked rotators (#672, #675), the
test air of Mars and the Solar System bounds, the reducing-air
fallback, and the heat-pipe names (#670). The project's rule applies:
no value from memory; a value no source sets is a labelled calibration
with what was searched.

What "reached" means here, per source:

- **Read, full text**: Kopparapu et al. 2013 (arXiv:1301.6674v2, the
  HTML of arXiv) and its erratum (ApJ 770, 82, the IOP page); Kopparapu
  et al. 2014 (arXiv:1404.5292v2); Hoffman et al. 2017 (Europe PMC,
  PMC5677351, full text XML); IAPWS R14-08(2011) (the release PDF,
  equations read from the rendered page); Goldblatt, Robinson, Zahnle
  & Crisp 2013 (author's accepted manuscript, UVic DSpace); Meza et al.
  2019 (arXiv:1903.02315); Kite et al. 2016 (arXiv:1606.06740, the HTML,
  section II.1 and the introduction); Yang, Boué, Fabrycky & Abbot 2014
  (arXiv:1404.4992, HTML); Showman, Wordsworth, Merlis & Kaspi 2013
  (arXiv:1306.2418, HTML, sections 2 and 2.1).
- **Read, abstract or record**: Hillier et al. 1990 (University of
  Arizona record of the abstract); Hillier, Helfenstein, Verbiscer &
  Veverka 1991 (EarthRef record of the abstract); Tryka et al. 1993
  and 1994 (University of Arizona records); Stansberry, Pisano & Yelle
  1996 (search-index excerpts of the abstract); Buratti et al. 2017
  (arXiv abstract); Bertrand et al. 2022 (arXiv abstract); Way et al.
  2016 (arXiv abstract).
- **Data pages read**: NASA NSSDC fact sheets of Mars, Earth, Neptune
  and Pluto.
- **Closed or not reached**: the full text of Hillier et al. 1990 and
  1991, of Stansberry et al. 1996 and Stansberry & Yelle 1999 (the
  author's eprint is not served), of Bertrand et al. 2022 (over the
  fetch limit); Lellouch et al. 2011 (cited through Meza et al. 2019);
  Walker, Hays & Kasting 1981 (quoted through Hoffman et al. 2017);
  Haqq-Misra et al. 2018, Merlis & Schneider 2010, Leconte et al. 2015
  (no copy reached); the Viking and MSL REMS pressure papers (Hess et
  al. 1980, Haberle et al. 2014: no copy reached).

Derived numbers (computed here from the sources' values) are marked
"derived".

## Findings

### 1. The outer edge (maximum greenhouse)

Three coefficient sets exist for the fit `S_eff = S_eff⊙ + a T⋆ +
b T⋆² + c T⋆³ + d T⋆⁴`, `T⋆ = T_eff − 5780 K`, 2600 to 7200 K:

| Set | `S_eff⊙` | a | b | c | d | Sun's edge (derived) |
| --- | --- | --- | --- | --- | --- | --- |
| Kopparapu et al. 2013, arXiv v2, § IV.1 table | 0.3438 | 5.8942e-5 | 1.6558e-9 | −3.0045e-12 | −5.2983e-16 | 1.705 AU |
| Erratum (ApJ 770, 82), Table 3 "Updated Coefficients" | 0.3507 | 5.9578e-5 | 1.6707e-9 | −3.0058e-12 | −5.1925e-16 | 1.689 AU |
| Kopparapu et al. 2014, Conclusions table, 1 M⊕ | 0.356 | 6.171e-5 | 1.698e-9 | −3.198e-12 | −5.575e-16 | 1.676 AU |

- The 2013 text puts the edge "at a distance d=1.70 AU" (§ III.3, and
  Fig. 5's caption, "Seff=0.343"); the erratum (item 9): "the maximum
  greenhouse for the outer edge of the HZ should be 1.67 AU, instead of
  1.70 AU". arXiv v2 does not carry the erratum. 2014: "The
  coefficients for recent Venus, Maximum Greenhouse and early Mars are
  same for all the planetary masses"; it explains no change of the
  maximum-greenhouse set against 2013.
- `docs/science/habitable-zone.md` already gives the 2014 set,
  correctly. Legacy's `habitable_fluxes` uses it; legacy's test helper
  `kopparapu_maximum_greenhouse` uses the 2013 v2 set (pre-erratum).
  **The port takes the 2014 set** (`Source:` each coefficient), the one
  the rewrite's `runaway_flux` already uses: one paper for both edges.
- **The 0.42 ± 0.04 albedo.** Kopparapu et al. 2013 give the planetary
  albedo at the maximum greenhouse only as a curve (Fig. 5b, against
  pCO₂, under a 273 K surface, 1 to 35 bar of CO₂, minimum "at ∼8
  bar"); no table or sentence gives a number. Legacy's 0.417 is a
  digitisation of that figure (legacy #523, task 7.3). It is not
  ported as a bound (decision below). The surface albedo of their outer-edge run is not
  stated in the text (0.2 and 0.3 appear for other cases).
- **The 1.535 ± 0.005 AU edge** is not Kopparapu's: it is what legacy's
  spectral column reached, frozen by the user's decision on #523, with
  the gap held by #595. Against each set (derived, the model's S at
  1.535 AU being 0.4244, and the legacy +25.0 % and +20.1 % at 4500 K
  and 3300 K):

  | Against | Sun | 4500 K | 3300 K |
  | --- | --- | --- | --- |
  | 2013 v2 | +23.4 % | +25.0 % | +20.1 % |
  | Erratum | +21.0 % | +22.3 % | +17.2 % |
  | 2014 | +19.2 % | +21.0 % | +16.4 % |

  The spec says Kopparapu's edges stay as bounds; the model misses them
  by 16 to 25 %, so a test from the source fails. The tests can only
  pin the departure (tier 2, a regression net) or move to the heavy
  tier as a report.

  **Decision (user, 2026-11-24):** a tier-3 heavy test against the
  2014 fit, with the measured gap (+19 % in flux round the Sun on
  legacy's column) documented as a departure, no bound frozen on the
  code's output; legacy's pre-erratum bounds (0.42 albedo, 1.535 AU)
  are not ported as bounds. The departure is held by #595.

### 2. `condense`

Legacy's law (`atmosphere.rs` l.866-900, `CONDENSING`): for each gas in
order, nitrogen then methane, the air keeps at most `a · p_sat(T_s)`
and the rest lies on the ground. `p_sat` is the pure gas's saturation
pressure at the surface temperature (its frost below the triple point,
its liquid above, none past the critical point); `a` is the activity:
1 for nitrogen (a pure frost or a nitrogen-rich liquid), and for
methane `SEA_METHANE_SHARE` over a sea, 1 over its ice, ramped over
`PHASE_BAND` (`frozen_share`). Its basis is phase equilibrium with
Raoult's law for the methane sea: a `Definition:`, whose only number,
`SEA_METHANE_SHARE`, study 24 sourced (Niemann et al. 2010 with
Fulchignoni et al. 2005, 0.49 ± 0.02). The rewrite has every curve
(`volatiles::nitrogen_frost_pressure`, `nitrogen_vapour_pressure`,
`methane_saturation_pressure`, `liquids::methane_sea_vapour`,
`frozen_share`): no new constant.

- **CO₂** does not go through `condense` in legacy: `collapsed_climate`
  lowers it to its saturation at the surface temperature
  (`volatiles::co2_saturation_pressure`) when the thermostat's or the
  maximum greenhouse's CO₂ would frost out. **NH₃** is frozen by the
  cold trap at the equilibrium temperature only (2d-1); no NH₃ liquid
  curve is in `science`. The port keeps both as legacy had them (NH₃:
  the user's decision of 2026-11-24).
- **Titan's seas.** Titan's measured methane, 5.65 ± 0.18 % of 1.467
  bar, is 0.0829 ± 0.0026 bar; `methane_sea_vapour(93.65 K)` is 0.0845
  bar (derived, 0.5 × 0.1689 bar), 0.6 σ above. `condense` caps the air
  at 0.0845 bar and puts the rest of the body's methane inventory in
  its seas: a Titan whose inventory exceeds the cap has seas, and its
  air reads 0.0845 bar, within the measurement. A test that imposes the
  measured 0.0829 bar as the air has no condensate and no sea. So the
  tests give Titan an inventory (air and seas), not its air, and the
  surface liquid reads the condensate `condense` returns (one code
  path; 2d-2 already made the condensate an argument of `liquid`)
  rather than comparing the air with the cap again.

### 3. #673: `FROST_ALBEDO` and `N2_ICE_EMISSIVITY` on Triton

What constrains the pair is the energy balance of an isothermal N₂
frost in vapour equilibrium, `ε σ T⁴ = (1 − A) F / 4`. Meza et al.
2019 (arXiv:1903.02315, § 4, read) write it for Pluto and conclude that
"the surface pressure data set inferred from stellar occultations
provide us with a constraint on (1− A_N2)/ϵ_N2"; one ratio, not the
pair.

- **Triton's temperature.** 38.0 (+2.0/−1.0) K from the 2.15 µm N₂
  band (Tryka et al. 1993, *Science* 261, 751), refined to 38 ± 1 K
  (Tryka et al. 1994, *Icarus* 112, 513; both through their University
  of Arizona records), β-N₂, "no spectral evidence for the presence of
  α-nitrogen".
- **Triton's albedo and emissivity.** Hillier et al. 1990 (*Science*
  250, 419; abstract): Bond albedo 0.82 ± 0.05 over the violet to green
  filters, emissivity 0.59 ± 0.16 for a 37.5 K surface under 14 µbar.
  Hillier, Helfenstein, Verbiscer & Veverka 1991 (*J. Geophys. Res.*
  96, doi:10.1029/91JA01736; abstract) supersede it: "The bolometric
  Bond albedo of Triton calculated from our results is 0.85±0.05",
  emissivity "0.46±0.16" for 37.7 K under 16 µbar. Their emissivities
  are derived from the same balance, so they carry the same ratio.
- **Published model values.** Meza et al. 2019 fix "the emissivity at a
  relatively high value ϵ_N2 = 0.8 (Lellouch et al. 2011)" for "large
  grains", with Pluto's N₂ albedo 0.72 to 0.73. Stansberry, Pisano &
  Yelle 1996 (*Planet. Space Sci.* 44, 945; abstract excerpts) compute
  a Planck-mean emissivity of pure β-N₂ of 0.85 for 1 cm grains and
  0.40 for 1 mm. Bertrand et al. 2022's abstract gives no value; the
  0.8 legacy quoted from it was not re-read.
- **Pluto.** Bond albedo 0.72 ± 0.07 (Buratti et al. 2017, abstract);
  its N₂ ice at 40 ± 2 K (Tryka et al. 1994) and, from the 2015
  pressure, 37.0 K (Gladstone et al. 2016, as quoted in a search, not
  read) or 37.0 to 37.3 K (Meza et al. 2019's balance, 2015 flux
  1.26 W/m²).

The ratio Triton needs (derived, orbit-mean flux at Neptune, 1.508
W/m² over `√(1 − e²)`, e 0.0097, NASA fact sheet: 1.508 W/m²): 38 K
takes `(1 − A)/ε` = 0.3136.

| Pair (A, ε) | Ratio | Triton | Pluto, mean flux | Pluto, 2015 flux |
| --- | --- | --- | --- | --- |
| Legacy (0.75, 0.89) | 0.281 | 36.97 K | 32.50 K | 35.34 K |
| **(0.75, 0.80)** | 0.3125 | **37.97 K** | 33.37 K | 36.30 K |
| Hillier 1990 (0.82, 0.59) | 0.305 | 37.74 K | 33.17 K | 36.08 K |
| Hillier 1991 (0.85, 0.46) | 0.326 | 38.37 K | 33.73 K | 36.69 K |
| Meza 2019 Pluto (0.72, 0.80) | 0.350 | 39.06 K | 34.33 K | 37.34 K |

(All derived; Meza et al.'s own 37.3 K and 37.0 K for 0.72 and 0.73 are
reproduced, which checks the arithmetic. Pluto's orbit-mean flux is
0.873 W/m² over `√(1 − 0.2444²)`, NASA fact sheet.)

**Result.** One pair fits both bodies to about a kelvin:
`N2_ICE_EMISSIVITY` 0.80 (`Source:` Lellouch et al. 2011 as Meza et al.
2019 adopt it, inside Stansberry et al.'s β-N₂ range) and
`FROST_ALBEDO` 0.75 kept, now a `Calibration:` on Triton's 38 ± 1 K
given that emissivity (it comes out 0.749, derived) and inside Pluto's
0.72 ± 0.07. **Triton wins the temperature** (its flux barely changes
over its orbit, so the orbit-mean balance is the observed one), **Pluto
wins the albedo** (Triton's 0.82 or bolometric 0.85 is missed by 1.4 to
2 σ, which no temperature sees). Pluto comes out 0.7 to 1.0 K under
the 2015 balance, inside Tryka's 40 ± 2 K only at its edge; Pluto's
season (e = 0.25) makes its orbit-mean temperature unobserved anyway.
The alternatives keep Triton's albedo, (0.82, 0.57) or (0.85, 0.48),
and put Pluto's albedo 1.4 to 1.9 σ out of its range. The numeric
check in code: the model's Triton (its internal heat and thin air
included) within 38 ± 1 K. **Decision (user, 2026-11-24):** this pair,
(0.75, 0.80).

### 4. The snowball calibration

Hoffman et al. 2017 (*Sci. Adv.* 3, e1600983, full text read):

- "two long-lived Cryogenian (58 and ≥5 My) glaciations" (abstract);
  "the duration of the Sturtian cryochron was between 57.0 and 59.0
  My"; Table 1: Sturtian onset 717.5 to 716.3 Ma, termination 659.3 to
  658.5 Ma; Marinoan onset 649.9 to 639.0 Ma, termination 636.0 to
  634.7 Ma (so 3.0 to 15.2 My, derived); "The nonglacial interlude
  separating the cryochrons was 9 to 19 million years".
- Paleoproterozoic: "at least one such episode in the early
  Paleoproterozoic era", "Snowball glaciations of Siderian (2.5 to 2.3
  Ga)"; no duration given.
- Thawing: "normal volcanic outgassing drives atmospheric CO₂ higher
  over millions to tens of millions of years … until it reaches the
  deglaciation threshold"; "CO₂ was 10² PAL … at the younger
  termination"; and, quoting Walker, Hays & Kasting 1981 (p. 9781),
  "Even the present rate of release would yield 1 bar of carbon dioxide
  in only 20 million years".

**Legacy's "about a tenth" is wrong**: the dated snowballs are 63 My at
least (58 + ≥5; 60 to 74 My from Table 1), 1.4 % of a 4.6 Gyr history
(derived, 63 / 4600), plus at least one Paleoproterozoic episode of
unknown length.

**Target.** `f⊕ = 0.014` (range 0.013 to 0.016 from Table 1), the
share of Earth's history in dated snowball states, as the chance the
model's Earth must draw. **Method.** With the rewrite's volcanism
(`planet.surface.volcanism` / `EARTH_VOLCANIC_INTENSITY`, Earth
0.506 / 0.5 = 1.012), the form `chance = d / (d + W · v / v⊕)` gives
`W = d⊕ (1 − f⊕) / (f⊕ · 1.012)`, with `d⊕` the extra CO₂ the
reference Earth at 1 AU needs to thaw, computed in code. With legacy's
`d⊕` of 0.091 bar, `W` would be about 6.4 bar (derived), eight times
0.8 bar: snowballs near Earth's orbit become about seven times rarer.
A tier-1 test then checks Earth's chance within 0.013 to 0.016.
**Decision (user, 2026-11-24):** the dated episodes only, `f⊕` =
0.014, `W` about 6.4 bar by this method: snowballs become about seven
times rarer near 1 AU than in legacy. As a
cross-check, Walker's rate turns 6.4 bar into about 130 My of today's
outgassing per temperate phase. `W` stays a `Calibration:`
(Earth is the only planet whose snowballs are known); searched and not
found: a snowball frequency for any other planet, and the length of
the Paleoproterozoic snowball(s).

Two points for the code: `thaw_bar` is infinite when no CO₂ thaws the
body, and the trace refuses non-finite values, so the record must be
an option or the chance 1 alone; and the model's `d⊕` (0.091 bar, about
2 My of Walker's rate) thaws far faster than the 58 My Sturtian, a
known gap of the form, which has no CO₂ sink.

### 5. The runaway branch

- **`A_rg = 1 − 4F/(S_rg S₀)`**: a `Definition:`, the albedo under
  which the plateau `F` balances the light at the runaway limit `S_rg`.
- **`REFERENCE_ALBEDO` 0.3**: not ported. Legacy rebuilt `S₀` from
  Earth's 255 K under 0.3, 1369.9 W/m² (derived); the rewrite has
  `constants::SOLAR_IRRADIANCE`, 1361 W/m² (IAU 2015 B3), a
  `Definition:`. `A_rg` round the Sun moves from 0.252 to 0.247
  (derived, plateau 283.5 W/m², `S_rg` 1.107).
- **`RUNAWAY_ALBEDO` (0, 0.9)**: a guard, `Definition:`. Over the fit's
  2600 to 7200 K, `A_rg` runs from 0.087 to 0.357 on the 283.5 W/m²
  plateau (derived); 0.9 never binds; 0 binds only for a body's own
  plateau above `S_rg S₀ / 4` (310 W/m² at 2600 K). For comparison
  Kopparapu et al. 2013 find the Sun's runaway albedo "flattens out at
  a value of 0.193" and a late M star's 0.01 to 0.1.
- **`STEAM_ALBEDO_BAR` 1 bar**: `Calibration:` kept. Kopparapu et al.
  2013 put the moist limit "at a surface temperature of 340 K" and the
  albedo's minimum "at a surface temperature of 400 K"; the saturation
  pressure of water is 0.27188 bar and 2.4577 bar there (NIST
  Chemistry WebBook's IAPWS-95 saturation table, read):
  the e-folding of the blend sits between. Searched and not found: the
  vapour column at the runaway limit as a number, in Kopparapu et al.
  2013 or 2014 or Goldblatt et al. 2013.
- **`RUNAWAY_PROBE_K` 380 K**: legacy cites Goldblatt et al. 2013 "Fig.
  1", which shows spectra (its OLR curves are Figs. 2 and 4, and the
  text gives the 282 W/m² limit, no peak temperature). The probe is
  only a shortcut (a surface whose saturated column balances there
  cannot run away; any other is scanned in full), so its value does
  not change a result: a `Definition:`, placed near the column's own
  OLR maximum (294.6 W/m² at 360 K on Earth's air, the science page),
  held by a test that the wet balance with and without the probe
  agrees.
- **`THERMOSTAT_K` 288 K**: Earth's "Average temperature: 288 K (15 C)"
  (NASA Earth fact sheet, read). Walker et al. 1981 give the mechanism,
  not a temperature (only quoted through Hoffman et al.). It is a
  `Calibration:` on Earth: searched and not found, a law for the
  temperature at which weathering regulates another planet.
- Goldblatt et al. 2013's corrigendum (doi:10.1038/ngeo2296, as a
  search reports it) changes the absorbed 294 W/m² to 286 W/m²; the 282
  W/m² limit stands.

### 6. Solver constants under the rule of #648

The rule of #648 (suggested, not yet adopted in `CLAUDE.md`): a guard fixed
by the number format or a layout is a `Definition:`; a discretisation
held by a convergence test is a `Calibration:`. Read here with one
addition: a choice that does not change a converged result (a start,
a damping, a search range that contains the optimum) is a guard.

| Constant | Legacy | Label | Test that holds it | Tier |
| --- | --- | --- | --- | --- |
| `TOLERANCE_K` | 0.01 K | Calibration | the reference climates (Earth, Titan, Triton) at a tenth of it move under 0.01 K | 1 |
| `ITERATIONS` | 60 | Definition (cap) | the reference solves stop by tolerance under it | 1 |
| `SCAN_RATIO` | 1.03 | Calibration | the wet balance at 1.01 finds the same first balance, on Earth and a sweep across `S_rg` | 3 |
| `RUNAWAY_PROBE_K` | 380 K | Definition (shortcut) | the wet balance with and without the probe agrees (Earth, wet Venus) | 1 |
| `PLATEAU_SURFACES_K` | 500 to 640 K, every 20 K | Calibration | every 10 K and to 700 K, the plateau moves under 0.5 W/m² | 3 |
| `COLLAPSE_ITERATIONS` | 100 | Definition (cap) | a collapsing Earth (1.6 AU) settles under it | 1 |
| `COLLAPSE_TOLERANCE` | 1e-4 | Calibration | at 1e-5 the collapsed temperature moves under 0.01 K | 3 |
| `PHASE_BAND` | 1 K (2d-2) | Calibration | Titan-like and Triton-like sweeps across their points settle (legacy `climate_sweep phase`) | 3 |
| `THAW_STEPS` | 12 | Calibration | at 16 steps Earth's thaw CO₂ moves under 0.1 % and its chance under 1e-3 | 3 |
| `ALBEDO_ITERATIONS` | 200 | Definition (cap) | the reference climates settle under it | 1 |
| `ALBEDO_TOLERANCE_K` | 0.1 K | Calibration | at 0.01 K the reference climates move under 0.1 K | 1 |
| `ALBEDO_DAMPING` | 0.5 | Definition (does not change the fixed point) | at 0.25 the converged climates agree within `ALBEDO_TOLERANCE_K` | 3 |
| `BRACKET_TOLERANCE_K` | `TOLERANCE_K` / 100 | Calibration (derived from `TOLERANCE_K`) | held with `TOLERANCE_K` | 1 |
| `CONDENSE_ITERATIONS` | 100 | Definition (cap) | Titan and Triton settle under it | 1 |
| `THERMOSTAT_TOLERANCE` | 1e-3 in ln CO₂ | Calibration | at 1e-4 Earth's CO₂ moves under 0.1 % and its temperature under 0.01 K | 1 |
| `GREENHOUSE_DECADES` | 4 | Definition (search range) | the maximum of the reference bodies lies inside the range | 1 |
| `GREENHOUSE_STEPS` | 18 | Calibration | at 30 steps the outer edge moves under 0.001 AU | 3 |
| thermostat floor `most · 2⁻⁶⁰` | | Definition (guard) | none needed | |

Nine `Calibration:` labels, all numerical; legacy labelled none.

### 7. #646: the methane opacity on Titan

`CH4_NEAR_IR_HALF_BAR` is already refitted in the rewrite (0.0013 bar,
2026-11-23, on the Setzmann & Wagner line, the share 0.306 of McKay,
Pollack & Courtin 1991); legacy's 0.002 was anchored on a generated
Titan. `CH4_OPACITY` (13.4) was fitted in legacy on the `titan-like`
census with the old sublimation line.

**Target**: Titan's surface, 93.65 ± 0.25 K at 1467 hPa (Fulchignoni et
al. 2005), on the sourced column of `test_points.rs` (1.467 bar, 5.65 %
of methane, effective temperature 82 K, skin 68.95 K): McKay et al.'s
82 K + 21 K greenhouse − 9 K anti-greenhouse = 94 K, the
anti-greenhouse already carried by `CH4_NEAR_IR_HALF_BAR`. **Method**:
bisect `CH4_OPACITY` until that column's surface temperature is
93.65 K, with the new methane curve and the anti-greenhouse share in
place; round to three figures; a tier-1 test holds Titan's column at
93.65 ± 0.25 K. The generated Titan through the whole chain is a
validation (94 ± 8 K, tier 2 or 3), not the target, so the opacity no
longer rests on a census. Option 2 of #646 (Lemmon's sublimation
curve) is not studied here.

### 8. #671: ices III and V

IAPWS R14-08(2011), read in the release:

| Eq. | Ice | Form | `T*` | `p*` | Range |
| --- | --- | --- | --- | --- | --- |
| 1 | Ih | `π = 1 + Σ aᵢ (1 − θ^bᵢ)` | 273.16 K | 611.657 Pa | 251.165 to 273.16 K |
| 2 | III | `π = 1 − 0.299948 (1 − θ⁶⁰)` | 251.165 K | 208.566 MPa | 251.165 to 256.164 K |
| 3 | V | `π = 1 − 1.18721 (1 − θ⁸)` | 256.164 K | 350.1 MPa | 256.164 to 273.31 K |
| 4 | VI | `π = 1 − 1.07476 (1 − θ^4.6)` | 273.31 K | 632.4 MPa | 273.31 to 355 K |
| 5 | VII | `ln π = 1.73683 (1 − θ⁻¹) − 0.0544606 (1 − θ⁵) + 8.06106e-8 (1 − θ²²)` | 355 K | 2216 MPa | 355 to 715 K |

Table 1's triple points: Ih–III–liquid 251.165 K and 208.566 MPa (the
pressure "calculated to make Eqs. (1) and (2) consistent", 0.64 % from
the measured one); III–V–liquid 256.164 K and 350.1 MPa; V–VI–liquid
273.31 K and 632.4 MPa; VI–VII–liquid 355 K and 2216 MPa. Uncertainty
3 % in pressure for eqs. 2 to 4 (Table 2). Check values (Table 3): ice
III 254.0 K → 268.685 MPa; ice V 265.0 K → 479.640 MPa; ice VI 320.0 K
→ 1356.76 MPa (eqs. 2 and 3 reproduce them, derived). `water.rs` lacks
the III–V–liquid temperature, 256.164 K.

**The stable ice at a pressure** follows from the triple points: along
the melting curve the solid in equilibrium with the liquid is Ih up to
208.566 MPa, III to 350.1 MPa, V to 632.4 MPa, VI to 2216 MPa, VII above
(Table 1 and the ranges of eqs. 1 to 5; IAPWS gives no rule beyond its
ranges). Eqs. 2 to 4 invert in closed form,
`θ = (1 − (1 − π)/a)^(1/b)`; eq. 1 keeps its bisection. Above 2216 MPa
the window would read eq. 5, valid to 715 K; whether the surface window
goes that far is the builder's choice (no planet's surface is there).

### 9. #672 and #675: tidally locked rotators

- **Kite et al. 2016** (§ II.1, eq. 1): the magma pool's radius
  `θ_p ≈ cos⁻¹((T_lo/T_ss)⁴)` with `T_ss = T⋆ (1 − α)^¼ √(r⋆/2a)
  4^¼`, which is `√2` times the global equilibrium temperature under
  the same albedo (derived); "we assume basalt-like albedo α = 0.1";
  the count, in the introduction: "103 planets have T_ss > 1673K
  (assuming albedo = 0.1)". The pool is "centered on the substellar
  point"; synchronous rotation is implied, not stated in the part read.
  For the model: `T_ss = √2 · T_eq` with the body's own Bond albedo
  (one code path; Kite's 0.1 is their assumption, the rewrite's
  regolith is 0.11), compared with `LAVA_TEMPERATURE` 1673 K for a
  locked rotator; a fast rotator keeps the mean (#675).
- **Sunlit share of the ice** (#672), a `Definition:` (Lambert's cosine
  law over a sphere). With `μ` the cosine of the angle from the
  substellar point, uniform over the sphere's area, the insolation
  normalised to a global mean of 1 is `4μ` on the day side and 0 at
  night. Ice forms first where it is coldest, from the antistellar
  point: an ice area share `a` covers `μ < 2a − 1`, and receives
  `max(0, 2a − 1)²` of the light (derived). Half the planet under ice
  gets none; a planet all ice gets all.
- **When a slow rotator stops being "fast".** No sourced criterion for
  an insolation weighting was found. Showman et al. 2013: "planets
  exhibit Ro≳1 everywhere when the rotation period exceeds ∼10 Earth
  days" (citing Del Genio & Suozzo 1987), and zonal banding holds "when
  the solar day is shorter than the atmospheric radiative time
  constant", qualitative. Yang et al. 2014 test 12 h to 365 d and find
  that "slowly rotating planets (orbital period ≈100 days or more)
  behave similarly to tidally locked planets" through their clouds; Way
  et al. 2016 (abstract), a Venus habitable "if Venus had a rotation
  period slower than about 16 Earth days". These are circulation and
  cloud results of GCMs. The insolation itself, averaged over whole
  solar days, depends on latitude only for any non-synchronous rotator
  (geometry), so the zonal weighting is not wrong for a slow rotator;
  what changes is the temperature's response, which a 0-D climate does
  not resolve. **The solver keeps the flag "locked" only.**

### 10. Test air of Mars and the Solar System bounds

- **Mars** (NASA Mars fact sheet, read, updated 19 May 2025): "Surface
  pressure: 6.36 mb at mean radius (variable from 4.0 to 8.7 mb
  depending on season)"; composition "Carbon Dioxide (CO2) - 95.1% ;
  Nitrogen (N2) - 2.59%", "Argon (Ar) - 1.94%; Oxygen (O2) - 0.16%;
  Carbon Monoxide (CO) - 0.06%"; "Average temperature: ~214 K";
  Bond albedo 0.250. Test air (derived): CO₂ 6.05 mbar, N₂ 0.165 mbar,
  O₂ 0.010 mbar (argon and CO have no field). A lander's annual mean
  (Viking, REMS) was not reached; the fact sheet's datum value is the
  global one the 0-D model needs.
- **The 210 ± 5 K bound**: no source found. The fact sheet gives
  ~214 K; 210 K is Mars's equilibrium temperature
  (`habitable-zone.md`). Legacy's Mars reached 214.5 K. **Decision
  (user, 2026-11-24):** 214 ± 5 K, `Source:` the fact sheet, with the
  test air above.
- **Earth** 288 K ("Average temperature: 288 K (15 C)", fact sheet);
  **Titan** 93.65 ± 0.25 K (Fulchignoni et al. 2005, already in
  `test_points.rs`); **Venus** pinned at 577 ± 5 K as is (#594).

### 11. The reducing-air fallback

Legacy (`mod.rs` l.876-895, `atmosphere.rs` l.1170-1185): a reducing
body is first solved with its CO₂ held back, and keeps that air only if
its climate leaves `titan_like_air`: methane left, and a total pressure
over methane's triple-point pressure (the line of the hydrocarbon
class); otherwise it is solved again with its CO₂ (a Triton keeps its
CO₂ frost). One number, methane's triple-point pressure, 0.11696 bar
(Setzmann & Wagner 1991, already in `volatiles_tests.rs`): the rewrite
reads it as `methane_saturation_pressure` at the triple-point
temperature, a `Definition:` (one code path), which needs that
temperature public. No new constant.

(Note 2026-12-10, #1187: the rewrite reads it as
`volatiles::methane_triple_pressure`, methane's saturation at the
triple-point temperature, which stays crate-private;
`methane_saturation_pressure` is now a test helper, the engines reading
the curve as `methane_saturation_bar`.)

### 12. Heat-pipe names (#670)

Text only: `tectonics::HEAT_PIPE_FLUX` (1 W/m²) becomes
`HEAT_PIPE_ONSET_FLUX`, the regime's onset (a calibration), and
`volcanoes::HEAT_PIPE_FLUX` (2.5 W/m², Io's, Moore & Webb 2013) becomes
`FULL_VOLCANISM_FLUX`, where volcanism is total. A heat pipe between
the two reads an intensity under 1 (0.83 at 1 W/m², 0.90 at 1.5 W/m²).
Updated: `planet-atmospheres.md`, `plate-tectonics.md`, `volcanoes.md`.

## Summary

| Item | Legacy | Value for 2d-3a | Tag | Source, reach |
| --- | --- | --- | --- | --- |
| Outer-edge fit | 2014 set in `habitable_fluxes`; 2013 v2 in tests | 0.356, 6.171e-5, 1.698e-9, −3.198e-12, −5.575e-16 | `Source:` | Kopparapu et al. 2014 (read) |
| Albedo at the maximum greenhouse | 0.42 ± 0.04 | not a bound | | Kopparapu et al. 2013 Fig. 5b only (read) |
| Outer edge round the Sun | 1.535 ± 0.005 AU | tier-3 test against the 2014 fit, gap a departure | | user decision 2026-11-24 |
| `condense` | N₂, CH₄ | same | `Definition:` | phase equilibrium; `SEA_METHANE_SHARE` study 24 |
| `N2_ICE_EMISSIVITY` | 0.89, calibration | 0.80 | `Source:` | Lellouch et al. 2011 via Meza et al. 2019 (read) |
| `FROST_ALBEDO` | 0.75, calibration on Pluto | 0.75 | `Calibration:` on Triton's 38 ± 1 K | Tryka et al. 1993, 1994 (records) |
| Snowball target | "a tenth" | 0.014 (0.013-0.016) | target of a calibration | Hoffman et al. 2017 (read) |
| `SNOWBALL_WARM_BAR` | 0.8 bar | refit, about 6.4 bar with legacy's `d⊕` (about 7× rarer snowballs near 1 AU) | `Calibration:` | method above |
| `A_rg` | | `1 − 4F/(S_rg S₀)` | `Definition:` | |
| `REFERENCE_ALBEDO` | 0.3 | not ported; `SOLAR_IRRADIANCE` | `Definition:` | IAU 2015 B3 |
| `RUNAWAY_ALBEDO` | (0, 0.9) | same | `Definition:` (guard) | |
| `STEAM_ALBEDO_BAR` | 1 bar | 1 bar | `Calibration:` | Kopparapu 2013 temperatures + NIST saturation (read) |
| `RUNAWAY_PROBE_K` | 380 K | 380 K | `Definition:` (shortcut) | the column's own maximum |
| `THERMOSTAT_K` | 288 K | 288 K | `Calibration:` on Earth | NASA Earth fact sheet (read) |
| `CH4_OPACITY` | 13.4 | refit on Titan's column | `Calibration:` | Fulchignoni et al. 2005; McKay et al. 1991 |
| Ice III melting | | eq. 2: 0.299948, 60; 251.165 K, 208.566 MPa | `Source:` | IAPWS R14-08 (read) |
| Ice V melting | | eq. 3: 1.18721, 8; 256.164 K, 350.1 MPa | `Source:` | IAPWS R14-08 (read) |
| Locked lava test | mean | `√2 T_eq` | `Definition:` | Kite et al. 2016 eq. 1 (read) |
| Locked ice sunlit share | | `max(0, 2a − 1)²` | `Definition:` | geometry |
| Rotation criterion | | none; flag "locked" only | | searched, not found |
| Mars test air | `MARS_CO2_FACTOR` | 6.36 mbar, 95.1 % CO₂, 2.59 % N₂, 0.16 % O₂ | `Source:` | NASA Mars fact sheet (read) |
| Mars bound | 210 ± 5 K | 214 ± 5 K | `Source:` | NASA Mars fact sheet (read) |
| Reducing-air fallback | `METHANE_TRIPLE_BAR` | methane saturation at its triple point | `Definition:` | Setzmann & Wagner 1991 |
| Solver constants | unlabelled | 9 `Calibration:`, 8 `Definition:` | | rule of #648 |

## New calibrations

Physical: none new. Kept or refitted: `FROST_ALBEDO` (new target:
Triton's temperature), `SNOWBALL_WARM_BAR` (new target, about eight
times larger), `STEAM_ALBEDO_BAR`, `THERMOSTAT_K`, `CH4_OPACITY` (new
target: the sourced column). One leaves the list: `N2_ICE_EMISSIVITY`
becomes a source. Numerical, newly labelled: nine (part 6). Together
over the design's limit of two: reported to the user before the code.

## Contradictions found

- Legacy's snowball history ("about a tenth") against Hoffman et al.
  2017 (1.4 % dated).
- Legacy's test coefficients (Kopparapu 2013 v2, pre-erratum) against
  its own `habitable_fluxes` (2014).
- Legacy's `RUNAWAY_PROBE_K` cites Goldblatt et al. 2013 "Fig. 1",
  which shows spectra, not the OLR curve.
- The spec keeps "Kopparapu's edges" as bounds, while the frozen edge
  tests pin the model's 1.535 AU, 16 to 25 % off every published set.
- The Mars bound 210 K against the fact sheet's ~214 K.
- Legacy's Triton pair (0.75, 0.89) puts Triton at 37.0 K, not 38 K,
  without its internal heat (derived).

## Decisions (user, 2026-11-24)

- Snowball target: the dated episodes only, `f⊕` = 0.014 (0.013 to
  0.016); `SNOWBALL_WARM_BAR` about 6.4 bar by the method of part 4;
  snowballs about seven times rarer near 1 AU than in legacy.
- Outer edge: a tier-3 heavy test against Kopparapu et al. 2014, the
  gap (+19 % in flux) a documented departure held by #595; no
  frozen bound on the code's output; the 0.42 albedo and 1.535 AU are
  not ported as bounds.
- Mars: 214 ± 5 K (NASA fact sheet), test air 6.36 mbar, 95.1 % CO₂,
  2.59 % N₂, 0.16 % O₂.
- Triton: `FROST_ALBEDO` 0.75 (`Calibration:` on Triton's 38 K) and
  `N2_ICE_EMISSIVITY` 0.80 (`Source:` Lellouch et al. 2011 via Meza et
  al. 2019).
- NH₃: frozen by the cold trap only, as in legacy.
- The ten numerical `Calibration:` labels of part 6: reported, no
  objection.

## Searched and not found

- The Bond albedo at the maximum greenhouse as a number (only Fig. 5b).
- The water vapour column at the runaway limit, in Kopparapu et al.
  2013, 2014 or Goldblatt et al. 2013.
- A law for the regulated temperature of a planet other than Earth.
- A snowball frequency for any planet but Earth; the length of the
  Paleoproterozoic snowball(s).
- A rotation period, or a nondimensional number, past which a 0-D
  climate should switch from a zonal to a substellar weighting.
- A lander's annual-mean surface pressure of Mars (Viking, REMS).
- A source for the 210 K Mars bound.
- The full texts of Hillier et al. 1990, 1991, Stansberry et al. 1996.

## After execution (2026-11-24)

What changed after this study was written, in the code and on the
science page (`planet-atmospheres.md`, "The climate solver of the
rewrite"). The page and the code agree; where this study disagrees with
the list below, the list holds.

- **`SNOWBALL_WARM_BAR`**: 12.4 bar, not "about 6.4 bar". The rewrite's
  solver gives `d⊕` = 0.1788 bar (thaw 0.180748 bar at 13 steps, frozen
  at 0.001986 bar), twice legacy's 0.091 bar; with volcanism 0.506064
  (`rate⊕` 1.012128), `W` = 12.44, kept to three figures as 12.4 bar. An
  earlier pass at 12 thaw steps gave 12.5 bar. Earth's chance is
  0.01404, inside Hoffman et al. 2017's 0.013 to 0.016. By Walker et
  al. 1981's rate (1 bar in 20 My) 12.4 bar is about 250 My of today's
  outgassing per temperate phase, not "about 130 My".
- **`THAW_STEPS`**: 13, not 12. At 16 steps Earth's thaw CO₂ moves by
  +0.165 % from 12 steps and +0.063 % from 13 (0.180932, 0.180748 and
  0.180634 bar), so 13 is the smallest count under the 0.1 % row.
- **Number of `Calibration:` labels in part 6**: ten, as the table and
  the decisions say, not nine; the summary line "9 Calibration, 8
  Definition" is stale.
- **`A_rg`** (part 5): about 0.23 round the Sun and 0.07 to 0.34 over
  the fit (0.2302 at 5772 K, 0.0674 at 2600 K, 0.3432 at 7200 K), on the
  rewrite's 289.7 W/m² plateau, not about 0.247 and 0.087 to 0.357 on
  283.5 W/m².
- **The outer-edge gap** (part 1 and the decisions): measured on the
  rewrite's column, +22.9 % in flux round the Sun (1.513 AU), +24.0 % at
  4500 K and +19.9 % at 3300 K, not +19 % on legacy's column. The tier-3
  test is `outer_edge_against_kopparapu_2014`; the cause stays in #595.
- **The N₂ vapour pressure** (part 2): the Antoine curve is gone. The
  rewrite uses Span et al. 2000's ancillary (eq. 4,
  `volatiles::nitrogen_saturation_pressure`), within 0.021 % of the
  paper's table from 63.151 to 120 K. It leaves a 0.27 % step at 63.14 K
  against the liquid curve (0.056 % from the two triple pressures, the
  rest the curve's slope); Angus's switch is kept.
- **`CH4_OPACITY`** (part 7): 15.1, which puts Titan's column at
  93.60 K.
- **Titan's validation** (parts 2 and 10): runs on the measured air plus
  a 0.5 bar methane surplus. The reference Titan settles at 104.8 K
  because its upstream nitrogen inventory is 2.876 bar against 1.384 bar
  measured (#679).
- **Earth's 280 ppm check**: runs on the measured air. Its O₂ comes from
  life, so the O₂ re-solve of the reference air waits for 2d-4 (#659).
- **The column's clear-sky OLR** on measured air is +7 W/m² over CERES
  (274.9 against 267.9 W/m²): #680.
- **The Frozen state's plates condition** (`branches.rs`, `solve_with`):
  a body is Frozen only with plates; the study did not record it.
- **The late-Archean absolute window** (270 to 290 K, legacy's) is
  dropped: no source was found. The sourced warming is kept, band 3 to
  6 K around Goldblatt et al. 2009's 4 to 5 K 1-D range.
- **The nitrogen triple-point sweep** (part 2): the rewrite is bistable
  there, 59.77 K (frost) against 63.15 K (liquid) at +0.24 % of flux,
  not legacy's 1 K band; the test explains the jump by the phases'
  albedo and emissivity instead of bounding it.
- **#593 lever 2** (one maximum-greenhouse search per body): the off
  path now reproduces legacy and the departure is measured at 0 K and
  0.0000 AU on the outer edge, 4e-11 K at 9.57 AU, on Earth under
  Titan's methane. No regulated body has a condensing air: 288 K is
  above the critical points of methane and nitrogen.
- **Venus's 577 K pin** moves from tier 1 to the tier-2 net in 2d-4: it
  is the model's own output (#594), and tier 1 keeps the sourced Bond
  albedo 0.76 ± 0.05 and the absence of liquid.
- **`THERMOSTAT_TOLERANCE`** (part 6): the criterion is the temperature
  under 0.01 K only; the 0.1 % on Earth's CO₂ is the tolerance's own
  size (1e-3 in `ln CO₂`).
- **Sources**: Lellouch et al. 2011 is *Icarus* 214, 701 (Pluto's and
  Charon's thermal properties from Spitzer); Tryka et al. 1994 is
  *Icarus* 112, 513 (nitrogen ice on Pluto).

## Venus in planet PR 2d-4 (2026-11-27)

Venus's 577 K did not move to the tier-2 net. Planet PR 2d-4 (decision
D4 of its plan) keeps it a printed tier-3 number, not a pin: tier 2
asserts only on the shared reference systems, and Venus is not one of
them. `venus_prints_its_temperature` prints 579.282 K (release, with
2d-4's chain and #783's near infrared), and tier 1 keeps the sourced Bond albedo and the absence
of liquid (`docs/science/planet-atmospheres.md`, #594).

## Seasonal profile in #796 (2026-11-30)

The annual energy balance profile of #796 (study 42) refits
`SNOWBALL_WARM_BAR` again, from 13.2 to **7.76 bar** by weight. The
reference Earth now freezes with 0.013241 bar of CO₂ by weight (it was
0.010605) and thaws at 0.124819 bar (it was 0.200121), so `d⊕` =
0.1116 bar (0.111578, against 0.1895) and, with `rate⊕` 1.012128, `W`
= 7.764. Earth's chance is 0.01401 under 7.76 bar, inside Hoffman et
al. 2017's 0.013 to 0.016; it was 0.00828 under 13.2 bar. Two causes:
the profile makes the 288 K Earth brighter, so its thermostat holds
more CO₂; and the snowball leaves global ice at its own `T_cov` (about
249 K) rather than the fixed `ICE_COVERED_TEMPERATURE` (about 254 K),
so it thaws with less. By Walker et al. 1981's rate, 7.76 bar is about
155 My of today's outgassing per temperate phase (a partial pressure
of 7.39 bar in the chain Earth's air). The science page,
`planet-atmospheres.md` ("Calibration of `SNOWBALL_WARM_BAR`"), holds
the values.

## Earth's reference air in #1229 (2026-12-10)

The plateau's air became the CIPM-2007 air (argon included) at the
weight of Earth's dry air ([study 77](77-earth-reference-air)):
`EARTH_MOIST_PLATEAU` is 289.716 W/m² (289.7107 before), and round the
Sun (5772 K) `A_rg` is 0.2301 on both airs; the 0.2302 of "After
execution" above was already off by one in the last digit. The range
over the fit, about 0.07 to 0.34, holds.

## Sources

- Buratti, B. J. et al. 2017, Global albedos of Pluto and Charon from
  LORRI New Horizons observations, Icarus 287, 207,
  doi:10.1016/j.icarus.2016.11.012, arXiv:1604.06129 (abstract).
- Bertrand, T. et al. 2022, Volatile transport modeling on Triton with
  new observational constraints, Icarus 373, 114764,
  doi:10.1016/j.icarus.2021.114764, arXiv:2110.11992 (abstract).
- Fulchignoni, M. et al. 2005, In situ measurements of the physical
  characteristics of Titan's environment, Nature 438, 785,
  doi:10.1038/nature04314 (as `test_points.rs` cites it).
- Goldblatt, C., Robinson, T. D., Zahnle, K. J. & Crisp, D. 2013, Low
  simulated radiation limit for runaway greenhouse climates, Nature
  Geosci. 6, 661, doi:10.1038/ngeo1892 (accepted manuscript, read);
  corrigendum doi:10.1038/ngeo2296 (search record).
- Hillier, J. et al. 1990, Voyager disk-integrated photometry of
  Triton, Science 250, 419, doi:10.1126/science.250.4979.419 (abstract
  record).
- Hillier, J., Helfenstein, P., Verbiscer, A. & Veverka, J. 1991,
  Voyager photometry of Triton: haze and surface photometric
  properties, J. Geophys. Res. 96, doi:10.1029/91JA01736 (abstract
  record).
- Hoffman, P. F. et al. 2017, Snowball Earth climate dynamics and
  Cryogenian geology-geobiology, Sci. Adv. 3, e1600983,
  doi:10.1126/sciadv.1600983 (read, PMC5677351).
- IAPWS R14-08(2011), Revised release on the pressure along the melting
  and sublimation curves of ordinary water substance (read); Wagner,
  W., Riethmann, T., Feistel, R. & Harvey, A. H. 2011, J. Phys. Chem.
  Ref. Data 40, 043103, doi:10.1063/1.3657937 (not read).
- Kite, E. S., Fegley, B., Schaefer, L. & Gaidos, E. 2016,
  Atmosphere-interior exchange on hot, rocky exoplanets, ApJ 828, 80,
  doi:10.3847/0004-637X/828/2/80, arXiv:1606.06740 (read, § I-II.1).
- Kopparapu, R. K. et al. 2013, Habitable zones around main-sequence
  stars: new estimates, ApJ 765, 131, doi:10.1088/0004-637X/765/2/131,
  arXiv:1301.6674v2 (read); erratum ApJ 770, 82,
  doi:10.1088/0004-637X/770/1/82 (read).
- Kopparapu, R. K. et al. 2014, Habitable zones around main-sequence
  stars: dependence on planetary mass, ApJL 787, L29,
  doi:10.1088/2041-8205/787/2/L29, arXiv:1404.5292v2 (read).
- McKay, C. P., Pollack, J. B. & Courtin, R. 1991, The greenhouse and
  antigreenhouse effects on Titan, Science 253, 1118,
  doi:10.1126/science.11538492 (abstract, study 19).
- Meza, E. et al. 2019, Pluto's lower atmosphere and pressure
  evolution from ground-based stellar occultations, 1988-2016, A&A,
  arXiv:1903.02315 (read, § 4).
- NASA NSSDC planetary fact sheets: Mars (updated 19 May 2025), Earth
  (15 November 2024), Neptune, Pluto (read).
- NIST Chemistry WebBook, water, saturation properties at 340 and
  400 K (read).
- Showman, A. P., Wordsworth, R. D., Merlis, T. M. & Kaspi, Y. 2013,
  Atmospheric circulation of terrestrial exoplanets, arXiv:1306.2418
  (read, § 2).
- Stansberry, J. A., Pisano, D. J. & Yelle, R. V. 1996, The emissivity
  of volatile ices on Triton and Pluto, Planet. Space Sci. 44, 945,
  doi:10.1016/0032-0633(96)00001-3 (abstract excerpts).
- Tryka, K. A. et al. 1993, Spectroscopic determination of the phase
  composition and temperature of nitrogen ice on Triton, Science 261,
  751, doi:10.1126/science.261.5122.751 (abstract record); Tryka, K. A.
  et al. 1994, Icarus 112, 513 (abstract record).
- Walker, J. C. G., Hays, P. B. & Kasting, J. F. 1981, A negative
  feedback mechanism for the long-term stabilization of Earth's surface
  temperature, J. Geophys. Res. 86, 9776, doi:10.1029/JC086iC10p09776
  (quoted through Hoffman et al. 2017).
- Way, M. J. et al. 2016, Was Venus the first habitable world of our
  solar system?, Geophys. Res. Lett., arXiv:1608.00706 (abstract).
- Yang, J., Boué, G., Fabrycky, D. C. & Abbot, D. S. 2014, Strong
  dependence of the inner edge of the habitable zone on planetary
  rotation rate, ApJL 787, L2, arXiv:1404.4992 (read).
