# Study: envelope escape of giants and Neptunes, and naked cores (issue #497, part b)

Status: decided by the user on 2026-12-08 (Decisions, below).

Study for issue #497, part (b): whether the energy-limited XUV escape the
model applies holds for gas giants and Neptune-mass planets, what shapes the
hot-Neptune desert, and whether a naked (chthonian) core deserves a class or
a tag. It also settles the factor 4 of issue #702. Part (a), escape around hot
F and A hosts (#701), and part (c), the check against the radius valley
and the desert (#1151), are out of scope.

State of the model read on `main` 8f9efb28:

- `crates/science/src/escape.rs`: `ΔM = η π R³ F / (G M)`, Owen & Wu 2017
  eq. 19, `EFFICIENCY = 0.1`, no Roche-lobe factor, no validity domain;
  `MIN_ENVELOPE = 1e-3` (calibration); boil-off ceiling of Tang, Fortney &
  Murray-Clay 2024; runaway of giants puffier than 0.1 g/cm³ above 100 F⊕
  (Thorngren, Lee & Lopez 2023).
- `crates/system/src/planet/escape.rs` applies it to every enveloped body
  (mini-Neptunes, ice giants of 10-30 M⊕ including hot Neptunes, giants from
  30 M⊕) with the radius before the loss.
- `crates/science/src/orbit.rs`: the Roche period `12.6 h (ρ / 1 g cm⁻³)^-½`
  (Rappaport et al. 2013); `crates/system/src/draw/place.rs` keeps a hot
  Jupiter's periapsis beyond twice the Roche separation (Ford & Rasio 2006).
- `docs/science/planet-atmospheres.md`, "Envelope escape": the law, the
  efficiency (Owen & Wu § 2.2 and eq. 31), the runaway (study 62),
  calibration targets (Jupiter at 0.05 AU keeps over 99 %).

Every paper below was read in its arXiv PDF unless marked otherwise; the
quotes are from the extracted text.

## 1. Is the energy-limited formula valid for giants and Neptunes?

### 1.1 The factor 4 of #702 is a convention, not a bug

The energy-limited rate is written with different prefactors. Each value of
the efficiency belongs to the convention it was measured in.

| Source | Rate | Convention of `η` |
| --- | --- | --- |
| Owen & Wu 2017, eq. 19 | `η π R_p³ L_HE / (4π a² G M_p)` = `η π R_p³ F / (G M_p)` | footnote 6: "defined as if the high-energy photons are intersected by a cross-section πR_p²" |
| Lecavelier des Etangs 2007, eq. 14 | `F_EUV π R_p³ / (G M_p)` (ε = 1) | same |
| Murray-Clay et al. 2009, eq. 19 | `ε π F_UV R_p² / (G M_p / R_p)`, ε = 0.3 | same |
| Owen & Jackson 2012, eq. 1 | `η L_HE R_p³ / (4 G M_p a² K)` | same, with Erkaev's K |
| Salz et al. 2016, eq. 1 | `3 β² η F_XUV / (4 K G ρ_pl)` = `β² η π R³ F / (K G M)` | same; simulated rates divided by 4 "from averaging the irradiation over the planetary surface" (§ 4.2) |
| Kubyshkina et al. 2018, eq. 1 | `π η R_pl R_eff² F_XUV / (G M_pl K)` | same |
| Caldiroli et al. 2022, eq. 1 / A.1 | `η 3 F_XUV / (4 G K ρ_p)` | same, `β²` folded into η |
| Vissapragada et al. 2022, eq. 2 | `ε π R_p³ F_XUV / (K G M_p)` | same |
| Kurokawa & Nakamoto 2014, eq. 4 | `η π F_XUV R_XUV³ / (G M_p K_tide)` | same, at R_XUV |
| Owen & Schlichting 2024, eq. 17 | `η π R_XUV³ F_XUV / (4 G M_p)` | "the factor of 4 ... accounts for the fact planets absorb flux over an area of πR²_XUV, but mass-loss can occur over the full sphere" (§ 2.1.3, citing Owen 2019) |

Owen 2019 (the review Owen & Schlichting cite), § 3.3, eq. 6, writes the
rate without the 4 and says: "Equation 6 exists in the literature with many
different pre-factors ... Such choices are moot, as Equation 6 contains an
efficiency parameter (η)". Owen & Schlichting's eq. 17 also takes `R_XUV`,
larger than `R_p`, where the code takes the photospheric radius.

Verdict for #702: the code's law and its `η = 0.1` are both Owen & Wu's, in
the convention every other source above uses; it is not 4 times too strong.
It would be 4 times too strong only against an efficiency measured in Owen &
Schlichting's convention, and the code does not take one. Hydrodynamic and
observed efficiencies in the code's convention are 0.1 to 0.4 for
low-potential planets (below), so 0.1 is, if anything, low for Neptunes.
Proposed: close #702 with this table, and add the convention to the doc
comment of `EFFICIENCY` (Owen & Wu footnote 6).

### 1.2 Efficiency against the gravitational potential

All sources agree that a constant efficiency fails for deep potential wells.
`φ = G M_p / R_p` in erg/g (cgs), the variable of Salz and Caldiroli.

**Salz et al. 2016** (A&A 585, L2, arXiv:1511.09348), 1D TPCI hydrodynamics
of 18 + 6 hot gas planets:

- Abstract: energy-limited escape "is valid only for planets with a
  gravitational potential lower than log10(−ΦG) < 13.11 erg g⁻¹";
  planets above about 13.6 "exhibit more tightly bound atmospheres in which
  the complete radiative energy input is re-emitted", i.e. no
  hydrodynamic wind.
- Eq. 6, the evaporation efficiency (`v = log10(−ΦG)`):
  `log10 η_eva = −0.50 − 0.44 (v − 12.0)` for `12.0 < v ≤ 13.11`;
  `log10 η_eva = −0.98 − 7.29 (v − 13.11)` for `13.11 < v < 13.6`;
  stable (no wind) from 13.6. "For smaller planets up to HAT-P-11 b ... a
  constant evaporation efficiency of η_eva = 0.23 is a reasonable
  approximation" (§ 4.2).
- Eq. 4, the expansion of the absorbing radius:
  `log10 β = max(0, −0.185 log10(−ΦG) + 0.021 log10 F_XUV + 2.42)`;
  "negligible for massive hot Jupiters", up to 4 times the rate for
  super-Earth-sized planets. `η_eva` was derived with these β in eq. 1, so
  the two go together.
- Eq. 2, the Roche-lobe factor of Erkaev et al. 2007, "valid for a ≫ R_Rl >
  R_pl and M_st ≫ M_pl".
- Domain: hydrogen-helium thermospheres up to solar metallicity, "freely
  escaping" (no stellar-wind confinement, no strong planetary field);
  simulated at the systems' present fluxes. Owen & Wu 2017 (§ 4.5) chose
  not to use it as less appropriate "for young, active stars which drive
  most of the mass-loss".

**Caldiroli et al. 2022** (A&A, arXiv:2112.00744), ATES 1D
photoionisation hydrodynamics, 16 planets, `log φ` 12.15 to 13.56, radii
above 0.15 R_J (§ 2; the conclusions misprint "below"):

- A threshold `log φ_thr ≈ 12.9 to 13.2` above which "the evaporation
  efficiency ... plummet[s] with increasing φp, by up to 4 orders of
  magnitude below the energy-limited value" (abstract); "the energy-limited
  formula (that is, Equation 1 with η ≃ 0.3-1) severely overestimates the
  mass outflow rates for gas giants" (§ 5).
- Below the threshold, above `F_XUV ≃ 10⁴⁻⁵ erg cm⁻² s⁻¹`, Lyman-α cooling
  lowers the efficiency, "largely independent of φp".
- Appendix A: a fit `η_eff(F_XUV/ρ_p, K φ_p)` (eqs. A.2 to A.7), within
  0.16 dex of ATES, "formally valid within ... 10² ≲ F_XUV/ρ_p ≲ 10⁶ and
  10^12.17 ≲ Kφ_p ≲ 10^13.29 (in cgs units)".

**Owen & Jackson 2012** (MNRAS 425, 2931, arXiv:1206.2367), X-ray and EUV
hydrodynamics, § 5.2.2 and Fig. 13: the wind efficiency "is low (≲ 0.1) for
planets with Neptune masses and above ... Jupiter mass planets drive the
least efficient winds, with efficiencies of ∼ 0.01"; "this efficiency value
is certainly not fixed over orders of magnitude in both planetary mass and
radius". Owen 2019, § 3.4: efficiencies of super-Earths and mini-Neptunes
"∼10%".

**Owen & Wu 2017** (ApJ 847, 29, arXiv:1705.10810), § 4.5, eq. 31:
`η = 0.1 (v_esc / 15 km s⁻¹)⁻²`, the normalisation "chosen to reproduce the
observed distribution around 10 days"; footnote 8: "only suitable in a
narrow range of parameter space ... should not be used to describe the
results from radiation-hydrodynamic evaporation models". Not a candidate.

**Vissapragada et al. 2022** (AJ, arXiv:2204.11865), metastable
helium of seven gas giants round K dwarfs, Parker-wind fits: "a mean
energy-limited outflow efficiency of ε = 0.41 +0.16 −0.13" (abstract), in
the code's convention (their eq. 2), for WASP-69 b, HAT-P-18 b, HAT-P-26 b,
NGTS-5 b, WASP-177 b (WASP-52 b and WASP-80 b excluded, their outflows far
below prediction). This is higher than Salz's fit at the same potentials
(WASP-69 b, log φ = 12.65 in Caldiroli's Table 1: Salz gives 0.18).

Values at typical bodies (`φ` and Salz's eq. 6 computed here; `K` from
Erkaev eq. 11 round 1 M☉):

| Body | log φ | Salz η_eva | Owen & Wu eq. 31 | K at 0.03 AU | K at 0.05 AU |
| --- | --- | --- | --- | --- | --- |
| Mini-Neptune 5 M⊕, 2.5 R⊕ | 12.10 | 0.29 | 0.10 | 0.69 | 0.81 |
| Neptune 17 M⊕, 3.9 R⊕ | 12.44 | 0.20 | 0.04 | 0.68 | 0.81 |
| Hot Neptune 20 M⊕, 5 R⊕ | 12.40 | 0.21 | 0.045 | 0.62 | 0.77 |
| Sub-Saturn 30 M⊕, 7 R⊕ | 12.43 | 0.21 | - | 0.54 | 0.72 |
| Saturn-like 95 M⊕, 9.4 R⊕ | 12.80 | 0.14 | - | 0.57 | 0.74 |
| HD 209458 b, 0.69 M_J, 1.38 R_J | 12.95 | 0.12 | - | 0.48 | 0.68 |
| Inflated 1 M_J, 1.3 R_J | 13.13 | 0.07 | - | 0.56 | 0.73 |
| Jupiter, 1 M_J, 1 R_J | 13.25 | 0.010 | 0.006 | 0.66 | 0.79 |
| 2 M_J, 1.1 R_J | 13.51 | 1e-4 | - | 0.70 | 0.82 |
| TOI-849 b, 40.8 M⊕, 3.44 R⊕ | 12.87 | 0.13 | - | 0.79 | 0.87 |

Reading for the model:

- Neptunes and sub-Saturns (log φ 12.1 to 12.8): energy-limited holds
  (Salz, Caldiroli); the sourced efficiency in the code's convention is
  0.14 to 0.29 (Salz), about 0.4 observed (Vissapragada), against the
  code's 0.1. With Erkaev's `1/K` (1.2 to 1.9 at 0.03-0.05 AU) and Salz's
  `β²` (about 2.6 for a 20 M⊕, 5 R⊕ planet at 10⁴ erg cm⁻² s⁻¹), the
  code's loss for a hot Neptune is low by a factor of 2 to 10, not high.
- Jupiter-mass giants (log φ ≈ 13.1 to 13.3): the efficiency falls to
  0.01-0.07; above about 2 M_J (13.6) there is no wind. The code's 0.1 is
  10 times too high there, but harmless: Jupiter at 0.05 AU already keeps
  over 99 % at η = 0.1 (calibration target of planet-atmospheres.md), and
  Vissapragada's eq. 7 shows giants at the desert's upper edge lose under
  10 % even at ε = 0.41 for life.
- Puffy, light giants: what strips them is the runaway (study 62), which
  holds "Even at a low η=0.01" (Thorngren et al. 2023, § 3.1), so the
  efficiency choice does not move it.

### 1.3 The recombination-limited regime

Murray-Clay, Chiang & Murray 2009 (ApJ 693, 23, arXiv:0811.0006), for a
0.7 M_J, 1.4 R_J planet at 0.05 AU: energy-limited, `Ṁ ∝ F_UV^0.9`, below
about 10⁴ erg cm⁻² s⁻¹; above it "radiative losses and plasma recombination
force Ṁ to increase more slowly as F_UV^0.6" (abstract), with the estimate
`Ṁ_rr-lim ∼ 4 × 10¹² (F_UV / 5 × 10⁵ erg cm⁻² s⁻¹)^½ g s⁻¹` (eq. 20),
computed along the substellar ray over 4π; averaging the flux over the
surface lowers the rates "by factors of 3–4" (Fig. 7 caption, § 3.3).
Their conclusion: winds "cannot significantly alter planetary masses during
any evolutionary stage" for hot Jupiters (abstract; at most 0.06 % before
and 0.6 % during the main sequence).

The limit only lowers the loss at the young star's high flux. Eq. 20 is
normalised to one planet; the general semi-analytic form (Kurokawa &
Nakamoto 2014, eqs. 5 to 9: isothermal sonic flow at 10⁴ K, base density
from photoionisation-recombination balance, `α_rec = 2.7e-13 cm³ s⁻¹`,
`hν₀ ≈ 20 eV`) needs the flux history, not the fluence the code integrates,
and the transition criterion of Owen & Alvarez 2016 (not read). For giants
it would only strengthen "they keep their envelope"; for Neptunes it would
lower the early loss. Not proposed for (b).

### 1.4 Roche-lobe effects

**Erkaev et al. 2007** (A&A 472, 329, arXiv:astro-ph/0612729), eq. 11:

```text
K = (ξ − 1)² (2ξ + 1) / (2ξ³) = 1 − 3/(2ξ) + 1/(2ξ³),   ξ = r_Rl / r_pl
r_Rl ≈ a (M_pl / (3 M_star))^(1/3)
```

with the enhancement `1/K` "about 2" for HD 209458 b and 2.4 for
OGLE-TR-56 b (Table 1). Table 1 does not follow eq. 11 at its own ratios:
HD 209458 b's printed `K` = 0.47 at `ξ` = 3.9 is 0.62 by eq. 11 (0.619 by the
exact Roche potential of eq. 1), OGLE-TR-56 b's 0.41 at 3.0 is 0.52, and
OGLE-TR-132 b, OGLE-TR-10, OGLE-TR-113 b and TrES-1 disagree too (TrES-1's
listed parameters give `ξ` = 2.9, not 4.9); OGLE-TR-111 b (5.8, 0.74)
agrees. The model uses eq. 11; § 1.2's table is eq. 11. Valid for `d ≫ r_Rl > r_pl` and `M_star ≫ M_pl`
(§ 2, eq. 7). The code has no K. It is sourced, cheap (mass, radius, orbit,
star mass), and used by every rate in § 1.1 except Owen & Wu's and Owen &
Schlichting's. In the code's convention it multiplies the loss by `1/K`.

**Roche-lobe overflow.** When the planet fills its Roche lobe (`ξ ≤ 1`),
the envelope is lost dynamically. Kurokawa & Nakamoto 2014 (ApJ 783, 54,
arXiv:1401.2511) follow it after runaway escape: "runaway atmospheric escape
followed by Roche-lobe overflow may create sub-Jupiter deserts" (abstract),
with a "minimum survival mass" (§ 3.2), e.g. 200 M⊕ at 0.02 AU for a 10 M⊕
core (10 Gyr); heavier cores (30 M⊕) are stabilised. Owen & Lai 2018 (§ 3.1)
attribute that result to an efficiency of 25 % "which tends to be a
significant overestimate for giant planets" and to a flow base at 1 nbar;
with lower rates "catastrophic run-away mass-loss does not happen for
close-in hot Jupiters". The model already has both guards: no planet is
placed inside the Roche period (Rappaport et al. 2013), hot Jupiters stay
beyond twice it (Ford & Rasio 2006), and a giant that would inflate is
handled by the runaway rule. A separate overflow step is not needed.
(Up to system engine 61 the first guard read the body kept, so a giant
drawn inside its own Roche limit passed as its stripped core; study
[75](75-escape-against-the-desert-and-the-valley), § 3, found it and
engine 62 reads a gas giant as it formed, #1151.)

### 1.5 The hydro-based approximation (Kubyshkina et al. 2018)

Kubyshkina et al. 2018 (ApJL, arXiv:1810.06920), eq. 9:
`Ṁ_HBA = e^β F_XUV^α1 (d₀/AU)^α2 (R_pl/R⊕)^α3 Λ^K`, `K = ζ + θ ln(d₀/AU)`,
`Λ = G M_pl m_H / (k_B T_eq R_pl)`, two coefficient sets (Table 1) split at
`Λ = e^Σ` (eq. 10). Grid: 1-39 M⊕, 1-10 R⊕, T_eq 300-2000 K, host
0.4-1.3 M☉, density above 0.03 g/cm³, Roche radius above 1.5 R_pl, Λ < 80,
all at η = 15 %. Within a factor 5 of the grid in 85 % of cases (97 % for
Λ > 30). Its low-Λ branch is the boil-off ("planetary intrinsic thermal
energy and low gravity", § 3), which the model already takes from Tang et
al. 2024: adopting it would count that outflow twice. It does not cover
giants (Armstrong et al. 2020 apply it to a Jupiter, outside its grid, and
get 100 % loss for HD 149026 b, which they call "likely ... significant
overestimates"). Not proposed.

## 2. The hot-Neptune desert

**Boundaries.**

- Szabó & Kiss 2011 (ApJL 727, L44, arXiv:1012.4791): no planets of
  0.02-0.8 M_J, or 0.25-1.0 R_J, below 2.5 d (abstract).
- Mazeh, Holczer & Faigler 2016 (A&A 589, A75, arXiv:1602.07843), with
  `M = log10(M_p/M_J)`, `R = log10(R_p/R⊕)`, `P = log10(P_orb/d)`:
  period-mass upper edge `M = −0.99 P + 0.18` (eq. 6; likelihood
  `−(1.14 ± 0.14) P + (0.230 ± 0.045)`, eq. 9), lower edge
  `M = 0.98 P − 1.85` (eq. 10, "somewhat blurred"); period-radius upper
  `R = −0.33 P + 1.17` (eq. 14), lower `R = 0.68 P` (eq. 16); desert up
  to 5-10 d.
- Lundkvist et al. 2016 (Nature Communications, arXiv:1604.05220): no
  planets of 2.2-3.8 R⊕ above 650 F⊕ (abstract, Fig. 2).
- Castro-González et al. 2024 (A&A 689, A250, arXiv:2409.10517), Kepler
  DR25 corrected for completeness, `LR = log10(R_p/R⊕)`,
  `LP = log10(P_orb/d)` (§ 3, eqs. 6 to 9): upper
  `LR = −0.43 LP + 1.14` for LP in [0.12, 0.47]; lower
  `LR = +0.55 LP + 0.36` for LP in [−0.30, 0.47]; `LP = 0.47` (2.95 d) for
  LR in [0.61, 0.92]; `LP = +0.12` for LR in [1.08, 1.20], `LP = −0.30`
  for LR in [−0.07, 0.20]. The Neptunian ridge, an overdensity of
  5.5-8.5 R⊕ planets at 3.2 to 5.7 d (4.7σ above the desert), matching the
  hot-Jupiter pile-up; 0.1 % of close-in planets inside their desert
  against 2.2 % inside Mazeh's.
- Osborn et al. 2026 (A&A 709, A23, arXiv:2603.12345), TOI-672 b
  (50.9 M⊕, 5.31 R⊕, 3.63 d, M0 host): ridge at 3.3 ± 1.4 d for FGK hosts
  and 2.2 ± 1.0 d for M dwarfs (abstract); "the instellation at which the
  desert opens to be 830.7 ± 0.1 S⊕ around FGK stars compared to 57.8 ± 0.2
  S⊕ around M dwarfs" (§ 6), consistent with XUV escape (M dwarfs give
  more lifetime XUV per bolometric flux), while the period shift is
  "smaller than theoretical photoevaporation models predict" (0.7 d
  predicted by Hallatt & Lee 2022, not read). Already cited by the code
  (`archetype.rs`, #1111).

**What carves each edge.**

- Lower edge (Neptunes and sub-Neptunes): photoevaporation. Owen & Lai 2018
  (MNRAS 479, 5012, arXiv:1807.00012), § 3.2: "the shape of the lower
  boundary in the radius-period plane is well explained by photoevaporation
  ... if the low-mass planet population has a maximum core mass slightly
  larger than ∼10 M⊕" (core masses 10 to 13.75 M⊕, metallicities 1 to 10
  Z☉, Owen & Jackson 2012 rates, 5 Gyr). Planets near that boundary with
  measured masses have 10-25 M⊕.
- Upper edge (giants): not photoevaporation. Owen & Lai § 3.1: with
  `t_ṁ ∝ a² M_p² / (R_p³ L_HE)` the upper boundary would scale as
  `M ∝ P^(−2/3)` and "planets with X > 1 and a core mass of 10 M⊕ are able
  to resist photoevaporation"; § 4: high-eccentricity migration must
  circularise at `a_F ≈ 2 r_p ≥ 2 r_tide`, with
  `r_tide = η (M_*/M_p)^(1/3) R_p`, η = 2.7 (eq. 3, after Guillochon et al.
  2011), plus orbital decay by stellar tides (`Δt/Q'_* = 160 yr`, Q'_* ∼ 10⁷
  over 1 Gyr) for planets of 1 M_J and more. Vissapragada et al. 2022
  measure it: "photoevaporation would still be too inefficient to carve the
  upper boundary" (abstract); giants at the upper edge "have lost less than
  10% of their initial masses" (§ 6, eq. 7, f = 0.9), HAT-P-26 b near the
  lower edge a possible exception (∼50 %). Owen 2019, § 4.2.1: hot Jupiters
  lose "at most a few percent of their initial atmospheric inventories".
- Ridge: Castro-González et al. 2024 (§ 5, conclusions) support Neptunes
  brought late to the desert's edge by high-eccentricity migration,
  "surviving the evaporation that eroded Neptunes having arrived earlier".

**What this means for the model.** The model already has both mechanisms
the literature names: XUV escape for the lower edge, and the placement's
Roche floor with twice the Roche separation for hot Jupiters (Ford & Rasio
2006; equivalent to Owen & Lai's `a_F ≥ 2 r_tide` with Rappaport's 2.44
instead of 2.7) for the upper edge. Stellar-tide orbital decay is not
modelled; it is not escape and is left out of (b). Nothing should be tuned
to the boundaries: they are a tier-3 census target. A census of the drawn
population in (log P, log R) against Castro-González eqs. 6 to 9 (FGK
hosts) and Osborn's 830.7 / 57.8 S⊕ openings would show whether the model
reproduces the desert; the expected outcome from the literature is that
giants stay above the upper edge whatever η, and that the lower edge moves
with η and `1/K`.

## 3. Chthonian and naked cores

**The term.** Hébrard et al. 2004 (XIXth IAP Colloquium, arXiv:astro-ph/0312384)
propose, from Jeans escape at 10 000 K and tidal forces, that planets with
periods below 2-3 days lose their envelope and leave "the residual central
core of former hot Jupiters, which we propose to call the 'Chthonian'
planets" (abstract). Lecavelier des Etangs 2007 (A&A 461, 1185,
arXiv:astro-ph/0609744) draws the "evaporation-forbidden region" of the
potential energy against the received EUV energy, with ε = 1 (eq. 14,
`dm/dt = F_EUV π R³ / (G M_p)`), where a gaseous planet would evaporate in
less than 5 Gyr, "leaving a remaining core, an evaporation remnant (also
named a 'chthonian' planet; …)" (§ 6; the cut reference is Lecavelier des
Etangs et al. 2004, A&A 418, L1); its prediction: GJ 436 b, 55 Cnc e and
HD 69830 b "cannot be low mass gaseous planets" (abstract). Both are upper
bounds (ε = 1 or Jeans escape at an assumed 10 000 K), which later
hydrodynamics lowered by 20 to 100 (Owen 2019, § 4.2.1).

**Can a hot Jupiter lose most of its envelope by photoevaporation?** No,
except through a runaway:

- Murray-Clay et al. 2009: at most 0.6 % of the mass (abstract).
- Owen & Lai 2018, § 3.1: no runaway for close-in hot Jupiters at
  hydrodynamic rates.
- Owen 2019, § 4.2.1: "atmospheric escape is not a bulk evolutionary driver
  of giant planets"; hot Jupiters and close-in low-mass planets "are not
  genetically related through atmospheric escape".
- Armstrong et al. 2020 (Nature 583, 39, arXiv:2003.10314; the values of
  this section are those of arXiv v1, whose abstract reads "cannot provide"
  where the published one reads "cannot account for", and gives 40.8 M⊕
  and 5.5 g/cm³ where it gives 39.1 (+2.7 −2.6) M⊕ and
  5.2 (+0.7 −0.8) g/cm³), Methods § 2.11:
  from a Jupiter at TOI-849 b's orbit, 4.0 % lost over the life with the
  energy-limited law at 15 %, 0.81 % with Kubyshkina's; "Photoevaporation
  rates cannot provide the mass loss required to reduce a Jupiter-like gas
  giant" (abstract).
- Vissapragada et al. 2022: under 10 % at the upper edge.
- The exceptions are runaways of light, puffy giants: Kurokawa & Nakamoto
  2014 (small cores, about 10 M⊕, heavier ones stabilised; with an
  efficiency Owen & Lai call too high), Thorngren, Lee & Lopez 2023 (below
  about 0.1 g/cm³, already modelled, study 62), Baraffe et al. 2004/2005
  (cited by Owen 2019, not read).

**Observed candidates.** TOI-849 b (Armstrong et al. 2020): 40.8 M⊕,
3.44 R⊕, 5.5 g/cm³, P = 18.4 h, T_eq 1800 K, a pure H/He envelope "no more
than 3.9 +0.8 −0.9 %" of the mass (abstract, maximum-envelope model).
Proposed origins: tidal disruption or thermalisation after high-eccentricity
migration, giant-planet collisions (Bern models), or a core that avoided
runaway accretion (gap opening, late formation); photoevaporation removes
only the last few per cent (9.5e-10 M⊕/yr today). TOI-1853 b (Naponiello et
al. 2023, Nature 622, 255, arXiv:2309.01464; abstract only, via search):
73.2 ± 2.7 M⊕, 3.46 R⊕, 1.24 d, origin by proto-planet collisions or
high-eccentricity migration. Neither is attributed to XUV escape.

**Definition and class.** No paper read gives an envelope share that
defines a naked or chthonian core. Hébrard et al. and Lecavelier define it
by history ("residual central core of former hot Jupiters"); Owen & Lai and
Kurokawa & Nakamoto say "naked" or "stripped" core for a planet whose
envelope is entirely gone; Armstrong et al. say "remnant planetary core"
for a planet whose envelope is at most 3.9 %, an upper bound for one
planet, not a threshold. No classification scheme read (Mazeh 2016,
Castro-González 2024, Osborn 2026) has a class for it; Castro-González and
Osborn place such planets in the desert or on the ridge by period and
radius alone.

Consequences for the model:

- A class would need a threshold the literature does not give, and the
  bodies are already classed by what they are now (rocky kinds, lava
  worlds, super-Earths). A tag recording the history fits the sources: the
  remnant of a body that had a giant's or ice giant's envelope and lost it.
  It can be a definition on the model's own state, with no new number: the
  trial before the escape was a `Giant` or a `MiniNeptune` at or above
  `MINI_NEPTUNE_MAX_MASS`, and the escape (XUV loss or runaway) left
  `envelope = 0` (under `MIN_ENVELOPE`). `envelope_lost` is already
  recorded. (Amended in the Decisions: the formed body and the drawn mass
  decide, and the boil-off's loss counts too.)
- It is orthogonal to #498: a super-Mercury is a composition (a core mass
  fraction), a remnant core is a history; TOI-849 b has an Earth-like
  density, not a super-Mercury's. One body can carry both, so a tag, not a
  sibling class.
- With the sources above, the model should produce remnant cores only
  through the puffy-giant runaway (and the boil-off and XUV loss of
  Neptunes at the desert's lower edge); a Jupiter-mass remnant like
  TOI-849 b's progenitor needs collisions or tidal disruption, which the
  model does not have. That is a known absence, not a defect of the escape.

## 4. Giacalone et al. 2022, Schröder & Schmitt 2007, Fulton et al. 2017

Giacalone et al. 2022 (ApJL 935, L10, arXiv:2208.06396), § 5: around an
8 600 K A star, with the near-ultraviolet escape of García Muñoz & Schneider
2019, "close-in Neptune-size planets with masses < 14 M⊕ are susceptible to
total atmospheric stripping over 1 Gyr", and an 8 M⊕ planet at 29 d can
lose over a third of a 10 % envelope. It says nothing quantitative about
giants. It bears on #701 (no corona, NUV escape), not on (b); the
hot-Neptune archetype already keeps M to F hosts (`HOST_CLASSES`, study 63).
Schröder & Schmitt 2007 (coronae of A stars) is #701's. Fulton et al. 2017
is the radius valley, part (a). None changes part (b).

## 5. Candidate changes

| # | Value or law | Source | Domain | Sourced or calibration |
| --- | --- | --- | --- | --- |
| 1 | Keep `ΔM = η π R³ F / (G M)` and `η = 0.1`; document the convention (cross-section πR_p², no 1/4) | Owen & Wu 2017 eq. 19 and footnote 6; Owen 2019 § 3.3 eq. 6 | Owen & Wu's sample (low-mass planets) | Sourced; closes #702 as not a bug |
| 2 | Roche-lobe factor `1/K`, `K = 1 − 3/(2ξ) + 1/(2ξ³)`, `ξ = a (M_p/3M_*)^(1/3) / R_p` | Erkaev et al. 2007 eq. 11; used by Salz 2016 eq. 2, Caldiroli 2022, Vissapragada 2022 | `a ≫ r_Rl > R_p`, `M_* ≫ M_p` (ξ > 1; the placement's Roche floor keeps ξ above 1) | Sourced; raises close-in losses by 1.2 to 2 |
| 3 | Efficiency against potential, `log10 η_eva` = `−0.50 − 0.44 (v − 12.0)` (12.0 < v ≤ 13.11), `−0.98 − 7.29 (v − 13.11)` (13.11 < v < 13.6), no wind from 13.6, 0.23 below 12.0, with `β` of eq. 4 | Salz et al. 2016 eqs. 4 and 6, § 4.2 | H/He thermospheres, freely escaping, simulated at present-day fluxes; log φ 12 to 13.6 | Sourced, but it replaces `η = 0.1` for every enveloped body: it raises mini-Neptune and Neptune losses (0.2-0.29 and β² up to 4) and moves the radius valley, part (a). Needs the user's decision with (a) |
| 3b | Alternative to 3: Caldiroli et al. 2022 `η_eff` (eqs. A.2 to A.7) | Caldiroli et al. 2022, App. A | 10² ≤ F/ρ ≤ 10⁶, 10^12.17 ≤ Kφ ≤ 10^13.29 (cgs) | Sourced, narrower domain (no fit above 13.29, i.e. above about 1 M_J) |
| 4 | Recombination-limited rate at high flux | Murray-Clay et al. 2009 eq. 20; Kurokawa & Nakamoto 2014 eqs. 5-9 | Planet-specific normalisation; needs the flux history and the transition of Owen & Alvarez 2016 (not read) | Not proposed: lowers giant losses only, which are already negligible |
| 5 | Roche-lobe overflow step | Kurokawa & Nakamoto 2014 | Runaway giants with small cores | Not proposed: the placement's Roche floor and the runaway rule cover it |
| 6 | Kubyshkina et al. 2018 hydro-based approximation | arXiv:1810.06920, eq. 9, Table 1 | 1-39 M⊕, 1-10 R⊕, T_eq 300-2000 K | Not proposed: duplicates the boil-off, no giants |
| 7 | Remnant-core tag | Hébrard et al. 2004; Lecavelier 2007; Armstrong et al. 2020 (descriptive) | A body whose pre-escape trial had an ice giant's or giant's envelope and ended stripped | Definition on the model's state; no threshold exists in the literature |
| 8 | Desert census (tier 3), not a rule | Castro-González et al. 2024 eqs. 6-9; Osborn et al. 2026 § 6 (830.7 / 57.8 S⊕); Mazeh et al. 2016 eqs. 6, 10, 14, 16 | Kepler FGK (Castro-González), FGK and M (Osborn) | Sourced targets to compare, never to tune |

## Proposed changes

1. Close #702: the code's law is Owen & Wu's convention, shared by every
   source of the efficiency except Owen & Schlichting 2024; add footnote 6
   to the doc comment of `EFFICIENCY`.
2. Add Erkaev et al. 2007's `1/K` to `energy_limited_loss` (sourced, eq. 11),
   with its domain (`ξ > 1`).
3. Bound the efficiency's domain in the docs: valid for log φ below about
   13.1 (Salz 2016; Caldiroli 2022: 12.9 to 13.2); above it the constant
   0.1 is an upper bound, harmless for giants (they lose under 1 % with
   it). Decide, together with part (a), whether to replace `η = 0.1` with
   Salz et al. 2016 eqs. 4 and 6 for every enveloped body (one code path);
   applying it to giants alone would make two efficiencies for one law.
4. Keep the runaway rule (study 62) as the only path that strips a giant;
   no Roche-overflow step, no recombination limit, no Kubyshkina
   approximation.
5. Add a remnant-core tag (a definition on the escape's before and after),
   separate from the super-Mercury label of #498; no class.
6. Add a tier-3 census of the hot-Neptune desert against Castro-González et
   al. 2024 and Osborn et al. 2026, as a check, not a tuning target.

## Searched and not found

- An envelope mass fraction that defines a naked, stripped or chthonian
  core: not in Hébrard et al. 2004, Lecavelier des Etangs 2007, Kurokawa &
  Nakamoto 2014, Owen & Lai 2018, Armstrong et al. 2020, Castro-González
  et al. 2024, Osborn et al. 2026. `MIN_ENVELOPE` stays a calibration
  (study 21).
- A class for remnant cores in any population or classification paper
  read: none.
- A single efficiency law valid from mini-Neptunes to super-Jupiters and
  at young-star fluxes: Salz et al. 2016 fit present-day fluxes; Caldiroli
  et al. 2022 stop at log Kφ = 13.29; Owen & Wu 2017's eq. 31 is
  disclaimed by its authors; Vissapragada et al. 2022 measure ε ≈ 0.41 for
  Saturn-like giants, above Salz's fit at the same potentials. The spread
  (a factor 2 to 3 at log φ 12.6-13.0) is unresolved in the literature
  read.
- Not read (cited from other papers only, or not reached): Owen & Alvarez
  2016 (recombination transition), Ionov et al. 2018, Hallatt & Lee 2022,
  Baraffe et al. 2004/2005, Kurokawa & Kaltenegger 2013, Caldiroli et al.
  2021 (ATES paper I), García Muñoz & Schneider 2019, Naponiello et al. 2023
  (abstract via a search result only), Doyle et al. 2025
  (arXiv:2504.16164, downloaded, not used), Schröder & Schmitt 2007 and
  Fulton et al. 2017 (out of scope).

## Decisions (user, 2026-12-08)

- Keep `EFFICIENCY` at 0.1 and add the Roche-lobe factor `K` of Erkaev et
  al. 2007, eq. 11.
- Below the domain, for a planet filling its Roche lobe (`ξ ≤ 1`), `K` = 0:
  under any XUV light the envelope (or the steam) is lost whole, without XUV
  nothing is (Erkaev § 1: at the lobe the atmosphere "can freely escape";
  eq. 8 falls to zero at `ξ` = 1). The overflow itself stays unmodelled. It
  is reached only by draw trials, since the escape reads the radius before
  the loss. The steam of a runaway greenhouse takes the same `K`.
- Close #702: the missing 1/4 is a convention (Owen & Wu 2017, footnote 6).
- Whether η should follow the gravitational potential (Salz et al. 2016,
  eqs. 4 and 6) is decided with #1151, which measures the radius valley and
  the desert. Measured in study
  [75](75-escape-against-the-desert-and-the-valley).
- The naked core is a tag on the planet, not a class, and stays apart from
  the super-Mercury of #498. It is a `remnant_core: Traced<bool>` field of
  the planet's state (`planet.remnant-core`), recorded for every planet
  (the user's choice of 2026-12-08, option A). It is true for a body
  formed a `Giant`, or a `MiniNeptune` of at least `MINI_NEPTUNE_MAX_MASS`
  on the drawn mass (the class's line), that ends under `MIN_ENVELOPE`
  after the boil-off and the escape. Every loss counts, the boil-off's
  too (the user's decision of 2026-12-09): Tang et al. 2024's ceiling can
  leave a hot ice giant under the floor (4e-4 for a 13 M⊕ core at
  1 000 F⊕), and can bring one under 10 M⊕ before the escape strips it.

## Sources

- Armstrong, D. J. et al. 2020, Nature 583, 39, "A remnant planetary core in
  the hot-Neptune desert", arXiv:2003.10314.
- Caldiroli, A. et al. 2022, A&A, "Irradiation-driven escape of
  primordial planetary atmospheres II", arXiv:2112.00744.
- Castro-González, A. et al. 2024, A&A 689, A250, "Mapping the
  exo-Neptunian landscape: A ridge between the desert and savanna",
  arXiv:2409.10517.
- Erkaev, N. V. et al. 2007, A&A 472, 329, "Roche lobe effects on the
  atmospheric loss of 'Hot Jupiters'", arXiv:astro-ph/0612729.
- Giacalone, S. et al. 2022, ApJL 935, L10, "HD 56414 b: A Warm Neptune
  Transiting an A-type Star", arXiv:2208.06396.
- Hébrard, G. et al. 2004, proceedings of the XIXth IAP Colloquium,
  "Evaporation rate of hot Jupiters and formation of Chthonian planets",
  arXiv:astro-ph/0312384.
- Kubyshkina, D. et al. 2018, ApJL, "Overcoming the limitations of
  the energy-limited approximation for planet atmospheric escape",
  arXiv:1810.06920.
- Kurokawa, H. & Nakamoto, T. 2014, ApJ 783, 54, "Mass-loss evolution of
  close-in exoplanets: evaporation of hot Jupiters and the effect on
  population", arXiv:1401.2511.
- Lecavelier des Etangs, A. 2007, A&A 461, 1185, "A diagram for the
  evaporation status of extrasolar planets", arXiv:astro-ph/0609744.
- Lundkvist, M. S. et al. 2016, Nature Communications, "Hot super-Earths
  stripped by their host stars", arXiv:1604.05220.
- Mazeh, T., Holczer, T. & Faigler, S. 2016, A&A 589, A75, "Dearth of
  short-period Neptunian exoplanets", arXiv:1602.07843.
- Murray-Clay, R. A., Chiang, E. I. & Murray, N. 2009, ApJ 693, 23,
  "Atmospheric escape from hot Jupiters", arXiv:0811.0006.
- Naponiello, L. et al. 2023, Nature 622, 255-260, "A super-massive
  Neptune-sized planet", arXiv:2309.01464 (abstract only).
- Osborn, A. et al. 2026, A&A 709, A23, "Confirmation of the hot
  super-Neptune TOI-672 b with NIRPS and HARPS", arXiv:2603.12345.
- Owen, J. E. 2019, ARA&A 47, 67, "Atmospheric Escape and the Evolution of
  Close-in Exoplanets", arXiv:1807.07609.
- Owen, J. E. & Jackson, A. P. 2012, MNRAS 425, 2931, "Planetary
  evaporation by UV & X-ray radiation: basic hydrodynamics",
  arXiv:1206.2367.
- Owen, J. E. & Lai, D. 2018, MNRAS 479, 5012, "Photoevaporation and
  high-eccentricity migration created the sub-Jovian desert",
  arXiv:1807.00012.
- Owen, J. E. & Schlichting, H. E. 2024, MNRAS, "Mapping out the
  parameter space for photoevaporation and core-powered mass-loss",
  arXiv:2308.00020.
- Owen, J. E. & Wu, Y. 2017, ApJ 847, 29, "The evaporation valley in the
  Kepler planets", doi:10.3847/1538-4357/aa890a, arXiv:1705.10810.
- Salz, M. et al. 2016, A&A 585, L2, "Energy-limited escape revised",
  arXiv:1511.09348.
- Szabó, Gy. M. & Kiss, L. L. 2011, ApJL 727, L44, "A short-period censor of
  sub-Jupiter mass exoplanets with low density", arXiv:1012.4791.
- Thorngren, D. P., Lee, E. J. & Lopez, E. D. 2023, "Removal of Hot Saturns
  in Mass-Radius Plane by Runaway Mass Loss",
  arXiv:2211.11770 (read for study 62, not reread here).
- Vissapragada, S. et al. 2022, AJ, "The Upper Edge of the Neptune
  Desert Is Stable Against Photoevaporation", arXiv:2204.11865.
