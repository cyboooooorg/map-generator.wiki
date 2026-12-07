# Study 58: how much surface ice makes a crust behave as ice (issue #1006)

## Question

`Renewal::IceLid` (`crates/system/src/planet/terrain.rs`, any tectonic regime
since system engine 39, #560) and
`PlanetClass::IceWorld` (`crates/system/src/planet/classify.rs`) both need bulk
water >= 5 % (`ICY_MIN_WATER`), surface water >= 0.01 Earth oceans
(`ICE_WORLD_MIN_OCEANS`, `OCEAN_MASS` = 1.4e21 kg) and no liquid surface water.
How thick, or how ice-rich, must a crust be to crater and relax as ice rather
than rock?

## Decision (#1006)

- The ice world class and the ice lid share one rule
  (`system::planet::classify::ice_crust`): bulk water of at least 5 %
  (`ICY_MIN_WATER`) and a global equivalent layer of surface water of at
  least **3 km** (`ICE_CRUST_MIN_LAYER`, a `Calibration:` built on the
  inference below, at the low end of Turtle & Pierazzo's 3-4 km),
  replacing 0.01 Earth oceans (`ICE_WORLD_MIN_OCEANS`, removed).
- The ice lid also needs a surface under water's melting point
  (273.15 K), which this study does not discuss: on origin/main a steam
  world at 3413 K (seed 44, planet 5) got an ice lid, because the rule
  only excluded liquid water. On seeds 1 to 300 that body is the only
  one that changes; no drawn body lies between 0.01 ocean and 3 km
  (every body of at least 5 % water keeps 98 oceans or more at its
  surface).
- Since #1015 (PR #1021, system engine 35), the ice world class reads
  the same whole test as the ice lid: `classify::ice_crust` also needs no
  liquid water at the surface and a mean surface under water's melting
  point. No class changed on seeds 1 to 300 (9 ice worlds, 43 to 198 K).
- Since #1040 (system engine 39, decision on #560), `terrain()` no longer
  looks for the ice lid in its stagnant branch only. It applies, in this
  order: a liquid cycle (still under a stagnant lid only, see #1033), then
  an ice crust (`classify::ice_crust`), which gives `Renewal::IceLid`
  whatever the tectonic regime, then the regime's own renewal. The ice
  lid's age reads `science::surface_age::ice_lid_age_share` of the
  internal heat flux; past Europa's flux the law is kept as an
  extrapolation (#1041), and a resurfacing-rate law is #1046.

## Sources read

Tags: **P** = published value, **D** = derived here by arithmetic, **I** = inference.

| Source | What I read | Bearing |
|---|---|---|
| Silber & Johnson 2017, JGR Planets, doi:10.1002/2017JE005456, arXiv:1711.08997 | Abstract and full text (intro, results) | Shell thickness and crater size |
| Schenk 2002, Nature 417, 419, doi:10.1038/417419a | Abstract (RePEc), plus Silber & Johnson's summary of it | Transitions and depth of the layer |
| Turtle & Pierazzo 2001 (Science 294, 1326) | Only Silber & Johnson's summary of it | Minimum shell for central peaks |
| Bray et al. 2008, MAPS 43, 1979, doi:10.1111/j.1945-5100.2008.tb00656.x | Partial abstract | Moon vs Ganymede |
| Bray et al. 2014, Icarus 231, 394, doi:10.1016/j.icarus.2013.12.009 | Partial abstract; the 7 km result as cited by Silber & Johnson | Europa shell |
| Bland et al. 2016, Nat. Geosci. 9, 538, doi:10.1038/ngeo2743 | Abstract and full text (rheology paragraph, Methods) | Ice fraction for ice-like flow |
| Durham, Kirby & Stern 1992, JGR 97, 20883, doi:10.1029/92JE02326 | Abstract (OSTI 6873808) | Ice-rock rheology |
| Durham et al. 2009, GRL 36, L23203; Mangold et al. 2002, PSS 50, 385 | Only as cited in Bland 2016 | Jamming fraction |
| Robbins & Hynek 2012, JGR 117, E06001, doi:10.1029/2011JE003967 | Abstract | Mars transition diameter |
| Léger et al. 2004, Icarus 169, 499, arXiv:astro-ph/0308324 | Abstract | Ocean-planet class |

## 1. Crater morphology against ice shell thickness

- **P** Europa: an 8 km conductive shell over an ocean is the best fit for
  the observed depth-diameter trend. It produces craters with D = 17 km, and
  a 6 km lid over warm convecting ice gives D = 18 km (Silber & Johnson 2017,
  Results).
- **P** Schenk 2002: on Europa, two shape transitions at D ~ 4 km and ~ 8 km
  point to warm ductile ice at 7-8 km and an ocean at 19-25 km. The shell is
  at least 19 km thick. The same transitions occur at larger D on Ganymede and
  Callisto, whose thermal lithospheres are 2-4 times thicker.
- **P** Turtle & Pierazzo 2001 (secondary, via Silber & Johnson): a shell
  thinner than 3-4 km lets impact melt reach the ocean and suppresses central
  peaks.
- **P** Bray et al. 2008: near-surface properties (ice vs rock) change the
  depth, wall slope and central uplift of craters on Ganymede compared with
  the Moon.
- **P, secondary, not checked against the primary source** Ganymede and
  Callisto: simple-to-complex transition near D ~ 3 km (Schenk 2004, as quoted
  by a NASA abstract). The Moon's transition is ~ 16-20 km at similar gravity,
  so ice, not gravity, sets the smaller value.
- **P** Mars: the simple-to-complex transition depends on terrain, near
  ~ 11 km at high latitudes, and is attributed to ground ice (Robbins & Hynek
  2012). Mars's ice-bearing crust shifts the transition but stays a rocky
  cratering regime. That supports the issue's point.

**D** The Europa numbers tie a crater's morphology to ice down to a depth of
about D/2 to D: an 8 km shell sets the shape of D ~ 17 km craters, and
transitions at D ~ 8 km match a layer at 7-8 km. No paper states this as a
general rule. I derived it from these two cases.

## 2. Ice fraction for ice-like rheology

- **P** Durham et al. 1992: ice with particle fraction phi >= 0.1 is
  significantly stronger than pure ice. phi = 0.4-0.5 makes it about 100 times
  more viscous. At phi = 0.56 it approaches dry confined sand. Even so,
  phi < 0.5 still flows (ductile, retarded).
- **P** Bland et al. 2016 (full text): theory and experiments (their refs.
  23-26) need phi of ~ 60 % to raise viscosity 100 times or more. Sand-ice
  mixtures go from ductile to almost immobile over a narrow ~ 5 % range of
  phi. With non-uniform grains (Durham et al. 2009; Mangold et al. 2002) the
  jamming fraction is ~ 70 %. Ceres keeps craters several km deep for over
  1 Gyr, so its shallow subsurface is <= 30-40 % ice by volume.

**I** A crust deforms as ice when it holds more than about 40 vol % ice. It
jams and behaves as rock when it holds less than about 30-40 % ice. This is
the narrowest published bound. It concerns long-term relaxation, not how a
crater forms.

## 3. Classification thresholds

- **P** Léger et al. 2004 define "ocean planets" in their abstract without a
  numeric water fraction.
- Other exoplanet work (seen only in search snippets, not read, so not cited
  as evidence) uses water mass fractions of ~ 10 % or ~ 40-70 %.
- I found no planet classification that uses a surface-ice thickness.

## GEL comparison (D)

GEL = n x 1.4e21 kg / (rho x 4 pi R^2), for liquid water (rho = 1000) or ice
(rho = 917).

| Body (R) | 0.01 ocean | 0.1 ocean | 1 ocean |
|---|---|---|---|
| Mars (3390 km) | 97 m / 106 m ice | 0.97 km | 9.7 km / 10.6 km ice |
| Earth (6371 km) | 27 m / 30 m ice | 0.27 km | 2.7 km / 3.0 km ice |
| Ganymede (2634 km) | 161 m / 175 m ice | 1.6 km | 16 km / 17.5 km ice |

## Verdict

- **No published threshold.** I found no paper that gives a GEL or a water
  mass at which a planet's crust switches from rocky to icy cratering.
- **Published:**
  - crater shape tracks ice to a depth of ~ D/2 to D (Europa: 8 km shell, D ~ 17 km craters);
  - a shell must be >= 3-4 km for central peaks (Turtle & Pierazzo);
  - icy complex craters begin near D ~ 3 km;
  - a mixture behaves as ice above ~ 40 vol % ice and as rock below ~ 30-40 % (Bland 2016, Durham 1992).
- **Narrowest inference I. Thickness.** A crust craters as ice when an
  ice-dominated layer is at least as thick as about half the diameter of the
  craters that should look icy.
  - For the smallest icy complex craters (D ~ 3 km), that is ~ 1.5 km.
  - To keep central peaks over an ocean, it is ~ 3-4 km.
  - For craters of D ~ 10-20 km, it is ~ 5-10 km.
- **Narrowest inference II. Composition.** Inside that layer, ice must exceed
  ~ 40 vol %. If the surface water is mixed into a regolith rather than forming
  a pure layer, the GEL must be divided by that fraction. For example, 1 km of
  GEL spread through 2.5 km of crust is 40 % ice.
- **Present rule.** 0.01 ocean is ~ 0.03-0.18 km of GEL. That is 10 to 100
  times below every figure above, so the issue is confirmed.
- **Candidate rule.** A GEL of a few km, for example >= 3 km, rests on
  Turtle & Pierazzo's 3-4 km and the ~ 3 km icy transition.
  - That is ~ 1 ocean on Earth-size bodies, ~ 0.3 ocean on Mars-size bodies
    and ~ 0.2 ocean on Ganymede-size bodies.
  - The value is an inference, so it should be stated as a GEL rather than in
    oceans, because the ocean equivalent depends on radius.
  - Ganymede's real inventory far exceeds any of these values.

## Not checked

- Primary texts of Schenk 2002 and 2004, Turtle & Pierazzo 2001 and Bray 2014
  (paywalled).
- The Ganymede ~ 3 km transition and the Moon's 16-20 km come from secondary
  sources.
- Mangold 2002 and Durham 2009 were read only through Bland's citation.
