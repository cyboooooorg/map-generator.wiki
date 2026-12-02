# Study: Köppen-Geiger on a year that is not Earth's (issue #827)

Issue: [#827](https://github.com/cyboooooorg/map-generator/issues/827),
for W4a ([#861](https://github.com/cyboooooorg/map-generator/issues/861)),
the Köppen-Geiger class per cell of the map. Track T0
([#602](https://github.com/cyboooooorg/map-generator/issues/602)).
Reference page:
[What climate class is it, on a year that is not Earth's?](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/climate-classes.md).

## Purpose and method

The map's climate (W3, studies 42 to 44) gives every cell a temperature
and a precipitation in twelve season steps. Each step is a twelfth of
the planet's own orbit, equal in time, the first starting at the
northern spring equinox (`SEASON_STEPS`, `Seasons` in
`science::energy_balance`). Köppen-Geiger is written in Earth's calendar
months: "at least 4 months above 10 °C", "the driest month in summer",
"the summer half-year", millimetres per month and per year. On Earth a
step is a month to within the offset of the equinox. Elsewhere a step
lasts 3 Earth days on a 40-day year, 57 on Mars and 2.5 years on a
30-year orbit, and the question of #827 is what each criterion should
then mean.

Method:

1. Read the published definitions in full (Peel et al. 2007, Beck et
   al. 2018, Beck et al. 2023) and note what each criterion counts:
   annual values, single-month extremes, a number of months, a half-year.
2. Search what the literature does with a classification of this kind
   off Earth: exoplanet climate models, Mars, Titan, paleoclimate.
3. Search the biology behind the counted durations.
4. Put the choices to the user, then write down the rules that W4a
   implements.

Every claim below says what it rests on. Where a source could not be
read, the study says so and relies on nothing from it.

## 1. The classification

### What is known

The modern Köppen-Geiger classification has three published versions.

- **Peel, Finlayson & McMahon (2007)**, Table 1 (p. 1636), read in full.
  Its text (p. 1637) gives the order: "the B climates must be
  identified first", since every arid place also meets one of the
  temperature criteria; A, C, D and E then exclude each other and use
  temperature only.
- **Beck et al. (2018)**, Table 2, and **Beck et al. (2023)**, Table 1,
  both read in full. They follow Peel with the same numbers and two
  changes: every class other than B is written "Not (B) & …", so B's
  precedence is explicit, and E is Thot ≤ 10 °C instead of Peel's
  < 10 °C, which closes Peel's gap at exactly 10 °C (C and D need
  Thot > 10). Beck states that s and w are made mutually exclusive.
  Against Köppen (1936) Beck lists three differences: the C/D boundary
  at 0 °C instead of −3 °C (after Russell 1931), the arid subtypes set
  by 70 % of the precipitation in summer or winter, and s and w made
  exclusive.
- **Kottek et al. (2006)**, the version the legacy biome rules cite
  (`axial-tilt-climate.md`, `rain-shadows.md`), puts the C/D boundary
  at −3 °C and keeps As. Its PDF could not be read for this study (the
  publisher shows the abstract; the mirrors refused the connection).
  Only a secondary table of it was seen (EFSA 2026, which prints the
  Kottek and Beck 2023 criteria side by side). Nothing below relies on
  Kottek.

The Beck et al. (2023) criteria, Table 1 and its footnotes. T in °C,
monthly precipitation in mm per month, MAP in mm per year:

| Symbol | Meaning |
| --- | --- |
| MAT | mean annual air temperature |
| MAP | mean annual precipitation |
| Thot, Tcold | air temperature of the warmest, coldest month |
| Tmon10 | number of months with air temperature above 10 °C |
| Pdry | precipitation of the driest month |
| Psdry, Pswet | precipitation of the driest, wettest month in summer |
| Pwdry, Pwwet | precipitation of the driest, wettest month in winter |
| Pthreshold | 2 × MAT if more than 70 % of the precipitation falls in winter; 2 × MAT + 28 if more than 70 % falls in summer; 2 × MAT + 14 otherwise |
| Summer, winter | the six-month period that is warmer (colder) between April-September and October-March |

| Class | Criterion |
| --- | --- |
| A, tropical | Not (B) & Tcold ≥ 18 |
| Af | Pdry ≥ 60 |
| Am | Not (Af) & Pdry ≥ 100 − MAP/25 |
| Aw | Not (Af) & Pdry < 100 − MAP/25 |
| B, arid | MAP < 10 × Pthreshold |
| BW, desert | MAP < 5 × Pthreshold |
| BS, steppe | MAP ≥ 5 × Pthreshold |
| h, hot | MAT ≥ 18 |
| k, cold | MAT < 18 |
| C, temperate | Not (B) & Thot > 10 & 0 < Tcold < 18 |
| D, cold | Not (B) & Thot > 10 & Tcold ≤ 0 |
| s, dry summer | Psdry < 40 & Psdry < Pwwet/3 |
| w, dry winter | Pwdry < Pswet/10 |
| f, no dry season | Not (s) & Not (w) |
| a, hot summer | Thot ≥ 22 |
| b, warm summer | Not (a) & Tmon10 ≥ 4 |
| c, cold summer (C) | Not (a or b) & 1 ≤ Tmon10 < 4 |
| c, cold summer (D) | Not (a, b or d) |
| d, very cold winter | Not (a or b) & Tcold < −38 |
| E, polar | Not (B) & Thot ≤ 10 |
| ET, tundra | Thot > 0 |
| EF, frost | Thot ≤ 0 |

This gives 30 classes: Af, Am, Aw; BWh, BWk, BSh, BSk; Csa, Csb, Csc,
Cwa, Cwb, Cwc, Cfa, Cfb, Cfc; Dsa to Dsd, Dwa to Dwd, Dfa to Dfd; ET, EF.

When both s and w hold, Peel (p. 1637, the Herberton example) gives w
when the summer half-year has more precipitation than the winter half,
and s otherwise. Beck et al. (2018, 2023) word it as making s and w
exclusive by the half-year totals ("assigning s when more precipitation
falls in winter than in summer and assigning w otherwise", 2018), which
read alone would apply to every cell and give w at a tie. The R port of
Beck et al. (2018)'s Matlab function (MAPASlab, `kgreclass_Rfunction.R`)
settles it: it applies the rule only where both hold (`overlap <- Cs &
Cw`), keeps s when the summer half is not wetter (`Cw[overlap & Ps<=Pw]
<- 0`), which is Peel's rule. This study takes that rule.

The same code chooses summer as `T_AMJJAS > T_ONDJFM`: at an exact tie,
October-March is summer. Its arid threshold tests `Pw > Ps × 2.333` and
`Ps > Pw × 2.333`, which is Beck's "more than 70 %".

Beck et al. write Köppen's original temperate/cold boundary as "3 °C";
Köppen's value is −3 °C (EFSA 2026).

### What counts the calendar

Sorted by what each criterion needs (from the table above):

- **Annual values**: MAT, MAP. No month in them.
- **Single-month extremes**: Thot, Tcold, Pdry, Psdry, Pswet, Pwdry,
  Pwwet. Each is the extreme of twelve monthly means.
- **A count of months**: Tmon10 only (b against c).
- **A half-year**: summer and winter, the 70 % share in Pthreshold, the
  s/w tie.
- **Thresholds in mm per month**: 60, 40, and 100 − MAP/25, which mixes
  mm per month and mm per year. Pthreshold, compared with MAP, is in mm
  per year. These are amounts per calendar month and per calendar year,
  so they hold only as long as a month lasts about 30 days and a year
  365.

## 2. What the literature does off Earth

- **No peer-reviewed paper was found that applies Köppen-Geiger to a
  simulated exoplanet or to a year of another length.** Linsenmeier,
  Pascale & Lucarini (2015), read in full, study the seasons of
  Earth-like planets at high obliquity and eccentricity without any
  climate classification. Several other exoplanet climate papers were
  not checked (Spiegel et al., Williams & Pollard, Kilic et al.,
  ExoPlaSim); the search may have missed a paper.
- **Titan**: Olcott (2024), a Yale thesis read in full, builds a
  "Köppen-inspired" map from ten Titan years of a model. It uses no
  months and none of Köppen's thresholds: classes by percentiles of the
  planet's own temperature, precipitation split at the global mean, and
  seasonality as the annual maximum minus minimum.
- **Mars**: Hargitai (2010), an LPSC abstract read in full, notes that
  Köppen's zones are drawn from vegetation, which Mars lacks, and draws
  zones from temperature, albedo and the tilt's circles instead. No
  month rule.
- **Earth's models**: Lohmann et al. (1993) and Willmes et al. (2016)
  apply Köppen to monthly model output on Earth's calendar (seen as
  titles only, not read). The question of the calendar does not arise
  there.
- **Worldbuilding, not peer-reviewed**: the "Beyond Köppen-Geiger"
  series (worldbuildingpasta, 2024-2025) says the scheme "was simply not
  designed with application to other planets in mind", asks whether a
  half-length year should keep 12 months or the month's length, and
  suggests that durations such as the length of summer should be
  absolute times. It is cited here as the only place where the question
  is put, not as a source for a value.

So there is no published rule to port. The choices below are the
project's, each made so that Earth gets the published classification,
to within the offset of the steps from the calendar (§ 4).

### The biology of the durations

Köppen's groups follow vegetation (Köppen 1884, whose title counts "the
duration of hot, moderate and cold periods"; its translation of 2011 was
not read). The best-studied threshold of this kind, the tree line,
works in absolute time: Paulsen & Körner (2014, abstract read) define
the growing season as the days with a daily mean above 0.9 °C, with a
mean of 6.4 °C over them, and find that "tree growth requires a minimum
length of the growing season of 94 days". That is a number of days, not
a share of the year. No primary source was read for the reasoning behind
Köppen's 10 °C, 18 °C and 22 °C; the study does not rely on any.

## 3. The decisions (user's choice of 2026-12-02)

### Decision 1: the criteria of Beck et al. (2023)

The classification is Beck et al. (2023), Table 1, as printed in § 1:
B first, the C/D boundary at 0 °C, E at Thot ≤ 10 °C, 70 % for the arid
threshold, s and w exclusive by the half-year totals. Peel (2007) has
the same numbers with a gap at 10 °C; Kottek (2006) could not be read.

### Decision 2: precipitation as Earth rates

A step's precipitation is the engine's mean flux over the step,
`kg m⁻² s⁻¹`. Köppen's thresholds become rates:

- a monthly amount is the step's mean flux times Earth's mean month,
  365.25/12 = 30.4375 days;
- MAP is the year's mean flux times Earth's year, 365.25 days.

(1 kg m⁻² of water is 1 mm; 365.25 days is the Julian year. Both are
definitions.) The thresholds then compare a supply of water per unit of
time with a loss per unit of time, whatever the planet's year. On Earth
a step lasts 365.26/12 days, so this is the published classification
but for the calendar months' 28 to 31 days (§ 4). Summing the flux over a step and over the orbit was
rejected: a 2.5-year step would gather 30 times what a month gathers,
and the thresholds would lose their meaning.

The 70 % share in Pthreshold is a ratio of the two half-years' totals;
it needs no unit.

### Decision 3: Tmon10 as a duration in a window of max(P, Earth's year)

"At least 4 months above 10 °C" becomes "at least 121.75 days above
10 °C" (4 × 30.4375 days), counted within one year of the planet, or one
Earth year when the planet's year is shorter:

    t10 = n10 × max(P, 365.25 d) / 12

with n10 the number of the cell's steps whose mean is above 10 °C and P
the orbital period. b needs t10 ≥ 121.75 days.

- On a year longer than Earth's, t10 is the absolute time above 10 °C:
  one step of a 30-year orbit lasts 2.5 years, more than enough for b.
- On a shorter year, t10 is the share of the year, n10/12, as the warm
  days a plant gets in one Earth year: b needs 4 steps of 12.
- At P = 365.25 days the two meet, so the rule has no jump. On Earth it
  is Tmon10 ≥ 4.

The first version of this decision counted t10 = n10 × P/12 for every
year, with all twelve steps warm counted as an endless season. The
branch review found a jump: on a year shorter than 12 × 121.75/11 ≈ 133
days, b would need all twelve steps above 10 °C, so a 40-day year with
one cool step of 3 days would fall to c. The user chose the window
of one Earth year for short years on 2026-12-02. (The question put to
the user, the first push of this decision and the #861 comment wrote it
min(P, 365.25 d); the rule the user chose, absolute on long years and a
share of the year on short ones, is max(P, 365.25 d), corrected by the
PR's review.) It also keeps an Earth whose computed
period falls a little under 365.25 days at 4 steps for b.

The steps need not be consecutive, as Köppen's months need not be.

Beck's c in C needs 1 ≤ Tmon10, which on Earth always holds when
Thot > 10 °C (the warmest month is above 10 °C). Under this rule it
always holds too, since one warm step counts at least 30.4375 days: c
in C is Not (a or b).

The single-month extremes (Thot, Tcold, Pdry and the half-year
extremes) stay the extremes of the twelve steps. The engine publishes
no finer time step; a step is the mean of a twelfth of the seasonal
cycle, as a month is on Earth.

### Decision 4: summer and winter at the equinox, per cell

The two halves of the year are steps 0 to 5 and steps 6 to 11, step 0
starting at the northern spring equinox. For each cell, summer is the
half whose mean temperature is higher, winter the other; at an exact
tie, steps 6 to 11 are summer, as October-March is in Beck's code
(§ 1). This is Beck's rule (the warmer of two fixed half-years, chosen
per cell) on the planet's own orbit; it needs no hemisphere, and so
holds for any obliquity, a retrograde spin or a tilt above 54° alike.

**A world without seasons.** With zero obliquity and a circular orbit
the twelve steps are equal. Neither half holds 70 % of the
precipitation, so Pthreshold is 2 × MAT + 14, and neither s nor w can
hold, so the class is f. No special case is needed. (The first version
of this decision named one; Beck's code makes it unnecessary.) With a
small eccentricity the halves differ slightly and the rule applies as
is.

**Worlds with no class.** A tidally locked world has no zonal profile
and no season steps (`zonal_of` returns none; #604 brings its climate).
A world without a water cycle has no precipitation
(`world.climate.no-water-cycle`). Neither gets a class.

### The temperature stands for the air's

Köppen reads air temperature (Beck et al. 2023, Table 1). The map's
temperature is the ground's, cooled with height by the surface lapse
rate (`docs/science/surface-temperature.md`); the map has no air
temperature, so the ground's stands for it. The two part most on
mountains and under thin air.

## 4. Earth check

On Earth P is 365.26 days, a step lasts 30.44 days, and decisions 2 and
3 reduce to Beck's criteria. Two differences remain, both from the
steps:

- the half-years start at the equinox, about ten days before Beck's
  April-September and October-March;
- each step lasts 30.44 days where Beck's calendar months last 28 to 31
  and are totalled: at a constant rate, a February gets about 8 % more
  rain on the map than in Beck's data (30.44/28).

The tier-3 census of W4a compares the share of land in each main class
(A, B, C, D, E) with Beck et al. (2023)'s present-day map; this study
sets no tolerance for it.

## 5. Left to W4a (#861)

Answered by W4a (#861): the map stores the class and the statistics
it is computed from, sea cells get no class (code 0), and the codes and
colours are Beck et al. (2023)'s. See
[In the map](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/climate-classes.md#in-the-map)
on the reference page. The questions as they stood:

- Which seasonal statistics the world stores per cell (the class needs
  Thot, Tcold, MAT, MAP, n10, Pdry, the four half-year extremes, the
  summer share and the warmer half), and whether only the class is
  stored.
- Land only, or sea cells too (Beck classifies land).
- Field names, codes and the PNG legend of the 30 classes.
- Where the class is meaningless (no liquid water, thin air): W4a's
  design says what the map shows there.
- The orbital period P: the map's climate does not read it yet; it is
  `orbit.period` on the timeline. The Julian year is
  `science::constants::JULIAN_YEAR_DAYS`.

## Sources

- Beck, H. E., Zimmermann, N. E., McVicar, T. R., Vergopolan, N., Berg,
  A., Wood, E. F. (2018). "Present and future Köppen-Geiger climate
  classification maps at 1-km resolution". *Scientific Data* 5, 180214.
  [doi:10.1038/sdata.2018.214](https://doi.org/10.1038/sdata.2018.214).
  Table 2 and its footnotes; read in full.
- Beck, H. E., McVicar, T. R., Vergopolan, N., Berg, A., Lutsko, N. J.,
  Dufour, A., Zeng, Z., Jiang, X., van Dijk, A. I. J. M., Miralles, D. G.
  (2023). "High-resolution (1 km) Köppen-Geiger maps for 1901–2099 based
  on constrained CMIP6 projections". *Scientific Data* 10, 724.
  [doi:10.1038/s41597-023-02549-6](https://doi.org/10.1038/s41597-023-02549-6).
  Table 1 and its footnotes; read in full.
- Peel, M. C., Finlayson, B. L., McMahon, T. A. (2007). "Updated world
  map of the Köppen-Geiger climate classification". *Hydrology and Earth
  System Sciences* 11, 1633–1644.
  [doi:10.5194/hess-11-1633-2007](https://doi.org/10.5194/hess-11-1633-2007).
  Table 1 (p. 1636), text pp. 1637–1638; read in full.
- Kottek, M., Grieser, J., Beck, C., Rudolf, B., Rubel, F. (2006).
  "World map of the Köppen-Geiger climate classification updated".
  *Meteorologische Zeitschrift* 15, 259–263.
  [doi:10.1127/0941-2948/2006/0130](https://doi.org/10.1127/0941-2948/2006/0130).
  Not read; nothing relies on it.
- EFSA Panel on Plant Health (2026). "Update of the Köppen-Geiger
  climate classification for EFSA PLH risk assessment". *EFSA Journal*
  24, 9859.
  [doi:10.2903/j.efsa.2026.9859](https://doi.org/10.2903/j.efsa.2026.9859).
  Secondary table of Kottek's criteria next to Beck 2023's.
- MAPASlab, *KoppenGeiger_inR*, an R port of Beck et al. (2018)'s Matlab
  function, `kgreclass_Rfunction.R`.
  [GitHub](https://github.com/MAPASlab/KoppenGeiger_inR). Read in full.
- Linsenmeier, M., Pascale, S., Lucarini, V. (2015). "Climate of
  Earth-like planets with high obliquity and eccentric orbits:
  implications for habitability conditions". *Planetary and Space
  Science* 105, 43–59.
  [doi:10.1016/j.pss.2014.11.003](https://doi.org/10.1016/j.pss.2014.11.003).
  Read in full; no climate classification.
- Olcott, M. (2024). *Investigating the Effect of Titan's Hydrologic
  Cycle on its Surface Environment*. Senior thesis, Yale University.
  [PDF](https://earth.yale.edu/sites/default/files/2025-07/Olcott%20-%20Titan%E2%80%99s%20Hydrologic%20Cycle%20Thesis%202024.pdf).
- Hargitai, H. (2010). "Mars climate zone map based on TES data". 41st
  Lunar and Planetary Science Conference, abstract 1199.
  [PDF](https://www.lpi.usra.edu/meetings/lpsc2010/pdf/1199.pdf).
- Lohmann, U., Sausen, R., Bengtsson, L., Cubasch, U., Perlwitz, J.,
  Roeckner, E. (1993). "The Köppen climate classification as a
  diagnostic tool for general circulation models". *Climate Research* 3,
  177–193. Title only, not read.
- Paulsen, J., Körner, C. (2014). "A climate-based model to predict
  potential treeline position around the globe". *Alpine Botany* 124,
  1–12.
  [doi:10.1007/s00035-014-0124-0](https://doi.org/10.1007/s00035-014-0124-0).
  Abstract read.
- Köppen, W. (1884), translated by Volken, E., Brönnimann, S. (2011).
  "The thermal zones of the Earth according to the duration of hot,
  moderate and cold periods and to the impact of heat on the organic
  world". *Meteorologische Zeitschrift* 20, 351–360.
  [doi:10.1127/0941-2948/2011/105](https://doi.org/10.1127/0941-2948/2011/105).
  Title only, not read.
- "Beyond the Köppen-Geiger climate classification", parts I to III
  (2024–2025), worldbuildingpasta blog, not peer-reviewed.
  [Part I](https://worldbuildingpasta.blogspot.com/2024/12/beyond-koppen-geiger-climate.html).
  Cited only as the place where the question is put.
