# 82. A convective layer cut off from the ground, and a balance that returns its lower bound

Issue #850: Earth with plates off and 52 bar of CO₂ never settles its
upper atmosphere's loop. Study 46 § 3 saw the passes flip between 440.4
and 239.75 K and read 239.75 K as the balance falling back on the grey
body; study 49 § 5 found the RCE itself not converging on this planet.
This study traces both on `main` after #999 and #1299, finds two
separate defects, and records the user's choice (track T11, #757).

Measured on main 3c956c2f (#1315 merged) with throw-away probe code in
a worktree, through the tier-3 census `the_upper_air_census`
(`crates/system/src/climate/heavy_tests.rs`), whose last planet is this
one: `earth()` with `plates = false` and the CO₂ set to 52 bar
(`HOT_EARTH_CO2`). No file of the repository changed, no system or world
drawn. Release builds.

## 1. The case on today's main

The loop ends `Failed(Rce(NotConverged))` on its first pass: 60 steps,
largest gain 1.84e-2 W/m² against a tolerance of 1.71e-2 W/m². The
climate before the loop is kept: 439.23 K, Bond albedo 0.4665, light
181.51 W/m², surface 58.72 bar (52 bar CO₂ plus the vapour). The
balance takes 80 levels per decade (`Profile::CO2_PLATEAU`, study 81:
this air's CO₂ saturates at its grey body), the RCE 20
(`Profile::CLIMATE`).

The residual falls steadily (42.5 W/m² at step 0, 0.26 at step 30,
0.030 at step 54, 0.0184 at step 60): no cycle. With 61 steps the first
pass converges. Raising `MAX_ITERATIONS` does not end the failure (§ 3).

## 2. The air takes the light, the ground gets little

At convergence of the first pass, the air absorbs 169 of the 181.5
W/m² the planet absorbs; about 12.6 W/m² reach the ground. The RCE
holds the surface at the balance's temperature and treats convection as
`T = max(T_radiative, adiabat)`, the adiabat continued from that
surface (study 46 § 2). The profile it finds on each grid, and its
energy budget (W/m²; a level is "on the adiabat" within
`RADIATIVE_MARGIN_K`):

| RCE grid (levels per decade) | 20 | 40 | 80 | 160 |
| --- | --- | --- | --- | --- |
| Steps of the first pass | 61 | 83 | 158 | 340 |
| Largest excess over the adiabat, near 9 to 13 bar (K) | 58 | 73 | 95 | 122 |
| Tropopause (bar) | 0.93 | 0.78 | 0.74 | 0.74 |
| Net infrared at the ground, upward | +13.7 | −10.5 | −21.1 | −24.1 |
| Sum of the gains of the levels on the adiabat | −1.0 | −22.1 | −34.0 | −39.4 |
| Light absorbed by the air | 168.95 | 169.17 | 169.28 | 169.34 |

From the ground up to about 1.8 bar every level is radiative, above the
adiabat: a stable layer. Between about 1.8 and 1.0 bar the levels touch
the adiabat continued from the ground and lose up to 39.4 W/m², which
the rule `max(T_radiative, adiabat)` lets convection supply. Nothing can
supply it: convection does not cross the stable layer under it. On the
finer grids the stable layer grows warmer than the ground (463 K at 21
bar over a 439 K surface on 80 levels), the ground receives the
difference (12.6 W/m² of light plus 21 to 24 W/m² of net infrared) and
has no outlet. The two nearly match (36.7 against 39.4 W/m² on 160
levels): the energy the detached layer takes is the energy the ground
cannot give away.

The same sum on the census's other planets, on 20 levels, where the
layer on the adiabat touches the ground:

| Planet | Air's light | Net infrared at the ground | Gains on the adiabat |
| --- | --- | --- | --- |
| Earth, no O₂ | 46.65 | +64.66 | −100.34 |
| Earth, its O₂ | 56.79 | +74.25 | −99.39 |
| Earth, its O₂, 3300 K star | 92.79 | +79.66 | −71.05 |
| Mars | 2.60 | +102.31 | −1.36 |
| Titan | 0.27 | +0.73 | −0.49 |

There the ground feeds the layer it touches (Earth's 100 W/m² is the
order of its latent and sensible heat), as Manabe & Strickler (1964)
require. Only a layer cut off from the ground is wrong.

The stable layer itself is expected: Selsis et al. (2023) find radiative
layers above the surface of thick steam atmospheres once the stellar
flux vanishes at depth, and note that imposing an adiabat there "would
require an unphysical downward convective flux"; Tolento & Robinson
(arXiv:1808.00579) find Venus's and Titan's profiles "stabilized against convection
by the absorption aloft of solar energy"; Nicholls et al. (2024) find
deep isothermal, convectively stable layers. What is not expected is
the layer above it, fed as if it touched the ground; and the growth of
the stable layer's excess with the grid, which this study does not
explain and leaves to be measured once the detached layer conserves its
energy.

## 3. How the loop flips

On 20 levels with the steps uncapped (or the unconverged profile
accepted), the first pass's profile gives the balance a root at 441.15
K. The second pass's RCE, started from that profile, finds no stable
layer at all (every level up to 15 bar on the adiabat); relaxed toward
the first by `RCE_RELAXATION` (0.7) in σ, the mixture puts its
tropopause on the first level above the ground (52.57 bar, 380.8 K),
the side change of study 49 § 1 over the whole column. Under it the
balance's excess is flat over the hot range (−18.3 W/m² at 430 K,
−17.4 at 460 K) and positive at the grey body (+53 W/m² at 241.5 K).

On 160 levels the second pass keeps a sound tropopause (0.68 bar), but
the excess still reads +13.7 W/m² at 240 K and +28.4 at 200 K, −29.4 at
430 K, then crosses zero again near 445 K: three sign changes between
150 and 460 K.

On 40 levels the excess happens to be negative at the grey body; the
loop finds 443.2 K and reaches the cap of 8 passes with the surface
settled (4.8e-3 K) and the profile still moving 0.07 K.

## 4. The balance returns its lower bound

Both root searches, `first_balance` (`crates/system/src/climate/wet.rs`,
the wet path) and `surface_root` (`crates/science/src/balance.rs`, the
dry path), start at the grey body and return it as the root when the
excess there is already positive. The bound rests on "the column
radiates no more than its surface". Under an upper profile that is no
longer true: above the tropopause the column takes the profile's
temperatures (`UpperProfile::at`), and under it the adiabat plus the
profile's excess in σ, whatever the surface; a profile made for a
440 K surface and laid over a 240 K one sends out more than that
surface absorbs. The search then returns the grey body as a root, and
the loop reads a move of −200 K: study 46's flip is this wrong answer,
not a missing root.

## 5. The literature

**Manabe & Strickler (1964)**, § 2b, eqs. (4), (5a), (5b): a convective
layer "in contact with the earth's surface" changes its mass-weighted
temperature by its radiative heating plus what the ground gives,
`−F₀ + S₀` (eq. 4: the ground "gives away as much heat as it receives,
and does not have any capacity of heat storage"). "For a convective
layer which is not in contact with the earth's surface, [eq. 5a] should
be satisfied, because in this case there is no convective heat exchange
with the earth's surface": the layer's net change equals its radiative
change, so in equilibrium its radiative heating sums to zero. A
non-convective layer is in local radiative equilibrium (eq. 5b). The
surface temperature is an outcome of these constraints and the balance
at the top. Read in full (GFDL's copy).

**Malik et al. (2019)**, § 2.2, eqs. (17) to (21): HELIOS adjusts
super-adiabatic lapse rates, citing Manabe et al. (1965) and Manabe &
Wetherald (1967), and conserves the enthalpy of each convective region:
the region's temperatures become `Θ (P₀/P)^(−κ)`, with `Θ` set by the
region's enthalpy integral (after Mendonça et al. 2018). Each
contiguous region gets its own `Θ`.

**Mollière et al. (2015)** (petitCODE) applies the Schwarzschild
criterion layer by layer, the adiabat anchored on the layer above, and
lets at most two layers switch per iteration; no ground. **Nicholls et
al. (2024)** (AGNI) solves for a constant net flux at every level by
Newton's method, with mixing-length convection and the surface
temperature an unknown: energy is conserved by construction and a
detached convective zone needs no special case.

Manabe & Wetherald (1967) were not read (no copy reached); everything
said here of the Manabe scheme is from the 1964 paper.

## 6. Options

| Option | What it does | Number added | Outputs |
| --- | --- | --- | --- |
| A. Energy-conserving adjustment with the ground, `T_s` from the RCE (Manabe & Strickler, eq. 4) | The RCE sets the surface; the loop's balance changes role | None | Every planet, Earth included; study 46's option A reopened |
| B. Each convective region conserves its energy | A region touching the ground stays as today (the ground feeds it, eq. 4); a region cut off from it follows an adiabat from its own base, shifted until its gains sum to zero (eq. 5a, Malik's `Θ`) | None (a definition) | Only columns with a detached region; Earth expected unchanged (to check against the digests) |
| C. Detect and fail | A new loop end for a detached region; the skin climate kept; departure documented | A detection threshold | None for #850, which already fails |
| D. With any of them: the lower bound under an upper profile | A positive excess at the grey body under an upper profile is a failed balance, not a root | None | Only the cases that return a false root today |

## 7. Decision

### First decision: B and D (the user's, 2026-12-13)

- B follows Manabe & Strickler's eqs. (4) and (5a) inside the RCE's
  Λ-iteration: a convective region touching the ground keeps today's
  rule; one cut off from it is solved for the shift of its adiabat that
  makes its gains sum to zero.
- D: under an upper profile, `first_balance` and `surface_root` report a
  positive excess at their lower bound as a balance that did not
  converge, and the loop ends `Failed(Balance)`.

### What the probe found against B

B, as defined (a region on the adiabat but separated from the ground by
any radiative level), also cuts Earth's troposphere off. On the census
(20 levels per decade), the convective levels separated from the
ground, and the sum of their gains:

| Planet | Levels cut off | Gains, W/m² | Pressures, bar |
| --- | --- | --- | --- |
| Earth, no O₂ | 11 | −96 | 0.56 to 0.18 |
| Earth | 9 | −94 | |
| Earth around a 3300 K star | 8 | −70 | |
| Mars | 0 | | |
| Titan | 24 | −0.36 | |
| #850, 52 bar of CO₂ | 3 | −1.0 | |

Earth's cause is a pocket of 0.02 K at its second level, 0.734 bar
(275.81 K against an adiabat of 275.79 K): a radiative level by the
1e-6 K margin (`RADIATIVE_MARGIN_K`), and the troposphere above it
counts as detached. #850's pocket is 58 to 122 K (20 to 160 levels per
decade). Telling the two apart needs a connection threshold that no
source read here gives: B would bring a calibration.

### Second decision: D now, then A (the user's, 2026-12-13)

- D first, on its own pull request (#850 `fix/850-balance-lower-bound`):
  no new number. A first version refused any excess at or above zero at
  the grey body, and moved two reference systems: seven of their bodies'
  keyframes went from `settled` to `failed`, with temperatures within
  0.01 K. Their excess at the grey body is 0 or rounding (up to
  4.4e-16 W/m²): two nearly airless hot planets (1e-24 bar) and a 65 K
  body whose vapour is 1e-33 bar, negative 0.01 K under it. So the grey
  body is refused only when the excess is still at or above zero one
  solver tolerance (0.01 K, study 25) under it, the bracket
  `regula_falsi` would return; #850's +53 W/m² is refused, the
  reference systems are unchanged, bit for bit. The boiling point,
  the other lower bound, is a floor of the vapour's phase, not of the
  radiation, and is kept.
- Then A, the RCE setting `T_s` with an energy-conserving adjustment
  (Manabe & Strickler, eq. 4 and 5a; Malik et al. 2019, eqs. 17 to 21):
  the closest to the literature, and it removes both the loop's flip
  (no root sought under a profile solved for another surface) and the
  question of detached regions (the adjustment conserves energy, so the
  0.02 K pocket needs no threshold). Its own study comes first
  ([study 83](83-rce-sets-surface-temperature)): the
  convective scheme, how the ice albedo, the vapour, the carbon
  thermostat and the collapse wrap around an RCE that sets `T_s`, and
  the grid (#1310), on which the ground's net infrared now hangs
  (+13.7 to −24.1 W/m² from 20 to 160 levels per decade, § 2).

## Sources

- Manabe, S., & Strickler, R. F. (1964). Thermal equilibrium of the
  atmosphere with a convective adjustment. *Journal of the Atmospheric
  Sciences*, 21, 361–385.
  doi:10.1175/1520-0469(1964)021<0361:TEOTAW>2.0.CO;2.
- Malik, M., et al. (2019). Self-luminous and irradiated exoplanetary
  atmospheres explored with HELIOS. *The Astronomical Journal*, 157,
  170. doi:10.3847/1538-3881/ab1084.
- Mollière, P., et al. (2015). petitCODE. *The Astrophysical Journal*,
  813, 47. doi:10.1088/0004-637X/813/1/47.
- Nicholls, H., Pierrehumbert, R. T., Lichtenberg, T., Soucasse, L., &
  Smeets, S. (2024). Convective shutdown in the atmospheres of lava
  worlds. arXiv:2412.11987.
- Selsis, F., et al. (2023). A cool runaway greenhouse without surface
  magma ocean. *Nature*, 620, 287–291. doi:10.1038/s41586-023-06258-3.
- Tolento, J. P., & Robinson, T. D. A simple model for radiative and
  convective fluxes in planetary atmospheres. *Icarus*;
  arXiv:1808.00579.
- Studies 46 (§§ 2, 3), 49 (§§ 1, 5), 79 and 81.
