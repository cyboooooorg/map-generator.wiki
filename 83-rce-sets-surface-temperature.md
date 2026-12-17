# 83. The RCE sets the surface temperature (option A of study 82)

> Proposal of 2026-12-13, track T11 (#757), issue #850. Study 82 § 7
> decided "D now, then A": D is merged (#1327); this study prepares A,
> the radiative-convective equilibrium (RCE) giving the surface
> temperature `T_s` itself (Manabe & Strickler 1964, eqs. 4 and 5a).
> It reads the code on main ef9e225b and the measures of studies 46,
> 49, 81 and 82. § 5 lists the probe to run before any code; §§ 9 and
> 10 give its results. Every choice is the user's.
>
> Naming: study 46's "option A" is the coupling (the RCE over the
> settled climate, in passes). This study's A is study 82's: the RCE
> setting `T_s`.

## 1. What today's loop already is, and what A changes

Each pass of the loop (`crates/system/src/climate/rce_loop.rs`) solves
the RCE at the pass's `T_s`, held (`solve_rce`,
`crates/science/src/radiation/rce.rs`): radiative levels balance their
gains, levels on the adiabat (`T = max(T_radiative, adiabat)`) do not,
and the ground's budget is free. The balance (`under_light`, then
`science::balance::surface_temperature`) then moves `T_s` until the top
of the column sends out what the planet absorbs, under the profile held
as "the adiabat from the new `T_s` plus the profile's excess in σ"
(`UpperProfile`, rule C).

When both settle, the radiative levels balance and the top balances, so
by conservation the ground and the convective levels together balance:
Manabe & Strickler's eq. (4) for **one** convective region touching the
ground. Today's loop is that scheme at convergence, provided the RCE and
the balance read the same column. Three things differ from A:

1. **Detached regions** (study 82 § 2): a convective region cut off from
   the ground by a stable layer is fed by the `max` rule; eq. (5a) wants
   its gains to sum to zero. On #850's planet they sum to −1.0 to −39.4
   W/m² on 20 to 160 levels per decade.
2. **Who finds `T_s`**: the balance, under a profile solved for another
   surface, with a cheap model of how the profile follows `T_s` (the
   excess in σ). Far from the profile's own `T_s` that model is wrong:
   the false roots of study 82 § 4 (guarded by D), and the flip of § 3.
3. **The same column?** Not always. On a CO₂ plateau the balance takes
   80 levels per decade and the RCE 20 (study 81, #1310), and the
   balance scales the column's outgoing flux by the surface's
   emissivity while the RCE has no emissivity argument (to check in the
   probe: how the column's ground emits). Where they differ,
   conservation at convergence holds only approximately.

A removes all three: the RCE closes the ground's region itself, so its
`T_s` and its profile are one equilibrium, on one column, and the
balance under a held profile has no role left in the loop.

## 2. The convective scheme

### S1. Hard adjustment that conserves each region's energy

Manabe & Strickler (1964) § 2b, read in full for study 82: a convective
layer touching the ground changes by its radiative heating plus the
ground's net gain (eq. 4; the ground has no heat capacity); one not
touching it by its radiative heating alone (eq. 5a); a stable layer is
in radiative equilibrium (eq. 5b). Malik et al. (2019) § 2.2, eqs. (17)
to (21), apply it region by region: each contiguous convective region
takes `Θ (P₀/P)^(−κ)`, its `Θ` set by the region's enthalpy.

In this code's Λ-iteration, that becomes:

- **Regions** from the local lapse rate: level `i + 1` belongs to the
  region of level `i` when it is not warmer than the column's adiabat
  continued from `T_i`. The criterion is the adiabat already in the code
  (`column_temperatures`): no new number.
- **One unknown per region**: the base temperature of its adiabat. The
  ground's region has `T_s` as its unknown and includes the ground's own
  net flux (light reaching the ground, infrared down less up).
- **Closure**: in equilibrium the region's gains sum to zero (eqs. 4,
  5a). Enthalpy weights (`c_p dp/g`) only shape the path, not the
  equilibrium. Each step moves the region's base by its summed gains
  over `Σ λ_i ∂T_i/∂T_base`, each level's Λ diagonal times the adiabat's
  sensitivity to the base (the ground's own term `4 ε σ T_s³` in the
  ground's region): one scalar per region, no extra sweep.
- **Merging**: after a step, a region whose base lapse rate became
  super-adiabatic joins the region under it (as Malik's regions merge).
  Study 82's 0.02 K pocket on Earth at 0.734 bar should merge this way:
  the troposphere above it, closed alone, would cool by its −94 W/m² and
  become unstable against the pocket at once. **To confirm by the probe**;
  if region membership flips between steps, Mollière et al. (2015) limit
  the switches to two layers per iteration, which would be their
  method's setting, shown to the user before use.

Moist air: the column's adiabat already condenses water and CO₂, so the
region's shape is the moist adiabat; the latent heat stays inside the
region's closure (the ground's evaporation and the air's condensation
are exchanges within the region), as in Manabe & Strickler, whose
eq. (4) takes the ground's net gain whole, not split into sensible and
latent heat.

Numbers added: none (definitions). Cost: per step, one sweep as today
plus scalars.

### S2. Mixing-length convection (AGNI)

Nicholls et al. (2024) § 2.3, read in full: the convective flux is
`F_cvt = ½ ρ c_p w T (λ/H) (∇ − ∇_ad)` (eq. 2), `w = λ √((g/H)(∇ − ∇_ad))`
(eq. 3), with the mixing length `λ = k z / (1 + k z/H)` (eq. 6), `k`
von Kármán's constant (its value is not in the text), and `∇_ad` the
dry adiabat's `R/(μ c_p)` (eq. 5). The sensible flux
from the ground is `c_p ρ C_d U (T_s − T)` with `C_d` = 0.001 and
`U` = 2 m/s (eq. 8, after Pierrehumbert 2010); condensation releases its
latent heat over a timescale `τ` = 3e4 s (eq. 10, after Trenberth 1992).
The authors prefer that scheme "over hard moist adjustment": it needs no
enthalpy-conservation constraint and "is differentiable with respect to
temperature – a necessary requirement for the nonlinear solution
method". The solve is Newton-Raphson on the flux
differences between levels with `T_s` an unknown (eqs. 12 and 13), the
Jacobian by finite differences, one perturbed level per column (eq. 14),
partly kept between iterations (eq. 15), with step caps and line
searches. The JOSS paper (Nicholls et al. 2025) gives about 30 ms per
radiative transfer and a solve in under a minute from a good first
guess, about 3 minutes from a poor one.

Against this code:

- Newton lost to the Λ-iteration here (study 46 § 2: full Jacobian 6.2 s
  against 0.27 s), and AGNI's own runtimes confirm the order.
- In a Λ-iteration the convective flux is stiff and couples neighbours:
  the diagonal step would need a tridiagonal block, untested here.
- It brings four values (`k`, `C_d`, `U`, `τ`), three of them choices
  of a model, not measures of the planet: declared calibrations.
- Its troposphere is super-adiabatic by construction (the flux needs
  `∇ > ∇_ad`, eq. 2), not on the adiabat: every planet's profile moves,
  Earth's included.

**Recommendation: S1.** It is Manabe & Strickler's own scheme, adds no
number, fits the solver the code has, and AGNI's main argument for S2
(differentiability for Newton) does not apply to a Λ-iteration.

## 3. The feedbacks around an RCE that sets `T_s`

Today the climate solves every feedback with the balance as its inner
function (`T_s` of an air). Under A, `T_s` comes from the RCE, too
costly for the inner loops (0.025 to 0.078 s per RCE in release, study
46 § 6, against 0.9 to 1.5 ms per outgoing-flux call on 20 levels,
study 81 § 5, about a dozen per balance, `first_balance`'s doc; study
46 § 3 rejected the RCE in
every column call). Each feedback is either a map of `T_s` or an
inverse:

| Feedback | Today (inner loop) | Under A |
| --- | --- | --- |
| Vapour (wet path) | `wet_balance`: vapour at each `T_s` tried, coldest root | Map: vapour at the pass's `T_s`, held during the RCE (it already lags one pass for the stratosphere, `solve_rce`'s doc) |
| N₂, CH₄ condensation | `under_light`'s fixed point | Map at the pass's `T_s` |
| CO₂ collapse | `collapsed_climate`, CO₂ down to its saturation | Map: CO₂ at saturation at the pass's `T_s` |
| Ice albedo, emissivity | `settle`'s fixed point | Map: derived at the pass's `T_s` (the albedo already comes from the profile's shortwave each pass, `upper_light`) |
| Carbon thermostat | `thermostat`: CO₂ such that 288 K balances | Inverse (below) |
| Runaway verdict | saturated column, `boils` under the settled profile | Unchanged physics; see #1326 below |

Coupling options:

- **K1. The RCE inside every balance call.** Rejected by study 46 § 3
  (hundreds of RCEs per planet).
- **K2. Passes, `T_s` from the RCE only.** Each pass: the RCE (S1, `T_s`
  free) at the pass's air, albedo and emissivity; then the maps above at
  its `T_s`; the profile relaxed as today (`RCE_RELAXATION` 0.7, cap 8,
  stop of study 49 § 6). The thermostat moves its CO₂ by a secant in
  `ln CO₂` across passes toward `T_s` = 288 K; its first slope from the
  skin column's balance (today's code, used as a derivative, never as a
  value). The climate before the loop stays today's skin climate: it is
  the loop's start and what a failed loop keeps.
- **K3. A bracketed root on `T_s` over fixed-`T_s` RCEs.** Each
  evaluation an RCE at a given `T_s` (S1 for detached regions), whose
  top imbalance is the ground region's budget; `regula_falsi` brackets
  it. Robust, keeps the "coldest root" of the wet scan, but every
  evaluation is an RCE (an estimate, not measured: 5 to 8 per planet
  from a seeded bracket) and every inverse
  (thermostat) nests another root.

**Recommendation: K2**, with K3 kept as the fallback if the probe finds
planets where K2's passes do not settle (vapour gain near one, ice
bistability).

Risks to measure:

- **Near-runaway vapour**: a feedback gain near one makes plain passes
  slow. Today's `wet_balance` finds the coldest root by scanning; K2
  starts from the skin climate's root and moves locally.
- **Bistable ice**: the branch (warm, frozen) is drawn before the loop
  (`Solved::frozen_co2`, `bistable`). A pass whose `T_s` leaves its
  branch would end the loop as failed, keeping the climate before it
  (a new `LoopEnd`, no number).
- **#1326**: the runaway verdict is the saturated troposphere's limit
  (Kasting 1988, Kopparapu et al. 2013 in `wet_balance`'s doc). Under K2
  it can be read on the skin column (no upper profile), which removes
  the false root of #1326 rather than patching it. A choice for the user:
  it may move a planet near the limit.
- The excess in σ (`UpperProfile` under the tropopause) and the balance
  under a profile become unused by the loop; whether another caller
  keeps them is for the code's plan. Deleting them is the expected
  outcome.

## 4. The grid (#1310)

Study 82 § 2 measured, on #850's planet, the ground's net infrared at
+13.7, −10.5, −21.1 and −24.1 W/m² on 20, 40, 80 and 160 levels per
decade, but under today's scheme, whose detached region's excess grows
with the grid (58 to 122 K) for a reason not found. These numbers cannot
choose a grid for A: the detached region is exactly what S1 changes.
What they do say: under today's scheme, 20 levels give the ground's flux
the opposite sign of every finer grid there.

Under A one solver gives `T_s`, so one grid. Options, decided after the
probe (§ 5) measures `T_s` and the profile on 20, 40, 80 and 160:

- **G1. 20 levels everywhere** (today's RCE), the departure documented.
- **G2. Per planet, as study 81**: 80 levels where CO₂ saturates at the
  grey body (study 81's test, its constant), 20 elsewhere: the RCE takes
  the grid study 81 already gives that planet's balance.
- **G3. A finer grid everywhere**, if Earth's `T_s` moves by more than
  the criterion at 20 levels.

Criterion: #1310's own, `T_s` within 0.1 K of 160 levels; a finer grid
where it fails is a declared calibration, the user's choice.

Cost per sweep against 20 levels (study 81 § 5, per OLR call): ×1.6 to
1.7 on 40, ×2.8 to 3.3 on 80, ×4.8 to 6.3 on 160. The steps grow too
(study 82: 61, 83, 158, 340 on #850's planet, today's scheme).

## 5. The probe to run before any code

Throwaway code in a scratch worktree, not committed, on main; the tier-3
census `the_upper_air_census` plus study 81's thirteen cases; release
builds; no system or world drawn; run outside the other sessions'
quiet windows.

1. S1 at fixed `T_s` (eqs. 4 and 5a, with merging): does Earth's 0.02 K
   pocket merge (study 82 § 7)? Does #850's detached region close, and
   does its excess still grow with the grid?
2. S1 with `T_s` free: `T_s` against today's loop on every census
   planet; steps per RCE; region flips.
3. K2 on the census and #850: passes, ends, thermostat CO₂ (Earths),
   Titan's and Mars's `T_s` against today (Titan 96.79 K, study 49).
4. The grid: `T_s` at 20, 40, 80 and 160 on the census and study 81's
   cases.
5. Cost: per RCE and per planet, release and test build, against
   study 46 § 6.
6. The surface emissivity in the column (§ 1, point 3). Since
   resolved: a grey ground in the free RCE, Wiki study
   [86](86-rce-grey-ground), #1369.

## 6. Cost

Today (study 46 § 6, study 49): one RCE takes 0.025 to 0.078 s in
release, 0.05 to 0.14 s in the test build; the loop runs 3 to 5 passes
(5 for tier 2's seed 7). The user's limit for the loop on tier 1 is
+5 s (study 46 § 6).

Expected under A (to measure, § 5):

- S1 adds scalars per step, no sweep. `T_s` free adds an unknown; the
  steps per RCE are unknown.
- K2 keeps one RCE per pass and removes the balance under the profile
  from each pass; the thermostat's secant may add passes on regulated
  planets.
- G2 multiplies the RCE's cost by about 3 to 9 on CO₂-plateau planets
  only (per-sweep ratio times the step growth above); G3 on every
  planet, Earth included, which would likely break tier 1's limit.

The generation-time reference is retaken with the system PR, in a
quiet window announced to the other sessions.

## 7. Pull requests

1. **This study, then the probe** (§ 5), its results added here; the
   user decides S, K, G and #1326.
2. **PR 1, `science`**: S1 and the `T_s`-free solve as a new entry
   beside `solve_rce`, which the loop keeps calling; tier-1 tests on
   constructed columns, with expected values from sources (a grey
   radiative-convective column with a known solution, its source read
   first); `docs/science/radiative-transfer.md` and `fr.po`. The system
   engine does not call it yet: digests unchanged.
3. **PR 2, `system`**: the loop rebuilt as K2; the grid chosen (#1310);
   the runaway verdict (#1326); the old fixed-`T_s` path and the balance
   under a profile removed where unused; system engine bumped, digests,
   `mise run test:heavy`, the generation-time reference. Closes #850 and
   #1310, and #1326 if decided so.
4. **After**: #1321 (cold moons at the RCE's cap) and #1311 (the
   thermostat's root on plateaus) measured again under A, closed or kept.

One engine change in all (PR 2). PR 1 alone moves nothing.

## 8. Decisions to take

| Question | Options | Recommended |
| --- | --- | --- |
| Convective scheme | S1 hard adjustment per region; S2 mixing length | S1 |
| Coupling | K1 (rejected); K2 passes; K3 bracketed root | K2, K3 as fallback |
| Grid | G1; G2; G3 | After the probe; G2 expected |
| Runaway verdict (#1326) | Skin column; D's rule under the profile | Skin column |
| Probe | Run § 5 before PR 1 | Yes |

## 9. Probe, part 1 (added 2026-12-13)

Throwaway code in a scratch worktree on main ef9e225b (never
committed): S1 appended to `rce.rs` (`probe_s1`), and an ignored test
beside `the_upper_air_census` running the census's six planets at their
settled climate (today's loop's when it settles, the skin climate's
otherwise), with heating, albedo, vapour and clouds held at that state.
Release builds; no system or world drawn; run after mapgen2's quiet
window.

**The scheme.** S1 reads as a weighted isotonic fit: each level's
"virtual surface temperature" `T_v = T_s + (T − A)/s` (`A` the ground's
adiabat, `s = ∂A/∂T_s`, both from `column_temperatures` at `T_s ± 0.5`
K) must not fall upward; adjacent violators are pooled with weights
`λ_i s_i`, which keeps each block's summed gain (eqs. 4 and 5a). A block
holding the ground is pinned at `T_s` when `T_s` is held. Merging needs
no threshold beyond a 1e-9 K rounding margin (the code's
`RADIATIVE_MARGIN_K` is 1e-6 K).

**`T_s` inside the Λ-iteration failed.** Stepping `T_s` with the levels,
the block layout changed at almost every step (up to 1988 changes in
2000 steps) and only Mars and #850 converged, with or without Anderson
mixing. What works: `T_s` found by a bracketed secant (Illinois) on
`N(T_s) = absorbed − OLR`, each evaluation a fixed-`T_s` S1 solve
started from the last profile. By eq. (4), `N` is exactly the ground's
block budget.

**Earth's 0.02 K pocket merges.** At fixed `T_s` the ground's block runs
from the ground to 0.14 to 0.26 bar on the three Earths, with no
detached block in the troposphere: study 82 § 7's objection to B does
not hold under S1.

### `T_s` under A against today's loop (K, census planets, secant)

Titan read with today's balance convention (§ "Titan" below).

| Planet | Today | 20 | 40 | 80 | 160 | 20 − 160 |
| --- | --- | --- | --- | --- | --- | --- |
| Earth, no O₂ | 288.002 | 287.879 | 287.926 | 287.929 | 287.926 | −0.05 |
| Earth, its O₂ | 288.000 | 287.979 | 288.017 | 288.019 | 288.018 | −0.04 |
| Earth, 3300 K star | 288.000 | 288.029 | 288.080 | 288.146 | 288.131 | −0.10 |
| Mars | 216.984 | 216.935 | 217.034 | 217.065 | 217.087 | −0.15 |
| Titan | 96.111 | 97.317 | 97.350 | 97.384 | 97.367 | −0.05 |
| #850 | (fails) | 421.66 | 428.12* | 428.91* | 437.09 | −15.4 |

\* The secant did not meet its tolerance (|N| 1.68 and 0.71 W/m²).

- **Earths**: A lands within 0.15 K of today on every grid, as § 1
  expects for one convective region touching the ground. The Earths are
  not regulated in this probe (no thermostat): their 288 K is the
  climate's, held.
- **Mars** misses #1310's 0.1 K at 20 levels by 0.05 K; the Earths and
  Titan meet it.
- **#850**: the ground has no convective block on any grid; it balances
  radiatively (net infrared up +10.7 to +12.5 W/m² against 12.7 W/m² of
  light reaching it), the deep convective shutdown Selsis et al. (2023)
  and Nicholls et al. (2024) find. Today's loop puts the surface at
  439.23 K; A puts it 2 to 18 K colder depending on the grid.

### #850: more than one equilibrium at one `T_s`

At 40 levels the fixed-`T_s` solves between 428.11 and 428.15 K
returned `N` = +0.59, −3.35, −0.58, +0.69, +1.32 and +1.68 W/m², each
from the previous evaluation's profile, in no order with `T_s`: the equilibrium at a held `T_s` depends on where
it starts (a different block layout each time, eight to twenty blocks).
`N(T_s)` is then not a function, and no root search on it is sound.
Whether these are several true equilibria (Manabe & Strickler's scheme
admits them where a stable layer separates regions) or the solve's
tolerance accepting unconverged layouts is not settled by this probe.

### Titan

The light the planet absorbs is counted three ways today: the
balance takes the light less the share the stratosphere's methane
"takes and radiates to space" (`science::balance::absorbed`, McKay,
Pollack & Courtin 1991), 1.814 W/m²; the RCE heats the air with 0.278
W/m² (methane's near infrared spread by mass, no haze slab, study 49
decision 3); the light after the albedo is 2.709 W/m². A closes the
budget at the top, so the choice moves `T_s`: 97.32 K with the
balance's share, 100.93 K with that share plus the air's heating,
106.31 K with all the light (20 levels). Huygens measured 93.7 K. The
two today may overlap (methane's light removed from the budget and also
heating the air). Where the light the RCE does not receive goes is a
decision for A, tied to #750.

### Cost (release, per planet, the secant)

| Planet | 20 | 40 | 80 | 160 | Today's whole loop |
| --- | --- | --- | --- | --- | --- |
| Earths | 0.035–0.067 s | 0.11–0.12 | 0.15–0.25 | 0.34–0.55 | 0.54–0.83 s |
| Mars | 0.014 | 0.062 | 0.135 | 0.445 | 0.071 |
| Titan | 0.062 | 0.073 | 0.348 | 0.718 | 0.382 |
| #850 | 8.5 | 28.5 | 97.9 | 137.5 | 1.2 (fails) |

The secant replaces the RCE and its balance in one pass; K2's passes
for the feedbacks come on top (not measured yet). #850's cost is the
search failing to settle on a non-function.

### Left to measure (part 2)

1. #850: whether the equilibria at one `T_s` are several or
   unconverged (a tighter tolerance, a fixed start).
2. K2 with the feedbacks (vapour, albedo, thermostat) on the census and
   tier 2's seed 7.
3. Study 81's thirteen cases; a planet with emissivity under 1 (none in
   the census).

## 10. Probe, part 2 (added 2026-12-13)

Same worktree and conventions as § 9 (Titan and the methane airs read
with today's balance convention). Stopped before its end for mapgen3's
quiet window: study 81's cases ran on 20 levels only, the first case
for three passes.

### #850: the equilibria at one `T_s` are real, and the grid's

Five fixed-`T_s` solves at 428.12 K, each started from the S1 solve at
another `T_s` (439.23, 400, 415, 428.12, 445 K):

| Grid | `N` over the five starts (W/m²) | Spread | Base of the deepest convective block (bar) |
| --- | --- | --- | --- |
| 20 | −24.05 to −14.74 | 9.3 | 16.5 or 18.5 |
| 40 | −6.41 to −1.30 | 5.1 | 20.8, 22.0 or 23.3 |
| 40, tolerance 1e-6 of the OLR | −6.39 to −1.31 | 5.1 | the same |
| 160 | +9.16 to +10.58 | 1.4 | 35.9 (a two-level block) |

A tolerance a hundred times tighter returns the same `N` from each
start: these are converged equilibria, not loose ones. They differ by
the level on which the detached region's base sits; the spread falls
as the grid refines (9.3, 5.1, 1.4 W/m², about 3, 1.6 and 0.4 K of
`T_s` at the slopes measured). `N` at 428.12 K itself changes sign with
the grid (−17 to +10 W/m²): #850's `T_s` under A is not grid-converged
at 160 levels.

### K2 with the feedbacks (20 levels)

Each pass: the vapour at the pass's `T_s`, the albedo and heating from
the current profile (`upper_light`), `T_s` by the secant, then the maps:
the thermostat's CO₂ by a secant in `ln CO₂` (its first slope from one
more RCE at 1.25 × CO₂), the CO₂ of a frozen or collapsing air set to
its saturation at `T_s` (capped by the inventory). Stop: `T_s` moved
under 0.01 K and CO₂ under 1e-4 relative, cap 12 passes.

| Planet | End | `T_s` over the passes (K) | RCE solves | Time |
| --- | --- | --- | --- | --- |
| Earth, no O₂ (regulated) | capped | 287.86 to 288.01 | 48 | 0.94 s |
| Earth, its O₂ (regulated) | capped | 287.93 to 288.02 | 51 | 40.5 s |
| Earth, 3300 K star (regulated) | capped | 287.91 to 288.13 | 42 | 0.81 s |
| Mars | settled, 2 passes | 216.935 | 3 | 0.04 s |
| Titan | capped | 97.318 to 97.327 | 51 | 0.49 s |
| #850 | not converged | 439.2, 421.7, 412.2, 412.2 | 31 | 30 s |
| Study 81 base air, 2 bar CO₂ weight | diverging (stopped) | 241.8, 277.1, 242.1, 331.8 | 30 | — |

- **The Earths and Titan** stay within 0.15 K of 288 K and 0.01 K of
  97.32 K but never meet a 0.01 K stop: the secant's tolerance (1e-4 of
  the absorbed light, about 0.02 W/m² on Earth) and the block layout
  leave `T_s` a noise of 0.01 to 0.2 K, and the thermostat's CO₂
  wanders by ±5 % (±8 % round the 3300 K star) chasing it. A stop
  consistent with the RCE's own resolution, or a tighter RCE, is needed
  (a value to choose, a declared calibration). One pass of the ozone
  Earth took most of its 40.5 s (not traced).
- **Mars** settles at 216.935 K (today 216.984 K).
- **#850**: with the vapour following `T_s`, the albedo falls (0.4665,
  0.4362, 0.4072) and the secant ends 15 W/m² off its root at 412.2 K:
  the multiple equilibria of 20 levels (above) leave no root to find.
  The probe's own stop read it as settled; it was not.
- **The collapse diverges.** On study 81's base air the CO₂ set to its
  saturation at each pass's `T_s` swings 1.1, 38.6, 13.8, 48 bar and
  `T_s` 242, 277, 242, 332 K: the collapse feedback's gain is over one,
  and plain passes cannot follow it. Today's climate brackets it
  (`collapse_search`); under A the collapse needs a bracketed search
  whose every evaluation is an RCE (K3 for that feedback).

### What part 2 changes in the options

- **S1 holds**: Earth's pocket merges, every converged case is an
  M&S equilibrium, and on Earth, Mars and Titan A stays within 0.15 K
  (1.2 K for Titan) of today.
- **K2 alone does not hold**: it follows the vapour, albedo and a
  thermostat within noise, but not a collapse. A hybrid is needed: K2
  passes for the weak feedbacks, a bracketed search (K3) wherever a
  feedback's gain exceeds one (the collapse, likely the ice-albedo
  bistability and the vapour near the runaway, not probed).
- **Where a detached region sits over a stable layer (#850), A has
  several equilibria on any grid the code can afford**, converging only
  slowly (1.4 W/m² still at 160 levels). Options: accept the spread as a
  documented departure (the equilibrium the loop reaches from its
  start); refine the grid only on such planets (G2 by another test, at
  ×6 or more per sweep and 100 s or more per planet); or keep today's
  ending for them (`Failed`, the skin climate), as C of study 82.
- **The Titan convention** (§ 9) still has to be chosen.

## 11. Decisions (the user's, 2026-12-13)

1. **Scheme: S1**, the hard adjustment that conserves each convective
   region's energy (§ 2), as the weighted isotonic fit of § 9. No new
   number.
2. **Coupling: a hybrid of K2 and K3** (§§ 3, 10). `T_s` comes from the
   RCE only, found by a bracketed secant over fixed-`T_s` S1 solves
   (§ 9). The weak feedbacks (vapour, albedo, thermostat) are followed
   by passes (K2). A feedback whose gain exceeds one (measured: the CO₂
   collapse; likely: ice bistability and vapour near the runaway, to be
   checked in the code's plan) is solved by a bracketed search whose
   evaluations are RCEs (K3).
3. **Detached regions over a stable layer (#850): today's end.** A
   planet whose ground has no convective block while a detached
   convective block exists ends the loop `Failed` and keeps its skin
   climate (option C of study 82). The detection is a definition (the
   block layout of § 9), no number. #850 stays open for these planets.
4. **Titan's budget: today's balance share.** The light absorbed at the
   top is `science::balance::absorbed`'s (the light less the methane
   stratospheric share, McKay, Pollack & Courtin 1991): 97.3 K on 20
   levels. A documented departure; whether that share overlaps the
   RCE's methane heating is left to an issue, with #750.
5. **Stop at the RCE's resolution.** The passes stop when `T_s` moves
   under `max(TOLERANCE, ε_Ts)`, `ε_Ts` the secant's tolerance over
   `|dN/dT|` at its root (the surface's analogue of study 49's `ε_i`);
   the thermostat stops when `|T_s − 288 K| < max(TOLERANCE, ε_Ts)`.
   No new number.
6. **Grid: 20 levels** (G1, `Profile::CLIMATE`). The Earths (−0.04 to
   −0.10 K) and Titan (−0.05 K) meet #1310's 0.1 K against 160 levels;
   Mars's −0.15 K is a documented departure. #1310 closes with the
   measure in the system pull request.
7. **Runaway verdict on the skin column** (#1326, § 3).

Left to the code's plan, measured in its pull requests: study 81's
other cases, a planet with emissivity under 1 (the column's ground is
black while the balance scales its whole flux by the emissivity,
`science::balance` l. 316), tier 2's seed 7, and the 40 s pass of the
ozone Earth. The emissivity under 1 became study
[86](86-rce-grey-ground) (#1369): a grey ground in the free RCE.

## 12. PR 1 (`science`): decisions and measures (added 2026-12-13)

PR 1 (`science::radiation::rce_free`, branch `feat/rce-free-surface`)
ports § 9's probe as a new entry beside `solve_rce`. The user decided,
on reading its first version and the end-of-branch reviews:

- **The search's N is the ground's block budget**, the ground's net
  plus its block's air gains (eq. 4 taken literally), not
  `absorbed − OLR`. The two are equal only at full convergence:
  `absorbed − OLR` also sums every other level's leftover gain, up to the
  held tolerance each, so it grows with the levels. On Robinson &
  Catling's (2012, § 2.6) grey column it moved `T_s` by −0.07 to +0.34 K
  across 20 to 800 levels a decade, and found no root at 400.
- **Only the ground's block is pooled.** The other levels keep today's
  floor, `T = max(T_radiative, A(T_s))`. Pooling cut-off blocks bent
  Earth's mesosphere (9.2e-4 bar to the top), where the ground's
  adiabat has reached CO₂'s frost line, so `T/A` falls upward through a
  stable layer. Real detached regions, for the fit and for decision 3's
  verdict, are left to #1333 (PR 2), by § 2's rule (the adiabat
  continued from the level below). Decision 3's "block layout of § 9" is
  replaced by that.
- **Accepted departures from the probe.** The sensitivity is
  `s = A/T_s` (exact for a dry adiabat), not a ±0.5 K difference that had
  no source. The step cap is applied after the fit, which removed a stall
  on Earth. A bracket that closes under 1e-3 K with N unbalanced returns
  an error, not the last evaluation. The pooling margin is
  `RADIATIVE_MARGIN_K` (1e-6 K), not the probe's 1e-9.
- **Search calibrations**, from § 9's probe outputs:
  - **At most 40 evaluations.** The most a probe search took was 20, on
    #850 at 80 levels a decade; it ended on the bracket with
    N = −0.71 W/m². The others took 2 to 6 on the Earths, 2 to 3 on Mars,
    3 to 8 on Titan, and 5 to 11 on #850 at 20, 40 and 160 levels.
  - **The march step is capped at `STEP_CAP_K`** (15 K), not the probe's
    60 K. The largest march step measured was 7.4 K (#850 at 80 levels,
    439.23 to 431.84 K).
  - **Bracket width 1e-3 K.** The probe reached it once, in that #850
    search.

## 13. PR 2a (`science`): cut-off regions (added 2026-12-14)

The user split PR 2 (§ 7) in two on 2026-12-13: PR 2a, in `science`,
detects regions cut off from the ground (#1333) with no engine change;
PR 2b, in `system`, rebuilds the loop. PR 2a (branch
`feat/1333-detached-regions`) adds `FreeEquilibrium::detached`, read on
the equilibrium the search ends on, by § 2's rule: level `i + 1` belongs
to level `i`'s region when it is no warmer than the column's adiabat
continued from `T_i`, within `RADIATIVE_MARGIN_K`. The adiabat continued
from a level is the column's own step (`column::continued_adiabat`):
from a level of the ground's adiabat it lands on the next level to the
bit, on Earth, Mars, a CO₂-rich air, Titan and a saturated N₂ air.

The user decided, on reading the branch (2026-12-14):

- **Saturation of the continued parcel.** A parcel no warmer than the
  ground's adiabat keeps that adiabat's condensation; a warmer one has it
  decided afresh by the step's onsets, so it rises dry until it
  saturates. Deciding afresh everywhere missed the column's own adiabat
  by up to 0.011 K on Titan (levels 22 to 27, 62.5 to 59.8 K), where
  N₂'s frost curve sits 0.27 % over its liquid's at the triple point
  (the branch's probe).
- **The ground's region.** The levels linked upward from the top of the
  ground's block continue the ground's region; a region is cut off only
  above them.
- **Only a region the floor feeds counts.** A region above the ground's
  region is cut off only when one of its levels sits on the floor, the
  ground's adiabat `A(T_s)` within `RADIATIVE_MARGIN_K`: the floor
  `max(T_radiative, A)` then feeds it with heat convection cannot carry
  across the stable layer under it, study 82's defect. Measured on
  Earth's free equilibrium (main a10a9bdd, 20 levels a decade): every
  mesospheric level is 1 to 6 K warmer than the adiabat continued from
  the level under it, but the top level, over the grid's last, short
  step (1.027e-4 to 1e-4 bar), is 16.9 K colder (202.67 K against
  219.57 K), a run of two levels about 160 K over their floor (40.2 K).
  By § 2's bare rule Earth would be flagged; by this one it is not.
  #1333's other option (a region counted where its gains are not
  negligible against the tolerance) was not taken.
- **Detection only.** No cut-off region is refitted (eq. 5a). The fit
  stays with #1333, decided after PR 2b's census measures whether any
  planet whose ground convects holds a region the floor feeds; decision
  3's verdict (`Failed` when the ground does not convect and a cut-off
  region exists) lands in PR 2b.

## 14. PR 2b's first census: the free search on the Earths (added 2026-12-14)

PR 2b's loop (branch `feat/rce-sets-surface`, on main 9661b795, not
merged) ran the six planets of `the_upper_air_census` (release, 20
levels). Mars (216.965 K, 3 passes) and Titan (99.075 K, 3 passes)
settled; the three Earths did not: the free search of
`solve_rce_free` ended `NoSurfaceRoot` on the Earth without O₂ (pass 2)
and the Earth with its O₂ (pass 1), and the 3300 K Earth's thermostat
wandered by −0.40 to +0.22 K a pass (ε_Ts about 0.008 K) until capped.
No pass took over 3.1 s: the 40 s pass of § 10 did not recur. Each
failure left by the bracket's 1e-3 K width, `N` unbalanced by 1.5 to
11 W/m² against a 0.024 W/m² tolerance. Two causes, measured by
throwaway probes (never committed):

- **The held solve depends on its start.** The search starts each held
  solve from the last one's profile. From a nearby settled profile it
  stops in 0 to 3 steps on an `N` about 1.5 W/m² under the one a solve
  from the skin profile finds (the ozone Earth's pass 1): a false sign
  change. From one fixed start, `N(T_s)` is smooth (slope −3.0 W/m²/K)
  with a root at 288.129 K, found in 3 evaluations. This is § 10's
  start dependence of #850, now on Earth.
- **The held vapour's dew point.** Each pass sets its vapour once, at
  the last pass's surface (decision 2, K2), and the search then varies
  `T_s` under it. Below that vapour's dew point (288.7083 K on the
  Earth without O₂, located to 8e-8 K) the column takes its surface as
  saturated (`column.rs`, `saturated`, the case of a boiling surface,
  Kopparapu et al. 2013): every level saturated, no cold trap, 1.1 to
  5.5 times the water aloft, 15.4 W/m² less sent out. `N` jumps by 14
  to 15.5 W/m² at the same `T_s` on 20, 40, 80 and 160 levels, from
  either start: no root exists there. Before PR 2b the surface and its
  vapour moved together.

The Earth without O₂'s first pass also moved +4.85 K: at its skin
climate's 8.9e-3 bar of CO₂ the RCE keeps 14.2 W/m² more than the skin
column's balance at 288 K (0.39 W/m² on the ozone Earth, at 3.6e-4
bar); the albedo of `upper_light` accounts for 0.22 W/m².

With a fixed start, the ozone Earth's and the 3300 K Earth's loops end
`Oscillating` at pass 2: the thermostat's first step (the skin
thermostat retargeted on 288 − δ) moved the 3300 K Earth's CO₂ from
1.31e-5 to 4.7e-6 bar and its surface +1.43 K, then −1.79 K. The skin
column's sensitivity to CO₂ is not the RCE's.

**Decisions (the user's, 2026-12-14).**

1. **The vapour follows `T_s` inside the search**: each held solve
   radiates the vapour at the surface it tries, as the skin balance's
   `wet_balance` does. This amends decision 2: the vapour is no longer
   a feedback followed by passes; the albedo, the N₂ and CH₄
   condensation and the thermostat still are.
2. **One start per search**: every held solve of one search starts
   from the search's start profile (the last pass's, or the skin
   profile's), not from the last evaluation's. About 2 to 2.5 times the
   Λ steps of a first pass; no new number.
3. **A `science` pull request first**, with both, before PR 2b, which
   is then rebased on it. The thermostat's first step is measured again
   after it; a change to it is a later decision.

**The science pull request's probe (2026-12-14).** On branch
`fix/rce-free-vapour-start` (both decisions above), a search started
under the profile of its own equilibrium landed at 290.18 K on the
test's Earth, against 290.81 K from the skin profile: 0.63 K, about 60
times what it resolves. Tightening the held solve's stop (`TOLERANCE_SHARE`
of the outgoing flux) ten and a hundred times left 0.598 and 0.597 K: not
a loose stop. The cause is the water: a held solve keeps its start's
water, and the skin profile's cold trap (214.4 K at 0.230 bar, against
204.4 K at 0.103 bar settled) lets about 1.8 times the water into the
stratosphere, which raises `N` by 1.48 W/m² at 290.5 K. Restarting each
search from the last one's profile converges in two or three searches,
to 290.189 K (held stop as is) or 290.206 K (a hundred times tighter).
One `upper_shortwave` call costs 37.5 ms on that column (release, 20
levels), one held solve about 96 ms.

**Decisions (the user's, 2026-12-14, continued).**

4. **The start's water is kept.** The held solve and the search are not
   changed; the climate loop's passes, each started from the last
   one's profile, make the water consistent as the restarts above do.
   A search from the skin profile alone lands about 0.6 K warm on
   Earth: a documented limitation.
5. **The light absorbed and the heating keep a pass's lag** inside the
   search, as the albedo does: following them at each surface tried
   would cost about 40 % more per evaluation, and the loop's passes
   reach the same fixed point. To be checked on PR 2b's census.

## 15. PR 2b's census after the science fix (added 2026-12-14)

PR 2b rebased on main de258137 (#1347's fix, #1338), system engine 76,
the vapour following `T_s` inside each search. Mars (216.988 K, 3
passes) and Titan (99.075 K, 4 passes) settle; #850 ends
`Failed(Rce(NotConverged))` (a held solve reaches its cap before any
verdict). The three regulated Earths end `Oscillating` at pass 2: their
surfaces went 293.99 → 285.71 K (no O₂), 288.17 → 287.10 K (its O₂),
289.88 → 286.58 K (3300 K star). Two causes of about equal size:

- pass 1 starts from the skin profile and keeps its water (decision 4),
  landing 0.8 to 1.3 K warm; pass 2, from pass 1's profile, loses it;
- the skin thermostat's slope (1.3 to 2.5 K per `ln CO₂`) is not the
  RCE's (2.0 to 3.5 K, two RCEs at the CO₂ and at 1.25 times it, a
  throwaway probe): on the ozone Earth the skin step cut the CO₂ (×0.88)
  where the RCE from its own profile asks for more (×1.27). From that
  profile, the RCE's slope points to 4.5e-4, 1.0e-5 and 2.0e-3 bar,
  near main's settled 4.4e-4, 7.5e-6 and 1.6e-3 bar.

**Decisions (the user's, 2026-12-14).**

6. **Pass 1 makes the water consistent only**: on the thermostat's path
   the CO₂ first moves after pass 2, by the skin thermostat retargeted
   on 288 − δ (δ read on pass 2), then by the secant.
7. **The oscillation guard waits for the secant's two points** before
   judging the thermostat's moves.
8. **#850's census case** asserts a failed loop keeping its skin
   climate; `Failed(Detached)` applies only to an equilibrium found.

## 16. The thermostat inside each pass (added 2026-12-14)

Decisions 6 and 7 settled the Earth without O₂ (8 passes, on the cap's
own pass) and the 3300 K Earth (7 passes), not the ozone Earth
(`Oscillating` at pass 6). Throwaway probes on the three regulated
Earths (release, PR 2b's branch):

- **The drift at a held CO₂ is a transient.** At main's settled CO₂ the
  surface stops moving after 3 to 5 passes (the start's water dying
  out), 0.07 to 0.14 K under 288 K. The secant across passes mixed the
  CO₂'s effect with that transient, restarted at each CO₂ step.
- **A bracketed search inside each pass** (the pass's albedo, heating
  and start profile held; each evaluation one free RCE; Illinois in
  `ln CO₂` over the whole range to `THERMOSTAT_TOLERANCE`) settles the
  three Earths in 4 or 5 passes, `T_s(CO₂)` monotonic in every pass,
  but at 14 to 30 RCEs a pass: 18 to 50 s an Earth, against 0.5 to 0.8
  s for main's loop. Its tolerance, about 0.003 K of `T_s`, is finer
  than the RCE resolves (about 0.01 K).
- **Seeded and stopped at the RCE's resolution** (the first two points
  the current CO₂ and the skin thermostat retargeted on 288 − δ; a
  secant extension within the range; Illinois once bracketed; stop at
  `|T_s − 288| < max(TOLERANCE, ε_Ts)`, decision 5's rule): 1 to 4 RCEs
  a pass; the Earth without O₂ in 4 passes (2.0 s), its O₂ in 4 (1.9
  s), the 3300 K star in 4 (1.0 s), at 1.649e-3, 4.504e-4 and
  7.926e-6 bar (main's 1.555e-3, 4.367e-4, 7.53e-6: the RCE sits 0.07
  to 0.14 K under 288 K at main's CO₂). The whole census: 18.4 s
  against main's 20.2 s.

**Decision 9 (the user's, 2026-12-14).** The thermostat is a bracketed
search inside each pass, as the CO₂ collapse is (decision 2's K3),
seeded and stopped as above; no new number. It replaces decisions 6
and 7 (the cross-pass secant, the skin first step after pass 2 and the
guard's wait); the oscillation guard keeps its rule on every path.

## 17. The floor's energy: the steps in `N` (added 2026-12-15)

PR 2b's study-81 cases (branch `feat/rce-sets-surface` 04f0bb5f,
80 levels a decade on the CO₂ plateaus) end `NoSurfaceRoot`, or settle
far from the skin climate, on steps in the ground's budget `N(T_s)`:
12 to 28 W/m² within 0.005 K, with the same water and condensation on
both sides. The probes were throwaway and never committed (scratchpad
`probe-njump.diff`).

| Case | `T_s` (K) | Block top, below → above | `N` (W/m²) | Floored levels over the block, summed gain (W/m²) | `N` + that sum |
| --- | --- | --- | --- | --- | --- |
| CO₂ 2 bar | 275.4935 / 275.4984 | 1 → 29 | +2.62 → −9.82 | −12.78 (levels 7–13, 18–29) → 0 | −10.15 → −9.82 |
| Base (19.75 bar) | 276.9901 / 276.9938 | 37 → 0 | +3.10 → +31.04 | 0 → −28.50 (levels 19–37) | +3.10 → +2.53 |
| 2 bar at 0.38 g | 205.3299 / 205.3336 | 34 → 0 | +1.48 → +23.31 | 0 → −21.91 (levels 11–34) | +1.48 → +1.39 |
| Earth with its O₂, 160 levels | 287.5055 / 287.5064 | 89 → 90 | +0.048 → −0.165 | none | unchanged |

### The cause: the floor feeds a region the ground's block does not hold

At a held `T_s` the fit (`adjust`, `pav`) puts only the ground's block
on the adiabat. Every level above it keeps `solve_rce`'s floor,
`T = max(T_radiative, A)`. The stop (`off_ground_residual`) counts a
floored level only by a gain that would warm it, and `N`
(`ground_budget`) sums only the block's own levels. A run of floored
levels over a radiative layer is then cooled by radiation and fed by the
floor, and that heat is counted nowhere. When the block's top jumps over
the run, the run's deficit enters `N` at once. This is study 82's
defect (§ 2), now inside the free search.

In the three plateau cases, the two states at one surface are two
layouts:

- **A**: the ground convects up through the run;
- **B**: a radiative layer sits over the ground, warmer than the ground's
  adiabat by up to 1.8 K (2 bar), 7.2 K (0.38 g) or 27.1 K (base), and a
  floored run sits above it.

In layout B the run is cut off from the ground: the level above the
ground's block is warmer than the adiabat continued from it. Since
study 83 § 13, `detached` flags this state. The sum `N` + the floored
gains is `F_abs − OLR` less the radiative levels' leftover gains (0.03
to 0.17 W/m²), so the steps are the floor's energy.

On Earth at 160 levels, no level over the block is floored. The step is
the held solve's resolution: it stops after 6 or 7 Λ steps, and its
radiative levels over the tropopause differ by 0.2 to 0.4 K between the
two ends. The upper troposphere's gains differ with them by 0.007 to
0.017 W/m² a level. `N` steps by 0.21 W/m² against a tolerance of
0.024 W/m², while the levels over the block hold −1.10 and −0.82 W/m²
of leftover gain.

### The literature

- **Manabe & Strickler (1964)**, § 2b, p. 363: in equilibrium, a
  convective layer touching the ground satisfies eq. (4) (the ground
  "gives away as much heat as it receives"). A convective layer not
  touching it satisfies eq. (5a), "because in this case there is no
  convective heat exchange with the earth's surface". A non-convective
  layer satisfies eq. (5b). The layers are "scanned repeatedly until
  these conditions are satisfied". Requirement 1 (the top's balance)
  and requirement 2 (the ground's balance) frame them, and § 1 (p. 362)
  says the surface temperature is "essentially determined" by the top's
  balance, the critical lapse rate and no heat storage at the ground.
  Their scheme has no floor: a level is warmed to the adiabat only by
  the energy of its own convective layer.
- **Akmaev (1991)**, as `climlab` implements it
  (`climlab/convection/akmaev_adjustment.py`; the paper itself was not
  read). The adjustment is a weighted pool-adjacent-violators fit of the
  potential temperature `θ = T/Π`. `Π` is built level by level from the
  local critical lapse rate (eq. 14's recurrence), and the weights are
  the heat capacities times `Π`. Every neutral layer is pooled, merging
  downward while it is colder than the layer under it. The surface,
  when adjusted, is a level of the column with its own heat capacity
  ("this implicitly accounts for turbulent surface fluxes").
  `rce_free`'s `pav` is this algorithm on `T_v` for the ground's block
  only.
- **Malik et al. (2019)**, § 2.2, eqs. (17) to (21), p. 5: each
  contiguous convective region conserves its enthalpy, `Θ` set by its
  own integral. Appendix D (pp. 29–30): "global energy balance is not
  automatically achieved when using the vanilla convective adjustment
  scheme"; the model "deceptively converges ... but wrongly exhibits a
  TOA net flux lower than the BOA net flux". They correct it with a
  factor on the convective temperatures, with γ ≈ 10⁻² "found through
  tweaking". For a planet without internal heat the factor is
  `(F↓/F↑)^γ` at the top: the top's balance is imposed.
- **konrad** (Kluft et al. 2019, read for `docs/science` in the
  MPG.PuRe copy, its source 55; Dacie et al. 2019, not reached; read
  here in its code, `konrad/convection.py`, `HardAdjustment`).
  The convective profile is the adiabat from `T_s` up to `contop`, the
  highest level where the adiabat is warmer than the radiative
  temperature. Every level under `contop` is set on the adiabat, warmer
  radiative levels included. The surface temperature is found so that
  the column's enthalpy change plus the surface's (`eff_Cp_s · ΔT_s`)
  is zero. "With a fixed surface temperature ... energy is not
  conserved": the held solve's floor is that case. konrad has one
  convective region, from the ground; it has no cut-off regions.
- Not reached: Manabe & Wetherald (1967) beyond what `docs/science` already
  reads (requirement 4, p. 242), Ramanathan & Coakley (1978), and
  Kasting's convective adjustment. Nothing is said of them here.

### Variants

| Variant | Source | Code | Number added |
| --- | --- | --- | --- |
| (a) The ground's block reaches the highest floored level | konrad's `contop` | `Held::ground_top`, `rce_free.rs` ~216 | None |
| (b) The floored levels' gains enter `N` | MS64 requirement 1; Malik et al. App. D | `Held::settle`, the `ground_w_m2` sum, ~281–286 | None |
| (c) Every convective region conserves its energy; the floor is removed | MS64 eqs. (4), (5a), (5b) and § 2b procedure 3; Akmaev 1991; Malik et al. eqs. (17)–(21) | `adjust` ~223, `virtual_k`/`sensitivity` ~201–213, `off_ground_residual` ~332, `detached` ~391 | None |

- **(a)** removes the three plateau steps by choosing layout A
  everywhere. It also forces every stable layer under a floored level
  onto the ground's adiabat. A #850-like column, with a deep radiative
  layer under a convective region (Selsis et al. 2023; Nicholls et al.
  2024), would then never be found, and decision 3 would never fire.
  Whether Mars, Titan or the Earths hold a floored level high in their
  columns is not measured. Not recommended when written; chosen on
  2026-12-15 once (c) failed to converge (below): the Earths and Mars
  move under 0.003 K, Titan by −1.8 K, and #850's stable layer is the
  limit, left to #1365.
- **(b)** keeps layout B but bills its run to the ground: `N` becomes
  `F_abs − OLR` less the radiative leftovers only. This is § 1's
  description of today's loop at convergence. Measured on the dumps
  above, the steps fall from 12.44, 27.94 and 21.83 W/m² to 0.34, 0.57
  and 0.08 W/m², still 10 to 85 times the search's tolerance. The two
  layouts' outgoing fluxes differ (B's radiative layer is warmer). It
  is energy-conserving over the column but not region by region (eq. 5a
  fails). Three lines.
- **(c)** is Manabe & Strickler's scheme as Akmaev solves it, the option
  B that #850 meant. Every block of the fit is set on its own adiabat,
  and no level is floored on the ground's. The fit reads a local
  potential temperature, `Π₀ = 1`, `Π_{i+1} = Π_i · C_i(T_i)/T_i` (`C_i`
  the column's adiabat continued from level `i`, `continued_adiabat`).
  Level `i+1` then pools with level `i` exactly when § 2's lapse-rate
  rule links them, and the virtual temperature of § 9 is its dry case
  (`Π = A/T_s`). Earth's mesosphere is not pooled, since each level is
  warmer than the adiabat continued from the one under it: § 12's
  objection does not apply.
  - The stop asks every block above the ground's to balance (eq. 5a),
    and `F_abs − OLR = N + Σ` of the blocks' gains, each under the
    tolerance.
  - Layout B either cools until it merges with the ground (most likely
    on 2 bar, whose radiative layer is 1.8 K warm at most), or it
    survives as a cut-off region whose gains sum to zero. In that case,
    two genuine equilibria remain at one surface (as § 10 found on
    #850). The step between them is then physical, and decision 3's
    verdict reads it (decision 3 is superseded since (a) was chosen,
    below).
  - Earth's top two levels, over the grid's last, short step (18.1 K
    colder than the adiabat continued), would be pooled, and `detached`
    would need redefining: there is no floor left to test.

None of the three removes the step on fine grids, which is the held
solve's resolution, not the floor. That needs its own fix (issue drafted
alongside): the search accepts a bracket closed on a step no larger than
what the held solve leaves unplaced. By conservation, that is the
leftover gain of the levels over the block, `F_abs − OLR − N`, at
either end, a definition. Alternatively, it tightens the held stop at
the bracket's ends, which would be a calibration.

### Measured (2026-12-15)

Throwaway probes on PR 2b's branch (04f0bb5f), release, never
committed (scratchpad `probe-all-applied.diff`).

**Both layouts are fixed points of the held solve.** Each end of each
step was restarted from its own converged profile and from the other
end's:

- From the other end's profile, a held solve stays in that end's layout
  at the other surface temperature: CO₂ 2 bar, `N` −9.67 against +2.63
  W/m²; base, +31.05 against +2.85; 0.38 g, +23.31 against +1.69.
- Four times the steps do not move either layout.

`N(T_s)` is therefore not a function: the start chooses the layout.

Earth at 160 levels is a different case. Restarted from either end, both
land on block top 94, with `N` at −2.50 and −2.64 W/m²: the start's water
of § 14 plus 0.13 W/m² of path. There is no second layout there.

**The 5772 K steps have the same cause.** On the branch as it is, the
two cases' steps sit at 379.907 K (16.7 bar of CO₂: +13.98 → −19.88
W/m², with floored runs −34.96 W/m² on the high side) and at 311.252 K
(5 bar: +15.49 → −4.15 W/m², floored runs −19.89 W/m²). With the floored
gains counted, `N` differs by 0.25 W/m² across each step. The earlier
log's 339.3 and 325.3 K came from an older version of the branch.

**The variants** (`PROBE_VARIANT`). The census is tier 2's seed 7 plus
the oracle's seeds 1 to 16: 805 loops and 668 bodies.

| | Study 81's 13 cases | Census loop ends (Settled / Failed(Detached) / Rce failures / Oscillating / Capped) | Bodies moved by more than 1 K | Upper-air census |
| --- | --- | --- | --- | --- |
| Branch | 1 settles (2 bar at 0.38 g, at 293.2 K, +92 K) | 504 / 15 / 13 / 4 / 3 | | Earths 287.99–288.00 K, Mars 216.988 K, Titan 99.075 K, #850 not converged |
| (a) | 10 settle, 36 to 120 K over the skin; 2 not converged; 1 `Light` | 513 / 0 / 14 / 4 / 8 | 12 (up to +128 K) | Titan 97.25 K, #850 settles at 445.7 K |
| (b) | 4 settle, 0.8 to 19.7 K colder than (a), on layout B; 8 `Detached`; 1 not converged | 505 / 16 / 12 / 3 / 3 | 2 | Titan 96.06 K |
| (c) | 5 settle, within 0.15 K of (a); 8 held solves not converged | 491 / 16 / 23 / 6 / 3 | 7 | Earths and Mars within 0.003 K; Titan 97.42 K, then a step at its 1.8e-4 W/m² tolerance |

The +128 K of (a) is super-earth-8's planet 2: its air held CO₂ above its saturation at the surface, which the loop kept as a gas (Wiki study [85](85-co2-above-saturation-at-the-surface), #1368, fixed before PR 2b).

In every variant the Earths and Mars move under 0.003 K. Titan moves
from −1.7 to −3.0 K: the floor feeds Titan's column today.

**What (c) does.**

- *Layout B merges, or survives as a near-neutral cut-off region.* On 2
  and 5 bar and on 2 bar at 0.38 g, the ground's block reaches levels 30
  to 35. On 10 bar and at 2.5 g, a cut-off block (levels 2 to 32–34)
  survives, 0.24 to 0.69 K warmer in θ than the ground, its gains summing
  to under 0.01 W/m². In every case `T_s` is within 0.15 K of (a)'s.
- *Its prototype does not always converge.* A held solve fails in two
  ways:
  - a radiative level next to a block flips in and out of it, so the
    residual swings between 2 and 26 W/m² for 60 steps (base, 20 bar,
    0.38 g, 50 bar, #850);
  - the top level (λ about 0.015 W/m²/K) creeps, with a residual near
    0.06 to 0.1 W/m².

  These are the region flips study 83 § 2 foresaw. "The flip rule"
  below tries Mollière et al.'s limit on them.
- *Cost.* A held solve takes 56.3 ms against 45.7 ms (+23 %; +8 % a
  step, +14 % steps) over the census, whose total grows from 365 to
  420 s.
- *Earth's top two levels* are stable on this branch's grid in most
  roots. Where they pool (levels 77–78 or 78–79), the pair is nearly
  isothermal, with gains summing to −0.001 to +0.014 W/m². A block at the
  column's top (the last three or four levels, `Π` tiny) is found in 620
  of 1745 census roots, and in every plateau root, with gains summing to
  about 0.

**`detached` under (c) (proposed, a definition).** A block of two levels
or more above the ground's block that does not reach the column's top
level. A block at the top is the grid's last step's overturning, not a
region cut off by a stable layer below it. Decision 3 would read it
only where the ground does not convect (superseded with (a), below). On the census, 45 roots hold such an
inner block, 22 of them with a radiative ground.

### The flip rule (added 2026-12-15)

**Mollière et al. (2015)**, read on arXiv:1509.07523, Appendix C,
"Treatment of convection", p. 29:

- Convection is switched on once the radiative structure has converged.
- Each layer is tested with the Schwarzschild criterion (eq. C39). A
  convective layer is set on the adiabat from the layer above it (eq. C41).
- "As in Marley et al. (1996); Burrows et al. (1997) we only allow a
  limited number atmospheric layers to be changed to convective energy
  transport every iteration. This is done to allow the atmospheric
  structure to adapt to the introduction of convective layers. In Marley
  et al. (1996); Burrows et al. (1997) only 1 layer per iteration is
  allowed to change. We allowed for the change of 2 layers per
  iteration, because sometimes a layer on the brink to being
  convectively unstable will switch back and forth between being
  radiative or convective, preventing the overall convergence."

In § 4.3.1 (pp. 11–12), layers high in hot atmospheres (10⁻² to 10⁻⁶ bar)
still switch back and forth, "which cannot be resolved by the binary
Schwarzschild criterion". The authors rerun those models with convection
forbidden in that pressure range, flag them, and plan mixing-length
theory.

What the rule is, and is not:

- It caps the number of layers that turn convective in one iteration
  (2; 1 in Marley et al. 1996 and Burrows et al. 1997, as Mollière et al.
  cite them).
- The text names no cap on layers turning back to radiative.
- The order is not stated; their scan runs from the top down.
- It is a rate limit, not a cure: the authors say a layer on the brink
  still flips, and they raised the cap from 1 to 2 so that such a layer
  does not hold up the others.
- Their remaining flips were not solved: the pressure band where
  convection is forbidden is a choice for hot Jupiters and has no
  equivalent here (using it would be a calibration).

Ported as it stands, the cap is 2 levels joining a block per Λ step,
taken from the top down. Its source is Mollière et al. (2015, App. C), so
it adds no calibration.

The second rule tested is a definition with no number: the Anderson
mixing restarts when the block layout changes, because it otherwise mixes
steps taken under different layouts. The code already restarts it when
the residual grows (`RESTART_GROWTH`).

#### Measured on study 81's 13 cases (2026-12-15)

The first held solve of each case, from the skin start (60 steps):

| Rule | Held solves failing | How they fail |
| --- | --- | --- |
| (c) alone | 8 of 13 | 18 to 30 levels join and leave a block between steps; residual 0.06 to 26 W/m² |
| Cap 2 (Mollière et al.) | 13 of 13 | a two-step cycle of 3 to 4 levels, residual 0.01 to 0.17 W/m² (50 bar: 4.2) |
| Cap 1 (Marley et al., Burrows et al.) | 13 of 13 | a clean two-step cycle: the column's top three levels (106–108 at 1.13e-4 to 1.0e-4 bar on the base case) pool, then split; residual 0.02 to 0.47 W/m² (50 bar and 50 bar at 2.5 g: 6.8 to 12.7, still mass flips) |
| Mixing restarted on a layout change | 8 of 13 | as (c) alone; 2 bar, 5 bar and 2.5 g settle within 0.1 K of (c) |
| Cap 2 and restart | 13 of 13 | as cap 2 (50 bar: 6.0, 5 bar at 5772 K: 2.2 W/m²) |

The cap does what Mollière et al. say: it stops the mass flips and
leaves the levels "on the brink", which flip for ever. Here the brink is
mostly the column's top: its last three levels pool when radiative (the
top level cools, `θ` drops under the level below) and split once pooled
(the top level's own gain is positive inside the block, so the next step
warms it out).

#### Why the binary criterion has no fixed point there

A pooled block where the top level's own radiative gain is positive
needs a convective flux carrying heat downward into it, which convection
does not do: MS64's convective layer (eq. 5a) only redistributes heat
upward. The radiative state is superadiabatic. Neither state is a fixed
point: the radiative-convective boundary sits between two levels.
Robinson & Catling (2012, p. 4 and pp. 16–17) state the condition the
boundary must meet: temperature and upwelling flux continuous across
it, which they solve for as a continuous optical depth `τ_rc`. They note
that the numerical convective adjustment reaches it by shifting the
boundary "in numerical iterations until the temperature and upwelling
flux are continuous (Manabe & Strickler 1964; Manabe & Wetherald 1967)".
On a grid of levels the boundary can only move by whole levels, so a
hard adjustment cycles between the two levels around it. Mollière et
al. (§ 4.3.1) name the same thing: the flips "cannot be resolved by the
binary Schwarzschild criterion".

#### A lock on returning pairs (a proposal, not a source)

The nearest rule that stops a brink cycle without a number: a pair of
adjacent levels that was pooled, split and pools again stays pooled for
the rest of the held solve (`PROBE_LOCK`). It keeps the hard
adjustment's lapse-rate bound (MS64, requirement 2: the lapse rate never
exceeds the critical one) at the cost of the flux sign at that one
interface, an error of one level's spacing in the boundary's place. It
is my definition, not Mollière et al.'s; "once" is the smallest return
that a cycle needs, not a tuned count.

| Rule | Study 81: settled | Failing held solves | Mode |
| --- | --- | --- | --- |
| Lock alone | 5 (2, 5, 10 bar, 2.5 g, 5 bar at 5772 K) | 6 cases | layout frozen, residual stagnates (0.01 to 1.2 W/m²; 50 bar: 12) |
| Cap 2 and lock | 7 (adds 5772 K and 2 bar at 0.38 g) | 6 cases (base, 20 bar, 50 bar, 0.38 g, 4500 K, 50 bar at 2.5 g) | as the lock alone |

Every settled case is within 0.23 K of (a). With the layout frozen, the
failures stagnate instead of cycling: the lock can freeze a transient
layout (a one-level ground block under a pooled region, base and 20
bar), whose Λ steps then do not null the residual.

#### The censuses (2026-12-15)

Census: tier 2's seed 7 plus the oracle's seeds 1 to 16, 805 loops, 668
bodies. Ends: Settled / Failed(Detached) / Rce failures (not converged +
no surface root) / Oscillating / Capped.

| Rule | Loop ends | Bodies moved by more than 1 K against the branch | Held solve |
| --- | --- | --- | --- |
| Branch | 504 / 15 / 13 / 4 / 3 | | 46 ms, 5.2 steps |
| (a) | 513 / 0 / 14 / 4 / 8 | 12 (up to +128 K) | |
| (c) | 491 / 16 / 23 / 6 / 3 | 7 | 56 ms, 5.9 steps |
| (c), cap 2 | 458 / 14 / 50 / 15 / 2 | 19, every one a failed or oscillating end | 56 ms, 6.3 steps |
| (c), cap 2 and lock | not measured: the run was stopped at 496 loops | | 34 ms, 4.7 steps on the part run |

Upper-air census: the Earths and Mars stay within 0.01 K under every
rule (Mars 216.985 to 216.987 K). Titan settles at 99.075 K on the branch
and 97.252 K under (a); under (c) it ends `NoSurfaceRoot`, under cap 2
`NotConverged` (0.023 W/m²), under cap 2 and lock `NoSurfaceRoot`.
#850 does not converge under any (c) rule (9.3 to 43.9 W/m²).

### Decisions (the user's, 2026-12-15)

1. **Variant (a) is chosen**: the ground's block reaches the highest
   level at or under the ground's adiabat, konrad's `contop` (Kluft et
   al. 2019; `konrad/convection.py`, `HardAdjustment`). Every level up
   to it is set on the adiabat, a warmer radiative level under it too;
   every level above it is radiative and balances alone (eq. 5b). No
   level is floored over a radiative layer, so no heat is counted
   nowhere. Shipped in `rce_free` (`floored_top`), Refs #850, #757.
2. **Variant (c) was tried and dropped**: pooling every block on its own
   adiabat without a floor (Akmaev 1991; Malik et al. 2019) agreed with
   (a) within 0.15 to 0.23 K wherever it converged, but its held solve
   does not converge on a level grid. Mollière et al.'s (2015, App. C)
   limit of two layers an iteration, one in Marley et al. (1996) and
   Burrows et al. (1997), turns the mass flips into brink cycles and
   fails more solves (census: 458 settled loops against 491 without
   it, 504 on the branch); the lock on returning pairs, a proposal,
   settled 7 of study 81's 13 cases and froze bad layouts on the others.
   Both rules are dropped.
3. **Titan's drop of 1.7 to 3 K is accepted** as a correction: the floor
   fed Titan's column (99.075 K on the branch, 97.252 K under (a)).
4. **`detached`**: defined for (c) as a block of two levels or more above
   the ground's block that does not reach the column's top level. Under
   (a) no level above the ground's block sits on its floor, so
   `FreeEquilibrium::detached` is always false: the field stays for the
   climate's loop (PR 2b), which reads it, and the detector is deleted
   (its `continued` call could fail a root already found). The
   continued adiabat (`column::continued_adiabat`) stays, for #1365.
5. **Decision 3 is superseded** (the user's, accepted with (a)): a
   radiative ground under a cut-off region ended the loop `Failed`
   (#850); under konrad's rule no region is cut off, so it cannot fire
   until #1365 places the boundary between levels.
6. **The limit, kept**: (a) erases #850's stable layer, setting it on the
   adiabat with the convective region above it (#850 settles at 445.7 K
   on the upper-air census). The boundary placed between two levels,
   where temperature and upwelling flux are continuous (Robinson &
   Catling 2012, p. 4, eqs. 27 and 28), which would keep it: #1365.
7. **The search's acceptance of a bracket closed on a step within the
   held solve's resolution**: #1353.

### Sources (added)

- konrad (Kluft et al. 2019; Dacie et al. 2019), `konrad/convection.py`,
  `HardAdjustment.convective_profile` and its energy closure, read at
  <https://github.com/atmtools/konrad>.

- Mollière, P., van Boekel, R., Dullemond, C., Henning, Th., &
  Mordasini, C. (2015). Model atmospheres of irradiated exoplanets: the
  influence of stellar parameters, metallicity, and the C/O ratio.
  *The Astrophysical Journal*, 813, 47. doi:10.1088/0004-637X/813/1/47
  (arXiv:1509.07523, read: § 4.3.1 pp. 11–12, Appendix C p. 29).
- Robinson, T. D., & Catling, D. C. (2012). An analytic
  radiative-convective model for planetary atmospheres. *The
  Astrophysical Journal*, 757, 104. doi:10.1088/0004-637X/757/1/104
  (arXiv:1209.1833, read: p. 4, pp. 16–17, pp. 21–22).
- Marley et al. (1996) and Burrows et al. (1997), cited by Mollière et
  al. for one layer an iteration (not reached).

- Akmaev, R. A. (1991). A direct algorithm for convective adjustment of
  the vertical temperature profile for an arbitrary critical lapse rate.
  *Monthly Weather Review*, 119, 2499–2504.
  doi:10.1175/1520-0493(1991)119<2499:ADAFCA>2.0.CO;2 (read through
  climlab's implementation, `climlab/convection/akmaev_adjustment.py`).
- Kluft, L., Dacie, S., Buehler, S. A., Schmidt, H., & Stevens, B.
  (2019). Re-examining the first climate models: climate sensitivity of
  a modern radiative–convective equilibrium model. *Journal of
  Climate*, 32, 8111–8125. doi:10.1175/JCLI-D-18-0774.1 (read for
  `docs/science`, MPG.PuRe item 3012704, its source 55; konrad's
  `convection.py` read here).
- Dacie, S., et al. (2019). A 1D RCE study of factors affecting the
  tropical tropopause layer and surface climate. *Journal of Climate*,
  32, 6769–6782. doi:10.1175/JCLI-D-18-0778.1 (not reached).
- Malik, M., et al. (2019), § 2.2 and Appendix D (arXiv:1903.06794,
  read).
- Manabe & Strickler (1964), § 1 p. 362 and § 2b p. 363 (GFDL scan,
  read by optical character recognition).

### Shipped and confirmed (2026-12-16)

`rce_free`'s `floored_top` (fix/rce-free-energy, on main b1fd6b97).
Applied to PR 2b's branch (04f0bb5f), it reproduces the probe's (a) to
the printed digit: study 81's 13 cases (10 settle, 36 to 120 K over
the skin; 50 bar and 50 bar at 2.5 g not converged; 4500 K `Light`),
and the upper-air census (the Earths 287.990 to 288.000 K and Mars
216.988 K unchanged, Titan 97.252 K, #850 settles at 445.725 K). On
the tests' grey column and Earth nothing moves (290.885 K and
290.814 K). A deep grey column whose light warms its lowest air,
held at 365.586 K, conserves energy under the rule (`absorbed − OLR`
−23.838 W/m², `N` −23.842 W/m²); under the floor its block was the
ground alone and 41.65 W/m² were counted nowhere (−27.30 against
+14.35 W/m²).

A held solve no longer stops before its ground's block is on the
adiabat: a start whose top level sits on the adiabat over warmer levels
gave `floored_top` = the top, no level above to test, and a stop at the
first step. The skin's start cannot do it (its levels are
`max(A, skin)`, and `skin_profile` is refused unless the top is over
the adiabat); a `previous` profile with a level warmer than its
adiabat under one on it could, and none was seen in the runs.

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
  worlds. arXiv:2412.11987 (§ 2.3, eqs. 2 to 17; read in full).
- Nicholls, H., et al. (2025). AGNI: A radiative-convective model for
  lava planet atmospheres. *Journal of Open Source Software*, 10(109),
  7726. doi:10.21105/joss.07726.
- Robinson, T. D., & Catling, D. C. (2012). An analytic
  radiative-convective model for planetary atmospheres. *The
  Astrophysical Journal*, 757, 104. doi:10.1088/0004-637X/757/1/104
  (§§ 2.1 to 2.6, 3.1; read).
- Kopparapu, R. K., et al. (2013). Habitable zones around
  main-sequence stars: new estimates. *The Astrophysical Journal*, 765,
  131. doi:10.1088/0004-637X/765/2/131 (§§ 2, 3.1; as cited by the
  column).
- Akmaev, R. A. (1991). A direct algorithm for convective adjustment of
  the vertical temperature profile for an arbitrary critical lapse rate.
  *Monthly Weather Review*, 119, 2499–2504 (§ 17; algorithm read in
  climlab).
- Kluft, L., Dacie, S., Buehler, S. A., Schmidt, H., & Stevens, B.
  (2019). Re-examining the first climate models. *Journal of Climate*,
  32, 8111–8125. doi:10.1175/JCLI-D-18-0774.1 (§ 17; konrad's code read).
- Studies 46 (§§ 2, 3, 6), 49 (§ 6, decisions), 81 (§§ 4 to 7) and 82.
