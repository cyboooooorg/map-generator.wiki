# Study: converging the outer RCE loop (T11, issue #852 part 2)

> Study 49, 2026-12-02 to 2026-12-03, for issue #852 part 2 (the loop of
> the radiative-convective equilibrium over the settled climate, track
> T11 #757, roadmap #427); § 8 added 2026-12-24 for issue #1431,
> § 9 added 2026-12-26 for issue #1496. It
> follows study 46 (`46-column-upper-atmosphere`), §§ 2, 3, 6 and 9,
> whose § 9 points here. The question is the loop's numerics, not the
> column's physics. The user's decisions are in "Decisions"; §§ 1 to 6,
> 8 and 9 are the measurements behind them, in the order they were made.

## Decisions (user, 2026-12-02, 2026-12-03, 2026-12-24 and 2026-12-26)

1. **The water under rule C's switch** (§§ 1, 3): option A. The floor
   r_min applies under the switch too, `min(saturation, max(law,
   r_min))`, so the water no longer jumps across the switch. A
   departure from Manabe & Wetherald, who measured r_min in the
   stratosphere. Option B (the law up to the cold point) was not what
   Dacie et al. (2019) do and made the M-dwarf Earth cycle.
2. **The excess read in σ** (§ 4), as the switch already was: read in
   pressure, a move of the surface pressure of about 2e-6 bar made the
   first level read a sliver of the pocket above it and forced one RCE
   step per pass.
3. **Titan's haze slab out of the RCE's heating until #750** (§ 2):
   the single slab put 2.38 W/m² on the 70 K top level, and the first
   equilibrium did not converge. The albedo keeps the haze.
4. **The stop** (§§ 5, 6): the design's rule back (the surface under
   0.01 K), with each level's move under max(ε_i, 0.05 K), ε_i = τ /
   max(λ_i, the Λ floor) the step the RCE declines at its tolerance
   ("2f"). The "no RCE step" stop of the plan was dropped. The pass cap
   stays 8, the relaxation 0.7, and the excess keeps being relaxed
   (option E made Titan cycle).
5. **The tier-1 cost**: the two chain tests whose hot Earth (0.4 au, a
   dry runaway) loops 6 to 8 passes keep their draw checks in tier 1;
   what they checked on both paths is asserted on the shared reference
   7's earth-like in tier 2 (first moved whole to tier 2, then split,
   since tier 2 asserts only on the shared references).
6. **The pass cap and the oscillation stop** (§ 8, user, 2026-12-24, issue
   #1431): the cap goes from 8 to 30 passes and the oscillation stop is
   removed. This replaces the cap of decision 4.
7. **A level that crosses the tropopause, and methane on both sides of
   it** (§ 9, user, 2026-12-26, issue #1496): the relaxation reads the
   level's own temperature, and methane follows one rule, as the water
   since decision 1.

With decisions 1 to 5, every planet of the census settled in 3 to 5
passes (Titan 96.79 K), seed 7 in 5, the hot Earths of § 5 in 5 to 6; #850's case
fails on its first RCE and keeps its climate (#850).

## Purpose and method

The loop of `feat/852-rce-loop` (`crates/system/src/planet/climate/rce_loop.rs`
at acd45a1d) fails on two planets of the census (task 6):

1. Tier 2's regulated Earth-like planet (seed 7, "MGS 20230 b", no O₂,
   a 6106 K star) never settles: from pass 3 its tropopause alternates
   between two adjacent levels of the climate grid, its CO₂ by about
   3 %, and the loop ends capped at 8 passes. The tier-1 fixture Earth
   without O₂ settles.
2. Titan's first equilibrium does not converge in 60 iterations
   (residual 2.3e-3 W/m² against a tolerance of 1.8e-4), so the loop
   fails on pass 1. Study 46's probe settled Titan at 96.807 K in 4
   passes.

Both were measured with temporary prints and environment switches in a
throwaway worktree at acd45a1d (the patch is kept outside the
repository; nothing committed): the release CLI
(`map-generator system --seed 7 --archetype earth-like=1`) for the
first, the tier-3 census `the_upper_air_census` filtered to Titan for
the second. Every switch below is a diagnostic, not a proposal to tune.
CO₂ is given as its partial pressure (`partial_pressures().co2`): the
task reports printed the mass weight, 1.556 times larger (8.39e-3
against 5.39e-3 bar on pass 1; 3.95e-2 against 2.56e-2 before the
loop).

## 1. The two-cycle on the regulated Earth-like planet

### What alternates

From pass 3, each pass's equilibrium (RCE) puts the tropopause on the
other side of the level at 0.2146 bar, one twentieth of a decade under
0.1912 bar:

| Pass | RCE start's tropopause | 0.2146 bar after the RCE | T − adiabat there | Its water in the RCE's column | Steps |
| --- | --- | --- | --- | --- | --- |
| 3 | 0.1912 bar | radiative, 197.32 K | +1.200 K | 0.583 ppmv (humidity law) | 3 |
| 4 | 0.2146 bar | on the adiabat, 196.12 K | 0 | 4.711 ppmv (r_min floor) | 3 |
| 5 | 0.1912 bar | radiative, 197.24 K | +1.118 K | 0.583 ppmv | 3 |
| 6 | 0.2145 bar | on the adiabat, 196.12 K | 0 | 4.711 ppmv | 3 |

The balance and the thermostat follow: the pass's absorbed light (the
outgoing flux at the balance) alternates between 216.73 and 217.20
W/m², the pass albedo between 0.36313 and 0.36173 (the ice share
between 0.303 and 0.297, task 4), the CO₂ between 5.41e-3 and 5.24e-3
bar (3.3 %). The cold point stays at 3.03 mbar, 148.3 to 148.5 K, and
the surface moves by 2e-5 K, the thermostat's noise. The loop's stop
needs a pass with no RCE step, which never comes.

### The mechanism: the water jumps at rule C's switch

The column the RCE radiates is built once, under the profile it starts
from (`with_column` under an upper profile, design amendment "the RCE
radiates its start's water"). Its water is not continuous across the
switch to the profile:

- under the switch, each level takes the humidity law of Manabe &
  Wetherald (1967, eq. 2) at the adiabat plus the excess; at σ = 0.2 it
  gives 0.58 ppmv at 196 K;
- at and above the switch, it takes study 46 § 5's
  `min(saturation, max(law, r_min))`, the least so far up to the cold
  point: here r_min, 4.71 ppmv (Manabe & Wetherald's 3e-6 g/g).

So the water of the level at 0.2146 bar is 8.1 times larger when the
start puts it above the tropopause than when it puts it under. The RCE
then answers the water it was given:

- started dry (the level on the adiabat, 0.58 ppmv), the level gains
  +0.066 to +0.10 W/m² after the first step (heating 0.235 W/m², λ 0.26
  W/m²/K) and is warmed off the adiabat, 1.1 to 1.2 K;
- started moist (the level radiative, 4.71 ppmv), its water cools it
  more: it ends on the adiabat with a gain of −0.088 to −0.096 W/m²
  (heating 0.273 W/m²), convective.

Neither state is a fixed point: the dry column makes the level
radiative, which makes the next column moist; the moist column makes it
convective, which makes the next column dry. The map from one start to
the next has a jump and no crossing, so it cycles with period 2. It is
not two equilibria, and not the thermostat: re-solving the RCE from
its own output six times in a pass, with the gases, the heating and
the surface held and no balance between, flips the tropopause at every
re-solve (0.1913 bar 191.0 K, 0.2147 bar 197.8 K, and again).

The fixture Earth without O₂ carries the same jump (2.13 ppmv under its
tropopause at 0.1544 bar against 4.69 ppmv at 0.1376 bar) but its
level under the tropopause is far from tipping: on the adiabat with a
gain of −0.15 to −0.20 W/m² on every pass, twice the jump's effect
measured above. Whether a planet cycles depends on how close the
level under its tropopause sits to radiative balance, which no input
controls.

### What each suspect does

Sixteen passes each (`MG_PASSES=16`):

| Run | End | Tropopause, passes 9-16 | Note |
| --- | --- | --- | --- |
| As built (w = 0.7) | capped | 0.1912 ↔ 0.2145 | |
| w = 0.5, 0.3, 1.0 | capped | 0.1912 ↔ 0.2145 | the relaxation does not damp it |
| RCE tolerance 1e-5 of the flux | capped | 0.1912 ↔ 0.2145 | 15 and 17 steps a pass |
| RCE tolerance 1e-6 | failed | | the RCE does not converge in 60 |
| CO₂ of the RCE held from pass 3 | capped | 0.1912 ↔ 0.2146 | not the thermostat |
| CO₂ of the RCE held for pass 4 only | capped | 0.1912 ↔ 0.2145 | |
| Cold point (stratospheric water) held from pass 3 | capped | 0.1912 ↔ 0.2145 | identical to the base |
| Albedo and heating held from pass 3 | capped | 0.1912 ↔ 0.2146 | CO₂ 5.40 ↔ 5.58e-3 |
| Grid 40 levels per decade | capped | 0.1912 ↔ 0.2144 | |
| Grid 30 | capped | 0.1840 ↔ 0.2145 | |
| Grid 25 | settled, pass 10 | 0.2048 from pass 5 | after four flips |
| The floor r_min also under the switch | capped | 0.1912 from pass 2 | no flip; 1 step a pass |
| The same, w = 1.0 | settled, pass 16 | 0.1912 | |
| The same, grid 30 | settled, pass 10 | 0.1839 | |
| The same, grid 40 | capped | 0.1911 | 1 step a pass |

Readings:

- **The relaxation cannot damp a level that changes side.**
  `UpperProfile::relaxed` blends a level only where the previous
  profile holds the same kind of value (`within`): a level above the
  new tropopause but under the old one keeps the new temperature
  whole, and the water follows the side. Any w gives the same flip.
  (Later the level was blended with the old tropopause's temperature;
  since § 9 with its own.)
- **The tolerance is not the cause**: a ten-times tighter RCE flips the
  same way.
- **The discrete grid matters only through which level straddles**:
  40 and 30 levels per decade flip between other pairs; 25 settles by
  chance. Dacie et al. (2019, § 2b) met the same dependence of a
  convective top on discrete levels and interpolate it ("this
  definition suffers from the discrete nature of the model levels, and
  convective-top temperature values depend on the resolution").
- **Making the water continuous ends the flip.** With the floor also
  applied under the switch (`min(saturation, max(law, r_min))` at every
  level of a column under an upper profile), the tropopause stays at
  0.1912 bar. A slower drift then remains: one RCE step every pass, the
  tropopause cooling 191.39 → 190.88 K over 14 passes, the cold point
  climbing a level (3.03 → 3.40 mbar), so the stop's "no step" is met
  only at w = 1 (pass 16) or on the 30-level grid (pass 10). That drift
  is the water lagging one pass (amendment) under the relaxation; it is
  not measured further here.

A side observation, not traced: inside one RCE the largest gain
alternates between a level near the ground (0.958 or 0.761 bar, 1.5 to
6 W/m²) and the tropopause at every other step, which triggers the
mixing's restart (`RESTART_GROWTH`) each time; pass 2 took 11 steps
that way.

### The literature

- Manabe & Strickler (1964) and Manabe & Wetherald (1967) reach
  equilibrium by marching in time with the adjustment at every step.
  Study 46 read Manabe & Wetherald's eq. 3 for r_min; whether their
  floor applies at every level where the humidity law falls under it,
  or only in the stratosphere, was not checked against the scan here.
  Manabe & Strickler 1964 was again not read (study 46: AMS refused).
- Dacie et al. (2019) run a 1D RCE (konrad, 200 levels) with a
  constant relative humidity in the troposphere and, above the cold
  point, "a fixed water vapor volume mixing ratio set by the
  temperature and relative humidity at the cold point" (§ 2): their
  water is continuous at the joint. Their relaxed adjustment (§ 2a)
  replaces the hard switch to radiative equilibrium at the level of
  neutral buoyancy by a pressure-dependent relaxation toward the moist
  adiabat; their convective top is interpolated where the convective
  heating crosses 0.2 K/day (§ 2b). Their τ(p) is "tuned for our
  standard model setup" (§ 2a): not a value to port.
- Pauluis & Emanuel (2004) show that radiation computed from a lagged
  state, when water vapour and clouds make it change fast, can turn a
  damped system unstable; they warn that averaging the lagged forcing
  "can lead to further destabilization of the lower frequencies"
  (§ 5) and reduce, without removing, the growth by extrapolating the
  lagged field (their eq. 22). The loop's lagged water is the same
  structure on an iteration instead of a time step; their analysis is
  for time integration and was not applied here.
- No source was found on period-2 cycles of a convective adjustment on
  a discrete grid in an iterated RCE; RCEMIP (Wing et al. 2018) was not
  read.

### Options for the two-cycle

| Option | What it changes | Cost | Measured |
| --- | --- | --- | --- |
| A. The water continuous at the switch: `min(saturation, max(law, r_min))` under the switch too | The upper troposphere's water rises to 4.8 ppmv where the law gives less, in every column under an upper profile (balance included); this planet's CO₂ 5.18e-3 bar after 16 passes (still drifting) against 5.24 ↔ 5.41e-3 | One rule in `with_column`; the floor is still Earth's measurement applied to every air (study 46 § 5's departure, now in the troposphere too): a study item | Flip gone; a slow drift remains (A + C or A + D to settle) |
| B. The law continuous instead: carry the humidity law above the switch up to the cold point, the floor only above it (as Dacie et al. carry their relative humidity to the cold point) | Less water in the lower stratosphere of every planet whose law gives under r_min there; moves the stratospheres measured in study 46 § 9 | One rule; to measure again on the census | Not measured |
| C. The RCE builds its column again from its own temperatures every few steps (its water no longer the start's) | The RCE converges on its own water; the amendment's lag disappears | One sweep build per rebuild; with the jump left in place a self-consistent state may not exist (the inner re-solves flip), so only with A or B | Not measured |
| D. A stop that accepts the drift: the design's first rule (surface under 0.01 K and profile under 0.05 K), not "no RCE step" | Ends the loop on A's drift; on the cycle as built it still caps (profile moves 6 K) | One condition, its `Calibration:` comment | Not measured on A |
| E. An interpolated tropopause (Dacie et al. 2019 § 2b) | The switch and the water move continuously inside a layer | A new rule for rule C and the column's switch; larger change | Not measured |
| F. Accept a two-cycle: detect it (pass n against n − 2) and keep one state, or end as oscillating | The planet keeps its pre-loop climate (as on failure) or an arbitrary one of the two | Small | — |

## 2. Titan's first equilibrium

### The residual's history

Tolerance 1.80e-4 W/m² (1e-4 of the 1.80 W/m² outgoing at the start;
3.80 W/m² at the end). The largest gain is at the top level (9.7e-5
bar) for 48 steps:

| Steps | Residual (W/m²) | Top level | Its λ (W/m²/K) |
| --- | --- | --- | --- |
| 0 | 2.274 | 69.6 K | 2.6e-7 |
| 4 | 2.274 | 122.7 K | 3.8e-5 |
| 5 | 2.274 | 120.0 K | 2.8e-5 |
| 20 | 2.263 | 162.2 K | 1.1e-3 |
| 35 | 2.049 | 212.7 K | 1.4e-2 |
| 41 | 0.076 | 268.8 K | 8.0e-2 |
| 48 | 7.9e-3 | 270.0 K | 8.3e-2 |
| 60 | 2.3e-3 (at 0.64 bar) | 270.2 K | 8.3e-2 |

It creeps, then the deep troposphere creeps. The top level takes 2.274
W/m² of heating and, at 70 K, emits almost nothing (λ 2.6e-7): its
balance is near 270 K, 200 K away, reached at no more than 15 K a step
(`STEP_CAP_K`), with the mixing sending it back at times (122.7 →
120.0 K, 142.9 → 130.1 K) and restarting. By step 48 the top is
balanced and 12 steps are left for the troposphere (0.80 and 0.64 bar),
which ends at 2.3e-3.

### What differs from the probe

The heating. The code's shortwave on Titan absorbs 2.378 W/m² in the
air, all of it (2.3781 of 2.3781) in the last layer, from 1.04e-4 bar
to the top of the atmosphere: the calibrated one-layer haze
(`veils::haze`, `HAZE_ABSORPTION`) that the two-stream fluxes put at
the top, which `on_layers` hands to the RCE's top level. Study 46's
probe had no haze heating (§ 3: "no haze, methane or dust"; § 9:
"Titan's haze (#750) is what gives it a stratosphere"), and the design
leaves Titan's haze by height to #750 (Non-goals). The algorithm is the
same: the probe's `run_anderson` (`column_rce.rs`, uncommitted in
`mg-t11-loop`) has the same depth, cap, restart and ridge. Two other
differences do not cause the failure: the probe radiated the skin
column's water (its state was built under the skin, only the
temperatures overwritten), and it logged a non-converged solve
(`conv=`) instead of failing.

With the top layer's heating dropped (the probe's case), the first RCE
converges in 16 steps and the passes reach the probe's Titan: 92.42 →
96.79 K, the tropopause at 0.6 mbar, 44.7 K, the cold point at 0.1
mbar, 41.8 K (study 46 § 9: 96.807 K, 0.0006 bar 44.7 K, 0.0001 bar
42.3 K). The loop still caps: every pass's RCE takes 14 to 15 steps
(its largest gain at 0.70 bar, under the tropopause, starting over the
tolerance each pass) although the surface moves under 0.01 K from pass
4 and the profile under 0.1 K.

### Iterations, the cap, Anderson's depth

| Run | First RCE |
| --- | --- |
| As built (60, 15 K, depth 3) | 2.30e-3 at 60 |
| 200 iterations | converges in 95 |
| Cap 50 K | 1.93e-4 at 60; converges in 70 with 200 |
| Cap 100 K | diverges: 2.30 at 60, outgoing 8.5 W/m² |
| Depth 0 (plain accelerated Λ) | 1.88e-4 at 60; converges in 63 with 200 |
| Depth 1 | 2.99e-4 at 60 |
| Depth 5 | 2.00 at 60 |

More steps or a larger cap get the first RCE through; Anderson's
mixing at depth 3 slows this case against the plain step. But a
converged Titan with the haze at the top does not settle either: pass 1
cools the surface 13.5 K, then 1.83, 1.14, 0.80, 0.58, 0.42, 0.30 and
0.21 K (18.8 K in 8 passes, capped), the pass albedo climbing 0.283 →
0.484 and the tropopause rising to 0.015-0.020 bar. McKay, Pollack &
Courtin (1991) put Titan's anti-greenhouse at 9 K (from the paper's
abstract through the NASA NTRS record; the paper not read); the
loop's 18.8 K with a rising albedo is not traced (frost on a colder
ground is a candidate, not checked), and 270 K at 0.1 mbar was not
compared with Huygens.

### Options for Titan

| Option | What it changes | Cost |
| --- | --- | --- |
| G. Leave the haze's slab out of the RCE's heating until #750 lays it by height (the probe's case) | Titan settles at the probe's 96.79 K, provided the stop accepts its 14-step passes (option D); the haze's 2.4 W/m² leaves the column's budget, as in the probe | A rule in `upper_light` or `on_layers`; a documented departure until #750 |
| H. More iterations (95 needed) or a cap of 50 K | Titan's first RCE converges, then the loop runs away by 18.8 K and caps: Titan keeps its pre-loop climate anyway | Sweeps on Titan only; new `Calibration:` values |
| I. Spread the slab's absorption over the column by a rule | Gives Titan a warm upper air now | Not sourced: #750's study (Doose et al. 2016 through Bézard et al. 2018) is the route; a rule invented now would be invented data |
| J. Do #750 first | The haze by height, sourced | The track's order changes |

## 3. Options A and B measured (added 2026-12-02)

**The user's decisions, 2026-12-02:** the loop stops on the design's
rule again (the surface under 0.01 K and the profile under 0.05 K at
every level, `UpperProfile::largest_move`), and Titan's haze slab is
left out of the RCE's heating until #750 (`UpperLight::haze`). Both
are on the branch (feab2f2c), the baseline below. Options A and B were
then measured as throwaway switches on that head, nothing else
changed:

- **A**: under an upper profile, every level under the switch takes
  `min(saturation, max(law, r_min))`, the rule above the switch; the
  running least above the switch is unchanged.
- **B**: from the switch up to the cold point, the humidity law capped
  by saturation (`min(saturation, law)`, the least so far, as under the
  switch); from the cold point up, study 46 § 5's
  `min(saturation, max(law, r_min))` at the cold point, held.

**What Dacie et al. (2019) do, against B.** "In this study, we use a
setup with a constant value of relative humidity throughout the
troposphere. We choose a relative humidity of 0.40 [...]. Above the
cold-point tropopause in the stratosphere, we use a fixed water vapor
volume mixing ratio set by the temperature and relative humidity at the
cold point" (§ 2, p. 6771). Their water is continuous at the cold point
by construction, and has no floor. B differs in two ways: its law is
Manabe & Wetherald's, which falls with σ and is zero above 2 % of the
surface pressure (study 46 § 5), not a constant 0.40; and r_min applies
above the cold point, so wherever the law gives less there, B's water
jumps up at the cold point. Their variant "fRHss", "fixed relative
humidity in the troposphere but a constant specified stratospheric
water vapor mixing ratio" (Fig. 5's caption, p. 6776), is the closest
to B; no convergence of it is reported.

### The tier-2 planet (seed 7, release CLI)

| | Baseline | A | B |
| --- | --- | --- | --- |
| End, cap 8 | capped (pre-loop climate kept) | capped (kept) | capped (kept) |
| Profile move, passes 5-8 (K) | 0.61-0.85, flipping | 0.108, 0.082, 0.067, 0.055 | 0.161, 0.130, 0.106, 0.087 |
| End, cap 30 (diagnostic) | capped, still flipping (0.70 K a pass) | settled, pass 9 | settled, pass 12 |
| CO₂ settled (bar) | — (5.22 ↔ 5.41e-3) | 5.184e-3 | 6.094e-3 |
| Tropopause settled | 0.1912 ↔ 0.2146 bar | 0.1912 bar, 190.96 K | 0.2148 bar, 197.50 K |
| Cold point | 3.03 mbar, 148.2 K | 3.03 mbar, 148.44 K | 2.70 mbar, 148.75 K |
| Water at the column's top (ppmv) | 0.008-0.010 | 0.0088 | 0.0107 |
| Wall time, cap 8 (s) | 2.13 | 1.71 | 1.62 |

The surface stays at 288.0000 K (the thermostat); the pre-loop CO₂ is
2.564e-2 bar. Both options end the flip, but neither settles within
the cap of 8 passes: A needs 9, B 12, so tier 2's planet keeps its
pre-loop climate under both, as under the baseline. The water at the
top is saturation's at a 148 K cold point under every rule.

### The census (`the_upper_air_census`, cap 8)

| Planet | Baseline | A | B |
| --- | --- | --- | --- |
| Earth, no O₂ | settled, 8; CO₂ 1.237e-3; tropopause 0.1376 bar 196.1 K; cold point 3.46 mbar 152.9 K; 153.8 / 152.2 K; 0.0215 ppmv | capped, 8 (settled, 9, with cap 30); CO₂ 1.275e-3; tropopause 0.1226 bar 191.2 K; cold point 3.46 mbar 152.8 K; 153.7 / 152.1 K; 0.0207 ppmv | capped, 8 (settled, 9, with cap 30); CO₂ 1.463e-3; tropopause 0.1377 bar 197.6 K; cold point 3.08 mbar 153.3 K; 154.6 / 152.5 K; 0.0262 ppmv |
| Earth, 0.21 bar O₂ | settled, 5; CO₂ 3.330e-4; 0.2327 bar 212.5 K; 0.1848 bar 209.1 K; 219.4 / 260.7 K; 4.787 ppmv | the same (CO₂ 3.329e-4) | settled, 5; CO₂ 3.361e-4; 0.2327 bar 212.7 K; 0.1848 bar 209.4 K; 219.3 / 260.4 K; 4.918 ppmv |
| Earth, 3300 K star | settled, 6; CO₂ 7.039e-6; 0.2073 bar 208.3 K; 0.0926 bar 201.9 K; 194.8 / 189.5 K; 0.557 ppmv | the same | capped, 8, and still at 30: the cold point hops between 0.0735, 0.0926, 0.1166 and 0.1467 bar (10.5 K a pass) |
| Mars | settled, 5; 217.22 K; 0.0117 bar 199.1 K; 0.19 mbar 140.3 K; 0 ppmv | the same | the same |
| Titan | settled, 6; 96.79 K; 0.6 mbar 44.7 K; 0.09 mbar 41.8 K | the same | the same |
| #850 | failed (RCE, 60 iterations, 3.6e-2 W/m², pass 2) | failed (2.6e-2, pass 1) | failed (1.8e-2, pass 1) |
| Wall time of the test | 21.2 s | 20.6 s | 20.5 s |

Each cell: end and passes; CO₂ (partial pressure) or the surface;
tropopause; cold point; T at 0.01 / 0.001 p_s; the water at the top of
the last column built. B moves the jump from the switch to the cold
point, and on the M-dwarf Earth that jump cycles as the switch's did on
seed 7: the cold point, not the tropopause, changes level every pass.

### Tests and documented values

| | Baseline | A | B |
| --- | --- | --- | --- |
| Tier 2 (`mise run test:tier2`) | 16 passed, 28.6 s | 16 passed, 28.7 s; no pinned row moves | 16 passed, 28.4 s; no pinned row moves |
| Tier 1 (`cargo nextest run -p science -p system`) | 922 passed | 922 passed | 921 passed; `a_warm_start_takes_fewer_iterations` fails: "7 against 7" (warm start 7 iterations against 7 from the skin; the baseline's 4 against 7) |
| Settled Earth at 1 hPa / 0.01 / 0.1 bar (`radiative-transfer.md`, 264.47 / 220.50 / 205.51 K) | 264.47 / 220.50 / 205.51 | unchanged | 264.69 / 220.95 / 206.12 |
| Its tropopause, cold point, passes (0.258 bar 211.97 K; 0.0915 bar 205.47 K; 4, 1, 0) | unchanged | unchanged | 0.258 bar 211.94 K; **0.2049 bar 208.86 K**; 7, 4, 2, 1, 1, 0 |
| RFMIP 1 hPa test (262.18 ± 5 K) | passes | passes | passes (264.69 K) |
| Cold trap's tests of study 46 § 5 (`the_cold_trap_keeps_manabe_and_wetheralds_floor`, `a_cold_point_too_cold_for_the_floor_holds_its_saturation`) | pass | pass | pass |

Tier 2 does not move under either option because its planet caps
under all three rules and keeps its pre-loop climate. A changes nothing
on the ozone Earth of the science tests or the census (the printed
values are identical), presumably because its levels under the switch
already hold more than r_min (inferred, not printed). B lowers the ozone
Earth's cold point from 0.0915 to 0.2049 bar (the next level but one
above the tropopause) and doubles its passes: it moves every settled
value `docs/science/radiative-transfer.md` documents and study 46 § 9
reports.

### Reading

- **A** removes the flip and moves nothing documented. It moves the
  Earth without O₂ (tropopause one level higher, 4.9 K colder, CO₂
  +3.1 %) and makes it, like seed 7, need one pass more than the cap
  (9). It extends Manabe & Wetherald's floor, a stratospheric
  measurement, to the upper troposphere wherever the humidity law gives
  less: a departure to write into study 46 § 5 and its page.
- **B** removes the flip at the switch but puts a jump at the cold
  point, which cycles the M-dwarf Earth for 30 passes, fails one tier-1
  test and moves the documented Earth. It is not Dacie et al.'s scheme:
  theirs has no floor and a constant humidity, so no jump anywhere.
- **The cap.** Under A, seed 7 and the Earth without O₂ settle on pass
  9; the cap of 8 (calibrated on Titan's 4 passes at w = 0.7 and 8 at
  w = 1, study 46 § 3) keeps their pre-loop climate. Settling them
  needs a cap of at least 9, the user's call (a `Calibration:` value).

## 4. Why the settling is slow (added 2026-12-02)

**The user's decision, 2026-12-02: option A.** With A, seed 7 and the
fixture Earth without O₂ settle only on pass 9, one past the cap of 8.
The Earth with O₂ settles in 5, Mars in 5, the M-dwarf Earth and Titan
in 6. Measured on feab2f2c with A always on, throwaway prints and
switches, the cap raised to 30 as a diagnostic only.

### Seed 7, pass by pass

| Pass | RCE steps | Largest profile move | Where (bar, side) | Ratio to the last | RCE target's drift | First level's start over its adiabat | Residual at step 0 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 11 | 4.33 K | 0.1912, above | 0.070 | 6.18 K at 0.1912 | +0.103 K | 5.72 W/m² at 0.958 bar |
| 3 | 3 | 0.879 K | 0.0001, above | 0.203 | 1.36 K | +4.7e-4 K | 5.53 |
| 4 | 3 | 0.401 K | 0.00017 | 0.457 | 0.261 K | +2.1e-4 K | 5.53 |
| 5 | 1 | 0.108 K | 0.00017 | 0.270 | 0.032 K | +4.2e-5 K | 5.52 |
| 6 | 1 | 0.082 K | 0.00017 | 0.758 | 0.072 K | +3.5e-6 K | 5.52 |
| 7 | 1 | 0.067 K | 0.00017 | 0.812 | 0.060 K | +6.7e-6 K | 5.52 |
| 8 | 1 | 0.055 K | 0.00017 | 0.827 | 0.051 K | +6.9e-6 K | 5.52 |
| 9 | 1 | 0.048 K | 0.0152, above | 0.865 | 0.045 K | +6.5e-6 K | 5.52 |

From pass 5, the surface moves by under 3e-5 K, the CO₂ by −0.02 to
−0.04 % a pass (5.1919 → 5.1843e-3 bar), the absorbed light by under
3e-4 W/m², and the cold point stays at 3.03 mbar, 148.54 → 148.44 K,
its water 0.0092 → 0.0088 ppmv. Every step-0 residual is the first
level above the ground (0.958 bar). After its one step, the residual is
6e-3 to 1e-2 W/m², under the tolerance of 0.0217 W/m². The worst
gain over λ (the temperature error the residual implies) is then
0.058 to 0.10 K, at 0.17 mbar or 0.015 bar.

### The mechanism

1. **A sliver at the first level forces one RCE step every pass.** The
   settled profile keeps a stable pocket of 0.28 K at the second level
   (0.854 bar; on the fixture Earth 0.33 K at 0.615 bar). The column the
   next RCE starts from reads the profile's excess in pressure
   (`excess_at(p)` in `with_column`), while the switch reads σ
   (design amendment). The thermostat moves the CO₂, and with it the
   surface pressure, by about 2e-6 bar a pass, so the first level reads
   a sliver of the pocket: 3.5e-6 to 4.7e-4 K over its adiabat. That is
   more than `RADIATIVE_MARGIN_K` (1e-6 K), so the level counts as
   radiative. Its gain, −5.5 W/m², is 250 times the tolerance, and the
   RCE takes one step that puts it back on the adiabat. The size fits:
   0.277 K × (1.8e-6 / 1.075) / (ln 10 / 20) = 4.0e-6 K.
2. **That step moves the stratosphere.** The step is a plain one, with
   no Anderson history, on every active level. At 0.17 to 0.27 mbar the
   gains are far under the tolerance, but gain over λ is 0.06 to 0.1 K,
   so the step moves those levels by about that much. The relaxation
   then keeps w of it.
3. **The rate is one plain Λ step, relaxed.** The successive moves
   shrink by 0.76 to 0.87 at w = 0.7 (fixture 0.71 to 0.79), 0.78 to
   0.87 at w = 0.5, and 0.60 to 0.81 at w = 1. That matches
   `1 − w (1 − ρ)` with ρ ≈ 0.7 for one plain step on that mode, not
   `1 − w` = 0.3. The relaxation slows it; it does not cause it.
4. **The profile stop is finer than the RCE's tolerance up there.**
   0.05 K at every level is less than the 0.06 to 0.1 K the RCE's
   tolerance leaves at the top. So once each pass is forced to take a
   step, the loop runs a plain, relaxed Λ-iteration on the upper
   stratosphere until its moves fall under 0.05 K: 9 passes. Without
   the forced step, the RCE takes 0 steps, the profile does not move,
   and the loop settles in 5 (seed 7) or 6 (fixture).

Ruled out: the cold trap's water (held from pass 2, identical to the
digit on both planets). The thermostat's radiative coupling (from pass
5 a pass moves the absorbed light by under 3e-4 W/m²) enters only
through the surface pressure, item 1. The contrast planets fit: the Earth
with O₂ and Mars carry no pocket (largest 0.00 K), and their RCE takes
0 steps on pass 5. Titan takes 14 steps every pass (its largest gain at
0.44 to 0.70 bar, its 3 K pocket), and with Anderson mixing over 14
steps each pass converges its stratosphere in 6. Why the M-dwarf
Earth's 2.2 K pocket forces no step was not traced.

### Diagnostics (cap 30)

| Run | Seed 7: passes; CO₂ (bar); tropopause T | Fixture Earth: passes; CO₂ (bar); tropopause T |
| --- | --- | --- |
| A | 9; 5.1843e-3; 190.96 K | 9; 1.2747e-3; 191.2 K |
| w = 1 | 5; 5.1728e-3; 190.79 K | 7; 1.2739e-3; 191.1 K |
| w = 0.5 | 10; 5.1874e-3; 191.05 K | 12; 1.2756e-3; 191.2 K |
| CO₂ of the RCE held after pass 1 | 5; 5.1927e-3; 191.14 K | 4; 1.2775e-3; 191.4 K |
| Water held after pass 1 | 9, identical to A | 9, identical to A |
| RCE tolerance 1e-5 (10× tighter) | 6; 5.1693e-3; 190.80 K (32 steps on pass 1) | 6; 1.2723e-3; 191.0 K (39 on pass 1) |
| Starts within 1e-3 K of the adiabat put on it | 5; 5.1960e-3; 191.11 K | 6; 1.2775e-3; 191.3 K |
| The excess read in σ | 5; 5.1960e-3; 191.12 K | 6; 1.2777e-3; 191.3 K |
| The excess in σ, w = 1 | 4; 5.1798e-3; 190.63 K | not run |

Holding the CO₂ works only because the surface pressure stops moving.
The settled answers differ by up to 0.5 K at the tropopause and 0.5 %
in CO₂ between runs: the RCE tolerance's own spread.

**The excess read in σ, measured further.** In the census (cap 30)
every planet settles: Earth without O₂ in 6, Earth with O₂ in 5
(unchanged), the M-dwarf Earth in 4 (CO₂ 6.87e-6 against 7.04e-6 bar,
1.5 K colder at 0.01 p_s, the cold point 0.7 K colder), Mars in 5 and
Titan in 6 (both unchanged), #850 fails as before. The census took
26.4 s against A's 32.6 s (cap 30, with prints). Tier 2 passes (16),
but it pins only the kind, water, life and surface temperature, so it
sees neither this planet's CO₂ nor its settling. Tier 1 fails three
tests: `the_column_switches_where_the_adiabat_meets_the_profile`,
`the_pocket_moves_with_the_surface` and
`the_outgoing_flux_has_no_step_across_the_switch`. Their oracle,
`check_switch`, computes the expected level as
`adiabat + excess_at(p)` in pressure: for example "288 K, level 2 at
0.8157 bar: 275.548 against 277.107". The oracle states the code's
current rule, not a source, so the rule and the oracle would change
together.

### The literature

No source was found on the convergence of an RCE's outer loop over a
surface balance or a carbonate thermostat. The loop is a relaxed
fixed-point iteration. Anderson acceleration of such iterations is
treated by Walker & Ni (2011; not read, citation checked), the same
method the RCE uses inside a solve (study 46 § 2). The slow mode here
is not the outer map's own contraction but a forced inner step (item
1), so acceleration across passes would treat the symptom.

### Options for the slow settling

| Option | What it changes | Calibration? | Cost |
| --- | --- | --- | --- |
| 1. Read the excess in σ, as the switch already is | The cause goes. All census planets settle in 4 to 6, seed 7 in 5. The M-dwarf Earth moves (CO₂ −2.3 %, 1.5 K at 0.01 p_s) | No: a consistency fix, the amendment's own argument applied to the excess | One expression in `with_column`; `check_switch`'s oracle moves to σ (3 tests); the M-dwarf census row changes |
| 2. Put a start within some margin of its adiabat on it, or raise `RADIATIVE_MARGIN_K` | Hides the sliver: 5 and 6 passes with 1e-3 K | Yes (the margin is already a calibration) | One constant; needs a reason other than "it settles" |
| 3. w = 1 | 5 and 7 passes; still forced steps | Yes (study 46 § 3 chose 0.7 on Titan, whose probe took 8 passes at w = 1) | Titan not re-measured here |
| 4. RCE tolerance 1e-5 | 6 and 6 passes | Yes (study 46 § 2's 1e-4) | 2.6× the steps of a first pass; at 1e-6 the RCE did not converge (§ 1) |
| 5. Pass cap ≥ 9 | Both planets settle as measured (pass 9) | Yes | One pass more on each pocketed planet; the cause stays |
| 6. A profile stop matched to the RCE's tolerance (on gain over λ rather than 0.05 K) | Would stop when the forced step moves only within the tolerance | Design change | Not measured |

**Recommendation.** Option 1: it removes the cause without a new
number, applies the same σ reading the amendment gave the switch, and
settles every census planet within the cap. Leave w, the tolerance and
the cap as they are.

## 5. A hot Earth that does not settle (added 2026-12-02)

The branch took option A and reads the excess in σ (bf9e33b8), with main
merged in (8097a8ac). Since then, two tier-1 tests
(`an_asked_composition_reaches_both_paths` and
`an_asked_obliquity_reaches_both_paths`) take 5.6 s rather than 0.45 s.
Both build the earth-like archetype on `HOT_ORBIT_AU` = 0.4 au
(`crates/system/src/planet/tests.rs:44`, seed `HOT_SEED`), and its loop
ends `Capped` after 8 passes.

Method: the same throwaway probes as in § 4 (per-pass prints, the RCE's
residual history, `MG_PASS_CAP`, `MG_W`, `MG_TOL`, holds of the water
and the CO₂). Two more probes were added: the balance's root search
(`surface_root`) and whether `wet_climate` found a root or fell back to
steam. A throwaway tier-3 test called `model` on `earth_like_at(1 M_E,
a)`. All runs used release builds. Wall times are for one `model` call,
which runs the loop twice with the same result (two settles of the
same inputs; why there are two was not checked).

### What the planet is

At 0.4 au this "Earth" is a desiccated runaway, not a wet Earth:
`runaway = true`, `water = 0`, `plates = false`, and the air is
CO₂ 10.318 bar plus N₂ 1.044 bar, with no vapour. The loop's skip rule
skips only a runaway that still has water, so this planet enters the
loop. Without plates there is no thermostat, so the CO₂ cannot move.
Without water, the water at the cold point is 0 and nothing lags. The
balance takes the dry path (`surface_temperature`). Its settled surface
is 595.36 K, under the 647 K skip.

### Pass by pass (w = 0.7, cap 30)

| Pass | RCE steps | Largest profile move, where | Target − current | Surface move | Tropopause | Outgoing at end of RCE |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 21 | 101.8 K at 1.0e-4 bar (σ 1e-5, above) | 101.8 K | +16.4 K | 9.03 bar | 1133.1 W/m² |
| 2 | 25 | 11.11 K, same level | 15.87 K | −7.41 K | 4.52 bar | 1226.5 |
| 3 | 35 | 4.74 K, same | 6.77 K | +1.75 K | 5.08 bar | 1185.8 |
| 4 | 10 | 1.99 K, same | 2.84 K | −0.58 K | 5.08 | 1193.6 |
| 5 | 6 | 0.812 K, same | 1.160 K | +0.080 K | 5.08 | 1191.4 |
| 6 | 2 | 0.229 K, same | 0.327 K | −2.1e-3 K | 5.08 | 1191.6 |
| 7 | 1 | 0.101 K, same | 0.145 K | −1.2e-3 K | 5.08 | 1191.6 |
| 8 | 1 | 0.0547 K, same | 0.078 K | −1.1e-3 K | 5.08 | 1191.6 |
| 9 | 0 | 0 | 0 | — | 5.08 | — |

The absorbed flux is 1191.49 W/m², with a Bond albedo of 0.43971 from
pass 4. Each pass's RCE converged at its tolerance of 0.119 W/m² (1e-4
of the outgoing flux). Each balance met a root:
`regula_falsi` bracketed it between about 603.9 and 606.4 K, the grey
body (380.7 K) is the lower bound, and the ceiling is 5772 K, far away.
No balance fell back to the ceiling or to the grey body. The surface
settled under 0.01 K from pass 6. Only the profile stop holds the loop
open. At 8.04 bar, below the tropopause, a pocket of 9.9e-3 K stays
constant: it is in the RCE's own solution, not a relaxation leftover.
The cold point sits at 7–8e-4 bar and 218.4 K.

With cap 30 the loop ends `Settled` at pass 9, with the surface at
605.59 K. That is 10.23 K above the settled skin climate that the cap
restores.

### The mechanism

1. In passes 2 and 3 the RCE's residual alternates between the levels
   at 2.9 and 6.4 bar, around the tropopause, and the tropopause moves
   9.03 → 4.52 → 5.08 bar. At w = 1 this becomes a sustained two-cycle:
   the tropopause alternates between 4.52 and 5.70 bar, the surface
   moves ±7 to ±9 K, and the largest move sits at 4.52 bar (σ 0.40).
   It decays by only 0.97 per pass and ends `Oscillating` at pass 18.
   This is the side-change of § 1: relaxation cannot damp a level that
   changes side. At w = 0.7 it dies by pass 3.
2. After that the slow mode is the top level, 1e-4 bar, above the
   tropopause. The move there falls by 0.41 to 0.54 per pass. A fixed
   target would give 1 − w = 0.3. The difference is the target drift:
   from one pass to the next, the RCE's own top temperature moves by
   0.06 then 0.048 K, because each solve stops at a flux tolerance that
   this nearly transparent level hardly enters.
3. The RCE cannot deliver more at the top. At a tolerance of 1e-5 it
   fails at pass 3: 60 iterations, residual 2.9 W/m². At 1e-6 it fails
   at pass 1: residual 4.3e-3 W/m². So the 0.05 K profile stop asks
   the top level for about the precision the RCE gives it. The loop
   reaches the stop only when the RCE takes no step at all (pass 9).
4. Verdict: a slow contraction near the RCE's precision floor, one pass
   past the cap. It is not a cycle (at w = 0.7), not a drift (water and
   CO₂ are fixed here), and not a balance failing near its ceiling.

### Diagnostics (cap 30, 0.4 au)

| Variant | End | Passes | Surface after | Wall (`model`) |
| --- | --- | --- | --- | --- |
| Branch (w = 0.7, cap 8) | Capped, restored | 8 | 595.36 K | 1.57 s |
| w = 0.7, cap 30 | Settled | 9 | 605.59 K | 1.70 s |
| w = 0.5 | Settled | 12 | 605.64 K | 1.88 s |
| w = 1.0 | Oscillating | 18 | restored | 5.09 s |
| RCE tolerance 1e-5 | Failed (RCE not converged) | 3 | restored | 1.29 s |
| RCE tolerance 1e-6 | Failed (RCE not converged) | 1 | restored | 0.54 s |

Holding the water or the CO₂ does nothing here: there is no water, and
no thermostat moves the CO₂.

### Where on the temperature axis (the same earth-like, `HOT_SEED`)

| Orbit, au | Air the loop sees | Surface, K | End at cap 8 | Cap 30 | Wall (`model`) |
| --- | --- | --- | --- | --- | --- |
| 0.30 | dry, CO₂ 0.37 bar | 531.9 → 548.2 | Settled 7 | — | 0.43 s |
| 0.35 | dry, CO₂ 2.28 bar | 544.4 → 564.6 | Settled 7 | — | 0.80 s |
| 0.38 | dry, CO₂ 5.87 bar | 570.0 → 585.5 | Settled 8 | — | 1.06 s |
| 0.40 | dry, CO₂ 10.3 bar | 595.4 (605.6 discarded) | Capped 8 | Settled 9 | 1.57 s |
| 0.42 to 0.95 | dry, CO₂ 17 to 94 bar | 471 to 611, kept | Failed(Light) 1 | — | 0.11 to 0.20 s |
| 0.96, 0.97 | wet, plates, regulated | 288.0 | Capped 8 | Settled 13 (0.96) | 1.63 s |
| 0.98, 0.99, 1.0 | wet, plates, regulated | 288.0 | Settled 6, 5, 5 | — | 1.42 to 1.52 s |

There are three findings:

- On this Earth, everything from 0.30 to 0.95 au is a desiccated CO₂
  runaway. No orbit gives an unregulated wet surface between 300 and
  647 K, so the sweep cannot show where a wet hot Earth stops settling.
- The dry runaways need more passes as their CO₂ column grows (7, 7, 8,
  9), and the loop moves their surface up by 15 to 20 K. 0.4 au is the
  first orbit past the cap. From 0.42 au (17 bar CO₂) the loop fails at
  pass 1 on `Light`: `upper_shortwave` returns no heating, which
  happens for a whole deck or a column `levels_under` cannot build.
  Which of the two it is was not checked. These planets keep their skin
  climate at almost no cost.
- A second, cold group caps too: the regulated Earth at 0.96 and
  0.97 au. Its mode is the one § 4 named. A pocket of 0.33 K is left at
  1.049 bar under the tropopause after pass 2. Relaxation shrinks it by
  exactly 1 − w = 0.3 per pass (3.3e-1, 1.0e-1, … 2.4e-4 K at pass 8).
  While it stays over `RADIATIVE_MARGIN_K` (1e-6 K), the level counts as
  active and forces one RCE step per pass. That step moves the upper levels (1e-4 bar, then 0.013 to
  0.017 bar from pass 6) by 0.36 to 0.9 K, with a
  ratio of 0.69 to 0.77. The pocket falls under the margin at pass 13,
  the RCE takes 0 steps, and the loop settles. Holding the water or the
  CO₂ from pass 2 does not change the passes (13 and 13).

### Relation to #850

\#850 (Earth, plates off, 52 bar CO₂ with water, 436 K) is a different
failure. There, the RCE itself does not converge (60 iterations,
residual 1.8e-2 to 3.6e-2 W/m²), with a 53.6 K pocket, and study 46 § 3
saw its balance flip to the grey body. At 0.4 au the RCE converges at
its tolerance in every pass and the balance always meets a root. What
they share is a deep, hot radiative column near the RCE's limit: a
pocket under the tropopause (9.9e-3 K here), and an RCE that fails as
soon as its tolerance is tightened (above). Hotter dry columns (from
0.42 au) never reach the RCE here, because `Light` fails first.

### The literature

No source was found on the outer loop's convergence, or on the
precision of a Λ-iteration RCE in levels where the flux tolerance
carries little weight (as in § 4). Pauluis & Emanuel (2004) treat the
instability of radiative heating computed infrequently, which is a
different time-stepping problem.

### Options for the hot Earth

| Option | Cost | Calibration? | What it changes in the worlds |
| --- | --- | --- | --- |
| 1. Pass cap 9 (or 13 to cover the 0.96 au Earth) | +1 pass (≈ +8 % of `model` at 0.4 au); 13 passes ≈ +24 % at 0.96 au | Numeric choice; § 4's cap had no source either | Dry runaways near 0.4 au keep the loop's surface (+10.2 K); regulated Earths near 0.96 au keep their looped profile (surface pinned at 288 K) |
| 2. A profile stop matched to the RCE's precision (the move compared with the RCE's own target drift, or with gain over λ, rather than a fixed 0.05 K) | No extra pass; one more comparison | A definition, not a calibration | Planets stop earlier, at what the RCE can resolve; the profiles differ by under that precision |
| 3. Snap a sub-tropopause excess left only by relaxation (one the RCE's target has at 0) | None | A threshold, so a definition or calibration | Ends the 0.96 au tail near pass 7; no effect at 0.4 au, whose pocket is the RCE's own |
| 4. Keep cap 8 | None | — | 0.4 au and 0.96 to 0.97 au keep the skin climate, and pay 8 passes for nothing |
| 5. Test-side only: put the tier-1 tests on 0.38 au, or move them to tier 3 | None in production | — | None; the tier-1 cost stays about 1 s in release (8 passes) |

**Recommendation.** First understand option 2: the 0.4 au case shows
the 0.05 K stop asking the top level for more than the RCE's tolerance
gives, and option 1 only moves the edge. For the 0.96 au group, option
3 targets the exact mechanism (a decaying relaxation leftover holding
the margin open). Both are the user's to decide.

## 6. Options 2 and "excess not relaxed" measured (added 2026-12-03)

The user asked for two options of § 5 to be measured before a decision.
Each was measured alone, the two together, and against the head
(8097a8ac) as baseline. Both were throwaway environment switches on the
head, with the probes of § 5 (`hot/probe-hot.diff`, plus
`m/probe-opt.diff`).

### The two options, exactly

**Option 2: a stop at the RCE's precision.** The RCE steps each active
level i by its gain over the Λ diagonal, `g_i / λ_i`
(`crates/science/src/radiation/rce.rs`, `run`). It stops when no active
level gains more than τ = `TOLERANCE_SHARE` × the outgoing flux at the
start (at least `TOLERANCE_FLOOR_W_M2`). At that stop, the step the
solve declines to take at level i is under

  ε_i = τ / max(λ_i, `LAMBDA_FLOOR_W_M2_K`),

with τ and λ_i from the pass's own RCE at its last iterate, and the same
floor the step divides by. A difference under ε_i between two passes is
therefore within what the RCE's own stopping rule leaves undetermined at
that level. The loop settles when the surface moves under
`science::balance::TOLERANCE` (0.01 K, unchanged) and every level's move
is at most ε_i. The move is the excess under the tropopause and the
temperature above it, as `largest_move` reads them.

No new number enters: τ, λ_i and the floor already exist. ε_i is a
diagonal (Jacobi) estimate. It ignores the coupling between levels
through Λ's off-diagonal terms, so it is an estimate, not a bound. One
variant was measured with 0.05 K (`RCE_PROFILE_TOLERANCE_K`) kept as a
floor, max(ε_i, 0.05 K) ("2f").

**Excess not relaxed ("E").** In `UpperProfile::relaxed`, the excess
under the tropopause is the RCE's own, with no blend. The w = 0.7 blend
stays above the tropopause. This reverses the ruling of Task 1.

### What ε_i looks like

- At 0.4 au (§ 5), ε_i runs from 2.7e-3 K at the deep levels near the
  5 bar tropopause to 2.35 K at the top (1e-4 bar), and up to 7.2 K.
  § 5's reading is confirmed: the 0.05 K stop asked the top level for 50
  times what the RCE resolves there. Without a floor, though, the
  binding levels become the deep ones (levels 7 and 8, ε ≈ 4.4e-3 K),
  which are stricter than 0.05 K.
- At 0.96 au (regulated, CO₂ 5e-5 bar), ε_i reaches 120 to 430 K in the
  upper levels. With so little CO₂ the upper air barely radiates (λ_i
  tiny), and the RCE's flux tolerance leaves its temperatures
  practically undetermined. The endpoints differ accordingly:
  T(0.01 p_s) is 156.07 K (head, cap 30), 153.87 K (2), 153.07 K (2f)
  and 150.67 K (E), a spread of 5.4 K inside ε.

So the 0.05 K constant cannot simply disappear: without it the stop
becomes stricter than today at thick levels (ε down to 2.7e-3 K). Kept
as a floor, it only relaxes the stop where the RCE resolves less.

### Results (release builds, cap 8)

Passes, with C = Capped (the skin climate is restored) and F =
`Failed(Rce)`:

| Planet | Head | 2 | 2f | E | 2 + E | 2f + E |
| --- | --- | --- | --- | --- | --- | --- |
| 0.30 au (dry) | 7 | 6 | 6 | 7 | 6 | 6 |
| 0.35 au (dry) | 7 | 6 | 5 | 7 | 6 | 5 |
| 0.38 au (dry) | 8 | 7 | 6 | 8 | 7 | 6 |
| 0.40 au (dry) | **C 8** | 8 | 6 | **C 8** | 8 | 6 |
| 0.96 au (regulated) | **C 8** | 5 | 4 | 3 | 3 | 3 |
| 0.97 au | **C 8** | 6 | 4 | 3 | 3 | 3 |
| 0.98 au | 6 | 5 | 4 | 4 | 4 | 3 |
| 0.99 au | 5 | 5 | 4 | 4 | 4 | 4 |
| 1.00 au | 5 | 5 | 4 | 4 | 4 | 4 |
| Seed 7 (CLI) | 5 | 5 | 5 | 5 | 5 | 5 |
| Census: Earth, no O₂ | 6 | 5 | 4 | 4 | 4 | 4 |
| Earth, 0.21 bar O₂ | 5 | 4 | 4 | 5 | 4 | 4 |
| M-dwarf Earth | 4 | 3 | 3 | 4 | 4 | 3 |
| Mars | 5 | 4 | 4 | 5 | 4 | 4 |
| Titan | 6 | 7 | 5 | **C 8** | 5 | 4 |
| #850 | F 1 | F 1 | F 1 | F 1 | F 1 | F 1 |

Values at the end, against the head:

- **Dry runaways.** Same surface within 0.004 K (0.4 au: 605.592 K
  under 2 or 2 + E, 605.595 K under 2f; the head restores 595.36 K).
  T(0.01 / 0.001 p_s) is within 0.01 K. The CO₂ is fixed.
- **Seed 7.** 288 K, with CO₂ 5.19601e-3 bar (head, 2, 2f) or 5.19585e-3
  bar (E: −0.003 %). T(0.01 / 0.001 p_s) = 153.07 / 149.78 K in every
  configuration.
- **Census, Earth with no O₂.** CO₂ 1.277685e-3 bar at the head;
  1.277583e-3 (2), 1.278408e-3 (2f), 1.279027e-3 (E: +0.11 %).
  T(0.01 p_s) is 153.9 K (head, 2, 2f) or 154.0 K (E).
- **Census, Earth with 0.21 bar O₂.** Unchanged (219.4 / 260.7 K).
- **M-dwarf Earth.** CO₂ 6.874510e-6 bar at the head, 6.8763e-6 under 2
  or 2f (+0.03 %), 6.8747e-6 under E. Profile 193.3 / 190.3 K under
  every option.
- **Mars.** Unchanged, at 217.22 K.
- **Titan.** Surface 96.79 K under every option that settles.
  Tropopause 44.5 to 44.8 K. Under E alone it caps: from pass 4 the
  surface is settled (moves under 1e-3 K), but the tropopause alternates
  between 0.0005 and 0.0006 bar every pass (44.5 ↔ 44.8 K), and the
  0.05 K stop never passes this two-cycle (0.11 to 0.24 K). That is § 1's
  side-change. Under 2 + E the cycling level's move is within its ε,
  and the loop settles at 5.
- **0.96 to 1.0 au, regulated.** The surface is pinned at 288 K. E moves
  T(0.01 p_s) at 1 au by +0.17 K and at 0.96 au by −3.2 K against 2,
  inside ε (above).

Wall times. The census takes 20.0 to 20.7 s in every configuration
(head 20.2 s). Seed 7's CLI takes 1.49 to 1.86 s (head 1.86 s). One
`model` call at 0.4 au takes 1.54 s at the head, 1.53 s (2), 1.33 s
(2f), 1.59 s (E), 1.57 s (2 + E) and 1.36 s (2f + E). Settling costs
about the same as capping, because the passes are the cost.

### Tests

`cargo nextest run -p science -p system`: 939 run, 939 passed in every
configuration (head, 2, 2f, E, 2 + E, 2f + E). No test fails. The two
tier-1 tests of § 5 take 5.5 / 5.6 s (head), 5.7 / 5.7 s (2, E,
2 + E) and 4.9 / 4.9 s (2f, 2f + E). None brings them back to 0.45 s,
because they now loop 6 to 8 passes where they did not loop before, and
the passes are the cost.

`mise run test:tier2` with 2f: 16 passed, 28.2 s, against a budget of
480 s.

### Why 0.42 to 0.95 au fails on `Light`

It is a whole sulphuric deck. These planets keep SO₂ ≥ 1.5e-3 bar (0.42
au: 1.497e-3; 0.45: 2.778e-3; 0.7 and 0.95: 8.2e-3), over
`DECK_SO2_BAR` = 1e-3 bar. Their surfaces of 470 K and more are past
`DECK_MIN_K` + `DECK_ONSET_K` = 313 K, so `deck_share` = 1 and
`upper_shortwave` returns no heating. The 0.4 au planet keeps
9.06e-4 bar, just under the threshold.

### Options

| Option | Settles all measured planets? | New number | Changes in the worlds |
| --- | --- | --- | --- |
| 2 (ε_i only) | Yes | None (τ, λ, floor exist) | Dry runaways near 0.4 au keep their loop (+10.2 K); the regulated Earths near 0.96 au too; profiles inside ε; stricter than 0.05 K at thick levels |
| 2f (max(ε_i, 0.05 K)) | Yes, fewest passes on most planets | None new (keeps 0.05 K, a calibration, as a floor) | As 2; −1 or −2 passes |
| E alone | No: Titan caps (tropopause two-cycle), 0.4 au still caps | None | Removes the 0.96 au pocket tail; moves the cold upper air of CO₂-poor Earths by up to 3 K (inside ε); reverses Task 1 |
| 2 + E, 2f + E | Yes | As 2 / 2f | As 2 / 2f, plus E's shifts; Titan at 5 or 4 |

**Recommendation.** 2f, alone. It settles every measured planet within
the cap with fewer passes and changes no test or tier-2 pin. It adds no
number, and the 0.05 K stays only as a floor. E adds nothing that 2f
needs, and alone it breaks Titan, so leave the Task 1 ruling as it is.

### The literature

No source was found on a stop criterion for an outer loop around an
RCE, nor on the per-level precision of a Λ-iteration's flux tolerance.
ε_i follows from the solver's own step rule (study 46 § 2) and is
derived above.

## 7. What stays unknown

- Whether Manabe & Wetherald's r_min applies at every level where their
  humidity law gives less (option A) or only above the tropopause: their
  eq. 3 to be read again.
- Why the fixture Earth sits farther from tipping than the tier-2
  planet beyond the gains measured; any other planet may straddle.
- Why the M-dwarf Earth's pocket forces no step while seed 7's and the
  fixture's do (§ 4).
- Whether reading the excess in σ changes the balance's own root
  search elsewhere (its columns also read the excess while the vapour
  moves the surface pressure), beyond the census and tiers 1 and 2.
- Titan under w = 1 with the loop as now built.
- Titan converged with the haze at the top: why the albedo climbs and
  the surface cools 18.8 K; whether 270 K at 0.1 mbar is physical.
- Wall time of each option (not measured).
- Why the earth-like on `HOT_SEED` is a desiccated runaway from 0.30
  to 0.95 au, and so whether an unregulated *wet* surface between 300
  and 647 K exists in the worlds and how its loop behaves (not
  reached by this sweep).
- Whether planets under a whole sulphuric deck (§ 6) should loop at all.
- The RCE's precision at its top levels as a function of the flux
  tolerance; no source found.
- Why `model` runs the loop twice on the same inputs.
- How far ε_i (a diagonal estimate) over- or under-states the RCE's
  real error where Λ's off-diagonal terms are large; where in the
  CO₂-poor upper air of the regulated Earths the true equilibrium lies
  (the stops end within a 5.4 K spread at 0.01 p_s).
- Tier-1 wall time at opt-level 0 of each option (only release
  measured; the 5.6 s is the coordinator's).

## 8. The pass cap and the oscillation stop (added 2026-12-24)

For issue #1431, on `main` 9e00e44f (system engine 105). The loop kept its
result only when it settled within 8 passes and never made two
successive surface moves of opposite sign, the second no smaller. Both
rules were chosen on a few planets that settled in 3 to 6 passes.

### Method

Where the passes go does not depend on when the loop stops. Each loop was
therefore run once, in a throwaway build, up to 30 passes and without
the oscillation stop, printing each pass's surface move and whether the
profile had settled; every candidate rule was then replayed on these
prints. The replay of the present rules gives the logged ends (787
settled of 787). The bodies are every loop of the systems drawn for the
14 archetypes, seeds 1 to 16. A body drawn under several archetypes
counts once: 959 distinct loops.

### What the present rules drop

| How the loop ends with 30 passes and no oscillation stop | Loops |
| --- | --- |
| Settled | 807 |
| Still moving at 30 | 4 |
| Failed, no light or no skin on the first pass | 91 |
| Failed, the balance does not converge | 34 |
| Failed, the equilibrium does not converge | 23 |

Of the 807 that settle, the present rules give up on 20: 14 at the cap
and 6 on the oscillation stop, which settle in 6, 6, 8, 11, 17 and 18
passes. For 10 of them the surface kept is more
than 1 K from the one the loop settles on. The largest:

| System drawn | Surface kept (K) | Settled (K) | Passes |
| --- | --- | --- | --- |
| mars-like, seed 2 | 105.81 | 79.44 | 17 |
| super-earth, seed 6 | 612.62 | 636.21 | 9 |
| jupiter-like, seed 10 | 97.97 | 81.11 | 18 |
| uranus-like, seed 9 | 84.24 | 70.50 | 19 |
| neptune-like, seed 9 | 81.94 | 69.23 | 16 |

The loops that settle under the present rules move the surface by up to
20.8 K themselves (median 0.00 K, 90th percentile 1.16 K), so these moves
are not of another kind. Whether the settled climates are right was not
checked in any other way.

The Titan of the chain's own air (`titan_has_its_seas`) settles on pass 8
of 8, at 87.35 K from 90.15 K, its
surface moving by −4.328, +1.061, +0.787, −0.220, −0.068, −0.026, −0.011
and −0.0004 K. One pass more and it would have been published 2.8 K
warmer.

### The rules compared

| Oscillation stop | Cap | Loops that settle but are dropped | Passes, all loops |
| --- | --- | --- | --- |
| Present | 8 | 20 | 1952 |
| Present | 30 | 7 | 2014 |
| None | 8 | 17 | 1999 |
| None | 12 | 6 | 2059 |
| None | 16 | 4 | 2096 |
| None | 24 | 0 | 2141 |
| None | 30 | 0 | 2165 |
| Only once the profile has settled | 30 | 2 | 2094 |
| Only when seen twice in a row | 30 | 1 | 2081 |

At a cap of 30, the present oscillation stop saves 7 % of the passes and
drops 7 loops that settle; the two milder forms save 3 and 4 % and drop 2
and 1. A detector of exact two-cycles
(the surface back within 0.01 K of where it stood two passes before,
twice in a row, its move not shrinking) drops none, but it catches one
loop of the 959 and saves 1 % of the passes: not kept. The slowest loops settle in 23,
19, 18, 17, 16 and 13 passes. Seeds 1 to 8 give 23 at most; seeds 9 to
16, run as a check once those had shown the problem, 19.

The four loops still moving at 30 passes: a two-cycle of 46 K
(hot-jupiter, seed 1), a cycle of three passes near 0.5 K (mars-like,
seed 5), and two that wander, in their last passes, by up to 0.05 K (saturn-like, seed 8) and
24 K (hot-jupiter, seed 9). They keep the climate from before the loop, as
before. Two loops that ended on the oscillation stop now fail, on the
balance and on the equilibrium: the climate kept is the same.

**The cost.** 11 % more passes in all: 17 % for the bodies under 150 K, 5 %
for the others. A body that never settles pays the whole cap: a dry rock of
5 Earth masses at 1.5 au (`classify_tests.rs`), outside the census, cycles
by 14.5 K and its test went from 0.9 to 5.7 s.

### The literature

- PICASO 3.0 (Mukherjee et al. 2023, § 2.2.1) stops on a tolerance: the
  net flux within 5 × 10⁻³ of σT_eff⁴ in every radiative layer, or the
  largest fractional temperature correction under the same number. The
  section names no cap on the iterations and no stop on oscillation.
- CLIMA as Windsor et al. (2023) use it is converged when the net thermal
  and solar fluxes at the top "fall within 0.001% of each other" (§ 2.1).
  They recommend "100+ iterative timesteps" (§ 2.5) and run 450 (§ 3).
  Those are time steps, not passes of an outer loop: not a value to take.

No source was found for a cap on such a loop: it stays a calibration.

### Under the light a hazy disc intercepts (added 2026-12-24)

The census above predates #1402 (study 87 § 10.7, system engine 106). On its light the reference
Titan's first passes move the surface by +1.64 and −3.73 K, so the old rules gave the loop up and kept
the albedo fixed point's 90.61 K. Without the oscillation stop it settles in 9 passes, past the old cap,
at 89.14 K and 1.442 bar (93.65 K and 1.467 bar measured by Huygens).

The probe's 62 loops of systems with an asked Titan, run again with the factor 1.134 on bodies of Titan's
gravity: 55 settle, the slowest in 12 passes, none reaches the cap of 30 and 7 fail. The old rules give
up 7 of the 55. The other archetypes were not run again: without haze their light does not change.

### What this does not show

- Why the loops move so slowly. The relaxation, 0.7, was fitted on study
  46's Titan, which settled in 4 passes; today's takes 8. It was not
  fitted again.
- Why the balance or the equilibrium fails on 57 loops. A body whose
  first pass sits near such a failure can still flip between the two
  climates.

## 9. A tropopause that jumps (added 2026-12-26)

Issue #1496, found while measuring #720. The reference Titan (system engine 109) had its light multiplied
by 0.90 to 1.19 in steps of 0.01, on the ground and on the air aloft, its loop run up to 60 passes, by a
throwaway probe on the engine's own functions.

| Air | Loops that settle |
| --- | --- |
| `main` | up to × 1.09; from × 1.10 all cycle, the tropopause going between σ 0.79 and 0.32 or 0.25, the ground by ± 0.8 to 1.1 K |
| `main` and Titan's H₂ (#720) | up to × 1.03; from × 1.04 all cycle but × 1.19, whose balance fails |

The cycle starts at a ground of about 91.5 K, which H₂ only brings closer. A loop that cycles keeps the
climate from before it, 1.1 to 2.5 K colder than the one it reaches once corrected (1.5 to 2.4 K on `main`'s
air).

### The two causes

1. **The relaxation read the wrong temperature.** A level under the last tropopause and above the new one
   was blended with the last *tropopause's* temperature, about 12 K colder at σ 0.79, not with the level's
   own. Without any relaxation (w = 1) loops still cycled: with H₂, and on `main`'s air from × 1.12.
2. **Methane followed two rules.** Above the tropopause it saturated at the level's temperature, under it at
   the adiabat's, without the excess (1 to 2.6 K here). Where the tropopause moved, temperatures equal within
   0.2 K held another methane, and the outgoing radiation stepped by about 0.01 W/m². With H₂ at × 1.1, the
   ground the balance returns falls from 93.4 to 92.5 K between held grounds of 92.4 and 92.6 K: no fixed
   point exists there, whatever the relaxation. It is the water's jump of § 1, on another gas.

### What was corrected (user, 2026-12-26)

A level that crosses the tropopause is relaxed and compared with its own last temperature, and methane takes
one rule on both sides: the least share its saturation at the level's own temperature leaves on the way up.
No number was added. All 30 loops of the sweep then settle on `main`'s air and 29 of 30 with H₂, in 5 to 13
passes (on `main`'s air 6 at × 1.00, 11, 10, 8 and 8 at × 1.10, 1.13, 1.16 and 1.19). Each correction alone
leaves cycles, with H₂ and on `main`'s air: the relaxation's alone from × 1.13 up, the methane's alone from
× 1.10 to 1.13. The reference Titan (89.21 K), Mars (216.98 K) and three Earths
(288.00 K) keep their temperatures.

### What this does not show

- Why the balance fails at × 1.19 with H₂.
- What the height Titan's column radiates from (study 87, C13) becomes: 76.7 km was measured before this change.
- Whether CO₂ and N₂, which still saturate on the adiabat under the switch, step the same way.
- Where the excesses alternating from one level to the next come from (89.5, 86.6, 86.4, 83.3, 83.0 K). A
  mode of the grid is likely: `gains` (`rce.rs`) gives a level the mean of the two layers round it, which
  such an error cancels. Read in the code, not tested.

## Sources

1. Dacie, S., Kluft, L., Schmidt, H., Stevens, B., Buehler, S. A.,
   Nowack, P. J., Dietmüller, S., Abraham, N. L. & Birner, T. 2019, "A
   1D RCE study of factors affecting the tropical tropopause layer and
   surface climate", *J. Climate* 32, 6769–6782,
   doi:10.1175/JCLI-D-18-0778.1. Read: abstract, §§ 1-2 (the humidity
   set-up, p. 6771; the relaxed adjustment, the convective-top
   definition), Fig. 5's caption (p. 6776: fRH, fRHss, fVMR).
2. Manabe, S. & Wetherald, R. T. 1967, *J. Atmos. Sci.* 24, 241. As
   read for study 46 (§ 5: eq. 3, r_min; § 9: requirement 4); not read
   again here.
3. McKay, C. P., Pollack, J. B. & Courtin, R. 1991, "The greenhouse and
   antigreenhouse effects on Titan", *Science* 253, 1118–1121. Not read:
   the 9 K anti-greenhouse is its abstract, through the NASA NTRS
   record 19910067426 as a search returned it.
4. Pauluis, O. & Emanuel, K. 2004, "Numerical instability resulting from
   infrequent calculation of radiative heating", *Mon. Wea. Rev.* 132,
   673–686. Read: abstract, § 1, § 5.
5. Walker, H. F. & Ni, P. 2011, "Anderson acceleration for fixed-point
   iterations", *SIAM J. Numer. Anal.* 49, 1715–1735,
   doi:10.1137/10078356X. Not read: citation checked only.
6. Mukherjee, S., Batalha, N. E., Fortney, J. J. & Marley, M. S. 2023,
   "PICASO 3.0: A One-dimensional Climate Model for Giant Planets and
   Brown Dwarfs", *Astrophys. J.* 942, 71, doi:10.3847/1538-4357/ac9f48.
   Read as arXiv:2208.07836v1: § 2.2.1.
7. Windsor, J. D., Robinson, T. D., Kopparapu, R. K., Trilling, D. E.,
   LLama, J. & Young, A. 2023, "A Radiative-convective Model for
   Terrestrial Planets with Self-consistent Patchy Clouds", *Planet. Sci.
   J.* 4, 94, doi:10.3847/PSJ/acbf2d. Read as arXiv:2210.10004v1: §§ 2.1,
   2.5 and the start of § 3.
8. Study 46 (`46-column-upper-atmosphere`), §§ 2, 3, 5, 6, 9, and the
   design `docs/superpowers/specs/2026-12-01-t11-rce-loop-design.md`
   ("System", "Amendments").

Not read: Manabe & Strickler 1964 (as in study 46); Wing et al. 2018
(RCEMIP); Kluft et al. 2019 and Thuburn & Craig 2002 (only through
Dacie et al.); Doose et al. 2016 and Bézard et al. 2018 again (as in
study 46 § 7). No source was found on period-2 cycles of an iterated
RCE on a discrete grid, nor on the convergence of an RCE's outer loop
over a surface balance or a carbonate thermostat.
