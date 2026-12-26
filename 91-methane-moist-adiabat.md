# 91. Methane's moist adiabat

Issues #744 and #750 (cause 2; track T11, #757): a study written before and alongside the code
(CLAUDE.md, No invented data, rule 1). Branch `feat/methane-moist-adiabat`, commits `ecd90ba5`
(`feat(science)!: condense methane in the column's adiabat`) and `bdd0dc0f`. Until this study the
climate column counted methane in its dry air's heat capacity and stepped up the dry adiabat through
Titan's saturated troposphere, and it held at every level the mixing ratio its cold trap lets
through, 2.03 % on Titan, 36 % of the 5.65 % measured low down. This study makes methane a
condensable of the column's parcel, as N₂ since #741, and gives each level its parcel's methane.

## How to read this study

- **Read**: the primary text, table or figure was read in this study's literature pass (the
  Sources section marks each source read directly or second-hand).
- **Measured**: a probe or a test in the code, on the date and at the commit named.
- **Source**: a citation, with its place.
- **Derived**: computed here from read values; the computation is given.
- **Calibration**: a value fitted or chosen where no source exists; it has its `Calibration:`
  comment in the code and its entry in § 8.
- **Decided**: the user's decision, with its date.

## 1. The problem

**Study 39, finding 2 (#750, cause 2): methane is dry in the adiabat.** The column's convective
steps used N₂'s pseudo-adiabat (since #741) and the dry heat capacity of the air with methane in
it: where Titan's methane saturates (from about 1 bar on HASI's profile) its latent heat never acted.
Study 39 estimated that this too-cold troposphere (4 to 8 K under Huygens's between 0.3 and 0.9 bar)
hides 1.2 to 2.3 K of the missing warming (1.7 to 2.8 K on `main` then) and would cool the column
once fixed (study 39, "Titan's column against Huygens"; **Source**: that study, its estimate).

**#744: the cold-trap ratio at every level.** `radiating_methane_bar` (methane's saturation at the
skin over 0.1 bar, Robinson & Catling 2014's tropopause) was applied at every level of the column,
so the lower troposphere held 36 % of the sourced surface methane (2.03 % against 5.65 %,
**derived**; #744's review estimated about 40 %). Methane's
N₂–CH₄ pairs are linear in CH₄, so this is a large part of the infrared the column lacked.

The two errors compensated: too little methane low down (too little greenhouse) against a dry
adiabat that was too cold aloft (too little emission to hold in); § 4 measures what removing both
does.

## 2. What is known

All read in the literature pass of 2026-12-19; each source is marked in § 10.

### 2.1 Lapse rate

| Quantity | Value | Source | Place |
| --- | --- | --- | --- |
| Dry adiabat on Titan | g/cp about 1.3 K/km (1.352 / 1040 = 1.30, derived) | Vallis 2020 | Titan hydrology section |
| Same | 1.3 K/km, against 9.8 on Earth | Lunine & Atreya 2008 | p. 1 |
| Voyager | -1.31 K/km under 3.5 km, then -0.9 K/km | Charnay et al. 2012, quoting Lindal 1983 | Intro |
| Cassini radio occultation | lowest 2 km on a dry adiabat except within about 200 m of the ground | Schinder et al. 2011 | Abstract |
| Observed tropospheric lapse | about 0.7 K/km; moist adiabat about 0.6 K/km | Vallis 2020 | same section (a back-of-envelope estimate, not a model run) |
| Methane moist adiabat | about 0.7 K/km, close to the radiative-equilibrium lapse (0.9 to 0.5) | Mitchell et al. 2006 | Discussion, p. 18424 |
| Moist adiabat when saturated | about -0.6 K/km | Charnay et al. 2012, citing Griffith, McKay & Ferri 2008 | before "Over an area of liquid methane" |
| HASI | potential temperature 93.65 K to 93.48 K in the first 10 m; about -0.8 K/km above a 2 km layer | Charnay 2012 describing Fulchignoni 2005 and Tokano 2006 | second-hand |
| HASI against Tokano's two adiabats | Ts 93.6 K, dew point about 88 K, LCL about 6 km, LFC about 7 km, EL about 40 km, CAPE about 960 J/kg; no lapse values printed | Tokano et al. 2006 | Fig. 2 caption |

Reading: dry to 2-3.5 km, then 0.7 to 0.9 K/km, close to the moist adiabat's 0.6 to 0.7. The
numbers come from different papers and none is a HASI table. The moist adiabat is about half the
dry one: that is the heating aloft the column lacked.

### 2.2 Methane's humidity

| Quantity | Value | Source | Place |
| --- | --- | --- | --- |
| Near-surface mole fraction | (5.65 ± 0.18)e-2 from 6.7 km down; lower stratosphere (1.48 ± 0.09)e-2 | Niemann et al. 2010 | Abstract, Table 1 |
| Surface humidity | 5.5e-2 "subsaturated, relative humidity approximately 50 %"; uniform to about 7 km; 100 % at about 7 km (liquid condensation base); saturation over liquid CH₄ with dissolved N₂ up to 13-14 km, then solid | Niemann et al. 2010 | § 4.1 |
| Humidity profile | rises almost linearly from about 45 % at the surface to 90 % at 6 km, then near 100 %; liquid cloud 8 to 16 km | Tokano et al. 2006 | p. 432, Fig. 1 |
| Saturation | 100 ± 6 % over CH₄-N₂ to about 20 km on the revised data (80-90 % on the older analysis) | Firanescu et al. 2011 | Abstract, p. 780 |
| Methane fractions of the re-analysis | about 10 % above the old values | Firanescu et al. 2011 | p. 783 |
| Supersaturation | 120 % between 23 and 27 km if supercooled; Tokano argues against it | Tokano et al. 2006 | p. 433 |
| Voyager | surface humidity limit 0.7 (0.6 with N₂-enhanced condensation) | McKay et al. 1997 | abstract, second-hand |

Niemann's saturation is Kouvaris & Flasar 1991's over liquid methane with dissolved N₂ (§ 4.1).
Samuelson, Nath & Borysow 1997 argue for supersaturation; not found, not read.

### 2.3 The condensate

Thompson, Calado & Zollweg 1990, Table III (a nominal, pre-Huygens profile; x the liquid's CH₄ mole
fraction, γ its activity coefficient, p0 pure methane's vapour pressure; the ratio is x γ,
**derived** from the table):

| z (km) | T (K) | p0 (bar) | p over solution (bar) | x | γ | p(sol)/p0 |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | 94.0 | 0.177 | 0.163 | 0.841 | 1.099 | 0.92 |
| 2 | 91.2 | 0.125 | 0.114 | 0.816 | 1.113 | 0.91 |
| 8 | 85.3 | 0.0561 | 0.0489 | 0.767 | 1.136 | 0.87 |
| 14 | 80.8 | 0.0279 | 0.0235 | 0.737 | 1.143 | 0.84 |
| 20 | 77.0 | 0.0144 | 0.0118 | 0.719 | 1.140 | 0.82 |

- N₂ is 15 to 25 % of the condensate; the liquid turns solid above about 12 km (T under 82 K); no
  condensation above 28 km (Thompson et al. 1990, Fig. 6). Real CH₄ deviates from Raoult by 10-15 %.
- Pure methane freezes at 90.6 K; dissolved N₂ depresses it by 10 to 15 K; the condensate under
  16 km is a liquid with about 20 % N₂ (Tokano et al. 2006, pp. 432-433). Droplets hold 30 ± 7 %
  N₂ at 78.5 K supercooled (Firanescu et al. 2011, quoting Wang et al. 2010).
- Monte Carlo liquid CH₄ fraction 83.2 % at 0.3 km (93.1 K), 80.9 % at 2.6 km, 76.7 % at 7.8 km,
  73.2 % at 14.2 km; the equations of state (Kouvaris & Flasar, Thompson) agree to about 1 %
  (Firanescu et al. 2011, Tables 4-5).
- The N₂ effect on the saturation pressure: about -8 % at the ground, -16 to -18 % at 14 to 20 km,
  none where the condensate is pure solid (**derived** from Table III). These are against pure
  methane's liquid, supercooled below 90.69 K. Against the curve the column takes (the liquid's
  above 90.69 K, the frost's below, `methane_saturation_bar`), the solution saturates 7.5 % lower
  at 94.0 K and 8.6 % at 91.2 K (over the liquid), 5.7 % at 85.3 K, 2.9 % at 80.8 K and 0.6 % at
  77.0 K (over the frost): about 8 % near the ground and 1 to 6 % aloft (**derived**: the table's
  p over solution against the code's curve, 0.1761, 0.1248, 0.0519, 0.0242 and 0.0119 bar at those
  temperatures, measured 2026-12-20).
- A solution's effective latent heat: x γ falls from 0.92 (94.0 K) to 0.84 (80.8 K), so
  d ln(x γ)/d ln T is about +0.6 against d ln p0/d ln T = L/(RT) of about 11.7 (8.5 kJ/mol, 87 K):
  about 5 % more (**derived**, not a published value). No paper found derives the pseudo-adiabat of
  a solution condensate; Tokano et al. 2006's Fig. 2 (Redlich-Kwong binary mixture) is the nearest
  implementation.

### 2.4 Latent heats (NIST WebBook, SRD 69, methane, C74828)

| Quantity | Value | Reference on the page |
| --- | --- | --- |
| Triple point | 90.67 ± 0.03 K, 0.1169 ± 0.0006 bar (the ITS-90 90.694 K is not on the page) | TRC |
| Δvap H at 99.54 K | 8.519 kJ/mol | Vogt & Pitzer 1976 |
| Δvap H at 111.7 K | 8.17 kJ/mol | Majer & Svoboda 1985 |
| Δsub H at 63-84 K | 9.2 to 10.0 kJ/mol, 9.62 at 77 K | Bondi 1963; Stull 1947; others |
| Δfus H at 90.67 K | 0.9392 kJ/mol | Vogt & Pitzer 1976 |

Cross-check: 8.5 kJ/mol over 16.043 g/mol is 0.53 MJ/kg, against Vallis's 5e5 J/kg (derived).

### 2.5 How 1D Titan models treat convection

McKay, Pollack & Courtin 1989 (p. 44) adjust "if the lapse rate exceeds the dry N₂ lapse rate": no
methane moist adiabat; their methane condensation cloud is an optical option, not a thermodynamic
one. Model layers below their level N0 have a lapse "defined by convective equilibrium" (pp. 50-51).
McKay et al. 1997 (abstract, second-hand): the tropospheric lapse appears set by radiative
equilibrium, stable to dry and unstable to moist convection. Mitchell et al. 2006: a model with
methane thermodynamics matches HASI better than the dry one. Not found: a 1D Titan model that uses a
CH₄ pseudo-adiabat in its convective step.

### 2.6 The pseudo-adiabat's formula

Kasting 1988, Appendix A (Eqs. A1-A8, p. 489): a parcel whose condensate leaves at once, total
P = Pv + Pn, d ln Psat/d ln T = m_v L/(R T) for an ideal vapour (A6); the condensate is pure, with no
solution or activity coefficient. A7 and A8 (the nonideal moist lapse) are garbled in the text
extraction and were not transcribed. Li, Ingersoll & Oyafuso 2018 (§ 2) give the ideal-gas moist
adiabat for several condensables with pure condensates; its application to a solution is this
study's inference, not stated there.

## 3. Design and the user's decisions (2026-12-19)

The column's parcel carries methane as it carries N₂. Below its onset a level holds the ground's
mixing ratio; from the onset (found by bisection, `onset_fraction`) it holds what saturation leaves,
and the air follows methane's pseudo-adiabat (`column::ch4_lapse`, steps `ch4_step` split at the
triple point through `split_step`; nothing above the critical point, `ch4_excess` held at the
critical pressure there). The latent heat is the slope of the same curve
(`volatiles::methane_latent_j_mol_over`), the other gases the non-condensing air
(`DryAir::cp_without_ch4`). Saturation is the curve of `science::volatiles`: frost below 90.6941 K,
liquid up to 190.564 K (Setzmann & Wagner 1991).

**Decided** (the user, 2026-12-19):

- **D1, the condensate is pure methane** (a departure, issue #1422). Titan's drops are a solution
  (§ 2.3); the column saturates a little higher than the real air and over a frost where Titan's
  drops stay liquid. The solution needs an N₂-CH₄ equation of state or a fit to Thompson's table,
  which the study did not source for the model's range.
- **D2, the triple point's bounds**: N₂'s bounds reused for methane (1 % on the change of a rise,
  0.001 K on one step). Measured afterwards (§ 7), the smoothness came out at 1.797 % and the user
  set methane's own bound at 2 % (2026-12-19); the step's 0.001 K holds. The 5 % latent-heat
  tolerance at 111.7 K (`METHANE_BOILING_LATENT_TOLERANCE`) was a separate decision of the same day
  (§ 8).
- **D3, #744 is folded in**: each level holds its parcel's methane, the ground's up to the onset,
  saturation above it, with no supersaturation (Firanescu et al. 2011: 100 ± 6 %; Tokano et al.
  2006 argue against supercooling), and above the cold trap the 0.1 bar rule's mixing ratio
  (replaced on 2026-12-26, § 10). No
  separate #744 pull request.
- **Precedence**: N₂ before methane before CO₂. Where N₂ and methane both saturate, N₂'s
  pseudo-adiabat sets the temperature and methane's share follows its own saturation with no latent
  term; methane's pseudo-adiabat takes precedence over CO₂'s in an air so cold it holds little
  CO₂. Declared: no source read treats N₂ and methane condensing together (§ 2.5), and the generic
  multi-condensable adiabat of Li et al. 2018 was not adopted. Both joint cases occur in tier 1's
  airs. Under methane's lapse the column still finds CO₂'s onset, at each step's top, so that
  `co2_saturates` sends an air whose CO₂ saturates above methane's onset to the CO₂ plateau's grid
  (a review's finding, fixed on the branch: a trace of CO₂ at its 80 K frost pressure in Titan's
  air saturates seven levels above methane's onset, under the skin; tier 1,
  `co2_saturates_aloft_in_methane_saturated_air`). Where N₂ sets the lapse, CO₂'s onset is not
  looked for, as on `main`.
- **No supersaturation** (D3).

## 4. Measures: Titan's outgoing radiation at 93.65 K

**Measured** on 2026-12-19, `main` at `b4d2df8b` against the branch's variants, Titan's reference
body with a 93.65 K ground, outgoing flux, and the ground the column settles at:

| Variant | OLR at 93.65 K (W/m²) | Settled ground (K) |
| --- | --- | --- |
| `main` | 1.8533 | 92.259 |
| Branch, stratosphere at the column's own trap (min of the parcel's share and the rule's) | 2.0049 | 87.111 |
| Branch, stratosphere on the 0.1 bar rule (variant B, kept; measured before the blend of § 6, which settles it at 88.133 K, § 7) | 1.9565 | 88.291 |
| Methane's amounts only, no latent heat | 1.9370 | 89.341 |

Why. Methane saturated in the upper troposphere puts less methane where the column emits, so more
radiation escapes; its latent heat warms the troposphere aloft, which raises the emission further.
Both cool the settled ground: the column's greenhouse was held up by compensating errors on `main`
(a cold trap's few percent of methane low down against a troposphere too cold aloft), and removing
both settles it about 4 K lower. The rows are probes of single choices, not a clean decomposition
of the 0.10 to 0.15 W/m² gained.

## 5. Decisions on the stratosphere (2026-12-19)

The column's methane above its cold trap (where its air reaches the skin, or the upper profile's
temperatures) needs a rule: the column's air reaches the skin near 0.24 bar on Titan (0.239 bar over
its 93.65 K ground), where saturation at the skin leaves 0.85 % of methane; the 0.1 bar rule leaves
2.03 % (2.026 %), and Niemann et al. 2010 measured 1.48 % in the stratosphere (**measured**
2026-12-20 on the climate's column).

- **E1 = B** (replaced on 2026-12-26, § 10): above the trap the share is `radiating_methane_bar`, methane's saturation at the skin
  over 0.1 bar (Robinson & Catling 2014), the one function the anti-greenhouse
  (`stratospheric_methane_bar`) reads too. Titan's column has no radiative upper troposphere
  (#750, cause 1), so its trap sits deeper than 0.1 bar, near 0.23 bar. **Artefact**: between that
  trap and 0.1 bar the mixing ratio rises with height: the last level under the trap (0.261 bar,
  70.09 K) holds 1.02 %, the level holding the trap 1.14 % (blended, § 6), and the levels above the
  rule's 2.03 %; above the trap a level's methane can exceed its saturation at the skin. Its cause
  is the missing radiative upper troposphere, not the rule.
- **E2 = C1**: merge the stratosphere's choice with the refit of the tier-1 bound
  (`TITAN_MISSING_WARMING_K`, § 8), in one change, not a separate PR.

## 6. The trap's step and its blend (2026-12-20)

The blend and the first and third kinks below are gone since § 10.

**Measured.** Under B the outgoing radiation stepped by about 0.009 to 0.015 W/m² (0.3 to 0.5 K of
ground) each time the trap crossed a level of the grid, at grounds of 87.45, 88.25, 91.25 and
94.475 K; a rise changed by 84 % at 94.475 K (the tier-1 bound `SMOOTH_RISE_CHANGE` is 10 %). The
cause: the level above the trap switched from the parcel's share to the rule's all at once.

**Decided** (the user, option 2): the level that holds the trap blends the parcel's saturated share
and the rule's, weighted in ln p by the shares of its layer below and above the trap (the trap's
place taken where the air's temperature, linear in ln p across the step, reaches the skin; the
grid's steps are in ln p). **Definition**, not a calibration: the weighting in ln p follows from the
grid, whose steps and the trap's placement are in ln p (the code's `Definition:` comment).

**Measured after**: the rise changes by 4.80 % at most over grounds from 93 to 96 K (tier 1:
`titans_column_rises_across_its_methane_onset_and_trap`). A scan of 86 to 96 K still shows three
kinks, left open:

| Ground | Rise change | Cause | Status |
| --- | --- | --- | --- |
| 87.5 K | 24 % | slope change where the trap crosses a level | open |
| 88.35 K | 43 % | the ground's own methane saturates | open |
| 87.0 K | 44 % | N₂ stops saturating at the trap | issue #1427 |

Separately, the RCE's switch between the column's profile and the upper profile did not blend
methane: it switched level by level there (issue #1426), until § 10 removed the rule above it (the
saturation still read the adiabat under the switch and the profile above it, until study 49 § 9).

## 7. Final measures (branch `ecd90ba5`)

All **measured** in the code on 2026-12-19/20 unless marked **derived**.

| Quantity | Branch | `main` / source |
| --- | --- | --- |
| Settled tier-1 Titan | 88.133 K | 92.259 K (`b4d2df8b`); Huygens 93.65 ± 0.25 K |
| Gap to the measurement | 5.517 K | 1.391 K |
| `TITAN_MISSING_WARMING_K` | 5.6 K (floor 87.80 K, margin 0.333 K) | 1.4 K (floor 92.00 K) |
| `titan_has_its_seas`, ground and pressure | 87.338 K, 1.4357 bar, the RCE loop's (after merging #534, system engine 95; the albedo fixed point's 90.14 K, 1.4465 bar; 89.898 K, also the fixed point's, before the merge) | 92.966 K, 1.4606 bar, the fixed point's (`main` at `21068279`, engine 94; 92.731 K, 1.4661 bar at `b4d2df8b`; the loop fails at pass 1 on both) |
| Methane's onset | 1.0386 bar, 85.790 K | Source: 1.0 bar, about 7 km (Niemann et al. 2010, § 4.1; HASI) |
| N₂'s saturation | at most 0.691 (93.65 K ground), about 0.88 (settled ground); never saturates | – |
| Titan's Bond albedo (shortwave columns condense methane too) | 0.2726 | 0.2512; Source: 0.265 ± 0.03 (Li et al. 2011) |
| Latent heat vs NIST at 99.54 K | 8.67 kJ/mol, +1.83 % | 8.519 kJ/mol (Vogt & Pitzer 1976) |
| Latent heat vs NIST at 111.7 K | 8.54 kJ/mol, +4.51 % (ideal-vapour departure) | 8.17 kJ/mol (Majer & Svoboda 1985) |
| Latent heat over the frost at 77 K | 9.70 kJ/mol, +0.83 % | 9.62 kJ/mol (Stull 1947) |
| Latent heat at the triple point | 8.80 kJ/mol | – |
| Jump of the heat at the triple point | 897.0 J/mol | 939.2 J/mol fusion (Vogt & Pitzer 1976) |
| Smoothness across the triple point (91 to 94 K, saturated methane air) | 1.797 % (bound 2 %) | 39.5 % unsplit |
| Triple-point step against 2000 substeps | at most 2.1e-4 K (bound 0.001 K) | – |
| Earth, Earth with 1.9 ppm CH₄, cold 250 K Earth, Mars | bit-identical (climate and clear columns, shortwave) | `main` |

The ideal-vapour excess grows with the vapour's pressure, as N₂'s does (1.0 % at its triple point,
4.9 % at 77 K, Nitrogen phases). The onset is placed within `TITAN_METHANE_ONSET_TOLERANCE_BAR`
(0.13 bar, one step of the grid at 1 bar) of HASI's 1.0 bar. Titan's stratosphere and the shortwave
share (`stratospheric_methane_bar`) are unchanged above the trap.

## 8. Calibrations

Each is in the code with `Calibration:`; "rests on" says what it was fitted against. Searched
(§ 2): the literature has no tolerance for a model's smoothness and no 1D CH₄ pseudo-adiabat model
to compare against.

1. **`TITAN_MISSING_WARMING_K` = 5.6 K**: the tier-1 bound on the missing warming, by its rule (the
   measured gap, 93.65 - 88.133 = 5.517 K, rounded up to 0.1 K); the floor is 93.65 - 0.25 - 5.6 =
   87.80 K, 0.333 K under the column. The user's decision of 2026-12-19 (#750 foresaw about 4 K).
   Since then 5.0 K (#1402) and 6.9 K (§ 10).
2. **`METHANE_BOILING_LATENT_TOLERANCE` = 5 %**: the ideal-vapour latent heat at 111.7 K is 4.51 %
   over the measured 8.17 kJ/mol; accepted by the user (D2).
3. **`METHANE_SMOOTH_RISE_CHANGE` = 2 %**: between the split step's 1.797 % and the unsplit step's
   39.5 % across the triple point.
4. **`CH4_STEP_TOLERANCE_K` = 0.001 K**: N₂'s bound reused, over the step's measured 4.5e-5 to
   2.1e-4 K.
5. **`TITAN_METHANE_ONSET_TOLERANCE_BAR` = 0.13 bar**: one step of the grid at 1 bar, against the
   HASI onset of 1.0 bar (measured 1.0386 bar).

The existing `SMOOTH_RISE_CHANGE` (10 %, the Titan column's) is unchanged: the blend gave 4.80 %, the
parcel's share gives 5.1 % (§ 10). The trap's blend in ln p was a definition (§ 6), not a
calibration. § 10 adds `GROUND_METHANE_CHANGE`.

## 9. Departures and left open

- **Pure condensate** (#1422): against the curve the column takes (the frost's below 90.69 K),
  Titan's solution saturates about 8 % lower near the ground and 1 to 6 % lower aloft (§ 2.3,
  **derived**; 16 to 18 % against the supercooled liquid); the onset sits a little high.
- **N₂ first** where both saturate, methane first over CO₂: declared (§ 3). On Titan's sourced column
  N₂ does not saturate.
- **B's rising mixing ratio** between the column's trap (about 0.23 bar) and 0.1 bar (§ 5): an
  artefact of the missing radiative upper troposphere; gone since § 10.
- **The remaining Titan gap, 5.6 K** (5.0 K since #1402, 2026-12-24, study 87 § 10.7: two pieces
  left; 6.9 K since § 10). Three missing pieces: the N₂-H₂ pairs (#720), the starlight a
  hazy disc intercepts beyond the solid disc (#1402; study 87, § 10: 2.71 against 3.36 ± 0.13 W/m²),
  and a radiative upper troposphere (#750, cause 1), whose sign is not settled. The column's
  troposphere is still too cold above about 0.6 bar.
- **Kinks left** (before § 10): 87.0 K (#1427), 87.5 K and 88.35 K (§ 6), and the RCE's switch (#1426). N₂'s
  onset aloft in Titan's mixed air, where methane saturates from the ground (grounds of about 80
  to 87 K): scanned from 60 to 93 K by 0.05 K (**measured** 2026-12-20), its crossings of levels 9
  to 12 (84.6 to 87 K) change a rise by 7.96 % at most, under `SMOOTH_RISE_CHANGE` (tier 1,
  `titans_mixed_air_rises_across_its_nitrogen_onset_aloft`); those of levels 3 to 8 (81.7 to
  84.6 K) by 10 to 14 %, past it, and the rise kinks by up to 40 % between 79.2 and 80.9 K, a
  cause not isolated (#1427).
- **Cost.** `titan_has_its_seas` goes from 0.92 s to 2.55 s, `the_fixed_points_are_converged` from
  1.76 s to about 3.8 s alone and 8.9 s in tier 1's parallel run (its 10 s cap per test, 2 min
  budget): Titan's case is now its own test, `titans_fixed_point_is_converged` (4.1 to 4.5 s in
  parallel; Mars and the Triton-like body 0.34 s; **measured** 2026-12-20, commit `3bf6cb01`).
  After merging `main` at `21068279` (#534): `titan_has_its_seas` 0.98 s on `main`, 2.62 s on the
  branch; `titans_fixed_point_is_converged` 3.2 s alone and 6.87 s in tier 1's parallel run (past
  the 5 s warning, under the 10 s cap); `the_fixed_points_are_converged` 0.30 s alone, 0.53 s in
  parallel (**measured** 2026-12-20).
- **#534 (mapgen3, PR #1425) moves the reference Titan**: 92.966 K / 1.4606 bar on `main` at
  `21068279` (engine 94), against 92.731 K / 1.4661 bar before it. Re-measured after merging it
  (system engine 95, **measured** 2026-12-20): `titan_has_its_seas` settles at 87.338 K and
  1.4357 bar, 1.34 K above the test's 86 K floor (94 ± 8 K). That is the RCE upper loop's climate
  (`crates/system/src/climate/rce_loop.rs`), kept only when it ends Settled, else the albedo fixed
  point's (AFP) stands. Instrumented: `main` before #534 (`c174f4fb`), AFP 92.73 K, the loop fails
  at pass 1 (balance unbalanced); `main` with #534, AFP 92.97 K / 1.4606 bar, same failure; this
  branch before the merge, AFP 89.90 K, the loop runs but `oscillates()` fires at pass 3 (a
  misfire: the sequence converges toward about 87.2 K), so 89.90 K is the AFP's; merged, AFP
  90.14 K / 1.4465 bar and the loop settles at pass 8 of 8 (`RCE_PASS_CAP`) at 87.338 K /
  1.4357 bar. At the AFP level the two changes add within 0.01 K (#534 +0.24 K, the adiabat
  -2.83 K); the adiabat moves Titan by about -5.6 K in all, about 2.8 K of it because the loop now
  balances for Titan. The loop's end conditions are fragile (the oscillation check reads surface
  moves while the profile still relaxes; the 8-pass cap is tight for Titan): #1431, settled by study 49 § 8. The tier-1 column (88.133 K), the onset, the Bond albedo, the trap and every
  calibration's measure are unchanged: the science crate's code they read is the same.

## 10. Above the trap, the parcel's share (#1451, 2026-12-26)

**The problem.** B took effect only where it took methane off the ground's share. On a Titan-like
air (1.39 bar of N₂, a 90.5 K ground, a 71.97 K skin) the threshold sits at 0.0597 bar of methane:
from 0.0596 to 0.0597 bar, the share above the trap went from what the parcel leaves to the rule's, and the
outgoing radiation fell from 1.98496 to 1.88694 W/m², 4.9 %, at once (**measured**). Upper airs that
crossed the threshold from one pass to the next did not settle.

**Decided** (the user, 2026-12-26; replaces E1 = B and the blend of § 6): every level above the cold
trap keeps the share the parcel has there, as the CO₂ and the N₂ do. Under an upper profile nothing
freezes at the switch: each level keeps the least share its saturation left on the way up, the cold
point's above it. The level-by-level switch of #1426 goes with the rule. (One more jump was left there, the saturation read
at the adiabat's temperature under the switch: study 49 § 9, #1496.) Only the anti-greenhouse still
reads the 0.1 bar rule, on which its constant is fitted (#1493).

| **Measured** | 0.1 bar rule | Parcel's share |
| --- | --- | --- |
| Outgoing radiation, 0.0596 to 0.0597 bar of CH₄ | -4.9 % | under 0.01 % |
| Titan's stratosphere, on the measured air (1.48 %, Niemann et al. 2010) | 2.03 % | 0.85 % |
| The same, in the model's settled Titan | 0.92 % | 0.98 % |
| Titan's column alone | 88.654 K | 86.756 K |
| The model's settled Titan | 89.14 K, 9 passes | 89.21 K, 6 passes |
| The height Titan's column radiates from (fine grid) | 78.3 km | 76.7 km |

In the settled Titan the old rule already trapped nothing: its ground holds less methane than the
threshold. So the model's Titan barely moves, while the column alone, on the measured air, loses
1.9 K. `TITAN_MISSING_WARMING_K` is refitted by its rule: 93.65 - 86.756 = 6.894 K, rounded up to
6.9 K, a floor of 86.50 K. (§ 4's probe of the same choice, 87.111 K, is this column without the light
the haze's disc adds, #1402: **measured** again, 87.111 K. That light warms the skin from 68.95 to
71.16 K, so the anti-greenhouse, still on the 0.1 bar rule, sends back 0.362 of the light instead of
0.305: the column alone gets colder with more light, #1493.) Both rules miss the measured stratosphere, on either side: the column's
trap sits near 0.23 bar, where the real one is near 0.1 bar (#750, cause 1).

**Census** (**measured**: 15 archetypes, Titan's among them, seeds 1 to 16, 1044 bodies with a
surface, 153 with methane): 50 bodies move, 5 by more than 1 K (-8.6 K at most), no class nor liquid
changes. The two that move most had an upper air that failed on its balance and now settles.
Loops that settle: 832 before, 837 after.

**N₂'s onset.** The search of N₂'s onset in a step held methane's share at the level below, while
the saturated methane leaves the air along the step and N₂'s share rises. The onset came late, and
the air above jumped by 0.015 K wherever it crossed a level. With methane following its saturation in
that search, a rise of Titan's outgoing radiation changes by 7.3 % at most between 81.75 and 88.25 K
(44 % at 87.0 K before). Left: 41 % at 88.35 K, where the ground's own methane saturates, and up to
17 % between 78.3 and 81.1 K, a cause not isolated (#1427).

**Calibration.** `GROUND_METHANE_CHANGE` = 0.5 %: the most the outgoing radiation may move over a
step of 0.0005 bar of the ground's methane (0.050 to 0.065 bar), a test's tolerance: a tenth of the
4.9 % step, about twenty times the 0.022 % **measured** without it. Searched: no source gives a
tolerance on a column model's smoothness.

**Left open.**

- Between grounds of 91 and 114 K, under about 17 bar of N₂ and 2 bar of methane, the outgoing
  radiation falls as the ground warms, by up to 5 % of the absorbed light, under both rules (#1451).
  A finer grid does not remove it, an air without methane does not have it, and it ends within about
  3 K of the ground where that N₂ saturates (112.6 K for 16.97 bar): colder, the column holds more N₂
  than can stay a gas. **Hypothesis**, not shown: only states the search crosses on its way to its
  balance are concerned.
- The emission height (study 87, C13) stays 78 km: 77 km would move the factor on Titan's light from
  1.134 to 1.135 (the user, 2026-12-26).

## 11. Sources

Marked **direct** (text or table read from the page or PDF fetched) or **second-hand** (quoted by
another source, or a search snippet).

- Charnay, B. et al. 2012, *Nature Geosci.*, doi:10.1038/NGEO1374 (direct; Lindal 1983 and
  Griffith et al. 2008 second-hand).
- Firanescu, G. et al. 2011, *Icarus* 212, 779 (direct: abstract, introduction, Tables 4-5; Wang et
  al. 2010 second-hand).
- Fulchignoni, M. et al. 2005, *Nature* 438, 785 (second-hand, through Charnay 2012 and Tokano 2006;
  the full text was not reachable).
- Kasting, J. F. 1988, *Icarus* 74, 472, Appendix A (direct; Eqs. A7-A8 garbled).
- Kouvaris, L. C., Flasar, F. M. 1991, *Icarus* 91, 112 (second-hand, through Niemann 2010).
- Li, C., Ingersoll, A. P., Oyafuso, F. 2018, *J. Atmos. Sci.* 75, 1063, arXiv:1801.05529 (direct:
  abstract and § 2; not adopted).
- Li, L. et al. 2011, *Geophys. Res. Lett.* 38, L23201 (Bond albedo; read in study 87).
- Lindal, G. F. et al. 1983, *Icarus* 53, 348 (second-hand).
- Lora, J. M., Adamkovics, M. 2017, *Icarus*, arXiv:1610.06277 (direct, via a fetched summary).
- Lunine, J. I., Atreya, S. K. 2008, *Nature Geosci.* 1 (direct, p. 1).
- Majer, V., Svoboda, V. 1985, via the NIST WebBook (second-hand).
- McKay, C. P., Pollack, J. B., Courtin, R. 1989, *Icarus* 80, 23 (direct, pp. 24, 44-45, 50-51).
- McKay, C. P., Martin, S. C., Griffith, C. A., Keller, R. M. 1997, *Icarus* 129, 498 (second-hand,
  abstract).
- Mitchell, J. L., Pierrehumbert, R. T., Frierson, D. M. W., Caballero, R. 2006, *PNAS* 103, 18421
  (direct, Results and Discussion).
- Niemann, H. B. et al. 2010, *J. Geophys. Res.* 115, E12006, doi:10.1029/2010JE003659 (direct:
  abstract, Table 1, § 4.1).
- NIST Chemistry WebBook, SRD 69, methane (C74828), phase-change data (direct, read 2026-12-19).
- Robinson, T. D., Catling, D. C. 2014, *Nature Geosci.* 7, 12 (the 0.1 bar tropopause; read for the
  code's `radiating_methane_bar`, not re-read for this study).
- Samuelson, R. E., Nath, N. R., Borysow, A. 1997, *Planet. Space Sci.* 45, 959 (not found, not read;
  cited through Tokano 2006).
- Schinder, P. J. et al. 2011, *Icarus* 215, 460 (direct: abstract).
- Setzmann, U., Wagner, W. 1991, *J. Phys. Chem. Ref. Data* 20, 1061 (methane's curve; the code's
  source, not re-read).
- Thompson, W. R., Calado, J. C. G., Zollweg, J. A. 1990, NASA conference report, NTRS 19900017458
  (direct: Table III, Figs. 2 and 6).
- Thompson, W. R., Zollweg, J. A., Gabis, D. H. 1992, *Icarus* 97, 187 (second-hand: abstract
  snippet; about 20 % under pure methane, 25 % over Raoult).
- Tokano, T. et al. 2006, *Nature* 442, 432 (direct, pp. 432-434, Figs. 1-2).
- Vallis, G. K. 2020, arXiv:2006.02364 (direct, the section on Titan's hydrology).
- Vogt, G. J., Pitzer, K. S. 1976, via the NIST WebBook (second-hand).
- Stull, D. R. 1947, via the NIST WebBook (second-hand).
- Wiki study 39, "Titan's column against Huygens"; study 87, "Titan's haze by height".
- Not read: a 2022 reanalysis of the GCMS data (A&A, doi:10.1051/0004-6361/202244583, seen as a
  search snippet, slightly lower methane than Niemann 2010); Tokano 2006's supplementary
  information.
