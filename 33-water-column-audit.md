# Study: Earth's water column against what one column needs, audit for issue #654

> Written 2026-11-25 for issue #654 (branch `fix/climate-water-column`,
> track #602, one of the radiation studies 33 to 36 that follow study 32,
> issue #680). The radiation column's Earth case holds 1.67 to 1.735 cm
> of precipitable water (77 % surface relative humidity falling as in
> Manabe & Wetherald 1967, over 288 K), against 2.45 to 2.53 cm
> observed. This study asks what the observed column is, by dataset and
> definition, what the humidity profile should be, and what a change
> would do to Earth. No code was written beyond scratch probes. The
> reader's article is `docs/science/radiative-transfer.md`,
> sub-section *How much water one column holds*.
>
> Updated 2026-11-25 after study 35: the absorption window this study
> planned against (48 to 54 W/m²) is retired. It rested on Kim &
> Ramanathan's rounded "about 50" for water, and no line-by-line
> H₂O + CO₂-only reference exists. Study 35 built the RFMIP data
> (`crates/science/data/rfmip-profiles.tsv`) and sensitivity tests
> instead; the measurements below stay as history, the plans are
> corrected where they cite the window.

## Purpose and method

Five questions, from the brief:

1. **The observed column**: Earth's global mean precipitable water by
   dataset and definition (NVAP, NVAP-M, reanalyses, microwave over the
   oceans, clear against all skies), with its spread; which of the
   issue's two references (2.45-2.53 cm in its title, Kim & Ramanathan's
   3.0 ± 0.3 cm in its body) is right for which definition.
2. **The humidity profile**: Manabe & Wetherald's, the observed ones,
   the water's scale height; which reproduces the observed column at
   288 K, and how it holds at other temperatures (Held & Soden 2006).
3. **Where the profile is set** in the code and which callers would move.
4. **Effect on Earth**: shortwave water absorption, the longwave
   greenhouse, the Bond albedo and the 285.82 K of study 32.
5. **Interaction** with studies 34, 35, 36 and the cloud refit (#705).

The project's rule applies: no value from memory; nothing fitted on the
code's output. The code's output appears here as a diagnostic: scratch
tests on `main` (1e122416) ran the column and the shortwave with a
hook on the humidity, and the app's radiation on the RFMIP profiles;
they were removed before the commit. "Derived" marks a number computed
here from read values; "measured" a scratch run of the app's code.

What "reached" means here, per source:

- **Read, full text**: Manabe & Wetherald 1967 (the scan GFDL hosts,
  `sm6701.pdf`, read by optical character recognition); Kim &
  Ramanathan 2008 (the copy the shortwave study downloaded); Held &
  Soden 2006 (UCAR copy); Trent et al. 2024 (ACP, open); Forsythe,
  Vonder Haar & Cronk 2014 (NVAP-M slides).
- **Read, data**: the RFMIP profiles (Pincus et al. 2016; the file study
  32 downloaded and hashed: 100 sites of ERA-Interim 2014, their
  weights, solar zenith angles and solar constants); the AFGL profiles
  (Anderson et al. 1986, libRadtran's files, as in study 32).
- **Abstract only**: Trenberth & Smith 2005 (through Crossref; the
  journal page refused scripts).
- **As quoted**: Sohn & Bennartz 2008 and Falk et al. 2022 (by Trent et
  al. 2024); Telegadas & London 1954, Murgatroyd 1960, Mastenbrook 1963
  and Houghton 1963 (by Manabe & Wetherald).
- **Not reached**: Trenberth, Fasullo & Smith 2005 (author copy gone,
  404), Held & Soden 2000 (GFDL copy 404), the absolute global means of
  ERA5 and MERRA-2 in an open text.

## Diagnosis

The 1.73 cm and the 2.45-2.53 cm are not the same quantity. The
observed number is the **mean of a field**: the water of every column,
averaged over the globe. The model's number is the water of **one
column at the mean surface temperature**. Saturation is exponential in
temperature, so the mean of the field is larger than the water of its
mean state. On RFMIP's 100 profiles the mean water is 2.47 cm, the mean
temperature with the mean relative humidity holds 2.00 cm. What a
single column must hold depends on what it must reproduce: the field's
mean outgoing longwave needs about 1.76 cm, the field's absorbed
sunlight about 2.4 cm. The model's column holds the longwave's value.

## Findings

### 1. The observed column, and which reference is right

| Data | Period | Global mean, all skies | Source |
| --- | --- | --- | --- |
| NVAP (heritage) | 1988-2001 | 24.5 mm | Forsythe et al. 2014, slides 2 and 18 |
| NVAP-M Climate | 1988-2009 | 25.3 mm | Forsythe et al. 2014, slides 6 and 18 |
| ERA-40 | 1979-2001 analyses | 24.9 mm (derived) | Trenberth & Smith 2005, abstract |
| ERA-Interim (RFMIP, weighted) | 2014 | 24.6 mm (derived) | Pincus et al. 2016 profiles |

- **ERA-40.** Trenberth & Smith 2005 give the vapour's mass,
  1.27 × 10¹⁶ kg: over 5.10 × 10¹⁴ m², 24.9 kg/m² (derived). Its share of
  the surface pressure runs from 2.33 hPa (December) to 2.62 hPa (July).
- **RFMIP.** The weighted mean of the profiles' water, from their mole
  fractions and level pressures: 24.57 mm (numpy), 2.468 cm (the app's
  layer mean); their weighted mean surface temperature is 288.52 K. By
  latitude: 4.1 mm (90-60° S), 13.9 (60-30° S), 32.4 (30-0° S), 38.5
  (0-30° N), 18.0 (30-60° N), 8.3 (60-90° N).
- **Spread.** The GEWEX water vapour assessment (Trent et al. 2024, 28
  records): the microwave-based records lie between −2.8 % and +4.3 % of
  the ensemble mean; the infrared and near-infrared records, clear-sky,
  are the driest; MPIC OMI, daytime only, +9.2 %.
- **Clear against all skies.** Clear-sky retrievals miss the moister
  air of cloudy scenes: about 10 % (Sohn & Bennartz 2008), −0.9 kg/m²
  on average from ERA5 (Falk et al. 2022), both as Trent et al. 2024
  (§5) summarise them. A clear-sky global mean is about 0.1 to 0.25 cm
  under the all-sky one (derived).
- **Kim & Ramanathan's 3.0 ± 0.3 cm.** Table 2's caption: "Uncertainties
  in annual mean fluxes and aerosol forcing ... due to estimated errors
  in input parameters"; its rows perturb one standard case (AOD 0.18 ±
  0.02, SSA 0.95 ± 0.03, PW 3.0 ± 0.3, ozone 300 ± 30, albedo 0.15 ±
  0.02, cloud fraction 0.5); "the test was conducted for clear-sky
  case". The global runs read "NVAP-Next Generation total column water
  vapor data sets from 2000 to 2001" (§[22]), as fields in time and
  place, and print no global mean. **The issue's title is right (2.45
  to 2.53 cm, all skies); its body's 3.0 cm is a sensitivity input**,
  as the issue's own comment of the PR 2b-2 study already says.
- **Not found**: the absolute global means of ERA5 and MERRA-2 in an
  open text (Trent et al. 2024 give relative differences; Wan et al.
  2024, HESS, give anomalies and trends; Parracho et al. 2018 give
  MERRA-2 minus ERA-Interim, +0.35 kg/m² in DJF and +0.56 in JJA,
  1995-2010, global means of the difference). Microwave
  ocean-only means were not read.

### 2. One column against the field

Measured on the 100 RFMIP profiles with the app's code (H₂O and CO₂,
the shortwave over a ground of 0.122 with the app's single diffuse
geometry; the longwave at RFMIP's 397.5 ppm, the ground at the air's
temperature, as in study 32):

| Column | Water | Clear-sky OLR | Absorbed sunlight, clear |
| --- | --- | --- | --- |
| Each profile radiated, mean by area | 2.47 cm | 274.95 W/m² | 49.45 W/m² |
| Each profile, mean by the sunlight it receives | 2.75 cm | | 52.19 W/m² |
| Mean temperature and mean vapour on `p/p_s` | 2.43-2.46 cm | 268.91 | 52.50 |
| The same, vapour × 0.8 | 1.95-1.96 cm | 272.99 | 49.46 |
| The same, vapour × 0.6 | 1.47 cm | 277.78 | |
| Mean temperature and mean relative humidity | 2.00-2.02 cm | 272.12 | 49.83 |
| Manabe & Wetherald's line on the mean temperature | 1.94 cm (numpy) | | |

The sunlight a profile receives is RFMIP's solar constant times the
cosine of its zenith angle (335.19 W/m² on average). Interpolated:

- **Longwave.** The mean-vapour column gives the profiles' mean OLR,
  274.95 W/m², at about 1.76 cm. OLR is convex in the vapour and
  weighted by area: the dry subtropics send out the most (study 32's
  6.1 W/m², here 6.0 at the air's temperature).
- **Shortwave.** It gives the profiles' sunlight-weighted absorption,
  52.19 W/m², at about 2.38 cm. Absorption is concave in the water
  (across the profiles about `40.65 × PW^0.289` W/m², a fit to the
  measured pairs), which lowers the field mean by 3.05 W/m² by area; but
  sunlight is weighted to the wet tropics, which gives back 2.74.

**No single humidity carries both.** The app's column, 1.672 cm
converged (1.712 on the climate's 20 levels per decade, 1.735 on the
shortwave's grid), is the longwave's. On the shortwave it lacks about
0.65 cm.

The field's 52.19 W/m² also checks the optics independently of any
humidity choice: Kim & Ramanathan's water, about 50 of 341.8 W/m², plus
CO₂'s 1.0 to 1.6 is 50.8 to 51.4 W/m² at 340.25 (the reference page's
window, 48 to 54, retired by study 35): the app's optics on the
observed field are 0.8 to 1.4 W/m² above it, with a black-body Sun
(study 35 changes that).

### 3. The humidity profile

- **Manabe & Wetherald 1967, read.** "The following linear function is
  chosen to represent the vertical distribution of relative humidity",
  `h = h* (Q − 0.02)/(1 − 0.02)`, "where `h*` is the relative humidity at
  the earth's surface, equal to 0.77, `Q = p/p*`": **their eq. (2)**. The
  line is drawn through observed hemispheric means: Telegadas & London
  (1954) in the upper troposphere, Murgatroyd (1960) in the lower,
  Mastenbrook (1963) in the stratosphere (their Fig. 3). Below Q = 0.02
  "Eq. (2) gives negative value of h"; the mixing ratio is floored at
  3 × 10⁻⁶ g/g (their eq. 3), "the stratosphere is very dry" (Mastenbrook
  1963; Houghton 1963). Their lapse rate is a critical 6.5 K/km; their
  `e_s(T)` is "the saturation vapor pressure of water vapor", with no
  word on ice. They print no precipitable water.
- **Observed mean relative humidity** (RFMIP, weighted, on `p/p_s`,
  over liquid at or above 273.16 K and over ice below, Murphy & Koop
  2005's eqs. 10 and 7; the weighted mean of each profile's relative
  humidity, derived):

  | `p/p_s` | 1.00 | 0.95 | 0.90 | 0.85 | 0.80 | 0.75 | 0.70 | 0.60 | 0.50 | 0.40 | 0.30 | 0.25 | 0.20 | 0.15 |
  | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
  | RFMIP mean | 0.750 | 0.788 | 0.769 | 0.724 | 0.609 | 0.520 | 0.480 | 0.429 | 0.444 | 0.439 | 0.480 | 0.446 | 0.373 | 0.354 |
  | Manabe & Wetherald | 0.770 | 0.731 | 0.691 | 0.652 | 0.613 | 0.574 | 0.534 | 0.456 | 0.377 | 0.299 | 0.220 | 0.181 | 0.141 | 0.102 |

  Manabe & Wetherald's line is close below 0.8 of the surface pressure,
  slightly moister between 0.6 and 0.75, and much drier above 0.5 (the
  observed mean has no fall in the free troposphere, and the secondary
  upper peak Kluft et al. 2019 note).
- **In water, the profile hardly matters.** On RFMIP's mean temperature,
  the line holds 1.94 cm, the observed humidity 2.00 cm (numpy). On the
  app's own moist adiabat at 288 K, the observed humidity holds 1.744 cm
  (20 per decade) against the line's 1.712: +0.03 cm (measured).
- **The temperature matters more.** The app's moist adiabat from 288 K
  is 280.8 K at 0.89 of the surface pressure, 275.6 K at 0.79, 253.6 K
  at 0.50; RFMIP's mean is 282.4 K at 0.90, 275.8 K at 0.75 and 257.9 K
  at 0.50. The mean of warm tropical and cold polar columns is warmer
  aloft than one moist adiabat from the mean surface (the same
  convexity). Between RFMIP's mean state (2.00 cm) and the app's column
  (1.71 cm), 0.03 cm is the humidity, about 0.26 cm the temperature
  (derived from the two rows above).
- **Scale height of the vapour** (the column's water over its surface
  vapour density, derived): AFGL tropical 2.21 km, mid-latitude summer
  2.13, sub-arctic summer 2.33, U.S. Standard 2.44 (1.44 cm over
  288.2 K), mid-latitude winter 2.47, sub-arctic winter 3.51; RFMIP
  2.19 km weighted (median 2.11); the app's column 1.69 to 1.73 km. The
  usual "about 2 km" was found only in observatory notes, not in a
  climatology, and is not cited.
- **In the longwave, the profile matters a lot.** With the observed
  humidity on the app's column at 288 K the clear-sky OLR falls by
  3.25 W/m², the all-sky by 3.23 (measured), for 0.03 cm more water:
  the vapour aloft. Study 32 found the line's dry upper troposphere is
  what lets a single column carry the field's mean OLR; this study's
  RFMIP runs confirm it from the other side (finding 2).

### 4. Other temperatures

Fixed relative humidity is the robust behaviour of models as they warm:
"climate models tend to maintain a fixed tropospheric relative humidity
as they warm", and the global column water of the AR4 models rises at
7.5 % per kelvin (Held & Soden 2006, §2 and Fig. 2a); the saturation
pressure itself rises about 7 % per kelvin in the lower troposphere
(their eq. 1). The app's column, Manabe & Wetherald's line on the moist
adiabat (measured, 20 per decade):

| Surface | 270 K | 280 K | 288 K | 295 K | 300 K |
| --- | --- | --- | --- | --- | --- |
| Water | 0.351 cm | 0.878 | 1.712 | 2.954 | 4.318 |
| Clear-sky absorption | 29.66 W/m² | 39.14 | 48.41 | 56.07 | 62.45 |

8.3 % per kelvin from 280 to 288 K, 7.8 % from 288 to 295 K (derived),
near Held & Soden's 7.5 %. The convexity of finding 2 was measured on
today's Earth only: how the effective water of one column departs from
a field's mean in another climate has no source.

### 5. Where the profile lives and what reads it

- **One place.** `crates/science/src/radiation/column.rs`:
  `relative_humidity` (the line) and `HUMIDITY_FLOOR_SHARE` (0.02),
  applied inside `with_column` to every non-saturated, sub-critical
  column (`falling`), up to the cold trap. The surface value is the
  vapour the caller passes: `surface::surface_vapour` (77 %,
  `surface::RELATIVE_HUMIDITY`, `crates/science/src/surface/cover.rs`).
  `levels` (the shortwave's column) and `outgoing_longwave` share the
  builder, so the shortwave and the longwave always see the same water.
- **Callers.** `balance::surface_temperature` (`Profile::CLIMATE`),
  `balance::moist_plateau` (saturated profiles, not affected),
  `albedo::shortwave_budget` (`Profile::SHORTWAVE`); in `system`,
  `planet/climate/body.rs` (`derived_albedo`, through
  `shortwave_budget`), `carbon.rs` (the thermostat, `Profile::CLIMATE`),
  `wet.rs` (`Profile::CLIMATE` and `SATURATED`), `settle.rs`.
- **What the climate reads of the shortwave.** Only the Bond albedo:
  `ShortwaveBudget::absorbed_by_air` feeds no engine (it is read only by
  tests). So the shortwave's share of the water reaches Earth's
  temperature only through the light the air keeps from the ground and
  from space, which is small (finding 6).
- **Clouds.** `cloud_cover` reads the surface vapour only: a change of
  the profile aloft does not move the cover; a change of the 77 % does.
- **Legacy** has the same line (`legacy-final`,
  `crates/mapgen/src/planet/column.rs`, l. 370-378): the port is
  faithful.

### 6. Effect on Earth

Measured with scratch hooks (Earth's dry air of the tests, 400 ppm,
skin 214.505 K from CERES's 240.1 W/m², ground 0.122, `CLOUD_ALBEDO`
0.276 and the cover law; at 288 K):

| Column | Water (climate grid / shortwave grid) | Clear absorption | Clear albedo | Bond albedo | Clear OLR | All-sky OLR |
| --- | --- | --- | --- | --- | --- | --- |
| Manabe & Wetherald (today) | 1.712 / 1.735 cm | 48.41 W/m² | 0.1701 | 0.2931 | 273.14 | 240.80 |
| RFMIP's mean humidity profile | 1.744 / 1.814 | 48.85 | 0.1699 | 0.2921 | 269.89 | 237.57 |
| Today's vapour × 1.15 | 1.969 / 1.997 | 50.29 | 0.1694 | 0.2920 | 270.69 | 239.34 |
| × 1.30 | 2.227 / 2.258 | 52.00 | 0.1687 | 0.2910 | 268.42 | 238.00 |
| × 1.45 | 2.485 / 2.520 | 53.56 | 0.1681 | 0.2901 | 266.29 | 236.76 |

The settled temperature, estimated (not run: the reference Earth of PR
2d-4 is solved in `system`, with its own ground and ice) from the net
flux at 285.82 K, `ΔN = Δ(absorbed) − Δ(all-sky OLR)`, divided by a
slope: the probes' own `dN/dT` (3.05 to 3.31 W/m²/K, the cover's
albedo feedback included, the ground fixed) or study 32's 2.0 W/m²/K
(OLR alone):

| Change | ΔN at 285.82 K | Temperature |
| --- | --- | --- |
| RFMIP's humidity profile | +3.01 W/m² | +1.0 to +1.5 K |
| Vapour × 1.15 (about the mean state's 2.0 cm) | +1.74 | +0.5 to +0.9 K |
| Vapour × 1.30 | +3.32 | +1.0 to +1.7 K |
| Vapour × 1.45 (the observed 2.5 cm) | +4.79 | +1.5 to +2.4 K |
| Shortwave alone at 2.38 cm (Bond −0.0025, interpolated) | +0.85 | +0.3 to +0.4 K |

- **The Bond albedo barely moves**: −0.0030 from 1.735 to 2.52 cm. The
  water's absorption mostly takes light the ground would have absorbed
  (Kim & Ramanathan's Table 2: ±0.3 cm moves the top of the atmosphere
  by 0.2 W/m², the surface by 1.3). Study 32's Bond albedo gap, 0.304 to
  0.306 against 0.2915 to 0.293, is **not** the water: at most a quarter
  of it, and only by moistening the shortwave to 2.5 cm.
- **The temperature moves through the longwave**, and in the wrong
  way: moistening the whole column to 2.5 cm darkens the clear-sky OLR
  by 6.85 W/m² at 288 K, to about 267.8 W/m² against study 32's
  like-for-like window (275.5 to 282.9, widened 272.1 to 286.3; study
  32's column on Earth's measured air and 280 ppm gives 274.63). The
  2.0 cm of the mean state already falls under it. Warming Earth by
  moistening the column would hide the missing ozone and methane in the
  water, which study 32's decision 1 rejects.

## Ranked causes of the 1.73 against 2.45-2.53 cm

| Cause | Water | Source | Tag |
| --- | --- | --- | --- |
| Mean of the field against the field's mean state (Clausius–Clapeyron convexity) | −0.47 cm | RFMIP, derived | `Source:` (data) |
| One moist adiabat from 288 K against the mean temperature profile | about −0.26 cm | RFMIP, measured | `Source:` (data) |
| Manabe & Wetherald's line against the observed mean humidity | −0.03 to −0.06 cm | RFMIP; Manabe & Wetherald 1967 | `Source:` |
| Grid (shortwave's 3 per decade against converged) | +0.06 cm | measured | `Definition:` |

## Summary

| Item | Value | Tag | Source |
| --- | --- | --- | --- |
| Observed global mean water, all skies | 2.45 to 2.53 cm (2.46 to 2.49 from reanalyses, derived) | `Source:` | Forsythe et al. 2014; Trenberth & Smith 2005; Pincus et al. 2016 |
| Clear-sky bias of the water | about −10 %, −0.9 kg/m² | `Source:` (as quoted) | Sohn & Bennartz 2008; Falk et al. 2022; Trent et al. 2024 |
| Kim & Ramanathan's 3.0 ± 0.3 cm | a sensitivity input, not a mean | `Source:` | Kim & Ramanathan 2008, Table 2, §[22] |
| Humidity line | `RH_s (Q − 0.02)/0.98`, eq. 2 | `Source:` | Manabe & Wetherald 1967 |
| Surface relative humidity | 0.77, from observed hemispheric means | `Source:` | Manabe & Wetherald 1967; Dai 2006 (75-80 % over oceans) |
| Stratospheric floor | 3 × 10⁻⁶ g/g (the app uses its cold trap) | `Source:` | Manabe & Wetherald 1967, eq. 3 |
| Water of one column for the mean OLR | about 1.76 cm | measured on data | RFMIP + the app's code |
| Water of one column for the absorbed sunlight | about 2.38 cm | measured on data | RFMIP + the app's code |
| The app's optics on the observed field | 52.19 W/m² clear-sky absorption | measured on data | RFMIP + the app's code |
| Column water against warming | 7.5 %/K (models); the app 7.8 to 8.3 %/K | `Source:`; derived | Held & Soden 2006 |
| Vapour scale height | 2.1 to 2.5 km (AFGL, sub-arctic winter 3.51), 2.2 (RFMIP); the app 1.7 | derived | Anderson et al. 1986; Pincus et al. 2016 |

## New calibrations

None adopted, none proposed. The recommended outcome changes no value.
If the user chose a shortwave-only water (open question 2), its factor
would be a `Calibration:` fitted on the RFMIP profiles' sunlight-weighted
absorption (finding 2), since no source gives a single column's
effective water; searched and not found: a published effective
precipitable water for a one-column shortwave model.

## Contradictions found

- **Issue #654's body**: "Kim & Ramanathan 2008 take 3.0 ± 0.3 cm, the
  satellite global mean they used (NVAP-NG)". Table 2 is a sensitivity
  case; the global runs read NVAP-NG fields (finding 1). The issue's
  comment of the PR 2b-2 study and its renamed title already corrected
  it.
- **Issue #654's framing**: "With about 55 % of the observed water, the
  climate would solve an Earth that is too dry". It compares a field's
  mean with one column's water (diagnosis).
- **Pull request #711** (`fix/climate-column-olr`) changes the citation
  of the line from Manabe & Wetherald's "eq. 2" to "eq. 3" after Kluft
  et al. 2019. The paper, now read, numbers the line (2) and the
  stratospheric floor (3). Study 32's page says the same ("Both now
  cite eq. 3"). This branch keeps eq. 2: when it rebases on #711 the
  conflict in `radiative-transfer.md` and `column.rs` resolves to eq. 2.
- `radiative-transfer.md` said the 0.77 came "from their model": it is
  their reading of observed hemispheric means (fixed on this branch).
- `column.rs` (`HUMIDITY_FLOOR_SHARE`), `surface/cover.rs`
  (`RELATIVE_HUMIDITY`) and `planet-atmospheres.md` (its text and its
  Sources entry) said the paper is not open, or read it only through
  konrad and climlab: it is, as GFDL's scan. All four are fixed on this
  branch (comments only, after the user's decisions).
- `CLOUD_ALBEDO`'s doc comment (`albedo.rs`) listed "Earth's column at
  77 % holds 1.735 cm of water against the 2.45 to 2.53 observed" among
  what the fit absorbs. What it absorbs of the water is about 0.0025 of
  Bond albedo, the shortwave's share (finding 6, interpolated between
  measured runs). Fixed on this branch.
- `radiative-transfer.md` said a field average of a concave function
  lies below its value at the mean water, "no source read for its
  size": measured here, and offset by the sunlight's weighting (fixed
  on this branch).

## Decisions (open, with recommendations)

1. **Keep Manabe & Wetherald's line and the 77 %** for the one column
   that carries both halves. Recommended: it carries the field's mean
   OLR (the half that sets the temperature) and costs the shortwave
   0.0025 of Bond albedo.
2. **A separate, wetter water for the shortwave** (about 2.4 cm on
   Earth). Not recommended now: two waters for one column break "one
   code path per value", need a calibration, and move Earth by only
   +0.3 to +0.4 K. Reconsider if a later study needs the air's
   absorption itself (a stratosphere heated by the star, `absorbed_by_air`
   read by an engine).
3. **Close #654** with this branch's documentation pull request, the
   issue's question answered ("should the profile reproduce the
   observed column": no, the observed column is a field's mean).
   Recommended.
4. **A tier-1 test of the shortwave on the observed field**, replacing
   the scaled saturated column of `earths_clear_sky_air_absorbs_what_satellites_see`:
   RFMIP's 100 profiles (water, temperature, pressure, weights, zenith
   angles; a small data file with its SHA-256 and a generator in
   `tools/`), sunlight-weighted. Built by study 35 as
   `rfmip-profiles.tsv` plus sensitivity tests against LBLRTM, with no
   window; the total absorption test waits for #715, after ozone and
   O₂ are in (#653).
5. **The longwave twin** (study 32's RFMIP comparison as a tier-1 test)
   belongs to studies 32 and 36, not here.

## Decisions (user)

Decided by the user on 2026-11-25, all as recommended:

1. Manabe & Wetherald's line (eq. 2) and the 77 % stay, for the one
   column that carries both the longwave and the shortwave.
2. No separate shortwave water.
3. This branch's documentation pull request closes #654.
4. A backlog issue for the RFMIP shortwave test, after study 35 (filed by
   the main session).
5. "Eq. 3" goes back to "eq. 2" in pull request #711 and in study 32's
   page.

Decided across the radiation studies: #705 refits `CLOUD_ALBEDO` on the
climate's own ground (0.1445); the pull requests land in the order 33,
35, 34, 36.

## Implementation outline (if decisions 1, 3 and 4 are taken)

- **No change to the physics**: `ENGINE_VERSION` and `FORMAT` stay.
- **Comments** (a `docs`-type commit, or with the test): `column.rs`
  (`HUMIDITY_FLOOR_SHARE`: the paper read, eq. 2, the 0.77 from
  observed hemispheric means, the 3 × 10⁻⁶ floor replaced by the cold
  trap); `albedo.rs` (`CLOUD_ALBEDO`: the water's share is 0.0025 of
  Bond albedo, study 33); `albedo_tests.rs` (`NVAP_WATER_CM`: the
  field's mean, not what a column needs; the RFMIP test replaces it).
- **Data** (decision 4, built by study 35 as
  `crates/science/data/rfmip-profiles.tsv`, 51 sunlit profiles): from the
  RFMIP file (the present-day experiment): per site the weight, the
  zenith angle, the solar constant, and per level pressure, temperature
  and water; a generator in `tools/`, the source file's SHA-256 in the
  data's README, as `OPACITY.md` does for the k-tables.
- **Test**, tier 1: no 48 to 54 W/m² window (retired by study 35).
  Study 35's sensitivity tests against LBLRTM stand in (CO₂, water);
  their time is settled by the existing tests (about 4.3 s each in
  tier 1). The probe's 4.8 s figure was a scratch measurement.
- **Rebase** on #711: keep eq. 2 in the two files it touches.

## Interaction with studies 34, 35, 36 and the cloud refit

- **Study 34 (ozone, O₂, aerosols).** Ozone absorbs in the ultraviolet
  and the Chappuis band, O₂ in its A band and at 1.27 µm: little overlap
  with water's near-infrared bands. They lower the clear-sky albedo and
  raise the absorption whatever the water; the water recommended here
  does not move, so their terms add to today's column. Aerosols (4.8
  W/m² of absorption, Kim & Ramanathan) do not depend on it either.
- **Study 35 (stellar spectra).** The measured Sun raises the water's
  absorption at 77 % from 48.41 to 51.06 W/m² (the PR 2b-2 study). The
  field's 52.19 W/m² was measured with the black-body Sun. The measured
  Sun is now in (study 35) and no window is set. The
  effective shortwave water of one column (2.38 cm) may move a little
  with the spectrum; the longwave's does not.
- **Study 36 (CH₄, N₂O, CFCs, CIA).** CH₄ and N₂O absorb at 1250 to
  1350 cm⁻¹, on water's ν₂ band wing and continuum: their effect in a
  column depends on its water, and a drier column gives them a little
  more. The 1.76 cm that carries the mean OLR was found with H₂O and CO₂
  only; study 36 should rerun the RFMIP comparison with its gases.
- **Cloud refit (#705).** Study 33 changes no input of `CLOUD_ALBEDO`'s
  fit, so it adds nothing to the refit's order. If decision 2 were
  taken, it would move the Bond albedo by −0.0025 and must land before
  the refit.

## Searched and not found

- The absolute global mean precipitable water of ERA5 and MERRA-2 in an
  open text (G-VAP 2024, Wan et al. 2024 and Parracho et al. 2018 give
  differences, trends or anomalies only).
- Trenberth, Fasullo & Smith 2005's means (the author copy at NCAR
  returns 404; the journal refuses scripts).
- Held & Soden 2000 (GFDL's copy returns 404).
- Which saturation (liquid or ice) Manabe & Wetherald's relative
  humidity refers to below 0 °C: the paper says "saturation vapor
  pressure of water vapor" and nothing more.
- A published effective water for a one-column shortwave or longwave
  model, or how it departs from a field's mean in another climate.
- A climatological water vapour scale height in a peer-reviewed source.

## Sources

- Anderson, G. P. et al. 1986, AFGL atmospheric constituent profiles
  (0-120 km), AFGL-TR-86-0110 (libRadtran's `afglus.dat`, `afglt.dat`,
  `afglms.dat`, `afglmw.dat`, `afglss.dat`, `afglsw.dat`, as study 32
  downloaded them; water read).
- Falk, U., Schröder, M. et al. 2022, Climate Assessment Report, ESA
  Water Vapour CCI D5.1 v3.1 (as summarised by Trent et al. 2024, §5).
- Forsythe, J. M., Vonder Haar, T. H. & Cronk, H. 2014, Observed global
  and regional variation in Earth's water vapor, NOAA ESRL Global
  Monitoring Annual Conference, slides 2, 6 and 18 (read).
- Held, I. M. & Soden, B. J. 2006, J. Climate 19, 5686,
  doi:10.1175/JCLI3990.1, §2, eq. 1 and Fig. 2a (read, UCAR copy).
- Kim, D. & Ramanathan, V. 2008, J. Geophys. Res. 113, D02203,
  doi:10.1029/2007JD008434, §[22], Table 2 (read).
- Kluft, L. et al. 2019, J. Climate 32, 8111,
  doi:10.1175/JCLI-D-18-0774.1, §2b (as study 32 read it).
- Manabe, S. & Wetherald, R. T. 1967, J. Atmos. Sci. 24, 241,
  doi:10.1175/1520-0469(1967)024<0241:TEOTAW>2.0.CO;2, §2, eqs. 2 and
  3, Fig. 3 (read, GFDL's scan `sm6701.pdf` by optical character
  recognition).
- Murphy, D. M. & Koop, T. 2005, Q. J. R. Meteorol. Soc. 131, 1539,
  doi:10.1256/qj.04.94, eqs. 7 and 10 (the curves of the relative
  humidity diagnostic).
- Parracho, A. C., Bock, O. & Bastin, S. 2018, Atmos. Chem. Phys. 18,
  16213, doi:10.5194/acp-18-16213-2018, Fig. 3 (read).
- Pincus, R., Forster, P. M. & Stevens, B. 2016, Geosci. Model Dev. 9,
  3447, doi:10.5194/gmd-9-3447-2016 (the RFMIP profiles, as study 32
  hashed them).
- Sohn, B.-J. & Bennartz, R. 2008, J. Geophys. Res. 113, D20107,
  doi:10.1029/2008JD010053 (as Trent et al. 2024 quote it).
- Trenberth, K. E. & Smith, L. 2005, J. Climate 18, 864,
  doi:10.1175/JCLI-3299.1 (abstract read).
- Trent, T. et al. 2024, Atmos. Chem. Phys. 24, 9667,
  doi:10.5194/acp-24-9667-2024, §§4-5 (read).
- Wan, N. et al. 2024, Hydrol. Earth Syst. Sci. 28, 2123,
  doi:10.5194/hess-28-2123-2024 (read; no absolute mean).

## Note on study 32's humidity aloft (2026-11-25)

Study 32 gives the RFMIP mean relative humidity over ice as 0.52 at
620 hPa and 0.56 at 390 and 250 hPa; this study's table gives 0.43 to
0.45 there. Both come from the same profiles; they are two different
averages. Recomputed here on the same file (numpy, Murphy & Koop
2005's curves): the weighted **mean of each profile's relative
humidity** is 0.431, 0.442 and 0.476 at 620, 390 and 250 hPa (0.429,
0.441, 0.451 at 0.62, 0.39 and 0.25 of the surface pressure); the
**relative humidity of the mean vapour at the mean temperature** is
0.502, 0.537 and 0.571 (0.509, 0.559 and 0.564 on `p/p_s`). Study 32's
numbers match the second kind on `p/p_s` within 0.01, the humidity of
the mean profile study 32 radiated; this study's table is the first,
the climatological mean humidity.
Averaging on hPa or on `p/p_s`, and liquid or ice above 273.16 K, move
them by under 0.03 at these levels. The humidity of the mean profile is
higher by the same convexity as the water (finding 2): the mean-vapour
column holds 2.43 cm, the mean-humidity column 2.00 cm. Neither figure
is wrong; each states its method now.
