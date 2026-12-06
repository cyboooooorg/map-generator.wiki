# Study: the share of a rocky planet's bulk water at its surface

> Written 2026-11-23 for issue
> [#663](https://github.com/cyboooooorg/map-generator/issues/663) (planet
> model PR 2c, track #602). The rewrite draws a rocky planet's **bulk**
> water (log-normal around Earth's 2700 ppm of the mass, Marty 2012;
> `docs/science/planet-interiors.md`, "Water inside the ice line"), keeps a
> dry planet's water in its mantle, and needs a law for the share of that
> bulk water that is at the surface today. The port of legacy `water()`
> (`legacy-final:crates/mapgen/src/planet/regime.rs` l. 86-121) takes the
> whole bulk water as the ocean, which gives a drawn Earth about 11.5
> oceans instead of 1. The reader's article will be
> `docs/science/planet-interiors.md` once a law is chosen.

## Purpose and method

Three questions: (1) Earth's water budget by reservoir, (2) what models of
the water cycle between mantle and surface predict for the surface share
as a function of mass, tectonic regime and age, (3) Solar System
benchmarks. Then the options for the law, with their costs. The project's
rule applies: no value from memory; each value read in a source reached
and cited with its DOI and place; a value no source sets is a labelled
calibration.

What "reached" means here, per source:

- **Read** (full text or open author copy, text extracted): Cowan & Abbot
  2014, Komacek & Abbot 2016, Schaefer & Sasselov 2015, Marty 2012 (the
  arXiv author copy), Tosi et al. 2017, Moore & Cowan 2020 (abstract and
  table only), Kite & Ford 2018 (abstract and front matter only).
- **Full text through a fetching tool** (the PMC copy, read by a
  summarising fetcher that quoted short phrases; numbers not re-read
  against the PDF): Korenaga, Planavsky & Evans 2017.
- **Abstract only** (OpenAlex or Crossref record): Hirschmann 2006, Sandu
  et al. 2011, Ohtani 2021, Karato et al. 2020, Fei et al. 2017, Dorn,
  Noack & Rozel 2018, Foley & Smye 2018, Scheller et al. 2021, Carr &
  Head 2015, McCubbin et al. 2012, McCubbin et al. 2016 (GSA 2016
  abstract, NTRS 20160011250), Donahue et al. 1982.
- **Secondhand** (only a search summary seen): Peslier et al. 2017 (the
  publisher page is closed and blocks automated access; its "total water"
  figure was seen only in a search engine's summary, so it is not used).
- **Fact sheet**: NASA NSSDC Mars and Venus fact sheets (mass, radius,
  atmosphere mass, water vapour).

Derived numbers (shares computed here from the sources' values) are
marked "derived" with their inputs.

## Findings

### 1. Earth's water by reservoir

| Reservoir | Value | Source, place | Reach |
| --- | --- | --- | --- |
| Oceans | 1.4e21 kg (one ocean mass) | Korenaga et al. 2017, §2(a) | fetched |
| Continental crust (mostly sediments) | 2.7e20 kg, about 0.19 ocean | Korenaga et al. 2017, §2(a) | fetched |
| Ocean as a fraction of Earth's mass | 2.3e-4 | Cowan & Abbot 2014, Table 1 ($\omega_o$) | read |
| Depleted (MORB-source) upper mantle | 50-200 ppm H2O | Hirschmann 2006, abstract | abstract |
| Depleted mantle | 150 ± 50 ppm H2O | Marty 2012, p. 13 (author copy) | read |
| MORB source / enriched (OIB) source | 100-200 / 300-900 ppm | Korenaga et al. 2017, §2(a) | fetched |
| Whole mantle, from the two sources | 0.56 to 1.3 ocean masses | Korenaga et al. 2017, §2(a) | fetched |
| Whole mantle, Monte Carlo of Hirschmann & Dasgupta | 0.2 to 1.6 ocean masses | as quoted by Korenaga et al. 2017, §2(a) | fetched, secondhand |
| Whole mantle, electrical conductivity | 1-2 ocean masses | Dai & Karato 2009 as quoted by Cowan & Abbot 2014, §1.1 | read, secondhand |
| Mantle transition zone | 0.1-1 wt% (regionally variable) | Karato et al. 2020, abstract | abstract |
| Transition zone, from viscosity | ringwoodite 1-2 wt%, "nearly water-saturated" | Fei et al. 2017, abstract | abstract |
| Lower mantle storage capacity | < 20 ppm | Hirschmann 2006, abstract | abstract |
| Mantle storage capacity | 0.7 wt% of the mantle (olivine 0.7 %, wadsleyite 3.3 %, ringwoodite 1.7 %, perovskite 0.1 %), "a dozen times the current surface reservoir" | Cowan & Abbot 2014, §1.1 and §3 ($x_{max} = 7 \times 10^{-3}$, after Inoue et al. 2010 and Hauri et al. 2006) | read |
| Core | "practically unconstrained"; up to about 100 oceans of hydrogen possible, about 8 oceans for 0.06 wt% H | Korenaga et al. 2017, §2(a) | fetched |
| Bulk Earth (Marty) | 2700 ± 1350 ppm, "10 ± 5 ocean masses"; preferred range 1000-3000 ppm | Marty 2012, p. 18 and abstract | read |
| Bulk Earth (Jambon & Zimmermann 1990) | 1300 ppm (550-1900) | as quoted by Marty 2012, p. 18 | read, secondhand |
| Two families of budgets | "large (7-12 ocean masses) and small (1-4 ocean masses)" | Ohtani 2021, abstract | abstract |

**What it means for the share.** The surface share is not measured: it
is the ocean divided by whatever bulk estimate is adopted, and the bulk
estimates split into two families (Ohtani 2021).

| Bulk estimate adopted | Ocean share of the bulk (derived) |
| --- | --- |
| Marty 2012, 2700 ppm of Earth's mass (1.6e22 kg) | 0.087 |
| Marty 2012, preferred range 1000-3000 ppm | 0.23 to 0.078 |
| Marty 2012, "10 ± 5 ocean masses" | 0.20 to 0.067 |
| Ohtani 2021, large budget 7-12 oceans | 0.14 to 0.083 |
| Ohtani 2021, small budget 1-4 oceans | 1 to 0.25 |
| Korenaga et al. 2017: ocean 1 + crust 0.19 + mantle 0.56-1.3 | 0.57 to 0.40 |
| Cowan & Abbot 2014, Table 1: $\omega_\oplus = 6.2 \times 10^{-4}$ against $\omega_o = 2.3 \times 10^{-4}$ | 0.37 |

**Consistency.** The rewrite draws the bulk around Marty's 2700 ppm, the
large-budget family. Whatever law is chosen must give Earth about 0.087
with that draw, or the drawn Earth does not get one ocean. Marty himself
notes his bulk is "one order of magnitude higher" than the upper-mantle
estimates (p. 18), and that the K budget alone could bring it to 1700
ppm. A 10-ocean mantle is also close to the mantle's storage capacity
(Cowan & Abbot's 0.7 wt%: about 20 ocean masses at Earth's mantle mass,
derived; the source itself says "a dozen", and Komacek & Abbot 2016, §4,
say "12 ocean masses" for the same 0.7 %, an inconsistency of the sources
left open). So the 0.087 is internally consistent with the draw but sits
at one end of a range spanning 0.07 to about 0.6.

### 2. Models of the deep water cycle

| Model | What sets the share | Mass dependence | Regime | Age | Reach |
| --- | --- | --- | --- | --- | --- |
| Cowan & Abbot 2014 | Steady state of ridge degassing $\propto P^{-\mu}$ and regassing by serpentinised crust $\propto P^{\sigma}$, seafloor pressure $P \propto g \times$ ocean depth | Higher gravity stores more in the mantle: mantle water rises with $g^2$ (eq. 16, 20) | Plates only | Steady state only | read |
| Komacek & Abbot 2016 | Three parameterisations: pressure-dependent (C&A), temperature-dependent (S&S), hybrid (pressure-dependent degassing, temperature-dependent regassing) | C&A and T-dependent: weak; hybrid: **super-Earths get more surface water**, an Earth-like total floods a 5 M⊕ planet (§4) | Plates only | Steady state after about 2 Gyr in all three (abstract, §6 conclusion 1) | read |
| Schaefer & Sasselov 2015 | Parameterised convection with water-dependent viscosity | Small planets outgas early and ingas fast; large ones outgas late and keep oceans longer; depends on the convection scheme (§3, §4.2) | Plates; a stagnant lid would halt regassing (§4.1, qualitative) | No steady state reached; strong time dependence | read |
| Sandu et al. 2011 | Same family; viscosity feedback regulates the mantle's water so the final mantle water depends weakly on the initial budget; the surface takes the rest | Not in the abstract | Plates | Reversal from degassing to regassing as the mantle cools | abstract |
| Korenaga et al. 2017 | Net regassing 3-4.5e14 g/yr over billions of years from freeboard; about 1-1.5 oceans regassed over 4.5 Gyr; oceans about 50-70 % larger at 2.5 Ga | Earth only | Plates | Surface share falls with age | fetched |
| Tosi et al. 2017 | Stagnant-lid Earth: partial melting and outgassing limited by the solubility of water in basalt; no regassing | 1 M⊕ only | Stagnant lid | Most outgassing in the first about 1 Gyr | read |
| Dorn, Noack & Rozel 2018 | Stagnant-lid outgassing of CO2 over 1-8 M⊕ | Most efficient at 2-3 M⊕, "very inefficient" above 5-7 M⊕ (pressure limits melting) | Stagnant lid | Most outgassing before 4.5 Gyr | abstract (CO2, not water) |
| Kite & Ford 2018 | Waterworlds (10-1000 Earth oceans): seafloor pressure shuts off mantle exchange, the early ocean is locked in | n/a | n/a | n/a | abstract |

**Cowan & Abbot's steady state, written for the generator.** With
$\omega$ the bulk water fraction, $x$ the mantle's water fraction, $f_m$
the mantle's mass fraction, $\tilde g = g/g_\oplus$ and $\omega_o$ Earth's
ocean fraction, the steady state is (eq. 16 and 18, with the ocean-basin
ratio $\tilde f_b$ taken as 1)

$$\frac{x}{x_\oplus} = \left(\tilde g^2 \frac{\omega - x f_m}{\omega_o}\right)^{\varphi},
\qquad x \le x_{max},$$

and the surface share is $s = (\omega - x f_m)/\omega$. For $\varphi = 1$
(their eq. 21) it has a closed form that does not depend on $\omega$:

$$s = \frac{1}{1 + K \tilde g^2}, \qquad K = \frac{x_\oplus f_m}{\omega_o}.$$

Their nominal $x_\oplus = 5.8 \times 10^{-4}$ gives Earth $s = 0.37$;
recalibrated to Marty's bulk ($x_\oplus f_m = \omega_\oplus - \omega_o =
2.47 \times 10^{-3}$) it gives $K = 10.7$ and Earth $s = 0.085$. That
recalibration multiplies their $x_\oplus$ by 6.3, inside the factor-10
range their sensitivity study covers (§4.1, Fig. 2). Shares derived with
that calibration and the mantle cap $x_{max} = 7 \times 10^{-3}$, $f_m =
0.68$:

| $\omega$ (ppm) | $\tilde g$ = 0.5 | 0.75 | 1 | 1.5 | 2 | 3 |
| --- | --- | --- | --- | --- | --- | --- |
| $\varphi = 1$, any $\omega$ below the cap | 0.27 | 0.14 | 0.085 | 0.040 | 0.023 | 0.010 |
| $\varphi = 2$ (nominal), 1000 | 0.44 | 0.23 | 0.14 | 0.063 | 0.036 | 0.016 |
| $\varphi = 2$, 2700 | 0.30 | 0.15 | 0.085 | 0.039 | 0.022 | 0.010 |
| $\varphi = 2$, 4450 (+1 σ) | 0.24 | 0.12 | 0.067 | 0.030 | 0.017 | 0.008 |
| any $\varphi$, 10 000 (mantle full) | 0.52 | 0.52 | 0.52 | 0.52 | 0.52 | 0.52 |

The cap matters: with Marty's calibration Earth's mantle is already at
half of $x_{max}$, so a planet above about 5000 ppm fills its mantle and
the rest goes to the surface, whatever its gravity.

**What the models agree on.**

- With plates, the share is set by a dynamic balance, and the balance is
  reached within about 2 Gyr (Komacek & Abbot 2016, abstract and §6 conclusion 1);
  before that, an early degassing phase gives larger oceans (Komacek &
  Abbot 2016, Fig. 2; Schaefer & Sasselov 2015, §3.1; Korenaga et al.
  2017: oceans larger in the past).
- The mass dependence is **not settled, not even in sign**: pressure
  feedbacks push water into super-Earth mantles (Cowan & Abbot 2014), the
  hybrid model floods them (Komacek & Abbot 2016, §4), and the
  convection-coupled models depend on the viscosity law (Schaefer &
  Sasselov 2015, §3.1). Komacek & Abbot (Table 2) find no model that
  matches Earth's present partition: their Earth-like runs give shares of
  0.20 (T-dependent), 0.45 (P-dependent) and 0.49 (hybrid) of a total of
  2.07 normalised units (derived from Table 2).
- Without plates, nothing returns water to the mantle and the outgassed
  amount is limited by melting and by the solubility of water in lava:
  Tosi et al. 2017 outgas 2.5 bar of H2O from 250 ppm in the mantle, 9
  bar (a "global water layer of about 90 m", §3.2) from 500 ppm, 27 bar
  from 1000 ppm and 65 bar from 2000 ppm (§3.2). Against the water
  their mantle holds (their radius 6370 km, core 3480 km, density 3500
  kg/m3, Table 1), that is a surface share of about 0.016 to 0.053
  (derived, with the column mass $p/g$ the source itself uses for its 90
  m).

### 3. Benchmarks in the Solar System

| Body | Surface water today | Interior water | Use as a target |
| --- | --- | --- | --- |
| Earth | 1.4e21 kg ocean (Korenaga et al. 2017) | see §1 | The calibration point; share 0.07-0.6 depending on the bulk adopted |
| Mars | 34 m global equivalent layer in polar deposits and shallow ice (Carr & Head 2015, abstract) = 4.9e18 kg, 7.6 ppm of Mars's mass (derived; area from the NSSDC radius 3389.5 km, mass 0.64169e24 kg) | Mantle 73-290 ppm (McCubbin et al. 2012, abstract); mantle sources 14-73 ppm from the samples without crustal contamination and a crust of about 1400 ppm, a 229 m global equivalent layer (McCubbin et al. 2016, GSA abstract). The code takes 2016 (`science::habitable::MARS_BULK_WATER_FRACTION` = 1e-4, #985, #1007): its later range excludes the samples that assimilated hydrated crust; 2012's range would give up to 2.6e-4 of Mars's mass, still far from an icy bulk | A stagnant lid that lost most of its surface water: 30-99 % into the crust (Scheller et al. 2021, abstract) and to space. Present share of order a few per cent to about 10 % (derived, assuming a mantle of about three quarters of the mass, a figure not sourced here); its history is escape and crustal hydration, not only partition |
| Venus | 20 ppmv of vapour (NSSDC) in an atmosphere of 4.8e20 kg, about 4e15 kg or 3e-6 oceans (derived, with a mean molar mass taken as CO2's) | Unknown | D/H of 1.6e-2, a hundredfold enrichment: "at least 0.3 percent of a terrestrial ocean was outgassed" (Donahue et al. 1982, abstract). A target for the escape law, not for the partition |

No body other than Earth constrains the partition with plates. Mars is
the only stagnant-lid point, and its surface water is shaped by escape
and crustal sinks the share law does not model.

## Options

| Option | The law | Sources | Cost | What it gets wrong |
| --- | --- | --- | --- | --- |
| A. Earth constant | $s = \omega_o / \omega_\oplus = 2.3 \times 10^{-4} / 2.7 \times 10^{-3} = 0.085$ for every planet with plates | Marty 2012 (bulk), Cowan & Abbot 2014 Table 1 (ocean fraction); a calibration | Trivial: one constant, one cause node from the bulk water node; the drawn Earth gets $\omega/\omega_\oplus$ oceans | No mass or regime dependence; the 0.085 rides on Marty's high bulk (other budgets give up to 0.6) |
| B. Cowan & Abbot gravity law | $s = 1/(1 + K \tilde g^2)$, $K = 10.7$ ($\varphi = 1$, eq. 21), plus the mantle cap $x_{max}$ (0.7 wt%) | Form: Cowan & Abbot 2014 eq. 16-21; $K$: calibration on Earth and Marty; $x_{max}$: Cowan & Abbot §1.1 after Inoue et al. 2010 | Small: gravity and mantle mass are already in the interior; closed form, no root finding ($\varphi = 2$ needs a bisection) | Plates only; the gravity trend is one model's, contradicted by the hybrid model; super-Earths get a few per cent, Mars-sized planets a quarter |
| C. Regime split | Plates: A (or B). Stagnant lid: outgassing-limited share of about 0.02-0.05 (Tosi et al. 2017, derived), falling above 2-3 M⊕ (Dorn et al. 2018, for CO2). Heat pipe, episodic: to decide | Tosi et al. 2017; Dorn et al. 2018 for the trend only | Small to medium: the regime must be known before the water, but legacy `regime()` reads the water ("plates when liquid water is kept"), a loop to cut (e.g. a regime candidate from mass and heat first) | The stagnant-lid number is one 1 M⊕ model; its mass trend is borrowed from CO2 |
| D. A mantle-surface cycle in time | Degassing and regassing integrated over the keyframes (Sandu et al. 2011, Schaefer & Sasselov 2015, Komacek & Abbot 2016) | Several, with diverging results | Large: belongs with the keyframes of T4; needs the mantle temperature history | Model-dependent by the sources' own account; no model matches Earth's partition (Komacek & Abbot 2016, §3.2) |

**Recommendation.** Option C with A for plates now: a constant 0.085
calibrated on Earth for plates, the Tosi outgassing-limited share for a
stagnant lid, and option D left to T4 (the age dependence: larger oceans
in the first about 2 Gyr). A is the only plate-tectonic law the evidence
does not contradict, since the sign of the mass dependence is disputed;
the stagnant-lid difference is the one robust regime effect (no
regassing, solubility-limited outgassing). B is a cheap upgrade if the
user prefers a sourced functional form to a flat constant, at the price
of choosing one side of an open debate.

## Decision (2026-11-23)

The user chose option A: the surface share is one constant, 0.085, a
calibration (Earth's ocean, 1.4e21 kg, over Marty's 2700 ppm of the
mass). The surface is the ocean alone, not the crust's water, and the
bulk draw keeps Marty's value. Every regime gets the same share for now:
the stagnant lid's lower share and the water cycle over time are
[#665](https://github.com/cyboooooorg/map-generator/issues/665), after
T4. Implemented under
[#663](https://github.com/cyboooooorg/map-generator/issues/663).

The rewrite draws a dry planet's bulk water log-uniform from 1e-5 to
1e-2 of its mass (since #618), not around Marty's value, which is only
Earth's reference. With the share, a dry 1 M⊕ planet gets 0.004 to 3.6
oceans, median about 0.12, and about 19 % of the draws reach one ocean
(legacy: 0.43 to 8.5, median about 1.9); Earth gets 0.98. The user
confirmed the share and the draw with these numbers.

## Open questions

1. **The bulk estimate.** The share and the bulk draw must agree. Keeping
   Marty's 2700 ppm means a share near 0.085; a small-budget Earth (1-4
   oceans, Ohtani 2021; 0.56-1.3 oceans in the mantle, Korenaga et al.
   2017) would mean a share of 0.25-0.6 and a draw around 600-2000 ppm.
   The draw was settled in an earlier study; is it kept?
2. **Regime before water.** Legacy `regime()` decides plates from the kept
   water, and option C needs the regime to pick the share. Which comes
   first?
3. **What "surface" counts.** The ocean (1.4e21 kg), or ocean plus crust
   and sediments (another 0.19 ocean, Korenaga et al. 2017)? The relief
   and the sea level read the ocean.
4. **Runaway planets.** Legacy `steam()` puts the whole water in the air.
   With a share law, is the steam the outgassed share, or does a runaway
   (hot surface, no regassing) outgas more of the mantle?
5. **Heat pipe and episodic regimes** (Io-like, Venus-like): no source
   found for a share; to be calibrated or tied to the stagnant-lid value.
6. **Mantle capacity of super-Earths.** Post-perovskite may hold up to
   about 2 % (Townsend et al. 2015, as quoted by Komacek & Abbot 2016,
   §4); the cap of option B would then scale. Not reached.

## Searched and not found

- A measured or modelled surface share for any planet other than Earth
  with plate tectonics.
- A stagnant-lid water outgassing law as a function of mass (Dorn et al.
  2018 is for CO2; Tosi et al. 2017 is for 1 M⊕ only).
- The full text of Peslier et al. 2017 (closed, publisher blocks
  automated access) and of Hirschmann 2006, Ohtani 2021, Karato et al.
  2020 (abstracts only).
- A source for a heat-pipe or episodic-regime share.

## Sources

- Carr, M. H. & Head, J. W. (2015). Martian surface/near-surface water
  inventory: sources, sinks, and changes with time. *Geophysical Research
  Letters* 42, 726-732. doi:10.1002/2014GL062464 (abstract).
- Cowan, N. B. & Abbot, D. S. (2014). Water cycling between ocean and
  mantle: super-Earths need not be waterworlds. *The Astrophysical
  Journal* 781, 27. doi:10.1088/0004-637X/781/1/27 (arXiv:1401.0720,
  read: §1.1, §1.2, §2, eq. 1-21, Table 1, §4.1, Fig. 2).
- Donahue, T. M., Hoffman, J. H., Hodges, R. R. & Watson, A. J. (1982).
  Venus was wet: a measurement of the ratio of deuterium to hydrogen.
  *Science* 216, 630-633. doi:10.1126/science.216.4546.630 (abstract).
- Dorn, C., Noack, L. & Rozel, A. B. (2018). Outgassing on stagnant-lid
  super-Earths. *Astronomy & Astrophysics* 614, A18.
  doi:10.1051/0004-6361/201731513 (abstract).
- Fei, H. et al. (2017). A nearly water-saturated mantle transition zone
  inferred from mineral viscosity. *Science Advances* 3, e1603024.
  doi:10.1126/sciadv.1603024 (abstract).
- Foley, B. J. & Smye, A. J. (2018). Carbon cycling and habitability of
  Earth-sized stagnant lid planets. *Astrobiology* 18, 873-896.
  doi:10.1089/ast.2017.1695 (abstract; CO2 only, not used for a value).
- Hirschmann, M. M. (2006). Water, melting, and the deep Earth H2O cycle.
  *Annual Review of Earth and Planetary Sciences* 34, 629-653.
  doi:10.1146/annurev.earth.34.031405.125211 (abstract).
- Karato, S., Karki, B. & Park, J. (2020). Deep mantle melting, global
  water circulation and its implications for the stability of the ocean
  mass. *Progress in Earth and Planetary Science* 7, 76.
  doi:10.1186/s40645-020-00379-3 (abstract).
- Kite, E. S. & Ford, E. B. (2018). Habitability of exoplanet waterworlds.
  *The Astrophysical Journal* 864, 75. doi:10.3847/1538-4357/aad6e0
  (abstract).
- Komacek, T. D. & Abbot, D. S. (2016). Effect of surface-mantle water
  exchange parameterizations on exoplanet ocean depths. *The
  Astrophysical Journal* 832, 54. doi:10.3847/0004-637X/832/1/54
  (arXiv:1609.04786, read: §1.2-1.3, §3.2, Table 2, §3.3, §4, §6).
- Korenaga, J., Planavsky, N. J. & Evans, D. A. D. (2017). Global water
  cycle and the coevolution of the Earth's interior and surface
  environment. *Philosophical Transactions of the Royal Society A* 375,
  20150393. doi:10.1098/rsta.2015.0393 (PMC5394256, through a fetching
  tool: §2(a), §2(b), §3(d), §4(d), §5).
- Marty, B. (2012). The origins and concentrations of water, carbon,
  nitrogen and noble gases on Earth. *Earth and Planetary Science
  Letters* 313-314, 56-66. doi:10.1016/j.epsl.2011.10.040
  (arXiv:1405.6336, read: abstract, p. 13, p. 18).
- McCubbin, F. M. et al. (2012). Hydrous melting of the martian mantle
  produced both depleted and enriched shergottites. *Geology* 40,
  683-686. doi:10.1130/G33242.1 (abstract).
- McCubbin, F. M. et al. (2016). Heterogeneous distribution of H2O in
  the Martian interior. *Meteoritics & Planetary Science* 51, 2036.
  doi:10.1111/maps.12639 (GSA 2016 abstract, NTRS 20160011250).
- Moore, K. & Cowan, N. B. (2020). Keeping M-Earths habitable in the face
  of atmospheric loss by sequestering water in the mantle. *Monthly
  Notices of the Royal Astronomical Society*. arXiv:2006.08514 (abstract
  and parameter table; not used for a value; journal DOI not checked).
- NASA NSSDC. Mars fact sheet and Venus fact sheet,
  [nssdc.gsfc.nasa.gov/planetary/factsheet](https://nssdc.gsfc.nasa.gov/planetary/factsheet/)
  (read 2026-11-23).
- Ohtani, E. (2021). Hydration and dehydration in Earth's interior.
  *Annual Review of Earth and Planetary Sciences* 49, 253-278.
  doi:10.1146/annurev-earth-080320-062509 (abstract).
- Peslier, A. H., Schönbächler, M., Busemann, H. & Karato, S.-I. (2017).
  Water in the Earth's interior: distribution and origin. *Space Science
  Reviews* 212, 743-810. doi:10.1007/s11214-017-0387-z (not reached).
- Sandu, C., Lenardic, A. & McGovern, P. (2011). The effects of deep
  water cycling on planetary thermal evolution. *Journal of Geophysical
  Research* 116, B12404. doi:10.1029/2011JB008405 (abstract).
- Schaefer, L. & Sasselov, D. (2015). The persistence of oceans on
  Earth-like planets: insights from the deep-water cycle. *The
  Astrophysical Journal* 801, 40. doi:10.1088/0004-637X/801/1/40
  (arXiv:1501.00735, read: abstract, §3.1, §4.1, §4.2).
- Scheller, E. L., Ehlmann, B. L., Hu, R., Adams, D. J. & Yung, Y. L.
  (2021). Long-term drying of Mars by sequestration of ocean-scale
  volumes of water in the crust. *Science* 372, 56-62.
  doi:10.1126/science.abc7717 (abstract).
- Tosi, N. et al. (2017). The habitability of a stagnant-lid Earth.
  *Astronomy & Astrophysics* 605, A71. doi:10.1051/0004-6361/201730728
  (arXiv:1707.06051, read: Table 1, §2.5, §3.2).
