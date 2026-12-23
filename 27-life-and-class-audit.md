# Study: life, oxygenation and the class thresholds, audit for planet PR 2d-4

> Written 2026-11-24 for planet model PR 2d-4, "life, class and wiring"
> (design `docs/superpowers/specs/2026-11-23-planet-model-pr2d-design.md`,
> sections "2d-4" and "Science to study first", track #602). PR 2d-4
> ports from `legacy-final` `planet/life.rs` (`LIFE_MIN_GYR`,
> `LIFE_CHANCE`, `OXYGEN_AFTER_GYR`, `O2_PER_N2`, `life`, `oxygenate`)
> and `planet/classify.rs` with the giant lines of `planet/interior.rs`.
> The reader's articles are `docs/science/planet-atmospheres.md`
> (sections *Life* and *The chain and the surface classes*) and
> `docs/science/planet-interiors.md` (section *Classes*).

## Purpose and method

Six questions from the brief of 2d-4: when life can arise, when it
oxygenates the air and how far, the oxygenated air itself, the class
thresholds (each against its source and against the lines the rewrite
already has), the climate solved again after oxygenation, and the
wording of `LIFE_CHANCE`. The project's rule applies: no value from
memory; a value no source sets is a labelled calibration with what was
searched.

What "reached" means here, per source:

- **Read, full text**: Lyons, Reinhard & Planavsky 2014 (the authors'
  lab PDF, Yale, through the Internet Archive; every page, text
  extracted with PDFKit, journal pages 307 to 315); Cowan & Abbot 2014
  (arXiv:1401.0720v1); Rogers 2015 (arXiv:1407.4457v2); Fulton et al.
  2017 (arXiv:1703.10375v2); Lopez & Fortney 2014 (arXiv:1311.0329v1,
  the preprint: page numbers may differ from the journal's); Borucki
  et al. 2011 (arXiv:1102.0541v2); Wright et al. 2012
  (arXiv:1205.2273v1); Mazeh, Holczer & Faigler 2016
  (arXiv:1602.07843v2); Thorngren et al. 2016 (arXiv:1511.07854v2);
  Picard et al. 2008 (CIPM-2007, NIST copy); Prather, Holmes & Hsu 2012
  (author's copy); Zahnle, Claire & Catling 2006 (author's copy);
  Goldblatt et al. 2013 (accepted manuscript, as in study 26);
  Lineweaver & Davis 2002 (arXiv:astro-ph/0205014); Spiegel & Turner
  2012 (arXiv:1107.3835v4).
- **Read, abstract or record**: Connelly et al. 2012; Javaux 2019;
  Nutman et al. 2016; Allwood et al. 2018; Allwood et al. 2006; Dodd et
  al. 2017; Bell et al. 2015; Mojzsis et al. 1996; Fedo & Whitehouse
  2002; Rosing 1999; Tashiro et al. 2017; Schopf et al. 2018; Moody et
  al. 2024; Betts et al. 2018 (all through Europe PMC's records);
  Helled et al. 2011 and Helled, Nettelmann & Guillot 2020 (abstract and
  § 1); Pollack et al. 1996 (the NASA NTRS record of the report only);
  NOAA GML's methane trends page.
- **Search summary only**: Europa's 6 to 9 % of ice and water (Kuskov &
  Kronrod 2005, as the review arXiv:2511.18776 quotes them); the
  COSPAR planetary-protection definition of an icy world.
- **Not reached**: the Nature text of Lyons et al. through Nature
  (paywall; the lab copy was read instead); Pollack et al. 1996 itself;
  Myhre et al. 1998's full text; Carr & Head 2015 (403 and empty ADS
  record), cited by legacy for `ICE_WORLD_MIN_OCEANS`; Javaux 2019's
  full text; Guillot 2005.

Times after formation are counted from the CAIs, 4567.30 ± 0.16 Myr
(Connelly et al. 2012, abstract), written 4.567 Ga; the subtractions are
derived here, not read.

## Findings

### 1. `LIFE_MIN_GYR`: when life can arise

**What the sources say.**

| Evidence | Age | After formation | Status |
| --- | --- | --- | --- |
| Microbial biosphere in the rock record | "by at least 3.4 billion years ago — and disputably earlier" | 1.17 Gyr | review verdict (Javaux 2019, abstract) |
| Dresser Formation, Pilbara | 3.48 Ga | 1.09 Gyr | "the previous most convincing and generally accepted" (Nutman et al. 2016, abstract) |
| Strelley Pool stromatolites | 3.43 Ga | 1.14 Gyr | "probable biological origin" (Allwood et al. 2006, abstract) |
| Apex chert microfossils | about 3.465 Ga | 1.10 Gyr | isotopes "confirm the biogenicity" (Schopf et al. 2018, abstract); long disputed |
| Isua stromatolites | 3.7 Ga | 0.87 Gyr | claimed (Nutman et al. 2016); "non-biological, post-depositional origin" (Allwood et al. 2018) |
| Isua graphite | over 3.7 Ga | 0.87 Gyr | "likely biogenic" (Rosing 1999) |
| Akilia apatite inclusions | over 3.85 Ga | 0.72 Gyr | claimed (Mojzsis et al. 1996); "an ultramafic igneous origin invalidates" it (Fedo & Whitehouse 2002) |
| Saglek graphite | over 3.95 Ga | 0.62 Gyr | claimed (Tashiro et al. 2017) |
| Nuvvuagittuq microfossils | 3.77 to 4.28 Ga | 0.29 to 0.80 Gyr | claimed (Dodd et al. 2017) |
| Jack Hills zircon graphite | 4.10 Ga | 0.47 Gyr | "may be evidence" (Bell et al. 2015) |
| Last universal common ancestor, molecular clock | 4.2 Ga (4.09 to 4.33) | 0.24 to 0.48 Gyr | Moody et al. 2024; "predated the end of late heavy bombardment (>3.9 Ga)", Betts et al. 2018 |

Javaux 2019 also writes that "Earth has been habitable for 4.3 billion
years" (0.27 Gyr after formation).

**How the literature frames the condition.** Not from formation: from
when the planet became habitable. Spiegel & Turner 2012: life arose "in
the first few hundred million years after the young planet had cooled to
the point that it could support water-based organisms on its surface";
their model's clock starts there. Lineweaver & Davis 2002 count from
the end of the sterilising impacts ("between 4.44 and 3.7 Gyr ago"),
and find for planets "older than ~ 1 Gyr" a probability of biogenesis
over 13 % at 95 % confidence, on Earth's one case. The model has no
history of its climate: it knows today's liquid and the system's age.
"Liquid water now and the system at least that old" is therefore a
declared simplification of "habitable for long enough", which the
literature cannot calibrate further on one planet.

**Value.** Legacy's 1.0 Gyr was "Calibration, no source". Three
sourced choices:

- **1.17 Gyr (recommended)**: 4.567 minus Javaux's 3.4 Ga, the age by
  which the review accepts life. `Source:` Connelly et al. 2012 and
  Javaux 2019, subtraction derived. It is the time by which Earth
  certainly had life, so a conservative line.
- 1.09 Gyr from Nutman's "generally accepted" Dresser Formation, same
  tag; the two differ by the 3.4 against 3.48 Ga.
- 0.37 Gyr (0.24 to 0.48) from the molecular clock (Moody et al.
  2024): when life most likely already existed. More planets would
  carry life.

The change from 1.0 to 1.17 moves a planet aged 1.0 to 1.17 Gyr from
possibly alive to lifeless; no reference body is that young.

### 2. `OXYGEN_AFTER_GYR` and the history of O₂: Lyons et al. 2014, read in full

**What the paper says** (pages of Nature 506):

- The GOE: "Evidence for a permanent rise to appreciable concentrations
  of O₂ in the atmosphere some time between 2.4 and 2.1 billion years
  (Gyr) ago (Fig. 1)" (p. 307). The disappearance of the
  non-mass-dependent sulphur signal "after about 2.4–2.3 Gyr ago" is
  the "smoking gun" of its timing (p. 307); it "narrowed that window to
  between 2.4 and 2.3 Gyr ago" (p. 314). The transition "took place
  between roughly 2.5 and 2.3 Gyr ago" (p. 310), with possible "whiffs"
  earlier.
- Before: O₂ "at levels mostly less than 0.001% of those present in the
  atmosphere today" during the first half of Earth's history (p. 307).
- After: the Lomagundi excursion, "roughly 2.3 to 2.1 Gyr ago" (p. 310),
  predicts "release of roughly 10 to 20 times the present atmospheric
  oxygen inventory", then "a precipitous drop".
- The mid-Proterozoic (about 1.8 to 0.8 Ga): "Oxygen was probably
  persistently or transiently very low in the atmosphere, perhaps even
  less than 0.1% of that present today (Fig. 1)" (p. 311); chromium
  isotopes suggest levels near 10⁻³ PAL, "well below the commonly cited
  estimates ... (>1 to <40% PAL, respectively)" (p. 312).
- The second rise: O₂ "remained well below modern levels (Fig. 1) until
  it rose to something like modern values about 600 million years (Myr)
  ago" (p. 307); the Neoproterozoic, "roughly 0.8 and 0.55 Gyr ago"
  (p. 313), with "a widely oxygenated ocean at about 630 and 550 Myr
  ago".
- The shape: "biospheric oxygen did not follow the simple
  unidirectional, step-punctuated rise traditionally envisioned ...
  Instead, imagine something more like a roller coaster ride" (p. 314).
  Fig. 1 contrasts "a 'classical, two-step' view" with the emerging
  model.
- The paper speaks of "Earth's 4.5-billion-year history" and gives no
  formation age of its own.

**After formation.** 2.4 to 2.3 Ga is 2.17 to 2.27 Gyr after the CAIs;
the wider 2.4 to 2.1 Ga is 2.17 to 2.47 Gyr. Legacy's 2.2 Gyr sits in
the narrow window: `OXYGEN_AFTER_GYR` = 2.2 is a `Source:` (Lyons et
al. 2014 p. 307 and p. 314, Connelly et al. 2012). The docs said "2.3 to
2.4 Ga, checked in the authors' EGU 2014 abstract": the paper's own
windows are 2.4 to 2.1 (permanent rise) and 2.4 to 2.3 (sulphur).
Modern-like O₂ about 600 Myr ago is 3.97 Gyr after formation.

**Does one step to modern O₂ at the GOE misrepresent the history?**
Yes. For about 1.8 Gyr after the GOE, Earth's air held at most a small
share of today's O₂, "perhaps even less than 0.1%", at most 40 % on the
older estimates. A planet the model makes between 2.2 and 4.0 Gyr gets
the 0.21 bar of a modern Earth, which no stage of Earth's history
between 2.1 and 0.6 Ga had (the brief Lomagundi overshoot aside).

**Options.**

1. **Two steps (recommended).** At 2.2 Gyr the air turns oxidising: its
   methane goes (Zahnle, Claire & Catling 2006 tie the GOE to the
   collapse of methane) and its O₂ stays under 0.1 % of modern, taken as
   none (2e-4 bar at most, below anything the climate resolves). At 4.0
   Gyr (3.97, Lyons et al. p. 307) it reaches modern O₂. Both dates are
   `Source:`; the Proterozoic level of zero is a declared
   simplification within the paper's bound, not a new calibration. A
   non-zero Proterozoic level (say 1e-3 PAL) would be a calibration: the
   paper gives a bound and a range, not a value.
2. One step at 2.2 Gyr (legacy): simple, sourced date, wrong level for
   1.8 Gyr.
3. One step at 4.0 Gyr: right modern date, but keeps the methane of a
   Proterozoic air, which the GOE removed.

**What the game sees.** The class does not read O₂. The climate now
does, through the pressure: on the reference Earth, removing its 0.21
bar of O₂ cools it from 286.9 to 283.8 K at 280 ppm (2d-3a's
measurement, spec 2d-4), and the carbonate thermostat compensates with
more CO₂ where it holds. With option 1, oxygenated planets aged 2.2 to
4.0 Gyr keep their pre-life pressure minus their methane; Earth at
4.567 Gyr has its modern air either way. `timeline::Life` has two
booleans (`arose`, `oxygenated`); option 1 needs a third state (an
oxidising air before the modern one), a change of the `timeline`
contract to agree with the other sessions.

### 3. `O2_PER_N2` and the methane

**The ratio.** Modern dry air by mole fraction, CIPM-2007 (Picard et al.
2008, Table 1, "Composition of dry air taken as reference"): N₂
0.780 848, O₂ 0.209 390, Ar 0.009 332, CO₂ 0.000 40. O₂/N₂ = 0.26816.
The U.S. Standard Atmosphere 1976 (Table 3, as reproduced by the PDS
Atmospheres node; the scan not read) gives N₂ 0.78084, O₂ 0.209476:
0.26827. The rewrite's tests already cite the NASA Earth fact sheet
(78.08 %, 20.95 %): 0.26831. All three agree to 0.06 %. `O2_PER_N2` is
a `Source:` (a measured composition; the ratio is a computation, not a
fit). Legacy's 0.27 rounded 0.21 over 0.78; its "Calibration on Earth"
label was wrong in kind.

One code path: the tests' `EARTH_N2_SHARE` and `EARTH_O2_SHARE`
(`system::planet::settled_tests`) and `science::balance::EARTH_DRY_AIR`
(0.78, 0.21, a `Definition:`) already hold Earth's air. The ratio should
be computed from one sourced pair in `science`, which the tests then
read, rather than a third literal.

**A ratio to N₂, a partial pressure, or a mixing ratio?** No source
says how much O₂ an oxygenated planet holds: on Earth it is the balance
of photosynthesis, burial and the sinks (Lyons et al. throughout), none
of which the model has. Each choice carries Earth's air over by an
assumption:

- ratio to N₂ (legacy): a planet with twice Earth's N₂ gets 0.54 bar of
  O₂; the air keeps Earth's proportions of its two main gases;
- a fixed partial pressure (0.21 bar): every oxygenated planet has
  Earth's O₂, whatever its air;
- a mixing ratio of the total: depends on the CO₂ and water, which the
  climate then changes, a loop.

The study recommends keeping the ratio to N₂ (no loop, one sourced
number), documented as the model's assumption.

**The methane.** Modern CH₄ is 1936 ppb (NOAA GML, August 2026); its
atmospheric lifetime is "9.1 ± 0.9 y" (Prather, Holmes & Hsu 2012,
abstract), OH being the main sink. In an oxygenated air the methane
level is the steady state of its sources (Zahnle, Claire & Catling 2006
treat the mixing ratios as "consequences of photochemical reactions
acting upon the fluxes"); today 64 % of the flux is human (Prather et
al.). The model has no biological or human methane flux, so the value
is zero: a `Definition:` of the model's scope ("no methane source after
oxygenation"), not a measured value. A sourced trace (Earth's 0.7 ppm
before industry) would need the flux the model lacks; the
pre-industrial value itself was found only in abstracts (Etheridge et
al. 1998, 695 ppb for 1000 to 1800 AD).

### 4. The class thresholds

The rewrite already decides a body's kind before any class
(`system::planet::enveloped::Body`, `Rocky | MiniNeptune | Giant`):

- `Body::Giant` from `science::giants::GAS_GIANT_MIN_MASS`, 20 M⊕
  (Thorngren et al. 2016's sample bound, the user's decision of
  2026-11-21: "Ice giant to gas giant at 20 M⊕");
- `Body::MiniNeptune` under it when an envelope is drawn; its draw is
  log-uniform up to 10 M⊕ (`MINI_NEPTUNE_MAX_MASS`, Lopez & Fortney
  2014 p. 8) and uniform 0.09 to 0.20 from 10 to 20 M⊕ (Helled et al.
  2011's ice giants, `ICE_GIANT_ENVELOPE_MIN`);
- after escape, an envelope under `science::escape::MIN_ENVELOPE`
  (1e-3, a calibration) is gone and the body is derived again as
  `Body::Rocky`.

| Legacy line | Value | Source check | Same quantity as an existing line? | Recommendation |
| --- | --- | --- | --- | --- |
| `GIANT_MIN_MASS_EARTH` | 10 M⊕ | cites Pollack et al. 1996, whose record gives no critical core mass (runaway accretion "starts when the solid and gas masses are about equal"); Lopez & Fortney 2014 p. 8: "a fundamental change in the relationship around ~10 M⊕" | yes: `MINI_NEPTUNE_MAX_MASS` | an ice giant is a `Body::MiniNeptune` of at least `MINI_NEPTUNE_MAX_MASS` (read that constant) |
| `GIANT_MIN_ENVELOPE` | 0.05 | no source (Lopez & Fortney: below 10 M⊕ "less than ~5%" of H/He, a typical value, not a line) | no | drop: the mass line separates sub-Neptunes from ice giants; a 10 to 20 M⊕ body that escape thinned stays an ice giant ("mostly heavy elements and a small fraction of H-He", Helled et al. 2020) |
| `GAS_GIANT_MIN_ENVELOPE` | 0.5 | no source gives a share; Helled et al. 2020: ice giants' compositions "are not dominated by" H-He | contradicts the 20 M⊕ line: a 20 M⊕ giant draws about 46 % of gas at the fit's centre, so half of them would be ice giants | drop: a gas giant is a `Body::Giant` |
| `HOT_GIANT_MAX_PERIOD_DAYS` | 10 d | Wright et al. 2012 § 3: "P < 10 d and M sin i > 0.1 MJup"; Mazeh et al. 2016: the desert at "orbital periods below ~5–10 d", "not clear that the desert extends up to this period" | no | keep, `Source:` Wright et al. 2012 |
| (hot Jupiter's mass) | none in legacy | Wright: over 0.1 M_J, about 32 M⊕ (derived), "not ... presumed 'ice giants'" | the 20 M⊕ line | keep one line (20 M⊕); note that 20 to 32 M⊕ hot giants are hot Jupiters here, hot Neptunes for Wright |
| `MINI_NEPTUNE_MIN_ENVELOPE` | 1e-3 | Lopez & Fortney 2014: under about 0.1 % "the rock/iron core dominates the planets size" | yes: `MIN_ENVELOPE` decides `Body::MiniNeptune` | read the `Body` variant; no constant |
| `MINI_NEPTUNE_MIN_RADIUS` | 1.6 R⊕ | Rogers 2015 § 4.1: transition at 1.48 R⊕, "95% confidence upper bound of Rthresh = 1.59 R⊕"; Fulton et al. 2017: the gap at 1.5 to 2.0 R⊕, emptiest bin 1.59 to 1.77; Lopez & Fortney: "we suggest 1.75 R⊕" | no | open (below): a population statistic applied to a body whose envelope the model knows |
| `ICE_WORLD_MIN_WATER` | 0.05 | no source sets a share; Europa 6 to 9 % (Kuskov & Kronrod 2005, quoted); COSPAR's draft defines icy worlds by the crust's volume | yes: `heat::ICY_MIN_WATER` 0.05, a calibration with its searched-and-not-found (legacy: "the ice world line of classify is the same share") | the class reads `ICY_MIN_WATER` (moved where both can read it); no new calibration |
| `ICE_WORLD_MIN_OCEANS` | 0.01 | Carr & Head 2015 not reached; legacy's arithmetic (34 m global layer on Mars, about 0.004 oceans) is consistent with the rewrite's `OCEAN_MASS` | no | keep as a calibration (#452); replaced by a 3 km global layer, `ICE_CRUST_MIN_LAYER` (#1006, study 58) |
| `SUPER_EARTH_MIN_RADIUS` | 1.25 R⊕ | Borucki et al. 2011, abstract: "approximately Earth-size (Rp < 1.25 R⊕), 288 super-Earth size (1.25 R⊕ < Rp < 2 R⊕)" | no | keep, `Source:` |
| `DENSE_AIR_BAR` | 1 bar | not found: the runaway is defined by absorbed light (Goldblatt et al. 2013) or distance (Hamano et al. 2013); Goldblatt & Watson 2012 discuss 100 bar of CO₂ and radiation limits, not a class | no | calibration (new in the rewrite) |
| `METHANE_TRIPLE_BAR` | 0.1169 bar | NIST | yes: `science::surface::condense` uses `methane_saturation_bar(METHANE_TRIPLE_TEMPERATURE)` | read the rewrite's function, not a literal |
| `OCEAN_WORLD_OCEANS` | 10 | below | no | Cowan & Abbot's capacity |

**`OCEAN_WORLD_OCEANS`: Cowan & Abbot 2014, read in full.** Legacy's
doc says "the water a planet's basins hold is a few oceans at most, so
ten covers the continents"; the docs say ten "is a round figure ... not
a value from the paper". What the paper gives:

- § 2.4: "the maximum volume of surface water that could be
  accommodated by an Earth-size planet is 5.2x10^18 m^3, or a mass of
  3.7 M_o", with basins over 90 % of the surface (`f_b` = 0.9), zero
  freeboard ("shorthand for a freeboard that is much smaller than the
  depth of ocean basins") and continents at most 70 km thick (Eq. 6,
  `d_g^max = 70 km (g/g⊕)^-1`). Past that capacity the water drowns
  the continents.
- Eq. 11: `d_o^max ≈ 11.4 km (g/g⊕)^-1`. The basins' area scales as the
  surface. So the surface water that drowns all land is, derived,
  `3.7 (R/R⊕)² (g⊕/g)` oceans, or `3.7 (R/R⊕)⁴ / (M/M⊕)` since
  `g ∝ M/R²`. At the rewrite's `OCEAN_MASS` (1.4e21 kg) and the paper's
  1000 kg/m³, 5.2e18 m³ is 3.71 oceans.
- The headline, "a tectonically active terrestrial planet of any mass
  can maintain exposed continents if its water mass fraction is less
  than ~0.2%" (abstract), counts the water the mantle stores in steady
  state (Eq. 12 to 21; a mantle capacity of a dozen oceans). The
  model's `oceans kept` is surface water already, so the capacity, not
  the 0.2 %, is the line it compares with. Without the deep cycle the
  paper's waterworld limit is `ω = ω_o g~^-2` (§ 3), the same scaling on
  the planet's total water.
- Assumptions: plate tectonics, isostasy, a basalt crust of 6 km at
  every mass; "Varying x⊕ by two orders of magnitude ... is the
  dominant uncertainty" (§ 4.1), which concerns the mantle, not the
  basins.

Recommendation: the ocean world from `3.7 (R/R⊕)² (g⊕/g)` Earth oceans,
a `Source:` (§ 2.4 and Eq. 11; the scaling derived). Against legacy's
10: an Earth with 3.7 to 10 oceans becomes an ocean world, a small or
light planet sooner, a dense one later. It reads the bulk radius and
gravity, which the chain has. Whether to apply it to stagnant-lid and
heat-pipe bodies (the paper assumes plates) is the user's call; the
study recommends one rule for all, the basins' depth being set by the
crust's strength under gravity in every regime (Eq. 6 is isostasy, not
plate motion). The rewrite's calibrated `ocean_fraction`
(`1 − exp(−k oceans)`, 71 % at one ocean) gives 99 % of ocean at 3.7
oceans, so the class and the map agree.

*Note of 2026-12-23 (#774, PR #1450, system engine 101):* that agreement
held only at Earth's size and gravity. `ocean_fraction` now reads the
water against the capacity above, so it gives 99 % at the capacity of any
body.

### 5. The climate solved again after oxygenation

Decided on 2026-11-24 in 2d-3a (spec 2d, commit f12e89df): the chain
becomes climate, life, oxygenation, climate again. The check is
Earth's measured air: on N₂ 0.78 and O₂ 0.21 bar the solver gives 286.9
to 287.1 K at 280 ppm. The brief and the spec attribute "286 to 290 K
at 280 ppm" to Myhre et al. 1998; Myhre et al. give the 280 ppm (a
forcing paper; its full text was not reached here, and the rewrite's
test doc already says so), while the 286 to 290 K window is a test
definition (legacy's 288 ± 2 K), with no published pre-industrial
global mean temperature found to replace it. The docs now say so.

`docs/science/planet-atmospheres.md` *Life* was rewritten (the old text
held legacy's simplification "until 2d-4" and a `life_draw` "appended
as the last draw of `draw_inputs`"); the chain description gives the
new order.

### 6. `LIFE_CHANCE`

1/3, a game choice set with the user on 2026-11-12: a `Definition:`
that says so. The docs already said it; they now add Spiegel & Turner
2012's conclusion that Earth's early life is "consistent with an
arbitrarily low intrinsic probability of abiogenesis", which is why no
source can set it.

## Summary

| Item | Legacy | Value for 2d-4 | Tag | Source, reach |
| --- | --- | --- | --- | --- |
| `LIFE_MIN_GYR` | 1.0 Gyr, calibration | 1.17 Gyr (4.567 − 3.4) | `Source:` | Javaux 2019 (abstract), Connelly et al. 2012 (abstract) |
| Life's conditions | water now, age | same | declared simplification | Spiegel & Turner 2012, Lineweaver & Davis 2002 (read) |
| `LIFE_CHANCE` | 1/3 | 1/3 | `Definition:` (game choice) | user, 2026-11-12 |
| `OXYGEN_AFTER_GYR` | 2.2 Gyr | 2.2 Gyr | `Source:` | Lyons et al. 2014 pp. 307, 314 (read in full) |
| Modern O₂ | at 2.2 Gyr | at 4.0 Gyr (open) | `Source:` | Lyons et al. 2014 p. 307 |
| Proterozoic O₂ | modern | none, under 0.1 % PAL (open) | declared simplification | Lyons et al. 2014 pp. 311-312 |
| `O2_PER_N2` | 0.27, "calibration" | 0.2682 | `Source:` | Picard et al. 2008 Table 1 (read) |
| CH₄ after oxygenation | 0 | 0 | `Definition:` (no flux in the model) | Prather et al. 2012, Zahnle et al. 2006 (read), NOAA GML |
| Climate after life | not solved again | solved again | decision | spec 2d (2026-11-24) |
| Gas giant | ≥ 10 M⊕, ≥ 5 %, ≥ 50 % gas | `Body::Giant` (≥ 20 M⊕) | existing `Source:` | Thorngren et al. 2016; user 2026-11-21 |
| Ice giant | ≥ 10 M⊕, 5 to 50 % gas | `Body::MiniNeptune`, ≥ `MINI_NEPTUNE_MAX_MASS` | existing `Source:` | Lopez & Fortney 2014 p. 8 |
| `HOT_GIANT_MAX_PERIOD_DAYS` | 10 d | 10 d | `Source:` | Wright et al. 2012 § 3 (read) |
| Mini-Neptune envelope | 1e-3 | `Body::MiniNeptune` | existing calibration (`MIN_ENVELOPE`) | Lopez & Fortney 2014 (read) |
| `MINI_NEPTUNE_MIN_RADIUS` | 1.6 R⊕ | 1.6 or none (open) | `Source:` | Rogers 2015 § 4.1 (read) |
| `ICE_WORLD_MIN_WATER` | 0.05 | `ICY_MIN_WATER` | existing calibration | searched, not found |
| `ICE_WORLD_MIN_OCEANS` | 0.01 | 0.01 | `Calibration:` | #452; Carr & Head 2015 not reached |
| `SUPER_EARTH_MIN_RADIUS` | 1.25 R⊕ | 1.25 R⊕ | `Source:` | Borucki et al. 2011 (read) |
| `DENSE_AIR_BAR` | 1 bar | 1 bar | `Calibration:` | searched, not found |
| `METHANE_TRIPLE_BAR` | 0.1169 bar | the rewrite's saturation at the triple point | existing `Source:` | NIST |
| `OCEAN_WORLD_OCEANS` | 10, "calibration" | `3.7 (R/R⊕)² (g⊕/g)` | `Source:` | Cowan & Abbot 2014 § 2.4, Eq. 11 (read in full) |

## New calibrations

With the recommendations, two, the limit of the design:

1. **`DENSE_AIR_BAR`**, 1 bar: no source parts a runaway greenhouse from
   a bare rock by pressure.
2. **`ICE_WORLD_MIN_OCEANS`**, 0.01 Earth ocean (#452), ported as
   legacy had it; its cited source was not reached. Update (#1006):
   removed, replaced by `ICE_CRUST_MIN_LAYER`, a global equivalent layer
   of 3 km, also a calibration
   ([58-ice-crust-threshold](58-ice-crust-threshold)).

`ICE_WORLD_MIN_WATER` reuses the rewrite's `ICY_MIN_WATER`, an existing
calibration, and `MINI_NEPTUNE_MIN_ENVELOPE` the existing
`MIN_ENVELOPE`. Choices that would add calibrations: keeping legacy's
giant lines (`GIANT_MIN_ENVELOPE`, `GAS_GIANT_MIN_ENVELOPE`, two more),
keeping `OCEAN_WORLD_OCEANS` at 10 (one more), a non-zero Proterozoic
O₂ (one more). Any of them takes the PR past two and is reported to the
user before the code.

## Contradictions found

- The brief and spec 2d-4: "Myhre et al. 1998: 286 to 290 K at 280 ppm".
  Myhre et al. give the 280 ppm; the window is a test definition.
- Legacy `GIANT_MIN_MASS_EARTH` cites Pollack et al. 1996 for "about
  10 M⊕"; Pollack's record gives no critical core mass. Lopez & Fortney
  2014 support the 10 M⊕.
- Legacy `GAS_GIANT_MIN_ENVELOPE` (0.5) against the rewrite's 20 M⊕
  line: half of the 20 M⊕ giants the rewrite draws would be ice giants.
  Legacy's ice-giant envelope range (5 to 50 %) against the rewrite's
  draw (0.09 to 0.20 from 10 to 20 M⊕).
- Wright et al. 2012's hot Jupiter is over 0.1 M_J (about 32 M⊕), the
  rewrite's giants start at 20 M⊕.
- Legacy `OCEAN_WORLD_OCEANS`' doc ("a few oceans at most, so ten"):
  the paper gives 3.7 oceans on an Earth, scaling with `R²/g`.
- The docs dated the GOE "2.3 to 2.4 Ga" from an EGU abstract; the paper
  gives 2.4 to 2.1 Ga for the permanent rise and 2.4 to 2.3 Ga for the
  sulphur window.
- Legacy's single step to modern O₂ at the GOE, against Lyons et al.'s
  Proterozoic at under 0.1 % of modern and modern levels from about
  600 Myr ago.
- Legacy's `O2_PER_N2` "Calibration on Earth" is a measured ratio, a
  `Source:`.
- Existing duplicates in the rewrite (outside 2d-4's new code):
  `system::planet::heat::ENVELOPED_MIN_ENVELOPE` and
  `science::escape::MIN_ENVELOPE`, both 1e-3, both calibrations of the
  same line; legacy had `ICY_MIN_WATER` and `ICE_WORLD_MIN_WATER` as two
  constants of one share, which 2d-4 must not repeat.
- Legacy's mini-Neptune rule classes an enveloped body under 1.6 R⊕ as
  rocky or super-Earth, while in the rewrite such a body has no surface
  (`Bare.surface` is `None`).
- The docs said Venus has 90 bar; it has 92 (corrected).

## Open questions for the user (answered below)

1. **`LIFE_MIN_GYR`**: 1.17 Gyr (accepted evidence, recommended), 1.09
   Gyr (Dresser), or 0.37 Gyr (the molecular clock: more living
   worlds)?
2. **The oxygen history**: two steps (oxidising air at 2.2 Gyr, modern
   O₂ at 4.0 Gyr; recommended, needs a third state in `timeline::Life`,
   a contract change), legacy's one step at 2.2 Gyr, or one step at
   4.0 Gyr?
3. **The ocean world**: Cowan & Abbot's basin capacity, `3.7 (R/R⊕)²
   (g⊕/g)` oceans, for every regime (recommended), only for plate
   tectonics, or legacy's 10 as a calibration?
4. **The giants**: the body kinds the chain already decides (gas giant
   `Body::Giant` from 20 M⊕, ice giant `Body::MiniNeptune` from 10 M⊕;
   recommended, no constant), or legacy's envelope lines (two
   calibrations, and the contradiction with 20 M⊕)?
5. **The mini-Neptune radius**: drop it, so every `Body::MiniNeptune`
   under 10 M⊕ is a mini-Neptune (recommended: the model knows the
   envelope, and a surfaceless body cannot take a rocky class), or keep
   Rogers's 1.6 R⊕ and decide what a surfaceless body under it is?
6. **Hot giants' mass**: keep the one 20 M⊕ line (recommended), or add
   Wright's 0.1 M_J for hot Jupiters (a second line)?
7. **The oxygenated air**: O₂ as a ratio to N₂ (recommended) or a fixed
   0.21 bar; methane zero (recommended) or a trace?

## Decisions (user, 2026-11-24)

Every recommendation was taken:

1. `LIFE_MIN_GYR` is 1.17 Gyr, a `Source:` (Javaux 2019's 3.4 Ga
   against Connelly et al. 2012's 4.567 Ga).
2. Oxygen comes in two steps, so a living planet's air has three
   states: the air life found; from `OXYGEN_AFTER_GYR` (2.2 Gyr) an
   oxidising air, no CH₄ and O₂ taken as none; from 4.0 Gyr modern O₂
   (Lyons et al. 2014 p. 307). The third state changes `timeline::Life`,
   agreed with the other sessions.
3. The ocean world takes Cowan & Abbot 2014's basin capacity,
   `3.7 (R/R⊕)² (g⊕/g)` Earth oceans, in every tectonic regime.
4. The giants read the body kinds: a gas giant is a `Body::Giant`
   (20 M⊕ and up), an ice giant a `Body::MiniNeptune` at or above
   `MINI_NEPTUNE_MAX_MASS`. No legacy envelope line.
5. The mini-Neptune radius rule is dropped: every `Body::MiniNeptune`
   under `MINI_NEPTUNE_MAX_MASS` is a mini-Neptune.
6. Hot giants: the one 20 M⊕ line, hot within 10 days (Wright et al.
   2012); no 0.1 M_J line.
7. The modern air holds `O2_PER_N2` × N₂, the ratio computed in
   `science` from the CIPM-2007 shares (`Source:`), and no CH₄
   (`Definition:`).

The PR keeps two new calibrations: `DENSE_AIR_BAR` and
`ICE_WORLD_MIN_OCEANS`. The spec's 2d-4 section and study table, and
the pages `planet-atmospheres.md` and `planet-interiors.md`, record the
decisions; the spec no longer credits Myhre et al. 1998 with the 286 to
290 K window.

## After the decisions (2026-11-25 to 2026-11-27)

Two of the decisions above changed while planet PR 2d-4 was built:

- **Decision 7, the O₂ ratio, is by weight (user, 2026-11-25).** The
  chain keeps its gases as weights (a gas's mass share times the
  surface pressure), so the mole-fraction ratio 0.2682 would give the
  reference Earth 0.200 bar of O₂ instead of 0.228. `O2_PER_N2` is the
  CIPM shares times the molar masses,
  (0.209390 × 31.998) / (0.780848 × 28.014) = 0.30629, a `Definition:`
  computed from the `Source:` shares (`crates/science/src/life.rs`).
- **Decision 7, the modern air's methane.** Study
  [37](37-life-gases-audit) gave the `Modern` air a methane law,
  `science::life_gases::modern_methane(stars, gravity)` (Prather et
  al. 2012's natural emissions and lifetime, 3.678e-7 bar by weight
  around the Sun on Earth's gravity). Planet PR 2d-4 wires it in
  `life::oxygenate` instead of "no CH₄". An `Oxidising` air still holds
  none (#717).
- **§4, the class and the map.** The ocean world reads the basin
  capacity, but the map's sea share reads `ocean_fraction`, and the two
  laws disagree on a low-gravity planet: issue #774. Fixed on 2026-12-23
  (PR #1450): `ocean_fraction` reads the same capacity.

## Searched and not found

- A pressure that parts a runaway greenhouse planet from a bare rock
  (Goldblatt et al. 2013, Goldblatt & Watson 2012, Kasting 1988's
  abstract, Hamano et al. 2013's abstract).
- A share of hydrogen and helium that parts gas giants from ice giants
  (Helled et al. 2011 and 2020, Thorngren et al. 2016, Wright et al.
  2012; Guillot 2005 not reached).
- A share of water and ices that makes an ice world (the COSPAR draft
  definition is by the crust's volume; Europa's 6 to 9 % is one body).
- A published pre-industrial global mean surface temperature with its
  uncertainty, to replace the test window of 286 to 290 K.
- A single value for the mid-Proterozoic O₂: Lyons et al. give a bound
  (under 0.1 % of modern) and older estimates (over 1 % to under 40 %).
- A law for the O₂ of an oxygenated planet other than Earth.

## Sources

- Allwood, A. C., Walter, M. R., Kamber, B. S., Marshall, C. P. &
  Burch, I. W. 2006, Stromatolite reef from the Early Archaean era of
  Australia, Nature 441, 714, doi:10.1038/nature04764 (abstract).
- Allwood, A. C., Rosing, M. T., Flannery, D. T., Hurowitz, J. A. &
  Heirwegh, C. M. 2018, Reassessing evidence of life in 3,700-million-
  year-old rocks of Greenland, Nature 563, 241,
  doi:10.1038/s41586-018-0610-4 (abstract).
- Bell, E. A., Boehnke, P., Harrison, T. M. & Mao, W. L. 2015,
  Potentially biogenic carbon preserved in a 4.1 billion-year-old
  zircon, PNAS 112, 14518, doi:10.1073/pnas.1517557112 (abstract).
- Betts, H. C. et al. 2018, Integrated genomic and fossil evidence
  illuminates life's early evolution and eukaryote origin, Nat. Ecol.
  Evol. 2, 1556, doi:10.1038/s41559-018-0644-x (abstract).
- Borucki, W. J. et al. 2011, Characteristics of planetary candidates
  observed by Kepler. II, ApJ 736, 19, doi:10.1088/0004-637X/736/1/19,
  arXiv:1102.0541 (read).
- Connelly, J. N. et al. 2012, The absolute chronology and thermal
  processing of solids in the solar protoplanetary disk, Science 338,
  651, doi:10.1126/science.1226919 (abstract).
- Cowan, N. B. & Abbot, D. S. 2014, Water cycling between ocean and
  mantle: super-Earths need not be waterworlds, ApJ 781, 27,
  doi:10.1088/0004-637X/781/1/27, arXiv:1401.0720 (read in full).
- Dodd, M. S. et al. 2017, Evidence for early life in Earth's oldest
  hydrothermal vent precipitates, Nature 543, 60,
  doi:10.1038/nature21377 (abstract).
- Fedo, C. M. & Whitehouse, M. J. 2002, Metasomatic origin of
  quartz-pyroxene rock, Akilia, Greenland, Science 296, 1448,
  doi:10.1126/science.1070336 (abstract).
- Fulton, B. J. et al. 2017, The California-Kepler Survey. III. A gap
  in the radius distribution of small planets, AJ 154, 109,
  doi:10.3847/1538-3881/aa80eb, arXiv:1703.10375 (read).
- Goldblatt, C., Robinson, T. D., Zahnle, K. J. & Crisp, D. 2013, Low
  simulated radiation limit for runaway greenhouse climates, Nature
  Geosci. 6, 661, doi:10.1038/ngeo1892 (accepted manuscript, read).
- Goldblatt, C. & Watson, A. J. 2012, The runaway greenhouse:
  implications for future climate change, geoengineering and planetary
  atmospheres, Phil. Trans. R. Soc. A 370, 4197,
  doi:10.1098/rsta.2012.0004, arXiv:1201.1593 (§ 3a and 5, through a
  summary).
- Hamano, K., Abe, Y. & Genda, H. 2013, Emergence of two types of
  terrestrial planet on solidification of magma ocean, Nature 497, 607,
  doi:10.1038/nature12163 (abstract).
- Helled, R., Anderson, J. D., Podolak, M. & Schubert, G. 2011,
  Interior models of Uranus and Neptune, ApJ 726, 15,
  doi:10.1088/0004-637X/726/1/15, arXiv:1010.5546 (abstract, § 1).
- Helled, R., Nettelmann, N. & Guillot, T. 2020, Uranus and Neptune:
  origin, evolution and internal structure, Space Sci. Rev. 216, 38,
  doi:10.1007/s11214-020-00660-3, arXiv:1909.04891 (abstract, § 1).
- Javaux, E. J. 2019, Challenges in evidencing the earliest traces of
  life, Nature 572, 451, doi:10.1038/s41586-019-1436-4 (abstract).
- Kuskov, O. L. & Kronrod, V. A. 2005, Europa's ice share, as quoted in
  "Icy worlds: moons and dwarf planets", arXiv:2511.18776 (search
  summary).
- Lineweaver, C. H. & Davis, T. M. 2002, Does the rapid appearance of
  life on Earth suggest that life is common in the universe?,
  Astrobiology 2, 293, doi:10.1089/153110702762027871,
  arXiv:astro-ph/0205014 (read).
- Lopez, E. D. & Fortney, J. J. 2014, Understanding the mass-radius
  relation for sub-Neptunes, ApJ 792, 1,
  doi:10.1088/0004-637X/792/1/1, arXiv:1311.0329 (v1, read).
- Lyons, T. W., Reinhard, C. T. & Planavsky, N. J. 2014, The rise of
  oxygen in Earth's early ocean and atmosphere, Nature 506, 307,
  doi:10.1038/nature13068 (read in full, the authors' lab copy).
- Mazeh, T., Holczer, T. & Faigler, S. 2016, Dearth of short-period
  Neptunian exoplanets, A&A 589, A75,
  doi:10.1051/0004-6361/201528065, arXiv:1602.07843 (read).
- Mojzsis, S. J. et al. 1996, Evidence for life on Earth before 3,800
  million years ago, Nature 384, 55, doi:10.1038/384055a0 (abstract).
- Moody, E. R. R. et al. 2024, The nature of the last universal common
  ancestor and its impact on the early Earth system, Nat. Ecol. Evol. 8,
  1654, doi:10.1038/s41559-024-02461-1 (abstract).
- Myhre, G., Highwood, E. J., Shine, K. P. & Stordal, F. 1998, New
  estimates of radiative forcing due to well mixed greenhouse gases,
  GRL 25, 2715, doi:10.1029/98GL01908 (not reached; as the repository
  cites it).
- NOAA Global Monitoring Laboratory, Trends in atmospheric methane,
  gml.noaa.gov/ccgg/trends_ch4/ (read 2026-11-24).
- Nutman, A. P., Bennett, V. C., Friend, C. R. L., Van Kranendonk, M. J.
  & Chivas, A. R. 2016, Rapid emergence of life shown by discovery of
  3,700-million-year-old microbial structures, Nature 537, 535,
  doi:10.1038/nature19355 (abstract).
- Picard, A., Davis, R. S., Gläser, M. & Fujii, K. 2008, Revised
  formula for the density of moist air (CIPM-2007), Metrologia 45, 149
  (read, NIST copy).
- Pollack, J. B. et al. 1996, Formation of the giant planets by
  concurrent accretion of solids and gas, Icarus 124, 62 (NTRS record
  only).
- Prather, M. J., Holmes, C. D. & Hsu, J. 2012, Reactive greenhouse gas
  scenarios: systematic exploration of uncertainties and the role of
  atmospheric chemistry, GRL 39, L09803, doi:10.1029/2012GL051440
  (read).
- Rogers, L. A. 2015, Most 1.6 Earth-radius planets are not rocky, ApJ
  801, 41, doi:10.1088/0004-637X/801/1/41, arXiv:1407.4457 (read).
- Rosing, M. T. 1999, 13C-depleted carbon microparticles in >3700-Ma
  sea-floor sedimentary rocks from West Greenland, Science 283, 674,
  doi:10.1126/science.283.5402.674 (abstract).
- Schopf, J. W. et al. 2018, SIMS analyses of the oldest known
  assemblage of microfossils, PNAS 115, 53,
  doi:10.1073/pnas.1718063115 (abstract).
- Spiegel, D. S. & Turner, E. L. 2012, Bayesian analysis of the
  astrobiological implications of life's early emergence on Earth,
  PNAS 109, 395, doi:10.1073/pnas.1111694108, arXiv:1107.3835 (read).
- Tashiro, T. et al. 2017, Early trace of life from 3.95 Ga sedimentary
  rocks in Labrador, Canada, Nature 549, 516, doi:10.1038/nature24019
  (abstract).
- Thorngren, D. P., Fortney, J. J., Murray-Clay, R. A. & Lopez, E. D.
  2016, The mass-metallicity relation for giant planets, ApJ 831, 64,
  doi:10.3847/0004-637X/831/1/64, arXiv:1511.07854 (read).
- U.S. Standard Atmosphere 1976, NOAA-S/T 76-1562, Table 3 (as
  reproduced by the NASA PDS Atmospheres node; the scan not read).
- Wright, J. T. et al. 2012, The frequency of hot Jupiters orbiting
  nearby solar-type stars, ApJ 753, 160,
  doi:10.1088/0004-637X/753/2/160, arXiv:1205.2273 (read).
- Zahnle, K., Claire, M. & Catling, D. 2006, The loss of
  mass-independent fractionation in sulfur due to a Palaeoproterozoic
  collapse of atmospheric methane, Geobiology 4, 271,
  doi:10.1111/j.1472-4669.2006.00085.x (read).
