# 85. CO₂ above its saturation at the surface

Issue #1368 (track T11, #757, step 22h): a study written before the code (CLAUDE.md, No invented
data, rule 1). It was found while measuring study [83](83-rce-sets-surface-temperature)'s PR 2b
(branch `feat/rce-sets-surface`, not merged): one super-Earth settled 128 K warmer than on `main`.
The cause is not PR 2b's. The climate can hand the longwave column an air whose CO₂ is above its
saturation at the ground, and the column then keeps that excess as a gas.

## How to read this study

Every value below is tagged with how it was read:

- **Read**: the primary text was read in this study's literature pass (arXiv full text or an
  open-access PDF), and the quote was recorded there. Section and equation numbers come from that
  text.
- **Abstract**: only the abstract was read.
- **Secondary**: the primary text could not be read. The value comes from a named open paper or
  code that quotes it, and is cited to that document.
- **Measured**: a probe on the code, at the commit named; the method is given.
- **Code**: read in the code at `main` 3f9154a6 (file and line given).

Not read: Kasting 1991 (Icarus 94, 1; paywalled, no open copy; its Appendix B is known only through
Wordsworth et al. 2010b's appendix, the Kasting group's public CLIMA code and Kasting 1988 App. A),
Pierrehumbert 2010 (a book; its §2.7.2 pseudo-adiabat is read as Ding & Pierrehumbert 2016 eq. 12
and Graham et al. 2021 reproduce it), Span & Wagner 1996 beyond its critical and triple points.

## 1. What the code does

**The cold trap sets the air's CO₂ once, at the equilibrium temperature** (Code).
`science::surface::condense::cold_trapped` (`condense.rs:134`) caps the CO₂ at the weight whose
partial pressure is its frost pressure (`co2_frost_pressure`, `volatiles.rs:537`), "uncapped at or
above its triple point" (216.592 K). The chain calls it at the planet's equilibrium temperature
(`system::planet::air`, `air.rs:283`), before any climate.

**The climate moves that CO₂ only on two paths** (Code). `ClimateBody::path`
(`climate/body.rs:271`) gives three paths:

- `Thermostat`: a wet body with plates; the carbonate thermostat sets the CO₂.
- `Collapse`: a wet body on its frozen branch, or a thermostat past its most CO₂;
  `collapsed_climate` (`climate/wet.rs:627`) frosts the CO₂ out to the weight whose partial pressure
  is its saturation at the surface.
- `Inventory`: a dry body, or a wet one without plates; the air is the inventory's, and nothing
  compares its CO₂ with its saturation at the surface the climate settles. (The loop of PR 2b names
  the same case `Co2Path::Held`.)

`science::surface::liquids::frost` (`liquids.rs:311`) only computes how much frost lies on the
ground for the albedo; it never takes CO₂ out of the air.

**Above CO₂'s critical temperature the saturation is infinite** (Measured, PR 2b's branch
1fa150ac). At 305.76 K `co2_saturation_pressure` gives no finite pressure, so a collapse keeps any
inventory.

**The column computes the air it is given** (Code). `pseudo_adiabat` (`column.rs:466`) takes the
non-condensing part as `dry = p − e_s(T)` (`column.rs:476`). When the air holds more CO₂ than
`e_s(T)`, the excess is counted as non-condensing air with the heat capacity of the other gases,
and the adiabat stays close to the dry one. No guard refuses such an air.

## 2. Measured

**One column** (Measured, scratch probe calling `column_temperatures` with super-earth-8's air:
384.7 bar CO₂, 6.04 bar N₂, 0.038 bar water; `Profile::CLIMATE`, no skin floor):

| T_s | level | T | p(CO₂) | CO₂ saturation at T |
| --- | --- | --- | --- | --- |
| 305.76 K | 139 bar | 255.1 K | 136 bar | 20.9 bar |
| 305.76 K | 2.2 bar | 148.8 K | 2.16 bar | 7.1e-3 bar |
| 305.76 K | 0.28 bar | 84.1 K | 0.27 bar | 1.8e-10 bar |
| 290 K | ground, 391 bar | 290.0 K | 385 bar | 53.2 bar |
| 290 K | 139 bar | 240.3 K | 136 bar | 13.0 bar |

The column cools near a dry adiabat down to 42 K, supersaturated in CO₂ by up to fourteen orders
of magnitude, with the surface under CO₂'s critical point as well as above it.

**super-earth-8** (system 65909, planet 2; Measured on PR 2b's census, 669 bodies on tier 2's
seed 7 and the oracle's seeds 1 to 16 of seven archetypes). The skin climate collapses its CO₂
from 387 to 0.225 bar and settles frozen at 177.9 K, albedo 0.737. PR 2b's loop runs the same
collapse with every evaluation an RCE solve. The RCE puts the surface at 305.76 K, above the
critical point, where nothing condenses, so the collapse keeps 384.7 bar. The loop settles there
in six passes: +127.8 K over `main`. The tropopause of the settled profile sits at 0.196 bar and
76.2 K.

**The Inventory path** (Measured, the same census, the loop's first pass compared with
`co2_saturation_pressure` at its surface). 94 distinct loops start with an air whose CO₂ is above
its saturation at the surface, by 1.04 to 1.4e10 times, all on the Inventory path. Most hold
trace CO₂ (1e-4 bar or less). Four hold more:

| Body (census case) | CO₂ | T_s | over saturation |
| --- | --- | --- | --- |
| ocean-world-2 | 0.42 bar | 150.7 K | ×46 |
| lava-world-2 | 0.059 bar | 130.9 K | ×159 |
| venus-like-2 | 0.047 bar | 128.8 K | ×195 |
| venus-like-5 | 0.0015 bar | 120.3 K | ×39 |

These airs come from the skin climate, so they are on `main` too.

**Not explained by this cause**: two moons of super-earth-8 (planet 3, moons 3 and 4) rise by 34
and 23 K under PR 2b; their airs are not supersaturated at the surface.

## 3. What the literature does

**The pseudo-adiabat is the published one** (Read; Secondary for Kasting 1991). Kasting 1988
(App. A, eqs. A1 to A8, OCR-reconstructed from a poor scan) and the Kasting group's CLIMA code
(`CLIMA/CONVEC/convec.f`, `AVC = 44/AMN2*BET*FCSAT/(1−FCSAT)` with `FCSAT = p_sat/p`) take the
non-condensing pressure as `P − p_sat(T)`, as our column does. Pierrehumbert's form (Ding &
Pierrehumbert 2016 eq. 12; Graham et al. 2021 eq. 1) does the same and tends to
Clausius–Clapeyron, `d ln p / d ln T = L/(R_c T)`, when the condensable dominates. None of them
handles an air supersaturated at the ground: their published runs never start from one. Kopparapu
et al. 2013 (§2, §3.3) vary pCO₂ only up to its saturation at 273 K.

**The rule is at the surface** (Read). von Paris et al. 2013, §2.2 eq. 5:

```text
p_CO2(T_surf) = min( p_vap,CO2(T_surf), p_CO2 )
```

with the second argument the CO₂ inventory and the surface pressure recomputed at every iteration
(their eq. 3). §1: "At a given surface temperature below Tcrit, the vapor pressure curve actually
limits the amount of CO2 which can be outgassed into the atmosphere, independent of the planetary
reservoir." They take a supersaturation of 1 at the surface ("atmosphere and reservoir are in
equilibrium"), 1.34 aloft. §3: below 5.1 bar the air is in equilibrium with CO₂ ice, above it
"the formation of (shallow) CO2 oceans is suggested".

The same rule, in words or in practice (Read): Graham et al. 2022 (§3.2: "any CO2 added to the
atmosphere simply condenses out onto the surface"; their Fig. 1 shades the supersaturated region,
not computed); Forget et al. 2013 (§4.3, a 3D model: CO₂ condenses whenever the temperature falls
below its condensation temperature); Turbet et al. 2017 (App. A.3: permanent caps limit the air's
CO₂); Wordsworth et al. 2010b (§3: pure CO₂ airs over 3 bar under a G star "collapse on the
surface" and are not reported as climates); Ramirez et al. 2014 ("a dense CO2 atmosphere would
simply condense out globally in a 1-D climate model"). Kasting 1988 (§III, Fig. 4) does the same
for water: its pressure follows the saturation curve under the critical point, and the whole ocean
evaporates above it.

**Above the critical point, with more CO₂ than the critical pressure, no 1D model was found**
(Read). von Paris et al. 2013 (§2.2) refuse the regime: they "did not allow for CO2 partial
pressures higher than 73.8 bar, even though higher pressures are certainly possible (e.g.,
Venus)", and report cases whose surface stays above 303 K as "(Super-)critical", not modelled.
Kasting 1988 (App. A) sets `ds_v/d ln T = 0` at water's critical point to avoid unphysical lapse
rates, arguing that real profiles rarely come near it; that holds for a surface far above the
critical temperature, not at 306 K and 385 bar. CLIMA's saturated CO₂ table stops at the critical
point and treats CO₂ as ideal above 303 K. Venus is not this case: its supercritical layer is near
700 K, and the ideal-gas density error there is under 0.8 % (Lebonnois & Schubert 2017, Methods).
They also show that a CO₂–N₂ mixture has its own critical point (−9.3 °C and 98 bar for a 50/50
mixture); no source gives it for a 98 % CO₂ air.

What follows from thermodynamics, not from a source read: along a path above the critical
pressure, cooling below 304.13 K crosses no phase boundary. The CO₂ separates where the path meets
the coexistence curve; below that level it is a dense fluid, an ocean, not a gas column in
hydrostatic balance. Modelling it would need a real-gas equation of state (Span & Wagner 1996) and
the mixture's critical locus: a study of its own.

**Real gas** (Read; Secondary for Kasting 1991). Kasting 1991 used a Redlich–Kwong-type law and a
real-gas heat capacity (Wordsworth et al. 2010b, appendix). Wordsworth et al. 2010b found that
the heat capacity's change moved the surface by at most 2.2 K over 0.2 to 50 bar of pure CO₂. Near
the critical pressure the departure grows (CLIMA's compressibility factor reaches 3.64 there).
This is one more reason to keep the column away from the critical region.

## 4. Options

1. **Apply von Paris's rule on every path.** The air's CO₂ at the surface is at most its
   saturation at the climate's surface temperature: `min(p_sat(T_s), inventory)`, with the excess
   on the ground (frost under the triple point, liquid over it) and the surface pressure
   recomputed. On the `Collapse` path `collapsed_climate` already does this. On the `Inventory`
   path nothing does yet. Every source read supports it.
2. **Above CO₂'s critical temperature, with more CO₂ than its critical pressure: out of the
   model's domain.** Like von Paris et al. 2013, such a state is declared, not solved. Two ways:
   (a) the collapse search refuses such trials, so that it settles on the branch where the CO₂
   condenses (super-earth-8's skin climate found one at 177.9 K); (b) the loop ends with its own
   failure, keeping the skin climate. A third, capping the CO₂ at 73.8 bar, is what von Paris
   et al. started from, not a rule: they say higher pressures are possible.
3. **A guard in the column.** `column_temperatures` refuses an air whose CO₂ is above its
   saturation at the ground, instead of building it silently. It catches any path that hands one
   over, and states von Paris's rule where the column relies on it.
4. **Not proposed**: changing the pseudo-adiabat, whose formula is the published one; a
   supercritical CO₂ ocean model, which needs the study named in § 3.

Recommended: 1, 2(a) and 3, in one science pull request before study 83's PR 2b (decided, with
the correction under *Decisions*). Option 1 changes
`main`'s outputs on the cold bodies of § 2 (their CO₂ frosts out). Option 2(a) needs a measure
first: whether super-earth-8's collapse, refused above the critical point, finds the cold branch.

## Decisions

The user's, 2026-12-16, after § 4:

- Options 1, 2 and 3 are taken, 2 in form (a), with a correction found while writing the code. A
  bound at the critical pressure on the surface's CO₂ (option 2 as first written) would have
  collapsed Venus's 92 bar at 737 K, whose column reaches CO₂'s critical temperature far under the
  critical pressure (NASA Venus Fact Sheet; Lebonnois & Schubert 2017). The bound is therefore
  read on the column: from the critical temperature up, a surface keeps the CO₂ whose adiabat
  cools through the critical temperature at the critical pressure, the surface's CO₂ scaled by the
  critical pressure over the CO₂ the adiabat holds where it crosses 304.1282 K
  (`science::radiation::column::co2_kept`). Under the critical temperature it is the saturation.
  It stays the model's domain, not a law.
- The guard (option 3) sits in `system`, where the collapse's tolerance lives: each pass's
  climate fails `system.climate.out-of-range` with `co2-saturation` when its air holds more than
  its surface keeps past `COLLAPSE_TOLERANCE`, unless its collapse ran out of steps.
- Measured before the decision, with a first form of 2(a) (the bound at the critical pressure on
  the surface): super-earth-8's skin climate stays at 177.91 K with 0.225 bar of CO₂, and study
  83's loop ends `failed-rce` (60 iterations, 0.003 W/m²) on its first pass, keeping it.

- The census of study 83 (113 cases, 669 bodies, against main 3f9154a6) found a third path past
  the rule: one super-Earth's carbonate thermostat (super-earth-8, planet 2) asked 67.4 bar of CO₂
  (by weight) at 288 K where its surface keeps 52.7 bar (by weight; 50.7 bar of partial pressure), and the guard refused its system. The
  user's decision, 2026-12-16: the thermostat searches its CO₂ up to what a surface at 288 K keeps,
  and a planet this leaves colder than the thermostat collapses. That planet's climate oscillates
  on main as on the branch; the cap moves where it stops, from 177.9 K under 0.22 bar to 235.1 K
  under 12.3 bar (weights).
- The census with every path capped: no system refused; 109 bodies move, 10 by more than 1 K, all
  of them cooling (ocean-world-2's moon −6.5 K, the others −1.1 to −1.8 K) but that super-Earth;
  no temperate or warm body moves. Fifteen moons with a trace air (some 4e-15 bar in all once
  their CO₂ frosts out) end study 83's upper loop `failed` (its column never reaches its skin)
  instead of `settled`, their temperatures unchanged within 0.01 K. Tier 2's reference systems
  move (system engine 80), the world digest does not.

## 5. Left open

- The two moons of super-earth-8 that rise by 34 and 23 K under PR 2b, whose airs are not
  supersaturated: measured again after the fix.
- A supercritical CO₂ ocean (§ 3): no source found, a study before any code.
- Kasting 1991's Appendix B and its surface rule: not read.
- Real-gas CO₂ in the column: under 2.2 K below 50 bar (Wordsworth et al. 2010b); not proposed
  here.

## 6. super-earth-8's planet 2: a climate at its maximum greenhouse (#1375)

**Measured** (scratch probe on `main` 6a2237e7, super-earth-8 drawn alone, the upper loop's passes
and the carbonate thermostat's gain printed, never committed). Planet 2 of system 65909: 0.50 S⊕,
g = 22.5 m/s², plates on. Its skin climate is not regulated: the thermostat finds no CO₂ that
holds 288 K, so the planet collapses to 235.13 K under 10.8 bar of CO₂, albedo 0.542, state
`Frozen`. Study 83's loop then moves its surface by +52.9 K (regulated at 288 K), −40.0 K,
−3.9 K and +14.0 K, and ends `oscillating`. Its CO₂ goes 14.2, 16.7, 14.7, 22.9 bar.

The thermostat's gain at 288 K (what the surface absorbs less what it sends out, W/m²) peaks near
20 bar of CO₂ and is still under zero at its cap, 50.7 bar (what a surface at 288 K keeps):

| Column | Light absorbed | Gain at ~20 bar | Gain at 50.7 bar | Path |
| --- | --- | --- | --- | --- |
| Skin | 77.71 W/m² | −3.3 | −4.7 | collapse |
| Loop's pass 1 (RCE profile) | 78.04 W/m² | +1.4 | +0.4 | regulated, 288 K |
| Loop's pass 2 (albedo 0.552) | 76.22 W/m² | −0.9 | −1.4 | collapse |

The best greenhouse this planet can reach holds 288 K within ±3 W/m². A pass that falls short by
1 W/m² collapses the CO₂, the ice raises the albedo, and the surface drops 40 K, not 1 K. Neither
the regulated nor the collapsed climate is a fixed point. Not the cause: #1311 (the gain has one
root in the thermostat's range on every pass) and #689 (the cap is the saturation at 288 K, not
the maximum-greenhouse pick).

**Read** (Haqq-Misra et al. 2016, ar5iv text of arXiv:1605.07130). Planets near the outer edge
of the habitable zone can run limit cycles: "oscillations between ice-free and globally glaciated
states" (§ 1). During a glaciation CO₂ builds up from outgassing until the ice melts; during the
warm period weathering draws it down until the next glaciation (§ 3). At S/S0 = 0.77 around a G
star with outgassing at 0.1 V⊕, the warm periods last about 5 Myr and the glaciations about
60 Myr (§ 3). Cycling needs outgassing under Earth's, and "late K and M star planets can maintain
stable climates without cycling until the maximum greenhouse limit is reached" (§ 3). Their Fig. 5
caption: "The classic maximum greenhouse assumes an ice-free surface, which is inconsistent with
the limit cycle behavior described here." The paper gives no share of time spent in each phase.

**Decision** (the user's, 2026-12-17, option A). The loop's `oscillating` is the right verdict for
a climate with no fixed point, and the body keeps its skin climate, as on `main`. The model has
neither outgassing nor weathering rates (its thermostat holds 288 K where it can), so it cannot
tell a limit-cycling planet from a stable one. A rule that reports the phase where such a planet
spends most of its time (option B) is #1386, a study first.

The two moons of super-earth-8 (§ 5) are a separate question, measured on PR 2b once `main` is
merged into it. On `main`, moons 3.2 to 3.4 (N₂ airs of 1.5 to 2.9 bar, 104 to 116 K,
0.025 S⊕) already end the loop `failed`: the held equilibrium does not converge in 60 steps
(residual 0.001 to 0.02 W/m²).

## Sources

- Ding F., Pierrehumbert R.T. 2016, "Convection in condensible-rich atmospheres", ApJ 822, 24,
  doi:10.3847/0004-637X/822/1/24, arXiv:1608.03216.
- Forget F. et al. 2013, "3D modelling of the early martian climate under a denser CO2
  atmosphere", Icarus 222, 81–99, doi:10.1016/j.icarus.2012.10.019, arXiv:1210.4216.
- Graham R.J., Lichtenberg T., Boukrouche R., Pierrehumbert R.T. 2021, "A multispecies
  pseudoadiabat for simulating condensable-rich exoplanet atmospheres", PSJ 2, 207,
  doi:10.3847/PSJ/ac214c, arXiv:2108.12902.
- Graham R.J., Lichtenberg T., Pierrehumbert R.T. 2022, "CO2 ocean bistability on terrestrial
  exoplanets", JGR Planets 127, e2022JE007456, doi:10.1029/2022JE007456, arXiv:2210.00149.
- Haqq-Misra J., Kopparapu R.K., Batalha N.E., Harman C.E., Kasting J.F. 2016, "Limit cycles can
  reduce the width of the habitable zone", ApJ 827, 120, doi:10.3847/0004-637X/827/2/120,
  arXiv:1605.07130 (read: ar5iv text, § 6).
- Kasting J.F. 1988, "Runaway and moist greenhouse atmospheres and the evolution of Earth and
  Venus", Icarus 74, 472–494, doi:10.1016/0019-1035(88)90116-9.
- Kasting J.F. 1991, "CO2 condensation and the climate of early Mars", Icarus 94, 1–13,
  doi:10.1016/0019-1035(91)90137-I (not read: abstract only).
- Kasting group, CLIMA, public as `VirtualPlanetaryLaboratory/atmos` on GitHub
  (`CLIMA/CONVEC/convec.f`, `CLIMA/DATA/CO2_tables.pdat`): code, not a reviewed text.
- Kopparapu R.K. et al. 2013, "Habitable zones around main-sequence stars: new estimates", ApJ
  765, 131, doi:10.1088/0004-637X/765/2/131, arXiv:1301.6674.
- Lebonnois S., Schubert G. 2017, "The deep atmosphere of Venus and the possible role of
  density-driven separation of CO2 and N2", Nature Geoscience 10, 473–477, doi:10.1038/ngeo2971.
- Pierrehumbert R.T. 2010, *Principles of Planetary Climate*, Cambridge University Press (not
  read; §2.7.2 through Ding & Pierrehumbert 2016 and Graham et al. 2021).
- Ramirez R.M. et al. 2014, "Warming early Mars with CO2 and H2", Nature Geoscience 7, 59–63,
  doi:10.1038/ngeo2000, arXiv:1405.6701.
- Span R., Wagner W. 1996, "A new equation of state for carbon dioxide covering the fluid region
  from the triple-point temperature to 1100 K at pressures up to 800 MPa", J. Phys. Chem. Ref.
  Data 25, 1509–1596, doi:10.1063/1.555991 (critical and triple points only).
- Turbet M. et al. 2017, "CO2 condensation is a serious limit to the deglaciation of Earth-like
  planets", EPSL 476, 11–21, doi:10.1016/j.epsl.2017.07.050, arXiv:1703.04624.
- von Paris P. et al. 2013, "Atmospheric constraints for the CO2 partial pressure on terrestrial
  planets near the outer edge of the habitable zone", A&A 549, A94,
  doi:10.1051/0004-6361/201219684, arXiv:1211.4367.
- Wordsworth R.D. et al. 2010b, "Is Gliese 581d habitable? Some constraints from
  radiative-convective climate modeling", A&A 522, A22, doi:10.1051/0004-6361/201015053,
  arXiv:1005.5098.
