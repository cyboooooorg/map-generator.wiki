# Study: the heat capacity of the air's gases with temperature

> Written 2026-11-30 for issue #828, before W3a (#797; roadmap track
> #602). Planning W3a found that `science` takes each gas's molar heat
> capacity at 298.15 K, so the dry lapse `g / c_p` of a CO₂ air at Mars's
> 200 K is 4.4 K/km in the code against the 5.05 K/km of the model study
> 43's `γ` was read from (Forget et al. 2013). The same constant feeds
> the dry adiabat of the radiative-convective column and the energy
> balance model. This study settles the law that replaces it, its range,
> and the temperature each use reads it at. The reader's article will be
> a new `docs/science` page, with the lapse rate of
> `docs/science/surface-temperature.md` updated.
>
> The user chose on 2026-11-30 to handle it before W3a, and the form of
> the law: the NIST-JANAF tables interpolated (option A, against Shomate
> fits per range or a power law). The temperatures each use reads `c_p`
> at (§ 4) and water's move to its table (§ 2) were my proposals; the
> user validated both on 2026-11-30, after the branch review.

## Purpose and method

Today (`crates/science/src/radiation/gases.rs:348-372`) each dry gas has
one molar heat capacity, its value at 298.15 K (CH₄'s 35.69 is a
WebBook value, 0.14 % above JANAF's 35.639): N₂ 29.12, CO₂ 37.13,
CH₄ 35.69, NH₃ 35.65, SO₂ 39.87, O₂ 29.38, Ar 20.786 J mol⁻¹ K⁻¹. Only
water vapour varies (`steam_cp`, the WebBook's Shomate fits from 500 K,
used below their range down to 200 K). Four uses read the constants:

- the column's dry adiabat, `d ln T / d ln p = R / c_p`, integrated
  step by step (`column.rs`, the lapse of a step mixes the dry air's
  `c_p` and the vapour's `steam_cp(T)` by their shares);
- the energy balance model's atmospheric heat capacity `c_p p / g`
  (`energy_balance::seasonal::Columns::of`) and its diffusion scaling
  by the ratio of `c_p` to Earth's (`energy_balance::diffusion`);
- the condensing pseudo-adiabats of the column (`column.rs`,
  `water_lapse`, `co2_lapse` and `n2_lapse`), which take the
  condensable's heat capacity (`steam_cp(T)`, `CO2_HEAT_CAPACITY`,
  `N2_HEAT_CAPACITY`) and the rest of the air's (`air.cp`,
  `cp_without_co2`, `cp_without_n2`);
- W3a's surface lapse `Γ_s = γ(p_s) g / c_p` (study 43).

Sources were read in two passes: the NIST-JANAF tables as text from
janaf.nist.gov and the WebBook's Shomate blocks, then the climate papers
that quote a `c_p` or a dry lapse. What was not read is said under
Sources.

## 1. How much the heat capacity moves

The NIST-JANAF Thermochemical Tables (Chase 1998) give the ideal-gas
`C_p°` of each gas from 100 to 6000 K, every 100 K above 300 K, with
rows at 100, 200, 298.15 and 300 K (and 250 K, 350 K, 450 K for some).
Their values at 298.15 K are the code's constants, CH₄ aside (35.639
against the code's 35.69).

| Gas (table) | 100 K | 200 K | 298.15 K | 500 K | 1000 K | 2000 K |
| --- | --- | --- | --- | --- | --- | --- |
| CO₂ (C-095) | 29.208 | 32.359 | 37.129 | 44.627 | 54.308 | 60.350 |
| N₂ (N-023) | 29.104 | 29.107 | 29.124 | 29.580 | 32.697 | 35.971 |
| O₂ (O-029) | 29.106 | 29.126 | 29.376 | 31.091 | 34.870 | 37.741 |
| CH₄ (C-067) | 33.258 | 33.473 | 35.639 | 46.342 | 71.795 | 94.399 |
| NH₃ (H-083) | 33.284 | 33.757 | 35.652 | 42.048 | 56.491 | 72.833 |
| SO₂ (O-034) | 33.526 | 36.372 | 39.878 | 46.576 | 54.484 | 58.229 |
| Ar (Ar-001) | 20.786 | 20.786 | 20.786 | 20.786 | 20.786 | 20.786 |
| H₂O (H-064) | 33.299 | 33.349 | 33.590 | 35.226 | 41.268 | 51.180 |

In J mol⁻¹ K⁻¹. CO₂'s heat capacity at 200 K is 0.871 of its 298 K
value, at 100 K 0.787; at Venus's 737 K it is 1.35 times it (derived,
the 700 and 800 K rows interpolated). N₂ moves by 0.06 % and O₂ by
0.9 % between 200 and 300 K (derived): Earth's and Titan's airs barely change, CO₂
airs, cold or hot, do.

The rise above about 100 K is the vibrations. The tables are computed
from molecular constants, and a rigid rotor with harmonic vibrations
reproduces them: with CO₂'s fundamentals, 1333, 2349 and 667 cm⁻¹ (the
last doubly degenerate; CCCBDB, after Herzberg 1945), `7/2 R` plus four
Einstein terms gives 29.205, 32.362 and 37.147 at 100, 200 and
298.15 K against the table's 29.208, 32.359 and 37.129 (derived, 0.05 %).

## 2. The law: the tables, interpolated

**User's choice of 2026-11-30.** Each gas's `c_p(T)` is its JANAF
column, linear in `T` between rows. One source and one method for every
gas, the values those of the source.

- **Water too** *(my call)*: `steam_cp` moves from the WebBook's Shomate
  fit (a fit of the same tables from 500 K) to the H-064 column, so the
  vapour has one method with the rest and a sourced value below 500 K,
  where the fit was used outside its range. The two agree from 298 to
  500 K (33.597 against 33.596 at 300 K), but below, where the fit was
  extrapolated and then held under 200 K, it is 1.2 % high at 200 K
  (33.763 against 33.349) and 1.4 % at 100 K (against 33.299, derived).
- **Below 100 K**, the first row, the value at 100 K is held. Above
  about 100 K a molecule's rotations are fully excited and its heat
  capacity is the classical `7/2 R` = 29.10 J mol⁻¹ K⁻¹ of a linear
  molecule or `4 R` = 33.26 of a nonlinear one, plus vibrations, which
  only fall below 100 K. Díaz et al. (2022) take the same ideal-gas
  `(5 + f_r) R / 2` for Titan's N₂ at 94 K. The 100 K rows exceed that
  plateau by 0.003 (N₂), 0.11 (CO₂), 0.27 (SO₂) J mol⁻¹ K⁻¹ (derived),
  so holding them overstates `c_p` below 100 K by at most 0.8 % (SO₂).
  Rotation freezes only near the rotational temperatures, a few kelvin
  for these molecules, far below any surface the app makes.
- **Above 6000 K**, the last row, the value is held, as `steam_cp` does
  today. JANAF's NH₃ is already flat above 5100 K in the table.
- **Between rows.** The widest gap where the curve bends is 100–200 K
  (no 150 K row). Against the harmonic model of § 1, linear
  interpolation there overstates CO₂'s `c_p` by up to 0.55 J mol⁻¹ K⁻¹
  at 145 K (1.8 %), SO₂'s by 0.7 %, NH₃'s by 0.6 % (derived); between
  200 and 298.15 K by under 0.2 % for CO₂ (under 0.9 % for NH₃). That is
  0.09 K/km on a cold CO₂ world's 5 K/km, kept as a departure, not
  corrected.

A mixture's molar heat capacity stays the mean of its gases' weighted by
their partial pressures (their mole fractions), each now at `T`; its
specific heat is that over the mixture's molar mass. The vapour keeps
its own share in the column, as today.

## 3. Check values it was not fitted on

- **Mars.** Forget et al. (2013) take `c_p` = 735.9 J kg⁻¹ K⁻¹ for CO₂
  (their eq. 3) and quote a "theoretical dry atmospheric lapse rate
  equal to −5.05 K/km in our model". They give no temperature for it;
  CO₂'s table value at 200 K over its molar mass is 735.3 (derived), so
  theirs is CO₂'s near 200 K, an inference; with Mars's 3.73 m s⁻² the law gives
  5.07 K/km, today's constant 4.42. Leovy (2001, Table 1) gives 4.3 K/km
  for Mars, but with a round `c_p` of 860, close to the 298 K value: it
  is not a check of the temperature dependence.
- **Titan.** Charnay & Lebonnois (2012) quote Voyager 1's radio
  occultation: a lapse "close to the dry adiabatic value (−1.31 K km⁻¹)
  below 3.5 km". N₂ held at its 100 K value, 1038.9 J kg⁻¹ K⁻¹, with
  Titan's 1.354 m s⁻² gives 1.30 K/km (derived). Díaz et al. (2022)
  find 1.3 K/km for the ideal gas and 1.38 observed.
- **Venus.** Lebonnois et al. (2010) give the Venus International
  Reference Atmosphere's `c_p` (Seiff et al. 1985): "from 738 J/kg/K at
  100 km altitude to 1181 J/kg/K near the surface". The law gives
  1142 J kg⁻¹ K⁻¹ at 737 K for pure CO₂ (derived), 3 % under VIRA's real
  air, so `g / c_p` = 7.8 K/km near the surface where the constant gave
  10.5. The 3 % is derived (1181 against 1142); Venus's air is not an
  ideal gas (Dutt & Limaye 2018, who do not give this figure), already
  a departure of `surface-temperature.md`.
- **Earth.** Earth's air (0.78 N₂, 0.21 O₂, 400 ppm CO₂) at 288 K has
  29.17 J mol⁻¹ K⁻¹ against 29.18 at 298.15 K (derived, 0.035 %): the
  calibrations made on Earth do not move.

## 4. Which temperature each use reads (user, 2026-11-30)

- **The column's dry adiabat**: the local temperature of each step,
  `d ln T / d ln p = R / c_p(T)`, as the vapour's term already does.
  Lebonnois et al. (2010) integrate the same relation for Venus with a
  `c_p(T)`. This changes every climate with a CO₂ troposphere that is
  far from 298 K: a hot dense CO₂ air gets a flatter adiabat.
- **The condensing pseudo-adiabats** (CO₂ and N₂ found by mapgen1's
  review, water by the coherence check of the docs PR): the
  condensable's `c_p` and the rest of the air's, both at the step's local
  temperature, like the dry term. CO₂ condenses at about 150 to 195 K,
  where its table value (30.8 to 32.2 J mol⁻¹ K⁻¹, interpolated) is 13 to
  17 % under the 37.13 used today, so cold CO₂ worlds move more through
  this term than through the dry adiabat. N₂ condenses near 60–80 K,
  where its value is held at 29.104, 0.05 % under the code's 29.12. No check value
  was found: the sources read tabulate no condensing lapse of a CO₂ air
  (Kasting 1991, which the column follows, was not read).
- **W3a's `Γ_s`**: `c_p` at the planet's global mean surface
  temperature, one lapse rate per planet. Forget et al.'s single `c_p`
  is its value at Mars's surface temperature, and `γ` is a ratio to
  their `g / c_p`; study 43 already keeps one lapse rate for the whole
  year and everywhere. A `c_p` per cell and step was not found in any
  source, and would make the mean check of W3a depend on the map.
- **The energy balance**: the atmospheric heat capacity
  (`Columns::of`) and the diffusion (`diffusion`) take no temperature
  today. They get the global mean surface temperature their caller
  already holds (`ClimateBody::annual(t, air)` and `zonal(t, air)` in
  `system`): the `t` of the column's balance, not a result of the energy
  balance itself, so no new fixed point appears. Earth's reference in
  the diffusion's ratio stays at 298.15 K (`EARTH_AIR`'s `c_p` there):
  at Earth's mean it would differ by 0.035 % (§ 3), not worth a sourced
  Earth temperature (mapgen1's review).

## 5. What it changes, and what is left

- The system engine's output moves wherever a CO₂-rich air is far from
  298 K: the column's dry adiabats (Venus, CO₂ steam airs), its CO₂
  pseudo-adiabat (cold CO₂ worlds, the larger change there), and the
  energy balance's capacity. `system::ENGINE_VERSION` bumps: mapgen3
  reserved 7 for #793, which changes the same climate solver, so the
  science PR takes 8 and is built on #793 once it is merged. It
  measures the change with `mise run test:heavy` and the census of the
  reference planets.
- **Cost.** `DryAir::of` computes `c_p` once per column today; with
  `c_p(T)` it is read at every step of the integration, inside the
  solver #793 made cheaper. The PR measures tier 1 against its budget.
- **Expected on Venus**: a flatter near-surface adiabat lowers the
  surface temperature reached from the same emission level. The column's
  Venus is already short (577 K against 737 K, issue #594): the PR
  measures how far it moves, and #594 gets the number.
- The departures: linear interpolation in the 100–200 K gap (1.8 % on
  CO₂ at worst), the plateau below 100 K (0.8 % at worst), ideal gases
  (Venus 3 %).

## Sources

1. Chase, M. W. 1998, *NIST-JANAF Thermochemical Tables*, 4th ed., J.
   Phys. Chem. Ref. Data Monograph 9. Read: tables C-095 (CO₂), N-023
   (N₂), O-029 (O₂), C-067 (CH₄), H-083 (NH₃), O-034 (SO₂), Ar-001
   (Ar), H-064 (H₂O), as text from <https://janaf.nist.gov/tables/>,
   2026-11-30, the `Cp` column from 100 to 6000 K.
2. NIST Chemistry WebBook, SRD 69, gas-phase heat capacity (Shomate
   equation) of the same gases, after Chase 1998. Read, 2026-11-30: the
   Shomate fits of CO₂, CH₄, NH₃ and SO₂ start at 298 K, those of N₂
   and O₂ at 100 K.
3. NIST Computational Chemistry Comparison and Benchmark Database
   (CCCBDB), experimental vibrational frequencies of CO₂ (after
   Herzberg 1945), SO₂, NH₃ and H₂O. Read, 2026-11-30.
4. Forget, F., Wordsworth, R., Millour, E., Madeleine, J.-B., Kerber,
   L., Leconte, J., Marcq, E. & Haberle, R. M. 2013, "3D modelling of
   the early Martian climate under a denser CO₂ atmosphere:
   Temperatures and CO₂ ice clouds", *Icarus* 222, 81 (arXiv
   1210.4216). Read, in part: eq. 3 (`c_p` = 735.9) and the surface
   lapse rate.
5. Leovy, C. 2001, "Weather and climate on Mars", *Nature* 412, 245.
   Read, Table 1.
6. Lebonnois, S., Hourdin, F., Eymet, V., Crespin, A., Fournier, R. &
   Forget, F. 2010, "Superrotation of Venus' atmosphere analyzed with a
   full general circulation model", *J. Geophys. Res.* 115, E06006,
   doi:10.1029/2009JE003458. Read, section 2 (`c_p` from VIRA, its
   fit, the potential temperature with `c_p(T)`).
7. Charnay, B. & Lebonnois, S. 2012, "Two boundary layers in Titan's
   lower troposphere inferred from a climate model", *Nature Geosci.*,
   doi:10.1038/ngeo1374. Read, introduction (Voyager 1's dry adiabatic
   value).
8. Díaz, B., García-Ariza, M. Á. & Ramírez, J. E. 2022, "Adiabatic
   lapse rate of real gases" (arXiv 2203.12040). Read, in part
   (Titan's ideal-gas and observed lapse).
9. Dutt, A. & Limaye, S. S. 2018, "Adiabatic lapse rate and static
   stability in the Venus atmosphere calculated from real gas mixture
   models" (arXiv 1806.06835). Read, in part (introduction,
   Fig. 6).

Not read: Seiff et al. 1985 (VIRA, quoted through Lebonnois et al.
2010); Pierrehumbert 2010, *Principles of Planetary Climate* (no copy
reached); Zurek 1992 and Haberle et al. 2017 for Mars. Nothing is quoted
from them.
