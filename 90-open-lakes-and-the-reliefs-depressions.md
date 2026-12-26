# 90. Open lakes, the relief's depressions and the lakes' sediment

Issue #1415 (track T1, #603): a study written before the code (CLAUDE.md, No invented data, rule 1). It extends [study 80](80-flow-routing-and-runoff) § 8 (lakes on the map), [study 88](88-depression-hierarchy-for-lakes) (the depression hierarchy) and [study 84](84-fluvial-erosion-stream-power) § 7.3 (lakes in the erosion pass). The reader's pages are `docs/science/rivers-and-lakes.md` ("Where a lake stands") and `docs/science/erosion.md` ("In the app").

## 1. The question

A depression floor that overflows is drawn as an open lake over its whole floor, standing at its spill level (study 80 § 8.2, study 88 § 5). On 15 km worlds these open lakes cover far more land than Earth's lakes: 5.5 to 6.1 % of the land of `earth-like` worlds and about 20 % on `super-earth` worlds (issue #1415). HydroLAKES maps lakes of 10 ha and more over 1.8 % of the land (Messager et al. 2016). The share grows as the cell shrinks, from 1.95 % at 60 km to 6.1 % at 15 km on the same planet.

Three questions:

1. How much of a real terrain lies in depressions at this resolution, filled the same way?
2. What are the map's depressions: real basins, noise of the relief, deposits of the erosion, or flats?
3. So where does the fix belong: the relief, the lake map, the erosion?

## 2. What the sources say

- **No published share at 15 km.** No source found gives the share of land inside the filled depressions of a real DEM at about 15 km, or how that share changes with resolution.
- **Lindsay (2016)**, "Efficient hybrid breaching-filling sink removal methods for flow path enforcement in digital elevation models", *Hydrological Processes* 30, 846–857 (full text read). Table I counts pits and flats on 6.3 to 10.9 % of the valid cells of 1" and 3" DEMs over six regions (Alps, Quebec, British Isles, Amazon, Iberia, Nile). This is a count of cells, not the area the fill raises. He writes that "most depressions within DEMs are artifacts". The paper gives no comparison across resolutions.
- **HydroSHEDS** (Lehner 2022, technical documentation v1.4, § 3.3, read). At 3": "Sinks deeper than 10 meters and larger than 10 km2 were highlighted as 'potential' natural sinks", then checked by hand against lake atlases. More than 16 000 natural sinks were kept worldwide.
- **MERIT Hydro** (Yamazaki et al. 2019, *Water Resources Research* 55, 5053–5073, § 3, read). It keeps 9 703 inland basins at 3" (HydroSHEDS had 16 604), with a fill threshold: "we decided to adopt 2,500,000 m3 as the threshold modification volume ... (equivalent to 2.5-m constant depth depression with 1-km2 area)".
- **Fine-scale studies.** In prairie-pothole terrain, depressions cover 20 % of the area on 1 m lidar (Wu et al. 2019, *JAWRA*, § 4.2), with a median ponding depth of 0.16 m. This is shallow terrain, the opposite of what the map shows (section 3).
- **Earth's lakes.** HydroLAKES: 1.8 % of the land under lakes of 10 ha and more, holding 181.9 × 10³ km³ (Messager et al. 2016). That is about 1.2 m of water over Earth's land. Divided by the lakes' area, it is an area-weighted mean depth of about 68 m (this study's arithmetic). Verpoorter et al. (2014, *GRL*, abstract) count 3.7 % of the non-glaciated land under lakes down to 0.002 km².
- **Lakes in a landscape model** (study 84 § 7.3). FastScape fills a lake with the sediment that reaches its sill, each node in proportion to its water depth, up to the lake's volume, and "the excess passes on downstream" (`StreamPowerLaw.f90`). Every FastScape lake spills. A comment by J. Braun says this ensures "mass conservation in multi-minima cases". Cordonnier, Bovy & Braun (2019) find that channel erosion tends "to remove depressions rather than deepen or add new ones".

The thresholds used to tell a natural sink from an artefact are 10 m deep and 10 km² (HydroSHEDS), or 2.5 × 10⁶ m³ (MERIT). Each 15 km cell covers about 225 km², so every floor of the map passes the area test.

## 3. The measurement

Main 07c26d59 (world engine 27), the oracle's seeds 1 to 16, `earth-like` at 60 and 15 km, `super-earth` at 15 km (10 seeds whose world has lakes). A scratch run, not committed, recorded every floor of the drainage on three reliefs: the relief alone (`relief::generate`), the eroded relief (`erode_relief`), and the built world, where it also recorded whether each floor overflows. The depth of a floor is its spill level minus its lowest cell. Its mean depth is its filled volume over its area. Medians over the seeds, in shares of the land:

| | `earth-like` 60 km | `earth-like` 15 km | `super-earth` 15 km |
| --- | --- | --- | --- |
| Filled area, relief alone | 12.3 % | 19.3 % | 53.4 % |
| Filled area, eroded relief | 11.7 % | 17.4 % | 50.0 % |
| Open lakes (overflowing floors) | 1.44 % | 4.85 % | 15.5 % |
| … floors less than 1 m deep | 0.00 % | 0.01 % | 0.01 % |
| … floors less than 10 m deep | 0.04 % | 0.11 % | 0.11 % |
| … floors less than 100 m deep | 0.41 % | 1.29 % | 1.16 % |
| … floors of 16 cells or fewer | 1.12 % | 1.58 % | 0.91 % |

- **Not flats.** Floors less than 1 m deep cover 0.01 % of the land.
- **Not deposits of the erosion.** The filled area is larger on the relief alone than after the erosion. The erosion removes about 2 points of it at 15 km.
- **Deep hollows of the relief.** At 15 km the open floors' area-weighted mean depth is about 450 m on `earth-like` worlds (seeds: 320 to 640 m), against 165 to 410 m at 60 km. Their filled volume equals 14 to 36 m of water over the whole land (24 m median). Earth's natural lakes hold about 1.2 m (section 2).
- **More hollows as the cell shrinks.** The relief's noise sums octaves down to the cell (`relief::passes`, `octaves(radius, cell_length)`), so each finer grid adds hollows. The filled area goes from 11.7 % at 60 km to 17.4 % at 15 km.
- **`super-earth`.** Half the land is filled. One overflowing floor covers up to 46.8 % of the land (seed 11).

So the excess is not a set of shallow artefacts that a lake map could hide. It is the relief: W2 makes deep closed hollows that real terrain does not have at this scale, and the erosion pass removes few of them.

## 4. Where the fix belongs

- **The lake map (rejected).** A depth or volume threshold, HydroSHEDS' 10 m or MERIT's 2.5 × 10⁶ m³, would remove 0.11 point of the 4.85 %. It would also hide water that the balance says stands there.
- **The erosion (this issue).** The map's overflowing floors pass all their sediment on and never fill (study 84 § 7.3, a departure listed in `docs/science/erosion.md`). FastScape fills every lake, each of which spills, and passes the excess on. Removing this departure is a port of the source's rule, not a calibration.
- **The relief (#1420).** The hollows come from W2. A relief closer to real terrain at these wavelengths would remove most of them, and on `super-earth` worlds only that would. A study of its own, with the hypsometry gap of #1340.

## 5. The rule

At each step of the erosion pass, each overflowing floor keeps the sediment that reaches it, up to its free volume over the step: the volume between its cells and its spill level. It passes the rest on by the floor's shares, like its water. After the iteration, the floor rises by what it kept, each cell in proportion to its depth under the spill level (FastScape, study 84 § 7.3). A closed lake fills as before; what exceeds it within a step is still lost, since it has no outlet.

In `Drainage::accumulate` a floor's decision becomes the share it passes on, from 0 (it keeps everything) to 1 (it passes everything). The lakes keep 0 or 1, so their water is unchanged. The erosion's sediment uses the fraction. #1408 (the open lake's net evaporation, Gauvain et al. 2026, Eq. 11) will use the same fraction for the water. *Amended 2026-12-26: it does since world engine 33 (study [88](88-depression-hierarchy-for-lakes), § 7 bis).*

## 6. The measured effect

A prototype on the same worlds filled the overflowing floors but lost the sediment beyond each floor's free volume instead of passing it on. The rule of section 5 passes it on, so it fills at least as much. Open lakes, shares of the land, at 15 km:

| | Before | Prototype |
| --- | --- | --- |
| `earth-like`, 16 worlds, median (range) | 4.85 % (3.9 to 5.7) | 2.59 % (2.1 to 3.3) |
| `earth-like`, filled area | 17.4 % | 14.8 % |
| `super-earth`, 10 worlds, median | 15.5 % | 13.5 % |

- On `earth-like` worlds the open lakes halve on every seed.
- On `super-earth` worlds the pass eroded only about 11 m at world engine 27 (`docs/science/erosion.md`), far too little sediment to fill half the land. On seed 7 the open lakes grow, from 28.6 % to 42.9 %. A filled lake no longer holds its water, which then overflows a larger basin downstream (the same effect as "Lakes that fill up close their basins", the other way round).
- The code itself (world engine 28, #1415), measured by `the_erosion_census` (seeds 1 to 16, 15 km, all lakes, open and closed, shares of the land, medians): `earth-like` 9.4 % before the pass, 7.5 % after it at world engine 27, 5.6 % at engine 28; `super-earth` 18.5 %, 15.0 %, 14.1 %. The oracle's lake biome (shares of the sphere, medians): `earth-like` 2.3 % to 1.8 %, `super-earth` 12.6 % to 11.9 %.
- On `super-earth` seed 16 the sediment kept in the overflowing lakes raises low ground; the sea level, placed back at the ocean share after the pass, rises with it, and the land falls from 89 % to 69 % of the sphere. The other seeds keep their land within a point.
- *Note of 2026-12-23 (#1423):* measured again at world engine 30, once #1420 breached the relief's open depressions and #774 scaled the ocean share by the basins. On seed 16 the level rises by 483 m and the connected sea goes from 41.3 % to 47.6 % of the sphere (land 59 % to 52 %), for a share of 49.2 %; under the old level the eroded relief keeps a sea of 41.4 %. The cause: the level is a quantile of every cell, so sediment in low ground cut off from the sea raises it, and the rise floods low coasts and can drown the sills of basins already under it. The user decided on 2026-12-22 to keep the ocean share, which the climate reads, and to document the effect. *Note of 2026-12-24:* world engine 31 no longer uses that quantile (#773, study [95](95-sea-level-and-detached-basins)).

## 7. Departures and limits

- What remains above Earth's lake share, and the `super-earth` worlds, wait on the relief (#1420).
- The time the pass runs, 2.5 Myr (Whipple 2001, study 84), bounds the sediment. A longer duration would fill more, but the user chose on 2026-12-14 not to calibrate it (#635, option b).
- Hergarten (2020b) warns that implicit schemes may erode dams too fast, making lakes too short-lived (study 84 § 7.3). This is unchanged here: the sills were already eroded, only the floors now fill.

## 8. Decided

The user decided on 2026-12-19, on the measurement above:

- #1415: the erosion fills overflowing lakes with its sediment and passes the surplus on (section 5), world engine 28.
- #1420: the relief's deep depressions are studied and fixed next, quickly.
- The lake map stays as it is: no depth or volume threshold.

## Sources

1. Cordonnier, G., Bovy, B., Braun, J. (2019). A versatile, linear complexity algorithm for flow routing in topographies with depressions. *Earth Surface Dynamics* 7, 549–562. Read (study 84).
2. FastScape: fastscapelib-fortran, `StreamPowerLaw.f90`, commit 45f9036b. Read (study 84).
3. Hergarten, S. (2020b). Transport-limited fluvial erosion – simple formulation and efficient numerical treatment. *Earth Surface Dynamics* 8, 841–854. Read (study 84).
4. Lehner, B. (2022). HydroSHEDS technical documentation, version 1.4, § 3.3. Read.
5. Lindsay, J. B. (2016). Efficient hybrid breaching-filling sink removal methods for flow path enforcement in digital elevation models. *Hydrological Processes* 30, 846–857. Read, Table I.
6. Messager, M. L., Lehner, B., Grill, G., Nedeva, I., Schmitt, O. (2016). Estimating the volume and age of water stored in global lakes using a geo-statistical approach. *Nature Communications* 7, 13603. Read, abstract.
7. Verpoorter, C., Kutser, T., Seekell, D. A., Tranvik, L. J. (2014). A global inventory of lakes based on high-resolution satellite imagery. *Geophysical Research Letters* 41, 6396–6402. Abstract.
8. Wu, Q., Lane, C. R., Wang, L., Vanderhoof, M. K., Christensen, J. R., Liu, H. (2019). Efficient delineation of nested depression hierarchy in digital elevation models for hydrological analysis using level-set method. *Journal of the American Water Resources Association* 55, 354–368. Read, § 4.2.
9. Yamazaki, D., Ikeshima, D., Sosa, J., Bates, P. D., Allen, G. H., Pavelsky, T. M. (2019). MERIT Hydro: a high-resolution global hydrography map based on latest topography dataset. *Water Resources Research* 55, 5053–5073. Read, § 3.
