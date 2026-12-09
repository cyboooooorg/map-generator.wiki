# Study: argon in the planet's air and in the climate, audit for issue #694

> Written 2026-11-25 for issue #694 (branch `feat/planet-argon`, track
> #602, before any code). The chain's partial pressures are weights; the
> reference Earth's oxygenated air of planet PR 2d-4 is N₂ 0.746 bar
> plus its O₂, with no argon, and its climate settles at 285.07 K at
> 280 ppm, under the 286 to 290 K window. The issue named argon as the
> missing gas. The reader's article is
> `docs/science/planet-atmospheres.md`, section *Argon (study 29)*, and
> for the column `docs/science/radiative-transfer.md` (*Which gases
> absorb, and where*, *The temperature of the column*, *Rayleigh
> scattering*, the departures).

## Purpose and method

Seven questions, from the brief of issue #694:

1. **Earth's argon, measured**: its share by volume and by mass, its
   mass, its isotopes, and what share is radiogenic.
2. **Radiogenic production**: ⁴⁰K's decay data, the silicate Earth's
   potassium, the ⁴⁰Ar made over 4.5 Gyr and the share degassed; how it
   generalises to another body, and whether the degassed share follows
   the existing outgassing or needs a value of its own.
3. **Primordial argon**: ³⁶Ar and ³⁸Ar from the nebula, the solar wind
   or the ices, and how ice argon joins study 28's ice-N₂ gate; Titan's
   ³⁶Ar/¹⁴N as a check.
4. **Escape**: whether the model's laws carry a heavy gas.
5. **Checks on bodies**: Venus, Mars, Titan, with tolerances for the
   tests.
6. **Argon in the climate column**: its weight, its broadening of CO₂'s
   and water's lines, its heat capacity and the dry adiabat, its
   Rayleigh scattering; the effect on Earth from published numbers only.
7. **Contract**: whether argon enters the timeline's air.

The project's rule applies: no value from memory; a value no source
sets is a labelled calibration with what was searched. This study adds
no code.

What "reached" means here, per source:

- **Read, full text**: Marty 2012 (arXiv:1405.6336); Schaen et al. 2020
  (HAL hal-02903663); Mougeot 2025, the DDEP evaluation of ⁴⁰K (HAL
  cea-05087440, ICRM 2025 poster); Wang, Lineweaver & Ireland 2018
  (arXiv:1708.08718); Avice & Marty 2020 (arXiv:2003.11431); Avice et
  al. 2022 (arXiv:2210.03176); Warren & Kite 2023 (PMC10089166);
  Krissansen-Totton, Fortney & Nimmo 2021 (open access); Balsiger et al.
  2015 (PMC4643765); Rubin et al. 2018 (PMC6031375); Niemann et al.
  2010 (NASA author copy, NTRS 20110008599); Erkaev et al. 2020
  (arXiv:2010.12342); Lichtenegger et al. 2022 (arXiv:2105.09789);
  Mousis et al. 2009 (arXiv:0810.0308, read for study 28); Reichle 1969
  (NASA report, NTRS 19690019487); Claveau & Valentin 2009 (HAL
  hal-00513288); the NASA Earth, Venus and Mars fact sheets; the NIST
  Chemistry WebBook's argon pages (gas-phase heat capacity, phase
  change); the CIAAW tables of argon and potassium; HITRAN's
  line-by-line service (water lines of 1190-1420 cm⁻¹).
- **Read, abstract**: Allègre, Hofmann & O'Nions 1996; Atreya et al.
  2013; Jakosky et al. 2017; Hutchins & Jakosky 1996; Mahaffy et al.
  2013; Sasaki & Tajika 1995; Farcy, Arevalo & McDonough 2020; Picard et
  al. 2008.
- **As quoted**: Lee et al. 2006 (by Avice & Marty 2020); Arevalo,
  McDonough & Luong 2009, Jochum et al. 1983, Albarède 1998, Ozima &
  Podosek 2002 (by Marty 2012); Steiger & Jäger 1977, Min et al. 2000,
  Renne et al. 2011 (Schaen et al. 2020, Table 1); Naumenko et al. 2013
  and Kossert et al. 2022 (by Mougeot 2025); Kaula 1999 and O'Rourke &
  Korenaga 2015 (by Warren & Kite 2023); Owen 1982 (by Niemann et al.
  2010); Burch et al. 1962 and McCubbin & Mooney 1968 (by Reichle 1969);
  Glein 2015 and Pepin 1991 (by Erkaev et al. 2020); Lyubetskaya &
  Korenaga 2007, McDonough & Arevalo 2008, Palme & O'Neill 2014 (by Wang
  et al. 2018).
- **Record only**: Mark et al. 2011 (the air's argon isotopes);
  Grossmann & Browell 1989 (water's argon widths at 720 nm); Nagali et
  al. 2000 (water's argon widths at 7117 cm⁻¹); Salem et al. 2023 (CO₂'s
  argon widths, computed); Fray & Schmitt 2009 for argon; Chen, Aziz &
  Lim 1971 and Ziegler, Mullins et al. 1962 (solid argon's vapour
  pressure); Li et al. 2009 (pressure broadening and climate, PNAS,
  abstract only in PMC).

Blocked: the publishers' pages of Wiley, IOP and De Gruyter answered
with a bot check; no paper was read past one.

## Diagnosis

By weight, Earth's dry air is 75.52 % N₂, 23.14 % O₂, 1.288 % argon
and 0.06 % CO₂ (derived from the fact sheet's volume shares and
molecular weights). The chain's 0.746 bar of N₂ is therefore an air of
0.987 bar: the O₂ of PR 2d-4 brings it to 0.974 bar, argon is the 0.0127
bar left. Argon is missing from the weight of the air.

It is not missing from its climate. Argon absorbs nothing in the
infrared. It acts only by its weight, through the broadening of the
lines, its heat capacity and its scattering of light. From published
numbers (finding 6), its 0.0127 bar warms Earth by under about 0.1 K. It
cannot move the reference Earth from 285.07 K into the 286 to 290 K
window; that gap has another cause.

## Findings

### 1. Earth's argon: 9340 ppm, 0.0127 bar by weight, 99.6 % radiogenic

- **By volume**: 9340 ppm of the dry air (NASA Earth fact sheet, read;
  mean molecular weight 28.97). The CIPM-2007 air density formula
  (Picard et al. 2008, abstract) adopts a remeasured argon fraction; its
  value was not read.
- **By mass**: `0.00934 × 39.95 / 28.97` = 1.288 %, argon's weight
  39.95 ± 0.16 the CIAAW abridged value (read). The dry air's mass is
  5.1352e18 kg (Trenberth & Smith 2005, already the source of *Earth's
  N₂ target*), so 6.61e16 kg and 1.656e18 mol of argon. On a 6371 km
  sphere at 9.80665 m/s² it weighs 0.0127 bar (derived).
- **Isotopes**: ⁴⁰Ar/³⁶Ar 298.6 (Lee et al. 2006, as Avice & Marty
  2020, p. 24, quote it; its uncertainty not read) and ³⁸Ar/³⁶Ar 0.188
  (Marty 2012, p. 9). ⁴⁰Ar is 99.60 % of the argon, 1.649e18 mol (Marty
  2012, p. 15: 1.6e18 mol, after Ozima & Podosek 2002); ³⁶Ar 5.5e15 mol.
- **Radiogenic share**: all the ⁴⁰Ar, so 99.6 %. The rest, ³⁶Ar and
  ³⁸Ar, is primordial (finding 3).

### 2. Radiogenic production and the share degassed

**⁴⁰K's decay.** Schaen et al. 2020 (Table 1, read) tabulate the decay
constants used in geochronology, in 1e-10 per year:

| Evaluation | λ to ⁴⁰Ar (EC + β⁺) | λ to ⁴⁰Ca (β⁻) | λ total | Half-life (derived) | Share to ⁴⁰Ar (derived) |
| --- | --- | --- | --- | --- | --- |
| Steiger & Jäger 1977 | 0.581 | 4.962 | 5.543 | 1.2505 Gyr | 10.48 % |
| Min et al. 2000 | 0.580 ± 0.007 | 4.884 ± 0.049 | 5.463 ± 0.107 | 1.2688 Gyr | 10.62 % |
| Renne et al. 2011 | 0.5757 ± 0.016 (as printed) | 4.9548 ± 0.0134 | 5.531 ± 0.0135 | 1.2532 Gyr | 10.41 % |

The DDEP evaluation of 2025 (Mougeot, read) is the newest: half-life
1.2522(27) Gyr; branches β⁻ 89.56(7) %, EC to ⁴⁰Ar's 1461 keV level
10.34(7) %, EC to its ground state 0.098(25) %, β⁺ 0.00103(13) %. The
share to ⁴⁰Ar is their sum, 10.439 %. It lists the earlier evaluations
(ENSDF 2017, 1.2480(30) Gyr; DDEP 2009, 1.2504(30); DDEP 1998,
1.265(13)) and says Kossert et al. 2022 solved the inconsistency of the
ground-state branch. ⁴⁰K is 0.011668(8) % of potassium's atoms
(Naumenko et al. 2013, as the poster quotes it); with potassium's
39.0983(1) g/mol (CIAAW, read) that is 2.9843e-3 mol of ⁴⁰K per kg of
potassium.

The code's `HALF_LIFE_K40` (`science::heat`) is 1.277 Gyr, from Dye
2012's λ of 17.200e-18 per s; its comment says the "commonly quoted
1.248 Gyr is not in a source read". It is 2 % longer than every
evaluation above (contradiction 1).

**Earth's potassium.** The heat's `POTASSIUM_ABUNDANCE` is 280 ppm
(Arevalo, McDonough & Luong 2009; 280 ± 60 ppm at 1σ as Marty 2012,
p. 15, quotes it). Other estimates:

| Estimate | K of the silicate Earth | Reach |
| --- | --- | --- |
| Arevalo et al. 2009 | 280 ± 60 ppm (1σ) | as quoted by Marty 2012 |
| Lyubetskaya & Korenaga 2007 | 190 ± 76 ppm | as quoted by Wang et al. 2018, p. 4 |
| McDonough & Arevalo 2008 | 240 ± 48 ppm | same |
| Wang, Lineweaver & Ireland 2018, three models combined | 237 ± 25 ppm (bulk Earth 227 ± 30) | Table 1, read |
| Jochum et al. 1983, K/U about 12 000 | 250 ppm | as quoted by Marty 2012 |
| Albarède 1998 | off by up to a factor of two | same |
| Farcy, Arevalo & McDonough 2020 | MORB K/U 13 900 ± 200 | abstract |

The spread, 190 to 280 ppm, is as large as anything else in the law.

**⁴⁰Ar made.** The heat's convention (`science::heat::radiogenic`)
holds Earth's present isotopes, scaled by a body's radiogenic abundance
`a` and carried back to its formation: a body of age `t` held at its
formation the ⁴⁰K Earth held at its own. The ⁴⁰Ar it has made is then

```text
n40(t) = b · a · c_K · (x40 / m_K) · M · exp(λ t_E) · (1 − exp(−λ t))
```

with `b` = 0.10439, `c_K` = 280e-6, `x40 / m_K` = 2.9843e-3 mol/kg,
`λ = ln 2 / 1.2522 Gyr` = 0.55354 per Gyr, `t_E` = 4.5673 Gyr (the
heat's `EARTH_AGE`) and `M` the silicate mass. On Earth (`M` =
4.03e24 kg, `a` = 1, `t = t_E`): ⁴⁰K today 3.3675e18 mol, `exp(λ t_E)`
= 12.530, ⁴⁰Ar made 4.053e18 mol, 1.006e-6 mol per kg of silicate
(derived). Marty 2012 (p. 15) gives 3.9 ± 0.9e18 mol over 4.5 Gyr from
280 ± 60 ppm. With the code's 1.277 Gyr it would be 3.842e18 mol.

**The share in the air.** Marty 2012 (p. 15): 1.6e18 of the 3.9e18 mol
are in the air, at most 3.5e17 mol in the continents (Arevalo et al.
2009), so "~50 % of radiogenic ⁴⁰Ar is trapped at depth" (Allègre et
al. 1996, whose abstract says about half is retained in the solid
Earth). The share in the air is 1.6 / 3.9 = **0.41** (Source: Marty
2012), and 1.649 / 4.053 = 0.407 with the law's own production.

**Does argon follow the existing outgassing?** No, for two reasons
found in the sources:

- **Timing.** The outgassing's shares (`MOBILE_SHARE` 0.95,
  `LID_SHARE` 0.2) are the share of the inventory a regime brings up
  over its life; most of a primordial volatile comes out early. ⁴⁰Ar is
  made over the whole life and can only come out through the melting of
  the later Gyr. Venus holds more CO₂ and N₂ than Earth but a quarter of
  its ⁴⁰Ar: Sasaki & Tajika 1995 (abstract) find the long-term degassing
  of Venus and Mars 1/4 and 1/20 of Earth's from their ⁴⁰Ar, against an
  early degassing of Mars a third of Earth's from its ¹²⁹Xe.
- **The published law is different.** The degassing models write the
  air's ⁴⁰Ar as the mantle's ⁴⁰Ar times the share of the mantle melted
  per unit time (O'Rourke & Korenaga 2015, as Krissansen-Totton et al.
  2021, Appendix A.3, write it, with λ_Ar 0.0581 and λ_Ca 0.4862 per
  Gyr as printed: Steiger & Jäger's λ_Ca is 0.4962, contradiction 9);
  on Mars, Lichtenegger et al. 2022 (eq. 32) take the crust's production
  rate and a degassed share of the melt of 0.3 to 1.0 (Leblanc et al.
  2012, Slipski & Jakosky 2016, as quoted). The model has no melting
  history to integrate.

What the model can use instead is the ratio it already applies to a lid
(`volcanism.rs` scales the volcanism's intensity by `LID_SHARE /
MOBILE_SHARE`): plates and heat pipe 0.41; stagnant and episodic lids
`0.41 × 0.2 / 0.95` = 0.0863. One value is sourced (0.41), the ratio is
the outgassing's own; no new number. The episodic lid takes the lid's
share where its CO₂ takes the plates': Venus's CO₂ came out early, its
⁴⁰Ar through the lid of its later Gyr, and with the plates' share Venus
would hold 3.4 times its ⁴⁰Ar (finding 5).

What the law shares with the code, so one path holds each value: the
potassium, the radiogenic abundance draw (`radiogenic_abundance`,
which scales U, Th and K together; since #1092, U and Th only, see the
note below), the silicate mass the heat reads
(`interior.mantle_mass`), the age, the half-life (`HALF_LIFE_K40`), the
weight (`column_pressure`), the ocean's share (`released_under_ocean`)
and the shoreline (`shoreline_kept`). Argon is not recycled by
subduction (`*_RECYCLED_UNDER_PLATES` are for what the crust binds;
0.41 is already the share left in the air). Argon condenses only as
the frost of a body colder than its triple point, 83.806 K (study 29b,
[29b-argon-frost](29b-argon-frost)), and no photochemistry touches it.

> Note of 2026-12-09 (issue #1092, [study
> 76](76-potassium-in-the-radiogenic-draw)): the radiogenic abundance
> no longer scales potassium. K-40, and so the ⁴⁰Ar made, stays at
> Earth's per kilogram of silicate whatever the draw: `a` leaves the
> law above and from the implementation outline
> (`radiogenic_argon(silicate, age)`), and the argon's node no longer
> cites the abundance.

### 3. Primordial argon: left out of the first step

- **Its share.** ³⁶Ar and ³⁸Ar are 0.4 % of Earth's argon, 0.05 % of
  Mars's (⁴⁰Ar/³⁶Ar about 1900), 0.6 % of Titan's (³⁶Ar 2.1e-7 against
  ⁴⁰Ar 3.39e-5, Niemann et al. 2010); only Venus holds as much of them
  as of ⁴⁰Ar (⁴⁰Ar/³⁶Ar 1.11 ± 0.02, Avice et al. 2022), and its whole
  argon is 6 mbar of 92 bar.
- **Venus cannot be predicted.** Its ³⁶Ar per kg of planet is about 70
  times Earth's (3.3e17 mol over 4.87e24 kg against 5.5e15 mol over
  5.97e24 kg, derived). Avice et al. 2022 review the hypotheses (an
  early solar-wind implantation, comets); none is a rule of the
  composition the model draws. The rock's ³⁶Ar of carbonaceous
  chondrites, 3.47e-11 mol/g (Marty 2012, Table 1; CI (3.47 ± 0.28)e-8
  mol/kg after Pepin 1991, as Erkaev et al. 2020 quote Glein 2015), is
  36 times Earth's air per gram (9.58e-13 mol/g, Marty 2012, Table 1).
- **Ice argon.** Comet 67P: Ar/H₂O 5.8 ± 2.2e-6 by number, ³⁶Ar/N₂ 5.5
  ± 1.5e-3, N₂/H₂O 8.9 ± 2.4e-4 (Rubin et al. 2018, Table 2, bulk,
  read); Balsiger et al. 2015 (read) found ³⁶Ar/N₂ 9.1 ± 0.3e-3, the two
  "closely correlated owing to their similar volatility", ³⁶Ar/³⁸Ar 5.4
  ± 1.4, and ³⁶Ar/H₂O (0.1 to 2.3)e-5. That is 1.29e-5 kg of argon per kg
  of ice (derived, `5.8e-6 × 39.95 / 18.015`), 0.0092 of the model's N₂
  ice (1.4e-3) by mass.
- **The gate.** Argon and N₂ leave the same ices together: Mousis et
  al. 2009 (§ 3.1) have planetesimals warmed to about 50 K lose CO, Ar
  and N₂; Rubin et al. 2018, after Kouchi & Yamamoto 1995's
  experiments, write that "the same behavior can be observed for argon
  and N₂ in mixtures of H₂O and CO₂". Argon joins study 28's gate as it
  stands, the same disc profile and the same 30 K. Scherf et al. 2020
  (§ 3) write that argon is trapped at colder temperatures than N₂; the
  comet's correlated N₂ and argon disagree (contradiction 3).
- **Titan's check.** Its ³⁶Ar/¹⁴N, 1.1e-7 (derived from Niemann et al.
  2010's ³⁶Ar and its N₂), is four orders of magnitude under 67P's
  2.75e-3 per nitrogen atom: Titan's ice held neither, as the gate
  wants. Its ³⁶Ar came from its rock (Glein 2015's `ε` of 0.8 to 4.8 %,
  through Erkaev et al. 2020).
- **Why later.** Climatically nothing (0.05 mbar on Earth, under 3 mbar
  on Venus); Venus's cannot be predicted; and the ice argon of a cold
  body needs argon's frost (finding 4b).

### 4. Escape: the model's laws carry argon

- **Jeans escape**: none for a gas this heavy.
- **Mars**: argon is lost by sputtering, which favours ³⁶Ar. Curiosity:
  ³⁶Ar/³⁸Ar 4.2 ± 0.1, at least 50 % and perhaps 85 to 95 % lost
  (Atreya et al. 2013, abstract); MAVEN: "66% of the atmospheric argon
  has been lost to space" (Jakosky et al. 2017, abstract); more than 85
  % of the outgassed ³⁶Ar sputtered (Hutchins & Jakosky 1996,
  abstract); the pick-up ion sputtering modelled by Lichtenegger et al.
  2022 (read).
- **The model**: the shoreline takes the same share of every gas; the
  non-thermal loss of the moons (#658) weighs a gas by `m v_esc² / 2`,
  which counts argon's mass. No new law is needed.
- **The departure**: the reference Mars keeps about 0.5 % of its air
  through the shoreline (`(2 × 0.4306 / 0.3578)^6` ≈ 194, derived),
  where its argon lost 66 to 95 %, and its ⁴⁰Ar came out after most of
  the early escape. The law leaves Mars 0.02 of its ⁴⁰Ar; MAVEN's loss
  alone would leave 1.3 times it (`0.0863 × 4.885e17 × 0.34` = 1.43e16
  mol against 1.11e16).

### 4b. Cold bodies: radiogenic argon needs a frost curve too

A body under argon's triple point holds its argon as frost when the
frost's vapour pressure is under the argon's weight. A Triton-sized
body (0.0036 M⊕, half to 0.7 of it silicate) makes 1e15 mol or so of
⁴⁰Ar into its air, 1.3 to 1.8 Pa, of the order of its N₂ air (Triton's
14 µbar), where no argon was ever detected on Triton (derived).
Without a frost curve the law would put argon in the air of every cold
body.

The first version of this study found no curve and wrote that Lisse et
al. 2021's reprint of Fray & Schmitt's Table 2 had no argon; it has
(`Ar-1`). The user asked for a full study of the frost before any code:
it is study 29b, [29b-argon-frost](29b-argon-frost). In short: Xiao et
al. 2025's sublimation pressure (26 to 83.806 K) with Fray & Schmitt's
as the check, argon at activity 1 over its frost on `condense`'s path,
and 1.5 to 2.8 % of argon in the air of Triton, Pluto and the
Triton-like body, under every observed limit.

### 5. Checks on the reference bodies

By hand, with the law of finding 2 on the reference bodies' inputs at
4.5673 Gyr (silicate `(1 − f)(1 − w)(1 − cmf) M` as `air.rs` builds
it; the ocean's and the shoreline's shares from their laws, at the
Sun's present light, the bodies without a dynamo):

| Body | Silicate (kg) | ⁴⁰Ar made (mol) | Share, then ocean and shoreline | ⁴⁰Ar in the air (mol) | Measured (mol) | Model / measured |
| --- | --- | --- | --- | --- | --- | --- |
| Earth | 4.031e24 | 4.053e18 | 0.41 | 1.662e18 | 1.649e18 | 1.01 |
| Venus | 3.358e24 | 3.378e18 | 0.0863, shoreline about 0.96 | 2.8e17 | 4.03 ± 1.35e17 | 0.69 |
| Mars | 4.857e23 | 4.885e17 | 0.0863, shoreline about 0.005 | 2e14 | 1.11e16 | 0.02 |
| Titan | 5.912e22 | 5.947e16 | 0.0863, ocean 0.991, shoreline 0.9964 | 5.07e15 | 1.121e16 | 0.45 |

The measured column:

- **Venus**: (1.61 ± 0.54)e16 kg of ⁴⁰Ar (Kaula 1999, as Warren & Kite
  2023 quote it), 4.03e17 mol. Avice et al. 2022 (Table 1): ⁴⁰Ar 31
  (+20/−10) ppm, ³⁶Ar 30 (+20/−10) ppm, ⁴⁰Ar/³⁶Ar 1.11 ± 0.02, ³⁸Ar/³⁶Ar
  0.183 ± 0.003 (Istomin et al. 1983) or 0.18 ± 0.02; over the fact
  sheet's 4.8e20 kg of air at 43.45 g/mol, 3.4 (2.3 to 5.6)e17 mol. The
  fact sheet's 70 ppm of argon weighs 6.0 mbar. The share the model
  would need, 0.12, is half of the "as little as 24%" of O'Rourke &
  Korenaga 2015 "assuming an Earth-like K abundance" (as Warren & Kite
  quote it); their potassium and mantle were not read (contradiction 5).
- **Mars**: 2.5e16 kg of air at 43.49 g/mol (fact sheet), 1.93 % ⁴⁰Ar,
  ⁴⁰Ar/³⁶Ar 1.9 ± 0.3e3 (Mahaffy et al. 2013, abstract): 1.11e16 mol,
  0.11 mbar. The fact sheet gives 1.94 % argon.
- **Titan**: ⁴⁰Ar 3.39 ± 0.12e-5 of the air (Niemann et al. 2010, eq.
  10; 3.35 ± 0.25e-5 from the noble-gas cell, eq. 9), ³⁶Ar 2.1 ± 0.8e-7
  (eq. 7), ³⁸Ar/³⁶Ar about 0.2 (qualitative); over 9.04e18 kg of air
  (1.467 bar over Titan's gravity and area) at 27.34 g/mol, 1.121e16
  mol, 0.07 mbar. Niemann et al. (§ 4.5) add that a rock like Earth's,
  as degassed, would have given about 0.05 % of the air (Owen 1982):
  Titan degassed less than Earth, which the lid's share expresses.

**Tolerances for the tests.** Earth within 10 % of 0.0127 bar (the
share is Earth's, so the test checks the chain, as the N₂ test does);
Venus within a factor of 2 of 4.03e17 mol (Kaula's ±34 % and the
potassium's spread); Titan within a factor of 3 of 1.121e16 mol (its
rock's potassium is not Earth's); Mars a documented departure, under
its 1.11e16 mol.

### 6. Argon in the climate column

- **Weight.** `PartialPressures` gains `ar`; `total()` and the surface
  pressure include it. Earth: 0.0127 bar, 1.29 % of the air by weight,
  0.93 % by volume. The column took the partials, weights, as shares of
  the moles (an existing convention, listed as a departure). Since issue
  #749 (2026-11-27) the climate keeps its air in weights and converts it
  to partial pressures at each law it calls
  (`Weights::partial_pressures`), so the column reads argon at its
  0.93 % of the moles.
- **Broadening of CO₂'s lines.** Band-averaged, argon broadens 0.78 as
  much as N₂ in the 15 µm band (Reichle 1969, § 6.7 and 7.6.2, read)
  and in the 4.3 µm band (Burch et al. 1962, as Reichle tabulates it);
  O₂ 0.85 and 0.81. A single line at low pressure gave 1.10 (McCubbin &
  Mooney 1968, as quoted, unexplained).
- **Broadening of water's lines.** 22 lines of the ν₂ band broadened by
  argon at 297.6 K (Claveau & Valentin 2009, Table 3, soft-collision
  `γ₀`) are 0.29 to 0.51 of the same lines' HITRAN air widths, 0.37 on
  average, median 0.37 (derived; the widths read from HITRAN's
  line-by-line service on 2026-11-25).
- **Can the column use an N₂-equivalent pressure?** In principle,
  `p − (1 − β) p_Ar` with `β` 0.78 for CO₂ and 0.37 for water, but the
  k-table is read at the level's pressure, which the widths and the
  column's mass share. Counting argon as air overstates the foreign
  broadening by 0.2 % (CO₂) and 0.6 % (water) on Earth (derived from
  0.93 % of the moles). Recommended: count it as air, a departure.
- **Heat capacity.** NIST's Shomate fit for argon (Chase 1998, read):
  A = 20.786 J/(mol·K), the other terms under 1e-6 of it from 298 to
  6000 K; that is `5/2 R` (`R` = 8.314 J/(mol·K)), against N₂'s 29.12.
  The dry slope `d ln T / d ln p = R / c_p` is 2/5 for pure argon.
  Earth's air: 29.18 to 29.09 J/(mol·K) with argon, the slope 0.3 %
  steeper (derived from the NIST values at the volume shares).
- **Rayleigh.** `rayleigh.rs` already has `Gas::Ar` with Peck & Fisher
  1964's refractive index (abstract), a King factor of 1 (He et al.
  2021, § 2.3) and 39.95 g/mol (CIAAW), checked: its σ(550) is 0.861 of
  N₂'s. The column's sum leaves it out. Bucholtz's 0.0972 at 550 nm is
  for an air with its argon; without it, Earth scatters about 0.8 % less
  (derived).
- **Earth at 280 ppm, from published numbers only.** Doubling N₂, about
  +0.78 bar, warms the late Archean Earth 4.4 °C in Goldblatt et al.
  2009's clear-sky model, 7 °C in Charnay et al. 2013's GCM, 3 to 7 K in
  Wolf & Toon 2014 (all already in the article, *Thick nitrogen*). By
  proportion, argon's 0.0127 bar is +0.07 to +0.11 K at N₂'s efficiency
  (derived), less at its own. The heat capacity and the scattering act
  in opposite directions at the 0.1 K level; no source sizes them for
  argon. The effect is under about 0.1 K, against the 0.93 K between
  285.07 K and the window.

### 7. Contract: argon enters the timeline's air

`timeline::planet::Gas` is `#[non_exhaustive]`, kebab-case, and
`Atmosphere.surface_pressure` is the sum of the partials. Argon enters
it as `Ar` (`"ar"`): otherwise either the surface pressure stops being
the sum of the partials, or the 0.0127 bar of Earth disappears from the
air the map reads. No crate outside `system` reads the air today, so the
change is additive; the engine version invalidates the stored
timelines. mapgen2 and mapgen3 are to be asked before the change.

## Summary

| Item | Value or law | Tag | Source, reach |
| --- | --- | --- | --- |
| Earth's argon by volume | 9340 ppm | `Source:` | NASA Earth fact sheet (read) |
| Earth's argon by weight | 0.0127 bar (6.61e16 kg) | `Source:` + `Definition:` (conversion) | fact sheet, Trenberth & Smith 2005, CIAAW |
| Air's ⁴⁰Ar/³⁶Ar, ³⁸Ar/³⁶Ar | 298.6, 0.188 | `Source:` | Lee et al. 2006 as quoted; Marty 2012 (read) |
| `HALF_LIFE_K40` | 1.2522 Gyr (now 1.277) | `Source:` | DDEP 2025, Mougeot (read) |
| `ARGON_BRANCH` | 0.10439 | `Source:` (sum of the branches) | DDEP 2025 (read) |
| ⁴⁰K per kg of potassium | 2.9843e-3 mol | `Source:` + `Definition:` | Naumenko et al. 2013 via DDEP; CIAAW 39.0983 |
| Potassium of the silicate Earth | 280 ppm (unchanged, shared with the heat) | `Source:` | Arevalo et al. 2009 as quoted |
| ⁴⁰Ar made | `b a c_K (x40/m_K) M e^{λ t_E} (1 − e^{−λ t})` | `Definition:` | the decay law in the heat's convention |
| `ARGON_DEGASSED_UNDER_PLATES` | 0.41 (plates, heat pipe) | `Source:` | Marty 2012, p. 15 (read) |
| Argon's share under a lid | 0.41 × `LID_SHARE` / `MOBILE_SHARE` = 0.0863 (stagnant and episodic) | `Definition:` (the outgassing's ratio) | `volcanism.rs`'s precedent |
| Ocean, shoreline, weight | `released_under_ocean`, `shoreline_kept`, `column_pressure` | existing | the article's *Outgassing* |
| Argon's triple point | 83.806 K, 68 891 Pa | `Source:` | Tegeler et al. 1999 via Xiao et al. 2025 and CoolProp (study 29b) |
| Ice argon (phase 2) | 1.29e-5 kg per kg of ice, gated at 30 K | `Source:` | Rubin et al. 2018 (read), study 28's gate |
| Argon's heat capacity | 20.786 J/(mol·K) | `Source:` | Chase 1998 via NIST (read) |
| Argon's broadening | counted as air (measured 0.78 of N₂ for CO₂, 0.37 of air for water) | departure | Reichle 1969 (read), Claveau & Valentin 2009 (read) with HITRAN |
| Argon's Rayleigh scattering | `rayleigh.rs` as it is | `Source:` | Peck & Fisher 1964, He et al. 2021 |
| Argon's molar mass | 39.95 g/mol | `Source:` | CIAAW 2024 (read) |
| Venus test | ⁴⁰Ar within ×2 of 4.03e17 mol | `Source:` | Kaula 1999 via Warren & Kite 2023 (read) |
| Titan test | ⁴⁰Ar within ×3 of 1.121e16 mol | `Source:` | Niemann et al. 2010 (read) |
| Mars test | under 1.11e16 mol (departure) | `Source:` | Mahaffy et al. 2013 (abstract), fact sheet |
| Earth test | 0.0127 bar within 10 % | `Source:` | as above |

## New calibrations

None, if the recommended options are taken: the plates' share is
sourced (Marty 2012) and the lids' share is the outgassing's own ratio.
The alternatives that would add one:

1. **An episodic-lid share fitted on Venus**, 0.12 (Kaula's 4.03e17 mol
   over the law's 3.378e18): rejected in favour of the lid's ratio,
   which lands inside Kaula's 1σ.
2. **A stagnant-lid share fitted on Titan or Mars**: Titan would want
   0.19, Mars 0.023 before escape; they disagree with each other, and
   both depend on unread potassium (Titan) or on escape (Mars).

The law inherits the calibrations it multiplies: `LID_SHARE` and
`MOBILE_SHARE` (their ratio), `SEAFLOOR_HALF_PRESSURE` and
`SEAFLOOR_STEEPNESS`, the shoreline's constants.

## Contradictions found

1. **`HALF_LIFE_K40` = 1.277 Gyr** (`crates/science/src/heat.rs`, Dye
   2012's λ) is longer than the DDEP 2025 value (1.2522 Gyr) and every
   evaluation in Schaen et al. 2020's table (1.2505 to 1.2688 Gyr). Its
   comment says 1.248 Gyr "is not in a source read": ENSDF 2017's
   1.2480(30) is, now, through the DDEP poster. The argon law and the
   heat must read one value.
2. **The issue's premise**, "argon is the missing gas" for Earth's 286
   to 290 K window: argon is missing from the weight (0.0127 bar), not
   from the climate (under about 0.1 K, finding 6).
3. **Scherf et al. 2020, § 3**, say argon is trapped in ice at colder
   temperatures than N₂ (the article quotes it under *Titan's
   nitrogen*). Balsiger et al. 2015 and Rubin et al. 2018 find 67P's
   argon and N₂ correlated "owing to their similar volatility", and
   Mousis et al. 2009 release them together; argon joins the 30 K gate.
4. **Potassium**: the heat's 280 ppm is the top of the estimates; Wang
   et al. 2018's concordance is 237 ± 25 ppm. At 237 ppm the plates'
   share in the air would be 0.48.
5. **Venus's degassed share**: O'Rourke & Korenaga 2015 get "as little
   as 24%" with an Earth-like potassium; the law needs 0.12 for Kaula's
   ⁴⁰Ar. Their potassium and mantle mass were not read.
6. **Schaen et al. 2020's Table 1** prints Renne et al. 2011's λ to
   ⁴⁰Ar as 0.5757 ± 0.016, an uncertainty ten times the others'; likely
   0.0016, not checked against Renne et al.
7. **The shoreline and Mars's argon** (finding 4): the law leaves 0.02
   of the measured ⁴⁰Ar.
8. **Legacy** had no argon
   (`legacy-final:crates/mapgen/src/planet/climate.rs:427`); nothing to
   port.
9. **Krissansen-Totton et al. 2021, Appendix A.3**, print λ_Ca = 0.4862
   per Gyr beside Steiger & Jäger's λ_Ar = 0.0581; Steiger & Jäger's
   λ_Ca is 0.4962 (Schaen et al. 2020, Table 1). A misprint or a
   different source; it does not reach the model, which takes the DDEP
   evaluation.

## Decisions (user, 2026-11-25)

All the recommendations below were accepted: the lids' share 0.0863,
`HALF_LIFE_K40` corrected to 1.2522 Gyr in the argon's branch,
potassium 280 ppm, broadening counted as air (a departure), Mars as a
departure, primordial and ice argon left for later. On the cold bodies
the user asked for a full study of argon's frost before any code:
study 29b.

## Implementation outline

**`science`**

- `science::heat`: `HALF_LIFE_K40` to 1.2522 Gyr (`Source:` DDEP
  2025); expose the present ⁴⁰K of a silicate mass, so the argon reads
  the heat's potassium (`POTASSIUM_ABUNDANCE`), its convention and its
  half-life.
- `science::argon` (or `outgassing`): `ARGON_BRANCH` 0.10439, `K40_PER_KG_POTASSIUM`
  2.9843e-3 mol/kg, `ARGON_DEGASSED_UNDER_PLATES` 0.41;
  `radiogenic_argon(silicate, abundance, age) -> mol` (or kg);
  `argon_degassed_share(mobile: bool) -> Fraction` as the ratio.
- `AR_MOLAR_MASS` moves out of `rayleigh.rs` to where the molar masses
  live.
- `radiation`: `PartialPressures.ar`, in `total()`; `DryAir` gains
  argon's 20.786 J/(mol·K); `Level::molar_mass_kg` counts it; the
  column's Rayleigh sum adds `Gas::Ar`; the broadening counts it as air
  (no new code beyond the total).

**`system`**

- `planet/air.rs`, step `outgassed`: argon's mass from
  `radiogenic_argon(interior.mantle_mass, radiogenic_abundance, age)`
  times the regime's share, through `released_under_ocean`, the same
  `shoreline_kept` as the other gases; untouched by the photolysis,
  the cold trap and the photochemistry; recorded with a new code in
  `AIR_GASES` and `CLIMATE_AIR_GASES`.
- The frost: `science::volatiles::argon_saturation_pressure` and a third
  condensing gas in `science::surface::condense` (study 29b).

**`timeline`**: `Gas::Ar` (`"ar"`). The engine version was meant to
be bumped here; at implementation (#694) it stayed, since the chain is
not wired to the stored outputs yet (#659) and the goldens did not
move.

**Tests** (expected values from the sources above):

| Tier | Test | Expected |
| --- | --- | --- |
| 1 | the ⁴⁰K half-life and branch | 1.2522 Gyr; 0.10439 = sum of the DDEP branches |
| 1 | Earth's ⁴⁰Ar made | 3.9 ± 0.9e18 mol (Marty 2012); 4.053e18 within 0.5 % (derivation from DDEP, Arevalo, Naumenko) |
| 1 | Earth's argon by weight from the law at Earth's g and R | 0.0127 bar within 10 % |
| 1 | the lid's share | 0.41 × 0.2 / 0.95 |
| 1 | pure argon's dry slope | `R / c_p` = 0.400 within 1e-3 (NIST, `5/2 R`) |
| 1 | Earth's dry air's molar heat capacity | 29.09 J/(mol·K) within 0.1 % (NIST at the fact sheet's shares) |
| 1 | the column's Rayleigh depth of Earth's dry air with its argon | Bucholtz's 0.0972 within 0.6 % (the tolerance of the existing `earths_air_is_bucholtzs`, kept at implementation) |
| 2 | reference Earth's argon | 0.0127 bar within 10 % |
| 2 | reference Venus's argon | 4.03e17 mol within a factor of 2 |
| 2 | reference Titan's argon | 1.121e16 mol within a factor of 3 |
| 2 | reference Mars's argon | under 1.11e16 mol (departure) |
| 2 | reference Earth's climate | moves by under 0.2 K (published estimate under 0.1 K) |

## Open questions, with recommendations

1. **The lids' share**: the outgassing's ratio (0.0863 for stagnant and
   episodic lids, no new number) or a share fitted on Venus (0.12)?
   Recommended: the ratio; Venus lands at 0.69, inside Kaula's 1σ.
2. **Cold bodies**: answered by study 29b (argon's frost, Xiao et al.
   2025); its open question is the activity of argon over N₂ ice
   (recommended 1).
3. **Primordial and ice argon**: recommended for a later step, with the
   frost curve; climatically nothing, and Venus's cannot be predicted.
4. **`HALF_LIFE_K40`**: recommended in the same branch, since the argon
   reads it. Potassium's present heat on Earth does not move (the
   abundance is today's); carried back to a body's formation it grows by
   up to 5 % (`exp(λ t_E)` 12.53 against 11.93), and a younger body
   holds slightly more ⁴⁰K.
5. **Potassium 280 or 237 ppm**: recommended to keep 280 (the heat's
   calibration rests on it, and Marty's share is computed with it); the
   share and the potassium move together.
6. **Broadening**: recommended to count argon as air, a documented
   departure (0.2 to 0.6 % of the foreign broadening on Earth).
7. **Mars**: recommended to keep argon on the shoreline's one path and
   test Mars as a departure; a time-resolved escape is a separate issue.
8. **Contract**: recommended `Gas::Ar` in the timeline, after mapgen2
   and mapgen3 agree.

## Searched and not found

- A degassed share of ⁴⁰Ar per tectonic regime: the sources integrate
  a melting history (O'Rourke & Korenaga 2015; Kaula 1999; Lichtenegger
  et al. 2022), which the model lacks.
- Venus's and Mars's K/U as measured (Venera, Vega, Mars Odyssey's GRS):
  not read; the law takes Earth's potassium for every body.
- Argon's sublimation curve under its triple point: found in study
  29b.
- Argon's foreign continuum of water: MT_CKD's foreign continuum is for
  air; no measurement for argon was looked up beyond the line widths.
- A published effect of argon on Earth's surface temperature: none; the
  estimate is a proportion of the doubled-N₂ results.

## Sources

- Albarède 1998, potassium off by up to a factor of two (as Marty 2012
  quotes it).
- Allègre, C. J., Hofmann, A. W. & O'Nions, K. 1996, GRL 23, 3555,
  doi:10.1029/96GL03373 (abstract).
- Arevalo, R., McDonough, W. F. & Luong, M. 2009, EPSL 278, 361 (as
  Marty 2012 quotes it).
- Atreya, S. K. et al. 2013, GRL 40, 5605, doi:10.1002/2013GL057763
  (abstract).
- Avice, G. & Marty, B. 2020, Space Sci. Rev. 216, 36,
  doi:10.1007/s11214-020-00655-0, arXiv:2003.11431 (read).
- Avice, G. et al. 2022, Space Sci. Rev. 218, 60,
  doi:10.1007/s11214-022-00929-9, arXiv:2210.03176 (Table 1 read).
- Balsiger, H. et al. 2015, Sci. Adv. 1, e1500377,
  doi:10.1126/sciadv.1500377 (read, PMC4643765).
- Bucholtz, A. 1995, Appl. Opt. 34, 2765 (as the radiative transfer
  article reads it).
- Burch, D. E., Singleton, E. B., France, W. L. & Williams, D. 1962,
  Appl. Opt. 1, 359, doi:10.1364/AO.1.000359 (as Reichle 1969 tabulates
  it).
- Charnay, B. et al. 2013, doi:10.1002/jgrd.50808 (as the article
  quotes it).
- Chase, M. W. 1998, NIST-JANAF Thermochemical Tables, through the NIST
  WebBook's argon page (read).
- Chen, H. H., Aziz, R. A. & Lim, C. C. 1971, Can. J. Phys. 49, 1569,
  doi:10.1139/p71-183 (record).
- CIAAW, abridged standard atomic weights 2024 and the potassium page
  (read): argon 39.95 ± 0.16, potassium 39.0983(1).
- Claveau, C. & Valentin, A. 2009, Mol. Phys. 107, 1417,
  doi:10.1080/00268970902911404 (read, HAL hal-00513288).
- Drii & Rabinovich 1966; Gosman, McCarty et al. 1969: argon's vapour
  pressure and triple point through the NIST WebBook (read).
- Erkaev, N. V. et al. 2020, arXiv:2010.12342 (read).
- Farcy, B., Arevalo, R. & McDonough, W. F. 2020, JGR Solid Earth,
  doi:10.1029/2020JB020245 (abstract).
- Fray, N. & Schmitt, B. 2009, Planet. Space Sci. 57, 2053 (closed).
- Goldblatt, C. et al. 2009, doi:10.1038/ngeo692 (as the article
  quotes it).
- HITRAN line-by-line service, water lines of 1190-1420 cm⁻¹, read
  2026-11-25.
- Hutchins, K. S. & Jakosky, B. M. 1996, JGR 101, 14933,
  doi:10.1029/96JE00860 (abstract).
- Jakosky, B. M. et al. 2017, Science 355, 1408,
  doi:10.1126/science.aai7721 (abstract).
- Jochum et al. 1983 (as Marty 2012 quotes it).
- Kaula, W. M. 1999, Icarus 139, 32 (as Warren & Kite 2023 quote it).
- Kossert, K. et al. 2022, Appl. Radiat. Isot. 188, 110362 (as Mougeot
  2025 cites it).
- Krissansen-Totton, J., Fortney, J. J. & Nimmo, F. 2021, PSJ 2, 216,
  doi:10.3847/PSJ/ac2580 (read).
- Lee, J.-Y. et al. 2006, GCA 70, 4507, doi:10.1016/j.gca.2006.06.1563
  (as Avice & Marty 2020 quote it).
- Lichtenegger, H. I. M. et al. 2022, arXiv:2105.09789 (read).
- Mahaffy, P. R. et al. 2013, Science 341, 263,
  doi:10.1126/science.1237966 (abstract).
- Marty, B. 2012, EPSL 313-314, 56, doi:10.1016/j.epsl.2011.10.040,
  arXiv:1405.6336 (read).
- McCubbin, T. K. & Mooney, T. R. 1968, JQSRT 8, 1255 (as Reichle 1969
  quotes it).
- Min, K. et al. 2000; Renne, P. R. et al. 2011; Steiger, R. H. &
  Jäger, E. 1977 (as Schaen et al. 2020 tabulate them).
- Mougeot, X. 2025, DDEP evaluation of ⁴⁰K, ICRM 2025, HAL cea-05087440
  (read).
- Mousis, O. et al. 2009, ApJ 691, 1780, arXiv:0810.0308 (read for
  study 28).
- NASA NSSDC Earth, Venus and Mars fact sheets (read 2026-11-25).
- Naumenko, M. O. et al. 2013, GCA 122, 353 (as Mougeot 2025 quotes it).
- Niemann, H. B. et al. 2010, JGR 115, E12006, doi:10.1029/2010JE003659
  (read, NTRS 20110008599).
- O'Rourke, J. G. & Korenaga, J. 2015, Icarus 260, 128 (as Warren &
  Kite 2023 quote it).
- Owen 1982 (as Niemann et al. 2010 quote it).
- Ozima, M. & Podosek, F. A. 2002, Noble Gas Geochemistry (as Marty 2012
  quotes it).
- Peck, E. R. & Fisher, D. J. 1964, JOSA 54, 1362 (as the radiative
  transfer article reads it).
- Picard, A., Davis, R. S., Gläser, M. & Fujii, K. 2008, Metrologia 45,
  149, doi:10.1088/0026-1394/45/2/004 (abstract).
- Reichle, H. G. 1969, PhD thesis, University of Michigan, NASA
  contract NASr-54(03), NTRS 19690019487 (read).
- Rubin, M. et al. 2018, Sci. Adv. 4, eaar6297,
  doi:10.1126/sciadv.aar6297 (read, PMC6031375).
- Sasaki, S. & Tajika, E. 1995, AIP Conf. Proc., doi:10.1063/1.48741
  (abstract).
- Schaen, A. J. et al. 2020, GSA Bulletin 133, 461,
  doi:10.1130/B35560.1 (read, HAL hal-02903663).
- Scherf, M. et al. 2020, Space Sci. Rev. 216, 123, arXiv:2011.00973
  (read for study 28).
- Trenberth, K. E. & Smith, L. 2005, J. Climate 18, 864 (as the article
  reads it).
- Wang, H. S., Lineweaver, C. H. & Ireland, T. R. 2018, Icarus 299, 460,
  arXiv:1708.08718 (read).
- Warren, A. O. & Kite, E. S. 2023, PNAS 120, e2209751120,
  doi:10.1073/pnas.2209751120 (read, PMC10089166).
- Wolf, E. T. & Toon, O. B. 2014, doi:10.1089/ast.2013.1112 (as the
  article quotes it).
- Ziegler, Mullins et al. 1962, Georgia Institute of Technology report
  on argon's sublimation (record).
