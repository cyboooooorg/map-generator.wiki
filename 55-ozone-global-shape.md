# Study: Earth's ozone in a global-mean shape, for issue #878

> Written 2026-12-04 for issue #878 (track T11, #757). The climate's
> infrared column lays every air's ozone column on the shape of the U.S.
> Standard Atmosphere (AFGL `afglus`, a 45° N profile), scaled to the
> column's Dobson units (`docs/science/ozone.md`, calibration 5). Study
> 54 § 3 measured that RFMIP's weighted global-mean shape, at the same
> 300 DU, moves Earth's equilibrium by +4.0 K at 0.01 bar, −2.2 K at
> 0.1 bar and −1.9 K at 1 hPa. This study chooses where the global shape
> comes from, asks what the other airs should take, and measures what
> the change moves. Probes on main `1981044c` (appendix).

## Summary

- **The shape** is RFMIP's 100 present-day sites (Pincus et al. 2016),
  each interpolated linearly in `ln p` and weighted by its
  `profile_weight`, read at `afglus`'s 42 pressures: the method of study
  54's probe, on the input file the repository already holds under CC
  BY-SA 4.0 (`crates/science/data/rfmip-longwave.tsv`). Its column is
  294.40 DU on the standard gravity, 0.07 % under the sites' weighted
  294.6 DU (study 54 § 1).
- **The other airs** keep calibration 5's rule (Earth's shape against
  the absolute pressure, scaled to the air's column), with the global
  shape in place of the 45° N one. The literature gives the direction
  in which the layer moves with O₂ and the host, a few peak pressures
  for the Sun's light, and no law of the shape against O₂, the host,
  the surface pressure or the column (§ 2).
- **What it moves.** Earth's equilibrium settles at study 54's values on
  both loops: 0.1 bar 203.28 K with the heating fixed (2.31 K under
  RFMIP's 205.59 K) and 202.49 K with it recomputed each pass (3.10 K
  under), inside `LOWER_STRATOSPHERE_WINDOW_K` (3.5 K). Earth's ozone
  takes 8.048 W/m² of the infrared instead of 8.366. The carbon cycle
  holds an oxygenated Earth at 288 K with 10 % more CO₂. Only the
  `Modern` biosphere holds O₂, so only its planets change.

## 1. Where the shape comes from

**Candidates.**

- RFMIP's weighted sites (Pincus et al. 2016; input file
  UColorado-RFMIP-1-2, v20190401): 100 ERA-Interim profiles, present
  day, weighted to stand for the globe. The input file's terms are
  Creative Commons "Attribution Share Alike" 4.0 (its link points to CC
  BY 4.0; the repository takes the stricter reading,
  `crates/science/data/RFMIP.md`). The CC BY-NC-SA licence covers the
  LBLRTM and RRTMGP fluxes, not the inputs. A table derived from the
  input file may be committed with its attribution, under CC BY-SA 4.0.
- A climatology under a free licence: the AFGL profiles of the
  tropics, mid-latitudes and sub-Arctic (Anderson et al. 1986) weighted
  by the areas of latitude bands, or McPeters & Labow 2012's climatology.
  Neither was probed.

**Chosen with the user (2026-12-04): RFMIP's weighted sites**, the same
field the RCE's tests hold Earth to (`RFMIP_GLOBAL_1_HPA_K`,
`RFMIP_GLOBAL_0_1_BAR_K`), and the shape study 54 measured. A
climatology weighted by latitude would be a second, unprobed reading of
the same global mean.

**Method.** Each site's ozone (`L` rows, mol per mol of dry air, at the
site's 61 levels) interpolated linearly in `ln p` at each of `afglus`'s
42 pressures, held at the site's ends outside them; then the
`profile_weight` mean over the 100 sites (the weights sum to 1). The
code keeps its rule between the rows (linear in `ln p`, held past
them), so only the mixing ratios change.

| Pressure | `afglus` | RFMIP weighted | Ratio |
| --- | --- | --- | --- |
| 1.013 bar | 2.66e-8 | 2.87e-8 | 1.08 |
| 0.1035 bar | 8.71e-7 | 5.15e-7 | 0.59 |
| 0.02549 bar | 5.12e-6 | 5.03e-6 | 0.98 |
| 8.26 hPa | 7.14e-6 | 7.73e-6 (largest) | 1.08 |
| 4.04 hPa | 8.03e-6 (largest) | 6.82e-6 | 0.85 |
| 1.09 hPa | 4.10e-6 | 3.09e-6 | 0.75 |
| 0.0105 hPa | 3.00e-7 | 7.27e-7 | 2.42 |

The global shape peaks at 8.3 hPa where `afglus` peaks at 4.0 hPa,
holds 41 % less at 0.1 bar (the tropics' high tropopause) and 25 %
less at 1 hPa. Its column on the standard gravity, the rows' mixing
ratio linear in `ln p` integrated exactly over the pressure, is
294.40 DU, against 294.6 DU for the sites' own weighted columns (study
54 § 1): reading the sites at 42 pressures loses 0.07 %. The column
only sets the scale; the climate lays its own Dobson units on the
shape. Above 0.1 hPa the global shape holds up to 2.4 times `afglus`'s
mixing ratio, a negligible share of the column.

## 2. What the other airs take

**Searched** (full texts read: Kozakis et al. 2022, Cooke et al. 2022,
Ji et al. 2023, Gebauer et al. 2017, Rugheimer et al. 2015, Segura et
al. 2005; abstracts only: Segura et al. 2003, Deitrick & Goldblatt
2023, Kozakis et al. 2025 II and III, Match et al. 2025).

- **O₂.** The layer moves down as O₂ falls: "Photolysis occurs at lower
  atmospheric altitudes as O₂ decreases, leading the O₃ layer to shift
  downward" (Kozakis et al. 2022, § 4.1, Fig. 4; Ji et al. 2023, § 4.1,
  Fig. 4, after Ratner & Walker 1972). The numbers given in text:
  modern Earth's maximum "at about 0.01 bar", moving "for 10⁻⁵ PAL to
  0.2 bar" (Gebauer et al. 2017, Fig. 7); about 200 mbar (12 km) at
  10⁻³ PAL in the 1-D model of Ji et al. 2023, whose 3-D models peak
  less than half as dense. Cooke et al. 2022 (WACCM6) say only that the
  layer "shifts in terms of altitude, shape and latitudinal variation".
- **The host.** The shift is larger under hotter hosts, whose far
  ultraviolet reaches deeper (Kozakis et al. 2022, § 4.1); no peak
  pressure is given in text for another star.
- **The surface pressure and the column.** Every source holds 1 bar.
  None gives the shape against the air's mass or against the column at
  a fixed O₂.

**Not found:** a law, fit or table of the layer's height or width
against O₂, the host, the surface pressure or the column. Kozakis et
al. 2022 (Eq. 19, Table 3) fit the column, not the shape. Digitising
their Fig. 4 or running a photochemical model are the only routes left,
both outside this issue.

**Decision.** Calibration 5 keeps its rule and its reasons for the
other airs: one Earth shape against the absolute pressure, scaled to
the column, so that the layer stays above a thick air's 0.1 bar
tropopause and crowds into a thin one. The shape is now the global
mean, the better reference for the one air the sources measure. The
known departure, a layer that does not move down with O₂ or up under a
hotter host, stays documented. What a column of the RFMIP field's sites
takes in the tests (`column_rfmip_tests`, each site's column laid on
the app's shape) follows the same rule.

## 3. What it moves

Probes on main `1981044c` (#943 merged), the shape swapped and nothing
else.

**Earth's equilibrium** (the RCE tests' Earth, K):

| Loop | Shape | 0.2 bar | 0.1 bar | 0.05 bar | 0.02 bar | 0.01 bar | 1 hPa |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Heating fixed (the tests') | `afglus` | 208.54 | 205.52 | 207.06 | 212.59 | 220.50 | 264.47 |
| Heating fixed | global | 206.59 | 203.28 | 206.93 | 215.97 | 224.47 | 262.58 |
| Recomputed each pass (`system`'s) | `afglus` | 208.04 | 204.76 | 206.35 | 212.01 | 220.04 | 264.72 |
| Recomputed each pass | global | 206.04 | 202.49 | 206.22 | 215.48 | 224.08 | 262.82 |
| RFMIP, mean of T | | | 205.59 | | | 228.49 | 262.18 |

The `afglus` rows give back study 54's on `cb3ce889`: #943 did not move
the column. The global rows give back study 54 § 3's to the hundredth.
0.1 bar lies 2.31 and 3.10 K under RFMIP, inside the 3.5 K window #956
chose for this change; 1 hPa comes 0.40 K from RFMIP's 262.18 K (it was
2.29 K); 0.01 bar 4.02 K under RFMIP's 228.49 K (it was 7.99 K).

**Earth's ozone in the infrared**
(`earths_ozone_takes_what_the_sources_find`): 8.366 → 8.048 W/m², in
the sources' 4.185 to 10 W/m². Why the band takes less was not
analysed.

**The upper air census** (`the_upper_air_census`, the carbon cycle
holding 288 K):

| Air | CO₂ held, `afglus` | CO₂ held, global | Cold point, `afglus` | Cold point, global |
| --- | --- | --- | --- | --- |
| Earth, 0.21 bar O₂ (300 DU) | 3.348e-4 bar | 3.689e-4 bar | 209.0 K, 0.185 bar | 204.2 K, 0.117 bar |
| Earth, 0.21 bar O₂, 3300 K host (71.4 DU) | 6.935e-6 bar | 7.181e-6 bar | 201.1 K, 0.093 bar | 199.6 K, 0.093 bar |
| Earth without O₂, Mars, Titan, 52 bar CO₂ | unchanged | | unchanged | |

**The worlds.** Only an air holding O₂ holds ozone, and only the
`Modern` biosphere oxygenates its air (planet PR 2d-4, #717). The
reference systems' pinned digests do not move (tier 2 passes): none
holds a `Modern` planet. Drawn systems with one change, so the system
engine's version moves.

## Calibrations

Calibration 5 of `docs/science/ozone.md` is rewritten (its shape), not
added: the rule for the other airs is the user's decision of
2026-11-25, kept.

## Searched and not found

- A law of the ozone layer's shape against O₂, the host, the surface
  pressure or the column (§ 2).
- The shape's departure from the global mean on a planet whose host or
  obliquity spreads its light differently over latitudes.

## Sources

- Anderson, G. P., Clough, S. A., Kneizys, F. X., Chetwynd, J. H.,
  Shettle, E. P. (1986). *AFGL atmospheric constituent profiles
  (0–120 km)*, AFGL-TR-86-0110 (`afglus.dat`, as in study 34).
- Cooke, G. J., Marsh, D. R., Walsh, C., Black, B., Lamarque, J.-F.
  (2022). *Royal Society Open Science* 9, 211165.
  [doi:10.1098/rsos.211165](https://doi.org/10.1098/rsos.211165).
- Gebauer, S., Grenfell, J. L., et al. (2017). *Astrobiology* 17, 27.
  [doi:10.1089/ast.2015.1384](https://doi.org/10.1089/ast.2015.1384).
- Ji, A., Kasting, J. F., Cooke, G. J., et al. (2023). *Royal Society
  Open Science* 10, 230056.
  [doi:10.1098/rsos.230056](https://doi.org/10.1098/rsos.230056).
- Kozakis, T., Mendonça, J. M., Buchhave, L. A. (2022). *Astronomy &
  Astrophysics* 665, A156.
  [doi:10.1051/0004-6361/202244164](https://doi.org/10.1051/0004-6361/202244164).
- Pincus, R., Forster, P. M., Stevens, B. (2016). *Geoscientific Model
  Development* 9, 3447.
  [doi:10.5194/gmd-9-3447-2016](https://doi.org/10.5194/gmd-9-3447-2016).
  The input file (UColorado-RFMIP-1-2, v20190401) through the
  repository's `rfmip-longwave.tsv`: weights and ozone.
- Rugheimer, S., Segura, A., Kaltenegger, L., Sasselov, D. (2015).
  [arXiv:1506.07200](https://arxiv.org/abs/1506.07200).
- Segura, A., Kasting, J. F., Meadows, V., et al. (2005). *Astrobiology*
  5, 706. [arXiv:astro-ph/0510224](https://arxiv.org/abs/astro-ph/0510224).
- Study 54 ([54-lower-stratosphere-rfmip](54-lower-stratosphere-rfmip)),
  §§ 1 and 3: the method, the variants and the window this study checks.

## Appendix: the probes

- The shape: a scratch script reading `rfmip-longwave.tsv`'s `S` and
  `L` rows, as § 1's method.
- `ozone.rs`: `AFGL_US_OZONE`'s mixing ratios replaced by the shape,
  its pressures kept.
- `rce_tests.rs`: an uncommitted `#[ignore]` test printing the settled
  profile of the tests' loop and of a loop recomputing
  `upper_shortwave`'s heating on each pass's profile until a pass takes
  no step (two passes), run in release.
- `the_upper_air_census` and `earths_ozone_takes_what_the_sources_find`
  run on main and on the swapped shape.
