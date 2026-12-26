# 95. The sea level, the detached basins and the liquids other than water

Issue #773 (track T1, #603): a study written before the code (CLAUDE.md, No invented data, rule 1). The reader's pages are `docs/science/erosion.md` ("The sea level after the pass"), `docs/science/rivers-and-lakes.md`, `docs/science/planet-atmospheres.md` and, for the other liquids, `docs/science/mountains-and-gravity.md` and `docs/science/surface-temperature.md`. § 7 was decided on 2026-12-23.

## 1. The question

The system gives a planet an ocean share. The world lays it on the relief: `relief::sea_level` takes the height under which that share of **all** cells lies, and `relief::sea_mask` keeps as the sea the largest connected set of cells at or under it. The low cells outside that set are detached basins, lakes with their own water balance (#1298). So the sea never covers more than the share asked, and covers less whenever a basin is detached.

1. Must the sea level count the detached basins (as today), give the whole share to the connected sea, or keep the sea's volume?
2. What sea do liquids other than water make (Titan, Triton)? Today their ocean share is an imposed 0.

## 2. What the share means

`ocean_fraction` is `1 − exp(−k x)`, with x the water inventory over the basins' capacity (#774). `k` is calibrated on Earth's 0.71 (Charette & Smith 2010), the area of Earth's **connected** ocean: the Caspian and the dry basins below 0 m are not in it. The system's climate reads the share as open sea. Both uses describe the connected sea, not all the ground under a level.

## 3. What the literature says

- **Landais, Schmidt & Lovejoy (2019)** (full text) set the sea level of synthetic planets as a quantile of the topography, which is today's rule. On their multifractal relief the largest ocean is on average close to the whole flooded area (near 90 %). Extreme cases are more frequent at small shares: at a flooded share of 0.1 the largest ocean can hold only 25 % of the flooded area.
- **Fan, Meng & Saberi (2019)** (full text) raise the sea on Earth's relief. The largest ocean's area jumps when a sill drowns, at a flooded share of about 0.379 (−3621 m); they call the transition "most likely discontinuous". Some connected areas are therefore reached by no level.
- **Gauvain et al. (2026)** (full text) fill Mars's depressions by storage and overflow. The steady state depends on the total volume and the topography; one contiguous northern ocean appears between 1 and 10 m of global equivalent layer (GEL).
- **Guimond et al. (2022, 2025)** (full text) compare a water volume with the basins' capacity, and do not treat detached basins.

No source states which of the two areas, flooded or connected, a planet's "ocean share" should be. The choice follows from § 2.

## 4. Water: the options

| Option | Level |
| --- | --- |
| A (today) | The quantile over all cells: detached basins use up part of the share |
| B | The level at which the connected sea alone holds the share; at a jump, the reachable area nearest to it |
| C | Before the erosion as A; after it, the level that keeps the connected sea's volume |
| D | The level at which the connected sea holds the inventory's volume |

## 5. Water: the measure

World engine 30 (main a9ce76a5), the oracle's seeds 1 to 16, on the eroded relief. A scratch probe, not committed, raises the level cell by cell and follows the largest connected set. The **miss** is the distance between the connected sea's area and the share asked, in points of the sphere.

| Archetype, grid | Miss A, median / max | Miss B | Miss C | Miss D | Worlds missing by over 1 pt, A / B |
| --- | --- | --- | --- | --- | --- |
| `earth-like` (16), 60 km | 0.96 / 1.40 | 0.00 / 0.04 | 1.04 / 1.54 | 5.39 / 7.74 | 8 / 0 |
| `earth-like` (16), 15 km | 1.07 / 1.88 | 0.00 / 0.12 | 1.40 / 2.10 | 4.90 / 5.99 | 9 / 0 |
| `super-earth` (15), 60 km | 1.50 / 23.79 | 0.05 / 11.18 | 3.95 / 25.76 | 3.24 / 22.64 | 8 / 4 |
| `super-earth` (15), 15 km | 1.54 / 25.64 | 0.00 / 8.64 | 4.06 / 25.91 | 4.51 / 21.67 | 9 / 3 |
| `ocean-world` (16), both | 0 | 0 | 0 | 0 | 0 / 0 |

The archetypes `mars-like`, `venus-like`, `mercury-like` and `lava-world` gave no wet world.

| Archetype, grid | Connected sea's volume over the inventory, median, A / B | Level of B above A, median / max |
| --- | --- | --- |
| `earth-like`, 60 km | 1.07 / 1.08 | 47 / 94 m |
| `earth-like`, 15 km | 1.09 / 1.10 | 52 / 79 m |
| `super-earth`, 60 km | 0.33 / 0.87 | 202 / 2832 m |
| `super-earth`, 15 km | 0.32 / 0.68 | 303 / 918 m |

The `super-earth` worlds B does not satisfy at 15 km sit on a jump. "Reachable" gives the connected areas just under and just over it.

| Seed | Share asked | A | Reachable | B |
| --- | --- | --- | --- | --- |
| 1 | 42.36 % | 17.55 % | 27.46 / 51.00 % | 51.00 % |
| 5 | 44.71 % | 19.07 % | 29.86 / 47.65 % | 47.65 % |
| 12 | 20.12 % | 10.70 % | 17.61 / 24.63 % | 17.61 % |

- **A misses by a point on half the `earth-like` worlds**, and by up to 26 points on `super-earth` worlds, always downwards.
- **B meets the share** except at a jump, where no level can.
- **C keeps A's miss**, and adds the erosion's.
- **D contradicts the climate**: the sea would differ by 5 points on `earth-like` worlds from the share the climate was solved with.
- **B's cost**: more ground of the detached basins lies under the sea level, 2.0 points of the sphere at the median and 18.1 at most on `super-earth` worlds at 15 km (A: 1.5 and 25.6). At 60 km the most is 30.6 (A: 23.8). Their water still follows their own balance, where the world has one (§ 7, point 3); only their height relative to the sea changes.

## 6. Liquids other than water

### Titan, observed

Hayes (2016) (full text) gives Kraken Mare 5.0 × 10⁵ km², Ligeia Mare 1.3 × 10⁵ km² and Punga Mare 6.1 × 10⁴ km². That is 0.83 % of Titan's surface (derived). All liquid-filled depressions cover 1.1 %. The volume is at least about 70 000 km³, about 1 m GEL (0.84 m, derived), a lower limit. The three seas share one equipotential and are hydraulically connected; the distal lakes stand several hundred metres higher (also Hayes et al. 2017, abstract). Birch, Hayes & Perron (2025) (full text) put over 95 % of the exposed liquid's volume in the seas. Titan thus has a connected sea, and perched lakes with levels of their own, as on the water worlds of § 1.

### The model's inventory on the model's relief

The system already publishes the mass of liquid on the ground. Its volume, at liquid methane's 451.5 kg/m³ (NIST, triple point), was poured into the connected set (option D). Nothing was calibrated.

| Case | Liquid | Connected sea |
| --- | --- | --- |
| `titan-like`, 8 seeds with Titan's radius, 15 km | 2.7 to 6.5 m GEL | 0.35 to 1.11 %, median 1.0 % |
| The same, 60 km | the same | 0.32 to 1.09 %, median 0.92 % |
| The same, one level over every pit, 15 km | the same | 0.51 to 1.82 %, median 1.5 % |
| The same relief with Hayes's 0.84 m | 0.84 m GEL | 0.16 to 0.31 % |
| `triton-like` seed 1 (nitrogen) | 102 m GEL | 15.5 % |
| `triton-like` seed 8 (hydrocarbons) | 209 m GEL | 25.6 % |
| Titan, observed | at least 0.84 m GEL | 0.83 % |

**The agreement on Titan is partly a compensation.** The model holds 3 to 8 times the observed lower limit of liquid (4 to 8 times since system engine 107, over seeds 1 to 16). With the observed volume its sea would cover 0.2 to 0.4 of the area of Titan's seas: the model's relief does not have Titan's broad, shallow polar basins. The area has the right order of magnitude; it does not validate the inventory or the relief.

`ocean_fraction` cannot serve: with Titan's inventory it gives about 5 × 10⁻⁵, some 150 times too little. Its `k` describes Earth's oceans in Earth's basins.

One larger companion body (R 2848 km) holds 8.2 km GEL, and its sea covers 99.6 %.

**Triton** has no liquid on its surface, and most `triton-like` bodies of the model have none either: no liquid, no sea. The two cases above are warmer bodies. **Lava** has an imposed inventory of 0, so no sea.

## 7. Decided (2026-12-23)

1. **Water: option B**, before and after the erosion, with the nearest reachable area at a jump. The change is in `relief::sea_level`, which every caller reads.
2. **Other liquids: option D**, solved by the world from the published inventory and the liquid's density, with no ocean share. The world never feeds back into the system. It is a second pull request, after three points are settled: the timeline contract (an imposed share of 0 means "not solved here", not "no sea"), the dry or wet path of the relief (#846), and how the world's climate passes treat a sea that is not water.
3. **Basins without a water balance: dry** (decided 2026-12-24). Where a world has no water cycle, or no liquid water, no balance sizes its lakes, and study [80](80-flow-routing-and-runoff) § 8.1 filled every pit up to the sea level. That was right while those pits counted in the ocean share. Under B the sea already takes the whole share, and the fill came on top of it: 13.9 % of `super-earth` seed 2 under liquid for a share of 4.3 %, 30.7 % of seed 3 for 22.8 % (15 km). They now stay dry.

The two rules differ on purpose. For water the system has already chosen a share, calibrated on Earth, and the climate has read it. For the other liquids there is only a volume.

## 7 bis. Option D in the code (2026-12-24, world engine 32)

The three points point 2 of § 7 left open, settled with the user before the code.

- **The contract** keeps its type and values. The imposed share of 0 is documented as "not solved here"; the world reads the kind and the inventory.
- **The relief** (#846) is that of a dry world for every liquid but water. Only water makes granite and continents (Campbell & Taylor 1983, abstract at second hand), and Titan's hypsogram is "unimodal and strikingly narrow compared with the terrestrial planets" (Lorenz et al. 2011, abstract).
- **The climate** was solved without the sea. Two things change in the world. The ice edge is that of water, so the sea of another liquid gets no sea ice. The temperatures are measured from the mean height of the surface, not from the sea: the sea of the `titan-like` moons lies about 1.8 to 3.6 km below that mean, and measured from it the lapse rate would cool the whole body (by about 1.8 K, estimated by hand for Titan's air). The seasonal swing needs nothing: on the 28 bodies with such a sea found in seeds 1 to 16 of `titan-like`, `triton-like` and `lava-world` and seeds 1 to 10 of `super-earth`, the ice edge is global, and land and sea swing alike.

Densities: 451.48 kg/m³ (methane) and 867.22 kg/m³ (nitrogen), at their triple points (NIST Chemistry WebBook).

Measured on system engine 106 unless the row says otherwise, for the 16 `titan-like` moons with Titan's radius:

| Relief, grid | Sea, median | Range |
| --- | --- | --- |
| Wet path, 60 km (probe) | 0.78 % | 0.46 to 1.47 % |
| Dry path, 60 km (probe) | 0.89 % | 0.51 to 1.53 % |
| Dry path, 15 km (the code) | 0.82 % | 0.48 to 1.22 % |
| Dry path, 15 km, system engine 107 (#1431) | 0.86 % | 0.61 to 1.22 % |
| Dry path, 15 km, system engine 109 (#1451) | 0.85 % | 0.60 to 1.22 % |
| Titan, observed | 0.83 % | |

At 15 km, on engine 106, the volume is held exactly on 13 of the 16 moons. On the other three it is missed by 4 to 11 % (on engine 107, three moons, by 0.6 to 11 %, and `triton-like` seed 8 by 16 %), where a sill drowns. The volume of the largest set can also fall, when a broad shallow set overtakes a deep one: the code keeps the fullest level met before. That changes none of the 22 bodies measured at 15 km (`titan-like` and `triton-like`, seeds 1 to 16). The map's mean temperature equals the system's on every one.

## 8. Departures and limits

- The erosion of the probe of § 5 ran with engine 30's level. Measured again with B in the code (world engine 31), before and inside the erosion, at 15 km: the miss is 0.00 / 0.02 points on `earth-like` worlds and 0.00 / 10.15 on `super-earth` worlds (median / max), 3 of the 15 over a point; the `super-earth` sea holds 0.73 of the inventory at the median.
- That measure showed that the erosion's breach fills large overflowing basins with rock taken from nowhere, 605 m averaged over the sphere on `super-earth` seed 11 at 15 km, 589 m at 60 km. It does the same under rule A (585 m at 60 km), whose rising level hid it: #1468.
- Under B at a jump the sea can hold more area than the climate read, by 10.2 points at most at 15 km (seed 1, engine 31).
- B still does not conserve water: see the first bullet (0.68 with engine 30's level in the probe of § 5).
- The perched lakes of Titan need a methane balance, which this study does not cover.
- One density per liquid: the mixing of methane, ethane and nitrogen is ignored.

## 9. Searched and not found

- A law from a hydrocarbon inventory to a covered area.
- A source on the area of nitrogen seas. Past liquid nitrogen on Pluto is contested.
- A published total of Earth's land under sea level that is detached from the ocean.

## Sources

- Birch, Hayes & Perron (2025), arXiv:2502.02556. Full text.
- Campbell & Taylor (1983), "No water, no granites - no oceans, no continents", *Geophysical Research Letters* 10, 1061, doi:10.1029/GL010i011p01061. Abstract, at second hand.
- Charette & Smith (2010), "The volume of Earth's ocean", *Oceanography* 23(2), 112–114. Cited through `docs/science`, not read again.
- Fan, Meng & Saberi (2019), arXiv:1809.00256. Full text.
- Gauvain et al. (2026), arXiv:2603.04206. Full text.
- Guimond et al. (2022), arXiv:2201.05636, and (2025), arXiv:2512.09785. Full text.
- Hayes (2016), "The lakes and seas of Titan", *Annual Review of Earth and Planetary Sciences* 44, 57, doi:10.1146/annurev-earth-060115-012247. Full text.
- Hayes et al. (2017), *Geophysical Research Letters* 44, 11745. Abstract only.
- Landais, Schmidt & Lovejoy (2019), arXiv:1902.00047. Full text.
- Lorenz et al. (2011), "Hypsometry of Titan", *Icarus* 211, 699, doi:10.1016/j.icarus.2010.10.002. Abstract only.
- NIST Chemistry WebBook, liquid methane and liquid nitrogen at their triple points.
