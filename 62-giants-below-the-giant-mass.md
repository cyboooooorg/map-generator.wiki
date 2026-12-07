# Study: giants that escape below 20 Earth masses (issue #1045)

Issue: [#1045](https://github.com/cyboooooorg/map-generator/issues/1045),
step 17a of track T0
([#602](https://github.com/cyboooooorg/map-generator/issues/602)). Reference
pages:
[What are planets made of?](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/planet-interiors.md)
(mini-Neptunes, giants, classes) and
[Planet atmospheres](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/planet-atmospheres.md)
(envelope escape).

## Purpose and method

An asked hot Neptune fails the whole system on 2 seeds of 16 with
`science.envelope.out-of-table`. This study finds why, reads what the
literature says happens to such a planet, and states what the engine
may do with sourced values only.

Method:

1. Reproduce on main 2face021 (system engine 44) and trace the failing
   planet (§ 1).
2. Measure how far the low-mass giants of the asked hot Neptunes and hot
   Jupiters escape on seeds 1 to 16 (§ 2).
3. Read the legacy model at `legacy-final` (§ 3).
4. Read the radius tables that could size the planet (§ 4) and the
   published fate of low-density giants at short period (§ 5).
5. Propose the rule, with what is sourced and what is a calibration
   (§ 6).

Every quote below was read in the paper's own text (the arXiv PDF or its
ar5iv rendering).

## 1. The failure

Traced with temporary instrumentation of
`system::planet::escape::escaped` (not committed):

| Seed | Drawn mass | Heavy mass | Drawn envelope | Radius before loss | Kept mass | Kept envelope |
| --- | --- | --- | --- | --- | --- | --- |
| 7 | 22.03 M⊕ | 6.22 M⊕ | 0.718 | 10.40 R⊕ | 12.51 M⊕ | 0.503 |
| 11 | 23.91 M⊕ | 8.59 M⊕ | 0.641 | 9.03 R⊕ | 18.33 M⊕ | 0.532 |

The hot Neptune's placement draws 10 to 30 M⊕ at 2 to 8 days
(`system/src/archetype.rs`, hot-neptune). Above 20 M⊕
(`GAS_GIANT_MIN_MASS`, Thorngren et al. 2016's lower bound) the draw
makes a gas giant with a Thorngren heavy-element mass, envelope
`1 - Mz/M`. Boil-off acts on mini-Neptunes only. The energy-limited
escape (Owen & Wu 2017, eq. 19) then removes 43 % (seed 7) and 23 %
(seed 11) of the mass and keeps `1 - Mz/kept`. `interior` builds the
body again, and `enveloped` chooses the structure on the mass alone: the
planet is now under 20 M⊕, so it is sized as a mini-Neptune, whose
Lopez & Fortney (2014) tables stop at an envelope of 0.20. The draw
never makes such a planet; only the escape does.

## 2. How far the low-mass giants escape

Asked hot Neptunes and hot Jupiters, seeds 1 to 16, every giant of 20 to
30 M⊕ that lost mass (density from the radius before the loss,
`ρ = 5.513 g/cm³ × M/R³` in Earth units):

| Seed (ask) | Mass | Heavy | Radius | Density | Kept mass | Outcome today |
| --- | --- | --- | --- | --- | --- | --- |
| 2 (hot Neptune) | 25.94 | 5.23 | 12.45 | 0.074 | 5.23 | stripped to the core |
| 7 (hot Neptune) | 22.03 | 6.22 | 10.40 | 0.108 | 12.51 | fails |
| 11 (hot Neptune) | 23.91 | 8.59 | 9.03 | 0.179 | 18.33 | fails |
| 4 (hot Neptune) | 26.61 | 7.65 | 9.90 | 0.151 | 21.95 | giant |
| 4 (hot Neptune) | 27.27 | 7.68 | 9.37 | 0.183 | 24.81 | giant |
| 10 (hot Neptune) | 27.43 | 4.27 | 10.90 | 0.117 | 26.63 | giant |
| 9 (hot Jupiter) | 24.03 | 6.51 | 10.21 | 0.124 | 21.88 | giant |

Masses in M⊕, radii in R⊕, densities in g/cm³. The single-step escape
gives every outcome between keeping the giant and losing everything; a
planet that lands under 20 M⊕ with more than 20 % of gas fails.

## 3. Legacy

At `legacy-final`, `crates/mapgen/src/planet/interior.rs` took the giant
radius when the mass was at least 10 M⊕ and the envelope at least 5 %
(`GIANT_MIN_MASS_EARTH`, `GIANT_MIN_ENVELOPE`), and otherwise the
Lopez & Fortney power law with the envelope clamped to 30 %
(`ENVELOPE_MAX_SMALL`) and the mass to 1 to 20 M⊕.
`planet/escape.rs::envelope_after_escape` had no giant branch. Legacy
never failed here, by clamping; the rewrite's class table already
departs from its 10 M⊕ and 5 % (planet-interiors, "Legacy's rules").

## 4. Radius tables for 10 to 20 M⊕ with 20 to 60 % of gas

- **Lopez & Fortney 2014** (ApJ 792, 1, arXiv:1311.0329): tables from
  0.01 % to 20 % of H/He over 1 to 20 M⊕; their Fig. 1 varies the
  envelope to 60 %, but nothing above 20 % is tabulated. Not usable
  above 0.20.
- **Fortney, Marley & Barnes 2007** (ApJ 659, 1661,
  arXiv:astro-ph/0612671), the giant tables already in
  `crates/science/data/giants-fortney2007.tsv` (the author's model
  files). The paper's Tables 2 to 4 start at 0.052 M_J, but the model
  files hold rows from 10 M⊕ for a coreless planet and 12.92 M⊕ for a
  10 M⊕ core. Where the planet is too light for the core the tables
  have no row: "The symbol “-” indicates that the planet mass is smaller
  than the given core mass." Seed 11 (18.33 M⊕, core 8.59) is inside;
  seed 7 (12.51 M⊕, core 6.22) is not, since its 10 M⊕-core corner has
  no row below 12.92 M⊕. The authors warn that "the very low-mass
  core-free, highly irradiated corner of phase space" is where
  evolution models are least sure.
- **Baraffe, Chabrier & Barman 2008** (A&A 482, 315, arXiv:0802.1810):
  "extensive grids of planetary evolution models from 10 M⊕ to 10 MJup",
  published on the author's page, with one irradiated case ("a Sun at
  0.045 AU") and Z = 0.02, 0.10, 0.50, 0.90. Not adopted: a single
  distance against Fortney's five, no licence stated, and for heavy
  elements in the envelope above about 20 % the authors write that their
  approximation "become[s] more dubious, and even wrong, above this
  limit". A second giant table would also put a second code path on the
  giant radius.
- Searched without a usable table: Chen & Rogers 2016
  (arXiv:1603.06596, no public table found), Howe & Burrows 2015
  (1 to 4 R⊕), Zeng et al. 2019 (envelopes of 2 %), Millholland,
  Petigura & Batygin 2020 (sub-Saturns, a fitting code, not a grid).

## 5. What happens to a low-density giant at short period

- **Thorngren, Lee & Lopez 2023** (arXiv:2211.11770v2), abstract: "We
  demonstrate that planets puffier than ∼ 0.1 g cm−3 experience a
  runaway mass loss caused by adiabatic radius expansion as the gas
  layer is stripped away". Sect. 3.1: "Short-period, low-density planets
  are particularly susceptible to runaway mass loss and we observe a
  clear boundary at ∼ 0.1 g cm−3 within ∼100 Myr which persists to ∼1
  Gyr", and "Even at a low η=0.01, the low-density desert is largely
  cleared out by 1 Gyr, demonstrating that ∼ 0.1 g cm−3 is the boundary
  for a runaway mass loss (i.e., when the planet enters the runaway
  phase, they will be stripped of their sub-Saturn status regardless of
  the details of how they arrived to such a boundary)". Fig. 3: "Runaway
  mass loss rapidly strips low-density planets down to their cores".
  Survivors "are those that have high bulk metallicity (and so higher
  density)". Their models span 20 M⊕ to 1.5 M_J, 0.03 to 0.1 AU, stars
  of 0.8 to 1.2 M☉, with a variable efficiency from Caldiroli et al.
  2022.
- **Kurokawa & Nakamoto 2014** (ApJ 783, 54, arXiv:1401.2511), abstract:
  "The runaway effect of mass loss results in a dichotomy of
  populations: hot Jupiters that retain their envelopes and super Earths
  whose envelopes are completely lost." Sect. 3.1: "when the cooling
  timescale exceeds the timescale of mass loss, the planet expands as it
  loses mass. This mechanism leads to runway thermal atmospheric escape
  followed by Roche-lobe overflow". Conclusion: "heavier planets remain
  as hot Jupiters, while smaller planets completely evaporate leaving
  naked core".
- **Owen & Lai 2018** (MNRAS, doi:10.1093/mnras/sty1760,
  arXiv:1807.00012) disagree. § 3.1: "In our models, due to the
  lower-mass loss rates, we find mass-loss powered radius inflation of
  giant planets does not occur and hence catastrophic run-away mass-loss
  does not happen for close-in hot Jupiters", and "planets with X > 1 and
  a core mass of 10 M⊕ are able to resist photoevaporation" (X the
  envelope over the core: over 20 M⊕, the range of § 2). But § 2: "In our
  calculations of lower-mass planets we ignore any possible additional
  radius inflation mechanism. If an inflation mechanism ... operates in
  lower mass planets it could increase their radii above the values our
  models find ..., making photoevaporation more effective." Thorngren et
  al. 2023 model that inflation and find the runaway even at η = 0.01;
  the rule follows them. The disagreement stands in the literature.
- **Vissapragada et al. 2022** (arXiv:2204.11865) find the upper edge of
  the Neptune desert stable against photoevaporation; Thorngren et al.
  answer that all seven of their planets "have densities larger than the
  0.1 g cm−3 boundary, ranging from 0.172 to 0.717 g cm−3".

Two consequences for the engine:

- A giant that keeps half its gas at 12 to 18 M⊕ after a large loss is
  not what these models give: a short-period giant either stays dense
  enough to keep its envelope or runs away to its core.
- The single step uses the radius and the mass before the loss. Both
  papers say the radius grows as the mass falls, so for a puffy planet
  the step under-estimates the loss; using the young radius over the
  whole age over-estimates it. No source quantifies either error; the
  engine keeps the single step (a known departure).

The efficiency stays at 0.1. Salz et al. 2016 (A&A 585, L2, § 4.2) find
that "the use of a constant evaporation efficiency of ηeva=0.23 is a
reasonable approximation" for planets up to HAT-P-11 b, falling for
deeper wells (their eq. 6); Owen & Wu 2017's eq. 31 gives less than 0.1
for a 20 M⊕ planet of 5 to 8 R⊕ (our arithmetic, not a published value).
The two move it in opposite directions, and Thorngren et al. show the
runaway edge holds even at η = 0.01.

## 6. Rule (decided 2026-12-07)

1. **The structure follows the draw.** A planet drawn as a giant (it has
   a Thorngren heavy-element mass) stays a giant after the escape and is
   read in Fortney et al. 2007 at its kept mass and heavy mass;
   `enveloped` no longer chooses the structure on the mass alone. No new
   value.
2. **Runaway to the core.** A giant whose kept density, from its kept
   mass and the radius before the loss (the escape's existing upper
   bound), falls under 0.1 g/cm³ is stripped to its core, as Thorngren
   et al. 2023 find (`science::escape::RUNAWAY_DENSITY`, `Source:` their
   abstract and Fig. 3). The test is made only when the floor
   (`MIN_ENVELOPE`) has not already dropped the envelope, so a giant the
   escape alone strips (seed 2) keeps its cause tree.
3. **Where the rule holds: from 100 F⊕.** Thorngren et al. model 0.03 to
   0.1 AU round Sun-like stars, about 100 to 1 100 F⊕. Seed 7's planet
   receives 1 472 F⊕, closer in than the paper's orbits. The user chose
   (2026-12-07) to keep only the far edge, 100 F⊕
   (`RUNAWAY_MIN_FLUX`, the flux at 0.1 AU round the Sun): closer in the
   paper finds "Short-period, low-density planets are particularly
   susceptible to runaway mass loss" (§ 3.1). Without a bound, the far,
   young and very puffy giants of the census (seed 16, 21 to 24 M⊕ at 30
   to 39 R⊕, about 0.004 g/cm³) would be stripped by a negligible loss.
4. **The class is unchanged.** The class reads the body's kind and,
   for a mini-Neptune, the trial's drawn mass (`planet::classify`), so a
   giant that keeps its envelope is a gas giant or a hot Jupiter whatever
   its kept mass; one that runs away is a bare core, classed by its
   surface. Classing a giant escaped under
   20 M⊕ by its kept mass was proposed and left out: it would break that
   rule for giants alone. The asked hot Neptunes that come out as other
   classes are an issue of their own (§ 7).
5. **Still refused.** A kept giant at 0.1 g/cm³ or more that falls
   outside Fortney's rows still fails with the giant table's
   `out-of-table`; none does on seeds 1 to 16 of the giant archetypes.

Calibration: none. Both values are read in Thorngren et al. 2023; the
scope of item 3 is the user's decision.

## 7. Result on seeds 1 to 16

System engine 45, every archetype and the unasked draw, seeds 1 to 16,
against main 1034c0a9: only seeds 7 and 11 of the asked hot Neptunes
change (both failed before; seed 7's planet is now a 6.22 M⊕ bare core,
a lava world; seed 11's escaped giant is read in the giant tables at
18.33 M⊕). Nothing else moves.

The asked hot Neptune (10 to 30 M⊕ at 2 to 8 days) comes out a hot
Neptune on 9 seeds of 16; a hot Jupiter on 2 (drawn above 20 M⊕), a lava
world on 2 (stripped to the core: seeds 2 and 7), a steam world on 2 and
a runaway greenhouse on 1 (mini-Neptunes stripped by the escape). That
the class follows the escape is the hot-Neptune desert at work; whether
the archetype should place its planet where it survives is left to an
issue.

## Searched and not found

- A radius table for 10 to 20 M⊕ with 20 to 60 % of gas over several
  irradiations, public and licensed.
- A published fate map in mass and period for 10 to 30 M⊕ gas-rich
  planets; Kurokawa & Nakamoto's Fig. 11 is for 10 M⊕ cores and larger
  planets.
- A source quantifying the error of a single-step escape.

## Sources

- Fortney, J. J., Marley, M. S. & Barnes, J. W. 2007, ApJ 659, 1661,
  arXiv:astro-ph/0612671.
- Baraffe, I., Chabrier, G. & Barman, T. 2008, A&A 482, 315,
  arXiv:0802.1810.
- Kurokawa, H. & Nakamoto, T. 2014, ApJ 783, 54, arXiv:1401.2511.
- Lopez, E. D. & Fortney, J. J. 2014, ApJ 792, 1, arXiv:1311.0329.
- Owen, J. E. & Wu, Y. 2017, ApJ 847, 29, arXiv:1705.10810.
- Owen, J. E. & Lai, D. 2018, MNRAS, doi:10.1093/mnras/sty1760,
  arXiv:1807.00012.
- Salz, M. et al. 2016, A&A 585, L2, arXiv:1511.09348.
- Thorngren, D. P., Lee, E. J. & Lopez, E. D. 2023, "Removal of Hot
  Saturns in Mass-Radius Plane by Runaway Mass Loss",
  arXiv:2211.11770v2.
- Thorngren, D. P. et al. 2016, ApJ 831, 64, arXiv:1511.07854.
- Vissapragada, S. et al. 2022, arXiv:2204.11865.
