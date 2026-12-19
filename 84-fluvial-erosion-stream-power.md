# 84. Fluvial erosion and sedimentation: stream power on discharge

Issue #635 (track T1, #603): a literature study for the erosion of the world's relief by its rivers,
written before the code (CLAUDE.md, No invented data, rule 1). The reader's page is
`docs/science/erosion.md`. The hypsometry gap this study leaves open is followed in #1340.

The pass erodes the relief of a world that has liquid at its surface (water only, until the erosion
by other liquids is studied in #1343), after the climate, on the
cube-sphere grid (cells of 15 to 60 km), with the discharge of study
[80](80-flow-routing-and-runoff): Fu's runoff, Freeman's MFD routing with p = 1.1, stored as
`hydrology.discharge` in m³/s. There is no uplift during the pass.

## How to read this study

Every value below is tagged with how it was read:

- **Read**: I read the primary text myself (full text, or the abstract when the claim is in the
  abstract). Page and equation numbers come from that text.
- **Abstract**: only the abstract was read. The value is in the abstract.
- **Secondary**: the primary paper could not be read (paywalled or blocked). The value comes from a
  named open paper, document or code that quotes it, and is cited to that document.
- **Derived**: algebra or a unit definition worked out here from the cited equations. It is not a
  number read in a source.
- **Computed**: derived here from open data; the method is given.

Whipple & Tucker 1999 was read in full; its eqs. 8 to 10 and Table 2 were checked on a render of
the scanned page, because the OCR mangled the exponents.

Papers I could not read (paywalled or bot-walled): Braun & Willett 2013 (read through Barnes 2018
and the FastScape source), Yuan et al. 2019 (abstract only, and quoted by X. Yuan in a review;
Sect. 2 and Fig. 2 of the submitted manuscript read since, see section 13),
Guerit et al. 2019 (abstract only), Davy & Lague 2009 (abstract only), Harel, Mudd & Attal 2016
(conference abstract and secondary citations), Stock & Montgomery 1999 (abstract only), Whipple
2001 and Baldwin et al. 2003 (abstracts only), Wittmann et al. 2020 (through an EGU22 abstract of
the same group), Roering et al. 1999 (through Roering & Gerber 2005).

## 1. The question

The relief of W2 is a continental noise cut by the sea, with the orogens lifted on top. It has no
erosion and no sedimentation, and its land hypsometry is far from Earth's: on reference 7's
`earth-like` (60 km), 27 % of the land lies under 500 m and 20 % above 2 km, against 56 % and
10.9 % in ETOPO 2022 ("W2 hypsometry departures" in `docs/science/mountains-and-gravity.md`). Its
pits also leave too many lakes and closed basins (`docs/science/rivers-and-lakes.md`).

The questions for #635:

1. Which law erodes the relief: a droplet model like the legacy generator's, or a continuum law?
2. Its exponents, its erodibility K and how K changes with the planet's gravity and liquid.
3. How the eroded material is deposited.
4. How long the pass runs, without fitting the duration on the hypsometry.
5. Whether hillslope diffusion matters at the grid scale.
6. How to solve it on a multiple-flow-direction graph, and what it does to lakes and closed basins.

## 2. Stream power or droplets

The legacy generator eroded its relief with droplets: particles that pick up and drop material
along their paths. Their parameters (carrying capacity, erosion and deposition fractions, number of
droplets) are not tied to a measured law, and no source read here calibrates a droplet model on
field data. The plan of 2026-12-13 on #635 set them aside for that reason.

The stream-power incision model (SPIM) is the law of the landscape evolution literature:

```text
E = K A^m S^n          (drainage area A)
E = K Q^m S^n          (discharge Q)
```

- **Whipple & Tucker 1999** (Read), eq. 2: the erosion rate is a power of the bed shear stress,
  E = k_b τ_b^a, or of the unit stream power, E = k_b (τ_b V)^a. With the hydraulic relations eqs. 4
  to 7 (Q = VDW, τ_b = ρgDS, W = k_w Q^b, Q = k_q A^c) it becomes E = K A^m S^n, with K, m and n
  given by the physics (eqs. 8 to 10, p. 17,664).
- **Howard, Dietrich & Seidl 1994** (Abstract): detachment capacity "is often a power function of
  drainage area and gradient". Howard, Dietrich & Seidl add that "in regional landform modeling,
  implicit rate laws must be developed for sediment production from erosion of sub-grid-scale
  slopes and small channels".
- Global landscape models use it with discharge instead of area: eSCAPE (Salles 2019, Read, eq. 5,
  p. 4168), E = K Q^m S^n with m = 0.5, n = 1 and Q = P·A; goSPL (Salles et al. 2023, Read,
  Methods), the same exponents with an MFD routing on a global mesh of about 5 km.
- **Portenga & Bierman 2011** (Read): basin slope is the strongest bivariate correlate of ¹⁰Be basin
  erosion rates (R² = 0.33), mean elevation a weak one (R² = 0.14): "elevation is not an important
  control on erosion rates" at the global scale. A law driven by slope and discharge agrees with that.

Why stream power here:

- It is deterministic: no draw outside the seed hierarchy, the same bytes at any thread count.
- Its form and its exponents come from the hydraulics (Whipple & Tucker 1999), and its parameters
  have published values; nothing in it is tuned by eye.
- The water keeps one path. The discharge is the one of study 80 (`hydrology.discharge`), so the
  rivers that erode are the rivers the map draws.
- It solves implicitly along the drainage order (section 7), in a few passes over the grid.

## 3. Exponents m and n

### 3.1 Concavity θ = m/n

| Value | Range | Source | Status |
| --- | --- | --- | --- |
| θ theory near 0.5 | 0.35–0.6 (c 0.7–1, b 0.4–0.6) | Whipple & Tucker 1999, eq. 9c, eq. 10d and text, p. 17,664 | Read |
| θ measured, bedrock reaches | 0.40, 0.49, 0.41 (± 0.10) | Whipple & Tucker 1999, Table 1, p. 17,663 | Read |
| θ "often reported" | 0.4–0.6; θ_ref = 0.45 "routinely used" | Lague 2014, p. 39–40 | Read |
| θ "frequently assumed" 0.5 | site values 0.1–0.45 | Mudd et al. 2018, p. 511, 515, 518 | Read |
| θ median of 5,033 basins | 0.425, IQR 0.225–0.575 | Gailleton et al. 2021, Key Points p. 1, Sect. 5.3 p. 16 | Read |

Whipple & Tucker (p. 17,664): "For typical values of the exponents in (6) and (7) (0.7 ≤ c ≤ 1 and
b = 0.4 − 0.6) the m/n ratio is predicted to fall into a narrow range near 0.5 (0.35 < m/n < 0.6)".

θ is measured against drainage area A. With Q = k_q A^c (WT99 eq. 7), the exponent on Q is
m_Q = θ·n/c (Derived): for c = 1 the two agree.

### 3.2 Slope exponent n

| Value | Range | Source | Status |
| --- | --- | --- | --- |
| n = a (stream power), n = 2a/3 (shear stress) | a from 1 to 7/2 | Whipple & Tucker 1999, eqs. 9b and 10c, p. 17,663–17,664 | Read |
| n ~ 2 at steady state | exceptions 1.1 (Siwaliks), 1.7 (eastern Tibet), 4 (Mendocino) | Lague 2014, p. 41 | Read |
| n "predominantly greater than one" | n ≈ 2.6 "with considerable scatter" | Harel, Mudd & Attal 2016, via EGU2015-1271 and Ruetenik et al. 2023, p. 867 | Abstract, secondary |
| n ∼ 1.3 without diffusion, ∼ 2.3 with | 1.4 on 1″ DEMs | Ruetenik et al. 2023, abstract and p. 871 | Read |
| n "typically ranges from 1 to 4" | | Ruetenik et al. 2023, p. 867, citing Lague 2014 | Read |

Whipple & Tucker's abstract calls n "a fundamental unknown"; their examples use n = 2/3, 1 and 2
(Table 2). The field evidence favours n > 1. n = 1 is a convention kept for linearity, not a measured
central value.

### 3.3 m from the width exponent

For a law on discharge, drop WT99 eq. 7. With the unit stream power ω = ρgQS/W and W = k_w Q^b
(eq. 6) (Derived from eqs. 2, 5, 6):

```text
E = k_e (ρ g / k_w)^a  Q^{a(1−b)}  S^a
⇒ K_Q = k_e k_w^{−a} ρ^a g^a,   m_Q = a (1 − b),   n = a
```

With b = 1/2 (Leopold & Maddock 1953, cited by WT99 for eq. 6) and a = 1, m_Q = 0.5 and n = 1.
Lague 2014 (p. 42) gives b = 0.35 ± 0.11 on bedrock channels and 0.5 on alluvial ones.

## 4. Erodibility K

### 4.1 Published values

| Value | Exponents | Source | Status |
| --- | --- | --- | --- |
| 10⁻⁷–10⁻⁶ m^0.2/yr granite and metamorphic; 10⁻⁵–10⁻⁴ volcaniclastic; 10⁻⁴–10⁻² mudstone | m = 0.4, n = 1, on A | Stock & Montgomery 1999 | Abstract |
| 2.00 × 10⁻⁵ m^(1−2m)/yr, illustrative (steady state at U = 2 mm/yr) | m/n = 0.5, n = 1, on A | Whipple & Tucker 1999, Table 2, p. 17,666 | Read |
| 5 × 10⁻⁵ (m yr)^−0.5, a demonstration value | m = 0.5, n = 1, on Q | Salles 2019, eq. 5 p. 4168, Sect. 3.2.3 p. 4175 | Read |
| ε = 4.0 × 10⁻⁷, stated "yr⁻¹", fitted in their model | m = 0.5, n = 1, on Q, times P^0.42 | Salles et al. 2023, Methods | Read |
| Harel et al. 2016's K distribution | m/n = 0.45 | Harel, Mudd & Attal 2016 | Not found |

K is transferable only at the same m and n: its dimensions depend on m (WT99, p. 17,665). Converting
an area-based K to a discharge-based one needs a runoff rate (K_A = K_Q k_q^{m_Q}, Derived from WT99
eq. 7 and Whipple 2004, Table 3), and none of these values was measured on cells of tens of km.

### 4.2 Grid scale

- Zhang & Montgomery 1994 (Abstract): DEM grid size "significantly affects computed topographic
  parameters", between 2 and 90 m.
- Hergarten 2020a ("Rivers as linear elements", Read, p. 368): without hillslope transport the
  relief of small catchments depends on the resolution, but "the heights of the valley floors are,
  however, hardly affected by the spatial resolution", and the profiles of large rivers "become
  stable for δ → 0". His correction (eq. 15, p. 373: α = 1.508, β = 0.478) is for hillslope-coupled
  grids of fine resolution.
- Armitage 2019 (Read): a node-to-node MFD routing "significantly reduced" the resolution dependence
  of a model, at coarse resolution "where a single grid cell can be 1 km wide or more".
- Salles 2019 (Sect. 3.2.2) recommends MFD for global and continental runs.
- **Not found:** any published correction of slope or K for cells of tens of km.

A coarse cell flattens slopes and removes the small catchments, so a K taken from the field at 30 m
does not carry over to 15–60 km. This is why K is anchored on a measured rate instead (4.3).

### 4.3 The anchor: Earth's land-mean rate

| Value | Range | Source | Status |
| --- | --- | --- | --- |
| ¹⁰Be basin erosion, median 54 m/Myr | mean 218 ± 35 m/Myr, n = 1149 | Portenga & Bierman 2011, Results, "Drainage Basin Erosion Rates" | Read |
| ¹⁰Be outcrop erosion, median 5.4 m/Myr | mean 12 ± 1.3 m/Myr, n = 450 | Portenga & Bierman 2011, Results, "Outcrop Erosion Rates" | Read |
| Global large-river denudation 54 mm/kyr (141 t km⁻² yr⁻¹) | rivers covering 32 % of land, about 11 kyr | Wittmann et al. 2020, via EGU22 abstract doi:10.5194/egusphere-egu22-4535 | Secondary |

The basin mean (218 m/Myr) is biased towards the steep basins sampled: Portenga & Bierman state that
the grouping of studies introduces bias. The median of the basins and the large-river rate agree on
54 m/Myr.

**Calibration.** K is fitted so that the Earth reference world's land-mean detachment rate at the
start of the pass, the area mean of K Q^m S^n over its land, is 54 m/Myr. *Amended 2026-12-18 (#1350), after the pass merged (#635 PR 2, #1385, #1388):* the mean runs
over the land that erodes: perennial ice and the floors of depressions (a lake's, or an overflowing
one's) are left out, since the pass erodes neither (section 7.3), and the measured rate is one of
eroding basins (the user's decision, 2026-12-14). The sum is the solver's own, K Σ_k (Q w_k)^m S_k
over a cell's lower neighbours. What was searched and not
found: a K measured on discharge with m = 0.5 and n = 1 for a mixed lithology (4.1 holds lithology
ranges on area, a model's demonstration value and a model fit), and any K or slope correction for
cells of 15–60 km (4.2). The anchor is a rate, measured; the fitted K is a calibration against it.

**Per cell size.** Slopes measured on a grid are gentler the coarser the cells, so one K would erode
less on a coarse grid than on a fine one. K is therefore fitted once per cell size, at 15, 60 and
240 km, on the earth-like reference world, and interpolated between them (the user's decision,
2026-12-14, #635). Each world's own rain and relief then set its rate. *Amended 2026-12-18 (#1350), after the pass merged (#635 PR 2, #1385, #1388):* ln K is linear in
the logarithm of the cell size between the three sizes, and the nearest end holds outside them; no
source gives K against the cell size, so this form is a calibration too (the user's decision,
2026-12-15).

## 5. Gravity and the liquid

Whipple & Tucker 1999 (Read, page render checked), the unit stream power form:

```text
K = k_e k_w^{−a} k_q^{a(1−b)} f(q_s) ρ^a g^a          (eq. 10a)
m = a c (1 − b),   n = a                             (eqs. 10b, 10c)
```

and the shear-stress form K ∝ ρ^a g^{2a/3} (eq. 8b), n = 2a/3 (eq. 9b). Whipple 2004 (Read, Table 3,
p. 169) and Lague 2014 (Read, Appendix B, p. 56) write the same dependence through
k_t = ρ g^α C_f^{α/2} and, for Manning, k_t = g ρ_w N^{3/5}.

With stream power, n = a (eq. 10c), so n = 1 gives a = 1. A planet's K is Earth's scaled by

```text
K / K⊕ = (ρ_liquid g / (ρ_water,⊕ g⊕))^a,   a = 1
```

with ρ_liquid the density of the surface liquid and g the surface gravity. *Amended 2026-12-18
(#1350):* the pass erodes under liquid water only, so ρ_liquid is liquid water's density; other
liquids wait on their study (#1343).

**Assumption.** The ratio holds only if k_e (the bed's erodibility) and k_w (the width coefficient)
are the same as on Earth. No source read gives them for another planet or another liquid; the ratio
carries only the hydraulics.

## 6. Deposition: the ξ-q model and G

- **Davy & Lague 2009** (Abstract): the stream carries a mass balance; deposition happens over a
  transport length ξ(q), "the average travel distance of a particle in the flow before being trapped
  on topography". The model reduces to transport-limited or detachment-limited behaviour "depending
  on ξ. But it also may not." ξ(q) depends on the unit discharge, the settling velocity and "a
  dimensionless number" linked to the Rouse number.
- **Guerit et al. 2019** (Abstract): "The deposition term can be expressed as proportional to the
  sediment flux divided by a transport length. This length can be defined as the water flux times a
  scaling factor ζ." They rewrite it with a dimensionless coefficient G, estimated "from the slopes
  of rivers at the transition between a catchment and its fan", on 29 experimental systems and 68
  natural examples, in "a continuum from detachment-limited (G = 0) to transport-limited behavior
  (G > 0.4 from the studied examples)".
- **Hergarten 2020b** ("Transport-limited fluvial erosion", Read, Sect. 6): the "linear decline
  model"

  ```text
  E = f(A^θ S) − ψ(A) Q_s,   ψ(A) = G / A            (eqs. 28, 32)
  E = K A^m S^n / (1 + G)    at uniform equilibrium  (eq. 33)
  G = K_d / K_t                                      (eq. 43)
  ```

  "exactly the relation proposed by Davy and Lague (2009)", who call the coefficient Θ. At
  equilibrium slopes are steeper by (1 + G), "as already stated by" Yuan et al. 2019.
- **FastScape** (fastscapelib-fortran, Read: commit 45f9036b, `StreamPowerLaw.f90`): the step solved
  is

  ```text
  h^{t+Δt} = h^t + G · Qs_in · Δt / A − K Δt Σ_k (A w_k)^m ((h − h_k)/L_k)^n
  ```

  with deposition per unit area and time G·Qs/A, the same as Hergarten's ψ = G/A. Yuan et al. 2019
  is the paper behind it.

| G | Where | Status |
| --- | --- | --- |
| 0 (detachment-limited) to > 0.4 (transport-limited) | Guerit et al. 2019, abstract | Abstract |
| Median 1.6 (n = 1), from several natural river profiles | Hergarten 2020b, Sect. 6, citing Guerit et al. 2019 | Secondary |
| G > 1 called the "transport-limited regime" | X. Yuan, review of Hergarten 2020b (esurf-2020-39, AR1) | Secondary |

G is sourced from a field ratio of slopes, not fitted on the hypsometry. With G = 1.6 the net lowering
of a given relief is 1/(1 + G) ≈ 0.38 of the G = 0 run at equilibrium (eq. 33, Derived).

Here Q_s and Q are routed volumes. FastScape's A in G·Q_s/A is the precipitation-weighted drained
area (`StreamPowerLaw.f90`): the transport length grows with the water flux. Since the map's runoff
varies from cell to cell, A is weighted by runoff, A = Q/p̄, with p̄ the land-mean runoff of the world
(a definition): D = G·Q_s·p̄/Q, which is G·Q_s/A under uniform runoff. The user chose this form on
2026-12-14 (#635) over the bare drained area, which would let a large dry basin deposit too little.

## 7. Solver

### 7.1 Implicit stream power

Braun & Willett 2013 (Secondary, from Barnes 2018, Algorithm 6, and the FastScape source): nodes are
visited receivers first, so each receiver's height h_r is already at t + Δt; for n = 1 one step is
exact (Derived from the algorithm):

```text
h_i = (h_i⁰ + F h_r) / (1 + F),   F = K Δt A^m / L^n
```

a convex combination of h⁰ and h_r for F ≥ 0, which cannot overshoot below the receiver. Landlab's
FastscapeEroder calls the scheme "nominally implicit" and warns that transient accuracy depends on
Δt; the stability claim was not read in the primary source.

On multiple receivers (FastScape, Read, `StreamPowerLaw`, commit a5841094):

```text
h_i = (h_i^t + Σ_k F_k h_{r_k}) / (1 + Σ_k F_k),   F_k = K Δt (A_i w_k)^m / L_k
```

over the receivers lower than i at time t. For n ≠ 1 FastScape uses Newton with relaxation 0.875/n.
eSCAPE and goSPL (Salles 2019, eq. 6, p. 4168) solve the same MFD system as a matrix with PETSc.
Ordered by the priority-flood fill, every receiver comes before its donors, so with G = 0 the MFD
system is lower-triangular and one sweep solves it (Derived).

### 7.2 Gauss–Seidel with deposition

With G > 0 the deposition term depends on the sediment flux from upstream, which the sweep has not
computed yet. FastScape (Read, commit 45f9036b) iterates to a fixed point:

1. From the previous iterate of the sediment fluxes, raise each cell: h* = h^t + G·Qs_in·Δt/A.
2. Solve the implicit stream-power step in drainage order, from h*.
3. Recompute the eroded volume of each cell and carry it down in the same order, split by the MFD
   weights: the new Qs_in.
4. Repeat until RMS(h − h_prev) < tol_rel·max|h| + tol_abs, with tol_rel = 10⁻⁴, tol_abs = 10⁻⁴ and
   at most 100 iterations (`FastScape_ctx.f90`, l. 112–114, `nGSStreamPowerLawMax = 100`). With
   G = 0 the loop exits after one pass.

Convergence: Yuan et al. 2019, quoted by X. Yuan (Secondary): "the iterative method is proven to
converge unconditionally at least when G ≤ 1, but we show experimentally that this method can also
converge even if this condition is not satisfied", with an example at G = 10 (their Fig. 3a).
Hergarten 2020b (Read): the convergence rate does not depend on the grid size, slows "down strongly
for faster deposition", and costs about 2 iterations at G ≈ 0.01 and about 8 at G = 1.6 for n = 1.

*Amended 2026-12-18 (#1350), after the pass merged (#635 PR 2, #1385, #1388):*

- **The deposition's cap.** A cell's deposition over a step, G·Qs·p̄·Δt/Q (section 6), is at most
  the volume Qs·Δt reaching it over its area. FastScape has none; without it the term
  grows without bound where Q nears 0 under the mean runoff p̄, and the iteration diverged on desert
  cells (Q down to 10⁻²¹ m³ s⁻¹, heights past 10³⁸ m, earth-like seed 1 at 15 km). A departure
  (section 12).
- **Warm start.** Each of the 10 steps starts from the deposition the previous step converged on.
- **Under-relaxation.** At G = 1.6 the sweeps fall into a period-2 oscillation (#1351); from the
  second pass on, the deposition is ω times the new one plus 1 − ω times the last, ω = 1/2, a
  calibration (#1380, world engine 25; `docs/science/erosion.md`, "Calibrations"). The pass then
  takes 22 to 33 passes per world over its ten steps on the oracle's worlds at 15 km, against 38 to
  211 undamped; the 2–6 iterations of the probe (section 10.1) do not hold for the pass.
- The stopping rule stays FastScape's, on the largest absolute height, ocean depths included.

Hergarten's fully implicit direct scheme is D8 only: transport splitting "destroys the tree-like
topology of sediment fluxes". The design here (MFD and G) is therefore FastScape's.

### 7.3 Lakes and closed basins

- **FastScape** (Read): a node below its receiver's water level is a lake node; it gets h* only
  (deposition, no erosion), and its depth adds to its sill's lake volume. The sediment reaching the
  sill is spread over the lake after the iteration: each lake node rises by
  min(sediment, volume)/volume × its water depth, so the lake fills in proportion to depth; the
  excess passes on downstream. A code comment by J. Braun (18/11/2022) says this ensures "mass
  conservation in multi-minima cases".
- **Hergarten 2020b** (Read): in implicit transport-limited schemes "erosion of dams may be too fast
  then, so that the lifetime of lakes may be too short", and "this effect cannot be fixed easily in
  the fully implicit scheme".
- **Cordonnier, Bovy & Braun 2019** (Read): channel erosion tends "to remove depressions rather than
  deepen or add new ones"; without uplift, "all local minima are removed after the first time step"
  (Fig. 5b), with single-direction routing and no deposition.
- Earth's yardsticks: endorheic basins "cover a fifth of the Earth's land surface", 32.67 × 10⁶ km²
  (Wang et al. 2018, Read, first paragraph and Table 1); lakes of 10 ha and more cover 1.8 % of the
  land (Messager et al. 2016, Abstract).

An erosion pass is expected to reduce the closed depressions, by cutting their sills and by filling
them. Keeping Earth's endorheic share needs the water balance of the lakes (study 80, § 8.4), which
the erosion pass alone does not give. No source quantifies the share of depressions removed against
time in a landscape model.

*Amended 2026-12-18 (#1350), after the pass merged (#635 PR 2, #1385, #1388):* what the pass does with them:

- **Depression floors** (a closed lake's, or an overflowing one's) are neither eroded nor raised by
  the deposition.
- **Closed lakes** fill with the sediment reaching them in proportion to their depth, up to their
  spill level, as FastScape fills its lakes; the map's closed lakes have no outlet, so what exceeds a
  full lake within a step is lost, where FastScape passes it on downstream. A departure (section 12).
- **Overflowing depressions** pass all their sediment on, without filling. *Amended 2026-12-19 (#1415, world engine 28): they now fill with the sediment reaching them, up to their spill level, and pass the rest on, as FastScape's lakes do; see [study 90](90-open-lakes-and-the-reliefs-depressions).*
- **Perennial ice** receives deposition and is not eroded: the stream-power law is for rivers, and
  glacial erosion is #1340.

## 8. Duration τ

| Quantity | Value | Source | Status |
| --- | --- | --- | --- |
| Fluvial response time, Taiwan Central Range | "generally range from 0.25 to 2.5 Ma, depending on the non-linearity of the incision rule and the magnitude and type of perturbation", stated as minimum estimates | Whipple 2001 | Abstract |
| Response time, general | depends on climate, rock strength and the perturbation; "for typical drainage basin geometries the response time is relatively insensitive to the size of the system" | Whipple & Tucker 1999 | Abstract; the equation not read here |
| Postorogenic decay, detachment-limited stream power | "relatively short postorogenic decay times of 1–10 Myr" | Baldwin, Whipple & Tucker 2003 | Abstract |
| Lengthening factors | isostasy up to ×6, transport-limited ×2–3, threshold with stochastic floods about ×20 | Baldwin et al. 2003 | Abstract |
| Persistence of old orogens | relief kept "up to several hundred million years after tectonic activity has effectively ceased" | Egholm, Knudsen & Sandiford 2013 | Abstract |

The relief the pass starts from stands for a relief still being built: W2 lifts its orogens but does
not erode them while doing so. Run without uplift, the pass must stop at the time real relief takes to
readjust to a change, not at the time it takes to decay. That is the fluvial response time,
0.25–2.5 Myr (Whipple 2001), a minimum by its own statement. The decay time of 1–10 Myr (Baldwin et al.
2003) bounds it from above: past it, stream power removes most of the relief, which real orogens keep
through processes the pass does not model (isostasy, thresholds, landslides; Baldwin et al. 2003,
Egholm et al. 2013).

For n = 1 the response time of the law is the knickpoint travel time, τ_c = ∫ dx / (K A(x)^m) along
the trunk channel, from the kinematic wave celerity K A^m (Derived; not the equation of Whipple &
Tucker 1999, which was not read).

Erosion budget check (Derived): at 54 m/Myr, 2.5 Myr removes 135 m if the rate held; it falls as the
relief lowers and deposition returns part of it.

## 9. Hillslope diffusion

| Value | Source | Status |
| --- | --- | --- |
| D = 30 ± 15 cm²/yr = 0.003 m²/yr, Sc = 1.27 ± 0.1 (Oregon Coast Range) | Roering, Kirchner & Dietrich 1999, via Roering & Gerber 2005, eq. 1 and Fig. 2 caption | Secondary |
| Post-fire D = 110 ± 35 cm²/yr | Roering & Gerber 2005 | Read (preprint) |
| 10⁻³ < D < 10⁻² m²/yr | MIT OCW 12.163 notes (2004), not peer-reviewed | Read |

Comparison with the grid (Derived):

| D | τ | Diffusion length √(D τ) | 15 km cell | 60 km cell |
| --- | --- | --- | --- | --- |
| 0.003 m²/yr | 2.5 Myr | 87 m | 1/173 | 1/690 |
| 0.01 m²/yr (upper end of the notes) | 2.5 Myr | 158 m | 1/95 | 1/380 |

The time for diffusion to cross a cell, L²/D at D = 0.003 m²/yr, is 7.5 × 10¹⁰ yr at 15 km and
1.2 × 10¹² yr at 60 km, against τ = 2.5 Myr. Diffusion is negligible at the grid scale, and the pass
leaves it out.

## 10. Probe results

A throwaway probe (uncommitted, on 21353722) ran `world::build` on the oracle's draws, seeds 1–16, and
eroded the relief before the drainage: the implicit solver of section 7, n = 1, m = 0.5, MFD
receivers from the #408 routing, deposition G·Qs/A, closed lakes filled in proportion to depth, K
anchored on 54 m/Myr (4.3), the sea level placed back at the ocean share after erosion. Medians over
the seeds; lakes and closed basins are shares of land (#635, comment of 2026-12-13).

ETOPO 2022 (ice surfaces counted, computed on a 0.25° subsample): 56.0 % of the land under 500 m,
10.9 % above 2 km, 1.77 % above 4 km.

### 10.1 earth-like, 60 km

| Variant | < 500 m | > 2 km | > 4 km | Lakes | Closed | Mean lowering |
| --- | --- | --- | --- | --- | --- | --- |
| base | 26.9 % | 24.4 % | 7.6 % | 3.4 % | 40.4 % | 0 |
| τ 0.25 Myr, G 0 | 27.4 % | 24.2 % | 7.4 % | 3.2 % | 39.4 % | 11 m |
| τ 1 Myr, G 0 | 28.6 % | 23.4 % | 6.9 % | 2.6 % | 35.6 % | 44 m |
| τ 1 Myr, G 1.6 | 28.1 % | 23.7 % | 7.1 % | 3.0 % | 39.5 % | 28 m |
| τ 2.5 Myr, G 0 | 31.0 % | 22.2 % | 6.1 % | 1.8 % | 30.3 % | 104 m |
| τ 2.5 Myr, G 1.6 | 29.7 % | 22.8 % | 6.5 % | 2.6 % | 38.2 % | 68 m |
| τ 10 Myr, G 0 | 41.1 % | 17.1 % | 4.3 % | 0.8 % | 18.4 % | 327 m |
| τ 10 Myr, G 1.6 | 35.7 % | 19.2 % | 4.9 % | 1.7 % | 29.5 % | 207 m |
| τ 25 Myr, G 0 | 54.5 % | 12.4 % | 3.1 % | 0.6 % | 11.2 % | 558 m |
| τ 25 Myr, G 1.6 | 43.5 % | 15.7 % | 3.7 % | 1.1 % | 22.0 % | 370 m |
| τ 50 Myr, G 0 | 64.9 % | 8.9 % | 2.5 % | 1.1 % | 8.3 % | 727 m |
| τ 50 Myr, G 1.6 | 51.4 % | 12.8 % | 2.9 % | 1.0 % | 17.1 % | 521 m |

20 steps and 10 steps (τ 2.5 Myr, G 1.6) differ by under 0.3 point. The fixed point converged in 2–6
iterations.

*Amended 2026-12-18 (#1350), after the pass merged (#635 PR 2, #1385, #1388):* the step count of the rows above was not recorded, and the row "τ 2.5 Myr, G 1.6" (68 m,
lakes 2.6 %) matches neither run below. The probe of #635 (earth-like, oracle seeds 1 to 16, 60 km,
τ 2.5 Myr, G 1.6; #635's plan comment of 2026-12-14) lowered the land by 63.7 m with lakes on
2.4 % of the land at 10 steps, against 68.8 m and 2.3 % at 20 steps; 10 steps were kept (the user's
decision, 2026-12-14; `docs/science/erosion.md`, "Calibrations", "Time steps"). The pass needs
more iterations than the probe: some 25 per step from a cold start without the under-relaxation
(world engine 24), and 22 to 33 per world over the ten steps with it (section 7.2).

### 10.2 15 km (the oracle's grid)

| Archetype | Variant | < 500 m | > 2 km | > 4 km | Lakes | Closed | Cost per world |
| --- | --- | --- | --- | --- | --- | --- | --- |
| earth-like | base | 27.7 % | 22.6 % | 7.4 % | 9.2 % | 43.5 % | — |
| earth-like | τ 1 Myr, G 0 | 28.9 % | 21.6 % | 6.8 % | 6.9 % | 40.1 % | 20 s |
| earth-like | τ 1 Myr, G 1.6 | 28.5 % | 21.8 % | 6.9 % | 7.5 % | 42.5 % | 26 s |
| earth-like | τ 2.5 Myr, G 0 | 30.7 % | 20.4 % | 6.2 % | 5.6 % | 36.1 % | 20 s |
| earth-like | τ 2.5 Myr, G 1.6 | 29.6 % | 20.9 % | 6.5 % | 6.5 % | 41.4 % | 33 s |
| super-earth | base (10–11 seeds) | 9.2 % | 56.2 % | 38.0 % | 18.3 % | 63.3 % | — |
| super-earth | τ 2.5 Myr, G 0 | 12.4 % | 55.5 % | 38.1 % | 16.2 % | 67.5 % | 106 s |
| super-earth | τ 2.5 Myr, G 1.6 | 11.6 % | 56.5 % | 38.2 % | 16.2 % | 69.1 % | 344 s |

The other archetypes have no liquid water or no land, and the pass is skipped for them. ocean-world
has no land: the real pass must skip it before solving (the probe spent 29 s on nothing there).
*Amended 2026-12-18 (#1350):* the pass skips a world without land, or without sea, before reading
its climate. One
late-inflow case (#1313) in the whole run (earth-like, 15 km, τ 2.5 Myr, G 0).

### 10.3 Reading

- Durations from the literature move the hypsometry by a few points only: 0.25–2.5 Myr (Whipple 2001)
  and 1–10 Myr (Baldwin et al. 2003).
- Reaching the ETOPO shape at 60 km needs τ ≈ 25 Myr with G = 0, or more than 50 Myr with G = 1.6:
  10–20 times the sourced response time.
- At 15 km a sourced τ cuts the lakes from 9.2 % to 5.6–7.5 % of the land and the closed basins from
  43.5 % to 36–42 %. Earth: 1.8 % (HydroLAKES) and about 20 % (Wang et al. 2018).
- The pass about doubles the world build time at 15 km; on super-earth deposition triples it.

## 11. Decisions

Decided by the user on 2026-12-14 for #635 (track T1, #603):

- **Option (b).** The duration comes from the literature; K·τ is not calibrated on ETOPO. The land
  hypsometry stays far from Earth's, and that gap, with the tier-3 ETOPO assertion planned in #635,
  moves to #1340.
- **Law.** Detachment-limited stream power on discharge, E = K Q^m S^n, Q from
  `hydrology.discharge` (study 80), with ξ-q deposition D = G·Qs·p̄/Q, A weighted by runoff with p̄ the world's land-mean runoff
  (Davy & Lague 2009; Hergarten 2020b; Yuan et al. 2019; section 6).
- **m = 0.5, n = 1.** n = 1 is the FastScape convention, and the implicit step is exact; the
  measured n is a departure (section 12).
- **τ = 2.5 Myr**, the upper end of the fluvial response time (Whipple 2001). The decay time of
  1–10 Myr (Baldwin et al. 2003) is context.
- **G = 1.6**, Hergarten 2020b's median (range 0 to > 0.4 in Guerit et al. 2019's abstract).
- **K** anchored on Earth's initial land-mean detachment rate of 54 m/Myr (Wittmann et al. 2020;
  median of Portenga & Bierman 2011), a calibration per cell size on the earth-like reference world
  (4.3), and scaled by (ρ_liquid g)^a with a = 1
  (Whipple & Tucker 1999, eqs. 10a and 10c), k_e and k_w assumed unchanged (section 5).
- **No hillslope diffusion** (section 9).
- **Solver.** FastScape's implicit step over the MFD receivers in drainage order, inside a
  Gauss–Seidel fixed point on the sediment flux; tolerance 10⁻⁴ relative and 10⁻⁴ absolute, at most
  100 iterations (section 7.2). Closed lakes fill in proportion to depth up to their volume (section
  7.3). *Amended 2026-12-18 (#1350):* depression floors receive no deposition term; closed lakes
  are raised only by that filling (section 7.3).
- **Pipeline.** Relief, climate, erosion, the sea level placed back at the ocean share and the sea
  mask, the climate again on the eroded relief, then the surface.

*Amended 2026-12-18 (#1350), after the pass merged (#635 PR 2, #1385, #1388):* decided during the pass's pull requests:

- **The pass runs** on a world with a zonal climate, a surface where water can be liquid
  (`can_be_liquid`), a water cycle, a sea and land, and whose surface liquid is water (#1343: K is
  scaled by liquid water's density only); elsewhere the relief stays as drawn.
- **The deposition's cap**, at most the volume reaching a cell (section 7.2).
- **Ice and depressions**: perennial ice receives deposition without erosion; depression floors are
  neither eroded nor raised; closed lakes fill to their spill level, the excess lost (section 7.3).
- **K per cell size** fitted on the land that erodes (perennial ice and depression floors left out)
  and interpolated log-log, a calibration (4.3; the user's decisions, 2026-12-14 and 2026-12-15).
- **10 time steps** of 250 kyr (section 10.1).
- **ω = 1/2** under-relaxation of the deposition, a calibration (section 7.2, #1380).
- **One discharge and one first climate.** The pass routes the discharge through the same scale as
  the stored `hydrology.discharge` (`surface::discharge_scale`), and reads its first climate through
  the same chain as the stored climate (`build::steps_and_rain`), #1388.

## 12. Departures

- **n.** The measured slope exponent is above 1: n ~ 2 at steady state (Lague 2014, p. 41), n ∼ 1.3
  without diffusion to ∼ 2.3 with it in a global fit (Ruetenik et al. 2023). n = 1 keeps the implicit
  step exact and linear. With n > 1 steep reaches would erode faster relative to gentle ones.
- **τ against the hypsometry.** At τ = 2.5 Myr the land of earth-like worlds stays far from ETOPO
  (29.7 % under 500 m against 56.0 %, 22.8 % above 2 km against 10.9 % at 60 km). Fluvial erosion
  over a sourced duration does not explain the gap; it is followed in #1340 (the W2 relief amplitude,
  glacial erosion after Egholm et al. 2009, isostatic response), not calibrated away here.
- **The probe's mars-like line.** Its base line held lakes on 40 % of the land, from a world with no
  connected sea. *Amended 2026-12-18 (#1350):* the pass does not run on mars-like (no sea), so it
  checks nothing there; the line is the probe's.
- **K and the grid.** No published correction of K or of the slope for the cell size was found (4.2):
  the table per cell size (4.3) fixes the rate on the earth-like reference world only, and the
  interpolation between 15, 60 and 240 km is a calibration (the user's decision, 2026-12-15).
- **G above Yuan's proof.** G = 1.6 is past the G ≤ 1 where the fixed point is proven to converge; it
  converges in practice (Yuan et al. 2019 at G = 10; the probe in 2–6 iterations), and the iteration
  cap bounds it. *Amended 2026-12-17 (#1351, #1380):* at world engine 24 the Gauss–Seidel sweeps
  oscillate with a period of 2 past the proof and a step stops on one side of the oscillation; from
  world engine 25 the deposition is under-relaxed (ω = 1/2, a calibration). *Amended 2026-12-18
  (#1350):* the 2–6 iterations were the probe's; the pass settles in 22 to 33 passes per world, a
  few hundred to 1500 cells per step still stopping tens to a few hundred metres from the fixed
  point, and it converges only with the deposition's cap (section 7.2). See
  `docs/science/erosion.md`, "Calibrations".
- **The deposition's cap** (section 7.2). FastScape has none; the pass needs it to converge on desert
  cells. *Added 2026-12-18 (#1350).*
- **The lakes' sediment** (section 7.3). What exceeds a full closed lake within a step is lost, and
  overflowing depressions pass all their sediment on without filling. *Added 2026-12-18 (#1350).* *Amended 2026-12-19 (#1415): overflowing depressions now fill up to their spill level and pass the rest on (study 90).*
- **Ice.** Perennial ice is not eroded; glacial erosion is #1340. *Added 2026-12-18 (#1350).*
- **Rate anchor, net or gross.** 54 m/Myr is a measured denudation (net) rate, used for the
  detachment term alone, before deposition.
- **Gravity.** The (ρg)^a ratio assumes k_e and k_w unchanged on another planet and with another
  liquid (section 5).

## 13. What is left unread

- **Yuan et al. 2019**: the full text (Wiley, HAL hal-02136641 blocked): their convergence proof,
  their treatment of lakes and their G values. Read only through its abstract, X. Yuan's review of
  Hergarten 2020b and the FastScape code. *Amended 2026-12-17 (#1380):* Sect. 2 and Fig. 2 of the
  submitted manuscript on HAL have since been read (the diagonal-dominance proof, the max-change
  stopping rule, the iteration counts up to G = 2); their treatment of lakes is still unread.
- **Guerit et al. 2019**: the table of the 68 natural G values (HAL hal-02397925 blocked). The
  median 1.6 is Hergarten's reading of it.
- **Davy & Lague 2009**: the exact expression of ξ(q), and its equation number (Wiley, HAL blocked).
- **Whipple & Tucker 1999**: the response-time equation; this study used the abstract's statement
  and derived τ_c for n = 1 only.
- Also: Braun & Willett 2013 (read through Barnes 2018 and the code), Harel et al. 2016's K and n
  distributions, Wittmann et al. 2020's article (read through the EGU22 abstract), Fernandes &
  Dietrich 1997's diffusivities.

## Sources

Titles are given where the reports of this study read them; the other entries keep the authors, the
journal and the DOI.

1. Armitage, J. J. (2019). *Earth Surface Dynamics* 7, 67–75. doi:10.5194/esurf-7-67-2019. Read.
2. Baldwin, J. A., Whipple, K. X., Tucker, G. E. (2003). *Journal of Geophysical Research* 108(B3),
   2158. doi:10.1029/2001JB000550. Abstract only.
3. Barnes, R. (2018). arXiv:1803.02977. Read (Algorithm 6, Sect. 6–7).
4. Braun, J., Willett, S. D. (2013). *Geomorphology* 180–181, 170–179.
   doi:10.1016/j.geomorph.2012.10.008. Not read; via sources 3 and 10.
5. Cordonnier, G., Bovy, B., Braun, J. (2019). *Earth Surface Dynamics* 7, 549–562.
   doi:10.5194/esurf-7-549-2019. Read.
6. Davy, P., Lague, D. (2009). Fluvial erosion/transport equation of landscape evolution models
   revisited. *Journal of Geophysical Research* 114, F03007. doi:10.1029/2008JF001146. Abstract
   only.
7. Egholm, D. L., Nielsen, S. B., Pedersen, V. K., Lesemann, J.-E. (2009). Glacial effects limiting
   mountain height. *Nature* 460, 884–887. doi:10.1038/nature08263. Abstract only.
8. Egholm, D. L., Knudsen, M. F., Sandiford, M. (2013). *Nature* 498, 475–478.
   doi:10.1038/nature12218. Abstract only.
9. ETOPO 2022: NOAA National Centers for Environmental Information (2022). ETOPO 2022 15 Arc-Second
   Global Relief Model. doi:10.25921/fd45-gt74. Hypsometry computed on a 0.25° subsample.
10. FastScape: fastscape-lem/fastscapelib-fortran, `src/StreamPowerLaw.f90`, `src/FlowRouting.f90`,
    `src/FastScape_ctx.f90`, `src/FastScape_api.f90`, commits a5841094 (2023-05-26) and 45f9036b.
    Code read.
11. Gailleton, B., Mudd, S. M., Clubb, F. J., Grieve, S. W. D., Hurst, M. D. (2021). Impact of
    changing concavity indices on channel steepness and divide migration metrics. *Journal of
    Geophysical Research: Earth Surface* 126(10), e2020JF006060. doi:10.1029/2020JF006060. Read.
12. Guerit, L., Yuan, X. P., Carretier, S., Bonnet, S., Rohais, S., Braun, J., Rouby, D. (2019).
    Fluvial landscape evolution controlled by the sediment deposition coefficient: estimation from
    experimental and natural landscapes. *Geology* 47(9), 853–856. doi:10.1130/G46356.1. Abstract
    only.
13. Harel, M.-A., Mudd, S. M., Attal, M. (2016). *Geomorphology* 268, 184–196.
    doi:10.1016/j.geomorph.2016.05.035. EGU2015-1271 abstract read; values via source 23.
14. Hergarten, S. (2020a). Rivers as linear elements in landform evolution models. *Earth Surface
    Dynamics* 8, 367–377. doi:10.5194/esurf-8-367-2020. Read.
15. Hergarten, S. (2020b). Transport-limited fluvial erosion – simple formulation and efficient
    numerical treatment. *Earth Surface Dynamics* 8, 841–854. doi:10.5194/esurf-8-841-2020. Read
    (Sect. 6, eqs. 28–46), with the author's response to the reviewers (esurf-2020-39, AR1).
16. Hergarten, S. (2022). Theoretical and numerical considerations of rivers in a tectonically
    inactive foreland. *Earth Surface Dynamics* 10, 671–686. doi:10.5194/esurf-10-671-2022. Read.
17. Howard, A. D., Dietrich, W. E., Seidl, M. A. (1994). *Journal of Geophysical Research* 99(B7),
    13971. doi:10.1029/94JB00744. Abstract only.
18. Lague, D. (2014). *Earth Surface Processes and Landforms* 39, 38–61. doi:10.1002/esp.3462. Read.
19. Landlab documentation, `FastscapeEroder`. Read.
20. Messager, M. L., Lehner, B., Grill, G., Nedeva, I., Schmitt, O. (2016). Estimating the volume and
    age of water stored in global lakes using a geo-statistical approach. *Nature Communications* 7,
    13603. doi:10.1038/ncomms13603. Abstract only.
21. MIT OpenCourseWare 12.163 (2004), lecture notes "Hillslope evolution". Read; not peer-reviewed.
22. Mudd, S. M., Clubb, F. J., Gailleton, B., Hurst, M. D. (2018). How concave are river channels?
    *Earth Surface Dynamics* 6, 505–523. doi:10.5194/esurf-6-505-2018. Read.
23. Ruetenik, G. A., Jansen, J. D., Val, P., Ylä-Mella, L. (2023). *Earth Surface Dynamics* 11,
    865–880. doi:10.5194/esurf-11-865-2023. Read.
24. Portenga, E. W., Bierman, P. R. (2011). *GSA Today* 21(8), 4–10. doi:10.1130/G111A.1. Read.
25. Roering, J. J., Kirchner, J. W., Dietrich, W. E. (1999). *Water Resources Research* 35(3),
    853–870. doi:10.1029/1998WR900090. Abstract only; values via source 26.
26. Roering, J. J., Gerber, M. (2005). *Geology* 33(5), 349–352. doi:10.1130/G21260.1. Read
    (preprint).
27. Salles, T. (2019). eSCAPE. *Geoscientific Model Development* 12, 4165–4184.
    doi:10.5194/gmd-12-4165-2019. Read.
28. Salles, T., Husson, L., Lorcery, M., Hadler Boggiani, B. (2023). *Nature* 624, 115–121.
    doi:10.1038/s41586-023-06777-z. Read (Methods).
29. Stock, J. D., Montgomery, D. R. (1999). *Journal of Geophysical Research* 104(B3), 4983–4993.
    doi:10.1029/98JB02139. Abstract only.
30. Wang, J., Song, C., Reager, J. T., Yao, F., Famiglietti, J. S., Sheng, Y., MacDonald, G. M.,
    Brun, F., Müller Schmied, H., Marston, R. A., Wada, Y. (2018). Recent global decline in
    endorheic basin water storages. *Nature Geoscience* 11, 926–932.
    doi:10.1038/s41561-018-0265-7. Read (Europe PMC).
31. Whipple, K. X. (2001). *American Journal of Science* 301(4–5), 313–325.
    doi:10.2475/ajs.301.4-5.313. Abstract only.
32. Whipple, K. X. (2004). *Annual Review of Earth and Planetary Sciences* 32, 151–185.
    doi:10.1146/annurev.earth.32.101802.120356. Read (Table 3).
33. Whipple, K. X., Tucker, G. E. (1999). *Journal of Geophysical Research* 104(B8), 17661–17674.
    doi:10.1029/1999JB900120. Read (eqs. 2–10, Tables 1–2, page render checked); its response-time
    equation not read.
34. Wittmann, H., et al. (2020). *Earth-Science Reviews* 204, 103147.
    doi:10.1016/j.earscirev.2020.103147. Not read; value via the EGU22 abstract of the same group,
    doi:10.5194/egusphere-egu22-4535.
35. Yuan, X. P., Braun, J., Guerit, L., Rouby, D., Cordonnier, G. (2019). A new efficient method to
    solve the stream power law model taking into account sediment deposition. *Journal of
    Geophysical Research: Earth Surface* 124(6), 1346–1365. doi:10.1029/2018JF004867. Abstract
    only; quoted by X. Yuan in the review of source 15.
36. Zhang, W., Montgomery, D. R. (1994). *Water Resources Research* 30, 1019.
    doi:10.1029/93WR03553. Abstract only.
37. Leopold, L. B., Maddock, T. (1953). Not read; b = 1/2 via source 33, eq. 6.

Related studies: [80](80-flow-routing-and-runoff) (routing, runoff and lakes).
