# Study: boiling and the steam envelope, audit for planet PR 2d-3b

> Written 2026-11-24 for planet model PR 2d-3b, "boiling and steam"
> (design `docs/superpowers/specs/2026-11-23-planet-model-pr2d-design.md`,
> section "2d-3", track #602). PR 2d-3b ports from `legacy-final` the
> `boils` loop (`planet/mod.rs` l.517-604, `planet/climate.rs` l.1013-1060),
> `hides_surface` and `STEAM_WORLD_MIN_BAR` (`climate.rs` l.718-750) and
> the steam envelope (`planet/interior.rs` l.203-405: `turbet_thickness`,
> `steam_temperature_k`, `steam_interior`). The reader's article is
> `docs/science/planet-atmospheres.md`, sub-section *Boiling and the steam
> envelope of the rewrite (study 26)*.

## Purpose and method

Five questions from the brief of 2d-3b: the boil criterion (Kasting 1988
read at last), Turbet et al. 2020 checked against the paper rather than
legacy, `STEAM_WORLD_MIN_BAR` and the 647 K condition, the test windows
that have a source, and the climate under the envelope. The project's
rule applies: no value from memory; a value no source sets is a labelled
calibration with what was searched.

What "reached" means here, per source:

- **Read, full text**: Kasting 1988 (the scanned article, Zenodo record
  1253896; OCR text, figures read in the scan); Turbet et al. 2020
  (arXiv:1911.08878v3, every page; Eq. 2, Appendix C and Table 2 read on
  the rendered pages, v1 and v2 for Eq. 2 and Table 2); Goldblatt,
  Robinson, Zahnle & Crisp 2013 (author's accepted manuscript, UVic
  repository); Barnes et al. 2013 (arXiv:1203.5104v2, UVic repository,
  § 1-2); Boukrouche, Lichtenberg & Pierrehumbert 2021 (arXiv:2107.14150,
  § 3-4); Pierrehumbert 2023 (arXiv:2212.02644, § 1-2); Aguichine et al.
  2021 (arXiv:2105.01102, § 2-3 and 5.3, and the fit file of Zenodo
  record 4552188); IAPWS SR1-86(1992) (the release, page 3, read on the
  rendered page).
- **Read, abstract or record**: Hamano, Abe & Genda 2013 (Nature's page:
  abstract and first paragraph); Goldblatt et al. 2013's corrigendum
  (Nature's page); Kasting 1988's NTRS record.
- **Data read**: Zeng's mass-radius tables (the MgSiO₃ and Earth-like
  tables of the site Turbet et al. point to, footnote 2).
- **Not reached**: the A&A HTML of Turbet et al. 2020 (403 to scripts;
  arXiv v3 says it is the "final version published in A&A").
- **Read later, Appendix A** (after the end-of-branch review, for the
  stellar spectrum): Turbet et al. 2019 (arXiv:1906.03527), the radius
  inflation's first paper, whose model Turbet et al. 2020 use.

Numbers marked "derived" were computed here (a short Python script of
Eqs. 2 and 3 with Table 2, kept out of the repository), not read.

## Findings

### 1. `boils`: Kasting 1988 and the criterion

**What the sources say.**

- Kasting 1988 § 3a, Fig. 7: the outgoing infrared of a saturated,
  cloud-free column "levels out at higher surface temperatures at a
  value of about 310 W m⁻²", because "only that part of the atmosphere
  at pressure less than a few tenths of a bar is able to radiate to
  space". The solar constant a surface temperature needs, `S_eff =
  F_IR / F_s`, peaks at 1.4 S₀ (Fig. 7c): "the critical solar flux at
  which the greenhouse effect 'runs away' is 1.4 S₀". Past it no
  balance exists below the critical point and the surface goes to the
  post-runaway branch (Appendix A: "the surface temperature jumps
  abruptly from near 500 K to about 1500 K").
- Goldblatt et al. 2013: "If the net absorption of solar radiation
  exceeds this limit, then surface temperatures will increase in a
  'runaway greenhouse', evaporating the entire ocean"; the limit is
  282 W/m². The corrigendum changes the absorbed 294 W/m² to 286.
- **Internal heat.** Kasting 1988 § 3d reinterprets "the difference
  between the net incoming solar flux and the net outgoing infrared
  flux … as the accretionary heat flux required to sustain a given
  surface temperature"; about 150 W/m² under 0.7 S₀ triggers the
  runaway (Fig. 13). Barnes et al. 2013 § 2: if the energy supplied by
  "the Sun (Simpson, 1927), impacts (Abe and Matsui, 1988), or tidal
  heating (this work) was to exceed F_crit then … runaway heating of the
  surface would ensue, causing evaporation of the entire ocean";
  balance returns when the surface reaches "∼1400 K" or "all the water
  vapor is lost". Their Fig. 3 sums the insolation and the tidal flux.
- **The vapour bounded by the water.** Kasting 1988 § 3a: a full ocean,
  "1.4 × 10²⁴ g", gives "a surface H₂O pressure of 270 bar"; "if the mass
  of the oceans was somewhat lower, the H₂O pressure at the surface
  would vary smoothly from the saturated to the unsaturated region, and
  the transition from a moist to a runaway greenhouse would occur at a
  lower temperature". Boukrouche et al. 2021 Fig. 9: the temperature
  at which the outgoing radiation leaves the plateau rises with the
  steam's pressure, about 1050 K under 10 bar, about 1800 K from 260 to
  295 bar.
- **Moist versus runaway.** Kasting 1988 § 4: the stratosphere wets
  "for solar fluxes greater than about 1.1 S₀"; a mixing ratio over
  10⁻³ loses Earth's oceans in under 4 Gyr. Barnes et al. 2013: "the
  runaway greenhouse … happens when a known flux of energy is supplied
  to the planet, whereas the [moist greenhouse] depends most strongly on
  surface temperature".
- **After the boil.** Hamano et al. 2013 (abstract): type I planets
  "retain most of their water, which forms the earliest oceans"; type II
  planets, inside a critical distance, are "desiccated by hydrodynamic
  escape". Goldblatt et al. 2013: a cloud-free steam atmosphere absorbs
  more than the limit at today's sunlight, so "a climate bistability
  with respect to the runaway greenhouse".

**For the code.**

| Item | Value | Tag | Source |
| --- | --- | --- | --- |
| Criterion | boils when no wet balance exists for absorbed light plus internal heat | `Source:` | Kasting 1988 § 3a, 3d; Goldblatt et al. 2013; Barnes et al. 2013 § 2 |
| No temperature condition (#442) | none | follows from the criterion | same |
| Vapour bound | `min(RH p_sat(T), m_w g / 4πR²)` | `Definition:` (mass balance) | Kasting 1988 § 3a (behaviour) |
| Steam loss after the boil | energy-limited, 9 kg water per kg H | `Source:` (unchanged, study 21) | |
| Leftover kept as ocean | only if its own air has a wet balance | criterion applied again | Hamano et al. 2013 (abstract), Kasting 1988 |
| Earth's ocean unit | 1.4e21 kg | already `Definition:` (`OCEAN_MASS`) | Kasting 1988 uses the same 1.4 × 10²⁴ g |

Supported: the criterion, the role of internal heat, the bound of the
vapour by the water (a trace finds a balance), and the recondensation
rule as the same criterion applied to the leftover. Two simplifications
to write down (the page now does):

- **Bistability.** A body that boiled and whose leftover has a wet
  balance may also hold a stable steam state (Goldblatt et al. 2013).
  The model takes the wet branch; no source says which a body that
  boiled takes back.
- **No moist-greenhouse loss.** A body with a wet balance loses no
  water to escape, while Kasting 1988 loses it from about 1.1 S₀ on
  (unchanged from legacy; the rewrite's water step only escapes a
  runaway's steam).

### 2. The steam envelope: Turbet et al. 2020, read in full

**Eq. 2.** Printed (v3, § 2.2, read on the rendered page):

```text
z = ( 1 / ( ln( x/(1−x) · g²/(4πG P_t) ) · R T/(M g) ) − 1/R_core )⁻¹
```

Appendix C derives it from hydrostatics (C.1), gravity falling as `1/r²`
(C.2), the perfect gas (C.3), an isothermal `T_eff`, and `P_surf =
M_atm g / (4π R_core²)` (C.9) with `M_atm = M_core x/(1−x)` (C.10), to
C.8, `z = R_core (R_core / (ln(P_surf/P_t) R T/(M g)) − 1)⁻¹`. Both
are `1/z = M g / (R T ln(P_surf/P_t)) − 1/R_core`. **The printed Eq. 2
is not upside down**, in v1 (its C.1), v2 or v3: legacy's doc and the
science page said it was; the law legacy coded is the right one. `x` is
the water's share of the whole planet (Appendix D: `M_planet = M_core /
(1−x)`), `g` and `R_core` the core's.

**`P_transit`.** § 2.2: "Our simulations show that P_transit varies
little across the range of parameters we explored and is roughly equal
to 10⁻¹ Pa. We thus set it to this value." `Source:`, 0.1 Pa.

**Eq. 3 and Table 2.**

```text
log₁₀ T_eff = β₁ + β₂x + β₃y + β₄z + β₅xy + β₆y² + β₇x³ + β₈x²y + β₉xy² + β₁₀y⁴
```

with `x = (log₁₀ x_H₂O − α₁)/α₂`, `y = (log₁₀ g − α₃)/α₄` with `g` in
m/s², `z = (log₁₀ S_eff − α₅)/α₆` with `S_eff` in S⊕. Table 2 of v3, digit by digit:

| | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| α | −3.550 | 1.310 | 1.099 | 4.683e-1 | 7.664e-1 | 4.224e-1 | | | | |
| β | 2.846 | 1.555e-1 | 8.777e-2 | 6.045e-2 | 1.143e-2 | 1.736e-2 | 1.859e-2 | 4.314e-2 | 3.393e-2 | −1.034e-2 |

Legacy's `TURBET_ALPHA` and `TURBET_BETA` match every digit. v1 and v2
print α₁ = +3.550 and the α in another order (α₂ = 1.099, α₃ = 7.664e-1,
α₄ = 1.310, α₅ = 4.683e-1; v1 also has `y = (g − k₃)/k₄` without the
log); v3's comment: "small typos in Tables 1 and 2 have been corrected".
The α are the StandardScaler's means and deviations (Appendix B): α₁ =
−3.550 centres the water share on 2.8e-4, α₃ = 1.099 the gravity on
12.6 m/s², α₅ = 0.7664 the irradiation on 5.8 S⊕ (derived).

Eq. 3 is not Eq. 1: Eq. 1 and Table 1 give the surface temperature from
the steam's pressure; Eq. 3 and Table 2 give the envelope's effective
temperature from the water share, the input of Eq. 2. Legacy uses the
right one.

**The grid and the validity.**

| Statement | Range | Where |
| --- | --- | --- |
| Simulated for Eq. 1 | 300 to 4300 K; "roughly from 1 to 40" S⊕; 2 to 50 m/s²; 2.7e5 to 2.7e9 Pa of steam | § 2.1 |
| Structures for Eq. 2 and 3 | Zeng et al. 2016's silicate, Earth-like and iron cores; 2.7e1 to 2.7e5 bar of steam | § 2.1 |
| Valid, Eq. 1 | 1 to 30 S⊕ (above the runaway limit), 0.2 to 6 g⊕, 2.7 bar to 27 kbar, 300 to 4300 K | § 2.1 |
| Valid, Eqs. 2 and 3 | the same words: 1 to 30 S⊕, 0.2 to 6 g⊕, 2.7 bar to 27 kbar, 300 to 4300 K; error "within a few percent", at most about 10 % | § 2.2 |
| Fit data | 16 488 simulations | Fig. B.2 |

The validity of Eqs. 2 and 3 repeats Eq. 1's (2.7 bar to 27 kbar), while
their structures span 27 bar to 270 kbar; 6 g⊕ (58.8 m/s²) is past the
50 m/s² simulated. Both are the paper's own words; the code clamps to
the stated ranges, the pressure to the structures' (below).

**The clamps of Eq. 3's inputs**, each bound a `Source:`:

- `S` to 1 to 30 S⊕ (§ 2.2);
- `g` to 0.2 to 6 g⊕ (§ 2.2; `g⊕` the standard gravity, 9.80665 m/s², a
  `Definition:` since the paper gives no number);
- the water share to the shares whose steam weighs 27 bar to 270 kbar
  at the planet's gravity, through `P = x/(1−x) g²/(4πG)` (§ 2.1).

Why 270 kbar and not § 2.2's 27 kbar: the paper's main result (§ 3.1)
is that steam planets have "a significantly larger radius than in the
condensed water configuration". On the #492 body (core 4.22 M⊕, Zeng's
Earth-like table 1.48 R⊕, 11.7 % water, 5.6e5 bar) Eq. 3 clamped at
27 kbar gives 953 K and 1.59 R⊕ at 1 S⊕, under the 1.64 R⊕ legacy gave
it condensed; clamped at 270 kbar 1658 K and 1.68 R⊕; unclamped 2065 K
and 1.73 R⊕ (derived). Only the temperature is clamped: Eq. 2 is
hydrostatics and takes the planet's own share and gravity.

**Constants of Eq. 2.** The paper uses R = 8.314, M = 1.8e-2 kg/mol and
G = 6.67e-11. The rewrite has `constants::MOLAR_GAS_CONSTANT` (exact),
`radiation::gases::H2O_MOLAR_MASS` (18.015e-3, IUPAC) and
`constants::GRAVITATIONAL_CONSTANT` (6.67430e-11); they move `z` by under
0.1 % (derived). Use the rewrite's.

**The stellar spectrum** (added after the end-of-branch review). Turbet
et al. 2020 compute their fits with the model of Turbet et al. 2019
(§ 2.1: "For more details on the model, we refer the reader to Appendix
A of Turbet et al. (2019)"); the 2020 paper itself names no spectrum.
Turbet et al. 2019, Appendix A (read): "For the radiative transfer
calculations, the Sun (assumed to be the host star) is assumed to
remain fixed, at a zenith angle of 60°", and `S_eff = OLR / ((1 − A_p)
F⊕)`, `A_p` the planetary albedo under that light. So Eq. 3's `S` is a
flux of Sun-like light. The 2020 paper gives no correction for other
stars: it applies its relations to TRAPPIST-1 (§ 3.2), an ultra-cool
star, and says only that the runaway limit "depends on the type of host
star" (Appendix D, step 3). The rewrite feeds Eq. 3 the plain sum of its
sources' fluxes (`interior::steam_interior`, `sources.total_flux()`),
whatever their spectra: a steam world round a cool star, such as the
#492 body's 2400 K M9V, reads a fit made for the Sun's light. A
documented departure (the reader's page, "The stellar spectrum").

**The thickness cap.** `1/z` reaches 0 when `R T ln(P_surf/P_t)/(M g) =
R_core`: the isothermal envelope is unbound, the "U-shape" of § 3.1
where "the upper atmosphere becomes gravitationally unbounded" and
"efficient atmospheric escape mechanisms should take place"; C.9 "does
not hold for inflated atmospheres". Legacy caps `z` at `R_core`, which
binds from half that depth. `Calibration:`, kept. It binds inside the
paper's grid: on the worked example's core below (0.3 M⊕, 0.750 R⊕,
5 % water), Eq. 2 gives a bound `z` of 1.18 `R_core` at 10 S⊕ and 1.73
`R_core` at 30 S⊕, the cap binding from about 5.7 S⊕ (derived, with
the rewrite's constants; an earlier draft of this study gave 1.30
`R_core` at 30 S⊕). Searched and not found: a published
thickness, radius or Jeans-type criterion past which a steam envelope
stops being bound, in Turbet et al. 2020, Aguichine et al. 2021 and
Pierrehumbert 2023.

**The worked example** (§ 3.1): "a 0.3 M⊕ pure silicate core planet
(located just above the runaway greenhouse irradiation threshold) with a
5 % water-to-rock ratio … the transit radius lies around 1.2 R⊕. The
gravity at the transit radius is thus as low as 20 % of that at the
surface of the Earth, so ∼2 m s⁻²". Zeng's MgSiO₃ table gives 0.750 R⊕
at 0.3 M⊕ (log interpolation between 0.2467 and 0.3252 M⊕). Eqs. 2 and 3
give (derived):

| `x` | S⊕ | `T_eff` | Steam | `z` | Radius |
| --- | --- | --- | --- | --- | --- |
| 0.05 | 1 | 896 K | 17 kbar | 0.479 R⊕ | 1.229 R⊕ |
| 0.05/1.05 | 1 | 889 K | 16 kbar | 0.471 R⊕ | 1.221 R⊕ |
| 0.05 | 1.5 | 950 K | 17 kbar | 0.527 R⊕ | 1.277 R⊕ |

and 2.05 m/s² at the transit radius for the whole planet's mass,
0.3/0.95 M⊕ (Appendix D: `M_planet = M_core/(1−x)`), 1.95 m/s² for the
core's mass alone (derived). "Around 1.2 R⊕" and "∼2 m s⁻²" are
met. Legacy's 1.17 R⊕ came from its own rock radius. This is a
tier-1 test with a source that does not go through the model's
interior: Zeng's 0.750 R⊕ core in, about 1.2 R⊕ out.

**Past the fit's water shares.** Appendix A keeps `R = R_core + z` only
while the steam "is significantly lower than the total mass" and its
base pressure stays well under about 1e10 Pa, where MgSiO₃'s density
"starts to deviate from a constant value" (Fig. A.1); for 5 % water
the error is under 1 %. Appendix D: the water share "must be
'reasonable'". Aguichine et al. 2021 cover water shares of 0.1 to 1
(the Zenodo fit file: 0.1 to 1.0 by 0.1, core shares 0 to 0.9, `T_irr`
400 to 1300 K by 100 K, 20 masses from 1 to 20 M⊕), with `T_irr = T_eff
√(R★/2a)` (their Eq. 9), the zero-albedo equilibrium temperature: 400 K
is about 4.3 S⊕ round a Sun-like star (derived), and their atmosphere
model assumes "a G-type star". Their transit level is also 0.1 Pa.
Their fits are mass-radius curves,
`log R = a log M + b + exp(−d (log M + c))`, per composition and
`T_irr`, not a thickness on a given core.

| Body | Steam | `x` | S⊕ | Turbet | Aguichine |
| --- | --- | --- | --- | --- | --- |
| Turbet's example | 17 kbar | 0.05 | ~1 | inside | outside (`x`, `T_irr`) |
| #492 | 5.6e5 bar | 0.117 | ~1 | past 27 kbar and 270 kbar, past 1e10 Pa | outside (`T_irr`) |
| 30 % water Earth at 0.7 AU | 1.6e5 bar | 0.3 | 2 | past both | outside (`T_irr`) |

**Recommendation:** keep Turbet's Eqs. 2 and 3 with the clamps above,
the core uncompressed; write the departure (done on both pages). Do not
switch to Aguichine in 2d-3b: their grid starts four times further in
than the runaway limit, needs a 1000-row table with interpolation in
`science`, and gives a whole-planet radius that does not plug into the
rewrite's interior. A later issue can add it for hot water-rich planets
(`T_irr` ≥ 400 K, `x` ≥ 0.1).

### 3. `STEAM_WORLD_MIN_BAR` and the 647 K condition

- **Water's critical point.** IAPWS SR1-86(1992), section 2, "Reference
  constants" (read): `T_c` = 647.096 K, `p_c` = 22.064 MPa, `ρ_c` =
  322 kg/m³, "identical to those given in IAPS Statement, 1983". The
  rewrite already has `science::water::CRITICAL_PRESSURE` (22.064 MPa,
  `Source:` SR1-86 section 2) and `CRITICAL_POINT_TEMPERATURE`
  (647.096 K, R6-95). Nothing to add; legacy's `WATER_CRITICAL_BAR` is
  `CRITICAL_PRESSURE` in bar.
- **Why no surface shows.** Pierrehumbert 2023 § 1: "once the ocean
  surface temperature exceeds the critical point, there is no longer a
  distinction between the fluid and gaseous phase, so the atmospheric
  adiabat connects seamlessly to the supercritical water adiabat which
  extends into the deep interior". Kasting 1988 § 3a: above 647.1 K "the
  remainder of the ocean would evaporate"; a full ocean's 270 bar is
  "about 50 bar greater than the vapor pressure at the critical point".
  A column's base is supercritical when both its pressure and its
  temperature are past the critical point.
- **Ten times the critical pressure has no source.** Legacy's reasons:
  past the critical point the column is one fluid (true from `p_c`, not
  from 10 `p_c`); "several times deeper than any condensed ocean the
  model draws" (a property of the old draw); the #492 census, no
  runaway between 1e3 and 1e5 bar (the old code's output: it cannot be
  a calibration's target under the project's rules, only a regression
  net). Searched and not found: a pressure past which a steam column is
  called a steam world or hides a surface, in Turbet et al. 2020 (any
  water above the runaway limit is an atmosphere for them, from 27 bar
  on), Pierrehumbert 2023, Aguichine et al. 2021, Kasting 1988 and
  Goldblatt et al. 2013.
- **The source-based line** is the critical pressure itself, a
  `Definition:` (the base fluid supercritical). The 647 K condition then
  holds by construction: the climate keeps a steam runaway's surface no
  colder than the saturation temperature of its steam, which is 647.096
  K at and past `p_c` (`water::boiling_temperature`); it stays as a
  guard. What changes: a runaway between 220.64 and 2206.4 bar becomes a
  steam world (at most one of legacy's 383 census runaways, the one
  between 100 and 1e3 bar); a
  boiled Earth that kept its whole ocean (270 bar, Kasting 1988) is one,
  where legacy called it a runaway greenhouse.
- **The radius is a separate question.** Turbet et al. inflate the
  transit radius of every runaway with water. On an Earth core (1 M⊕,
  1 R⊕) at 1.1 to 3 S⊕ the envelope is 320 to 370 km under 27 bar, 510
  to 600 km under 270 bar, 750 to 880 km under 2206 bar (derived). Legacy
  adds the envelope only to steam worlds: a Venus-like runaway with
  100 bar of steam keeps its rock radius, though its transit radius is
  about 7 % larger. For a map the rock's radius is the surface; for a
  transit it is not.

### 4. Test windows with a source

| Legacy test | Bound | Sourced? | Tier |
| --- | --- | --- | --- |
| `a_wet_surface_past_the_moist_limit_boils` (`climate.rs:3289`) | Earth's air and ocean: no boil at 1.0 AU, boil at Venus's orbit, 0.723 AU (1.91 S⊕; legacy's 0.9 AU); a runaway does not boil; 1e-4 bar does not boil | yes: Earth keeps its oceans (observation); Kasting 1988 § 3a, Fig. 7 (a wet Venus runs away), past Kopparapu et al. 2014's 1.107 S⊕ (`habitable::runaway_flux`). Not 0.9 AU (1.23 S⊕): the model's boil threshold is 1.268 S⊕ (absorbed 299.43 W/m²), about 15 % over Kopparapu's (#680), so the verdict there would read the gap; the runaway case is the definition; the trace is the property of part 1 | 1 |
| `a_trace_of_water_does_not_boil_a_temperate_planet` (`classify.rs:504`) | not runaway, under 400 K | the "no boil" is the property; 400 K is a loose bound of the model | 1, as a property |
| `a_cool_small_planet_does_not_boil` (`classify.rs:523`) | not boiled, all water kept | property (absorbed far under the plateau) | 1 |
| `a_boil_that_escapes_all_its_water_ends_dry` (`classify.rs:568`, F0V at 1.28 S⊕ in legacy, 1.2963 S⊕ in the rewrite) | boils under its star's insolation limit (1.2964 S⊕), ends dry | the boil is a property (absorbed light, 300.785 W/m², over the saturated column's peak, 299.2 W/m²); legacy's 1.28 S⊕ lies under the model's threshold (#680); "kept 0" is the model's escape | property; tier 3 in the rewrite (a full boil loop), "kept 0" a regression net |
| `a_boil_whose_leftover_recondenses_keeps_its_ocean` (`classify.rs:652`) | boiled, not runaway, 0 < kept < 1e-3 of the water | the rule of part 1; the numbers are the model's | property 1 |
| `a_steam_runaway_weighs_only_the_water_it_kept` (`classify.rs:789`) | `before_steam` set | definition (mass balance) | 1 |
| `the_492_super_earth_is_a_steam_world` (`classify.rs:921`) | steam world; h2o > 1e5 bar; T > 1000 K; T_eq 258-280 K; top layer Steam; condensed 1.6-1.7 R⊕; steam radius > condensed and > 1.61 (the rewrite: radius over the dry core's, 1.643 against its condensed twin's 1.655 R⊕ and its core's 1.454 R⊕, #684) | T > 1000 K is under every source's post-runaway temperature (Barnes et al. ~1400 K, Kasting ~1500 K, Goldblatt ~1600 K); "steam radius > condensed" is Turbet § 3.1; T_eq is a definition of the star and orbit; h2o > 1e5 bar follows from the water kept; 1.6-1.7 R⊕ and 1.61 R⊕ are the old code's output | properties 1; 1.61 and 1.6-1.7 tier 2 |
| `a_thick_steam_runaway_settles_past_the_end_of_the_plateau` (`climate.rs:3978`, 30 % water, 0.7 AU) | h2o > 1e5 bar, 1500 to 2500 K, no liquid | yes, as an envelope: Kasting 1988 (over 1500 K for a full ocean), Goldblatt et al. 2013 (a stable steam state from about 1600 K), Boukrouche et al. 2021 § 4.3 (1835 to 1853 K under 311 W/m², 2364 to 2451 K under 1343 W/m², at 260 bar). The body absorbs about 520 W/m² (derived, 2.04 S⊕ under an albedo near 0.25), between the two. It extrapolates Boukrouche's 295 bar to 1.6e5 bar, which their Fig. 9 (constant past ~295 bar) allows | 1 |
| `thin_steam_over_rock_stays_a_runaway_greenhouse` (`classify.rs:1037`) | no steam world, no Steam layer | property of the line (its steam is far under 220 bar whichever line) | 1 |
| `a_hot_icy_moon_is_no_steam_world_without_a_deep_column` (`classify.rs:1060`) | Europa at 0.3-0.7 AU | property of the line | 1 |
| `steam_inflates_the_radius_with_the_water_share` (`interior.rs:738`) | radius grows with the share; mass and gravity consistent | Eq. 2 (monotone in `x`); definition | 1 |
| `steam_replaces_the_condensed_water_layer` (`interior.rs:762`) | layers Iron, Rock, Steam; masses sum to 4.78 | definition | 1 |
| New: Turbet's worked example | 1.2 R⊕ ± 5 % on a 0.750 R⊕, 0.3 M⊕ core with 5 % water at 1 S⊕ | Turbet et al. 2020 § 3.1, Zeng's table | 1 |
| New: a steam world larger than its condensed twin (`a_steam_world_is_larger_than_its_condensed_twin`) | 5 M⊕, 3 % water, 1 S⊕: the steam world's radius over the condensed twin's | Turbet et al. 2020 § 3.1 (property), inside the structures of § 2.1 (27 bar to 270 kbar), past § 2.2's 27 kbar | 1 |
| New: the #492 body on its core (`the_492_steam_world_stands_on_its_core`) | radius over the dry core's outer radius | Turbet et al. 2020 § 3.1 (the envelope adds to the core); outside the grid the condensed twin is larger (#684) | 1 |

Tier 1 cannot build the #492 system itself (no system generated
outside the shared references); the properties above run on a body
built in the test. The pinned 1.61 R⊕ and 1679 K go to the tier-2 net
only if a reference system reaches a steam world.

### 5. The climate under the envelope

The spec keeps legacy's "the climate is not solved again under the new
gravity". In the rewrite this is less of a departure than in legacy:

- A water world past the water laws (`Water::BeyondLaw`) has the dry
  planet as its bulk, and the climate reads the bulk's gravity and
  radius (`ClimateInputs::of`, `climate/mod.rs` l.208-233): the core's
  `g_core` and `R_core`. Turbet's Eqs. 1 and 3 take "the surface
  gravity (at the interior-atmosphere boundary)", and C.9 sets the
  surface pressure with `g_core` and `R_core`. So the climate's surface
  is the one the paper uses. Legacy ran the climate on the condensed
  planet instead (#492: 1.775 g⊕ condensed against 1.93 g⊕ at the core,
  derived).
- **A steam world formed with a water layer is a departure.** The
  above holds for a water world past the laws (formed at 355 K or more,
  about 3.6 S⊕ and over). A steam world formed with a water layer
  (under 355 K, as near the runaway limit) has the condensed water
  world for its bulk, so its climate reads the condensed planet's
  gravity, not the core's: for the #492 body about 1.78 g⊕ (4.78 M⊕ at
  legacy's condensed 1.64 R⊕) against 1.93 g⊕ at its core (4.22 M⊕ at
  Zeng's 1.48 R⊕), some 8 % lower (derived). A documented departure
  (the reader's page, "The climate under the envelope").
- What the climate does not see is the lower gravity at the radiating
  level: about 1.65 g⊕ at the #492 body's transit radius against 1.93 at
  its core (derived, 15 % lower). The limiting outgoing radiation "is
  only weakly dependent on gravity" (Pierrehumbert 2023, after
  Pierrehumbert 2010); Kopparapu et al. 2014 move the inner edge by
  about −10 % to +7 % from 0.1 to 5 M⊕. The effect is a few per cent
  of the plateau at most. A documented simplification, not a
  calibration.
- **The steam loss on the inflated body** (the spec: "the steam loss and
  shoreline read that body instead of the condensed radius") has
  support: Turbet § 3.1 on escape at the low gravity of the transit
  radius. But the envelope's radius depends on the water kept, which
  depends on the loss: one pass (the envelope of the water before the
  loss) or a fixed point is a choice for the plan. Legacy computed both
  losses on the condensed body.

## Summary

| Item | Legacy | Value for 2d-3b | Tag | Source, reach |
| --- | --- | --- | --- | --- |
| `boils` criterion | no wet balance, absorbed + heat | same | `Source:` | Kasting 1988 (read), Goldblatt et al. 2013 (read), Barnes et al. 2013 (read) |
| Vapour bound | `min(RH p_sat, m g/4πR²)` | same | `Definition:` | mass balance; Kasting 1988 § 3a |
| Recondensed leftover | kept if its air has a wet balance | same | the criterion again; bistability a simplification | Goldblatt et al. 2013; Hamano et al. 2013 (abstract) |
| `CRITICAL_PRESSURE` | 220.64 bar | 22.064 MPa, already in `science::water` | `Source:` | IAPWS SR1-86 § 2 (read) |
| `CRITICAL_POINT_TEMPERATURE` | 647.096 K | already in `science::water` | `Source:` | IAPWS R6-95 |
| `STEAM_WORLD_MIN_BAR` | 10 `p_c`, "Calibration, no source" | `p_c`, `CRITICAL_PRESSURE` (220.64 bar) | `Definition:` | user's decision, 2026-11-24 |
| 647 K in `hides_surface` | condition | guard, holds by construction past `p_c` | `Definition:` | |
| Eq. 2 | Appendix C form | same | `Source:` | Turbet et al. 2020 Eq. 2, C.8 (read) |
| `P_surf` | `x/(1−x) g²/(4πG)` | same | `Source:` | C.9, C.10 |
| `TURBET_TRANSIT_PA` | 0.1 Pa | 0.1 Pa | `Source:` | § 2.2 |
| `TURBET_ALPHA`, `TURBET_BETA` | Table 2 | same, every digit | `Source:` | Table 2 of v3 |
| `TURBET_INSOLATION` | 1-30 S⊕ | same | `Source:` | § 2.2 |
| `TURBET_GRAVITY_EARTH` | 0.2-6 g⊕ | same, `g⊕` = `STANDARD_GRAVITY` | `Source:`; `g⊕` `Definition:` | § 2.2 |
| `TURBET_STEAM_PA` | 2.7e6-2.7e10 Pa | same | `Source:` (§ 2.1 grid); upper bound over § 2.2's 27 kbar, from § 3.1 | § 2.1, 2.2, 3.1 |
| `R`, `M_H₂O`, `G` | own constants | the rewrite's | `Definition:` / `Source:` (existing) | |
| Thickness cap | `R_core` | `R_core` | `Calibration:` | searched, not found |
| Past ~10 % water, past 27 kbar | Turbet clamped | same | departure, documented | Turbet App. A; Aguichine et al. 2021 (read) |
| Climate gravity | condensed body | the dry bulk (Turbet's `g_core`) past the water laws; the condensed body for a steam world formed with a water layer (1.78 against 1.93 g⊕ for #492) | simplification at the radiating level; departure for a water layer; both documented | Turbet Eqs. 1, 3, C.9; Pierrehumbert 2023 |

## New calibrations

Two at most, the limit of the design:

1. **The steam envelope's thickness cap** (`R_core`), legacy's, kept:
   no source sets where a steam envelope stops being bound.
2. **`STEAM_WORLD_MIN_BAR`, only if the user keeps 10 `p_c`.** With the
   recommended `p_c` it is a `Definition:` and the PR has one
   calibration.

No other number of 2d-3b is a calibration: every other one is a
`Source:` from Turbet et al. 2020 or IAPWS, or a `Definition:`.

## Contradictions found

- The science page and legacy's doc: "the printed Eq. 2 has `RT/(Mg)`
  upside down". It does not, in any version (v1 to v3); corrected on the
  page.
- The science page: "the paper's own example comes back 1.17 R⊕". On
  the silicate core the paper used (Zeng's table, 0.750 R⊕) it comes
  back 1.23 R⊕; 1.17 was legacy's rock. Corrected.
- Turbet et al. 2020 itself: the validity of Eqs. 2 and 3 (2.7 bar to
  27 kbar) repeats Eq. 1's, while their structures span 27 bar to
  270 kbar; the stated 6 g⊕ is past the simulated 50 m/s².
- arXiv v1 and v2 of Turbet et al. have a wrong Table 2 (α₁ = +3.550,
  α reordered); legacy uses v3, right.
- The science page's "Aguichine et al. 2021 from 10 %" (interiors) is
  half the story: their grid also starts at `T_irr` = 400 K, about
  4.3 S⊕, far from the runaway limit. Corrected.
- `STEAM_WORLD_MIN_BAR`'s doc gives the census as its basis: the old
  code's output, not data.
- The spec's "the steam loss and shoreline read that body" has a
  circular dependency legacy did not have (part 5).

## Open questions for the user (answered below)

1. **`STEAM_WORLD_MIN_BAR`**: the critical pressure (220.64 bar, a
   `Definition:`, recommended), or legacy's ten times it (a
   `Calibration:` with this study's "searched and not found")? The
   first makes a boiled Earth that kept its 270 bar of ocean a steam
   world, as in Pierrehumbert 2023's picture of a supercritical column;
   the second keeps legacy's classes.
2. **Which runaways get the steam envelope's radius**: steam worlds only
   (legacy: the map's surface is the rock otherwise), or every runaway
   with steam from Turbet's 27 bar on (its transit radius, 5 to 12 %
   larger on an Earth core)? This study recommends legacy's choice for
   the planet's radius, the transit radius being an observable the
   rewrite does not show yet.
3. **The steam loss on the inflated body**: one pass (the envelope of
   the water before the loss, then the loss once) or a fixed point?
   Either changes the water kept against legacy.
4. **Bistability and the moist greenhouse**: keep both simplifications
   (the wet branch when one exists; no water loss without a runaway),
   or file issues for later?
5. **Aguichine et al. 2021** for hot water-rich planets (`T_irr` ≥ 400 K,
   `x` ≥ 0.1): an issue for later, as recommended?

## Decisions (user, 2026-11-24)

- `STEAM_WORLD_MIN_BAR` is water's critical pressure,
  `science::water::CRITICAL_PRESSURE` (220.64 bar), a `Definition:`,
  not ten times it. The PR has one calibration: the thickness cap.
- Turbet et al.'s envelope and radius only for steam worlds
  (`hides_surface`), as in legacy.
- The steam loss and the cosmic shoreline read the inflated body in one
  pass: the envelope is computed on the water handed to the loss, then
  the loss reads that radius. No fixed point; documented as a
  deliberate upper bound of the loss.
- Both simplifications are kept as documented departures: the wet
  branch when a stable steam state coexists, and no moist-greenhouse
  water loss. Their issues, and Aguichine et al. 2021's, are filed
  separately.
- A regulated climate is judged too: legacy skipped a climate its
  carbonate thermostat holds, taking the thermostat's balance (on the
  climate's column at 288 K) for a wet one; `boils` now asks for a wet
  balance on the saturated column whether the thermostat holds the
  climate or not, so a regulated planet past the saturated column's
  peak boils.
- After the steam loss, the steam world line is read again on the
  water kept: the envelope is built only if the kept steam still weighs
  at least the critical pressure; otherwise the planet is a runaway
  without an envelope. The climate is not solved again (its air holds
  more water vapour than the water kept, a documented departure).

## Searched and not found

- A pressure past which a steam column is called a steam world or hides
  a planet's surface (Turbet et al. 2020, Pierrehumbert 2023, Aguichine
  et al. 2021, Kasting 1988, Goldblatt et al. 2013).
- A published bound on a steam envelope's thickness or radius before it
  is unbound (the same, and Turbet et al.'s Appendices A, C and D).
- A rule for which climate branch a boiled body takes back when both a
  wet balance and a steam state exist (Goldblatt et al. 2013 name the
  bistability; Hamano et al. 2013's full text was not reached).
- A steam-envelope fit valid near the runaway limit past a few per cent
  of water or 27 kbar.

## Sources

- Aguichine, A., Mousis, O., Deleuil, M. & Marcq, E. 2021, Mass-radius
  relationships for irradiated ocean planets, ApJ 914, 84,
  doi:10.3847/1538-4357/abfa99, arXiv:2105.01102 (read); fits:
  Zenodo, doi:10.5281/zenodo.4552188 (read).
- Barnes, R., Mullins, K., Goldblatt, C., Meadows, V. S., Kasting, J. F.
  & Heller, R. 2013, Tidal Venuses: triggering a climate catastrophe via
  tidal heating, Astrobiology 13, 225, doi:10.1089/ast.2012.0851,
  arXiv:1203.5104v2 (read, § 1-2).
- Boukrouche, R., Lichtenberg, T. & Pierrehumbert, R. T. 2021, Beyond
  runaway: initiation of the post-runaway greenhouse state on rocky
  exoplanets, ApJ 919, 130, doi:10.3847/1538-4357/ac1345,
  arXiv:2107.14150 (read, § 3-4).
- Goldblatt, C., Robinson, T. D., Zahnle, K. J. & Crisp, D. 2013, Low
  simulated radiation limit for runaway greenhouse climates, Nature
  Geosci. 6, 661, doi:10.1038/ngeo1892 (accepted manuscript, read);
  corrigendum doi:10.1038/ngeo2296 (read).
- Hamano, K., Abe, Y. & Genda, H. 2013, Emergence of two types of
  terrestrial planet on solidification of magma ocean, Nature 497, 607,
  doi:10.1038/nature12163 (abstract and first paragraph).
- IAPWS SR1-86(1992), Revised supplementary release on saturation
  properties of ordinary water substance, section 2 (read).
- Kasting, J. F. 1988, Runaway and moist greenhouse atmospheres and the
  evolution of Earth and Venus, Icarus 74, 472,
  doi:10.1016/0019-1035(88)90116-9 (read, Zenodo record 1253896).
- Kopparapu, R. K. et al. 2014, Habitable zones around main-sequence
  stars: dependence on planetary mass, ApJL 787, L29,
  doi:10.1088/2041-8205/787/2/L29 (as study 25 and
  `docs/science/habitable-zone.md` read it).
- Pierrehumbert, R. T. 2023, The runaway greenhouse on subNeptune
  waterworlds, ApJ 944, 20, doi:10.3847/1538-4357/acafdf,
  arXiv:2212.02644 (read, § 1-2).
- Turbet, M., Ehrenreich, D., Lovis, C., Bolmont, E. & Fauchez, T.
  2019, The runaway greenhouse radius inflation effect, A&A 628, A12,
  doi:10.1051/0004-6361/201935585, arXiv:1906.03527 (Appendix A read:
  the climate model, run under the Sun's light).
- Turbet, M., Bolmont, E., Ehrenreich, D., Gratier, P., Leconte, J.,
  Selsis, F., Hara, N. & Lovis, C. 2020, Revised mass-radius
  relationships for water-rich rocky planets more irradiated than the
  runaway greenhouse limit, A&A 638, A41,
  doi:10.1051/0004-6361/201937151, arXiv:1911.08878v3 (read in full;
  v1 and v2 for Eq. 2 and Table 2).
- Zeng, L., Sasselov, D. D. & Jacobsen, S. B. 2016, Mass-radius relation
  for rocky planets based on PREM, ApJ 819, 127,
  doi:10.3847/0004-637X/819/2/127 (the MgSiO₃ and Earth-like tables of
  the author's site, read).
