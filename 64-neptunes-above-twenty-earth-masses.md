# Study: Neptunes above 20 Earth masses (issue #1108)

Status: option A decided by the user on 2026-12-08 (§ 6).

## Purpose and method

From 20 M⊕ the engine draws every planet as a gas giant: a heavy-element
mass from Thorngren et al. 2016's fit and an envelope `1 - Mz/M`
(`crates/system/src/planet/envelope.rs`, `GAS_GIANT_MIN_MASS` in
`crates/science/src/giants.rs`). The 20 M⊕ edge is the lower validity
bound of that fit, chosen on 2026-11-21 because the legacy 30 M⊕ "has no
source" (`draw-bounds.md`, Decisions, 1). Observed planets of 20 to 30 M⊕
are Neptunes (study 63, § 3). This study asks:

1. where the ice-to-gas transition lies, in mass or envelope fraction;
2. what radius source covers an ice giant above 20 M⊕;
3. whether the ice giants' envelope draw (0.09 to 0.20) still holds there.

Papers were read in full text (arXiv PDF text layer, extracted with
PDFKit; ar5iv where noted). Quotes are verbatim.

## 1. What the engine draws today at 20 to 30 M⊕

Thorngren et al. 2016's fit, `Mz = 57.9 (M/M_J)^0.61` M⊕, gives
`Mz = 10.7` M⊕ at 20 M⊕ and 13.7 at 30: a median envelope of 0.46 to
0.54. The draw is further limited to the cores the giant tables cover
(`core_bounds`): Fortney et al. 2007 tabulate cores of 0, 10, 25, 50 and
100 M⊕, and the 25 M⊕ core has its first row at 27.83 M⊕. Below that the
heaviest core is 10 M⊕, so a 21.54 M⊕ giant has at least 54 % of gas
(8.1 R⊕ at 0.045 au, 3.2 Gyr) and a 27.83 M⊕ one at least 64 % (9.0 R⊕).
Measured on `fix/1100-asked-enveloped` (issue #1108): 24 to 27 M⊕ drawn
with 68 to 82 % of gas.

## 2. What is observed at 20 to 50 M⊕

- **Lopez & Fortney 2014** (ApJ 792, 1, arXiv:1311.0329), § 4: "From
  10−50 M⊕, we have the Neptunes and super-Neptunes with 10− 30% of
  their mass in the envelope. Finally above 50 M⊕, planets transition to
  true gas giants where both the mass and radius are completely dominated
  by gas accreted during formation." Fig. 8 caption: "From ∼10-100 M⊕
  there is a strong increase in both radii and H/He envelope fraction
  transitioning from Neptune sized planets with ∼10% H/He up to true gas
  giants that are almost entirely H/He." Their Table 1 (envelope from
  their models, mass and radius measured):

  | Planet | M (M⊕) | R (R⊕) | H/He |
  | --- | --- | --- | --- |
  | Kepler-18 c | 17.2 | 5.48 | 23.6 % |
  | HAT-P-26 b | 18.6 | 6.33 | 31.7 % |
  | GJ 436 b | 23.0 | 4.22 | 12.0 % |
  | Kepler-4 b | 24.5 | 4.00 | 7.7 % |
  | HAT-P-11 b | 26.2 | 4.73 | 15.1 % |
  | Kepler-35 b | 40.3 | 8.16 | 47.0 % |
  | Kepler-9 c | 53.5 | 9.22 | 64.9 % |

- **Petigura et al. 2017** (AJ 153, 142, arXiv:1702.00013), Table 7,
  sub-Saturns (4 to 8 R⊕) with densities to 50 %, envelope from the
  Lopez & Fortney 2014 grid at 5 Gyr. Of the 14 between 15 and 45 M⊕,
  10 have 30 % of gas or less (Kepler-4 b 6.7 %, GJ 436 b 12.6 %, K2-27 b
  30.9 M⊕ 13.9 %, HAT-P-11 b 17.1 %, K2-39 b 39.7 M⊕ 18.1 %, Kepler-25 c
  21.4 %, K2-32 b 22.5 %, Kepler-18 c 25.7 %, Kepler-56 b 26.3 %, K2-24 b
  28.4 %); 4 have more (HATS-7 b 33.3 %, HAT-P-26 b 35.8 %, Kepler-18 d
  44.5 %, K2-24 c 27.0 M⊕ 57.3 %). § 5.3: "cool planets span a large
  range of f_env ≈ 10−50% while hot planets span a more narrow range of
  f_env ≈ 10−20%."
- **Nettelmann et al. 2010** (A&A 523, A26, arXiv:1002.4447), GJ 436 b
  at 23.17 M⊕, 4.22 R⊕: the models that agree best "have an H/He mass
  fraction of 0.13−0.145" (§ 3.1); all models span `10^-4` to 0.37.
  Figueira et al. 2009 (cited there): 10 to 20 %; Rogers & Seager 2010:
  3.6 to 14.5 %.
- **Lee 2019** (ApJ, arXiv:1904.10470): sub-Saturns "(4–8R⊕) are
  inferred to have envelope mass fractions Mgas/Mcore∼0.1–1.0, just at
  the edge of runaway gas accretion" (§ 6), and "the observed occurrence
  rates of sub-Saturns and Jupiters are comparable within ∼100 days"
  (abstract). "Gas-rich sub-Saturns/Jupiters (Mgas/Mcore>1.0) are
  nucleated only by cores that are more massive than ∼10M⊕" (§ 5). No
  total-mass boundary is given.
- **NASA Exoplanet Archive count** (study 63, § 3), 2 to 8 d, measured
  masses: median radius 4.0 R⊕ at 20 to 25 M⊕, 5.0 at 25 to 30, 6.7 at
  30 to 40.

So planets of 20 to 30 M⊕ are Neptunes with about 7 to 25 % of gas; a
few sub-Saturns of that mass have 30 to 57 %. From about 30 to 50 M⊕
both kinds are seen.

## 3. Where the engine already puts the edge

The system draw (`crates/system/src/families/laws.rs`) already parts
small planets and giants at 30 M⊕: `SMALL_MASS_MAX`, "the lower mass of
a giant in CLS IV, '0.1 M_J or 30 M_earth', roughly where runaway gas
accretion can begin" (Rosenthal et al. 2023, p. 2; study
`architecture-families/giant-planets.md`, line 430), and the giants'
mass draw starts there (`SOLAR_LIKE_GIANT_MASS`, Fulton et al. 2021,
30 to 900 M⊕). A small planet drawn at 20 to 30 M⊕ (the tail of Neil &
Rogers 2020's log-normal, or an asked hot Neptune) is a small planet for
the draw and a gas giant for the envelope: the two disagree on one
concept.

The legacy edge was also 30 M⊕ (`planet/inputs.rs`, `GAS_GIANT_MASS`,
"Calibration, no source, for 30 rather than the crossover of about 20"),
with 5 to 30 % of gas below it. The decision of 2026-11-21 replaced it
because no source was then known; Rosenthal et al. 2023 and Lopez &
Fortney 2014 § 4 are two.

## 4. Radius of an ice giant above 20 M⊕

- **Lopez & Fortney 2014 tables** (in the repo): 1 to 20 M⊕, envelope
  to 20 %. Their § 3.2: "all the models tend to agree above ∼10-20 M⊕".
- **Lopez & Fortney 2014 Eq. 3**, `R_env = 2.06 R⊕ (M/M⊕)^−0.21
  (f_env/5%)^0.59 (F/F⊕)^0.044 (age/5 Gyr)^−0.18`, with `R_core =
  (M/M⊕)^0.25` (Eq. 1). The authors: "These fits are done purely to help
  understand the qualitative behavior of our thermal evolution models,
  not to be used in place of the full models", accurate "to within
  ∼0.1 dex". Against measured planets (Eq. 1 + Eq. 3, our arithmetic;
  fluxes and ages from the NASA Exoplanet Archive `pscomppars`, read
  2026-12-08, corrected from uncited values by #1132):

  | Planet | M | H/He (LF14 / Petigura) | F (F⊕) | Age (Gyr) | Eq. 1+3 | Measured |
  | --- | --- | --- | --- | --- | --- | --- |
  | GJ 436 b | 23.0 | 12.0 % | 29 | 6 | 4.13 | 4.22 |
  | Kepler-4 b | 24.5 | 7.7 % | 1 245 | 4.5 | 4.07 | 4.00 |
  | HAT-P-11 b | 26.2 | 15.1 % | 101 | 2.69 | 4.90 | 4.73 |
  | K2-27 b | 30.9 | 13.9 % | 116 | 10.3 | 4.25 | 4.48 |
  | Kepler-35 b | 40.3 | 47.0 % | 2.6 | (5) | 5.86 | 8.16 |

  Good to 5 % up to 31 M⊕ and 15 % of gas; 28 % low at 47 % (Kepler-35 b
  has no age in the archive: 5 Gyr, Eq. 3's reference). (The
  envelope fractions come from the authors' full models, so this checks
  the fit against those models at measured points.) Against the tables
  at 20 M⊕ it is off by −10 % to +14 % (1 and 10 Gyr, 0.1 to 1000 F⊕,
  5 to 20 %): switching from table to fit at 20 M⊕ would make the radius
  jump.
- **The tables extended by Eq. 3's mass exponent.** Above 20 M⊕, the
  envelope thickness read at 20 M⊕ (same envelope, flux, age) times
  `(M/20)^−0.21`, on the engine's own core. Continuous at 20 M⊕; no new
  number (the exponent is Eq. 3's). The ratio of Eq. 3 at `M` to Eq. 3
  at 20 M⊕, at the same envelope, flux and age, is exactly that factor:
  this is Eq. 3 anchored on the tables. Against the same planets (table
  interpolated log-linearly in age, flux and envelope; core of Eq. 1;
  our arithmetic):

  | Planet | M | Tables × `(M/20)^−0.21` | Eq. 1+3 | Measured |
  | --- | --- | --- | --- | --- |
  | GJ 436 b | 23.0 | 4.24 (+0 %) | 4.13 (−2 %) | 4.22 |
  | Kepler-4 b | 24.5 | 4.04 (+1 %) | 4.07 (+2 %) | 4.00 |
  | HAT-P-11 b | 26.2 | 4.81 (+2 %) | 4.90 (+4 %) | 4.73 |
  | K2-27 b | 30.9 | 4.55 (+2 %) | 4.25 (−5 %) | 4.48 |

  (The first version of this table read Kepler-4 b at 1 540 F⊕,
  HAT-P-11 b at 130 and K2-27 b at 160, with no source and no age;
  `neptunes_are_read_above_the_tables` checks the first three rows within
  one sigma. K2-27 b is past the 30 M⊕ edge: the engine refuses it.)

  Better than Eq. 3 alone, without its jump at 20 M⊕. Eq. 3 is fitted
  to the enhanced-opacity models and the tables are solar metallicity;
  between the tables' 13 and 20 M⊕ rows (5 to 20 % of gas) the thickness
  falls as `M^−0.15` on average, from −0.37 to +0.01 (27 pairs, our
  arithmetic), so −0.21 lies inside what the tables do. A blend from the
  tables to Eq. 3 between 20 and 30 M⊕ was considered and left out: its
  weighting would be a calibration, for no gain on these planets.
- **Fortney et al. 2007** (in the repo): the 25 M⊕ core starts at
  27.83 M⊕ (10 % gas, 4.57 R⊕ at 0.045 au, 3.2 Gyr); nothing with less
  than 54 % of gas below 27.83 M⊕. Not usable at 20 to 28 M⊕.
- **Baraffe et al. 2008**: rejected in study 62, § 4 (one distance, no
  licence).

## 5. The envelope draw

Helled et al. 2011's 0.09 to 0.25 (Uranus and Neptune) and the tables'
0.20 cap give the 10 to 20 M⊕ draw. Lopez & Fortney 2014 § 4 put the
Neptunes of 10 to 50 M⊕ at 10 to 30 %; GJ 436 b 12 to 14.5 %, HAT-P-11 b
15 %, K2-27 b 14 %, Kepler-4 b 7 to 8 %: all inside 0.09 to 0.20 or
just below. The draw can be kept as it is up to the new edge.

## 6. Options

| Option | Edge | Radius 20 to edge | Source | What it gives |
| --- | --- | --- | --- | --- |
| A (proposed) | 30 M⊕, the value `SMALL_MASS_MAX` already holds | tables extended by `(M/20)^−0.21` | Rosenthal et al. 2023 (already in the draw), Lopez & Fortney 2014 § 4 and Eq. 3 | One edge for draw and envelope; 20 to 30 M⊕ are Neptunes of 9 to 20 % gas; giants (drawn from 30 M⊕) unchanged |
| A′ | 30 M⊕ | Eq. 1 + 3 above 20 M⊕ | same | Jump of up to 14 % at 20 M⊕ |
| B | 50 M⊕ | as A, extended to 2.5× the last row | Lopez & Fortney 2014 § 4 | Giants drawn at 30 to 50 M⊕ (Fulton) would become Neptunes: contradicts the draw and the sub-Saturns of Lee 2019 |
| C | 20 M⊕, Neptune or giant drawn | — | none for the share | Needs a share of Neptunes against sub-Saturns at each mass: no paper gives it (calibration) |

Decision (user, 2026-12-08): **option A**. Option A′ adds nothing over A
(§ 4) and B and C are left out for the reasons in the table.

Known departures of A:

- Sub-Saturns of 20 to 30 M⊕ with 30 to 57 % of gas (HAT-P-26 b,
  Kepler-18 d, K2-24 c) are not drawn; at 30 M⊕ the envelope still jumps
  from at most 0.20 to the Thorngren band (median 0.54).
- Above 20 M⊕ the radius is an extrapolation of the tables by the
  authors' own fit exponent, up to 1.5× the last row.

## 7. Effect to measure before and after

Every system: the unasked small planets drawn at 20 to 30 M⊕ and the
asked hot Neptunes (10 to 30 M⊕). The oracle, the censuses and the full
`mise run test:heavy -- --no-fail-fast` before and after.

## Searched and not found

- A paper giving the share of Neptunes against sub-Saturns at a given
  mass (needed for option C).
- A published radius grid for 20 to 30 M⊕ with 5 to 20 % of gas under
  irradiation and age (Lopez & Fortney 2014 publish 1 to 20 M⊕ only).

## Sources

- Fortney, J. J., Marley, M. S. & Barnes, J. W. 2007, ApJ 659, 1661,
  [doi:10.1086/512120](https://doi.org/10.1086/512120).
- Lee, E. J. 2019, "The Boundary between Gas-rich and Gas-poor Planets",
  ApJ 878, 36, [arXiv:1904.10470](https://arxiv.org/abs/1904.10470).
- Lopez, E. D. & Fortney, J. J. 2014, ApJ 792, 1,
  [arXiv:1311.0329](https://arxiv.org/abs/1311.0329).
- Nettelmann, N., Kramm, U., Redmer, R. & Neuhäuser, R. 2010, A&A 523,
  A26, [arXiv:1002.4447](https://arxiv.org/abs/1002.4447).
- Petigura, E. A. et al. 2017, AJ 153, 142,
  [arXiv:1702.00013](https://arxiv.org/abs/1702.00013).
- Rosenthal, L. J. et al. 2023 (CLS IV), as cited in
  `docs/superpowers/studies/2026-11-21-architecture-families/giant-planets.md`.
- Thorngren, D. P. et al. 2016, ApJ 831, 64,
  [arXiv:1511.07854](https://arxiv.org/abs/1511.07854).
- Study 62 (giants below the giant mass), study 63 (where the hot
  Neptune lives).
