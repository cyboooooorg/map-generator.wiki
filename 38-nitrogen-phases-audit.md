# Study: nitrogen's phases near its triple point, audit for #703's block

> Written 2026-11-26, on the user's request, before the first pull
> request of study 36 (issue #703, branch `feat/climate-longwave-gases`,
> commits `8bbe27ec` and `e59e6a92`) goes on. With the N₂–N₂ pairs in
> the column, the tier-3 test
> `the_fixed_point_converges_until_the_nitrogen_frost_melts` finds three
> converged climates at one light on a cold body with 0.05 to 0.16 bar
> of N₂: frost (59.3 K), melting frost (62.7 K) and liquid nitrogen
> (64.4 K), with two jumps, each between neighbours of the sweep 0.26 %
> of light apart (a finer scan put each within 0.013 %), where it found one
> before the pairs. The question: is that tristability physically
> expected? The reader's article is `docs/science/nitrogen-phases.md`
> (*Can a nitrogen world be frozen or melted under the same light?*,
> branch `docs/science-nitrogen-phases`), with a pointer in
> `docs/science/planet-atmospheres.md` ("Phase changes and
> convergence").

## Purpose and method

Four questions, from the request:

1. **Is multiple equilibrium or hysteresis expected** for an N₂ body
   near N₂'s triple point (63.14 K and 0.1253 bar, as the code takes
   it from Angus et al. 1979; 63.151 K in Span et al. 2000)? Early Titan without methane,
   Triton and Pluto, volatile transport, the pressure-albedo-greenhouse
   feedback.
2. **Are the model's ingredients right there:** N₂ frost albedo and
   emissivity (α/β), liquid N₂'s albedo, the N₂–N₂ absorption at 60 K,
   the vapour pressure?
3. **Is the middle state (melting frost) physics or an artefact?**
4. **What to do:** accept the tristability and a test allowing one jump
   per phase boundary, fix a law, or record a departure.

Method: the literature first (abstracts through OpenAlex and Crossref,
full text where open: Charnay et al. 2014 and Watanabe et al. 2026 on
arXiv); then three probes on the branch at `e59e6a92` in a scratch
worktree (not committed): the model's own energy balance `F*(T)` from
56 to 67 K; `settle` from five starts at two tolerances; the warm start
at three tolerances with the albedo and emissivity it derives at its
end. Last, a line-by-line sum over HITRAN's N₂–N₂ file through the
model's profile and through N₂'s saturation curve (pure Python, scratch).

## Diagnosis

The body of the test: the reference Titan's inputs with 0.5 bar of N₂,
no methane, its water ice under the frost (water 6.05e22 kg, gravity
1.389 m/s²). The frost is N₂ above `FROST_LAYER`, so it covers the
whole disc at albedo 0.75 and emissivity 0.80; above the triple point
it is gone and the ground shows (water ice, 0.6); over the last 1 K
under the point (`PHASE_BAND`, a numerical smoothing) its cover falls
linearly from 1 to 0. The air is in vapour equilibrium with the ground.

The fixed point (`settle`) moves the albedo and the emissivity together
towards those derived at its temperature and stops when the
temperature and the push, `T_eq ε^-¼` derived less used, are under
`ALBEDO_TOLERANCE_K` (0.1 K). Since #729 it keeps a bracket once the
push turns back and steps to its zero by the Illinois rule.

## Findings

### 1. Two stable states are expected; three are not

- **Charnay et al. 2014** (arXiv:1407.1791, read), a 3-D model of a
  pure-nitrogen Titan: "an albedo higher than 0.65 is required at 4 Ga
  to trigger nitrogen freezing at the surface, corresponding to a
  surface pressure below the triple point of N2 (i.e. 0.125 bar). With
  nitrogen ice on the surface, the albedo could rise to ∼0.7-0.8, as on
  Triton, stabilizing this frozen state. According to our model, an
  albedo of 0.8 is sufficient to maintain a frozen state even today."
  Table 2 at 4 Ga: surface albedo 0.6, 0.21 bar, 67.2 K; 0.7, 0.09 bar,
  61.7 K; 0.8, 0.03 bar, 56.5 K. They take liquid N₂ as "not
  radiatively active at visible wavelengths", so a sea shows its
  ground, and every surface's emissivity as 1.
- **Lorenz, McKay & Lunine 1997** (abstract read): methane depletion
  "may have allowed Titan's atmosphere to cool so that nitrogen, its
  main constituent, condenses onto the surface, collapsing Titan into a
  Triton-like frozen state with a thin atmosphere".
- **Mars's CO₂**, the same mechanism: "two different stable steady
  states of climate modes under the present condition", with and
  without a permanent cap (Watanabe, Tajika & Kamada 2026,
  arXiv:2411.06871, read, citing Fanale & Salvail 1982, McKay et al.
  1991, Haberle et al. 1994, Nakamura & Tajika 2001, 2002).
- **Stability:** a steady state is stable where the light it needs
  rises with it and unstable where it falls (the slope-stability
  theorem of Cahalan & North 1979, abstract read).

The mechanism: melting darkens the body (frost 0.75 to ground 0.6) and
thickens its air (the pairs' greenhouse grows as the square of the
density), both warming; it raises the emissivity (0.80 to 1), cooling.
`(1 − A)/ε` goes from 0.31 (frost) to 0.40 (liquid over water ice,
derived): melting is a runaway once it starts. Over a ground as bright
as the frost the emissivity would win and the body would sit at the
triple point with part of its frost. No source found describes a third
stable state between frozen and melted.

### 2. The model's own balance is an S curve with two stable branches

`F*(T)`, the light (Earth fluxes; Titan's is 0.010919) at which the
derived albedo and emissivity at `T` balance the column:

| Branch | T | `F*` | transparent air | saturated air (estimate) |
| --- | --- | --- | --- | --- |
| Frost | 59.25 K | 0.0062168 | 0.0065935 | 0.0064743 |
| Frost, last point | 62.10 K | 0.0070411 | 0.0080282 | 0.0076876 |
| Melting band | 62.75 K | 0.0062031 | 0.0071309 | 0.0067757 |
| Liquid, first point | 63.15 K | 0.0059183 | 0.0068183 | 0.0064486 |
| Liquid | 64.35 K | 0.0062274 | 0.0074039 | 0.0068882 |
| Liquid | 66.85 K | 0.0068460 | 0.0087759 | 0.0078437 |

Frost and liquid overlap from 0.005918 to 0.007041 (19 % of light); the
melting band is the falling, unstable branch. Before the pairs
(transparent air) the overlap was 0.006818 to 0.008028 (18 %). The
pairs weaken the frost branch's slope (`d ln F*/dT` over the table's
chord from 59.25 to 62.10 K: 0.069 to 0.044 per K, derived; first
quoted here as 0.068 to 0.052, local slopes the table's points do not
show) and make no new branch.

### 3. The third state is the solver stopping on the unstable root

- From frost, three band points and liquid, at `ALBEDO_TOLERANCE_K` 0.1
  and 0.001 K, at 0.0062424 and 0.0062481: every solve ends at 59.33 to
  59.35 K or 64.40 to 64.43 K. The frost branch holds to 0.0069 and is
  gone at 0.00703; the liquid one holds to 0.00595 and is gone at
  0.00592.
- From the warm start at 0.0062424: 62.749 K under albedo 0.6720 and
  emissivity 0.9156 (push 0.098 K) at 0.1 K; 62.739 K under 0.6552 and
  0.9582 (push 0.0000 K) at 0.001 K. The Illinois steps find the zero
  of the push, and the stopping test does not ask whether the push
  restores a disturbed climate.
- The stored pair is not the derived one (0.6690 and 0.9197 at
  62.739 K): one residual fixes only `(1 − A)/ε` (0.360 for both
  pairs), so the "melting frost" spreads its emissivity from 0.91 to
  1.00 at one temperature.

The two jumps (0.26 % of light between the sweep's neighbours, within
0.013 % on the finer scan) are where the warm start's path changes its
landing; the one jump before the pairs was the warm start landing on
the liquid branch just above its first point.

### 4. The ingredients near 60 K

| Ingredient | Model | Sources | Verdict |
| --- | --- | --- | --- |
| N₂ vapour pressure | Fray & Schmitt β fit pinned to NIST's triple point; Span et al. above | raw `N2-2` 0.0534 bar at 59.3 K, 0.0551 pinned (derived); model 0.0544 at 59.25 K | right |
| Ice phase | β-N₂ above 35.61 K | Scott 1976 via Tegler et al. 2019 | right |
| N₂ ice emissivity | 0.80 | β-N₂ 0.85 at 1 cm, 0.40 at 1 mm (Stansberry et al. 1996) | sourced, grain size unknown at 60 K |
| N₂ frost albedo | 0.75, calibration on Triton's 38 K | "∼0.7-0.8, as on Triton" (Charnay et al.) | not measured near the triple point |
| Liquid N₂ albedo | the ground's | Charnay et al.: not radiatively active in the visible | matches |
| Liquid N₂ emissivity | 1 | Charnay et al. take 1; nothing measured found | assumption |
| N₂–N₂ pairs | HITRAN, 70 K block below 70 K | HITRAN main set 70-200 K (Chistikov et al. 2019); Borysow & Frommhold 1986 50-300 K | right for its profile, a little weak at 60 K |
| Air temperature | dry adiabat to the skin | a saturated air follows its saturation curve (as the column does for CO₂ and water) | missing law |

HITRAN's N₂–N₂ at 70 K peaks at 2.741e-44 cm⁵ molecule⁻² at 53.3 cm⁻¹
(band integral 1.742e-42), at 80 K 2.200e-44 (1.471e-42): 18 % more per
10 K of cooling. Vertical peak optical depth on this body (derived):
0.77 (0.054 bar, 59.3 K), 3.3 (0.116 bar), 6.0 (0.158 bar). The
line-by-line sum through the model's dry adiabat gives 0.9424, 0.8607
and 0.8407 of `σ T⁴` against the model's 0.9432, 0.8705 and 0.8417.

### 5. The column lacks N₂'s condensation

A saturated N₂ air cools 4.6 K per e-fold of pressure along its
saturation curve (`R T² / L`, sublimation 6.7 to 7.0 kJ/mol) against
17.7 K on the dry adiabat (derived, 62 K; `R / c_p` with
29.12 J/(mol·K)). One scale height up the model's air is at 44.6 to 48.4 K where saturation keeps it at 55.3 to
59.5 K. Along the saturation curve the sum gives 0.9818, 0.9503 and
0.9290 of `σ T⁴`: a third to a half of the model's pairs' greenhouse.
With it the S curve keeps its shape, overlapping from 0.006449 to
0.007688 (19 %), about 9 % higher in light (table of finding 2).
Charnay et al. condense N₂ wherever the air falls under its saturation
temperature.

## Summary

| Item | Value or law | Tag | Source |
| --- | --- | --- | --- |
| Frozen and melted N₂ states at one light | expected | — | Charnay et al. 2014; Lorenz et al. 1997; Watanabe et al. 2026 (CO₂) |
| A stable partial frost cover in a one-temperature model | not expected over a ground darker than the frost | `Definition:` (stability of a balance) | Cahalan & North 1979 |
| Liquid N₂ shows its ground | kept | `Source:` | Charnay et al. 2014 |
| N₂ pseudo-adiabat (pure condensable) | `d T / d ln p = R T² / L` | `Source:` | Pierrehumbert 2010 §2.7, as `column.rs` applies it to CO₂ |
| Settle on stable roots and on the derived pair | solver rule | `Definition:` | this study |

## New calibrations

None. `FROST_ALBEDO` stays a calibration on Triton's 38 K (no albedo of
N₂ ice near its triple point found); `PHASE_BAND` stays a numerical
smoothing. Its width moves the top of the hysteresis by about 4 to 5 %
of light between 1 K and none (derived from the frost branch's slope:
4.4 % at the table's chord, 0.044 per K; 5.2 % at the 0.052 first
quoted).

## Contradictions found

- **The tier-3 test's comment** says the melting frost and the liquid
  "are both stable fixed points at one flux". The melting frost is not
  stable (finding 3).
- **`docs/science/planet-atmospheres.md`** says the 1 K band is "the
  narrowest over which the damped fixed point settles at the triple
  point" (the emissivity's loop gain `1.8 K / w`). That holds when the
  emissivity's negative feedback wins; over this body's darker ground
  the albedo wins, and the band holds the unstable branch (about
  `3.3 K / w` of radiative temperature against the falling cover,
  derived from the band's `(1 − A)/ε`).
- **The same page** calls the one jump before the pairs a bistability
  "the warm start picks": right, but the overlap is 18 % of light, not
  the 0.24 % of the jump.
- **The column's header** says it condenses water and CO₂; it does not
  condense N₂, though `condense` puts N₂ on the ground at the surface's
  saturation.

## Open questions for the user

1. **Accept the bistability, not the tristability.** *Recommendation:*
   keep the frozen and melted states as physics; do not let the test
   allow two jumps. Allow one jump per phase boundary, frost to liquid,
   once the solver stores stable states only (question 2).
2. **Make the solver reject an unstable root and settle on the derived
   pair** (`system`, numerics, no new number). *Recommendation:* yes,
   on PR 1's branch, since the pairs made the case reachable: at the
   end of `settle`, a root whose push grows with its radiative
   temperature is left for the side it pushes to; stop on the derived
   albedo and emissivity, not only on the push.
3. **Condense N₂ in the column** (a law in `science`, sourced).
   *Recommendation:* a follow-up issue and its own PR right after PR 1;
   it does not change the verdict (finding 5) and touches only bodies
   whose N₂ condenses at the ground. If the user prefers PR 1 to land
   with the corrected greenhouse, it goes in PR 1.
4. **Extend the N₂–N₂ pairs below 70 K** with Borysow & Frommhold 1986.
   *Recommendation:* an issue; read the paper first. The 70 K block is
   a few tens of per cent weak at 60 K, the opposite sign of finding 5.
5. **A hysteresis test** that follows each branch (each climate started
   from its neighbour's) up and down the light. *Recommendation:* yes,
   tier 3, its folds checked against the model's own `F*(T)` (0.007041
   and 0.005918 today), not against the warm start's landing.
6. **A partial N₂ cover held by cold traps** (polar seas, Charnay et
   al.) needs latitudes the climate does not have. *Recommendation:* a
   departure noted on the page; no action.

## Decisions (user, 2026-11-26)

The user took every recommendation:

1. **Bistability accepted, tristability not** (question 1): the frozen
   and melted N₂ states are physics; the melting frost is an unstable
   balance, never a stored climate.
2. **The solver fix goes in study 36's PR 1** (question 2, issue #703):
   `settle` rejects an unstable root and converges on the derived albedo
   and emissivity, no new number; a tier-3 hysteresis test follows each
   branch up and down the light (question 5); the sweep's test keeps one
   jump, frost to liquid.
3. **N₂ condensation in the column** gets its own PR right after PR 1
   (question 3, issue #741).
4. **N₂–N₂ pairs below 70 K**: issue #742, Borysow & Frommhold 1986
   read first (question 4).
5. **Partial N₂ cover held by polar cold traps** (Charnay et al. 2014)
   is a departure recorded on `docs/science/nitrogen-phases.md`
   (question 6).

`docs/science/planet-atmospheres.md` is corrected where this study
contradicted it: the 1 K band holds a solution at the triple point only
when the emissivity outweighs the albedo, and the pre-pairs jump of
0.24 % is the warm start's landing, not the 18 % width of the
bistability.

## Implementation outline

- `system::planet::climate::settle`: after the loop, check the sign of
  the push's slope from the last two ends (or one disturbed step); an
  unstable root resumes the plain step on the side its push leaves to.
  Converge on `|A − A_derived|` and `|ε − ε_derived|` under the
  tolerance as well as the push. No `FORMAT` change; `ENGINE_VERSION`
  if stored climates move (the test body's sweep does; reference bodies
  should not).
- Tier-3 test: one explained jump, frost to liquid; every climate's
  stored albedo and emissivity are the derived ones; a branch-following
  sweep whose folds sit within one sweep step of `F*(T)`'s turning
  points.
- `science::radiation::column`: N₂'s pseudo-adiabat where N₂ saturates
  (frost curve below 63.14 K, liquid above), like CO₂'s, then the skin
  floor. Tier-1 test on the profile, not on a code output: one scale
  height above a saturated N₂ ground, the column's temperature is N₂'s
  saturation temperature at that pressure (`science::volatiles`,
  sourced). The scratch outgoing radiation (0.950 of `σ T⁴` at 0.116
  bar, 62.75 K) is a check, not a test value. `ENGINE_VERSION` bump.

## Searched and not found

- The albedo or grain size of N₂ ice near its triple point (Triton and
  Pluto are at 37 to 40 K).
- The far-infrared emissivity of liquid nitrogen.
- A published hysteresis loop or S curve for an N₂ atmosphere; Lorenz,
  McKay & Lunine 1999 (*Planet. Space Sci.* 47, 1503), an analytic
  stability study of Titan's volatiles, was not reached beyond its
  title.

## Sources

1. Bertrand, T. et al. 2022, *Icarus* 373, 114764,
   doi:10.1016/j.icarus.2021.114764 (abstract read).
2. Borysow, A., Frommhold, L. 1986, *ApJ* 311, 1043,
   doi:10.1086/164841 (abstract read).
3. Cahalan, R. F., North, G. R. 1979, *J. Atmos. Sci.* 36, 1178,
   doi:10.1175/1520-0469(1979)036<1178:ASTFEB>2.0.CO;2 (abstract read).
4. Charnay, B., Forget, F., Tobie, G., Sotin, C., Wordsworth, R. 2014,
   *Icarus* 241, 269, doi:10.1016/j.icarus.2014.07.009
   (arXiv:1407.1791, read).
5. Fray, N., Schmitt, B. 2009, *Planet. Space Sci.* 57, 2053, through
   Lisse et al. 2021, arXiv:2009.02277 (Table 2, read for study 24).
6. HITRAN CIA, `N2-N2_2021.cia` and `CIA_Readme_2024.pdf` (read, as
   downloaded for study 36).
7. Lorenz, R. D., McKay, C. P., Lunine, J. I. 1997, *Science* 275, 642,
   doi:10.1126/science.275.5300.642 (abstract read).
8. Lorenz, R. D., McKay, C. P., Lunine, J. I. 1999, *Planet. Space Sci.*
   47, 1503, doi:10.1016/S0032-0633(99)00038-0 (not read).
9. Molaro, J. L. et al. 2019, *J. Geophys. Res. Planets* 124, 243,
   doi:10.1029/2018JE005773 (abstract read).
10. Pierrehumbert, R. T. 2010, *Principles of Planetary Climate*, §2.7
    (not read; as `column.rs` quotes it).
11. Scott, T. A. 1976, *Phys. Rep.* 27, 89 (not read; through Tegler
    et al. 2019).
12. Stansberry, J. A., Pisano, D. J., Yelle, R. V. 1996, *Planet. Space
    Sci.* 44, 945 (abstract excerpts).
13. Watanabe, Y., Tajika, E., Kamada, A. 2026, *Icarus* 444, 116795,
    doi:10.1016/j.icarus.2025.116795 (arXiv:2411.06871, read).

## After the implementation (2026-11-27)

Decision 3 (issue #741) was implemented on the branch
`fix/climate-nitrogen-pseudo-adiabat`; the reader's account is
`docs/science/nitrogen-phases.md`, "What the code does since".

- **The law.** `science::radiation::column::n2_lapse` is the CO₂
  pseudo-adiabat's construction with N₂ the condensable, its curve the
  model's (`nitrogen_saturation_pressure`: Fray & Schmitt's β fit below
  63.14 K, Span et al. 2000 above) and its latent heat that curve's
  ideal-vapour slope (`nitrogen_latent_j_mol_over`). The step that
  crosses 63.14 K is split there from the start (`n2_step`, through
  the `split_step` water and CO₂ now share). No `ENGINE_VERSION` bump.
- **Finding 5's numbers hold.** The latent heat the code reads is
  6.70 kJ/mol at 59.25 K and 6.64 kJ/mol at the triple point over the
  frost, 6.10 over the liquid: the lapse is 4.8 K per e-fold at 62 K
  (4.6 K above took 7.0 kJ/mol). The column over a saturated N₂ frost
  stays within 5.5e-4 K of the saturation curve; one e-fold up it is at
  55.21, 58.21 and 59.51 K (55.3 to 59.5 K above). Its outgoing
  radiation is 0.9817, 0.9490 and 0.9278 of `σ T⁴` against the scratch
  sum's 0.9818, 0.9503 and 0.9290 (within 0.14 %; asserted within
  1.5 %, a calibration over the 0.08 to 1.1 % by which the sum and the
  model agreed on the dry adiabat).
- **The S curve.** The hysteresis test finds the frost up to 0.0076953
  and the liquid down to 0.0064470 Earth fluxes, against the 0.007688
  and 0.006449 estimated in finding 2's table (about 0.1 %). The
  warm-start sweep jumps once, 59.470 K at 0.006565 to 63.526 K at
  0.006581.
- **Checked against Span et al. 2000's saturation table** (p. 1403 of
  the NIST reprint, read for #741): the liquid curve's slope meets
  Clapeyron's `Δh / (T Δv)` within 0.024 % at 63.151, 70 and 77 K; the
  ideal-vapour heat is 1.0 % over the real enthalpy of vaporisation at
  the triple point, 4.9 % at 77 K. The fusion the two fits imply at
  63.14 K is 0.54 kJ/mol, 25 % short of the measured 0.172 kcal/mole
  (0.7196 kJ/mol at 63.15 K, NBS Circular 500, Rossini et al. 1952,
  Series II, Table 18-1, p. 561, read in the NIST scan; its references
  include Giauque & Clayton 1933, closed). The frost's ideal-vapour
  heat, 6.64 kJ/mol, is 1.75 % under the sublimation enthalpy Span's
  vaporisation and that fusion add up to (6.76 kJ/mol), 2.8 % once the
  ideal vapour's 1 % excess is removed: Fray & Schmitt's fit is that
  much shallower near 63 K. Each heat stays its own curve's slope, a
  declared simplification (the frost's lapse about 2.8 % steeper), and
  a tier-1 test checks the frost's heat against that sublimation
  enthalpy within 2 %.
- **Contradiction found: it reaches Titan.** The summary said the law
  touches only bodies whose N₂ condenses at the ground. The sourced
  Titan's column draws a dry adiabat to its 68.95 K skin whose N₂ passes
  saturation at about 0.65 bar and 73.5 K (20 % over it at 0.58 bar);
  it now condenses from there, up to 2.7 K warmer aloft. The tier-1
  Titan column settles at 91.81 K against 92.30 K, 0.19 K under the
  floor of `titans_pairs_hold_its_column_just_under_its_measured_surface`
  (92.00 K, `TITAN_MISSING_WARMING_K` 1.4 K, accepted on 2026-11-25):
  study 39 found the real Titan nowhere saturated in N₂ (at most 0.52
  of saturation along Huygens's profile) and the column's troposphere
  4 to 8 K too cold aloft (issue #750). The user kept the condensation
  on 2026-11-27 (option a) and refitted the bound by its rule: 1.9 K, a
  floor of 91.50 K, 0.31 K under the column, re-fitted when #750 lands.
  The shortwave column condenses N₂ too, up to its top with no skin,
  but absorbs only with CO₂ and water: Titan's Bond albedo does not
  move (0.2680 over a 93.65 K ground on `main` and on the branch;
  0.28294 against 0.28293 settled), so the whole move below is the
  longwave's. The
  settled Titan moves from 92.64 to 92.33 K on its measured air and
  from 92.97 to 92.61 K on the chain's own. Earth, Mars, the methane
  Earth's edge (1.2534 AU) and cycling orbit (1.264 AU) do not move:
  their columns stay over N₂'s critical point.
- **New calibrations** (tests only, numerics):
  `NITROGEN_PROFILE_TOLERANCE_K` 0.002 K, `NITROGEN_SMOOTH_RISE_CHANGE`
  1 % (water's 10 % does not see N₂'s jump: 6.3 % unsplit, 0.26 %
  split), `N2_STEP_TOLERANCE_K` 0.001 K.
