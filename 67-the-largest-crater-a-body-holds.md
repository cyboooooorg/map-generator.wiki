# Study: the largest crater a body can hold (issue #1146)

Status: option C decided by the user on 2026-12-08 (§ 5).

## Purpose and method

The crater draw (`crates/world/src/relief/craters.rs`, `field`) draws
diameters by octave, from the smallest a cell resolves up to the octave
`floor(log2 R)`, R the body's mean radius in km. On the Moon (1737.4 km)
the largest crater stays under 2048 km, 1.18 R, so no basin of South
Pole–Aitken's size can be drawn (Wiki study 66); on another body the cap
jumps by a factor 2 at each power of 2 of R (from about R just below a
power of 2 to about 2 R just above one). No source gives this rule. This
study asks what does set the largest crater on a body.

Papers were read in full text unless marked "abstract" (the abstract or
a search summary of it) or "secondary" (a value quoted by another text).

## 1. The largest basins observed

Radii: NASA NSSDC fact sheets (Moon 1737.4, Mercury 2439.7, Mars
3389.5 km) and JPL SSD satellite physical parameters (Callisto 2410.3,
Mimas 198.2, Tethys 531.1, Iapetus 734.3 km). Diameters are secondary
(Wikipedia's "List of largest craters in the Solar System" and the
papers it cites) unless marked.

| Body | Basin | D (km) | R (km) | D / R |
| --- | --- | --- | --- | --- |
| Moon | South Pole–Aitken | 2400 (a) | 1737.4 | 1.38 |
| Mercury | Caloris | 1550 | 2439.7 | 0.64 |
| Mars | Hellas | 2300 | 3389.5 | 0.68 |
| Mars | Utopia (buried) | 3300 | 3389.5 | 0.97 |
| Vesta | Rheasilvia | about 500 (b) | about 263 | about 1.9 |
| Tethys | Odysseus | 445 | 531.1 | 0.84 |
| Mimas | Herschel | 139 | 198.2 | 0.70 |
| Iapetus | Engelier | 504 | 734.3 | 0.69 |
| Callisto | Valhalla | 360 (central zone) | 2410.3 | 0.15 |

(a) Garrick-Bethell & Zuber 2009, read. (b) O'Brien et al. 2011, read;
Vesta's radius is secondary.

Mars's Borealis basin, if it is one, is an ellipse of about 10,600 by
8,500 km (Andrews-Hanna et al. 2008, abstract), 2.5 to 3.1 R, from an
impactor of 1600 to 2700 km (Marinova et al. 2008, abstract).

The largest basin observed ranges from 0.15 R to about 1.9 R: it is not
a fixed share of the radius.

## 2. What limits it

- **Disruption.** Leliwa-Kopystynski, Burchell & Lowen 2008 (Icarus
  195, 817; abstract): 21 of the largest structures on 13 satellites
  and 8 asteroids, R from 0.7 to 265 km; a body keeps a crater up to
  about 1.2 R if icy, 1.6 R if rocky, before it shatters; ice targets in
  the laboratory at 1 to 3 km/s give 1.64 R. Their table was not
  obtained. Rheasilvia, about 1.9 R by O'Brien et al.'s 500 km and a
  263 km radius, lies above the 1.6 R; whether their set holds Vesta,
  or measures D differently, is not known.
- **The flux.** Minton et al. 2015 (Icarus 247, 172; read,
  arXiv:1408.5304) draw basins from an impactor population without any
  cap, and constrain the runs by observation ("we must produce no more 1
  basin with Dc>1200 km"); "to make a basin larger than the ~1200 km
  Imbrium basin requires an impactor of ~30 to 300 km". The largest
  crater is the largest the flux draws.
- **Geometry.** A crater measured along the surface cannot exceed half
  the circumference, π R (our arithmetic); Borealis comes close.

## 3. Reading

The rule the engine uses has no physical base: the observed maxima are
set by the flux, which our draw already follows octave by octave, and
bounded by disruption, which the literature puts near 1.2 R (ice) and
1.6 R (rock) on small bodies, from an abstract. A surface older than
the draw's (South Pole–Aitken predates the 3.99 Ga analogue surface,
study 66) is a separate question: the age, not the cap, decides how
many basins of 1000 km or more form.

## 4. Searched and not found

- Leliwa-Kopystynski et al. 2008's full text and table (paywalled; the
  CORE copies refuse); the user has no access.
- Schenk et al. 2012 (Rheasilvia) and Russell et al. 2012 (Vesta's
  radius) in full text.
- A disruption limit for large bodies held by gravity rather than
  strength (Moon, Mercury, Mars): the 1.6 R is measured on bodies under
  265 km.

## 5. Options

- **A.** Draw up to the disruption limit (1.6 R rocky, 1.2 R icy), the
  flux deciding what forms: sourced to an abstract only, and the
  limit's validity on bodies held by gravity is not known.
- **B.** Draw up to the geometric limit π R and let the flux decide
  alone: no calibration, but the draw may then form basins larger than
  any observed on a body of that size.
- **C.** Keep the octave rule, documented as a calibration, until the
  table of Leliwa-Kopystynski et al. is read.

Any of A or B changes the worlds of the rocky and icy archetypes
(larger basins on some seeds); not before the #866 reference.

**Decision (user, 2026-12-08): C.**

## Sources

- Andrews-Hanna, J. C., Zuber, M. T. & Banerdt, W. B. 2008, Nature 453,
  1212, [doi:10.1038/nature07011](https://doi.org/10.1038/nature07011)
  (abstract).
- Garrick-Bethell, I. & Zuber, M. T. 2009, Icarus 204, 399,
  [doi:10.1016/j.icarus.2009.05.032](https://doi.org/10.1016/j.icarus.2009.05.032).
- JPL SSD, [planetary satellite physical parameters](https://ssd.jpl.nasa.gov/sats/phys_par/),
  read 2026-12-08.
- Leliwa-Kopystynski, J., Burchell, M. J. & Lowen, D. 2008, Icarus 195,
  817, [doi:10.1016/j.icarus.2008.02.010](https://doi.org/10.1016/j.icarus.2008.02.010)
  (abstract).
- Marinova, M. M., Aharonson, O. & Asphaug, E. 2008, Nature 453, 1216,
  [doi:10.1038/nature07070](https://doi.org/10.1038/nature07070)
  (abstract).
- Minton, D. A., Richardson, J. E. & Fassett, C. I. 2015, Icarus 247,
  172, [arXiv:1408.5304](https://arxiv.org/abs/1408.5304).
- NASA NSSDC [planetary fact sheets](https://nssdc.gsfc.nasa.gov/planetary/factsheet/),
  read 2026-12-08.
- O'Brien, D. P. et al. 2011, LPSC 42,
  [NTRS 20110023653](https://ntrs.nasa.gov/citations/20110023653).
- Wikipedia, [List of largest craters in the Solar System](https://en.wikipedia.org/wiki/List_of_largest_craters_in_the_Solar_System),
  read 2026-12-08 (secondary).
- Study 66, issues #1127, #1146.
