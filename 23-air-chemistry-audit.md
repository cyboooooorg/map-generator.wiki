# Study: the air's photochemistry, audit for planet PR 2d-1

> Written 2026-11-23 for planet model PR 2d-1, "the air" (design
> `docs/superpowers/specs/2026-11-23-planet-model-pr2d-design.md`, deferred
> list [#659](https://github.com/cyboooooorg/map-generator/issues/659),
> track #602). PR 2d-1 ports from `legacy-final`
> (`crates/mapgen/src/planet/atmosphere.rs`) the methane photolysis by
> Lyman α, the reducing air, the cold trap of CO₂ and NH₃ and the
> photochemistry (NH₃ to N₂, methane kept only in a cold air). The audit
> of the 2d scope found their numbers thin: a yield read from an
> abstract, a temperature without a source, a frost curve "from memory".
> This study settles each one before any code. The reader's article is
> `docs/science/planet-atmospheres.md` (sections *Methane photolysis*,
> *Reducing air*, *Cold trap*, *Photochemistry*).

## Purpose and method

Eight questions, from the plan's Task 1: the methane yield per Lyman α
photon fitted again on the rewrite's Lyman α history, the temperature
under which methane survives, the NH₃ triple point and frost curve, the
N₂ per NH₃ ratio, Earth's N₂ target, the Titan and Callisto test
fixtures, the Lyman α photon energy and methane molecule mass, and the
step count of the onset bisection. The project's rule applies: no value
from memory; a value no source sets is a labelled calibration with what
was searched.

What "reached" means here, per source:

- **Read, full text** (scan or PDF, text extracted with PDFKit): Yung,
  Allen & Pinto 1984 (the ADS scan, 42 pages); Blakley et al. 2024 (the
  arXiv author copy); Lisse et al. 2021, supplementary material (the
  NASA NTRS copy, Tables 1 and 2 and the water ice equation); Mosqueira
  2026 (arXiv, its Appendix A.4 and Table A1).
- **Read, abstract** (Crossref, NIST or the meeting's PDF): Atreya,
  Donahue & Kuhn 1978; Sohl et al. 2003; Iess et al. 2010; Kuskov &
  Kronrod 2006 (COSPAR abstract, their own text); Gao et al. 2023 (NIST
  publication page); Trenberth & Smith 2005 (Crossref record).
- **Data pages read**: NIST Chemistry WebBook, ammonia phase change data;
  NIST Atomic Spectra Database, H I lines 1215-1216.5 Å; NIST CODATA
  value of the Planck constant; JPL satellite physical parameters; NASA
  NSSDC planetary and Earth fact sheets.
- **Through a secondary source only**: Fray & Schmitt 2009, closed (the
  HAL record links an ISTEX copy behind an institutional login); its
  NH₃ fit is read as Lisse et al. 2021 reproduce it, and its NH₃ data
  range as Blakley et al. 2024 quote it. Kuskov & Kronrod 2005 (Icarus)
  and Sohl et al. 2003 full text: their water fractions are read as
  Mosqueira 2026 tabulates them.

Derived numbers (computed here from the sources' values) are marked
"derived" with their inputs.

## Findings

### 1. The methane yield per Lyman α photon

**What Yung et al. give.** Their abstract says Titan "might have lost
5.6 × 10⁴ … g cm⁻² … of CH₄ … over geologic time". The full text
(§ VI d, "Evolution", p. 500) says how: "If the loss rates given in
Table 5B were constant over the age of the solar system (4.5 billion
yr), we would estimate accumulated losses of 5.6 × 10⁴ … g cm⁻²". Table
5B (p. 499) gives the rate: destruction of CH₄, sum total 1.5 × 10¹⁰
cm⁻² s⁻¹, and "net loss of parent molecules from atmosphere: CH₄
1.5 × 10¹⁰", in "integrated reaction rates and fluxes (normalized to the
surface) … cm⁻² s⁻¹". So the 5.6e4 g cm⁻² is **today's rate held
constant**, not a history: legacy's reading ("4.5 Gyr at today's rate,
an assumption") is what the paper did. The fit is on the present rate,
1.5e10 cm⁻² s⁻¹, which the paper gives directly (legacy derived 1.48e10
from the abstract's 5.6e4 / 4.5 Gyr).

Their solar input (§ IV, p. 488, and Table 2A, p. 472): the flux below
2000 Å of Mount & Rottman 1981, "diurnally averaged values for
photodissociation appropriate for a plane parallel atmosphere at 30°
latitude … (For optically thick absorption, this is equivalent to global
averaging.)"; Table 2A uses an attenuation for the distance from the Sun
of 0.011 (9.53 AU) and a global averaging factor of 0.25, the same
`/ 4` as legacy's law. Their Lyman α at 1 AU is 5.6e11 photons cm⁻² s⁻¹
(overhead Sun, Mount & Rottman 1981), where Ribas et al.'s fit, which the
model uses, gives 3.9e11 today.

**The fit on the rewrite's history** (derived; a throwaway program
against `science::xuv::history(1 M☉, [Fe/H] 0, 4.6 Gyr)`, not committed):

| Quantity | Value |
| --- | --- |
| `scale` (ZAMS over present luminosity) | 0.708114 |
| Present Lyman α share of the present light, `ratio · scale` | 4.6903e-6 (legacy 4.7020e-6, −0.25 %) |
| Lyman α at 1 AU, `1361 W/m² × share / E_γ` | 3.907e11 photons cm⁻² s⁻¹ |
| At Saturn's 9.57 AU, over the sphere (`/ 9.57² / 4`), the distance the code uses | 1.066e9 photons cm⁻² s⁻¹ |
| Yield, `1.5e10 / 1.066e9` | **14.07** |
| At legacy's 9.58 AU (1.0642e9 photons cm⁻² s⁻¹) | 14.10 |
| Yield on legacy's 1.48e10 | 13.91 |
| At 4.57 Gyr (`SUN_AGE_GYR` of legacy) | 14.00 |
| At Yung's own distance (attenuation 0.011, 9.53 AU) | 13.96 |

The yield moves from 13.9 to **14.1, +1.4 %**: +1.35 % from reading
Table 5B's 1.5e10 instead of 1.48e10, −0.25 % from the rewrite's
history. The ZAMS anchor of #622 changes the Sun's present Lyman α by a
quarter of a percent, because the Lyman α share was calibrated so that
the model's Sun follows Ribas et al.'s fit at every age. The spread
between the readings of age and distance (13.96 to 14.10) is within the
two digits Yung et al. give the rate; the yield is kept as **14.1**, which
holds at 9.57 AU (14.07) and at 9.58 AU (14.10).

The alternative, fitting the 5.6e4 g cm⁻² over the whole history
(`integrated_between(0, 4.6 Gyr)` = 5.806e-5 Gyr, 2.69 times the present
share times the age), gives a yield of 5.06. It is rejected: the paper
computed the 5.6e4 from today's rates, so it says nothing about the
past.

**Is a yield above one physical?** Per Lyman α photon, yes, as a proxy.
Yung et al.'s Table 2A lists the photons available to destroy CH₄ at
Titan: Lyman α (5.6e11 at 1 AU) at most 2.2e9 cm⁻² s⁻¹ of direct
photolysis, but 1.1e13 photons at 1600-2000 Å absorbed by C₂H₂ and
1.2e14 at 2000-2300 Å absorbed by C₄H₂ (rates up to 8.0e9 and 1.6e11).
Table 5B's destruction of CH₄ splits into N(²D) + CH₄ 1.0e9, direct
photolysis (R5) 2.9e9, CH₄ + C₂ 3.0e9 and CH₄ + C₂H 5.1e9 (plus smaller
terms). § VI e (p. 501): "About 96 % of CH₄ dissociation (mostly by
photosensitized processes) leads to production of higher hydrocarbons";
§ II b (p. 470) names the photosensitised schemes, in which "C₂H₂ and C₄H₂ act as
catalysts for collecting the solar energy needed for breaking CH₄
apart". So about five methane molecules are destroyed for each one Lyman
α photolyses directly, by photons of longer wavelength; Lyman α stands
for them in the law. Each molecule still costs at least one photon, and
the photons at 1600-2300 Å outnumber the destruction a hundredfold.

**What the proxy costs** (a departure, not a contradiction of the law
the user chose on 2026-11-23): the destruction is scaled by Lyman α's
decay, `t^-0.72`, whereas the photons that do most of the work, at 1600
to 2300 Å, come from the photosphere and fade much less with age.
Against Yung et al.'s photochemistry, the law overstates the
destruction around a young star and understates it around a star whose
near ultraviolet is strong compared with its Lyman α (an F star). No
source gives the photosensitised rate against age; it stays a departure
in the page.

**Prefix: `Calibration:`.** No measured "methane per Lyman α photon"
exists; the yield is a model proxy fitted on one modelled rate. Searched
and not found: a compiled effective CH₄ destruction yield per Lyman α
photon for any other body or a range of stellar spectra; a history of
Titan's methane destruction against the Sun's age (Yung et al. only
extrapolate today's rate).

### 2. The temperature under which methane survives

Legacy: `METHANE_SURVIVES_K` = 150 K, "Calibration, no source", the
equilibrium temperature under which water stays too low for OH to
oxidise methane.

Searched and not found: a temperature, or an equilibrium-temperature
threshold, at which abiotic methane stops being oxidised by the OH of
water vapour; studies of the tropopause cold trap's water against the
planet's temperature give no such line, and the literature on methane's
lifetime is about Earth's oxidising air. Nothing in Yung et al. 1984
sets one either (Titan's oxygen chemistry starts from an external flux
of H₂O, 6.1e5 cm⁻² s⁻¹ in Table 5B, not from its own water).

What bounds it: Titan (model equilibrium about 82 K) keeps its methane;
Mars (about 207 K) and an abiotic Earth (255 K) keep none. The
physical picture holds across that whole window: the sublimation
pressure of water ice (Feistel & Wagner 2007, as Lisse et al. 2021
reproduce the equation; derived) is 2.2e-25 bar at 82 K, 6.1e-11 bar at
150 K (legacy's comment said about 1e-11: corrected) and 4.6e-6 bar at
207 K.

**Final: 150 K, `Calibration:`**, a value inside the window between
Titan and Mars, with its calibration section in the page.

### 3. NH₃'s triple point and frost curve

Legacy: 195.4 K, 0.0606 bar, 29 kJ/mol held constant, "values from
memory (NIST Chemistry WebBook), not checked".

| Value | Source, place | Reach |
| --- | --- | --- |
| Triple temperature 195.49 K | Gao et al. 2023, J. Phys. Chem. Ref. Data 52, doi:10.1063/5.0128269 (the reference equation of state, "valid from the triple-point temperature (195.49 K)") | abstract |
| Triple pressure 0.06060 bar ± 0.00005 | Fonseca & Lobo 1989, through the NIST Chemistry WebBook, ammonia, phase change data | data page |
| Fusion temperature 194.95 K ± 0.3 (not used) | Timmermans 1921, NIST WebBook | data page |
| Sublimation enthalpy 31.2 kJ/mol, 177 to 195 K | Overstreet & Giauque 1937, NIST WebBook | data page |
| `ln(p / 1 bar) = Σ Aᵢ / Tⁱ`, NH3-1: 15.96, −3537, −3.310e4, 1.742e6, −2.995e7 | Fray & Schmitt 2009, Table 2, as Lisse et al. 2021 reproduce it (supplementary Table 2) | secondary |
| 15 points of Karwat 1924 and Overstreet & Giauque 1937, 162.39 to 195.36 K, 1.27e-3 to 6.08e-2 bar | Fray & Schmitt 2009, as Blakley et al. 2024 quote them (§ 1) | secondary |
| Measured at 80-120 K: pressures 1.5 times below Fray & Schmitt's extrapolation; enthalpy 2.74 % above 31.2 kJ/mol | Blakley et al. 2024, PSS, doi:10.1016/j.pss.2024.105863, § 4.1 | read |

The curves compared (derived):

| T (K) | Fray & Schmitt NH3-1 | Constant 31.2 kJ/mol from (195.49 K, 0.06060 bar) | Blakley et al. 2024 fit | Legacy (29 kJ/mol) |
| --- | --- | --- | --- | --- |
| 82 | 1.4e-13 | 1.8e-13 | 8.1e-14 | |
| 100 | 5.7e-10 | 6.6e-10 | 3.9e-10 | 2.4e-9 |
| 150 | 1.78e-4 | 1.80e-4 | 1.64e-4 | 2.7e-4 |
| 162.39 | 1.22e-3 | 1.21e-3 | 1.17e-3 | |
| 177 | 8.26e-3 | 8.16e-3 | 8.35e-3 | |
| 195.36 | 6.09e-2 | 5.98e-2 | 6.40e-2 | |

The Fray & Schmitt polynomial gives 31.3 to 31.6 kJ/mol over 100-185 K
(derived from its slope): the constant enthalpy of the WebBook follows it
within 1.5 % from 150 K to the triple point, and within a factor 1.2 at
100 K, between it and Blakley et al.'s lower measurements. Legacy's
29 kJ/mol overstated the pressure four times at 100 K.

**Final:** triple point 195.49 K (`Source:` Gao et al. 2023) and
0.06060 bar (`Source:` Fonseca & Lobo 1989 via NIST), and below it
Clausius-Clapeyron at 31.2 kJ/mol (`Source:` Overstreet & Giauque 1937
via NIST), which the `Sublimation::Enthalpy` branch of
`science::volatiles` takes. A test point: Fray & Schmitt's data at
162.39 K, 1.27e-3 bar, which the curve meets within 5 % (1.21e-3), and
their fit's 8.26e-3 bar at 177 K, within 2 %. At Titan's 82 K any of the
curves traps all the NH₃.

### 4. N₂ per NH₃

The chain's partial pressures are weight pressures:
`science::outgassing::column_pressure` is `mass · g / (4π R²)`, and
`system::planet::air::outgassed` turns each gas's mass into a pressure
through it. A mass ratio is therefore what conserves the nitrogen. With
`2 NH₃ → N₂ + 3 H₂`, the ratio is `N2_MOLAR_MASS / (2 · NH3_MOLAR_MASS)`
= 28.014 / 34.062 = 0.82244 from the molar masses already in
`science::radiation::gases` (IUPAC 2021), against legacy's 28/34 =
0.82353, 0.13 % apart. Legacy's test (34 bar of NH₃ and 1 bar of N₂
give 29 bar) becomes 28.963 bar.

Atreya, Donahue & Kuhn 1978 (Science 201, 611,
doi:10.1126/science.201.4356.611; abstract read): "if NH₃ outgassed from
Titan it should have been converted to a dense N₂ atmosphere during the
lifetime of the satellite", about 20 bar, through "a gas phase reaction
of N₂H₄ with H", most favourable with a greenhouse raising the gas to
150 K. Yung et al. 1984 (§ VI d, p. 501) doubt that origin of Titan's N₂ ("rests
on the postulate of a prolonged period of warm climate … There is no
compelling evidence"); the law converts all the NH₃ left by the cold
trap, as legacy did.

**Final:** `N2_PER_NH3`, `Definition:` the stoichiometry with the
module's molar masses; Atreya et al. 1978 cited for the process.

### 5. Earth's N₂ target

The chain's N₂ is a weight pressure, so the target is the weight of
Earth's N₂, not its volume share times 1 bar:

- dry air mass 5.1352e18 kg (Trenberth & Smith 2005, J. Climate 18, 864,
  doi:10.1175/JCLI-3299.1; abstract);
- N₂ 78.08 % by volume and a mean molecular weight of 28.97 (NASA NSSDC
  Earth fact sheet), so 0.7551 of the mass (derived, with N₂'s 28.014
  g/mol);
- 3.878e18 kg of N₂, weighing **0.746 bar** at 9.80665 m/s² over the
  mean sphere (derived).

The "0.78 bar" in the 2c comments (`NITROGEN_RECYCLED_UNDER_PLATES`,
`EARTH_N2` of `air_tests.rs`) is the volume share times 1 bar; at the
fact sheet's 1.014 bar it is 0.79 bar, a mole-fraction partial pressure.
The band the test keeps: **0.67 to 0.82 bar**, 0.746 within 10 %. It
holds 0.78 too, so the 2c fit is not outside it by reading alone; The check
was made (user's choice, 2026-11-24). Run on the reference Earth, the
model gives **0.804 bar** at `NITROGEN_RECYCLED_UNDER_PLATES` = 0.8, 8 %
over the weight target (inside the band, but fitted on the wrong
number). The N₂ of the air is exactly proportional to `1 - x` (outgassed
N₂ plus the N₂ of the photolysed NH₃, both scaled by the share kept), so
the refit is linear: `x = 1 - 0.2 × 0.746 / 0.804128` = 0.81446, kept as
**0.8145** (four digits), which gives **0.7458 bar** (0.746 to three
digits, -0.02 %). The constant moves from 0.8 to 0.8145; it keeps its
`Calibration:` prefix and a section in the page.

### 6. Titan and Callisto as planet trials

Fields of `ReferenceBody` (`crates/system/src/planet/tests.rs`).

| Field | Titan | Callisto | Source |
| --- | --- | --- | --- |
| Mass (M⊕) | 0.0225 | 0.0180 | JPL satellite physical parameters, GM 8978.1371 and 7179.2834 km³/s² (ephemerides SAT441, JUP365), over the IAU 2015 nominal Earth GM 3.986004e14 m³/s²: 0.022524 and 0.018011 |
| Water fraction | 0.45 | 0.50 | Titan: Sohl et al. 2003 (JGR 108, doi:10.1029/2003JE002044), 50-60 wt % anhydrous rock plus iron, as Mosqueira 2026 tabulates it (0.55 refractory); Callisto: Kuskov & Kronrod (COSPAR 2006 abstract, read): "the total amount of H₂O in Callisto is found to be 48-55 wt%" |
| Core mass fraction (iron share of the refractory) | 0.20 | 0.20 | Kuskov & Kronrod (same abstract): the rock-iron cores of the Galilean satellites are "close to a material of the L/LL type chondrites with the Fe_tot/Si weight ratios ranging from 0.9 to 1.3"; Sohl et al. 2003 (abstract): Titan's "undifferentiated rock + iron core" with chondritic heat production. L/LL chondrites hold about a fifth of their mass in iron; the Si content that turns Fe/Si into that share was not read (Wasson & Kallemeyn 1988 closed): legacy's 0.20 kept |
| Orbit (AU) | 9.57 | 5.20 | NASA planetary fact sheet: Saturn 1432.0, Jupiter 778.5 × 10⁶ km, over 149.6 (a moon takes its planet's orbit, as legacy's table) |
| Eccentricity | 0.052 | 0.049 | NASA planetary fact sheet (Saturn, Jupiter) |

Both are moons. As planets they have no host: no tides, no host plasma.
Legacy's non-thermal loss (#658) also reached them only through a host,
so as planets legacy's chain left them that loss too; nothing is lost
by its absence. Titan's model equilibrium temperature (about 82 K) is
the one the reducing test of Task 4 reads.

Legacy's Titan sat at 9.58 AU; the Task 3 science tests put Titan at
Saturn's semi-major axis, **9.57 AU** (`TITAN_ORBIT`, `Source:` NASA
Saturn fact sheet), the same as the system fixture.

### 7. The Lyman α photon and the methane molecule

- Planck constant `h` = 6.626 070 15e-34 J s, exact (NIST CODATA 2022
  page; fixed by the 2019 SI). `Definition:`.
- Lyman α: the H I 1s-2p multiplet at 1215.6701 Å in vacuum (NIST ASD,
  components 1215.668 and 1215.674 Å), so 121.567 nm. `Source:`.
- `E_γ = h c / λ` = 1.634 034e-18 J with the exact `c`. `Definition:`.
- Methane molecule mass = `CH4_MOLAR_MASS / AVOGADRO` = 16.043e-3 /
  6.022 140 76e23 = 2.664 00e-26 kg. `Definition:`.

### 8. The onset bisection

The summed destruction rate falls with age (each source's Lyman α share
is flat while saturated, then decays; the line is not coronal, so it is
never switched on or off), so the onset, where it meets the supply, is
found by bisection on `[0, age]`. **60 steps**, as `xuv::BISECTION_STEPS`:
the bracket shrinks to `age · 2⁻⁶⁰`, under 1.2e-17 Gyr for a 13.8 Gyr
age, past the f64 resolution of the age itself. `Definition:`. The
stepwise budget test of Task 3 (200 000 steps, within `1e-3 · CH₄`)
holds the result.

## Summary

| Value | Final | Prefix | Source, reach |
| --- | --- | --- | --- |
| `CH4_PER_LYMAN_ALPHA_PHOTON` | 14.1 | `Calibration:` | Yung, Allen & Pinto 1984, Table 5B (1.5e10 cm⁻² s⁻¹, present rate), full text; fitted on the rewrite's history at Saturn's 9.57 AU (14.07, kept as 14.1; legacy's 9.58 AU gives 14.10), 4.6 Gyr |
| Titan's present methane loss (test target) | 1.5e10 molecules cm⁻² s⁻¹ | `Source:` | Yung et al. 1984, Table 5B, full text |
| `METHANE_SURVIVES` | 150 K | `Calibration:` | none found; between Titan (82 K) and Mars (207 K); kept from legacy and labelled |
| `NITROGEN_RECYCLED_UNDER_PLATES` | 0.8145 (was 0.8) | `Calibration:` | refitted on Earth's N₂ by weight, 0.746 bar (part 5): 0.8 gave 0.804 bar, N₂ is exactly proportional to `1 - x`, 0.8145 gives 0.7458 bar; refitted to 0.7965 in [study 28](28-titan-nitrogen-audit) (#679), once Earth's ocean carried no N₂ ice |
| NH₃ triple temperature | 195.49 K | `Source:` | Gao et al. 2023, abstract |
| NH₃ triple pressure | 0.06060 bar | `Source:` | Fonseca & Lobo 1989 via NIST WebBook |
| NH₃ sublimation enthalpy | 31.2 kJ/mol | `Source:` | Overstreet & Giauque 1937 via NIST WebBook; checked against Fray & Schmitt 2009 (secondary) and Blakley et al. 2024 (read) |
| NH₃ test point | 1.27e-3 bar at 162.39 K, within 5 % | `Source:` | Karwat 1924 via Fray & Schmitt 2009, quoted by Blakley et al. 2024 |
| `N2_PER_NH3` | 0.82244 (`N2_MOLAR_MASS / (2 NH3_MOLAR_MASS)`) | `Definition:` | stoichiometry; Atreya et al. 1978, abstract |
| Earth's N₂ target | 0.746 bar, band 0.67 to 0.82 | `Source:` | Trenberth & Smith 2005 (abstract), NASA Earth fact sheet |
| Titan fixture | 0.0225 M⊕, core 0.20, water 0.45, 9.57 AU, e 0.052 | `Source:` | JPL, Sohl et al. 2003 via Mosqueira 2026, Kuskov & Kronrod (see below), NASA fact sheet; the core fraction 0.20 is legacy's value kept by analogy as a test input (`Definition:`), not a sourced one |
| Callisto fixture | 0.0180 M⊕, core 0.20, water 0.50, 5.20 AU, e 0.049 | `Source:` | JPL, Kuskov & Kronrod COSPAR 2006 abstract, NASA fact sheet |
| Planck constant | 6.62607015e-34 J s | `Definition:` | CODATA, exact |
| Lyman α wavelength | 121.567 nm | `Source:` | NIST ASD |
| Lyman α photon energy | 1.634034e-18 J | `Definition:` | `h c / λ` |
| Methane molecule mass | 2.66400e-26 kg | `Definition:` | `CH4_MOLAR_MASS / AVOGADRO` |
| Onset bisection steps | 60 | `Definition:` | bracket `age · 2⁻⁶⁰` |

Three calibrations, each with its section in the page: the yield, refitted
from 13.9 to 14.1 (Table 5B and the #622 history); `METHANE_SURVIVES`,
kept from legacy and now labelled; the nitrogen return under plates,
refitted from 0.8 to 0.8145 on Earth's 0.746 bar.

## Open questions

- The proxy scales the photosensitised destruction, driven by 1600-2300
  Å light, with Lyman α's decay: it overstates the destruction around a
  young star. A law per band would need the near ultraviolet's history and a
  yield per band, for which no source was found.
- The core mass fraction of Titan and Callisto (0.20) rests on L/LL
  chondrites' iron share, of which only the Fe/Si ratio was read.
- Blakley et al. 2024 measure NH₃'s sublimation 1.5 times below the
  extrapolations at 80-120 K; the constant enthalpy sits between. No
  model value depends on it at that precision (the cold trap removes
  all the NH₃ below 150 K either way).
- None left on Earth's N₂: the target in weight (0.746 bar) was 4 % under
  the 0.78 bar the 2c calibration was fitted on; the constant was refitted
  (part 5).

## Searched and not found

- A measured or compiled effective yield of CH₄ destroyed per Lyman α
  photon, or Titan's methane destruction against the Sun's age.
- A temperature or equilibrium-temperature threshold for abiotic
  methane's survival against OH from water vapour.
- Fray & Schmitt 2009's full text (closed; ISTEX copy behind a login).
- The Si content of L/LL chondrites (Wasson & Kallemeyn 1988, closed;
  earthref copy refused).

## Sources

- Atreya, S. K., Donahue, T. M. & Kuhn, W. R. 1978, Evolution of a
  nitrogen atmosphere on Titan, Science 201, 611,
  doi:10.1126/science.201.4356.611 (abstract).
- Blakley, B. P. et al. 2024, The equilibrium vapor pressures of ammonia
  and oxygen ices at outer Solar System temperatures, Planet. Space Sci.,
  doi:10.1016/j.pss.2024.105863, arXiv:2403.09917 (read).
- Fray, N. & Schmitt, B. 2009, Sublimation of ices of astrophysical
  interest: a bibliographic review, Planet. Space Sci. 57, 2053,
  doi:10.1016/j.pss.2009.09.011 (through Lisse et al. 2021 and Blakley
  et al. 2024).
- Gao, K. et al. 2023, A reference equation of state with an associating
  term for the thermodynamic properties of ammonia, J. Phys. Chem. Ref.
  Data 52, doi:10.1063/5.0128269 (abstract).
- Iess, L. et al. 2010, Gravity field, shape, and moment of inertia of
  Titan, Science 327, 1367, doi:10.1126/science.1182583 (abstract:
  partially differentiated, a core of ice and rock or hydrated
  silicates).
- Kuskov, O. L. & Kronrod, V. A. 2006, Internal structure of Callisto:
  evidence for subsurface ocean, COSPAR 2006 abstract A-00761 (read); the
  full paper is Kuskov & Kronrod 2005, Icarus 177, 550,
  doi:10.1016/j.icarus.2005.04.014 (not read).
- Lisse, C. M. et al. 2021, On the origin and thermal stability of
  Arrokoth's and Pluto's ices, Icarus 356, 114072,
  doi:10.1016/j.icarus.2020.114072, supplementary material (read).
- Mosqueira, I. 2026, Planetesimal delivery to giant planet
  circumplanetary disks, arXiv:2610.34081, Appendix A.4 and Table A1
  (read).
- NASA NSSDC planetary fact sheet and Earth fact sheet (read).
- NIST Chemistry WebBook, ammonia (C7664417), phase change data: Fonseca
  & Lobo 1989, Overstreet & Giauque 1937, Timmermans 1921 (read).
- NIST Atomic Spectra Database, H I lines (read); NIST CODATA 2022, the
  Planck constant (read).
- JPL Solar System Dynamics, planetary satellite physical parameters
  (read).
- Sohl, F. et al. 2003, Interior structure models and tidal Love numbers
  of Titan, J. Geophys. Res. 108, doi:10.1029/2003JE002044
  (abstract; the rock fraction through Mosqueira 2026).
- Trenberth, K. E. & Smith, L. 2005, The mass of the atmosphere: a
  constraint on global analyses, J. Climate 18, 864,
  doi:10.1175/JCLI-3299.1 (abstract).
- Yung, Y. L., Allen, M. & Pinto, J. P. 1984, Photochemistry of the
  atmosphere of Titan: comparison between model and observations, ApJS
  55, 465, doi:10.1086/190963 (full text, ADS scan).
