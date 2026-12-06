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
  (−3.9 % and −19 %). The split (§§ 3-4c), K/day at 9 and 95 hPa:
  - **the diffuse light's slant**: the shortwave's two-stream layers take
    the light the ground and the air send back at the diffusivity 1.66,
    CKDMIP's at 2, the exact slant of isotropic light through a thin
    layer: about −0.058 and −0.009 (§ 4c);
  - **O₂'s bands**, which the column does not hold (the A and B bands,
    1.27 µm): about −0.058 and −0.044;
  - **the light past 5 µm**, which the column's bands do not reach
    (0.457 % of the Sun's light): about −0.025 and −0.010 (beam only);
  - **CH₄'s bands** (3.3, 2.3 and 1.66 µm), which the column's shortwave
    does not hold: about −0.021 and −0.021;
  - **ozone's 4.7 and 3.3 µm bands**, which the shortwave's
    cross-sections (0.2 to 1.1 µm) do not reach: about −0.017 and
    −0.001;
  - **CO₂'s 4.3 µm band**, the column's 4 % under: about −0.006 at
    9 hPa, none at 95 hPa;
  - ozone's ultraviolet, +0.025 at 9 hPa once the slant is set aside.
- **Ozone's cross-sections are right.** Ozone alone under the direct beam,
  the column's Chappuis band heats within 1 % of LBLRTM's (§ 4b).
- **The beams' total lies nearer the line-by-line column** in every
  band (§ 5). On CKDMIP's clear skies the air absorbs 0.1778 of the
  hemisphere's light line by line, 0.1615 under the column's 24 beams,
  0.1616 under its four Gauss-Legendre beams and 0.1595 under its
  diffuse light. CKDMIP's reference is a direct beam with a two-stream
  diffuse part, so the comparison settles the light at the top, not
  the two-stream layers' own error.
- **What follows** (§ 6, the user's decisions of 2026-12-05): one pull
  request adds O₂, CH₄ and ozone's lines to the shortwave table; the
  light past 5 µm (#988) and the diffuse light's slant (#989) get an
  issue each.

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
| O₃ alone, 3.85-5 µm | 0.0117 | 0.0023 | 0.0005 | 0.0002 | (in 3.85-40 µm) |
| O₃ alone, 3.1-3.8 µm | 0.0054 | 0.0011 | 0.0002 | 0.0000 | (in 3.1-3.8 µm) |

Reading:

- **O₂** accounts for the band 0.625-0.78 µm under 50 hPa and for the
  band 1.24-1.63 µm at every depth; at 9 hPa the band's other
  −0.016 K/day is Chappuis's tail. O₂ also absorbs 0.13 K/day at 9 hPa
  in 0.2-0.263 µm (the Herzberg continuum, #945) when alone, but ozone
  takes that light first: the column is +0.015 K/day over CKDMIP there.
- **CH₄** accounts for the bands 2.15-2.5 and 1.63-1.94 µm and most of
  3.1-3.8 µm (ozone's 3.3 µm band the rest at 9 hPa): about
  0.021 K/day at every depth, 0.0015 more in 3.85-40 µm.
- **Ozone's near-infrared bands** (4.7 and 3.3 µm) heat 9 hPa by
  0.017 K/day, which the column cannot: its ozone is cross-sections
  from 0.2 to 1.1 µm, and `shortwave.bin` holds no ozone lines.
- **The band 3.85-40 µm** at 9 hPa: ozone's 4.7 µm band −0.012, the
  light past 5 µm −0.025, CO₂'s 4.3 µm band about −0.006 (§ 4b),
  CH₄ −0.0015: −0.045 against the band's −0.040. At 95 hPa the beam
  alone explains about half of the band's −0.019; the rest is the light
  the ground sends back, which this estimate leaves out.
- **Chappuis**: −0.030 K/day in 0.44-0.625 µm at 9 hPa (−2.3 %), and
  about −0.016 in the next band. Not the cross-sections (§ 4b): the
  diffuse light's slant (§ 4c).

### 4b. The column's own gases, under the same light

The column on the median profile (`ckd-median.tsv`, the probe of § 3),
one gas at a time, no Rayleigh scattering, a black ground, 24 beams: the
set-up of the line-by-line estimate above, so that the two compare per
unit of light. K/day, line by line / column (column less line by line,
%):

| Gas, band | 9 hPa | 95 hPa |
| --- | --- | --- |
| H₂O, 2.5-3.1 µm | 0.0254 / 0.0268 (+5 %) | 0.0233 / 0.0232 (−1 %) |
| H₂O, 1.24-1.63 µm | 0.0239 / 0.0252 (+6 %) | 0.0147 / 0.0152 (+4 %) |
| CO₂, 3.85-5 µm | 0.1725 / 0.1662 (−4 %) | 0.0148 / 0.0147 (−1 %) |
| CO₂, 2.5-3.1 µm | 0.1253 / 0.1180 (−6 %) | 0.0766 / 0.0765 (0 %) |
| CO₂, 1.94-2.15 µm | 0.0296 / 0.0319 (+7 %) | 0.0291 / 0.0279 (−4 %) |
| O₃, 0.44-0.625 µm | 1.2908 / 1.2931 (0 %) | 0.0530 / 0.0537 (+1 %) |
| O₃, 0.625-0.78 µm | 0.4433 / 0.4443 (0 %) | 0.0187 / 0.0188 (+1 %) |
| O₃, 0.263-0.345 µm | 2.5102 / 2.3387 (−7 %) | 0.0240 / 0.0230 (−4 %) |
| O₃, 3.85-5 µm | 0.0117 / 0 | 0.0005 / 0 |
| O₃, 3.1-3.8 µm | 0.0054 / 0 | 0.0002 / 0 |

The k-distributions of water and CO₂ hold their bands within 7 %;
ozone's visible cross-sections within 1 %. The Hartley-Huggins band's
−7 % per unit of light is offset by the column's Sun, which gives that
band 8 % more light (§ 1). This is also the yardstick of the new gases'
tests: no worse than the existing ones'.

### 4c. The diffuse light's slant

The shortwave's two-stream layers (`spectrum::DIFFUSIVITY`, 1.66,
Elsasser's, shared with the longwave) take diffuse light at one slant.
The exact mean slant of isotropic light through a thin layer is 2
(study 56 § 1: `2 E₃(τ) ≈ 1 − 2τ`); CKDMIP's two-stream coefficients
(Zdunkowski et al. 1980) give `γ₁ = 2` for a pure absorber. The light
the ground and the Rayleigh scattering send up crosses the stratosphere
diffuse, mostly in thin bands. The probe of § 3 run again with the
factor 2 (shortwave and probe only, nothing committed), 24 beams, K/day:

| Band | 9 hPa, 1.66 | 9 hPa, 2 | 95 hPa, 1.66 | 95 hPa, 2 |
| --- | --- | --- | --- | --- |
| 0.44-0.625 µm | −0.030 | +0.003 | −0.006 | −0.002 |
| 0.625-0.78 µm | −0.062 | −0.052 | −0.039 | −0.038 |
| 1.24-1.63 µm | −0.006 | −0.006 | −0.006 | −0.006 |
| All | −0.148 (−3.1 %) | −0.091 (−1.9 %) | −0.091 (−17.1 %) | −0.082 (−15.4 %) |

The slant makes about 0.058 K/day of the gap at 9 hPa, 0.009 at 95 hPa.
Which slant the shortwave should take (it also sets the albedo, the
cloud's calibration and the upper heating's total, option B) is #989's
study.

**The split at 9 hPa**, K/day: the slant −0.058; then, with the slant
at 2 (−0.091): O₂ −0.058 (the bands 0.625-0.78 and 1.24-1.63 µm), the
light past 5 µm and CO₂'s 4.3 µm band together about −0.026, CH₄
−0.021, ozone's near infrared −0.017, the ultraviolet +0.025, the rest
+0.007: −0.090 against −0.091. At 95 hPa:
the slant −0.009; then O₂ −0.044, CH₄ −0.021, the band 3.85-40 µm
−0.019 (the light past 5 µm about half of it), the rest +0.002.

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

The user's decisions (2026-12-05): one pull request for #955 adds O₂,
CH₄ and ozone's lines to the shortwave; the light past 5 µm (#988) and
the diffuse light's slant (#989) get an issue each. What the pull
request needs:

- **The table's range.** `shortwave.bin` covers 2000 to 14 364 cm⁻¹
  (0.7 to 5 µm). O₂'s A band (762 nm) lies inside, its B band (688 nm)
  and γ band (628 nm) outside: the table's bins must reach about
  0.6 µm (the user's choice). O₂ alone under the direct beam, by band,
  K/day at 9 and 95 hPa (CKDMIP's median profile, as § 4): A band
  (12 850-13 250 cm⁻¹) 0.027 and 0.029, B band (14 300-14 650 cm⁻¹)
  0.017 and 0.006, γ band and the 0.63 µm pairs (15 600-16 100 cm⁻¹)
  0.0014 and 0.0015, 1.27 µm (7600-8100 cm⁻¹) 0.0066 and 0.0053.
- **The lines.** HITRAN2024's O₂ (air-broadened), CH₄ (air and self)
  and ozone (air), the last two sets `opacity.bin` already holds, on the
  shortwave's bins.
- **O₂'s collision-induced absorption** (O₂-O₂ and O₂-N₂ at 1.27 and
  1.06 µm and in the visible), which LBLRTM computes (MT_CKD).
  CKDMIP's O₂ spectra hold them (their column depth is 0.011 near
  9450 cm⁻¹, where O₂ has no lines); outside the 1.27 µm band they heat
  little (1.06 and 0.577 µm: 0.0002 K/day at 9 hPa, 0.0012 at 95 hPa).
  Their share within the 1.27 µm band is to be measured on the branch.
- **The overlap.** The shortwave lays ozone's, CO₂'s and water's
  g-points at random overlap (eight each, thin gases merged). Two more
  gases at eight points each would multiply the paths by up to 64 in
  the bins they share: a cost to design and measure (the heating takes
  62 ms in release on Earth's column, study 56 § 6).
- **The effect, an estimate.** O₂, CH₄ and ozone's lines add about
  0.095 K/day at 9 hPa; at study 54's damping of about 0.095 K/day per
  K, Earth's 0.01 bar would warm about 1 K (225.75 K on main, RFMIP
  228.49 K). Only an air holding O₂, CH₄ or ozone moves; the system
  engine's version moves (27).
- **The table's size.** Four more sets and the bins to 0.6 µm take
  `shortwave.bin` from 1.8 to about 3.9 MB at the same grid.

## 7. What the pull request built and measured

On `fix/955-shortwave-o2-ch4` (system engine 27; 26 went to #995, merged first), 2026-12-06:

- **The table.** `shortwave.bin` reaches 0.6 µm (159 bins, 2000 to
  16 872 cm⁻¹), holds eight line sets (CO₂, water foreign and self, CO₂
  self, CH₄ air and self, O₂, ozone's lines) and O₂'s pairs (O₂-O₂,
  O₂-N₂, HITRAN's 2024 CIA files) past 5000 cm⁻¹, 4.56 MB. The
  shortwave's random overlap takes a list of gases, thin ones merged as
  before.
- **Nine g-points in the shortwave.** On the eight g-points of the
  longwave (bounds 0, 0.3, 0.6, 0.8, 0.9, 0.96, 0.99, 0.998, 1, the mean
  k per interval), CH₄ alone heated 8-10 hPa in 2600-3250 cm⁻¹ 10.3 %
  over line by line. CKDMIP's LBLRTM spectra pushed through the same
  intervals give +10.6 %: the cause is the quadrature (the merging of
  thin gases, the table's interpolation, the self-broadening, the line
  cut and the bands' split each move it under 0.1 %). Splitting the same
  spectra, at 8-10 and 89-103 hPa: 0.995 added, +5.0 % and +2.5 %; 0.98
  and 0.995 added, +2.5 % and +1.6 %; converged (400 points), −2.3 % and
  −2.2 %, correlated-k's own error. The user chose 0.995 alone (nine
  points): ten cost one heating 150 ms against 100 ms on eight, nine
  119 ms (the branch's probe, Earth's clear column). The longwave keeps
  its eight.
- **One gas at a time against line by line** (§ 4b's set-up, CKDMIP's
  median profile, tier-1 tests within ±10 %, the user's window), the
  column less LBLRTM:

| Gas, band (cm⁻¹) | 8-10 hPa | 89-103 hPa |
| --- | --- | --- |
| O₂, 6150-8050 | +2.4 % | +4.9 % |
| O₂, 12 850-16 000 | +9.2 % | +4.1 % |
| CH₄, 2600-3250 | +4.8 % | +2.0 % |
| CH₄, 4000-4650 | −2.2 % | +2.1 % |
| CH₄, 5150-6150 | −4.2 % | −0.4 % |

- **RFMIP's field**, present day, heating in K/day (LBLRTM, `main`,
  the branch): 8.8-10.9 hPa 2.419, 2.324 (−3.9 %), 2.357 (−2.6 %);
  49-60 hPa 0.440, 0.392 (−11 %), 0.417 (−5.2 %); 87.7-104.2 hPa 0.210,
  0.170 (−19 %), 0.193 (−8.1 %). The mean absolute error over the 29
  layers barely moves (0.079 to 0.078 K/day): the 1 hPa layer goes
  from +0.45 % to +1.78 % over LBLRTM. What stays: the diffuse slant
  (#989), the light past 5 µm (#988).
- **Earth.** `CLOUD_ALBEDO` refitted to Earth's Bond albedo, 0.317 to
  0.323 (Bond albedo 0.29292); `CLOUD_EMISSIVITY` stays 0.845; the
  co-albedo under ice re-pinned from 0.470 to 0.476 (the light the ice
  sends back crosses the air twice and the new absorbers take part of
  it). The settled upper air (the census, Earth's 0.21 bar of O₂):
  0.01 of the surface pressure 223.2 to 223.1 K, 0.001 of it 256.8 to
  256.3 K; the cold point from 0.117 bar and 204.8 K to 0.185 bar and
  208.6 K.
- **Titan**, whose shortwave held no absorber before (no ozone, no CO₂,
  its CH₄ in the longwave only), now heats its stratosphere through
  CH₄'s bands. The census against Huygens' HASI descent and entry
  profiles (NASA PDS, `HP-SSA-HASI-2-3-4-MISSION-V1.1`; the values
  interpolated linearly in pressure between the two bracketing rows):

| Titan | `main` | Branch | HASI |
| --- | --- | --- | --- |
| Surface | 96.8 K | 96.1 K | 93.50 K, 1466.45 hPa (3 m) |
| Tropopause | 0.0005 bar, 44.6 K | 0.0222 bar, 56.2 K | 93.35 hPa, 70.33 K (the profile's minimum, 47.0 km) |
| 0.01 of the surface pressure | 44.6 K | 68.7 K | 132.5 K at 14.7 hPa |
| 0.001 of it | 44.6 K | 150.0 K | 172.9 K at 1.47 hPa |

The branch is far nearer, still 20 to 65 K too cold above the
tropopause. Titan's haze, a shortwave absorber of its stratosphere,
is not in the model; how much of the gap it makes was not measured.

- **Runaways.** The steam's visible window closes (study 41's
  correction of 2026-12-06): the seven runaway and steam rows of tier
  2's reference planets move by −86 to +134 K (re-pinned with the user's
  approval); the earth-like reference loses 2 of its 136 ice cells. No
  other reference moves past 0.1 K.
- **The snowball's width** (`SNOWBALL_WARM_BAR`) moves about 1.3 % on
  the branch; its fit had drifted on `main` before (#998).

## Calibrations

None.

## Searched and not found

- A spectral split of LBLRTM's fluxes on RFMIP's field:
  `sw-lbl-models.nc` and the ESGF files are broadband.
- CKDMIP's fluxes with one gas only: the dataset holds the mixture's
  fluxes and each gas's spectra, not each gas's fluxes; § 4's estimate
  is a direct beam on the spectra.
- Which diffuse slant an exact column gives for the shortwave's
  stratospheric heating (#989).

## Sources

- NASA PDS Atmospheres Node, Huygens HASI mission data,
  `HP-SSA-HASI-2-3-4-MISSION-V1.1`, products
  `HASI_L4_ATMO_PROFILE_DESCEN` and `HASI_L4_ATMO_PROFILE_ENTRY`
  (time, altitude, pressure, temperature); the measurements of
  Fulchignoni et al. (2005), *Nature* 438, 785,
  [doi:10.1038/nature04314](https://doi.org/10.1038/nature04314)
  (the paper not read). Used in § 7.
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

(Corrected 2026-12-05, before the pull request: the Chappuis band's
−2.5 % is the diffuse light's slant, not ozone's cross-sections, which
hold within 1 % (§§ 4b-4c, new); ozone's 4.7 and 3.3 µm bands, missing
from the shortwave, were counted in the band 3.85-40 µm and in CH₄'s
3.1-3.8 µm; O₂'s bands measured one by one (§ 6). The summary's split
and § 6 follow; #989 was rescoped to the slant.)

(Completed 2026-12-06 with the pull request's results, § 7.)
