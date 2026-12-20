# 92. Breaching the relief's open depressions

Issue #1420 (track T1, #603): a study written before the code (CLAUDE.md, No invented data, rule 1). It follows [study 90](90-open-lakes-and-the-reliefs-depressions), which found that the excess of open lakes comes from the relief, not from the lake map or the erosion. It also extends [study 84](84-fluvial-erosion-stream-power) § 7.3 (lakes in the erosion pass) and [study 88](88-depression-hierarchy-for-lakes) (the depression hierarchy). The reader's pages are `docs/science/erosion.md` ("In the app") and `docs/science/rivers-and-lakes.md` ("Pits and flats", "Where a lake stands").

## 1. The question

Before erosion, the priority-flood fill (Barnes, Lehman & Mulla 2014b) raises 19 % of an `earth-like` world's land at 15 km and 12 % at 60 km. It raises 53 % of a `super-earth` world's land at 15 km. The filled floors average about 450 m deep at 15 km (study 90 § 3). After #1415, open and closed lakes still cover 5.6 % of `earth-like` land at 15 km and 14.1 % of `super-earth` land, against 1.8 % under Earth's lakes (HydroLAKES, Messager et al. 2016).

Three questions:

1. How much of Earth's land lies in depressions on this grid, and how deep are they?
2. Which pass of the relief makes the map's depressions?
3. What ends a depression in real landscapes, and what rule follows from it?

## 2. Earth on the same grid

No source gives the share of land the fill raises on a real DEM at 15 or 60 km (study 90 § 2), so this study measures it. ETOPO 2022 (NOAA NCEI 2022), the 60″ surface GeoTIFF, was averaged onto the project's cube-sphere grid. Every 60″ sample went to the cell holding its centre, and each cell took the mean of its samples. The sea is the project's own mask (`relief::sea_mask`): the largest connected set of cells at or under 0 m. The fill is the same priority-flood with the grid's own neighbours, and the measures are those of study 90 § 3. "Without ice" leaves out the cells south of 60° S, and the box north of 59° N between 75° W and 10° W (Greenland).

| Grid | Land | Filled area | … without ice | Mean depth | Volume over the land |
| --- | --- | --- | --- | --- | --- |
| 15 km | 29.4 % of the sphere | 12.1 % of the land | 13.5 % | 46 m | 12.5 m |
| 60 km | 29.4 % | 9.6 % | 10.8 % | 41 m | 11.1 m |

The mean depth is the filled volume over the filled area. The volume is the filled volume spread over the whole land.

The largest floors are the expected endorheic basins: the Caspian, the Tarim, Lake Chad, Lake Eyre, the Okavango, Balkhash and parts of the Sahara. Some are grid artefacts: a basin whose gorge is narrower than a cell, such as the Congo's, the Pannonian basin's, Sichuan's or the Baltic's, is closed on the grid. ETOPO's share is therefore an upper bound for Earth's true closed basins at this resolution.

## 3. Where the map's depressions come from

Main c174f4fb (world engine 28), the oracle's seeds 1 to 16. A scratch run, not committed, built the relief pass by pass and measured each stage the same way. Medians over the seeds:

| Stage | `earth-like` 60 km | `earth-like` 15 km | `super-earth` 60 km | `super-earth` 15 km |
| --- | --- | --- | --- | --- |
| Continents' fBm alone | 12.4 %, 140 m | 22.6 %, 446 m | 43.6 %, 800 m | 48.4 %, 635 m |
| + plates and orogens | 12.4 %, 278 m | 19.2 %, 436 m | 47.1 %, 898 m | — |
| + mountains, volcanoes, craters (the whole relief) | 12.4 %, 281 m | 19.3 %, 448 m | 47.0 %, 899 m | 51.7 %, 779 m |
| Eroded (world engine 28) | 11.1 %, 244 m | 15.2 %, 331 m | — | 47.0 %, 779 m |
| ETOPO 2022 | 9.6 %, 41 m | 12.1 %, 46 m | | |

Each cell gives the filled area (share of the land) and the area-weighted mean depth.

- **The continents' fBm makes them.** Its octaves run from the planet's radius down to two cells (`relief::passes`, H = 0.479). On `earth-like` worlds at 15 km it alone fills 22.6 % of the land at 446 m. The mountains, volcanoes and craters change nothing. The plates double the depth at 60 km and leave it at 15 km.
- **Not small hollows.** Floors of 16 cells or fewer cover about 3 % of the land. The rest are large floors hundreds of metres deep.
- **Cutting the short wavelengths does not fix it.** With the continents' octaves stopped at 120 km, the relief alone still fills 13.6 % of the land at 329 m (`earth-like`, 15 km). The depth stays. Such a cut would also break the spectrum the sourced H describes.
- **Area near Earth's, depth not.** At 60 km the filled area is close to ETOPO's. The depth is about 7 times ETOPO's at 60 km and about 10 times at 15 km.

## 4. What ends a depression

- **Lindsay (2016)**, "Efficient hybrid breaching-filling sink removal methods for flow path enforcement in digital elevation models", *Hydrological Processes* 30, 846–857 (full text read). Page 846: "Although fluvial incision and sediment deposition make large depressions rare in landscapes with long fluvial histories ... most depressions within DEMs are artifacts". Page 849: breaching a deep depression gives a long, deeply incised channel, while filling it "mimics the inundation". Page 850 describes the breach as a priority-flood that keeps each cell's back-link (Soille, Vogt & Colombo 2003), then lowers the path from the pit monotonically.
- **Soille (2004a)**, "Optimal removal of spurious pits in grid digital elevation models", *Water Resources Research* 40, W12509 (abstract read). It is a hybrid of fill and carve that removes each pit at the least cost. The cost is the sum of the absolute changes of height.
- **García-Castellanos (2006)**, "Long-term evolution of tectonic lakes", GSA Special Paper 398 (abstract read): "post-tectonic lake extinction is ensured by sediment overfill and/or outlet erosion". Lakes are transitory "after cessation of tectonic forcing". "The evaporation rate at the lake surface is revealed as a key factor triggering drainage closure": a basin whose lake evaporates all its inflow stays closed.
- **García-Castellanos et al. (2003)**, the Ebro basin, *Journal of Geophysical Research* 108(B7), 2347 (abstract read). The basin stayed closed for about 15 Myr. It ended by "lake capture by escarpment erosion and lake level rise associated with sediment accumulation".

The two ends are filling (sediment overfill) and cutting (outlet erosion). The sources give no rule for how a real basin splits between them. Soille's least total change is the one rule that needs no constant: the depression ends where the fewest metres of rock move.

## 5. The rule

Before the erosion's steps, the erosion pass ends each depression whose lake overflows. For each such floor:

1. The **path** is the chain of back-links of a priority-flood from the sea, followed from the floor's lowest cell (the pit). It stops at the sea, on another depression's floor, or at the first cell off the floor that is lower than the pit.
2. The **level** is the one between the pit and the spill level that minimises the volume filled under it plus the volume cut above it along the path (Soille 2004a). Filling to the spill (no cut) and cutting to the pit (no fill) are the two ends. Between two heights of the path the cut falls at a fixed rate, so the optimum is at a path height or at the floor height where the area under the level reaches that rate.
3. The floor's cells under the level rise to it. The path's cells above it are cut down to it, up to the first cell off the floor already under it. The flat left there drains as any flat does (Barnes, Lehman & Mulla 2014a).
4. A path that reaches the sea ends on a sea cell, and one that reaches another depression ends on its floor. The breach lowers neither, so no level goes under that cell's height. The sea floor bounds it on the cube grid, where a land cell below sea level can touch the sea only through a corner. The other floor bounds it so that a closed depression downstream keeps its floor and its rim: a first version cut through them when the pit upstream was deeper (found in review, now a tier-1 test). An open depression downstream ends by its own breach, in the same pass or the next.
5. The change is counted as a volume: each cell's change of height times its area, the cube grid's cells differing in area, where Soille sums over pixels of one size. It is counted over the whole floor under the level, where Soille floods from the pit: a nested pit that a rim above the level cuts off from the path rises with the rest, still a pit, and a later pass ends it.

Ending one floor may set water running into another, which then overflows. The pass repeats until no height changes, at most 8 times (`BREACH_PASSES`, a calibration: on the erosion census, oracle seeds 1 to 16, `earth-like` and `super-earth` at 15 km, the 26 worlds that erode stopped changing after 3 to 6 passes). A depression that holds its lake keeps its floor: the water balance closes it (García-Castellanos 2006). With no erodibility nothing is breached, since neither the fill nor the cut happens without erosion.

## 6. The measured effect

The oracle's seeds 1 to 16, medians, filled area and area-weighted mean depth after the erosion pass:

| | Before (world engine 28) | After | ETOPO 2022 |
| --- | --- | --- | --- |
| `earth-like` 60 km | 11.1 %, 244 m | 10.6 %, 238 m | 9.6 %, 41 m |
| `earth-like` 15 km | 15.2 %, 331 m | 13.6 %, 275 m | 12.1 %, 46 m |
| `super-earth` 60 km | — | 34.9 %, 714 m | |
| `super-earth` 15 km | 47.0 %, 779 m | 42.9 %, 627 m | |

- The open floors fall from 5 to 8 % of the land to zero on the two `earth-like` seeds traced at 15 km; on every eroded world of the census the passes stop when no height changes, before the cap (section 5).
- What remains are the closed basins. On `earth-like` worlds their area is near ETOPO's: 10.6 % against 9.6 % at 60 km, 13.6 % against 12.1 % at 15 km. Their mean depth stays about 6 times ETOPO's at both grids. On the two seeds traced at 15 km, the closed floors alone were 660 to 1060 m deep. The depth comes from the continents' fBm (section 3), and #1433 follows it.
- On `super-earth` worlds the filled area falls from 47 % to 42.9 % of the land at 15 km. Most of what remains is closed basins, kept closed by their water balance. The first version of the rule, whose paths could cut through a closed basin downstream, left 32.5 %: the 10 points between the two are basins it opened through a closed one downstream, which the decision keeps closed.
- The lakes follow (`the_erosion_census`, 15 km, medians): 3.7 % of `earth-like` land against 5.6 % at world engine 28, and 8.1 % of `super-earth` land against 14.1 %. HydroLAKES gives 1.8 %. The closed basins' catchment barely moves, 41.2 % of `earth-like` land against 41.4 %: the breach opens floors, not basins.

## 7. Departures and limits

- **The split between fill and cut.** No source gives it for real basins. The least total change is a rule of DEM processing (Soille 2004a), used here as the outcome of the erosion's time, not as a process.
- **The closed basins' depth** stays, about 6 times ETOPO's. It is the relief's (section 3), with the land hypsometry of #1340 (#1433).
- **ETOPO is an upper bound.** Gorges narrower than a cell close basins that drain on Earth (section 2).

## 8. Decided

The user decided on 2026-12-19 and 2026-12-20, on the measurements above:

- #1420: the erosion pass breaches the overflowing depressions at the least total change of height (section 5), world engine 29.
- The depth of the closed basins is studied next, with #1340: #1433.

## Sources

1. Barnes, R., Lehman, C., Mulla, D. (2014a). An efficient assignment of drainage direction over flat surfaces in raster digital elevation models. *Computers & Geosciences* 62, 128–135. Read (study 80).
2. Barnes, R., Lehman, C., Mulla, D. (2014b). Priority-flood: an optimal depression-filling and watershed-labeling algorithm for digital elevation models. *Computers & Geosciences* 62, 117–127. Read (study 80).
3. García-Castellanos, D. (2006). Long-term evolution of tectonic lakes: climatic controls on the development of internally drained basins. In Willett, S. D. et al. (eds), *Tectonics, Climate, and Landscape Evolution*, GSA Special Paper 398, 283–294. doi:10.1130/2006.2398(17). Abstract.
4. García-Castellanos, D., Vergés, J., Gaspar-Escribano, J., Cloetingh, S. (2003). Interplay between tectonics, climate, and fluvial transport during the Cenozoic evolution of the Ebro Basin (NE Iberia). *Journal of Geophysical Research* 108(B7), 2347. Abstract.
5. Lindsay, J. B. (2016). Efficient hybrid breaching-filling sink removal methods for flow path enforcement in digital elevation models. *Hydrological Processes* 30, 846–857. doi:10.1002/hyp.10648. Read in full.
6. Messager, M. L., Lehner, B., Grill, G., Nedeva, I., Schmitt, O. (2016). Estimating the volume and age of water stored in global lakes using a geo-statistical approach. *Nature Communications* 7, 13603. Read, abstract (study 90).
7. NOAA National Centers for Environmental Information (2022). ETOPO 2022 15 Arc-Second Global Relief Model, 60 arc-second surface elevation GeoTIFF. doi:10.25921/fd45-gt74. Measured here.
8. Soille, P. (2004a). Optimal removal of spurious pits in grid digital elevation models. *Water Resources Research* 40, W12509. doi:10.1029/2004WR003060. Abstract.
9. Soille, P., Vogt, J., Colombo, R. (2003). Carving and adaptive drainage enforcement of grid digital elevation models. *Water Resources Research* 39(12), 1366. doi:10.1029/2002WR001879. Cited by Lindsay (2016), not read.
