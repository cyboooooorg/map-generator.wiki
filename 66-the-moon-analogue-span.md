# Study: what the Moon analogue's relief span measures (issue #1127)

Status: option A decided by the user on 2026-12-08 (§ 5). Superseded in
part: #1147 refitted the rock strength (study 68), so the analogue's
transition is 18.3 km, not 24.8, and its span 14.1 km; the census now
compares it with the Moon on 15 km cells outside South Pole–Aitken
(study 70).

## Purpose and method

The tier-3 census `impact_shaped_worlds_span_between_mercury_and_the_moon`
(`crates/regression/tests/craters_census.rs`) builds a Moon analogue: a
`mercury-like` planet's state given the Moon's gravity, radius, impact
flux and crater scale, its terrain aged 3.99 Ga (the age at which the
lunar chronology gives Head et al. 2010's 5,185 craters of 20 km or
more). Its median relief span over seeds 1 to 32 at 15 km is 17.26 km,
13 % under the Moon's 19.9 km (LOLA, Smith et al. 2010), inside the
census window of ±15 % by 1.7 points (#1117). This study asks where the
gap comes from: the crater population, the basin depths or the cap on
the relief before the craters (#1056).

The engine was measured with a probe on main c26fee0b: for every seed,
the cell of the highest and of the lowest point and the craters that
set it, the crater field, and the depths the model gives. Papers were
read in full text unless marked "abstract".

## 1. What sets the Moon's span

- **Smith et al. 2010** (GRL 37, L18204, § 7.1): "The highest elevation
  is 10.7834 km at 201.378°E, 5.401°N, and the lowest elevation of
  −9.117 km lies at 187.5074°E, 70.360°S within the Antoniadi crater";
  § 6: "Antoniadi's low elevation, explainable in part by its location
  on the floor of the South Pole-Aitken basin".
- **South Pole–Aitken (SPA).** Garrick-Bethell & Zuber 2009 (Icarus
  204, 399): its iron and thorium are "well described by ellipses with
  axes measuring 2400 by 2050 km and centered at 53°, 191°E". Smith et
  al. 1997 (JGR 102, 1591; Clementine): "diameter of 2250 km, a
  rim-to-floor depth of 8.2 km". Neumann et al. 2015 (Sci. Adv. 1,
  e1500852, Table 1) list it as the largest and oldest basin, 2400 km.
  Its age from samples and crater counts is 4.25 to 4.33 Ga (secondary
  reads, not checked in full), older than the analogue's 3.99 Ga.
- **The highest point** lies about 58° from SPA's centre (our
  arithmetic), some 500 km beyond its main ring, in the farside
  highlands; no paper read ties it to SPA.
- **Basins.** Neumann et al. 2015 Table 1 (our tally, to recount before
  any use as a target): about 74 basins of 200 km or more, 43 of 300 km,
  20 of 500 km, 3 of 1000 km (Crisium 1076, Imbrium 1321, SPA 2400).
  Fassett et al. 2012 (JGR 117, E00H06): 30 basins of 300 km or more.

The Moon's lowest point is inside a basin of 2400 km older than 4.2 Ga.

## 2. What sets the analogue's span

Measured over seeds 1 to 32 (median 17.26 km, the census's value):

- **No basin reaches SPA's size.** Crater diameters are drawn by octave
  up to `floor(log2 R)` with R the body's radius in km
  (`crates/world/src/relief/craters.rs`, `field`): at the Moon's
  1737 km, the largest crater stays under 2048 km. At 3.99 Ga the
  chronology forms about 1.1 craters of 1024 km or more over the whole
  Moon; 22 seeds of 32 draw one. The largest crater drawn has a median
  of 1177 km. The span grows with it (r = 0.54): 17.8 km for the seeds
  with a crater of 1024 km or more, 15.6 km for the others.
- **Basins are shallower than medium craters.** Basins of 460 to
  2000 km get 5.2 to 6.4 km from rim to floor (Williams & Zuber 1998's
  lunar fit through `science::craters::basin_share`), against 6 to
  8.5 km for complex craters of 100 to 340 km. The analogue is drawn as
  a planet, whose rock strength puts the simple-to-complex transition at
  24.8 km instead of the Moon's 15 (`ROCK_STRENGTH`; a known departure,
  page "Impact craters": moons keep the lunar law), so its complex
  craters are deeper than Pike's lunar fit (5.19 km at 64 km against
  3.65; 7.31 km at 200 km against 5.14).
- **The extremes are nested craters.** On nearly every seed the lowest
  point is the floor of a 60 to 240 km crater dug into an older floor,
  and the highest point a rim of 120 to 500 km on older rims or ejecta.
  No basin sets an extreme by itself: a basin floor sits 3 to 4 km below
  its surroundings.
- **The noise cap barely matters.** `noise_cap_km` (6.72 km for the
  analogue) scales the relief before the craters by about 0.46; the
  craters alone give a median span of 16.56 km, the capped noise adds
  about 0.7 km.

## 3. Reading the gap

The census compares an analogue that cannot hold an SPA with a span the
Moon owes in part to SPA, and the analogue reaches 87 % of it through
complex craters deeper than the Moon's. Correcting the transition alone
(24.8 to 15 km) would make those craters shallower and the span shorter;
allowing a larger basin would need a source for the largest basin a body
can hold and a surface older than 3.99 Ga. The −13 % is therefore not one
miscalibrated value: it is the sum of a missing feature (SPA) and an
excess (deep complex craters).

## 4. Searched and not found

- Williams & Zuber 1998's full text (Icarus 131, 107): the abstract
  gives 29 craters and basins and the fit; its range and the depths of
  the largest basins were not read.
- A LOLA-era rim-to-floor depth of SPA (Clementine's 8.2 km is the one
  read).
- The Moon's span without SPA: no paper gives the deepest point outside
  it.
- A source for the largest crater a body can hold, against its radius.

## 5. Options

- **A.** Keep the census and its window; document what it measures and
  file the two departures it rests on (the largest crater tied to the
  radius, the planets' transition at the Moon's gravity).
- **B.** Build the analogue as a moon (lunar transition at 15 km) and
  measure it; the span would likely fall, and the window would then be
  the user's call.
- **C.** Allow larger basins on an older surface: needs the sources of
  § 4 first.

**Decision (user, 2026-12-08): A.**

## Sources

- Fassett, C. I. et al. 2012, JGR 117, E00H06,
  [NTRS 20130014881](https://ntrs.nasa.gov/citations/20130014881).
- Garrick-Bethell, I. & Zuber, M. T. 2009, Icarus 204, 399,
  [PDF](https://people.ucsc.edu/~igarrick/pubs/Garrick-Bethell_and_Zuber_2009.pdf).
- Head, J. W. et al. 2010, Science 329, 1504,
  [doi:10.1126/science.1195050](https://doi.org/10.1126/science.1195050).
- Neumann, G. A. et al. 2015, Sci. Adv. 1, e1500852,
  [PMC4646831](https://pmc.ncbi.nlm.nih.gov/articles/PMC4646831).
- Pike, R. J. 1977, in *Impact and Explosion Cratering*, 489, as cited
  in the page "Impact craters".
- Smith, D. E. et al. 1997, JGR 102, 1591,
  [NTRS 19980018849](https://ntrs.nasa.gov/citations/19980018849).
- Smith, D. E. et al. 2010, GRL 37, L18204,
  [doi:10.1029/2010GL043751](https://doi.org/10.1029/2010GL043751).
- Williams, K. K. & Zuber, M. T. 1998, Icarus 131, 107,
  [doi:10.1006/icar.1997.5856](https://doi.org/10.1006/icar.1997.5856)
  (abstract).
- Study 08 (geology), issues #1056, #1117.
