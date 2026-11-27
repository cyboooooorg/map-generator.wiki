# Study: the longwave's missing gases, audit for issue #703

> Written 2026-11-25 for issue #703 (branch
> `feat/climate-longwave-gases`, track #602, with the albedo studies 33
> to 35 and before the rest of planet PR 2d-4). Study 32 (#680) found
> that the climate column's clear sky lacks the infrared of ozone,
> methane, N₂O, halocarbons and the N₂ and O₂ pairs, 8 to 14 W/m² in
> all, 3.64 of it without ozone. This study weighs each of those but
> ozone (study 34, #704), on Earth and on the other airs the chain
> makes. The reader's article is `docs/science/longwave-absorbers.md`
> (*Which gases does the infrared column still miss?*), with a pointer
> in `docs/science/radiative-transfer.md`.

## Purpose and method

Five questions, from the brief of issue #703:

1. **What each missing absorber is worth** on Earth's clear-sky
   outgoing longwave radiation (OLR), at pre-industrial and present-day
   amounts, and which are material against the column's +5 to +7 W/m².
2. **Beyond Earth:** methane-rich airs, Titan-like airs and thick
   nitrogen; which amounts the model's airs reach.
3. **Data:** HITRAN's line and collision-induced files, how
   `tools/opacity-table` builds the k-table, what a new gas costs, how
   gases overlap.
4. **Tests:** line-by-line references the column can be checked against,
   with what tolerance.
5. **Effect on Earth:** OLR, the 285.82 K of planet PR 2d-4, the
   clear-sky CERES test of PR #711.

The project's rule applies: no value from memory, nothing fitted on the
code's output. "Derived" marks a number computed here from read values;
"measured" a scratch run of the column of `main` (1e122416) with a probe
that was removed before the commit.

What "reached" means, per source:

- **Read, full text:** Höpfner et al. 2012 (author copy, Hamburg ARTS
  group, SHA-256 `0bede7b5…1f1a`); Byrne & Goldblatt 2014 (Clim. Past,
  open); Etminan et al. 2016 (Harvard course copy, `15626b43…7557`);
  Collins et al. 2006 (White Rose eprint, `4de2b29e…c882`); Bézard &
  Vinatier 2019 (arXiv:1909.10458, `52f0eba0…1c37711`); HITRAN's
  `CIA_References_2024.pdf` (`081b6452…0053`).
- **Read, data:** Hogan & Matricardi 2020, Tables 2 and 4 in the
  journal's spreadsheets (`gmd-13-6501-2020-t02.xlsx` `77509a99…5441`,
  `-t04.xlsx` `b026f529…f650`); the line-by-line fluxes behind Pincus et
  al. 2020 (`RobertPincus/rfmip-benchmark-paper-figures` at `76f2bff4`,
  `lw-lbl-models.nc` `11101c39…e094b`, `sw-lbl-models.nc`
  `874b378f…2354`); the RFMIP inputs and RRTMGP fluxes
  (`earth-system-radiation/rrtmgp-data` at `dd983b15`, as study 32);
  HITRAN's 2024 CIA files (hashes in the Sources); HITRAN's isotopologue
  table.
- **As quoted:** Finenko et al. 2022 and Chistikov et al. 2019 (through
  HITRAN's CIA references); Karman et al. 2019 (its citation only).
- **Not reached:** the text of Pincus et al. 2020 (publisher and both
  repositories refused the download; its data were read); Karman et al.
  2019; Byrne & Goldblatt's GRL companion; McKay, Pollack & Courtin
  1991's split of Titan's greenhouse by pair.

## Diagnosis

The column's absorbers on `main`: water and CO₂ lines (`opacity.bin`),
MT_CKD 4.3's water continuum, self and foreign (the foreign part takes
every other gas of the air, `others = p − e` in `spectrum.rs`), MT_CKD's
CO₂ continuum, HITRAN's CO₂-CO₂ pairs, and methane's grey stand-in
(`methane.rs`: `CH4_OPACITY` 15.1, `CH4_SATURATION_BAR` 0.01 bar, both
calibrations). N₂ and O₂ act only as broadeners and as foreign partners
of water's continuum. NH₃ and SO₂ sit in `PartialPressures` with no
infrared absorption of their own (Venus's part of that is #594).

Which airs hold what (code read on `main`):

- **Methane** is outgassed and survives only under an equilibrium
  temperature of 150 K (`science::photochemistry::METHANE_SURVIVES`,
  `system::planet::air`, step 8), then capped at its saturation by the
  climate (`surface::condense`). Titan's chain air keeps 0.091 bar
  (`planet-atmospheres.md`). The legacy's seed 182 planet d held 26 bar
  under a 114 K equilibrium.
- **No biogenic methane and no N₂O.** The chain has no law of life's
  gases; the legacy's `oxygenate` removed methane and added O₂ only.
  The reference Earth's air in planet PR 2d-4 is N₂, CO₂ and water (O₂
  only once life is modelled).

So the issue's "anoxic biospheres" do not exist in the chain yet, and
the lines of CH₄ and N₂O would change no generated Earth today.

## Findings

### 1. What each absorber is worth on Earth

Removal of one gas from present-day air, clear sky, top of the air,
instantaneous (W/m²):

| Gas | Hogan & Matricardi 2020, Table 4 | Höpfner et al. 2012, Table 1 |
| --- | --- | --- |
| CH₄ | 1.5 (1921 ppb) | 1.87 (1.8 ppm) |
| N₂O | 1.5 (332 ppb) | 1.88 |
| CFC-11 equivalent | 0.22 (861 ppt) | not given |
| CFC-12 | 0.17 (495 ppt) | not given |
| N₂ (pairs) | 0.15 | 0.17 |
| O₂ (pairs) | 0.096 | 0.11 |

- Hogan & Matricardi: LBLRTM 12.8, AER line file 3.6 (HITRAN 2012
  based), MT_CKD 3.2, the O₂ and N₂ collision bands, CO₂ line coupling;
  the unweighted mean of 50 profiles (33 random of NWP-SAF's 25 000, 17
  chosen for extremes). Their Table 4's shortwave row: N₂ 0.062, O₂
  1.25, CO₂ 0.57, CH₄ 0.32, N₂O 0.054 W/m² at the top, over a daytime
  mean.
- Höpfner et al.: KOPRA on HITRAN 2008, MT_CKD 2.5.2, O₂ pairs from
  Thibault et al. 1997, N₂'s fundamental from Lafferty et al. 1996, its
  roto-translational band from MT_CKD 2.5.2; cloud-free columns of one
  day on a 5° grid. ARTS gives O₂ 6.1 % and N₂ 6.0 % of methane where
  KOPRA gives 6.4 % and 8.1 %. In a column of N₂ or O₂ alone, each takes
  2.8 W/m² (methane alone 4.3).

**Pre-industrial to present** (RFMIP, 100 profiles weighted to the
global mean, 2014; derived from the published fluxes as "PI x" minus
"PD"):

| Change | ARTS 2.3 | GRTCODE | RFM-DISORT | LBLRTM 12.8 | 4A/OP 1.5 | Mean (s.d.) | RRTMGP |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CH₄ 808 → 1831 ppb | 0.609 | 0.613 | 0.615 | 0.610 | 0.616 | 0.613 (0.003) | 0.563 |
| N₂O 273 → 327 ppb | 0.203 | 0.203 | 0.205 | 0.204 | 0.205 | 0.204 (0.001) | 0.180 |
| Halocarbons 0 → 2014 | 0.556 | 0.562 | 0.550 | 0.485 | 0.498 | 0.530 (0.036) | 0.411 |
| CO₂ 284 → 398 ppm | 1.311 | 1.286 | 1.290 | 1.322 | 1.294 | 1.301 (0.015) | 1.351 |

(Forcing variant `f1`, `f2` for RFM-DISORT, the only one it ran.)

**From zero to pre-industrial, jointly:** Collins et al. 2006, Table 8,
case 3a-1a: CH₄ 0 → 806 ppb with N₂O 0 → 275 ppb on the AFGL
mid-latitude summer profile lowers the clear-sky outgoing infrared at
the top by 3.63 W/m² (line-by-line mean, s.d. 0.05); shortwave at the
top 0.15 (Table 9). It is one warm, moist profile (294 K surface).

**Pre-industrial, global (derived):** present-day removal less the RFMIP
rise, less Etminan et al.'s square-root term between RFMIP's present day
and Hogan & Matricardi's (0.043 (√1921 − √1831) = 0.045 W/m² for CH₄,
0.117 (√332 − √327) = 0.016 for N₂O, overlap terms left out):

| Gas | From Hogan & Matricardi | From Höpfner et al. |
| --- | --- | --- |
| CH₄ 0 → 808 ppb | 1.5 − 0.61 − 0.05 ≈ 0.84 | 1.87 − 0.61 ≈ 1.26 |
| N₂O 0 → 273 ppb | 1.5 − 0.20 − 0.02 ≈ 1.28 | 1.88 − 0.20 ≈ 1.68 |

Together, less their overlap: about 2.0 to 2.8 W/m² clear-sky. The
spread is the sources' (profiles and spectroscopy); Collins et al.'s
3.63 on a summer profile sits above it, as a warm, moist column should.

**Which are material** against +5 to +7 W/m²: CH₄ and N₂O, about 1 W/m²
each at pre-industrial amounts. Halocarbons: about nothing before
industry (32 ppt CFC-11 equivalent in Hogan & Matricardi's
pre-industrial scenario), 0.39 W/m² in CERES's years; they matter for
the CERES comparison only. The N₂ and O₂ pairs: 0.25 to 0.28 W/m² on
Earth, small but sourced, and large elsewhere (below). The water's
foreign continuum is already in.

### 2. Beyond Earth

**Thick nitrogen (measured).** HITRAN's N₂-N₂ pairs, binned into the
column, over Earth's water at 288 K, 280 ppm of CO₂, no O₂: 0.78 bar
−0.26 W/m², 2 bar −1.12, 5 bar −3.30, 10 bar −6.44. The pairs grow with
the pressure squared; the chain makes nitrogen airs of several bar
(Titan's chain air held 2.876 bar before #691).

**Titan (measured).** The sourced Titan column of `test_points.rs`
(1.467 bar, 5.65 % methane, 82 K effective, black ground, the
anti-greenhouse of `CH4_NEAR_IR_HALF_BAR`), solved with
`surface_temperature`:

| Longwave of the methane and nitrogen | Settles at |
| --- | --- |
| Grey stand-in (`main`) | 93.60 K |
| Neither | 74.88 K |
| N₂-N₂ pairs only | 83.95 K |
| N₂-N₂ + N₂-CH₄ | 92.23 K |
| N₂-N₂ + N₂-CH₄ + CH₄-CH₄ | 92.30 K |
| Grey stand-in and all pairs | 107.17 K |
| Measured (Fulchignoni et al. 2005) | 93.65 ± 0.25 K |

HITRAN's pairs alone, without a fitted constant, come within 1.35 K.
Missing: N₂-H₂ pairs (Bézard & Vinatier 2019 fit Cassini's spectra with
them; the model's air has no H₂), methane's own lines (its rotational
lines at 70-160 cm⁻¹, same source), and the haze's infrared. Bézard &
Vinatier found the older N₂-CH₄ coefficients (Borysow & Tang 1993) about
52 % too low at 70-85 K and the N₂-N₂ ones too low beyond 110 cm⁻¹;
HITRAN's 2024 N₂-CH₄ file is Finenko et al. 2022's, built for Titan
(whether it holds the 52 % was not checked). Other methane airs,
measured the same way (grey → pairs): Titan's air five times thicker
115.53 → 114.91 K; the chain's Titan before #691 (2.876 bar N₂,
2.11 bar CH₄) 105.24 → 104.34 K; the legacy's seed 182 planet d
(4.4 bar N₂, 26 bar CH₄, 114 K equilibrium) 103.06 → 113.48 K. Within
1 K on Titan-like airs; the methane-saturated case moves by 10 K,
because the grey law saturates at 0.01 bar (`CH4_SATURATION_BAR`, a
calibration) and the pairs do not.

**Methane at high amounts.** Byrne & Goldblatt 2014 (HITRAN 2012,
SMART, a pseudoadiabat to an isothermal 203 K stratosphere, 289 K
ground, clouds, forcing at the tropopause; methane added to 0.5, 1 or
2 bar of N₂): longwave 9.8, 8.6 and 6.8 W/m² at 10⁻⁴; shortwave about
−1.4 W/m² at 10⁻⁴, −6.7 at 10⁻³, −20 at 10⁻² (1 bar), mostly below
11 502 cm⁻¹, much stronger than with HITRAN 2000; net peaks of 10.3, 9
and 8.3 W/m². These are warm, wet, anoxic airs the chain does not make
(methane survives only under 150 K). They are the reference for a
future law of biogenic methane, and for methane's near infrared in
`shortwave.bin`, not for this step.

### 3. Data and cost

- **Lines.** HITRAN's line-by-line API serves CH₄ (global ids 32-35) and
  N₂O (21-25) like water and CO₂ (HITRAN isotopologue table);
  `fetch.sh` takes them with two more id lists. `opacity-table` would
  build one more set per gas and broadener. A set is 250 bins × 8
  g-points × 15 pressures × 16 temperatures × 2 bytes = 0.96 MB
  (derived from `OPACITY.md`'s layout): CH₄ and N₂O by air take
  `opacity.bin` from 3.84 to 5.76 MB, CH₄ by itself to 6.72 MB.
  `ktable::Table::parse` checks `sets == SETS`, so it is a format change
  (`MGOPACK2` → a new magic). The grid starts at 100 K; Titan's column
  (69-94 K) takes 100 K lines; one more temperature at 75 K costs 6 %.
- **Pairs.** `tools/opacity-table --continua` already bins
  `CO2-CO2_2024.cia` into `co2-cia.tsv`; the same code takes
  `N2-N2_2021.cia`, `O2-O2_2024.cia`, `O2-N2_2024.cia`,
  `N2-CH4_2024.cia` and the alternate `CH4-CH4_2011.cia`. Their bands
  and temperatures:

  | File | Bands, cm⁻¹ (temperatures, K) | Source of the blocks |
  | --- | --- | --- |
  | `N2-N2_2021.cia` | 0-450 (70-200), 0-550 (210-300), 0-650 (310-400); 1850-3000 (301-363); 2000-2698 (228-272); 4300-5000 (200-330) | Chistikov et al. 2019; Baranov et al. 2005; Lafferty et al. 1996; Hartmann, Boulet & Toon |
  | `O2-O2_2024.cia` | 1150-1950 (193-353), and bands past 7500 | Baranov et al. 2005 |
  | `O2-N2_2024.cia` | 1300-1850 (193-293, and 213, 356); 1850-3000 and 2000-2698 (N₂ band) | Thibault et al. 1997; Orlando et al. 1991; N₂ band estimated from N₂-N₂ (Lafferty et al. 1996, eq. 7) |
  | `N2-CH4_2024.cia` | 0-800 (70-400) | Finenko et al. 2022 |
  | `CH4-CH4_2011.cia` | 0-990 (40-400) | Borysow & Frommhold 1987 |

  A pair costs one optical depth per bin, like the CO₂ pairs; no table
  format change.
- **Overlap.** The column multiplies each gas's transmission summed over
  its own g-points (`column::radiate`), the random overlap of Lacis &
  Oinas 1991. Its cost is linear in the number of gases with lines, not
  in the product of their g-points, and needs no equivalent-extinction
  step. A gas with lines adds a `Depths` of 2000 points per level; CH₄
  and N₂O have lines in a few bands only, so storing their g-points for
  the bins where the table has lines keeps the cost small (to be
  measured with `generation-profiler`).

### 4. Tests

| Reference | Quantity | Value | Tier |
| --- | --- | --- | --- |
| RFMIP, Pincus et al. 2020 data | clear-sky top OLR, 808 → 1831 ppb CH₄, 100 profiles weighted | 0.613 W/m² (s.d. 0.003, 5 line-by-line codes) | 1 if fast, else 2 |
| same | 273 → 327 ppb N₂O | 0.204 (s.d. 0.001) | same |
| Collins et al. 2006, case 3a-1a | CH₄ 0 → 806 with N₂O 0 → 275, AFGL summer profile, top | 3.63 (s.d. 0.05) | 1 |
| Höpfner et al. 2012 | N₂ and O₂ pairs on Earth, clear | 0.15 to 0.17 and 0.096 to 0.11 (two sources) | 1, as a band |
| Fulchignoni et al. 2005 | Titan's surface with the pairs | 93.65 ± 0.25 K (measured), the column 92.30 | 1 (tolerance to decide) |

The tolerance is the open part. The line-by-line codes agree to 0.5 %
on methane; RRTMGP, a tuned k-distribution, falls 8 % (CH₄) and 12 %
(N₂O) short on the same profiles. The column already sits 7.5 % above
RTMIP on CO₂ doubling (#643). A band derived from the spread of the
line-by-line codes would fail any k-distribution; a band from RRTMGP's
error is a choice. Both RFMIP and Collins need profiles the test reads:
the RFMIP 100 profiles (temperature, pressure, water; 61 levels) and
the AFGL summer profile, extracted to text in `crates/science/data/`
with their hashes, read through the fixed-profile path of
`spectrum_tests.rs` (`olr_bins`), as study 32 did.

### 5. Effect on Earth

| Change | Clear-sky OLR | All-sky OLR | Settled temperature | Kind |
| --- | --- | --- | --- | --- |
| N₂, O₂ pairs, Earth's measured air, 288 K, 280 ppm | −0.406 | −0.337 | | measured |
| Same at 285.82 K | −0.418 | −0.353 | +0.18 K | measured; temperature estimated at 2.0 W/m²/K (study 32) |
| N₂ pairs only (no O₂ in the reference Earth's air) at 285.82 K | −0.257 | −0.205 | +0.10 K | same |
| CH₄ and N₂O lines, reference Earth today | 0 | 0 | 0 | the air holds none |
| CH₄ and N₂O at pre-industrial amounts, if a law supplied them | −2.0 to −2.8 | about −1.7 to −2.3 | +0.8 to +1.2 K | estimated (derived range, all-sky taken at the pairs' 0.83 ratio) |
| CH₄'s shortwave at pre-industrial amounts | | | under 0.0005 of Bond albedo | estimated (Hogan & Matricardi 0.32 W/m² of 680.5 at 1921 ppb; Collins 0.15 W/m² for both gases at 53°) |

Bond albedo and clear-sky absorption: this study moves neither, but for
methane's shortwave above (negligible). The O₂ pairs' shortwave
(1.25 W/m² of 680.5, Hogan & Matricardi) is study 34's.

**The CERES test of PR #711** (`earths_clear_sky_column_is_ceres_like_for_like`,
window 272.1 to 286.3 W/m², column 274.63 after its fix): with the
pairs, about 274.2 (estimated from the probe's −0.41 on `main`); the
window's `MINOR_GASES_W_M2` (3.64) loses its N₂ and O₂ terms
(0.15 + 0.096) and its low edge moves to about 271.9. Still inside. With
CH₄ and N₂O in the test air at RFMIP's 2014 amounts (1831 ppb, 327 ppb,
close to CERES's years), the column falls by roughly 2.5 to 3.5 W/m²
(estimated) and the term keeps only the halocarbons (0.39): low edge
about 268.9, still inside.

## Summary

| Item | Value or law | Tag | Source |
| --- | --- | --- | --- |
| N₂-N₂, O₂-O₂, O₂-N₂ pairs | HITRAN 2024 CIA files, binned per 20 cm⁻¹ | `Source:` | HITRAN CIA; Chistikov et al. 2019, Thibault et al. 1997, Lafferty et al. 1996, Baranov et al. 2005 |
| N₂-CH₄, CH₄-CH₄ pairs | HITRAN `N2-CH4_2024.cia`, `CH4-CH4_2011.cia` | `Source:` | Finenko et al. 2022; Borysow & Frommhold 1987 |
| CH₄, N₂O lines | HITRAN lines, one k-table set each | `Source:` | HITRAN 2024 (Gordon et al. 2026) |
| Pair density | `k n_a n_b dz` | `Definition:` | as the CO₂ pairs |
| Earth's minor gases at present day | CH₄ 1.5, N₂O 1.5, CFCs 0.39, N₂ 0.15, O₂ 0.096 W/m² | `Source:` | Hogan & Matricardi 2020, Table 4 |
| PI → PD | CH₄ 0.613, N₂O 0.204 W/m² | `Source:` | Pincus et al. 2020 data |
| Joint 0 → PI | 3.63 W/m², summer profile | `Source:` | Collins et al. 2006, Table 8 |

## New calibrations

None adopted. Two calibrations could go: `CH4_OPACITY` (15.1) and
`CH4_SATURATION_BAR` (0.01 bar) would be replaced by HITRAN's N₂ and
methane pairs. One choice is left: the tolerance of the line-by-line
tests (section 4). Searched and not found: a published k-distribution
error on CH₄ and N₂O forcing that could serve as a sourced tolerance
(Pincus et al. 2020's text, which states that parameterizations err by
at least four times the line-by-line spread, was not reached; that
statement came through its abstract).

## Contradictions found

- **Issue #703** says the chain carries methane for "anoxic
  biospheres". It does not: methane is abiotic and survives only under
  150 K of equilibrium temperature.
- **`methane.rs`** says HITRAN's N₂-N₂ and N₂-CH₄ files "would replace"
  the grey opacity: measured here, they reach 92.30 K against the grey
  93.60 K and the measured 93.65 K.
- **The column's N₂ pairs** take 0.27 W/m² on Earth against 0.15 to 0.17
  in both line-by-line sources (O₂ 0.134 against 0.096 to 0.11). The
  excess sits in the roto-translational band (0.161 of it). Candidates,
  untested: the column's dry upper troposphere (study 32: relative
  humidity over ice 0.30 at 405 hPa against about 0.56 in RFMIP's mean
  profile, 0.44 as the mean of the profiles' humidity, study 33), which
  hides less of the band under water; HITRAN 2021's trajectory-based
  N₂-N₂ wing (larger beyond 110 cm⁻¹, Bézard & Vinatier 2019) against
  MT_CKD's older one in both sources. *Update (2026-11-25):* study 33
  changed nothing in the water column (the user kept Manabe &
  Wetherald's line and 77 %, decision 1 of study 33), so it closes none
  of this; study 36 reruns the RFMIP comparison with its gases on the
  unchanged column.
- **PR #711's `MINOR_GASES_W_M2`** takes Hogan & Matricardi's 2020
  amounts (1921 ppb, 332 ppb) for CERES's 2005-2015; RFMIP's 2014
  amounts are closer. The difference is under 0.1 W/m² (derived from the
  square-root terms above).
- **`rfmip-benchmark-paper-figures`' README** gives Pincus et al. 2020's
  DOI as 10.1002/2020JD033483; the journal's is 10.1029/2020JD033483.
- **NH₃ and SO₂** are gases of the air with no infrared absorption in the
  column; for SO₂ on Venus this is in #594, for NH₃ nowhere.

## Open questions for the user

1. **Earth's methane and N₂O need a law of life's gases** (system
   engine, with the life of planet PR 2d-4). Write one, or impose
   Earth's pre-industrial amounts on an inhabited, oxygenated air?
   *Recommendation:* a study first (sources, lifetimes and fluxes); no
   imposed value, which would be invented data for other planets. Until
   then, the lines of CH₄ and N₂O act on no generated Earth.
2. **Ship the N₂ and O₂ pairs now**, alone? *Recommendation:* yes, as
   the first PR of #703: sourced, small, no format change, +0.1 to
   +0.2 K on Earth and a real term on thick nitrogen airs. The 0.1 W/m²
   excess over the line-by-line sources gets its own issue (study 33
   left the water column unchanged, so there is nothing to recheck
   after it).
3. **Replace Titan's grey stand-in** by the N₂-N₂, N₂-CH₄ and CH₄-CH₄
   pairs, accepting 92.30 K against 93.65 ± 0.25 K? *Recommendation:*
   yes, with the test widened to what is missing and named (N₂-H₂,
   methane's lines, the haze), each a follow-up; it retires two
   calibrations and ends the saturation law that moved seed 182's
   planet d by 10 K. If the user prefers the 0.25 K window, keep the
   grey depth as a calibrated residual on top of the pairs (it would
   need a refit on Titan's 93.65 K).
4. **CH₄ lines now, N₂O later?** *Recommendation:* CH₄ lines with the
   pairs' PR or just after (Titan's lines, methane airs), N₂O when a law
   supplies it; one format change of `opacity.bin` for both if they come
   close together.
5. **Tolerance of the RFMIP and Collins tests.** *Recommendation:* 10 %
   of the line-by-line value, written as a `Calibration:` that names
   RRTMGP's 8 % and 12 % on the same profiles; the user decides.
6. **Methane's near infrared** in `shortwave.bin`, to replace part of
   `CH4_NEAR_IR_HALF_BAR`? *Recommendation:* a separate issue after
   #655; Byrne & Goldblatt 2014 is its reference.

## Decisions (user)

Decided on 2026-11-25, all the recommendations of the open questions:

1. **Earth's methane and N₂O** get a study of their own first (a law of
   the gases life makes). No imposed value.
2. **The N₂ and O₂ pairs ship first, alone**, as the first pull request
   of #703.
3. **Titan's grey stand-in is replaced by the pairs**, accepting 92.30 K
   against 93.65 ± 0.25 K: the test is widened and the missing terms are
   named (N₂-H₂ pairs, methane's lines, the haze's infrared).
   `CH4_OPACITY` and `CH4_SATURATION_BAR` go.
4. **Methane's lines now, N₂O's later.** Ozone's longwave (#704, study
   34) joins the lines work, so `opacity.bin` is rebuilt once.
   *Changed on 2026-11-27:* N₂O's lines joined the same rebuild, after
   the N₂O probe below showed methane's excess was N₂O's overlap.
5. **Line-by-line test tolerance:** no worse than RRTMGP against the
   same line-by-line references, gas by gas, on RFMIP's pre-industrial to
   present-day step: methane −8.2 % (0.563 against 0.613 W/m²), N₂O
   −11.8 % (0.180 against 0.204), tagged `Source:` (Pincus et al. 2016
   and 2020, RFMIP data). *Amended on 2026-11-27* for the RFMIP field's
   absolute clear sky only (study 40's decision): its tolerance is a
   calibration of what the test's inputs leave unknown, since RRTMGP's
   0.033 W/m² there is closer than the five line-by-line codes agree
   (1.35 W/m² apart).
6. **Methane's near infrared** in `shortwave.bin` is a separate issue
   after #655.

The main session files the six follow-up issues. Pull request order:
33, 35, 34 (ozone's shortwave, with #705), then 36.

**The CKDMIP check behind decision 5.** Before fixing the tolerance, the
two CKDMIP papers were read for a published forcing error of a
k-distribution that would apply directly:

- Hogan & Matricardi 2020 (GMD, full PDF, SHA-256 `52ba5db9…86b1`,
  its evaluation of RRTMG): RRTMG "captures the radiative forcings
  accurately", but the forcing of reducing CH₄ to 350 ppb "is underestimated by around a
  factor of 2" (fixed in RRTMGP, "not shown"); its shortwave forcing by
  CO₂ and CH₄ is underestimated by 25 % to 45 %. No longwave figure per
  gas.
- Hogan & Matricardi 2022 (ecCKD, JAMES 14, e2022MS003033, Reading copy,
  `d05867e0…8844`): the longwave forcing errors appear only in their
  Fig. 6; the text says the 32-term models capture the forcing
  "accurately" for CO₂ over a factor of 12 and CH₄ over a factor of 10,
  and that the 16-term model overestimates N₂O's shortwave forcing by
  about a factor of two.

Neither gives a longwave forcing error per gas usable as a tolerance for
the column, so the RRTMGP figures on RFMIP were chosen.

## Implementation outline

Three PRs, in the order of the brief (33, 34, 35, then 36, then #705).
Each rebases on #711 (its `EARTH_MEASURED_AIR`, `MINOR_GASES_W_M2` and
CERES test) and on study 33's branch (comments and documentation only:
the water column does not change).

1. **The pairs** (`feat/climate-longwave-gases`).
   - Data: `tools/opacity-table --continua` bins the five CIA files into
     `crates/science/data/pairs-cia.tsv` (one row per pair and 20 cm⁻¹
     cell, columns at the files' temperatures), its inputs hashed in
     `fetch.sh` and `OPACITY.md`.
   - Law: `spectrum.rs` generalizes `CO2_CIA` to a list of pairs
     (`k n_a n_b dz`, linear in temperature between columns, clamped at
     the ends), in both `reference` and the fast path. Each table entry
     `Source:` its file.
   - Titan: `methane::depth` and its two calibrations go (Q3); the
     anti-greenhouse stays.
   - Tests (tier 1): Earth's clear-sky change from the pairs in a band
     around the two line-by-line sources (to decide, Q2); a column of N₂
     and O₂ only against Höpfner et al.'s 2.8 + 2.8 W/m² as a
     plausibility band; Titan's settled surface (Q3); the fast path
     against the reference.
   - `ENGINE_VERSION` of `system` 3 → 4 (every nitrogen air's climate
     moves); `world` unchanged; no `FORMAT` change (no stored input
     changes).
   - Docs: `radiative-transfer.md` absorbers list, `methane.rs`
     departure removed, `planet-atmospheres.md`'s calibration section of
     `CH4_OPACITY` closed, `longwave-absorbers.md` updated.
2. **Methane's lines** (and N₂O's if Q4 says so): `fetch.sh` ids 32-35
   (21-25); `opacity-table` sets for CH₄ by air (and by itself); a new
   magic for `opacity.bin`; `ktable.rs` `SETS`; `fast_level` and
   `radiate` take a third gas `Depths`, held only on its bins; tests
   (tier 1 or 2): RFMIP 808 → 1831 ppb, 0.613 W/m²; Collins case 3a-1a,
   3.63 W/m² with N₂O. `ENGINE_VERSION` bump.
3. **Earth's methane and N₂O** (system engine), after a study (Q1). Then
   PR #711's test carries them and `MINOR_GASES_W_M2` keeps only the
   halocarbons.

What this needs from the others: nothing from study 33, which kept the
water column as it is (its RFMIP comparison of the mean OLR, done with
H₂O and CO₂ only, is to be rerun here with CH₄, N₂O and the pairs on the
unchanged column); study 34's ozone is
independent in the spectrum, but its O₂ shortwave and this study's O₂
pairs share the O₂ amount of the reference Earth's air, which waits on
life; #705 refits the clouds after both.

## After the implementation

The first pull request of the outline (the pairs, branch
`feat/climate-longwave-gases`, issue #703) landed what the outline says,
with these measured results and departures:

- **Data.** `opacity-table --continua` writes `pairs-cia.tsv` (N₂–N₂,
  O₂–O₂, O₂–N₂, N₂–CH₄, CH₄–CH₄; 344 cells of 20 cm⁻¹ up to 5000 cm⁻¹,
  every 10 K from 70 to 400 K, 131 kB). The five files were downloaded
  again on 2026-11-26 with the same SHA-256, and the Rust binning gives
  the study's probe table to the last digit. HITRAN states a citation
  policy and no licence; only cell means are committed.
- **Law.** One list of pairs (CO₂–CO₂ first) in the fast path and the
  reference, `k n_a n_b dz/d ln p`, interpolated linearly in
  temperature and held at the grid's ends; the air above the column's
  top takes half the top level's rate, as for the lines. The shortwave
  table keeps the CO₂ pairs only, so the cloud albedo does not move.
- **Titan.** `CH4_OPACITY` and `CH4_SATURATION_BAR` are gone. The
  sourced column settles at 92.296 K (93.60 K with the grey stand-in;
  measured 93.65 ± 0.25 K); the tier-1 test allows 1.4 K under the
  measurement (`Calibration:`, the measured gap, for N₂–H₂ #720,
  methane's lines and the haze). Titan on its measured air in the climate
  solver: 93.86 to 92.64 K; the reference Titan: 94.24 to 92.97 K.
- **Earth.** The clear column at 288 K and 280 ppm loses 0.408 W/m² to
  its N₂ and O₂ pairs (study: 0.406); the CERES test reads 274.22 W/m²
  (274.63 before) in a window of 271.83 to 286.08 W/m², the N₂ and O₂
  terms out of `MINOR_GASES_W_M2`. The test of the pairs holds them
  between the line-by-line sources' 0.246 W/m² and their 0.28 W/m² plus
  #718's excess (0.15 W/m², a calibration). N₂ and O₂ alone lose
  6.375 W/m² against Höpfner et al.'s 5.6, inside the 26 % their two
  codes differ by on N₂. The reference Earth's thermostat holds 288 K
  with 4.071e-3 bar of CO₂ (4.206e-3 before); Earth's measured air is
  288.18 K at 280 ppm (288.02 K before).
- **Refit by its method:** `SNOWBALL_WARM_BAR` 10.1 to 9.80 bar (`d⊕`
  0.1458 to 0.1408 bar; Earth's chance 0.0140).
- **A methane Earth** loses most of its methane greenhouse: its outer
  edge moves in from 1.4351 AU (1.4365 before #746 split the CO₂
  pseudo-adiabat at its triple point) to 1.2534 AU, and the orbit of the
  tier-3 test of a climate with no fixed point (#729) moves from 1.44 to
  1.264 AU (the cycling orbits now run from 1.261 to 1.267 AU; 1.268
  converges frozen). Past the edge the collapse crawled on a flat gap
  and hit its iteration cap, so the stored climate depended on the
  collapse step; #747 raised the cap to 300 and flags a capped collapse
  as not converged, and the full, half, quarter and plain steps now
  agree within 0.11 K at 1.268 AU. Merged in #748.
- **The nitrogen sweep and the solver** (study 38,
  [38-nitrogen-phases-audit](38-nitrogen-phases-audit)). The pairs made
  the thin N₂ air absorb (6 % on the frost to 16 % on the liquid under
  `σ T⁴`: 0.9432 and 0.8417 of it), and the tier-3
  sweep across N₂'s triple point first failed with two jumps. Study 38
  found the frost and the liquid both stable over 0.005918 to 0.007041
  Earth fluxes, and the melting frost between them the unstable middle
  branch of an S curve, on which the bracket's Illinois steps (#729)
  stopped. Fixed in this pull request, as the user decided:
  - `settle` keeps a root only where it attracts: a root the bracket
    reached is probed one `ALBEDO_TOLERANCE_K` colder in radiative
    equilibrium, and the push must fall from there to the root (the
    condition the bracket asks of its ends); a root the plain step
    reached with its push falling needs no probe. An unstable root is
    left from its cold side, the side #729 stores a jump on. A root the
    plain step returns to after a rejection is kept only outside the
    bracket, and a root found stable is weighed again once the push
    leaves the tolerance (review fixes).
  - It settles only once the albedo's and the emissivity's own
    residuals are within the tolerance, so the stored pair is the
    derived one (it stored 0.6552/0.9582 against 0.6690/0.9197 derived
    on the unstable root).
  - No new number. Earth, Mars, Titan and the Triton-like body settle
    where they did, to the printed digit.
  - The sweep's test compares the jump with the column's own `ε OLR`
    rather than `ε T⁴` (×1.5520 against ×1.5518) and keeps one jump,
    59.361 K (frost) at 0.006252 to 64.503 K (liquid) at 0.006269.
  - A new tier-3 test follows each branch along the light: the frost
    holds up to 0.0070506 and the liquid down to 0.0059258 Earth
    fluxes (study 38's folds were 0.0070411 and 0.0059183), the two
    branches overlap, and every climate converges, on its derived pair
    and attracting. The folds are printed, not asserted: their position
    hangs on `PHASE_BAND`, a numerical smoothing (review).
    A tier-1 test checks the rule on a synthetic S curve.
  - Left for #741 (N₂ condensing in the column) and #742 (N₂–N₂ pairs
    below 70 K).
- **Not changed.** `ENGINE_VERSION` stays 3: `planet::climate` is not
  called by the chain until planet PR 2d-4. `FORMAT` does not change.

### The second pull request: methane's, ozone's and N₂O's lines (2026-11-27)

Branch `feat/climate-methane-ozone-lines` (issue #704). Its first
commit (`89840514`) is study 37's methane law alone. The lines, the N₂O
study below and #705's refits follow; `main` (#741's N₂ condensation,
b6845f95) is merged in, and the bodies are measured after it.

- **Data.** `opacity.bin` and `opacity-halved.bin` rebuilt once with
  eight sets: CH₄ by air and by itself, O₃ by air and N₂O by air added
  (7.68 and 2.40 MB), from HITRAN2024 as served on 2026-11-27: 324 314
  methane, 446 231 ozone and 433 434 N₂O lines read. The four old sets
  come back code for code in the halved table, and in the full one but
  in its last two bins (4960-5000 cm⁻¹), which now take the lines of
  5000-5025 cm⁻¹ the old download lacked. The day's seven-set build
  comes back code for code in the eight-set one, and the scratch build
  of the N₂O probe is the committed table byte for byte. Three water
  pieces of the day's first fetch came back mixed with CO₂ and CO
  records and were fetched again. The table holds HITRAN's ν₄ band
  strengths of methane within 1.3 % at 300 K, 0.1 % at 200-250 K.
- **Column.** Each gas with lines keeps its g-points; the gases
  multiply (random overlap), `LineGas` over CO₂, water, CH₄, O₃ and N₂O.
  Ozone's column (`outgoing_longwave`'s new `ozone` argument) is laid out
  on the U.S. Standard AFGL shape against the pressure (study 34's
  calibration 3, `ozone.md`'s calibration 5); around several stars the
  climate takes their columns weighted by their light. No air holds N₂O
  until its law (#737): only the tests' columns do (`with_n2o`).
- **Methane's excess was N₂O's overlap** (the user's decision of
  2026-11-27: study first, with an N₂O probe). Without N₂O, methane's
  RFMIP step was 0.7479 W/m² against the line-by-line 0.613 (22 % over)
  and its removal from Earth's clear column 2.436 against 1.377 to 2.023
  (20 % over). The fits, read: Etminan et al. 2016 (Table 1, p. 12620,
  `b₃` = −8.2e-6 W m⁻² ppb⁻¹; "for CH4 the effect of N2O overlap is at
  less than the 10% level" over 200-525 ppb) and the IPCC TAR's Table
  6.2 (p. 358, the MHSS98 expressions with the Hansen et al. overlap
  function). On RFMIP's step N₂O takes 6.5 % of methane's (Etminan's
  linear term carried to no N₂O, outside its range) to 13.9 % (TAR);
  on Earth's removal 6.4 % to 11.0 %. A scratch table with N₂O's lines
  (same tool and bins) gave 16.3 % and 18.8 %: methane's step 0.6262
  W/m² (+2.2 %), its Earth removal 1.977 W/m², both inside; N₂O's own
  RFMIP step 0.2117 against 0.204 ± 0.024 (+3.8 %). N₂O's lines went
  into the same rebuild; a tier-3 test holds both steps.
- **Earth's clear column** (CERES test air, 288 K, 280 ppm, 1803 ppb,
  324.2 ppb of N₂O, 300 DU): ozone takes 8.366 W/m² (4.185 to 10:
  inside); N₂O 2.179 W/m² (a probe; 1.5 and 1.88 line by line: 16 %
  over the larger); the CERES test reads 261.24 W/m² against 264.64 to
  273.08 (3.41 under; 274.22 before, when its window held the gases'
  removals as estimates). On RFMIP's 100 profiles the column gives
  263.90 W/m² with all their gases but the halocarbons, against
  LBLRTM's 263.20 with them: the radiation code is right there, the
  single column is dark (its stratosphere at the skin temperature, where
  ozone takes 8.37 W/m² against 7.46 on RFMIP's temperatures). No
  window was widened. Study 40
  ([40-column-stratosphere](40-column-stratosphere), "Decision") then
  found the stratosphere's heat is not the cause, and the user decided:
  no stratosphere change here; the CERES test removed, its 3.41 W/m²
  gap left to track T11 (#757); the column held on RFMIP's field over
  its grey grounds, 262.934 W/m² against the five line-by-line codes'
  263.429 without the halocarbons, within a calibrated 0.700. Over grey
  grounds methane's step is 0.6206 W/m² and N₂O's 0.2094.
- **#705's refits.** The clouds' longwave effect on the air of CERES's
  years (389 ppm, CERES's methane and N₂O, 300 DU) was 29.03 W/m²
  against CERES's 25.7: `CLOUD_EMISSIVITY`, a calibration, is 0.848
  (fit 0.8475, linear; ISCCP's mean depth gave 0.957), 25.71 W/m². The
  emissivity takes the fit rather than the cloud top, which the
  shortwave shares; `CLOUD_ALBEDO`'s method gives the same 0.32233
  (Bond albedo 0.29286). `SNOWBALL_WARM_BAR` 9.80 → 9.85 bar by its own
  method (d⊕ 0.141623 bar; Earth's chance 0.01401).
- **Bodies, `main` after #741 → the branch.** Reference Earth 288 K at
  4.071e-3 → 6.910e-3 bar of CO₂ (Bond albedo 0.3071 → 0.3064). Earth's
  measured air at 280 ppm 288.18 → 289.39 K (290.95 K with the lines
  before the emissivity). Mars 214.131 K and the Triton-like body
  37.975 K unchanged; the reference Titan 92.613 → 92.616 K, the sourced
  column 91.809 → 91.813 K. The methane Earth's outer edge 1.2534 →
  1.2720 AU, its cycling orbit 1.264 → 1.282 AU (`CYCLING_AU`,
  `STEP_ORBITS` 1.265, 1.272, 1.282). Since #749, which keeps the
  climate's air in weights, no methane Earth cycles there: the test of
  that orbit (`a_climate_with_no_fixed_point_stops_on_its_cold_side`)
  and `CYCLING_AU` were deleted; #767 (PR #777) rebuilt the test in
  tier 1 on a constructed climate
  (`settle_tests::a_climate_with_no_fixed_point_stops_on_its_cold_side`:
  it stops in 14 steps on the cold side). N₂'s branches unchanged (frost to
  0.0076953, liquid down to 0.0064470, one jump 0.006565 → 0.006581).
  The outer edges against Kopparapu, the runaway (0.9462 AU) and the
  snowball edge (1.533 AU) do not move.
- **#749's refits** (the climate keeps its air in weights and each law
  converts it to partial pressures, 2026-11-27). The reference Earth
  thaws at 0.200121 bar of CO₂ by weight and freezes at 0.010605 bar
  (d⊕ 0.189516 bar), so `SNOWBALL_WARM_BAR`, a calibration by its own
  method, is 9.85 → 13.2 bar (Earth's chance 0.01401 → 0.01399). The
  methane Earth's outer edge is 1.2720 → 1.3276 AU (its methane, 2.11
  bar by weight, is 35 % of the moles of its air at the edge), and the
  collapse's test inputs follow it: `STEP_ORBITS` 1.265, 1.272, 1.282 →
  1.321, 1.3276, 1.333 AU, each unmoved at half the step (280.0386,
  273.4592 and 235.2849 K). Round a 3300 K star its edge is 1.4147 →
  1.3079 AU and it is bistable only within 0.5 % of it, so
  `COOL_FROZEN` is 1.3298, 1.3581, 1.3864 AU → 1.3030, 1.3050,
  1.3060 AU at 31.39, 32.24 and 32.50 bar by weight (251.8200,
  250.1125 and 248.9588 K under the step rules). These values hold
  after the climate condenses on the air it last solved with rather
  than on the inventory (the branch's review): that moves the methane
  Earth at Titan's orbit (81.45 → 80.38 K) and none of the above.
  Since #767 (PR #777) `STEP_ORBITS` and `COOL_FROZEN` are gone:
  `collapse_step_is_converged` places its orbits at run time from the
  edges it bisects, and prints them. On main 85c92921 it places 1.3210,
  1.3276 and 1.3336 AU round the Sun (the last the first ice-covered
  orbit past the edge, 235.2033 K) and 1.3079, 1.3069 and 1.3059 AU at
  33.64, 32.78 and 32.41 bar round a 3300 K star (247.2523, 247.9740
  and 249.0429 K).
- **Cost.** Tier 1 53.4 → 67.2 s: methane's lines double the columns of
  methane-bearing airs (`titan_has_its_seas` 6.4 → 12.7 s,
  `a_reducing_air_keeps_its_co2_only_when_titan_like` 7.5 → 14.1 s).

## Searched and not found

- A global-mean, line-by-line clear-sky removal of CH₄ and N₂O at
  pre-industrial amounts (only Collins et al.'s summer profile and
  derived values).
- The text of Pincus et al. 2020 (403 from the publisher, NOAA and ESS
  Open Archive; its data were read instead).
- A sourced tolerance for a k-distribution's error on a gas's forcing.
- McKay, Pollack & Courtin 1991's split of Titan's greenhouse among
  N₂-N₂, N₂-CH₄ and N₂-H₂.

## Sources

- Bézard, B., Vinatier, S. 2019, Icarus, doi:10.1016/j.icarus.2019.03.038
  (arXiv:1909.10458, read).
- Byrne, B., Goldblatt, C. 2014, Clim. Past 10, 1779,
  doi:10.5194/cp-10-1779-2014 (read).
- Collins, W. D. et al. 2006, J. Geophys. Res. 111, D14317,
  doi:10.1029/2005JD006713, Tables 2, 8, 9 (read).
- Etminan, M., Myhre, G., Highwood, E. J., Shine, K. P. 2016, Geophys.
  Res. Lett. 43, 12614, doi:10.1002/2016GL071930, §3.2-4, Table 1 and
  Fig. 2 (read in the University of Reading's CentAUR copy, CC BY 4.0).
- Ramaswamy, V. et al. 2001, Radiative forcing of climate change, IPCC
  TAR WG1 chapter 6, Table 6.2 p. 358 and §6.3.5 (read).
- Gulev, S. K. et al. 2021, IPCC AR6 WG1 chapter 2, Table 2.2 p. 302
  (read: CH₄ 1803.1 and N₂O 324.2 ppb in 2011, NOAA).
- Finenko, A. A. et al. 2022, ApJS 258, 33,
  doi:10.3847/1538-4365/ac36d3 (as HITRAN's references give it).
- Fulchignoni, M. et al. 2005, Nature 438, 785 (as `test_points.rs`
  cites it).
- HITRAN CIA 2024, <https://hitran.org/cia/>, downloaded 2026-11-25:
  `N2-N2_2021.cia`
  `f0525f75c667802e8dbbfd7054a0a7e07863d8a4ffdb449fe80666bc658c849d`,
  `O2-O2_2024.cia`
  `0146acfe5c1414b8deaa56be9a63159154479d5804d1615855888a2e1efd4961`,
  `O2-N2_2024.cia`
  `90851fbfae226d7ecda93efc0de16105f72966a532adc7f1bc234cb13833799f`,
  `N2-CH4_2024.cia`
  `7056ee0bc4a38a4a4d2b215b40312ba5be6029dd6098bf1b1c76d5522eb12523`,
  `CH4-CH4_2011.cia` (alternate)
  `12de769200685d2bb7faff7550b6276ee20c9e3d3af4f318d2dc46935d39403a`,
  `N2-air_2018.cia` `13d42dff…4d98`, `O2-air_2024.cia` `737e91ea…77b3`,
  `N2-H2O_2018.cia` `ded770ac…9903` (read, not used), and
  `CIA_References_2024.pdf` (read).
- HITRAN isotopologue metadata, <https://hitran.org/docs/iso-meta/>.
- Hogan, R. J., Matricardi, M. 2020, Geosci. Model Dev. 13, 6501,
  doi:10.5194/gmd-13-6501-2020, Tables 2 and 4 and the evaluation of
  RRTMG (read).
- Hogan, R. J., Matricardi, M. 2022, J. Adv. Model. Earth Syst. 14,
  e2022MS003033, doi:10.1029/2022MS003033 (read).
- Höpfner, M., Milz, M., Buehler, S., Orphal, J., Stiller, G. 2012,
  Geophys. Res. Lett. 39, L10706, doi:10.1029/2012GL051409 (read).
- Karman, T. et al. 2019, Icarus 328, 160,
  doi:10.1016/j.icarus.2019.02.034 (not read).
- Lacis, A. A., Oinas, V. 1991, J. Geophys. Res. 96, 9027.
- Pincus, R., Forster, P. M., Stevens, B. 2016, Geosci. Model Dev. 9,
  3447 (RFMIP; data at `rrtmgp-data` `dd983b15`).
- Pincus, R. et al. 2020, J. Geophys. Res. Atmos. 125, e2020JD033483,
  doi:10.1029/2020JD033483 (data read at
  `rfmip-benchmark-paper-figures` `76f2bff4`; text not reached).
