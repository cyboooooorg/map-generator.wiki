# 89. Titan's interior: its moment of inertia and its shell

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
