# Study: what the shortwave column misses in the lower stratosphere, for issue #955

> Written 2026-12-05 for issue #955 (track T11, #757). On RFMIP's
> clear-sky field, the shortwave column's heating falls 4 % under
> LBLRTM's at 10 hPa and 19 % under it at 100 hPa. The issue's main
> candidate was water's and CO₂'s near-infrared absorption. This study
> splits the gap by band and by gas against CKDMIP's line-by-line fluxes
> (Hogan & Matricardi 2020), and answers study 56's open question:
> which total of the upper column's heating, the diffuse light's or the
> beams', lies nearer a line-by-line column. No repository code was
> changed; the probes are uncommitted tests in a detached worktree at
> main `b127b7a6` and scratch scripts (appendix).

## Summary

- **Water and CO₂ are not the cause.** On RFMIP's field the column's
  heating moves with CO₂ and water as LBLRTM's does (§ 2), and on
  CKDMIP's profiles the bands where they absorb lie within 0.004 K/day
  of the line-by-line heating from 10 to 150 hPa (§ 3).
- **The gap is mostly what the column leaves out.** At 9 hPa the column
  (24 beams over the sunlit hemisphere) heats 0.148 K/day under CKDMIP
  (−3.1 %); at 95 hPa 0.091 K/day under it (−17 %), as on RFMIP's field
  (−3.9 % and −19 %). The split (§§ 3-4), K/day at 9 and 95 hPa:
  - **O₂'s bands**, which the column does not hold (the A and B bands,
    1.27 µm): about −0.056 and −0.046;
  - **ozone's Chappuis band**, the column's 2.5 % under: about −0.046
    and −0.008;
  - **the light past 5 µm**, which the column's bands do not reach
    (0.457 % of the Sun's light): about −0.025 and −0.010 (beam only);
  - **CH₄'s bands** (3.3, 2.3 and 1.66 µm), which the column's shortwave
    does not hold: about −0.022 and −0.023;
  - **CO₂'s 4.3 µm band**, the column's 5 % under: about −0.009 at
    9 hPa, none at 95 hPa;
  - ozone's ultraviolet, +0.011 at 9 hPa.
- **The beams' total lies nearer the line-by-line column** in every
  band (§ 5). On CKDMIP's clear skies the air absorbs 0.1778 of the
  hemisphere's light line by line, 0.1615 under the column's 24 beams,
  0.1616 under its four Gauss-Legendre beams and 0.1595 under its
  diffuse light. CKDMIP's reference is a direct beam with a two-stream
  diffuse part, so the comparison settles the light at the top, not
  the two-stream layers' own error.
- **What follows** (§ 6, the user's decision of 2026-12-05): one pull
  request adds O₂ and CH₄ to the shortwave table; the light past 5 µm
  and the Chappuis band get an issue each.

## 1. The references

**RFMIP** (Pincus et al. 2016): the 100 present-day sites lit at their
own zenith angles, LBLRTM-12-8's global means of `sw-lbl-models.nc`
(Pincus et al. 2020). The file holds broadband fluxes only, of 9
realizations and 18 experiments, no spectral split. Its experiments
change one gas at a time (CO₂ from 0.5 to 8 times present-day,
pre-industrial CH₄, N₂O and ozone, +4 K at constant relative humidity).

**CKDMIP** (Hogan & Matricardi 2020; the technical guide; Hogan's
erratum of 2026-11-30): LBLRTM's spectra of nine gases on 50
Evaluation-1 profiles, and their fluxes in 13 bands
(`ckdmip_evaluation1_sw_fluxes_present.h5`), at five cosines of the
Sun's zenith angle, 0.1, 0.3, 0.5, 0.7 and 0.9. Their set-up:

- a direct beam plus a two-stream diffuse calculation (Zdunkowski et
  al. 1980 coefficients, Meador & Weaver 1980 layer solutions), no
  Earth curvature, a Lambertian surface of albedo 0.15;
- the Sun of Coddington et al. (2016), 1361 W/m²; Rayleigh scattering
  after Bucholtz (1995);
- heating `(g₀ / c_p) ΔF_net / Δp`, `c_p` 1004 J/(kg K), as the
  column's tests;
- LBLRTM's gravity 9.78079 m/s² (the equator's), 0.26 % under the
  standard gravity, and mole fractions with respect to dry air
  (erratum, § 3); the layer-mean mole fractions the dataset reports
  are wrong where they vary steeply (erratum, § 2), so the probe reads
  the half-level values LBLRTM was given.

The data of `concentrations`, `sw_spectra` and `sw_fluxes` are "free to
use for any purpose", the publications citing Hogan & Matricardi (2020)
(the dataset's README). The five cosines are midpoints of [0, 1]: the
hemisphere's mean is their mean (§ 5 measures the rule's error).

**The comparison by band.** The column's 240 bands (0.2 to 5 µm, even in
`ln λ`) are put in CKDMIP's bands by their centres; each CKDMIP band is
lit as its own Sun lights it. The heating of each band is compared in
absolute terms: the column's heating per unit of its own light in the
band, times its own share of the light there. The bands then add up to
the broadband gap. The two Suns share the light within 1 % in most
bands, but not in three:

| Band | Column's share | CKDMIP's share |
| --- | --- | --- |
| 3.85-40 µm | 0.00544 (3.85-5 µm only) | 0.00971 (0.00514 to 5 µm, 0.00457 past it) |
| 1.94-2.15 µm | 0.01771 | 0.01652 |
| 0.263-0.345 µm | 0.03648 | 0.03373 |

(The column's bands cover 0.2 to 5 µm, their shares normalised to 1;
CKDMIP's split at 5 µm is from `mean-ssi_nrl2.nc`, its Sun.)

## 2. RFMIP's field: the gap and each gas's change

The heating test on main `b127b7a6` prints the gap of #955 unchanged
(#878 and #954 do not touch the test's column):

| Layer (hPa) | LBLRTM | Column | Gap |
| --- | --- | --- | --- |
| 8.837-10.948 | 2.419 | 2.324 | −3.9 % |
| 49.067-60.180 | 0.440 | 0.392 | −10.9 % |
| 87.725-104.216 | 0.210 | 0.170 | −19.0 % |
| 188.588-214.103 | 0.258 | 0.212 | −17.8 % |

From 49 to 214 hPa the gap stays between 0.040 and 0.048 K/day: the
mark of a well-mixed absorber.

Each gas's change, the column against LBLRTM, K/day
(`study_probe_gases_by_layer`; LBLRTM from `sw-lbl-models.nc`):

| Layer (hPa) | 8×CO₂ − PD, column | LBLRTM | PD − PI CO₂, column | LBLRTM | Water (+4 K at constant RH − +4 K), column | LBLRTM |
| --- | --- | --- | --- | --- | --- | --- |
| 7.132-8.837 | 0.1438 | 0.1428 | 0.0216 | 0.0224 | 0.0130 | 0.0127 |
| 8.837-10.948 | 0.1239 | 0.1232 | 0.0190 | 0.0193 | 0.0123 | 0.0120 |
| 73.066-87.725 | 0.0367 | 0.0330 | 0.0073 | 0.0067 | 0.0105 | 0.0114 |
| 87.725-104.216 | 0.0312 | 0.0272 | 0.0060 | 0.0055 | 0.0108 | 0.0114 |

The column follows LBLRTM within 15 % on CO₂'s change and 8 % on
water's, both of which are small against the gap. LBLRTM's present-day
CH₄ over pre-industrial adds 0.004 to 0.009 K/day at every layer from
2.3 to 214 hPa; the column's shortwave holds no CH₄.

The column's own split on the field (each gas alone, the others off),
K/day at 87.7-104.2 hPa: ozone 0.080, water 0.029, CO₂ 0.067, all
together 0.170 (LBLRTM 0.210).

## 3. The gap by band

The column on CKDMIP's 50 profiles (`study_probe_ckdmip`), lit as
CKDMIP lights them, over a ground of 0.15; the hemisphere's mean of the
five cosines on both sides. Mean over the profiles, layers by their
index (the median mid-pressure given), K/day, line by line / column
less line by line:

| Band | 0.89 hPa | 8.99 hPa | 50.1 hPa | 94.9 hPa | 147.6 hPa |
| --- | --- | --- | --- | --- | --- |
| 3.85-40 µm | 0.360 / −0.057 | 0.215 / −0.040 | 0.053 / −0.024 | 0.035 / −0.019 | 0.032 / −0.020 |
| 3.1-3.8 µm | 0.018 / −0.017 | 0.019 / −0.018 | 0.013 / −0.012 | 0.011 / −0.010 | 0.010 / −0.009 |
| 2.5-3.1 µm | 0.309 / +0.020 | 0.152 / −0.003 | 0.123 / −0.001 | 0.095 / +0.001 | 0.082 / +0.001 |
| 2.15-2.5 µm | 0.003 / −0.003 | 0.007 / −0.007 | 0.009 / −0.008 | 0.009 / −0.009 | 0.009 / −0.009 |
| 1.94-2.15 µm | 0.095 / +0.009 | 0.030 / +0.004 | 0.030 / 0.000 | 0.030 / +0.001 | 0.030 / 0.000 |
| 1.63-1.94 µm | 0.043 / −0.001 | 0.018 / −0.001 | 0.013 / −0.003 | 0.014 / −0.003 | 0.022 / −0.003 |
| 1.24-1.63 µm | 0.070 / −0.009 | 0.042 / −0.006 | 0.027 / −0.005 | 0.028 / −0.006 | 0.041 / −0.007 |
| 0.78-1.24 µm | 0.017 / 0.000 | 0.033 / 0.000 | 0.014 / −0.001 | 0.009 / −0.001 | 0.010 / −0.002 |
| 0.625-0.78 µm | 0.405 / −0.244 | 0.489 / −0.062 | 0.176 / −0.042 | 0.087 / −0.039 | 0.060 / −0.038 |
| 0.44-0.625 µm | 0.491 / −0.005 | 1.317 / −0.030 | 0.409 / −0.013 | 0.145 / −0.006 | 0.068 / −0.004 |
| 0.345-0.44 µm | 0.003 / +0.001 | 0.006 / +0.002 | 0.002 / +0.001 | 0.001 / 0.000 | 0.001 / 0.000 |
| 0.263-0.345 µm | 11.067 / +0.777 | 2.447 / −0.004 | 0.239 / 0.000 | 0.070 / 0.000 | 0.029 / 0.000 |
| 0.2-0.263 µm | 4.763 / −0.287 | 0.078 / +0.015 | 0.000 / 0.000 | 0.000 / 0.000 | 0.000 / 0.000 |
| All | 17.644 / +0.184 | 4.852 / −0.148 | 1.107 / −0.108 | 0.532 / −0.091 | 0.395 / −0.091 |

The gap in per cent: +1.0, −3.1, −9.7, −17.1 and −23.1 % at these
layers; RFMIP's field gives −3.9, −10.9 and −19.0 % at 10, 55 and
96 hPa (§ 2). The profiles differ, the shape is the same.

Reading:

- The bands where water and CO₂ absorb (2.5-3.1 and 1.94-2.15 µm) lie
  within 0.004 K/day from 9 to 148 hPa: the issue's main candidate is
  ruled out.
- Five bands carry the gap: 0.625-0.78 µm (O₂'s A and B bands, and
  Chappuis's tail), 3.85-40 µm, 0.44-0.625 µm (Chappuis), 3.1-3.8 and
  2.15-2.5 µm (CH₄).
- At 0.89 hPa the ultraviolet bands part by +0.78 and −0.29 K/day in
  opposite directions; the stratopause is not this study's question,
  and the RFMIP test holds the layer there within +0.45 %.

## 4. The gap by gas

CKDMIP's spectra of one gas on its median profile (`mmm`, column 0):
the direct beam's heating of that gas alone, its layers' optical depths
summed down, over the hemisphere by 24 midpoints in the cosine, under
CKDMIP's Sun (`gas_direct.py`). It leaves out Rayleigh scattering, the
light the ground sends back and the other gases' overlap: it attributes
the gap, it does not measure it to the last digit. K/day:

| Gas, band | 8.99 hPa | 50.3 hPa | 95.6 hPa | 149 hPa | The column's gap there (§ 3, at 8.99, 50.1, 94.9, 147.6 hPa) |
| --- | --- | --- | --- | --- | --- |
| O₂, 0.625-0.78 µm | 0.046 | 0.035 | 0.037 | 0.037 | −0.062, −0.042, −0.039, −0.038 |
| O₂, 1.24-1.63 µm | 0.0066 | 0.0050 | 0.0052 | 0.0058 | −0.006, −0.005, −0.006, −0.007 |
| CH₄, 3.1-3.8 µm | 0.0130 | 0.0102 | 0.0093 | 0.0084 | −0.018, −0.012, −0.010, −0.009 |
| CH₄, 2.15-2.5 µm | 0.0056 | 0.0075 | 0.0078 | 0.0077 | −0.007, −0.008, −0.009, −0.009 |
| CH₄, 1.63-1.94 µm | 0.0016 | 0.0023 | 0.0025 | 0.0025 | −0.001, −0.003, −0.003, −0.003 |
| CO₂, H₂O, O₃ together, past 5 µm | 0.025 | 0.011 | 0.008 | 0.012 | (in 3.85-40 µm) |
| CO₂, H₂O, O₃ together, 3.85-5 µm | 0.184 | 0.030 | 0.015 | 0.010 | (in 3.85-40 µm) |
| CO₂ alone, 3.85-5 µm | 0.173 | 0.027 | 0.015 | 0.010 | |

Reading:

- **O₂** accounts for the band 0.625-0.78 µm under 50 hPa and for the
  band 1.24-1.63 µm at every depth; at 9 hPa the band's other
  −0.016 K/day is Chappuis's tail. O₂ also absorbs 0.13 K/day at 9 hPa
  in 0.2-0.263 µm (the Herzberg continuum, #945) when alone, but ozone
  takes that light first: the column is +0.015 K/day over CKDMIP there.
- **CH₄** accounts for the bands 3.1-3.8, 2.15-2.5 and 1.63-1.94 µm:
  about 0.022 K/day at every depth, 0.0015 more in 3.85-40 µm.
- **The band 3.85-40 µm**: the column's heating from 3.85 to 5 µm,
  0.175 K/day at 9 hPa (its absolute value in § 3's terms, under its own
  Sun), lies 0.009 under the line-by-line beam's 0.184 (−5 %; −10 % per
  unit of light, the column's Sun giving that band 6 % more), and the
  light past 5 µm heats 0.025 K/day that the column cannot. At 95 hPa
  the beam alone explains about half of the band's −0.019; the rest is
  the light the ground sends back, which this estimate leaves out.
- **Chappuis**: −0.030 K/day in 0.44-0.625 µm at 9 hPa (−2.3 %), and
  about −0.016 in the next band, together about −2.5 %. Its cause
  (the cross-sections, their temperature, the in-band Sun) was not
  looked for.

**The split at 9 hPa**, K/day: O₂ −0.056, Chappuis −0.046, past 5 µm
−0.025, CH₄ −0.022, CO₂'s 4.3 µm −0.009, ultraviolet +0.011: −0.147
against the measured −0.148. At 95 hPa: O₂ −0.046, CH₄ −0.023, past
5 µm about −0.010 (beam only), Chappuis −0.008, the rest small, against
−0.091.

## 5. The total: diffuse light or the beams

The column on CKDMIP's profiles, lit by diffuse light (the albedo's
set-up, `TopLight::Diffuse`), by 24 beams at the midpoints of [0, 1],
by the four Gauss-Legendre beams of study 56 and by the five cosines of
CKDMIP, against CKDMIP's five cosines. The light the air absorbs, share
of the hemisphere's light at the top, mean over the 50 profiles:

| Light | Air |
| --- | --- |
| Line by line, 5 cosines | 0.17776 |
| Column, 5 cosines | 0.16219 |
| Column, 24 beams | 0.16152 |
| Column, 4 Gauss-Legendre beams | 0.16164 |
| Column, diffuse light | 0.15946 |

By band, the diffuse light's heating lies further from the line-by-line
column than the beams' wherever the band is thin: at 8.99 hPa −0.206
against −0.030 K/day in 0.44-0.625 µm, −0.123 against −0.062 in
0.625-0.78 µm, −0.008 against −0.006 in 1.24-1.63 µm. In a thin layer
the exact mean over the hemisphere is `2τ` and the diffuse light's
`1.66τ`: 17 % less. In the ultraviolet's thick bands the two lie
within 0.02 K/day of each other from 4.5 hPa down. Broadband, the diffuse
light heats 8.0 % under the line-by-line column at 8.99 hPa and 20.4 %
under it at 94.9 hPa; the beams 3.1 % and 17.1 %.

**The quadrature.** CKDMIP's five cosines against 24 on the column:
+0.015 K/day at 8.99 hPa (0.3 %), +0.004 at 94.9 hPa (0.8 %), +0.074
at 0.89 hPa (0.4 %).

**What it settles and what not.** The reference lights each cosine by
an exact direct beam and carries the scattered light in two streams, as
the column's beams do: it measures the light at the top (diffuse or
beams), not the two-stream layers' own error, which Hogan & Matricardi
(2020) find small in clear skies. On these clear skies the beams' total
lies 0.0021 of the light nearer the line-by-line column than the
diffuse light's; they lie 0.016 and 0.018 under it, the absorbers of § 4. The
albedo's diffuse light (#851, study 34's exact column through #727)
and option B of study 56 are not changed by this study; whether to
move the heating's total onto the beams is the user's decision, after
the absorbers are in.

## 6. What changes

The user's decision (2026-12-05): one pull request for #955 adds O₂
and CH₄ to the shortwave; the light past 5 µm and the Chappuis band get
an issue each. What the pull request needs:

- **The table's range.** `shortwave.bin` covers 2000 to 14 364 cm⁻¹
  (0.7 to 5 µm). O₂'s A band (762 nm) lies inside, its B band (688 nm)
  and γ band (628 nm) outside: the table's bins must reach about
  0.6 µm, or the B band's share (to be measured) is left out as a
  departure.
- **The lines.** HITRAN2024's O₂ (air-broadened) and CH₄ (air and self,
  the sets `opacity.bin` already holds) on the shortwave's bins.
- **O₂'s collision-induced absorption** (O₂-O₂ and O₂-N₂ at 1.27 and
  1.06 µm and in the visible), which LBLRTM computes (MT_CKD): the
  share it takes of § 4's O₂ heating is to be measured, from HITRAN's
  CIA files.
- **The overlap.** The shortwave lays ozone's, CO₂'s and water's
  g-points at random overlap (eight each, thin gases merged). Two more
  gases at eight points each would multiply the paths by up to 64 in
  the bins they share: a cost to design and measure (the heating takes
  62 ms in release on Earth's column, study 56 § 6).
- **The effect, an estimate.** O₂ and CH₄ add about 0.078 K/day at
  9 hPa; at study 54's damping of about 0.095 K/day per K, Earth's
  0.01 bar would warm about 0.8 K (225.75 K on main, RFMIP 228.49 K).
  Only an air holding O₂ or CH₄ moves; the system engine's version
  moves (26).
- **The table's size.** Three more sets would take `shortwave.bin`
  from 1.8 to about 3.2 MB at the same grid.

## Calibrations

None.

## Searched and not found

- A spectral split of LBLRTM's fluxes on RFMIP's field:
  `sw-lbl-models.nc` and the ESGF files are broadband.
- CKDMIP's fluxes with one gas only: the dataset holds the mixture's
  fluxes and each gas's spectra, not each gas's fluxes; § 4's estimate
  is a direct beam on the spectra.
- The cause of the Chappuis band's −2.5 % (not looked for).

## Sources

- Bucholtz, A. (1995). *Applied Optics* 34, 2765.
  [doi:10.1364/AO.34.002765](https://doi.org/10.1364/AO.34.002765). As
  Hogan & Matricardi (2020) cite it; not read.
- Coddington, O., Lean, J. L., Pilewskie, P., Snow, M., Lindholm, D.
  (2016). *Bulletin of the American Meteorological Society* 97, 1265.
  [doi:10.1175/BAMS-D-14-00265.1](https://doi.org/10.1175/BAMS-D-14-00265.1).
  CKDMIP's Sun, read from `data/mean-ssi_nrl2.nc` of
  [rjhogan/ckdmip](https://github.com/rjhogan/ckdmip) (Apache 2.0).
- Hogan, R. J., Matricardi, M. (2020). *Geoscientific Model
  Development* 13, 6501.
  [doi:10.5194/gmd-13-6501-2020](https://doi.org/10.5194/gmd-13-6501-2020).
  Read: § 3.5 (the shortwave reference), Eqs. (2)-(4).
- Hogan, R. J. (2026). *The CKDMIP database, erratum*, 2026-11-30, on
  the [CKDMIP page](https://confluence.ecmwf.int/display/CKDMIP)
  (`ckdmip_v2.pdf`). Read whole.
- Hogan, R. J. *CKDMIP technical guide* (`ckdmip_documentation.pdf`, on
  the same page). Read: §§ 2.3, 3.1, 3.4.
- CKDMIP's data,
  [aux.ecmwf.int/ecpds/home/ckdmip](https://aux.ecmwf.int/ecpds/home/ckdmip/),
  read 2026-12-05: `sw_fluxes/evaluation1/ckdmip_evaluation1_sw_fluxes_present.h5`,
  `concentrations/ckdmip_evaluation1_concentrations_present.nc`,
  `concentrations/ckdmip_mmm_concentrations.nc` and
  `sw_spectra/mmm/ckdmip_mmm_sw_spectra_{o2_constant,ch4_present,co2_present,h2o_median,o3_median}.h5`.
- Meador, W. E., Weaver, W. R. (1980). *Journal of the Atmospheric
  Sciences* 37, 630. As Hogan & Matricardi (2020) cite it; not read.
- Mlawer, E., Pernak, R. (2019). AER LBLRTM model output prepared for
  CMIP6 RFMIP rad-irf, ESGF, doi:10.22033/ESGF/CMIP6.2528, through
  Pincus et al. (2020)'s global means.
- Pincus, R., Forster, P. M., Stevens, B. (2016). *Geoscientific Model
  Development* 9, 3447.
  [doi:10.5194/gmd-9-3447-2016](https://doi.org/10.5194/gmd-9-3447-2016).
- Pincus, R. et al. (2020). *Journal of Geophysical Research:
  Atmospheres* 125, e2020JD033483.
  [doi:10.1029/2020JD033483](https://doi.org/10.1029/2020JD033483).
  `sw-lbl-models.nc` of `RobertPincus/rfmip-benchmark-paper-figures` at
  `76f2bff4` (SHA-256 as `crates/science/data/RFMIP.md`).
- Zdunkowski, W. G., Welch, R. M., Korb, G. (1980). *Beiträge zur
  Physik der Atmosphäre* 53, 147. As Hogan & Matricardi (2020) cite it;
  not read.
- Study 54 ([54-lower-stratosphere-rfmip](54-lower-stratosphere-rfmip)):
  the gap and the damping rate. Study 56
  ([56-heating-zenith-quadrature](56-heating-zenith-quadrature)): the
  beams, option B. Study 46
  ([46-column-upper-atmosphere](46-column-upper-atmosphere)) § 1: the
  heating test.

LBLRTM's and RRTMGP's RFMIP fluxes are under CC BY-NC-SA 4.0: this page
quotes values read from them, as a paper would, and nothing derived
from them is committed.

## Appendix: the probes

An uncommitted patch on main `b127b7a6`, in
`crates/science/src/radiation/`:

- `ckdmip_probe.rs` (new): `study_probe_ckdmip` reads CKDMIP's 50
  profiles at their half levels (pressure, temperature, water, ozone,
  CO₂; N₂ and O₂ as the column's air), cuts the top piece (0.01 to 1 Pa)
  into eight more levels even in `ln p` as the RFMIP test does, gives
  every level LBLRTM's gravity 9.78079 m/s², and writes the net flux at
  each half level for each CKDMIP band (the column's other bands
  weighted zero), under the five cosines, the diffuse light, the four
  Gauss-Legendre beams and 24 midpoints; `study_probe_ckd_shares`
  prints the column's share of the light in each band. 47 s in release
  on six threads.
- `rfmip_tests.rs`: `net_fluxes` generalised to a temperature, a water,
  a CO₂ and each gas on or off; `study_probe_gases_by_layer` prints § 2.

Scratch scripts (Python, `netCDF4`): `lbl_layers.py` (LBLRTM's heating
and each experiment's change from `sw-lbl-models.nc`), `ckd_bands.py`,
`ckd_export.py` (the profiles for the probe), `ckd_compare.py` and
`ckd_abs.py` (§§ 3 and 5), `gas_direct.py` (§ 4). Run with
`--ignored --nocapture` in release.
