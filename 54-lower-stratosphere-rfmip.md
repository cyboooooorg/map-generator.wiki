# Study: why Earth's lower stratosphere was 7 to 11 K cold, for issue #909

> Written 2026-12-04 for issue #909 (track T11, #757). Earth's
> radiative-convective equilibrium, settled, gave 205.51 K at 0.1 bar
> and 220.50 K at 0.01 bar, 11.2 and 7.4 K under the U.S. Standard
> Atmosphere (216.7 and 227.9 K). This study compares the settled loop
> with RFMIP's weighted global-mean profile, then measures the 10 hPa
> budget term by term against LBLRTM, as study 46 § 10 did at 1 hPa. No
> repository code was changed; the probes are scratch scripts and
> uncommitted `#[ignore]` tests in a detached worktree at main
> `cb3ce889` (appendix).

## Summary

At 0.1 bar there is no departure: the U.S. Standard Atmosphere is a
45° N profile, and RFMIP's 100 present-day sites, weighted by
`profile_weight`, give 205.59 K, 0.07 K over the settled 205.52 K.

At 0.01 bar the departure is real: RFMIP gives 228.49 K, 8.0 K over the
settled 220.50 K. Settled again with one change at a time, it splits
into:

- **ozone's shape, +4.0 K**: the column lays the U.S. Standard's ozone
  (`afglus`, 45° N) scaled to 300 DU, 5.94 ppmv at 10.27 hPa, against
  RFMIP's global 7.69 ppmv there; RFMIP's weighted global shape at the same
  300 DU (RFMIP's own column is 294.6 DU) settles 0.01 bar at 224.47 K.
  This is #878's cause, of the other sign at 1 hPa;
- **diffuse light, +1.7 K**: the sunlight integrated over the sunlit
  hemisphere (24 beam cosines) instead of diffuse light settles 0.01 bar
  1.70 K warmer on RFMIP's ozone shape (1.61 K on `afglus`'s), where
  study 46 § 10 found it right within 0.09 K at 1 hPa (#954);
- **about −2.3 K left**, which two estimates close: the code's
  shortwave heats RFMIP's 8.8-10.9 hPa layer 4 % under LBLRTM (2.324
  against 2.419 K/day, about −1.0 K; #955), and LBLRTM's net on RFMIP's
  observed temperatures is −0.145 K/day at 9.84 hPa (about −1.5 K: the
  observed layer lies over its radiative equilibrium).

The cloud screen, issue #909's other candidate, is not a cause: the
mean of a clear and an overcast column, weighted by the cover, settles
within 0.03 K of the single column at both levels.

## 1. RFMIP's global mean at 0.1 and 0.01 bar

**Method.** As study 46 § 10: each of RFMIP's 100 sites
(`rfmip-longwave.tsv`, the input file's present-day levels; Pincus et
al. 2016) interpolated linearly in `ln p`, then weighted by its
`profile_weight`. The method gives back study 46's 262.18 K at 1 hPa.

| Pressure | Settled loop (main) | U.S. Standard | RFMIP, mean of T | RFMIP, (mean of T⁴)^¼ |
| --- | --- | --- | --- | --- |
| 1 hPa | 264.47 K | 270.6 K | 262.18 K | 262.89 K |
| 0.01 bar | 220.50 K | 227.9 K | 228.49 K | 229.00 K |
| 0.1 bar | 205.52 K | 216.7 K | 205.59 K | 206.47 K |
| 0.0915 bar (cold point) | 205.47 K | | 205.31 K | |

The sites spread from 189.4 to 230.4 K at 0.1 bar. A single global-mean
column could also be read against the emission-weighted mean
((mean of T⁴)^¼), 0.5 to 0.9 K warmer; the conclusions hold either way.
The code's tests keep the mean of T, as at 1 hPa. (The issue's 205.51 K
is the page's rounding of the same settled value; the probe prints
205.52 K.)

RFMIP's weighted ozone is 7.70 ppmv at 10 hPa and 0.56 ppmv at 100 hPa;
its weighted column 294.6 DU (183.9 to 467.1 DU over the sites).

## 2. The budget at 10 hPa

The settled Earth of `rce_tests` (the skin column's heating, then
`solve_rce_with` from each last profile until a pass takes no step:
7, 4, 1, 0 iterations), level 40 at 10.27 hPa (118.5 Pa of air). Heating
rates `g ΔF / (c_p Δp)`, `c_p` 1004 J kg⁻¹ K⁻¹, as study 46 § 10. The
infrared split switches one gas's lines off in the sweep.

| K/day at 10.27 hPa | `afglus` shape (220.09 K) | RFMIP shape, 300 DU (224.08 K) | LBLRTM, RFMIP global mean, 9.84 hPa (228.67 K) |
| --- | --- | --- | --- |
| Ozone, ppmv | 5.94 | 7.74 | 7.79 (the input file's layer; 7.69 at 10.27 hPa, interpolated as § 1) |
| Shortwave | +1.766 | +2.147 | +2.419 |
| Of which without ozone | +0.176 | +0.178 | |
| Longwave | −1.765 | −2.146 | −2.564 |
| CO₂ (all less without) | −1.310 | −1.537 | |
| H₂O | −0.334 | −0.367 | |
| O₃ | −0.155 | −0.286 | |
| Net | +0.001 | +0.001 | −0.145 |
| Longwave under a clear sky, same temperatures | −1.691 | −2.044 | |

LBLRTM's shortwave is `sw-lbl-models.nc` (Pincus et al. 2020), already
a global mean; its longwave the weighted `rld` and `rlu` of the rad-irf
experiment (ESGF). The other line-by-line and reference codes of
`sw-lbl-models.nc` (GFDL-GRTCODE, GFDL-RFM-DISORT, HadGEM3-GC31-LL)
give 2.43 to 2.50 K/day in the same layer.

Reading:

- With the ozone matched, the column still heats 0.27 K/day under
  LBLRTM. On RFMIP's own field the code is 0.095 K/day (4 %) under
  (`rfmip_tests::the_heating_above_200_hpa_follows_line_by_line`, the
  8.837-10.948 hPa layer). The rest is the Earth column's set-up: § 3
  finds it in the diffuse light.
- From the `afglus` to the RFMIP shape the level warms 3.99 K for
  0.381 K/day more sunlight: the settled column's damping is about
  0.095 K/day per K at 10 hPa (a relaxation time of about 10 days). The
  estimates of the summary divide by it.
- The cloud screen adds 0.07 to 0.10 K/day of cooling at 10 hPa: small,
  and § 3's variants settle it.

## 3. Each cause, settled again

| Variant (from the committed set-up) | 0.2 bar | 0.1 bar | 0.05 bar | 0.02 bar | 0.01 bar | 1 hPa |
| --- | --- | --- | --- | --- | --- | --- |
| Committed | 208.54 | 205.52 | 207.06 | 212.59 | 220.50 | 264.47 |
| Heating recomputed on each pass's profile | 208.04 | 204.76 | 206.35 | 212.01 | 220.04 | 264.72 |
| Clear column (cover 0, IR and sunlight) | 210.47 | 208.11 | 209.12 | 213.54 | 220.87 | 264.43 |
| Overcast column (cover 1) | 207.62 | 204.29 | 206.12 | 212.18 | 220.37 | 264.50 |
| Mean of the two, weights 0.318 and 0.682 | 208.53 | 205.51 | 207.08 | 212.61 | 220.53 | 264.48 |
| Cloud screen removed from the infrared only | 210.83 | 208.98 | 210.38 | 215.04 | 222.28 | 264.88 |
| Hemisphere beam, `afglus` shape | 209.01 | 206.35 | 208.32 | 214.22 | 222.11 | 264.73 |
| RFMIP's weighted ozone shape, 300 DU | 206.59 | 203.28 | 206.93 | 215.97 | 224.47 | 262.58 |
| The same, heating recomputed each pass | 206.04 | 202.49 | 206.22 | 215.48 | 224.08 | 262.82 |
| RFMIP's shape and the hemisphere beam | 206.96 | 204.03 | 208.10 | 217.64 | 226.17 | 262.83 |
| RFMIP, mean of T | | 205.59 | | | 228.49 | 262.18 |

The hemisphere beam is `2 ∫ μ F(μ) dμ` over 24 cosines at the midpoints
of [0, 1], as study 46 § 10; the clear and overcast columns override the
cover in both the infrared screen and the sunlight's reflection.

Reading:

- **The cloud screen.** The single column under the mean cover and the
  mean of the clear and overcast columns differ by 0.01 to 0.03 K from
  0.2 bar to 1 hPa: the global-mean column is not cold for being one
  column. Taking the screen out of the infrared alone warms 0.1 bar by
  3.5 K, but that is not a candidate: Earth has clouds.
- **Ozone's shape** lifts 0.02 to 0.01 bar by 3.4 to 4.0 K and cools
  0.1 bar by 2.2 K and 1 hPa by 1.9 K: `afglus` holds more ozone low in
  the stratosphere and at 1 hPa than the tropics-weighted global mean,
  less at 10 hPa.
- **Diffuse light** costs 1.6 to 1.7 K at 0.01 bar, 0.75 to 0.83 K at
  0.1 bar, and is right at 1 hPa (+0.25 K). Diffuse light enters at one
  slant; at 10 hPa, under more of the Hartley band's depth than at
  1 hPa, the slant's error shades the layer.
- **With both**, 0.01 bar is 2.3 K under RFMIP, 0.1 bar 1.6 K under,
  1 hPa 0.65 K over.

## 4. What changes

- **The page and the test.** `docs/science/radiative-transfer.md`
  compares the lower stratosphere with RFMIP's global mean, not the
  U.S. Standard; `rce_tests` asserts 0.1 bar against RFMIP's 205.59 K.
  0.01 bar stays a documented departure (8.0 K), its causes named.
- **#878** (ozone's global-mean shape) gains +4.0 K at 0.01 bar,
  −2.2 K at 0.1 bar and −1.9 K at 1 hPa.
- **#954**: the upper column's sunlight as diffuse light
  against the sunlit hemisphere's beams. 24 cosines cost 24 shortwave
  sweeps; a quadrature of a few angles needs its own study (its error
  against the 24, at 1, 10 and 100 hPa, for Earth and the other
  references).
- **#955**: the code's shortwave 4 to 19 % under LBLRTM from 5 to
  100 hPa on RFMIP's field, a study first (by band).
- **The test's window.** `LOWER_STRATOSPHERE_WINDOW_K` = 3.5 K holds
  0.1 bar on both loops with #878: the test's (heating fixed on the
  skin column, 203.28 K) and `system`'s (heating recomputed each pass,
  202.49 K, 3.10 K under RFMIP's 205.59 K).

## Calibrations

None.

## Searched and not found

- The damping rate of § 2 is the probes', not a published value; the
  −1.0 and −1.5 K of the summary are estimates by it, not settled
  variants.
- No variant changes the code's shortwave toward LBLRTM's 4 % at
  10 hPa on RFMIP's field: its cause was not looked for (#955).

(Corrected 2026-12-04, in review: RFMIP's ozone at the column's
10.27 hPa is 7.69 ppmv, interpolated as § 1; the 7.79 quoted first was
the input file's 9.84 hPa layer. No conclusion changes.)

## Sources

- Anderson, G. P., Clough, S. A., Kneizys, F. X., Chetwynd, J. H.,
  Shettle, E. P. (1986). *AFGL atmospheric constituent profiles
  (0–120 km)*, AFGL-TR-86-0110 (`afglus.dat`, as in study 40).
- LBLRTM-12-8, RFMIP rad-irf clear-sky longwave fluxes `rld` and `rlu`,
  experiment 0, ESGF (esgf-node.ornl.gov, CMIP6.RFMIP.AER.LBLRTM-12-8,
  v20190514), read through OPeNDAP; derived numbers only, the files'
  licence (CC BY-NC-SA 4.0) keeping them out of the repository.
- Pincus, R., Forster, P. M., Stevens, B. (2016). *Geoscientific Model
  Development* 9, 3447.
  [doi:10.5194/gmd-9-3447-2016](https://doi.org/10.5194/gmd-9-3447-2016).
  The input file (UColorado-RFMIP-1-2, v20190401) through the
  repository's `rfmip-longwave.tsv`: weights, temperatures, ozone.
- Pincus, R., et al. (2020). *Journal of Geophysical Research:
  Atmospheres* 125, e2020JD033483.
  [doi:10.1029/2020JD033483](https://doi.org/10.1029/2020JD033483).
  `sw-lbl-models.nc` of `RobertPincus/rfmip-benchmark-paper-figures`,
  experiment 0 (PD); the paper not read for this study.
- Study 46 ([46-column-upper-atmosphere](46-column-upper-atmosphere)),
  §§ 7 and 10: the method at 1 hPa and the variants this study repeats.
- Study 52 ([52-shortwave-stratopause-rfmip](52-shortwave-stratopause-rfmip)):
  the RFMIP heating test's top piece.

## Appendix: the probes

An uncommitted patch on main `cb3ce889` (336 lines):

- `column_sweep.rs`: switches for one gas's lines and the smooth part
  (as study 46 § 10), and the water at a level;
- `column.rs`: an override of the cloudy sky's cover;
- `ozone.rs`: the ozone's rows read from a file (RFMIP's weighted
  mixing ratio at `afglus`'s 42 pressures, made from
  `rfmip-longwave.tsv`, interpolated in `ln p` per site and weighted);
- `albedo.rs`: `upper_shortwave`'s light as the hemisphere's 24 beams;
- `rce_tests.rs`: `study_probe_budget` (the 10 hPa budget) and
  `study_probe_variants` (§ 3's settled variants), run in release with
  `--ignored --test-threads 1`.
