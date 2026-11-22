# Relief study (W2)

Where the numbers of the relief come from. The full study, with its
tables, scripts and the retained values, is in the repository:
[`docs/superpowers/studies/2026-11-22-relief/`](https://github.com/cyboooooorg/map-generator/tree/main/docs/superpowers/studies/2026-11-22-relief).
The laws are in `science::relief`, the passes in `world::relief`; the
reference pages are `docs/science/mountains-and-gravity.md`,
`plate-tectonics.md` and `volcanoes.md`.

## What was built

A body's height above sea level on the cube-sphere grid, from the
physical forcings of its timeline (radius, gravity, tectonic regime,
heat flux, liquid) and never from what the central object is. Passes, in
order: continents (fractal noise, crust line, Airy step, continental
slope), plate boundaries (trenches, arcs, rifts, ridges, orogens),
mountains (ridged noise), volcanoes, then sea level as an area quantile.

## Findings, by theme

- **Spectrum.** Earth's Hurst exponent above 10 km is 0.479 and Mars's
  0.53 (Landais, Schmidt and Lovejoy 2019); the legacy's persistence of
  0.5 meant H = 1, too smooth. The noise has lacunarity 2 and persistence
  2^-H, from a wavelength of one radius down to two cells.
- **Amplitude.** The statistic is the mean Haar fluctuation at 100 km,
  measured per province on ETOPO 2022: 131 m on land and 246 m on the sea
  floor (windows wholly in them); 233 m on Mars (MOLA). The noise is
  scaled on its own measured Haar fluctuation, never on a standard
  deviation.
- **Crusts.** Thick-crust share 41 % (Earth, Cogley 1984) or 58 % (Mars,
  Marinova et al. 2008); Airy's balance gives 5.53 km (Earth, PREM
  mantle) and 4.46 km (Mars) between the crusts; the continental slope is
  2.4 degrees (ETOPO 2022).
- **Plates.** 8 to 14 plates with Sornette and Pisarenko's area law;
  speeds 2.6 to 7.9 cm/yr (Zahirovic et al. 2015); trenches 0.9-4.7 km
  deep (Zhang et al. 2018); arcs 105 km over the slab (Syracuse and Abers
  2006); Altiplano 3.65 km over 350-400 km (Allmendinger et al. 1997);
  Tibet 5 km (Royden et al. 2008); ridges after Parsons and Sclater
  (1977) above the floor 70 Ma old.
- **Volcanoes.** Intensity from the heat flux between Earth's
  0.087 W/m2 and a heat pipe's 2.5 W/m2; cone aspect 0.01-0.1 (Grosse and
  Kervyn 2018); at most 22 km on Mars (Plescia 2004), scaled by gravity.
- **Gravity.** What loads the crust scales by min(g0 / g, 2.49); the
  floating crust and the ridges do not.

## Choices of the design and calibrations

Calibrations (a `Calibration:` doc comment, a search log): the regime to
analogue map, the volcanic intensity curve, the cone
size draw and spacing, the arc cone density, island-arc uplift, the
collision orogen width, rift shoulders and axes, the relief and arc
convergence thresholds, `PLATE_WEIGHT` (not fitted yet), the slab-pull
ramp, the Andean plateau placement (starts at the arc, 375 km wide,
bounded by the Altiplano), and the ported legacy `HIGHLANDS` and
`DRY_PLAINS`. Definitions: 4 strength levels and 3-sigma reaches for the
boundary relief.

## Measured, not used: the outer scale

The mean Haar fluctuation was measured to half the circumference on whole
meridian great circles. It peaks and turns over at 1600 km on Earth's sea
floor (607 m) and 4800 km on its land (1002 m); Mars's whole surface and
lowlands never turn over. Starting each province's noise at these scales
was tried and dropped: it lowered the share of sea floor deeper than 6 km
only from 17-20 % to 15-17.5 % and broke Earth's H (0.36-0.41 against
0.479). The noise starts at one radius.

## Where W2 departs

Printed by the census, not asserted (seeds 1 to 3, 60 km cells):

| Measure | Published | Model | Missing process |
| --- | --- | --- | --- |
| Land under 500 m | 56 % | 20-23 % | erosion and sedimentation |
| Land above 2 km | 10.85 % | 24-29 % | erosion |
| Land above 4 km | 1.77 % | 6-9 % | erosion |
| Sea floor deeper than 6 km | 1.02 % | 17-20 % | sea-floor age-depth |
| Mars highland share | 0.58 | 0.51-0.52 | the Mars dichotomy |
| Mars H | 0.53 | 0.43-0.47 | the Mars dichotomy |

Asserted and met: the land share, over 70 % of the sea floor deeper than
1 km, Venus within 1 km (over 80 %), no saturation at 3 g and 0.2 g,
Earth's H within 0.08 of 0.479, determinism.

`COLLISION_SIGMA` could not be fitted on the land above 2 km within its
bounds (210-600 km): the mean over seeds is 21.5 % at 210 km and 34.4 % at
600 km, still 18.5 % at an out-of-bounds 100 km. The width of the
collision ranges is not what sets that share. Slow ridges (under about
1.5 cm/yr) get no relief at 4 levels, which Gakkel contradicts.
