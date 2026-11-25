# Study: boil-off and core-powered mass loss, audit for issue #697

> Written 2026-11-25 for issue #697 (branch
> `feat/planet-core-powered-loss`, track #602, before the rest of planet
> PR 2d-4). The rewrite's only loss of a hydrogen-helium envelope after
> the disc is the energy-limited XUV escape of Owen & Wu 2017; a host
> without a corona (an A star, `science::xuv::has_corona`) gives it zero
> fluence, and four of the 22 reference placements (ref 6 c, d; ref 8 d,
> e) keep envelopes at 1 100 to 1 500 K. This study reads the bolometric
> losses the literature adds: the boil-off right after the disc goes,
> and the core-powered mass loss of the following gigayears. The
> reader's article is `docs/science/planet-atmospheres.md`, sub-section
> *Boil-off and core-powered mass loss (study 30)*. No code is written
> in this step.

## Purpose and method

Six questions, set by the brief of issue #697:

1. **Core-powered mass loss**: the rate (Bondi radius, sonic point, the
   energy-limited and Bondi-limited regimes), the cooling luminosity of
   core and envelope, the timescales, and how they scale with mass,
   equilibrium temperature, envelope fraction and core density.
2. **Boil-off** at disc dispersal: how much a young planet loses when the
   disc's pressure goes, for which masses and temperatures.
3. **Which loss dominates where**, against photoevaporation, and how the
   losses combine in one chain without counting the same loss twice.
4. **Hosts without XUV**: does a bolometric loss act around A stars, and
   is there an observational check.
5. **Checks**: the radius valley, the Solar System, the reference
   planets.
6. **What the model has and lacks**, and whether the law needs the
   host's history (keyframes) or a closed form.

The project's rule applies: no value from memory; a value no source sets
is a labelled calibration with what was searched.

What "reached" means here, per source:

- **Read, full text** (arXiv preprints, text extracted with PDFKit, the
  one table rendered to an image to check the extraction): Ginzburg,
  Schlichting & Sari 2016 (arXiv:1512.07925); Ginzburg, Schlichting &
  Sari 2018 (arXiv:1708.01621); Gupta & Schlichting 2019
  (arXiv:1811.03202); Gupta & Schlichting 2020 (arXiv:1907.03732); Owen &
  Wu 2016 (arXiv:1506.02049); Owen & Wu 2017 (arXiv:1705.10810, § 2-4);
  Owen & Schlichting 2024 (arXiv:2308.00020, § 1-4); Tang, Fortney &
  Murray-Clay 2024 (arXiv:2410.08577, § 2-3 and Tables 1-2); Rogers,
  Gupta, Owen & Schlichting 2021 (arXiv:2105.03443, § 1-2 and the
  conclusions); Giacalone et al. 2022 (arXiv:2208.06396).
- **Read, abstract and the passages quoted**: Fulton et al. 2017
  (arXiv:1703.10375); Van Eylen et al. 2018 (arXiv:1710.05398, abstract
  and conclusions); Fulton & Petigura 2018 (arXiv:1805.01453, § 4.4);
  Petigura et al. 2022 (arXiv:2201.10020); Berger et al. 2023
  (arXiv:2302.00009); Misener & Schlichting 2021 (arXiv:2103.09212);
  Misener, Schulik, Schlichting & Owen 2025 (arXiv:2405.15221);
  Modirrousta-Galian & Korenaga 2026 (arXiv:2509.16046); García Muñoz &
  Schneider 2019 (arXiv:1910.00267).
- **Read for the diagnosis** (PDF text in the scratchpad of the
  diagnosis, quoted here only where checked again): Lammer et al. 2014
  (arXiv:1401.2765), the definition `f_env = M_atm / M_pl` (p. 4) and
  Table 5.
- **As quoted**: Freedman, Marley & Lodders 2008 (the opacity law, as
  Ginzburg et al. 2018 eq. 9 and Gupta & Schlichting 2019 print it);
  Martinez et al. 2019 and Wu 2019 (the valley slopes, as Gupta &
  Schlichting 2019 and 2020 quote them); Kubyshkina et al. 2018 (as
  Owen & Schlichting 2024 quote it).

Numbers marked "derived" were computed here, not read. Two scratch
reproductions back them, printed in the appendix: the core-powered model
of Gupta & Schlichting 2019 (their eqs. 1 to 8 and Table 1), and a
log-log interpolation of Tang et al.'s Table 2. The reproduction is a
check of the reading, not project code.

## Diagnosis

The chain at `main` (1e122416) and on the 2d-4 branch (64bb8c66):

1. `crates/system/src/planet/envelope.rs` draws the primordial envelope
   `f` (Lammer et al. 2014's nebular envelopes from 0.1 to 5 M⊕, then
   log-uniform to 0.20, ice giants 0.09 to 0.20). It is the envelope
   *captured in the nebula*, before any loss after the disc
   (`draw-bounds.md` § 4a).
2. `crates/system/src/planet/bare.rs:191` (`formed`) builds the body,
   then `escape.rs` (`escaped`) takes the energy-limited XUV loss
   `η π R³ F / (G M)` (`science::escape::energy_limited_loss`, Owen &
   Wu 2017 eq. 19) at the formed body's radius, and drops the envelope
   under `MIN_ENVELOPE` (1e-3, a calibration).
3. `science::xuv::history` gives a star at or above `DYNAMO_LIMIT`
   (7 200 K) no coronal XUV, so its planets lose nothing.

The reference placements, dumped from the 2d-4 tip with
`system::planet::class_of` (a scratch test in a detached worktree,
removed after; 22 placements, as the diagnosis counted):

| Planet | Host | Mass (M⊕), orbit (au) | Flux (F⊕) | Drawn `f` | Kept `f` | Class |
| --- | --- | --- | --- | --- | --- | --- |
| ref 6 c | 2.0 M☉, 17.2 L☉, 9 134 K, 0.186 Gyr | 3.80, 0.155 | 713 | 3.93e-2 | 3.93e-2 | mini-neptune |
| ref 6 d | same | 0.573, 0.212 | 382 | 1.03e-3 | 1.03e-3 | mini-neptune |
| ref 8 d | 2.16 M☉, 35.2 L☉, 7 272 K, 0.920 Gyr | 1.97, 0.210 | 802 | 2.74e-2 | 2.74e-2 | mini-neptune |
| ref 8 e | same | 1.06, 0.394 | 228 | 3.66e-3 | 3.66e-3 | mini-neptune |
| ref 8 b | same | 13.5, 0.057 | 10 935 | 0.138 | 0.138 | hot-neptune |
| ref 8 c | same | 18.0, 0.080 | 5 527 | 0.108 | 0.108 | hot-neptune |
| ref 7 b | 1.0 M☉, 4.57 Gyr | 1.00, 0.999 | 1.00 | 2.15e-2 | 1.97e-2 | mini-neptune |

The other placements are giants (ref 1 to 5, ref 7 c, ref 8 f) or bodies
whose drawn envelope is already under the floor (ref 5 b, ref 6 b, e, f).

## Findings

### 1. Core-powered mass loss

**The structure.** Ginzburg, Schlichting & Sari (2016, hereafter GSS16;
2018, G18) and Gupta & Schlichting (2019, GS19; 2020, GS20) model a rocky
core of mass `M_c` and radius `R_c` under an envelope `f = M_atm / M_c`
(the core's, not the planet's mass: GS19 § 2.1), with a convective
interior up to the radiative-convective boundary `R_rcb` and a nearly
isothermal radiative layer above it at `T_rcb ≈ T_eq`. The thickness of
the convective layer is `ΔR = R_rcb − R_c`. The core follows
`M_c / M⊕ = (R_c / R⊕)^4 (ρ_c* / ρ⊕)^(4/3)` (GS19 § 2.1, after Valencia
et al. 2006), `ρ_c*` the core density scaled to an Earth mass: 5.5 g/cm³
in GS19, 5.0 in GS20 § 2. In the thin regime `R_c / R'_B < ΔR / R_c < 1`
(G18 § 2):

```text
M_atm  = ((γ−1)/γ) 4π R_c² ρ_rcb ΔR (R'_B ΔR / R_c²)^(1/(γ−1))      GS19 eq. 1
R'_B   = ((γ−1)/γ) G M_c µ / (k_B T_rcb)                              GS19 eq. 2
k_B T_c = ((γ−1)/γ) G M_c µ ΔR / R_c²                                 GS19 eq. 3
E_cool = g ΔR [ γ/(2γ−1) M_atm + ((γ−1)/γ) (1/(γ_c−1)) (µ/µ_c) M_c ]  GS19 eq. 4
L      = −dE_cool/dt = 64π σ T_rcb⁴ R'_B / (3 κ ρ_rcb)                 GS19 eq. 5
κ      = 0.1 cm²/g (ρ_rcb / 10⁻³ g cm⁻³)^0.6                          G18 eq. 9 (Freedman et al. 2008)
```

with `g = G M_c / R_c²`. The coefficients of eq. 4 were checked here by
integrating the profile (derived): the envelope's thermal plus
gravitational energy is `γ/(2γ−1) g ΔR M_atm`, the core's thermal energy
at `T_c` is the second term. GS20 eq. 7 multiplies `κ` by the metallicity
`Z*/Z☉`. Parameters of GS19 Table 1: `µ` 2 amu, `γ` 7/5, `µ_c` 56 amu,
`γ_c` 4/3, periods 1 to 100 days, Sun-like hosts, 3 Gyr. `T_eq` is
`(L*/(16πσ a²))^(1/4)` (GS20 eq. 4): zero albedo, full redistribution,
278.6 K at one Earth flux (derived).

**The rate.** The envelope's loss is the smaller of two rates (GS19 eqs.
6 and 8; GS20 eqs. 9 to 11):

```text
Ṁ_E = L / (g R_c)                                          energy-limited
Ṁ_B = 4π R_s² c_s ρ_rcb exp(−G M_p / (c_s² R_rcb))          Bondi-limited
R_s = G M_p / (2 c_s²),   c_s = (k_B T_eq / µ)^(1/2)
dE_cool = −L dt,   dM_atm = −min(Ṁ_E, Ṁ_B) dt,   dt = 10⁻² min(t_cool, t_loss)
```

`R_s` is the sonic point of an isothermal Parker wind (GS19 § 2.2). G18
writes the same limit with the Bondi radius `R_B = G M_c µ / (k_B T_eq)`
(eq. 6) and `ρ(R_B)/ρ_rcb = exp(−R_B/R_rcb + 1)` (eq. 7): `R_B = 2 R_s`,
a factor two the implementer must keep in mind (Owen & Wu 2016 and Owen &
Schlichting 2024 call `G M / (2 c_s²)` the Bondi radius). The
energy-limited rate assumes all the cooling luminosity lifts gas, an
upper bound: about half is radiated, an order-one factor GS19 and G18
omit (G18 § 2.2).

**The two regimes.** The energy to unbind the envelope is
`E_loss ≈ g M_atm R_c`. At `ΔR = R_c`, `E_cool = E_loss` when
`f = (2γ−1) / (γ (γ_c−1)) µ/µ_c`: 13.8 % with GS19's values (derived;
GS19 § 3.2.2 prints "≃ 14 % for γ = 7/5"). The papers' rounder "µ/µ_c ∼
5 %" (G18 § 2.1, GS19 § 2.2, GSS16 § 3.2) drops the γ factors. A
*light* envelope (below the threshold) has more heat in its core than it
needs to leave: if its Bondi-limited loss time is short enough it goes
entirely, in a runaway (G18 § 2.1.2). A *heavy* one cools and contracts
before it can lose much (G18 § 2.1.1). G18 sets the core's to the
envelope's heat capacity at `(17 f)⁻¹` "for comparison with Owen & Wu
(2017)" (§ 2.2), which is OW17 eq. 30.

**Timescales.** The core is hot from its assembly, `T_c ∼ G M_c µ / (k_B
R_c)`, 10⁴ to 10⁵ K from Earth to Neptune masses (GS19 § 1, GS20 § 2),
and the envelope and core "take Gyrs to cool" (GS19 § 1); typical
core-powered loss times are 0.5 to a few Gyr (GS20 § 3.2), so the
super-Earth share grows with age, "especially over periods from 500
Myrs to 3 Gyrs" (GS20 § 5.3). Beyond about 8 days the time limit, not
the energy, decides who is stripped: `t_cool = t_loss` (GS19 § 3.2.1).

**Scalings.** Setting `t_cool = t_loss` gives, to first order,
`G M_p / (c_s² R_rcb) = constant` (GS19 eq. 12), hence:

- with period, `R_p ∝ P^(−1/9)`: `d log R_p / d log P ≈ −0.11` (GS19
  eq. 13), and `1/(3(1−β))` for a core `M_c ∝ R_c^β` (eq. 14);
- with core density, the valley moves as `ρ_c*^(−4/9)` (GS19 § 3.3.1);
  cores must hold under about 20 % water (§ 3.3.2);
- with stellar mass at fixed period, `R_p³ T_eq⁻¹ ≈ constant` (GS20 eq.
  17), `d log R_p / d log M* = (3α−2)/36 ≈ 0.33` for `L ∝ M^4.6` (eq.
  18); in bolometric flux at fixed stellar mass, `α ≈ 0.08` and no
  stellar-mass term, `β ≈ 0` (Rogers et al. 2021, as Berger et al. 2023
  quote it);
- with the Bondi limit, GSS16 eq. 28 keeps a light envelope beyond the
  age when `M_c / M⊕ ≳ 6.3 (T_eq / 10³ K)^(4/3)` (the inequality sign
  is lost in the text extraction; read from the sentence before it).

**Reproduction (derived).** Integrating GS19's eqs. 1 to 8 with Table 1
(appendix, `gs19.py`), `f₀ = 0.05 (M_c/M⊕)^(1/2)` (GS19 eq. 11), 3 Gyr,
the largest stripped core falls with period as `R_c ∝ P^−0.110` from 8 to
64 days (GS19: −1/9), and flattens inside 4 days (the energy-limited
regime GS19 places "around 8 days"). The largest stripped core is
3.9 M⊕ (1.41 R⊕) at 8 days. The reading of the equations is right.

### 2. Boil-off at disc dispersal

**The process.** A planet that formed in the disc fills its Bondi sphere
(`R_p ∼ R_B`, Owen & Wu 2016, hereafter OW16, § 2). When the disc goes,
faster than the envelope can cool, the pressure that held its outer
layers vanishes and it loses mass as a Parker wind kept isothermal by the
star's continuum (OW16 abstract; GSS16 § 3.2 "spontaneous mass loss";
Ikoma & Hori 2012 as both cite). The mass loss advects the interior's
heat outward, the planet cools and contracts, and the loss stops near
`0.1 R_B` (OW16 § 3.2 and conclusion 2), within about a million years
(OW16 abstract; 0.5 to 1 Myr in Tang et al. 2024 § 3.3). OW16 and GSS16
see the binding energy of the planet as the main energy source and the
star's light as the catalyst (OW16 § 3.3); Tang et al. 2024 find the
bolometric stellar radiation drives both the boil-off and core-powered
escape (abstract).

**How much is lost.**

- OW16 eq. 16, an energy argument: the final envelope is `≈ 0.2/α` of
  the initial, `α ≤ 1` the initial radius over `R_B`; their numerical
  models keep "some 10 % or less" (§ 3.3), "of order 1 %" for planets
  inside about 0.5 au (§ 5.3), from initial envelopes of 10 to 30 %
  (Fig. 9, 3 to 10 M⊕ at 500 and 900 K). Planets above 10 M⊕ are less
  affected (conclusion 5).
- GSS16 § 3.2: the envelope sheds its outer layers until `ΔR ≈ R_c`,
  keeping about 30 % of its mass for `γ = 7/5` (eq. 23 and the text
  after it), and gives the semi-thin fraction `f ≈ 0.01 (M_c/M⊕)^0.44
  (T_eq/10³ K)^0.25 (t_disk/1 Myr)^0.5` (eq. 24). That is the envelope
  left by accretion *and* shedding, not a ceiling on a given envelope.
- **Tang, Fortney & Murray-Clay 2024, Table 2** ("maximum final mass
  fraction allowed after boil-off"), a grid of evolution models with
  self-consistent initial entropies (an initial Kelvin-Helmholtz time of
  5 Myr, § 2.4). The final fraction does not depend on the initial one
  below 20 % (§ 3.3): planets born above it "always converge" to it,
  planets born below it "will not undergo boil-off". It is the one
  published value that maps onto the rewrite's draw directly: a ceiling
  on the drawn envelope.

Tang et al. 2024, Table 2, H/He mass fraction left after boil-off, per
core mass (columns, M⊕) and bolometric flux (rows, F⊕), checked against
the rendered page:

| Flux | 1.5 | 2.4 | 3.6 | 5.5 | 8.5 | 13 | 20 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1.18 % | 3.38 % | 8.62 % | − | − | − | − |
| 3 | 0.49 % | 1.79 % | 4.93 % | 14.64 %** | − | − | − |
| 10 | 0.14 % | 0.77 % | 2.56 % | 8.85 % | − | − | − |
| 30 | 0.02 % | 0.25 % | 1.17 % | 4.44 % | 16.75 %** | − | − |
| 100 | 2 × 10⁻⁶* | 0.03 % | 0.30 % | 1.67 % | 7.21 % | 23.49 %** | − |
| 300 | 0 | 6 × 10⁻⁶* | 0.04 % | 0.53 % | 3.14 % | 11.13 %** | − |
| 1000 | 0 | 0 | 4 × 10⁻⁶* | 0.04 % | 0.73 % | 4.04 % | 13.50 %** |

The paper's notes: "−", "zero or very slight mass loss"; "*", the planet
"has already lost its entire H/He envelope", the value from a radiative
layer alone; "**", models started above 10 % to find the maximum. The
starred values carry no per cent sign. The basis of the fraction (of the
planet's mass, as Lammer et al. 2014's `f_env` and the rewrite's draw,
or of the core's) is not stated in the parts read; below 20 % the two
differ by under 25 %, which moves no stripping decision near 1e-3. The
paper's own reading of the grid: boil-off can strip "a highly irradiated
(F ≥ 100 F⊕) planet that has a low-mass core (M_c ≤ 4 M⊕)" but "cannot
by itself form a pronounced radius gap" (abstract); "photoevaporation
should start right after boil-off around 1 Myr" (§ 3.3). `T_eq` there is
`(F / 4σ)^(1/4)` (§ 2.2), as GS20's.

**The long-lived loss after the boil-off.** Tang et al. 2024 § 3.5 run
the post-boil-off Parker wind with the core's luminosity for 3 Gyr: it
removes "a negligible amount (≤ 0.1 %)" against about 10 % in the
boil-off, for every planet of Table 2. They trace the difference with G18
and GS19 to those papers' starting state, `R_rcb = 2 R_c` and `f = 0.05
M_c^(1/2)` without a modelled boil-off (§ 3.5).

**Comparison (derived).** Run from the same 10 % envelope for 3 Gyr, the
GS19 reproduction leaves 0.28 % at (3.6 M⊕, 100 F⊕) and 0.27 % at
(2.4 M⊕, 30 F⊕), where Tang's ceiling is 0.30 % and 0.25 %; it keeps
the whole 11 % (of the core) at (5.5 M⊕, 10 F⊕) and (8.5 M⊕, 300 F⊕),
where Tang's boil-off trims to 8.85 % and 3.14 %. The two models agree
on who is stripped and differ on how much a heavy envelope keeps.

### 3. Which loss dominates where, and how they combine

- **Photoevaporation** (Owen & Wu 2017, OW17): most of the erosion is in
  the first 100 Myr (§ 3.3, eq. 25 and the text after it); OW17 starts
  its planets after the boil-off (footnote 4: they "rapidly evolve to
  such a state via the boil-off"), and adds the core's heat as
  `L = (1 + 1/(17X)) L_env` (eq. 30), "the overall effect is minor"
  (§ 4.3).
- **The core-powered papers** see photoevaporation as stripping "only
  light and hot atmospheres, that are on their way to be completely
  removed by core cooling anyway" (G18 § 4.1); OW17 says the reverse of
  core cooling (§ 3.4).
- **Owen & Schlichting 2024** (OS24) set the boundary: an outflow is
  photoevaporative when XUV photons reach inside the sonic point of the
  bolometric wind (`R_XUV < R_B`), core-powered otherwise (abstract);
  the transition sits at a nearly constant `R_p / R_B` between 1/5 and
  1/8 (§ 3, Fig. 6; "typical values in the range of 6-11" for
  `R_B/R_p`, § 2.2), larger, hotter, lower-gravity planets on the
  core-powered side. A planet can switch back and forth; one stripped by
  core-powered loss "has likely only ever experienced core-powered
  mass-loss", one stripped by photoevaporation may have had an early
  core-powered phase; photoevaporation "appears to be responsible for
  the final carving of the exoplanet radius-valley" (abstract). OS24
  "does not distinguish between core-powered mass-loss and
  'boil-off/spontaneous mass-loss' since they are both bolometrically
  heated outflows above the radiative-convective boundary"; "an
  evolutionary model is needed" to tell them apart (§ 2, after Rogers et
  al. 2023a). In its discussion (§ 5) the boil-off "will then transition
  to a core-powered mass-loss outflow". Without
  XUV, a core-powered wind turns collisionless and stops at `R_s / R_p ≳
  14` (§ 2.1, eq. 6).
- **The data.** Rogers et al. 2021 predict the gap `R_val ∝ S^α M*^β`:
  `α ∼ 0.08`, `β ∼ 0.00` for core-powered loss, `α ∼ 0.12`, `β ∼ −0.17`
  for photoevaporation (conclusions); CKS and Gaia-Kepler are consistent
  with both. Berger et al. 2023 measure `α = 0.069 (+0.019/−0.023)`,
  `β = −0.046 (+0.125/−0.117)`, "more consistent with core-powered
  mass-loss", with a caution on gap-finding systematics.

**One code path per value.** Boil-off and core-powered loss are one
channel, the bolometric wind, modelled twice with different starting
states (OS24 § 2; Tang et al. 2024 § 3.5). Chaining a boil-off ceiling
and then GS19's evolution would restart GS19's `ΔR = R_c` wind from
Tang's end-of-boil-off envelope, which has already reached
`t_cool = t_loss`: the same loss counted twice. OS24's sequence
(boil-off, then core-powered loss, then photoevaporation) is what Tang
et al.'s evolution models compute in one run, and they find the
core-powered stage after the boil-off removes at most 0.1 %: the
ceiling stands for both stages. The chain takes **one**
bolometric law, then the XUV escape on what is left, in Tang et al.'s
order ("photoevaporation should start right after boil-off"). Summing a
Gyr-long core-powered loss and the XUV loss computed independently would
also overcount where both act at once: OS24's picture is one rate at a
time, the larger. With the boil-off ceiling, the bolometric loss ends
within 1 Myr, before the XUV's 100 Myr, so the sequence is the paper's
own and nothing is summed.

### 4. Hosts without XUV

- A bolometric loss needs only the bolometric flux (or `T_eq`), the
  planet's mass and its core: G18's abstract ("depends on the bolometric
  flux through the planet's equilibrium temperature"), GS20 § 5.1
  ("driven by the stellar mass-luminosity relation"), Tang et al. 2024
  (flux and core mass). It acts around an A star as around the Sun at
  the same flux. GS20's Fig. 8 runs 0.5, 1 and 2 M☉ hosts: "a higher
  fraction of sub-Neptunes become super-Earths around more massive
  stars".
- OS24's collisionless limit (`R_s / R_p ≳ 14`) bounds the core-powered
  wind where no XUV takes over: the dense planets of an A star stop
  losing there, not at zero.
- **A missing channel.** A stars emit no coronal XUV but a strong near
  ultraviolet: García Muñoz & Schneider 2019 show that hydrogen excited
  to the Balmer state absorbs it and drives escape ("Balmer-driven
  escape", KELT-9 b), more than the EUV around hot stars (abstract).
  Giacalone et al. 2022 apply that model to HD 56414: Neptune-size
  planets "with masses < 14 M⊕ are susceptible to total atmospheric
  stripping over 1 Gyr" within 0.1 au (abstract, § 5). The rewrite has
  no such channel; it is a separate law, not part of #697.
- **Observations.** Giacalone et al. 2022 count four sub-Jovian
  transiting planets of A stars (7 500 to 10 500 K): HD 56414 b
  (3.71 ± 0.20 R⊕, P = 29.05 d, a = 0.229 au, `T_eq` 1 133 K, host
  8 500 K, 14.39 L☉, 420 ± 140 Myr), Kepler-1115 b (1.7 R⊕, 23.6 d),
  Kepler-462 b and c (3.0 and 4.0 R⊕, 84.7 and 207.6 d, the host's type
  disputed). No radius valley is measured around A stars; KELT-9 b is a
  giant. HD 56414 b receives 274 F⊕ (derived, 14.39 / 0.229²): Tang's
  ceiling there is 2.6 % at 8 M⊕ and 13 % at 14 M⊕ (derived), so a
  Neptune of 8 to 14 M⊕ (Giacalone et al.'s mass range, § 5) keeps a few
  per cent under either law. A check of consistency, not a test value:
  the mass is not measured.

### 5. Checks

**The radius valley.** Fulton et al. 2017: a deficit of a factor ≥ 2 at
1.5 to 2.0 R⊕ for P < 100 d (abstract). Van Eylen et al. 2018: the
valley at `log₁₀ R = m log₁₀ P + a`, `m = −0.09 (+0.02/−0.04)`,
`a = 0.37 (+0.04/−0.02)` (conclusions): 1.91 R⊕ at 10 days (derived).
Petigura et al. 2022: `m = −0.10 ± 0.03`, no change of `m` with stellar
mass over 0.5 to 1.4 M☉ (abstract). Fulton & Petigura 2018: the gap
near 1.6 R⊕ around 0.8 M☉ hosts and 2.0 R⊕ above 1.2 M☉ (§ 4.4).

What the two laws give alone (derived; the largest core under
`MIN_ENVELOPE`, the radius from GS19's `M_c ∝ R_c^4`):

| Flux (F⊕) | Tang ceiling, largest stripped core | GS19 reproduction (period, 3 Gyr) |
| --- | --- | --- |
| 10 | 1.37 M⊕, 1.08 R⊕ | |
| 30 | 2.02 M⊕, 1.19 R⊕ | |
| 100 | 2.97 M⊕, 1.31 R⊕ | |
| 163 (8 d round the Sun) | 3.51 M⊕, 1.37 R⊕ | 3.92 M⊕, 1.41 R⊕ |
| 300 | 4.18 M⊕, 1.43 R⊕ | |
| 1 000 | 6.31 M⊕, 1.59 R⊕ | |

The ceiling's line rises as `R_c ∝ F^0.081` from 30 to 1 000 F⊕
(derived): Berger et al.'s `α = 0.069 (+0.019/−0.023)` and Rogers et
al.'s core-powered 0.08. Round one star (`F ∝ P^(−4/3)`) that is
`d log R / d log P = −0.108` (derived): Van Eylen et al.'s −0.09
(+0.02/−0.04), Petigura et al.'s −0.10 ± 0.03, GS19's −1/9. The line
sits below the observed valley (1.1 R⊕ at 10 F⊕ to 1.6 R⊕ at
1 000 F⊕, about 1.3 to 1.4 R⊕ near 10 days, against the valley's
1.9 R⊕ at 10 days): the boil-off "cannot by itself form a pronounced
radius gap" (Tang et al. 2024), the XUV law adds to it round a Sun-like
host, and the census of the drawn systems (end of T-track planet work)
is where the model's valley is measured.

**The Solar System.** The Bondi radius `G M µ / (k_B T)` of 1 M⊕ is
54 R⊕ at 279 K and 59 R⊕ at 255 K (derived, `µ` = 2 amu).

- Tang's ceiling for Earth (1 M⊕, 1 F⊕) is 0.48 % (extrapolated below
  the 1.5 M⊕ column) or 1.18 % (clamped): a nebular envelope above it
  is trimmed, one below it is not touched. Neither bolometric law strips
  a nebular envelope of more than about 0.5 % from an Earth at 1 au; the
  GS19 reproduction keeps 1.5 % of a 2.15 % envelope over 4.5 Gyr. That
  agrees with Lammer et al. 2014 (Table 5, read in the diagnosis):
  Earth's lack of hydrogen means it captured little (about 10 EOH or
  less) or finished forming after the gas was gone. OW16 also say the
  isothermal wind fails below about 250 K at 5 M⊕ and 200 K at 10 M⊕
  (§ 3.1): the boil-off weakens at 1 au. The law does not, and should
  not, make Earth bare on its own; the earth-like archetype's pin
  (diagnosis option 1) does.
- Venus (0.815 M⊕, 1.91 F⊕): ceiling 0.15 % (extrapolated) or 0.70 %
  (clamped) (derived). A 0.15 % envelope is 1.2e-3 M⊕; the XUV escape
  at 0.72 au then removes 4e-4 M⊕ at a bare radius of 0.95 R⊕ and
  1.5e-3 M⊕ at 1.5 R⊕ (derived from `η π R³ F / (G M)` and
  `EARTH_XUV_FLUENCE`): the same order, so the outcome for a Venus
  depends on the radius the XUV reads.
- Mars (0.107 M⊕, 0.43 F⊕): ceiling 1.8e-4 (extrapolated with the
  bilinear cross term; 6.3e-5 with the rule implemented, see
  Decisions); the draw
  already gives it about 1.2e-4 (it interpolates to 1.19e-4 at
  0.107 M⊕).

**The reference planets** (derived; Tang's ceiling read at the mass
without the envelope and the present flux; the GS19 reproduction run at
the core's radius of the model, over the system's age, `f` of the core):

| Planet | `M_c` (M⊕) | Flux (F⊕) | `T_eq` (K) | Drawn `f` | Ceiling, extrapolated / clamped | GS19, `f` left | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ref 6 c | 3.65 | 713 | 1 440 | 3.93e-2 | 1.7e-5 / 1.7e-5 | 0 by 0.07 Gyr | stripped |
| ref 6 d | 0.573 | 382 | 1 232 | 1.03e-3 | 1e-10 / 1e-7 | 0 by 0.1 Myr | stripped |
| ref 8 d | 1.92 | 802 | 1 483 | 2.74e-2 | 1.5e-7 / 1.5e-7 | 0 by 0.09 Gyr | stripped |
| ref 8 e | 1.06 | 228 | 1 083 | 3.66e-3 | 8e-9 / 2e-7 | 0 by 0.8 Myr | stripped |
| ref 8 b | 11.7 | 10 935 | 2 849 | 0.138 | 2.8e-3 / 2.6e-2 | 6.2e-2 | enveloped |
| ref 8 c | 16.0 | 5 527 | 2 402 | 0.108 | 2.6e-2 / 7.3e-2 | 0.114 | enveloped |
| ref 7 b | 0.978 | 1.00 | 279 | 2.15e-2 | 4.5e-3 / 1.2e-2 | 1.6e-2 | enveloped |

`T_eq` here is GS20's (zero albedo); the hot Neptunes of ref 8 lie
above the 500 to 2 000 K range of the opacity law (G18 § 2.2). Both laws
strip the same four placements, ref 6 c, d and ref 8 d, e, and keep the
rest; the expected values of tests come from Tang's table and the
papers, not from these runs.

### 6. What the model has and lacks

| Input | In the rewrite | Note |
| --- | --- | --- |
| Mass without the envelope | `planet.mass-without-envelope` (`enveloped.rs`) | Tang's "core mass" is rock and iron; the rewrite's holds the water too |
| Core radius | `planet.radius-without-envelope` | GS19 would take it in place of `ρ_c*` |
| Envelope fraction | `planet.envelope-fraction`, drawn, of the planet's mass | Lammer et al. 2014's envelopes are captured in the nebula: pre-boil-off |
| Bolometric flux of all stars | `planet.bolometric-flux` (present) | the boil-off acts at about 1 Myr after the disc; the timeline holds the present flux only |
| Age, metallicity | the system's | GS20 only |
| Core's primordial heat | none | GS19's `E_cool` carries it; `planet::heat` (radiogenic and secular, scaled from Earth) is not that heat |
| Opacity at the RCB | none | GS19 only (Freedman et al. 2008 power law) |
| Flux at disc dispersal (pre-main sequence) | none | `science::stellar` starts at the ZAMS (`xuv.rs`, "Before the ZAMS") |
| NUV, Balmer-driven escape | none | a separate channel (finding 4) |

**Time integration.** The boil-off ceiling is a closed form at one epoch
(about 1 Myr after the disc): no keyframes. GS20 holds the star fixed
over the evolution ("the stellar parameters are kept fixed in time",
§ 3.2) and integrates an ODE over the age: no keyframes either, but a
loop of about a hundred to two thousand steps per planet (derived, with
GS20's step of a hundredth of the shorter timescale: 146 for Earth's
case, 1 438 for Venus's, 1 744 for ref 6 c). The XUV law already reads the
history through its fluence.

## The law proposed

**The recommended option (B): Tang et al.'s boil-off ceiling, then the
XUV escape.**

- `science::escape::boil_off_ceiling(core_mass: EarthMass, flux:
  EarthFlux) -> Fraction`: Tang et al. 2024 Table 2, bilinear in
  `log M_c` and `log F` of `log f`; outside the grid, the end segments
  extended (calibration 1); a "−" cell reads 0.20 (calibration 2); a "0"
  cell reads 1e-7 (definition 3); the starred values as printed.
- In the chain (`crates/system/src/planet/bare.rs:191`, `formed`): build
  the body on the drawn envelope as today (it records
  `planet.mass-without-envelope` and `planet.bolometric-flux`); read the
  ceiling at those two nodes; if `f > ceiling`, the planet keeps
  `f' = ceiling`, its mass becomes `M_c / (1 − f')`, the body is built
  again, and the step records the ceiling, the boiled-off mass and the
  fraction left, each with its cause; then `escaped` (the XUV) runs on
  that body, and `MIN_ENVELOPE` drops what is under the floor. A planet
  at or above `GAS_GIANT_MIN_MASS` (20 M⊕) is not read (Tang's grid ends
  at 20 M⊕; the giants' loss is #497).
- The flux read is the present bolometric flux of all stars, a
  definition: the only flux the timeline holds (as study 28's nitrogen
  gate). The pre-main-sequence flux is an open question (below).

**Not recommended now (A): GS20's core-powered evolution.** Its reading
is checked (the reproduction) and it strips the same four reference
planets. Against it: it is the same bolometric channel as the boil-off,
so it cannot be chained after a ceiling (finding 3); its starting state
is the one Tang et al. show overestimates the later loss; the rates of a
bolometric wind are disputed by orders of magnitude (Misener et al. 2025:
"from 10⁻⁵ × the isothermal rate for low γ to 10⁵ × the isothermal rate
for high γ", γ the visible-to-infrared opacity ratio; Modirrousta-Galian
& Korenaga 2026: the energy-limited cap "can underestimate the mass loss
rates by up to eight orders of magnitude", after giant impacts); it adds
an ODE over the age and four structure constants. It would be the
choice if the user wants the Gyr-long growth of the super-Earth share
with age (GS20 § 5.3), which the ceiling does not give.

**Tests and their tiers** (expected values from the sources):

| Test | Tier | Expected |
| --- | --- | --- |
| The ceiling at the grid nodes | 1 (`science`) | Tang Table 2: 1.18 % at (1.5 M⊕, 1 F⊕), 0.30 % at (3.6, 100), 7.21 % at (8.5, 100), 13.50 % at (20, 1 000) |
| A light hot core boils bare | 1 | (1.5 M⊕, 300 F⊕), (3.6, 1 000): under `MIN_ENVELOPE` (Table 2, "*" and "0"; abstract, `M_c ≤ 4 M⊕`, `F ≥ 100 F⊕`) |
| A heavy temperate planet keeps its draw | 1 | (8.5 M⊕, 10 F⊕) ceiling ≥ 0.20 (Table 2, "−") |
| The ceiling falls with flux and rises with mass | 1 | Tang § 3.3: "Low-mass planets and highly irradiated planets tend to lose more mass" |
| The stripping line rises with flux as the valley | 1 | `d log M_strip^(1/4) / d log F` from 30 to 1 000 F⊕ within Berger et al. 2023's `α` 0.046 to 0.088; round one star, `−(4/3) α` within Van Eylen et al.'s −0.13 to −0.07 |
| A hot planet of an A star loses its envelope | 1 (`system`) | 1.92 M⊕ core with a 2.74 % envelope at 802 F⊕, no XUV: kept fraction 0 (was 2.74e-2) |
| An Earth with Lammer's top envelope at 1 au keeps hydrogen | 1 (`system`) | 1 M⊕ at 1 F⊕ with 2.5 % (Lammer et al. 2014's top at 1 M⊕, Tables 1 to 3): kept above `MIN_ENVELOPE` (Lammer et al. 2014, Table 5: the heavy cases keep it) |
| The four reference placements are bare | 2 (regression net) | ref 6 c, d; ref 8 d, e: `planet.envelope.kept-fraction` 0 |

## Summary

| Item | Value or law | Tag | Source, reach |
| --- | --- | --- | --- |
| Boil-off ceiling, grid | Table 2, 7 × 7, 1 to 1 000 F⊕, 1.5 to 20 M⊕ | `Source:` | Tang et al. 2024 (read, table checked on the page) |
| Interpolation | bilinear in `log M_c`, `log F`, `log f` | `Definition:` | the table's log-spaced axes |
| Off the grid | end segments extended | `Calibration:` (1) | none found |
| "−" cells | 0.20 | `Calibration:` (2) | Tang: "zero or very slight mass loss", no value |
| "0" cells | 1e-7 | `Definition:` (3) | under every floor; changes no decision |
| Flux read | present bolometric, all stars | `Definition:` | the only one the timeline holds |
| Core mass read | mass without the envelope | `Definition:` | Tang's "core mass" |
| Order | boil-off, then XUV, then the floor | `Source:` | Tang et al. 2024 § 3.3; OW17 footnote 4 |
| Giants | not read from 20 M⊕ | `Source:` | Tang's grid; OW16 conclusion 5 |
| Stripped | under `MIN_ENVELOPE` | `Calibration:` (existing) | study 21; Misener & Schlichting 2021's residual envelopes (< 1e-8 to about 1e-3) bracket it |
| Core-powered evolution (option A) | GS19 eqs. 1 to 8, Table 1 | `Source:` | GS19, GS20, G18 (read) |

## New calibrations

1. **The extension off the grid.** Below 1.5 M⊕, below 1 F⊕ and above
   1 000 F⊕, the ceiling follows the end segments of each axis in
   log-log, as `science::xuv`'s saturation does. The physics fixes the
   direction (lighter and hotter planets lose more, OW16 conclusion 5,
   Tang § 3.3; the wind weakens below about 250 K, OW16 § 3.1), not the
   slope. The other way, clamping at the edges as
   `science::envelope::envelope_thickness` does, is generous below
   1.5 M⊕ and above 1 000 F⊕ and too strict below 1 F⊕. Both give the
   same 22 reference outcomes.
2. **The "−" cells at 0.20**, the highest envelope the rewrite draws
   below 20 M⊕ (`HIGHEST_TABULATED`): a ceiling there never cuts a draw,
   which is what "zero or very slight mass loss" says; between a "−" and
   a valued cell the interpolation is a guess.

The "0" cells at 1e-7 are tagged a definition: every neighbour of a zero
is under 1e-3, so with a bilinear interpolation the value changes no
stripping decision. Flagged for the user all the same.

## Contradictions found

- **The energy-limited factor 4.** The rewrite's `ΔM = η π R³ F / (G M)`
  is OW17 eq. 19. OS24 eq. 17 writes `Ṁ = η F_XUV π R_XUV³ / (4 G M_p)`
  ("the commonly used energy-limited model", after Baraffe et al. 2004),
  the factor 4 because the planet absorbs over `π R²` and loses over
  `4π R²` (Owen 2019, as OS24 cite). With the same `η = 0.1`, the
  rewrite's XUV loss is four times OS24's. Not in #697's scope; reported
  so that the escape's efficiency is not re-sourced on OS24 without it.
- **The energy source of the bolometric wind.** Issue #697 and G18 say
  the core's cooling luminosity drives it; OW16 say the planet's binding
  energy, with the star a catalyst; Tang et al. 2024 find "boil-off and
  core-powered escape are primarily driven by stellar bolometric
  radiation". All three depend on the bolometric flux only, so the
  conclusion for A stars holds.
- **The heavy-light threshold**: "µ/µ_c ∼ 5 %" in G18, GS19 and GSS16,
  13.8 % with their own γ factors (GS19 § 3.2.2, derived above); G18's
  heat-capacity ratio `(17 f)⁻¹` takes OW17's SiO₂ at "76" amu
  (OW17 § 4.3; SiO₂ weighs 60), GS19 takes `µ_c` 56 amu.
- **The long-lived loss**: Gyr-long and decisive in GS19 and GS20,
  at most 0.1 % after a modelled boil-off in Tang et al. 2024.
- **The Bondi radius**: `G M µ / (k_B T)` in GSS16 and G18,
  `G M / (2 c_s²)` (half of it) in OW16 and OS24.
- **The diagnosis's 68 R⊕** for Earth's Bondi radius at 255 K needs
  `µ ≈ 2.3` amu; with GS19's 2 amu it is 59 R⊕ (derived). The
  conclusion (no core-powered stripping at 1 au) stands.
- **The module doc of `science::escape`** says the energy-limited escape
  "is what opens the radius valley". The papers read give the bolometric
  channel a share of it (G18, GS19, Berger et al. 2023) and OS24 the
  final carving to photoevaporation. Incomplete rather than wrong; the
  docs page is extended with this study and the module doc is for the
  implementation to amend.
- **`has_corona` and the A stars**: the XUV is zero by design and
  sourced (*Stars without a corona* in the docs), but A stars drive
  escape through the near ultraviolet (García Muñoz & Schneider 2019),
  a channel the docs do not name.

## Decisions (user)

The user, 2026-11-25:

- Option B: Tang et al. 2024's boil-off ceiling before the XUV escape,
  no Gyr-long core-powered evolution on top (question 1).
- Off the grid, extend (calibration 1), not clamp (question 2). At
  implementation (#697) a point off both axes at once takes the sum of
  the two axis extensions, without the bilinear cross term: with the
  cross term a light core far above 1 000 F⊕ is given an envelope back
  (3.6 % at 0.3 M⊕ and 3 000 F⊕). The user chose the sum; it is part of
  calibration 1, not a new one. Inside the grid, and off one axis only,
  the two readings agree, so every reference value of this study holds.
- The present bolometric flux (question 3); #700 for the flux at the
  disc's dispersal, #701 for the near-ultraviolet escape (question 4),
  #702 for the energy-limited factor.
- `MIN_ENVELOPE` kept at 1e-3 (question 6).

## Open questions

1. **Which bolometric law.** Recommendation: option B, Tang et al.'s
   boil-off ceiling before the XUV escape, and no Gyr-long core-powered
   evolution (Tang et al.'s finding, the disputed rates, and no double
   count). Option A (GS20's evolution) instead of B if the growth of the
   super-Earth share with age matters to the user. Never both.
2. **Off the grid: extend or clamp.** Recommendation: extend
   (calibration 1); the reference outcomes do not depend on it, ref 8's
   hot Neptunes keep 0.28 % and 2.6 % (extended) or 2.6 % and 7.3 %
   (clamped).
3. **The flux of the boil-off epoch.** Recommendation: the present flux
   now (a definition, as study 28), and an issue for a flux at the disc's
   dispersal on the timeline (a contract change; the stellar tables start
   at the ZAMS). Around a Sun-like star the pre-main-sequence flux at a
   few Myr is higher than today's; around an A star the present flux of
   an evolved host (ref 8, 35 L☉) is higher than its young one. The four
   reference outcomes do not change at half the flux (derived).
4. **The near-ultraviolet escape of A and B stars** (García Muñoz &
   Schneider 2019, Giacalone et al. 2022): recommendation, a new backlog
   issue under #497 (giants and the hot-Neptune desert), not this
   change.
5. **The reference systems after the change.** The draw reads
   `class_of`'s radius and class (spin, archetype placement), so the
   change can move more than the four placements; ref 8's asked hot
   Neptunes keep envelopes but their class must be checked with the
   classifier's rules. Recommendation: run the tier-2 digests and the
   oracle on the implementation branch before judging.
6. **`MIN_ENVELOPE`.** Recommendation: keep it at 1e-3; Misener &
   Schlichting 2021's residual envelopes after core-powered loss reach
   "about 10⁻³" for typical super-Earths, which brackets the
   calibration without setting it.

## Searched and not found

- A boil-off ceiling below 1.5 M⊕, below 1 F⊕ or above 1 000 F⊕: Tang et
  al. 2024's grid ends there; OW16's Fig. 9 covers 3 to 10 M⊕ at 500
  and 900 K only (values not readable from the extracted text); GSS16
  eq. 24 is an accreted-and-shed envelope, not a ceiling.
- A value for Tang's "−" cells.
- The basis (planet or core) of Tang's "H/He mass fraction" in the
  sections read.
- A measured radius valley, or a small-planet census, around A stars:
  four sub-Jovian planets known (Giacalone et al. 2022).
- The journal versions of Tang et al. 2024 and Owen & Schlichting 2024
  (arXiv records without a journal reference); OS24's references list
  give no MNRAS page in the parts read.
- Owen 2019 and Baraffe et al. 2004 (OS24's energy-limited rate and its
  factor 4): not reached, as OS24 cite them.

## Appendix: the scratch reproductions

The core-powered model of GS19 (cgs units), the loop of the script that
produced the numbers marked derived, trimmed of its bookkeeping (the
script also returns the time, the steps and `R_B / R_c`):

```python
import math
G, KB, AMU, SIGMA = 6.674e-8, 1.380649e-16, 1.66054e-24, 5.670374e-5
MEARTH, REARTH, GYR = 5.972e27, 6.371e8, 3.156e16

def run(mc_earth, teq, f0, age_gyr, rho_core=5.5, mu=2.0, gamma=1.4,
        mu_c=56.0, gamma_c=4/3, rc_earth=None):
    mc = mc_earth * MEARTH
    rc = (rc_earth or mc_earth ** 0.25 * (rho_core / 5.5) ** (-1/3)) * REARTH
    m, g = mu * AMU, G * mc / rc**2
    rbp = (gamma - 1) / gamma * G * mc * m / (KB * teq)
    cs2 = KB * teq / m
    n = 1 / (gamma - 1)
    core = (gamma - 1) / gamma / (gamma_c - 1) * mu / mu_c * mc
    atm, dr, t = f0 * mc, rc, 0.0
    energy = g * dr * (gamma / (2 * gamma - 1) * atm + core)
    while t < age_gyr * GYR:
        rho = atm / ((gamma - 1) / gamma * 4 * math.pi * rc**2 * dr
                     * (rbp * dr / rc**2) ** n)
        kappa = 0.1 * (rho / 1e-3) ** 0.6
        lum = 64 * math.pi * SIGMA * teq**4 * rbp / (3 * kappa * rho)
        rs = G * (mc + atm) / (2 * cs2)
        bondi = (4 * math.pi * rs**2 * math.sqrt(cs2) * rho
                 * math.exp(-G * (mc + atm) / (cs2 * (rc + dr))))
        mdot = min(bondi, lum / (g * rc))
        dt = min(0.01 * min(energy / lum, atm / mdot), age_gyr * GYR - t)
        energy, atm, t = energy - lum * dt, atm - mdot * dt, t + dt
        if atm <= 1e-9 * mc:
            return 0.0
        dr = energy / (g * (gamma / (2 * gamma - 1) * atm + core))
    return atm / mc
```

The ceiling is Table 2 above, `log f` interpolated bilinearly in
`log M_c` and `log F`, the end segment extended outside the grid, "−"
read as 0.20 and "0" as 1e-7.

## Sources

- Berger, T. A., Schlieder, J. E., Huber, D. & Barclay, T. 2023,
  Evidence that core-powered mass-loss dominates over photoevaporation
  in shaping the Kepler radius valley, arXiv:2302.00009 (abstract read).
- Baraffe, I. et al. 2004, the energy-limited escape rate (as OS24 cite
  it, not read).
- Freedman, R. S., Marley, M. S. & Lodders, K. 2008, ApJS 174, 504 (the
  opacity law, as G18 eq. 9 print it).
- Fulton, B. J. et al. 2017, The California-Kepler Survey. III. A gap in
  the radius distribution of small planets, AJ 154, 109,
  doi:10.3847/1538-3881/aa80eb, arXiv:1703.10375 (abstract read).
- Fulton, B. J. & Petigura, E. A. 2018, The California Kepler Survey
  VII, AJ, doi:10.3847/1538-3881/aae828, arXiv:1805.01453
  (abstract and § 4.4 read).
- García Muñoz, A. & Schneider, P. C. 2019, Rapid escape of ultra-hot
  exoplanet atmospheres driven by hydrogen Balmer absorption, ApJL,
  doi:10.3847/2041-8213/ab498d, arXiv:1910.00267 (abstract read).
- Giacalone, S. et al. 2022, HD 56414 b: a warm Neptune transiting an
  A-type star, ApJL, doi:10.3847/2041-8213/ac80f4, arXiv:2208.06396
  (read).
- Ginzburg, S., Schlichting, H. E. & Sari, R. 2016, Super-Earth
  atmospheres: self-consistent gas accretion and retention, ApJ 825, 29,
  doi:10.3847/0004-637X/825/1/29, arXiv:1512.07925 (read).
- Ginzburg, S., Schlichting, H. E. & Sari, R. 2018, Core-powered mass
  loss and the radius distribution of small exoplanets, MNRAS 476, 759,
  doi:10.1093/mnras/sty290, arXiv:1708.01621 (read).
- Gupta, A. & Schlichting, H. E. 2019, Sculpting the valley in the
  radius distribution of small exoplanets as a by-product of planet
  formation: the core-powered mass-loss mechanism, MNRAS 487, 24,
  doi:10.1093/mnras/stz1230, arXiv:1811.03202 (read).
- Gupta, A. & Schlichting, H. E. 2020, Signatures of the core-powered
  mass-loss mechanism in the exoplanet population: dependence on stellar
  properties and observational predictions, MNRAS,
  doi:10.1093/mnras/staa315, arXiv:1907.03732 (read).
- Lammer, H. et al. 2014, Origin and loss of nebula-captured hydrogen
  envelopes from "sub"- to "super-Earths" in the habitable zone of
  Sun-like stars, MNRAS, arXiv:1401.2765 (p. 4 and Table 5, read for
  the diagnosis).
- Misener, W. & Schlichting, H. E. 2021, To cool is to keep: residual
  H/He atmospheres of super-Earths and sub-Neptunes, MNRAS 503, 5658,
  doi:10.1093/mnras/stab895, arXiv:2103.09212 (abstract read).
- Misener, W., Schulik, M., Schlichting, H. E. & Owen, J. E. 2025,
  Blowin' in the non-isothermal wind: core-powered mass loss with
  hydrodynamic radiative transfer, ApJ, doi:10.3847/1538-4357/ada777,
  arXiv:2405.15221 (abstract read).
- Modirrousta-Galian, D. & Korenaga, J. 2026, Revising core powered
  mass loss: a critical assessment of the "energy limited" argument,
  Icarus 444, 116827, doi:10.1016/j.icarus.2025.116827,
  arXiv:2509.16046 (highlights and abstract read).
- Owen, J. E. 2019, the energy-limited rate's factor 4 (as OS24 cite
  it, not read).
- Owen, J. E. & Schlichting, H. E. 2024, Mapping out the parameter
  space for photoevaporation and core-powered mass-loss, MNRAS,
  arXiv:2308.00020 (§ 1-4 read).
- Owen, J. E. & Wu, Y. 2016, Atmospheres of low-mass planets: the
  "boil-off", ApJ 817, 107, doi:10.3847/0004-637X/817/2/107,
  arXiv:1506.02049 (read).
- Owen, J. E. & Wu, Y. 2017, The evaporation valley in the Kepler
  planets, ApJ 847, 29, doi:10.3847/1538-4357/aa890a, arXiv:1705.10810
  (§ 2-4 read).
- Petigura, E. A. et al. 2022, The California-Kepler Survey. X. The
  radius gap as a function of stellar mass, metallicity, and age, AJ,
  doi:10.3847/1538-3881/ac51e3, arXiv:2201.10020 (abstract read).
- Rogers, J. G. et al. 2023a, the evolutionary distinction of boil-off
  and core-powered loss (as OS24 cite it, not read).
- Rogers, J. G., Gupta, A., Owen, J. E. & Schlichting, H. E. 2021,
  Photoevaporation vs. core-powered mass-loss: model comparison with the
  3D radius gap, MNRAS 508, 5886, doi:10.1093/mnras/stab2897,
  arXiv:2105.03443 (§ 1-2 and conclusions read).
- Tang, Y., Fortney, J. J. & Murray-Clay, R. 2024, Assessing
  core-powered mass loss in the context of early boil-off: minimal
  long-lived mass loss for the sub-Neptune population, arXiv:2410.08577
  (§ 2-3, Tables 1-2 read).
- Van Eylen, V. et al. 2018, An asteroseismic view of the radius valley:
  stripped cores, not born rocky, MNRAS, doi:10.1093/mnras/sty1783,
  arXiv:1710.05398
  (abstract and conclusions read).
