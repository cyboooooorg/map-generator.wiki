# Study: metal-rich giants left by the escape (issue #1166)

Status: decided 2026-12-09 by the user: option B with its two calibrations (§ 6); implemented in #1166.

Issue: [#1166](https://github.com/cyboooooorg/map-generator/issues/1166),
under track T0
([#602](https://github.com/cyboooooorg/map-generator/issues/602)); it
blocks [#701](https://github.com/cyboooooorg/map-generator/issues/701)
(study 72), whose near-ultraviolet loss reaches the gap far more often.
Reference pages:
[What are planets made of?](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/planet-interiors.md),
"Giants and the metallic hydrogen boundary", and
[Planet atmospheres](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/planet-atmospheres.md),
"Envelope escape".

## Purpose and method

Since #1045 (study 62) a giant keeps its structure through the escape:
`enveloped` reads it again in Fortney, Marley & Barnes 2007 at its kept
mass, with its drawn heavy-element mass as the core. Escape removes gas,
not heavy elements, so a stripped giant is lighter and richer in heavy
elements than any giant the draw makes. `giant` interpolates linearly in
the core between the blocks of 0, 10, 25, 50 and 100 M⊕; a core of 50 to
100 M⊕ needs a row of the 100 M⊕ block, which starts at 129.15 M⊕, and a
core of 25 to 50 M⊕ needs the 50 M⊕ block, which starts at 59.95 M⊕.
Under those floors `giant` returns `science.giant.out-of-table`. No other
table in `crates/science/data` covers these planets: Lopez & Fortney
2014 stop at 20 M⊕ and an envelope of 0.20.

This study asks:

1. which published grids give the radius of planets of about 30 to
   150 M⊕ with a heavy-element fraction Z of 0.3 to 0.99, hot and 0.1 to
   10 Gyr old (§ 2);
2. how far they lie from Fortney et al. 2007 where both exist, and how to
   join them (§ 3);
3. whether such planets are observed (§ 4);
4. what the fallbacks cost (§ 5).

Read on origin/main 790eddeb: `crates/science/src/giants.rs` (`giant`,
`core_bounds`, `GiantError`), `crates/science/data/GIANTS.md`,
`crates/science/src/envelope.rs`, `crates/system/src/planet/envelope.rs`
(`heavy_mass`) and `enveloped.rs`. Each source below says how far it was
read: "abstract", "full text" (arXiv HTML or PDF), "table read" (the
data file itself, downloaded and opened) or "not reached". The data files
were fetched on 2026-12-09 into a scratch directory, not into the
repository; their sha256 are under § 2.1.

## 1. The failing planets

The ten planets known to fail, from the issue and its comments. Z is the
core over the kept mass.

| # | Where found | Kept mass (M⊕) | Core (M⊕) | Z | Envelope |
| --- | --- | --- | --- | --- | --- |
| 1 | seed 74, `--archetype hot-jupiter=1`, branch of #701 (asked slot, the system fails) | 117.66 | 52.84 | 0.449 | 0.551 |
| 2 | plain draw, seed 557, main 790eddeb | 76.5 | 51.7 | 0.676 | 0.324 |
| 3 | plain draw, seed 2738 | 120.1 | 76.5 | 0.637 | 0.363 |
| 4 | plain draw, seed 2208 | 56.7 | 56.1 | 0.989 | 0.011 |
| 5 | plain draw, seed 1177 | 57.9 | 34.4 | 0.594 | 0.406 |
| 6 | plain draw, seed 916 | 58.5 | 35.6 | 0.609 | 0.391 |
| 7-10 | seeds 28 and 46, `lava-world` or `mercury-like`, main f9a7e035 (drawn siblings) | 96.9 to 124.2 | 79.7 to 87.7 | 0.64 to 0.91 | 0.09 to 0.36 |

The issue gives only the ranges of cases 7 to 10, not each pair; a test
needs the pairs, with the flux and age, captured first. Cases 1 to 10
were proposed at 0.006 to 0.016 AU (case 1 at 0.060 AU round a 2.71 M☉,
12 600 K host), so their flux lies above the 2 500 F⊕ of Fortney's
0.02 AU, where `giant` already clamps the distance.

Nine of ten lie at Z = 0.45 to 0.91; case 4 is a core with 1 % of gas.

## 2. Published grids for 30 to 150 M⊕ at high Z

### 2.1 Baraffe, Chabrier & Barman 2008 (table read)

A&A 482, 315, arXiv:0802.1810 (full text read, ar5iv). The grid is on
the first author's page,
[PLANET08](https://perso.ens-lyon.fr/isabelle.baraffe/PLANET08/): four
files, isochrones and tracks, irradiated and not. `FILES_DESCRIPTION`:
"Grid of models from 10 Mearth to 10 Mjup. Each file contains 4 tables
corresponding to different heavy material enrichments Z: ... Z=0.02 ...
Z=0.10 ... Z=0.50 ... Z=0.90", irradiation "from a Sun at 0.045 AU".

- **Masses**: 10, 20, 50, 100, 159 and 318 M⊕ at Z = 0.5 and 0.9 (and to
  3 180 M⊕ at Z = 0.02 and 0.1).
- **Ages**: isochrones at 0.01, 0.05, 0.1, 0.5, 1, 3, 5 and 7 Gyr; the
  tracks run to 10 Gyr (checked for every mass at Z = 0.9).
- **Irradiation**: one case, the Sun at 0.045 AU (about 494 F⊕), and a
  non-irradiated set. Fortney et al. have five distances.
- **Placement and material** (§ 7, full text): Z = 0.1 is all in a core;
  at Z = 0.5 and 0.9, light planets (about 20 M⊕ and less) have a core,
  heavier ones have the heavy material "spread over the whole planet"
  with the additive volume law and the SESAME water equation of state.
  Water only, where Fortney's cores are 50/50 ice and rock.
- **Validity**: the abstract warns that "for a fraction of heavy material
  larger than 20% of the planet mass" its distribution "affects
  substantially the evolution and thus the radius at a given age". The
  conclusion's "This approximation become more dubious, and even wrong,
  above this limit" is about the effective-helium (`Y_equiv`) shortcut,
  which the published Z = 0.5 and 0.9 grids do not use (they use the
  additive volume law). Their Table 1 (20 M⊕, Z = 0.5, 1 Gyr, 0.045 AU):
  core 0.890 to 0.901 R_J, distributed with SESAME 0.858 R_J, "∼4%
  difference at t=1 Gyr (7% at 5 Gyr)"; their Table 2 (318 M⊕, Z = 0.5):
  core 0.841 to 0.861, distributed 0.765 to 0.811, "up to 12%
  difference in R".
- **Licence**: none stated on the page or in `FILES_DESCRIPTION`. The
  values at 20 M⊕ to 1 M_J and 0.5, 1 and 5 Gyr are also printed in the
  paper's Tables 4 and 5. This is the situation of the Fortney files
  already shipped (`GIANTS.md`, "Licence of the Fortney tables": none
  stated, cite paper and page).
- **Files** (sha256): `FILES_DESCRIPTION`
  `6b41b16cc173c12f71fb5f607d0449fabc0f7c1cb3682d2816a01f3b3daf1896`,
  `PLANET08_iso.irrad`
  `736045af8591e789725f7d5381b942eaeff7ae376598940fd4fddf12ed295760`,
  `PLANET08_iso.noirrad`
  `b265e39a101f514651d9653f900e11b4625a059f48a8c031f807d7d34a80b993`,
  `PLANET08_tracks.irrad`
  `c3104594341166fc53c31f6d4f2383494a0f4e94c3aaad54be0cc219b7b02841`.
  `R_jup = 7.149d9 cm`, the same as Fortney's 71 492 km to 0.003 %.

Irradiated isochrones read in `PLANET08_iso.irrad` (R_J):

| Z | M (M⊕) | 0.1 Gyr | 1 Gyr | 3 Gyr | 5 Gyr | 7 Gyr |
| --- | --- | --- | --- | --- | --- | --- |
| 0.5 | 50 | 0.966 | 0.798 | 0.747 | 0.725 | 0.711 |
| 0.5 | 100 | 0.883 | 0.787 | 0.751 | 0.736 | 0.727 |
| 0.5 | 159 | 0.872 | 0.790 | 0.760 | 0.747 | 0.739 |
| 0.9 | 50 | 0.698 | 0.534 | 0.488 | 0.469 | 0.459 |
| 0.9 | 100 | 0.684 | 0.560 | 0.516 | 0.498 | 0.489 |
| 0.9 | 159 | 0.684 | 0.574 | 0.535 | 0.522 | 0.513 |

It covers cases 1 to 3 and 5 to 10 in mass and Z (case 10's upper end,
87.7 in 96.9, is Z = 0.905, at the edge). Not case 4 (Z = 0.989).

### 2.2 Fortney, Marley & Barnes 2007 (full text read)

ApJ 659, 1661, arXiv:astro-ph/0612671. Heavy elements are only in a core:
"Below the H/He envelope we assume that heavy elements are found within a
distinct core", and the envelope adiabats "do not include heavy
elements". The abstract says "we consider cores up to 90% of the total
planet mass", and Fig. 7 draws planets of 10, 50 and 90 % heavy elements
at 4.5 Gyr and the five distances, with "a constant percentage of
planetary mass" as the core. Those curves are a figure only: the
author's page ([Models of Planetary Radii](https://www.ucolick.org/~jfortney/models.htm))
offers the 25 files already in the repository and no file at a fixed
fraction or with a core above 100 M⊕. Pure ice, rock and iron planets are
computed "from masses of 0.01 to 1000 M⊕" (Table 1 printed to 316 M⊕),
with Eq. 7 and 8 fitted "for planetary masses from 0.01 to 100 M⊕". No
fit is given for a core with a thin envelope.

### 2.3 Müller & Helled 2021, `planetsynth` (full text read, code read)

MNRAS 507, 2094, arXiv:2108.00949. A grid of about 45 000 MESA models,
interpolated by the Python package
[planetsynth](https://github.com/tiny-hippo/planetsynth) (MIT licence,
"Copyright (c) 2022 Simon Müller"). Bounds in `planetsynth/main.py`:
mass 0.1 to 30 M_J (31.8 M⊕ upwards); Z up to 0.80 below 1 M_J, 0.50 to
3 M_J, 0.20 to 5 M_J, 0.04 above; atmospheric Z to 0.10; log flux 1 to
9 in erg s⁻¹ cm⁻² (the top is about 735 F⊕); ages 10 Myr to 10 Gyr.
Heavy elements below 5 M_J sit "in a compact core" when Z differs from
the envelope's. The authors advise caution above 2 × 10⁸ erg s⁻¹ cm⁻²
(about 150 F⊕) since inflation is not constrained there, and the models
have no photoevaporation. The data are a pickled scipy
`RegularGridInterpolator` of about 250 MB in five zip parts; the models
themselves are "on request". The grid nodes were not read.

It covers cases 1 to 3, 5, 6 and part of 7 to 10 in Z (to 0.80), not
case 4 nor the cases above Z = 0.80, and every case only by clamping the
flux.

### 2.4 Lopez & Fortney 2014 (already in the repository)

ApJ 792, 1, arXiv:1311.0329: 1 to 20 M⊕, envelopes 0.01 to 20 %, on an
Earth-like rocky core (`GIANTS.md`, study 65 § 2). Not usable at 30 to
150 M⊕; their Eq. 3 is bounded at 30 M⊕ by study 65.

### 2.5 Thorngren et al. 2016 (full text read)

ApJ 831, 64, arXiv:1511.07854. Structure models put "up to 10 M⊕ into a
pure heavy element core" and mix the rest into the envelope; the code is
"a new Python code created for this study", with no release or grid
stated. The sample is cool (`F < 2×10⁸ erg s⁻¹ cm⁻²`, about 150 F⊕).
Not a usable grid; its planets are in § 4.

### 2.6 Zeng et al. 2019 (abstract, tables read)

PNAS, arXiv:1906.04253. Tables on the
[author's page](https://lweb.cfa.harvard.edu/~lzeng/planetmodels.html):
H₂ envelopes of 0.1, 0.3, 1, 2 and 5 % on Earth-like or 50 % water cores,
at 300 to 2 000 K, at a 1 mbar surface. The two files opened
(`Earthlike5h1000K1mbar.txt`, `halfh2o5h1000K1mbar.txt`) run from 3.15 to
67.2 M⊕ in 9 or 10 rows, the second column read as the radius in R⊕
(67.2 M⊕ with 5 % on a half-water core: 5.08 R⊕); the columns are not
labelled in the file. No age, no licence stated (the page's "all rights
reserved" is for its interactive tool). It reaches case 4 (1.1 % of gas
at 56.7 M⊕) and nothing above 5 % of gas.

### 2.7 Chen & Kipping 2017 (full text read, fit only)

ApJ 834, 17, arXiv:1603.08614. An empirical, probabilistic mass-radius
relation; the Neptunian class runs from 2.04 M⊕ to 0.414 M_J (about
132 M⊕) with `R ∝ M^0.589` and an intrinsic scatter of 14.6 %. It has no
composition or flux variable: "orbital periods, insolations,
metallicities" are absorbed into the scatter. It cannot use the core the
model knows, so it would discard it.

### 2.8 Others

Linder et al. 2019 (no irradiation, envelope tied to formation; study 65)
and Chen & Rogers 2016 (to 20 M⊕) do not cover the region. Mordasini et
al. 2012 and Howe & Burrows 2015 were not reached.

## 3. Overlap with Fortney et al. 2007, and the join

Where both give a radius at 0.045 AU (Fortney read with `giant`'s own
interpolation, linear in log mass and log age and in the core; Baraffe's
isochrones as printed):

| Z | M (M⊕) | Fortney core (M⊕) | 1 Gyr: Fortney / Baraffe | 3 Gyr | 5 Gyr |
| --- | --- | --- | --- | --- | --- |
| 0.1 | 50 | 5 | 1.080 / 1.120 (+3.7 %) | +5.9 % | +6.5 % |
| 0.1 | 100 | 10 | 1.075 / 1.091 (+1.5 %) | +2.2 % | +2.4 % |
| 0.1 | 159 | 15.9 | 1.085 / 1.089 (+0.4 %) | +0.9 % | +1.2 % |
| 0.5 | 50 | 25 | 0.767 / 0.798 (+4.1 %) | +2.9 % | +2.3 % |
| 0.5 | 100 | 50 | 0.795 / 0.787 (−1.0 %) | −1.5 % | −1.8 % |
| 0.5 | 159 | 79.5 | 0.801 / 0.790 (−1.4 %) | −2.0 % | −2.3 % |

Percentages are Baraffe over Fortney (our arithmetic). The two agree to
−2.3 to +6.5 % where they overlap, within the 4 to 12 % that Baraffe et
al. give for the placement of the heavy elements alone; their paper
reports "an excellent agreement for jovian-mass planets using the same
assumptions" and "Small differences ... for Neptune-mass planets". At
Z = 0.9 there is no overlap: Fortney has no 90 % core below 129 M⊕.

Three ways to join them:

- **By domain.** Fortney where it has rows, Baraffe where it refuses. The
  radius jumps at Fortney's floors (59.95 and 129.15 M⊕ for a given
  core) by the overlap difference at 0.045 AU, and by more elsewhere,
  since Baraffe has one irradiation: at 0.02 AU Fortney's core-50 planet
  of 100 M⊕ is 0.870 R_J at 1 Gyr against Baraffe's 0.787 (−10 %).
- **As a ratio on Fortney's largest core.** Read Fortney at the kept mass
  with the largest core its blocks cover there (50 M⊕ from 59.95 M⊕,
  25 M⊕ from 27.83, as `core_bounds` gives), then multiply by Baraffe's
  `R(M, Z) / R(M, Z_cap)`, `Z_cap` the capped core over the mass. Fortney
  keeps the flux and age dependence; Baraffe only says how much smaller
  the extra heavy elements make the planet. At the 129.15 M⊕ floor, at
  0.045 AU and 1 Gyr, the ratio gives 0.860, 0.740 and 0.704 R_J for
  cores of 52.84, 76.5 and 85 M⊕, where Fortney's own rows give 0.862,
  0.734 and 0.688: jumps of −0.1, +0.9 and +2.3 %. Its assumptions are
  calibrations: Baraffe is read linearly in Z between 0.1, 0.5 and 0.9
  (three points), and its ratio at 0.045 AU is used at every flux. The
  last is checked against Baraffe's own non-irradiated grid: at 100 M⊕
  and 1 Gyr, `R(0.9)/R(0.5)` is 0.712 irradiated and 0.735 without,
  `R(0.5)/R(0.1)` 0.721 and 0.758, so the ratio moves by 3 to 5 % between
  no light and 494 F⊕. No source tells how it moves above.
- **Replace.** Baraffe everywhere loses Fortney's five distances and
  their 50/50 ice-rock core; planetsynth everywhere moves every giant of
  the engine, starts at 31.8 M⊕ (a giant escaped under it, study 62,
  would still need Fortney) and stops at Z = 0.8 and 735 F⊕.

## 4. Observed planets in the region

Yes, they exist, hot and cool:

- **Thorngren et al. 2016**, Table 2 (full text): of their 17 planets of
  30 to 150 M⊕, Kepler-145 c (0.25 M_J, 0.39 R_J, `Zp` = 0.92), Kepler-413
  b (0.21 M_J, 0.39 R_J, 0.89), CoRoT-8 b (0.22 M_J, 0.57 R_J, 0.66),
  K2-19 b (0.19 M_J, 0.67 R_J, 0.48), WASP-139 b (0.12 M_J, 0.80 R_J,
  0.42), Kepler-16 b (0.33 M_J, 0.75 R_J, 0.39). All under about 150 F⊕
  by selection.
- **Petigura et al. 2017**, Table 7 (full text): Kepler-413 b 51.0 M⊕,
  4.35 R⊕, `fenv` 10.8 %; Kepler-101 b 51.1 M⊕, 5.77 R⊕, 19.5 %; K2-108 b
  59.4 M⊕, 5.28 R⊕, 16.0 %; CoRoT-8 b 69.9 M⊕, 6.39 R⊕, 32.2 %. Their
  `fenv` comes from the Lopez & Fortney grid at 5 Gyr; the paper does not
  say how it was read above 20 M⊕.
- **HD 149026 b**, Sato et al. 2005 (abstract): "Msin(i)=0.36 Mjup" at
  "0.042 AU", radius "0.725 +/- 0.05 Rjup", models suggesting "a ~67
  Mearth core" (Z about 0.59, close to cases 3, 5 and 6, and hot).
- **TOI-1853 b**, Naponiello et al. 2023 (abstract): "a mass of 73.2 +-
  2.7 Earth masses", "a radius of 3.46 +- 0.08 Earth radii", 1.24 days;
  "heavy elements dominate its mass". Fortney's Eq. 7 gives 3.76 R⊕ for a
  73.2 M⊕ ice-rock sphere: a near-pure core at this mass, like case 4.
- **TOI-849 b** (study 69, § 3): 40 M⊕, envelope at most 3.9 %.

None of these is attributed to XUV escape (study 69: photoevaporation
removes a few percent of a hot Jupiter); the model reaches them through
escape, Thorngren et al. 2016 and the papers above through formation.
Either way the region is populated, so refusing it removes real planets.
The NASA Exoplanet Archive was not reached (§ Searched and not found), so
no count is given.

## 5. Fallbacks

**A. Cap the core** at the largest core Fortney covers at the kept mass
(`core_bounds`), the issue's first option. The heavy-element mass is a
traced node, so the cap is one too, and it turns heavy elements into gas,
the reverse of what escape does. Error at 0.045 AU and 1 Gyr against
Baraffe at the planet's own Z (§ 3's ratio gives nearly the same):

| Case | M / core (M⊕) | Capped core | Capped radius (R_J) | Baraffe at Z (R_J) | Error |
| --- | --- | --- | --- | --- | --- |
| 1 | 117.66 / 52.84 | 50 | 0.847 | 0.827 | +2 % |
| 2 | 76.5 / 51.7 | 50 | 0.677 | 0.685 | −1 % |
| 3 | 120.1 / 76.5 | 50 | 0.854 | 0.712 | +20 % |
| 5 | 57.9 / 34.4 | 25 | 0.821 | 0.735 | +12 % |
| 6 | 58.5 / 35.6 | 25 | 0.825 | 0.726 | +14 % |
| test | 110 / 85 | 50 | 0.826 | 0.634 | +30 % |
| 7-10 (corner) | 124.2 / 79.7 | 50 | 0.864 | 0.710 | +22 % |
| 4 | 56.7 / 56.1 | 25 | 0.813 | none (Z = 0.99) | over +50 % |

For case 4, Baraffe's Z = 0.9 at about 57 M⊕ is 0.54 R_J and Fortney's
Eq. 7 core alone 3.56 R⊕ (0.32 R_J); the cap's 0.81 R_J is far above
both. The cap is harmless where the core barely exceeds a block (cases 1
and 2) and wrong by 12 to 30 % and more elsewhere.

**B. Keep refusing** until the integrated structure of #621 computes such
planets. Today the placement drops a sibling (#1101 will record why);
an asked slot fails the whole system (case 1), which blocks #701.

## 6. Options and recommendation

| Option | Covers | Radius error or jump | New data | Calibrations |
| --- | --- | --- | --- | --- |
| A. Cap the core | 10 of 10 | −1 to +30 %, over +50 % for case 4 | none | the cap (a departure) |
| B. Baraffe 2008 as a ratio on Fortney's capped core | 9 of 10 (not case 4) | overlap −2.3 to +6.5 %; jump at the floors 0 to 2.3 % | one 64 KB file (tracks, to 10 Gyr), no licence stated, as Fortney's | linear in Z; ratio at 0.045 AU used at every flux (3-5 % between no light and 494 F⊕) |
| B'. B, plus Z from 0.9 to 1 joined to Eq. 7's bare core | 10 of 10 | unknown above Z = 0.9 (Zeng's 5 % envelopes sit well above a straight line) | as B | B's, and the 0.9-1 join |
| C. planetsynth | about 5 to 8 of 10 (Z ≤ 0.8), flux clamped | not measured | 250 MB pickle, MIT; or a sub-grid sampled from it | flux clamp above 735 F⊕; a join with Fortney |
| D. Keep refusing (#621) | 0 of 10 | none | none | none |

**Decision (user, 2026-12-09): B**, with its two calibrations. Recommendation: **B**, with case 4 left
refused (the same `out-of-table`, now only above Z = 0.9). It keeps
Fortney as the one giant model, uses a published grid for exactly the
part Fortney lacks, joins without a visible jump, and needs one small
data file with the same provenance status as the one shipped. Its two
calibrations get `Calibration:` doc comments and a calibration section in
planet-interiors. If a planet of 99 % core must also be kept, B' or a
handover to a bare-core structure (the planet is a remnant core in all
but name, study 69) is a separate question.

A is acceptable only as a stopgap with its error documented: it is
within 2 % for two of the ten cases and wrong by up to 30 % for the
others. C is the most complete model but would ship an opaque pickle or
values sampled from it, stop at Z = 0.8, and invite replacing Fortney,
a larger change than #1166.

## 7. Test cases for the fix

Tier 1, in `science::giants` (or the new reader):

1. Each of cases 1 to 3, 5 and 6 (and 7 to 10 once their pairs, flux and
   age are captured; until then the issue's own 110 M⊕ with 85 M⊕)
   returns a radius, at 0.045 AU and 1 Gyr and at the flux and age of
   the failing trial, never `out-of-table`.
2. The overlap of § 3 within its stated spread: the 0.045 AU,
   Z = 0.5, 100 M⊕ planet within 2 % of Baraffe's 0.787 R_J at 1 Gyr.
3. Continuity at the floors: for cores of 52.84, 76.5 and 85 M⊕, the
   radius just under 129.15 M⊕ within 2.5 % of Fortney's row at 129.15;
   for a core of 35 M⊕, likewise at 59.95.
4. Monotonic in Z: at fixed mass, flux and age, a heavier core gives a
   smaller radius.
5. Case 4 (56.7 / 56.1 M⊕) still refused under B (or read under B').

Tier 2 / system: seed 74 with `--archetype hot-jupiter=1` on #701's
branch draws its hot Jupiter; plain draws 557, 916, 1177 and 2738 read
their giant (2208, at Z 0.989, and seed 46's lava-world sibling, at Z
0.905, stay refused under B); a system engine bump. Measured on the fix
(#1166): those plain draws' giants, now read, are still spent by the
placement as not clear of the star, so they change only which inner
hot Jupiter is kept; the asked hot Jupiter of #701's seed 74 is the one
that gets through. The seeds of cases 3 to 6 were corrected after the
fix captured each planet's values.

## Searched and not found

- A published grid at Z above 0.9 for 30 to 150 M⊕ with ages and several
  irradiations: Baraffe et al. stop at 0.9, planetsynth at 0.8, Fortney's
  90 % curves are a figure at 4.5 Gyr only.
- A grid of metal-rich giants at several irradiations above 500 F⊕: none
  besides Fortney's (core to 100 M⊕, floors above).
- How the radius ratio between two Z depends on the flux above 494 F⊕.
- Not reached: the NASA Exoplanet Archive (the TAP request was blocked
  by its firewall, then refused by this session's permission check),
  Fortney et al. 2006 on HD 149026 b, Mordasini et al. 2012, Howe &
  Burrows 2015, the planetsynth grid nodes and its underlying models
  ("on request"), the column labels and model ages of Zeng's tables, the
  licence of Chen & Kipping's Forecaster code.

## Sources

- Baraffe, I., Chabrier, G. & Barman, T. 2008, A&A 482, 315,
  [arXiv:0802.1810](https://arxiv.org/abs/0802.1810); grid files at
  [perso.ens-lyon.fr/isabelle.baraffe/PLANET08](https://perso.ens-lyon.fr/isabelle.baraffe/PLANET08/),
  read 2026-12-09.
- Chen, J. & Kipping, D. 2017, ApJ 834, 17,
  [arXiv:1603.08614](https://arxiv.org/abs/1603.08614).
- Fortney, J. J., Marley, M. S. & Barnes, J. W. 2007, ApJ 659, 1661,
  [arXiv:astro-ph/0612671](https://arxiv.org/abs/astro-ph/0612671);
  [Models of Planetary Radii](https://www.ucolick.org/~jfortney/models.htm).
- Lopez, E. D. & Fortney, J. J. 2014, ApJ 792, 1,
  [arXiv:1311.0329](https://arxiv.org/abs/1311.0329).
- Müller, S. & Helled, R. 2021, MNRAS 507, 2094,
  [arXiv:2108.00949](https://arxiv.org/abs/2108.00949);
  [planetsynth](https://github.com/tiny-hippo/planetsynth) (MIT).
- Naponiello, L. et al. 2023, Nature 622, 255,
  [arXiv:2309.01464](https://arxiv.org/abs/2309.01464) (abstract).
- Petigura, E. A. et al. 2017, AJ 153, 142,
  [arXiv:1702.00013](https://arxiv.org/abs/1702.00013).
- Sato, B. et al. 2005, ApJ 633, 465,
  [arXiv:astro-ph/0507009](https://arxiv.org/abs/astro-ph/0507009)
  (abstract).
- Thorngren, D. P., Fortney, J. J., Murray-Clay, R. A. & Lopez, E. D.
  2016, ApJ 831, 64, [arXiv:1511.07854](https://arxiv.org/abs/1511.07854).
- Zeng, L. et al. 2019, PNAS 116, 9723,
  [arXiv:1906.04253](https://arxiv.org/abs/1906.04253) (abstract);
  [Planet Models tables](https://lweb.cfa.harvard.edu/~lzeng/planetmodels.html).
- Studies 62 (giants below the giant mass), 65 (sub-Saturns of 20 to
  30 Earth masses), 69 (escape of giants and naked cores) and 72
  (near-ultraviolet escape around hot stars).
