# Study 60: where a planet's limited water lies as ice (issue #1018)

## Question

The system spreads a planet's water as ice sheets of `ICE_SHEET_THICKNESS`
(1.94 km, Fretwell et al. 2013) and caps the ice by that reach
(`science::surface::cover`, "The ice reach" in
`docs/science/planet-atmospheres.md`). Before #1018 it applied the reach
as a uniform thinning: the area and the light of the climate's ice extent
were both multiplied by the reach, the published ice edge stayed the
uncapped one, and the energy balance's co-albedo "under ice" was diluted
by the reach too. A Mars-like whose climate is below the snowball
threshold (edge `Global`) but whose water reaches 2.1 % of the sphere was
thus a planet covered by a thin, dim ice; the map, which reads the edge,
iced all of its land when no water cycle ran.

Where does a limited water inventory lie, and how does it change the
ice-albedo feedback?

## Decision (user, 2026-12-06)

- **Option S, deep (S2).** The water's ice lies at the coldest end of the
  annual-mean zonal profile, as one region of the area its reach allows:
  polar caps when the poles are the colder end, an equatorial belt when
  the equator is (the orientation of the ice-free profile,
  `Annual::orientation`, study 42 § 10). The ice there is pure ice: the
  energy balance's co-albedo under ice is no longer diluted by the reach.
  The rest of the region the climate would ice is cold bare ground.
- **Two edges.** The system publishes the edge of its ice sheets (capped
  by the reach: land ice, the albedo) beside the ice line of its profile
  (where the annual-mean profile crosses the ice-line temperature: sea
  ice, which needs no ice sheet, and the ocean transport). The two are
  equal when the water reaches farther than the climate's ice.
- **The feedback stops with the water.** The co-albedo steps at the
  sheets' edge, not at the ice line, in the branch of edges too
  (`Annual::mean_at`): past the reach the line moves with no more
  ice-albedo feedback. A planet whose water covers 2 % of its sphere has
  no unstable branch and no snowball threshold of its own; its stable
  branch runs down to a global line over cold, bare ground. With a
  reach of 1 nothing changes, bit for bit.
- Rejected: placing the share on the map's coldest cells (a second
  placement of the same value, the albedo blind to it), and a polar cap
  whatever the obliquity (wrong above about 54°, where the equator is
  the colder end).

## Sources read

Tags: **F** = full text read, **A** = abstract only, **S** = quoted
through another paper.

### Limited water is cold-trapped in the coldest regions

- **F** Leconte et al. 2013, *A&A* 554, A69,
  doi:10.1051/0004-6361/201321317 (arXiv:1303.7079). § 4, p. 9: "the
  water vapor is transported by the atmosphere until it condenses and
  precipitates (rains or snows) onto the ground in cold regions. This
  mechanism tends to dry warmer regions and to accumulate condensed water
  in cold traps"; "A 'collapsed' state where almost all the water is
  trapped in permanent ice caps on the night side or near the poles".
  § 6.1, p. 13: "the atmosphere continuously acts to transport it towards
  the coldest regions where it is the most stable".
- **F** Turbet et al. 2016, *A&A* 596, A112,
  doi:10.1051/0004-6361/201629577 (arXiv:1608.06827). § 3, p. 4: "When
  water is in very limited supplies, its state is mostly determined by
  the temperatures of the coldest regions of the surface, the so-called
  cold traps"; § 4.2.1: "all the extra water available at the surface
  gets trapped at the two cold gyres forming inevitably stable water ice
  deposits"; § 4.2.2: "the atmosphere ... will always tend to transport
  water from the hottest to the coldest regions".
- **F** Wordsworth et al. 2013, *Icarus* 222, 1,
  doi:10.1016/j.icarus.2012.09.036 (arXiv:1207.3993). § 3.2.1, p. 13:
  "In all cases, ice tends to migrate towards the coldest regions on the
  surface. At 0.008 bar ..., these regions correlate almost exactly with
  latitude, while at 1 bar ..., the correlation is primarily
  altitude-dependent." § 3.2.2: "Although the primary factor in the H2O
  ice distribution is the annual mean surface temperature distribution,
  the final steady state was modulated by the effects of the global
  circulation."
- **S** Abe et al. 2011, *Astrobiology* 11, 443,
  doi:10.1089/ast.2010.0545 (closed; cited by Turbet et al. 2016).

### Obliquity: the poles or the low latitudes

- **F** (OCR of an image-only scan, Zenodo 1233025) Jakosky & Carr 1985,
  *Nature* 315, 559, doi:10.1038/315559a0: "during periods of very high
  obliquities, ice could accumulate at low latitudes as a result of
  sustained sublimation of ice from the poles and transport of the water
  vapour equatorwards."
- **F** Madeleine et al. 2009, *Icarus* 203, 390,
  doi:10.1016/j.icarus.2009.04.037 (HAL hal-00399202), p. 11, quoting
  Levrard et al. 2004 (**S**): "the north polar cap becomes unstable for
  obliquities higher than ~35°".
- **A** Mellon & Jakosky 1993 (NTRS 19940028712): at high obliquity "the
  equatorial and mid-latitude regions would have been colder ... and the
  polar regions would have been warmer"; at low obliquity "ground-ice
  stability only in the polar regions".

These thresholds are Mars's, under its own air and insolation. The model
takes no threshold from them: the colder end comes from the planet's own
ice-free annual profile, as the ice edge already does (study 42 § 10).

### Thickness

- **F** Plaut et al. 2007, *Science* 316, 92,
  doi:10.1126/science.1139672, p. 4: the south polar layered deposits
  hold "1.6 ± 0.2 × 10^6 km3", "an equivalent global water layer
  thickness of 11 ± 1.4 m", "The maximum measured thickness is 3.7 ±
  0.4 km". No area is given, so no mean thickness follows from it.
- **F** Leconte et al. 2013, § 6.1: "an ice sheet of around 2 km is
  sufficient to transport ice over distances of about 500-1000 km"
  (Greenland): the order of `ICE_SHEET_THICKNESS`.
- **F** Turbet et al. 2016, § 4.2.1, citing Menou 2013 (**S**): basal
  melting limits the ice of a tidally locked planet to "maximum global
  equivalent ice thicknesses typically ranging from 320 m ... and
  770 m". Not modelled (below).

## Measured (throwaway tier-3 probe, main e652e7cf)

Bodies: Mars-like seeds 1 to 12, the tier-2 references, the systems of
default seeds 1 to 60; 124 bodies with a surface.

- **On main no body takes the world's no-cycle ice path.** 24 have a
  water cycle; the other 100 are all flagged runaway (54 with no water),
  so their edge is `None`. The fault is latent, for #855's worlds and for
  airless bodies with water.
- With the cycle cut on the 22 bodies that have one and an ice edge:

| Body | Edge, share | Land ice today | Coldest cells | Light: uniform / placed |
| --- | --- | --- | --- | --- |
| Mars-like 1 to 12 | Global, 0.021 | 100 % | 2.1 %, poleward of 70-78° | 0.0210 / 0.0116 |
| Seed 15, MGS 99401 e (127°) | Global, 0.025 | 100 % | 2.5 %, from 43° | 0.0251 / 0.0242 |
| Seed 60, MGS 85937 e (114°) | Global, 0.285 | 100 % | 28.5 %, from the equator | 0.285 / 0.267 |
| Seed 51, MGS 67882 d | Global, 0.207 | 100 % | 20.7 % | 0.207 / 0.151 |
| Seed 57, MGS 96282 d | Cap 0.84, 0.0007 | 16.1 % | 0.1 % | |
| Reference 7, MGS 20230 b | Cap 0.70, 0.299 (reach 1) | 25.5 % | 26.8 % | unchanged |

- A pure polar cap of the share differs from the coldest cells by 27 to
  57 % of the sphere on the bodies tilted past 54° (seeds 26, 51 c, 60),
  and by under 1 % on the Mars-likes once the orientation is the
  profile's.
- Ranking by the annual-mean saturation pressure over ice instead of the
  annual-mean temperature puts the Mars-likes' ice at 45-68° in one
  hemisphere, 12 K warmer on average than the pole, against Mars's
  residual water-ice cap at the pole. The profile has no seasonal CO₂
  cap and no albedo of its own ice; the model keeps the temperature
  ranking (Wordsworth et al. 2013, "the primary factor").

## Departures

- **Zonal only.** Under a thick air the coldest places are high
  (Wordsworth et al. 2013, at 1 bar); the system's profile has no relief,
  so the ice sits by latitude.
- **No circulation modulation**, no ice flow toward warmer ground, no
  basal melting (Menou 2013's limits on locked planets).
- **One region.** Both hemispheres' caps share the area equally; the
  profile is symmetric about the equator.
- **The tidally locked rotator** keeps its 42 K ice line until #604, now
  capped by the reach on its night side (`locked_sunlit_ice` of the
  capped area), its ice there pure too.
- **The vapour-pressure criterion** (Mellon & Jakosky, abstract only) is
  left open.

## Not found

Full texts of Abe et al. 2011, Levrard et al. 2004, Forget et al. 2006,
Mischna et al. 2003 and Mellon & Jakosky 1995 (closed); the area of
Mars's north residual cap (Byrne 2009, Thomas et al. 2000 not obtained);
a stated switching pressure in Wordsworth et al. 2013; any planetary
source ranking cold traps by vapour density.
