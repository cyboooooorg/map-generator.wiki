# Study: escape against the hot-Neptune desert and the radius valley (issue #1151)

Status: decided on 2026-12-09 and 2026-12-10 (Decisions); the fix measured
on 2026-12-10 (§ 5).

Part (c) of the split of #497. It compares the population the system
engine draws with the observed hot-Neptune desert and radius valley, and
decides whether the efficiency `η` of the energy-limited escape should
follow the gravitational potential, as in Salz et al. 2016, instead of the
constant 0.1 (left open by study
[69](69-escape-of-giants-and-naked-cores), Decisions).

State of the model read on `main` 7e8448fb (system engine 59, after #701):

- `crates/science/src/escape.rs`: `ΔM = η π R³ F / (G M K)`, `η` =
  `EFFICIENCY` = 0.1 (Owen & Wu 2017, eq. 19), Erkaev's `K` (`K` = 0 for a
  body filling its Roche lobe), the boil-off ceiling of Tang et al. 2024,
  the runaway of puffy giants, and the Balmer loss of #701
  (`BALMER_EFFICIENCY`, study [72](72-near-ultraviolet-escape-around-hot-stars)).
- `crates/system/src/planet/water.rs`: the hydrogen of a steam atmosphere
  leaves through the same `energy_limited_loss`.
- `crates/system/src/draw/place.rs`, `clear_of_the_star`: a periapsis
  beyond the Roche floor `orbit::roche_period(ρ)` (Rappaport et al. 2013),
  twice it for a hot Jupiter (Ford & Rasio 2006), with `ρ` the density
  of the *classified* outcome, after the escape.

Every paper below was read in its arXiv PDF (text extracted with PDFKit);
quotes are from that text. Values marked "derived" are arithmetic on a
quoted fit.

## 1. Observed targets

### 1.1 The radius valley

| Quantity | Value | Source |
| --- | --- | --- |
| Gap, `P` < 100 d | "a factor of ≥2 deficit in the occurrence rate distribution at 1.5–2.0 R⊕" | Fulton et al. 2017, abstract |
| Peaks | "∼1.3 R⊕ (super-Earths) and ∼2.4 R⊕ (sub-Neptunes)" | Fulton et al. 2017, § 5 |
| Centre at 10 d and slope with period, FGK, 0.5–1.4 M☉ | `R = R₀ (P / 10 d)^m`, `m` = −0.11 ± 0.02, `R₀` = 1.84 ± 0.03 R⊕ ("the midpoint of the Radius Gap at 10-day orbital periods"); fitted on 3 to 32 d | Petigura et al. 2022, § 6.1, eq. 5, Table 3 |
| Same, other samples | `m` = −0.09 (+0.02/−0.04), `a` = 0.37 (Van Eylen et al. 2018, abstract and § 3); −0.11 ± 0.02, 0.37 (Ho & Van Eylen 2023, eq. 4); −0.11 ± 0.02, 0.39 (Martinez et al. 2019, § 5.1.3) | as named |
| Slope with flux | `(S / 100 S⊕)^m`, `m` = +0.06 ± 0.01, 1.86 R⊕ (Petigura et al. 2022, Table 3); +0.07 (+0.02/−0.01) (Ho & Van Eylen 2023, eq. 8); +0.12 ± 0.02 (Martinez et al. 2019) | as named |
| Slope with stellar mass | +0.18 (+0.08/−0.07) (Petigura et al. 2022); +0.23 (Ho & Van Eylen 2023, Fig. 5) | as named |
| Emptiness | not empty: "the gap is partially filled in" (Fulton & Petigura 2018, abstract); peak-to-valley ratio `E_avg` = 2.98 (+0.60/−0.47), 2.14 for Fulton & Petigura's sample, 6.05 for Van Eylen's (Ho & Van Eylen 2023, eqs. 9-10, § 4.3) | as named |
| M dwarfs | `m` = −0.11 (+0.05/−0.04), `a` = 0.30 (Van Eylen et al. 2021); +0.058 (Cloutier & Menou 2020, centre 1.54 R⊕); about 0 (Luque & Pallé 2022) | as named |

**The code's `F^0.069` is Berger, Schlieder, Huber & Barclay 2023.** The
module comment of `escape.rs` gives the valley's slope as "`F^0.069`,
Berger et al. 2023" without an arXiv id. It is arXiv:2302.00009
(abstract): "α = 0.069 +0.019 −0.023 and β = −0.046 +0.125 −0.117", α
the slope against flux at constant stellar mass. Not the catalogue of
Berger et al. 2023 (arXiv:2301.11338), which fits no gap slope. The id
is added to the code.

### 1.2 The hot-Neptune desert

The boundaries are those of study 69, § 2. The ones used here:

- Castro-González et al. 2024, § 4, eqs. 6 to 9, with `LR = log10(R/R⊕)`
  and `LP = log10(P/d)`: upper `LR = −0.43 LP + 1.14` (LP in [0.12, 0.47]),
  lower `LR = 0.55 LP + 0.36` (LP in [−0.30, 0.47]), `LP = 0.47` for LR in
  [0.61, 0.92], and the constant-period limits `LP = +0.12` (LR in [1.08,
  1.20]) and `LP = −0.30` (LR in [−0.07, 0.20]). Read here as a polygon
  closed on the left at LR 1.20 (LP < 0.12) and LR −0.07 (LP < −0.30).
  "Accounting for completeness, we find that 2.2% of the close-in planet
  population lies within the Mazeh et al. (2016) desert, while only 0.1%
  lies inside our boundaries."
- Lundkvist et al. 2016: no planet of 2.2 to 3.8 R⊕ above 650 F⊕.
- Osborn et al. 2026, § 6: the desert opens at 830.7 S⊕ round FGK hosts.
- Study 63, § 2: no hot Neptune above the archive's most irradiated, about
  2 000 F⊕.

## 2. The efficiency against the potential

**What Salz et al. 2016 fit** (A&A 585, L2, arXiv:1511.09348). The
equations as the paper numbers them:

- Eq. 1: `Ṁ = 3 β² η F_XUV / (4 K G ρ)`, which is `β² η π R³ F / (G M K)`:
  the code's law at `β` = 1.
- Eq. 2: Erkaev's `K`, already in the code (#497).
- Eq. 4: `log10 β = max(0, −0.185 log10(−Φ_G) + 0.021 log10 F_XUV + 2.42)`,
  which needs the *instantaneous* `F_XUV`.
- Eq. 5: `η_eva = Ṁ_sim / Ṁ_el`, with `Ṁ_el` at `η` = 1 and "the β factors
  from the previous section": `η_eva` is defined against `π R² β²`, not
  `π R²`.
- Eq. 6: `log10 η_eva = −0.50 − 0.44 (v − 12.0)` for 12.0 < v ≤ 13.11,
  `−0.98 − 7.29 (v − 13.11)` for 13.11 < v < 13.6, `v = log10(−Φ_G)` in
  erg/g; "Planets with log10(−ΦG) ≳ 13.6 erg g−1 have stable thermospheres";
  "For smaller planets up to HAT-P-11 b ... a constant evaporation
  efficiency of ηeva = 0.23 is a reasonable approximation" (§ 4.2).
- Domain: Table A.1 spans `log F_XUV` 2.80 to 5.19 and `v` from 12.19
  (GJ 1214 b); H/He thermospheres "up to solar metal abundances if they
  are 'freely escaping'"; on young stars "given the uncertainties in the
  mass-loss rates especially at young ages (<100 Ma), this similarity could
  be coincidental" (§ 4.3).

**What the other sources say.**

- Owen & Wu 2017, § 4.5: "We adopt this efficiency scaling over other
  published scalings (e.g. Salz et al. 2016) as it is more appropriate for
  young, active stars which drive most of the mass-loss"; their own
  `η ∝ v_esc⁻²` turns the valley's bottom from `P^−0.25` to `P^−0.16`, with
  stripped cores out to about 50 d.
- Caldiroli et al. 2022, abstract: for low-gravity planets, "above
  F_XUV^thr ≃ 10^4−5 erg cm−2 s−1, Lyα losses overtake adiabatic and
  advective cooling and the evaporation efficiency ... drops below the
  energy-limited approximation, albeit remaining largely independent of
  φp"; "whereas η increases as F_XUV increases for planets above φ_thr,
  the opposite is true for low-gravity planets (i.e., for sub-Neptunes)".
  Young stars, which give most of the fluence, are in that regime.
- Mordasini 2020 (arXiv:2002.02455), abstract: the bare-core radius
  "is found to scale as L_XUV^0.135. The same weak dependency applies to
  the efficiency factor ε"; a constant ε gives `P^−0.18`.
- Affolter et al. 2023 (arXiv:2307.02566): with `η = 0.17 (v_esc /
  23 km s⁻¹)^−0.42`, "the slope of the valley is not affected"; "fixed
  globally higher or lower values of η_XUV do not affect the slope, but
  rather shift the valley up and down as a whole". The hydrodynamic grid
  of Kubyshkina et al. gives a slope of −0.11 against −0.18 energy-limited,
  centre 1.88 against 1.84 R⊕.
- Rogers & Owen 2021, § 3.3: "a 2σ upper limit on the index for the
  photoevaporative mass-loss efficiency scaling α_η < 1.36"; `η₀` not
  fitted, degenerate with the core composition.
- Jin et al. 2014, abstract: "the population-wide effect of evaporation is
  not sensitive to the heating efficiency of energy-limited description"
  (0.1 against 0.2).
- No population model applying Salz's eq. 6 was found.

**What it would change.**

- **XUV.** `log φ` of the enveloped bodies runs from about 11.9 (a young
  inflated mini-Neptune) to 13.5 (a 2 M_J giant). Below 12.0 Salz gives
  0.23, between 12 and 12.8 0.32 to 0.14: two to three times the code's
  0.1 for every mini-Neptune and Neptune, more with `β²` (up to 4, eq. 4),
  which the model cannot apply as written since it integrates the fluence
  over the age and `β` needs the flux of the moment. Above 13.11 the
  giants' loss falls, which changes nothing: they already keep over 99 %
  (study 69, § 1.2).
- **Balmer.** `BALMER_EFFICIENCY` is its own calibration on HD 56414 b
  (log φ 12.13). It is unchanged unless the Balmer loss is made to follow
  the same law, which no source supports (study 72, "Searched and not
  found").
- **Steam.** A rocky planet's `log φ` (11.80 for the Earth, derived) is
  below every fit (Salz from 12.0, Caldiroli from 12.17), and all are for
  H/He thermospheres ("our results only hold for atomic H+He atmospheres",
  Caldiroli et al. 2022). Using `energy_limited_loss` for steam would take
  Salz's 0.23, out of its domain.

## 3. The model against the targets

Census: the 14 archetypes × seeds 1 to 100 (as #497 and #701), plus
`super-earth` and `mini-neptune` × seeds 101 to 600 for the valley, every
planet of every system drawn, deduplicated (the same seed draws the same
system round the asked planet in several archetypes): 7 042 rows, about
5 100 distinct planets. Scripts: `census.sh`, `parse.py`, `valley.py`,
`gapfit.py`, `boot.py` (kept with the session, not in the repository).
"Salz" is the same census with `η = η_eva(φ)` of eq. 6 and `β` = 1, 0.23
below 12.0: a lower bound of what Salz's law would remove.

**Valley** (FGK hosts, 3 to 32 d, 1 to 4 R⊕, about 800 planets): the line
`log R = log R₀ + m log(P / 10 d)` that minimises the planets within
±0.04 dex against the bands 0.08 to 0.16 dex above and below, 40
bootstrap resamples (16th / 50th / 84th percentiles). The band ratio is
not Ho & Van Eylen's `E`, which counts the peaks by a mixture model.

| | `m` | `R₀` at 10 d (R⊕) | Valley / flank ratio |
| --- | --- | --- | --- |
| Observed (Petigura et al. 2022) | −0.11 ± 0.02 | 1.84 ± 0.03 | not empty |
| Model, `η` = 0.1 | −0.15 (+0.07/−0.04) | 1.70 (+0.06/−0.04) | 0.17 |
| Model, Salz `η_eva` | −0.07 (+0.12/−0.15) | 1.84 (+0.06/−0.12) | 0.24 |

Radius histogram (FGK, `η` = 0.1), counts per 0.05 dex from 1.00 R⊕:

| Period | 1.00 | 1.12 | 1.26 | 1.41 | 1.58 | 1.78 | 2.00 | 2.24 | 2.51 | 2.82 | 3.16 | 3.55 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0.5-3 d | 33 | 38 | 31 | 15 | 3 | 8 | 3 | 9 | 4 | 0 | 1 | 4 |
| 3-10 d | 34 | 44 | 29 | 11 | 5 | 5 | 2 | 14 | 8 | 14 | 9 | 12 |
| 10-30 d | 100 | 74 | 31 | 14 | 20 | 13 | 26 | 83 | 77 | 55 | 38 | 30 |
| 30-100 d | 67 | 54 | 35 | 29 | 27 | 18 | 31 | 60 | 71 | 77 | 54 | 40 |

Reading: the model has a valley, at the right slope within its
uncertainty, 0.04 dex (8 %) under the observed centre. Salz's efficiency
lifts the centre onto the observed 1.84 R⊕, as Mordasini's `ε^0.135`
predicts (a factor 2 to 3 on `η` gives 10 to 16 %), but flattens the
slope (−0.07, `m` > −0.11 in most resamples, positive in a sixth) and
fills the valley (ratio 0.17 to 0.24). Nothing in the model is fitted to
the valley; moving `η` to place `R₀` would be a fit to it.

**Desert** (FGK, `P` < 30 d, 1 791 planets at `η` = 0.1):

| Check | Observed | `η` = 0.1 | Salz |
| --- | --- | --- | --- |
| Inside Castro-González et al. 2024 | 0.1 % | 11.1 % (199) | 10.8 % (194) |
| of which remnant cores | | 164 | 160 |
| of which hot Jupiters of 8 to 12.5 R⊕ at 1.2 to 1.9 d | | 6 (seeds 1-100) | |
| Lundkvist box (2.2-3.8 R⊕, > 650 F⊕) | none | 113, 103 remnant cores | 107, 98 |
| Enveloped 3-8 R⊕ above 830.7 S⊕ | the desert opens there | 9 of 892, max 2 739 F⊕ | 8 of 865, max 1 826 F⊕ |
| Remnant cores, 14 × 100 census | | 126 | 130 |

The desert is not an escape matter in the model:

- **The interlopers are giants placed inside their own Roche limit.** The
  remnant cores in the desert sit at 0.14 to 0.5 d; they were drawn as
  giants of 80 to 875 M⊕ with envelopes of 0.57 to 0.96, at periods
  below a giant's Roche period (12.6 h at 1 g/cm³, Rappaport et al. 2013).
  `K` = 0 strips them whole (the user's decision of 2026-12-08), and
  `clear_of_the_star` passes them because it reads the density of the
  classified outcome, the bare core's (up to 20 g/cm³), not the drawn
  giant's. Owen & Lai 2018 (§ 4) and Ford & Rasio 2006 put the inner edge
  of a migrating giant at twice its tidal radius: a giant never reaches
  0.2 d. The 9.5 to 87 M⊕ remnant cores that #497 counted are mostly
  these.
- **The few hot Jupiters inside the desert** sit at 1.2 to 1.9 d with
  8 to 12.5 R⊕, under LR = 1.20 (15.8 R⊕): observed giants there are
  inflated beyond it. A radius matter (#621), not escape.
- **Neptunes above the opening.** The enveloped Neptunes above 830.7 S⊕
  are hot Neptunes the archetype asks for (#1111 keeps them up to its
  class's flux), plus two drawn ones of seed 234, at 1 686 and 2 739 F⊕
  (24 to 26 M⊕ round 6 271 and 6 715 K hosts), the second above study
  63's 2 000 F⊕.
- Salz's efficiency changes none of these by more than a few planets.

## 4. Candidate changes

| # | Change | Source | Sourced or calibration |
| --- | --- | --- | --- |
| 1 | Keep `η` = 0.1 for XUV and steam; document that Salz's eq. 6 is not applied, and why | Owen & Wu 2017 § 4.5; Caldiroli et al. 2022; Salz et al. 2016 § 4.3 and domain; this census | Sourced |
| 1b | Alternative: `η = η_eva(φ)` of Salz eq. 6 for the H/He envelope only (0.23 below 12.0), with `β` = 1; steam and Balmer unchanged | Salz et al. 2016 eqs. 5, 6, § 4.2 | Sourced law outside its flux domain; `β` = 1 is a calibration (eq. 4 needs the instantaneous flux) |
| 2 | Add arXiv:2302.00009 to the "F^0.069, Berger et al. 2023" of `escape.rs` (two papers of that name) | Berger, Schlieder, Huber & Barclay 2023, abstract | Sourced |
| 3 | Test the Roche floor of an enveloped body on the drawn density, before the escape (twice the floor for a giant, as for a hot Jupiter) | Rappaport et al. 2013; Ford & Rasio 2006; Owen & Lai 2018 § 4 | Sourced; a draw change (system engine) |
| 4 | A tier-3 census test of #1151: the valley's `m` and `R₀` and the desert's share, against Petigura et al. 2022 and Castro-González et al. 2024 | as named | Targets sourced; the tolerances are calibrations (none published for a simulated population) |
| 5 | Hot Jupiters at 1-1.5 d under 15.8 R⊕: their inflation | #621 | Out of scope |

## 5. After the fix (system engine 62)

The same census on `main` 43dc3bda (system engine 61) and on the branch of
#1151 (engine 62). A first version read the formed density on every body:
it refused four asked lava worlds (seeds 52, 60, 84 and 95, 1.7 to 3.6 M⊕
formed with 6 to 19 % of H/He at 0.68 to 0.86 d, `system.no-room`). A
sub-Neptune whose envelope fills its lobe loses it through `K` = 0 and
leaves its rocky core, as ultra-short-period planets "might be the exposed
rocky cores of 'gas dwarfs'" (Winn, Sanchis-Ojeda & Rappaport 2018,
arXiv:1803.03303, abstract read): the formed density is read on giants
only, twice their floor; any other body keeps the floor of the body kept.
The table is that final rule's.

| Check (deduplicated) | Observed | Engine 61 | Engine 62 |
| --- | --- | --- | --- |
| Inside Castro-González et al. 2024, FGK, `P` < 30 d | 0.1 % | 11.1 % (199) | 2.4 % (40) |
| the same, drawn planets only | | 14.4 % (183 of 1 274) | 2.1 % (24 of 1 118) |
| of which remnant cores | | 164 | 4 |
| Lundkvist box, FGK | none | 113 | 12 |
| Remnant cores, 14 × 100 census | | 126 | 21 |
| Remnant cores per archetype (14 × 100) | | 4 to 20 | 0 to 2 |
| Valley `m`, FGK (bootstrap 16/50/84) | −0.11 ± 0.02 | −0.19 / −0.15 / −0.08 | unchanged |
| Valley `R₀` at 10 d | 1.84 ± 0.03 R⊕ | 1.66 / 1.70 / 1.76 | unchanged |
| Failed requests (`system.no-room`) | | super-earth 26 (and 174, 315, 347, 450 of the valley census) | the same |

The 24 drawn FGK planets still inside the desert:

- 12 lava worlds of 0.6 to 24 M⊕ at 0.22 to 0.51 d, under 2.4 R⊕: the
  corner below `LP` = −0.30 that this study's reading of eqs. 6 to 9
  closes at `LR` = −0.07 (§ 1.2), the ultra-short-period planets Winn et
  al. find "almost always smaller than 2 R⊕";
- 8 hot Jupiters of 424 to 2 620 M⊕ at 0.71 to 1.48 d, 11.1 to 13.2 R⊕,
  under `LR` = 1.20 (15.8 R⊕): the radius matter of § 3 (#621);
- 2 remnant cores of 22 and 24 M⊕ at 0.51 and 0.87 d, 2.2 and 2.4 R⊕;
- the two drawn Neptunes of seed 234 (§ 3).

The valley does not move: the fix touches the floor of giants, and no
giant is drawn among the 3 to 32 d planets of 1 to 4 R⊕.

## Decisions

The user's, on 2026-12-09, following § 4:

1. `η` stays 0.1 for XUV, Balmer and steam; the reason Salz et al.'s
   eq. 6 is not applied is documented in `escape.rs` and in
   `docs/science/planet-atmospheres.md` (candidate 1, not 1b).
2. Berger et al. 2023's arXiv id is added (candidate 2).
3. The Roche floor reads the giant as it formed, twice its floor
   (candidate 3), in the same pull request; on giants only, by § 5. On
   2026-12-10 the user kept it to gas giants (the planet model's
   `Body::Giant`): an ice giant of 10 to 30 M⊕ keeps the floor of the
   body kept, as Ford & Rasio 2006 and Owen & Lai 2018 treat gas giants
   and an ice giant's envelope overflowing its lobe leaves its core (the
   two remnant cores of 22 and 24 M⊕ of § 5 stay).
4. A tier-3 census test (candidate 4): on 2026-12-10 the user chose at
   most 3 % of drawn planets within 30 d inside the desert, a valley
   slope in −0.25 to −0.03 and a centre at 10 d in 1.60 to 1.95 R⊕, over
   this study's whole census, and hosts of 0.5 to 1.4 M☉ (Petigura et
   al. 2022, Table 3's sample) in place of the 3 900 to 7 200 K "FGK"
   cut of §§ 3 and 5, which no source gives. It is
   `the_drawn_population_keeps_the_desert_and_the_valley`
   (`crates/regression/tests/escape_census.rs`), about 2 h of CPU on
   three threads; its single fit (no bootstrap, `R₀` searched from
   1.40 R⊕) gives 25 of 1 119 (2.23 %), `m` = −0.16 and `R₀` = 1.70 R⊕
   (24 of 1 118, −0.13 and 1.66 with the Teff cut). Super-earth 174 is
   left out for #1145.

## Searched and not found

- A population model with Salz et al. 2016's eq. 6 (Owen & Wu 2017 decline
  it; Mordasini 2020, Affolter et al. 2023, Rogers & Owen 2021 and Jin et
  al. 2014 use a constant or a weak `v_esc` law).
- A measured efficiency for hydrogen escaping a steam atmosphere: Owen &
  Wu 2017 only assume "an optimistic efficiency of 0.1".
- A tolerance for comparing a simulated population with the valley or
  the desert.
- Not read: Jin & Mordasini 2018, Kubyshkina et al. 2022
  (arXiv:2211.10166), Wu 2019, Owen & Alvarez 2016, Hallatt & Lee 2022.

## Sources

- Affolter, L. et al. 2023, A&A, "Planetary evolution with atmospheric
  photoevaporation II", arXiv:2307.02566.
- Berger, T. A. et al. 2018, ApJ 866, 99, arXiv:1805.00231.
- Berger, T. A. et al. 2020, AJ 160, 108, "The Gaia-Kepler Stellar
  Properties Catalog II", arXiv:2005.14671.
- Berger, T. A. et al. 2023, "The Gaia-Kepler-TESS-Host Stellar Properties
  Catalog", arXiv:2301.11338.
- Berger, T. A., Schlieder, J. E., Huber, D. & Barclay, T. 2023,
  "Evidence that core-powered mass-loss dominates over photoevaporation in
  shaping the Kepler radius valley", arXiv:2302.00009.
- Caldiroli, A. et al. 2022, A&A, "Irradiation-driven escape of primordial
  planetary atmospheres II", arXiv:2112.00744.
- Castro-González, A. et al. 2024, A&A 689, A250, arXiv:2409.10517.
- Cloutier, R. & Menou, K. 2020, AJ 159, 211, arXiv:1912.02170.
- Erkaev, N. V. et al. 2007, A&A 472, 329, arXiv:astro-ph/0612729.
- Ford, E. B. & Rasio, F. A. 2006, ApJ 638, L45 (cited by `place.rs`, study G 1.2, not reread).
- Fulton, B. J. et al. 2017, AJ 154, 109, arXiv:1703.10375.
- Fulton, B. J. & Petigura, E. A. 2018, AJ 156, 264, arXiv:1805.01453.
- Ho, C. S. K. & Van Eylen, V. 2023, MNRAS 519, 4056, arXiv:2301.04062.
- Jin, S. et al. 2014, ApJ 795, 65, arXiv:1409.2879.
- Krenn, A. F. et al. 2021, A&A 650, A94, arXiv:2105.05858.
- Lundkvist, M. S. et al. 2016, Nature Communications 7, 11201,
  arXiv:1604.05220.
- Luque, R. & Pallé, E. 2022, Science 377, 1211, arXiv:2209.03871.
- Martinez, C. F. et al. 2019, ApJ 875, 29, arXiv:1903.00174.
- Mordasini, C. 2020, A&A 638, A52, arXiv:2002.02455.
- Osborn, A. et al. 2026, A&A 709, A23, arXiv:2603.12345.
- Owen, J. E. & Lai, D. 2018, MNRAS 479, 5012, arXiv:1807.00012.
- Owen, J. E. & Wu, Y. 2017, ApJ 847, 29, arXiv:1705.10810.
- Petigura, E. A. et al. 2022, AJ 163, 179, arXiv:2201.10020.
- Rappaport, S. et al. 2013, ApJL 773, L15, eq. 2 (cited by `orbit.rs`, not reread).
- Rogers, J. G. & Owen, J. E. 2021, MNRAS 503, 1526, arXiv:2007.11006.
- Salz, M. et al. 2016, A&A 585, L2, arXiv:1511.09348.
- Van Eylen, V. et al. 2018, MNRAS 479, 4786, arXiv:1710.05398.
- Van Eylen, V. et al. 2021, MNRAS 507, 2154, arXiv:2101.01593.
- Winn, J. N., Sanchis-Ojeda, R. & Rappaport, S. 2018, *New Astron. Rev.* 83, 37,
  doi:10.1016/j.newar.2019.03.006, arXiv:1803.03303 (abstract read).
