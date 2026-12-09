# Study: the Moon's span at the census grid (issue #1147)

Status: option A decided by the user on 2026-12-08.

## Purpose

The crater census compares the Moon analogue's median span, measured on
15 km cells, with LOLA's 19.9 km (Smith et al. 2010), measured on a
1/16° grid (about 2 km). Refitting the rock strength on Earth's central
transition (study 68, option A1) brings the analogue's transition to
18.3 km, near the Moon's own, and its span falls from 17.26 to 14.12 km,
29 % under 19.9 km. The analogue cannot draw South Pole–Aitken (SPA,
study 67, option C), which holds the Moon's lowest point (study 66). Study
66 found no published span of the Moon without SPA. This study measures
it from the LOLA grid, at the grid LOLA was published on and at the
census's 15 km.

## Method

- Data: LOLA gridded topography `LDEM_16.IMG` (16 pixels per degree,
  1895 m per pixel at the equator, heights in 0.5 m units above a
  1737.4 km sphere), PDS Geosciences Node, LRO LOLA RDR v1, read
  2026-12-08. NASA data, public domain.
- SPA: masked as every pixel within a great-circle distance of its
  centre, 53°S 191°E (Garrick-Bethell & Zuber 2009, whose ellipse
  measures 2400 by 2050 km). Masks of radius 1025 km (half the minor
  axis), 1200 km (half the major axis) and 1500 km give the same
  extremes on the 16 ppd grid.
- Coarser cells: means of k × k pixels (k = 4: 7.6 km; k = 8: 15.2 km
  at the equator, narrower in longitude towards the poles, the grid
  being equirectangular).
- A Python script of about 30 lines (not committed: it reads the grid
  directly; the method above repeats it).

## Results

| Grid | Whole Moon: high / low / span (km) | Outside SPA: low / span (km) |
| --- | --- | --- |
| 16 ppd (1.9 km) | +10.69 / −8.98 / 19.67 | −6.56 / 17.25 |
| 4 × 4 (7.6 km) | +10.43 / −8.61 / 19.04 | −5.94 / 16.37 |
| 8 × 8 (15.2 km) | +9.69 / −8.27 / 17.96 | −5.58 / 15.27 |

- At 16 ppd the extremes are Smith et al.'s points (5.4°N 201.3°E;
  70.3°S 187.5°E, in Antoniadi); the span is 19.67 km against their
  19.90 km on the same 1/16° grid (their own gridding).
- The highest point lies outside SPA at every grid; the lowest outside
  SPA lies at 46.1°N 110.3°E (16 ppd) or 63.8°N 93.8°E (15 km).
- SPA adds 2.4 to 2.7 km to the span; the coarser grid takes 1.7 to
  2.0 km off it.

## Reading

The census compares two different measures: a span on 15 km cells and
one on 2 km cells. At the census's own grid the Moon spans 17.96 km,
15.27 km without SPA.

| Moon analogue | Against 19.9 (today) | 17.96 (15 km) | 15.27 (15 km, no SPA) |
| --- | --- | --- | --- |
| main, 12.5 MPa: 17.26 km | −13 % | −4 % | +13 % |
| A1, 9.2 MPa: 14.12 km | −29 % | −21 % | −7.5 % |

## Options

- **A.** Compare the analogue with the Moon at 15 km without SPA,
  15.27 km, inside the census's ±15 %: the analogue has no SPA to draw
  (option C of study 67), so the census then asks what it can hold.
- **B.** Compare it with the whole Moon at 15 km, 17.96 km: the
  analogue lies 21 % under it with A1, out of the window.
- **C.** Keep 19.9 km: out of the window with A1.

Mercury's 9.85 km (MLA) is also a fine-grid span; at 15 km it would be
lower, and `mercury-like` (13.21 km with A1) further above it. Not
measured here; study 71 measures it on 15.3 km cells of the USGS global
DEM: 9.45 km.

**Decision (user, 2026-12-08): A.**

## Sources

- Garrick-Bethell, I. & Zuber, M. T. 2009, Icarus 204, 399,
  [doi:10.1016/j.icarus.2009.05.032](https://doi.org/10.1016/j.icarus.2009.05.032).
- LRO LOLA team, LOLA gridded data records, `LDEM_16`,
  [PDS Geosciences Node](https://pds-geosciences.wustl.edu/lro/lro-l-lola-3-rdr-v1/lrolol_1xxx/data/lola_gdr/cylindrical/img/),
  read 2026-12-08.
- Smith, D. E. et al. 2010, GRL 37, L18204,
  [doi:10.1029/2010GL043751](https://doi.org/10.1029/2010GL043751).
- Studies 66, 67, 68; issues #1127, #1146, #1147.
