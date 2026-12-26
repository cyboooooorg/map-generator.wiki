# 88. A depression hierarchy for the lakes, filled under an evaporation balance

Issue #1313 (track T1, #603): a literature study written before the code (CLAUDE.md, No invented data, rule 1). It extends [study 80](80-flow-routing-and-runoff) § 8 (lakes on the map) and § 8.4 (the closed lake's balance on its own cells). The reader's page is `docs/science/rivers-and-lakes.md`, "Where a lake stands".

## 1. The question

The map lays one lake per depression of the priority-flood (`world::surface::drainage::Drainage::floors`). It sizes that lake from all the water the floor receives and floods it from the floor's single lowest cell (study 80 § 8.2). Barnes, Callaghan & Wickert (2021) fill each sub-depression from its own water and merge two of them only when both are full. On the map, water that reaches a second sub-pit, behind a saddle the lake does not reach, is counted in the one lake.

Two questions:

1. How is a depression hierarchy built, and how does Fill–Spill–Merge (FSM) move water through it?
2. Barnes et al. route a given volume and leave evaporation out. How does the map's steady balance (Huybers, Rupper & Roe 2015; study 80 § 8.4) combine with the merge rule?

## 2. The measured effect

A throwaway probe was run on 2026-12-18 (main 940ff04d, world engine 26; [issue comment](https://github.com/cyboooooorg/map-generator/issues/1313#issuecomment-7838899205)). It used the earth-like reference world at 60 km and 15 km. It built each floor's hierarchy, ran FSM with the map's own area balance, and compared the result with the current lakes.

| | 60 km | 15 km |
| --- | --- | --- |
| Closed lakes (non-empty) | 97 | 722 |
| … with more than one pit under the lake's level | 28 (29 %) | 222 (31 %) |
| … that FSM lays differently | 33 (34 %) | 243 (34 %) |
| One lake where FSM has two or more | 8, 38 % of the closed lakes' area | 87, 74 % |
| Sub-pits with water that the current lakes miss | 39, 15 % of the closed area | 607, 16 % |
| Closed lake area, current → FSM | −4 % | −5 % |
| Closed lake cells that change | 45 % | 59 % |
| Floors that change from holding to overflowing | 0 | 0 |

The total area barely moves, but more than half of the closed lake area changes place at 15 km. The largest closed lakes are the ones affected. No floor changes its choice between holding and overflowing, so the erosion's `holds` would not change (§ 6). The probe did not test the other way, a floor going from overflowing to holding; § 4.3 argues it cannot happen. One world and one seed.

## 3. What the sources say

### 3.1 The depression hierarchy (Barnes, Callaghan & Wickert 2020)

- Structure (§ 2): "The depression hierarchy consists of a forest of binary trees". "The leaves of the trees are the smallest, most deeply nested depressions [...] During flooding, these would fill first. Non-leaf nodes are formed when two depressions overflow into each other", the node being "termed a “parent”".
- Outlet (§ 3.3): where two depressions meet, "The higher of the two is the outlet cell, and its elevation is the depression's spill elevation (that is, the elevation to which water must rise in order to flow out of the depression)". Among several outlets between the same two depressions, "lower outlets overwrite higher ones such that only the lowest is retained" (§ 3).
- Construction (§ 3.4): "We now sort the outlets in order of increasing elevation and loop over them", joining the roots of the two trees an outlet links unless they are already one meta-depression. A disjoint set holds the roots, without union by rank, which "discards information that is critical to building a depression hierarchy". The whole algorithm "runs in O(N) space and time" (§ 4).
- Flats (§ 3.3): when "two cells have the same elevation the cell added most recently is popped first. Therefore, the first cell found in a flat greedily labels every other cell": a flat is one depression.
- The paper says nothing of evaporation or of a water balance.

### 3.2 Fill–Spill–Merge (Barnes, Callaghan & Wickert 2021)

- Water to the pits (§ 3.1): flow accumulation along the hierarchy's flow directions, until "the accumulated flow reaches the pit cell of a depression"; then "all of the flow-accumulated water in the pit cell is moved into the pit cell's associated leaf depression".
- The order (§ 3.2): a post-order traversal, so "leaves get processed before their parents". An outer traversal finds the depressions with excess water. An inner traversal moves the excess, which "can go to one of three places: the depression itself, its sibling, or its parent".
- Where an overflow goes (§ 2.1): "When a depression spills, its water passes into the subtree rooted by its sibling", and "the water would move downslope from the spill cell into whichever leaf depression of the sibling is geographically proximal to the spill cell". The pointers to that leaf are the geolinks. The inner traversal (§ 3.2, steps 3 and 4) goes to the geolinked leaf while the sibling is not full, and to the parent once it is.
- Merging (§ 2.1): a parent has water "only if both of its children are completely full"; "Parents whose children are not both filled with water will have a water volume equal to zero".
- The flood on the map (§ 3.3) is the priority-queue traversal study 80 § 8.2 already uses.
- No mention of evaporation, a negative runoff or a steady state in the text read (§§ 1–3).

### 3.3 FSM with evaporation, at steady state (Gauvain et al. 2026)

Gauvain, Forget, Turbet, Clément, Lange & Vandemeulebrouck (2026) build a global hydrological model for Mars on exactly these two papers: "we used the Depression Hierarchy algorithm (Barnes et al., 2020) to calculate the binary tree" (§ 1.2). Overflow uses "The Pseudo-code 6.2 (OverflowInto) of the Fill-Spill-Merge algorithm from Barnes et al. (2021)" (§ 1.3.2). They add evaporation and iterate to a steady state:

- The balance of each depression (Eq. 7, citing Howard 2007 and Matsubara et al. 2011, 2013): `ΔV_i = Δt [ (A^w_i − A_i) P β + A_i P − A_i E ]`. Here `A^w_i` is the depression's watershed, `A_i` its lake and `β` the runoff fraction. This is Huybers et al.'s balance with the inflow `Q = β P (A^w − A)`.
- The water reaches the pits along D8 directions: "the water flow direction is defined by following the steepest slope calculated from the 8 neighboring cells" (§ 1.3.1).
- A full depression spills by FSM's rules; a depression's evaporation draws on the water of the depressions below it in the hierarchy (§ 1.3.3, Eq. 8).
- The steady state (Appendix B, Eq. 10 and 11): "for an isolated closed lake, the evaporation from the lake compensates for the precipitation falling on its watershed area", `E A_i = P A^w_i`. Then: "For a system of open lakes connected by overflow pathways, there is always a closed lake located downstream of the system". The open lakes stand at their maximum area, and the closed one takes the rest: `E (Σ_{i<n} A^max_i + A_n) = P Σ_i A^w_i`.
- Its limits (§ 1.1): water moves between depressions instantaneously, and "intra-watershed water routing is not explicitly simulated".

The article is a preprint (arXiv 2603.04206, 2026), under discussion at EGUsphere (doi:10.5194/egusphere-2025-4992); it is not yet peer-reviewed.

### 3.4 A chain of lakes on Earth (Menking & Anderson)

Menking & Anderson model the Owens River chain (Owens, China, Searles, Panamint, Manly), basins separated by bedrock sills. "When lake volume exceeds the maximum volume dictated by the spillway elevation, excess volume is transferred to the next lake in the chain"; "The overspilled volume represents the runoff into the next lake". Their balance is `dV/dt = α P A_B − E A_L + G_in − G_out ± V_spill` (their Eq. 1), and "For a steady state lake which is neither gaining nor losing water by spillover", `α P A_B = E A_L` (Eq. 2, after Benson & Paillet 1989). Two lakes that both reach their common sill join: "Searles then filled to the China Lake spillway at 665 m, and the two lakes coalesced, filling to an ultimate level of 690 m" (Fig. 3.2). "All of the lakes achieve steady-state volumes within a matter of decades" (abstract), so the steady state is the right frame for the map's climate.

This is chapter 3 of Menking's dissertation (University of California, Santa Cruz), read from a copy hosted by SERC (Carleton College). The dissertation's DTIC record (ADA334725) could not be fetched. No journal version was found.

Matsubara & Howard (2009, *Water Resources Research* 45, doi:10.1029/2007WR005953) apply a spatially explicit runoff, evaporation and lake-extent model to the Great Basin. It is cited by Gauvain et al. and by Belanger et al. (2022, *J. Quaternary Sci.* 37, 478) but was **not read**: the publisher's page refused access and no open copy gave text.

## 4. Combining the balance with FSM

### 4.1 The steady rule

Gauvain et al. (Appendix B) and Menking & Anderson (Eq. 2 with overspill) give the same steady state. A lake that does not reach its spill level has the balance's area. A lake that reaches it stands there and passes on the rest. On cells, with study 80 § 8.4's notation (`Q` the water reaching the node, `L` its lake's cells, `R_k` the runoff of cell `k`, `a_k` its area):

- A node's lake grows by the flood of § 8.2 while `Q − Σ_L R_k a_k ≥ Σ_L (E_k − P_k) a_k`, which is `lake_area` as today.
- A node whose flood covers all its cells is full. It passes on its surplus, `S = Q − Σ_L R_k a_k − Σ_L (E_k − P_k) a_k ≥ 0`, which is Gauvain et al.'s Eq. 11 with `P` and `E` per cell.

This is no new law. FSM's volume becomes the balance's area. A full node is FSM's "completely full". The surplus follows FSM's traversal: first to the sibling's subtree through the geolink, then, once every child is full, to the parent, whose lake continues the flood from its children's lakes with their pooled balance.

### 4.2 Why the volume is not needed

FSM moves volumes because it routes a given amount of water once. The map's lakes are steady, so only the area each lake needs to evaporate its inflow matters (study 80 § 8.2). A node is full when its flood covers its cells. The level of a lake is its highest cell, as today. The volume would only matter for a transient, which the map does not model.

### 4.3 What stays unchanged

- The floors, the filled levels and the routing outside the floors (`Drainage`) are unchanged. The hierarchy is built inside each floor only; the floor is the root of its tree. The sea plays the ocean's part, and the overflow of one floor to another runs as today through `Drainage::accumulate`. (Since world engine 33 an overflowing floor first pays its net evaporation: § 7 bis.)
- A floor overflows when all its nodes are full, so when the balance pooled over all its cells holds. The current flood gives the same pooled balance. The probe found no floor that changes from holding to overflowing (§ 2). A floor that overflows today has every node full, so it overflows under FSM too. Hence `holds`, the discharge (`through`), the closed catchments and the erosion (`erosion::Routing::holds`, `fill_lakes`) are unchanged.

## 5. The rule proposed for the map

1. **The hierarchy of a floor.** Its cells in ascending height (ties by index), joined by a disjoint set over the drainage's neighbours. A cell with no joined neighbour starts a leaf. A cell that joins two or more trees is their outlet: it creates their parent, at its height. This is Barnes et al.'s lowest outlet (§ 3.1), found by the ascending pass instead of a sort of the outlets. A flat is one node: trees that meet at their own height are folded together, Barnes et al.'s greedy label.
2. **The water to the pits.** Each floor cell passes the water it receives down to a pit before the traversal (Barnes 2021 § 3.1). **To decide:** single steepest descent, as Barnes et al. and Gauvain et al. use (D8), or Freeman's partition on the floor's heights, the map's routing law (`FREEMAN_EXPONENT`), which splits a cell's water between two pits on a divide.
3. **The traversal.** Post-order: each leaf floods from its pit with its own water (§ 4.1). A full child's surplus enters its sibling's subtree at the outlet cell and runs down to the pits there like any water (the geolink of § 3.2, generalised by point 2). Superseded in § 7: the outlet's partition shares the surplus among the unfull children, and each share runs down one steepest path to one pit, the geolink itself. When every child is full, the parent floods from their lakes with their pooled balance over its own cells. A full root overflows the floor as today.
4. **The lakes on the map.** Each non-empty node whose parent is empty is a lake: a closed lake if it is not full, and an open lake standing at its outlet if it is full and spills into its sibling. **To decide:** only closed lakes get salt today (study 80 § 8.1). A full sub-lake that spills is open (Menking & Anderson's Owens Lake, overflowing into China Lake), so it would get no salt.
5. **n children.** Barnes et al.'s trees are binary; on the map's 8-neighbour grid, one cell can join three trees. **To decide:** keep an n-ary parent (Barnes 2021 § 2.1: "the depression hierarchy could be generalized to n-ary trees"), or split it into binary merges at the same height.

## 6. Departures and limits

- Steady state only: no transient, no lake volume. This is the frame Menking & Anderson and Gauvain et al. reach, and the one the map already has.
- Gauvain et al. is a preprint and Menking & Anderson a dissertation chapter. Matsubara & Howard 2009, the peer-reviewed source of the overflow balance both cite, was not read.
- The probe's water went down a single steepest-descent path on each floor (point 2 is still open). A full node's surplus went to the lowest unfull sibling as a whole, without being split between grandchildren.
- The cost, not measured when this was proposed: the hierarchy is one ascending pass per floor (`O(n log n)` with the sort already done for `floors`). The traversal was not linear with the spill of point 3 of § 5: § 7 gives the measure, and the spill that replaced it.
- `Drainage::accumulate`'s `shortcut:` (late inflows between floors of one flat) is not touched: the hierarchy lives inside each floor. It is re-measured with the change, as #1302 asked.

## 7. Decided

The user decided on 2026-12-18 the three points left open, on the recommendations above:

1. The water runs down to the pits by Freeman's partition on the floor's heights (`Drainage::descent`, the map's routing law), not by a single steepest descent: one routing law on the map.
2. A full sub-lake that spills into its sibling is an open lake: no salt. Only a lake that does not reach its outlet is closed and salty.
3. A cell that joins three or more trees makes one parent with as many children (n-ary), not binary merges at equal height.

The code is world engine 27 (#1313). On the earth-like reference world (60 and 15 km) no cell of a parent lacked a neighbour below it, so the bench shortcut (`hierarchy::Floor::leaf`) never ran; nor did the outlet fallback of `spill` (an outlet touching an unfull child only at its own height), over 601 and 15 756 spills; and the build time did not move. The late inflows of `Drainage::accumulate`'s `shortcut:` (§ 6) were measured again on the same world, the erosion's steps included: none over 15 367 and 221 885 floor decisions.

A full hollow's spill first ran by Freeman's partition from the outlet down the whole subtree of each unfull sibling. On the oracle's super-earths (15 km, one floor of 1.6 million cells with 43 000 hollows and a hierarchy 13 000 deep, another of 245 000 cells and 6 700 hollows) the surplus split over hundreds of pits, each filling and spilling again: up to 6.8 million spills and 113 million cell visits for one floor, 8 to 11 s a floor, two such floors at every erosion step, so `test:heavy`'s oracle and erosion census ran past 8 500 s against about 2 900 s. With the user's agreement (2026-12-18) the spill now follows Barnes et al. (2021, § 2.1)'s geolink: the outlet still shares the surplus among the unfull children by its partition (point 1 above holds for the floor's water), and each child's share runs down its steepest descent to one pit. Those floors now take 0.85 s and 0.09 s (8 000 and 1 500 spills). The lakes of the earth-like reference world did not change (lake share of the land 0.0348 at 60 km and 0.0806 at 15 km, closed catchments 0.3445 and 0.3929, before and after), and neither fallback ran.

## 7 bis. The overflowing floors' net evaporation (2026-12-26, #1408)

§ 4.3 left the overflow of a whole floor unchanged: it passed on all the water it received, where a full depression inside a floor passes only its surplus (§ 4.1). Gauvain et al. (2026, Eq. 11) take the net evaporation off at every level. Since world engine 33 the root of a floor does too: it passes on $Q_{in} - (E - P) A_L$, its supply less the net evaporation of its whole area, in the discharge and in the erosion. The floors that hold, the closed catchments' rule and the sediment an overflowing lake passes on keep their rules.

Measured at 15 km on `main` at dc63ed21 (world engine 32), oracle seeds 1 to 16, medians, before the erodibility was refitted:

| | `earth-like` (16 seeds) | `super-earth` (10 seeds with rivers) |
| --- | --- | --- |
| Net evaporation of the overflowing floors, of the land's runoff | 4.0 % | 3.0 % |
| Overflowing floors, of the land | 1.5 % | 5.6 % |
| Land whose discharge falls by 10 % or more, relief unchanged | 1.8 % | 2.8 % |
| The same with the erosion on the reduced water too | 2.6 % | 9.5 % |

A few rivers lose most of their water: on `earth-like` worlds, the relief unchanged, the discharge at the cell that carries the most falls by 32 % in the median, 97 % at most (seed 2). The erodibility, fitted to Earth's rate, rises by 1.2 % at 15 km and 0.7 % at 60 km, since the rivers carry less water ([erosion](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/erosion.md)).

## Sources

1. Barnes, R., Callaghan, K. L., Wickert, A. D. (2020). Computing water flow through complex landscapes – Part 2: Finding hierarchies in depressions and morphological segmentations. *Earth Surface Dynamics* 8, 431–445. doi:10.5194/esurf-8-431-2020. Read, full text.
2. Barnes, R., Callaghan, K. L., Wickert, A. D. (2021). Computing water flow through complex landscapes – Part 3: Fill–Spill–Merge: flow routing in depression hierarchies. *Earth Surface Dynamics* 9, 105–121. doi:10.5194/esurf-9-105-2021. Read, §§ 1–3.
3. Gauvain, A., Forget, F., Turbet, M., Clément, J.-B., Lange, L., Vandemeulebrouck, R. (2026). A global high-resolution hydrological model to simulate the dynamics of surface liquid reservoirs: application on Mars. Preprint, arXiv:2603.04206; EGUsphere discussion, doi:10.5194/egusphere-2025-4992. Read, §§ 1–2 and appendix B.
4. Menking, K. M., Anderson, R. S. A model of runoff, evaporation, and overspill in the Owens River system of lakes, eastern California. Chapter 3 of K. M. Menking's PhD dissertation, University of California, Santa Cruz (DTIC ADA334725). Read, the copy hosted by SERC, Carleton College.
5. Huybers, K., Rupper, S., Roe, G. H. (2015). *Climate Dynamics*. [PDF](https://earthweb.ess.washington.edu/roe/GerardWeb/Publications_files/HuybersRupperRoe_Lakes_ClimDyn15.pdf). Via study [50](50-surface-layers) and study 80 § 8.4.
6. Matsubara, Y., Howard, A. D. (2009). A spatially explicit model of runoff, evaporation, and lake extent: application to modern and late Pleistocene lakes in the Great Basin region, western United States. *Water Resources Research* 45. doi:10.1029/2007WR005953. **Not read** (cited by 3).
