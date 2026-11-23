# Study: escape, outgassing and core audit

> Written 2026-11-23 for PR 2c of the planet model (the volatile
> inventory, the envelope escape, the water and regime, the core and
> dynamo, the outgassing, the SO2 wash-out and the cosmic shoreline ported
> into the `science` crate). Legacy line numbers refer to the tag
> [`legacy-final`](https://github.com/cyboooooorg/map-generator/tree/legacy-final)
> (`git show legacy-final:crates/mapgen/src/planet/<file>`). The reader's
> article is
> [`docs/science/planet-atmospheres.md`](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/planet-atmospheres.md).

## Purpose and method

Before the port, every number of the legacy modules `inputs.rs` (the
volatile rules), `escape.rs`, `regime.rs`, `core.rs` and the outgassing,
wash-out and shoreline parts of `atmosphere.rs` was checked against the
literature. The rule of the project applies: no value is read from
memory, each one is read in a source that was reached and cited with its
DOI and place, and a value no source sets stays a labelled calibration
with what was searched and not found.

What "reached" means here, per source (the sources list at the end gives
the DOIs):

- **Read** (full text or the open author copy, text extracted): Zahnle &
  Catling 2017, Owen & Wu 2017, Christensen, Holzwarth & Reiners 2009,
  Christensen 2010, Anderson et al. 2011, Kite, Manga & Gaidos 2009,
  Rubin et al. 2019, Wang, Lineweaver & Ireland 2018, Johnson & Goldblatt
  2015, Charette & Smith 2010, Bockelee-Morvan 2011.
- **Abstract or record only**: Mumma & Charnley 2011 (the Crossref
  abstract; its tables were not reached), Nimmo & Stevenson 2000,
  Goldblatt et al. 2009, Marty 2012 (abstract as quoted by the HAL
  record), Fegley & Prinn 1989 (Nature abstract as quoted by a search
  result), Weiss & Tikoo 2014 and Lillis et al. 2013 (abstracts as quoted
  by search results).
- **Secondhand** (a page quoting the source, source itself not opened):
  Lay et al. 2008 and Nimmo 2015 (the 5 to 15 TW), Marcq et al. 2008 (the
  130 ppm of SO2, as quoted by an A&A paper), Tikoo et al. 2017, Bono et
  al. 2019, Mittelholz et al. 2020, Kelemen & Manning 2015, the lifetime
  of SO2 in the air (a 2018 review quoting Rotstayn & Lohmann 2002),
  Bullock & Grinspoon 2001.
- **Not reached** (paywalled, or the open copy was a login page): Stevenson,
  Spohn & Schubert 1983, Seinfeld & Pandis 2016, McDonough 2003 (and
  McDonough & Sun 1995), Palme & O'Neill 2014, Lainey et al. 2009's
  number, Bertaux et al. 2007, Marcq et al. 2018, Krasnopolsky 2012
  (Mars), Noack et al. 2016 (only the Crossref record), Kite & Ford 2018
  and Moore & Webb 2013 (checked in earlier passes recorded in the
  article, not reread in this one).

Verdicts: VERIFIED (the paper says it), CORRECTED (the value or the
citation changes), CALIBRATION (no source sets it; the page says what was
searched), DEFINITION (stoichiometry, a unit), UNREAD (the cited source was
not reached, so the value cannot be called checked).

## Decisions (summary)

Updated 2026-11-23 after the user's rulings on the four open points
(items 2 to 5 below).

1. **Three citations are corrected** (Charette & Smith 1.332, not 1.335
   billion km3; Fegley & Prinn 1.9 Myr, not "about 1 Myr"; Owen & Wu's
   efficiency is in section 2.2, eq. 19) and four prefixes move.
2. **`WET_SO2_SHARE` becomes 2.2e-9** (user's ruling): 1.5 days over the
   1.9 Myr of Fegley & Prinn 1989 is 1.296e5 s / 5.996e13 s = 2.2e-9.
   Still a `Calibration:`. Bullock & Grinspoon 2001 (as quoted by a later
   paper) find a lifetime ten times longer, which would give 2e-10: the
   factor-10 disagreement is stated in the article, and Earth's SO2 stays
   under 1e-6 bar at either.
3. **`CORE_HEAT_CAPACITY` becomes 840 J/(kg K)** (user's ruling),
   `Source:` Christensen et al. 2009 (main text before Fig. 1, "cp = 840
   in SI units" for Earth's core). `THERMAL_DYNAMO_END_TAU`,
   `INNER_CORE_START_TAU`, `CORE_FROZEN_TAU` and the Nusselt numbers were
   set with 800 (5 % on the cooling time); the port rechecks each against
   its target.
4. **`DIPOLE_SHARE` is decomposed** (user's ruling), see part 4. The
   efficiency enters the paper's law as `F^(1/3)` on the field, not as
   `F`: eq. 2 has `B^2/(2 mu_o) = c f_ohm rho^(1/3) (F q_o)^(2/3)`. With
   `F = 0.52` the factor on `B` is 0.804 and the remainder is 0.58, not
   the 0.90 that `F` itself would give. That 0.58 is 1/sqrt(2) = 0.707
   (the paper's dipole strength is the rms over the sphere, the legacy's
   30 microtesla is the equatorial value) times 0.82 of true calibration.
   `DEEP_DIPOLE_SHARE` stays one calibration (the law does not apply to
   Mercury).
5. **Ice volatiles** (user's ruling): `ICE_CO2` 0.12 and `ICE_N2` 1.4e-3 are
   `Calibration:`, `ICE_CH4` 7e-3 and `ICE_NH3` 7e-3 are `Source:`
   (Biver et al. 2022). The legacy values mixed mass and mole ratios.
6. **No real stop.** What is missing (the review's tables, the
   thermal-history constants of Stevenson et al. 1983, the SO2 lifetimes)
   is a calibration with a stated target, and the legacy tests already
   hold those targets.
7. **Retunes made by the port (PR 2c, 2026-11-23).** The rewrite's
   interiors give cooling times 22 to 24 % longer than legacy's (the
   heat capacity explains 5 % of it) and a deeper seafloor for a given
   water share, so three calibrations missed their targets and were
   refitted on the same targets; the tables below keep the legacy values
   they audited:
   - `THERMAL_DYNAMO_END` 0.075 to 0.055: Mars's dynamo ends 4.02 Ga ago
     (Lillis et al.: 4.0 to 4.1 Ga), where 0.075 gave 3.8 Ga.
   - `INNER_CORE_START` 1.0 to 0.82: Earth's inner core is 0.57 Ga old
     (Bono et al. 2019: about 565 Ma), where 1.0 put it in the future.
   - `SEAFLOOR_HALF_PRESSURE` 3.0e4 to 3.7e4 bar: a 1 M⊕ planet of 30 %
     water lets out 9.6e-4 of its mantle's gas (target about 1e-3; 3.0e4
     gave 4.1e-4 on a seafloor of 2.0e5 bar).
   - `CORE_FROZEN` stays 2.25: the Moon freezes 1.02 Ga ago, inside its
     window (a retune to 2.1 was tried and reverted).

## Part 1: the volatile inventory at formation (`inputs.rs`)

### Rock and iron: carbon, nitrogen, sulphur

The legacy rule is `co2 = ROCK_CO2 * refractory + ICE_CO2 * water`, in kg
of the gas per kg of planet; `s = ROCK_S * refractory * (1 - cmf)` is
sulphur (not SO2) per kg of silicate. `outgassed` weighs the CO2 and N2
as gases (`v.co2 * mass`), so `ROCK_CO2` is a mass of CO2, not of carbon
(the legacy comment "about 1e-4 of carbon" is loose; the port says CO2).

| legacy line | name | value | verdict | source read | consequence |
| --- | --- | --- | --- | --- | --- |
| 215-221 | `ROCK_CO2` | 1e-4 kg CO2 per kg rock and iron | CALIBRATION (on Venus). The bulk silicate Earth (BSE) holds more. | Wang, Lineweaver & Ireland 2018, doi:10.1016/j.icarus.2017.08.024, Table 1 (concordance of three compilations): C in the primitive mantle 109 +77/-39 ppm by mass. As CO2 per kg of rock and iron (BSE is 0.675 of the mass): 109e-6 x 0.675 x 44/12 = 2.7e-4. Marty 2012, doi:10.1016/j.epsl.2011.10.040, abstract (HAL record): "up to about 500 ppm carbon" in the BSE (abstract only). Venus: 92 bar of CO2 on a 6.052e6 m radius (radius and pressure as printed in Johnson & Goldblatt 2015, section 3.1; the mass 4.87e24 kg not reread) is 4.8e20 kg, 9.5e-5 per kg of planet, 1.0e-4 once 95 % is outgassed. | Keep 1e-4, prefix `Calibration:` (what: Venus's air, which has no thermostat; where the legacy asked "Earth and Venus hold about 1e-4"). State the departure: the BSE compilation is 2.7 times higher, inside Marty's upper bound, and the carbon that never degasses (the share outgassed, the carbonates) is in the 0.95 and the 0.63 below. Fix the wording to CO2. |
| 215-221 | `ROCK_N2` | 2e-6 per kg rock and iron | VERIFIED as inside the range of the two compilations read | Wang et al. 2018 Table 1: N in the primitive mantle 2.01 +1.42/-0.71 ppm, so 1.4e-6 per kg rock and iron (x 0.675). Johnson & Goldblatt 2015, doi:10.1016/j.earscirev.2015.05.006, abstract: BSE nitrogen "27 +/- 16 x 10^18 kg", about 7 times the air's 4e18 kg, so 4.5e-6 per kg of planet (5.972e24). Marty 2012 abstract: nitrogen "depleted by about an order of magnitude" against water, carbon and the noble gases (HAL record). | The legacy's "about 2 ppm, not checked" is now checked: 2e-6 sits in 1.4e-6 to 4.5e-6. Keep, prefix `Calibration:` (a value inside a spread, not either paper's number), and cite both. |
| 223-228 | `ROCK_S` | 2.5e-4 of the silicate | VERIFIED (consistent), primary not reached | Wang et al. 2018 Table 1: S in the primitive mantle 235 +/- 38 ppm (a concordance of Lyubetskaya & Korenaga 2007, McDonough & Arevalo 2008 and Palme & O'Neill 2014). McDonough 2003 itself was not reached; a 2020 arXiv paper, as quoted by a search result, takes 250 ppm for the BSE citing McDonough & Sun 1995 and Palme & O'Neill 2014 (secondhand). | Keep 2.5e-4, `Source:` Wang et al. 2018 (235 +/- 38 ppm) with McDonough 2003 named as the origin of the legacy 250 ppm, "primary not reached". |

### Ices: CO2, N2, CH4, NH3

Legacy values are mass ratios per kg of ice (water); comet abundances are
mole ratios to water, so the comparison converts with M/18.

| legacy line | name | value | in mole % of water | comet 67P, bulk, mole % (mass %) | verdict | consequence |
| --- | --- | --- | --- | --- | --- | --- |
| 235-241 | `ICE_CO2` | 0.05, now 0.12 | 2.0 | 4.7 +/- 1.4 (11.5) | CALIBRATION, 2.3 times under 67P | Keep, `Calibration:`. |
| 235-241 | `ICE_N2` | 1e-3, now 1.4e-3 | 0.064 | 0.089 +/- 0.024 (0.14) | CALIBRATION, anchored on 67P (1.4 times under) | Keep, `Calibration:`, cite 67P. The legacy "no source (comets hold little)" is replaced by the number. |
| 235-241 | `ICE_CH4` | 0.01, now 7e-3 | 1.1 | 0.34 +/- 0.07 (0.30) | CALIBRATION, 3 times over 67P | Keep, `Calibration:`. |
| 235-241 | `ICE_NH3` | 0.01, now 7e-3 | 1.06 | 0.67 +/- 0.20 (0.71) | CALIBRATION, 1.4 times over 67P | Keep, `Calibration:`. |

Source read for the 67P column: Rubin et al. 2019, MNRAS 489, 594,
doi:10.1093/mnras/stz2086 (arXiv:1907.11044), Table 2, "deduced bulk
composition of the ices ... normalized to water", May 2015 period: CO2
4.7 +/- 1.4, CH4 0.34 +/- 0.07, NH3 0.67 +/- 0.20, N2 0.089 +/- 0.024.
Bockelee-Morvan 2011, IAU Symp. 280 (ADS 2011IAUS..280..261B), section
2.1: abundances of parent molecules "range from less than 0.01 % to 20 %
relative to water" (about 80 % water by number). Mumma & Charnley 2011,
doi:10.1146/annurev-astro-081309-130811 (Ann. Rev. Astron. Astrophys. 49,
471): the Crossref abstract was read; **its tables were not reached** (the
publisher refused the page), so the legacy "CO2 a few to 30 %, CH4 and NH3
below about 1.5 %" is UNREAD and is not repeated as a citation. Comet 67P
is one body, so a second round was run (below).

**Second round (2026-11-23).** The Annual Reviews page was again
refused and no author copy or arXiv version of Mumma & Charnley 2011
was found, so its tables remain **unread**. The substitute read in full
is Biver, Dello Russo, Opitom & Rubin, "Chemistry of comet atmospheres",
Comets III (University of Arizona Press), arXiv:2207.04800, Table 3
("abundance relative to water in %", "updated from Bockelee-Morvan &
Biver 2017; Biver et al. 2021a; Rubin et al. 2019; Dello Russo et al.
2016a; Lippi et al. 2021") and sections 4.1.1 and 4.3.2:

| species | printed (mole % of water) | as mass % of the water | legacy (mass %) | 67P bulk (mass %) |
| --- | --- | --- | --- | --- |
| CO2 | IR 4-30; "typically ranging from 5 to 30 %" (AKARI, Ootsubo et al. 2012), "no clear differences based on dynamical origin" | 12-73 (5 to 30 %) | 5 (= 2.0 mole %, under the printed range) | 11.5 |
| CH4 | IR 0.15-2.7; "ranging from ~0.15-3 %, with typical abundances ~0.8 %" (Dello Russo et al. 2016a) | 0.13-2.4; typical 0.71 | 1 (= 1.1 mole %) | 0.30 |
| NH3 | radio 0.18-0.60; IR 0.1-3.6; "range from <0.1-5 %, with typical abundances ~0.5-1 %" (Dello Russo et al. 2016a) | typical 0.47-0.94 | 1 (= 1.06 mole %) | 0.71 |
| N2 | in situ, 67P only: 0.089 +/- 0.024 (N2/CO = 0.029 +/- 0.012); from N2+ in the visible-UV "<0.002-1000" | 0.14 for 67P | 0.1 | 0.14 |

No median or mean over comets is printed for any of the four; "typical"
is the authors' word for CH4 and NH3 and rests on the thirty comets of
the IR survey of Dello Russo et al. 2016 (doi:10.1016/j.icarus.2016.05.039,
abstract only: eight species in thirty comets; CO2 is not among them, it
comes from AKARI). Jupiter-family comets are depleted against long-period
ones. The legacy CO2 of 5 % by mass is 2 % of the moles: it mixed mass and
mole ratios and sits below the whole printed range.

**The four ice values, chosen by the user (the proposal is adopted; the
legacy mixed mass and mole ratios, which is why they change):**

| value | proposal | prefix | alternatives |
| --- | --- | --- | --- |
| `ICE_CO2` | 0.12 (5 mole %, the low end of the AKARI range, and 67P's 4.7) | `Calibration:` (no median printed; range 4-30 mole %) | 0.05 legacy (under every comet measured); 0.115 (67P alone); 0.28 (geometric middle of 5-30 %, 12 mole %) |
| `ICE_N2` | 1.4e-3 (67P's 0.089 mole %) | `Calibration:` (one comet, no range) | 1e-3 legacy (within 1.4 times) |
| `ICE_CH4` | 7e-3 (0.8 mole % typical) | `Source:` (the "typical" printed by Biver et al. from Dello Russo 2016a) | 1e-2 legacy; 3e-3 (67P) |
| `ICE_NH3` | 7e-3 (0.75 mole %, middle of the typical 0.5-1) | `Source:` ("typical 0.5-1 %") | 1e-2 legacy (top of the typical range); 7e-3 is also 67P |

Consequences: CO2 more than doubles for ice-rich bodies (a larger
thermostat reservoir), CH4 and NH3 fall by 30 %.

### Scatter

| legacy line | name | value | verdict | source | consequence |
| --- | --- | --- | --- | --- | --- |
| 243-244, 445-455 | `VOLATILE_SPREAD_DEX` | 0.3 dex, log-normal | CALIBRATION | Anchors read in Wang et al. 2018 Table 1: the BSE carbon spans -0.44/+0.23 dex around its concordance (109 +77/-39), nitrogen -0.45/+0.23 dex (2.01 +1.42/-0.71); the two nitrogen compilations differ by 0.5 dex (2.0 and 6.7 ppm); sulphur is tighter (+/-0.07 dex). Nothing read sets a planet-to-planet spread. | Keep, `Calibration:`: "of the order of the uncertainty of Earth's own C and N budgets; no study of the spread between planets found". |

## Part 2: envelope escape (`escape.rs`)

| legacy line | name | value | verdict | source read | consequence |
| --- | --- | --- | --- | --- | --- |
| 14-19 | `EFFICIENCY` | 0.1 | VERIFIED | Owen & Wu 2017, ApJ 847, 29, doi:10.3847/1538-4357/aa890a (arXiv:1705.10810), section 2.2, eq. 19: `Mdot_env = eta pi R_p^3 L_HE / (4 pi a^2 G M_p)`; text after it: "when compared to full radiation-hydrodynamic models it takes a value of order 0.1 for low-mass planets ... For simplicity, we adopt a constant eta = 0.1". Section 4.5, eq. 31: `eta = 0.1 (v_esc / 15 km/s)^-2`, with the footnote "suitable in a narrow range of parameter space ... should not be used to describe the results from radiation-hydrodynamic evaporation models". | Keep, `Source:`. Section is 2.2 (the legacy said III.1). `Delta M = eta pi R^3 F / (G M)` is eq. 19 integrated over the fluence `F = int L_HE / (4 pi a^2) dt`: same form, no departure. The paper's footnote warns against using eq. 31 outside a narrow range, which supports the constant. |
| 21-23 | `MIN_ENVELOPE` | 1e-3 of the mass | CALIBRATION | Owen & Wu 2017: planets that keep an envelope retain "roughly ~1 % in mass" (introduction); their initial envelopes start at `X_min = 0.01` (section 3.3); "low mass envelopes are stripped clean". No threshold under which a H/He envelope "counts as gone" is given. | Keep, `Calibration:`: one tenth of the smallest envelope of Owen & Wu's sample, where their planets are bare cores; searched, no paper gives a number. |

## Part 3: water kept and regime (`regime.rs`, `geology.rs`)

| legacy line | name | value | verdict | source read | consequence |
| --- | --- | --- | --- | --- | --- |
| 12-16 | `OCEAN_KG` | 1.4e21 kg | CORRECTED (citation); value kept as a DEFINITION | Charette & Smith 2010, Oceanography 23(2), 112, doi:10.5670/oceanog.2010.51, Table 1 and text: ocean volume "1.332 x 10^9 km3" (table 1.3324; mean depth 3682.22 m, area 361.84e6 km2), against 1.338 (Shiklomanov & Sokolov 1983) and 1.348 (Baumgartner & Reichel 1975). The legacy says 1.335, which is in no row. 1.332e9 km3 at 1027 kg/m3 is 1.37e21 kg (the density is not in the paper and was not read). | Keep 1.4e21 as `Definition:` "the unit of an ocean, the volume of Earth's ocean (1.332e9 km3, Charette & Smith 2010) rounded to 1.4e21 kg": the legacy's "rounded up with the ice caps and groundwater" is not backed by a source read. |
| 18-20 | `WATER_PER_HYDROGEN` | 9 | DEFINITION | H2O is 18 for 2 of hydrogen. | `Definition:` (stoichiometry). |
| 22-32 | `HEAT_PIPE_FLUX_W_M2` | 1.0 W/m2 | CALIBRATION | Moore & Webb 2013, doi:10.1038/nature12473: Io, about 2.5 W/m2 (checked in an earlier pass, not reread). Lainey et al. 2009, doi:10.1038/nature08108: the paper, its title and its Jupiter result were confirmed through its abstract record; **the 2.24 +/- 0.45 W/m2 was not found in anything reached**. | Keep, `Calibration:`. The article must stop printing Lainey's figure as if read: "not reached". |
| geology.rs 36 | `PLATES_MIN_MASS_EARTH` | 0.3 M_E | CALIBRATION (the app's choice) | It is the geometric mean of Mars (0.107) and Venus (0.815): sqrt(0.107 x 0.815) = 0.295. Foley, Bercovici & Landuyt 2012, doi:10.1016/j.epsl.2012.03.028 (title and DOI confirmed; plates favoured on larger planets) and Stern, Gerya & Tackley 2018, doi:10.1016/j.gsf.2017.06.004 (stagnant lid in the Solar System's smaller bodies) support the direction, none gives a mass. Korenaga 2010, doi:10.1088/2041-8205/725/1/L43, argues size does not matter (title read). Weller et al. 2023 is in `plate-tectonics.md`, not reread here. | Keep, `Calibration:` with the derivation of 0.3 and the disagreement of the literature (already in `plate-tectonics.md`). |

## Part 4: core and dynamo (`core.rs`)

### Constants of the cooling law

| legacy line | name | value | verdict | source read | consequence |
| --- | --- | --- | --- | --- | --- |
| 23-25 | `CORE_HEAT_CAPACITY` | 800 J/(kg K), now 840 | CORRECTED (user's ruling) | Stevenson, Spohn & Schubert 1983, doi:10.1016/0019-1035(83)90241-5: not reached (paywalled). Christensen, Holzwarth & Reiners 2009, Nature 457, 167, main text before Fig. 1: "For alpha = 1.35e-5, g_o = 10.7, R = 3.48e6 and cp = 840 in SI units" for Earth's core. | 840, `Source:` Christensen et al. 2009. The calibrated `THERMAL_DYNAMO_END_TAU`, `INNER_CORE_START_TAU`, `CORE_FROZEN_TAU` and the Nusselt numbers were set with 800 (tau 5 % shorter): the port rechecks each against its target and says so. |
| 27-29 | `MANTLE_CONDUCTIVITY` | 4 W/(m K) | UNREAD, then CALIBRATION | Stevenson et al. 1983 not reached. | Keep 4 as `Calibration:`: "not reached; searched, no value read". |
| 31-35 | `INITIAL_EXCESS_K` | 2800 K | CALIBRATION | Target: Earth's core heat flow today, about 10 TW. Lay, Hernlund & Buffett 2008, doi:10.1038/ngeo.2007.44 (review): new estimates "5-15 TW" as quoted by a search result of the review's summary (secondhand); the same range is attributed to Nimmo 2015 (Treatise on Geophysics 8, doi:10.1016/B978-0-444-53802-4.00139-1) in a 2010 arXiv paper (secondhand). Neither primary was reached (login page, HTML copy). | Keep, `Calibration:` on "about 10 TW, the middle of 5-15 TW (secondhand)". |
| 78 | `FLUX_SCALING_C` | 0.63 | VERIFIED | Christensen, Holzwarth & Reiners 2009, doi:10.1038/nature07626, p. 168: eq. 2, `<B>^2/(2 mu_o) = c f_ohm <rho>^(1/3) (F q_o)^(2/3)`; "It provides the constant of proportionality as c = 0.63". Christensen 2010, Space Sci. Rev. 152, 565, doi:10.1007/s11214-009-9553-2, section on multipolar dynamos: "0.23 instead of 0.63". | Keep, `Source:`. Note the form differs by the efficiency `F` and the ohmic share: the paper has F = 0.52 (constant total flux) or 0.27 (flux falling to zero at the top) for Earth's core and `f_ohm <= 1`; the legacy sets both to 1 (B scales as F^(1/3): 0.80 or 0.65). Say so in the doc comment. |
| 83 | `DIPOLE_SHARE` | 0.067 | DECOMPOSED (user's ruling) | Christensen et al. 2009, pp. 168-169, the paragraph on the planetary data after Fig. 1: "The dipole field strengths at the dynamo surface are 0.26 mT and 1.0 mT at Earth and Jupiter"; "In our geodynamo simulations, we find a typical ratio B/B_dip of around seven for dynamos with an Earth-like magnetic power spectrum". The efficiency, p. 168: F "is obtained as 0.52 or 0.27" (constant total flux, or flux falling to zero at the outer radius). | Field = `F^(1/3)` (0.804, `Source:`, since `B^2` goes as `(F q_o)^(2/3)`) x dipole share 1/7 (0.143, `Source:`) x geometry 1/sqrt(2) (0.707, `Definition:`) x remainder 0.82 (`Calibration:`, fitted on Earth's 30 microtesla): 0.804 x 0.143 x 0.707 x 0.825 = 0.067. Computation below. |
| 90 | `DEEP_DIPOLE_SHARE` | 3e-4 | CALIBRATION, not decomposed (the law does not apply) | Target read: Anderson et al. 2011, Science 333, 1859, doi:10.1126/science.1211001, p. 1861: "the best estimate for g10 is taken to be -195 +/- 10 nT" in units of R_M^3 ("nT-RM^3"), the dipole displaced northward by about 0.16 to 0.2 R_M. A centred dipole of 195 nT R_M^3 gives 0.195 microtesla at the equator, the legacy's "0.2 to 0.3". Christensen 2006, doi:10.1038/nature05342 (title and venue confirmed; the stable-layer mechanism taken from the legacy comment). Christensen et al. 2009 say the scaling law is "either hard to test or not applicable" at Mercury: "Mercury is a slow rotator and may hence fall into the non-dipolar dynamo regime, the dynamos in Saturn and Mercury probably lie below a stably stratified conducting layer of unknown thickness". `F`, 1/7 and `c = 0.63` all belong to the rapidly rotating dipolar regime. | Stays one `Calibration:` (no decomposition: the three factors would be borrowed outside their regime; 3e-4 absorbs the law's own prefactor `c`, taken as 0.63). The legacy's 0.2 to 0.3 microtesla: the paper's centred 0.195, with an offset that makes the north surface field stronger; the model's 0.25 sits 28 % above the g10. |

**The decomposition of `DIPOLE_SHARE`, computed.** With `F = 0.52`:
`F^(1/3) = 0.804`; B/B_dip of about 7 gives 0.1429;
`0.067 / (0.804 x 0.1429) = 0.583`. A cross-check on the paper's number
shows what that 0.583 contains. Earth's dipole at the core surface,
0.26 mT, is the rms over the sphere of a dipole, which is sqrt(2) times
its equatorial value. Carried to the surface by
`(r_core / R)^3 = (3480 / 6371)^3 = 0.163` (3480 km is the paper's
`R = 3.48e6` m; 6371 km is the usual mean radius, not read here), the
equatorial field is `0.26 mT x 0.163 / sqrt(2) = 30.0 microtesla`, the
legacy's target. The legacy conversion has no 1/sqrt(2), so the
remainder holds it: `0.583 / 0.707 = 0.825`. That 0.825 is the true
calibration (the legacy's CMB heat flow against the paper's `q_o`, the
ohmic share `f_ohm <= 1`, the model's own thermal history). Using `F`
instead of `F^(1/3)` would give 0.90, which is not the paper's law.

### Phase thresholds and the Nusselt numbers

The five calibrations rest on four bodies. Each target was checked:

| target | what the model needs | what was read | verdict |
| --- | --- | --- | --- |
| Earth, surface field | about 30 microtesla, equatorial dipole | NOAA NCEI "World Magnetic Model" page: "the large main magnetic field (typically 20,000 to 60,000 nT)". A page quoting USGS material: "about 25,000 nT near the equator to over 60,000 nT near the magnetic poles" (secondhand). The IGRF g10 itself was not reached (the page only links the files). | The range 25-60 microtesla holds the 30; the equatorial-dipole definition of 30 rests on g10, not read. Keep as the target, say "of the order 30 microtesla". |
| Earth, CMB heat flow | about 10 TW | 5-15 TW, secondhand (Lay et al. 2008, Nimmo 2015). | As above. |
| Earth, inner core age (`INNER_CORE_START_TAU`, `NUSSELT` plates 50) | nucleation near 4.0 Gyr, 0.5 Ga ago | Bono et al. 2019, Nature Geosci. 12, 143: inner core began forming about 565 Ma ago, from the lowest dipole moment recorded (secondhand, search results); Zhou et al. 2022 argue half the radius by about 450 Ma (secondhand); Biggin et al. 2015, Nature 526 ("Mesoproterozoic inner-core nucleation", title only): older. | The legacy's 0.5 Ga is the young end of a range that reaches about 1 to 1.5 Ga in the literature; 1 Ga would start the inner core at 0.89 tau instead of 1. State the span. |
| Mars, dynamo end (`THERMAL_DYNAMO_END_TAU` 0.075, `NUSSELT` stagnant 5) | ends near 0.6 Gyr after formation, 4.0 Ga ago | Lillis et al. 2013 (Icarus, via a search result): the dynamo ceased between 4.0 and 4.1 Ga. Mittelholz et al. 2020, Science Advances, "Timing of the martian dynamo: new constraints for a core field 4.5 and 3.7 Ga ago": a field as late as 3.7 Ga from a single crater signature. Nimmo & Stevenson 2000, doi:10.1029/1999JE001216, abstract: an early periodically reversing field for "the first ~500 Myr". | Model end 4.567 - 0.6 = 3.97 Ga fits Lillis; Mittelholz's 3.7 Ga would be 0.87 Gyr, 1.45 times later. State both. |
| Mercury | a deep dynamo today, 0.2 microtesla | Anderson et al. 2011 (row above). The core being liquid today is the sign of the dynamo itself. | Verified. |
| Moon (`CORE_FROZEN_TAU` 2.25) | frozen near 3.3 Gyr (1.3 Ga ago) | Weiss & Tikoo 2014, Science 346, 1246753: dynamo from at least 4.25 to 3.56 Ga, field down by an order of magnitude by about 3.3 Ga (abstract as quoted by search results). Tikoo et al. 2017, Science Advances: a 5 microtesla field at 1 to 2.5 Ga (secondhand). The legacy's "dynamo stopped 1 to 2.5 Ga ago" is the Tikoo date. Weber et al. 2011 (partly molten core) is in the article already. | The model's 1.3 Ga ago sits in Tikoo's window. The Moon's cut belongs to the moons track; only the planet's `frozen` state is taken here. |
| Venus | no dynamo today | Standard; no source read in this pass. | Keep as the legacy test. |

`NUSSELT` 50, 10 and 5 stay `Calibration:` with those targets named: plates
50 on Earth's inner-core start; episodic 10 on "no dynamo on Venus at
4.567 Gyr"; stagnant 5 on Mars, Mercury and the Moon together. No paper
sets a Nusselt number for a core-mantle cooling law of this form.

## Part 5: outgassing (`atmosphere.rs` 24-248)

| legacy line | name | value | verdict | source read | consequence |
| --- | --- | --- | --- | --- | --- |
| 24-39 | `outgassed_share`: plates, episodic, heat pipe | 0.95 | CALIBRATION | Kite, Manga & Gaidos 2009, ApJ 700, 1732, doi:10.1088/0004-637X/700/2/1732, abstract: "(3) stagnant lid planets live fast ... but die young (melting shuts down after a few Gyr)"; "(5) melting is necessary but insufficient for efficient volcanic degassing". The paper gives no outgassed share; it mentions, for massive Earth-like planets, heat-pipe mode "for ~1 Gya" (section 6.3.2, after section 4.2). | Keep, `Calibration:` within the picture of the paper; searched: no share in the paper. |
| 24-39 | `outgassed_share`: stagnant | 0.2 | CALIBRATION | Same paper, same quote: a lid melts a lot early and then stops. No number. | Keep. |
| 41-55 | `SEAFLOOR_HALF_BAR` | 3e4 bar | CALIBRATION | Kite & Ford 2018, ApJ 864, 75, doi:10.3847/1538-4357/aad6e0 (checked in an earlier pass, not reread; the article records the 3 GPa full shutoff). Noack et al. 2016, Icarus 277, 215, doi:10.1016/j.icarus.2016.05.009: the record was confirmed (title, authors, pages), the paper not read. | Keep, `Calibration:`. |
| 56-61 | `SEAFLOOR_STEEPNESS` | 4.1 | CALIBRATION | None. | Keep: "the least that keeps Ganymede at 98 %". |
| 76-83 | `RECYCLED_UNDER_PLATES` | 0.63 | CALIBRATION | Searched: Kelemen & Manning 2015, PNAS 112, E3997, doi:10.1073/pnas.1507889112 (search results only): earlier work put about half of the subducted carbon into the convecting mantle; they find "relatively little carbon may be recycled" there ("what goes down, mostly comes up"). | Keep 0.63, `Calibration:` (set equal to the nitrogen's before that was raised; no target). Flag: the literature read secondhand puts the return under 0.63, to about 0.5 or less; revisit with the thermostat. |
| 85-97 | `NITROGEN_RECYCLED_UNDER_PLATES` | 0.8 | CALIBRATION | Goldblatt et al. 2009, doi:10.1038/ngeo692 (abstract: crust about 0.5, mantle more than 1.4 times the air's nitrogen). Johnson & Goldblatt 2015 (abstract, read): the BSE holds "7 +/- 4 times present atmospheric N", "all surface N could pass through the mantle over Earth history" and "the mantle may act as a long-term sink for N". | Keep 0.8, `Calibration:` on Earth's 0.78 bar N2; the newer budget (7 times the air) supports a large return, no value. |
| 99-110 | `SULPHUR_IN_AIR` | 5e-5 | CALIBRATION, with a citation fix | Venus SO2 below the clouds: "the commonly accepted range ... 130 +/- 50 ppmv (Marcq et al. 2008; Arney et al. 2014)", from an A&A paper quoting them (secondhand); the legacy's "about 150 ppm" is inside it, not the central value. Fegley & Prinn 1989, doi:10.1038/337055a0: the SO2 on Venus is destroyed by reaction with calcite (anhydrite); the share in the air is not in it. Bertaux et al. 2007 and Marcq et al. 2018 are cloud-top and above-cloud work, not the surface air: not a source for the 92 bar value. | Keep 5e-5, `Calibration:` on Venus's 130 +/- 50 ppmv below the clouds of 92 bar; drop Bertaux 2007 and Marcq 2018 as sources of the share, cite Marcq 2008 as secondhand. The 150 ppm becomes "130 +/- 50": the model's Venus at 150 is inside the range. |

## Part 6: SO2 wash-out (`atmosphere.rs` 110-124, 245-280)

| legacy line | name | value | verdict | source read | consequence |
| --- | --- | --- | --- | --- | --- |
| 112-117 | `OXIDISING_O2_BAR` | 0.01 bar | CALIBRATION | None found: the legacy comment gives the argument (a twentieth of Earth's O2). No paper read sets a threshold of free oxygen for SO2 oxidation. | Keep, `Calibration:` and say what was searched. |
| 119-124 | `WET_SO2_SHARE` | 4e-9 | CORRECTED: 4e-9 becomes 2.2e-9, CALIBRATION | Wet lifetime: "the lifetime of sulfur dioxide in the atmosphere is generally found to be on the order of 1-3 days" (a 2018 review of Kilauea sulphur chemistry citing Rotstayn & Lohmann 2002, secondhand); Seinfeld & Pandis 2016 (the legacy's source) not reached. Dry lifetime: Fegley & Prinn 1989, Nature 337, 55, abstract (as quoted): the reaction rate of SO2 with calcite means "all SO2 in the venusian atmosphere ... will disappear in 1.9 Myr unless volcanism replenishes the lost SO2"; Bullock & Grinspoon 2001, doi:10.1006/icar.2000.6570, as quoted by a later paper, a lifetime "ten times longer". | The legacy's "about 1 Myr, from memory" is wrong: it is 1.9 Myr. 1.5 days / 1.9 Myr = 2.2e-9 (user's ruling): `WET_SO2_SHARE` = 2.2e-9, `Calibration:` (the wet lifetime is 1 to 3 days at second hand). State that Bullock & Grinspoon 2001 would give 2e-10 (a dry lifetime ten times longer), and that Earth's SO2 ends under 1e-6 bar at either. |
| 295-307 | `DRY_COLUMN_BAR` | 10 bar | CALIBRATION | Mars SO2: Krasnopolsky 2012, Icarus 217, 144, doi:10.1016/j.icarus.2011.10.019, "Search for methane and upper limits to ethane and SO2 on Mars" (title and venue confirmed; the 0.3 ppb figure not read). The photochemical scaling of the legacy comment (a sink per unit area, a lifetime that grows with the column) is the legacy's own reasoning, not a read result. Venus: 130 +/- 50 ppmv, secondhand (above). | Keep, `Calibration:` on Venus and Mars together; the doc comment names what was not reached. |

## Part 7: the cosmic shoreline (`atmosphere.rs` 126-146, 288-320)

What Zahnle & Catling 2017 print (ApJ 843, 122, doi:10.3847/1538-4357/aa7846,
arXiv:1702.03386, read in full):

- Abstract: "The dividing line goes at I proportional to v_esc^4" (the
  exponent only).
- Figure 1 caption: "The simple I proportional to v_esc^4 power law bounding
  the cosmic shoreline is drawn by eye." The insolation `I` is relative to
  Earth's.
- Section 3, eq. 26-27: the cumulative XUV scales as `L_xuv proportional to
  L_star^0.4`, so `I_xuv = (a_E / a)^2 (L_star / L_sun)^0.4 = I (L_star /
  L_sun)^-0.6`, "with respect to a model of the total cumulative XUV
  radiations emitted by the ancient Sun, including the early saturated
  phase". Figure 2 caption: "The I_xuv proportional to v_esc^4 line is drawn
  by eye"; the Earth's own XUV fluence is a reconstruction and the
  uncertainties are larger.
- Section 9 (uncertainty): the isothermal approximation "might overestimate
  v_esc by 15 % but might underestimate it by 30 % or more"; the
  insolation uncertainty is "of the order of +/-60 %".
- Section 10 (conclusions): whether the shoreline is broad or narrow is
  left open ("we do not know if the shoreline is broad or narrow").

No equation, no constant and no velocity at which the line crosses Earth's
fluence appears in the text. A normalisation could only be read off the
figures, which is not a number the paper prints.

| legacy line | name | value | verdict | source read | consequence |
| --- | --- | --- | --- | --- | --- |
| 126-133 | `SHORELINE_V_KM_S` | 6.5 km/s at 1 Earth XUV | CALIBRATION | Above: the exponent 4 is read (abstract, figure 2), the position of the line is "drawn by eye". `xuv_fluence` relative to Earth is the paper's normalisation, so the unit is right. | Keep 6.5, `Calibration:`; the exponent 4 is `Source:`. Say the position was not read off the figure (not attempted: it would be a read of a drawn line, no better than the calibration). The legacy says Mars is near the line; the paper's Figure 1 and 2 place it at the shoreline: the text of the paper does not print Mars's coordinates. |
| 135-141 | `SHORELINE_STEEPNESS` | 6.0 | CALIBRATION | Section 10 of the paper: "we do not know if the shoreline is broad or narrow". The legacy's targets (Titan keeps most, Mars under 1 %) are the legacy's own. | Keep; state "no width in the paper". |
| 143-146 | `UNMAGNETISED_ESCAPE` | 2.0 | CALIBRATION | Out of the scope (non-thermal loss, moons track, #344). Zahnle & Catling 2017 section 6 (solar-wind erosion of Mars: "erodes roughly its own mass in martian atmosphere") is the neighbouring read but gives no factor. | Keep, `Calibration:`, tied to #344. |

## Open questions

1. **Ice volatiles**: set (part 1). Mumma & Charnley 2011's own tables
   remain unread; Biver et al. 2022 stands in.
2. **Primary sources not reached**: Mumma & Charnley 2011, Stevenson et
   al. 1983, Lay et al. 2008 and Nimmo 2015 (the 5 to 15 TW), Seinfeld &
   Pandis 2016, McDonough 2003 and Palme & O'Neill 2014, Kite & Ford 2018
   and Noack et al. 2016, Lillis et al. 2013, Biggin et al. 2015.
3. **`RECYCLED_UNDER_PLATES`** (0.63) sits above what Kelemen & Manning
   2015 suggest for carbon; revisit with the carbonate thermostat.
4. **The IGRF g10** to state Earth's equatorial dipole as read (the
   0.26 mT cross-check gives 30.0 microtesla from the paper's own number).
5. **The taus and Nusselt numbers** are rechecked in the port against
   their targets with `cp = 840`.

## Sources

Read (text extracted):

- Zahnle, K. J. & Catling, D. C. 2017, ApJ 843, 122,
  doi:10.3847/1538-4357/aa7846 (arXiv:1702.03386).
- Owen, J. E. & Wu, Y. 2017, ApJ 847, 29, doi:10.3847/1538-4357/aa890a
  (arXiv:1705.10810).
- Christensen, U. R., Holzwarth, V. & Reiners, A. 2009, Nature 457, 167,
  doi:10.1038/nature07626.
- Christensen, U. R. 2010, Space Sci. Rev. 152, 565,
  doi:10.1007/s11214-009-9553-2.
- Anderson, B. J. et al. 2011, Science 333, 1859,
  doi:10.1126/science.1211001.
- Kite, E. S., Manga, M. & Gaidos, E. 2009, ApJ 700, 1732,
  doi:10.1088/0004-637X/700/2/1732 (arXiv:0809.2305).
- Biver, N., Dello Russo, N., Opitom, C. & Rubin, M. 2022, "Chemistry of
  comet atmospheres", Comets III, arXiv:2207.04800 (Table 3, sections
  4.1.1 and 4.3.2).
- Rubin, M. et al. 2019, MNRAS 489, 594, doi:10.1093/mnras/stz2086
  (arXiv:1907.11044).
- Wang, H. S., Lineweaver, C. H. & Ireland, T. R. 2018, Icarus 299, 460,
  doi:10.1016/j.icarus.2017.08.024 (arXiv:1708.08718).
- Johnson, B. & Goldblatt, C. 2015, Earth-Sci. Rev. 148, 150,
  doi:10.1016/j.earscirev.2015.05.006 (arXiv:1505.03813).
- Charette, M. A. & Smith, W. H. F. 2010, Oceanography 23(2), 112,
  doi:10.5670/oceanog.2010.51.
- Bockelee-Morvan, D. 2011, IAU Symp. 280, 261 (ADS 2011IAUS..280..261B).

Abstract, record or secondhand:

- Mumma, M. J. & Charnley, S. B. 2011, Ann. Rev. Astron. Astrophys. 49, 471,
  doi:10.1146/annurev-astro-081309-130811 (abstract).
- Marty, B. 2012, Earth Planet. Sci. Lett. 313-314, 56,
  doi:10.1016/j.epsl.2011.10.040 (abstract).
- Goldblatt, C. et al. 2009, Nature Geosci. 2, 891, doi:10.1038/ngeo692
  (abstract).
- Fegley, B. & Prinn, R. G. 1989, Nature 337, 55, doi:10.1038/337055a0
  (abstract, quoted).
- Bullock, M. A. & Grinspoon, D. H. 2001, Icarus 150, 19,
  doi:10.1006/icar.2000.6570 (as quoted).
- Lay, T., Hernlund, J. & Buffett, B. A. 2008, Nature Geosci. 1, 25,
  doi:10.1038/ngeo.2007.44 (as quoted).
- Nimmo, F. 2015, Treatise on Geophysics 8, 27,
  doi:10.1016/B978-0-444-53802-4.00139-1 (as quoted).
- Nimmo, F. & Stevenson, D. J. 2000, JGR Planets 105, 11969,
  doi:10.1029/1999JE001216 (abstract).
- Weiss, B. P. & Tikoo, S. M. 2014, Science 346, 1246753 (abstract, as
  quoted); Tikoo, S. M. et al. 2017, Science Advances 3, e1700207
  (as quoted).
- Lillis, R. J. et al. 2013, Icarus (as quoted); Mittelholz, A. et al.
  2020, Science Advances (title and abstract, as quoted).
- Bono, R. K. et al. 2019, Nature Geosci. 12, 143,
  doi:10.1038/s41561-018-0288-0 (as quoted); Biggin, A. J. et al. 2015,
  Nature 526 (title).
- Kelemen, P. B. & Manning, C. E. 2015, PNAS 112, E3997,
  doi:10.1073/pnas.1507889112 (as quoted).
- Marcq, E. et al. 2008 and Arney, G. et al. 2014 (the 130 +/- 50 ppmv, as
  quoted by an A&A paper, doi:10.1051/0004-6361/202140837).
- Foley, B. J., Bercovici, D. & Landuyt, W. 2012, Earth Planet. Sci. Lett.
  331-332, 281, doi:10.1016/j.epsl.2012.03.028; Stern, R. J., Gerya, T. &
  Tackley, P. J. 2018, Geosci. Front. 9, 103,
  doi:10.1016/j.gsf.2017.06.004; Korenaga, J. 2010, ApJ 725, L43,
  doi:10.1088/2041-8205/725/1/L43 (records confirmed).
- Noack, L. et al. 2016, Icarus 277, 215, doi:10.1016/j.icarus.2016.05.009
  (record).
- Moore, W. B. & Webb, A. A. G. 2013, Nature 501, 501,
  doi:10.1038/nature12473; Lainey, V. et al. 2009, Nature 459, 957,
  doi:10.1038/nature08108; Christensen, U. R. 2006, Nature 444, 1056,
  doi:10.1038/nature05342; Kite, E. S. & Ford, E. B. 2018, ApJ 864, 75,
  doi:10.3847/1538-4357/aad6e0; Krasnopolsky, V. A. 2012, Icarus 217, 144,
  doi:10.1016/j.icarus.2011.10.019 (records confirmed through Crossref).

Not reached: Stevenson, D. J., Spohn, T. & Schubert, G. 1983, Icarus 54,
466, doi:10.1016/0019-1035(83)90241-5; Seinfeld, J. H. & Pandis, S. N.
2016, Atmospheric Chemistry and Physics, 3rd ed.; McDonough, W. F. 2003,
Treatise on Geochemistry 2.15; Palme, H. & O'Neill, H. St. C. 2014,
Treatise on Geochemistry 3.1.
