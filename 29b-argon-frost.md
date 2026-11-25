# Study: argon's frost on the cold bodies, companion to study 29 (issue #694)

> Written 2026-11-25 for issue #694 (branch `feat/planet-argon`), after
> the user accepted study 29's recommendations and asked for a full
> study of argon's frost before any code. Study 29
> ([29-argon-audit](29-argon-audit)) found that the radiogenic argon of
> a Triton-sized body, about 1.3 to 1.8 Pa, would sit in an air of about
> 14 µbar of N₂ unless a frost curve caps it. The reader's article is
> `docs/science/planet-atmospheres.md`, section *Argon (study 29)*,
> paragraphs *Argon's frost*, *Argon with the N₂ frost* and *Checks on
> the cold bodies*.

## Purpose and method

Four questions:

1. **The sublimation curve** of solid argon below its triple point:
   laboratory data, fits, their range and their uncertainty.
2. **The heat of sublimation**, and whether a Clausius-Clapeyron curve
   from the triple point with a sourced heat would be a sourced law.
3. **The code path**: how the chain's frost and condensation code
   (`condense`, the N₂ and CH₄ frosts, the cold trap) carries argon, and
   argon mixed with N₂ ice (Raoult's law and its alternatives).
4. **Checks**: Triton, Pluto and the model's Triton-like body, against
   the observed limits on argon.

What "reached" means here:

- **Read, full text**: Xiao, Sriskandaruban & Maynard-Casely 2025 (the
  Research Square preprint rs-5370077 of the *Int. J. Thermophys.*
  paper; eq. 55 checked on the rendered page, Table 6, Figures 8 and 9);
  Lisse et al. 2021 (arXiv:2009.02277, Table 2, Fray & Schmitt's fits);
  Lellouch et al. 2010 (arXiv:1003.2866); Steffl et al. 2020 (open
  access); Mousis et al. 2013 (arXiv:1303.4595); Zhang 2024
  (arXiv:2410.04595); CoolProp's `Argon.json`; the NIST WebBook's argon
  phase-change page; the NASA Pluto and Neptunian satellite fact sheets.
- **Read, abstract**: Barrett & Meyer 1965; Yantsevich, Prokhvatilov &
  Krupskii 1986; Broadfoot et al. 1989.
- **As quoted**: Tegeler, Span & Wagner 1999 (by Xiao et al. and
  CoolProp); every sublimation data set (by Xiao et al., Table 6);
  Stansberry et al. 1996 and Trafton 1990 and 1998 (by Lellouch et al.
  2010); Young et al. 2018 (by Steffl et al. 2020).
- **Not reached**: Fray & Schmitt 2009 itself (HAL insu-00388027 holds
  no file); Ferreira & Lobo 2008, *J. Chem. Thermodyn.*, "The
  sublimation of argon, krypton, and xenon" (closed, no abstract); a
  Voyager ultraviolet limit on Triton's argon.

## Findings

### 1. The sublimation curve: two fits, which agree above 60 K

**Triple point.** 83.806 K and 68 891 Pa (Tegeler et al. 1999, the
reference equation of state of fluid argon, as Xiao et al. 2025 and
CoolProp's `Argon.json` take it; the NIST WebBook lists 83.8 K and
0.689 bar after Gosman, McCarty et al. 1969, and 83.78 K after Clusius &
Weigand 1940).

**Xiao et al. 2025, eq. 55** (an auxiliary function fitted to the same
data as their Helmholtz equation of state of solid argon):

```text
p_sub = p_t exp[(T_t / T) (e1 θ + e2 θ^1.5 + e3 θ^5)],   θ = 1 − T / T_t
e1 = −10.763, e2 = −1.526, e3 = −0.4245
T_t = 83.806 K, p_t = 0.0689 MPa; valid from 26 to 83.806 K
```

The exponent 1.5 of the second term is printed as the fraction 3/2,
which the extracted text loses; it was read on the rendered page. Their
Table 6 lists the sublimation data, with the deviations of the
equation of state: Ancsin 1973 (81 to 83.53 K), Boato et al. 1961 (72
to 83.75), Chen et al. 1971 (75 to 83.73) and 1978 (75 to 83.804),
Clark et al. 1951 (70 to 82), Flubacher et al. 1961 (66 to 83.64),
Freeman & Halsey 1956 (82 to 83.806), Lee, Fuks & Bigeleisen 1970 (63
to 83.806, 216 points), Leming & Pollack 1970 (26 to 83.73; their
points under 0.01 Pa, inconsistent with the trend as Ferreira & Lobo
2008 note, excluded), Levenson 1967 (24 to 31 K, read from a plot, 100
% off) and Regnier 1972. Uncertainty: 1 % for the sublimation pressure
above 50 K; under 50 K "the model over-predicts the sublimation
pressure", the data are sparse, and the authors call for "more reliable
sublimation measurements at T < 50 K".

**Fray & Schmitt 2009, `Ar-1`** (Lisse et al. 2021, Table 2, read):
`ln(p / 1 bar) = Σ Aᵢ / Tⁱ`, `A₀` = 10.69, `A₁` = −893.2 K, `A₂` =
−3567 K², `A₃` = 65 740 K³, `A₄` = −428 000 K⁴. The extracted table
scrambles the columns; the row was read in the same order as N₂'s,
whose coefficients the code already holds, and it gives 0.688 bar at
83.8 K, the triple point (derived), which confirms the reading. Its
range was not read (Fray & Schmitt is closed). Contradiction 1: study
29 wrote that Lisse et al.'s table has no argon; it has.

**The two curves** (derived):

| T (K) | Xiao et al. 2025 (Pa) | Fray & Schmitt 2009 (Pa) | F&S / Xiao |
| --- | --- | --- | --- |
| 83.8 | 6.88e4 | 6.88e4 | 1.00 |
| 70 | 7.30e3 | 7.25e3 | 0.99 |
| 60 | 697 | 733 | 1.05 |
| 50 | 24.5 | 29.1 | 1.18 |
| 40 | 0.151 | 0.224 | 1.48 |
| 38 | 0.0392 | 0.0621 | 1.58 |
| 37.2 | 0.0219 | 0.0357 | 1.63 |
| 30 | 2.8e-5 | 6.6e-5 | 2.4 |
| 26 | 1.3e-7 | 4.5e-7 | 3.3 |

Recommended: Xiao et al.'s eq. 55, a `Source:`. It is the newer
evaluation, fitted to every data set with its range stated, which
covers the 37 to 40 K of Triton's and Pluto's ices, and anchored on the
reference triple point. Fray & Schmitt's fit is the check; the factor
1.6 between them at 38 K is the curve's uncertainty there. Under 26 K
the curve carries on the slope at 26 K, as N₂'s does under 10 K (a
`Definition:`).

**Above the triple point**, the liquid: CoolProp's ancillary `pS` of
`Argon.json` (read), `p = p_c exp[(T_c / T) Σ nᵢ θᵢ^tᵢ]`, `θ = 1 −
T / T_c`, with `T_c` = 150.687 K and `p_c` = 4.863 MPa (Tegeler et
al.'s critical point), fitted by CoolProp to Tegeler et al.'s equation
of state with a largest error of 0.0077 %. It gives 68 892 Pa at the
triple point (0.002 % from eq. 55) and 1.013 bar at 87.3 K, the normal
boiling point (87.28 K, Gosman et al. 1969, through the WebBook). The
NIST WebBook's Antoine fit from the triple point (Drii & Rabinovich
1966) gives 0.630 bar at 83.8 K, 8.6 % low (derived); it is not used.
Above `T_c` argon does not condense, as N₂ and CH₄ do not.

### 2. The heat of sublimation is not needed

The slope of each fit, by Clausius-Clapeyron for an ideal vapour,
`L = R T² d ln p / dT` (the code's own convention for CO₂), is 7.9 to
8.1 kJ/mol over 26 to 84 K for Fray & Schmitt's, 7.5 kJ/mol at the
triple point rising to 8.7 kJ/mol at 26 K for Xiao et al.'s (derived).

A Clausius-Clapeyron curve from the triple point with a constant,
sourced `L` is a `Definition:` built on `Source:` values: the code
already takes that form for NH₃'s frost (31.2 kJ/mol) and SO₂'s
(Wagman's slope). It is the fallback where no fit exists. For argon a
fit exists, and the constant form would be wrong where it matters: with
`L` = 7.9 kJ/mol it gives 0.077 Pa at 38 K, 1.2 times Fray & Schmitt's
and 2.0 times Xiao et al.'s (derived).

No heat of sublimation was read as a number. Xiao et al.'s Figure 8
plots Chen et al. 1978's heats as −6.0 to −6.4 kJ/mol over 74 to 84 K,
an uncertainty of 0.01 kJ/mol "(0.17%)"; that is not the slope of
their own eq. 55 (7.5 to 8.0 kJ/mol there) and is likely another
enthalpy difference; it is not used (contradiction 2).

### 3. The code path: argon is a third condensing gas of `condense`

**What the code does.** `science::surface::condense` caps each
condensing gas at its activity times its saturation pressure at the
surface temperature, and lays the rest on the ground: N₂ first, activity
1 over its frost (issue #464); then CH₄, activity `SEA_METHANE_SHARE`
over a sea (Raoult's law) or 1 over its own ice (issue #530). Its doc
calls it "a `Definition:` (phase equilibrium and Raoult's law)". The
saturation curves are `science::volatiles`'s (frost below the triple
point, liquid above, infinite past the critical point).

**Argon on the same path.** `argon_saturation_pressure(t)`: eq. 55
below 83.806 K (slope under 26 K), the liquid ancillary up to
150.687 K, infinite above. `condense` caps argon after N₂ and CH₄ at
`activity × argon_saturation_pressure(t)`; `Condensed.condensate` holds
the argon frost. The cold trap at the tropopause (NH₃, water) does not
read argon; the climate's fixed point already calls `condense` at each
step, so argon follows the temperature with N₂.

**Argon in N₂ ice: three pictures** (Lellouch et al. 2010, § 3, read):

1. **Ideal solid solution (Raoult's law)**: the gas's pressure is its
   mole fraction in the ice times its pure vapour pressure. On Triton it
   puts CO and CH₄ 1 and 3 orders of magnitude under the measured air.
2. **Pure deposits**: as N₂ sublimates, the less volatile ice is left as
   pure grains or patches, whose vapour is the pure one, weighted by the
   area they cover for all but the main gas; Stansberry et al. 1996
   (as quoted) explain Pluto's CH₄ by such patches, warmer than the N₂.
3. **Detailed balancing layer** (Trafton 1990, Trafton et al. 1998, as
   quoted): a thin layer enriched in the less volatile gas throttles
   the N₂ and holds the air's mixing ratio at the reservoir's. Triton's
   CO fits it; its CH₄ is lower.

**Argon and N₂ mix**: near the solidus they are almost fully soluble in
each other, less so as the temperature falls, with a miscibility gap of
two hexagonal phases whose critical point is near 56 K (Yantsevich,
Prokhvatilov & Krupskii 1986, abstract, which revise Barrett & Meyer
1965's diagram, abstract). At 37 K a dilute argon (a mole fraction of
1e-5) would dissolve in the N₂ ice; no measured activity of argon in N₂
ice at those temperatures was found.

**Which one.** No observation of argon separates them (finding 4).
Recommended: activity 1 over argon's own frost, the rule `condense`
already applies to CH₄ over its ice. It is one path with no new number,
and it is the upper bound: it gives the most argon of the three. Raoult's
law would leave in the air a few 1e-5 of the activity-1 argon, the
detailed balancing about 2e-3 of it (finding 4). If the user prefers
Raoult's law, the activity is argon's mole fraction in the condensate,
`n_Ar / (n_N₂ + n_Ar)` of the frost, a `Definition:` like
`SEA_METHANE_SHARE`'s use; the detailed balancing would cap argon at
the N₂ air times the reservoir's ratio, also a `Definition:`.

The frost cover and emissivity (`frost_cover`, `frost_emissivity`) read
the N₂ and CH₄ frosts; argon's frost, a few grams per square metre at
most, is left out of them (a `Definition:` with this reason).

### 4. Checks on Triton, Pluto and the Triton-like body

The law of study 29 makes 8.68e-8 mol of ⁴⁰Ar per kg of silicate into
the air of a lid at 4.5673 Gyr (1.006e-6 mol made per kg, times
0.0863). The silicate share, 0.5 to 0.7 of the mass, is an assumption
of the check, not a source. The N₂ ice temperature is the one at which
the code's N₂ curve (Fray & Schmitt's, pinned) gives the measured air
(derived).

| Body | Mass, radius | N₂ air | N₂ ice | Argon into the air | Argon's frost (Xiao; F&S) | Argon in the air at activity 1 | Raoult; detailed balancing | Observed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Triton | 2.14e22 kg, 1353.4 km (fact sheet) | 14 µbar (Voyager) | 37.2 K | 1.3 to 1.8 Pa | 0.022; 0.036 Pa | 0.22 to 0.36 µbar, 1.6 to 2.5 % | 7e-7 Pa; 4e-5 Pa | no noble gas measured |
| Pluto | 1.303e22 kg, 1188 km (fact sheet) | about 13 µbar (fact sheet) | 37.1 K | 0.8 to 1.1 Pa | 0.020; 0.033 Pa | 0.20 to 0.33 µbar, 1.5 to 2.5 % | about 5e-7 Pa; 3e-5 Pa | Ar I 1048 Å under 0.14 R (3σ) |
| Triton-like body (study 28) | 0.0036 M⊕ at 30 au | 25 µbar | 38.17 K | about 1.3 to 1.8 Pa | 0.044; 0.070 Pa | 0.44 to 0.70 µbar, 1.8 to 2.8 % | | |

The Raoult and detailed-balancing columns take an N₂ reservoir of 0.34
to 0.5 bar (the ice N₂ of study 28's Triton-like body; argon's mole
fraction 2e-5 to 3e-5). In every picture the frost takes almost all the
argon: at activity 1 the air keeps 0.2 to 0.7 µbar of the 1 to 2 Pa
made, a few % of the air.

**Pluto.** New Horizons' Alice saw no argon (Steffl et al. 2020, § 5.2,
read): 3σ limits of 0.14 R at 1048 Å and 0.21 R at 1067 Å, that is
1.8e15 cm⁻² of argon above 480 km, where CH₄ makes the line opaque,
"roughly 6% of the column of density of methane". For atmospheres of
small eddy mixing (Strobel & Zhu 2017; Young et al. 2018) "even if the
density of argon and (molecular) nitrogen were equal at Pluto's
surface" the line would stay under the limit; it binds only atmospheres
of large eddy mixing (Luspay-Kuti et al. 2017). The limit does not bound
the 1.5 to 2.5 % of the activity-1 picture. Before the flyby, Mousis et
al. 2013 (read) used Fray & Schmitt's fits to find that pure argon ice
condenses at about 39.5 K at Pluto's protosolar share of argon, and
predicted Alice would see argon at a tenth of the protosolar share; it
did not.

**Triton.** No argon measurement exists: Zhang 2024's review (read)
says Triton's origin "remains elusive due to the lack of isotopic
measurements and data on noble gases such as argon". Broadfoot et al.
1989's abstract (Voyager's ultraviolet spectrometer) gives N₂ "with a
trace of methane" and no argon; its full text was not reached. Mousis
et al. 2013 note that at Triton's 38 K condensation as pure ices "would
largely remove" the noble gases from the air, the picture the law
takes.

**Tolerances for the tests.** The cold bodies give no measured argon
to test against. The tests check the law against its sources: argon's
air on a body at 37.2 K with 1.5 Pa of argon equals eq. 55's 0.0219 Pa
within 1 %; argon stays under 5 % of a Triton's air; on a body above
83.806 K with less argon than 0.689 bar nothing condenses.

## Summary

| Item | Value or law | Tag | Source, reach |
| --- | --- | --- | --- |
| `ARGON_TRIPLE_TEMPERATURE` | 83.806 K | `Source:` | Tegeler et al. 1999 via Xiao et al. 2025 and CoolProp (read) |
| `ARGON_TRIPLE_PRESSURE` | 68 891 Pa | `Source:` | same |
| `ARGON_SUBLIMATION` (`e1`, `e2`, `e3`; exponents 1, 1.5, 5) | −10.763, −1.526, −0.4245 | `Source:` | Xiao et al. 2025, eq. 55, 26 to 83.806 K (read) |
| `ARGON_FIT_FLOOR` | 26 K, the slope carried under it | `Definition:` | the fit's lower bound |
| Check curve | Fray & Schmitt `Ar-1`: 10.69, −893.2, −3567, 65 740, −428 000 | `Source:` (test only) | Lisse et al. 2021, Table 2 (read) |
| `ARGON_CRITICAL_TEMPERATURE`, `_PRESSURE` | 150.687 K, 4.863 MPa | `Source:` | Tegeler et al. 1999 via CoolProp (read) |
| Liquid curve | CoolProp `pS` ancillary, `n` and `t` of `Argon.json` | `Source:` | CoolProp (read) |
| Argon's activity over its frost | 1 | `Definition:` (as CH₄ over its ice) | Lellouch et al. 2010's pictures |
| Argon frost in the frost cover | left out | `Definition:` | its mass, grams per m² |

## New calibrations

None. The curve is sourced, the floor and the activity are
definitions.

## Contradictions found

1. **Study 29** (and its article) wrote that Lisse et al. 2021's Table 2
   has no argon; it has Fray & Schmitt's `Ar-1`. Corrected in both.
2. **Xiao et al. 2025, Figure 8**: the heats of sublimation plotted
   (−6.0 to −6.4 kJ/mol) are not the slope of their eq. 55 (7.5 to 8.0
   kJ/mol over 74 to 84 K, derived).
3. **The NIST WebBook's triple point** (83.8 K and 0.689 bar, Gosman et
   al. 1969) against Tegeler et al.'s (83.806 K and 68 891 Pa): within
   0.01 % and 0.01 %; the law takes Tegeler et al.'s, the anchor of
   eq. 55. Study 29's article quoted the WebBook's; it now points to the
   frost section.

## Decisions

- The user, 2026-11-25: study 29's recommendations accepted (lids'
  share 0.0863, `HALF_LIFE_K40` to 1.2522 Gyr in the argon's branch,
  potassium 280 ppm, broadening counted as air, Mars and primordial
  argon left as departures); a full study of argon's frost before any
  code (this study).
- The user, 2026-11-25, after this study: the frost law is Xiao et
  al. 2025's eq. 55, and argon condenses at activity 1 (the upper
  bound; Raoult's law and the detailed balancing were the alternatives
  not taken). Implemented in #694.

## Searched and not found

- Fray & Schmitt 2009's own text, its range for `Ar-1` (closed; HAL
  holds the record only).
- Ferreira & Lobo 2008's evaluation of argon's sublimation (closed, no
  abstract in the record).
- A measured activity of argon in N₂ ice at 30 to 60 K.
- A limit on Triton's argon (Voyager's ultraviolet spectrometer: only
  the abstract of Broadfoot et al. 1989, without argon).
- A sublimation heat of argon read as a number.

## Sources

- Barrett, C. S. & Meyer, L. 1965, J. Chem. Phys. 42, 107,
  doi:10.1063/1.1695654 (abstract).
- Broadfoot, A. L. et al. 1989, Science 246, 1459,
  doi:10.1126/science.246.4936.1459 (abstract).
- CoolProp, `dev/fluids/Argon.json` (read 2026-11-25).
- Fray, N. & Schmitt, B. 2009, Planet. Space Sci. 57, 2053,
  doi:10.1016/j.pss.2009.09.011 (through Lisse et al. 2021).
- Gosman, McCarty et al. 1969; Drii & Rabinovich 1966; Clusius &
  Weigand 1940: through the NIST WebBook's argon phase-change page
  (read).
- Lellouch, E., de Bergh, C., Sicardy, B., Ferron, S. & Käufl, H.-U.
  2010, A&A 512, L8, doi:10.1051/0004-6361/201014339, arXiv:1003.2866
  (read).
- Lisse, C. M. et al. 2021, Icarus 356, 114072, arXiv:2009.02277
  (Table 2 read).
- Mousis, O. et al. 2013, Icarus 225, 856,
  doi:10.1016/j.icarus.2013.03.008, arXiv:1303.4595 (read).
- NASA NSSDC Pluto and Neptunian satellite fact sheets (read
  2026-11-25).
- Stansberry, J. A. et al. 1996; Trafton, L. M. 1990; Trafton, L. M. et
  al. 1998 (as Lellouch et al. 2010 quote them).
- Steffl, A. J. et al. 2020, AJ 159, 274, doi:10.3847/1538-3881/ab8d1c
  (read).
- Tegeler, C., Span, R. & Wagner, W. 1999, J. Phys. Chem. Ref. Data 28,
  779, doi:10.1063/1.556037 (as Xiao et al. and CoolProp take it).
- Xiao, X., Sriskandaruban, S. & Maynard-Casely, H. E. 2025, Int. J.
  Thermophys. 46, 14, doi:10.1007/s10765-024-03469-2 (read, preprint
  rs-5370077), and the data sets of its Table 6 as it lists them.
- Yantsevich, L. D., Prokhvatilov, A. I. & Krupskii, I. N. 1986,
  doi:10.1063/10.0031462 (abstract).
- Young, L. A. et al. 2018, Icarus 300, 174 (as Steffl et al. 2020
  quote it).
- Zhang, X. 2024, arXiv:2410.04595 (read).
