# 89. Titan's interior: its moment of inertia and its shell

> Corrected 2026-12-24 by [study 96](96-titan-organic-nitrogen) § 6: the
> shoreline now takes 22 % of what Titan outgasses, not 0.4 %, and the `ξ`
> that Erkaev et al. 2020's losses allow is 0.26 to 0.53 on the sourced
> Titan, not 0.18 to 0.36.

Issue #534 (track T2, #604): a study written before the code (CLAUDE.md, No invented data,
rule 1). What is left of #534 is Titan: the planets' self-compression was done in #617 (Earth's
$C/MR^2$ 0.3299 against 0.3307), Ganymede comes out within 2 %, and Titan does not. Its
acceptance target, moved from #537 PR 1: Titan's $C/MR^2$ within 2 % of the measured value, and
the asked Titan's ice shell under 230 km with an ocean beneath it.

## How to read this study

Every value below is tagged with how it was read:

- **Code**: read at `main` e98b7ff8 (file and function given).
- **Docs**: read in `docs/science/planet-interiors.md` at the same commit.
- **Abstract**: read in the paper's abstract, or on its publisher's or ESA's page.
- **Table**: read in the named table or section of the paper.
- **Second-hand**: read in a later paper that cites it (named); the primary text was not opened.

Not read in this pass: Durante et al. 2019's text (its value is second-hand), Mitri et al.
2014's numbers, Sohl et al. 2014's own layer table, Kalousová & Sotin 2020, and arXiv:1210.5280
(ice/rock mixtures in a partly differentiated Titan). Nothing was built, run or measured: a
quiet window of another session was open (no build, test or probe).

## 1. What the code does

**Code.** A moon has no builder of its own. `planet::draws::draw` leads to
`interior::interior` (`crates/system/src/planet/interior.rs`), then `rocky` and `condensed`,
which stack three layers from the centre out: an iron core (`eos::core_alloy`), a rock mantle
(`eos::mantle`) and, for a body formed beyond the ice line, one water layer whose law follows
the melting curve when it is cold (`eos::water_on_melting_curve`). `science::structure::integrate`
integrates them (RK4 in the mass coordinate, phase boundaries by Brent's method, shooting on the
central pressure) and returns the radius, the shells and `moment_of_inertia = I / (M R²)`. The
same path serves planets and moons, so moons are self-compressed already.

**Code.** The asked `titan-like` (`crates/system/src/archetype.rs`) pins its mass at 0.0225
Earth masses and draws its water share in 0.40 to 0.50. Nothing in `crates/system` makes a mixed
rock-and-ice layer or a hydrated core: the 300 MPa unconsolidated-core threshold of #532
(`ice_shell::UNCONSOLIDATED_CORE_PA`) only routes Enceladus's tidal heat, and the 2.4 g/cm³
porous core is a comment in `enceladus-like`.

**Docs.** The integration's accuracy table: Titan's radius 2579.8 km against 2574.7 km
(+0.20 %), its $C/MR^2$ 0.3187 against 0.3414 (−6.66 %), with the test's split of no core,
54.5 % rock and 45.5 % ice, an assumption. "No water law changes that (every path tried gave
−6.5 to −7.1 %)". Ganymede, with the sourced split of Rodriguez-Mozos & Moya (2022), comes out
at 0.3067 against 0.3115 (−1.53 %).

**Code.** No test checks a moon's $C/MR^2$ at system level; `structure.rs`'s
`icy_bodies_within_two_percent` checks Titan's radius only. `chain_tests.rs`'s
`an_asked_titan_has_an_ocean` asserts only a shell and an ocean above zero; its doc says the
thickness waits on #534.

## 2. The ice shell

**Code.** `ice_shell::frozen_shell` finds the shell by bisection with `science::ice`'s
conductive law, $k = 651/T$ (Petrenko & Whitworth 1999), so a conductive shell of thickness $d$
over a base at $T_b$ under a surface at $T_s$ carries $q = 651 \ln(T_b/T_s) / d$. The ocean's
floor is the depth where the pressure reaches ice V's (`III_V_LIQUID_PRESSURE`), with the ice's
density down to the shell and a constant `OCEAN_DENSITY` of 1000 kg/m³ below it. The shell's
ice carries `ICE_NH3` = 7e-3 of ammonia per kilogram of ice, times its drawn scatter.

**Docs.** At system engine 82, one seed: Titan's shell 246 km (issue comment: ocean 7.6 km at
engine 82, the water one 917 km layer, 44 % of the mass). Legacy, with its partial
differentiation and its ammonia, gave 125 to 177 km over 63 to 120 km of ocean (seeds 1 to 40).

The shell is set by the heat that reaches its base and by its base temperature, not by how
the rock and ice are arranged below: partial differentiation leaves the radiogenic heat
unchanged (it comes from the rock wherever it lies). A 246 km shell with a 7.6 km ocean is a
shell whose base sits just above the depth of ice V's pressure. Which of the heat, the base
temperature or the ammonia moved it from legacy's 125 to 177 km is not known without a
measurement (section 5).

## 3. What is measured

| Quantity | Value | Source, how read |
|---|---|---|
| Mean radius | 2574.73 ± 0.09 km | Vance et al. 2018, *JGR Planets* 123, 180, doi:10.1002/2017JE005341, Table 1 (Table) |
| Bulk density | 1879.8 kg/m³ | Vance et al. 2018, Table 1 (Table) |
| $C/MR^2$ | "about 0.34", partial differentiation or a core holding much water | Iess et al. 2010, *Science* 327, 1367, doi:10.1126/science.1182583 (Abstract) |
| $C/MR^2$ | 0.3438 ± 0.0005 | Vance et al. 2018, Table 1 and section 2 (Table) |
| $C/MR^2$ | 0.341 ± 0.001 | Durante et al. 2019, *Icarus* 326, 123 (Second-hand: Petricca et al. 2025) |
| $C/MR^2$ | 0.343 ± 0.001 | Petricca et al. 2025, *Nature* 648, 556, doi:10.1038/s41586-025-09818-x, Supplementary Information (Table) |
| $k_2$ | 0.589 ± 0.150 and 0.637 ± 0.224 (2σ): an ocean | Iess et al. 2012, *Science* 337, 457, doi:10.1126/science.1219631 (Abstract) |
| $k_2$ | 0.616 ± 0.067 (1σ) | Durante et al. 2019 (Second-hand: Luan, arXiv:1905.03802) |

The values of $C/MR^2$ come from the Radau–Darwin relation, which assumes a hydrostatic body
(Iess et al. 2010, Abstract; Petricca et al. 2025). They spread from 0.341 to 0.344: a 2 %
band round 0.3414 covers them all.

Petricca et al. 2025 read the dissipation in Titan's tides ($\mathrm{Im}(k_2)$ = 0.135 ± 0.035)
as too strong for an ocean and fit a model without one (Table: a shell of 170 ± 17 km over
378 ± 150 km of high-pressure ice). The ocean stays the reading of Iess et al. 2012, Durante et
al. 2019 and Vance et al. 2018; #534's target keeps it.

## 4. What the published models put inside

| Model | Shell | Ocean | High-pressure ice | Core | Source |
|---|---|---|---|---|---|
| Vance 2018, pure water, three temperatures | 141, 74, 50 km | 130, 369, 420 km, density above 1200 kg/m³ for $k_2$ > 0.6 | ice V and VI, 2 to 164 km | rock 2034 to 2112 km, 2517 to 2616 kg/m³, a hydrated chondrite, no iron core | Table 8, section 4.1.3 (Table) |
| Fortes 2012, *Planet. Space Sci.* 60, 10 | | | | hydrated CI chondrite, 1980 to 2120 km, 2460 to 2570 kg/m³ uncompressed; fully differentiated | Abstract |
| Petricca 2025, no ocean | 170 ± 17 km | none | 378 ± 150 km | 2026 ± 147 km, 2591 (+248/−227) kg/m³ | Main text, Extended Data Fig. 3 (Table) |
| Castillo-Rogez & Lunine 2010, *GRL* 37, L20205 | | | | hydrated at first, partly dehydrated; a dry inner core under about 1300 km | Abstract (Second-hand: Fortes 2012) |
| Baland et al. 2014, *Icarus* 237, 29 | 40 km or more | under 100 km, 1300 to 1350 kg/m³ | yes | above 3400 kg/m³, with iron | Abstract |
| Sohl et al. 2014, *JGR Planets* 119, 1013 | under 110 km | over 180 km, water and ammonia, NH3 under 5 % | yes | hydrated rock | Abstract |

Shell thickness, published: 40 km or more (Hemingway et al. 2013, *Nature* 500, 550, and
Baland et al. 2014), 55 to 80 km (Schumann resonance, Vance et al. 2018 section 3.4), under
110 km (Sohl et al. 2014), 130 to 140 km (Noyelles & Nimmo, arXiv:1403.2276, Abstract), 170 ±
17 km (Petricca et al. 2025, no ocean). Legacy's band of 50 to 200 km (Iess et al. 2012) holds
all of them; #534's 230 km bound is looser still.

Two readings explain 0.34. **Partial differentiation**: rock and ice stay mixed to some depth
(Iess et al. 2010; Barr & Canup 2008, the legacy's law). **A hydrated, iron-free core**: Titan
is fully differentiated, but its rock kept its water and is light, about 2.5 to 2.6 g/cm³
(Fortes 2012, Vance et al. 2018, Petricca et al. 2025). The recent models take the second;
Baland et al. 2014, with an iron-bearing core above 3.4 g/cm³, fit a thin dense ocean instead.

## 5. Options

**A. Port legacy's partial differentiation** (`differentiation::differentiated_share` and
`partly_differentiated`, tag `legacy-final`). A share $s$ of the ice separates: $s$ is what the
kept accretion heat melts, $h \cdot \tfrac35 GM/R / L_\mathrm{ice}$, with $h$ = 0.057, a
calibration on Callisto and Titan, and $s$ = 1 above an impact energy of 2.26 times the Moon's,
a calibration between Callisto and Ganymede (Barr & Canup 2008, 2010). The rest of the rock and
ice becomes a mixed layer, which `structure::integrate` would need as a new material (the rock
and water laws mixed at a common pressure). Costs: the impact energy needs the moons' impact flux
(`giant_moon_flux`, #977, not ported); without it Ganymede, Europa and Enceladus would come out
partly differentiated and Ganymede would lose its 0.3115. Two calibrations, and legacy's Titan
came out at 0.346 to 0.353 (Docs, seeds 1 to 20), up to +3.4 %, outside 2 % at its top. Gains:
every drawn icy moon, and Callisto (0.355, Anderson et al. 2001), get a moment from one law.

**B. A hydrated, iron-free core for the asked Titan** (recommended). The `titan-like`
archetype pins a rock core without iron at a sourced density (Petricca et al. 2025's 2591
kg/m³, inside Vance et al. 2018's 2517 to 2616 and near Fortes 2012's 2460 to 2570), under its
drawn water. The integration needs a hydrated-rock law: candidates are an antigorite equation of
state (to source in the plan) or the density held constant, Titan's centre staying at a few GPa;
the plan sources one and tests it. Costs: drawn moons and Callisto stay fully differentiated (a
departure, to a follow-up issue). Gains: no calibration, no dependency on #977, and the model
the recent literature fits.

**C. Leave the structure and document the departure.** Rejected: #534's target is the value.

## 6. Recommendation

1. **Option B for Titan's moment.** The plan sources the hydrated rock's law, pins the core
   density and checks the asked Titan's $C/MR^2$ within 2 % of 0.3414 over the drawn water
   shares, and the radius within 2 %. It moves `structure.rs`'s Titan row off the assumed split.
   A system output change: system engine 94 or later.
2. **Measure the shell before deciding its fix.** On the asked Titan (tier-3 tests, a temporary
   counter, in an announced window): the heat at the shell's base by source, the base
   temperature, the ammonia per kilogram of ice and the shell and ocean thicknesses, before and
   after option B. If the shell stays over 230 km, the measurement says whether the heat, the
   base temperature or the ammonia moved it from legacy's 125 to 177 km, and a second part
   fixes that cause. Vance et al. 2018's dense ocean (over 1200 kg/m³) against the code's
   constant 1000 is a candidate, to read with #1377.
3. **Follow-up issue**: partial differentiation of drawn icy moons and Callisto (option A, or a
   rule from the hydration history), waiting on #977.

Decisions left to the user: option A or B; which density pins the core (2591, Petricca et al.
2025, recommended); whether the shell fix belongs to #534 or to its own issue once measured.

## 7. Decisions (2026-12-18)

The user followed the recommendation:

1. Option B: a hydrated, iron-free core pinned on `titan-like`.
2. Its density: 2591 kg/m³ (Petricca et al. 2025).
3. The shell is measured on the asked Titan before and after option B; a second part of #534
   fixes the cause the measurement finds if the shell stays over 230 km.
4. Partial differentiation of drawn icy moons and Callisto goes to a follow-up issue, waiting
   on #977.
5. The core takes a constant density of 2591 kg/m³. Petricca et al. 2025's models take
   uniform layers ("The radial layers are assumed to be uniform, that is, described by average
   physical properties", Methods, read in the PMC text, PMC12711566): 2591 is a mean
   density, not a zero-pressure one. A new constant-density law keeps their convention; the
   core is not compressed (a departure, documented).
6. The water share of `titan-like` is pinned at 0.329, derived from Petricca et al. 2025's
   core (radius 2026 km, density 2591 kg/m³) and Titan's mass: $1 - \rho_c \tfrac43\pi
   r_c^3 / M$. A two-layer check (the core, then water of uniform density) gives a water
   density of 1207 kg/m³ and $C/MR^2$ = 0.3454. The draw of 0.40 to 0.50 would leave Titan
   too large under a 2591 core.

## 8. Titan's nitrogen with the hydrated core (2026-12-19)

The branch's final review found that the asked Titan's air would change; the user asked for this
study before the pull request.

### 8.1 Measured (temporary probe, never committed; 8 seeds of the system draw, `titan-like`)

| | main 07c26d59 (water drawn 0.40 to 0.50, iron core) | branch (water 0.328, hydrated core) |
|---|---|---|
| Surface pressure | 0.17 to 2.08 bar | 0.13 to 0.98 bar |
| Collapsed (N2 at its frost, 63 to 65 K) | 2 of 8 | 4 of 8 |
| Near Titan's 1.467 bar, 93.7 K | 4 of 8 (1.01 to 2.08 bar) | none |

### 8.2 Why (code, read on the branch)

- N2 comes from the NH3 of the ice: `inventory` gives `nh3 = ICE_NH3 · ice` (7e-3, Source:
  Biver et al. 2022), `decomposed` turns a share ξ of it into N2 (`AMMONIA_DECOMPOSED`, 0.120,
  `crates/science/src/outgassing.rs:127`). Titan's ice carries no N2 (its disc is 49 K, over the
  30 K trapping gate), and the rock adds `ROCK_N2` · rock, about 0.005 bar.
- ξ is a **Calibration fitted on the reference Titan**, the `TITAN` fixture
  (`crates/system/src/planet/tests.rs`): water 0.45, an iron core of 0.20 (not sourced). The
  docs list it as a departure: "ξ is fitted on one body and absorbs its inputs (its 45 %
  water)" (`docs/science/planet-atmospheres.md`, *Titan's nitrogen*).
- The weight of N2 goes as the ice mass times g/(4πR²), so as `w · M² / R⁴`. From the fixture to
  the asked Titan the ice falls by 0.328/0.45 = 0.73 and the radius rises (about 2480 km to
  2587 km over the main seeds' mid-range), so about 0.62 times the N2 at the same ξ.
- The collapse is decided by the climate (`settle.rs`, `under_light`): it starts from the grey
  body's temperature, caps N2 at its saturation weight and climbs; an inventory under about
  0.2 bar cannot lift itself off the frost line. The volatile scatter (0.3 dex) spreads the
  seeds across that edge.

### 8.3 What the literature says (agent search; direct or second-hand as marked)

| Question | Answer | Source |
|---|---|---|
| Where Titan's N2 comes from | NH3 accreted with ices dominates; accreted organics could give up to about 50 % | Mandt et al. 2014, *ApJL* 788, L24 (direct); Miller, Glein & Waite 2019, *ApJ* 871, 59, doi:10.3847/1538-4357/aaf561, Abstract (direct) |
| N held in organics | 1.2e21 kg (about 133 times the air), with 45 wt % organics in the rock at 2.8 wt % N | Miller et al. 2019, § 2 (direct) |
| N in ices | 8.4 to 9.7e19 kg (67P-like NH3), 2.3e20 kg (Hale-Bopp-like) | Miller et al. 2019 (direct) |
| Total lost to escape | 0.5 to 16 times today's air (thermal); sputtering about 0.6 times in the first Gyr | Erkaev et al. 2020, arXiv:2010.12342, Abstract; Mandt et al. 2014, § 3 |
| Decomposed share ξ allowed | 0.18 to 0.36 with Erkaev's loss factors | `planet-atmospheres.md`, *Titan's nitrogen* (from Erkaev et al. 2020, Table 3) |
| Organic share of a hydrated core | 17 to 23 wt % (Néri et al. 2020), about 22 wt % (Reynard & Sotin 2023, *EPSL* 612, 118172) | second-hand, via a review |
| Collapse | pressure falls smoothly with albedo (1.14 bar at 0.2 to 0.09 bar at 0.7); freezing needs an albedo over about 0.65 at 4 Ga; no bistability is claimed | Charnay et al. 2014, arXiv:1407.1791, Table 2 and § 4.3 (direct) |

No source gives N per kilogram of Titan's rock outgassed today; the organic route needs an
organic share (second-hand), an N content (Miller, direct) and a release efficiency (about 2 %,
Glein 2015, second-hand only). That is #690.

### 8.4 Options

- **A. Refit ξ on the sourced Titan.** Move the `TITAN` fixture to the archetype's sourced
  composition (water 0.328 by the Definition of § 7, the hydrated core, no iron) and refit
  `AMMONIA_DECOMPOSED` on Titan's N2 (1.418 bar by weight) as #679 did. Estimate: ξ about 0.19
  (0.120 / 0.62), inside the 0.18 to 0.36 the escape allows, where 0.120 was under it. One
  calibration, refitted; no new rule. Effect: every body whose N2 comes from NH3 (drawn icy
  moons, ice worlds beyond the trapping gate) gets about 1.6 times its N2 from that route; the
  asked Titan comes back to the reference fit (its seeds spread by the 0.3 dex scatter, as on
  main). The climate tests on the reference Titan (`settled_tests.rs`, 1.467 bar, 94 K) keep
  their targets but the fixture's radius and gravity move: mapgen1's #750 must be told.
- **B. Add the organic nitrogen of the core.** A rock term from Miller et al. 2019 (2.8 wt % N
  in organics) times an organic share (17 to 23 wt %, second-hand) times a release efficiency
  (second-hand only), then refit ξ on what remains. More sourced in spirit, but two of its
  three numbers are second-hand or missing: it is #690's study, not this branch's.
- **C. Keep the fixture, accept the asked Titan's thinner air** (documented departure). The user
  rejected shipping that.

### 8.5 Recommendation

A on this branch: it removes an unsourced input (the fixture's iron core of 0.20 and 0.45 of
water) from the calibration, puts ξ inside the range the escape literature allows, and brings
the asked Titan back to its target. B stays in #690, which will refit ξ again on what the
organics leave. To decide: A (ξ refitted, the census of drawn icy moons' N2 measured before and
after in tier 3) or B now.

### 8.6 Decision (2026-12-19)

The user chose A: the `TITAN` fixture takes the sourced composition and ξ is refitted on
Titan's N2 on the #534 branch; the drawn icy moons' N2 is measured before and after in tier 3.
B stays in #690.

## 9. Titan's methane on the sourced interior (2026-12-19)

Option A of § 8 was started (Task 6, uncommitted): with the `TITAN` fixture moved to water
0.328 and the hydrated core, ξ refits to **0.224** (6.297 bar of N2 at ξ = 1, rock 0.0045 bar;
bare N2 1.415 bar, inside Erkaev et al. 2020's 0.18 to 0.36). But the reference Titan then
keeps **no methane**: it outgasses about 7.7 bar of CH4 over 4.5 Gyr where the photolysis
destroys about 11 bar (before: 14.4 bar outgassed, 2.11 bar left, 37 times the 0.057 bar
seen, #692). Its air is no longer reducing and it has no seas: `titan_keeps_its_methane`,
`titan_outgasses_no_co2`, `a_held_back_air_differs_only_by_its_co2` and `titan_has_its_seas`
fail. Study 28 had seen it: "below 0.25 the methane is gone" (its § on the water share).

### 9.1 Why both gases cannot be fitted at once (code)

N2 from NH3 and CH4 share one term, `LID_SHARE` × release × `ICE_x` × ice mass
(`crates/system/src/planet/air.rs:475-496`): with the N2 pinned at 1.418 bar the CH4 supply is
1.418 / (0.8224 ξ) bar. Keeping methane over the photolysis needs ξ ≤ about 0.15 and
`LID_SHARE` about 0.3: ξ under the escape range, and a lid share further above every published
outgassing efficiency. `LID_SHARE` has no numeric fit (study 21 part 5: "no number"; Mars's
only pin is `mars_keeps_a_trace`, 2 to 50 mbar). Y (`CH4_PER_LYMAN_ALPHA_PHOTON`, 14.1) is fitted
on Titan's present loss rate (Yung et al. 1984, Table 5B), not on its composition.

### 9.2 What the literature says (agent search; direct or second-hand as marked)

| Question | Answer | Source |
|---|---|---|
| Present net loss | about 300 kg/s, 2e17 kg in the air: about 20 Myr | Wakita 2025, arXiv:2503.19118, § 1 (direct, citing Tobie 2012, Wilson & Atreya 2009) |
| Methane's age | at most 470 Myr, 940 Myr with enough resupply, no lower bound; up to 11 times the present inventory released | Mandt et al. 2012, *ApJ* 749, 160, Abstract (direct) |
| Supply | episodic outgassing from clathrates, three episodes (no mass per episode found) | Tobie, Lunine & Sotin 2006, *Nature* 440, 61 (second-hand) |
| Crustal CH4 reservoir | 4 to 6e19 kg (about 6.5 to 10 bar); bulk CH4 at most 0.3 to 0.4 wt % of the water; most stays inside | Tobie, Gautier & Hersant 2012, *ApJ* 752, 125, Table 3 (direct) |
| Outgassing efficiency | 1 to 6 % (Ar, Miller et al. 2019, second-hand), 7.5 to 9 % (40Ar, Tobie et al. 2012), about 2 % (N2, Glein 2015, second-hand) | as cited |
| Comets' CH4/H2O | 0.15 to 2.7 mole % (IR), 0.4 % for 67P, "typical" 0.8 % | Biver et al. 2022, arXiv:2207.04800, Table 3 (direct) |

So the model's steady supply over 4.5 Gyr against a photolysis that destroys it is the
departure (#692, #1070): Titan's methane is a young stock, resupplied in episodes. A steady
supply gives either nothing or a large stock, never the 0.057 bar seen; the old fixture landed
on the large side (2.11 bar), the sourced one on the empty side.

### 9.3 Options

- **M1. Ship the core, keep the old fixture and ξ.** Drop Task 6; open the #534 pull request
  with the hydrated core, documenting that the asked Titan's air is thinner (0.13 to 0.98 bar,
  4 of 8 seeds collapsed) because the volatile calibrations still rest on the 45 % fixture;
  widen #1070 to "Titan's volatiles on the sourced interior" (a young, episodic methane supply
  bounded by Mandt et al. 2012, and ξ refitted with it) and take it next. Fast; the departure
  is on the asked Titan only (drawn icy moons and the reference Titan unchanged).
- **M2. Do #1070 inside this branch.** A study and a plan for a young methane stock (Mandt's
  age as the window, Tobie 2012's reservoir as the bound), then ξ refitted on the sourced
  fixture. One coherent change; the #534 pull request waits for it.
- **M3. Refit `LID_SHARE` and ξ together on Titan.** About 0.3 and 0.15: both move away from
  their sources (ξ under the escape range, the lid share further above the efficiencies),
  and Mars and every stagnant lid move. Not recommended.

### 9.4 Recommendation

M2 if one pull request is preferred, M1 otherwise; M3 no. Both need the same #1070 study; M1
delivers the core first, with a documented and temporary departure on the asked Titan's air.

### 9.5 Decision (2026-12-19)

The user chose M2: #1070 is studied and done inside the #534 branch (a young, episodic
methane stock bounded by Mandt et al. 2012 and Tobie et al. 2012), then ξ is refitted on the
sourced fixture; the #534 pull request waits for it.

## 10. A young methane stock (#1070, inside #534)

### 10.1 What is known (agent search; see the marks)

| Fact | Value | Source |
|---|---|---|
| Episodes | three: after accretion; about 2 Gyr ago (silicate core convects); within the last 500 Myr (ocean crystallises), declining now | Tobie, Lunine & Sotin 2006, *Nature* 440, 61: abstract direct, timing from ESA's 2006 release (second-hand); masses per episode **not found** (paywalled) |
| Methane's age | at most 470 Myr (940 Myr with resupply); up to 11 times the present inventory released since | Mandt et al. 2012, *ApJ* 749, 160, Abstract (direct) |
| Other age bounds | at most 630 Myr (Sotin 2012), 730 Myr (Rodriguez 2011), from surface hydrocarbons | arXiv:2501.00971 (second-hand) |
| Present loss | about 300 kg/s; the air's 2e17 kg lasts about 20 Myr | Wakita 2025, arXiv:2503.19118, § 1 (direct) |
| Crustal reservoir | 4 to 6e19 kg (6.5 to 10 bar) | Tobie, Gautier & Hersant 2012, *ApJ* 752, 125 (direct) |
| Balance | no source states supply equal to loss | Hörst 2017, arXiv:1702.08611 (direct) |

In the model's own numbers the sourced Titan's steady supply, about 1.7 bar/Gyr, equals the
present destruction (Y on Yung et al. 1984: about 1.7 bar/Gyr at g = 1.34): a steady supply
sits on the knife's edge, a pulse does not.

### 10.2 Designs

- **E1. The last episode.** The CH4 the body outgasses over its life is released evenly, except
  a share `f` of it, released over the last `τ` (the last episode), on top. The stock today is
  `methane_left` over that window (the steady part as now, the pulse over `τ`). `τ` = 470 Myr,
  Mandt et al. 2012's bound (Source). `f`: a **Calibration** fitted on Titan's methane seen,
  0.057 bar by weight (air plus seas, the `TITAN_METHANE_SEEN` of the tests), on the sourced
  fixture; estimate about 0.1. Every icy body gets its own pulse from its own inventory;
  Callisto-like bodies, far under the photolysis, keep nothing. It replaces #692's kept 2.11 bar
  (the "subsurface reservoir" departure) by the seen stock.
- **E2. A steady supply, `ICE_CH4` fitted on Titan.** Keep the model, fit the comets' CH4
  (sourced 0.8 %, range 0.15 to 2.7 %) on Titan's 0.057 bar. Rejected by #692's own text ("fitting
  the comets' `ICE_CH4` ... against their own sources"), and the knife's edge makes the fit
  unstable: a few % on the supply swings the stock between 0 and bars.
- **E3. A floor.** Titan-like bodies keep at least the present-day steady balance (supply
  rate times the present lifetime). No source states the balance (Hörst 2017): an invented
  rule. Rejected.

### 10.3 Recommendation

E1, with ξ refitted after it (0.224 on the sourced fixture, Task 6). One calibration (`f`)
replaces the hidden one (the 2.11 bar "reservoir"), with a sourced target (0.057 bar) and a
sourced window (470 Myr). To decide: E1, and whether `τ` takes Mandt's 470 Myr or the
episode's "within the last 500 Myr" of Tobie et al. 2006 (second-hand).

### 10.4 Decision (2026-12-19)

The user chose E1 with τ = 470 Myr (Mandt et al. 2012). `f` is fitted on Titan's 0.057 bar
on the sourced fixture; then ξ is refitted (Task 6).
