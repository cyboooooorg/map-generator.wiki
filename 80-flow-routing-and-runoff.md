# 80. Flow routing, runoff, rivers and lakes on the cube-sphere grid

Issue #408 (track T1, #603): a literature study for the water's routing on the rewrite's grid, written before the code (CLAUDE.md, No invented data, rule 1). The reader's page is `docs/science/rivers-and-lakes.md`.

Study for the world engine's hydrology step: multiple-flow-direction (MFD) routing on an
8-neighbour equi-angular cube-sphere graph (7 neighbours at the cube corners, cells of
about 15 km with a 30 % area spread), after a priority-flood fill.

## How to read this study

Every value below is tagged with how it was read:

- **Read**: I read the primary text myself (full text, or the abstract when the claim is
  in the abstract). Page or equation numbers come from that text.
- **Secondary**: I could not read the primary paper (paywalled or blocked). The value comes
  from a named open paper or document that quotes it, and is cited to that document.
- **UNVERIFIED**: I could not read a source that states it. Do not use it as data until
  someone reads the original.

Text extracted from PDFs scrambled some equations and tables. I checked every table and
equation quoted below against a rendered image of the page: Prescott et al. 2025 Table 2,
Tarboton 1997 Table 2, Bradford et al. 2001 p. 3 and Moussa & Lhomme 2016 Table 1.

Papers I could not read (paywalled, or the open copy was blocked): Freeman 1991,
Quinn et al. 1991, Holmgren 1994 (abstract only), Zhou & Liu 2002 (abstract only),
Wilson et al. 2007 (abstract only), Erskine et al. 2006 (abstract only), Pilesjö & Hasan
2014 (abstract only), Garbrecht & Martz 1997, Zhang et al. 2001 and 2004 (abstracts
only), Fu 1981, Budyko 1974, Choudhury 1999, Montgomery & Dietrich 1988 and 1992 (1992
abstract only), Tucker et al. 2001, Yamazaki et al. 2019 (only the dataset's web page),
Hyväluoma 2017 (abstract only).

## 1. MFD partition formulas, exponents, and tests

### 1.1 Formulas

**Quinn et al. 1991 (MFD-Quinn).** Secondary, from Qin et al. 2007 (eq. 1, p. 445). The
fraction sent to neighbour i is

```text
d_i = (tan β_i)^p · L_i / Σ_{j=1..8} (tan β_j)^p · L_j      (over downslope neighbours)
```

Here tan β_i is the slope to neighbour i and p = 1 in Quinn et al. 1991. L_i is the
"effective contour length". Qin et al. 2007, p. 445: "The value of Li is 0.5 for pixels in
cardinal directions and 0.354 for pixels in diagonal directions (Quinn et al., 1991)". The
values are in cell-size units. 0.354 ≈ √2/4, the length of the diagonal facet (my
arithmetic). Qin et al. 2007 add, citing Chirico et al. 2005: "the Li value should be
uniform for both cardinal and diagonal directions when SFD or D∞ … is applied".

**Freeman 1991 (MFD-Freeman).** Secondary. RichDEM documentation (Barnes), "Flow Metrics":
`f_i = max(0, β_i^p) / Σ_{j∈N} max(0, β_j^p)`, with "Freeman recommends choosing
p ≈ 1.1". There is no contour-length factor. Prescott et al. 2025 eq. 6 gives the same
form, `f_i = S_i^p / Σ_{i=1..8} S_i^p`, with S_i = 0 for upslope neighbours and "the
default value of p is 1.1". On the evidence, Prescott et al. 2025 (p. 240) say: "Freeman
(1991) advised using an exponent of 1.1 … based on a trial-and-error minimization of the
directional bias of his algorithm (his Fig. 4). He found that, for the outer-facing cone
test case …, values of p higher than 1.1 bias flow towards the cardinal and ordinal
directions of the grid, while values of p smaller than 1.1 bias flow away from the
cardinal and ordinal directions." Qin et al. 2007, p. 448: "Freeman (1991) proposed p=1.1
as the best value after he analysed the instances of p being 1, 1.1, and 1.25." Freeman's
own wording, and whether S_i divides the diagonal drop by √2·Δx, are UNVERIFIED. The
original is a CSIRO open copy (doi:10.25919/h67s-0n43), which returned 403 to automated
fetches.

**Holmgren 1994.** Read (abstract): "This study defines a computationally simple
distribution function, where the converging nature (x) can be altered. A material of
reference flow distributions was produced through simulation in four elevation models …
Optimum values on x were found, which suggest that the flow distribution from a grid cell
should be weighted with the slope gradient raised to the power of 4–6." The abstract says
the reference distributions came from simulated groundwater flow: "When pathways for
groundwater flow are defined …". Formula, secondary (RichDEM):
`f_i = (tan β_i)^x / Σ_j (tan β_j)^x` for tan β > 0. "As x → ∞, this method approximates
the D8 method." Whether Holmgren keeps Quinn's L_i weights is UNVERIFIED. Qin et al. 2007
(p. 448) add: "Both Holmgren (1994) and Quinn et al. (1995) recommended p=10 for modelling
the single directional flow."

**Quinn et al. 1995 (variable exponent).** Secondary, from Qin et al. 2007 eq. 2 (p. 446):
`p = (A/thresh + 1)^h`. A is the precomputed accumulation, thresh a channel-initiation
threshold and h a positive constant.

**Qin et al. 2007 (MFD-md).** Read. Equation 5 (p. 450) is Quinn's equation 1 with the
exponent replaced by f(e). Equation 3 (p. 449) is linear between bounds:

```text
f(e) = p_l                                         if e ≤ e_min
f(e) = (e - e_min)/(e_max - e_min) · (p_u - p_l) + p_l   if e_min < e < e_max
f(e) = p_u                                         if e ≥ e_max
```

e is "the tangent value of the maximum downslope gradient". With p_l = 1.1 (Freeman),
p_u = 10 (Holmgren and Quinn 1995), e_min = 0 and e_max = 1 (tan 45°), equation 4 (p. 449)
is `f(e) = 8.9 × min(e, 1) + 1.1`. The authors call the bounds "slightly arbitrary"
(p. 449). Qin keeps Quinn's L_i = 0.5 / 0.354 "for the convenience of comparing"
(p. 445).

### 1.2 Diagonal weighting, summarised

| Method | Slope term | Contour or width factor | Source status |
| --- | --- | --- | --- |
| Quinn 1991 | tan β (drop / distance) | L = 0.5 cardinal, 0.354 diagonal | Secondary (Qin 2007) |
| Freeman 1991 | S^1.1 | none | Secondary (RichDEM, Prescott 2025) |
| Holmgren 1994 | (tan β)^x, x = 4–6 | UNVERIFIED | Abstract read |
| Qin 2007 | (tan β)^f(e), f in [1.1, 10] | Quinn's L | Read |

Hyväluoma 2017 (IJGIS 31, 2272), abstract read: "isotropy of flow routing algorithms can be
significantly improved by introducing a numerical parameter resulting in adjustable
weighting for cardinal and diagonal directions in flow routing. The actual value of this
parameter depends on the used flow routing method." Prescott et al. 2025 (p. 241) report
that Hyväluoma found "rotational invariance was at a maximum for values [of p] near 1 and
steadily declined … as p increased", and that "MFD with p equal to 3 resulted in
substantial grid orientation dependence" (p. 250). The best weight values are UNVERIFIED
because the full text was not read.

### 1.3 Tests against analytic surfaces

**Tarboton 1997, Table 2 (p. 316). Read; checked on the rendered page.** Outward cone,
inward cone and plane. "MS" is the Quinn et al. 1991 MFD. Columns are bias = mean(A − Â)
and MSE = mean((A − Â)²), with A the true area; units are not stated in the table.

| Method | Out-cone bias | Out-cone MSE | In-cone bias | In-cone MSE | Plane bias | Plane MSE |
| --- | --- | --- | --- | --- | --- | --- |
| D8 | −0.13 | 2.13 | 1.76 | 118.88 | −0.17 | 0.065 |
| MS (Quinn) | −0.81 | 0.69 | −1.07 | 5.70 | −1.37 | 2.065 |
| DEMON | −0.37 | 0.17 | −0.37 | 19.23 | −0.40 | 0.161 |
| D∞ | −0.13 | 0.20 | 1.87 | 30.58 | −0.17 | 0.065 |

Tarboton (p. 316): "the grid direction bias introduced by D8 … is responsible for the large
mean square error (MSE) on the cone surfaces. Curiously, D8 does well for the plane because
… [it] had … been aligned with the grid." The plane was aligned with the grid.

**Prescott et al. 2025, Table 2 (p. 248). Read; checked on the rendered page.** 101 × 101
grid, Δx = 1 m, plane rotated 30° from a cardinal direction, cones of radius 50 m. MFD is
Freeman's with p = 1.1. Errors are on specific contributing area a, in metres:

| Case | MFD mean abs. error | MFD mean bias | D∞ mean abs. error | D∞ mean bias |
| --- | --- | --- | --- | --- |
| Plane oriented 30° | 3.55 | 1.28 | 7.51 | −7.50 |
| Outer-facing cone | 0.33 | 0.25 | 2.75 | −2.62 |
| Inner-facing cone | 2.24 | 2.17 | 6.40 | −2.79 |

Text (p. 247): along the cardinal and ordinal directions, D∞ values "are approximately 25 %
larger than the analytic solution … and lower everywhere else". For the outer cone, MFD
"overpredicts a values by less than 5 % everywhere". Fig. 1: rotating a real hillslope by
30° gives "more than a factor of 2 of difference in predicted a values using D∞", and "The
same rotation has almost no effect with MFD". The analytic solutions (eqs. 1–2, p. 241):
outer cone a = Δx + r/2; inner cone a = (ρ² − r²)/(2r).

**Qin et al. 2007, Table 1 (p. 453). Read.** Zhou & Liu's (2002) four surfaces at 1 m;
RMSE of specific catchment area (SCA) error per cell size (eqs. 6–7):

| Method | Ellipsoid | Inverse ellipsoid | Saddle | Plane |
| --- | --- | --- | --- | --- |
| D8 | 65.76 | 1906.44 | 125.05 | 96.02 |
| MFD-Quinn | 6.60 | 500.51 | 109.78 | 412.45 |
| MFD-md | 6.09 | 431.61 | 97.01 | 39.77 |

Qin's note on the plane (p. 453): "MFD-Quinn yields the highest error because MFD-Quinn
does not accurately model the flow on the steeper terrain."

**Zhou & Liu 2002.** Read (abstract): the method uses ellipsoid, inverse ellipsoid, saddle
and plane surfaces with analytic SCA. The paper's own error tables are UNVERIFIED (not
read).

**Pilesjö & Hasan 2014 (TFM).** Read (abstract): tested on mathematical surfaces against
eight other algorithms; "the TFM algorithm produced the closest outcomes to the theoretical
values". The numbers are UNVERIFIED.

**Wilson et al. 2007** (Read, abstract) and **Erskine et al. 2006** (Read, abstract) use
real DEMs, not analytic surfaces. Wilson: "two single flow-routing algorithms (Rho8, D8)
produced poor results". Erskine: differences between algorithms "were greatest along ridges
and side slopes", and "Multiple-direction algorithms (MFD, DEMON, and D∞) … are
recommended … for 5- and 10-m grids".

### 1.4 Irregular and spherical grids

- **Braun & Sambridge 1997** (Read, abstract): landscape evolution on "any irregular
  distribution of points in a plane", using natural neighbours from computational
  geometry. Routing on the irregular mesh is in the full text (UNVERIFIED).
- **Tucker et al. 2001 (CHILD, TINs)**: not read. UNVERIFIED.
- **goSPL** (Salles et al., JOSS 2020, "Global Scalable Paleo Landscape Evolution").
  Read, from the documentation's "River Discharge" page. It runs on unstructured meshes and
  states that with single-direction flow "the emergent flow network [is] highly sensitive to
  the underlying mesh geometry … most dendritic shape of obtained stream networks is often
  an artefact of the surface triangulation". Its MFD "can vary from 1 (i.e. SFD) up to 6",
  with weights "proportional to the slope" that sum to one. Accumulation is solved
  implicitly, after Richardson et al. 2014. The exact weight formula is not given on that
  page.
- **Priority-flood** (Barnes et al. 2014b, abstract, read): "The algorithm can work on
  irregular meshes as well as 4-, 6-, 8-, and n-connected grids."
- No source found that calibrates the MFD exponent or contour weights on a cube-sphere or
  icosahedral grid. Open.

### 1.5 Recommendation and what is left to decide

- The family's partition is `f_i = w_i · S_i^p / Σ_j w_j · S_j^p` over downslope
  neighbours. On our grid, S_i should be the drop divided by the true centre-to-centre
  distance, and w_i a flow width taken from the real shared edge length. The 0.5 / 0.354
  values belong to a square grid and do not carry over. This is my inference from Quinn's
  definition of L as an effective contour length, and Chirico et al. 2005 is cited (via Qin)
  for flow width. Unequal cell areas also need the accumulated quantity to be a volume
  (runoff × cell area), not a cell count.
- Exponent: p = 1.1 (Freeman) is the only value with published evidence against
  grid-direction bias (Freeman's cone; Hyväluoma's rotation tests via Prescott). Holmgren's
  x = 4–6 was fitted to simulated groundwater flow and concentrates flow, at the cost of
  orientation dependence (Prescott, citing Hyväluoma). For ice caps and other near-flat
  ground, where banding is the problem, the evidence favours a low p.
- Left to decide: a fixed p = 1.1, or Qin's slope-adaptive 1.1 → 10. The adaptive bounds
  are "slightly arbitrary" and were not re-tested for orientation bias; Prescott suspects
  they suffer from it. Also left: whether to run a rotation-invariance test of our own
  (a cone and a tilted plane, rendered on the cube-sphere) as the tier-1 check.

*Amended 2026-12-18 (#1303):* the flow width was measured and not adopted. On a throwaway probe
(cone and tilted plane of Prescott et al. 2025 at 128 and 256 cells a side, placed at a face
centre, mid-edge, three quarters to the edge, 8 cells from a cube corner and at the corner),
weighting each share by the shared edge length (diagonal neighbours, which share only a point,
weighted 0) or by a Quinn-like width (diagonals 0.354/0.5 of the mean side, a square grid's ratio)
did not help: the shared edge made the cone's error and the plane's banding worse at every place,
and the Quinn-like width made them worse at the face centre and, elsewhere, lowered some errors
without reaching Prescott's bounds (mid-edge, 256: cone MAE/mean 0.085 against 0.093, plane 0.103
against 0.146). At 256, face centre, the cone's MAE/mean went from 0.017 to 0.214 (edge) and 0.045
(Quinn-like). Shared edges range from 0.83 to
1.17 of a cell's mean side. Without a width the routing already misses Prescott's bounds away from
the face centre (at 256: cone MAE/mean 0.093 at mid-edge; over-prediction 467 % at a cube corner and 492 % eight
cells from it),
whatever the weight: that error is followed in #1396 (*amended 2026-12-26:* its cause is the cells' shape, measured in [the issue's comments](https://github.com/cyboooooorg/map-generator/issues/1396); no remedy is chosen yet). On the earth-like reference world at 60 km,
the perennial ice (11 % of its land) gives 1.6 % of the water reaching the sea; Fu's runoff keeps
running off the ice (`docs/science/rivers-and-lakes.md`, "Where it departs from the science").

## 2. Grid-alignment artefacts (stripes, banding)

Sources that document or measure them:

- **Qin et al. 2007** (Read, p. 454), on a real 10 m DEM: D8 gives "a large number of
  narrow and parallel lines with higher accumulation values"; MFD-Quinn "has a much
  smoother spatial distribution … in the low relief areas".
- **Tarboton 1997** (Read, p. 316): on a plane not aligned with the grid, "The D8 method
  gives straight lines following grid lines. MS has dependence from a broad area". D8 grid
  bias dominates the cone MSE (Table 2 above).
- **Prescott et al. 2025** (Read): a D∞ bias of about 25 % along the cardinal and ordinal
  directions on the outer cone (p. 247); a factor-of-2 change of D∞ under a 30° rotation,
  with almost none for MFD (Fig. 1). They say Freeman introduced p "not as a means to
  modify the degree of flow convergence and divergence but rather as a means of correcting
  for the tendency of flow to be biased towards or away from the cardinal and ordinal
  directions of the grid" (p. 250).
- **Hyväluoma 2017** (Read, abstract): flow accumulation maps "depend strongly on the grid
  orientation, especially if flow routing methods with low dispersion are used". The paper
  presents "a systematic approach for analysing the rotational invariance of flow
  accumulation calculations".
- **Barnes et al. 2014a** (Read, p. 2): on flats, "Using only the gradient towards lower
  terrain results in parallel flows … parallel flow patterns are uncommon in nature".
- **Fairfield & Leymarie 1991**, secondary (Prescott, p. 241): "documented the inability of
  D8 to capture flow directions correctly when surfaces were not oriented with the grid".
  Their Rho8 picks a random receiver with probability weighted by slope (RichDEM). The
  original was not read.

Statistics used to quantify it, from what I read:

- Error against analytic a: mean bias, MSE and mean absolute error (Tarboton Table 2,
  Prescott Table 2), and RMSE (Qin eq. 7).
- The cumulative frequency–size distribution of a (Prescott Fig. 3).
- Error maps showing cardinal and ordinal rays (Prescott Fig. 2).
- Rotation tests: the same surface at several grid orientations (Hyväluoma 2017, Prescott
  Fig. 1). Hyväluoma's exact metric is UNVERIFIED.
- No source found that uses a flow-direction histogram as the statistic. A histogram of
  partition-weighted flow directions against the analytic aspect is my suggestion, not a
  published metric.

**Recommendation and what is left to decide.** Use analytic surfaces with known a (cone
a = Δx + r/2 and a plane tilted off the grid axes) placed at several positions and
orientations on the cube face, including across a face edge and at a corner. Compare
against the analytic a with Prescott's mean absolute error and bias. Still to decide: the
acceptance bound. Freeman's MFD on a square grid gives less than 5 % over-prediction on the
outer cone, which could serve as a reference value, but there is no published bound for a
cube-sphere grid.

## 3. Flats

**Barnes, Lehman & Mulla 2014a.** Read (arXiv 1511.04433, the accepted manuscript; C&G 62,
128–135).

- Method (§2.1–2.5): (1) find the flats' high-edge and low-edge cells and label each flat
  by flood fill from the low edges; (2) breadth-first search inward from the high edges,
  which gives the hop distance from higher ground, then inverted using the flat's maximum;
  (3) breadth-first search from the low edges, adding **2 ×** the hop distance towards
  lower ground. "By giving the gradient towards lower terrain twice the weight as the
  gradient away from higher terrain, all ambiguities are eliminated and convergent flow
  patterns produced" (Fig. 3 caption); (4) re-run the flow-direction method on the flat
  cells using the mask.
- The DEM is left unaltered: "the improved algorithm generates an elevation mask which is
  used to determine flow directions; the DEM's elevations themselves are left unaltered"
  (p. 3).
- Flats with no outlet are flagged and refused (p. 3). The algorithm runs in O(N), against
  O(N^{3/2}) for G&M (abstract).
- Works with MFD: "Flow directions can be determined using D8, D∞ [Tarboton, 1997], or any
  other such method" (§2.5). Qin et al. 2007 (p. 454) used the related Martz & Garbrecht
  1998 flat treatment before their MFD.
- Works on any neighbour graph: steps 1–3 are breadth-first searches over "neighbors", and
  the paper calls the result the "D8 distance" (§2.4). On another graph it becomes the hop
  distance on that graph. That this carries over unchanged is my inference; the paper only
  shows D8 grids.

**Garbrecht & Martz 1997.** Not read. Secondary, from Barnes 2014a (p. 2–3): G&M superimpose
a gradient away from higher terrain and one towards lower terrain, applied by "adding
increments of 10^−5 to the DEM's elevations". This can create new flats (Fig. 3c) that need
"iterative application … using ever-smaller increments", with possible "loss of
significance".

**Epsilon variant of priority-flood (Barnes et al. 2014b, §7.1, Alg. 3).** Read.

- Depressions are filled so that each cell is on an "ε-descending path with ε > 0", using
  `NextAfter` rather than a fixed ε.
- Drawbacks, quoted from p. 12: "If too small an ε is used, then adding it to a cell may
  produce no change in its elevation; if too great an ε is used, then large depressions may
  be converted into mesas rising above the surrounding landscape". Also: "it is still not
  possible to guarantee that Alg. 3 will behave correctly in situations where a DEM's
  precision approaches that of its storage data type". The algorithm raises a warning when
  a filled cell rises above the pit's outlet level.
- Barnes 2014b (p. 13) points to the flats algorithm as the alternative: "use Priority-Flood
  to fill the DEM's depressions and a secondary algorithm to resolve the flat surfaces".
- The ε-fill grows elevation outward from the outlet only, so it is a gradient towards
  lower terrain alone, which Barnes 2014a says gives parallel flow. Connecting the two
  papers this way is my inference.

**Recommendation and what is left to decide.**

- Keep the plain priority-flood fill (ε = 0). Resolve flats with Barnes 2014a's two
  breadth-first searches on the cube-sphere neighbour graph, and route MFD on the flat
  cells using the mask values as a pseudo-elevation.
- Left to decide:
  - the slope scale given to one mask increment. MFD weights depend on slope ratios, so
    either measure distances in hop counts inside a flat or use true edge distances
    (unequal cells);
  - whether ice-cap surfaces, which have a real tiny gradient, get the flat treatment at
    all, or only exact ties do.

## 4. Runoff to accumulate: Q = P − AET from annual P and PET

**Equations.** Read: Moussa & Lhomme 2016, Table 1 (p. 4868), checked on the rendered
page. Φ = Ep/P.

```text
Budyko (1974):          E/P = { Φ tanh(1/Φ) [1 − exp(−Φ)] }^(1/2)
Fu (1981), Zhang 2004:  E/P = 1 + Φ − (1 + Φ^ω)^(1/ω)
Zhang et al. (2001):    E/P = (1 + wΦ) / (1 + wΦ + Φ^(−1))
Turc–Mezentsev, Yang:   E/P = Φ (1 + Φ^λ)^(−1/λ)
```

Choudhury 1999's form is listed with Mezentsev and Yang as `E/P = 1/[1 + (1/Φ)^n]^(1/n)`.
Read: HESS 22, 6087 (2018), Table 1, row 5. Runoff is Q = P − E under steady state.

**Parameter values and fitting data.**

- **Fu ω.** "The original formulation introduced by Budyko (1956, 1974) is best represented
  by setting ω = 2.6 (Zhang et al., 2004)". Read: Greve et al. 2016, manuscript eq. 1 and
  text. Zhang et al. 2004 (Read, abstract) fitted "over 470 catchments worldwide with
  long-term records of precipitation, potential evapotranspiration, and runoff". Their
  result: "mean absolute error … 54 mm … explain 89% of the variance". The fitted ω range
  per vegetation class is UNVERIFIED; only the abstract was read.
- **Zhang et al. 2001 w.** Read (abstract): "over 250 catchments worldwide", "a simple
  two-parameter model", "mean absolute error … 42 mm or 6.0%". Values read in Bradford,
  Zhang & Hairsine 2001 (CRC for Catchment Hydrology Report 01/8, p. 3, eqs. 3–4; Zhang is
  a co-author), checked on the rendered page:
  - forest: **w = 2.0**, E0 = 1410 mm;
  - non-forest (grass, crops): **w = 0.5**, E0 = 1100 mm;
  - mixed cover: ET weighted linearly by forest fraction f (eq. 2).

  The fitting catchments "varied from less than 1 km² to 6×10⁵ km² and … span a variety of
  climates". w is called "the plant available water coefficient". The E0 values are fixed
  potential-ET values from that study (they look Australian); our engine would supply its
  own PET.
- **Choudhury 1999.** The exponent value (α = 1.8 for river basins, from a search snippet
  of the abstract) is **UNVERIFIED**: the abstract page returned 403 and no open copy was
  found.
- **Budyko 1974**: no free parameter. The book was not read; the equation is cited via
  Moussa & Lhomme.

**Time step.**

- "The Budyko functions … are valid on long timescales under steady-state conditions"
  (Moussa & Lhomme 2016, abstract).
- Steady state "is generally a valid assumption at mean annual scales"; "At monthly time
  scales, changes in terrestrial water storage … are by no means negligible" (Greve et al.
  2016, §2 and §5).
- Zhang et al. 2008 extended the framework to monthly steps "but includes four additional
  parameters that require extensive calibration" (Greve et al. 2016, citing Zhang et al.
  2008, J. Hydrol.). Not read directly.
- Monthly versions need a storage term ΔS (Moussa & Lhomme; Greve; Chen et al. 2013;
  Du et al. 2016).

**Recommendation and what is left to decide.**

- Use the Fu form on the **annual** P and PET of each cell, with Q = P − E and Q ≥ 0 by
  construction. Do not apply it month by month without a storage model.
- Left to decide:
  - ω: a single global value (2.6, Budyko-equivalent, sourced via Greve citing Zhang 2004),
    or a land-cover-dependent one. Zhang 2001's w = 2.0 / 0.5 is the only class-dependent
    pair I could verify, and it belongs to the Zhang 2001 form, not Fu's;
  - whether to read Zhang 2004 in full for the ω per class.
- Note: Budyko-type functions are fitted on catchment means. Applying them per 15 km cell
  is an extrapolation that no source here tests.

## 5. Channel initiation and river display threshold

- **Montgomery & Dietrich 1992.** Read (abstract): an "empirically defined topographic
  threshold associated with channel head locations also defines the border between
  essentially smooth, undissected hillslopes and the valley bottoms". This sets "a finite
  scale to the landscape". The threshold values (area–slope relation) are UNVERIFIED.
  **Montgomery & Dietrich 1988** (Nature 336, 232): not read. UNVERIFIED.
- **Tarboton, Bras & Rodriguez-Iturbe 1991.** Read.
  - Procedure (p. 84): "1. Pit removal …; 2. Calculation of the accumulated area matrix;
    3. Define channels as pixels exceeding an accumulated area threshold."
  - Criterion (abstract): "extract the highest resolution (highest drainage density)
    network that satisfies scaling laws". These are the constant drop law and the break in
    slope–area scaling, tested on 21 USGS 30 m DEMs.
  - The threshold is found per DEM. Example: "accumulation area greater than 300 pixels for
    the CALD data set, which was the support area identified by the constant drop
    procedure" (p. 94). That is 300 × 900 m² = 0.27 km² (my arithmetic).
  - These are hillslope-scale channel heads, far below a 15 km cell.
- **HydroRIVERS (Lehner & Grill 2013).** Read in the HydroRIVERS Technical Documentation
  v1.0 (2019, §2.1):
  - "streams have been defined to start at all pixels where the accumulated upstream
    catchment area exceeds **10 km²**, or where the long-term average natural discharge
    exceeds **0.1 cubic meters per second**, or both". This is on a 15 arc-second grid,
    about 500 m.
  - Smaller streams "were not extracted as they are increasingly unreliable".
  - The attribute ORD_FLOW gives logarithmic discharge classes (§3.2): "order 1 … ≥ 100,000
    m³/s; order 2 … ≥ 10,000 m³/s and < 100,000 m³/s; … order 9 … ≥ 0.001 m³/s and < 0.01
    m³/s".
- **MERIT Hydro (Yamazaki et al. 2019).** Read only from the dataset page (now at
  global-hydrodynamics.github.io/MERIT_Hydro). The upstream-area layer has no general river
  threshold. "drainage pixels are defined as those with an upstream area greater than
  0.5 km²", but only for its HAND layer. The paper's own thresholds are UNVERIFIED.

**Recommendation and what is left to decide.**

- A 15 km cell (about 225 km²) is already larger than HydroRIVERS' 10 km² area threshold,
  so the area criterion alone would mark every land cell.
- The 0.1 m³/s discharge criterion over one 225 km² cell equals a runoff of
  0.1 × 3.156×10⁷ s / 2.25×10⁸ m² ≈ **14 mm/yr** (my arithmetic). Cells generating more
  than that would start a river by themselves.
- A display threshold is therefore a definition, not a physical channel head. The best
  sourced option is a discharge threshold expressed in ORD_FLOW classes: draw rivers from a
  chosen class upward, for example ≥ 10 m³/s, and scale line width by class.
- Left to decide: which class is the minimum drawn at 15 km, and whether the 240 km test
  grid uses the same class.

## 6. Lakes vs sea

- **HydroSHEDS Technical Documentation v1.4** (Read, §3.1.2):
  - "Since land close to the shoreline can also be 0 or even negative, using elevation alone
    as a criterion does not allow for a clean identification of the ocean shoreline."
    The ocean mask came from the SRTM Water Body Data (SWBD).
  - Connectivity rule: "All detached ocean surfaces (e.g. small estuaries entirely surrounded
    by land cells) were treated as land and their elevation values were retained".
- **HydroSHEDS sinks** (Read, §3.3):
  - "Sinks deeper than 10 meters and larger than 10 km² were highlighted as 'potential'
    natural sinks", then inspected by hand and "seeded" with a no-data cell or rejected.
  - Over 16,000 natural sinks were found. The doc calls the process "subjective".
  - The mask grid MSK uses "1 = land, 2 = ocean sink, 3 = inland sink" (§5.6). HydroRIVERS
    carries an ENDORHEIC flag, "basins without surface flow connection to the ocean".
- **MERIT Hydro** (Read, dataset page): the flow-direction codes are −9 "undefined (ocean)",
  −1 "inland depression", 0 "river mouth".
- **HydroLAKES** (Read: Technical Documentation v1.0 §1; Messager et al. 2016):
  - "all lakes with a surface area of at least 10 ha", "including the Caspian Sea".
  - "40.2% [of stored lake volume] is contained in the Caspian Sea".
  - So the largest below-sea-level water body is classed as a lake in the reference
    dataset.
- No source read states a rule for the Dead Sea or the Qattara Depression specifically:
  UNVERIFIED. They fall under the generic inland-sink rule above.

**Recommendation and what is left to decide.**

- The rule "a sub-waterline pit not connected to the sea is a lake, never ocean" matches the
  datasets:
  - ocean is defined by connection to the ocean body, not by elevation (HydroSHEDS §3.1.2);
  - detached water bodies are land or lakes;
  - the Caspian is a lake (HydroLAKES).
- Two sourced numbers exist, both from mapping practice: a 10 ha minimum lake area
  (HydroLAKES) and the 10 m depth and 10 km² area screen for candidate natural sinks
  (HydroSHEDS). Neither is a physical law.
- Left to decide:
  - the connectivity graph used for "connected to the sea": 8-neighbour, or edge-sharing
    only, so that diagonal leaks across a coastline count or not;
  - whether a minimum area applies. At 15 km, one cell is already far above 10 ha, so no
    minimum is needed from the datasets;
  - whether an inland pit always becomes a lake, or only when the water balance (P − E over
    its basin against evaporation from its surface) can fill it. No source here covers
    that; it is a separate study (closed-basin lake level).

## 7. Decisions, and the answer to study 03 § B

Decided by the user on 2026-12-12 for #408 (track T1, #603):

- Routing: Freeman's MFD, p = 1.1, no contour-length factor, slope over the great-circle distance between cell centres (sections 1.1 and 1.5). The flow-width option of section 1.5 (the shared edge length) is set aside: Freeman's own form is the one Prescott et al. 2025 measured.
- Depressions: priority-flood without epsilon (section 3). Flats: Barnes, Lehman & Mulla 2014a, with one departure: both searches run on great-circle distances instead of hop counts, because hop counts on the cube-sphere left 112 of 409 cells of a test plateau with a single receiver, in straight diagonal chains (the #408 symptom).
- Runoff: Fu's curve with omega = 2.6 on each cell's annual P and PET (section 4), declared a departure (a catchment law applied per cell). The closed basins' lakes are sized from the same runoff (the inflow their floor receives), replacing the separate runoff share of study 50.
- No river threshold in the engine: the discharge is stored in m³/s and the viewer draws rivers from HydroRIVERS' discharge classes (section 5).
- Lakes and the sea's connectivity (section 6): issue #1298, after #408.

Study [03-rivers](03-rivers), § B, rejected D-infinity and MFD as the main fix because "they produce diffuse flow bands, not channels: a single path still has to be extracted for drawing". That holds for drawing, not for the routing: the rewrite stores the discharge, a quantity, not a drawn channel. MFD spreads the flow on hillslopes and plateaus, where real overland flow is diffuse; down a valley the shares converge on the lowest neighbours and the discharge concentrates. Extracting a drawn line is left to the viewer (T10), at whatever threshold it chooses. The stripes 03 set out to remove came from single-receiver routing on flats, which section 2 measures and the MFD with resolved flats removes.

## 8. Lakes on the map and the connected sea (#1298)

Written before the code of #1298 (track T1, #603), after the user's decisions of 2026-12-12 on section 6.

### 8.1 Decided

- The sea is the single largest connected set, by area, of cells at or under the waterline. Connectivity uses the drainage's neighbours (8, and 7 at the cube's corners), so a diagonal step joins two water cells, as it carries water in the routing. A tie in area goes to the set holding the lowest cell index (a definition, for determinism). Every other set is not sea: its cells become land for the drainage, whose priority-flood fills them from the sea like any other depression (section 3). Sources: section 6 (HydroSHEDS §3.1.2, HydroLAKES and the Caspian).
- The closed lake's area stays Huybers, Rupper & Roe (2015)'s steady balance `A_L = Q / (E − P)` (study [50](50-surface-layers); `science::surface::lake_area`). Runoff stays Fu's, with ω = 2.6, and routing stays Freeman's MFD, with p = 1.1 (section 7).
- No minimum lake area or depth. At 15 km, one cell (about 225 km²) is already far above HydroLAKES' 10 ha floor (section 6). This matches the absence of a river threshold. The legacy generator's `SEA_MIN_AREA_KM2`, `LAKE_MIN_DEPTH` and `LAKE_MIN_FLOW_KM2` (`legacy-final:crates/mapgen/src/hydrology.rs`) were calibrations without a source and are not ported.
- The climate reads the connected sea only: lake cells are land for the distance to the sea and the seasonal heat capacity. Lakes are found after the climate, because their balance needs its precipitation and evaporation, so reading them would need a second pass. The effect of a lake on its shores is left to a study of its own (follow-up issue).
- A world without a water cycle (no precipitation field) has no balance to size a lake. Its detached sub-waterline sets stay filled to the waterline and are labelled lakes, as today's mask fills them. The code does the same where the water cycle runs but liquid water cannot stand at the surface (below water's triple point, #1011), since no lake balance runs there either. *Note of 2026-12-24:* from world engine 31 these sets stay dry (#773, study [95](95-sea-level-and-detached-basins) § 7).
- The salt of a closed basin keeps its cells as the lake's bed (`surface.material`), with the liquid above it (`surface.liquid`). The biome reads the liquid first: a liquid off the sea is the new biome code 21, `lake` (study [61](61-named-biomes) § 5). Every salt cell is now under a closed lake, so the salt-flat biome (code 7) no longer appears until a rule places a playa beside a lake (a follow-up to decide). A lake without salt has material 0, like the sea, ice or not; a closed lake under perennial ice has material ice.
- Lake cells are land for the climate, so they take the land's temperature at their floor's height, warmer by the lapse rate in a deep pit, not at their water's level (a known departure, with #1312).
- The ocean share the system engine publishes is no longer exactly the connected sea's area. The sea level stays the quantile that leaves that share below it, and the detached sets' water now follows their balance. The gap is measured in tier 3 and left to #773 (ocean share and the world's sea level, after T1). *Note of 2026-12-24:* settled by study [95](95-sea-level-and-detached-basins): from world engine 31 the connected sea alone covers the ocean share.

### 8.2 Where the water stands in a depression

Barnes, Callaghan & Wickert (2021), "Fill–Spill–Merge" (Read, ESurf 9, 105, full text):

- §2.1: "As depressions fill, their water surfaces eventually reach a spill elevation [...] at which they overflow into neighboring depressions"; "When a depression spills, its water passes into the subtree rooted by its sibling."
- Fig. 1 caption: "Only when both depressions are full do they merge and begin filling depression 6". §2.1: "A parent depression will have a nonzero water volume only if both of its children are completely full".
- §3.3, the flooded area of a partly filled depression: start at a pit cell and build "a priority queue that will traverse the cells of the depression. The priority queue returns cells ordered from lowest to highest elevation"; neighbours enter the queue only if they belong to the depression being filled; the traversal stops when "the cells visited so far collectively have enough volume to hold the water". The level is then solved from the volume (their Eq. 6).
- The article routes a given runoff and does not model evaporation (none found in the text read).

The map's rule:

- **Overflowing depression** (`lake_area` returns `None`, or a lake larger than the floor): the water stands at the spill level. Every cell of the depression's floor (the drainage's cells filled above their height) is lake. This is Barnes et al.'s full depression.
- **Closed depression** (a lake of area `A_L` that fits the floor): Barnes et al.'s traversal, from the floor's lowest cell, lowest neighbour first, staying on the floor. It stops on the area `A_L` instead of a volume, because Huybers et al.'s balance gives an area. The cells it visits are the lake, and the salt takes the same cells (one code path). A traversal through neighbours never wets a sub-pit that the rising water has not reached over its saddle, which a plain sort of the floor's heights would.
- **Departure.** Barnes et al. fill each sub-depression from the water it receives, and they merge two sub-depressions only when both are full. The map sizes one lake per depression of the priority-flood, from all the water that reaches its floor, and grows it from the floor's single lowest cell. Water that reaches a second sub-pit, behind a saddle the lake does not reach, is counted in the one lake instead of standing in its own pool. A depression hierarchy (Barnes et al. 2020, Part 2) would remove this departure. It is left to a follow-up issue, to be measured first. Removed by study [88](88-depression-hierarchy-for-lakes) (#1313, world engine 27): each hollow of a floor now holds its own lake, and full hollows spill and merge.

Since #1302 (world engine 23) the flood sizes the lake as it lays it, from the lake cells' own balance: § 8.4 replaces the two rules above on that point; the traversal is unchanged. Since #1408 (world engine 33) an overflowing depression passes on what its lake's net evaporation leaves: study [88](88-depression-hierarchy-for-lakes), § 7 bis.

### 8.3 A check, not a calibration

HydroLAKES (Messager et al. 2016, Read, abstract): "1.42 million individual polygons of natural lakes with a total surface area of 2.67 × 10^6 km2 (1.8% of global land area)". The full text extrapolates to 2.2 % for lakes of 1 ha and more. These shares are a yardstick for the oracle's earth-like seeds in tier 3: a report, not a target fitted by the engine. The relief has no erosion yet (#635). Erosion removes many of the pits that a noise relief leaves, so the share of land under lakes is expected above Earth's until #635.

### 8.4 The closed lake's balance on its own cells (#1302)

Written for #1302 (track T1, #603), decided by the user on 2026-12-13 after a measurement on the oracle's seeds ([issue comment](https://github.com/cyboooooorg/map-generator/issues/1302#issuecomment-7671886584)).

**The balance.** Huybers, Rupper & Roe (2015) write the steady lake as `α P (A_B − A_L) + P A_L = E A_L` (study [50](50-surface-layers)): the inflow is the runoff of the basin *outside* the lake, and `P` and `E` are those of the lake's surface. Until world engine 22 the map took as inflow the routed runoff of the whole floor, the cells under the lake included, and the floor's mean `P` and `E`. The lake's own rain then entered twice, as runoff and as `P A_L`.

On cells, with `L` the lake's cells, `R_k` the Fu runoff of cell `k` (depth per year) and `a_k` its area, `Q` the water that reaches the floor (the routed runoff of the catchment, the floor's own cells and the overflow of the depressions above included):

`Q − Σ_L R_k a_k = Σ_L (E_k − P_k) a_k`

the left side being the inflow from outside the lake, the right side the lake's net evaporation. This is `lake_area` with `Q_in = Q − Σ_L R_k a_k` and the lake cells' area means of `P` and `E`: no new law.

**The rule (world engine 23).** The flood of § 8.2 sizes the lake as it lays it. It takes the floor's cells from its lowest one, lowest neighbour first, and a cell joins while `lake_area(Q_in, P̄_L, Ē_L)` of the cells taken so far (it included) is at least their area, or `E ≤ P` over them (the lake must still grow). The flood stops at the first cell refused; the floor holds its water when the flood stops before covering it whole, and overflows otherwise. Each cell taken lowers the supply by its runoff and adds its own `E − P`, so the balance is evaluated once per cell. A lake fills by level, so it cannot pass a refused cell to reach a higher one: the lake is the largest prefix of the flood order whose balance covers it, rounded down by less than one cell, as before.

**Late inflow.** In `Drainage::accumulate` a floor already decided to hold keeps the water a later overflow sends it, without resizing its lake. Such a pair can only share one flat, because the pass runs by filled level, highest first. On the oracle's 26 worlds with lakes (earth-like seeds 1-16, super-earth's 10 accepted seeds, world engine 22) no water ever reached a floor after its decision. The `shortcut:` stays, with this count. A re-decision (a floor can only flip from holding to overflowing, since its inflow only grows, so it ends) is the fix if a change of the routing or the flats (#1303, #1313, #635) makes such pairs appear. Measured again with #1313 (world engine 27, the earth-like reference world at 60 and 15 km, the erosion's steps included): none.

**Measured effect, first order** (no cascade of a floor that changes its choice onto those below). The runoff under the lakes was 3.7-9.6 % of the closed lakes' inflow on earth-like, 0.1-3.4 % on super-earth; per lake, median 0, maximum 17-45 %. Closed lakes, share of land: earth-like 1.84-3.36 % before, 1.85-3.29 % after; super-earth 0.23-5.97 % before, 0.18-7.42 % after. 53-109 floors per earth-like world and 6-80 per super-earth world change from overflowing to holding, none the other way. The lake cells' own `P` and `E`, in place of the floor's means, move the lakes more than the double count does.

## Sources

1. Barnes, R., Lehman, C., Mulla, D. (2014a). An efficient assignment of drainage direction
   over flat surfaces in raster digital elevation models. *Computers & Geosciences* 62,
   128–135. doi:10.1016/j.cageo.2013.01.009. Read via arXiv:1511.04433.
2. Barnes, R., Lehman, C., Mulla, D. (2014b). Priority-Flood: an optimal depression-filling
   and watershed-labeling algorithm for digital elevation models. *Computers & Geosciences*
   62, 117–127. doi:10.1016/j.cageo.2013.04.024. Read via arXiv:1511.04463.
3. Bradford, A., Zhang, L., Hairsine, P. (2001). Implementation of a mean annual water
   balance model within a GIS framework and application to the Murray-Darling Basin.
   CRC for Catchment Hydrology Technical Report 01/8. Read (FAO-hosted PDF).
4. Braun, J., Sambridge, M. (1997). Modelling landscape evolution on geological time
   scales: a new method based on irregular spatial discretization. *Basin Research* 9,
   27–52. doi:10.1046/j.1365-2117.1997.00030.x. Abstract only.
5. Budyko, M. I. (1974). *Climate and Life*. Academic Press. Not read; equation via
   source 15.
6. Choudhury, B. J. (1999). Evaluation of an empirical equation for annual evaporation
   using field observations and results from a biophysical model. *Journal of Hydrology*
   216, 99–110. doi:10.1016/S0022-1694(98)00293-5. Not read.
7. Erskine, R. H., Green, T. R., Ramirez, J. A., MacDonald, L. H. (2006). Comparison of
   grid-based algorithms for computing upslope contributing area. *Water Resources
   Research* 42, W09416. doi:10.1029/2005WR004648. Abstract only.
8. Freeman, T. G. (1991). Calculating catchment area with divergent flow based on a regular
   grid. *Computers & Geosciences* 17(3), 413–422. doi:10.1016/0098-3004(91)90048-I.
   Not read (open copy doi:10.25919/h67s-0n43 blocked); via sources 18, 22.
9. Fu, B. P. (1981). On the calculation of the evaporation from land surface. *Scientia
   Atmospherica Sinica* 5, 23–31 (in Chinese). Not read; equation via sources 10, 15.
10. Greve, P., Gudmundsson, L., Orlowsky, B., Seneviratne, S. I. (2016). A two-parameter
    Budyko function to represent conditions under which evapotranspiration exceeds
    precipitation. *Hydrology and Earth System Sciences* 20, 2195–2205.
    doi:10.5194/hess-20-2195-2016. Read (discussion manuscript, version 4).
11. Holmgren, P. (1994). Multiple flow direction algorithms for runoff modelling in grid
    based elevation models: an empirical evaluation. *Hydrological Processes* 8, 327–334.
    doi:10.1002/hyp.3360080405. Abstract only.
12. Hyväluoma, J. (2017). Reducing the grid orientation dependence of flow routing on
    square-grid digital elevation models. *International Journal of Geographical
    Information Science* 31(11), 2272–2285. doi:10.1080/13658816.2017.1358365. Abstract
    only.
13. Lehner, B. (2019). HydroRIVERS Technical Documentation v1.0. Read. Dataset citation:
    Lehner, B., Grill, G. (2013). Global river hydrography and network routing.
    *Hydrological Processes* 27, 2171–2186. doi:10.1002/hyp.9740.
14. Lehner, B. (2022). HydroSHEDS Technical Documentation v1.4. Read. Lehner, B.,
    Messager, M. L. (2016). HydroLAKES Technical Documentation v1.0. Read.
15. Moussa, R., Lhomme, J.-P. (2016). The Budyko functions under non-steady-state
    conditions. *Hydrology and Earth System Sciences* 20, 4867–4879.
    doi:10.5194/hess-20-4867-2016. Read.
16. Messager, M. L., Lehner, B., Grill, G., Nedeva, I., Schmitt, O. (2016). Estimating the
    volume and age of water stored in global lakes using a geo-statistical approach.
    *Nature Communications* 7, 13603. doi:10.1038/ncomms13603. Read.
17. Montgomery, D. R., Dietrich, W. E. (1988). Where do channels begin? *Nature* 336,
    232–234. doi:10.1038/336232a0. Not read. Montgomery, D. R., Dietrich, W. E. (1992).
    Channel initiation and the problem of landscape scale. *Science* 255, 826–830.
    doi:10.1126/science.255.5046.826. Abstract only.
18. Prescott, A. B., Pelletier, J. D., Chataut, S., Ananthanarayan, S. (2025). An evaluation
    of flow-routing algorithms for calculating contributing area on regular grids. *Earth
    Surface Dynamics* 13, 239–256. doi:10.5194/esurf-13-239-2025. Read.
19. Pilesjö, P., Hasan, A. (2014). A triangular form-based multiple flow algorithm to
    estimate overland flow distribution and accumulation on a digital elevation model.
    *Transactions in GIS* 18(1), 108–124. doi:10.1111/tgis.12015. Abstract only.
20. Qin, C., Zhu, A.-X., Pei, T., Li, B., Zhou, C., Yang, L. (2007). An adaptive approach to
    selecting a flow-partition exponent for a multiple-flow-direction algorithm.
    *International Journal of Geographical Information Science* 21(4), 443–458.
    doi:10.1080/13658810601073240. Read (author-hosted PDF).
21. Quinn, P., Beven, K., Chevallier, P., Planchon, O. (1991). The prediction of hillslope
    flow paths for distributed hydrological modelling using digital terrain models.
    *Hydrological Processes* 5, 59–79. doi:10.1002/hyp.3360050106. Abstract only; formula
    via source 20.
22. RichDEM documentation, "Flow Metrics" (Barnes). richdem.readthedocs.io. Read; secondary
    for Freeman and Holmgren.
23. Salles, T., Mallard, C., Zahirovic, S. (2020). gospl: Global Scalable Paleo Landscape
    Evolution. *Journal of Open Source Software* 5(56), 2804. doi:10.21105/joss.02804.
    Documentation page "River Discharge" read.
24. Tarboton, D. G. (1997). A new method for the determination of flow directions and upslope
    areas in grid digital elevation models. *Water Resources Research* 33(2), 309–319.
    doi:10.1029/96WR03137. Read (author-hosted PDF).
25. Tarboton, D. G., Bras, R. L., Rodriguez-Iturbe, I. (1991). On the extraction of channel
    networks from digital elevation data. *Hydrological Processes* 5, 81–100.
    doi:10.1002/hyp.3360050107. Read (author-hosted PDF).
26. Tucker, G. E., Lancaster, S. T., Gasparini, N. M., Bras, R. L., Rybarczyk, S. M. (2001).
    An object-oriented framework for distributed hydrologic and geomorphic modeling using
    triangulated irregular networks. *Computers & Geosciences* 27, 959–973.
    doi:10.1016/S0098-3004(00)00134-5. Not read.
27. Wilson, J. P., Lam, C. S., Deng, Y. (2007). Comparison of the performance of flow-routing
    algorithms used in GIS-based hydrologic analysis. *Hydrological Processes* 21,
    1026–1044. doi:10.1002/hyp.6277. Abstract only.
28. Yamazaki, D., Ikeshima, D., Sosa, J., Bates, P. D., Allen, G. H., Pavelsky, T. M.
    (2019). MERIT Hydro: a high-resolution global hydrography map based on latest
    topography datasets. *Water Resources Research* 55, 5053–5073.
    doi:10.1029/2019WR024873. Only the dataset page read.
29. Zhang, L., Dawes, W. R., Walker, G. R. (2001). Response of mean annual
    evapotranspiration to vegetation changes at catchment scale. *Water Resources Research*
    37(3), 701–708. doi:10.1029/2000WR900325. Abstract only; w values via source 3.
30. Zhang, L., Hickel, K., Dawes, W. R., Chiew, F. H. S., Western, A. W., Briggs, P. R.
    (2004). A rational function approach for estimating mean annual evapotranspiration.
    *Water Resources Research* 40, W02502. doi:10.1029/2003WR002710. Abstract only.
31. Zhou, Q., Liu, X. (2002). Error assessment of grid-based flow routing algorithms used in
    hydrological models. *International Journal of Geographical Information Science* 16(8),
    819–842. doi:10.1080/13658810210149425. Abstract only; method and numbers via source 20.
32. Budyko-type formula table: HESS 22, 6087–6108 (2018), Table 1
    (hess-22-6087-2018-t01.pdf). Read; it lists Choudhury 1999 with Mezentsev and Yang.
    Full bibliographic entry not checked.
33. Barnes, R., Callaghan, K. L., Wickert, A. D. (2021). Computing water flow through
    complex landscapes – Part 3: Fill–Spill–Merge: flow routing in depression hierarchies.
    *Earth Surface Dynamics* 9, 105–121. doi:10.5194/esurf-9-105-2021. Read (full text).
34. Huybers, K., Rupper, S., Roe, G. H. (2015). *Climate Dynamics*.
    [PDF](https://earthweb.ess.washington.edu/roe/GerardWeb/Publications_files/HuybersRupperRoe_Lakes_ClimDyn15.pdf).
    Read in study [50](50-surface-layers).
