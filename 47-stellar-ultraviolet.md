# Study: the model spectra's ultraviolet against measured stars, for issue #877

> Written 2026-12-02 for issue #877 (track T11, #757). The table of
> stellar spectra (`crates/science/data/stellar-spectra.tsv`, study 35)
> gives the Sun 31 % more light at 0.20-0.32 µm, ozone's Hartley band,
> than TSIS-1 measures; study 46 § 10 found it worth +12.9 K at 1 hPa in
> Earth's radiative-convective equilibrium. This study asks whether the
> excess is the Sun's alone or the models', measures it on nearby dwarfs
> observed by HST/STIS, and proposes a correction for every host. No code
> was written; the probes are scratch scripts outside the repository.

## Purpose and method

Four questions, from the brief:

1. Is the model's ultraviolet excess documented, and how does it vary
   with the star?
2. Which measured spectra cover 200-320 nm for main-sequence stars of
   known temperature and metallicity?
3. How large is the excess, by temperature and metallicity, on the
   model's own bands?
4. What correction can be sourced, for the Sun and for every host?

**The measure.** For a spectrum `s` on the shortwave's 240 bands (0.2 to
5 µm, even in ln λ; edge 35 is 319.8 nm, edge 120 exactly 1.000 µm), the
ultraviolet ratio is the light of bands 0-34 (200-320 nm) over that of
bands 35-119 (320-1000 nm). A star's departure is its measured ratio
over the table's at its temperature and metallicity (`star_bands`'
bilinear interpolation, reproduced in the probe). Dividing by the
320-1000 nm light removes the distance, the star's radius and the
instrument's absolute calibration; the measured spectra stop at 1 µm.

**The binning** is the table's (`SPECTRA.md`, "Binning"): each sample's
cell, between the midpoints with its neighbours, shared among the bands
by overlap. A star counts only if its spectrum covers bands 0-119 to
99 %.

**The literature** was read in the papers' own text (arXiv or journal
PDFs) by a research subagent; the quotes below are its reading, with
sections and figures.

## Findings

### 1. The Sun

| On the 240 bands | Table, 5772 K, [M/H] 0 | TSIS-1 HSRS v1 (committed `tsis-sun.tsv`) | TSIS-1 HSRS v2, full spectrum |
| --- | --- | --- | --- |
| Share of 0.2-5 µm below 320 nm | 0.0259 | 0.0198 | 0.0198 |
| Ratio (200-320)/(320-1000) | 0.03844 | 0.02901 | — |
| Table over measured, that ratio | — | 1.325 | 1.324 |
| Table over measured, 200-250 nm | — | 1.262 | — |
| Table over measured, 250-290 nm | — | 1.346 | — |
| Table over measured, 290-320 nm | — | 1.278 | — |

The ratio moves steeply with temperature: the table's rows at 5700 and
5800 K give 1.228 and 1.362 over TSIS-1, about 13 % per 100 K. A star's
departure therefore carries its temperature's error: 60 K is 8 %.

**TSIS-1's versions.** The committed `tsis-sun.tsv` is binned from
LISIRD's `tsis1_hsrs_1nm.csv` (SHA-256 `1cf3b07e…`, the same file LISIRD
serves on 2026-12-02), which starts at 202 nm. Version 2 (Coddington et
al. 2023) "corrects the radiometric baseline" at 202-210 nm and extends
the spectrum from 0.115 to 200 µm (LISIRD `tsis1_hsrs_binned_fs`). On
202-210 nm version 2 holds 0.867 of version 1's light, on 210-240 nm
0.976, on 240-320 nm 0.988, on 320-1000 nm 0.999. Band 0 (200.0-202.7 nm)
is a quarter covered by version 1: its table-over-measured ratio reads
0.31 against 1.09 for band 1, an artefact of the coverage; version 2
covers it (1.21). Version 2 also removes the 5772 K black body that
continues version 1 past 2730 nm.

### 2. What the literature says

- **The excess is known for the Sun.** "Independent of the solar
  atmosphere model and abundances, the LTE calculations overestimate the
  UV irradiance up to about 300 nm" (Shapiro et al. 2010, § 4.1.1,
  Figs. 3-4); "due to missing opacity in the UV, the flux appears to be
  significantly higher than measured" (§ 1). Their remedy, extra
  opacity in the opacity distribution functions, is tuned to the Sun.
- **And for G dwarfs, without a law.** On six G dwarfs of CALSPEC, "no
  model matches the data to 20 % over the entire 2000-3000 Å range",
  and BOSZ, ATLAS9 and MARCS "are always higher than the data in the
  2650 Å region for all six stars" (Bohlin et al. 2017, § 5.1, Fig. 6),
  because "line-blanketing removes over half of the continuum flux"
  below 3000 Å and the atomic lines are incompletely known.
- **The cause is debated.** Missing continuum opacity (Shapiro et al.
  2010), Mg I bound-free opacity and abundances (Allende Prieto 2008),
  line data (Allende Prieto, Hubeny & Lambert 2003). Short & Hauschildt
  (2009) find the extra opacity "increasingly important with decreasing
  Teff ... from mid-F to early K" at 300-420 nm.
- **M dwarfs are another problem.** PHOENIX BT-Settl models
  "overpredict the broad band continuum by a factor of 2-4" at
  0.29-0.57 µm (Wilson et al. 2025, § 3.5), and below 300 nm an M dwarf's
  light is mostly chromospheric, which a photosphere does not describe.
- **No correction by spectral type is published.** Rugheimer et al.
  (2015, § 2.1) replace the models by IUE spectra below 300 nm, star by
  star; nothing gives a factor by temperature.

Husser et al. (2013) checked PHOENIX's Sun in the optical only (§ 3.3):
the 31 % at 200-320 nm is a new measurement.

### 3. Measured spectra

| Library | Range | Stars | Notes |
| --- | --- | --- | --- |
| NGSL v2 (Lindler & Heap, MAST `stisngsl` README) | 0.17-1.02 µm, R ≈ 1000 | 379 | G230LB in-order scatter subtracted by a fit on 103 red stars (its README, § 3.1); parameters from Koleva & Vazdekis (2012) |
| LOWLIB (Pal et al. 2023; MAST `lowlib`, doi:10.17909/kmdt-pw63) | about 0.2-1 µm, R ≈ 1000 | 513 | Supersedes NGSL; literature T_eff, log g, [Fe/H], parallax; fluxes with and without the dust correction; CC BY 4.0 |
| Pickles 1998, IUE, CALSPEC | — | — | Not used: which Pickles types carry real IUE data could not be checked; CALSPEC has six G dwarfs with UV |

**The dust.** Extinction grows into the ultraviolet, so a little dust
weighs on the ratio: LOWLIB's dust-corrected fluxes, with extinctions of
0.0 to 0.1 mostly, raise its nearby dwarfs' ratios by about 5 % (§ 4's
table, with and without the correction). The extinctions fitted by
Koleva & Vazdekis put 0.11 to 0.15 on stars within 15 pc (HD 146233,
HD 20630, HD 39587), where the interstellar medium holds almost none;
LOWLIB's dust-corrected fluxes raise its nearby stars' ratios by about
5 % for the same reason. The measure therefore uses the flux without the
dust correction, on stars within 100 pc (parallax ≥ 10 mas), inside the
Local Bubble.

**The cool stars.** The G230LB scatter "is particularly evident for very
cool stars" (NGSL README § 3.1); below about 5000 K a star's 200-320 nm
light is faint and what remains of the scatter weighs most.

### 4. The departure on nearby dwarfs

LOWLIB, flux corrected for scattered light and the slit, not for dust;
log g ≥ 3.9, parallax ≥ 10 mas (179 dwarfs). Measured over table:

| T_eff | n | Median | Quartiles |
| --- | --- | --- | --- |
| 3500-4000 K | 20 | 0.59-0.66 | wide |
| 4000-4500 K | 7 | 0.96 | 0.88-1.10 |
| 4500-5000 K | 11 | 0.61 | 0.56-0.71 |
| 5000-5500 K | 34 | 0.65 | 0.60-0.74 |
| 5500-6000 K | 45 | 0.85 | 0.78-0.91 |
| 6000-6500 K | 25 | 0.88 | 0.81-0.92 |
| 6500-7000 K | 7 | 0.93 | 0.91-0.96 |
| 7000-7500 K | 5 | 1.00 | 0.95-1.01 |
| 7500-10 000 K | 16 | 0.77-0.81 | many Ap and Am stars |
| The Sun (TSIS-1) | — | 0.755 | — |

NGSL with the same cut and Koleva & Vazdekis' parameters (57 dwarfs
within 100 pc) gives the same picture: 0.67 at 4500-5500 K, 0.82 at
5500-6000 K, 0.90 at 6000-6500 K, 0.97 at 7000-8000 K.

**Solar twins.** LOWLIB's four dwarfs within 100 K and 0.1 dex of the
Sun (log g 4.2-4.6): 16 Cyg A (HD 186408) 0.755, HD 42807 0.775,
κ Cet (HD 20630) 0.781, 18 Sco (HD 146233) 0.827; median 0.778. NGSL
gives 18 Sco 0.771, κ Cet 0.771, χ¹ Ori 0.811. The Sun sits in its
class, 3 % under its twins' median.

**A fit.** On the 112 dwarfs of 4750-7250 K within the table's
metallicities (−1.1 ≤ [Fe/H] ≤ 0.6), ln(measured over table) is fitted
by a level per temperature class plus a slope in [Fe/H] (Huber-weighted
least squares; uncertainties from 500 bootstrap resamplings, seed 877):

| Class | n | Level at [Fe/H] 0 |
| --- | --- | --- |
| 4750-5250 K | 16 | 0.584 ± 0.032 |
| 5250-5500 K | 23 | 0.671 ± 0.020 |
| 5500-5750 K | 12 | 0.776 ± 0.010 |
| 5750-6000 K | 28 | 0.807 ± 0.012 |
| 6000-6250 K | 14 | 0.827 ± 0.013 |
| 6250-6500 K | 9 | 0.849 ± 0.026 |
| 6500-7250 K | 10 | 0.937 ± 0.029 |

- d ln(ratio)/d[Fe/H] = −0.143 ± 0.026: metal-poor stars depart less,
  as missing line opacity would have it. Split, −0.157 ± 0.018 above
  5500 K and −0.06 ± 0.12 below (undetermined).
- The residual scatter is 0.061 in ln, star to star: about the error of
  the stars' temperatures (§ 1).
- Classes of 250 K below 5250 K and above 6500 K were merged: with nine
  stars each, 5000-5250 K fell under 4750-5000 K (0.53 against 0.59).

### 5. The shape inside 200-320 nm

Per band, a star's measured over table, divided by its 200-320 nm mean,
then divided by the Sun's same profile (TSIS-1 over table), gives how far
the star's shape departs from the Sun's. Medians in four sub-bands, with
quartiles:

| Class | n | 200-229 nm | 229-262 nm | 262-299 nm | 299-320 nm |
| --- | --- | --- | --- | --- | --- |
| 4750-5250 K | 18 | 1.22 [0.57, 1.59] | 1.17 [0.80, 1.47] | 0.70 [0.53, 1.02] | 0.68 [0.46, 1.16] |
| 5250-5500 K | 25 | 1.33 [1.22, 1.51] | 0.94 [0.89, 1.02] | 0.76 [0.69, 0.84] | 0.73 [0.65, 0.81] |
| 5500-5750 K | 15 | 1.20 [1.02, 1.35] | 0.97 [0.94, 1.02] | 0.87 [0.79, 0.91] | 0.80 [0.72, 0.86] |
| 5750-6000 K | 30 | 1.13 [1.08, 1.20] | 0.99 [0.94, 1.01] | 0.94 [0.88, 0.95] | 0.90 [0.87, 0.91] |
| 6000-6500 K | 25 | 1.07 [1.05, 1.11] | 0.95 [0.94, 0.97] | 0.98 [0.97, 1.01] | 0.96 [0.93, 0.98] |
| 6500-7250 K | 11 | 0.98 [0.96, 1.02] | 0.97 [0.96, 0.98] | 1.05 [1.01, 1.06] | 1.03 [0.99, 1.04] |

Band by band the G dwarfs follow the Sun's profile, its lines included
(234.9 nm: 1.17 against 1.24; 241.3 nm: 0.76 against 0.74; 254.6 nm: 0.76
against 0.77). Below 5250 K the shape is not measured: its quartiles
span a factor of two to three. The 200-229 nm sub-band rises as the
star cools, the sign of scattered red light left in the faintest part of
the spectrum, so the trend is not taken as the stars'.

## The correction proposed

Per band `b` below 320 nm (bands 0-34), on every row of the table:

```text
corrected(b) = model(b) × (1 − w + w × p(b) × D / p̄_row)
               then renormalised to 1

p(b)    = TSIS-1 v2 over the table's Sun, band b, per 320-1000 nm light
D(T, Z) = min(1, A(T, Z) / A(5772 K, 0) × p̄)
A(T, Z) = level(T) × exp(−0.143 Z)              (the fit of § 4)
w(T)    = the ramps' weight (below)
```

where `p̄` is the mean of `p` over 200-320 nm weighted by the table's
Sun's light (0.755) and `p̄_row` the same weighted by the row's own
light. A row's 200-320 nm light over the model's, per 320-1000 nm
light, is then exactly `1 − w + w D`, whatever `p`'s shape, and the cap
`D ≤ 1` means the correction never adds light. (Revised 2026-12-02,
when the plan was reviewed: normalising by `p̄` alone gave a hotter row,
whose ultraviolet is bluer where `p` is larger, a departure over its
target.)

- **The shape** is the Sun's, measured: the G dwarfs follow it (§ 5),
  and no other is measurable. Its error for K dwarfs is a known
  limitation (below).
- **The level** comes from LOWLIB, relative to the Sun's class:
  `A(T, Z) / A(5772 K, 0)` carries the variation with the star, TSIS-1
  the absolute level. An offset of STIS's ultraviolet calibration
  against TSIS-1 (the twins' 3 %) cancels.
- **The Sun** is exact: at 5772 K and [M/H] 0, `D = p̄ = p̄_row` and the
  table's Sun becomes TSIS-1 v2 below 320 nm. (Interpolating corrected rows
  is not correcting the interpolated row; the gap is to be measured.)
- **Interpolation in temperature**: `level(T)` linear between the
  classes' centres (5000, 5375, 5625, 5875, 6125, 6375, 6875 K).
- **Outside the measured range**: `w` is 1 over 4750-6875 K and goes
  linearly to 0 from 4750 K down to 4500 K and from 6875 K up to
  7500 K; at 0 the row is left as the model gives it. 4750 K is the
  coolest class's edge (4750-5000 K reads 0.59 on nine stars, 4500-4750
  K 0.84 on two), 6875 K the hottest class's centre (7000-7500 K reads
  1.00 on five); 4000-4500 K reads 0.96 on seven stars. Beyond the
  classes' centres `level` holds its end value. M dwarfs and A stars are
  left as the models give them (below). (Revised 2026-12-02: the low
  ramp first ran from 5000 K, which undid the correction measured at
  4750-5000 K.)
- **Metallicity**: the table's rows at [M/H] −1, −0.5, 0, +0.5 take
  `exp(−0.143 Z)`.

## Effect on Earth (from studies 35 and 46)

The Sun's correction is TSIS-1 below 320 nm, which studies 35 and 46
measured:

- Earth's clear-sky albedo: 0.1579 under the table's Sun, 0.1556 under
  TSIS-1, the cloudy sky at the fit point 0.2827 against 0.2810 (study 35,
  before #851 laid ozone in every layer and refitted `CLOUD_ALBEDO` to
  0.321). A difference of that size would exceed `EARTH_BOND_TOLERANCE`
  (0.0015): it is to be measured again on the branch, and `CLOUD_ALBEDO`
  refitted on 0.293 if needed, a calibration the user decides.
- Earth's settled RCE at 1 hPa: 277.60 K under the table's Sun, 264.70 K
  under TSIS-1 (study 46 § 10).
- `GAP_CLOSED` (0.80, `starlight_tests.rs`) and
  `TSIS_CLEAR_SKY_TOLERANCE` (0.003, `albedo_tests.rs`) compare the table's
  Sun with TSIS-1: both become near-identities and must be rethought.

Measured on the branch of #877 (`feat/877-stellar-ultraviolet`), with
the values the user decided on 2026-12-02:

- The table's Sun gives TSIS-1's 200-320 nm light per 320-1000 nm light
  within +0.00037 in ln; `SUN_ULTRAVIOLET_TOLERANCE` 0.005 replaces
  `GAP_CLOSED`. `TSIS_CLEAR_SKY_TOLERANCE` stays at 0.003.
- Earth's clear sky: 0.1415 under the table's Sun, 0.1417 under TSIS-1
  version 2 (0.1408 and 0.1416 on main).
- Earth's Bond albedo rose from 0.29314 to 0.29471 under `CLOUD_ALBEDO`
  0.321; refitted to 0.317, which gives 0.29294 (0.315 gives 0.29205,
  0.318 gives 0.29338). The solver's co-albedos at 288 K are then 0.7207
  ice-free and 0.4701 under ice; the test's 0.473 is re-pinned to 0.470.
  The reference Earth's snowball chance is 0.01366, inside Hoffman et
  al.'s window: `SNOWBALL_WARM_BAR` stays.
- Ozone's heating on RFMIP's field against LBLRTM: the 1 hPa layer at
  8.150 K/day against 9.107 (−10.5 %, +15.0 % on main), and the mean
  absolute error over the 29 layers above 200 hPa 0.243 K/day (0.426 on
  main). The 10 % left is #880; study 52 (2026-12-04) found it an
  artefact of the test's field (the ozone laid across RFMIP's 0.01-20 Pa
  top piece): with that piece cut into 8 levels, +0.4 %.
- The six benchmark dwarfs of the test `NEARBY_DWARFS` (each class's
  nearest LOWLIB dwarf with a slit offset of at most 0.5 pixel and
  −0.7 ≤ [Fe/H] ≤ 0.35; ratio from the scattered-light and slit
  corrected flux, as in § 4):

  | Star | T_eff (K) | [Fe/H] | Measured | Table after, ln |
  | --- | --- | --- | --- | --- |
  | GJ 892 | 4828 | +0.03 | 0.00447 | +0.048 |
  | HD 185144 | 5283 | −0.11 | 0.01499 | −0.060 |
  | HD 161797 | 5560 | +0.23 | 0.01822 | −0.016 |
  | HD 114710 | 5973 | −0.04 | 0.03889 | −0.028 |
  | HD 9826 | 6269 | +0.19 | 0.04502 | −0.037 |
  | HD 105452 | 7049 | −0.21 | 0.10754 | −0.055 |

  "Measured" is the star's 200-320 nm over 320-1000 nm light on the
  table's bands. They are among the 112 stars of the fit.

## New calibrations

1. `level(T)`, seven classes, and the metallicity slope −0.143: fitted on
   LOWLIB's nearby dwarfs (§ 4), because no published departure of the
   models by temperature was found.
2. The ramps 4500-4750 K and 6875-7500 K: where the measure stops
   (§ 4), not a fit.

`p(b)` is a measurement (TSIS-1 v2 over the table), the cap at no
departure a definition.

## Limits

- **K dwarfs' shape.** Below 5250 K the shape inside 200-320 nm is not
  measured (§ 5); K dwarfs take the Sun's. Their level is measured
  (0.58 ± 0.03 at 4750-5250 K, dominated by 262-320 nm, where most of
  the light is).
- **M dwarfs** (below 4500 K) keep the models' ultraviolet: their
  measured 200-320 nm light is chromospheric and scattered-light limited,
  and PHOENIX's optical continuum is itself off by a factor 2-4 (Wilson
  et al. 2025).
- **A and B stars** (above 7500 K) keep the models': the nearby A dwarfs
  of LOWLIB are mostly chemically peculiar.
- **Metallicity in K dwarfs** is not measured (§ 4).
- **Gravity**: the table holds one log g per temperature range; the
  stars' own log g (3.9-4.7) is not used.

## Searched and not found

- A published correction of model atmospheres' ultraviolet by
  temperature or metallicity (Shapiro et al. 2010, Short & Hauschildt
  2009, Bohlin et al. 2017, Rugheimer et al. 2015 read; Fontenla et al.
  2015, Peralta et al. 2023, Linsky 2014 not read).
- Which types of Pickles (1998) carry IUE data (the paper's full text
  was not reached).

## Sources

- Allende Prieto, C. 2008, Phys. Scr. T133, 014014,
  doi:10.1088/0031-8949/2008/T133/014014, arXiv:0809.2364.
- Allende Prieto, C., Hubeny, I., Lambert, D. L. 2003, ApJ 591, 1192,
  arXiv:astro-ph/0303560 (read through a summary).
- Bohlin, R. C., Mészáros, S., Fleming, S. W. et al. 2017, AJ 153, 234,
  doi:10.3847/1538-3881/aa6ba9, arXiv:1704.00653, § 5.1, Fig. 6.
- Coddington, O. M. et al. 2021, Geophys. Res. Lett. 48, e2020GL091709,
  doi:10.1029/2020GL091709 (TSIS-1 HSRS v1).
- Coddington, O. M. et al. 2023, Earth Space Sci. 10, e2022EA002637
  (TSIS-1 HSRS v2 and the full-spectrum extension; LISIRD
  `tsis1_hsrs_binned_fs`).
- Lindler, D., Heap, S. R. 2008, STIS Next Generation Spectral Library,
  README (MAST HLSP `stisngsl`, `aaareadme.pdf`, §§ 1, 3.1, 3.2).
- Husser, T.-O. et al. 2013, A&A 553, A6, doi:10.1051/0004-6361/201219058,
  § 3.3.
- Koleva, M., Vazdekis, A. 2012, A&A 538, A143,
  doi:10.1051/0004-6361/201118065, arXiv:1111.5449 (VizieR
  J/A+A/538/A143).
- Pal, T., Khan, I., Worthey, G., Gregg, M. D., Silva, D. R. 2023, ApJS
  266, 41, doi:10.3847/1538-4365/accea7, arXiv:2301.05335 (LOWLIB); MAST
  HLSP doi:10.17909/kmdt-pw63, CC BY 4.0.
- Rugheimer, S. et al. 2015, ApJ 806, 137, arXiv:1506.07200, § 2.1.
- Shapiro, A. I., Schmutz, W., Schoell, M., Haberreiter, M., Rozanov, E.
  2010, A&A 517, A48, doi:10.1051/0004-6361/200913987, arXiv:1004.3048,
  §§ 1, 4.1.1.
- Short, C. I., Hauschildt, P. H. 2009, ApJ 691, 1634, arXiv:0811.1145,
  §§ 7-8.
- Wenger, M. et al. 2000, A&AS 143, 9 (SIMBAD, parallaxes of the NGSL
  stars).
- Wilson, D. J. et al. 2025, ApJ 978, 85, doi:10.3847/1538-4357/ad9251
  (Mega-MUSCLES), § 3.5.
- Studies 35 (stellar spectra) and 46 § 10 (the stratopause).
