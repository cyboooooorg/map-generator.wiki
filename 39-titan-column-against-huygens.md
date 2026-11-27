# Study: Titan's column against Huygens, audit for issue #741

> Written 2026-11-27, on the user's request, before deciding how the
> branch `fix/climate-nitrogen-pseudo-adiabat` (issue #741, commits
> merged in PR #754, main `b6845f95`) treats Titan. #741 condenses N₂ wherever
> the column's air reaches N₂'s saturation, as the column does for CO₂
> (Charnay et al. 2014). Titan's column draws a dry adiabat from about
> 92 K at the ground toward its 68.95 K skin, reaches N₂'s saturation at
> about 0.65 bar and 73.5 K, and now follows N₂'s curve above it: the
> tier-1 Titan falls from 92.296 to 91.809 K, under the 92.00 K floor of
> `titans_pairs_hold_its_column_just_under_its_measured_surface`
> (`TITAN_MISSING_WARMING_K` = 1.4 K). The user suspected that the real
> Titan is unsaturated everywhere and that the column's dry adiabat is
> too cold aloft, and asked for a study before choosing between (a)
> refitting the bound by its rule, (b) condensing only over a saturated
> ground, or what the study shows. The reader's article is the section
> *Titan's column against Huygens* of `docs/science/nitrogen-phases.md`
> on the same branch.

## Purpose and method

Four questions, from the request:

1. **The measured profile.** `T(p)` from the ground to the tropopause,
   and the lapse rate near the ground and aloft, from Huygens's HASI
   (Fulchignoni et al. 2005) and the radio occultations (Lindal et al.
   1983, Schinder et al. 2011).
2. **N₂'s saturation along it.** The saturation ratio `x_N₂ p / p_sat(T)`
   at each measured level with the code's curve, and what the
   literature says of N₂ condensing on Titan.
3. **The column against it.** The column's own Titan on `main` and on
   the branch, where and by how much it departs from Huygens, and why,
   pointing at the code.
4. **What to do** with the bound or the law.

Method. The HASI level-4 descent profile was downloaded from the PDS
Atmospheres Node and read whole (1816 rows: time, altitude, pressure,
temperature, density). The literature was read where it was open: the
abstracts of Fulchignoni et al. 2005, Tokano et al. 2006 and McKay et
al. 1991 through Europe PMC, Niemann et al. 2010's through OpenAlex,
the full text of Hörst 2017 (arXiv:1702.08611) and of Charnay et al.
2014 (arXiv:1407.1791). A scratch test, not committed, was run on the
branch's law commit (unchanged in PR #754) and on `main` at `a97c1ca1` (same test, in a
scratch worktree): it solves the tier-1 Titan (`test_points`: 1.467 bar,
5.65 % CH₄, effective 82 K, Titan's gravity, no heat, a black ground),
prints the column's levels with `with_column`, the saturation ratios
with `nitrogen_saturation_bar` and `methane_saturation_bar`, and sends
HASI's temperatures through the column's own radiative sum (`radiate`)
on the column's grid and gases.

## Findings

### 1. The measured profile

From `HASI_L4_ATMO_PROFILE_DESCEN.TAB` (146.8 km to 3 m), interpolated
in `ln p`:

| p (bar) | Altitude (km) | T (K) |
| --- | --- | --- |
| 1.4665 | 0.003 | 93.50 |
| 1.4 | 0.96 | 92.40 |
| 1.3 | 2.44 | 90.63 |
| 1.2 | 4.02 | 89.07 |
| 1.1 | 5.71 | 87.55 |
| 1.0 | 7.52 | 85.82 |
| 0.9 | 9.49 | 84.30 |
| 0.8 | 11.65 | 82.63 |
| 0.7 | 14.06 | 81.02 |
| 0.65 | 15.37 | 80.06 |
| 0.6 | 16.77 | 79.17 |
| 0.5 | 19.91 | 77.20 |
| 0.4 | 23.68 | 75.15 |
| 0.3 | 28.42 | 72.93 |
| 0.25 | 31.37 | 71.97 |
| 0.2 | 34.94 | 71.14 |
| 0.15 | 39.50 | 70.64 |
| 0.13 | 41.77 | 70.44 |
| 0.115 | 43.71 | 70.46 |
| 0.1 | 45.94 | 70.46 |
| 0.0934 | 47.03 | 70.33, the minimum |
| 0.08 | 49.47 | 70.72 |
| 0.05 | 57.10 | 73.30 |

- The lowest point, 93.50 K at 1.4665 bar, is inside the ground's
  93.65 ± 0.25 K and 1467 ± 1 hPa (Fulchignoni et al. 2005, abstract).
- The tropopause: Hörst 2017 (§2.1) puts it "near 40 km where the
  temperature reaches a minimum of 70 K", citing Fulchignoni et al.; the
  file's minimum is 70.33 K at 47.0 km and 0.0934 bar, the profile
  within 0.13 K of it from 0.13 to 0.09 bar.
- The user's recollection, about 85 K near 0.65 bar: the file gives
  80.06 K at 0.65 bar (15.4 km); 85 K is near 0.95 bar (8.5 km).

Lapse rate, K/km, from the file:

| Altitude (km) | Lapse rate (K/km) | T (K) | p (bar) |
| --- | --- | --- | --- |
| 0.003 to 0.3 | 1.42 | 93.50 to 93.08 | 1.466 to 1.446 |
| 0.3 to 1 | 1.03 | 93.08 to 92.36 | 1.446 to 1.397 |
| 2 to 4 | 1.01 | 91.11 to 89.09 | 1.329 to 1.201 |
| 4 to 8 | 0.90 | 89.09 to 85.47 | 1.201 to 0.975 |
| 8 to 12 | 0.76 | 85.47 to 82.43 | 0.975 to 0.784 |
| 12 to 16 | 0.69 | 82.43 to 79.68 | 0.784 to 0.627 |
| 16 to 20 | 0.63 | 79.68 to 77.18 | 0.627 to 0.497 |
| 20 to 30 | 0.49 | 77.18 to 72.31 | 0.497 to 0.272 |
| 30 to 40 | 0.18 | 72.31 to 70.50 | 0.272 to 0.145 |

The column's dry adiabat is `g M / c_p` = 1.26 K/km (1.354 m/s²; the
27.34 g/mol and 29.49 J/(mol·K) of 94.35 % N₂ and 5.65 % CH₄, the
column's `N2_HEAT_CAPACITY` and `CH4_HEAT_CAPACITY`; derived). In the
column's own variable, `d ln T / d ln p`, HASI gives 0.259 from the
ground to 1.30 bar, 0.206 to 1.04, 0.171 to 0.735, 0.145 to 0.584,
0.132 to 0.464, 0.111 to 0.293 and 0.044 to 0.150 bar; the dry adiabat
is 0.282 (`R / c_p`).

The literature reads the same. Hörst 2017, §6.1: "Close to the surface
(below 2 km) the temperature profile follows the dry lapse rate
[Griffith et al., 2008]", and "Titan's tropical atmosphere is highly
stable; convection is weak and convective systems lie near or below
26 km"; the lifting condensation level is at 5 km, the level of free
convection near 9 km, the level of neutral buoyancy near 24 km. §2.1:
HASI puts the boundary layer at 300 m (Fulchignoni et al. 2005; Tokano
et al. 2006a), the radio occultations (Lindal et al. 1983; Schinder et
al. 2011) at 2 to 3 km. §4.2: the troposphere's radiative time constant
is long compared to the seasons (Strobel et al. 2009).

### 2. N₂'s saturation along it

N₂'s share of the air: 1 − 5.65 % CH₄ − 0.101 % H₂ (Niemann et al.
2010, from 6.7 km to the surface) = 94.25 % low down; at most 98.5 %
above the tropopause (1.48 % CH₄ there, same paper). The table takes
both at every level, the second as an upper bound, with
`nitrogen_saturation_bar` (Span et al. 2000 above 63.14 K):

| p (bar) | T (K) | p_sat (bar) | S at 94.25 % | S at 98.5 % | CH₄ at 5.65 %, S |
| --- | --- | --- | --- | --- | --- |
| 1.4665 | 93.50 | 4.810 | 0.287 | 0.300 | 0.499 |
| 1.2026 | 89.11 | 3.338 | 0.340 | 0.355 | 0.730 |
| 0.9991 | 85.80 | 2.471 | 0.381 | 0.398 | 1.005 |
| 0.7965 | 82.58 | 1.798 | 0.418 | 0.436 | 1.363 |
| 0.4990 | 77.19 | 0.993 | 0.474 | 0.495 | 2.289 |
| 0.4017 | 75.20 | 0.780 | 0.485 | 0.507 | 2.745 |
| 0.2994 | 72.90 | 0.579 | 0.488 | 0.510 | 3.341 |
| 0.2009 | 71.15 | 0.455 | 0.416 | 0.435 | 3.321 |
| 0.1507 | 70.62 | 0.422 | 0.337 | 0.352 | 2.820 |
| 0.1148 | 70.45 | 0.412 | 0.263 | 0.275 | 2.233 |
| 0.0503 | 73.21 | 0.603 | 0.079 | 0.082 | 0.524 |

- **N₂ is nowhere saturated.** The highest ratio over the whole file is
  0.519, near 0.3 bar, with the upper bound on N₂; 0.27 at the
  tropopause.
- **The cloud of N₂ on Titan is dissolved N₂.** Tokano et al. 2006 find
  "a lower, barely visible, liquid methane-nitrogen cloud": N₂ in
  methane drops, not N₂ condensing as itself. Charnay et al. 2014
  condense N₂ only in a Titan without methane, colder than today's.
- **The code's methane curve passes a check.** Methane at 5.65 % is at
  0.50 of `methane_saturation_bar` on the ground (GCMS: "approximately
  50 %", Hörst 2017 §6.1) and saturates at 1.0 bar, 7.5 km, where GCMS
  saw its mixing ratio start to fall (Niemann et al. 2010: 5.65 % "6.7 km
  to the surface"; Hörst 2017 §2.2: "constant ... until about 7 km").
  The ratios over 1 in the last column are the share held at 5.65 %,
  which the real air does not keep: its methane condenses there.

### 3. The column against it

The tier-1 Titan absorbs 1.7829 W/m² of its 2.5637 W/m² (the
stratosphere's methane takes the rest, `balance::absorbed`) under a
skin of 68.954 K. On `main` it settles at 92.296 K, on the branch at
91.809 K:

| p (bar) | HASI (K) | `main` (K) | Branch (K) | `main` − HASI | Branch − HASI | S, `main` | S, branch |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1.4670 | 93.50 | 92.30 | 91.81 | −1.21 | −1.69 | 0.317 | 0.330 |
| 1.3075 | 90.75 | 89.35 | 88.88 | −1.40 | −1.87 | 0.362 | 0.377 |
| 1.1653 | 88.55 | 86.50 | 86.04 | −2.06 | −2.51 | 0.417 | 0.435 |
| 1.0386 | 86.53 | 83.73 | 83.29 | −2.80 | −3.24 | 0.485 | 0.507 |
| 0.9256 | 84.68 | 81.06 | 80.63 | −3.62 | −4.05 | 0.569 | 0.596 |
| 0.7352 | 81.57 | 75.97 | 75.57 | −5.61 | −6.01 | 0.809 | 0.850 |
| 0.5840 | 78.90 | 71.19 | 72.54 | −7.71 | −6.35 | 1.204 | 0.999 |
| 0.4639 | 76.54 | 68.95 | 70.88 | −7.58 | −5.66 | 1.327 | 1.000 |
| 0.3685 | 74.40 | 68.95 | 69.30 | −5.44 | −5.10 | 1.054 | 1.000 |
| 0.2927 | 72.73 | 68.95 | 68.95 | −3.78 | −3.78 | 0.837 | 0.837 |
| 0.2325 | 71.61 | 68.95 | 68.95 | −2.66 | −2.66 | 0.665 | 0.665 |
| 0.1847 | 70.86 | 68.95 | 68.95 | −1.91 | −1.91 | 0.528 | 0.528 |
| 0.1467 | 70.52 | 68.95 | 68.95 | −1.57 | −1.57 | 0.420 | 0.419 |
| 0.1165 | 70.44 | 68.95 | 68.95 | −1.48 | −1.48 | 0.333 | 0.333 |
| 0.0926 | 70.44 | 68.95 | 68.95 | −1.49 | −1.49 | 0.265 | 0.265 |
| 0.0584 | 71.81 | 68.95 | 68.95 | −2.86 | −2.86 | 0.167 | 0.167 |

- On `main` the dry adiabat passes N₂'s saturation between 0.655 bar
  (73.54 K, S = 0.98) and 0.584 bar, meets the skin between 0.584 and
  0.521 bar and holds its N₂ up to 49 % over saturation (S = 1.489).
- On the branch the column follows N₂'s curve from about 0.6 bar and
  meets the skin between 0.369 and 0.328 bar; S never passes 1.000.
- Both are colder than Huygens at every level. Condensing N₂ lifts the
  column by 1.3 to 1.9 K between 0.58 and 0.46 bar and narrows the
  worst gap from 7.7 to 6.4 K, while the ground cools by 0.49 K: the
  warmer air aloft sends out more.

Why the column is too cold aloft, in the order of size:

1. **No radiative troposphere.** `with_column` (`column.rs`) climbs the
   convective adiabat until it meets the skin, then holds the skin
   ("the cold trap: where the air reaches the skin"). The column's
   tropopause is wherever the adiabat meets `T_eff / 2^¼`: 0.52 to
   0.58 bar on `main`, 0.33 to 0.37 bar on the branch. Titan's is at
   0.093 bar, near the 0.1 bar of Robinson & Catling 2014 that the
   column takes (`TROPOPAUSE_BAR`) only for methane's cold trap. Above
   0.6 bar the measured slope (0.132, 0.111, 0.044) is under methane's
   moist one (below): radiation sets it there.
2. **Methane does not condense in the adiabat.** `DryAir::of` counts
   methane in the dry air's heat capacity and `lapse` steps up the dry
   adiabat; only water, CO₂ and N₂ have pseudo-adiabats. Methane's
   pseudo-adiabat at HASI's temperatures (the column's `pseudo_adiabat`
   with `methane_saturation_bar` and its Clausius–Clapeyron heat, 8.8
   kJ/mol over the liquid above 90.69 K and 9.7 kJ/mol over the ice
   below; derived for this study, not a code path):

   | Layer (bar) | Measured | Dry | CH₄ moist |
   | --- | --- | --- | --- |
   | 1.4665 to 1.30 | 0.259 | 0.282 | 0.125 |
   | 1.30 to 1.04 | 0.206 | 0.282 | 0.118 |
   | 1.04 to 0.735 | 0.171 | 0.282 | 0.129 |
   | 0.735 to 0.584 | 0.145 | 0.282 | 0.139 |
   | 0.584 to 0.464 | 0.132 | 0.282 | 0.148 |
   | 0.464 to 0.293 | 0.111 | 0.282 | 0.158 |
   | 0.293 to 0.150 | 0.044 | 0.282 | 0.159 |

   From the ground to 1.30 bar, where methane is unsaturated (finding
   2), the measured slope is near the dry one, 0.259 against 0.282;
   from 1.04 to 0.58 bar, where methane saturates, it is near the moist
   one; above, it falls under both. The moist values from the ground to
   1.0 bar are not the real air's (its methane is unsaturated there) and
   are shown for the order.
3. **The skin.** The stratosphere is isothermal at 68.95 K; Huygens's
   minimum is 70.33 K and the air warms above it (73.2 K at 0.05 bar,
   120 K at 0.02 bar) under the haze's heating.

### 4. What the profile does to the balance

The scratch test put HASI's temperatures on the branch's column (its
grid, its N₂ and its cold-trapped methane) and summed the outgoing
radiation with `radiate`; then it shifted HASI's profile by one `ΔT` at
every level until it balanced the 1.7829 W/m² absorbed:

| HASI's profile | OLR at HASI (W/m²) | `ΔT` to balance (K) | Ground (K) |
| --- | --- | --- | --- |
| As measured | 2.2646 | −3.853 | 89.65 |
| Isothermal above 0.0934 bar | 2.1631 | −2.974 | 90.53 |
| As measured, measured methane | 2.1561 | −4.000 | 89.50 |
| Isothermal above 0.0934 bar, measured methane | 2.0537 | −2.933 | 90.57 |

"Measured methane": 5.65 % up to its saturation at HASI's temperature,
1.48 % above the tropopause (Niemann et al. 2010), against the column's
cold-trapped share at every level (36 % of the surface's, #744). The
column's own profile sends out 1.8784 W/m² with a 93.65 K ground on the
branch (1.8599 on `main`), 0.054 W/m² per K (0.058 on `main`).

- With Titan's real temperature structure, the column's absorbers
  (N₂–N₂, N₂–CH₄, CH₄–CH₄ pairs) hold it 2.9 to 4.0 K under HASI's
  ground (93.50 K), 3.1 to 4.2 K under the measured 93.65 K, against
  the branch's 1.84 K and `main`'s 1.35 K under the measured 93.65 K.
  The column's too-cold troposphere hides 1.2 to 2.3 K of the missing
  warming on the branch (1.7 to 2.8 K on `main`).
- The measured methane cuts the outgoing radiation by 0.11 W/m² at
  HASI's own temperatures, about 2 K of ground at the column's
  0.054 W/m² per K; at the shifted balance its saturation falls with
  the shift, and the net change is −0.15 to +0.04 K. This diagnostic
  cannot size #744.
- What is missing is the greenhouse McKay, Pollack & Courtin 1991
  attribute in part to H₂, "primarily responsible for the absorption in
  the wave number 400 to 600 cm⁻¹ window" (#720), with methane's lines
  and the haze's infrared.
- The uniform shift is a diagnostic, not a model: a warmer or colder
  Titan would not keep HASI's shape.

## Summary

- The real Titan is nowhere saturated in N₂: at most 0.52 of saturation
  (near 0.3 bar), 0.27 at its tropopause.
- The column saturates because its troposphere is 4 to 8 K too cold
  between 0.3 and 0.9 bar: its adiabat runs dry up to the skin, with no
  radiative upper troposphere and no methane latent heat. Its tropopause
  sits at 0.33 to 0.58 bar instead of 0.093 bar.
- #741's condensation is right where the column's air saturates and
  moves the column toward Huygens aloft; the 0.49 K it costs the ground
  is the price of a smaller compensating error.

## Recommendation

- **Not option (b).** Condensing only over a saturated ground would
  keep the column's N₂ up to 49 % supersaturated at 0.5 bar on Titan,
  tie a law of the air to the ground (Charnay et al. 2014's N₂ clouds
  form between 1000 and 6 mbar, in the air), and keep the error that
  warms Titan's column. Charnay et al. (§3) condense at saturation:
  their column held supersaturated reaches 2500 % at 200 mbar, "a fully
  supersaturated atmosphere cannot exist", though "moderate
  supersaturation may happen (e.g. up to 50 %)"; 49 % sits at that edge,
  which is no argument for keeping it.
- **Option (a), by its rule.** The branch's gap is 93.65 − 91.809 =
  1.841 K; rounded up, `TITAN_MISSING_WARMING_K` = 1.9 K, a floor of
  93.65 − 0.25 − 1.9 = 91.50 K, 0.31 K under the column (the margin the
  bound keeps now, 0.30 K). The study supports it: the honest missing
  warming is larger (3.1 to 4.2 K under the measured 93.65 K with the
  measured profile), so 1.9 K
  hides no error of #741. The bound's comment should add that the
  column's troposphere is too cold aloft and hides 1.2 to 2.3 K of the
  missing warming; that term cools the column when fixed, so the bound
  stays one-sided only for the missing absorbers.
- **A third item, a follow-up issue.** The cause is the column's
  troposphere, not N₂: methane's latent heat over its saturation, and a
  tropopause near 0.1 bar rather than where the adiabat meets the skin
  (a radiative upper troposphere). Fixed alone it takes Titan's column
  about 1.2 to 2.3 K colder, so it lands with or after #720 (N₂–H₂) and
  #744 (methane low down), or the bound grows to about 4 K.

## Decision (user, 2026-11-27)

Option (a). N₂ condenses wherever the column's air saturates, Titan's
upper troposphere included. `TITAN_MISSING_WARMING_K` goes from 1.4 to
1.9 K by its rule (the gap 93.65 − 91.809 = 1.841 K rounded up; floor
91.50 K, 0.31 K under the column), on the branch
`fix/climate-nitrogen-pseudo-adiabat` (issue #741, in the law's own
commit). Its `Calibration:` comment says that the column's too-cold
troposphere hides 1.2 to 2.3 K of the missing warming and would cool
the column once fixed, so the bound stays one-sided only for the
missing absorbers (#720, #744, the haze), and is re-fitted by the same
rule, not only re-checked, when issue #750 lands. The third item is
issue #750 (the column's troposphere: a radiative upper troposphere and
methane's latent heat).
The reader's account is `docs/science/nitrogen-phases.md`, "Decisions
(user, 2026-11-27)".

## Searched and not found

- **Lindal et al. 1983** (Voyager 1's radio occultation) and **Schinder
  et al. 2011** (Cassini's): closed; no abstract reached through
  Semantic Scholar, OpenAlex (no abstract on either record) or ADS (an
  empty page). Their profile tables were not read. Whether Lindal et
  al. discussed N₂ near saturation at the tropopause is unverified; the
  HASI profile puts N₂ at 0.27 of saturation there.
- **Fulchignoni et al. 2005**: closed; only the abstract was read. Its
  own tropopause and lapse-rate figures were not; the numbers here are
  the PDS file's.
- **Griffith et al. 2008** and **Strobel et al. 2009**: not read,
  through Hörst 2017.
- No published split of Titan's greenhouse in kelvin per missing term
  (as study 36 found).

## Sources

1. Aboudan, A. (producer), HASI team, CISAS 2006, Huygens HASI mission
   raw and calibrated data V1.1, data set
   `HP-SSA-HASI-2-3-4-MISSION-V1.1`, product
   `HASI_L4_ATMO_PROFILE_DESCEN.TAB` (created 2006-08-31), NASA PDS
   Atmospheres Node,
   <https://pds-atmospheres.nmsu.edu/PDS/data/hphasi_0001/DATA/PROFILES/>
   (read whole, 2026-11-27).
2. Fulchignoni, M., Ferri, F., Angrilli, F. et al. 2005, "In situ
   measurements of the physical characteristics of Titan's
   environment", *Nature* 438, 785, doi:10.1038/nature04314 (abstract
   read, Europe PMC).
3. Niemann, H. B., Atreya, S. K., Demick, J. E. et al. 2010,
   "Composition of Titan's lower atmosphere and simple surface
   volatiles as measured by the Cassini-Huygens probe gas chromatograph
   mass spectrometer experiment", *J. Geophys. Res.* 115, E12006,
   doi:10.1029/2010JE003659 (abstract read, OpenAlex).
4. Hörst, S. M. 2017, "Titan's atmosphere and climate", *J. Geophys.
   Res. Planets* 122, 432, doi:10.1002/2016JE005240 (arXiv:1702.08611,
   read: §2.1, §2.2, §4.2, §6.1).
5. Charnay, B., Forget, F., Tobie, G., Sotin, C., Wordsworth, R. 2014,
   "Titan's past and future: 3D modeling of a pure nitrogen atmosphere
   and geological implications", *Icarus* 241, 269,
   doi:10.1016/j.icarus.2014.07.009 (arXiv:1407.1791, read: §2, §3).
6. Tokano, T., McKay, C. P., Neubauer, F. M. et al. 2006, "Methane
   drizzle on Titan", *Nature* 442, 432, doi:10.1038/nature04948
   (abstract read, Europe PMC).
7. McKay, C. P., Pollack, J. B., Courtin, R. 1991, "The greenhouse and
   antigreenhouse effects on Titan", *Science* 253, 1118,
   doi:10.1126/science.11538492 (abstract read, Europe PMC).
8. Griffith, C. A., McKay, C. P., Ferri, F. 2008, "Titan's tropical
   storms in an evolving atmosphere", *ApJ* 687, L41,
   doi:10.1086/593117 (not read; through Hörst 2017).
9. Robinson, T. D., Catling, D. C. 2014, "Common 0.1 bar tropopause in
   thick atmospheres set by pressure-dependent infrared transparency",
   *Nature Geosci.* 7, 12, doi:10.1038/ngeo2020 (not read; as the
   column's `TROPOPAUSE_BAR` cites it).
10. Span, R., Lemmon, E. W., Jacobsen, R. T., Wagner, W., Yokozeki, A.
    2000, *J. Phys. Chem. Ref. Data* 29, 1361, doi:10.1063/1.1349047
    (N₂'s vapour curve as the code takes it, study 38).
11. Lindal, G. F., Wood, G. E., Hotz, H. et al. 1983, "The atmosphere of
    Titan: an analysis of the Voyager 1 radio occultation
    measurements", *Icarus* 53, 348, doi:10.1016/0019-1035(83)90155-0
    (not read).
12. Schinder, P. J., Flasar, F. M., Marouf, E. A. et al. 2011, "The
    structure of Titan's atmosphere from Cassini radio occultations",
    *Icarus* 215, 460, doi:10.1016/j.icarus.2011.07.030 (not read).
