# Study: why the shortwave heated RFMIP's 1 hPa layer 10 % under LBLRTM, for issue #880

> Written 2026-12-04 for issue #880 (track T11, #757). Under the measured
> Sun (TSIS-1, since #877), the column's shortwave heated the 0.956-1.345
> hPa layer of RFMIP's field at 8.248 K/day against LBLRTM's 9.107
> (−9.4 %), and study 46 § 10 estimated the error at about −4 K at 1 hPa
> in Earth's settled equilibrium. This study looks for the cause in the
> reference's set-up (its Sun, its spectral range, its absorbers) and in
> the column. No repository code was changed; the probes are scratch
> scripts and an uncommitted `#[ignore]` test in a detached worktree at
> main `7c7fd3be`.

## Summary

The deficit is an artefact of the test's field, not an error of the
radiation. RFMIP's top level lies at 0.01 Pa and the next at 20 Pa, 3.3
decades apart. The column lays each piece's ozone as the mean of its two
levels' ozone per unit `ln p` times the span: across that one piece it
lays 7.4 times the ozone RFMIP's top layer holds. Above 0.956 hPa the
column holds 1.46 times RFMIP's ozone, which shades the stratopause.
Cutting the top piece into 8 levels even in `ln p`, nothing else
changed, the 1 hPa layer heats at 9.148 K/day (+0.4 % against LBLRTM),
and the mean absolute error over the 29 layers above 200 hPa falls from
0.223 to 0.079 K/day.

The engine's columns are not affected: their levels are even in `ln p`
(20 per decade under an upper profile), where the same rule errs by
about 0.1 % per piece; the albedo's column (3 per decade) errs by 4.9 %
per piece and its top piece takes the rest of the whole column (§ 5). Study 46
§ 10's "about −4 K" hidden in the settled Earth's agreement with RFMIP
does not exist.

## 1. The reference's set-up

Neither `sw-lbl-models.nc`, the ESGF files' attributes (LBLRTM-12-8,
rad-irf, `rsd`, read through OPeNDAP's `.das`), nor Pincus et al. (2020,
§ 3.1: "LBLRTM v12.8 [...] employs the aer v 3.6 line file [...] the MT
CKD continuum") states LBLRTM's Sun, its spectral range or its
ultraviolet absorbers for RFMIP. AER's own k-distribution, built with the
same LBLRTM version, states them (Pincus, Mlawer & Delamere 2019,
§ 3.1.1): "Results below are based on LBLRTM_v12.8, line parameter file
aer_v_3.6 [...] and continuum model MT_CKD_3.2", and "Shortwave
calculations are based on the solar source function of Lean and DeLand
(2012)"; its bands run from 820 to 50 000 cm⁻¹ (Table A2), so to 200 nm,
with O₂ among the absorbers of the 38 000-50 000 cm⁻¹ band.

LBLRTM's source (`AER-RC/LBLRTM`, `src/contnm.f90`, `src/solar.f90`,
`docs/release_notes.txt`, read 2026-12-04):

- O₂'s Herzberg continuum is computed where the interval reaches past
  36 000 cm⁻¹ (`O2HERZ`), and O₂'s far ultraviolet past 56 740 cm⁻¹
  (`O2FUV`).
- Ozone's Hartley and Huggins bands are continuum terms of its own,
  27 370-40 800 cm⁻¹ (`O3HHT0`, `O3HHT1`, `O3HHT2`, quadratic in
  temperature) and 40 800-54 000 cm⁻¹ (`O3HHUV`); their data's source
  was not found in the part read.
- The Sun is a `SOLAR.RAD` file: `ISOLVAR = -1` "assumes Kurucz
  extraterrestrial solar irradiance, which yields a solar constant of
  1368.22 Wm-2", `ISOLVAR = 0` "assumes NRLSSI2 [...] 1360.85 Wm-2"
  (NRLSSI2 added in v12.7, March 2017).

Which of the two RFMIP's run took is not stated anywhere read. The
weighted top downward flux, 334.647 W/m² against the sites' 335.189
(study 46 § 1), is 0.16 % short, the share a spectrum scaled to the
total irradiance loses outside 820-50 000 cm⁻¹, which either Sun would.

## 2. The Sun

The column's Sun on these sites is the table's (`star_bands` at 5772 K,
[M/H] 0), which since #877 carries TSIS-1 version 2 (Coddington et al.
2021) below 320 nm: band by band over bands 0-34 its share is TSIS-1's
over 200 nm-5 µm times 0.995, the normalisation (200-320 nm: 0.019704
against 0.019810).

The two Suns LBLRTM can take, over RRTMGP's two ultraviolet bands (W/m²
at 1 au; NRLSSI2 as RRTMGP's `solar_source_quiet` in
`rrtmgp-gas-sw-g224.nc`, Kurucz as RRTMG_SW's `sfluxrefo`, Iacono et
al. 2008, in `rrtmg_sw_k_g.f90`; TSIS-1 HSRS v2 binned at 1 nm):

| Band | TSIS-1 | NRLSSI2 | Kurucz |
| --- | --- | --- | --- |
| 200.0-263.2 nm | 2.946 | 2.793 (−5.2 %) | 3.080 (+4.6 %) |
| 263.2-344.8 nm | 46.70 | 45.76 (−2.0 %) | 48.37 (+3.6 %) |

NRLSSI2's annual spectrum for 2008 from LISIRD (`nrl2_ssi_P1Y`) is 3 to
7 % under TSIS-1 in every 10 nm bin from 200 to 300 nm. Either Sun
moves the heating by less than half the deficit, and NRLSSI2 the wrong
way: the Sun is not the cause.

## 3. O₂'s Herzberg continuum

The column has no O₂ absorption in the ultraviolet; LBLRTM has its
Herzberg continuum. A Beer-law probe on RFMIP's 51 sunlit sites (direct
beam at each site's cosine, TSIS-1, the sites' layer ozone with
`ozone.tsv`'s g-points at 233 K, O₂ at 0.2095 with Cheung et al.'s
(1986) 195-241 nm cross-sections at 1 nm, from the MPI-Mainz atlas,
Keller-Rudek et al. 2013) gives what the continuum adds, K/day:

| Layer (hPa) | 0.200-0.384 | 0.636-0.956 | 0.956-1.345 | 1.806-2.348 | 4.646-5.757 | 8.84-10.95 |
| --- | --- | --- | --- | --- | --- | --- |
| O₂ adds | +0.079 | +0.053 | +0.037 | +0.008 | −0.011 | −0.006 |

At 1 hPa it is 0.4 % of LBLRTM's heating, 4 % of the deficit. Below 4
hPa it shades the ozone under it slightly.

## 4. The cause: the ozone laid across RFMIP's top layer

**The two layouts.** RFMIP gives ozone per layer; the field's tool moves
it to the levels (`RFMIP.md`, "Method"), and the column lays each
piece's ozone as `½ (x₁ p₁ + x₂ p₂) Δln p / (m g)` (`ozone_columns` in
`shortwave.rs`, and the test's own `ozone_cm2`), where the layer holds
`x̄ Δp / (m g)`. For a piece spanning `h` in `ln p` the rule lays
`½ (1 + e^h) h / (e^h − 1)` times the air's mass between the levels
(Definition: the trapezoid of `p` against its integral): 1.0011 at
h = 0.115 (20 levels per decade), 1.049 at 0.768 (3 per decade), 3.80
at RFMIP's top piece, 0.01 to 20 Pa (h = 7.6). There the 20 Pa level's
ozone, interpolated from the layers under it (0.88 ppmv on site 0),
is twice the top layer's (0.45 ppmv), which brings the factor to about
7.5. The test's column is its levels' own sum, so `ozone_columns` has
nothing to rescale.

**Measured** (the 51 sunlit sites, weighted by `profile_weight` and the
cosine), the column's ozone over RFMIP's:

| Above (hPa) | 0.200 | 0.384 | 0.636 | 0.956 | 1.345 | 2.348 | 10.95 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Column / RFMIP | 7.40 | 3.05 | 1.88 | 1.46 | 1.27 | 1.11 | 1.01 |
| RFMIP, DU | 0.071 | 0.232 | 0.569 | 1.162 | 2.106 | 5.535 | 56.19 |

In the 0.956-1.345 hPa layer itself the column holds 3.6 % more than
RFMIP (interpolating the layers to the levels and back). At the
Hartley band's peak (1.165e-17 cm² at 255 nm) the 1.16 DU above 1 hPa
are 0.36 of an optical depth vertically, about 0.6 at the sites'
slant; the column's extra 46 % adds about 0.3 at the slant, 26 % less
light at the peak, less in the band's wings.

**The column's radiation is right.** The same Beer-law probe, fed the
column's own inputs (the table's band shares, the levels' ozone laid as
`ozone_columns` lays it, the top piece's remainder), reproduces the
column's ozone heating at 1 hPa band by band within 1.3 % from 214 to
299 nm and in total within 0.8 % (7.389 against 7.445 K/day over bands
0-59); the column's excess at 300-325 nm is the scattered and reflected
light the probe leaves out.

**Settled.** In the test's set-up (uncommitted copy of `net_fluxes`),
`n` levels added inside the top piece, even in `ln p` (`n + 1`
sub-pieces), each level the top level's row at its pressure and the
ozone interpolated linearly in `ln p` between the two levels. The test
committed for #880 interpolates every column of the row in `ln p`
instead (temperatures, water) and prints the same figures at `n` = 8
(9.148 K/day, 0.079 K/day):

| Layer (hPa) | LBLRTM | Column, as tested | `n` = 8 | `n` = 32 |
| --- | --- | --- | --- | --- |
| 0.200-0.384 | 6.456 | 5.911 (−8.4 %) | 6.868 (+6.4 %) | 6.895 (+6.8 %) |
| 0.384-0.636 | 8.198 | 7.275 (−11.3 %) | 8.411 (+2.6 %) | 8.439 (+2.9 %) |
| 0.636-0.956 | 9.104 | 8.132 (−10.7 %) | 9.216 (+1.2 %) | 9.242 (+1.5 %) |
| 0.956-1.345 | 9.107 | 8.248 (−9.4 %) | 9.148 (+0.4 %) | 9.169 (+0.7 %) |
| 1.806-2.348 | 7.215 | 6.742 (−6.6 %) | 7.168 (−0.7 %) | 7.177 (−0.5 %) |
| 4.646-5.757 | 3.673 | 3.549 (−3.4 %) | 3.590 (−2.3 %) | 3.590 (−2.3 %) |
| MAE, 29 layers | | 0.223 | 0.079 | 0.081 |

K/day; the MAE leaves out the top layer above 0.2 hPa, as the test
does. What remains at 1 hPa (+0.4 to +0.7 %) is within the 3.6 % extra
ozone of the layer, the missing Herzberg continuum (−0.4 %) and the two
line-by-line codes' spread (RFM-DISORT 9.058, −0.5 %).

**Study 46 § 1** found the same −9.8 % under TSIS-1 with a probe that
laid "ozone [...] in every layer by its own amount" from the same
level file and stopped at 0.01 Pa: the same layout, the same artefact.

## 5. The engine

`upper_shortwave` (the equilibrium's heating) lays ozone on
`Profile::CLEAR`, 20 levels per decade, to its top; the share above the
top level goes to the top piece as the remainder of the whole column, so
it is above it. The albedo's column (`Profile::SHORTWAVE`, 3 per
decade, to 1 % of the surface pressure) lays 4.9 % too much in each
piece; the top piece takes the rest of the whole column, so the total
is exact and only the share above and below 10 hPa shifts, by about
5 % of the laid ozone, in a column whose heating nothing reads.
Neither column has a piece spanning decades, so
neither has the test's artefact; no engine output changes.

## 6. What changes

- **The heating test** (`rfmip_tests::the_heating_above_200_hpa_follows_line_by_line`):
  its column should lay RFMIP's ozone as RFMIP gives it. Its bounds
  (`HEATING_MAE_K_DAY` 0.6, `STRATOPAUSE_OVER` 0.25,
  `STRATOPAUSE_UNDER` 0.15) were calibrated on the measured departures
  (0.223, −9.4 %); with the field fixed they become about 0.08 and
  +0.5 %. Whether to tighten them is the user's decision.
- **Study 46** § 1 (the −9.8 % "not identified") and § 10 (the "about
  −4 K" in "What remains" and in the options' table), **study 47**
  ("The 10 % left is #880") and `docs/science/radiative-transfer.md`
  (the heating's check, the departure "The model Sun's ultraviolet", the
  calibration of the heating's bounds) state a deficit the radiation
  does not have; each gets a correction pointing here.
- **The settled Earth**: § 10 of study 46 read its 262.24 K (with
  TSIS-1, RFMIP's ozone shape and water) against RFMIP's 262.18 as
  hiding two errors of opposite sign; the shortwave's is gone, so the
  agreement stands with LBLRTM's −0.72 K/day net imbalance alone
  (about −3 K by § 10's estimate).
- **O₂'s Herzberg continuum** is missing from the column (§ 3): 0.4 %
  of the heating at 1 hPa on Earth, more in an air richer in O₂ or
  poorer in ozone. A backlog issue, with #653 (O₂'s shortwave).

## Calibrations

None.

## Searched and not found

- RFMIP's LBLRTM shortwave set-up (Sun, range, absorbers): not in the
  ESGF attributes, the 2020 paper, or the RFMIP pages (the protocol page
  `rfmip.leeds.ac.uk` did not resolve). AER's RRTMGP set-up (§ 1) is the
  nearest statement.
- The source of LBLRTM's Hartley-Huggins coefficients and of `O2HERZ`'s
  data: not in the parts of `contnm.f90` read.

## Sources

- Cheung, A. S.-C., Yoshino, K., Parkinson, W. H., Guberman, S. L.,
  Freeman, D. E. (1986). *Planetary and Space Science* 34, 1007.
  [doi:10.1016/0032-0633(86)90011-5](https://doi.org/10.1016/0032-0633(86)90011-5).
  The data file through the MPI-Mainz atlas
  (`O2_Cheung(1986)_296-300K_195-241nm.txt`); the paper not read.
- Clough, S. A., et al. (2005). *Journal of Quantitative Spectroscopy
  and Radiative Transfer* 91, 233.
  [doi:10.1016/j.jqsrt.2004.05.058](https://doi.org/10.1016/j.jqsrt.2004.05.058).
  Cited for LBLRTM; not read.
- Coddington, O. M., et al. (2016). *Bulletin of the American
  Meteorological Society* 97, 1265.
  [doi:10.1175/BAMS-D-14-00265.1](https://doi.org/10.1175/BAMS-D-14-00265.1).
  NRLSSI2; the 2008 annual spectrum from LISIRD (`nrl2_ssi_P1Y`).
- Coddington, O. M., Richard, E. C., Harber, D., et al. (2021).
  *Geophysical Research Letters* 48, e2020GL091709.
  [doi:10.1029/2020GL091709](https://doi.org/10.1029/2020GL091709).
  TSIS-1 HSRS version 2, `tsis1_hsrs_binned_fs.csv` (SHA-256 as in
  `SPECTRA.md`).
- Iacono, M. J., et al. (2008). *Journal of Geophysical Research:
  Atmospheres* 113, D13103.
  [doi:10.1029/2008JD009944](https://doi.org/10.1029/2008JD009944).
  RRTMG_SW's Kurucz source function (`AER-RC/RRTMG_SW`,
  `src/rrtmg_sw_k_g.f90`, `sfluxrefo` of bands 27 and 28).
- Keller-Rudek, H., Moortgat, G. K., Sander, R., Sörensen, R. (2013).
  *Earth System Science Data* 5, 365.
  [doi:10.5194/essd-5-365-2013](https://doi.org/10.5194/essd-5-365-2013).
  The MPI-Mainz UV/VIS spectral atlas.
- Lean, J. L., DeLand, M. T. (2012). *Journal of Climate* 25, 2555.
  [doi:10.1175/JCLI-D-11-00571.1](https://doi.org/10.1175/JCLI-D-11-00571.1).
  Cited through Pincus et al. (2019); not read.
- LBLRTM source, `github.com/AER-RC/LBLRTM` (`src/contnm.f90`,
  `src/solar.f90`, `docs/release_notes.txt`), read 2026-12-04 in part.
- Pincus, R., Forster, P. M., Stevens, B. (2016). *Geoscientific Model
  Development* 9, 3447.
  [doi:10.5194/gmd-9-3447-2016](https://doi.org/10.5194/gmd-9-3447-2016).
  The field; the input file's layers and levels read through OPeNDAP.
- Pincus, R., Mlawer, E. J., Delamere, J. S. (2019). *Journal of
  Advances in Modeling Earth Systems* 11, 3074.
  [doi:10.1029/2019MS001621](https://doi.org/10.1029/2019MS001621).
  §§ 3.1.1, 3.2 and Table A2 read.
- Pincus, R., et al. (2020). *Journal of Geophysical Research:
  Atmospheres* 125, e2020JD033483.
  [doi:10.1029/2020JD033483](https://doi.org/10.1029/2020JD033483).
  The accepted manuscript (OSTI 1721784), §§ 2-3 read.
- Serdyuchenko, A., Gorshelev, V., Weber, M., Chehade, W., Burrows,
  J. P. (2014). *Atmospheric Measurement Techniques* 7, 625.
  [doi:10.5194/amt-7-625-2014](https://doi.org/10.5194/amt-7-625-2014).
  Through `ozone.tsv`.

LBLRTM's heating values are those the repository already cites
(`LBLRTM_HEATING_K_DAY`, `RFMIP.md`); no file derived from the flux
files (CC BY-NC-SA 4.0) was written.

## Appendix: the probes

- **Ozone above each level** and **in each layer**: RFMIP's input file
  (`ozone`, `pres_level`, `profile_weight`, `solar_zenith_angle`,
  `total_solar_irradiance`, present day) through OPeNDAP's ASCII view,
  against `rfmip-longwave.tsv`'s level ozone laid by the trapezoid plus
  the top level's `x p / (m g)` above it; weighted by `profile_weight`
  times the cosine over the sunlit sites.
- **Beer-law heating**: per site, band (the column's 240 bands, those
  below 1100 nm) and g-point (`ozone.tsv`'s eight, weights 0.3, 0.3, 0.2,
  0.1, 0.06, 0.03, 0.008, 0.002), the direct beam
  `F μ₀ e^{−τ/μ₀}` absorbed in each layer, `g / c_p` with 9.80665 and
  1004 as in the test.
- **The test's set-up**: `net_fluxes` copied with the bands, CO₂ and
  water switchable and the top piece cut into `n` levels; per band
  heating with every other band's share set to zero.
