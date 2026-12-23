# 93. A dry air holds no sulphuric deck

Issue #1421 (the escape census's cost; track T11, #757): a study written before the code
(CLAUDE.md, No invented data, rule 1). It began as a performance question, why one `super-earth`
draw can cost minutes of CPU, and turned into a physics one: the model lays Venus's sulphuric acid
deck over airs that hold no water at all.

## How to read this study

- **Read**: the primary text was read in this study's literature pass (the Sources section marks
  each source read directly or second-hand).
- **Measured**: a probe in the code, on the date and at the commit named. Probes are temporary
  `eprintln!`s in a scratch worktree, never committed.
- **Source**: a citation, with its place.
- **Decided**: the user's decision, with its date.

## 1. The problem

`super-earth` seed 103 costs 318 s of CPU in `system::draw_with`, single-threaded (**Measured**,
main 4555549f, system engine 95, 2026-12-21). Three hot rocky planets around its 0.10 M☉ host take
253 s of it.

**The cost is not the life-driven second solve.** An earlier reading of #1421 blamed the climate
solved again on the oxygenated air (`planet::life::living`). On this commit, the three living
planets' second solves cost 8.5, 18.7 and 4.4 s, and land 0 to 17 K from the climate they replace
(**Measured**). The earlier comparison had set them against the first run of the boil loop
(`planet::settled::settled_on`), not the run that was kept.

**The cost is the steam run.** Each of the three planets boils. Its second run (`boiled`) loses all
its water to escape (inventory 0), and leaves a dry air: 136, 287 and 514 bar of CO₂, 3.8 to 14 bar
of N₂, and 0.021 to 0.078 bar of SO₂ (**Measured**). Its climate solve then takes 31, 109 and 113 s,
ends `cycles` (no fixed point of the albedo), not converged, and reports a `Temperate` surface at
282 to 310 K with no liquid.

## 2. What the code does

**Measured** on the 514-bar planet (seed 103, planet 5, scan of the albedo fixed point's map with
the emissivity held at 1):

| Albedo used | Surface (K) | Albedo derived |
| --- | --- | --- |
| 0.10 | 766.2 | 0.7600 |
| 0.30 | 729.9 | 0.7600 |
| 0.50 | 683.7 | 0.7600 |
| 0.70 | 591.5 | 0.7600 |
| 0.725 | 565.1 | 0.7600 |
| 0.75 | 344.0 | 0.7600 |
| 0.775 | 259.6 | 0.1332 |
| 0.90 | 185.6 | 0.1943 |

- **The derived albedo is 0.76 over every warm surface: Venus's sulphuric deck.** The deck
  (`science::radiation::veils::sulphuric_deck`) covers the disc whenever the air holds at least
  `DECK_SO2_BAR` (1e-3 bar, a calibration) of SO₂ over a surface above `DECK_MIN_K` (273.15 K, a
  calibration), growing over `DECK_ONSET_K` (40 K, a numerical width). Its albedo, `DECK_ALBEDO`, is
  Venus's 0.76 (Haus et al. 2016). Nothing in the rule reads water.
- **Under the deck the planet falls onto CO₂'s collapse.** At an albedo of 0.75 the surface drops
  from 565 to 344 K: the CO₂ condenses (`climate::wet::collapsed_climate`, study 85's rule), and the
  fixed point's steps then straddle CO₂'s critical point (304.13 K), between 288 and 352 K with 57
  to 159 bar of CO₂ kept. Where the surface falls under 313 K the deck thins (its 40 K onset), the
  derived albedo drops to 0.58 to 0.72, and the next step warms again. No albedo is its own image:
  the fixed point cycles.
- **Each step is costly.** Each step runs a whole collapse search from the full inventory, in steps
  of `COLLAPSE_STEP` (5 %), 6 to 64 iterations, each a balance solved to
  `COLLAPSE_BALANCE_TOLERANCE` (0.001 K): 1.3 to 18 s a step, 8 to 13 steps.

**Measured, the same planets without a deck in a water-free air** (an uncommitted experiment: the
deck's share set to 0 where the air holds no H₂O). The three steam runs converge in 0.6 to 0.8 s, at
653 K (287 bar of CO₂), 612 K (136 bar) and 755 K (514 bar). Their class stays `RunawayGreenhouse`.
Seed 103 costs 67 s of CPU instead of 318 s.

**Measured, over the census** (super-earth seeds 101 to 160, 60 systems, 6 threads, main
4555549f): the steam runs that cycle are 7 solves of 193, and 34 % of the solve time. The rest is
regulated temperate solves (86, 44 %), frozen ones (15, 12 %) and others.

## 3. What the literature says

**H₂SO₄ is made from SO₃ and water** (**Read**). Shao et al. 2020 (§ 3, reaction R1):
"SO3 + 2H2O → H2SO4 + H2O. This reaction is the main chemical sink for both SO3 and H2O near and
insides the clouds." Zhang et al. 2012 (Table 2, R177) give its rate with a factor [H₂O] in the
rate coefficient itself, so the rate goes as [H₂O]². Lincowski et al. 2018 (§ 3, eq. 2): "Sulfuric
acid is a primary sink for SO3 and is formed by (Krasnopolsky 2012): SO3 + H2O + H2O → H2SO4 + H2O".
Titov et al. 2018 (§ 2): the upper cloud is where "the photochemical 'factory' producing sulphuric
acid from SO2 and H2O is located". The oxidation of SO₂ to SO₃ does not need water: above Venus's
clouds the O atoms come from SO₂'s own photolysis (Shao et al. 2020, R2 and R3). Only the hydration
does.

**The droplets are H₂SO₄–H₂O solutions** (**Read**, Titov et al. 2018, § 5): "~75% by weight
sulphuric acid"; "80% H2SO4: 20% H2O in optically thin clouds, rising to 95% H2SO4:5% H2O in regions
of thick cloud"; § 6.2, from 98 % at the cloud bottom to 70 % at 90 km.

**No water, no deck** (**Read**). Meadows et al. 2018 (§ 4.2.2.2): "Note that the formation of
H2SO4 requires the presence of H2O to react with SO3. Sulfuric acid aerosols therefore cannot form
if the atmosphere is completely water-free." Bullock & Grinspoon 2001 (the coupling of their cloud
model, Fig. 6): "Clouds disappear entirely when the deep H2O abundance drops below 0.3 ppm or the SO2
abundance drops below 1 ppm", and "For very low abundances of H2O and SO2 (0.3 and 0.2 ppm,
respectively), no clouds exist but the surface temperature is about 725 K … the cloud-free planetary
albedo is relatively high (0.4) due to Rayleigh scattering." In their model the clouds go through a
temperature feedback (less cloud, a hotter planet, a higher cloud base), not through the chemistry
alone. Hashimoto & Abe 2001 find the same with a threshold of about 0.5 ppmv (**Secondary**,
abstract only).

**What forms instead in a dry CO₂ + SO₂ air: not found.** No paper read models an air with SO₂ and
no water. Sulphur aerosols (S₈) need atomic hydrogen, whose main source is water's photolysis (Hu et
al. 2013, § 3.1 and 3.2, **Read**). A CO₂ air drier than 1 ppm of hydrogen settles into CO₂, CO, O₂
and O₃ (Meadows et al. 2018, § 2, citing Gao et al. 2015, **Secondary**), with no aerosol named.

**Such planets are hot in the literature** (**Read**). Meadows et al. 2018 (§ 4.2.2.2), Proxima b at
0.65 S⊕ under an M5.5 host: "for a 90 bar CO2 atmosphere also with 20 ppm H2O, the surface
temperature climbs to 568 K". Lincowski et al. 2018 (§ 3.2.3), Venus-like TRAPPIST-1 planets of 10
and 92 bar after the loss of their oceans: surface temperatures "ranging from 259–465 K (200–398 K
cloudy) for planet h … to 714–927 K for b". Graham et al. 2022 (§ 3.4.2), under an M3.5 spectrum:
"Even at the highest pCO2 simulated in this paper (72 bar), albedo does not exceed 0.18", and "a
complete lack of bistable climate states in our M-star simulations". The 612 to 755 K the
experiment gives for 136 to 514 bar lies with them. The 282 to 310 K of `main` does not.

## 4. Options

1. **No deck in an air without water.** `deck_share` (`science::radiation::veils`) also reads the
   air's H₂O, and gives no deck when it is zero (**Source**: Meadows et al. 2018, § 4.2.2.2; the
   reaction of Shao et al. 2020). A rule at zero needs no threshold, so no new number. The planets
   it reaches are those whose water all went: the steam runs.
2. **A threshold of water under which the deck goes**: Bullock & Grinspoon's 0.3 ppm (or Hashimoto
   & Abe's 0.5 ppmv). It reaches airs with a trace of water too. But both thresholds come out of a
   Venus model's temperature feedback, not out of the chemistry, and our deck rule has no such
   feedback: adopting one would be a calibration read from another model, not a law.
3. **Not proposed here**:
   - The deck's albedo under an M dwarf. 0.76 is Venus's under the Sun's light, and the deck reads
     no stellar spectrum. Lincowski et al. 2018's cloudy cases stay hot around TRAPPIST-1, so a
     red-lit deck likely reflects less. A study of its own, a follow-up issue.
   - The collapse search's numerics near CO₂'s critical point (a warm start, a bracket). With the
     deck gone these planets no longer reach it. A wet planet under a deck still can (study 85,
     § 5, the supercritical ocean left open).

Recommended: option 1. It removes a deck that the chemistry forbids, adds no number, and the
experiment of § 2 gives these planets the hot climates the literature gives.

**What it changes** (**Measured** on seed 103 only, census to measure on the branch): the climate of
every dry steam run that held SO₂ over a surface above 273 K, so the system engine's outputs. The
system engine's version goes up, and the generation-time reference is taken again.

## 5. What option 1 met on the branch

**Measured** (2026-12-22, branch `fix/no-dry-sulphuric-deck-1421` on main ab984ddb, tier 1): the
model's own Venus loses its deck. `system::planet::settled_tests::venus_is_bright_and_has_no_liquid`
fails: Bond albedo 0.616 against Venus's 0.76, surface 605 K, air H₂O 0 bar.

The cause: the model's air holds only the water inventory a runaway still has
(`water_and_oxygen`, `crates/system/src/planet/air.rs`), and Venus's inventory is all gone. The real
Venus keeps about 20 ppm (NASA Venus Fact Sheet), a trace that outgassing resupplies against escape.
The model carries no such trace, so it cannot tell Venus from the dry steam runs of § 2: both have
0 bar of H₂O. Option 1 is right about the chemistry. But in this model "no water" means "no
residual source modelled", not "no water", and the rule strips Venus too.

Option 1 is withdrawn until the model holds a dry planet's trace water. The ways forward go to the
user (Decisions).

## 6. The cycle left after #1421: folds on the grid (#1447)

**Measured** (2026-12-23, main 70c8d50c, system engine 100, uncommitted probes): `super-earth` seed
103 still ends four albedo fixed points in a cycle. Three are the dry steam runs of § 1. The fourth
is a planet its thermostat holds at 288.00 K, whose derived albedo jumps (0.1912 against 0.2081): it
never reads the rule below, and belongs to #1440.

**The probe.** Where a steam run's bracket closes, the starlight is held and the CO₂ `c` is swept
from the inventory down to 74 bar in steps of 0.2 %. Each air is balanced on the search's own grid
(80 levels per decade). The CO₂ that one state keeps, `kept(c)`, is then read on 20, 80 and 160
levels per decade. The collapse stops where `g(c) = c − kept(c)` crosses zero. A *fold* is a stretch
where `g` falls as `c` grows, that is where `kept` grows faster than `c`: near zero, it gives two
balances for one starlight.

| Steam run (inventory) | Folds at 20 / 80 / 160 levels per decade | Changes of crossing level |
| --- | --- | --- |
| 287 bar | 11 / 43 / 86 | 10 / 42 / 85 |
| 136 bar | 6 / 22 / 39 | 9 / 26 / 50 |
| 514 bar | 16 / 59 / 115 | 22 / 73 / 144 |

**The folds are the grid's.** There is about one per level, just before the crossing of the critical
temperature changes level, on every grid. A finer grid makes them smaller and more numerous, but
does not flatten them: in the 287 bar run `d ln kept / d ln c` peaks at 1.45, 1.41 and 1.37. In the 136 bar run the 80-level grid gives three roots, at 309.86, 310.26 and 311.46 K.
The cycle's cold end is the first (309.90 K).

**The cause.** `co2_kept` takes `ln p` linear in `T` between the two levels around the crossing. The
upper one has already been warmed by CO₂'s latent heat (the column condenses from the critical
temperature up), so the line is too flat and the crossing is read too high. The error is zero when
the crossing sits on a level and grows as it moves away from it: a sawtooth. #1421 removed the jump
in the CO₂ read there, not the one in the temperature.

**The reading proposed.** Lift the last level that condenses no CO₂ along the column's own step, with
CO₂'s condensation left out, and read the crossing on that path. This is what study 85's rule already
says (the CO₂ where the adiabat reaches the critical temperature, before any condenses). It adds no
constant. **Measured** on the same logged states, by a separate probe (these airs hold no water, so
the step is the dry adiabat's):

| Steam run | Folds at 20 / 80 / 160 | Root, present rule, 80 levels | Root, proposed |
| --- | --- | --- | --- |
| 287 bar | 0 / 0 / 0 | 79.6 bar, 305.8 K | 78.9 bar, 305.2 K |
| 136 bar | 2 / 2 / 2 | 82.3 to 84.3 bar, 309.9 to 311.5 K | 81.1 bar, 308.9 K |
| 514 bar | 1 / 1 / 1 | 89.2 bar, 312.2 K | 88.8 bar, 312.2 K |

The kept CO₂ then depends on the grid by at most 0.03 bar at 20 levels per decade against 160 (4.8
bar with the present rule), and by under 0.01 bar at 80 (1.3 bar).

**What this does not show.**

- The folds left do not come from the rule. The balanced temperature itself hops there by 1 to 30 K
  between neighbouring airs, below the warmest root. In the 514 bar run the first hop is under
  0.5 % of CO₂ below the root. Its cause was not looked for.
- The sweep holds the albedo. Whether the fixed point then settles is to be measured with the fix in
  place. `kept` follows `c` closely (a median slope of 0.90 to 0.94), so the search's tolerance
  (`COLLAPSE_TOLERANCE`, 1e-4) still leaves about 0.1 K on the surface, by estimate, and a smaller
  cycle may remain.
- The proposed step was not measured in an air that holds water.

§ 7 measures the last two on the fix.

## 7. The fix measured (#1447)

**Measured** (2026-12-23, main b526540c, system engine 101, against the same commit with the reading
of § 6): `super-earth` seeds 101 to 160, 60 systems, 497 albedo fixed points.

| | Before | After |
| --- | --- | --- |
| Fixed points that end in a cycle | 6 | 2 |
| Climates that move, of 193 | | 7, all above 303 K under 86 to 133 bar with no liquid, by 1.5 K at most |
| Planets, their classes and their number | | the same in the 60 systems |
| CPU time (loaded machine, indicative) | 1855 s | 1501 s |

Seed 103's three steam runs now settle:

| Steam run | Before | After |
| --- | --- | --- |
| 287 bar | cycle, 21 steps, 305.88 K | settled, 13 steps, 306.14 K |
| 136 bar | cycle, 26 steps, 309.90 K | settled, 19 steps, 311.38 K |
| 514 bar | cycle, 20 steps, 312.22 K | settled, 18 steps, 312.74 K |

The fourth cycle gone is another planet with no liquid (87 bar, 303.78 K before; 89 bar, 304.67 K
after). No smaller cycle was left in this census, so `COLLAPSE_TOLERANCE` is unchanged. The two
cycles left are on surfaces under the critical temperature, which this rule does not reach: they
belong to #1440.

**In airs that hold water** (constructed airs, 137 to 450 bar of CO₂ under 0.1 or 5 bar of H₂O), the
kept CO₂ read on 80 levels per decade is within 2.3e-5 of the one read on 160, and within 1.7e-4 on
20 levels.

## Decisions

The user's, 2026-12-22, after § 4: option 1. The deck reads the air's H₂O, and an air without
water has none. No threshold, no new number.

The user's, 2026-12-22, after § 5: option 1 withdrawn. #1421 is solved in the solver instead
(option 3, second bullet: the collapse search near CO₂'s critical point). The
trace water of a dry runaway, and the deck reading it, wait on #1442.

The user's, 2026-12-22, after the solver's diagnosis (#1421): the collapse is erratic because
`co2_kept` (study 85's rule above CO₂'s critical point) interpolates `ln p_CO₂` across the level
where the column has already condensed its CO₂. The fix interpolates the grid's total pressure and
takes the CO₂ share of the level above the critical temperature. The rule stays study 85's, but
its outputs change. The column's condensing level filling with the other gases is #1445.

The user's, 2026-12-23, after § 6 (#1447): the crossing is read on the last level that condenses no
CO₂, lifted along the column's own step with CO₂'s condensation left out. Study 85's rule is kept,
with no new constant.

## Sources

- Bullock M.A., Grinspoon D.H. 2001, "The recent evolution of climate on Venus", Icarus 150, 19–37,
  doi:10.1006/icar.2000.6570 (read).
- Graham R.J., Lichtenberg T., Pierrehumbert R.T. 2022, "CO2 ocean bistability on terrestrial
  exoplanets", JGR Planets 127, e2022JE007456, doi:10.1029/2022JE007456, arXiv:2210.00149 (read).
- Haus R. et al. 2016, "Radiative energy balance of Venus based on improved models of the middle and
  lower atmosphere", Icarus 272, 178–205, doi:10.1016/j.icarus.2016.02.048 (through the code's
  `DECK_ALBEDO` and study 19).
- Hashimoto G.L., Abe Y. 2001, "Predictions of a simple cloud model for water vapor cloud albedo
  feedback on Venus", JGR 106(E7), 14675–14690, doi:10.1029/2000JE001266 (abstract only).
- Hu R., Seager S., Bains W. 2013, "Photochemistry in terrestrial exoplanet atmospheres. II. H2S and
  SO2 photochemistry in anoxic atmospheres", ApJ 769, 6, doi:10.1088/0004-637X/769/1/6,
  arXiv:1302.6603 (read).
- Lincowski A.P. et al. 2018, "Evolved climates and observational discriminants for the TRAPPIST-1
  planetary system", ApJ 867, 76, doi:10.3847/1538-4357/aae36a, arXiv:1809.07498 (read).
- Meadows V.S. et al. 2018, "The habitability of Proxima Centauri b: environmental states and
  observational discriminants", Astrobiology 18, 133–189, doi:10.1089/ast.2016.1589,
  arXiv:1608.08620 (read).
- Shao W.D., Zhang X., Bierson C.J., Encrenaz T. 2020, "Revisiting the sulfur-water chemical system
  in the middle atmosphere of Venus", JGR Planets 125, e2019JE006195, doi:10.1029/2019JE006195,
  arXiv:2006.09522 (read, preprint).
- Titov D.V., Ignatiev N.I., McGouldrick K., Wilquet V., Wilson C.F. 2018, "Clouds and hazes of
  Venus", Space Science Reviews 214, 126, doi:10.1007/s11214-018-0552-z (read).
- Zhang X., Liang M.C., Mills F.P., Belyaev D.A., Yung Y.L. 2012, "Sulfur chemistry in the middle
  atmosphere of Venus", Icarus 217, 714–739, doi:10.1016/j.icarus.2011.06.016 (read).
- Not read, cited through the sources above: Gao P. et al. 2015 (desiccated CO₂ airs, through
  Meadows et al. 2018); Krasnopolsky V.A. 2012 (through Lincowski et al. 2018).
