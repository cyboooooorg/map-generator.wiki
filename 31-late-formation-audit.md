# Study: rocky planets that finish forming after the gas disc, audit for issue #696

> Written 2026-11-25 for issue #696 (branch `feat/planet-late-formation`,
> track #602). In the rewrite, every drawn planet of 0.1 to 5 M⊕ forms
> inside the gas disc and draws its envelope from Lammer et al. 2014's
> nebular range; none can finish after the gas, as the Solar System's
> terrestrial planets did. The reference earth-like (ref 7 b, 1 M⊕ at
> 1 au) kept 2 % of hydrogen and became a mini-Neptune. This study asks
> whether the literature gives the share of rocky planets that finish
> after the gas, and what a law could rest on. No code was written. The
> reader's article is `docs/science/planet-interiors.md`, sub-section
> *Planets that finish after the gas (study 31)*.

## Purpose and method

Six questions, from the brief of issue #696:

1. **Disc lifetimes**: the distribution of gas-disc dispersal times and
   its dependence on the host's mass.
2. **When rocky planets finish**: the oligarchic and giant-impact
   timescales; Earth's and Mars's completion from isotopes; how the
   completion time scales with orbit, mass and host.
3. **The envelope a late core gets**: zero, or a small one from residual
   gas; how much Earth captured.
4. **Population evidence**: Owen & Wu 2017's second channel; the share of
   rocky planets at long periods; any published share of terrestrial
   planets formed after the gas.
5. **A law the model can use**: the probability that a drawn rocky planet
   finished after the gas, from what the model knows, joined to the
   existing envelope draw in one code path; where it must agree with
   study 30 (core-powered loss and boil-off, issue #697).
6. **Checks**: Earth, Venus, Mars; the reference planets ref 6 d, ref 7 b,
   ref 8 d and ref 8 e of the envelope diagnosis.

The project's rule applies: no value from memory; a value no source sets
is a labelled calibration with what was searched. This study proposes; it
adopts nothing. Numbers marked "derived" were computed here from what was
read.

What "reached" means here, per source:

- **Read, full text** (arXiv preprints, text extracted with PDFKit):
  Haisch, Lada & Lada 2001; Mamajek 2009; Fedele et al. 2010; Ribas,
  Merín & Bouy 2014; Ribas, Bouy & Merín 2015; Pfalzner & Dincer 2024;
  Pfalzner et al. 2026; Kenyon & Bromley 2006; Raymond, Scalo & Meadows
  2007; Kokubo & Genda 2010; Raymond, Kokubo & Morbidelli 2014; Jacobson
  et al. 2014; Lammer et al. 2014; Lammer et al. 2020; Lammer et al. 2021;
  Lee & Chiang 2016; Lee & Connors 2021; Lee, Karalis & Chiang 2022;
  Dawson, Chiang & Lee 2015; Owen & Wu 2016; Owen & Wu 2017; Neil &
  Rogers 2020; Izidoro et al. 2022.
- **Read, abstract and the passages cited**: Ikoma & Hori 2012; Lopez &
  Rice 2018; Van Eylen et al. 2018; Cloutier & Menou 2020 (and its
  Table 6); Petigura et al. 2022; Hsu et al. 2019; Bryson et al. 2021;
  Biersteker & Schlichting 2019; Raymond, O'Brien & Morbidelli 2009
  (downloaded, used only through Raymond et al. 2014).
- **As quoted**: Kleine et al. 2009 and König et al. 2011 (Earth's Hf-W
  age, through Raymond et al. 2014); Dauphas & Pourmand 2011 (Mars's
  growth, through Raymond et al. 2014 and Lammer et al. 2021); Lammer et
  al. 2020b (Icarus 339, through Lammer et al. 2021); Yu & Jacobsen 2011
  and Bollard et al. 2017 (through Lammer et al. 2021); Williams &
  Mukhopadhyay 2019 and Harper & Jacobsen 1996 (Earth's nebular neon and
  helium, through Lammer et al. 2021); Yasui et al. 2009 and Pascucci et
  al. 2009 (disc lifetime against metallicity and host, through Raymond
  et al. 2014).
- **Record only** (Crossref title): Mizuno, Nakazawa & Hayashi 1980;
  Olson & Sharp 2019 (the accepted manuscript sits behind a captcha);
  Chambers 2001 was not reached at all.

## Diagnosis

What the rewrite does today (`main` 1e122416), from
`crates/system/src/planet/envelope.rs` and the envelope diagnosis of
2d-4 (`.superpowers/sdd/late-formation/envelope-diagnosis.md`):

1. `draws.rs` calls `envelope_fraction(seed.derive("planet/envelope"),
   mass)`: one uniform number, whatever the regime.
2. From 0.1 to 5 M⊕, the fraction is log-uniform between Lammer et al.
   2014's minimum and maximum at the mass (`LAMMER_2014`, `Source:`
   Tables 1 to 3); at 1 M⊕, 8.1e-6 to 2.5e-2. Below 0.1 M⊕
   (`NO_ENVELOPE_BELOW`, `Calibration:`) there is none.
3. The XUV loss (Owen & Wu 2017 eq. 19) runs after the disc; an envelope
   left under `MIN_ENVELOPE` = 1e-3 (`Calibration:`, study 21) counts as
   stripped.
4. Nothing reads the time the planet finished forming. Lammer et al.'s
   grid assumes a core fully grown inside the nebula: every drawn planet
   is such a core.

The diagnosis traced ref 7 b (1.000 M⊕, 0.999 au, a 1 M☉ host): drawn
envelope 2.15e-2, XUV loss 1.85e-3 M⊕, kept 1.97e-2, a mini-Neptune. It
estimated that a drawn 1 M⊕ planet at 1 au keeps an envelope when its
draw is above about 2e-3, one draw in three.

Legacy (`legacy-final:crates/mapgen/src/planet/inputs.rs`) had a rule:
no envelope under 0.5 M⊕ ("Calibration, no source: Mars, whose growth
ended within the disc's few Myr, holds none"), then a chance
`(M − 0.5) / 4.5` of having formed in the gas up to 5 M⊕ ("Calibration,
no source"). The 2a draw-bounds study dropped it as unsourced. Its page
(`legacy-final:docs/science/planet-interiors.md`, "Core accretion") gave
Lee & Chiang 2016 for the envelope of those formed in the gas, not for
the chance.

## Findings

### 1. Disc lifetimes

The disc fraction of young clusters falls with their age. Each survey
fits it differently:

| Source | Measure | Value |
| --- | --- | --- |
| Haisch, Lada & Lada 2001, abstract and § 5 p. 5 | L-band excess, 6 clusters of 0.3 to 30 Myr | ≥ 80 % at birth; half lose their disc in ≲ 3 Myr; essentially all in about 6 Myr (4 to 8 Myr with a doubled age error, p. 6) |
| Mamajek 2009, p. 5-6 and eq. 1 | primordial disc or accretion fraction, exponential fit | `f(t) = exp(−t/τ)`, τ = 2.5 Myr (half-life 1.7 Myr), reduced χ² ≈ 2.5 |
| Fedele et al. 2010, abstract | accretion (Hα) against IR excess, K0 to M5 | τ_acc = 2.3 Myr, τ_IRAC = 2.9 Myr: accretion stops before the inner dust clears |
| Ribas et al. 2014, Table 5 p. 7 | IR excess, 22 associations of 1 to 100 Myr, `A e^(−t/τ) + C` | τ = 2.3 ± 0.5 Myr (3.4-4.6 µm), 2.8 ± 0.8 Myr (8-12 µm), 4.2 to 5.8 Myr (22-24 µm, primordial) |
| Pfalzner et al. 2026, Table 2 p. 4 | disc-lifetime distribution, Weibull fit by host mass | see below |

Pfalzner et al. 2026 (accepted in ApJ) fit a Weibull distribution of
the disc lifetime, `T(t) = (k/λ) (t/λ)^(k−1) exp(−(t/λ)^k)` (their
eq. 4), to disc fractions against cluster age, in three bins of host
mass. Their Table 2:

| Host mass (M☉) | Spectral types | `f_init` = 100 %: k, λ (Myr), median | `f_init` = 80 %: k, λ (Myr), median |
| --- | --- | --- | --- |
| 0.01 to 0.2 | M9.75 to M3.75 | 1.78, 9.15, 7.45 | 2.03, 10.21, 8.52 |
| 0.2 to 1.0 | M3.5 to K6 | 2.31, 8.71, 7.42 | 2.55, 9.40, 8.14 |
| 1.0 to 3.0 | K5.5 to B7 | 1.63, 5.6, 4.47 | 1.73, 6.10, 4.93 |

`f_init` is the share of stars born with a disc. The abstract states the
`f_init` = 80 % maxima and finds 60 % < `f_init` < 90 % (about 40 % for
the higher-mass stars). For stars that had a disc, which is every star
with planets, the lifetime distribution is the fit with `f_init` < 1.
Pfalzner & Dincer 2024 (abstract) fit the 0.1 to 0.24 M☉ bin alone and
find "most discs are dissipated at ages > 5 Myr".

**Dependence on the host.**

- Mamajek 2009 (p. 6): τ ≈ 1.2 Myr for stars above 1.3 M☉, about 3 Myr
  for brown dwarfs.
- Ribas et al. 2015 (p. 7-8, Fig. 5): discs disperse "up to two times
  faster" around stars above 2 M☉; by about 10 Myr none is left around
  them, while 10 to 15 % of the lower-mass stars still hold one.
- Pfalzner et al. 2026: the 0.01-0.2 and 0.2-1.0 M☉ bins are alike
  (medians 7.45 and 7.42 Myr); the 1-3 M☉ bin is shorter (4.47 Myr);
  95 % of discs are gone by 11.5 Myr above 1 M☉, 17.5 Myr below 0.2 M☉
  (p. 4).
- Raymond et al. 2014 (p. 4) quote that discs dissipate faster at low
  metallicity (Yasui et al. 2009) and more slowly around low-mass stars
  (Pascucci et al. 2009). No relation with metallicity was reached.

**Why the numbers differ.** Mamajek's τ = 2.5 Myr gives a median of
1.7 Myr; Pfalzner's medians are 4.5 to 8.5 Myr. Mamajek fits an
exponential that starts at 100 % (reduced χ² ≈ 2.5, p. 5); Pfalzner
fits a right-skewed distribution with an initial fraction below one, and
uses revised cluster ages (Upper Sco 11 Myr instead of 5, as Ribas et
al. 2015, p. 7, also note). All measure dust, and Fedele et al. show the
gas accretion ends first (2.3 against 2.9 Myr). Pfalzner et al. warn
that their aim "is to demonstrate the methodology" (abstract).

**Value for the model.** The Weibull fits of Pfalzner et al. 2026,
Table 2, `f_init` = 80 % columns, by host bin: `Source:`. The bins are
steps at 0.2 and 1.0 M☉; no fit covers hosts above 3 M☉ (a
`Calibration:` would hold the 1-3 M☉ bin there).

### 2. When rocky planets finish

**Stages.** Planetesimals grow into embryos by runaway then oligarchic
growth; embryos then merge in giant impacts once the gas no longer damps
their orbits (Raymond et al. 2014, § 3-4; Dawson et al. 2015, § 2).

- **Embryos.** Kenyon & Bromley 2006 (p. 15 and § 4): oligarchs of 0.05
  to 0.1 M⊕ in about 1 Myr at 0.4 to 2 au; the transition to chaotic
  growth after a few Myr; "the planet formation timescale is ∼10–100
  Myr" (abstract). Raymond et al. 2014 (eqs. 10-12, p. 6): the isolation
  mass `M_iso ≈ 0.16 (b/10 r_H)^(3/2) (f_ice Σ₁/10)^(3/2)
  (a/1 au)^((3/2)(2−x)) (M⋆/M☉)^(−1/2) M⊕`, about 0.1 M⊕ in the
  terrestrial zone, and the growth time
  `τ_grow = 1.1e6 f_ice^(−1/2) (f_gas/240)^(−2/5) (Σ₁/10)^(−9/10)
  (b/10 r_H)^(1/10) (a/1 au)^(8/5+9x/10) (M⋆/M☉)^(−8/15)
  (ρ_p/2 g cm⁻³)^(11/15) (r_p/100 km)^(2/5) yr`, with
  `M(t) = M_iso tanh³(t/τ_grow)`.
- **Giant impacts.** Kokubo & Genda 2010 (Table 1, p. 18; text p. 13):
  from protoplanets in a standard disc, two Earth-sized planets form in
  about 10⁸ yr; the growth time is ⟨T_grow⟩ = (0.73 ± 0.74) × 10⁸ yr
  with realistic accretion (0.60 ± 0.71 with perfect accretion); the
  largest planet ⟨M₁⟩ = 1.18 M⊕ at ⟨a₁⟩ = 0.79 au. Jacobson et al. 2014
  (p. 2): in their N-body simulations the last giant impacts fall 10 to
  150 Myr after the nebular gas was removed (about 3 Myr after the first
  solids). Raymond et al. 2014 (§ 4.1, p. 8): the dynamics "are assumed
  to occur in a gas-free environment".

**Earth.** Hf-W puts Earth's last core formation 30 to 100 Myr after the
start (Kleine et al. 2002, 2009; König et al. 2011, as Raymond et al.
2014, p. 2, quote; Table 1 gives ∼50 Myr). Jacobson et al. 2014
(abstract): the Moon-forming impact, Earth's last giant impact, at
95 ± 32 Myr; before 40 Myr ruled out at 99.9 %. Lammer et al. 2021
(abstract; p. 16-17): Earth's main accretion took 8.2 to 35 Myr, and
proto-Earth held 0.5 to 0.75 M⊕ when the disc dissipated at 3.5 to 4 Myr
(Hf-W with full equilibrium), 0.53 to 0.58 M⊕ from the atmospheric
noble gases (Lammer et al. 2020b). Lammer et al. 2014 (p. 12) had
already concluded that "Earth's protoplanetary mass was probably <1M⊕"
when the nebula dissipated, from Earth having no hydrogen envelope.
**Earth finished after the gas.**

**Venus.** Lammer et al. 2020 (p. 34-35) and 2021 (p. 23-24): the
uncertain Ar and Ne data allow proto-Venus to have held 0.83 to 1.0 of
its mass at dispersal, even all of it, with a captured envelope of
about 1000 bar of hydrogen lost afterwards to the young Sun's EUV.
Derived: 1000 bar on Venus weighs about `P 4πR²/g` ≈ 5.2e21 kg, a
fraction 1.1e-3 of its mass (a thin-layer estimate). **Venus may have
finished inside the gas, and is bare.**

**Mars.** Dauphas & Pourmand 2011 (as Raymond et al. 2014, p. 2 and 6,
and Lammer et al. 2021, p. 16-17, quote): Mars finished within about
5 Myr; a growth time under 2 Myr; a two-stage core age of
4.1 ± 2.7 Myr, 63 % accreted by 2.4 Myr. Mars is a stranded embryo
(Raymond et al. 2014, p. 6) and was "almost fully formed when the disk
dispersed after 3.3 – 4.5 Myr" (Lammer et al. 2021, p. 17). **Mars
finished inside the gas, and is bare**: at 0.107 M⊕ the largest envelope
of the Lammer grid is about 1.2e-4 (derived, the draw's interpolation),
under `MIN_ENVELOPE`.

**Scalings with orbit, host and mass.**

- Kenyon & Bromley 2006 (p. 19): the growth rate goes as
  `P/Σ ∝ a^(n+3/2)` for `Σ ∝ a^(−n)`; growth propagates from the inside
  out. Raymond et al. 2014 (p. 8): "accretion is faster closer-in".
- Raymond, Scalo & Meadows 2007 (§ 3.2, p. 5, Fig. 5): habitable-zone
  planets form "in a few Myr" around 0.2 M☉ stars and in 20-50 Myr around
  Sun-like stars. A Safronov scaling (`t ∝ M⋆^(7/2)`) is "a very poor
  match"; `t_G ∝ (Σ_HZ v_HZ)^(−1) ∝ M⋆^(3/2)` "provides a good empirical
  fit", referenced to 50 Myr at 1 M☉ (Fig. 5 caption), for discs with
  `Σ ∝ r^(−α) M⋆^h`, α = h = 1, and a planet mass proportional to the
  disc mass of its annulus (abstract).
- Dawson, Chiang & Lee 2015 (§ 2.2, p. 4): the time of the final merger
  is "exponentially sensitive" to the solid surface density,
  `log₁₀ T_final = C₁ + C₃/Σ_z` (no values for the constants); Fig. 2
  caption: "In the lower solid surface density disks, formation
  timescales are sometimes much longer than 1 Myr". Raymond et
  al. 2014 (p. 10): "accretion also proceeds faster in high-mass disks".

Derived from Raymond et al. 2007's own form: with `v ∝ (M⋆/a)^(1/2)`,
`t_G ∝ (Σ v)^(−1)`. Two readings follow:

- **A (disc profile)**: `Σ ∝ a^(−1) M⋆` gives
  `t_G ∝ (a/1 au)^(3/2) (M⋆/M☉)^(−3/2)`.
- **B (planet mass)**: their assumption that a planet's mass is
  proportional to the disc mass of its annulus, `M_p ∝ Σ a²` (annulus
  width ∝ a), gives `Σ ∝ M_p a^(−2)` and
  `t_G ∝ (M_p/M⊕)^(−1) (a/1 au)^(5/2) (M⋆/M☉)^(−1/2)`.

Both give back their habitable-zone fit: with `a_HZ ∝ M⋆²` and (for B)
`M_p ∝ M⋆³` (their α = h = 1), `t_G ∝ M⋆^(3/2)`. B reads the planet's
mass, which the model draws; A reads only the orbit and host.

**Spread.** Kokubo & Genda's mean and standard deviation (73 and 74
Myr) give a log-normal with σ_ln = `sqrt(ln(1 + (74/73)²))` = 0.84 and a
median of `73 / sqrt(1 + (74/73)²)` = 51 Myr (derived), which matches
Raymond et al. 2007's 50 Myr and Raymond et al. 2014's ∼50 Myr for
Earth.

**The other channel.** Raymond et al. 2014 (§ 7.1, p. 21): terrestrial
exoplanets may instead be "giant planetary embryos" that "form within
the lifetime of the gaseous disk" (pebble accretion) and "do not
undergo a phase of giant impacts". "How could we tell observationally
whether late phases of giant impacts are common?" The review leaves it
open. Lammer et al. 2021 (abstract) favour fast growth by pebbles for
the embryos of the Solar System, with Earth's final assembly still after
the gas.

**Gas damping.** In a gas-rich disc, embryos do not cross orbits; giant
impacts start once the gas surface density falls below the solids'
(Dawson et al. 2015, § 2 and 3; Lee & Chiang 2016, abstract: cores are
"bred in gas-poor environments"). Izidoro et al. 2022 (p. 3 and 5): in
their close-in systems, 90 % (model A), 76 % (B) and about 50 % (C) of
the resonant chains break after the gas disperses; 26 %, 36 % and 43 %
of the planets never have a giant impact after dispersal, so 74 %, 64 %
and 57 % have at least one (derived), between 5 and 100 Myr. A timescale comparison does not see this: it
places close-in planets inside the gas because they grow fast.

### 3. The envelope a late core gets

- **Captured in the gas, then lost at dispersal.** Ikoma & Hori 2012
  (abstract): envelopes of light rocky bodies "undergo significant
  erosion during disk dispersal". Owen & Wu 2016 (abstract): within a
  million years of dispersal, the "boil-off" leaves about ten percent of
  the original envelope. Lammer et al. 2021 (p. 24): proto-Earth at
  0.55 M⊕ kept "a tiny primordial H2-dominated atmosphere with a mass
  fraction of 0.0035 % MEarth" after boil-off, lost within about 3 Myr
  by impacts and EUV escape. Derived: 3.5e-5 of Earth's mass, under
  `MIN_ENVELOPE` by a factor 30.
- **Too much in the gas.** Lammer et al. 2021 (p. 28): had proto-Earth
  held more than 0.7 M⊕ in the disc, an envelope of at least 0.0042 M⊕
  would have stayed after dispersal, not lost by EUV escape "during a
  billion years, so that Earth would have most likely become a
  sub-Neptune-like body". Derived: 4.2e-3 of Earth's mass, four times
  `MIN_ENVELOPE`. This agrees with the model's behaviour.
- **Late cores in residual gas.** Lee & Chiang 2016 (abstract, p. 11):
  super-Earths "formed late, as the last vestiges of their parent gas
  disks were about to clear" get percent-level atmospheres; disc
  conditions decide between cores "birthed into gas-rich environments
  to become Jupiters" and those so slow "that they fail to acquire any
  atmosphere at all because the parent gas disk has completely
  dissipated". Lee & Connors 2021 (abstract; eq. 3): in a gas-poor
  nebula, the isothermal limit "prohibits cores lighter than ∼1–2M⊕ from
  accreting enough mass to appear gas-enveloped"; with dusty envelopes
  `M_env/M_core = 0.06 f_R (M_core/5 M⊕)^1.8 (t/1 Myr)^0.4 …`, which
  gives 3.3e-4 to 6.6e-4 at 1 M⊕ after 1 Myr for f_R = 0.1 to 0.2
  (derived). Dawson et al. 2015 (§ 3.2): "a core must be at least 2 M⊕
  to accrete a volumetrically significant atmosphere within 1 Myr".
- **Late giant impacts.** Biersteker & Schlichting 2019 (abstract): for
  envelopes under about 8 %, an impactor of about a tenth of the
  planet's mass removes a significant part of the envelope, and close-in,
  young planets lose most. Izidoro et al. 2022 assume complete loss in a
  late giant impact.
- **Earth's nebular gas.** Lammer et al. 2021 (§ 3.2.4, p. 26-27) quote
  solar-like neon in the deep mantle (20Ne/22Ne of 13.01 to 13.45,
  Williams & Mukhopadhyay 2019) and primordial helium-3 as the trace of
  a nebular atmosphere dissolved into an early magma ocean (Mizuno et al.
  1980; Harper & Jacobsen 1996): a small envelope on a growing
  proto-Earth, not on the final planet. Olson & Sharp 2019 and Mizuno et
  al. 1980 were not read.

**Value for the model.** A planet that finished after the gas has no
envelope after its first few Myr: what it captured while growing was
small and lost (Lammer et al. 2021), and the gas-poor envelope of an
Earth-mass core stays under 1e-3 (Lee & Connors 2021). An envelope of
`0` is `Definition:` with these sources: every value they give is under
the model's `MIN_ENVELOPE`, which strips it anyway.

### 4. Population evidence

- **Owen & Wu 2017** (abstract; § 4.7, p. 12-13): photoevaporation leaves
  no bare 3 M⊕ planet beyond 30 days and no bare 1 M⊕ planet beyond
  60 days. Small planets at long periods "appear to be present in the
  Kepler sample", their abundance "not yet solidly established"; if
  confirmed, "this will require a separate population of planets ...
  This population is born bare." No share is given.
- **Lopez & Rice 2018** (abstract): the transition radius falls with
  period if rocky planets are stripped cores, rises if they formed after
  the disc. A test, no share.
- **Van Eylen et al. 2018** (abstract): the valley slope is
  `R ∝ P^γ`, γ = −0.09 (+0.02, −0.04), consistent with photoevaporation,
  "not with the late formation of rocky planets in a gas-poor
  environment". **Petigura et al. 2022** (abstract): m = −0.10 ± 0.03
  over 0.5 to 1.4 M☉, no change with host mass. Both at P < 100 d.
- **Cloutier & Menou 2020** (abstract, Table 6 p. 16): around low-mass
  stars the slope has the opposite sign; the ratio of rocky (1 to 1.6 R⊕)
  to non-rocky (1.6 to 2.5 R⊕) close-in planets is 0.54 ± 0.11 for hosts
  of 0.63 to 0.90 M☉, 1.08 ± 0.23 for 0.08 to 0.63 M☉, 8.46 ± 4.62 for
  0.08 to 0.42 M☉, which they read as possibly "a separate channel of
  planet formation".
- **Hsu et al. 2019**, as Lee, Karalis & Chiang 2022 (Fig. 1, p. 2-3)
  read it: "no evidence of decrease in small planet (≲1.4 R⊕) population
  at long orbital periods"; a "potentially rising population of
  terrestrials beyond orbital periods of ∼30 days" (Lee et al. 2022,
  abstract). Hsu et al. (abstract): fewer than 0.27 planets of 0.75 to
  1.5 R⊕ per FGK star at 237 to 500 days.
- **Bryson et al. 2021** (abstract): η⊕, the planets of 0.5 to 1.5 R⊕ in
  the conservative habitable zone of 4800 to 6300 K stars, is 0.37
  (+0.48, −0.21) to 0.60 (+0.90, −0.36) per star. Rocky-sized planets near
  1 au are common; no comparison with enveloped ones of the same mass.
- **Dawson et al. 2015** (§ 4.2, appendix): beyond 15 days, metal-rich
  hosts (the divide peaks at Z = 1.5 Z☉) host almost only gas-enveloped
  planets, metal-poor hosts a mixture; "the exact mapping between Σ_z
  and [M/H] is not known". The rocky share below the divide is
  marginalised, not reported.
- **Neil & Rogers 2020** (Table 1, p. 6-7; § 6.1): a mixture model of
  the Kepler mass-radius-period distribution (GK dwarfs, 0.3 to 100 days,
  0.4 to 30 R⊕) prefers three populations; the "intrinsically rocky"
  share is Q_fr = 0.20 (+0.06, −0.05) of all planets (model 3), with a
  log-normal mass (μ = −0.15, σ = 1.61 in ln M⊕) and a period
  distribution falling beyond 4.4 days. "While we cannot definitively
  prove the existence of intrinsically rocky planets", the population is
  "in many ways degenerate with the evaporated core population".
  Derived from their model 3 medians (same M and P for both populations):
  the born-rocky share at 1 M⊕ is 0.35 at 10 days, 0.23 at 30, 0.17 at
  60 and 0.14 at 100; at 3 M⊕, 0.17 to 0.06.
- **Izidoro et al. 2022** (p. 5): 26 to 43 % of their close-in planets
  never had a late giant impact; the others did. A simulation, for
  migrating super-Earth systems.

**What it says.** Rocky planets beyond 30 to 60 days are present and
maybe common; no survey or synthesis gives the share of them born after
the gas, for any orbit near 1 au. The two numbers that exist (Neil &
Rogers's Q_fr, Izidoro et al.'s late impacts) are for P < 100 days and
model-dependent, and their trends with period disagree with the rising
rocky population of Hsu et al.

### 5. A law the model can use

**No sourced probability exists.** None of the papers read gives the
probability that a rocky planet of a given mass, orbit and host finished
after the gas. Raymond et al. 2014 state the question as open. Any law is
a calibration.

**What a calibration can rest on.** Every ingredient is published:

- the disc lifetime `T_d` ~ Weibull(k, λ) of the host's bin (Pfalzner et
  al. 2026, Table 2);
- the completion time `T_G` ~ log-normal, median `t₀ s(M_p, a, M⋆)`,
  σ_ln = 0.84, `t₀` = 51 Myr (Kokubo & Genda 2010, Table 1, derived),
  with the scaling `s` of Raymond et al. 2007 (reading A or B, above);
- "finished after the gas" = `T_G > T_d`, so
  `p_late = P(T_G > T_d) = ∫ f_d(t) [1 − Φ((ln t − ln T̃_G)/σ)] dt`
  (`Calibration:`: the two times are taken as independent and the
  giant-impact completion as the time that matters; no paper sets
  either choice).

Derived values (numerical integration, `f_init` = 80 % columns):

| Planet | Reading A | Reading B |
| --- | --- | --- |
| 1 M⊕, 0.1 au, 1 M☉ | 0.18 | 0.005 |
| 1 M⊕, 0.2 au, 1 M☉ | 0.50 | 0.08 |
| 1 M⊕, 0.4 au, 1 M☉ | 0.84 | 0.54 |
| 1 M⊕, 0.7 au, 1 M☉ | 0.97 | 0.93 |
| 1 M⊕, 1 au, 1 M☉ | 0.99 | 0.99 |
| 5 M⊕, 1 au, 1 M☉ | n/a | 0.78 |
| 1 M⊕, 0.4 au, 0.5 M☉ | 0.95 | 0.48 |

The table uses the 1.0 to 3.0 M☉ bin for a 1 M☉ host (the 0.2 to 1.0
bin gives, for reading B, 0.978 for Earth, 0.34 at 0.4 au, 0.02 at 0.2
au and 0.62 for 5 M⊕ at 1 au; derived).

At 1 au round the Sun both readings say what Lammer et al. 2014 and 2021
infer: an Earth almost always finishes after the gas. They differ close
in and with the host. Reading A puts more late planets round low-mass
stars at a fixed orbit, as Cloutier & Menou's rocky dominance suggests;
reading B puts fewer, and more late planets at low mass, in the
direction of legacy's rule and of Dawson et al.'s rule of thumb.

**How it joins the envelope draw (one code path).** The law returns a
probability; the envelope draw stays the only place that draws:

1. `science` gains the law (`late_finish_probability(mass, a, host_mass)`
   or a disc-lifetime and completion-time pair), each constant tagged.
2. `envelope_fraction` takes the probability in its regime 0.1 to 5 M⊕.
   It draws its first uniform as today, then a second uniform from the
   same sub-seed, consumed in every regime (the stream stays
   independent of the mass), but compares it only for 0.1 to 5 M⊕ inside
   the ice line (without that, an ice giant at 20 au would lose its
   envelope). If the second is under `p_late`, the fraction is `0`;
   otherwise the log-uniform Lammer value from the first uniform,
   bit-identical to today's.
3. The trace records `p_late` as a node caused by the mass, orbit and
   host, and the flag (formed after the gas) as a drawn leaf; the
   envelope fraction's cause is the flag. Nothing else recomputes it.

**Interaction with study 30** (core-powered loss and boil-off, #697):

- Boil-off (Owen & Wu 2016; Ikoma & Hori 2012) happens at disc
  dispersal to a planet that is inside the gas then. A planet drawn as
  late has no envelope to boil off; study 30's law must run only on the
  in-gas branch, or receive `0`.
- Lammer et al. 2014's range is the envelope captured before dispersal,
  with no boil-off. If study 30 adds boil-off after the draw, the two do
  not double-count; if study 30 reads a range that already includes it,
  they must agree on which.
- If study 30 needs the dispersal time (for the planet's heat at
  dispersal, or the start of loss), it must read the same disc-lifetime
  law as this one, not a second one.
- A late giant impact removes the envelope (Biersteker & Schlichting
  2019). If study 30 adds impact-driven loss, it overlaps with the late
  branch here: one of the two owns it.

### 6. Checks

**Solar System** (reading B, `f_init` = 80 %; P(bare) adds the in-gas
share times the chance the Lammer draw ends under 1e-3 or is lost, about
two thirds at 1 M⊕ and 1 au from the diagnosis):

| Planet | `t_G` median | `p_late` | Bare in the model | What the sources say |
| --- | --- | --- | --- | --- |
| Earth (1 M⊕, 1 au) | 51 Myr | 0.991 | ≈ 0.997 | finished after the gas (Lammer 2014, 2021; Kleine 2009; Jacobson 2014) |
| Venus (0.815 M⊕, 0.723 au) | 28 Myr | 0.96 | ≥ 0.96 | maybe finished inside the gas, bare (Lammer 2020, 2021) |
| Mars (0.107 M⊕, 1.524 au) | 1.4 Gyr | 1.00 | 1 | finished inside the gas (Dauphas & Pourmand 2011), bare; the model's Lammer maximum there is 1.2e-4, under `MIN_ENVELOPE` |

The law gets Mars's timing wrong (it is a stranded embryo, outside
Raymond et al.'s assumption that a planet holds its annulus's mass) and
its outcome right, whatever the law.

**References of the diagnosis** (hosts and orbits from its table):

| Planet | Mass, orbit, host | `p_late` A | `p_late` B | Drawn envelope today |
| --- | --- | --- | --- | --- |
| ref 7 b (earth-like) | 1.00 M⊕, 0.999 au, 1.0 M☉ | 0.99 | 0.99 | 2.15e-2 → mini-Neptune |
| ref 6 d | 0.57 M⊕, 0.212 au, 2 M☉ | 0.20 | 0.14 | 1.03e-3, no XUV |
| ref 8 d | 1.97 M⊕, 0.210 au, 2.16 M☉ | 0.17 | 0.02 | 2.7e-2, no XUV |
| ref 8 e | 1.06 M⊕, 0.394 au, 2.16 M☉ | 0.45 | 0.37 | 3.7e-3, no XUV |

Ref 7 b becomes bare in 99 % of draws under either reading. The close-in
planets of the 2 M☉ hosts stay mostly in-gas: their envelopes are a
matter for study 30's losses, not for this one. Whether a given seed
lands late depends on the second uniform; it was not run.

## Summary

| Item | Value or law | Tag | Source, reach |
| --- | --- | --- | --- |
| Disc lifetime | Weibull by host bin: (2.03, 10.21 Myr) under 0.2 M☉, (2.55, 9.40) 0.2-1.0, (1.73, 6.10) 1.0-3.0 | `Source:` | Pfalzner et al. 2026, Table 2, `f_init` = 80 % (read) |
| Hosts above 3 M☉ | the 1-3 M☉ bin | `Calibration:` | none found; Mamajek 2009, Ribas et al. 2015 only say shorter |
| Completion time at 1 M⊕, 1 au, 1 M☉ | log-normal, median 51 Myr | `Calibration:` | Kokubo & Genda 2010, Table 1 (read), for a whole system (largest planet 1.18 M⊕ at 0.79 au; moved with the scaling below to 1 M⊕ at 1 au it would be about 108 Myr); Raymond et al. 2007 Fig. 5 (50 Myr) and 2014 Table 1 (about 50 Myr) agree with 51 |
| Its spread | σ_ln = 0.84 | `Source:` (derived) | Kokubo & Genda 2010, Table 1 |
| Scaling, reading B | `(M_p/M⊕)^(−1) (a/1 au)^(5/2) (M⋆/M☉)^(−1/2)` | `Calibration:` | Raymond, Scalo & Meadows 2007, § 3.2 and abstract (read); the form is theirs, its use off the habitable zone and with the annulus's mass is not |
| Scaling, reading A | `(a/1 au)^(3/2) (M⋆/M☉)^(−3/2)` | `Calibration:` | same, with a disc profile `Σ ∝ a^(−1) M⋆` |
| `p_late = P(T_G > T_d)` | independent times, giant-impact completion | `Calibration:` | no paper gives the probability |
| Domain | 0.1 to 5 M⊕, inside the ice line | `Calibration:` | the sources are all inner-disc terrestrial planets |
| Envelope of a late planet | `0` | `Definition:` | every published value is under `MIN_ENVELOPE` (Lammer et al. 2021; Lee & Connors 2021) |
| Earth at dispersal | 0.53 to 0.58 M⊕ | check | Lammer et al. 2021 (read) |
| Mars at dispersal | almost complete | check | Dauphas & Pourmand 2011 (as quoted) |

## New calibrations

None adopted: the study proposes; the user decides. If the law is taken,
it brings these:

1. **The construction `p_late = P(T_G > T_d)`.** No paper gives the
   probability. It assumes the completion and dispersal times are
   independent, that the end of the giant impacts is what matters
   (Biersteker & Schlichting 2019 for why), and that every planet goes
   through a giant-impact phase (Raymond et al. 2014, § 7.1, leave open
   how many do).
2. **The reading of Raymond et al. 2007's scaling** away from the
   habitable zone, and, for reading B, their assumption that a planet's
   mass is proportional to its annulus's disc mass.
3. **The domain**: 0.1 to 5 M⊕ and inside the ice line.
4. **Hosts above 3 M☉** read with the 1-3 M☉ bin, and the bins as steps.
5. **The anchor of 51 Myr.** Kokubo & Genda's time is for a whole system,
   not for a 1 M⊕ planet at 1 au (derived: moved with the scaling of
   reading B, their largest planet of 1.18 M⊕ at 0.79 au gives about
   108 Myr). 51 Myr is kept because Raymond et al. 2007 (50 Myr, Fig. 5)
   and 2014 (about 50 Myr, Table 1) give the same for Earth.

## Contradictions found

- **The brief's path.** `docs/science/draw-bounds.md` does not exist; the
  study is `docs/superpowers/studies/2026-11-21-planet-model-2a/draw-bounds.md`.
- **Legacy's Mars.** Legacy's page said a body under about 0.5 M⊕
  "finishes forming after the disc is gone and keeps none (Mars)". Mars
  finished inside the gas (Dauphas & Pourmand 2011); it is bare because
  it is small. Legacy also gave the 0.5 to 10 M⊕ planets formed in the
  gas Lee & Chiang 2016's percent-level envelopes; Lee & Connors 2021 say
  cores under 1 to 2 M⊕ do not look enveloped from gas-poor accretion.
- **The docs' "primordial envelope".** `planet-interiors.md` calls the
  draw "what the planet captured before the disc dispersed" and applies
  it at the planet's final mass. Lammer et al. 2014 (p. 12) say Earth was
  probably under 1 M⊕ at dispersal, which their grid does not cover.
- **Close-in planets.** The timescale law places most planets inside
  0.2 au in the gas; Izidoro et al. 2022 give 57 to 74 % of close-in
  planets a giant impact after the gas, because the gas damps impacts
  until it goes. Inside 30 to 60 days the XUV loss and study 30's losses
  dominate, which limits the harm.
- **Trend with period.** Neil & Rogers 2020's born-rocky share at
  1 M⊕ falls from 0.35 at 10 days to 0.14 at 100 (derived); Hsu et al.
  2019 and Lee et al. 2022 see rocky planets holding up or rising beyond
  30 days; both readings of the law rise with the orbit.
- **Trend with host.** Cloutier & Menou 2020 find rocky planets dominant
  round mid-M dwarfs; reading B gives fewer late planets there at a fixed
  orbit (reading A more). Petigura et al. 2022 see no change of the
  valley's slope from 0.5 to 1.4 M☉.
- **Disc lifetimes.** Mamajek 2009's median (1.7 Myr) and Pfalzner et
  al. 2026's (4.5 to 8.5 Myr) differ by a factor 3 to 5 (age scale and
  fit shape); all are dust measures, and gas accretion stops earlier
  (Fedele et al. 2010).
- **Lammer's grid off its case.** The Lammer et al. 2014 range is for a
  core at 1 au round a Sun-like star; the draw uses it at any orbit and
  host. Already a limitation of the draw; not new here.

## Decisions (user)

The user, 2026-11-25: record the gap as a departure and adopt no law;
the code does not change. The open questions below stay as the outline
of what a future law would rest on, with the calibrations above.

## Open questions for the user

1. **Adopt a law, or keep the archetype pin only?** The diagnosis's
   option 1 (pin `envelope_fraction = 0` for `earth-like`) needs no
   science and fixes ref 7 b. A law also fixes drawn Earths at 1 au.
   *Recommendation*: both; the pin for the archetype, the law for drawn
   planets, with the calibrations listed above.
2. **Reading A or B?** *Recommendation*: B. It reads the planet's mass,
   which the model draws, gives fewer late planets close in (in line with
   Van Eylen et al. 2018 and Petigura et al. 2022 at P < 100 days), and
   more late planets at low mass, as Dawson et al. 2015 and Lee & Connors
   2021 suggest. A ignores the planet's mass and depends on a disc
   profile the model does not hold.
3. **Disc lifetimes**: Pfalzner et al. 2026 with `f_init` = 80 %, 100 %,
   or Mamajek 2009's exponential? *Recommendation*: Pfalzner `f_init` =
   80 % (a planet host had a disc; the paper's headline fit). The choice
   barely moves 1 au and moves close-in planets by tens of percent.
4. **Domain**: the Lammer regime only (0.1 to 5 M⊕), inside the ice line?
   *Recommendation*: yes. Above 5 M⊕ the draw is the observed envelopes
   of Lopez & Fortney 2014, which already include both channels; beyond
   the ice line no source of this study applies.
5. **Envelope of a late planet**: `0`, or Lee & Connors 2021's gas-poor
   envelope? *Recommendation*: `0`; theirs is under `MIN_ENVELOPE` at
   Earth's mass and would only move the trace.
6. **Draw mechanics**: a second uniform from the same sub-seed, always
   consumed, or a rescaled single uniform? *Recommendation*: the second
   uniform; in-gas planets keep their exact envelope of today, and only
   late ones change.
7. **Metallicity**: not in the law. *Recommendation*: leave it out. In
   reading B the planet's mass carries the disc's solid density; Dawson
   et al. 2015 give no mapping from [M/H] to the time; the effect on
   disc lifetimes (Yasui et al. 2009) was not reached.
8. **Study 30**: agree that boil-off and impact-driven loss run on the
   in-gas branch only, and that both studies read one disc-lifetime law.

## Searched and not found

- A published probability, or share, of terrestrial planets that finish
  forming after the gas disc, as a function of mass, orbit, host or
  metallicity, outside the close-in model-dependent numbers of Neil &
  Rogers 2020 and Izidoro et al. 2022 (Raymond et al. 2014; Owen & Wu
  2017; Lopez & Rice 2018; Dawson et al. 2015; Lee & Connors 2021; Lee
  et al. 2022; Cloutier & Menou 2020; Petigura et al. 2022).
- A measured share of systems that skip the giant-impact phase ("giant
  embryos", Raymond et al. 2014, § 7.1).
- A disc-lifetime fit above 3 M☉, and a quantitative relation between
  disc lifetime and metallicity (Yasui et al. 2009 not reached).
- The constants `C₁`, `C₃` of Dawson et al. 2015's final-merger law.
- Kleine et al. 2009 (GCA 73, 5150) and Dauphas & Pourmand 2011 (Nature
  473, 489): no open copy found; read as Raymond et al. 2014 and Lammer et
  al. 2021 quote them. Lammer et al. 2020b (Icarus 339), Olson & Sharp
  2019 (PEPI 294) and Mizuno et al. 1980 (EPSL 50): records only.
- Chambers 2001 (Icarus): not reached; Kokubo & Genda 2010 used for the
  giant-impact timescale instead.

## Sources

- Biersteker, J. B. & Schlichting, H. E. 2019, Atmospheric mass loss due
  to giant impacts, MNRAS, doi:10.1093/mnras/stz738, arXiv:1809.06810
  (abstract).
- Bryson, S. et al. 2021, The occurrence of rocky habitable-zone planets
  around solar-like stars from Kepler data, AJ,
  doi:10.3847/1538-3881/abc418, arXiv:2010.14812 (abstract).
- Cloutier, R. & Menou, K. 2020, Evolution of the radius valley around
  low mass stars from Kepler and K2, AJ, doi:10.3847/1538-3881/ab8237,
  arXiv:1912.02170 (abstract, § 6.2, Table 6).
- Dauphas, N. & Pourmand, A. 2011, Hf-W-Th evidence for rapid growth of
  Mars and its status as a planetary embryo, Nature 473, 489,
  doi:10.1038/nature10077 (as Raymond et al. 2014 and Lammer et al. 2021
  quote it).
- Dawson, R. I., Chiang, E. & Lee, E. J. 2015, A metallicity recipe for
  rocky planets, MNRAS, doi:10.1093/mnras/stv1639, arXiv:1506.06867
  (read).
- Fedele, D. et al. 2010, Timescale of mass accretion in pre-main-sequence
  stars, A&A, doi:10.1051/0004-6361/200912810, arXiv:0911.3320
  (abstract read).
- Haisch, K. E., Lada, E. A. & Lada, C. J. 2001, Disk frequencies and
  lifetimes in young clusters, ApJ 553, L153, doi:10.1086/320685,
  arXiv:astro-ph/0104347 (read).
- Hsu, D. C., Ford, E. B., Ragozzine, D. & Ashby, K. 2019, Occurrence
  rates of planets orbiting FGK stars, AJ, doi:10.3847/1538-3881/ab31ab,
  arXiv:1902.01417 (abstract; Fig. 1 through Lee et al. 2022).
- Ikoma, M. & Hori, Y. 2012, In-situ accretion of hydrogen-rich
  atmospheres on short-period super-Earths, ApJ 753, 66,
  doi:10.1088/0004-637X/753/1/66, arXiv:1204.5302 (abstract).
- Izidoro, A., Schlichting, H. E., Isella, A. et al. 2022, The exoplanet
  radius valley from gas-driven planet migration and breaking of
  resonant chains, ApJL, doi:10.3847/2041-8213/ac990d, arXiv:2210.05595
  (read).
- Jacobson, S. A. et al. 2014, Highly siderophile elements in Earth's
  mantle as a clock for the Moon-forming impact, Nature 508, 84,
  doi:10.1038/nature13172, arXiv:1504.01421 (read).
- Kenyon, S. J. & Bromley, B. C. 2006, Terrestrial planet formation. I.
  The transition from oligarchic growth to chaotic growth, AJ 131, 1837,
  doi:10.1086/499807, arXiv:astro-ph/0503568 (read).
- Kleine, T., Touboul, M., Bourdon, B. et al. 2009, Hf-W chronology of the
  accretion and early evolution of asteroids and terrestrial planets,
  GCA 73, 5150, doi:10.1016/j.gca.2008.11.047 (as Raymond et al. 2014
  quote it).
- Kokubo, E. & Genda, H. 2010, Formation of terrestrial planets from
  protoplanets under a realistic accretion condition, ApJL 714, L21,
  doi:10.1088/2041-8205/714/1/L21, arXiv:1003.4384 (read).
- Lammer, H. et al. 2014, Origin and loss of nebula-captured hydrogen
  envelopes from 'sub'- to 'super-Earths' in the habitable zone of
  Sun-like stars, MNRAS, doi:10.1093/mnras/stu085, arXiv:1401.2765
  (read).
- Lammer, H. et al. 2020, Loss and fractionation of noble gas isotopes and
  moderately volatile elements from planetary embryos and early Venus,
  Earth and Mars, Space Sci. Rev. 216, 74,
  doi:10.1007/s11214-020-00701-x, arXiv:2011.01064 (read, § 4 and
  p. 33-35).
- Lammer, H., Leitzinger, M., Scherf, M. et al. 2020b, Constraining the
  early evolution of Venus and Earth through atmospheric Ar, Ne isotope
  and bulk K/U ratios, Icarus 339, 113551,
  doi:10.1016/j.icarus.2019.113551 (record; as Lammer et al. 2021 quote
  it).
- Lammer, H., Brasser, R., Johansen, A., Scherf, M. & Leitzinger, M. 2021,
  Formation of Venus, Earth and Mars: constrained by isotopes, Space Sci.
  Rev. 217, 7, doi:10.1007/s11214-020-00778-4, arXiv:2102.06173 (read).
- Lee, E. J. & Chiang, E. 2016, Breeding super-Earths and birthing
  super-puffs in transitional disks, ApJ 817, 90,
  doi:10.3847/0004-637X/817/2/90, arXiv:1510.08855 (read).
- Lee, E. J. & Connors, N. J. 2021, Primordial radius gap and potentially
  broad core mass distributions of super-Earths and sub-Neptunes, ApJ,
  doi:10.3847/1538-4357/abd6c7, arXiv:2008.01105 (read, § 2).
- Lee, E. J., Karalis, A. & Chiang, E. 2022, Creating the radius gap
  without mass loss, ApJ, doi:10.3847/1538-4357/ac9c66,
  arXiv:2201.09898 (abstract, § 1, Fig. 1).
- Lopez, E. D. & Rice, K. 2018, How formation time-scales affect the
  period dependence of the transition between rocky super-Earths and
  gaseous sub-Neptunes, MNRAS 479, 5303, doi:10.1093/mnras/sty1707,
  arXiv:1610.09390 (abstract).
- Mamajek, E. E. 2009, Initial conditions of planet formation: lifetimes
  of primordial disks, AIP Conf. Proc., doi:10.1063/1.3215910,
  arXiv:0906.5011 (read).
- Mizuno, H., Nakazawa, K. & Hayashi, C. 1980, Dissolution of the
  primordial rare gases into the molten Earth's material, EPSL 50, 202,
  doi:10.1016/0012-821X(80)90131-4 (record).
- Neil, A. R. & Rogers, L. A. 2020, A joint mass-radius-period
  distribution of exoplanets, ApJ, doi:10.3847/1538-4357/ab6a92,
  arXiv:1911.03582 (read, § 2-3, Table 1, § 6).
- Olson, P. & Sharp, Z. D. 2019, Nebular atmosphere to magma ocean: a
  model for volatile capture during Earth accretion, PEPI 294, 106294,
  doi:10.1016/j.pepi.2019.106294 (record).
- Owen, J. E. & Wu, Y. 2016, Atmospheres of low-mass planets: the
  "boil-off", ApJ 817, 107, doi:10.3847/0004-637X/817/2/107,
  arXiv:1506.02049 (abstract).
- Owen, J. E. & Wu, Y. 2017, The evaporation valley in the Kepler
  planets, ApJ 847, 29, doi:10.3847/1538-4357/aa890a, arXiv:1705.10810
  (read).
- Petigura, E. A. et al. 2022, The California-Kepler Survey. X. The
  radius gap as a function of stellar mass, metallicity, and age, AJ,
  doi:10.3847/1538-3881/ac51e3, arXiv:2201.10020 (abstract).
- Pfalzner, S. & Dincer, F. 2024, Low-mass stars: their protoplanetary
  disc lifetime distribution, ApJ (accepted), arXiv:2401.03775
  (abstract).
- Pfalzner, S., Dincer, F., van der Marel, N. & Wagner, F. W. 2026, Disc
  lifetime distribution as a function of the mass of host star, ApJ
  (accepted), arXiv:2604.25277 (read).
- Raymond, S. N., Kokubo, E., Morbidelli, A. et al. 2014, Terrestrial
  planet formation at home and abroad, Protostars and Planets VI,
  doi:10.2458/azu_uapress_9780816531240-ch026, arXiv:1312.1689 (read).
- Raymond, S. N., O'Brien, D. P. & Morbidelli, A. 2009, Building the
  terrestrial planets: constrained accretion in the inner Solar System,
  Icarus, doi:10.1016/j.icarus.2009.05.016, arXiv:0905.3750 (through
  Raymond et al. 2014).
- Raymond, S. N., Scalo, J. & Meadows, V. S. 2007, A decreased probability
  of habitable planet formation around low-mass stars, ApJ,
  doi:10.1086/521587, arXiv:0707.1711 (read, § 3.2, Fig. 5).
- Ribas, Á., Merín, B., Bouy, H. & Maud, L. T. 2014, Disk evolution in the
  solar neighborhood I. Disk frequencies from 1 to 100 Myr, A&A,
  doi:10.1051/0004-6361/201322597, arXiv:1312.0609 (read, § 6,
  Table 5).
- Ribas, Á., Bouy, H. & Merín, B. 2015, Protoplanetary disk lifetimes vs
  stellar mass and possible implications for giant planet populations,
  A&A 576, A52, doi:10.1051/0004-6361/201424846, arXiv:1502.00631
  (read, § 5).
- Van Eylen, V. et al. 2018, An asteroseismic view of the radius valley:
  stripped cores, not born rocky, MNRAS, doi:10.1093/mnras/sty1783,
  arXiv:1710.05398 (abstract).
