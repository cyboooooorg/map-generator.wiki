# Study: Mercury's span at the census grid (issue #1157)

Status: option A decided by the user on 2026-12-09.

## Purpose

The crater census (`craters_census.rs`) bounds `mercury-like`'s median
span, measured on 15 km cells, between Mercury's 9.85 km (MLA, Zuber et
al. 2012, northern hemisphere) and the Moon's 19.9 km (LOLA, Smith et
al. 2010, 1/16° grid): two spans on fine grids. Study 70 found that a
15 km grid takes 1.7 km off the Moon's span. This study measures
Mercury's span on the census's cells.

## Method

- Data: USGS Astrogeology, *Mercury MESSENGER Global DEM 665m v2*
  (Becker et al. 2016), `Mercury_Messenger_USGS_DEM_Global_665m_v2.tif`,
  read 2026-12-09: 23040 × 11520 pixels, 64 pixels per degree,
  665.243 m per pixel, equirectangular, signed 16-bit heights in 0.5 m
  units above a 2439.4 km sphere, no-data −32768 (none found).
- Cells: means of 23 × 23 pixels, 15.30 km at the equator, narrower in
  longitude towards the poles (equirectangular); the partial blocks at
  the grid's edges are kept. Same method as study 70's 8 × 8 LOLA cells.
- A stdlib Python script reading the strips directly (not committed).

## Results

| Grid | High (lat, lon) | Low (lat, lon) | Span |
| --- | --- | --- | --- |
| 665 m, global | +4.50 km (2.4°S 350.5°E) | −5.38 km (27.6°N 57°E) | 9.88 km |
| 665 m, north | +4.32 km (4.6°N 352.6°E) | −5.38 km | 9.70 km |
| 15.3 km, global | +4.11 km (14.4°N 341°E) | −5.34 km (27.7°N 57°E) | 9.45 km |
| 15.3 km, north | the same | the same | 9.45 km |

- The global span on the DEM's own grid, 9.88 km, is Becker et al.'s
  9.86 km to within 0.02 km.
- The lowest point (27.6°N 57.0°E) is a broad low: averaging raises it
  by 0.05 km. The highest is a narrow peak: the 15 km cells take
  0.39 km off it.
- A 15 km grid takes 0.43 km (4.4 %) off Mercury's span from its
  665 m grid, against 1.7 km (8.7 %) off the Moon's from LOLA's 1.9 km
  grid (study 70).
- The northern hemisphere spans 9.70 km on this DEM, against Zuber et
  al.'s 9.85 km from the laser altimeter alone over the same hemisphere:
  the DEM merges stereo images with the altimetry, and its northern
  extremes differ. On 15 km cells the north and the whole planet share
  their extremes.

## Reading

On the census's own cells the bounds would be Mercury's 9.45 km and the
whole Moon's 17.96 km (study 70), against 9.85 and 19.9 km today.
`mercury-like` spans 13.01 km (median of seeds 1–32, main 21489f87):
inside both pairs, 38 % above Mercury's 15 km span instead of 32 %
above its fine-grid one.

## Options

- **A.** Bound `mercury-like` between Mercury and the whole Moon on
  15 km cells, 9.45 and 17.96 km: the census then compares like with
  like on both sides, and the Moon analogue's reference (15.27 km,
  study 70) already is.
- **B.** Keep 9.85 and 19.9 km, documented as fine-grid spans: the test
  passes either way, and the gap is noted.

**Decision (user, 2026-12-09): A.**

## Sources

- Becker, K. J. et al. 2016, "First global digital elevation model of
  Mercury", LPSC 47, abstract 2959; USGS Astrogeology,
  [Mercury MESSENGER Global DEM 665m v2](https://astrogeology.usgs.gov/search/map/mercury_messenger_global_dem_665m),
  read 2026-12-09.
- Zuber, M. T. et al. 2012, Science 336, 217,
  [doi:10.1126/science.1218805](https://doi.org/10.1126/science.1218805).
- Study 70; issues #1147, #1157.
