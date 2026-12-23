# Study: the surface cover and the liquids, audit for planet PR 2d-2

> Written 2026-11-24 for planet model PR 2d-2, "the surface" (design
> `docs/superpowers/specs/2026-11-23-planet-model-pr2d-design.md`, track
> #602). PR 2d-2 ports from `legacy-final` (`planet/albedo.rs` and
> `planet/climate.rs`) the surface cover (`Cover`, `cover`,
> `ocean_fraction`, `ice_line_share`, `frost_cover`) and the liquids
> (`liquid`, `sea_freezes_k`, `methane_condenses`,
> `hydrocarbon_freezes_k`, `ethane_boils_k`, `nitrogen_vapour_bar`,
> `frost`, `frozen_share`, `melting`). The audit of the 2d scope found
> many of their numbers "from memory" or "not checked". This study
> settles each one before any code. The reader's article is
> `docs/science/planet-atmospheres.md` (sections *Cold trap*, *Volcanic
> SO₂*, *Methane*, *Bond albedo*, *Water vapour*, *Surface liquid*).

## Purpose and method

Eleven questions from the design's audit table (rows 2d-2): the N₂ and
SO₂ frost curves and the α–β transition of N₂, the methane share of a
Titan sea, the five surface albedos, the pressure that shields a
regolith, the ice line, the ice sheet and the ocean share, the relative
humidity, the lava threshold and ethane's constants, Titan's ground
albedo (issue #656), and the volcanism the snowball chance reads. The
project's rule applies: no value from memory; a value no source sets is
a labelled calibration with what was searched.

What "reached" means here, per source:

- **Read, full text**: Lisse et al. 2021 (arXiv:2009.02277, appendix
  Table 2); Tegler et al. 2019 (arXiv:1905.13250); Giles et al. 2024
  (arXiv:2405.19253); Glein & Shock 2013 (the author's copy); Lora &
  Ádámkovics 2017 (arXiv:1610.06277); Fretwell et al. 2013 (Bedmap2,
  open); Charette & Smith 2010 (open); Buratti et al. 2017
  (arXiv:1604.06129); Budyko 1969 (Tellus, open); North, Cahalan &
  Coakley 1981 (a course copy); Kite et al. 2016 (arXiv:1606.06740);
  Schröder & Keller 2008 (arXiv:1702.00653); Bailey, Ahlsved & Meadows
  2011 (arXiv:1102.2554).
- **Read, abstract** (OpenAlex, PubMed): Payne 1972; Jin et al. 2004;
  Henderson-Sellers & Wilson 1983; Warren 1982; Perovich et al. 2002;
  Hillier et al. 1990; Plaut et al. 2007; Manabe & Wetherald 1967; Dai
  2006; Niemann et al. 2010; Hamano, Abe & Genda 2013.
- **Data pages read**: NIST Chemistry WebBook (nitrogen, sulphur dioxide,
  ethane: phase-change data); NASA NSSDC fact sheets (Earth, Moon,
  Mercury, Mars); NSIDC sea ice pages; the konrad and climlab
  documentation (Manabe & Wetherald's profile as code).
- **Closed, not read**: Fray & Schmitt 2009 (the HAL record links an
  ISTEX copy behind a login; Crossref, OpenAlex and Semantic Scholar
  have no abstract); Scott 1976; Lipiński et al. 2007 and Kemp & Kemp
  1979 (the α–β transition, publishers refuse scripts); North 1975a and
  1975b and the full text of Manabe & Wetherald 1967 (AMS refuses
  scripts); Tan, Kargel & Marion 2013; Niemann et al. 2005; Tomasko et
  al. 2005.

Derived numbers (computed here from the sources' values) are marked
"derived".

## Findings

### 1. N₂ frost curve and the α–β transition

Legacy: Fray & Schmitt 2009's fits "as Lisse et al. 2021 reproduce
them", the phases "read off the curves (the paper itself was not
read)", and `NITROGEN_ALPHA_BETA_K` 35.61 K "(Scott 1976; from memory,
not checked)".

Fray & Schmitt 2009 could not be read: closed, no abstract in any index.
Their Table 2 was read again in Lisse et al. 2021's arXiv copy (appendix
Table 2, "Coefficients of the polynomials of extrapolations ln(Psat) =
A0 + ∑ Ai/Ti, from Fray & Schmitt 2009"); B. Schmitt is a co-author of
Lisse et al. The coefficients, `ln(p / 1 bar) = Σ Aᵢ / Tⁱ`:

| Fit | A₀ | A₁ (K) | A₂ (K²) | A₃ (K³) | A₄ (K⁴) | A₅ (K⁵) |
| --- | --- | --- | --- | --- | --- | --- |
| `N2-1` (α, read off) | 12.40 | −807.4 | −3926 | 62 970 | −463 300 | 1 325 000 |
| `N2-2` (β, read off) | 8.514 | −458.4 | −19 870 | 480 000 | −4 524 000 | 0 |

Validity ranges and phase labels: not reached (they are in Fray &
Schmitt's own table). Lisse et al. say only that the compendium spans
measurements "from 10 to 300 K for the candidate ices". The phases are
read off the values (derived):

| T (K) | `N2-1` (bar) | `N2-2` (bar) |
| --- | --- | --- |
| 20 | 8.5e-15 | 8.9e-15 |
| 30 | 3.9e-8 | 5.9e-8 |
| 35.61 | 4.83e-6 | 4.97e-6 |
| 37.2 | 1.45e-5 | 1.36e-5 |
| 50 | 7.6e-3 | 4.1e-3 |
| 63.14 | 0.317 | 0.1215 |

`N2-2` meets NIST's triple point (0.1253 bar, Angus, de Reuck et al.
1979; 0.1252, Jacobsen, Stewart et al. 1986; NIST WebBook read) within
3 %, `N2-1` misses it by a factor 2.5: `N2-2` is the warm (β) phase.
Their slopes give 6.7 to 7.0 kJ/mol over 36 to 60 K (`N2-2`) and 7.6
kJ/mol over 20 to 35 K (`N2-1`) (derived). The two raw fits are 2.8 %
apart at 35.61 K (4.83e-6 against 4.97e-6 bar, derived).

The transition: Scott 1976 is closed. Tegler et al. 2019 (arXiv, read):
"In pure N2, this α β transition occurs at 35.61 K (Scott 1976)". The
metrological value of Lipiński et al. 2007 (Int. J. Thermophys. 28,
1904), 35.620 K with an expanded uncertainty of 8 mK, was seen only in
a search engine's summary of its abstract (not counted as read). NIST
ITS-90's fixed-point database lists Kemp & Kemp 1979 (Metrologia 15,
87) for the transition, its value field empty.

Also read on the NIST WebBook: nitrogen's Antoine fit over the liquid,
`log₁₀ p = 3.7362 − 264.651 / (T − 6.788)`, 63.14 to 126 K (Edejer &
Thodos 1967), which `nitrogen_vapour_bar` uses: confirmed.

**Final:** the two fits as above (`Source:` Fray & Schmitt 2009 through
Lisse et al. 2021, Table 2), β (`N2-2`) from the triple point (63.14 K,
0.1253 bar, `Source:` NIST) down to 35.61 K, α (`N2-1`) below, each
pinned to the curve above it, and under 10 K the α slope carried on
(legacy's floor, a `Definition:` of the extrapolation). The pinning
moves each fit: β is scaled by about 3.1 % (0.1253 / 0.1215 bar), and
α, pinned to that scaled β at 35.61 K (5.13e-6 bar), moves by about
6.1 % from its raw 4.83e-6 bar (derived); the 2.8 % above is only the
gap between the raw fits. `NITROGEN_ALPHA_BETA`
35.61 K, `Source:` Scott 1976 as quoted by Tegler et al. 2019.

### 2. SO₂ frost curve

Legacy: triple point 197.64 K and 0.0167 bar (Giauque & Stephenson
1938, NIST, checked) and Wagman 1979's `P = 1.516e8 exp(−4510 K / T)`
bar through Giles et al. 2024 (checked), anchored at the triple point;
Fray & Schmitt's table "not read".

Read again: the NIST WebBook (triple point 197.64 ± 0.05 K, 0.0167 ±
0.000067 bar; no sublimation data below it, only Stull 1947's Antoine
fit from 177.7 K) and Giles et al. 2024, eq. 1 (Wagman's form, used for
Io's frost). Fray & Schmitt's `SO2-1`, as Lisse et al. print it: 15.60,
"−3.5.08x10+3", −9.401e4, 4.152e6, −6.946e7. The typo reads as −3508:
that puts the fit's triple-point pressure at 0.0172 bar (−3580 would
give 0.0119) (derived).

| T (K) | `SO2-1` (bar) | Wagman (bar) | Wagman anchored at the triple point |
| --- | --- | --- | --- |
| 106 | 1.1e-10 | 5.0e-11 | |
| 115 | 2.8e-9 | 1.4e-9 | 1.3e-9 |
| 150 | 1.9e-5 | 1.3e-5 | |
| 197.64 | 0.0172 | 0.0186 | 0.0167 |

`SO2-1`'s enthalpy is 35 to 37 kJ/mol over 110 to 190 K, Wagman's 37.5
(derived). The two differ by a factor 2 at Io's temperatures, which is
2 K of frost temperature (`T² ln 2 / 4510 K`, derived), under the
spread of Io's observed 106 to 117 K.

**Final:** keep legacy's curve (`Source:` Wagman 1979 through Giles et
al. 2024; triple point `Source:` Giauque & Stephenson 1938 via NIST),
the curve Io's atmosphere is read with. Range: Wagman's fitting range
not reached (an NBS report); the curve is used below the triple point.

### 3. The methane share of a Titan sea

Legacy: `SEA_METHANE_SHARE` 0.5, "Glein & Shock 2013 … and Tan, Kargel
& Marion 2013 … find 0.5 to 0.7 … from the plan, not checked", the low
end because "Titan's air near its surface holds 45 to 50 % of pure
methane's saturation (Niemann et al. 2005 … from memory, not checked)".

The constant does two things through Raoult's law: it is the air's
methane over a sea as a share of pure methane's saturation (a relative
humidity) and the sea's methane mole fraction.

- **The air (measured).** Niemann et al. 2010 (abstract, which
  supersedes the 2005 paper): methane mole fraction "(5.65 ± 0.18) ×
  10⁻² near the surface (6.7 km to the surface)". At Titan's 1.467 bar
  and 93.65 K (Fulchignoni et al. 2005, as `docs/science/atmospheres.md`
  cites them) that is 0.0829 bar against pure methane's 0.1689 bar
  (the rewrite's `science::volatiles` curve): a relative humidity of
  0.49 ± 0.02 (derived; 0.47 to 0.51 over the GCMS error and 93.65 to
  93.8 K). Lora & Ádámkovics 2017 (read): the GCMS "measured a
  near-surface relative humidity of roughly 50% near the equator
  (Niemann et al., 2010)", an equatorial site "considered largely a
  desert".
- **The sea (models).** Glein & Shock 2013 (full text), § 5: under
  the Huygens air "polar lakes and seas would have equilibrium
  compositions on the mole scale of 62.4% CH4, 22.9% C2H6, 12.4% N2,
  and 2.3% C3H8"; 63 to 77 % if the lakes buffer the air; ethane-rich
  (about 70 % ethane) if the polar air holds 2 % methane. Their Table 4
  at 6 % methane: Lunine 1985 50 %, Thompson 1985 50.1 %, Dubouloz et
  al. 1989 55 %, Cordier et al. 2009 7.3 % (which they doubt), Tan et
  al. 2013 31.76 % (93.7 K), GERG and their MVL 68.1 % (90.69 K).

**Final:** 0.5, `Source:` the Huygens near-surface relative humidity
(Niemann et al. 2010, derived 0.49 ± 0.02). As a sea composition it
lies inside the published models' range (0.32 to 0.68); the model's
Titan sea (half methane, 19 % N₂, 31 % ethane) holds more ethane than
Glein & Shock's. Departure: a non-ideal sea holds more methane than its
air's humidity (Raoult's law ties them); the Huygens site is drier than
the polar seas.

### 4. Surface albedos

| Cover | Legacy | Source read | Final, prefix |
| --- | --- | --- | --- |
| Ocean | 0.06, Payne 1972 "from memory" | Payne 1972, abstract: "0.061±0.005 for heavily overcast skies … indicating isotropic radiance distribution"; clear sky 0.03 (high sun) to 0.45 (sun under 10°). Jin et al. 2004 abstract: a look-up table, no single value | 0.06, `Source:` Payne 1972: the albedo under isotropic light is the one averaged over every angle |
| Bare land (with an air) | 0.25, calibration on Mars's Bond 0.25 | NASA Mars fact sheet: Bond 0.250. Henderson-Sellers & Wilson 1983, abstract: no value | 0.25, `Calibration:` (kept) on Mars |
| Regolith (airless) | 0.11, "calibration on the Moon (0.11) and Mercury (0.09)" | NASA fact sheets: Moon 0.11, Mercury 0.068 | 0.11, `Source:` the Moon's Bond albedo; Mercury 0.04 too bright (departure) |
| Water ice and snow | 0.6, calibration "from memory" | NSIDC: "Sea ice reflects 50 to 70 percent of the incoming energy". Perovich et al. 2002, abstract: dry snow on sea ice 0.8-0.9, bare white ice 0.65, 0.4 on average with melt ponds. Warren 1982, abstract: no broadband value | 0.6, `Calibration:` (kept), the middle of NSIDC's range, under snow |
| N₂, CH₄, CO₂ frost | 0.75, calibration on Triton "about 0.75" and Pluto 0.72 ± 0.07 | Hillier et al. 1990, abstract: Triton 0.82 ± 0.05 (0.41-0.56 µm), emissivity 0.59 ± 0.16 at 37.5 K. Buratti et al. 2017 (read): Pluto "preliminary" 0.72 ± 0.07 | 0.75, `Calibration:` (kept), **flagged**: 1.4 σ under Triton's |

Legacy's `REGOLITH_ALBEDO` doc also cited Hapke 2001 for space
weathering, which is not a number. Legacy's DOI for Buratti et al. 2017
(10.1016/j.icarus.2016.07.012) is that of an unrelated MSL paper; the
right one is 10.1016/j.icarus.2016.11.012.

**The frost albedo flag.** Triton's measured Bond albedo is 0.82 ±
0.05, not the 0.75 legacy remembered. With the disc all frost, the
model's Triton reflects 0.75; its temperature (37.2 to 37.6 K over the
census, against the 14 µbar Voyager measured) rests on the pair 0.75
and `N2_ICE_EMISSIVITY` 0.89, itself a calibration on Triton.

**The 14 µbar.** Voyager 2's radio occultation of 25 August 1989 first
gave "1.6 ± 0.3 pascals" at the surface, with an isothermal 48 ± 5 K
and surface ices at 38 K (Tyler et al. 1989, abstract read through
Crossref); Gurrola 1995 (Stanford PhD thesis, not reached) refined it
to 14 ± 1 µbar, the value Sicardy et al. 2024 quote, citing both
("The Radio Science Subsystem (RSS, Tyler et al. 1989; Gurrola 1995)
occultation provided a surface pressure of psurf = 14 ±1 µbar"; read,
arXiv:2402.02476). The test `TRITON_FROST_BAR` (1.4e-5 bar) cites
that chain; the 37.2 K it is read at is where the β-N₂ curve puts it,
not a measured temperature. Hillier
et al. need 0.59 for the emissivity at 0.82. Raising the albedo to 0.82
alone would cool the model's Triton; the pair can only be refitted with
the climate, in 2d-3. Pluto (0.72 ± 0.07) holds 0.75.

### 5. The pressure that shields a regolith

Legacy: `SHIELD_BAR` 1e-4 bar, "Calibration, no source: any value
between the exospheres of Mercury and the Moon (under 1e-12 bar) and
Mars's 6 mbar gives both their albedos".

Searched and not found: a surface pressure or gas column above which an
air shields a surface from the solar wind and micrometeoroids. The
space-weathering studies returned (lunar sputtering and porosity,
nanophase iron from impacts and the solar wind) treat airless bodies.

**Final:** 1e-4 bar, `Calibration:` (kept), with that section.

### 6. The ice line

Legacy: `ICE_LINE_K` −5 °C (calibration: "Budyko 1969 takes −10 °C and
other energy-balance models 0 °C"), `ICE_LINE_CONTRAST_K` 42 K "from
North 1975's fit of Earth (`T₂ = −28 K` …, from memory, not checked)",
`ice_line_share` `1 − √clamp(1/3 + (T − T_ice)/ΔT)`.

- Budyko 1969 (full text): the ice cover extends "in accordance with the
  extension of the surface area with temperature equal to or lower than
  the temperature observed now at 72°N", the mean latitude of the
  Arctic's ice edge; albedo 0.62 on the ice, 0.50 at its edge. The text
  gives no temperature in degrees.
- North, Cahalan & Coakley 1981 (full text), the review by the author of
  North 1975: Budyko's rule as "T(x_s) = T_s = −10°C" (their eq. 15),
  and Earth's annual mean as `T(x) = T₀ + T₂ P₂(x)`: "By taking the
  observed value for T₂ (−28.0°C) we compute D = 0.649 W m⁻² °C⁻¹".
  With `P₂ = (3x² − 1)/2`, `T = T₀ − 42 K (x² − 1/3)` (derived).
- North 1975a (J. Atmos. Sci. 32, 1301) and 1975b (32, 2033): not
  reached.

The share colder than `T_ice` on a disc uniform in `x = sin(latitude)`
is `1 − x_s` with `x_s² = 1/3 + (T_mean − T_ice)/ΔT`: a definition,
given the profile.

Earth at 288 K (derived): −10 °C keeps 3.8 % of the disc under ice,
−5 °C 10.2 %. Earth's ice: Antarctica with its shelves 13.92e6 km²
(Bedmap2, Table 7), 2.7 % of the surface; sea ice on "about 34 million
square kilometers … (about 9 percent)" of the ocean "at some point
during the year" (NSIDC), 6.7 % of the surface (derived); Greenland not
read. About a tenth, which −5 °C gives.

**Final:** `ICE_LINE_CONTRAST_K` 42 K, `Source:` North et al. 1981
(`−3/2 T₂`, derived); `ice_line_share`, `Definition:` given that
profile; `ICE_LINE_K` −5 °C, `Calibration:` (kept) on Earth's ice and
seasonal sea ice, a tenth of its disc, against Budyko's −10 °C for the
permanent cap. Departure: one contrast for every planet (rotation and
transport not modelled).

### 7. Ice sheets and the ocean share

- `ICE_SHEET_KM`, legacy 1.5 km ("Antarctica's averages about 2 km,
  Greenland's 1.7 km … Mars's polar layered deposits 1 to 3 km … from
  memory"). Bedmap2 (Fretwell et al. 2013, full text, Table 7): mean
  thickness 1937 m with the ice shelves, 2126 m without; area 13.924e6
  km². Plaut et al. 2007 (abstract): Mars's south polar layered
  deposits sounded to "more than 3.7 kilometers", 1.6e6 km³, "a global
  water layer approximately 11 meters thick"; mean thickness and area
  not in the abstract. **Final: 1.94 km, `Source:` Bedmap2** (was a
  value from memory). The thickness alone makes a
  nearly dry body whiten 1.5 / 1.94 = 0.77 of the disc it did; the reach
  also changes density, from legacy's 1000 kg/m³ of liquid to ice Ih's
  917 kg/m³ (addendum on the 2d-2 fix wave), so it whitens
  `1500 · 1000 / (1940 · 917) = 0.84` of it, about 16 % less (derived).
- `EARTH_OCEAN_FRACTION` 0.71. Charette & Smith 2010 (full text, Table
  1, "This study"): 361.84e6 km² of ocean; Earth's area 510.06e6 km²
  (`4π` × 6371.000 km², NASA Earth fact sheet): 0.709 (derived).
  **Final: 0.71, `Source:`.**
- `ocean_fraction`, `1 − exp(−k oceans)` with `k = −ln(1 − 0.71)`:
  legacy already labelled it "a fit". Searched and not found: a law from
  a water inventory to the sea-covered share (it follows a hypsometry the
  planet model does not draw; Cowan & Abbot 2014 belong to 2d-4's
  study). **Final: `Calibration:` (kept)** on Earth's one ocean.
  *Note of 2026-12-23 (#774, PR #1450, system engine 101):* the fit now
  reads the water against the basins' capacity (study 27, section 4):
  `1 − exp(−k x)` with `x = oceans · 3.7 / capacity`. `k` and Earth's
  share are unchanged; another body's share follows its size and gravity.
- `OCEAN_LAYER_KM` is not ported: the rewrite derives it from
  `science::habitable::OCEAN_MASS`.

### 8. Relative humidity

Legacy: 0.77, "the fixed 77 % of Manabe & Wetherald 1967 … their surface
value; from memory, not checked".

- Manabe & Wetherald 1967: the abstract (read) gives no value; the full
  text refused scripts. The value as code: konrad's `Manabe67`,
  "Relative humidity model following Manabe and Wetherald (1967)", with
  `rh_surface=0.77` and `rh_surface * (p / p[0] - 0.02) / (1 - 0.02)`;
  climlab's `FixedRelativeHumidity(relative_humidity=0.77)`.
- Dai 2006 (J. Climate 19, 3589, abstract): surface RH "with a mean
  value of 75%–80% over most oceans in all seasons and 70%–80% over most
  land areas", from over 15 000 stations and ships, 1976-2005.

**Final:** 0.77, `Source:` Dai 2006 (the measured surface value over
the oceans), Manabe & Wetherald's value read through the two codes.

### 9. Lava and ethane

- `LAVA_K`, legacy 1400 K, "the basalt solidus, … the threshold of Kite,
  Fegley, Schaefer & Gaidos 2016 … value from the plan, not checked
  against the paper". Kite et al. 2016 (full text): planets with
  "substellar equilibrium temperatures hot enough to melt peridotite
  rock" are counted as `T_ss` > 1673 K (footnote 1); the magma pool's
  edge, where the melt locks up: "Katz et al. (2003) recommends a
  parameterization that yields 1673 K for T_lo" (KLB-1 peridotite,
  appendix). 1400 K appears only as the low end of their vapour-pressure
  fit, "1400K < T < 2800K" (eq. 12), and of their figures. The paper
  gives no basalt solidus. **Final: 1673 K, `Source:` Kite et al.
  2016** (a change of value: fewer bodies are lava worlds). Kite et al.
  set 1673 K on the substellar temperature `T_ss`; the model compares it
  with the body's mean surface temperature, as legacy did, which is
  colder than `T_ss` and so counts fewer lava worlds still. Comparing
  with the substellar temperature is issue #675.
- Water over magma: Hamano, Abe & Genda 2013 (abstract, PubMed): "on a
  type II planet, which is formed inside the critical distance, a magma
  ocean can be sustained for longer, even with a larger initial amount
  of water", until hydrodynamic escape dries it. A magma ocean can lie
  under steam; the model's rule (water on top: never a lava world)
  shows the steam, not the magma. Stated as such.
- Ethane (NIST WebBook, phase change data, read): `T_boil` 184.6 ± 0.6
  K (average of 23 values); `Δ_vap H` 14.703 kJ/mol at 184.1 K (Witt &
  Kemp 1937); `T_c` 305.3 ± 0.3 K (average of 41 of 46 values); triple
  point 90.341 K (Atake & Chihara 1976, the fusion entry; the WebBook's
  own average 91 ± 6 K); fusion 0.583 kJ/mol at 90.341 K and the
  solid-to-liquid enthalpy 2.79 kJ/mol at 89.5 K (Domalski & Hearing
  1996). **Final:** 184.6 K, 14.7 kJ/mol, 305.3 K, `Source:` NIST
  (legacy's values, now read); 90.4 K (Lemmon et al. 2013, legacy's,
  checked then) and 2.79 kJ/mol stay. Legacy uses no methane–ethane
  eutectic constant: its liquidus is Schröder–van Laar's with
  `METHANE_EXCESS_W_OVER_R` (a calibration already labelled).

### 10. Titan's ground albedo (issue #656)

**No sourced broadband ground albedo of Titan exists in what was
found.** What exists is spectral and local:

- Huygens DISR at the landing site: Tomasko et al. 2005 (not reached),
  as Bailey, Ahlsved & Meadows 2011 (read) smooth it, "decreasing from
  about 0.2 at 0.8 µm to 0.08 at 1.7 µm"; Schröder & Keller 2008 (read)
  find a "significantly higher overall reflectance" under the lamp,
  which they attribute to the opposition surge at phase angles under a
  degree, and concede that Tomasko et al. 2008's lower reflectance
  "better meets the expectations".
- Disc-wide, through the methane windows: 0.108 ± 0.009 at 1.6 µm and
  0.096 across the 2 µm window (Bailey et al. 2011, Table 4 and § 7).

How directly it maps to a broadband ground albedo: poorly. A broadband
value would weight these by the spectrum of the light that reaches the
ground under the haze and the methane, which the model does not
compute; the landing site is one spot of the equatorial dark terrain's
edge. The values bracket 0.1 to 0.2, under the model's soil (0.25) that
Titan's ground takes. The refit of #656 stays open.

### 11. Volcanism for the snowball chance

Legacy: `snowball_chance = d / (d + SNOWBALL_WARM_BAR · v / v⊕)` with
`v = interim::volcanism(flux, regime)`: `0.5 √(F / 0.087 W/m²)`, 1 for
a heat pipe, halved under a stagnant lid; `v⊕` the same at Earth's
0.087 W/m² under plates (0.5). The rewrite's law,
`science::relief::volcanoes::volcanic_intensity(flux)`, is `0.5 (F /
F⊕)^k`, `k = ln 2 / ln(2.5 / 0.087) = 0.206`, capped at 1, with
`EARTH_HEAT_FLUX` 0.087 W/m² (`Source:` Pollack et al. 1993),
`HEAT_PIPE_FLUX` 2.5 W/m² (`Source:` Moore & Webb 2013) and
`EARTH_VOLCANIC_INTENSITY` 0.5 (`Calibration:`). It knows no regime.

The rate `v / v⊕` the chance can read (derived):

| F / F⊕ | Legacy, plates | Legacy, stagnant lid | Rewrite intensity ratio |
| --- | --- | --- | --- |
| 0.25 | 0.50 | 0.25 | 0.75 |
| 0.5 | 0.71 | 0.35 | 0.87 |
| 1 | 1 | 0.5 | 1 |
| 2 | 1.41 | 0.71 | 1.15 |
| heat pipe | 2 | | 2 (capped at 2.5 W/m² and above) |

Options, for 2d-3 to choose with its refit of `SNOWBALL_WARM_BAR`:

- **A.** `volcanic_intensity(F) / EARTH_VOLCANIC_INTENSITY`, no regime
  term: one code path with the map's volcanism; a lid and plates at the
  same flux outgas alike. Flatter than legacy: a planet at half Earth's
  flux snowballs less often.
- **B.** A, times the regime's outgassing share against plates'
  (`science::outgassing::LID_SHARE / MOBILE_SHARE`, 0.2 / 0.95, both
  calibrations of study 21): the rewrite's documented regime contrast
  instead of legacy's uncited halving. Those shares are of a lifetime's
  outgassing, not of a rate.
- **C.** Legacy's rule (square root, halving): not ported, the design
  rules it out (uncited, a second code path for volcanism).

Earth itself is unchanged by any option (ratio 1), so the refit of
`SNOWBALL_WARM_BAR` (0.8 bar) moves only off-Earth planets.

## Summary

| Value | Legacy | Final | Prefix | Source, reach |
| --- | --- | --- | --- | --- |
| N₂ β fit (`N2-2`) | Fray & Schmitt via Lisse | 8.514, −458.4, −19 870, 480 000, −4 524 000; 35.61 to 63.14 K | `Source:` | Fray & Schmitt 2009, Table 2, through Lisse et al. 2021 (read); F&S closed |
| N₂ α fit (`N2-1`) | idem | 12.40, −807.4, −3926, 62 970, −463 300, 1 325 000; 10 to 35.61 K, slope carried below 10 K | `Source:` | idem |
| N₂ triple point | 63.14 K, 0.1253 bar | same | `Source:` | NIST WebBook (read) |
| `NITROGEN_ALPHA_BETA_K` | 35.61 K, from memory | 35.61 K | `Source:` | Scott 1976 (closed) as Tegler et al. 2019 quote it (read) |
| SO₂ frost curve | Wagman, 4510 K, triple point 197.64 K, 0.0167 bar | same | `Source:` | Wagman 1979 via Giles et al. 2024 (read); NIST (read); F&S `SO2-1` via Lisse twice higher at 115 K |
| `SEA_METHANE_SHARE` | 0.5 | 0.5 | `Source:` | Niemann et al. 2010 (abstract) + Fulchignoni et al. 2005: RH 0.49 ± 0.02 (derived); Glein & Shock 2013 (read): seas 0.32 to 0.68 |
| `OCEAN_ALBEDO` | 0.06 | 0.06 | `Source:` | Payne 1972 (abstract): 0.061 ± 0.005 |
| `SOIL_ALBEDO` | 0.25 | 0.25 | `Calibration:` (kept) | Mars Bond 0.250, NASA fact sheet (read) |
| `REGOLITH_ALBEDO` | 0.11 | 0.11 | `Source:` (was a calibration) | Moon Bond 0.11, NASA fact sheet (read) |
| `ICE_ALBEDO` | 0.6 | 0.6 | `Calibration:` (kept) | NSIDC 0.5-0.7 (read); Perovich et al. 2002 (abstract) |
| `FROST_ALBEDO` | 0.75 | 0.75, flagged | `Calibration:` (kept) | Triton 0.82 ± 0.05 (Hillier et al. 1990, abstract); Pluto 0.72 ± 0.07 (Buratti et al. 2017, read) |
| `SHIELD_BAR` | 1e-4 bar | 1e-4 bar | `Calibration:` (kept) | none found |
| `ICE_LINE_K` | −5 °C | −5 °C | `Calibration:` (kept) | Budyko 1969 (read), North et al. 1981 (read): −10 °C; target Earth's ice about a tenth (Bedmap2, NSIDC) |
| `ICE_LINE_CONTRAST_K` | 42 K, from memory | 42 K | `Source:` | North, Cahalan & Coakley 1981 (read): `T₂` −28.0 °C |
| `ice_line_share` form | | `1 − x_s` | `Definition:` | the profile above |
| `ICE_SHEET_KM` | 1.5 km, from memory | 1.94 km | `Source:` | Fretwell et al. 2013, Table 7 (read): 1937 m |
| `ocean_fraction` form | "a fit" | same | `Calibration:` (kept) | none found |
| `EARTH_OCEAN_FRACTION` | 0.71 | 0.71 | `Source:` | Charette & Smith 2010 (read): 361.84e6 / 510.06e6 km² |
| `RELATIVE_HUMIDITY` | 0.77, from memory | 0.77 | `Source:` | Dai 2006 (abstract): 75-80 % over oceans; Manabe & Wetherald 1967 via konrad and climlab |
| `LAVA_K` | 1400 K, not checked | 1673 K | `Source:` | Kite et al. 2016 (read): `T_ss` > 1673 K, `T_lo` 1673 K |
| `ETHANE_BOILS_K` | 184.6 K, from memory | 184.6 K | `Source:` | NIST WebBook (read), average of 23 |
| `ETHANE_L_OVER_R` | 14.7 kJ/mol / R, from memory | same | `Source:` | Witt & Kemp 1937 via NIST (read): 14.703 kJ/mol |
| `ETHANE_CRITICAL_K` | 305.3 K, from memory | 305.3 K | `Source:` | NIST WebBook (read), average of 41 |
| `nitrogen_vapour_bar` | Antoine, Edejer & Thodos | same | `Source:` | NIST WebBook (read), 63.14 to 126 K |
| Titan's ground albedo (#656) | | none | | spectral only: 0.2 at 0.8 µm to 0.08 at 1.7 µm (DISR), 0.108 at 1.6 µm (disc) |

No new calibration: the six calibrations are those legacy already
labelled (`SOIL_ALBEDO`, `ICE_ALBEDO`, `FROST_ALBEDO`, `SHIELD_BAR`,
`ICE_LINE_K`, `ocean_fraction`), each now with its searched-and-not-found
section; `REGOLITH_ALBEDO` moves from a calibration to a source. Two
values change: `ICE_SHEET_KM` 1.5 → 1.94 km and `LAVA_K` 1400 → 1673 K.

## Open questions

- `FROST_ALBEDO` and `N2_ICE_EMISSIVITY` form a pair fitted on Triton,
  whose measured Bond albedo (0.82 ± 0.05) the 0.75 misses by 1.4 σ.
  Refit both in 2d-3 (Hillier et al.'s 0.82 with their emissivity 0.59
  ± 0.16), or keep 0.75 on Pluto's 0.72 ± 0.07.
- `SO2_FROST_ALBEDO` (0.63, not in this PR's audit): Giles et al. 2024
  fit Io's frost with a Bond albedo of 0.565 (their Fig. 3).
- Fray & Schmitt 2009's validity ranges and phase labels for N₂ and
  SO₂: the paper stays closed.
- Titan's ground: a broadband albedo would need the spectrum reaching
  the ground; #656 stays open.
- The snowball's volcanism: decided, option B (addendum below); the
  refit of `SNOWBALL_WARM_BAR` stays for 2d-3.
- `FROST_LAYER` (0.02 bar, legacy's calibration on Io's old CO₂ frost):
  not studied here. Neither this study nor the PR searched a measure of
  a frost's coverage as a function of its amount; the legacy value is
  kept, with its rationale on the science page ("Calibration of
  `FROST_LAYER`"). An open gap.

## Searched and not found

- Fray & Schmitt 2009's full text or abstract (HAL to ISTEX, login).
- Scott 1976, Lipiński et al. 2007, Kemp & Kemp 1979 (closed or refused
  to scripts).
- North 1975a and 1975b, the full text of Manabe & Wetherald 1967 (AMS
  refuses scripts).
- A surface pressure that shields a regolith from space weathering.
- A planet-wide broadband albedo of bare weathered soil, and of a mix of
  sea ice and snow.
- A bolometric Bond albedo of Triton or Pluto.
- An annual-mean share of Earth's disc under ice and snow, as one
  number.
- A law from a water inventory to the sea-covered share of a planet.
- A broadband ground albedo of Titan.
- The mean thickness and area of Mars's polar layered deposits (Plaut
  et al. 2007's full text).
- A frost's coverage as a function of its amount (`FROST_LAYER`): not
  searched.

## Addendum: ice weighted by sunlight (decision of 2026-11-24)

Part 6 sets the share `1 − x_s` of the disc colder than the ice line,
and the ground albedo counted that ice by area. A polar cap receives
less light than its area: counted by area, Earth's ground came out at
0.165 against the 0.122 of CERES under clear skies, and its Bond albedo
at 0.314 against 0.29 to 0.31.

**Decision, option A.** `Cover` keeps the area shares, which the map
reads; the ground albedo counts the ice by the annual-mean insolation
`S(x) = 1 + s₂ P₂(x)`, whose mean over the disc is 1. The ice's sunlit
share is `∫_{x_s}^{1} S dx = (1 − x_s) + (s₂/2)(x_s − x_s³)` (a
definition, the integral of `P₂`). Why: it fixes the bias where it
comes from, the geometry, without refitting `ICE_LINE_K` or
`ICE_ALBEDO`, which part 6 and part 4 source or calibrate on other
data; and the coefficient has a closed form in the obliquity, so every
planet gets its own.

- **Coefficient.** Nadeau & McGehee 2021 (full text read, arXiv) write
  the annual-mean insolation of a rapid rotator as
  `Σ A₂ₙ P₂ₙ(cos β) P₂ₙ(x)` (Theorem 1.1), first terms
  `1 − (5/8) P₂(cos β) P₂(x)` (eq. 39). So `s₂ = −(5/8) P₂(cos β)`:
  −0.625 at 0°, −0.477 at 23.44°, +0.3125 at 90°. Nadeau & McGehee 2017
  (full text read, arXiv) give the same term.
- **Earth.** North's −0.482 is the same term at β = 23° (Nadeau &
  McGehee 2021, § 6.1); at 23.44° it is −0.477. At 288 K
  (`x_s = 0.898`) the cap covers 10.2 % of the area and receives 6.07 %
  of the light (derived).
- **Truncation at `P₂`.** No published error for a polar cap share was
  found; Nadeau & McGehee 2021 call the second degree "sufficient for
  Earth's obliquity" and note the slow convergence at the poles.
  Integrating their eq. (1) numerically (derived): Earth's cap receives
  5.82 %, so `P₂` overstates it by 4.4 %; by 24 % at β = 0° (`P₂`
  keeps 0.375 at the pole, the exact value is 0), by 2 % at 90°.
- **Limits, for 2d-3.** The distribution holds for a spin period much
  shorter than the year. Eccentricity scales the magnitude by
  `(1 − e²)^(−1/2)` and leaves the shape unchanged (Nadeau & McGehee
  2017, eqs. 1 and 2). A slow or tidally locked rotator has no zonal
  annual mean. Between 47° and 63° of obliquity (117° to 133°) the
  insolation has a "W" shape that the degree two misses (the degree six
  is the first to catch it).

## Addendum: volcanism for the snowball chance (decision of 2026-11-24)

Part 11 left the choice to 2d-3. It was decided with the user on
2026-11-24 while planning 2d-2, as "Volcanism, option B" of the plan:
the bare chain records `volcanic_intensity(heat_flux)`, times
`LID_SHARE / MOBILE_SHARE` (0.2 / 0.95) under a stagnant lid, with no
special case for a heat pipe (legacy set it to 1). Earth reads 0.506 and
Mars 0.079. 2d-3 divides the record by `EARTH_VOLCANIC_INTENSITY` and
refits `SNOWBALL_WARM_BAR`. The two heat-pipe thresholds (1.0 and
2.5 W/m²) disagree, so a heat pipe reads 0.83 to 1: issue #670.

## Addendum: 2d-2 fix wave (2026-11-24)

- The ice sheet's 1.94 km whitens about 16 % less of a nearly dry disc
  than 1.5 km, not 23 %, once the density of ice Ih (917 kg/m³, from
  1000 kg/m³ of liquid) is counted with the thickness (part 7).
- Earth's ground albedo with the ice weighted by sunlight is 0.1445
  (derived), 0.023 over CERES's 0.122; the 0.165 is the old, area
  figure.
- Dai 2006's DOI is 10.1175/JCLI3816.1 (Crossref: "Recent Climatology,
  Variability, and Trends in Global Surface Humidity"); JCLI3815.1 is
  another paper.

## Sources

- Bailey, J., Ahlsved, L. & Meadows, V. S. 2011, The near-IR spectrum of
  Titan modeled with an improved methane line list, Icarus,
  arXiv:1102.2554 (read).
- Budyko, M. I. 1969, The effect of solar radiation variations on the
  climate of the Earth, Tellus 21, 611, doi:10.3402/tellusa.v21i5.10109
  (read).
- Buratti, B. J. et al. 2017, Global albedos of Pluto and Charon from
  LORRI New Horizons observations, Icarus 287, 207,
  doi:10.1016/j.icarus.2016.11.012, arXiv:1604.06129 (read).
- Charette, M. A. & Smith, W. H. F. 2010, The volume of Earth's ocean,
  Oceanography 23(2), 112, doi:10.5670/oceanog.2010.51 (read).
- Dai, A. 2006, Recent climatology, variability, and trends in global
  surface humidity, J. Climate 19, 3589, doi:10.1175/JCLI3816.1
  (abstract).
- Edejer, M. P. & Thodos, G. 1967, Vapor pressures of liquid nitrogen
  between the triple and critical points, J. Chem. Eng. Data 12(2),
  206, doi:10.1021/je60033a014 (through the NIST Chemistry WebBook's
  Antoine entry for nitrogen).
- Fray, N. & Schmitt, B. 2009, Sublimation of ices of astrophysical
  interest: a bibliographic review, Planet. Space Sci. 57, 2053,
  doi:10.1016/j.pss.2009.09.011 (closed; through Lisse et al. 2021).
- Fretwell, P. et al. 2013, Bedmap2: improved ice bed, surface and
  thickness datasets for Antarctica, The Cryosphere 7, 375,
  doi:10.5194/tc-7-375-2013 (read).
- Fulchignoni, M. et al. 2005, In situ measurements of the physical
  characteristics of Titan's environment, Nature 438, 785,
  doi:10.1038/nature04314 (as `docs/science/atmospheres.md` cites it).
- Giles, R. S. et al. 2024, arXiv:2405.19253, Io's SO₂ atmosphere from
  IRTF/TEXES (read).
- Glein, C. R. & Shock, E. L. 2013, A geochemical model of non-ideal
  solutions in the methane–ethane–propane–nitrogen–acetylene system on
  Titan, Geochim. Cosmochim. Acta 115, 217,
  doi:10.1016/j.gca.2013.03.030 (read).
- Gurrola, E. M. 1995, PhD thesis, Stanford University (not reached;
  through Sicardy et al. 2024).
- Hamano, K., Abe, Y. & Genda, H. 2013, Emergence of two types of
  terrestrial planet on solidification of magma ocean, Nature 497, 607,
  doi:10.1038/nature12163 (abstract, PubMed).
- Henderson-Sellers, A. & Wilson, M. F. 1983, Surface albedo data for
  climatic modeling, Rev. Geophys. 21, 1743, doi:10.1029/RG021i008p01743
  (abstract).
- Hillier, J. et al. 1990, Voyager disk-integrated photometry of
  Triton, Science 250, 419, doi:10.1126/science.250.4979.419
  (abstract).
- Jin, Z. et al. 2004, A parameterization of ocean surface albedo,
  Geophys. Res. Lett. 31(22), doi:10.1029/2004GL021180 (abstract).
- Kite, E. S., Fegley, B., Schaefer, L. & Gaidos, E. 2016,
  Atmosphere-interior exchange on hot, rocky exoplanets, ApJ 828, 80,
  doi:10.3847/0004-637X/828/2/80, arXiv:1606.06740 (read).
- konrad documentation, `konrad.humidity.relative_humidity.Manabe67`;
  climlab documentation, `climlab.radiation.water_vapor` (read).
- Lipiński, L. et al. 2007, The α–β transition of nitrogen, Int. J.
  Thermophys. 28, 1904, doi:10.1007/s10765-007-0267-y (closed).
- Lisse, C. M. et al. 2021, On the origin and thermal stability of
  Arrokoth's and Pluto's ices, Icarus 356, 114072,
  doi:10.1016/j.icarus.2020.114072, arXiv:2009.02277 (read, appendix
  Table 2).
- Lora, J. M. & Ádámkovics, M. 2017, The near-surface methane humidity
  on Titan, Icarus, arXiv:1610.06277 (read).
- Manabe, S. & Wetherald, R. T. 1967, Thermal equilibrium of the
  atmosphere with a given distribution of relative humidity, J. Atmos.
  Sci. 24, 241, doi:10.1175/1520-0469(1967)024<0241:TEOTAW>2.0.CO;2
  (abstract).
- Moore, W. B. & Webb, A. A. G. 2013, Heat-pipe Earth, Nature 501, 501,
  doi:10.1038/nature12473 (through `science::relief::volcanoes`).
- Nadeau, A. & McGehee, R. 2017, A simple formula for a planet's mean
  annual insolation by latitude, Icarus 291, 46,
  doi:10.1016/j.icarus.2017.01.040, arXiv:1510.04542 (read).
- Nadeau, A. & McGehee, R. 2021, Approximating annual mean incoming
  solar radiation, J. Math. Anal. Appl., 125129,
  doi:10.1016/j.jmaa.2021.125129, arXiv:1810.10081 (read).
- NASA NSSDC fact sheets: Earth, Moon, Mercury, Mars (read).
- Niemann, H. B. et al. 2010, Composition of Titan's lower atmosphere
  and simple surface volatiles as measured by the Cassini-Huygens probe
  gas chromatograph mass spectrometer experiment, J. Geophys. Res. 115,
  E12006, doi:10.1029/2010JE003659 (abstract).
- NIST Chemistry WebBook, phase change data: nitrogen (C7727379),
  sulphur dioxide (C7446095), ethane (C74840) (read).
- North, G. R., Cahalan, R. F. & Coakley, J. A. 1981, Energy balance
  climate models, Rev. Geophys. Space Phys. 19, 91,
  doi:10.1029/RG019i001p00091 (read).
- NSIDC, sea ice pages ("Sea Ice"; "Quick facts about sea ice"), read
  2026-11-24.
- Payne, R. E. 1972, Albedo of the sea surface, J. Atmos. Sci. 29, 959,
  doi:10.1175/1520-0469(1972)029<0959:AOTSS>2.0.CO;2 (abstract).
- Perovich, D. K. et al. 2002, Seasonal evolution of the albedo of
  multiyear Arctic sea ice, J. Geophys. Res. 107(C10),
  doi:10.1029/2000JC000438 (abstract).
- Plaut, J. J. et al. 2007, Subsurface radar sounding of the south polar
  layered deposits of Mars, Science 316, 92,
  doi:10.1126/science.1139672 (abstract).
- Schröder, S. E. & Keller, H. U. 2008, The reflectance spectrum of
  Titan's surface at the Huygens landing site determined by the
  descent imager/spectral radiometer, Planet. Space Sci. 56, 753,
  doi:10.1016/j.pss.2007.10.011, arXiv:1702.00653 (read).
- Scott, T. A. 1976, Solid and liquid nitrogen, Phys. Rep. 27, 89,
  doi:10.1016/0370-1573(76)90032-6 (closed; through Tegler et al. 2019).
- Sicardy, B. et al. 2024, Constraints on Triton atmospheric evolution
  from occultations: 1989-2022, accepted by A&A, arXiv:2402.02476
  (read).
- Tan, S. P., Kargel, J. S. & Marion, G. M. 2013, Titan's atmosphere and
  surface liquid: new calculation using Statistical Associating Fluid
  Theory, Icarus 222, 53, doi:10.1016/j.icarus.2012.10.032 (closed;
  through Glein & Shock 2013, Table 4).
- Tegler, S. C. et al. 2019, A new two-molecule combination band as
  diagnostic of carbon monoxide diluted in nitrogen ice on Triton,
  arXiv:1905.13250 (read).
- Tyler, G. L. et al. 1989, Voyager radio science observations of
  Neptune and Triton, Science 246, 1466,
  doi:10.1126/science.246.4936.1466 (abstract).
- Warren, S. G. 1982, Optical properties of snow, Rev. Geophys. 20, 67,
  doi:10.1029/RG020i001p00067 (abstract).
