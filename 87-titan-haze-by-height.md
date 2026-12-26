# 87. Titan's haze by height, and the stratosphere's coolers

Issue #750 (the haze part; track T11, #757), with #656 and #1331: a study written before and
alongside the code (CLAUDE.md, No invented data, rule 1). Branch `feat/titan-haze-by-height`.
Until this study the methane haze was one slab on top of the shortwave column, with a fitted
reflectance (`HAZE_ALBEDO`, 0.25) and absorption (`HAZE_ABSORPTION`, 0.55); the equilibrium's
heating left its absorption out (the user's option G of 2026-12-02), so Titan's stratosphere, which
the haze heats, came out cold. Laying the haze by height made the stratosphere's heating real, and
showed that its coolers were missing: the second half of the study adds them (the user's option 1
of 2026-12-18).

## How to read this study

- **Read**: the primary text, table or figure was read in this study's literature pass.
- **Digitized**: a figure was rendered and read in pixels; the read error is given.
- **Measured**: a probe or a test on the branch, at the commit named.
- **Derived**: computed here from read values; the computation is given.

## 1. The haze by height (shortwave)

**Read.** Tomasko et al. 2008a's fits of DISR's haze optical depth (their Table 3, as Tomasko &
West 2009 reproduce it, Fig. 12.4, p. 300), λ in nm: `1.012e7 λ^-2.339` above 80 km,
`2.029e4 λ^-1.409` from 30 to 80 km, `627.0 λ^-0.9706` under 30 km. Under 80 km the cumulative
depth of each law is linear in altitude (§ 12.3, pp. 304-305); above 80 km the depth per km falls
with a scale height of about 65 km (p. 304). Bézard, Vinatier & Achterberg 2018 (§ 3.1) extend it
with H = 65 km up to 350 km, falling linearly to 48 km at 400 km (Vinatier et al.'s CIRS limb
profiles).

**Read.** The single scattering albedo (Tomasko & West 2009, Fig. 12.19, p. 306; one value under
80 km, linear in altitude from 80 to 144 km, another above) and asymmetry factor (Figs. 12.20 and
12.21, p. 307, above and under 80 km), **digitized** within 0.004 and 0.03 to 0.04; past 1.59 µm,
Hirtzig et al. 2013's adopted curve (Fig. 3, middle panel, HAL hal-00997595), digitized within
0.01.

**Read.** Huygens HASI's pressure against altitude (PDS `HASI_L4_ATMO_PROFILE_DESCEN.TAB` to
140 km, `ENTRY.TAB` above), 23 points, `ln p` linear between two: within 1.4 % of the tables (six
points alone erred 21 % at 60 km, **measured**).

**Read** (Trainer et al. 2006, *PNAS* 103, 18035, doi:10.1073/pnas.0608561103; open copy on the
course page of D. Catling, ASTBIO502): their laboratory aerosol, made by ultraviolet photolysis of
0.1 % CH₄ with CO₂ in N₂, measured by mass. Fig. 6 (p. 18039): production against C/O, "an average
enhancement factor of 1.5 for aerosol production in the experiments with C/O ≈ 1 as compared with
the CH4-only experiments"; "having too much CO2 will ultimately terminate aerosol formation, as
seen at a C/O of 0.6" (p. 18039); "a C/O ratio of 0.6 has a factor of 0.1, as compared with
CH4-only production" (p. 18041, Implications for Early Earth). With C/O = (1 + r) / 2, r = CH₄/CO₂,
C/O 0.6 is r = 0.2 and C/O 1 is r = 1. "Terminate" is the authors' word for a tenfold fall, not a
production of none: the step this study first took from it (none under 0.2) misread it.

**Read** (Arney et al. 2016, *Astrobiology* 16, 873, doi:10.1089/ast.2015.1422, arXiv:1610.04515,
pages of the preprint): in their photochemical-climate model of the Archean Earth (Atmos), "the
insignificant haze present in the CH4/CO2 = 0.1 atmosphere is spectrally indistinguishable from an
atmosphere with no haze" (§ 3, p. 26); "a 'thick' haze refers to the haze at a CH4/CO2 ratio ~
0.2" (§ 3, p. 27); "at higher CH4/CO2 ratios, the haze thickness (and the surface temperature)
stabilizes because UV self-shielding inhibits methane photolysis, shutting down haze formation.
Thus, we find there is a maximum haze optical thickness" (§ 3.1, pp. 27-28). They give no table of
the thickness against the ratio; their Fig. 4 shows a steep rise past a threshold.

**Decided** (the user, 2026-12-18): a ramp from Arney et al. 2016 replaces the step. `veils::haze`
is the methane's `1 − e^(−CH₄ / 0.01 bar)` times `clamp((r − 0.1) / (0.2 − 0.1), 0, 1)`, an air
without CO₂ taking 1 (`HAZE_ONSET_CH4_PER_CO2` 0.1 and `HAZE_THICK_CH4_PER_CO2` 0.2, Source: Arney
et al.). Calibrations: the linear shape between the bounds, and Arney et al.'s "thick" haze as the
whole strength. Trainer et al. stay as context: the laboratory's production falls tenfold from a
methane-only air to r = 0.2, the same direction. Main had let a haze in proportion to the ratio up
to 0.2 (4e-6 on Earth's air, which laid by height would have reached Earth's shortwave); the ramp,
like the step it replaces, gives Earth's ratio of 0.005 none. The step made the carbon thermostat's
gain jump where an air crossed 0.2 (`carbon.rs`, `gain_at`, `regula_falsi`); the ramp is
continuous, its haze and the haze's ethane, acetylene and ice growing from nothing at 0.1.

**Code.** `science::radiation::haze`: each piece of the shortwave column and each band gets the
haze's absorbed depth, its scattered depth and that times its asymmetry factor, delta-scaled
(§ 2), times the strength `veils::haze` gives the air's methane (1 for Titan).

## 2. The solver: the asymmetry factor and delta scaling

**Read** (ecRad, `radiation_two_stream.F90`, `calc_two_stream_gammas_sw`): PIFM with
`factor = 0.75 g`, `γ1 = 2 − ω(1.25 + factor)`, `γ2 = ω(0.75 − factor)`, `γ3 = 0.5 − μ0 factor`.
`γ1 − γ2 = 2(1 − ω)` whatever `g`, so the layer's `λ² = 2(1 − ω)(γ1 + γ2)` holds.

**Read** (ecRad, `radiation_delta_eddington.h`, `delta_eddington_extensive`; Joseph, Wiscombe &
Weinman 1976): per unit optical depth `[1 − ω, ω(1 − g²), ωg(1 − g)]`, applied to the aerosol alone
before it is mixed with the gases (`add_aerosol_optics`, `do_sw_delta_scaling_with_gases =
.false.` by default). Unscaled, `γ3` turns negative past `g μ0 = 2/3`; scaled, the haze's `g`,
`g/(1 + g)`, is at most 0.448 (its largest `g`, 0.81 under 80 km at 0.6 µm).

**Measured.** With `g = 0` the coefficients are the Rayleigh layer's bit for bit; Earth's shortwave
(albedo, absorbed share, heating by layer) is bit-identical to main.

## 3. The double count of #1331

**Measured.** Under an upper profile, `balance::absorbed` took methane's stratospheric share of the
light off the surface (0.83 W/m² on Titan, main) while the RCE's column already absorbed it (0.16
W/m² above 93 hPa on main, 1.94 W/m² with the haze by height). Fixed: no share under an upper
profile.

## 4. The shortwave, measured

On Titan's sourced air (tier-1 test points), ground 0.122:

| Quantity | Model | Source |
| --- | --- | --- |
| Bond albedo, climate's column (top at 1 % of the surface pressure) | 0.251 (0.250 to 0.259 for grounds 0.10 to 0.25) | 0.265 ± 0.03 (Li et al. 2011) |
| Bond albedo, equilibrium's column | 0.235 (0.2335 to 0.2425) | same |
| Absorbed, in all | 0.76 | 0.80 (Tomasko et al. 2008c) |
| Absorbed under 150 km | 0.52 | 0.60 |
| Absorbed under 80 km | 0.35 | 0.40 |
| Absorbed at the surface | 0.12 | 0.11 (McKay et al. 1989: about 0.10) |
| Laws' total depth at 550 and 1080 nm | 8.10, 2.61 | 8, 2.7 (Barnes et al. 2018) |

The slab gave 0.735, 0.135, 0.120 and 0.074 for the four absorbed shares. The two columns' albedos
differ by 0.016 on hazy airs (left open, § 9).

## 5. The stratosphere then ran hot: the diagnosis

**Measured** (pass 1 of Titan's loop, the system fixture, before the coolers): the loop failed
(`Failed(Balance)`); the RCE's stratosphere was 173 K at 14.7 hPa and 200 K at 1.47 hPa against
Huygens's 132.5 and 172.9 K. Above 93 hPa the column absorbed 1.94 W/m² of sunlight (gas alone,
haze off, 0.78), about 30 % above McKay et al. 1989's 1.5 W/m². Methane's lines carried nearly all
the cooling above 10 hPa (1.90 W/m² with them, 0.62 without); the column radiated 2.55 % of methane
(its cold trap at the 69.9 K skin) against Niemann et al. 2010's 1.48 %. Without the cold trap
(4.94 %) the stratosphere stayed as hot (169.7 and 196.5 K) and the loop still failed: more
methane was not the missing cooler.

**Read.** Bézard, Vinatier & Achterberg 2018 (§ 4.1, Fig. 4): Titan's stratosphere cools mainly
through ethane's ν9 (~821 cm⁻¹), acetylene's ν5 (~729 cm⁻¹) and, above ~5 mbar, methane's
1300 cm⁻¹ band; the haze's continuum cools as much. McKay, Pollack & Courtin 1989 (Appendix, p. 44)
hold C₂H₂ and C₂H₆ at constant mixing ratios in the stratosphere: "near the cold trap the mixing
ratios of these gases are set by saturation and in the troposphere the minimum value of the mixing
ratio is extended to the ground; i.e., the mixing ratio is constrained not to increase with
decreasing altitude"; cutting them five times moved the stratosphere by about 10 K (pp. 36-37).

## 6. The coolers

**Ethane and acetylene lines.** HITRAN2024 through the public API (2026-12-18), ids 78 and 106
(¹²C₂H₆, ¹²CH₃¹³CH₃; 70 623 records over 0-5250 cm⁻¹: 63 516 and 7 107, all under 5025 cm⁻¹;
70 095 lines read by the table's tool) and 76, 77, 105 (¹²C₂H₂, H¹²C¹³CH, H¹²C¹²CD; 72 615
records over 0-5250 cm⁻¹, 72 362 under 5025 cm⁻¹, 72 359 lines read by the tool), broadened by air only (traces), cut at 25 cm⁻¹
with LBLRTM's flat pedestal, as N₂O's. Two sets appended to `opacity.bin` (`MGOPACK4`).

**Their amounts.** Titan's stratospheric mole fractions, ethane 1.0e-5 (Coustenis et al. 2013,
Table 2: 1.01 ± 0.15e-5 at 7°N; Lombardo et al. 2019: 1.0 ± 0.4e-5 at 88 km) and acetylene 2.6e-6
(Coustenis et al. 2013: 2.62 ± 0.4e-6), McKay et al. 1989's layout (§ 5): those fractions above
the tropopause (0.1 bar, methane's); at and under it at most the mixing ratio the gas's saturation
at the skin temperature leaves at the tropopause, carried to the ground. The trap is methane's
(`radiating_methane_bar`), at the skin rather than at the column's coldest level, so that the
amounts do not follow the temperatures the equilibrium iterates on.

**Measured** (the review's finding, 2026-12-18). The first setting capped each level by its own
saturation at the temperatures the column was built with; the equilibrium's sweep is built on the
skin's profile, the whole stratosphere at about 69 K, and only moves the levels' temperatures, so
the caps stayed frozen there: ethane held 7 to 70 times and acetylene 55 to 550 times under
Titan's fractions between 1.47 and 14.7 hPa (the review's estimate). A cap following each level's
temperature in the sweep left Titan's equilibrium unconverged (`NotConverged`, a residual of
6.1e-4 W/m² after 60 steps); the trap at the skin converges, and keeps the stratosphere's amounts
at Titan's fractions. Its cost: the model's troposphere is colder than Huygens's between 0.1 and
0.5 bar (69 to 72 K), where the trap's ratio exceeds the local saturation by up to 3.2 times (near
0.32 bar, about 6e-9 bar of ethane); on Huygens's profile it would not (77.2 K at 0.5 bar). Saturation: Fray & Schmitt 2009's frost fits `C2H6-1` and `C2H2-1`
(as Lisse et al. 2021, Table 2, print them), which meet NIST's triple points (ethane 90.341 K and
1.1e-5 bar within the WebBook's two digits; acetylene 192.4 K and 1.2825 bar within 3 %).

**The haze's infrared.** Anderson & Samuelson 2011 (NTRS copy): the haze's volume extinction at
DISR's 1.583 µm is about 70 times its CIRS absorption at 160 cm⁻¹ (abstract; § 6, Fig. 22,
compared above 80 km); its absorption spectrum has one shape at every height and latitude (§ 4),
**digitized** from Fig. 11 every 10 cm⁻¹ from 20 to 560 cm⁻¹ (page rendered at 4×, one pixel
0.73 cm⁻¹ and 0.0016 × 10⁻⁹ cm⁻¹; read within 0.01 where the curve stands alone, 0.02 where the
ice's or the tholin's curve crosses it, against 1σ bars of 0.05 to 0.08). Their dashed curve is
Khare et al. 1984's tholin in the small-particle limit: 0.793 × K(ν)/K(600 cm⁻¹) reproduces it
within 0.005 from 100 to 580 cm⁻¹ (**measured** on the pixels, K the Rayleigh-limit absorption
`6nkν/((n² − k² + 2)² + 4n²k²)`). The haze absorbs `k(z) S(ν)`, pure absorption, S(160 cm⁻¹) = 1:

- above 80 km, `k(z)` is DISR's extinction at 1.583 µm over 70;
- under 80 km, `k(z)` is Anderson & Samuelson's 0.572e-9 cm⁻¹ at 77.5 km (Fig. 11) across DISR's
  30-80 km law, whose extinction is even over those heights; under 30 km it follows DISR's
  extinction;
- `S(ν)` is Fig. 11 to 560 cm⁻¹, then the tholin curve, scaled by a factor linear in ν from
  Anderson & Samuelson's at 560 cm⁻¹ to the one that gives Vinatier et al. 2015's 4.1e-10 cm⁻¹ at
  1090 cm⁻¹ and 200 km (as Bézard et al. 2018, § 3.2, read it), held past 1090 cm⁻¹.

The two anchors are the user's decision of 2026-12-18, after the first setting (the ratio 70 at
every height, the tholin's scale at 560 cm⁻¹ at every wavenumber) missed both checks by three (§ 8).

## 7. Calibrations

Each is in the code with `Calibration:`; "searched" lists what this study read for it and did not
find.

- **C1, C2.** Past the optics tables' ends, each optic keeps its end's value: the albedo under
  0.43 µm, the asymmetry factor under 0.491 µm and past 1.583 µm. Searched: Tomasko et al. 2008a
  and Tomasko & West 2009 (DISR's optics, from 0.43 and 0.491 µm to 1.583 µm), Hirtzig et al. 2013
  (the albedo past 1.6 µm, no asymmetry factor); no optic of the haze under the tables' starts, nor
  an asymmetry factor past 1.583 µm, was found.
- **C3.** The three DISR laws over 0.2 to 5 µm, past DISR's 0.355-1.58 µm. Searched: Tomasko et
  al. 2008a, Tomasko & West 2009, Barnes et al. 2018 (column depths at 0.55 and 1.08 µm only); no
  depth by height outside DISR's range was found.
- **C4.** A world whose surface pressure is under Titan's holds the haze above its ground only; a
  thicker one none deeper than Titan's surface pressure. Searched: the sources of § 1, all Titan's;
  none lays a haze on a world of another surface pressure.
- **C5.** The haze above the column's top lies in its top piece. A numerical choice of the
  column's grid: no source applies.
- **C6.** The haze's infrared shape past 560 cm⁻¹: the tholin's (Vinatier et al. 2012's measured
  shape over 600-1500 cm⁻¹ was not reached), its scale ramped linearly in ν from Anderson &
  Samuelson's at 560 cm⁻¹ to Vinatier et al. 2015's anchor at 1090 cm⁻¹, held past it.
- **C7.** Under 30 km, the haze's infrared follows DISR's extinction with the ratio of 77.5 km.
  Searched: Anderson & Samuelson 2011 (their absorption retrieved from 30 to 80 km at most) and
  Bézard et al. 2018; no measured far-infrared absorption of the haze under 30 km was found.
- **C8.** On another hazy world, Titan's ethane and acetylene times the haze's strength. Searched:
  Coustenis et al. 2013, Lombardo et al. 2019, McKay et al. 1989, Bézard et al. 2018 and Hörst
  2017's review, all Titan's; no source gives the two gases on a world of other methane.
- **C9.** The nitrile ice's shape stops at 323 cm⁻¹ (§ 10.4).
- **C10.** The ice's depth, 0.0054 at 15°S, taken for Titan's global mean (§ 10.4).
- **C11.** The ice scales linearly with the haze's strength. Searched: Anderson & Samuelson 2011,
  Bézard et al. 2018; neither ties the ice to the methane (§ 10.4).
- **C12, C13, C14.** Titan's limb, 2825 km; the height its column radiates from, 78 km; both on
  another hazy world (§ 10.7).

## 8. Results with the coolers

**Measured** in the code on 2026-12-18 (the branch with the coolers, the nitrile ice of § 10.4 and
the cold trap of § 6, main at 940ff04d), Titan's reference body (`fixture::titan`, 1361 W/m² at 9.57 au):

| Quantity | Branch | Huygens (HASI) |
| --- | --- | --- |
| Settled surface, albedo | 92.731 K, 0.2864 | 93.65 ± 0.25 K |
| Loop | `Failed(Balance)` at pass 1 (issue #1403) | – |
| Pass 1: albedo, absorbed, outgoing | 0.2703, 2.711 W/m², 3.074 W/m² | – |
| Huygens's temperatures on the same column: outgoing | 3.160 W/m² | – |
| Cold point | 67.09 K at 0.101 bar | 70.3 K at 0.093 bar |
| T at 0.1 bar, 0.05 bar, 0.03 bar | 67.11, 72.43, 106.62 K | 70.5, 73.3, 93.5 K |
| T at 14.7 hPa | 131.53 K | 132.5 K |
| T at 5 hPa | 157.16 K | 155.5 K |
| T at 1.47 hPa | 172.34 K | 172.9 K |
| T at 0.5 and 0.2 hPa | 180.92, 186.00 K | 184.6, 187.3 K |

HASI's column: its readings interpolated in ln p, the descent's (`DESCEN`) at and under 5 hPa, the
entry's (`ENTRY`) above. Before the cold trap of § 6 (the hydrocarbons capped at the skin's
stratosphere), the same pass gave 138.29, 166.44 and 178.96 K at 14.7, 5 and 1.47 hPa, a cold
point of 66.70 K at 0.080 bar and 3.387 W/m² out.

(The equilibrium's `tropopause()` reads 1.134 bar, 89.25 K, the top of its convective layer; the
cold point is the one to compare. Before the coolers, 173 K at 14.7 hPa and 200 K at 1.47 hPa;
on main, option G, 66.97 and 149.81 K.)

The cooling by absorber, measured with switches on the first pass's column before the ice (§ 5,
throwaway hooks, so an estimate): taking out N₂-N₂ moves the outgoing flux +0.056 W/m², N₂-CH₄
+0.628, CH₄-CH₄ +0.008, methane's lines −0.352, ethane −0.268, acetylene −0.263, the haze's
infrared −0.416; the ice adds 0.027 W/m² to the column under Huygens's temperatures (§ 10.5).

The settled column of the tier-1 test (`balance_tests.rs`) is 92.259 K (92.239 K before the cold
trap of § 6, 92.236 K before the ice, 91.901 K on main): 1.391 K under the measurement,
`TITAN_MISSING_WARMING_K` 1.4 K by its rule (1.5 K before the cold trap), a floor of 92.00 K,
0.26 K under it.

**The haze above the column's top** (the user's decision, 2026-12-18, after the review): the air
above the top is uniform, its lines, continua and pairs growing as p², half the top's rate; the haze
and the ice instead take the columns of Titan's profile above the top level (`haze::infrared_above`,
the laws of § 6 summed above; `haze::ice_above`, a cumulative sum of § 10.4's kernel), no new
calibration. **Measured:** Titan's climate column stops at 0.096 hPa (1e-4 bar at most, not 1e-3 of
the surface pressure as the review's estimate took it); the haze above it is 1.46 % of its infrared
column at 160 cm⁻¹ (1.44e-4 of 9.85e-3), where half the top's rate gave 0.62 %; the ice above it is
nil. Titan's first pass moves by at most 0.31 K (0.2 hPa), the tier-1 column from 92.257 to 92.259
K. Tier 1 checks both columns against the sums of their rates within 1e-3 (`haze_tests.rs`,
`the_columns_above_are_the_profiles`).

**Earth and Mars bit for bit.** Against main at 940ff04d, and again on 2026-12-18 against main at
f391c1df with the cold trap of § 6 and the haze's column above the top (throwaway tests, removed
before the commit): the longwave of Earth's measured air, Mars's air, Earth's upper air at 290 K and two
methane airs, each on the clear and the climate profile, and Earth's pocket profile at 288 and
300 K; the shortwave of Earth clear and cloudy, Mars, and Earth's heating by layer at two skins:
all equal bit for bit. Earth's air with methane (1.9 ppm, 420 ppm CO₂) differs in the shortwave,
by design: main gives it a 4e-6 trace of haze that the cut-off of § 1 removes; with main given the
same cut-off, it is equal bit for bit.

**Derived, two checks off by three, then anchored.** With the first setting (the ratio 70 at every
height, the tholin scaled at 560 cm⁻¹ only):

| Check | First setting | Source | Miss |
| --- | --- | --- | --- |
| 1090 cm⁻¹, 200 km | 1.309e-10 cm⁻¹ | 4.1e-10 (Vinatier et al. 2015, via Bézard et al. 2018 § 3.2) | 3.13× low |
| 160 cm⁻¹, 77.5 km | 1.799e-9 cm⁻¹ | 0.572e-9 (Anderson & Samuelson 2011, Fig. 11) | 3.16× high |

DISR's 1.583 µm extinction is 8.09e-4 km⁻¹ at 200 km (0.3323 × e^(−120/65) / 64.82 km) and
1.26e-2 km⁻¹ from 30 to 80 km (0.6298 / 50 km): the ratio to the 160 cm⁻¹ absorption is about 220
at 77.5 km, not 70, and S(1090) must be 3.55 rather than 1.13. (Mirrored in Python from the code's
constants on 2026-12-18; the in-code recomputation is below.) The user's rule: a miss of 1.5× or
more anchors both; both missed by three, so both are anchored (§ 6). With the anchors the absorption
at 160 cm⁻¹ is 7.3e-10 cm⁻¹ just above 80 km and 5.7e-10 just under.

**Measured in the code** (`haze_tests.rs`, `the_infrared_haze_takes_its_anchors`, and a check of
2026-12-18): Vinatier et al.'s 4.1e-10 cm⁻¹ at 1090 cm⁻¹ and 200 km within 1e-9 (S(1090) =
3.546); Anderson & Samuelson's 0.572e-9 cm⁻¹ at 160 cm⁻¹ from 30 to 80 km within 1e-3; 7.32e-10
cm⁻¹ just above 80 km, 7.45e-10 at 20 km.

## 9. Departures and left open

- **Bézard et al.'s radiative-only model is warmer than observed** (§ 4.3, Fig. 7): at 6°N its
  stratosphere needs an upwelling of about −1.3 Pa per Titan day (adiabatic cooling) to meet the
  CIRS profile; its heating exceeds its cooling by 20-35 % between 0.1 and 5 mbar at 20°S in 2007
  (abstract). The model has no dynamics: a declared departure, not a target to fit.
- The climate's column (top at 1 % of the surface pressure) reads Titan's albedo 0.016 above the
  equilibrium's finer column (issue #1404).
- Ethane's frost fit is carried past its triple point (90.341 K, Atake & Chihara 1976 via the NIST
  WebBook) over the liquid, acetylene's past
  192.4 K (issue #1412).
- The haze is Titan's at 10°S in 2005 on every hazy world (issue #1411).
- Titan's loop ends failed at its first pass (issue #1403, §§ 8, 10.5): with the cold trap of § 6
  its stratosphere is within 4 K of Huygens's from 0.2 to 15 hPa, but 13 K warmer at 30 hPa, and
  the column absorbs less than Huygens's own temperatures emit (2.711 against 3.160 W/m²); the
  light a hazy disc intercepts was deferred (issue #1402, §§ 10.1-10.3), then adopted (§ 10.7).
- Under the tropopause the trap's ethane and acetylene exceed the local saturation by up to 3.2
  times where the model's troposphere is colder than Huygens's (§ 6; issue #1412).

## 10. The nitrile ice, and the light a hazy disc intercepts (2026-12-18)

A study round, then the user's decisions of 2026-12-18:

- **The nitrile ice (§ 10.4) is in this PR**, with C9 (the shape cut past 323 cm⁻¹), C10 (the depth
  0.0054, 15°S's, for a global mean) and C11 (linear in the haze's strength).
- **The light a hazy disc intercepts (§§ 10.1-10.3) is deferred** to its own study, issue #1402:
  its findings stay here, no law is in the code. **Taken up on 2026-12-24: § 10.7.**
- **Titan's loop ending failed is a declared departure** of this PR, issue #1403 (§ 10.5).
- The coarse and fine columns' albedos, 0.016 apart on hazy airs (§ 4, § 9), are issue #1404.

The numbers of §§ 10.1-10.3 and 10.5 come from throwaway probe hooks on the branch's working tree
(never committed): they are estimates of what a law would do, not results of the engine.

### 10.1 Deferred, then adopted in § 10.7 (#1402). Why: the column absorbs 15 % less than Titan emits

**Measured.** With Huygens's HASI temperatures in the whole column the branch's longwave matches
CIRS within about 2 K below 1000 cm⁻¹ (§ 5) and emits 3.118 W/m² (3.145 with the nitrile ice of
§ 10.4, 3.148 with the ice and the cold trap of § 6, 3.160 with the haze's exact column above the top), while the column absorbs 2.711 W/m² of the fixture's 14.861 W/m² (pass-1 albedo 0.270).
Even Titan's measured temperatures cannot balance the column: the surface balance of the loop has
no root, and the loop stops at pass 1 (`Failed(Balance)`).

**Read** (Li et al. 2011, pp. 4-5). Titan's books, in power:

- emitted (2.84 ± 0.01) × 10¹⁴ W, from CIRS, 2.392 W/m² at a 500 km reference altitude, 3.41 W/m²
  per unit of solid surface (2575 km);
- absorbed P = π R_L² I_s (1 − A) = (2.80 ± 0.11) × 10¹⁴ W, 3.36 W/m² per unit of solid surface,
  with I_s = 15.2 W/m² ("the solar constant at Titan", their ref. 25, Samuelson 1983), A = 0.265 ±
  0.03 (refs. 10-12: Younkin 1974, Tomasko & Smith 1982, Neff et al. 1985), and "the radius of the
  limb of Titan for the wavelength of Sun's peak radiation (~0.48 µm) … estimated as 2825 km (11,
  27)": Tomasko & Smith 1982 and Smith 1980, "basically consistent" with McKay et al. 1989 and
  Tomasko et al. 2008c (their refs. 28-29).

The absorbed side takes the light a disc of the limb's radius intercepts, 250 km above the
surface, not the solid disc: (2825 / 2575)² = 1.20.

### 10.2 Deferred, then adopted in § 10.7 (#1402). What a 1D column's flux stands for

**Derived.** A plane-parallel column's fluxes are per unit area of no stated radius. Per unit area
of a shell at radius r, a parallel beam brings S/4 at every r, so a layer's heating per unit area
is right in a plane-parallel model; what it misses is the area each flux spreads over. Two ways to
count it:

1. *Layer by layer*: the column's power is π S Σ r_j² a_j absorbed and 4π Σ r_j² c_j emitted, a_j
   and c_j the column's absorbed and emitted shares by layer.
2. *The limb*: the body intercepts π R_L² S, R_L the limb's radius (Li et al. 2011), and the column
   emits over 4π r_e², r_e its emission-weighted radius.

**Measured** on the branch's column (probes `probe_titan_emission_heights` and
`probe_titan_geometry_pass1`, heights from HASI's pressures):

| Quantity | Value | Height above 2574.76 km |
| --- | --- | --- |
| r_e, emission-weighted, HASI temperatures | 2653 km | 78 km |
| r_abs, absorption-weighted (way 1), pass 1 | 2691 km | 116 km |
| r_e implied by Li's power over our 3.118 W/m² | 2693 km | 118 km |

The emission splits as: ground 0.324, 0-60 km 1.645, 60-140 km 0.483, 140-300 km 0.598, the rest
above (W/m², HASI temperatures). The shortwave lands: ground 0.287, under 30 km 0.289, 30-80 km
0.571, 80-150 km 0.660, 150-250 km 0.655, 250-350 km 0.250 (W/m², pass 1).

Per unit of solid surface, way 1 gives absorbed 2.711 × (2691 / 2575)² = 2.96 W/m² and emitted
3.118 × (2653 / 2575)² = 3.31 W/m² (3.34 with the ice): the emission meets Li's 3.41 within 2-3 %,
the absorption misses Li's 3.36 by 12 %. Way 1 is excluded by the observation: it counts the limb
annulus (R < b < R_L) through the plane-parallel column's grazing incidence, not through the
sphere's chord.

### 10.3 Deferred, then adopted in § 10.7 (#1402). A law, and its criterion

The law found for issue #1402 to weigh: the light a hazy body absorbs per unit area of its column
is

  F_abs = (1 − A) S/4 × ((R + z_L) / (R + z_e))²,

with z_L the limb's height and z_e the column's emission-weighted height; 1 exactly when the haze is
none (Earth and Mars stay bit for bit), and never under 1 (z_L at least z_e).

**The criterion for z_L.** Li et al. give one: the limb at the Sun's peak wavelength, 0.48 µm. What
"the limb" means in the Pioneer photometry is not tangent optical depth 1:

- Smith 1980 (abstract, read): Pioneer Saturn radii 2840 ± 25 km at 0.64 µm and 2880 ± 22 km at
  0.44 µm, the blue limb 40 ± 20 km above the red, "an optically thin submicron haze above the
  nominal haze layer".
- The branch's DISR profile, integrated along the limb (Python mirror of the code's laws, 1 km
  rays): tangent optical depth 1 at 377 km (0.44 µm), 366 km (0.48 µm), 327 km (0.64 µm), 261 km
  (1 µm). The blue-red difference, 50 km, meets Smith's 40 ± 20; the heights sit about 60 km above
  his, where the tangent optical depth is 2.6 to 3.0 in both colours.
- Robinson et al. 2014 (read): Cassini VIMS solar occultations turned into a transit spectrum; the
  effective transit height (their Eq. 2, the annuli's attenuation summed) is about 300 km at their
  shortest wavelength, 0.88 µm; their haze fit (τ₀ = 0.8 ± 0.4 above 200 km at 0.5 µm, H_a = 55 ±
  8 km, β = −1.9 ± 0.2) agrees with Tomasko et al. 2008a's (0.76, 65 km, −2.33). The branch's
  profile gives 313 km at 0.88 µm, 0.77 above 200 km at 0.5 µm: **the profile's limb is validated
  by the transits**, not by the Pioneer radii.

So the criterion would be a calibration (no source maps the photometric limb onto a tangent
depth):

| Criterion | z_L | R_L | Factor with r_e = 2653 km | Absorbed (W/m², column) | Against 3.145 emitted |
| --- | --- | --- | --- | --- | --- |
| None (the branch) | – | – | 1 | 2.711 | −14 % |
| Way 1, absorption-weighted | 116 km | 2691 km | 1.029 | 2.790 | −11 % |
| Li's 2825 km (tangent τ ≈ 6 at 0.48 µm here) | 250 km | 2825 km | 1.134 | 3.074 | −2.3 % |
| Smith's radii (tangent τ ≈ 2.8 at 0.48 µm) | 299 km | 2874 km | 1.173 | 3.180 | +1.1 % |
| Transit radius, solar-weighted (5772 K, 0.3-5 µm) | 331 km | 2906 km | 1.200 | 3.253 | +3.4 % |
| Tangent τ = 1 at 0.48 µm | 366 km | 2941 km | 1.229 | 3.332 | +5.9 % |

Li's uncertainty on the absorbed power is ±3.9 %: Li's radius, Smith's radii and the transit
radius all close the HASI column's books within it; way 1 and tangent τ = 1 at 0.48 µm do not.

**Where it would go.** `science`: the limb height from the haze's extinction (the column holds the DISR
laws; the tangent depth from the vertical one, τ_tan ≈ τ(z) √(2π (R + z) / H), Fortney 2005's
Eq. 6 and Robinson et al.'s Eq. 8, their Eq. 3 in its large-argument limit) and the factor; the column needs the body's radius, which it
does not hold today. `system`: `ClimateBody::starlight`, the one place the balance and the RCE take
their light from, so the settle, the loop's surface balance and the RCE's heating move together.
The EBM takes the global factor as is (the limb light reaches the terminator; no latitude law is
proposed). z_e needs each layer's share of the outgoing flux: the probe took 23 longwave passes;
the code would need it from one (the cooling to space), or a fixed share (a calibration).

### 10.4 In this PR: the nitrile ice in the far infrared

**Read.** Anderson & Samuelson 2011: a stratospheric ice cloud, a Gaussian in altitude (their
Eq. 5), "restricted in thickness to 40 km or so, and … centered at an altitude of about 90 km"
(p. 769), a single broad feature between 80 and about 200 cm⁻¹ peaking near 160 cm⁻¹ (Fig. 11, the
ice at 15°S; Fig. 15 against HCN and HC₃N ices), about three times more abundant at 62°N than at
15°S (abstract), an extinction ratio NX(1.583 µm)/NX(62.5 µm) of about 20 against 70 for the
aerosol (p. 777). Bézard et al. 2018 § 3.2 take "a normal optical depth of 0.0054 at 160 cm⁻¹, as
derived by Anderson and Samuelson (2011) at 15°S, and the associated vertical profile of
extinction, having a mass extinction coefficient peaking at 87.5 km with a full width at half
maximum (FWHM) of 18.8 km", "significant in the range 90-290 cm⁻¹".

**Digitized** (A&S Fig. 11, the ice curve, 10⁻⁹ cm⁻¹, read by eye on the 2× crop, ±0.02): 0 at
72 cm⁻¹; 0.147 at 84; 0.211 at 95; 0.304 at 113; 0.410 at 124; 0.495 at 135; 0.530 at 157; 0.491
at 171; 0.418 at 186; 0.329 at 200; 0.199 at 224; 0.167 at 244; 0.126 at 265; 0.122 at 287; 0.098
at 309; 0.062 at 323; about 0.1 from 330 to 560 cm⁻¹ with the noise of the retrieval (0 at 515).

**The law in the code** (`haze::ice_per_ln_p`, `haze::ice_share`, a second smooth absorber of the
longwave beside the aerosol): absorption at 160 cm⁻¹ per unit ln p = strength × 0.0054 × κ(z) p /
∫ κ p d ln p over Titan's column, κ a Gaussian in the Titan height z (HASI, as the aerosol's)
centred at 87.5 km, FWHM 18.8 km; its own spectral shape, the digitized curve from 72 to 323 cm⁻¹
over its 160 cm⁻¹ value, added per bin as the aerosol's is. None on a hazeless air (Earth's and
Mars's longwave unchanged, bit for bit, measured, § 8). Tier 1: summed over Titan's column,
0.0054 within 10⁻³ (`haze_tests.rs`, `the_nitrile_ice_takes_bezards_depth`), and the fast
spectrum equals the reference with the haze and the ice at the ice's peak
(`spectrum_tests.rs`, `the_fast_pairs_are_the_reference`).

**Measured in the code** (Titan's reference body, first pass of its loop; § 8): the ice takes
14.7 hPa from 146.47 to 138.29 K (Huygens 132.5 K) and the cold point from 66.85 K at 0.113 bar to
66.70 K at 0.080 bar; 1.47 hPa stays at 178.96 K; the outgoing flux of the pass falls from 3.419 to
3.387 W/m² against 2.711 absorbed, and the loop still ends `Failed(Balance)` (issue #1403). The
settled column of the tier-1 test moves from 92.236 to 92.239 K. (These runs had the hydrocarbons
capped at the skin's stratosphere; with the cold trap of § 6, see § 8.)

**Calibrations, chosen by the user on 2026-12-18:**

- **C9, the ice's tail past 323 cm⁻¹: cut** (Bézard et al.'s 90-290 cm⁻¹ range); the figure's 0.1 ×
  10⁻⁹ cm⁻¹ on to 560 cm⁻¹ lies inside its error bars.
- **C10, the ice's depth: 0.0054** at 15°S taken for a global mean; the 62°N column is about three
  times more; no global mean was found (searched: Anderson & Samuelson 2011, Bézard et al. 2018).
- **C11, the ice against the haze's strength: linear**, as the aerosol (no source ties the nitrile
  ice to the methane; it needs HCN and HC₃N, which the model does not carry, and a stratosphere cold
  enough to condense them).

### 10.5 Estimates: the ice, the interception, and Titan's loop (#1403)

These runs predate the cold trap of § 6: ethane and acetylene were capped at the skin's
stratosphere, far under Titan's fractions, so the stratosphere ran 5 to 12 K warm; § 8 gives the
pass with the trap.

**Estimated** with throwaway probe hooks, on the probe's ice (the cut shape, as C9 chose) (the flux of the fixture scaled by the factor, its equilibrium by the
factor's fourth root; the ice added in the longwave's smooth absorption), pass 1 of Titan's loop:

| Run | Absorbed | Outgoing at Ts | T(14.7 hPa) | T(5 hPa) | T(1.47 hPa) | T(0.1 bar) |
| --- | --- | --- | --- | --- | --- | --- |
| HASI | – | – | 132.5 | 155.5 | 172.9 | 70.5 |
| Branch | 2.711 | 3.419 | 146.5 | – | 179.0 | 67.0 (no ice) |
| Ice, cut | 2.711 | 3.387 | 138.3 | 166.4 | 179.0 | 67.0 |
| Ice with its tail | 2.711 | 3.374 | 135.1 | – | 178.9 | – |
| Factor 1.134, no ice | 3.085 | 3.604 | 148.0 | – | 178.4 | – |
| Factor 1.134, ice cut | 3.085 | 3.577 | 141.3 | 167.1 | 178.3 | 68.4 |
| Factor 1.2, ice cut | 3.269 | 3.658 | 142.0 | – | 178.1 | – |

(K and W/m²; 0.5 and 0.2 hPa stay within 1 K of HASI in every run.)

- The ice cools the 10-20 hPa region by 8 K (11 K with its tail) and adds 0.027 W/m² (0.036) to the
  HASI column's outgoing flux; it leaves 1.47 hPa alone.
- The factor warms 14.7 hPa by 3 K and leaves 1.47 hPa within 1 K.
- **The loop still fails at pass 1** in every run (`Failed(Balance)`; a declared departure, issue
  #1403): the RCE's stratosphere
  stays 5 to 12 K warmer than HASI between 1.5 and 15 hPa, and the profile emits 0.43 to 0.49 W/m²
  more than it absorbs, which the surface alone cannot shed (the outgoing flux moves about 0.03 W/m²
  per kelvin of the surface under a fixed profile). An estimate: with the troposphere following the
  surface, balancing the column would take a surface near 87 K with the factor 1.134 and near 81 K
  without, against Huygens's 93.65 K.
- What is left is the stratosphere's own excess, at 5 hPa above all. Tomasko et al. 2008c (Bézard et
  al. 2018 § 1, who label it 2008b) found the day-averaged heating exceeding the cooling by up to
  0.5 K per Titan day near 120 km (5.5 mbar) at the Huygens site, the excess carried away by the
  circulation; Bézard et al.'s radiative-only model is warmer than CIRS too (§ 9). The geometry and
  the ice are needed, sourced and checked against Titan's books, but they do not close the 1D loop
  on their own.

### 10.6 The solar constant: 14.86 against 15.2 W/m²

The fixture: the model's Sun (1361 W/m² at 1 au, IAU 2015 nominal) at 9.57 au (Saturn's
semi-major axis, 1432.0e6 km over 149.6e6 km, NASA's fact sheet), 1361 / 9.57² = 14.861 W/m², with
no eccentricity mean (1/(a²√(1 − e²)) with e = 0.052 would give 14.881). Li et al.'s 15.2 W/m² is
Samuelson 1983's (their ref. 25, not opened); 1361 / 15.2 puts Titan at 9.46 au, inside Saturn's
2004-2010 range (about 9.0 to 9.5 au). The model's annual mean is the right forcing for an
equilibrium (the troposphere's radiative time is long against Titan's year); Li's absorbed power
scales with I_s, so a comparison takes it at 14.861 / 15.2 = 0.978 of Li's (3.29 W/m² per solid
surface), and Li's emitted power as measured, with a 2 % epoch uncertainty between them.

### 10.7 The law adopted (#1402, 2026-12-24)

**Remeasured** on main c5909514 (the coolers, the ice, the cold trap and methane's moist adiabat
in): with Huygens's temperatures the column sends out 3.142 W/m² (3.160 on the climate's coarser
grid) from a mean area at 78.3 km (79.4 km); it absorbs 2.678 W/m² (albedo 0.279 of 3.715).

| Limb | Factor | Absorbed against emitted | Against Li et al.'s absorbed power |
| --- | --- | --- | --- |
| Li et al. 2011, 2825 km | 1.134 | −3.3 to −3.9 % | −1.9 % |
| Smith 1980's radii | 1.173 | 0 to −0.5 % | +1.5 % |
| Transit radius | 1.200 | +1.7 to +2.3 % | +3.8 % |
| Tangent τ = 1 at 0.48 µm | 1.229 | past ±3.9 % | past ±3.9 % |

**Chosen** (the user's, 2026-12-24), three calibrations:

- **C12.** Titan's limb is Li et al.'s 2825 km: the one source that takes a limb for this very
  budget. Smith's radii and the transits also close the books, and no source ties the photometric
  limb to an optical depth.
- **C13.** The column radiates from 78 km on Titan. (Since #1451 the same measure gives 76.7 km, a
  factor of 1.135 instead of 1.134; 78 km kept, the user, 2026-12-26; study 91 § 10.)
- **C14.** On another hazy world the limb is where the grazing line has the optical depth it has
  at Titan's (about 6.5 at 0.48 µm), so a thinner haze has a lower limb; each height is Titan's
  times (T / T_Titan)(g_Titan / g)(M_Titan / M), T the equilibrium temperature without albedo (free
  of the climate being solved), M the dry air's molar mass, counted from the ground's pressure in
  Titan's profile. Searched: no source gives another hazy world's limb.

**In the code**, `science::radiation::limb::hazy_disc`, read by the ground's balance, the air's
heating and the zonal balance with its seasons, all on the dry air. The Bond albedo and the
equilibrium temperature stay on the solid disc. Titan's column (`titans_pairs_hold_its_column_just_under_its_measured_surface`) settles at 88.654 K, from 88.133 K, against 93.65 K measured (86.756 K since #1451, study 91 § 10). The
factor is exactly 1 without haze. `ClimateBody::starlight` stays the solid disc's; each balance
multiplies it on its own air (`ClimateBody::intercepted`), since the haze follows the air's methane.
The reference Titan settles at 90.61 K and 1.449 bar (87.34 K and 1.436 bar on engine 105): its
upper loop now oscillates and the albedo fixed point's climate is kept (#1431).
The light itself moves the fixed point by 0.47 K only, from 90.14 K to 90.61 K: the 87.34 K was the
loop's climate, when it settled. The rest of the 3.27 K is that change of outcome.
Run until it settles (#1431, study 49 § 8), the loop gives 89.14 K and 1.442 bar (89.21 K and
1.443 bar since #1451).

## Sources

- Anderson, C. M., Samuelson, R. E. 2011, *Icarus* 212, 762, doi:10.1016/j.icarus.2010.12.020
  (NASA NTRS copy).
- Arney, G. et al. 2016, *Astrobiology* 16, 873, doi:10.1089/ast.2015.1422 (arXiv:1610.04515, read).
- Atake, H., Chihara, H. 1976, ethane's triple point (90.341 K), via the NIST Chemistry WebBook
  (C74840, phase change data, read 2026-12-18).
- Barnes, J. W. et al. 2018, *AJ* 156, 247, doi:10.3847/1538-3881/aae519.
- Bézard, B., Vinatier, S., Achterberg, R. K. 2018, *Icarus* 302, 437,
  doi:10.1016/j.icarus.2017.11.034 (HAL hal-01671603).
- Bohren, C. F., Huffman, D. R. 1983, *Absorption and Scattering of Light by Small Particles*,
  Wiley, ch. 5.
- Coustenis, A. et al. 2013, *ApJ* 779, 177, doi:10.1088/0004-637X/779/2/177 (NASA NTRS copy).
- ECMWF ecRad, <https://github.com/ecmwf-ifs/ecrad>: `radiation_two_stream.F90`,
  `radiation_delta_eddington.h`, `radiation_aerosol_optics.F90` (read 2026-12-18).
- Fortney, J. J. 2005, *MNRAS* 364, 649, doi:10.1111/j.1365-2966.2005.09587.x
  (arXiv:astro-ph/0509292, § 2 read).
- Fray, N., Schmitt, B. 2009, *Planet. Space Sci.* 57, 2053, doi:10.1016/j.pss.2009.09.011 (fits
  `C2H6-1`, `C2H2-1`, through Lisse et al. 2021).
- Fulchignoni, M. et al. 2005, *Nature* 438, 785, doi:10.1038/nature04314; PDS data set
  HP-SSA-HASI-2-3-4-MISSION-V1.1.
- Gordon, I. E. et al. 2026, HITRAN2024, *JQSRT*, doi:10.1016/j.jqsrt.2026.109807.
- Hirtzig, M. et al. 2013, *Icarus* 226, 470, doi:10.1016/j.icarus.2013.05.033 (HAL hal-00997595).
- Hörst, S. M. 2017, *J. Geophys. Res. Planets* 122, 432, doi:10.1002/2016JE005240
  (arXiv:1702.08611).
- Joseph, J. H., Wiscombe, W. J., Weinman, J. A. 1976, *J. Atmos. Sci.* 33, 2452.
- Khare, B. N. et al. 1984, *Icarus* 60, 127, doi:10.1016/0019-1035(84)90142-8 (digital table of
  optool's additional data, `Khare1984-tholins/tholins-Khare1984.lnk`).
- Li, L. et al. 2011, *Geophys. Res. Lett.* 38, L23201, doi:10.1029/2011GL050053 (NASA NTRS
  20110023012).
- Lisse, C. M. et al. 2021, *Icarus* 356, 114072, doi:10.1016/j.icarus.2020.114072
  (arXiv:2009.02277), Table 2.
- Lombardo, N. A. et al. 2019, *ApJ* 881, L33, doi:10.3847/2041-8213/ab3860 (arXiv:1908.01926).
- McKay, C. P., Pollack, J. B., Courtin, R. 1989, *Icarus* 80, 23,
  doi:10.1016/0019-1035(89)90155-3.
- Niemann, H. B. et al. 2010, *J. Geophys. Res.* 115, E12006, doi:10.1029/2010JE003659.
- NIST Chemistry WebBook, ethane (C74840) and acetylene (C74862), phase change data (read
  2026-12-18).
- Robinson, T. D. et al. 2014, *PNAS* 111, 9042, doi:10.1073/pnas.1403473111 (arXiv:1406.3314,
  read).
- Smith, P. H. 1980, *J. Geophys. Res.* 85, 5943, doi:10.1029/JA085iA11p05943 (abstract, read).
- Tomasko, M. G. et al. 2008a, *Planet. Space Sci.* 56, 669, doi:10.1016/j.pss.2007.11.019.
- Tomasko, M. G. et al. 2008c, *Planet. Space Sci.* 56, 648 (abstract, HAL hal-03785599).
- Tomasko, M. G., Smith, P. H. 1982, *Icarus* 51, 65, doi:10.1016/0019-1035(82)90030-6 (not
  opened: no abstract found).
- Tomasko, M. G., West, R. A. 2009, in *Titan from Cassini-Huygens*, ch. 12,
  doi:10.1007/978-1-4020-9215-2_12.
- Trainer, M. G. et al. 2006, *Proc. Natl. Acad. Sci.* 103, 18035, doi:10.1073/pnas.0608561103.
- Vinatier, S. et al. 2015, *Icarus* 250, 95, doi:10.1016/j.icarus.2014.11.019 (not opened; read in
  Bézard et al. 2018, § 3.2).
