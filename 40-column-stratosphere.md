# Study: the column's stratosphere, audit for the CERES clear-sky test (issue #704)

> Written 2026-11-27, on the user's request, on the branch
> `feat/climate-methane-ozone-lines` (study 36's second pull request,
> issue #704, `main` f6462ba2 merged in). Since methane's, ozone's and
> N₂O's lines absorb in the column, the tier-1 test
> `earths_clear_sky_column_is_ceres_like_for_like` reads 261.24 W/m²
> against 264.64 to 273.08 W/m². The user's decision: study the
> column's stratosphere (held at the skin temperature, with no ozone
> heating) first, then fix it in the same pull request with a general
> law (any star, any ozone column, none), preferably one that derives
> the temperature from the ozone heating the code already computes,
> and refit what moves; no window widened. If the science is too thin
> for a general law, stop and report the options. This study stops
> there. The reader's account is the paragraph *The column's
> stratosphere (study 40)* of `docs/science/radiative-transfer.md`.

## Purpose and method

1. **What the stratosphere is and costs.** The test's column (Earth's
   measured air at 288 K, 280 ppm, 1803 ppb of methane, 324.2 ppb of
   N₂O, 300 DU, clear, skin 214.51 K) against the U.S. Standard
   Atmosphere (AFGL `afglus.dat`, Anderson et al. 1986, SHA-256
   `dab26290…cfb5`, temperature column) and the weighted mean of
   RFMIP's 100 profiles at each pressure (`rfmip-longwave.tsv`, Pincus
   et al. 2016), and what each stratosphere does to the outgoing
   radiation and to each gas's removal.
2. **The sourced options** for a stratosphere heated by ozone.
3. **The recommended option's numbers** on Earth, an M dwarf's Earth,
   Titan, Mars and the methane Earth.

Every number below comes from scratch probes of the branch's own code
(a test module appended to `column_rfmip_tests.rs`, release build,
then removed; nothing of it is committed). The probe's radiative–
convective equilibrium (RCE):

- **Fluxes.** At every level, the upward and downward infrared fluxes
  of each band from the double-precision spectrum
  (`spectrum::reference::absorption_spectrum`): the same k-table, the
  same random overlap of the gases (the product of each gas's weighted
  g-point sums), the same layers (log-mean opacity, linear-in-level
  Planck mean, diffusivity 1.66) and the same uniform air above the top
  as `radiate`, over every pair of levels. On the column's own profile
  it gives 261.223 W/m² where `radiate` gives 261.235.
- **Ozone's light.** The light the ozone above each level takes: the
  Sun of the table of spectra (5772 K) at 340.25 W/m², Serdyuchenko et
  al.'s 223 K cross-sections on their eight g-points per band
  (`ozone.tsv`), slant `1.66 σ N(p)`, and a ground reflecting 0.29 of
  what reaches it back up through the ozone (Earth's Bond albedo, a
  probe choice): 12.94 W/m² in all (11.60 with no reflection), against
  the shortwave column's 10.8 to 12.7 W/m² (`ozone.md`).
- **Equilibrium.** Each level owns half of each layer around it; its
  net gain is its share of the layers' flux divergence and of ozone's
  light. Each step moves a level by its gain over a diagonal estimate
  of its cooling per kelvin (accelerated Λ-iteration), at most 15 K;
  the level then takes the larger of that and the column's adiabat
  continued without a skin (a convective adjustment at fixed surface
  temperature, as Manabe & Wetherald 1967 adjust to a critical lapse
  rate). It stops when no radiative level gains more than 0.002 W/m²:
  19 to 31 steps for Earth, 9 for Titan.
- **Held.** The column's water (its cold trap at the skin, 9.3 ppmv
  above 0.256 bar) and gases; ozone laid out as the code lays it
  (`OzoneProfile`, AFGL shape).

## 1. The column's stratosphere today

`with_column` (`column.rs`) climbs the adiabats from the ground until
the air reaches the skin, `T_eff 2^-¼` (214.51 K from CERES's 240.1),
then holds the skin to the top (1e-4 bar), with the vapour, CO₂ and N₂
at their cold trap's mixing ratio. For Earth the moist adiabat meets
the skin at 0.256 bar.

| Pressure (bar) | Column | U.S. Standard | RFMIP mean | RCE |
| --- | --- | --- | --- | --- |
| 0.510 | 253.0 | 252.9 | 259.6 | 253.0 |
| 0.287 | 217.8 | 226.7 | 231.8 | 217.8 |
| 0.203 | 214.5 | 216.7 | 219.5 | 207.7 |
| 0.102 | 214.5 | 216.7 | 205.6 | 202.5 |
| 0.051 | 214.5 | 217.2 | 211.2 | 204.0 |
| 0.029 | 214.5 | 220.8 | 217.4 | 207.8 |
| 0.010 | 214.5 | 227.9 | 228.3 | 220.0 |
| 0.0029 | 214.5 | 250.4 | 248.1 | 251.8 |
| 0.0010 | 214.5 | 270.6 | 262.0 | 271.3 |
| 0.0003 | 214.5 | 252.6 | 250.7 | 247.9 |

The column is 7 to 9 K under the U.S. Standard at 0.2 to 0.3 bar (its
moist adiabat steepens toward the dry one as the air dries), and its
stratosphere is 2 to 56 K under it above 0.1 bar. RFMIP's mean is not
one column (its tropics lift the mean upper troposphere, and its
tropopause at 0.1 bar is colder than the U.S. Standard's).

What each stratosphere does (W/m²; the removals at fixed temperature):

| Column | Outgoing | O₃ | N₂O | CH₄ | 2×CO₂ | At 389 ppm |
| --- | --- | --- | --- | --- | --- | --- |
| As it is (skin) | 261.24 | 8.37 | 2.18 | 1.98 | 3.46 | 259.61 |
| Stratosphere = max(skin, U.S. Standard) | 265.22 | 7.58 | 2.10 | 1.90 | 2.78 | 263.90 |
| Stratosphere = max(skin, RFMIP mean) | 264.59 | 7.71 | 2.11 | 1.91 | 2.85 | 263.23 |
| Stratosphere = RFMIP mean | 263.56 | 7.77 | 2.14 | 1.93 | 2.83 | 262.22 |
| RFMIP mean above 0.1 / 0.05 / 0.01 bar only | 263.39 / 263.97 / 263.33 | 7.77 / 7.72 / 7.85 | | | | |
| U.S. Standard over the whole air (the column's water) | 266.99 | 7.59 | 2.08 | 1.88 | 2.75 | 265.68 |
| RCE (moist adiabat) | 260.66 | 8.00 | 2.23 | 1.98 | 3.03 | 259.21 |
| RCE, no reflection under the ozone | 259.82 | 8.12 | 2.25 | 1.99 | 3.12 | |
| RCE, stratospheric water 5 ppmv | 262.36 | 7.87 | 2.21 | | | |
| Skin column, stratospheric water 5 ppmv | 261.73 | | | | | |
| Skin column, 6.5 K/km to the skin | 262.48 | | | | | |
| RCE over 6.5 K/km | 262.59 | 7.96 | 2.16 | | | |
| RCE over 6.5 K/km, water 5 ppmv | 264.32 | 7.83 | 2.14 | | | |

Line by line: ozone 7.46 W/m² on RFMIP's own temperatures (study 36),
N₂O 1.5 to 1.88, methane 1.377 to 2.023 (study 36). The test's window:
264.64 to 273.08 W/m².

## 2. The options

- **(a) An RCE stratosphere from the column's own radiation** (Manabe &
  Strickler 1964, not read; Manabe & Wetherald 1967): general, derived
  from the light the column's absorbers take. It needs the light each
  absorber takes at each level. The code computes ozone's as one layer
  on top of the shortwave column (`shortwave::Paths::through`), and the
  near infrared of CO₂, water and methane on a column of three levels
  per decade that stops at 1 % of the surface pressure: neither gives
  the stratosphere's heating. Without it the RCE stratosphere collapses
  (below).
- **(b) A semi-grey analytic profile** (Guillot 2010, eq. 49; Robinson
  & Catling 2012, eqs. 15 to 18): `σT⁴(τ) = (F₁/2)[1 + D/k₁ + (k₁/D −
  D/k₁) e^(−k₁τ)] + …`, cheap, but `k = τ_sw/τ_IR` and the grey `τ` are
  fitted per world (Robinson & Catling 2014, Table 1: Earth `F_strato`
  7 W/m², `k_strato` 90, `α` 0.6, `τ₀` 1.9; Titan 1.49 W/m², 180),
  not derived from the gases or the star.
- **(c) The AFGL shape**, the U.S. Standard's stratosphere scaled to
  the skin: Earth's own profile, not a law; the user ruled it out
  unless nothing else holds.
- **(d) The column's troposphere and its water**, not its
  stratosphere: a lapse rate aloft nearer the observed mean (Manabe &
  Wetherald's 6.5 K/km critical lapse rate; Robinson & Catling's
  `α` = 0.6 of the dry adiabat, a fit), and a cold trap at an RCE
  tropopause rather than at the skin (9.3 ppmv against Manabe &
  Wetherald's floor of 3e-6 g/g, 4.8 ppmv).

## 3. Numbers

**Earth (the Sun, 300 DU).** The RCE warms the upper stratosphere as
observed (271.3 K at 1 hPa, the U.S. Standard 270.6) and cools the
lower one to 202 to 208 K (0.03 to 0.2 bar), 9 to 14 K under the U.S.
Standard and 7 to 12 K under RFMIP's mean except at 0.1 bar (3 K). It sends
out 260.66 W/m², 0.58 less than the skin: its warm top is thin, and its
cold lower layers are where CO₂'s and ozone's bands emit. Ozone then
takes 8.00 W/m² (7.46 on RFMIP's temperatures), N₂O 2.23, methane
1.98, doubled CO₂ 3.03 (the observed stratospheres give 2.78 to 2.85).
The RCE's tropopause stays where the column's adiabat meets the skin
(0.256 bar, 212.8 K): Earth's troposphere is convective up to there in
both.

**Without ozone** (the RCE with no light above the troposphere):

| Body | 0.13 bar | 0.032 bar | 0.004 bar | 0.001 bar | Outgoing |
| --- | --- | --- | --- | --- | --- |
| Earth, no ozone | 174.1 K | 134.7 K | 103.1 K | 96.8 K | 257.18 |
| Earth round a 3300 K M dwarf (71 DU take 0.30 W/m²) | 183.7 K | 166.3 K | 144.4 K | 130.3 K | 254.88 |
| Earth round a 4500 K K dwarf (147 DU take 2.21 W/m²) | 191.1 K | 179.9 K | 170.3 K | 160.0 K | 254.63 |
| Skin, for each | 214.5 K | 214.5 K | 214.5 K | 214.5 K | 261 to 270 |

Titan (no haze, no methane heating): 79.0 K at 0.71 bar against the
column's 77.1 (its adiabat meets N₂'s curve below), then 65.0 K at
0.18 bar, 58.3 at 0.045, 47 at 0.0014, against the skin's 68.95 and
Huygens's 70 to 180 K. Mars and the methane Earth were not run: with
no ozone and no near-infrared heating in the probe they would only
repeat the collapse. A CO₂ stratosphere with nothing to heat it falls
far under the grey skin; the real ones are held up by the light they
take (Mars's by CO₂'s near infrared and dust, Titan's by its haze and
methane).

**Cost.** One `radiate` on the test's column: 3.5 ms (release). The
probe's RCE: 2.3 to 3.6 s (19 to 31 steps of an all-pairs flux sum);
a production version needs at least one up-and-down sum per step,
for every column the climate solves.

## Summary

- The clear-sky gap is not the stratosphere's missing heat: an
  ozone-heated stratosphere in radiative equilibrium makes it 0.58 W/m²
  wider. The observed stratospheres close 2.3 to 4.0 W/m² because their
  lower stratosphere is warmer than radiative equilibrium gives a
  single column.
- The single column's troposphere (7 to 9 K cold at 0.2 to 0.3 bar) and
  its stratospheric water (twice the observed) take as much: 264.32
  W/m² with both fixed under an RCE, 0.32 under the window.
- N₂O's 16 % excess does not move with the stratosphere.
- A general RCE needs the light every absorber takes at each level;
  ozone alone leaves an ozone-free stratosphere at 97 to 174 K.
- Titan's radiative upper troposphere (issue #750) is the same
  mechanism with the haze's heating (Robinson & Catling 2014: "significant
  shortwave absorption in its upper hazy troposphere causes stability
  against convection"): one RCE could serve both once that heating is
  computed per level.

## Recommendation

Not to change the stratosphere in this pull request. Option (a) is the
general law, but it is a project of its own: the shortwave per level
for every absorber (ozone, CO₂, water and methane in the near infrared,
the haze), the RCE solve, and its cost in every climate solve; it does
not close the CERES gap by itself, and it moves every body. Options (b)
and (c) are fits to Earth. The decision on the CERES test (option (d),
the test, or the RCE as its own track with #750) is the user's.

## Decision

The user's, 2026-11-27: no stratosphere change in study 36's second
pull request.

- The CERES test (`earths_clear_sky_column_is_ceres_like_for_like`) is
  removed. The single column's gap (261.235 against 264.642 W/m², 3.41
  under) is recorded in `docs/science/radiative-transfer.md`, and the
  acceptance criteria of track T11, "the climate column's upper
  atmosphere" (#757, with #750 and #752), hold it.
- The column's radiation is held on RFMIP's field instead
  (`column::rfmip_tests::the_columns_clear_sky_is_the_line_by_line_codes_on_rfmips_field`,
  tier 1, about 25 s in a debug build). Each site runs over its own
  grey ground (RFMIP's 0.98, reflecting the light of an air at the
  ground's temperature, an upper bound 0.0968 W/m² over the light the
  air sends down, measured by a tier-3 test) with the air at the
  surface at RFMIP's lowest level, each site's ozone column integrated
linear in `ln p` (293.9 DU on average): 262.934 W/m² (263.903 over black
  grounds). The reference is RFMIP's "PI HCs" experiment, present day
  with the halocarbons at their pre-industrial amounts, by the five
  line-by-line codes of Pincus et al. 2020: 263.429 on average (ARTS
  262.450, GRTCODE 263.514, RFM-DISORT 263.799, LBLRTM 263.714, 4A/OP
  263.671; LBLRTM's ESGF files give 263.7138). The column is 0.495
  under their mean.
- The tolerance is a calibration of what the inputs leave unknown, each
  measured on the field (the user's decision, amending study 36's "no
  worse than RRTMGP" for this test only, since RRTMGP's 0.033 W/m² is
  closer than the five codes agree): the codes' sample standard
  deviation, 0.557; the reflection bound, 0.1; the pre-industrial
  halocarbons "PI HCs" keeps, at most 0.043 (8.05 % of the codes' mean
  0.530 W/m² of present day's). 0.700 in all.
- The single column's upper atmosphere (its stratosphere, the lapse
  rate aloft, the cold trap's water, Titan's radiative upper
  troposphere of #750) goes to track T11. `CLOUD_EMISSIVITY`, fitted on
  that column, is refitted then.

*Done (2026-12-03, issue #916):* `CLOUD_EMISSIVITY` refitted by the same
method on the CERES-years column held at 288 K, under the upper
atmosphere it settles to (#852's equilibrium, lit again at each pass
until a pass takes no step): 25.757 W/m² at 0.848, a fixed point of
0.8461, rounded up to 0.847 (25.726 W/m²). `CLOUD_ALBEDO` was checked
under the same profile and kept (Earth's Bond albedo 0.29294 → 0.29304).
The equilibrium does not close this study's clear-sky gap: the single
column at 280 ppm moves from 261.23 to 261.43 W/m², still 3.2 under the
window of 264.64 to 273.08 (#757, #680).

## Sources

- Anderson, G. P., Clough, S. A., Kneizys, F. X., Chetwynd, J. H.,
  Shettle, E. P. 1986, *AFGL atmospheric constituent profiles
  (0-120 km)*, AFGL-TR-86-0110, read in libRadtran's `afglus.dat`
  (temperature against pressure).
- Guillot, T. 2010, *A&A* 520, A27, doi:10.1051/0004-6361/200913396,
  arXiv:1006.4702 (eq. 49 located, not used).
- Manabe, S., Strickler, R. F. 1964, *J. Atmos. Sci.* 21, 361,
  doi:10.1175/1520-0469(1964)021<0361:TEOTAW>2.0.CO;2 (not read: the
  publisher refused the download).
- Manabe, S., Wetherald, R. T. 1967, *J. Atmos. Sci.* 24, 241,
  doi:10.1175/1520-0469(1967)024<0241:TEOTAW>2.0.CO;2 (read for study
  32: eqs. 2 and 3, the stratospheric floor of 3e-6 g/g).
- Pincus, R. et al. 2020, *J. Geophys. Res. Atmos.* 125,
  e2020JD033483, doi:10.1029/2020JD033483 (its published global-mean
  fluxes, `lw-lbl-models.nc` of `RobertPincus/rfmip-benchmark-paper-figures`
  at `76f2bff4`).
- Mlawer, E., Pernak, R. 2019, AER LBLRTM model output prepared for
  CMIP6 RFMIP rad-irf, ESGF, doi:10.22033/ESGF/CMIP6.2528
  (`rlu_Efx_LBLRTM-12-8_rad-irf_r1i1p1f1_gn.nc`, v20190514), and
  Pincus, R. 2019, RTE+RRTMGP (2018-12-04) output for RFMIP rad-irf,
  ESGF, doi:10.22033/ESGF/CMIP6.10173 (`rlu_…`, v20191007).
- Pincus, R., Forster, P. M., Stevens, B. 2016, *Geosci. Model Dev.* 9,
  3447, doi:10.5194/gmd-9-3447-2016 (RFMIP's profiles).
- Pincus, R., Mlawer, E. J., Delamere, J. S. 2019, *J. Adv. Model.
  Earth Syst.* 11, 3074, doi:10.1029/2019MS001621 (read: §3.2 and
  Table 1).
- Robinson, T. D., Catling, D. C. 2012, *ApJ* 757, 104,
  doi:10.1088/0004-637X/757/1/104, arXiv:1209.1833 (read: §2.4, eqs. 15
  to 18, §2.5).
- Robinson, T. D., Catling, D. C. 2014, *Nature Geosci.* 7, 12,
  doi:10.1038/ngeo2020, arXiv:1312.6859 (read: Table 1 and its text).
- Serdyuchenko, A. et al. 2014, *Atmos. Meas. Tech.* 7, 625,
  doi:10.5194/amt-7-625-2014 (ozone's cross-sections, as `ozone.tsv`).
