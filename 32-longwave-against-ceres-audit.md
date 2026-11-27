# Study: Earth's outgoing longwave against CERES, audit for issue #680

> Written 2026-11-25 for issue #680 (branch `fix/climate-column-olr`,
> track #602, before planet PR 2d-4). The climate column of the rewrite
> sends out 274.7 W/m² under Earth's clear sky at 288 K and 280 ppm,
> 7 W/m² over CERES's 267.9 W/m², and the reference Earth settles at
> 285.82 K at 280 ppm, under the 286 to 290 K window. The reader's
> articles are `docs/science/radiative-transfer.md` (*Earth's outgoing
> longwave against CERES (study 32, issue #680)*, under *Where it
> departs from the science*) and `docs/science/planet-atmospheres.md`
> (*Earth's longwave against CERES (study 32)*). Updated the same day
> after the user's decisions: the phase step is split at 273.16 K, the
> climate's clear column is tested against CERES like for like, and
> issue #681 was checked against the step (section *Follow-up: the
> fix*). The thermostat defect behind #681 is fixed by pull request #712
> (section *Revision after the review*).

## Purpose and method

Seven questions, from the brief of issue #680:

1. **The observation**: CERES EBAF's clear-sky and all-sky outgoing
   longwave radiation (OLR), their uncertainty, and what a 1-D
   global-mean column should be compared with.
2. **Water vapour aloft**: the relative humidity profile, the saturation
   curve (ice or liquid below 0 °C), legacy's constant-L curve.
3. **The lapse rate, the tropopause and the stratosphere.**
4. **Spectroscopy and continuum** against line-by-line references.
5. **The clouds' longwave effect** against CERES.
6. **Test coverage**: why `earth_clear_sky_olr` passes, and what test
   should guard the climate's own column.
7. **The fix**: ranked causes, sourced changes, the effect on the
   reference Earth and on Venus, Mars and Titan.

The project's rule applies: no value from memory; nothing fitted on the
code's output. The code's output appears here only as a diagnostic: the
column of `crates/science/src/radiation/column.rs` (`Profile::CLEAR`
and `Profile::CLIMATE`) was run from scratch tests on `main` (1e122416),
changing one input at a time, and the scratch code was removed before
the commit.

What "reached" means here, per source:

- **Read, full text**: Loeb et al. 2020 (NTRS 20205002167); the CERES
  EBAF Ed4.0 and Ed4.1 data quality summaries (NASA Langley); Kiehl &
  Trenberth 1997 and Trenberth, Fasullo & Kiehl 2009 (NCAR author
  copies); Schmidt et al. 2010 (NASA GISS copy); Hogan & Matricardi 2020
  (GMD, open); Kluft et al. 2019 (MPG.PuRe copy); Koll & Cronin 2018
  (PMC); Pincus, Mlawer & Delamere 2019 (PMC); Chou et al. 2001 (NTRS
  20010072848); Rossow & Schiffer 1999 (author's copy); Gettelman et al.
  2006 (UCAR OpenSky); Doniki et al. 2015 (ACP, open).
- **Read, data**: the AFGL profiles (Anderson et al. 1986, libRadtran's
  `data/atmmod`, mirror `ashiklom/libradtran` at `208f5465`); the RFMIP
  profiles and RRTMGP's reference fluxes (Pincus et al. 2016, files of
  `earth-system-radiation/rrtmgp-data`, SHA-256 in the Sources); NOAA
  GML's global annual mean CO₂; `climlab`'s source (commit `fcbde377`).
- **As quoted**: Kato et al. 2018 (Table 5, as the repository already
  cites it); Manabe & Wetherald 1967 (the profile and RH_s = 0.77, as
  `climlab` and Kluft et al. 2019 give them; read since, in study 33);
  Murphy & Koop 2005 (the curves, as Kluft et al. and Gettelman et al.
  use them).
- **Not reached**: Manabe & Wetherald 1967 itself (read since by study
  33, in the scan GFDL hosts), Held & Soden 2000,
  Romps 2014, Ellingson et al. 1991 (ICRCCM), Clough & Iacono 1995, the
  Loeb et al. 2018 paper (its numbers came through the Ed4.0 summary).

Numbers marked "derived" were computed here from read values;
"measured" means a scratch run of the column's code.

## Diagnosis

The column, measured on Earth's measured air (N₂ 78.08 %, O₂ 20.95 % of
1.014 bar), 288 K, 280 ppm, surface relative humidity 0.77, skin
214.4 K (`T_eq / 2^¼`):

| Quantity | Measured |
| --- | --- |
| Clear-sky OLR | 274.69 W/m² |
| All-sky OLR | 241.79 W/m² |
| Longwave cloud effect | 32.91 W/m² |
| Precipitable water | 1.72 cm |
| Relative humidity over ice at 642, 405 and 256 hPa | 0.48, 0.30, 0.18 |
| Level where the moist adiabat meets the skin | about 256 hPa |
| Stratospheric vapour (cold trap) | 5.7e-6 kg/kg, about 9 ppmv (derived) |

The issue's 274.91 W/m² was measured on PR 2d-3a's code; the issue
quotes a cloud effect of 31.1 W/m², the column on `main` gives 32.91.

## Findings

### 1. The observation, and what a column compares with

- **CERES EBAF Ed4.0, July 2005 to June 2015** (data quality summary,
  Table 6-1): all-sky OLR 240.1 W/m², clear-sky 268.1, longwave cloud
  effect 28.0 (Ed2.8: 239.6, 265.4, 25.8). Kato et al. 2018 (Table 5,
  as quoted) give 267.9 for the clear sky.
- **Uncertainty** (same summary, §4.4): calibration 0.75 % (1σ), about
  2 W/m² on the clear sky; scene identification, thin cirrus taken for
  clear sky, about 2.75 W/m². Ed4.1's summary puts the regional
  clear-sky uncertainty at 4.6 W/m², the cloud effect's at 4.5.
- **Which clear sky.** EBAF's clear sky is the cloud-free scenes. A
  column model's clear sky is the same air with its clouds removed
  ("total-region"). Loeb et al. 2020 (Table 3) put it at 265.9 W/m²,
  ΔC = −2.2 W/m² (standard deviation 0.15), because cloudy scenes hold
  moister upper air; the cloud effect is then 25.7 W/m².
- **Which gases.** CERES sees ozone, methane, N₂O and halocarbons. The
  column holds water vapour and CO₂ (N₂ and O₂ only as broadeners: the
  longwave has no N₂ or O₂ collision-induced absorption). Removing them,
  one at a time, from a line-by-line present-day atmosphere (Hogan &
  Matricardi 2020, Table 4): CH₄ 1.5, N₂O 1.5, CFC-11 equivalent 0.22,
  CFC-12 0.17, N₂ 0.15, O₂ 0.096 W/m², 3.64 in all (derived sum). Ozone:
  2.7 % of the 155 W/m² greenhouse, 4.2 W/m², under all skies (Schmidt
  et al. 2010, Table 1, removal); 8 W/m² clear-sky alone, 10 with its
  overlaps, on one profile (Kiehl & Trenberth 1997, Table 3). No
  global-mean line-by-line clear-sky value with ozone removed was found.
- **Which CO₂.** NOAA's global annual means average about 389 ppm over
  July 2005 to June 2015 (derived). The column at 389 ppm sends out
  1.75 W/m² less clear-sky than at 280 ppm (measured).
- **Which surface.** The column's ground is black. RFMIP's surfaces
  have an emissivity of 0.98; 2 % of the clear-sky net longwave at the
  surface, 398.2 − 317.2 = 81.0 W/m² (Loeb et al. 2020, Table 3), bounds
  the effect at 1.6 W/m² (derived; part of it is absorbed on the way up).
- **One mean profile is not the mean.** On the 100 RFMIP profiles
  (ERA-Interim 2014, weighted to the global mean), the column's
  radiation code with water vapour and CO₂ (397.5 ppm) gives a weighted
  mean OLR of 274.95 W/m² (ground at the air's temperature) to 275.85
  (at the skin temperature); the profiles' mean temperature and mean
  vapour, radiated once, give 269.77 W/m²: 6.1 W/m² less (measured).
  OLR is convex in the vapour: dry subtropics send out far more than
  moist tropics. Pierrehumbert's "radiator fins" are the same effect.
  Kiehl & Trenberth 1997 met it the other way: the U.S. Standard
  Atmosphere with all its gases gave 262 W/m² against ERBE's 265, and
  they dried its troposphere by 12 %.

The like-for-like budget, from CERES to the column:

| Step | W/m² | Running |
| --- | --- | --- |
| CERES Ed4.0 clear sky (cloud-free scenes) | 268.1 | 268.1 |
| Total-region clear sky (Loeb et al. 2020) | −2.2 | 265.9 |
| Minus methane, N₂O, halocarbons, N₂, O₂ (Hogan & Matricardi 2020) | +3.64 | 269.5 |
| Minus ozone (Schmidt et al. 2010 to Kiehl & Trenberth 1997) | +4.2 to +10 | 273.7 to 279.5 |
| CO₂ from 389 to 280 ppm (measured) | +1.75 | 275.5 to 281.3 |
| A black ground (derived bound) | 0 to +1.6 | 275.5 to 282.9 |

**The column's 274.69 W/m² lies at the bottom of this range.** A
direct check agrees: RRTMGP's reference fluxes for RFMIP give 263.53
W/m² with all gases (LBLRTM, Pincus et al. 2019 Table 1: 263.20), the
column's code on the same profiles with H₂O and CO₂ only 274.95 to
275.85, 11.4 to 12.3 W/m² more: the gases and the surface of the
budget (3.64 + 4.2 to 8 + up to 1.6, derived). The climate's own column
at the profiles' mean surface temperature (288.52 K) and 397.5 ppm gives
273.87 W/m² (skin 214.4 K) to 274.44 (skin 216.65 K), 1.1 to 2.0 W/m²
under the mean of the profiles' own OLR with the same gases. The
residual of the whole chain, CERES to RRTMGP on RFMIP's 2014 sample
(−2.4 W/m², not the same years) to the column, is under 1 W/m².

So the clear-sky column is not too bright for what it holds; it lacks
8 to 14 W/m² of absorbers (derived: 3.64 + 4.2 to 10).

### 2. Water vapour aloft

- **The profile.** Manabe & Wetherald's RH = RH_s (Q − 0.02)/0.98,
  RH_s = 0.77, as `climlab` codes it; Kluft et al. 2019 (§2b) number it
  "Eq. (3)" and note it "differs from the observed mean state of
  humidity mostly through the lack of a secondary peak in the upper
  troposphere". The column and the docs cite "eq. 2", which study 33
  confirmed from the paper (contradiction, below).
- **The convention below 0 °C.** `climlab` refers RH to liquid water at
  every temperature (Bolton's formula, `utils/thermo.py`); konrad
  (Kluft et al. 2019) to water above 0 °C, ice below −23 °C, a mix
  between (IFS, Murphy & Koop 2005's curves); AIRS (Gettelman et al.
  2006, §2) to water above 273 K, ice below 253 K, linear between. The
  column refers it to ice below 273.16 K (IAPWS), the driest of the
  three. Which one Manabe & Wetherald fitted was not found.
- **The curve.** IAPWS's ice curve is the right saturation over ice.
  Legacy's constant L (2.4e6 J/kg from the triple point) overstates it
  2.3 times at 220 K (derived from Murphy & Koop 2005's eq. 7): legacy
  was moister aloft for an unphysical reason, which offset the missing
  gases.
- **Against observations.** The RFMIP profiles' mean relative humidity
  over ice is 0.52 at 620 hPa, 0.56 at 390 and 250 hPa, 0.22 at
  156 hPa; the column's is 0.48, 0.30 and 0.18 at 642, 405 and 256 hPa.
  The U.S. Standard Atmosphere's vapour gives 0.53 to 0.67 between 808
  and 322 hPa. The column is drier aloft than the observed mean, and
  that is what a single column carrying the mean OLR needs (finding 1).
  *Note (2026-11-25, study 33):* the RFMIP figures above are the
  relative humidity of the mean profile (the weighted mean vapour at the
  weighted mean temperature, on `p/p_s`, over ice), not the mean of the
  profiles' relative humidity, which is 0.43 at 620 hPa, 0.44 at 390 and
  0.48 at 250 (Murphy & Koop 2005's curves). The humidity of the mean
  profile is higher by the convexity study 33 measures; the conclusion
  (the column is drier aloft than the observations) holds for both.

Measured, one change at a time (clear, all-sky, W/m²):

| Change | Clear | All-sky |
| --- | --- | --- |
| RH over liquid water below 273.16 K (Murphy & Koop) | −2.93 | −2.56 |
| RH on legacy's constant-L curve | −4.60 | −4.14 |
| Konrad's upper-tropospheric peak, 0.75 at the column's tropopause (Kluft et al. 2019, eq. 7) | −4.12 | −4.07 |
| The U.S. Standard Atmosphere's vapour on the column's temperatures | −7.13 | −7.33 |
| Uniform RH 0.77 | −11.43 | −8.80 |
| Uniform RH 0.5 | −3.41 | not run |
| Stratospheric vapour 4 ppmv | +0.51 | +0.51 |

### 3. The lapse rate, the tropopause and the stratosphere

| Change | Clear | All-sky |
| --- | --- | --- |
| 6.5 K/km to the skin (214.4 K) | −0.28 | −2.58 |
| 6.5 K/km to an isothermal 216.65 K | +0.26 | −2.04 |
| The U.S. Standard Atmosphere's temperatures, warm stratosphere included | +2.35 | +0.02 |
| Skin 216.65 K (U.S. Standard tropopause) | +0.53 | +0.54 |
| Skin 210 K | −0.91 | not run |
| The U.S. Standard's temperatures and vapour together | −2.72 | −4.86 |

The moist adiabat and the skin cost under 1 W/m² of clear sky; the
lapse rate matters under the clouds, whose top temperature it sets.
Kluft et al. 2019 take a saturated adiabat as representative of the
tropics, where the global mean lapse rate is closer to 6.5 K/km;
neither is wrong for a 1-D column, and the clear sky does not choose.

### 4. Spectroscopy and continuum

- **Against Chou et al. 2001 (Table 14)**, line by line on HITRAN 1996
  with a 10 cm⁻¹ cut-off, Roberts's continuum in 540-1380 cm⁻¹ only,
  350 ppm, mid-latitude summer (AFGL), with ozone: TOA 293.99 W/m².
  The column's code without ozone gives 293.06. In the bands ozone does
  not touch: 183.40 against 192.05 W/m² (−8.65): 0-340 cm⁻¹ −1.0,
  340-540 −3.2, 540-800 −1.6, 1215-1380 −0.5, 1380-1900 −1.2,
  1900-3000 −1.2. Most of it lies where Chou's reference has no
  continuum and MT_CKD 4.3 has one. In 980-1100 cm⁻¹ the column sends
  out 7.7 W/m² more: the ozone it lacks.
- **RRTMGP** is within 0.4 % of LBLRTM at the top on the RFMIP
  profiles (Pincus et al. 2019, Table 1). The column against RRTMGP on
  the same profiles differs by the gases it lacks (finding 1); without
  an RRTMGP run restricted to H₂O and CO₂ the residual spectroscopic
  error cannot be isolated below about 2 W/m².
- **CO₂.** On RFMIP, 397.5 to 284.3 ppm: 1.45 W/m² in the column,
  1.35 in RRTMGP's reference fluxes (+7 %, derived; #643 found +7.5 %
  on AFGL MLS against RTMIP's line-by-line codes).
- **AFGL U.S. Standard** with H₂O and CO₂: 272.93, 271.93 and
  271.49 W/m² at 280, 353 and 390 ppm (precipitable water 1.42 cm);
  with Kiehl & Trenberth's 12 % drier troposphere at 353 ppm, 274.01,
  against their all-gas 265.

### 5. The clouds' longwave effect

- The column: one layer at 580 of 985.5 hPa, emissivity 0.957, cover
  RH^¼(1 − e^(−e/0.01)): 32.91 W/m². CERES: 25.7 (total-region, Loeb
  et al. 2020) to 28.0 (cloud-free scenes, Ed4.0): +4.9 to +7.2 W/m².
  Legacy had 34.0 (issue #680). Kiehl & Trenberth 1997 give 30.
- ISCCP D2 1986 by type (Rossow & Schiffer 1999, Table 4): cirrus and
  cirrostratus 19.6 % (267 mb, 227.5 K, τ 2.2), deep convection 2.6 %
  (326 mb, 234.8 K, τ 35.6), middle 19.0 % (557 mb, 262.8 K, τ 4.8),
  low 27.5 % (826 mb, 281.1 K, τ 4.7); 68.6 % in all, mean top 261.5 K,
  580 mb, τ 3.8. Placed in the column at their top pressures: 42.9 W/m²
  (cirrus alone 24.7; the column is 216.9 K at 267 mb where ISCCP sees
  227.5 K). At their top temperatures: 36.3. One layer at 261.5 K:
  33.5. The cover-weighted emissivity is 0.941 against 0.957.
- So splitting the clouds does not close the gap. Candidates, not
  tested: the emissivity of thin cirrus averaged over a spread of
  optical depths (`1 − e^(−1.66 τ/2)` of the mean τ overstates the mean
  emissivity), and the moister air above real clouds (Loeb et al.
  2020's ΔC).
- **Earth's balance compensates.** At 389 ppm the column's all-sky OLR
  is 240.44 W/m² against CERES's 240.1: the gases it lacks, about
  7.6 W/m² all-sky (Schmidt et al. 2010, "all others" 4.9 % of 155),
  and its clouds' extra 7.2 W/m² cancel.

### 6. A numerical step at 273.16 K

The latent heat of the moist adiabat comes from the slope of the
saturation curve and jumps by the heat of fusion at 273.16 K. The RK2
midpoint step that crosses 273.16 K is not split there. When the
surface warms, the midpoint of that step crosses 273.16 K and the whole
troposphere above jumps colder by 0.25 to 0.41 K (measured).

- All-sky OLR 241.79 W/m² at 288.00 K, 241.15 at 288.25 K (clear: a
  0.2 W/m² drop). Against 320 levels per decade, the 20-level grid's
  error runs as a sawtooth of period about 4 K: all-sky −0.11 (284 K),
  +0.09 (285), +0.26 (285.82), +0.60 (287), +0.89 (288), −0.26 (288.25),
  −0.13 (289), +0.19 (290); clear-sky at most 0.21.
- Converged (320 per decade) at 288 K: 274.48 clear, 240.90 all-sky.
- A smooth latent heat removes the jump (measured, scratch hook): liquid
  everywhere 274.37 / 239.46; a mixed phase 250.16-273.16 K 274.53 /
  240.70.
- The thermostat's 288 K target sits on the jump. It does not explain
  issue #681 (section *Follow-up: the fix*).
- The docs claimed 0.13 to 0.21 W/m² of grid error: true for the clear
  sky only (contradiction, below).

### 7. Test coverage

`earth_clear_sky_olr` (`spectrum_tests.rs`) runs a fixed profile
(6.5 K/km to 217 K, uniform RH 0.77, 1 bar), not the climate's column,
against 267.9 ± 10 W/m² (the tolerance a legacy calibration). The
climate's own wet profile has no test against an observation, and the
fixed profile's uniform 0.77 is 11.4 W/m² darker than the column's
profile (finding 2).

The test (tier 1, `earths_clear_sky_column_is_ceres_like_for_like`,
since the follow-up below): `Profile::CLEAR` on Earth's measured air at
288 K and 280 ppm against the like-for-like level of finding 1,
275.5 to 282.9 W/m², widened by CERES's uncertainty (2 W/m²
calibration and 2.75 scene identification, combined in quadrature
3.4, derived): 272.1 to 286.3 W/m², the CO₂ step taken as Myhre et
al. 1998's `5.35 ln(389/280)` = 1.76 W/m². The column's 274.72 passed
before the follow-up's fix, 274.63 after. The window narrows when ozone
and methane enter the column. A second test,
`earths_column_is_smooth_in_its_surface`, guards the phase step
(finding 6; follow-up below).

## Ranked causes

| Cause | Measured W/m² | Source | Fix | Tag |
| --- | --- | --- | --- | --- |
| Absorbers the column lacks (O₃, CH₄, N₂O, CFCs) | +7.8 to +13.6 clear, about +7.6 all-sky | Hogan & Matricardi 2020; Schmidt et al. 2010; Kiehl & Trenberth 1997 | add them to the longwave (CH₄, N₂O from HITRAN lines; O₃ needs an ozone column, #653) | `Source:` |
| CERES's clear-sky definition | +2.2 | Loeb et al. 2020 | compare with 265.9, not 267.9 | `Source:` |
| CO₂ of CERES's years | +1.75 | NOAA GML; measured | compare at 389 ppm, or correct | `Source:` |
| Black ground | 0 to +1.6 | Loeb et al. 2020, RFMIP | none (a definition of the column) | `Definition:` |
| Clouds' longwave effect too large | −4.9 to −7.2 all-sky | CERES Ed4.0; Loeb et al. 2020 | refit after the gases | `Calibration:` (future) |
| Phase step at 273.16 K | up to ±1.2 all-sky, 0.26 at 285.82 K | measured; IAPWS | split the step at 273.16 K | `Definition:` |
| Humidity convention below 0 °C | −2.93 clear if liquid | climlab; Kluft et al. 2019; Gettelman et al. 2006 | open (MW67 unread) | `Source:` once read |
| Spectroscopy residual | under about 2, not isolated | Chou et al. 2001; Pincus et al. 2019 | none now | none |

## Effect on the reference Earth and the other bodies

At the column's all-sky slope, 2.0 W/m²/K (measured 284 to 290 K,
1.98 since the split; Koll & Cronin 2018's clear-sky 2.2 W/m²/K within
10 % for Earth-like temperatures), estimated, not run. One slope for
every row (revised 2026-11-25 after the fix pass; the first version
mixed 2.0 and 2.2):

| Change | All-sky W/m² | Temperature |
| --- | --- | --- |
| Add O₃, CH₄, N₂O, CFCs | −7.6 (Schmidt et al. 2010, Table 1: 4.9 % of 155) | about +3.8 K |
| Clouds' longwave effect from 32.48 (the column at 285.82 K, the state the table estimates from) to 25.7 | +6.8 | about −3.4 K |
| Bond albedo from 0.304-0.306 to 0.2915-0.293 (CERES) | +3.7 to +4.9 absorbed | about +1.9 to +2.5 K |
| Split the phase step (done) | +0.07 at 285.82 K | about −0.03 K |
| RH over liquid below 0 °C | −2.56 | about +1.3 K |

The reference Earth's cold bias (285.82 K) is mostly its shortwave:
the Bond albedo 0.304 to 0.306 against 0.2915 to 0.293. The first two
lines go together; refitting the clouds alone would cool Earth by
3.3 K.

Venus (85 bar of CO₂, no liquid), Mars (6.36 mbar, below 273.16 K at
every level) and Titan (no water) never cross the phase step. Ozone and
methane would act only where the air holds them; Titan's methane is
already in the column. The moist plateau of the runaway may move with
the phase-step fix (not measured).

## Summary

| Item | Value | Tag | Source |
| --- | --- | --- | --- |
| CERES clear-sky OLR, cloud-free scenes | 268.1 W/m² (Ed4.0), 267.9 (Kato et al. 2018) | `Source:` | CERES Ed4.0 DQS Table 6-1 |
| CERES clear-sky OLR, total-region | 265.9 W/m² | `Source:` | Loeb et al. 2020, Table 3 |
| CERES all-sky OLR | 240.1 W/m² | `Source:` | CERES Ed4.0 DQS Table 6-1 |
| CERES longwave cloud effect | 28.0 (cloud-free), 25.7 (total-region) W/m² | `Source:` | same; Loeb et al. 2020 |
| CERES uncertainty | 2 (calibration) and 2.75 (scene) W/m² | `Source:` | CERES Ed4.0 DQS §4.4 |
| Minor gases' longwave | 3.64 W/m² | `Source:` | Hogan & Matricardi 2020, Table 4 |
| Ozone's longwave | 4.2 to 10 W/m² | `Source:` (range of two) | Schmidt et al. 2010; Kiehl & Trenberth 1997 |
| Single-profile nonlinearity | 6.1 W/m² | measured on RFMIP | Pincus et al. 2016 profiles |
| Climate feedback | 2.2 W/m²/K (clear sky) | `Source:` | Koll & Cronin 2018 |
| Phase-step fix | split at 273.16 K | `Definition:` | IAPWS triple point |
| Proposed clear-sky test window | about 272 to 286 W/m² | `Source:` and `Definition:` | finding 7 |

## New calibrations

None adopted. One expected later: the clouds' longwave effect refitted
on CERES's 25.7 W/m² (total-region) once ozone, methane and N₂O are in
the column, since no source sets the column's cloud emissivity or
height to that end; searched: Rossow & Schiffer 1999 by type (finding
5), which gives a larger effect, not a smaller one.

*Update (2026-11-27, not merged):* done in study 36's second pull
request (#704, #705), after ozone, methane and N₂O joined the column:
on the air of CERES's years the clouds took 29.03 W/m²; the clouds'
infrared emissivity is now a calibration, `CLOUD_EMISSIVITY` 0.848
(ISCCP's mean depth gave 0.957), which gives 25.71 W/m². See study 36,
"The second pull request".

## Contradictions found

- `column.rs` and `radiative-transfer.md` cited Manabe & Wetherald's
  "eq. 2"; Kluft et al. 2019 call it "Eq. (3)". The paper was not read
  here, and both were first changed to eq. 3 after Kluft et al.
  Corrected 2026-11-25: study 33 read the paper (GFDL's scan), where
  the profile is eq. (2) and eq. (3) is the stratosphere's floor on
  the mixing ratio; both cite eq. 2 again (decided by the user).
- The docs present `climlab` as confirming the profile; `climlab`
  refers it to liquid water at every temperature, the column to ice
  below 273.16 K (2.9 W/m² of clear sky).
- The docs' grid convergence, 0.13 to 0.21 W/m², holds for the clear
  sky; the cloudy column at 288 K moves by 0.89 W/m² (finding 6).
  Corrected in `radiative-transfer.md`.
- Issue #680 quotes a cloud effect of 31.1 W/m²; `main` gives 32.91.
- Issue #680 frames the +7 W/m² as an excess of the column; it is the
  missing absorbers. The planet-atmospheres page's boil threshold
  paragraph is annotated accordingly.

## Decisions

The user decided on 2026-11-25: items 2 and 5 are done (follow-up
below), and item 8 was allowed, but the session's permission check
refused the Python runtime again, so it is still open. The others stay
open.

1. Do not tune the column's humidity toward 267.9 W/m² (it would hide
   the missing gases in the water). Recommended.
2. Fix the phase step by splitting the step at 273.16 K. Recommended,
   a small change with a tier-1 smoothness test.
3. Add CH₄ and N₂O to the longwave, then O₃ with the ozone column of
   #653, as separate issues. Recommended.
4. Refit the clouds' longwave effect only after 3. Recommended.
5. Replace `earth_clear_sky_olr`'s fixed profile with the climate's
   column and the window of finding 7. Recommended.
6. Treat the reference Earth's 285.82 K through the shortwave (Bond
   albedo; #653, #654, #655), not the longwave. Recommended.
7. The humidity convention below 0 °C stays IAPWS ice until Manabe &
   Wetherald 1967 is read. *Update (2026-11-25):* study 33 read it; it
   speaks only of "the saturation vapor pressure of water vapor", with
   no word on ice. The condition is met but the paper does not settle
   the question, which stays open; the column keeps IAPWS ice.
8. An RRTMGP run with H₂O and CO₂ only on RFMIP would isolate the
   spectroscopic residual; it needs a Python runtime the session was
   not allowed to fetch.

## Follow-up: the fix (2026-11-25)

On `fix/climate-column-olr`, after the user's decisions:

- **The split.** `column::saturated_step` takes a midpoint step over the
  condensate stable where it starts. When the liquid step reaches below
  273.16 K, the step is split there (`T` linear across the step, as the
  first saturation's split): liquid, then ice. `water` reads either
  branch with `vapour_saturation_bar_over` and
  `vapour_latent_j_mol_over`. The triple point is a `Definition:`.
- **The smoothness test** sweeps Earth's measured air at 280 ppm, 77 %
  surface humidity and CERES's skin from 284 to 292 K by 0.25 K, clear
  and cloudy. Every step must rise (Koll & Cronin 2018), and the rise
  must not change by more than 10 % from one step to the next. A smooth
  emission changes its rise by `3/T` per kelvin (0.26 % per step). A
  step with the wrong phase over part of its span makes an error of
  first order in the step. Before the split, the clear sky's rise
  changed by 32 % (0.609 to 0.414 W/m²); after it, by 1.3 %.

What moved (Earth's air, 280 ppm, skin 214.4 K, W/m²):

| Surface | Clear before | Clear after | Cloudy before | Cloudy after |
| --- | --- | --- | --- | --- |
| 284 K | 265.04 | 265.11 | 233.23 | 233.63 |
| 285.82 K | 269.42 | 269.43 | 236.89 | 236.95 |
| 288 K | 274.72 | 274.63 | 241.81 | 241.25 |
| 288.25 K | 275.13 | 275.22 | 241.17 | 241.76 |
| 290 K | 279.36 | 279.38 | 245.37 | 245.52 |

Against 320 levels per decade, the 20-level grid now errs smoothly:
+0.11 to +0.13 W/m² clear and +0.29 to +0.33 W/m² cloudy from 284 to
290 K; 50 levels are within 0.05 W/m². The reference Earth at 285.82 K
would cool by about 0.03 K (+0.07 W/m² at 2.0 W/m²/K).

- **Issue #681 is not the step.** I rebuilt the probe (`solve_with` on
  the reference Earth under Earth's air plus Titan's 2.1145 bar of CH₄,
  then also with 2.876 or 1.4219 bar of N₂, at 1 to 9.5 AU). It gives
  284.0103 K at 1, 1.3 and 1.6 AU, before and after the split. 284.0103 K
  is the dew point of the 1.3007e-2 bar of vapour the thermostat sets at
  288 K. That dew point is the floor of `surface_root` (`lowest`), which
  returns it when the column already sends out more than the surface
  absorbs there. The thermostat computes the absorbed light once, on the
  air it is given, whose CO₂ is the inventory's (52 bar). That much CO₂
  dilutes the methane, whose stratospheric anti-greenhouse then takes
  little: 155.7 W/m² absorbed. The regulated air (0.31 bar of CO₂)
  absorbs 126.8 W/m², and `surface_temperature` recomputes the absorbed
  light on that air. In a scratch run where the thermostat's deficit
  takes the absorbed light of each candidate air, every regulated case
  settles at 288.0000 K (288.0004 to 288.0009 K at 1.3 AU), and Earth's
  own air does not move. That run was not committed: the fix belongs in
  `system` (`carbon::thermostat`), and #681 holds the comment.
- **Regression.** The tier-2 golden digests do not move: the climate is
  not reachable from the reference systems yet (`system::generate` is
  still a stub), so `ENGINE_VERSION` stays at 3.
- **The spectroscopic residual** (item 8) is still open. The Python
  3.12 runtime was downloaded into the session's scratchpad and its
  checksum matched, but unpacking it was refused by the session's
  permission check.

## Revision after the review (2026-11-25)

The end-of-branch reviews of `fix/climate-column-olr` corrected numbers
of the diagnosis above, which stays as first written:

- **Skin.** CERES's all-sky 240.1 W/m² is an effective 255.09 K, a skin
  of 214.51 K (`(240.1/σ)^¼ / 2^¼`); the 254.9 K and 214.4 K above were
  the albedo-based `T_eq` of the first runs, hence two slightly different
  "before" values (274.69 and 274.72 W/m²).
- **One before and after, skin 214.51 K, Earth's measured air, 280 ppm**
  (W/m²): at 288 K clear 274.72 → 274.63, all-sky 241.81 → 241.25; at
  285.82 K (planet PR 2d-4's Earth) clear 269.42 → 269.43, all-sky
  236.89 → 236.95; at 389 ppm and 288 K all-sky 240.46 → 239.90.
  274.63 W/m² is 0.9 under the nominal 275.5 to 282.9 range and inside
  only the window widened by CERES's uncertainty (272.1 to 286.3).
- **Clouds' longwave effect** at 288 K: 33.38 W/m² since the split (32.91
  before, measured just under the old sawtooth's jump), so the excess
  over CERES's 25.7 to 28.0 is +5.4 to +7.7 W/m². The 31.1 W/m² of #680
  is likely the reference Earth's at 283.84 K (the column gives 31.5 to
  31.8 at 284 K).
- **RFMIP:** the residual against RRTMGP is 1.0 to 1.9 W/m² at the new
  skin (1.1 to 2.0 before).
- **Tier 3 with the split:** the runaway's moist plateau moves from
  289.6920 to 289.7103 W/m²; the outer edges are unchanged to four
  decimals (Sun 1.5132 AU); Earth's thermostat CO₂ at 1 AU rises from
  1.986e-3 to 2.265e-3 bar (+14 %), which shows once 2d-4 wires the
  climate.
- **The smoothness test's 10 %** could not be derived (the change of the
  rise also depends on the sweep's step): it is a `Calibration:`, the
  branch's only one.
- **#681** is fixed by pull request #712 (branch
  `fix/climate-thermostat-absorbed`): the thermostat and the wet balance
  now take the absorbed light of each air they try, with
  `science::balance::absorbed`, the function `surface_temperature`
  reads. The reference Earth plus Titan's 2.1145 bar of CH₄ settles at
  288.0000 K at 1 AU (CO₂ 3.954 bar, was 284.0103 K) and 288.0004 K at
  1.3 AU; at 1.6 AU it now freezes (176.09 K). Methane Earth's outer
  edge moves from 1.6465 to 1.4326 AU: the old edge came from comparing
  against the light of the 52 bar inventory air, and the dew-point floor
  hid the cold. Earth's own air does not move (288.000000 K, 1.986e-3 bar
  of CO₂ at 1 AU). The reader's article is
  `docs/science/planet-atmospheres.md`, sub-section *The absorbed light
  of the thermostat and the wet balance (issue #681)*.

## Searched and not found

- A global-mean, line-by-line clear-sky OLR with ozone removed: only
  Kiehl & Trenberth 1997 (one profile) and Schmidt et al. 2010 (all
  sky) were found.
- Manabe & Wetherald 1967's saturation convention below 0 °C (the
  paper, read since by study 33 in GFDL's scan, does not state it; its
  equation number is 2).
- Why ISCCP's clouds in a mean column give a larger longwave effect
  than CERES measures.
- Held & Soden 2000, Romps 2014, Ellingson et al. 1991 and Clough &
  Iacono 1995 (not reached).

## Sources

- Anderson, G. P. et al. 1986, AFGL atmospheric constituent profiles
  (0-120 km), AFGL-TR-86-0110 (libRadtran's `afglms.dat`, SHA-256
  `875ada62…`, as the repository's radiative-transfer page records it,
  and `afglus.dat`, `dab26290…`, hashed here).
- CERES Science Team 2018, CERES_EBAF_Ed4.0 Data Quality Summary,
  NASA Langley, Table 6-1 and §4.4 (read); Ed4.1 summary, Table 6-1
  (read).
- Chou, M.-D., Suarez, M. J., Liang, X.-Z. & Yan, M. M.-H. 2001, A
  thermal infrared radiation parameterization for atmospheric studies,
  NASA/TM-2001-104606 Vol. 19, NTRS 20010072848, Table 14 (read).
- `climlab`, `utils/thermo.py` and `radiation/water_vapor.py`, commit
  `fcbde377` (read).
- Doniki, S. et al. 2015, Atmos. Chem. Phys. (tropospheric ozone's
  longwave effect, 0.4 to 0.5 W/m² for the troposphere alone; read, not
  used for the total).
- Gettelman, A. et al. 2006, J. Climate 19, 6104,
  doi:10.1175/JCLI3956.1, §2 (read).
- Hogan, R. J. & Matricardi, M. 2020, Geosci. Model Dev. 13, 6501,
  doi:10.5194/gmd-13-6501-2020, Table 4 (read).
- Kato, S. et al. 2018, J. Climate 31, 4501, doi:10.1175/JCLI-D-17-0523.1,
  Table 5 (as quoted).
- Kiehl, J. T. & Trenberth, K. E. 1997, Bull. Am. Meteorol. Soc. 78,
  197, Table 3 (read).
- Kluft, L., Dacie, S., Buehler, S. A., Schmidt, H. & Stevens, B. 2019,
  J. Climate 32, 8111, doi:10.1175/JCLI-D-18-0774.1, §2b, eq. 7 (read).
- Koll, D. D. B. & Cronin, T. W. 2018, PNAS 115, 10293,
  doi:10.1073/pnas.1809868115 (read).
- Loeb, N. G. et al. 2020, J. Climate 33, 61,
  doi:10.1175/JCLI-D-19-0381.1, Table 3 (read).
- Manabe, S. & Wetherald, R. T. 1967, J. Atmos. Sci. 24, 241,
  doi:10.1175/1520-0469(1967)024<0241:TEOTAW>2.0.CO;2 (quoted here by
  `climlab` and Kluft et al. 2019; read since in study 33, GFDL's scan:
  eqs. 2 and 3).
- Murphy, D. M. & Koop, T. 2005, Q. J. R. Meteorol. Soc. 131, 1539,
  doi:10.1256/qj.04.94, eqs. 7 and 10 (as used by Kluft et al. and
  Gettelman et al.).
- NOAA Global Monitoring Laboratory, global annual mean CO₂,
  `co2_annmean_gl.txt` (read 2026-11-25).
- Pincus, R., Forster, P. M. & Stevens, B. 2016, Geosci. Model Dev. 9,
  3447, doi:10.5194/gmd-9-3447-2016 (RFMIP profiles, from
  `earth-system-radiation/rrtmgp-data` at `dd983b15`: input SHA-256
  `b8dc05d7…`, RRTMGP fluxes `254569d9…`; full hashes in the
  radiative-transfer page).
- Pincus, R., Mlawer, E. J. & Delamere, J. S. 2019, J. Adv. Model.
  Earth Syst. 11, 3074, doi:10.1029/2019MS001621, Table 1 (read).
- Rossow, W. B. & Schiffer, R. A. 1999, Bull. Am. Meteorol. Soc. 80,
  2261, Table 4 (read).
- Schmidt, G. A., Ruedy, R. A., Miller, R. L. & Lacis, A. A. 2010,
  J. Geophys. Res. 115, D20106, doi:10.1029/2010JD014287, Table 1
  (read).
- Trenberth, K. E., Fasullo, J. T. & Kiehl, J. 2009, Bull. Am.
  Meteorol. Soc. 90, 311 (sidebar on the single-column budget, read).
