# Study: radiative transfer audit

> Written 2026-11-22 for PR 2b of the planet model (the radiative transfer
> ported into the `science` crate). Legacy line numbers refer to the tag
> [`legacy-final`](https://github.com/cyboooooorg/map-generator/tree/legacy-final)
> (`git show legacy-final:crates/mapgen/src/planet/<file>`). The reader's
> article is
> [`docs/science/radiative-transfer.md`](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/radiative-transfer.md).

## Purpose and method

Before the port, every number and every citation of the legacy modules
`column.rs`, `spectrum.rs`, `ktable.rs`, `fast_math.rs`, `shortwave.rs` and
the atmosphere part of `albedo.rs` (with `climate.rs` and `atmosphere.rs`
where the column calls them), plus `crates/mapgen/data/OPACITY.md` and
`tools/opacity-table`, was checked against the literature. Three
verification passes (column, spectrum, shortwave) checked DOIs through
Crossref, read NIST WebBook pages and arXiv full texts, extracted the open
PDFs, and rebuilt what could be rebuilt (the MT_CKD nodes, the CO2
continuum tail, the CIA table, the Shomate heat capacities).

Verdicts: CONFIRMED, DIFFERS, NOT ACCESSIBLE (paywalled or not retrieved,
"secondhand" when only a page quoting the source was read), CALIBRATION
(needs a `Calibration:` record), DEFINITION, UNSOURCED. The three reports
follow in full, one set of tables per legacy file; the sections after them
hold the provenance, the decisions and the open items.

## Decisions taken with the user (2026-11-22)

1. **Water saturation.** The constant-latent-heat curve is replaced by the
   IAPWS saturation curve (Wagner & Pruss 1993, doi:10.1063/1.555926; IAPWS SR1-86(1992)
   saturation pressure; sublimation per IAPWS below the triple point). The
   old curve overshoots by +58 % at 600 K and gives 367 bar at the critical
   point instead of 220.64.
2. **Scope split (option B).** This PR's Bond albedo takes the ground
   albedo as one input number. The surface cover (ice line, frost, icy age,
   ocean fraction, ice sheets) comes with the global climate in a later PR.
   Earth's ground albedo for tests is 0.122 (Kato et al. 2018, CERES EBAF
   Ed4 clear-sky surface, 29.8 / 243.8). The cloud albedo is recalibrated in
   two steps: the clear-sky top-of-atmosphere albedo 0.149-0.156 first, then
   the all-sky Earth Bond albedo 0.293 (Stephens et al. 2015; Kato 2018:
   0.2915). Not 0.30.
3. **Rayleigh.** Per-gas cross-sections from refractive indices (He et al.
   2021 and the per-gas sources of the shortwave report) replace the
   polarizability-squared rule; CO2/N2 = 2.5 per molecule falls out of it
   (Kopparapu et al. 2013, section 2.2.1).
4. **NH3 and the air's absorption.** NH3 cp is 35.65 J/(mol K) (NIST
   Shomate). The clear-sky air absorption anchor is 72-73 W/m2 (Kim &
   Ramanathan 2008; CERES 73.0).
5. **Citations.** Every wrong DOI or section is fixed as the reports say:
   Meador & Weaver TSATRT, Haus 2016 10.1016/j.icarus.2016.02.048, Li 2011
   10.1029/2011GL050053, Pierrehumbert sections 3.6 and 2.6, Niemann 2010,
   the CIA 2024 file documented by HITRAN2024 / Terragni with its component
   sources, the Kopparapu attributions.
6. **Numerical choices with no source** (g-split, levels per decade, top
   share, OPAQUE, the 0.2-5 um range and 240 bands, THIN, memo sizes) are
   stated as such, with their convergence tests. The **physical
   calibrations** (CH4 grey stand-in, cloud H2O bar, deck SO2 / minimum
   temperature / onset, haze) say what was searched and not found, with the
   sourced routes the reports suggest as future work.
7. **The Myhre 3.7 W/m2 anchor** is not like for like (adjusted all-sky
   against instantaneous clear-sky). The page says a like-for-like anchor
   is to be found; none is invented.
8. **Paywalled and unread** (Kasting 1991 Appendix B, Manabe & Wetherald
   1967 equation 2, Pierrehumbert equation 2.33, Bucholtz 1995 table, CRC
   polarizabilities, Sobolev 1975): the page says so and gives the indirect
   confirmation the reports found.

## Part 1: the longwave column (`column.rs`, and what `climate.rs` and `atmosphere.rs` give it)

### column.rs

| legacy line | name | value | claimed source | verdict | citation to use | URL |
| --- | --- | --- | --- | --- | --- | --- |
| 12-14, 286-291 | CO2 moist pseudo-adiabat (`co2_lapse`) | formula | Kasting 1991, App. B ("from memory, not checked") | Citation CONFIRMED; Appendix B content NOT ACCESSIBLE (Elsevier paywall, NTRS record is a different conference abstract). That Kopparapu 2013 follow "the methodology in Appendix B of Kasting (1991)" is CONFIRMED (Kopparapu §2). | Kasting, J. F. 1991, *Icarus* 94(1), 1-13, doi:10.1016/0019-1035(91)90137-I | https://doi.org/10.1016/0019-1035(91)90137-I |
| 289 | Kopparapu follow it "in the upper troposphere" | n/a | Kopparapu 2013, arXiv:1301.6674v2 | CONFIRMED: "a moist CO2 adiabat was used in the upper troposphere when condensation was encountered, following the methodology in Appendix B of Kasting (1991)" (§2). | Kopparapu, Ramirez, Kasting et al. 2013, *ApJ* 765, 131, doi:10.1088/0004-637X/765/2/131, §2 | https://arxiv.org/abs/1301.6674 |
| 5-8, 290, 311 | Moist adiabat, "his eq. 2.33", "§2.7" | `d ln T/d ln p_a = (R_a/c_pa)(1+Lr/(R_aT))/(1+(...)r)` | Pierrehumbert 2010 §2.7, eq. 2.33 | §2.7 CONFIRMED to be "The moist adiabat" (p.103, book contents). Eq. 2.33 = the moist adiabat: SECONDHAND only (search result of arXiv:2210.05963 appendix calls the book's moist adiabat "(2.33)"); equation text not read. Treat the number as unverified until the book is opened. | Pierrehumbert, R. T. 2010, *Principles of Planetary Climate*, CUP, §2.7 "The moist adiabat", p.103, eq. 2.33 (to check) | https://assets.cambridge.org/97805218/65562/frontmatter/9780521865562_frontmatter.pdf (contents) |
| 31-34 | Simpson-Nakajima limit | n/a | Nakajima, Hayashi & Abe 1992 | CONFIRMED (title: "A Study on the 'Runaway Greenhouse Effect' with a One-Dimensional Radiative-Convective Equilibrium Model"); Goldblatt 2013 itself says the limit "was first found by Simpson in 1927 ... elucidated by Nakajima et al." | Nakajima, Hayashi & Abe 1992, *J. Atmos. Sci.* 49(23), 2256-2266, doi:10.1175/1520-0469(1992)049<2256:ASOTGE>2.0.CO;2 | https://doi.org/10.1175/1520-0469(1992)049%3C2256:ASOTGE%3E2.0.CO;2 |
| 43, 370-375 | `relative_humidity` | `RH_s (Q-0.02)/(1-0.02)` | Manabe & Wetherald 1967, eq. 2 ("from memory, not checked") | Citation CONFIRMED (Crossref). Formula: NOT ACCESSIBLE in the paper (AMS 403, no open PDF). Corroborated secondhand by climlab's `ManabeWaterVapor` (`RH_profile = RH_s*((Q-0.02)/(1-0.02))`, "following Manabe 1967") and by arXiv:2006.03098 (quoted in a search result: Phi = Phi_s (p/ps-0.02)/(1-0.02), "surface 77 %"). Equation number "2" unverified. | Manabe, S. & Wetherald, R. T. 1967, *J. Atmos. Sci.* 24(3), 241-259, doi:10.1175/1520-0469(1967)024<0241:TEOTAW>2.0.CO;2 | https://doi.org/10.1175/1520-0469(1967)024%3C0241:TEOTAW%3E2.0.CO;2 ; https://climlab.readthedocs.io/en/main/_modules/climlab/radiation/water_vapor.html |
| 373-374 | "the profile of the habitable-zone columns of Kasting et al. 1993 and Kopparapu et al. 2013" | n/a | Kasting 1993, Kopparapu 2013 | DIFFERS for Kopparapu: the 2013 text read (§3.1, §3.5, §5) uses "a fully saturated troposphere that maximizes the greenhouse effect", with no Manabe-Wetherald profile (MW67 appears only in the reference list). Kasting 1993 use not verified (search found nothing). Drop both attributions, or cite only what is read. | n/a | https://ar5iv.labs.arxiv.org/html/1301.6674 |
| 667 | "stays saturated, as Kasting 1988 and Kopparapu et al. 2013 take their moist and runaway atmospheres" | n/a | Kasting 1988; Kopparapu 2013 | Kopparapu CONFIRMED (§3.1 "fully saturated 'Earth' model", §2 inner edge "moist pseudoadiabat"). Kasting 1988 (*Icarus* 74, 472) NOT CHECKED (not fetched). | Kopparapu 2013 §2, §3.1 | as above |
| 58 | SIGMA 5.670374419e-8 | | CODATA 2018 exact | Not re-fetched; standard exact SI value. Definition. | CODATA 2018 / SI 2019 | https://physics.nist.gov/cgi-bin/cuu/Value?sigma |
| 61 | R_GAS 8.314462618 | | CODATA 2018 exact | Same; Definition (k_B N_A, SI 2019). | CODATA 2018 | https://physics.nist.gov/cgi-bin/cuu/Value?r |
| 71 | N2_CP | 29.12 | NIST/JANAF (from memory) | CONFIRMED: Shomate 100-500 K (A 28.98641 ... E 0.000117) at 298.15 K gives 29.124. Page does not print Cp; value is computed. | Chase 1998, *NIST-JANAF Thermochemical Tables* 4th ed., J. Phys. Chem. Ref. Data Monograph 9, via NIST WebBook | https://webbook.nist.gov/cgi/cbook.cgi?ID=C7727379&Units=SI&Mask=1#Thermo-Gas |
| 72 | CO2_CP | 37.13 | same | CONFIRMED: Shomate 298-1200 K gives 37.130. | same | https://webbook.nist.gov/cgi/cbook.cgi?ID=C124389&Units=SI&Mask=1#Thermo-Gas |
| 73 | CH4_CP | 35.69 | same | CONFIRMED: WebBook states Cp,gas 35.69 at 298.15 K (the 298-1300 K Shomate evaluates to 35.65, just inside its range start). | same | https://webbook.nist.gov/cgi/cbook.cgi?ID=C74828&Units=SI&Mask=1#Thermo-Gas |
| 74 | NH3_CP | 35.06 | same | **DIFFERS**: Shomate 298-1400 K (A 19.99563 B 49.77119 C -15.37599 D 1.921168 E 0.189174) gives **35.65**; 35.06 looks like a digit transposition. Use 35.65. | same | https://webbook.nist.gov/cgi/cbook.cgi?ID=C7664417&Units=SI&Mask=1#Thermo-Gas |
| 75 | SO2_CP | 39.87 | same | CONFIRMED: Shomate 298-1200 K gives 39.874. | same | https://webbook.nist.gov/cgi/cbook.cgi?ID=C7446095&Units=SI&Mask=1#Thermo-Gas |
| 76 | O2_CP | 29.38 | same | CONFIRMED: Shomate 100-700 K gives 29.383. | same | https://webbook.nist.gov/cgi/cbook.cgi?ID=C7782447&Units=SI&Mask=1#Thermo-Gas |
| 86-91 | `steam_cp` Shomate (A..E) | 30.092, 6.832514, 6.793435, -2.53448, 0.082139 (<1700 K); 41.96426, 8.622053, -1.49978, 0.098119, -11.15764 (>=1700 K) | NIST WebBook, Chase 1998 ("checked") | CONFIRMED digit for digit (ranges 500-1700 K and 1700-6000 K). Note: the legacy applies the 500-1700 K set below 500 K (valid range starts at 500 K); it gives 33.60 at 300 K (comment says 33.6, ok) and 51.2 at 2000 K (comment "to 52": 51.2). | same | https://webbook.nist.gov/cgi/cbook.cgi?ID=C7732185&Units=SI&Mask=1#Thermo-Gas |
| 102 | OPAQUE | 4.248354255291589e-18 | `exp(-40)` | Numerical convention, not physics (exp(-40) = 4.2484e-18 checked). Label `Definition:` of the cut-off or `Calibration:` (numerical). | n/a | n/a |
| 110 | LEVELS_PER_DECADE | 20 | `Calibration:` convergence vs a 2.5x finer grid (0.13-0.21 W/m2, CO2 thermostat 0.7-4.7 %) | CALIBRATION (numerical convergence of the code itself). Data searched: none exist, it is a property of the discretisation; reproducible by the stated test. | n/a | n/a |
| 118 | PLATEAU_LEVELS_PER_DECADE | 80 | convergence test `the_plateaus_grid_is_converged` (< 0.5 W/m2 vs 2x) | CALIBRATION (numerical convergence). Same. | n/a | n/a |
| 123 | MAX_LEVELS | 1280 | 8 decades x 2 x 80 | Definition (array size, derived). | n/a | n/a |
| 131-132 | TOP_SHARE 1e-3, TOP_BAR 1e-4 | | "emitting levels of water (near 1e-3 bar) stay inside" | CALIBRATION (numerical choice, no source). Stated basis: keeps water's emitting levels inside the column. No convergence study quoted for these two; should get one (e.g. top moved 10x) to be sourced by test. | n/a | n/a |
| 143 | CLOUD_TOP_SHARE | 580/985.5 = 0.5885 | Rossow & Schiffer 1999 §6a, Table 4, D2 1986; Trenberth & Smith 2005 | CONFIRMED. R&S text read: "The global annual mean cloud top pressure, Pc, is 580 mb ... (Table 4)" in §6a "Average cloud properties"; Table 4 (D2, 1986, global annual mean): cloud-top pressure 580 mb, optical thickness 3.8. Trenberth & Smith: 985.50 hPa confirmed (abstract: "Global mean total surface pressure is 985.50 hPa"). | R&S: Rossow & Schiffer 1999, *BAMS* 80(11), 2261-2287 (Crossref; GISS lists 2288), doi:10.1175/1520-0477(1999)080<2261:AIUCFI>2.0.CO;2, §6a, Table 4. T&S: Trenberth & Smith 2005, *J. Climate* 18(6), 864-875, doi:10.1175/JCLI-3299.1 | https://www.giss.nasa.gov/pubs/docs/1999/1999_Rossow_ro04100j.pdf ; https://doi.org/10.1175/JCLI-3299.1 |
| 149 | CLOUD_IR_DEPTH 3.8/2.0 | 1.9 | R&S §5 `tau_ir = tau/2.0` ("checked") | CONFIRMED: §5 "The cloud optical thickness at IR wavelengths ... related to the optical thickness at VIS wavelengths by an empirical formula: tau_ir = tau/2.0 (see references in Rossow et al. 1989; Minnis et al. 1993b)". Emissivity 0.957 checked arithmetically (1-exp(-1.66*1.9)). | R&S 1999 §5 | as above |
| spectrum.rs:82 (used at l.150) | DIFFUSIVITY | 1.66 | Elsasser 1942 | Not in this group's scope; not checked. | | |
| 166 | TROPOPAUSE_BAR | 0.1 | Robinson & Catling 2014 | CONFIRMED (title: "Common 0.1 bar tropopause in thick atmospheres set by pressure-dependent infrared transparency"; Earth, Titan, giant planets listed in abstract/press; abstract fetched only partly: listing of bodies not verified word for word). Legacy citation "7, 12" is vol. 7, first page 12 (pp. 12-15). | Robinson & Catling 2014, *Nature Geosci.* 7(1), 12-15, doi:10.1038/ngeo2020 | https://arxiv.org/abs/1312.6859 |
| 1307 test | moist plateau 282 | 282 W/m2 | Goldblatt et al. 2013 | CONFIRMED in the paper text: "Thus the Simpson-Nakajima radiation limit emerges as 282 W m-2 (Fig. 2), lower than previous estimates (e.g. 310 W m-2)". Note the 2014 corrigendum (doi:10.1038/ngeo2296) concerns the absorbed-solar figure (294 -> 286), not the 282. | Goldblatt, Robinson, Zahnle & Crisp 2013, *Nature Geosci.* 6(8), 661-667, doi:10.1038/ngeo1892 (Fig. 2) | https://doi.org/10.1038/ngeo1892 ; open copy https://dspace.library.uvic.ca/bitstreams/0008db2d-44f0-475b-b8b1-3603484a8496/download |
| 1308 test | 283 | 283 W/m2 | Boukrouche, Lichtenberg & Pierrehumbert 2021 §III.1 | CONFIRMED (ar5iv): "The tropospheric radiation limit is about OPR_inf = 283 W m-2" (§III.1). The Fig. 10 caption (§III.2) says 281. | Boukrouche, Lichtenberg & Pierrehumbert 2021, *ApJ* 919(2), 130, doi:10.3847/1538-4357/ac1345, §III.1 | https://arxiv.org/abs/2107.14150 |
| 1308-1309 test | 280 | 280 W/m2 | Hamano et al. 2015 | CONFIRMED (ar5iv): "Our model yields a radiation limit of 280 W m-2" (§3 and Appendix). | Hamano, Kawahara, Abe, Onishi & Hashimoto 2015, *ApJ* 806(2), 216, doi:10.1088/0004-637X/806/2/216 (Crossref checked), arXiv:1505.03552 | https://arxiv.org/abs/1505.03552 |
| 1309-1310 test | tolerance "5 % covers 280-283" | +-14 W/m2 | | 282 +-14 = 268-296, covers 280 and 283. Arithmetic fine, but it is a wide band (the column gives ~284 own, ~295 at 360 K). The tolerance itself is a choice. | n/a | n/a |
| 1353 test | "maximum near 350-400 K, Goldblatt 2013" | peak <= 6 % above plateau | Goldblatt 2013 (climate.rs:401 says "Fig. 1") | NOT CONFIRMED: Goldblatt's text speaks of an "overshoot ... hump of stability" (§ on Fig. 4) but the extracted text gives no 350-400 K peak position or "few percent". "Fig. 1" is spectra (4 um window), the 282 limit is Fig. 2. Figures themselves not viewed. The 6 % is the code's own bound (tier-2 regression, not a source). | Goldblatt et al. 2013 Fig. 2 | as above |
| 332 (climate.rs) test 1350 | 500-640 K plateau flat | | Boukrouche 2021 | see STEAM_MAX_BAR below | | |
| 667 | `levels`/`stratospheric_methane_bar` | formula (cold-trapped CH4 = psat(skin)/P_trop * P) | none (reasoning) | NO SOURCE: the cold-trap-at-0.1-bar construction is the code's own model (uses TROPOPAUSE_BAR + skin T + methane_saturation_bar). Each ingredient is sourced; the combination is a modelling choice. | n/a | n/a |
| 564 | SHORTWAVE_LEVELS_PER_DECADE | 3 | `Calibration:` vs 16 per decade (albedo < 1e-3, absorption < 1 W/m2) | CALIBRATION (numerical convergence). Same status as LEVELS_PER_DECADE. | n/a | n/a |
| 569 | SHORTWAVE_TOP_SHARE | 1e-2 | "air above holds 1 % of the gases" | CALIBRATION (numerical choice, no source, no convergence test quoted). | n/a | n/a |
| 951 | NEGLIGIBLE | 1e-7 | "about the precision of single-precision sums" | Definition/numerical (f32 epsilon ~ 1.2e-7: checked arithmetically). | n/a | n/a |
| 517 | REMEMBERED | 1024 | cache size | Not physics. | n/a | n/a |
| 164-166 | skin temperature factor (via climate.rs `tropopause_k`) | 2^-1/4 = 0.8409 | Pierrehumbert 2010 §4.3 "from memory" | **DIFFERS (section)**: book contents show §4.3 is "The gray gas model" (p.199); the skin temperature is §3.6 "Optically thin atmospheres: the skin temperature" (p.169). The factor 2^-1/4 itself is the standard result; the equation text was not read. | Pierrehumbert 2010 §3.6, p.169 | contents PDF above |

### climate.rs (only what the column calls)

| legacy line | name | value | claimed source | verdict | citation to use | URL |
| --- | --- | --- | --- | --- | --- | --- |
| 277 | `tropopause_k` | `T_eff 2^-1/4` | Pierrehumbert 2010 §4.3 (from memory) | **DIFFERS (section)**: should be §3.6 (see above). | Pierrehumbert 2010, §3.6 | |
| 717 | WATER_CRITICAL_K | 647.096 K | IAPWS-95 | CONFIRMED: IAPWS-95 release: Tc = 647.096 K, rho_c = 322 kg/m3. | IAPWS R6-95 (2016/2018 revision) | https://iapws.org/documents/release/IAPWS-95.download |
| 720 | WATER_CRITICAL_BAR | 220.64 | IAPWS-95 | CONFIRMED: pc = 22.064 MPa (IAPWS industrial formulation / IAPWS-95 critical parameters). | IAPWS R6-95 / R7-97(2012) | https://iapws.org/documents/release/IF97-Rev.download |
| 5xx | WATER_TRIPLE_K / BAR | 273.16 K, 0.00611657 bar | "IAPWS" | CONFIRMED: 273.16 K (definition), 611.657 Pa. Note IAPWS-95 (2018 rev.) computes pt = 611.654771 Pa from its own equation; 611.657 is the older/IF97 value; difference 4e-6 relative. | IAPWS R6-95 | as above |
| 748-750 | WATER_LATENT_J_KG | 2.4e6 | "between 2.50e6 at 0 C and 2.26e6 at 100 C" | CALIBRATION (a chosen mean, no source for the mean). Endpoints plausible: NIST gives 44.76 kJ/mol = 2.485e6 J/kg at 280 K. Basis stated: puts boiling point at 373 K (checked: model 1.005 bar at 373.15 K) and 288 K within 5 % (checked: model 16.3 hPa; NIST sat. 288 K not fetched, 280 K: model 0.00970 vs NIST 0.0099182 bar, -1.8 %). Data that would allow sourcing: IAPWS-95 / NIST saturation tables (fetched above, T-dependent L). **Caveat found**: constant L overshoots badly at high T. Model vs NIST psat: 360 K -2.9 %, 400 K +4.2 %, 440 K +13.8 %, 480 K +24.9 %, 520 K +36.5 %, 560 K +47.9 %, 600 K +58.1 %, 640 K +65.6 %; at WATER_CRITICAL_K the model gives 367 bar against 220.64 bar. This sits in the steam/moist-plateau range (500-640 K) used by the column. | NIST WebBook water saturation table (IAPWS-95): https://webbook.nist.gov/cgi/fluid.cgi?Action=Data&Wide=on&ID=C7732185&Type=SatP&Digits=5&THigh=640&TLow=280&TInc=40&RefState=DEF&TUnit=K&PUnit=bar&DUnit=mol%2Fl&HUnit=kJ%2Fmol&WUnit=m%2Fs&VisUnit=uPa*s&STUnit=N%2Fm | |
| 753 | WATER_R_V | 461.5 | (none) | CONFIRMED derived: R/M_w = 8.314462618/0.018015268 = 461.52 J/(kg K). Definition (needs M_w = 18.015268 g/mol, IUPAC). | CODATA R + IUPAC atomic weights | |
| 758 | WATER_L_OVER_R | 2.4e6/461.5 = 5200.4 K | | see WATER_LATENT_J_KG (CALIBRATION). | | |
| 764 | `water_saturation_bar` "Clausius-Clapeyron from the triple point, Pierrehumbert 2010 §2.1" | | Pierrehumbert §2.1 | **DIFFERS (section)**: §2.1 is "Overview"; phase change and Clausius-Clapeyron are §2.6 "Thermodynamics of phase change" (p.96). Law CONFIRMED textbook; accuracy per the table above. | Pierrehumbert 2010 §2.6 | contents PDF |
| 332 | STEAM_MAX_BAR | 70 bar | `Calibration:` on the column of #441 + Boukrouche 2021 §III.1, Goldblatt 2015 | CALIBRATION, basis partly sourced. Read: Boukrouche §III.1: flat "between 300 and 1800 K in the 260 bar case, and between 300 and 1050 K in the 10 bar case", breakdown "reaches a constant value of about 1800 K", "strongly depends on the surface pressure, at least up to about 295 bars" (CONFIRMED; the legacy phrase "as the steam thickens to 295 bar" matches). Goldblatt 2015 (Crossref: *Astrobiology* 15(5), 362-370, doi:10.1089/ast.2014.1268, arXiv:1503.04835): OLR rises again past ~1500 K via the 4 um window (§3.1, CONFIRMED); his case is 260 bar. The 70 bar value itself is the code's cap (fit so the plateau ends at 1800 K), not in any source. Data searched: Boukrouche's own Fig. (OPR vs Ts for 1-295 bar) would be the data to source it; not extracted. | Boukrouche et al. 2021 §III.1; Goldblatt 2015 §3.1 | https://arxiv.org/abs/2107.14150 ; https://arxiv.org/abs/1503.04835 |
| 306-310 | SIMPSON_NAKAJIMA_W_M2 | 282 | see column.rs tests | CONFIRMED (see above). | | |
| 160-215 | CH4_OPACITY | 13.4 | Calibration on Titan 93.7 K (Fulchignoni 2005) and 5.65 % CH4 (Niemann 2005), anti-greenhouse of McKay 1991 | CALIBRATION, legitimate in kind (no radiative data for a grey N2-CH4 CIA over 0-650 cm-1 in the repo; spectral CIA tables exist (e.g. HITRAN CIA N2-N2/N2-CH4) and would let it be sourced, not searched here). Anchors checked: Fulchignoni et al. 2005, *Nature* 438, 785-791: surface 93.65 +-0.25 K, 1467 hPa (CONFIRMED; 93.7 is a rounding). **DIFFERS**: 5.65 % surface CH4 is from Niemann et al. 2010, *JGR Planets* 115, E12006, doi:10.1029/2010JE003659 (Crossref checked), which supersedes the 2005 *Nature* 438, 779-784 value; the legacy cites "Niemann et al. 2005, doi:10.1038/nature04122" for 5.65 % (this figure was found only in the 2010 paper in the search; the 2005 value was not read). McKay et al. 1991 (*Science* 253(5024), 1118-1121, doi:10.1126/science.11538492): CONFIRMED surface 94 K, greenhouse +21 K, anti-greenhouse -9 K, effective 82 K (abstract summary). Its attribution to CIA of N2, CH4, H2 confirmed. | Fulchignoni et al. 2005; Niemann et al. 2010 | https://doi.org/10.1029/2010JE003659 ; https://sci.esa.int/web/cassini-huygens/-/55210-fulchignoni-et-al-2005 |
| 184-215 | CH4_SATURATION_BAR | 0.01 bar | `Calibration, no source` on 3 constraints | CALIBRATION. Basis listed (Titan 93.7 K; warming 1 to 10 bar of CH4 under a third of 0.01 to 0.1 bar; seed 182 planet d under 150 K). Data searched in this study: none found for a methane-saturating CIA greenhouse beyond Titan; the logarithmic-saturation argument cites Pierrehumbert 2010 §4.4 ("Real gas radiation: basic principles", p.216 per contents; the log-forcing claim in that section unverified). | | |
| 168-175 | CH4_NEAR_IR_MAX 0.5, CH4_NEAR_IR_HALF_BAR 0.002 (consumers of `stratospheric_methane_bar`) | | layer argument; McKay 1991; Robinson & Catling 2012 | CH4_NEAR_IR_MAX: Definition-like (thin-layer argument; its "Wikipedia 13 K" line is not a source). HALF_BAR: CALIBRATION (anchored on 0.306 share from (94/103)^4 ... note (94/103)^4 = 0.694, i.e. a kept share 0.694 and a sent-back share 0.306: consistent). Robinson & Catling 2012 *ApJ* 757, 104 §4.3 "1.5 of 2.6 W/m2": NOT CHECKED (arXiv abstract page only). | | https://arxiv.org/abs/1209.1833 |
| 150-155 | `RELATIVE_HUMIDITY` 0.77 (used by the climate; the column takes it as surface RH) | 0.77 | Manabe & Wetherald 1967 surface value ("from memory") | NOT ACCESSIBLE in the paper; 0.77 corroborated secondhand (climlab default `relative_humidity=0.77`; arXiv:2006.03098 quote "77 %"). | MW67 | |

### atmosphere.rs

| legacy line | name | value | claimed source | verdict | citation to use | URL |
| --- | --- | --- | --- | --- | --- | --- |
| 593-606, 616-620 | CO2_FROST triple_k | 216.6 K | NIST "from memory, not checked" | CONFIRMED: NIST 216.58 K (Marsh 1987; Angus et al. 1976). 216.6 is a rounding (0.02 K). | NIST WebBook CO2 phase-change data | https://webbook.nist.gov/cgi/cbook.cgi?ID=C124389&Units=SI&Mask=4#Thermo-Phase |
| same | CO2_FROST triple_bar | 5.185 bar | same | CONFIRMED: 5.185 bar (Angus, Armstrong et al. 1976). | same | same |
| same | CO2 sublimation enthalpy | 26 100 J/mol | same | CONFIRMED: 26.1 kJ/mol at 207 K (Stephenson & Malanowski 1987); other entries 25.2-27.2. Held constant below the triple point; "1 atm sublimation at 194.7 K": NIST normal sublimation/boiling 194.686 K (Span-Wagner table), consistent. | same | same |
| 905 | CO2_CRITICAL_K | 304.13 K | NIST "from memory" | CONFIRMED against the Span & Wagner EOS used by the WebBook fluid page: 304.1282 K (rounds to 304.13). The phase-change page lists 304.18 K (Suehiro 1996, a different measurement). | Span & Wagner 1996, *J. Phys. Chem. Ref. Data* 25(6), 1509-1596 | https://webbook.nist.gov/cgi/fluid.cgi?TLow=216&THigh=217&TInc=1&Applet=on&Digits=5&ID=C124389&Action=Load&Type=SatP&TUnit=K&PUnit=bar |
| 906 | CO2_CRITICAL_BAR | 73.77 | same | CONFIRMED: 73.773 bar (Span & Wagner). | same | same |
| 909-926 | `co2_latent_j_mol` | 16.6 kJ/mol from the triple-critical C-C line | "gives 35 bar at 273 K, the 34.9 bar Kopparapu 2013 take there" | Computed 16.61 kJ/mol (checked) and 34.87 bar at 273 K (checked). **DIFFERS (attribution)**: Kopparapu 2013 do not give 34.9 bar; §2 says CO2 varied "from 1 to 37.8 bar (the saturation CO2 partial pressure at that temperature)" at 273 K, §3.3 says "1 to 35 bars". Against NIST/Span-Wagner the model is within 0.6 % at 220-300 K (220 K 5.98 vs 5.991; 240 K 12.75 vs 12.825; 260 K 24.19 vs 24.188; 280 K 41.88 vs 41.607; 300 K 67.39 vs 67.131 bar). Real vaporisation enthalpy is 15-19 kJ/mol over the range (NIST: 18.996-3.817 = 15.2 at 220 K; 17.0-... falls to 0 at Tc), so 16.6 is a mean, justified by the fit. Source the curve by the fit above, not by Kopparapu. | NIST WebBook CO2 saturation table (Span & Wagner) | https://webbook.nist.gov/cgi/fluid.cgi?Action=Data&Wide=on&ID=C124389&Type=SatP&Digits=5&THigh=300&TLow=220&TInc=20&RefState=DEF&TUnit=K&PUnit=bar&DUnit=mol%2Fl&HUnit=kJ%2Fmol&WUnit=m%2Fs&VisUnit=uPa*s&STUnit=N%2Fm |
| 935-946 | `co2_saturation_bar` | piecewise | | Law as above; fine for 216-304 K. Below the triple point it is a constant-enthalpy sublimation line from 5.185 bar (one point checked at the triple point only). | | |
| 612-630 | CH4_FROST triple_k / bar | 90.7 K, 0.117 bar | NIST "from memory" | CONFIRMED: NIST 90.67 +-0.03 K (average of 25), 0.1169 +-0.0006 bar; EOS (Setzmann & Wagner 1991) gives 0.11696 bar at 90.694 K. | Setzmann & Wagner 1991, *J. Phys. Chem. Ref. Data* 20(6), 1061-1155 | https://webbook.nist.gov/cgi/cbook.cgi?ID=C74828&Units=SI&Mask=4#Thermo-Phase |
| 629 | CH4 sublimation enthalpy | 9100 J/mol | NIST "from memory" | **DIFFERS**: NIST lists 9.7 (72 K, Stephenson & Malanowski 1987), 9.2 (72 K, Bondi 1963), 10.0 (84 K, Jones 1960), 9.7 (63 K, Tickner & Lossing 1951), 9.62 (77 K, Stull 1947) kJ/mol; none is 9.1. Sourced option: fusion 0.9392 kJ/mol at 90.67 K (Vogt & Pitzer 1976, in NIST) + vaporisation at the triple point from the Setzmann-Wagner EOS (not extracted), or the 9.62-9.7 kJ/mol values. | | |
| 759 | CH4 boils_k | 111.67 K | NIST "from memory" | CONFIRMED: NIST EOS normal boiling point 111.667 K. (Phase-change page average is 111 +-2.) | Setzmann & Wagner 1991 | https://webbook.nist.gov/cgi/fluid.cgi?TLow=90.694&THigh=100&TInc=10&Applet=on&Digits=5&ID=C74828&Action=Load&Type=SatP&TUnit=K&PUnit=bar&DUnit=mol%2Fl&HUnit=kJ%2Fmol&WUnit=m%2Fs&VisUnit=uPa*s&STUnit=N%2Fm&RefState=DEF |
| 821 | CH4 critical_k | 190.56 K | NIST "from memory" | CONFIRMED: 190.564 K, 45.992 bar (EOS). | same | same |
| 849-851 / 768-778 | `methane_saturation_bar` (constant L between triple and boiling) | L/R = 1042.7 K | NIST (both points) | Law derived from two sourced points. Check vs EOS (NIST): 100 K 0.341 vs 0.34376 (-0.9 %); 130 K 3.78 vs 3.673 (+2.9 %); 160 K 17.0 vs 15.92 (+6.8 %); 190 K 47.6 vs 45.19 (+5.3 %). Above the triple point the line is extrapolated beyond its 90.7-111.7 K support; error up to 7 % at 160 K. Radiating CH4 is evaluated at the skin T (about 70-100 K for Titan-like: inside support). | NIST WebBook methane saturation (Setzmann & Wagner) | https://webbook.nist.gov/cgi/fluid.cgi?Action=Data&Wide=on&ID=C74828&Type=SatP&Digits=5&THigh=190&TLow=100&TInc=30&RefState=DEF&TUnit=K&PUnit=bar&DUnit=mol%2Fl&HUnit=kJ%2Fmol&WUnit=m%2Fs&VisUnit=uPa*s&STUnit=N%2Fm |
| 739 | ATM_BAR | 1.01325 | | Definition (standard atmosphere, exact 101 325 Pa). | | |
| 790 | SEA_METHANE_SHARE | 0.5 | Glein & Shock 2013, Tan et al. 2013, Niemann 2005 ("from the plan / memory, not checked") | NOT CHECKED (outside the column's call path; only the cold-trap uses pure-methane `saturation_bar`, not the activity). Listed for the next group. | | |

### Things the legacy code does that no source supports

1. `WATER_LATENT_J_KG = 2.4e6` held constant: psat is up to +66 % off at 640 K and gives 367 bar at the critical point (220.64 bar). The comment's "within 5 % of the tables at 288 K" holds only near 280-400 K.
2. `steam_cp` is applied below 500 K, outside the Shomate validity range (500-6000 K).
3. `NH3_CP` 35.06 is a transcription error (35.65).
4. Kopparapu 2013 is credited with the Manabe-Wetherald profile and with "34.9 bar at 273 K": neither is in the text read (it uses fully saturated columns and quotes 37.8 / 35 bar).
5. Pierrehumbert 2010 section numbers for the skin temperature (§4.3 -> §3.6) and Clausius-Clapeyron (§2.1 -> §2.6) are wrong; eq. 2.33 is unverified in the book.
6. 5.65 % CH4 is attributed to Niemann 2005; it comes from Niemann 2010 (JGR, doi:10.1029/2010JE003659).
7. CH4 sublimation enthalpy 9.1 kJ/mol matches no NIST entry (9.2-10.0).
8. `TOP_SHARE`/`TOP_BAR`/`SHORTWAVE_TOP_SHARE`: no quoted study; the column top is a choice.
9. The "maximum near 350-400 K, a few percent above the asymptote" of the line-by-line curves is attributed to Goldblatt 2013 (Fig. 1); the text read does not give it, and the 6 % bound in the test is the code's own.
10. `stratospheric_methane_bar` (cold trap at 0.1 bar with the skin temperature) is a modelling construct, each part sourced, the combination not.
11. The moist plateau of the column is ~284 W/m2 from 500 K (own spectral model) and ~295 at 360 K: the "282" anchor is a tolerance test (+-14), not a fitted target (the 282 is only the start of the fixed-point iteration).

### Counts

CONFIRMED: 28 (all Cp but NH3, Shomate water, R&S, T&S, Goldblatt, Boukrouche, Hamano, Robinson & Catling, IAPWS, CO2 and CH4 triple/critical/boiling/sublimation, 70 bar basis quotes, citations by Crossref).
DIFFERS: 9 (NH3 Cp; Pierrehumbert §4.3 -> §3.6 (2 places); Pierrehumbert §2.1 -> §2.6; Kopparapu "34.9 bar"; Kopparapu "relative humidity profile"; CH4 sublimation 9.1; Niemann 2005 -> 2010; Goldblatt "Fig. 1 / 350-400 K").
NOT ACCESSIBLE: 4 (Kasting 1991 App. B text; Manabe & Wetherald eq. 2 / 0.77 in the primary; Pierrehumbert eq. 2.33 text; Kasting 1988 and Kasting 1993 use).
CALIBRATION: 11 (levels/decade x3, TOP_SHARE/TOP_BAR, OPAQUE, STEAM_MAX_BAR, WATER_LATENT_J_KG, CH4_OPACITY, CH4_SATURATION_BAR, CH4_NEAR_IR_HALF_BAR, SHORTWAVE_TOP_SHARE).


## Part 2: spectral absorbers and tables (`spectrum.rs`, `ktable.rs`, `fast_math.rs`, `tools/opacity-table`)

### 1. `spectrum.rs` constants and grid

| Legacy line | Name | Value | Claimed source | Verdict | Detail, DOI, URL |
|---|---|---|---|---|---|
| 116 | `PA_PER_BAR` | 1e5 | none | DEFINITION | 1 bar = 10^5 Pa (SI/ISO definition). Needs a `Definition:` tag. |
| 119 | `AVOGADRO` | 6.022_140_76e23 | CODATA 2018, exact | CONFIRMED | 2019 SI redefinition, exact. CODATA 2018: Tiesinga et al., Rev. Mod. Phys. 93, 025010 (2021), doi:10.1103/RevModPhys.93.025010. Tag as `Definition:` (exact SI value). |
| 122 | `BOLTZMANN` | 1.380_649e-23 | CODATA 2018, exact | CONFIRMED | same, exact SI. |
| 125 | `SIGMA` | 5.670_374_419e-8 | CODATA 2018, exact | CONFIRMED (wording) | Not exact itself but derived from exact h, c, k: 5.670 374 419...e-8 (CODATA 2018). "exact" is imprecise: say "CODATA 2018 value, derived from the exact SI constants". |
| 129 | `C2_CM_K` | 1.438_776_877 cm K | CODATA 2018, 1.438 776 877e-2 m K | CONFIRMED | c2 = hc/k, derived from exact constants. MT_CKD's own code uses 1.4387752 (CODATA 1998, `phys_consts.f90`): 1.5e-6 relative difference, negligible but the table was built with 2018's. |
| 132-139 | `N2/CO2/H2O/CH4/NH3/SO2/O2_KG_MOL` | 28.014, 44.009, 18.015, 16.043, 17.031, 64.058, 31.998 g/mol | IUPAC standard atomic weights (H 1.008, C 12.011, N 14.007, O 15.999, S 32.06) | CONFIRMED (arithmetic), edition not stated | Sums check: N2 2x14.007, CO2 12.011+2x15.999, H2O 2x1.008+15.999, CH4 12.011+4x1.008, NH3 14.007+3x1.008, SO2 32.06+2x15.999, O2 2x15.999. The values are the IUPAC *abridged/conventional* weights (CIAAW 2021 table; H is an interval [1.00784, 1.00811], 1.008 abridged). Add the edition (IUPAC 2021, Prohaska et al., Pure Appl. Chem. 94, 573 (2022), doi:10.1515/pac-2019-0603). Note the duplicate hard-coded 18.015e-3 / 44.009e-3 in `tools/opacity-table/src/main.rs` l.~400 ("as mapgen's"): two copies, must be kept in step (the table units m2/kg depend on them). |
| 66 | `BIN_WIDTH_CM` | 20 cm-1 | "papers fit their bands on 10 cm-1 averages (Jeevanjee & Fueglistaler 2020, section 3a)"; own test: halving moves forcing by 0.006 W/m2 | NOT ACCESSIBLE (citation) / CALIBRATION (choice) | Paper exists: J. Atmos. Sci. 77, 479-497 (2020), "Simple spectral models for atmospheric radiative cooling", doi:10.1175/JAS-D-18-0347.1; I could not read section 3a (no full text). The choice itself is a convergence test (project-internal), i.e. a `Calibration:`-type grid choice; the number 0.006 is not reproducible without `opacity-halved.bin` (see test `halving_bins_keeps_the_forcing`, below). |
| 71 | `SPECTRUM_TOP_CM` | 5000 | "black body at 640 K emits 99.6 % below it" | CONFIRMED (arithmetic) | I computed the Planck fraction below 5000 cm-1 at 640 K: 1 - 0.00379 = 99.62 %. Test tolerance 5e-3 consistent. Tail 43 % at 1800 K also checks (x=4.0, tail ~0.43). Grid choice itself is a definition of the model range. *Note (study 41, #775): the share past 5000 cm-1 at 1800 K is 40.4 % (x = 4.0, from the Planck series), not 43 %; the code's doc now says 40 %.* |
| 83 | `DIFFUSIVITY` | 1.66 | Elsasser 1942; Koll, Jeevanjee & Lutsko 2023 Table 1 uses cos(theta) = 3/5 | CONFIRMED (Koll) / NOT ACCESSIBLE (Elsasser) | Koll et al. 2023 accepted manuscript (https://danielkoll.github.io/files/2023-koll-accepted.pdf) Table 1: "Inverse angular diffusivity factor 3/5" (extracted from the PDF text myself); 1/(3/5)=1.667, code uses 1.66 (differs 0.4 %, acceptable but the two are not the same number: say "Elsasser's 1.66"). Koll et al.: "An analytic model for the clear-sky longwave feedback", J. Atmos. Sci. 80 (2023) (volume/pages not verified; add doi from the journal). Elsasser 1942: *Heat transfer by infrared radiation in the atmosphere*, Harvard Meteorological Studies No. 6, no DOI (book, not retrieved; the 1.66 value is textbook-standard, Goody & Yung 1989). Needs a `Source:`; a textbook secondary citation (Goody & Yung, *Atmospheric Radiation*, 2nd ed., OUP 1989) is easier to check. |
| 167 | `PLANCK_TOTAL` | pi^4/15 | identity | DEFINITION | integral x^3/(e^x-1) = pi^4/15 (exact). |
| 170 | `SERIES_SWITCH` | 2.0 | numerical | DEFINITION (numerical method) | Series switch point, accuracy documented (last term <1e-10). |
| 173 | `BERNOULLI` | B2..B20 (1/6, -1/30, 1/42, -1/30, 5/66, -691/2730, 7/6, -3617/510, 43867/798, -174611/330) | none | CONFIRMED | Standard Bernoulli numbers (Abramowitz & Stegun Table 23.2). Add the citation for the tag. |
| 207 | `INVERSES`, 64 terms | | | DEFINITION | numerical. |
| 247-253 | `MT_CKD_STEP_CM` 50, `MT_CKD_REFERENCE_K` 296, `MT_CKD_REFERENCE_BAR` 1.013 | file's `ref_temp`, `ref_press` | CONFIRMED | `absco-ref_wv-mt-ckd.nc`: `ref_press`=1013.0 (mbar), `ref_temp`=296.0. LBLRTM `contnm.f90` l.88: `P0=1013.`, `T0=296.`. |
| 255-331 | `MT_CKD` (101 nodes: nu, self C at 296 K, self exponent, foreign C) | MT_CKD 4.3, file `absco-ref_wv-mt-ckd.nc`, Mlawer et al. 2012 | CONFIRMED | All 101 nodes (0..5000 step 50) compared with the netCDF at the 10 cm-1 grid node of the same wavenumber (grid starts at -20 cm-1, 2003 points): worst relative difference 3.1e-4 (self), 7.6e-5 (exponent), 3.7e-4 (foreign), i.e. only 4-significant-digit rounding. SHA-256 of the file I downloaded equals the one in OPACITY.md (69944eb8...). Citation: Mlawer, Payne, Moncet, Delamere, Alvarado, Tobin, "Development and recent evaluation of the MT_CKD model of continuum absorption", Phil. Trans. R. Soc. A 370, 2520-2556 (2012), doi:10.1098/rsta.2011.0295. Release: MT_CKD_H2O tag 4.3 published 2024-04-17, https://github.com/AER-RC/MT_CKD_H2O/releases/tag/4.3. NOT regenerable by the tool: no code produces this table (see provenance). The doc comment cites the file but should also give the SHA and the node extraction rule ("value at the file's node at the same wavenumber"). |
| 255 | Formulas of `water_continuum_depth` (self `C_s (296/T)^n (e/p_ref)(296/T) R`, foreign `C_f ((p-e)/p_ref)(296/T) R`, `R = nu tanh(c2 nu/2T)`) | MT_CKD `mt_ckd_h2o_absco` | CONFIRMED | `mt_ckd_h2o_module.f90` (tag 4.3) l.139-160: `rho_rat=(p/ref_press)(ref_temp/T)`, self = `self_absco_ref*(ref_temp/T)**self_texp * vmr * rho_rat * rad`, foreign = `for_absco_ref*(1-vmr)*rho_rat*rad`; `myradfn` = nu (1-exp(-nu/xkt))/(1+exp(-nu/xkt)) = nu tanh. Uses `for_absco_ref`, not `for_closure_absco_ref` (the file also holds a "closure" variant differing by up to 300 % below 5000 cm-1: the code correctly takes the default). |
| 255 | "MT_CKD assumes the 25 cm-1 line cutoff" | MT_CKD README | CONFIRMED | "MT_CKD is consistent with a calculation of the line absorption cut off 25 cm-1 from the line center, as is done in LBLRTM" (https://github.com/AER-RC/MT_CKD_H2O/blob/4.3/README.md). |
| 255 | "50 cm-1 nodes move Earth's OLR by 0.04 W/m2 against the full grid (task 7.1 report)" | project report | NOT ACCESSIBLE | A conversation/report reference, not reproducible from the repo. |
| 396 | `CO2_CIA_K` | [200, 300, 450, 800] K | project choice | CALIBRATION (grid choice) | Four temperature columns chosen by the author; "nearest set" rule is in the doc comment; no record of what was searched. |
| 399-403 | `CO2_CIA_CELL_CM` 20, `CO2_CIA_TOP_CM` 4500 | | | DEFINITION | 4500 is the file's upper limit (`CO2-CO2_2024.cia`: 1-4500 cm-1, 37 sets, HITRAN CIA index). |
| 404-421 | doc of `CO2_CIA`: file `CO2-CO2_2024.cia`, Karman et al. 2019 | | DIFFERS (citation) | File exists: https://hitran.org/data/CIA/main/CO2-CO2_2024.cia (index https://hitran.org/cia/, 1-4500 cm-1, 37 sets; I downloaded it, SHA-256 `9db0856cb008cb147728e3a945f818c60a02370442d492c38d7f8884c9cfadca`, 2.0 MB, on 2026-11-22). Karman et al. 2019, Icarus 328, 160-175, doi:10.1016/j.icarus.2019.02.034 is the *2019* update; the `_2024` CO2-CO2 file belongs to HITRAN2024 and is documented by Terragni, Gordon, et al., "Collision Induced Absorption in HITRAN2024: Enhanced and Improved Data for Atmospheric and Astrophysical Applications" (cited as [A1] in `CIA_Readme_2024.pdf`, https://hitran.org/data/CIA/CIA_Readme_2024.pdf; reference list https://hitran.org/data/CIA/CIA_References_2024.pdf). The data origins per `CIA_Readme_2024`: roto-translational 1-750 cm-1 / 200-800 K: Gruszka & Borysow, Icarus 129, 172 (1997), doi:10.1006/icar.1997.5773; 1120-1800 cm-1 / 375-500 K: Terragni et al., JQSRT 346, 109595 (2025), doi:10.1016/j.jqsrt.2025.109595; 1150-1850 cm-1 / 192-360 K: Baranov, Lafferty & Fraser, J. Mol. Spectrosc. 228, 432 (2004), doi:10.1016/j.jms.2004.04.010; 2510-2850 / 221-297 K: Baranov et al. 2003, doi:10.1007/978-94-010-0001-5_12-ish (Springer, see refs list [38]); 2850-3250 and 4000-4500: Baranov, J. Mol. Spectrosc. 345, 11 (2018), doi:10.1016/j.jms.2017.11.005 and Tran, Hartmann, Rambinison, Turbet, Icarus 422, 116265 (2024), doi:10.1016/j.icarus.2024.116265. The code cites Karman 2019, which does not contain the 2024 sets: fix the citation to Terragni et al. (HITRAN2024) + the table above. |
| 404-421 | doc: sets' temperature ranges ("1-750 cm-1 sets 200-800 K; 1120-1850 sets 192-500 K; 2510-2850, 2850-3250, 3995-4500 sets 221-298 K") | | CONFIRMED | From the downloaded file headers: roto 1-750, 10 sets 200-800 K; dimer 1150-1850 (192-360 K) and 1120-1800 (375-500 K); 2510-2850 (221, 235, 297 K); 2850-3175 (230, 260, 295 K) and 2850-3250 (298 K); 3995-4168 (260 K) and 3995-4500 (295 K). Statement "held at their warmest past it" also true in the table (columns 300/450/800 equal for 2500-4500 rows). |
| 422-560 | `CO2_CIA` 139 rows x 4 temperatures | binned "by hand" | CONFIRMED (method), 109/139 rows to 0.2 %, rest within known edge effects | Independent rebuild from the file: the cell value is the **trapezoidal mean over the 20 cm-1 cell** (zero added at nu = 0 for the roto band), with the file's set *nearest* each of 200/300/450/800 K inside each region. First row: 3.812e-44 reproduced to 2e-4. 109 of 139 rows agree to < 0.2 % in all four columns; the other 30 rows are small cells at region edges or where two regions overlap (1120-1180 band edge, 2500, 2740, 2840-2860, 3140-3240 cm-1; up to 4-50 % on cells of 1e-46..1e-47 cm5, 3 to 5 orders below the band maximum; they do not matter at Venus, per the code's own bound). Binning rule is NOT documented in the code ("averaged over it"), and no script exists. The tool could produce it: needs (a) `fetch.sh` to download the .cia (it does not), (b) a CIA parser (header line: name, numin, numax, npts, T, max, res; two-column data), (c) the rules: which regions, nearest set, trapezoid mean, hold-warmest, drop cells under 1e-50. My script: `scratchpad/scripts/cmp_cia.py`. Units: cm5/molecule2 (HITRAN CIA unit); conversion `k n^2 1e-10` in `co2_pairs` is right (n in m-3: n_cm^2 = 1e-12 n_m^2, cm-1 -> m-1 x100). Convention alpha = k n^2 for a single species is HITRAN's (readme). |
| 561+ | `co2_pairs`, `co2_cia_column` | formulas | DEFINITION | Linear interpolation in T, held at the ends; documented. |
| 585-640 | `radiation_term`, `co2_continuum_per_molecule`, `co2_continuum_depth` | LBLRTM `CONTNM` | CONFIRMED | `contnm.f90` l.195 `RHOAVE=(PAVE/P0)(T0/TAVE)`, l.334 `WCO2=WK(2)*RHOAVE*1e-20*xco2c`, `C=FCO2*WCO2`, `*RADFN(VJ,XKT)`; `FRNCO2`: `tcor=(T/t_eff)**tdep_bandhead`, `t_eff=246.`. Matches `C (p/1013)(296/T) R (T/246)^n`. "CO2 continuum broadened by the whole air" matches RHOAVE (total density). |
| 640 | `METHANE_TOP_CM` | 650 cm-1 | "Courtin, Gautier & McKay 1995, the design's call" | NOT ACCESSIBLE / UNSOURCED | I did not check Courtin et al. 1995 (Icarus 114, 144; not retrieved); the number 650 is attributed to "the design" (i.e. a project document), not to the paper. Another agent verifies the methane constants. |
| 660 | `TAIL` handling | tail takes last bin's absorption | | DEFINITION | model choice, documented; no source needed but it is a physical assumption (absorption of the tail = bin 249). *Note (study 41, #775): this assumption closed the near-infrared and visible windows of hot columns; the tail is now summed on `shortwave.bin`'s bins to 0.7 µm and through Rayleigh scattering past it (`column::beyond`).* |
| (g-split) | `weights()` from the table: g edges 0, 0.3, 0.6, 0.8, 0.9, 0.96, 0.99, 0.998, 1 | Lacis & Oinas 1991 | DIFFERS (basis) | Lacis & Oinas 1991, JGR 96, 9027-9063, doi:10.1029/90JD01945 (GISS abstract https://www.giss.nasa.gov/pubs/abs/la01100t.html) describes the correlated-k method and random overlap but does **not** prescribe these eight intervals; they are the author's choice (stated in `kdist.rs`: "narrow towards g = 1 where the line cores make k(g) steep") validated only by the builder's synthetic test ("within 0.02 transmission for 1e-4..1e2 kg/m2") and by the Earth-column tests. Under the project rule this is a `Calibration:` (fitted against LBL on synthetic bands; what real data was compared is not recorded). The random-overlap-within-a-bin treatment is Lacis & Oinas (confirmed attribution). |
| 17 | Romps, Seeley & Edman 2022 | J. Climate 35, 4027 | CONFIRMED | Romps, Seeley, Edman, "Why the forcing from carbon dioxide scales as the logarithm of its concentration", J. Climate 35(13), 4027-4047 (2022), doi:10.1175/JCLI-D-21-0275.1, open access https://escholarship.org/uc/item/127352f5. |

#### Level / column formulas
`mass_per_ln_p = p_i M_i/(M_bar g) * 1e5`, `molecules_per_ln_p`, `thickness_per_ln_p_m = kB T N_A/(M_bar g)`: derivations of hydrostatic balance (p = column mass * g): DEFINITION, no number to source.

### 2. Test anchors (`spectrum.rs` l.1043-1420)

| Legacy line | Name | Value | Claimed source | Verdict | Detail |
|---|---|---|---|---|---|
| 1054 | `DRY_AIR_R` | 287.05 J/(kg K) = R/28.964 g/mol | US Standard Atmosphere 1976 | CONFIRMED (arithmetic) | 8.314462618/0.028964 = 287.05. USSA-1976 gives 28.9644 and R* = 8.31432 (older constant): 287.053. Fine. Source for the molar mass: NOAA/NASA/USAF, U.S. Standard Atmosphere, 1976 (NASA-TM-X-74335). Not retrieved. |
| 1070 | `earth_profile(288, 217, 0.77)` | surface 288 K, 6.5 K/km, tropopause 217 K, RH 0.77, 20 levels/decade | "US-standard-like" | UNSOURCED | USSA-1976 has 288.15 K and an 11-km, 216.65 K tropopause; 0.77 relative humidity is Manabe-Wetherald-type (0.77 is the Manabe & Wetherald 1967 value, not cited). 217 K vs 216.65 K: rounding. No source in the code for 0.77. |
| 1190 | `doubling_co2_forces_myhre` | 3.7 +/- 0.6 W/m2 | Myhre et al. 1998 | DIFFERS (definition) | Myhre, Highwood, Shine & Stordal, "New estimates of radiative forcing due to well mixed greenhouse gases", Geophys. Res. Lett. 25(14), 2715-2718 (1998), doi:10.1029/98GL01908. 3.7 W/m2 per doubling is the IPCC TAR best estimate (TAR WG1 ch.6 sect. 6.3.5, Table 6.2: F = 5.35 ln(C/C0), 5.35 ln 2 = 3.71; https://archive.ipcc.ch/ipccreports/tar/wg1/222.htm; I could not read the page body, the quote comes from search snippets) based on Myhre et al. 1998, **global-mean, cloudy-sky, stratospheric-temperature-adjusted** forcing at the tropopause. The test computes an **instantaneous, clear-sky, single-column** change in TOA OLR at fixed temperatures: a different quantity, usually smaller (about 2.5-3 W/m2 for 280 -> 560 ppm for clear-sky TOA instantaneous in LBL studies) than the adjusted tropopause value. The test passes (presumably within 3.1-4.3) so the anchor is a plausibility band, not a like-for-like benchmark. The tolerance 0.6 has no source (~16 %; RealClimate quotes +/-0.4 from the ~10 % uncertainty; Myhre states about 10 %); it is a project choice = `Calibration:`. |
| 1202 | `co2_forcing_is_logarithmic` | forcing per doubling at 70, 280, 1000 ppm within 15 % of mean | Romps et al. 2022 | CALIBRATION (tolerance) | The logarithmic law is Romps 2022 (confirmed above); the 15 % band is not from the paper (I found no such number in the abstract; full text not machine-readable). It is a test tolerance chosen by the author. Romps et al. themselves note departures from log at very low and very high CO2. |
| 1217 | `earth_clear_sky_olr` | 265 +/- 10 W/m2 | none in code | DIFFERS (no source) | Values I found: CERES EBAF Ed2.7/2.8 technical note, global-mean clear-sky TOA LW = 264 W/m2 (https://ceres.larc.nasa.gov/documents/cmip5-data/Tech-Note_CERES-EBAF-TOA_L3B_Ed2-8.pdf); Kato et al. 2018 (J. Climate 31, 4501, EBAF Ed4): 268, corrected 267 (cited in Wild et al., Clim. Dyn. 2019, doi:10.1007/s00382-018-4413-y); a preprint (egusphere-2023-698) gives 266.0. So 265 +/- 10 covers every published range but the code names no source and the 10 W/m2 band is the author's. Add: `Source: CERES EBAF Ed4.1 clear-sky OLR, Loeb et al. 2018, J. Climate 31, 895, doi:10.1175/JCLI-D-17-0208.1 (global mean ~266-267 W/m2)`; I could not extract the exact Ed4.1 number from the PDF text, so retrieve it before citing. |
| 1229 | `halving_bins_keeps_the_forcing` | doubling forcing at 20 vs 10 cm-1 bins differs < 0.1 W/m2 (docs: 0.006) | own convergence test with `opacity-halved.bin` (0-2500 cm-1, 200-300 K) | CALIBRATION (convergence test) | Self-referential: both tables come from the same tool, so it tests binning only, not the physics. Expected value 0 by construction; 0.1 is a tolerance (~3 % of 3.7). It needs the halved table, which is regenerated by the documented command (`--bin-width 10 --top 2500 --temperatures 200,225,250,275,300`). `opacity-halved.bin` sha256 at legacy-final: 497afef8d6b3fce2b45a73449a766d3958f915de476a1ee3c69ad4644efc6ab1 (1 204 292 bytes, matches OPACITY.md). |
| 1250 | `planck_bins_sum_to_sigma_t4` | within 5e-3 at 100, 288, 640 K | | DEFINITION (self-check) | Identity; at 640 K the missing tail is 0.38 %. |
| other | `a_venus_level_absorbs_finitely`, `the_spectrum_of_a_level_is_its_bins`, `the_planck_spectrum_is_the_bins_and_their_rest` | Venus 735 K, 92 bar (3.2 N2 + 88.8 CO2 bar...) | | UNSOURCED (fixture values) | Fixture values (Venus: 735 K, N2 3.2, CO2 88.8, SO2 1.4e-2 bar; Titan 93.7 K, 1.45 bar N2, 0.07 CH4) are conventional planetary numbers, uncited (Venus surface: Seiff 1985 / Basilevsky & Head; Titan: Fulchignoni 2005, Nature 438, 785). Only consistency tests, not physical anchors. Tier-1 "expected values come from sources" rule: these assert self-consistency (fast vs reference), allowed. |
| 1072 | In `earth_profile`: lapse 6.5e-3 K/m, 6 decades | | CONFIRMED (standard) | USSA-1976 tropospheric lapse rate 6.5 K/km. |

### 3. `ktable.rs`, `fast_math.rs`, `reference.rs`

| File:line | Name | Value | Claimed source | Verdict | Detail |
|---|---|---|---|---|---|
| ktable 17 | `G` | 8 | | DEFINITION | must equal the table's. |
| ktable 24-28 | magics `MGOPACK2`, `MGSWCK01` | | | DEFINITION | format ids. |
| ktable 31 | `LN_K_ZERO` | -50 | "2e-22 m2/kg" | CONFIRMED (arithmetic) | exp(-50) = 1.9e-22. Numerical floor. |
| ktable layout/codes | `ln k` code = -30 + (q-1) 48/65534 | in OPACITY.md and `table.rs` (LN_K0 -30, LN_K_TOP 18) | CONFIRMED | k(code 1) = e^-30 = 9.36e-14, top = e^18 = 6.57e7, step 0.07 %: matches the doc. Justifications ("Venus 92 bar of CO2 weigh 1e6 kg/m2 so under 9.4e-14 adds under 1e-7"; "above the Doppler core of CO2's strongest lines at 100 K") are order-of-magnitude arguments, not sources. |
| fast_math | `LN_2_HIGH` 0.693_359_4, `LN_2_LOW` -2.121_944_4e-4 | Cody & Waite split | CONFIRMED | ln2 - 0.693359375 = -2.1219444e-4 (checked). Cody & Waite, *Software Manual for the Elementary Functions* (1980) is named only as "Cody & Waite", add the year. |
| fast_math | `HALF_SQRT_2_BITS` 0x3f3504f3 | bits of sqrt(1/2) | CONFIRMED | decodes to 0.70710677. |
| fast_math | `EXP_FLOOR` -87.3, `EXP_CEILING` 88.0 | | DIFFERS (comment) | Comment says e^-87.3 is "the least normal f32 (about 1.4e-38)"; the least normal f32 is 1.1755e-38 and e^-87.3 = 1.219e-38 (ln of the least normal = -87.3365). Cosmetic. 88.0 < ln(f32::MAX) = 88.7228: confirmed. |
| fast_math | Taylor/atanh series and error claims (3e-7, 2e-7) | | CONFIRMED by in-file tests (not rerun) | Series coefficients 1/2, 1/6, ..., 2/3, 2/5... are the Taylor and atanh series; error bounds are asserted by tests `exp_is_the_librarys`, `ln_is_the_librarys`. These are numerical-method constants: DEFINITION. |
| reference.rs | `log_mean` | (b-a)/ln(b/a), limit 1e-6 | | DEFINITION | exact mean of an exponential. Switch 1e-6 numerical. |

### 4. `tools/opacity-table` (sources and constants)

| File:line | Name | Value | Claimed source | Verdict | Detail |
|---|---|---|---|---|---|
| hitran.rs 12 | `C2_CM_K`, `T_REF` 296 K | | CODATA 2018; HITRAN | CONFIRMED | HITRAN reference temperature 296 K (HITRAN definitions page https://hitran.org/docs/definitions-and-units/). |
| hitran.rs 1-8 | .par record format | 160-char | Rothman et al. 2005 JQSRT 96, 139, Table 1 | CONFIRMED (bibliographic) | doi:10.1016/j.jqsrt.2004.10.008 (not re-read; the fixed-width fields were consistent with the embedded real record). |
| hitran.rs `strength_at` | S(T) formula | | Gordon et al. 2022 and HITRAN definitions page | CONFIRMED (form) | Standard (partition ratio, Boltzmann, stimulated emission) in the code with `exp_m1`. The embedded test: Q(296)=174.581, Q(250)=135.700 match `q1.txt` served by hitran.org (I downloaded it); **the test's comment says `/134.799` while the code uses 135.7 and the expected value 1.6565e-18 only matches 135.7** (134.799 would give 1.6676e-18, +0.67 %): stale comment, not a numeric error. Q(T) is linearly interpolated between whole kelvins (documented). |
| main.rs ~45 | `LIGHT` 299 792 458 m/s | | | DEFINITION | exact SI. `BAR_PER_ATM` 1.01325: definition of atm (exact). |
| main.rs 38 | `CUTOFF_CM` 25 | MT_CKD/LBLRTM convention | CONFIRMED | AER MT_CKD README and Mlawer 2012 (25 cm-1 cutoff); LBLRTM l.3938 `F4BND=SIL/(ALFLI2+BNDSQ)`. |
| main.rs 47 | `MAX_SAMPLES` 2e6 | numerical | DEFINITION | |
| main.rs ISOTOPOLOGUES | molar masses 18.010565, 20.014811, 19.014780, 19.016740, 43.989830, 44.993185, 45.994076, 44.994045 g/mol | HITRAN iso-meta | CONFIRMED | https://hitran.org/docs/iso-meta/ lists exactly these. Isotopologues omitted (each under 1e-4 of the gas: 638 4.4e-5, 637, 828..., H2O 182, 172) is the author's cut ("over 1e-4"), not a source. |
| main.rs ~400 | gas mean molar masses 18.015e-3, 44.009e-3 | IUPAC | CONFIRMED | same numbers as spectrum.rs (duplicate). |
| voigt.rs | Humlicek W4 coefficients and region boundaries (15, 5.5, 0.195 abs(x)-0.176) | Humlicek 1982 | CONFIRMED against my recollection of the published W4 only; paper NOT RETRIEVED | J. Quant. Spectrosc. Radiat. Transf. 27, 437-444 (1982), doi:10.1016/0022-4073(82)90078-4 (citation confirmed). I could not obtain the paper to compare the 20-odd coefficients; the tool's own test compares K(x,y) with its integral (sum rule), and accuracy ~1e-4. Humlicek's published W4 accuracy: 1e-4 relative. Recommend a coefficient-by-coefficient check against a transcription (e.g. Schreier 2018 arXiv:1806.11560 reproduces W4). |
| lbl.rs `half_width` | 0.5346 f_L + sqrt(0.2166 f_L^2 + f_D^2) | Olivero & Longbothum 1977, JQSRT 17, 233 | CONFIRMED (standard) | The paper exists (doi:10.1016/0022-4073(77)90161-3); the coefficients 0.5346 and 0.2166 are the well-known ones, 0.02 % accuracy; I could not open the paper to re-read them. |
| lbl.rs `Pedestal::Flat` (water) | value of profile at 25 cm-1 | MT_CKD plinth | CONFIRMED (form) | LBLRTM `oprop.f90` (non-CO2 branch) subtracts `F4BND` = Lorentz at the bound; the tool subtracts the **Voigt** profile at the cutoff (differences negligible at the pressures where Doppler matters only near line centres). |
| lbl.rs `Pedestal::Quadratic` (CO2) | (2 - d^2/B^2) x Lorentz at B | LBLRTM `oprop.f90`, fourth function `fcnt_fn` | CONFIRMED | `oprop.f90` @f66bb596 l.3956 `fcnt_fn=(2.-(xmsq*r_bndsq))*f4bnd`, l.3960/3965 `f4fn = ... - fcnt_fn`. The chi sub-Lorentzian factor is *disabled* in this LBLRTM version (`chi_fn` ends with `chi(isubl)=1.`), so omitting it is consistent; line mixing (the `SPP` terms) is absent from the `.par` and left out (stated). |
| kdist.rs | `BOUNDS` | see g-split above | DIFFERS (basis) | not in Lacis & Oinas. |
| continuum.rs | CO2 continuum parse, XFACCO2 2000-2998 cm-1, `tdep_bandhead` 1196-1220 (2386-2434 cm-1), `T_EFF_K` 246 | LBLRTM contnm.f90 | CONFIRMED | Rebuilt the 250-bin CO2 continuum from `contnm.f90` (SHA-256 643f4173..., equals OPACITY.md) with the tool's rule (mean of C*XFACCO2 over the 2-cm-1 points in [lo,hi); exponent weighted by C) and compared with the `opacity.bin` tail (t_eff, 250 x (coefficient, exponent)): **exactly equal** (max relative difference 0). `opacity.bin` size and layout also checked (3 844 380 bytes, 250/8/15/16/4). Script: `scratchpad/scripts/cmp_co2.py`. |
| continuum.rs 8 | "mt_ckd_2.5 ... Hartmann's group" | | CONFIRMED | `contnm.f90` l.341-360 comments: "entirely new co2 continuum ... line coupling parameters from Hartmann's group", "mt_ckd_2.5 Adjustment ... temperature dependence added"; l.1228 "CO2: Fundamental change in the lblrtm fourth function ... (Nov 2007)". |
| OPACITY.md "chi factor that Perrin & Hartmann 1989 measured" | | Perrin & Hartmann 1989 | CONFIRMED (existence) / not in the source | Perrin & Hartmann, JQSRT 42, 311-317 (1989), "Temperature-dependent measurements and modeling of absorption by CO2-N2 mixtures in the far line-wings of the 4.3 um CO2 band": introduces the chi factors; but `contnm.f90` does not cite it (grep for "Perrin" finds nothing), so the statement "built into it" is the author's inference. |
| table.rs | pressure grid (15, half decade 1e-5..100 bar), temps 100-350 K/25 K + 400, 500, 600, 800, 900 | | CALIBRATION (grid choice) | file-size-driven (README: "to keep the file under 4 MB"); no source. |

### 5. Provenance (OPACITY.md, README, fetch.sh)

#### Inputs recorded in `OPACITY.md`

| Input | Version / source | Downloaded | SHA-256 recorded | I verified |
|---|---|---|---|---|
| H2O lines (isotopologues 1-4), 0-5025 cm-1, 99 006 lines (SW: 1975-14 389, 255 613 lines) | HITRAN2024 "as served", `https://hitran.org/lbl/api` | 2026-11-18 (SW 2026-11-19) | `cat raw/lines/h2o_*` 55b9aaec...b69; SW `h2o_*.par` a506a99b...9a3 | NOT RE-DOWNLOADED (instruction) |
| CO2 lines (isotopologues 7-10), 336 165 lines (SW 313 716) | same | same | `co2_*` cec95004...b0a; SW 03faa6af...5d9 | NOT RE-DOWNLOADED |
| TIPS partition sums q1-4, q7-10 | `https://hitran.org/data/Q/q<id>.txt` "as served" | 2026-11-18 | **none** | q1.txt on 2026-11-22: Q(250)=135.700, Q(296)=174.581, equal to the test constants (so unchanged) |
| MT_CKD_H2O 4.3 water continuum | `absco-ref_wv-mt-ckd.nc`, tag 4.3 | 2026-11-18 | 69944eb8...ddb3 | SHA-256 reproduced exactly (downloaded 2026-11-22) |
| MT_CKD 4.3 CO2 continuum | LBLRTM `contnm.f90` @ `f66bb596e1686e5ff162a6fadc014e91d3ce01d4` | 2026-11-19 | 643f4173...9cf7 | SHA-256 reproduced exactly |
| CO2-CO2 CIA | `CO2-CO2_2024.cia` | not recorded | **not recorded** (mine: 9db0856c...cadca) | see section 1 |

#### Can `opacity.bin` / `shortwave.bin` be rebuilt bit for bit?

- Rebuilt **independently** here: the CO2-continuum tail of `opacity.bin` (exact), the 101 MT_CKD nodes of `spectrum.rs` (to rounding), the CIA table (method, 109/139 rows to 0.2 %).
- The **line part (about 99.9 % of the file)** needs the HITRAN downloads. `fetch.sh` records the exact API query (`iso_ids_list`, `numin/numax` per 250 cm-1 piece, `head=False&fixwidth=0&sep=[comma]&request_params=par_line`), and the .par concatenation SHA-256s are recorded, so a rebuild can *check its inputs*. But:
  1. HITRAN's server serves "current" data: HITRAN2024 "updates to May 2026" (OPACITY.md). A later fetch may differ; the SHA-256 then flags it but the data cannot be retrieved again. **Recommend archiving the raw `.par` pieces (or a release with a checksum) or recording a HITRAN data-version/date.**
  2. Hashes cover the *concatenation* in file-name order (shell glob order: `h2o_0_250`, `h2o_1000_1250`, ... lexical), which is locale-dependent: record `LC_ALL=C`.
  3. No SHA-256 of the **outputs** (`opacity.bin` d5645512b269292e752745056643c0a4faf1e4dd658cb0ddc8c141cdaaee2ae7, `shortwave.bin` de6ffe0a5069fc6fcbde77badace9377b40095c3352d3ba385b4aea12b1c2380, `opacity-halved.bin` 497afef8...c6ab1 at legacy-final), so "bit for bit" cannot be asserted; I recorded them above.
  4. No tool commit/version, no `rustc`/target/profile, no statement that results are bit-identical across platforms. The code is deterministic on one machine (jobs are independent, written by offset, `sort_unstable_by(total_cmp)`), but it uses `exp`, `powf`, `sin`, `cos` from the platform libm: cross-platform bit equality is not guaranteed; same-platform with the same Rust version is the best claim.
  5. TIPS files have no hash recorded.
  6. `README.md` says `contnm.f90` is "SHA-256 checked by the script"; **`fetch.sh` contains no checksum check** (grep finds no `sha`). Same for the other downloads. DIFFERS (documentation claim not implemented).
  7. CIA: `fetch.sh` does not download `CO2-CO2_2024.cia`, and no code regenerates `CO2_CIA`; MT_CKD water table (101 nodes) also has no generator (README: "kept for provenance: `spectrum.rs` holds the continuum, read from this file in task 7.1"). The tool's `WaterContinuum` only serves `shortwave.bin` (bin means over 20 cm-1 bins, not the 50 cm-1 node sampling of `spectrum.rs`): two different reductions of one file.
  8. `fetch.sh` loops `for lo in $(seq 0 250 14250)` and treats HTTP 404 as an empty piece; fine. Exit code 18 tolerated (server's wrong Content-Length). The user-agent is generic ("opacity-table-builder").
- Things missing for a formal rebuild: HITRAN data release id (the `.par` records do not carry one), tool commit (use the repo tag), toolchain, output hashes, the CIA binning script, the MT_CKD node extraction script, the g-split rationale, and the `Calibration:` records (pressure/temperature grid, g-split, bin width, CIA temperature columns).

#### Stale paths (crates/mapgen) to update in PR 2b

- `OPACITY.md`: header paragraph (`crates/mapgen/src/planet/spectrum.rs`, `ktable.rs`, `shortwave.rs`), "Regeneration" (`--out crates/mapgen/data/opacity-halved.bin`), "Layout" (`crates/mapgen/src/planet/ktable.rs`), "`mapgen` interpolates" wording, "`mapgen` checks the table's edges" and several uses of "mapgen".
- `tools/opacity-table/README.md` (legacy-final): lines 3-21 and the `Usage` block (`crates/mapgen/data/...`). On origin/main the README already has a note pointing to `crates/science` (slice 1, #602) and `--out crates/science/data/opacity-halved.bin` (l.83), but l.10-21 still refer to `crates/mapgen/...`; `src/main.rs` on origin/main changed 4 lines (output default to `crates/science/data/`), `Cargo.toml` + `clippy.toml` added.
- `spectrum.rs` doc comments: `crates/mapgen/data/OPACITY.md` (l.~15), `crates/mapgen/data/opacity.bin` (OPACITY static), `super::climate`, `super::ktable`, `shortwave::water_continuum`, `planet::albedo::spectrum` (module paths that no longer exist in `science`).
- `ktable.rs` header: `crates/mapgen/data/OPACITY.md`, `super::spectrum`, `super::shortwave`.

### 6. The methane stand-in

`spectrum.rs` does not own methane's constants: `SmoothRates::of` calls `climate::methane_depth(&gases)` (a `(total_depth, rate_per_ln_p)` pair). The `rate` (second element, `.1`) is spread over the bins as `methane_share[bin] * rate`, where `share = (METHANE_TOP_CM.min(hi) - lo)/(hi - lo)` (the fraction of the bin below 650 cm-1) and is added to the bin's `smooth` optical depth for all g-points. Above a column's top, `smooth_above` uses `0.5*smooth + share*(total - 0.5*methane_rate)` ("methane's column total saturates", so it does not follow the p^2 rule). `METHANE_TOP_CM` = 650 cm-1 is attributed to "Courtin, Gautier & McKay 1995, the design's call" (UNSOURCED beyond the design; not verified here). The 20 cm-1 binning means the 640-660 cm-1 bin takes a share of 0.5. `climate::methane_depth` and its constants are another agent's.

### 7. Summary counts (rows of the tables above)

CONFIRMED: ~33, DIFFERS: 8, NOT ACCESSIBLE: 4, CALIBRATION: 8, DEFINITION: ~17, UNSOURCED: 4.


## Part 3: shortwave transfer and the atmosphere's albedo (`shortwave.rs`, `albedo.rs`)

### 1. shortwave.rs

| Legacy line | Name | Value / claim | Claimed source | Verdict | Exact citation, DOI, section | URL |
| --- | --- | --- | --- | --- | --- | --- |
| 37-38 | spherical albedo = reflectance under isotropic light | A_sph = disc-average of plane reflectance, weighted by received light (A_sph = 2 ∫ A(μ0) μ0 dμ0) | Sobolev 1975, §1.3, "from memory" | NOT ACCESSIBLE for §1.3 (book). Relation CONFIRMED by secondary: Zuluaga et al. 2022 cite Sobolev 1975 **eq. 1.87** for the spherical albedo (so cite eq. 1.87, not §1.3, until the book is seen); arXiv astro-ph/9905294 gives the same integral | Sobolev V.V., *Light Scattering in Planetary Atmospheres*, Pergamon 1975 (transl. of 1972 Russian ed.). No DOI. Secondary: Zuluaga, Sucerquia, Alvarado-Montes, arXiv:2207.08636 | https://ar5iv.labs.arxiv.org/html/2207.08636 |
| 203-206 | Meador & Weaver 1980 DOI | doi:10.1175/1520-0469(1980)037<0630:TSAORT>2.0.CO;2 | M&W 1980 | **DIFFERS: DOI wrong.** Crossref returns nothing for "TSAORT". Correct: `...<0630:TSATRT>2.0.CO;2` (Crossref: "Two-Stream Approximations to Radiative Transfer in Planetary Atmospheres: A Unified Description of Existing Methods and a New Improvement", J. Atmos. Sci. 37, 630-643, 1980) | Meador W.E., Weaver W.R., doi:10.1175/1520-0469(1980)037<0630:TSATRT>2.0.CO;2 | https://journals.ametsoc.org/view/journals/atsc/37/3/1520-0469_1980_037_0630_tsatrt_2_0_co_2.xml (PDF 403) |
| 203-206 | R, T of a homogeneous layer | R = γ2 sinh(λτ) / (λ cosh + γ1 sinh), T = λ / (...), λ = √(γ1² − γ2²) | M&W 1980, "from memory" | CONFIRMED (secondary): ECMWF ecRad `radiation_two_stream.F90` cites "Eq 18 of Meador & Weaver (1980)" for λ (their `k_exponent`), and "Eq. 25" for R and "Eq. 26" for T (diffuse layer). Primary table not opened (403). Add the equation numbers 18, 25, 26 to the comment | M&W 1980 eqs. 18, 25, 26 (per ecRad) | https://raw.githubusercontent.com/ecmwf-ifs/ecrad/master/radiation/radiation_two_stream.F90 |
| 207-209 | Coefficient set | "hemispheric-mean two-stream of Toon et al. 1989, Table 1": γ1 = D(1 − ω/2), γ2 = Dω/2, g = 0, with D = 1.66 instead of 2 | Toon 1989 Table 1, "from memory" | CONFIRMED (secondary), and it answers the question "which set": **hemispheric mean** (called "hemispheric constant" in M&W), not Eddington nor quadrature. Heng 2014 (arXiv:1405.0026) eq. 67 gives the hemispheric closure γ_a = μ̄[2 − ω0(1+g0)], γ_s = μ̄ω0(1−g0), i.e. γ1 = 2 − ω(1+g), γ2 = ω(1−g) for μ̄ = 1/2. Replacing 2 by D = 1.66 is exactly what ecRad does in the longwave (`gamma1 = D − (D/2) ω (1+g)`, `gamma2 = (D/2) ω (1−g)`, "Elsasser's factor", D = 1.66). Note: Heng 2018 (arXiv:1804.04961) reports an error in M&W's eq. 9 carried into Toon's table for other closures; the hemispheric one is unaffected. Table 1 of Toon itself not read | Toon O.B., McKay C.P., Ackerman T.P., Santhanam K., JGR 94(D13), 16287-16301, 1989, doi:10.1029/JD094iD13p16287 (DOI, title, pages CONFIRMED in Crossref) | https://ar5iv.labs.arxiv.org/html/1405.0026 |
| 209-212, spectrum.rs:78-82 | DIFFUSIVITY D | 1.66 (1/cos θ̄) | Elsasser 1942; Koll, Jeevanjee & Lutsko 2023 use cos θ̄ = 3/5 | CONFIRMED. Koll et al. 2023 text: "a common approximation is to assume cos θ̄ = 3/5 (Elsasser 1942), which is also used here"; 5/3 = 1.667, 1.66 is Elsasser's rounded value (ecRad uses 1.66). Table number in Koll not pinned (it is in their list of spectral parameters) | Elsasser W.M., *Heat Transfer by Infrared Radiation in the Atmosphere*, Harvard Meteor. Studies 6, 1942 (no DOI). Koll D.D.B., Jeevanjee N., Lutsko N.J., J. Atmos. Sci. 80, 1923-1951, 2023, doi:10.1175/JAS-D-22-0178.1 | https://danielkoll.github.io/files/2023-koll-accepted.pdf |
| 229-236 test claim | Pure scatterer R = (D/2)τ/(1+(D/2)τ); pure absorber T = e^{−Dτ} | derived from the above | none | CONSISTENT with the coefficients (ω = 1: γ1 = γ2 = D/2, λ → 0, R → (D/2)τ/(1+(D/2)τ)); these are analytic identities, valid tests | n/a | n/a |
| 89 | THIN | 0.1 (slant optical depth under which a g-point is "thin") | "A numerical tolerance, not a physical constant" | DEFINITION (numerical tolerance, no literature exists). Its justification (merging error ≤ depth²/2 = 5e-3 of weight; 2e-5 on Earth's Bond albedo vs 1e-2 tolerance) is a repository measurement, not checked here. Tag it `Definition:` in the port | n/a | n/a |
| 49-52 | Overlap of g-points "at random" | Lacis & Oinas 1991 | cited | CONFIRMED (reference exists, content not read): Lacis A.A., Oinas V., JGR 96(D5), 9027-9063, 1991, doi:10.1029/90JD01945 | doi:10.1029/90JD01945 | https://doi.org/10.1029/90JD01945 |
| 177 | CO₂–CO₂ CIA from HITRAN | Karman et al. 2019, bands 2510-3250, 3995-4500 cm⁻¹ | cited | DOI/title/pages CONFIRMED (Crossref: "Update of the HITRAN collision-induced absorption section", Icarus 328, 160-175, 2019). The band list of the CIA file not checked here (data-file question, out of the literature scope) | doi:10.1016/j.icarus.2019.02.034 | https://doi.org/10.1016/j.icarus.2019.02.034 |
| 12 | "0.7 µm (14 364 cm⁻¹)" | 0.7 µm = 14 364 cm⁻¹ | none | DIFFERS (rounding): 1/0.7 µm = 14 286 cm⁻¹. 14 364 cm⁻¹ = 0.6962 µm, which is exactly band edge 93 of the 240 log-spaced bands from 0.2 µm (0.2·25^(93/240) = 0.6962 µm; 240 − 93 = 147 bins as in the test at l.683). Say "0.696 µm" | (derived) | n/a |
| 7, 240 bands | Spectrum range 0.2-5 µm, 240 bands (even in ln λ) | choice | none | DEFINITION (numerical choice). Coverage of a black body inside 0.2-5 µm (derived, from Planck with c2 below): 99.3 % at 5772 K, 97.6 % at 3300 K, 95.5 % at 2600 K, 93.9 % at 2300 K. The code renormalises over the bands (`total`), so the missing light (up to 4.5 % for a 2600 K star) is silently treated as if the star emitted nothing there. Resolution: Δln λ = 0.0134 (R ≈ 75). Worth a comment in the port | (derived) | n/a |
| CLOUD_TOP_SHARE | cloud tops at a share of surface pressure | defined in `column.rs` | n/a | NOT EXAMINED (outside the assigned lines) | | |

Tests of shortwave.rs (l.606-): analytic limits (pure absorber, pure scatterer, R+T = 1,
continuity, adding of halves), f32 vs f64 within 1e-6, table has 147 bins, first edge 2000 cm⁻¹,
last edge > 14 300 cm⁻¹, weights sum to 1. All are identities or data-file checks. No literature
numbers, no problem.

### 2. albedo.rs, atmosphere part (l.272-460, 560-1275)

| Legacy line | Name | Value | Claimed source | Verdict | Exact citation, DOI, section | URL |
| --- | --- | --- | --- | --- | --- | --- |
| 272-285 | CLOUD_H2O_BAR | 1.0e-2 bar | Calibration on Earth, form chosen | CALIBRATION (data searched: global cloud amount from MODIS, ISCCP, GEWEX; a physical cloud-water law). No dataset links cloud cover to column vapour in a form usable for other planets; Wolf & Toon 2015 abstract does not mention clouds (see below). Earth anchor 1.26e-2 bar at 77 % RH is not cited: p_sat(288 K) ≈ 1.7 kPa × 0.77 ≈ 1.3e-2 bar, consistent, but "77 %" needs a source (surface-air global mean RH) | n/a | n/a |
| 276-278 | Earth cloud cover 0.67 | "ISCCP and MODIS; Stubenrauch et al. 2013" | Stubenrauch 2013 | **DIFFERS.** The 0.67 is MODIS cloud-mask fraction (King et al. 2013: "about 67 %", land 55 %, ocean 72 %). Stubenrauch et al. 2013 (GEWEX assessment, all datasets) give about **0.68 ± 0.03** (the 2024 update 0.66 ± 0.04, 11 datasets); BAMS abstract text is not open. Wikipedia-level range 56-73 % depending on optical-depth threshold. Cite King et al. 2013 for 0.67 | Stubenrauch C.J. et al., BAMS 94, 1031-1049, 2013, doi:10.1175/BAMS-D-12-00117.1 (DOI/title confirmed). King M.D., Platnick S., Menzel W.P., Ackerman S.A., Hubanks P.A., IEEE TGRS 51(7), 3826-3852, 2013, doi:10.1109/TGRS.2012.2227333 | https://modis-atmosphere.gsfc.nasa.gov/sites/default/files/ModAtmo/King_et_al.2013.pdf |
| 273-283 | "clouds thickening" in moist greenhouse | Wolf & Toon 2015 | "from memory" | NOT ACCESSIBLE. DOI/title/pages confirmed (JGR Atmos. 120, 5775-5794, "The evolution of habitable climates under the brightening Sun", doi:10.1002/2015JD023302); the abstract speaks of water-vapour feedback and strong solar absorption, not of clouds; full text paywalled (AGU). Not confirmed | doi:10.1002/2015JD023302 | https://doi.org/10.1002/2015JD023302 |
| 288-295 | CLOUD_HUMIDITY_EXPONENT | 0.25 (RH^0.25) | Xu & Randall 1996 | CONFIRMED (secondary): the Xu-Randall cloud fraction C = RH^p {1 − exp[−α q_c / ((1−RH) q_s)^γ]} with p = 0.25, γ = 0.49, α = 100, as coded in NCEP/UFS `sgscloud_radpre.F90` ("PARAMETERS FOR RANDALL AND XU (1996)"). DOI, title, pages confirmed in Crossref (JAS 53, 3084-3102, "A Semiempirical Cloudiness Parameterization for Use in Climate Models"). Caveats: (1) the comment says "fitted to cloud-resolving simulations", fine (tropical cloud-ensemble runs; coefficients not guaranteed elsewhere); (2) the legacy replaces their second factor (condensate over a saturation deficit, power 0.49) by `1 − exp(−p_H2O / CLOUD_H2O_BAR)`, so only the RH^0.25 factor is the paper's; (3) the other paper in the same issue (3103-3119, "Evaluation of statistically based cloudiness parameterizations") is a different one. Primary text not opened | doi:10.1175/1520-0469(1996)053<3084:ASCPFU>2.0.CO;2 | https://www.nco.ncep.noaa.gov/pmb/codes/nwprod/aqm.v7.0.11/sorc/UFS_UTILS/ccpp-physics/physics/sgscloud_radpre.F90 |
| 303-304 | EARTH_CLOUD_COVER | 0.67 | same | see l.276 (0.67 MODIS; 0.68 ± 0.03 GEWEX) | | |
| 306-318 | CLOUD_ALBEDO | 0.252, calibrated on Earth's Bond albedo 0.30 "(CERES; Stephens et al. 2015)" | calibration | **DIFFERS in the target, not in the method.** Stephens 2015: "current estimate of 0.29 from CERES", EBAF global annual mean reflected 99.7 W/m² = albedo **0.293**; clear-sky reflected 52.4 W/m² (0.149). Kato 2018 / Loeb 2018 EBAF Ed4 (Jul 2005-Jun 2015): 99.1 / 340.0 = **0.2915**, clear-sky 53.1 / 340.0 = 0.156. Nothing in the literature reads 0.30 (0.30 is the pre-satellite value of Danjon/Vonder Haar, cited by Stephens as history). The calibration therefore overshoots by 0.007-0.01 in albedo; 0.252 must be refitted to 0.293 in the port. CALIBRATION (data searched: Stephens 2015, Kato 2018 Table 5, CERES EBAF). Better: fit in two steps against two measured numbers, clear-sky TOA albedo 0.149-0.156 (sets ground + air) then all-sky 0.293 (sets cloud albedo). Cloud shortwave effect (all-sky − clear-sky reflected) is 47.3 W/m² in Stephens 2015, i.e. 0.139 of the 340 W/m² insolation; that is a sourced target for the cloud term itself, so the cloud albedo could be fitted on it directly | Stephens G.L. et al., Rev. Geophys. 53, 141-163, 2015, doi:10.1002/2014RG000449 (CONFIRMED title, pages). Kato S. et al., J. Climate 31, 4501-4527, 2018, doi:10.1175/JCLI-D-17-0523.1, Table 5 | https://centaur.reading.ac.uk/71370/1/albedo.pdf ; https://www.geo.uni-hamburg.de/en/icdc/data/atmosphere/docs-atmo/katoetal-jcli-2018.pdf |
| 320-323 | DECK_ALBEDO | 0.76 (Venus Bond albedo) | Haus et al. 2016, doi:10.1016/j.icarus.2015.11.011 | **DIFFERS: DOI wrong** (that DOI is Miles 2016, a comet paper). Value CONFIRMED: Haus, Kappel, Tellmann et al. 2016 report "Bond albedo of 0.76", net flux 156 W/m², T_eff 228.5 K (preprint: 0.763). Correct DOI: 10.1016/j.icarus.2016.02.048, Icarus 272, 178-205 | Haus R., Kappel D., Tellmann S., Arnold G., Piccioni G., Drossart P., Häusler B., "Radiative energy balance of Venus based on improved models of the middle and lower atmosphere", Icarus 272, 178-205, 2016, doi:10.1016/j.icarus.2016.02.048. Note: the older Pioneer Venus value was 0.80 ± 0.02, so the albedo is source-dependent | https://elib.dlr.de/99409 |
| 325-328 | DECK_SO2_BAR | 1.0e-3 bar | none stated | CALIBRATION, but not marked as such in the legacy comment ("Least SO₂ that makes a sulphuric deck"). Data searched: the H2SO4-H2O condensation is a binary system whose onset is set by the H2SO4 and H2O vapour pressures; a sourced route exists (Zeleznik 1991 thermodynamics, doi:10.1063/1.555899, JPCRD 20, 1157-1200; Dai et al. 2022 simple condensation model, JGR Planets 127, e2021JE007060, arXiv:2207.10238). Venus has ~1e-2 bar SO₂ near the surface (130 ppm × 92 bar, from memory, not checked), so 1e-3 sits 10× below Venus. No observational threshold found | n/a | https://arxiv.org/abs/2207.10238 |
| 330-337 | DECK_MIN_K | 273.15 K | "Calibration, no source: the melting point of ice" | CALIBRATION (data searched: Venus cloud base is where H2SO4 vapour saturates, ~350 K at ~48 km according to the Venus literature, found only as a secondary mention, not verified; Dai et al. 2022 show most H2SO4 condensed above 48 km). 273.15 K is not a physical onset for an acid cloud; a surface-temperature trigger has no physical source. Derivable from the H2SO4-H2O saturation curve given SO₂ → H2SO4 conversion (Zeleznik 1991) | | https://arxiv.org/abs/2207.10238 |
| 339-347 | DECK_ONSET_K | 40 K | "Calibration, no source", numerical (fixed-point convergence of `climate::settle`) | CALIBRATION (numerical, no data exists by nature: it is a solver-stability width). Mark as `Definition:` numerical tolerance rather than physics | n/a | n/a |
| 349-353 | HAZE_CH4_BAR | 0.01 bar | "Calibration, no source: Titan's 1.5 to 5 % of 1.5 bar" | CALIBRATION (data searched). Titan CH₄ confirmed: stratosphere 1.48 ± 0.09 %, near-surface 5.65 ± 0.18 % (Niemann et al. 2010, JGR 115, E12006, doi:10.1029/2010JE003659), so 1.5-5.7 % of 1.467 bar = 0.022-0.083 bar (the "0.02 to 0.07" is right at the low end, 0.083 at the surface). Data that could source the form: Tomasko et al. 2008 (Planet. Space Sci. 56, 669-707) Huygens DISR aerosol model (opacity, single-scattering albedo by altitude region; Table 2 not opened); haze optical depth is not a function of CH₄ partial pressure in any source found | | https://deepblue.lib.umich.edu/bitstream/2027.42/95598/1/jgre2833.pdf |
| 355-360 | HAZE_CH4_PER_CO2 | 0.2 ("Trainer et al. 2006, hazes from CH4/CO2 above 0.1 to 0.2") | Trainer 2006 | CONFIRMED with a correction. Trainer et al. 2006 (PNAS 103, 18035-18042, doi:10.1073/pnas.0608561103) give no sharp threshold in their text; with CH₄ fixed at 0.1 % in N₂ they report: particle chemistry transition and aerosol production peak at CH₄/CO₂ = 1; haze still produced at CH₄/CO₂ = 0.33 (C/O = 0.67); "too much CO₂ will ultimately terminate aerosol formation, as seen at a C/O of 0.6". Since C/O = (1 + r)/2 with r = CH₄/CO₂, C/O = 0.6 is **r = 0.2** (derived): haze is already terminated at 0.2, so 0.2 is the cut-off, not "0.1 to 0.2". The "above 0.1" is from a secondary mention of Trainer 2004/2006 (arXiv 2310.06818 summary), not in the PNAS paper. Cite as "haze terminates at C/O = 0.6, i.e. CH₄/CO₂ = 0.2" | doi:10.1073/pnas.0608561103 | https://pmc.ncbi.nlm.nih.gov/articles/PMC1838702 |
| 362-369 | HAZE_ALBEDO 0.25, HAZE_ABSORPTION 0.55 | calibrated on Titan Bond albedo 0.27, Li et al. 2011, doi:10.1029/2011GL047746 | Li 2011 | **DIFFERS: DOI wrong** (not resolved by Crossref). Li, Nixon, Achterberg et al., "The global energy balance of Titan", GRL 38, L23201, 2011, **doi:10.1029/2011GL050053**. Bond albedo quoted as **0.265** (T_eq about 84 K) in a copy hosted on ResearchGate (snippet; text of the paper not opened); the abstract gives emitted power 2.84 ± 0.01e14 W and imbalance ≤ 6 % but no albedo. 0.27 is a rounding of 0.265. Creecy et al. 2021 (GRL, doi:10.1029/2021GL095356) re-derive Titan's Bond albedo over 2004-2017: a newer value exists and should be checked. CALIBRATION (data searched: Li 2011, Creecy 2021, Tomasko 2008 for single-scattering albedo of the haze; the two-number split between reflected 0.25 and absorbed 0.55 is not in any source found, it is a fit choice) | doi:10.1029/2011GL050053 | https://www.researchgate.net/publication/259583567_The_global_energy_balance_of_Titan ; https://agupubs.onlinelibrary.wiley.com/doi/10.1029/2021GL095356 |
| 371-376 | RAYLEIGH_N2_550 | 0.0965 per bar of N₂ at Earth gravity ("Earth's 1013 hPa of air give 0.097"; Bucholtz 1995) | Bucholtz 1995 | **DIFFERS (derived), Bucholtz table not accessible.** DOI/title/pages confirmed (Appl. Opt. 34, 2765-2773, "Rayleigh-scattering calculations for the terrestrial atmosphere"); Table 4 of the paper (optical depth at 0 km for six models) could not be opened, so "0.097" for air is not verified here (the commonly quoted sea-level 550 nm value is about 0.097, unchecked). Derived from the He et al. 2021 (ACP 21, 14927) refractive-index and King-factor formulas, which fit Bates 1984 and Sneep & Ubachs 2005: σ_N2(550 nm, 288.15 K, 1013.25 hPa) = 4.63e-27 cm², giving **0.1015 per bar of pure N₂** at g = 9.80665 (5 % above 0.0965); Earth's dry air (N₂, O₂, Ar) 0.099 per 1013.25 hPa (Ar assumed 0.93 σ_N2, unchecked). So 0.0965 is closer to "per bar of air" (0.0973/1.01325 = 0.0960) than to per bar of N₂, and with the legacy O₂ factor (see below) Earth's air comes out at 0.091, about 6 % under 0.097. Recommend defining the constant from σ_N2 via the refractive-index formula (a `Source:` for a formula, not a fitted number) | Bucholtz A., Appl. Opt. 34(15), 2765, 1995, doi:10.1364/AO.34.002765; He Q. et al., Atmos. Chem. Phys. 21, 14927, 2021, doi:10.5194/acp-21-14927-2021 (Table 1 as xlsx) | https://acp.copernicus.org/articles/21/14927/2021/ |
| 378-385 | CO2_RAYLEIGH_PER_N2 | 2.5 | Kopparapu 2013 §2.2; Sneep & Ubachs 2005 ≈ 2.4 | Kopparapu CONFIRMED: "CO2 is also an effective Rayleigh scatterer (2.5 times better than air)" (section 2.2.1, arXiv:1301.6674). Sneep & Ubachs **DIFFERS slightly**: their abstract confirms CO₂ measured over 470-570 nm (so 532 nm included) and N₂ over 470-490 nm; the "about 2.4" is not in the abstract (not verified). From the published fits (He et al. 2021, Table 1: N₂ and CO₂ refractive indices and King factors 1.034 and 1.1364), the per-molecule ratio is **2.515 at 532 nm, 2.513 at 550 nm, 2.53 at 450 nm** (derived), i.e. 2.5 is supported and 2.4 is not. Also: Kopparapu say "than air", not "than N₂" (air is 2-3 % weaker than N₂ per molecule, derived), a nit | doi:10.1088/0004-637X/765/2/131 (confirmed: ApJ 765, 131, 2013); doi:10.1016/j.jqsrt.2004.07.025 (confirmed: JQSRT 92, 293-310, 2005) | https://arxiv.org/abs/1301.6674 |
| 387-405 | Polarizabilities N₂ 1.74, CH₄ 2.59, NH₃ 2.26, SO₂ 3.72, O₂ 1.58, CO₂ 2.91 Å³ | "CRC Handbook" | CRC | NOT ACCESSIBLE (CRC "Polarizabilities of atoms and molecules", Miller). NIST CCCBDB lists other values from Olney et al. 1997 (Chem. Phys. 223, 59-98, dipole sum rules) and Landolt-Börnstein: N₂ 1.710, O₂ 1.562, CO₂ 2.507, CH₄ 2.448, NH₃ 2.103, SO₂ 3.882 Å³ (SO₂ from L-B 1951): the values differ by up to 14 % (CO₂) and the set is not unique. More important, the method is weak: Rayleigh scattering follows the optical polarizability and the King factor, not the static polarizability squared. Test of the method (derived, He et al. 2021 formulas, 550 nm): per-molecule CH₄/N₂ = **2.14** vs legacy (2.59/1.74)² = 2.22 (+3.6 %); O₂/N₂ = **0.874** (He et al. 2021, Table 2: 4.049 / 4.633 × 10⁻²⁷ cm²) vs legacy (1.58/1.74)² = 0.82 (**−6 %**). *Corrected 2026-11-23: this row first gave 0.973 and −16 %, a derivation error found in PR 2b-2; the per-gas values are on `docs/science/radiative-transfer.md`.* For NH₃ and SO₂ no refractive-index fit was found in the sources opened. Recommend replacing the polarizability table by σ(λ) from refractive index and King factor (Sneep & Ubachs 2005; He et al. 2021; Bates 1984 for N₂ and O₂), citing each | | https://cccbdb.nist.gov/pollistx.asp |
| 395-402 | per(α, μ) = (α/1.74)² 28/μ | formula | none | DEFINITION (scaling: molecules per unit mass column ∝ 1/μ, cross-section ∝ α²). The 1/μ scaling is sound for a column p/g | | |
| 407-411 | SUN_TEFF_K | 5772 K | IAU 2015 Resolution B3 | CONFIRMED. Nominal solar effective temperature 5772 K, "by definition exact", a conversion factor not a measurement (also nominal TSI 1361 W/m²) | Prša A. et al., AJ 152, 41, 2016, doi:10.3847/0004-6256/152/2/41 (arXiv:1605.09788); IAU 2015 Resolution B3 (arXiv:1510.07674) | https://ar5iv.labs.arxiv.org/html/1510.07674 |
| 420-424 | c2 = h c / k | 1.438 777e-2 m·K | none (comment "h c / k") | CONFIRMED / DEFINITION. CODATA 2018 value 1.438 776 877e-2 m·K is exact since the 2019 SI redefinition; computed from exact h, c, k: 0.0143877687750. The legacy constant is rounded (relative 1.6e-7), harmless; write `Definition:` and use the exact product | CODATA 2018 (Tiesinga et al., Rev. Mod. Phys. 93, 025010, 2021, reference value of the second radiation constant) | https://www.physics.nist.gov/cuu/pdf/wall_2018.pdf |
| 412-419 | Rayleigh/spectrum weights (550 nm/λ)⁴ | λ⁻⁴ law | Kopparapu 2013 §4.1 | CONFIRMED in spirit. Kopparapu §4.1 attributes the low albedo around M stars to "the minimal amount of Rayleigh scattering and the high near-IR absorption"; Seff of a 2600 K star flattens ("Rayleigh scattering never becomes an important factor"). Section number §4.1 not pinned (arXiv text fetched was not sectioned) | arXiv:1301.6674 | https://ar5iv.labs.arxiv.org/html/1301.6674 |
| 429-434 | SPECTRUM_BANDS 240, 0.2e-6, 5.0e-6 | choice | none | DEFINITION (see shortwave.rs row above) | | |
| 433 (REMEMBERED_AIRS) | REMEMBERED_AIRS | 32 | none | DEFINITION (cache size, no physics). Not a `science` number; keep in the cache code | n/a | n/a |
| 660-690 | Kopparapu "CO₂ condensing in the column caps the warming at the maximum greenhouse" | Kopparapu 2013 | cited | CONFIRMED (the paper's subject: maximum-greenhouse outer edge, 1.70 AU for the Sun) | doi:10.1088/0004-637X/765/2/131 | https://arxiv.org/abs/1301.6674 |

### 3. Test anchors (albedo.rs tests from l.757)

| Legacy line (file) | Anchor | Claim | Verdict | Finding | URL |
| --- | --- | --- | --- | --- | --- |
| ~1109 | EARTH_INSOLATION_W_M2 = 1361/4 | "1361 (Kopp & Lean 2011)" | **DIFFERS (rounding)**: Kopp & Lean 2011 give 1360.8 ± 0.5 W/m² (2008 solar minimum, TIM). 1361 is the IAU 2015 B3 nominal TSI (a definition). Cite Prša 2016 for 1361; CERES uses 340.0 = 1360/4 | doi:10.1029/2010GL045777 (confirmed GRL 38, 2011) | https://espo.nasa.gov/node/30086 |
| ~1113 | Earth's clear-sky air absorbs "about 70 of 340 W/m²" | Kim & Ramanathan 2008 | **DIFFERS slightly**: Kim & Ramanathan (JGR 113, D02203, doi:10.1029/2007JD008434) give clear-sky atmospheric absorption **72 ± 3 W/m²**, surface 218 ± 4. CERES EBAF Ed4 (Kato 2018 Table 5, clear-sky, 2005-2015): atmosphere net SW **73.0 W/m²** (all-sky 77.1), insolation 340.0, surface SW down 243.8 up 29.8. Use 72-73 as the anchor | https://ramanathan.ucsd.edu/wp-content/uploads/sites/460/2017/10/pr157.pdf (image PDF, not extractable) |
| ~1114-1117 | ozone ≈ 13 W/m², aerosols ≈ 7 W/m² (Kim & Ramanathan) | decomposition | NOT ACCESSIBLE (image-only PDF; abstract excerpts do not give the split). Keep as unverified until read | |
| ~1115 | Wild et al. 2013 "about 74 W/m² all-sky" | atm. absorption | NOT ACCESSIBLE (Springer, rero, core all blocked); DOI/title/pages confirmed (Clim. Dyn. 40, 3107-3134, doi:10.1007/s00382-012-1569-8; first-author search snippet gives surface absorbed 161 W/m², with TOA absorbed 240 that would imply ~79, not 74 (my inference, unverified)). CERES Ed4 all-sky is 77.1 (Kato 2018). **Likely DIFFERS**; do not cite 74 until read | |
| ~1117-1120 | Test window 40-60 W/m² for H₂O + CO₂ (no O₃, no aerosol) | 72 − 13 − 7 = 52 | Window is derived from the unverified 13 and 7; consistent with 72-73 minus (O₃ + aerosols). Fine as a window once those two are sourced | |
| ~1206 | An M star's albedo drops more than a G star's | Kopparapu 2013 §4.1 | CONFIRMED (quote above); a qualitative test, direction only. Kopparapu quote Bond albedo ranges (0.38-0.51 for F stars, 0.01-0.1 for late M) which could give a quantitative anchor, from the secondary reading, not verified for the model's cases | https://ar5iv.labs.arxiv.org/html/1301.6674 |
| ~1229-1243 | Earth Bond albedo 0.29-0.31, "measured 0.30 (CERES)" | Stephens 2015 | **DIFFERS**: CERES EBAF gives 0.293 (Stephens 2015, 99.7/340.2) and 0.2915 (Kato 2018 Ed4, 99.1/340.0). The window 0.29-0.31 is centred 0.01 too high; use 0.293 ± 0.01 (≈ ±3 W/m² of reflected flux, within CERES uncertainty ~ 1-3 W/m²) | https://centaur.reading.ac.uk/71370/1/albedo.pdf |

### 4. Earth's mean ground (surface) albedo in the shortwave, for the port

Where it comes from: CERES EBAF Ed4 surface product, Kato et al. 2018, J. Climate 31, 4501-4527,
doi:10.1175/JCLI-D-17-0523.1, **Table 5**, global annual means, July 2005 to June 2015, Ed4
(text extracted from the open PDF):

| Quantity (W/m²) | All-sky | Clear-sky |
| --- | --- | --- |
| TOA SW insolation | 340.0 | 340.0 |
| TOA SW up | 99.1 | 53.1 |
| Surface SW down | 187.1 | 243.8 |
| Surface SW up | 23.3 | 29.8 |
| Surface SW net | 163.8 | 214.0 |
| Atmosphere SW net (absorbed) | 77.1 | 73.0 |

Derived (ratios of those flux means):

- **Clear-sky surface albedo of the globe = 29.8 / 243.8 = 0.122.** This is the number to
  feed as the ground albedo: it is what the surface reflects of the light that reaches it
  under a cloud-free, aerosol-bearing, ozone-bearing sky, including ice and snow.
- All-sky surface albedo = 23.3 / 187.1 = 0.1245 (it differs because clouds change the
  spectrum and the geography of the light reaching the ground, and snow/ice scenes are
  cloudier). Both round to 0.12-0.125.
- TOA albedo: all-sky 99.1 / 340.0 = 0.2915 (Stephens 2015: 99.7 / 340.2 = 0.293);
  clear-sky 53.1 / 340.0 = 0.156 (Stephens: 52.4 W/m², 0.149).

Caveats to carry into the port:

1. These are flux ratios (irradiance-weighted), the right quantity for a one-number ground
   albedo; an area mean of the reflectance would differ (more weight on the dark tropical
   ocean). No area-mean value was found.
2. CERES clear-sky surface fluxes are computed (Fu-Liou-type radiative transfer constrained
   by CERES TOA clear-sky fluxes), not observed; Kato quote uncertainties of about 3 W/m²
   (up) and 4 W/m² (down) for all-sky, not repeated for clear-sky in the extracted text.
3. The surface albedo here already carries the spectral weighting of Earth's atmosphere,
   which is dominated by visible light; under a redder star the effective albedo of
   vegetation and of ocean would change. A single number does not model that.
4. Wild et al. 2013 (the other suggested source) could not be opened; their surface
   absorbed solar is 161 W/m² (search snippet, not verified) against 163.8 in Kato Ed4.
   Stephens 2015 does not state a global surface albedo in the text extracted here.

Suggested calibration of the port on these numbers (all from Kato 2018 and Stephens 2015):
ground 0.122; clear-sky Bond albedo 0.149-0.156 (tests the air: Rayleigh + absorption,
without the cloud term); all-sky 0.293 (sets CLOUD_ALBEDO and the 0.67-0.68 cover); clear-sky
air absorption 73.0 W/m² including ozone and aerosols that the model does not carry
(test window as above).

### 5. Summary of corrections found (to apply in the port)

1. Meador & Weaver DOI is wrong (TSAORT -> TSATRT).
2. Haus et al. 2016 DOI is wrong (Miles, comet paper) -> 10.1016/j.icarus.2016.02.048; 0.76 confirmed.
3. Li et al. 2011 DOI is wrong -> 10.1029/2011GL050053; Titan Bond albedo 0.265.
4. Earth Bond albedo is 0.293 / 0.2915 (CERES), not 0.30: CLOUD_ALBEDO 0.252 was fitted
   0.007-0.01 too high; the test window 0.29-0.31 is off-centre.
5. Cloud cover 0.67 is MODIS (King 2013), GEWEX/Stubenrauch 2013 give 0.68 ± 0.03.
6. Trainer 2006 gives CH₄/CO₂ = 0.2 as the end of haze formation (C/O 0.6), no "0.1".
7. RAYLEIGH_N2_550 0.0965 is about 5 % below the refractive-index value for pure N₂ (0.1015, derived).
8. O₂ Rayleigh relative to N₂ is 0.874 by refractive index (He et al. 2021, Table 2; corrected 2026-11-23 from 0.973); the polarizability-squared rule gives 0.82, 6 % low.
9. CO₂/N₂ Rayleigh per molecule is 2.51 (derived), supporting Kopparapu's 2.5, not Sneep's "~2.4".
10. Kim & Ramanathan clear-sky absorption is 72 ± 3 (not 70); Kopp & Lean TSI is 1360.8 (1361 is IAU nominal).
11. "0.7 µm (14 364 cm⁻¹)" is 0.696 µm (band edge 93), a rounding.
12. Still "from memory, not checked" after this pass: Sobolev §1.3 (use eq. 1.87), Wolf & Toon 2015
    clouds, Kim & Ramanathan ozone 13 and aerosols 7, Wild 2013 "74", CRC polarizabilities,
    Bucholtz Table 4, Sneep & Ubachs "2.4", M&W Table 1 and Toon Table 1 (primary).


## Provenance of the tables

The provenance section above (section 5 of the spectrum report) is the
audit of `crates/mapgen/data/OPACITY.md`, `tools/opacity-table/README.md`
and `fetch.sh`. In short:

- Rebuilt independently: the CO2 continuum tail of `opacity.bin` (exact),
  the 101 MT_CKD nodes of `spectrum.rs` (to rounding), the CIA table
  (method, 109 of 139 rows to 0.2 %).
- Not rebuildable here: the line part of the table (about 99.9 % of the
  file), which needs the HITRAN downloads.
- The port moves `OPACITY.md` to `crates/science/data/OPACITY.md` and
  updates the stale `crates/mapgen/...` paths listed in section 5 of the
  spectrum report.

## Open items

Carried into the port or into backlog issues:

1. **Archive the raw HITRAN `.par` pieces**, or record a HITRAN data version
   and date: the server serves "current" data.
2. **Record `LC_ALL=C`** for the concatenation order of the hashes, the
   output hashes (`opacity.bin`, `shortwave.bin`, `opacity-halved.bin`), the
   tool commit and the toolchain; claim same-platform determinism only.
3. **`fetch.sh` checks no SHA-256**, although the README says it does; it
   does not download `CO2-CO2_2024.cia` either, and no code regenerates
   `CO2_CIA` or the 101 MT_CKD water nodes (two reductions of one file: the
   50 cm-1 nodes of `spectrum.rs` and the 20 cm-1 bin means of
   `shortwave.bin`).
4. **Likely like-for-like anchor for the CO2 doubling forcing**: to be
   found (decision 7).
5. **Sourced routes for the physical calibrations**: HITRAN CIA N2-N2 and
   N2-CH4 for methane (a spectral Titan); the H2SO4-H2O condensation
   (Zeleznik 1991; Dai et al. 2022) for the deck; the Huygens DISR aerosol
   model (Tomasko et al. 2008) and Creecy et al. 2021 for the haze; a
   cloud-water law for the cloud bar.
6. **A convergence test for the column top** (`TOP_SHARE`, `TOP_BAR`,
   `SHORTWAVE_TOP_SHARE`), for instance with the top moved by a factor 10.
7. **Still unread**: Kasting 1991 Appendix B, Kasting 1988 and 1993 uses,
   Manabe & Wetherald 1967 equation 2, Pierrehumbert equation 2.33,
   Bucholtz 1995 Table 4, the CRC polarizabilities, Sobolev 1975 section
   1.3 (equation 1.87 by a secondary), Wild et al. 2013 (the "74 W/m2"
   probably differs), Kim & Ramanathan's ozone 13 and aerosol 7 W/m2,
   Sneep & Ubachs "2.4", Meador & Weaver and Toon tables (primary),
   Humlicek 1982 coefficients, Olivero & Longbothum 1977, Courtin et al.
   1995, Robinson & Catling 2012 section 4.3, Jeevanjee & Fueglistaler 2020
   section 3a, Elsasser 1942. (The HITRAN2024 reference is Gordon et al.
   2026, JQSRT 353, 109807, doi:10.1016/j.jqsrt.2026.109807, checked on
   Crossref.)
8. **Wording fixes in the port**: SIGMA is derived from the exact SI
   constants, not itself exact; IUPAC edition of the molar masses (2021,
   doi:10.1515/pac-2019-0603); Cody & Waite 1980; the "least normal f32"
   comment of `fast_math.rs`; `0.7 um` is 0.696 um (band edge 93); 1361
   W/m2 is the IAU 2015 nominal value (Kopp & Lean 2011: 1360.8); the
   stale `/134.799` comment of the opacity tool's `strength_at` test (the
   code and the expected value use 135.7); the 0.67 cloud cover is MODIS
   (King et al. 2013), GEWEX gives 0.68 +- 0.03.
9. **Wider tests**: the 5 % tolerance of the moist plateau test covers 280
   and 283 but is wide (the column gives about 284 own, 295 at 360 K); the
   6 % overshoot bound is the code's own, not Goldblatt's; the Earth
   Bond-albedo window 0.29-0.31 is centred 0.01 too high (use 0.293 +- 0.01);
   the clear-sky OLR 265 +- 10 needs `Source:` CERES EBAF Ed4.1
   (Loeb et al. 2018).
