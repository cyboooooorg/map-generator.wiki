# Study: the evaporation limit at low pressure (issue #937)

Issue: [#937](https://github.com/cyboooooorg/map-generator/issues/937),
the zonal water cycle's evaporation at low pressure and low vapour. It
blocks W4b ([#862](https://github.com/cyboooooorg/map-generator/issues/862),
study 50), whose potential evaporation reads the same `η·A/L`, and
builds on W3b ([#798](https://github.com/cyboooooorg/map-generator/issues/798),
study 44). Reference page:
[Where does the rain fall, and how much?](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/precipitation.md),
"The evaporation limit at low pressure".

## Purpose and method

The system engine evaporates, per latitude band and season step,
`L E = η(T̄, p_s)·A` (`water_cycle` in
`crates/science/src/energy_balance/moisture.rs`): `η = 1/(1 + β₀)`,
`β₀ = c_p/(α L q*)` (`evaporation_efficiency`, from `Saturation::at`),
and `A = AVAILABLE_SHARE × absorbed sunlight`, `AVAILABLE_SHARE` = 0.500
fitted on Earth's 80 W m⁻² (Trenberth, Fasullo & Kiehl 2009). Then the
global annual cap at the surface's light (O'Gorman & Schneider 2008,
Eq. 6), then the clamp that raises `E` where `P` would be negative. No
term limits the flux by what the air can carry: on develop 207c1886 the
Mars-like world of seed 3 rains about 130 mm per Mars year at about
−60 °C (oracle of 2026-12-04), three to four orders of magnitude too
much, and W4b's snowpack turns the body into ice.

Method:

1. Three research passes on 2026-12-04, each read in the sources'
   text (PDFs extracted to text; every quote below is from that text,
   with its page checked there).
2. Each option evaluated on Earth (the engine's own Earth profile,
   through a temporary patch of `water_cycle`, never committed) and on
   Mars (600 Pa of CO₂, an illustrative `A` = 55 W m⁻²).
3. Where no published value exists, a value computed from open data
   (§ 4), with its script (Appendix).
4. The user decided after each pass (§ 7).

## 1. Why the Penman share has no limit in thin air

`β₀ = c_p/(α L q*)` with `q* = μ e_s/(p_s − (1 − μ) e_s)`: at a fixed
temperature `q*` grows as `p_s` falls, so `β₀` falls and `η` tends to 1.
At 600 Pa and 210 K, `η` ≈ 0.20, and with `A` = 55 W m⁻² the Penman
share evaporates 348 µm of water a sol.

The flux a wind carries away from a wet surface is the bulk formula,
`ρ_a C_E U (q_s − q)`. With `ρ_a = p_s M/(R T)` and `q* ≈ μ e_s/p_s`,
`ρ_a q* ≈ M_w e_s/(R T)`, the density of saturated vapour: it does not
depend on the pressure. Thin air carries away as much vapour as thick
air at the same wind, while `η` keeps growing. Earth's Penman share is
energy-limited; Mars's is not.

## 2. Sources

Quotes are verbatim from the extracted text; page numbers are those
printed on the page unless the document has none (then the PDF page).

- **Siler, Roe, Armour & Feldl 2018** (*Climate Dynamics* 52, 3983,
  doi:10.1007/s00382-018-4359-0), p. 3984, Eq. 2: "E =[q∗(Ts)−rq∗(Ta)]𝜌CHu
  … where q∗ is the specific humidity at saturation, Ts and Ta are the
  temperatures of the ocean surface and near-surface atmosphere, r is
  the near-surface relative humidity". Footnote 1: "On long timescales,
  Ts − Ta is generally positive over the ocean". p. 3985: "The first
  term, 𝜂, is a function of Ta alone." No value of `Ts − Ta`; their `κ`
  is diagnosed as a residual.
- **Richter & Xie 2008** (*JGR* 113, D24118,
  doi:10.1029/2008JD010561), p. 2, Eq. 1 "QE = LvCEρaW(qs − qa)" and
  Eq. 2 "QE = LvCEρaW[qs(T) − RH qs(T + S)]", "where T is sea surface
  temperature (SST), S = Ta − T, Ta is surface air temperature, and RH
  is relative humidity". pp. 4 and 6: "Over most parts of the global
  ocean, SSTs are higher than the overlying air temperature so that S,
  as defined in section 2, is negative." No climatological `S`.
- **Large & Yeager 2004** (NCAR/TN-460+STR, doi:10.5065/D6KK98Q6),
  p. 6, Eq. 4a, `E = ρ_a C_E (q(z_q) − q_sat(SST)) |ΔU|`; p. 7, Eq. 5,
  "the factor 0.98 applies only over sea-water", `ρ_a` "1.22kg/m3",
  `Λ_v` "2.5 × 10⁶J/kg"; p. 7, Eqs. 6a–b, the neutral 10 m
  coefficients, `1000 C_D = 2.70/U_10N + 0.142 + U_10N/13.09`, `1000 C_E
  = 34.6 √C_D` ("The dependence of CE and CH on the square root of CD is
  also theoretical", p. 8). No global `ΔT` or `Δq`.
- **Wentz, Ricciardulli, Hilburn & Mears 2007** (*Science* 317, 233,
  doi:10.1126/science.1140746), p. 234: "over all oceans the increase
  was 0.08 m s–1 (1.0%) decade–1" (SSM/I, 1987–2006). The first pass's
  notes gave p. 233; the quote is on p. 234.
- **Schneider, O'Gorman & Levine 2010** (*Rev. Geophys.* 48, RG3001,
  doi:10.1029/2009RG000302), p. 3, Eq. 2: "Over oceans, the
  disequilibrium factor q*s − q between the surface and near‐surface
  air is usually dominated by the subsaturation of near‐surface air,
  rather than by the temperature difference between the surface and
  near‐surface air; therefore, it can be approximated as q*s − q ≈ (1 −
  H) q*s, with near‐surface relative humidity H."
- **O'Gorman & Schneider 2008** (*J. Climate* 21, 3815), p. 3819: "The
  surface temperature disequilibrium is controlled by the surface energy
  budget and adjusts as the climate warms". No value.
- **Navarro et al. 2014** (*JGR Planets* 119, 1479,
  doi:10.1002/2013JE004550), Eq. 1 (PDF p. 4): the Mars water flux
  `ρ C_d u* (q_sat − q_w)`.
- **Naar et al. 2026** (arXiv:2611.16760), p. 5: "The latent heat flux
  associated with ground ice condensation and sublimation is usually
  neglected in PCM studies of the Martian global water cycle because of
  the low temperatures of water ice frost on Mars, corresponding to small
  energy fluxes". p. 16: "We find that the 10 milimeters of ice are
  sublimated after 162 sols, which is about LS=170◦. Dundas and Byrne
  (2010) find with their model a total of 6.9 millimeters in their most
  extreme scenario for the same duration."
- **Kling et al. 2019** (arXiv:1910.07014; *Icarus* 339, 113495, 2020),
  Appendix (PDF pp. 24–25): with `T_atm = T_min^b T_surf^(1−b)`, b = 0.2,
  "a noontime temperature difference Tsurf − Tatm ∼ 24K, which is
  similar to the difference between the ground temperature and the mast
  air temperature ∼ 20K measured by MSL in Gale crater (Martínez et al.
  (2017))". Eq. 31, free convection after Ingersoll.
- **Ingersoll 1971** ("Mars: occurrence of liquid water", IAU Symp. 40,
  247, doi:10.1017/S0074180900102840), p. 247: "Thus the estimate which
  follows will be a lower bound on the evaporation rate".
- **Monteith 1981** (*QJRMS* 107, 1, doi:10.1002/qj.49710745102),
  Eqs. 8–9 (the radiative resistance) and Eq. 16 (`γ*`). The second
  pass derived `γ* = γ(1 + g_R/g_H)`, `g_R = 4σT³/(ρ c_p)`: at low
  pressure the flux tends to `g_H (dρ_v*/dT) R_n/(4σT³)`, independent of
  the pressure but proportional to the sensible-heat conductance `g_H`.

No source gives a transfer velocity without a wind: every low-pressure
limit found needs a wind `U`, a boundary-layer height with a buoyancy
flux (Beljaars 1995), or a surface–air temperature difference. GCM
sweeps over pressure (Xiong, Yang & Liu 2022, 0.5–30 bar; Komacek &
Abbot 2019, 0.25–4 bar) are energy-set, with no closed form and nothing
near Mars's pressure.

## 3. The law and its form

```text
L E = min( η(T̄, p_s)·A ,  L ρ_a V [q*(T̄ + ΔT) − RH q*(T̄)] )
ρ_a = p_s M / (R T̄)
V   = C_E(8 m/s) × 8 m/s = 9.14e-3 m/s
ΔT  = 0.76 K,  RH = MOIST_RELATIVE_HUMIDITY = 0.8
```

Per band and step, before the global cap and the clamp, which stay.
`M` is the molar mass of the planet's dry air, `q*` the engine's
saturation mixing ratio at `p_s` (`Saturation::at`), `L` cancels in
`E`.

**The form.** It is Siler et al.'s Eq. 2 and Richter & Xie's Eq. 2 with
the band temperature `T̄` as the air's: Siler et al.'s `η` is a function
of `T_a` alone and the engine evaluates `η` at `T̄`, and the 0.8 of
`MOIST_RELATIVE_HUMIDITY` is Siler, Roe & Armour's near-surface relative
humidity, referenced to the air (ICOADS's air humidity is 80.1 %, § 4).
The surface is `ΔT` warmer. With `ΔT = 0` the deficit is `(1 − RH)
q*(T̄)`, Siler et al.'s Eq. 9 with `T_s − T_a = 0`.

**V.** Large & Yeager's Eqs. 6a–b at 8 m s⁻¹: `C_D` = (2.70/8 + 0.142 +
8/13.09) × 10⁻³ = 1.0907 × 10⁻³, `C_E` = 34.6 × √`C_D` × 10⁻³ = 1.1427 ×
10⁻³, `V` = 9.141 × 10⁻³ m s⁻¹. The 8 m s⁻¹ is Wentz et al.'s: an
increase of 0.08 m s⁻¹ that is 1.0 % of the mean means a mean of
8 m s⁻¹ over all oceans. Wentz et al.'s "1.0 %" is rounded: 0.95 to
1.05 % puts the mean between 7.62 and 8.42 m s⁻¹, so `V` between 8.66 and
9.69 × 10⁻³ m s⁻¹ (−5 % to +6 %, derived); on Earth the refit share
absorbs this, on Mars nothing does. No sourced global mean of `C_E U` was found
(Kent et al. 2013, abstract: "we cannot presently be confident that
the mean wind speed over the ocean is known to the accuracy required for
the calculation of air–sea heat fluxes").

**The `e_s ≥ p_s` edge.** `Saturation::at` has no value where `e_s ≥
p_s`. Its `q* = μ e_s / (p_s − (1 − μ) e_s)` tends to 1, not to
infinity, as `e_s` nears `p_s` (at `e_s = p_s` it is `μ p_s / (μ p_s)`).
Where `T̄` has a value and `T̄ + ΔT` does not, the bulk flux continues
with `q*_s = 1`, its own limit, so the cap has no jump at the edge:

```text
L E = min( η(T̄, p_s)·A ,  L ρ_a V [1 − RH q*(T̄)] )   where e_s(T̄ + ΔT) ≥ p_s > e_s(T̄)
```

(the user's decision, 2026-12-04, § 7.5). Where `e_s(T̄) ≥ p_s` too,
`η` has no value and the engine's existing rule holds: `water_cycle`
sets `E = 0` there (the band-step evaporates nothing, and
`water_cycle` returns `None` when no band-step has an `η`). The jump at
`e_s(T̄) = p_s` stays, now from at most `L ρ_a V (1 − RH)`, the bulk
flux as `q*(T̄)` tends to 1, to 0.

## 4. ΔT from ICOADS (own computation)

No published global-ocean mean `T_s − T_a`, `q/q*(T_s)` or `q_s − q`
was found (§ 9), so it is computed from open data.

- **Data.** ICOADS Release 3, 1° enhanced monthly summaries (Freeman et
  al. 2017), from the CoastWatch ERDDAP of NOAA, dataset
  `esrlIcoads1ge`: `smina` ("Sea-air Temperature Difference", °C),
  `qsminq` ("Sat Sp Hum at Sst Minus Sp Hum", g/kg), `rhum` (%), `sst`,
  `air`, `wspd`, `shum` (g/kg). Months 2005-01 to 2014-12 (120), every
  third degree: latitudes 89.5° N to 87.5° S (60 rows), longitudes 0.5°
  E to 357.5° E (120 columns); 864 000 month-cells, 50.9 MB of CSV.
- **Method.** A month-cell counts when `smina`, `qsminq`, `rhum` and
  `shum` are all reported. Each latitude row is averaged over its
  month-cells (rows with fewer than 30 are dropped), then the rows are
  weighted by the cosine of their latitude: this removes the weight the
  shipping lanes give the northern mid-latitudes. `q/q_s(SST)` is
  `shum/(shum + qsminq)`. Means of monthly means.
- **Result** (`icoads_zonal.py`, Appendix):

| SST − T_a | q_s − q | RH (air) | q / q_s(SST) | SST |
| --- | --- | --- | --- | --- |
| 0.760 K | 3.863 g/kg | 80.07 % | 0.7690 | 19.12 °C |

- **Checks** (`icoads.py`, weighted by month-cell, 153 418 cells): 0.812
  K, 4.446 g/kg, 79.1 %, 0.757, SST 22.0 °C (shipping-biased). By 30°
  belt: 60–30° S 0.69 K, 30° S–0 0.76 K, 0–30° N 0.85 K, 30–60° N 0.82 K,
  north of 60° N 1.25 K. The engine's own deficit at sea, with `ΔT` =
  0.76 K, on its Earth profile (384 band-steps above 271.35 K, mean
  291.4 K) is 3.48 g/kg, 2.94 without `ΔT`: below ICOADS's 3.86.
- **Caveats.** Means of monthly means (the monthly variance of each cell
  is lost); whether ICOADS's `q_s` carries Large & Yeager's 0.98 is not
  stated in the metadata read; ships and buoys only, no land or ice.

## 5. The options of the three passes

Earth: `L⟨E⟩`, W m⁻², at share 0.500, on the engine's Earth profile
unless marked "stand-in" (the first two passes' seasonal band
stand-in, where the energy-only form gives 83.2). Mars: 600 Pa of CO₂,
`A` = 55 W m⁻², µm of water a sol at 210 K; Naar et al.'s 10 mm and
6.9 mm in 162 sols are 62 and 43 µm of ice a sol.

| Pass | Option | Earth | Share for 80 | Mars 210 K | Fate |
| --- | --- | --- | --- | --- | --- |
| – | Energy only (the engine) | 80.009 | 0.500 | 348 | the bug |
| 1 | Bulk cap, V calibrated to keep Earth | 80 (V ≥ 0.021, stand-in) | 0.500 | 2–3 | made-up V |
| 1 | Bulk cap, C_E at 7 m/s (V 7.9e-3) | 61.8 (stand-in) | ≈ 0.67 | 1.0 | wind assumed |
| 2 | Free convection (Ingersoll; Kling Eq. 31) | 10.2 (stand-in, −88 %) | – | 0.17–0.23 | a lower bound |
| 2 | Penman with radiative coupling, g_H = V_W | 72.1 (stand-in) | – | 20 | needs g_H |
| 2 | Bulk cap, V_W, (1 − RH) q*(T̄) | 68.79 | > 1 (71.74 at 1.0) | 1.2 | cannot reach 80 |
| 3 | Bulk cap, V_W, q*(T̄ + 0.76) − RH q*(T̄) | 74.40 | 0.554 | 1.8 | **decided** |
| 3 | Same, linear (Siler Eq. 9) | 74.29 | 0.556 | – | equivalent |
| 3 | 0.98 q*(T̄ + 0.81) − RH q*(T̄) (L&Y Eq. 5) | 72.89 | 0.587 | – | salt factor |
| 3 | (1 − 0.769) q*(T̄) (Schneider H at SST) | 72.74 | ≈ 0.57 | ≈ 1.8 | hides ΔT |
| 3 | ΔT ≈ 4 K, or V ≥ 0.0238 without ΔT | 80 | 0.500 | – | 5× ICOADS, 2.6× V_W |

The decided law on Mars (`mars.py`), µm of water a sol:

| T̄ | Penman share | ΔT 0.76 | ΔT 5 | ΔT 10 | ΔT 20 | RH 0, ΔT 0 |
| --- | --- | --- | --- | --- | --- | --- |
| 200 K | 106 | 0.46 | 1.9 | 5.0 | 22 | 1.4 |
| 210 K | 348 | 1.83 | 6.9 | 17.6 | 71 | 5.9 |
| 220 K | 798 | 6.4 | 22.7 | 55 | 207 | 21 |
| 240 K | 1516 | 59 | 189 | 438 | 1516 | 205 |

The 43–62 µm a sol of Naar et al. is reached near 240 K. The first
pass's "measured 2.5–10 µm/sol" is not in any source read: it was
withdrawn (#937, third comment).

## 6. The refit of `AVAILABLE_SHARE`

Same procedure as the existing calibration: the energy balance's Earth
profile of `available_share_gives_earth_80` (`earth_profile()`: Earth's
law inputs, a circular orbit at 23.44°, the sea at 0.7, 1 atm of
`EARTH_DRY_AIR`, the whole light at the surface) through `water_cycle`
patched with the decided law (`V` = 9.144e-3 m/s here, an earlier rounding;
§ 6.2, study 53 and the engine take 9.141e-3, which moves this fit
to 0.553975; `ΔT` = 0.76 K,
`ρ_a = p_s M_dry/(R T̄)`), the patch reverted afterwards. A bisection on
the share for `L⟨E⟩` = 80.0 W m⁻² (`EARTH_LATENT`), within the test's
`LATENT_ROUNDING` of 0.05 W m⁻²:

| Share | L⟨E⟩ (W m⁻²) | Band-steps limited (of 432) |
| --- | --- | --- |
| 0.500 (old, no limit) | 80.009 | 0 |
| 0.500 (with the limit) | 74.397 | 132 |
| 0.553 | 79.915 | – |
| **0.554** | **80.011** | 160 |
| 0.555 | 80.107 | – |

The fit gives 0.553883, kept to three decimals like the old 0.500:
**0.554**. The global cap does not bind, the clamp does not act. The
share now also absorbs the deficit the band-step loses to averaging (§
4: 3.48 against 3.86 g/kg).

### 6.1 Earth's zonal shape

The refit keeps Earth's global 80 W m⁻²; this checks where the limit
moves it. Same profile and patch (reverted afterwards), annual band
means of `L E` with no limit at share 0.500 and with the limit at
0.554, against the ocean's latent heat from ICOADS (own computation,
Appendix):

- **Data.** ICOADS Release 3 1° enhanced monthly summaries (Freeman et
  al. 2017), variable `lflx`, "Latent Heat Parameter Monthly Mean at
  Surface" in g/kg m/s, from NOAA's ERDDAP (`noaa_psl_4b78_4d1d_ecdd`,
  the PSL copy of the 1960–2016 summaries; `lflx` is in `esrlIcoads1ge`
  too), 2005–2014, every latitude row, every third degree of
  longitude. The metadata does not define the parameter: on 7 448
  month-cells of 2010 with `wspd`, `qsminq` > 1 g/kg and `lflx`,
  `lflx / (wspd × qsminq)` has a median of 1.00 (quartiles 0.95 and
  1.04), so it is the mean of `W (q_s − q)` (`lflx_check.py`).
- **Method.** Per latitude row and calendar month, the mean over the
  cells and years that report (at least 30 values); rows averaged into
  the energy balance's 36 bands (equal in `sin φ`) with a cos-latitude
  weight; the band's annual mean over the months it has. Flux `L ρ C_E
  lflx` with Large & Yeager's `L` = 2.5 × 10⁶ J kg⁻¹ and `ρ` = 1.22
  kg m⁻³ (2004, p. 6) and `C_E` = 1.1427 × 10⁻³ (§ 3). A constant
  `C_E` and the ocean alone: the level is not the engine's (land and
  sea, global 80), so the shape divides each column by its own mean
  over the bands 44° S–59° N, the ones ICOADS reports in all twelve
  months (engine 91.9 and 94.0, ICOADS 117.9 W m⁻²).

The engine's profile is symmetric (circular orbit), so the northern
bands are shown; `P − E` is the same in every band and step before and
after (the transport sets it; `E` only moves `P`).

| Band | No limit, 0.500 | Limit, 0.554 | ICOADS | Shape: no limit / limit / ICOADS | `P − E` (mm/yr) | `P` before → after (mm/yr) |
| --- | --- | --- | --- | --- | --- | --- |
| 1.6° | 114.7 | 127.1 | 117.5 | 1.25 / 1.35 / 1.00 | 196 | 1680 → 1840 |
| 8.0° | 112.9 | 125.1 | 133.9 | 1.23 / 1.33 / 1.14 | 125 | 1586 → 1743 |
| 14.5° | 108.8 | 120.5 | 148.8 | 1.18 / 1.28 / 1.26 | −237 | 1167 → 1319 |
| 17.8° | 105.7 | 116.4 | 152.3 | 1.15 / 1.24 / 1.29 | −420 | 943 → 1081 |
| 24.6° | 97.6 | 102.2 | 139.9 | 1.06 / 1.09 / 1.19 | −470 | 786 → 846 |
| 28.2° | 92.5 | 93.2 | 131.4 | 1.01 / 0.99 / 1.11 | −358 | 830 → 839 |
| 31.9° | 86.6 | 83.0 | 123.3 | 0.94 / 0.88 / 1.05 | −212 | 898 → 853 |
| 35.7° | 79.9 | 72.5 | 113.5 | 0.87 / 0.77 / 0.96 | −66 | 957 → 862 |
| 39.7° | 72.4 | 61.8 | 95.4 | 0.79 / 0.66 / 0.81 | 66 | 991 → 856 |
| 44.0° | 64.1 | 51.3 | 64.1 | 0.70 / 0.55 / 0.54 | 181 | 998 → 835 |
| 48.6° | 55.7 | 41.7 | 51.8 | 0.61 / 0.44 / 0.44 | 253 | 957 → 777 |
| 53.7° | 47.2 | 32.7 | 46.3 | 0.51 / 0.35 / 0.39 | 341 | 927 → 745 |
| 59.4° | 38.3 | 24.4 | 48.4 | 0.42 / 0.26 / 0.41 | 380 | 849 → 678 |
| 66.4° | 20.4 | 16.3 | 51.2 (10 months) | 0.22 / 0.17 / 0.43 | 338 | 589 → 539 |
| 76.5° | 16.1 | 11.9 | 45.5 (8 months) | 0.18 / 0.13 / 0.39 | 224 | 418 → 369 |

`L E` in W m⁻², band centres in latitude (derived). Every band of the
table not shown follows the same trend.

- **Where it binds.** Never equatorward of 16°. From the 17.8° band
  poleward, in the local spring and summer: at 17.8° N the steps 11, 0
  and 1 (about 20 February to 20 May; step 0 starts at the northern
  spring equinox), widening to steps 11 and 0–5 (about 20 February to
  20 September) from 28.2° to 59.4°, and 0–4 at 66.4° and 76.5°; the
  south mirrored. 160 of 432 band-steps.
- **Mid-latitudes improve.** At 44.0°, 48.6° and 53.7° the shape goes
  from 0.70, 0.61, 0.51 to 0.55, 0.44, 0.35, against ICOADS's 0.54,
  0.44, 0.39. The annual agreement is in part a compensation: at
  44.0° N the summer stays twice ICOADS's and the winter a third of it
  (table below), so the two seasons' errors cancel in the year.
- **Summer moves toward ICOADS, winter is the old departure.** The
  engine's `E` follows `A`, so it peaks in summer; ICOADS's peaks in
  winter. Means of the steps 2–4 (about 20 May to 20 August) and 8–10
  (about 20 November to 20 February) against ICOADS's JJA and DJF,
  W m⁻²:

  | Band | Summer: no limit / limit / ICOADS | Winter: no limit / limit / ICOADS |
  | --- | --- | --- |
  | 44.0° N | 106.9 / 72.8 / 36.3 | 24.9 / 27.6 / 85.4 |
  | 59.4° N | 83.3 / 45.1 / 26.3 | 4.5 / 5.0 / 67.7 |
  | 66.4° N | 51.9 / 38.8 / 26.1 | 0.5 / 0.6 / 94.9 |
  | 44.0° S | 106.9 / 72.8 / 65.9 | 24.9 / 27.6 / 81.9 |

  The limit brings every summer value it touches nearer to ICOADS.
  The annual deficit poleward of 55° (59.4°: 0.26 against 0.41) comes
  from the winter, which the limit does not touch and the Penman share
  never had: the page's departure "A polar night evaporates nothing".
- **The tropics get worse.** The share's rise lifts the equator by 11 %
  (114.7 to 127.1 W m⁻²) where ICOADS has its equatorial minimum
  (113.6 to 117.5 against 152.3 at 17.8° N). The largest shape
  deviation is at the equator before (0.28) and after (0.39); the
  engine has no equatorial minimum either way. Over 44° S–59° N the
  shape's RMS deviation goes from 0.128 to 0.160.
- **The rain belts.** `P − E` does not change. The ITCZ stays at the
  equator and wetter (1680 to 1840 mm/yr); the mid-latitude maximum of
  `P` flattens and moves equatorward, from 44.0° (998 mm/yr) to a
  plateau from 31.9° to 39.7° (853–862); the subtropical minimum moves
  from 24.6° (786) to 28.2° (839) and fills in.
- **Caveats.** ICOADS reports south of 46° S in fewer than twelve
  months (mostly summer), and north of 63° N in ten or eight, so those
  bands are out of the shape's mean. `C_E` is held constant: Large &
  Yeager's grows from 1.121 × 10⁻³ at 6 m s⁻¹ to 1.240 × 10⁻³ at 12
  m s⁻¹ (Eqs. 6a–b, derived), so the windy high latitudes would read up
  to 8 % higher and the calm equator 2 % lower. The engine's bands hold
  land and sea, ICOADS the sea only.

### 6.2 The refit on engine 19, with the ocean's share (2026-12-04)

Study 53 (issue #943) took the ocean's share of the transport out of the
water cycle's energy, and merged first (engine 19, `AVAILABLE_SHARE`
0.5015). The same procedure on that engine, `RH` unchanged at 0.8
(decision 4):

| Share | L⟨E⟩ (W m⁻²) | Band-steps limited (of 432) |
| --- | --- | --- |
| 0.5015 (engine 19, no limit) | 79.999 | 0 |
| 0.5015 (with the limit) | 73.187 | 158 |
| 0.578 | 79.946 | 202 |
| **0.579** | **80.024** | 204 |

The fit gives 0.578693, study 53's value, kept to three decimals:
**0.579**. No band-step is bounded or clamped.

Earth's zonal shape on that engine (annual `L E`, W m⁻², north; shape
over 44° S–59° N as in § 6.1):

| Band | No limit, 0.5015 | Limit, 0.579 | ICOADS | Shape: no limit / limit / ICOADS | `P` no limit → limit (mm/yr) |
| --- | --- | --- | --- | --- | --- |
| 1.6° | 90.4 | 108.2 | 117.5 | 0.98 / 1.15 / 1.00 | 1366 → 1596 |
| 17.8° | 113.3 | 123.6 | 152.3 | 1.23 / 1.32 / 1.29 | 1041 → 1174 |
| 31.9° | 86.8 | 84.2 | 123.3 | 0.94 / 0.90 / 1.05 | 901 → 868 |
| 35.7° | 80.1 | 73.6 | 113.5 | 0.87 / 0.78 / 0.96 | 960 → 876 |
| 39.7° | 72.6 | 62.6 | 95.4 | 0.79 / 0.67 / 0.81 | 994 → 867 |
| 44.0° | 64.3 | 51.9 | 64.1 | 0.70 / 0.55 / 0.54 | 1001 → 842 |
| 53.7° | 47.4 | 33.1 | 46.3 | 0.52 / 0.35 / 0.39 | 928 → 750 |
| 59.4° | 38.5 | 24.6 | 48.4 | 0.42 / 0.26 / 0.41 | 851 → 681 |
| 66.4° | 20.4 | 16.5 | 51.2 | 0.22 / 0.18 / 0.43 | 589 → 541 |

The ocean's share had already brought the equator onto ICOADS's
(0.98), so the limit's cost in the tropics is larger than § 6.1 found:
the shape's RMS goes from 0.079 to 0.103 (§ 6.1: 0.13 to 0.16). The
mid-latitudes gain as in § 6.1, by the same seasonal compensation
(44.0° N: summer 72.8 against ICOADS's 36.3, winter 28.8 against 85.4).

## 7. Decisions (user, 2026-12-04)

1. After the first pass: study further before choosing `V` (a sourced
   transfer velocity, Penman–Monteith with radiative coupling, the
   diffusivity and viscosity of free convection).
2. After the second: a bulk cap with `V = C_E(8 m/s) × 8 m/s` = 9.14e-3
   m/s (Large & Yeager 2004, Eqs. 6a–b; Wentz et al. 2007), `RH` the
   engine's Siler value, `AVAILABLE_SHARE` refit; one Earth-ocean `V`
   for every planet and for land; W4b's PET reads the same capped value.
3. After the refit on the engine fell short (68.8 W m⁻², no share ≤ 1
   reaching 80): study the surface–air deficit first.
4. After the third: `L E = min(η A, L ρ_a V [q*(T̄ + ΔT) − RH q*(T̄)])`,
   `V` = 9.14e-3 m/s, `ΔT` = 0.76 K (ICOADS, this computation), `RH`
   unchanged, `AVAILABLE_SHARE` refit to ≈ 0.554 (0.554, § 6);
   superseded by § 6.2 once study 53 merged first: 0.579.
   Departure: one ocean `V` and `ΔT` for every planet, land and ice
   included.
5. After mapgen1's review: where `e_s(T̄ + ΔT) ≥ p_s` but `e_s(T̄) <
   p_s`, the cap continues with `q*_s = 1` (§ 3), the law's own limit,
   with no jump.

## 8. Departures

- **One ocean `V` and `ΔT` everywhere.** Earth's mean ocean wind and
  coefficient, and ICOADS's sea–air difference, for every planet, land
  and ice.
- **Mars's `ΔT` follows the day.** Kling et al.'s law gives about 24 K
  at noon and 0 when the surface is at its minimum; no daily or band
  mean found. 20 K would raise the 210 K limit from 1.8 to 71 µm a sol.
- **`RH` = 0.8 is Earth's.** Mars's air is far drier (the first pass:
  about 0.18 of saturation at 210 K from Schorghofer & Aharonson 2005's
  0.13 Pa), so the law's deficit is too small there (RH 0: 5.9 µm a sol
  at 210 K).
- **The band-step deficit is smaller than the mean one**, 3.48 against
  3.86 g/kg: `q*` is convex and the band-step averages longitude,
  weather and the day. The share absorbs it on Earth.
- **The more physical limit is Monteith's** radiatively coupled Penman,
  which still needs `g_H`, so a wind: left as a follow-up.
- **The existing ones stay**: the clamp can raise `E` past the limit;
  `E` jumps to 0 where `e_s(T̄)` reaches `p_s`, now from at most `L ρ_a
  V (1 − RH)` (§ 3).

## 9. Not found

- A wind-free transfer velocity, or a mean Mars `u*` climatology
  (Viking's peak `u*` 0.4–0.6 m/s, Sutton et al. 1978, abstract only).
- A published global-ocean mean of `T_s − T_a`, `q/q*(T_s)` or `q_s − q`
  (Large & Yeager 2009 and the CORE climatology, Berry & Kent, Josey,
  O'Gorman et al. 2012: not open or not fetched; OAFlux reports and Yu
  & Weller 2007: no global mean in the text), the verbatim "80 %
  referenced to SST" rule, ICOADS's `q_sat` convention.
- A land or ice climatology of `T_s − T_a`; Mars's band or daily mean
  `T_g − T_a` (Martínez et al. 2017's open copy gives no figure in its
  text).
- Read only through others or not reached: Forget et al. 1999,
  Montmessin et al. 2004, Hecht 2002, Chittenden et al. 2008, Petrosyan
  et al. 2011, Raupach 2001, McNaughton 1976, the full Dundas & Byrne
  2010, Bramson et al. 2017.
- `H2O–CO2` diffusivity below 296 K (Marrero & Mason 1972's fit starts
  there), needed only by free convection.
- The issue's other limits, a vapour-supply limit (Schorghofer &
  Aharonson 2005) and the planet's reachable water inventory: not
  needed once the bulk cap holds, not studied.

## Sources

- Beljaars, A. C. M. (1995). *Quarterly Journal of the Royal
  Meteorological Society* 121, 255.
  [doi:10.1002/qj.49712152203](https://doi.org/10.1002/qj.49712152203).
  Summary and § 1 read; free convection needs a boundary-layer height
  and a buoyancy flux.
- Dundas, C. M., Byrne, S. (2010). *Icarus* 206, 716.
  [doi:10.1016/j.icarus.2009.09.007](https://doi.org/10.1016/j.icarus.2009.09.007).
  The paper not read: its 6.9 mm is quoted through Naar et al. (2026,
  p. 16); its EPSC 2009 abstract (EPSC2009-503) read.
- Freeman, E., et al. (2017). *International Journal of Climatology* 37,
  2211. [doi:10.1002/joc.4775](https://doi.org/10.1002/joc.4775). The
  ICOADS Release 3 data set; DOI and title checked on Crossref, paper
  not read, cited for the data.
- Ingersoll, A. P. (1971). IAU Symposium 40, *Planetary Atmospheres*,
  247. [doi:10.1017/S0074180900102840](https://doi.org/10.1017/S0074180900102840).
  pp. 247–249 read.
- Kling, A. M., et al. (2020). *Icarus* 339, 113495.
  [arXiv:1910.07014](https://arxiv.org/abs/1910.07014). Appendix read
  in the arXiv copy.
- Kent, E. C., et al. (2013). *International Journal of Climatology*
  33, 2520. [doi:10.1002/joc.3606](https://doi.org/10.1002/joc.3606).
  Abstract and introduction read.
- Komacek, T. D., Abbot, D. S. (2019). *The Astrophysical Journal*
  871, 245.
  [doi:10.3847/1538-4357/aafb33](https://doi.org/10.3847/1538-4357/aafb33).
  The arXiv copy (arXiv:1901.00567) read for its pressure range.
- Large, W. G., Yeager, S. G. (2004). NCAR/TN-460+STR.
  [doi:10.5065/D6KK98Q6](https://doi.org/10.5065/D6KK98Q6). Sections 2–3
  read.
- Martínez, G. M., et al. (2017). *Space Science Reviews* 212, 295.
  [doi:10.1007/s11214-017-0360-x](https://doi.org/10.1007/s11214-017-0360-x).
  Its 20 K at Gale is quoted through Kling et al. (2020, Appendix); the
  open copy read gives no `T_g − T_a` figure in its text.
- Monteith, J. L. (1981). *Quarterly Journal of the Royal
  Meteorological Society* 107, 1.
  [doi:10.1002/qj.49710745102](https://doi.org/10.1002/qj.49710745102).
  Eqs. 8–20 read.
- Naar, J., et al. (2026). "Global climate modeling of the Martian
  water cycle. I) Improved parameterizations of physical processes".
  [arXiv:2611.16760](https://arxiv.org/abs/2611.16760). §§ 2.3 and the
  exposed-ice test read.
- Navarro, T., et al. (2014). *Journal of Geophysical Research: Planets*
  119, 1479.
  [doi:10.1002/2013JE004550](https://doi.org/10.1002/2013JE004550).
  Eq. 1 read.
- O'Gorman, P. A., Schneider, T. (2008). *Journal of Climate* 21, 3815.
  [doi:10.1175/2007JCLI2065.1](https://doi.org/10.1175/2007JCLI2065.1).
  p. 3819 read.
- Richter, I., Xie, S.-P. (2008). *Journal of Geophysical Research* 113,
  D24118.
  [doi:10.1029/2008JD010561](https://doi.org/10.1029/2008JD010561).
  Read.
- Schneider, T., O'Gorman, P. A., Levine, X. J. (2010). *Reviews of
  Geophysics* 48, RG3001.
  [doi:10.1029/2009RG000302](https://doi.org/10.1029/2009RG000302).
  pp. 1–4 read.
- Schorghofer, N., Aharonson, O. (2005). *Journal of Geophysical
  Research: Planets* 110, E05003.
  [doi:10.1029/2004JE002350](https://doi.org/10.1029/2004JE002350).
  The global mean vapour pressure, 0.13 Pa (p. 7), read.
- Siler, N., Roe, G. H., Armour, K. C., Feldl, N. (2018). *Climate
  Dynamics* 52, 3983.
  [doi:10.1007/s00382-018-4359-0](https://doi.org/10.1007/s00382-018-4359-0).
  Author copy read.
- Siler, N., Roe, G. H., Armour, K. C. (2018). *Journal of Climate* 31,
  7481. [doi:10.1175/JCLI-D-18-0081.1](https://doi.org/10.1175/JCLI-D-18-0081.1).
  The 80 % relative humidity (through study 44).
- Sutton, J. L., Leovy, C. B., Tillman, J. E. (1978). *Journal of the
  Atmospheric Sciences* 35, 2346.
  [doi:10.1175/1520-0469(1978)035<2346:DVOTMS>2.0.CO;2](https://doi.org/10.1175/1520-0469(1978)035%3C2346:DVOTMS%3E2.0.CO;2).
  Abstract only.
- Trenberth, K. E., Fasullo, J. T., Kiehl, J. (2009). *Bulletin of the
  American Meteorological Society* 90, 311.
  [doi:10.1175/2008BAMS2634.1](https://doi.org/10.1175/2008BAMS2634.1).
  Earth's 80 W m⁻² (through study 44).
- Wentz, F. J., Ricciardulli, L., Hilburn, K., Mears, C. (2007).
  *Science* 317, 233.
  [doi:10.1126/science.1140746](https://doi.org/10.1126/science.1140746).
  Read.
- Xiong, J., Yang, J., Liu, J. (2022). *Geophysical Research Letters*
  49, e2022GL099599.
  [doi:10.1029/2022GL099599](https://doi.org/10.1029/2022GL099599).
  The arXiv copy (arXiv:2209.02294) read for its pressure range.

## Appendix: the ICOADS computation, reproducible

Python 3, standard library only. The download (about 51 MB):

```bash
Q='smina,qsminq,rhum,sst,air,wspd,shum'
S='%5B(2005-01-01):1:(2014-12-01)%5D%5B(-89.5):3:(89.5)%5D%5B(0.5):3:(359.5)%5D'
V=$(echo "$Q" | sed "s/,/$S,/g")"$S"
curl -s -o icoads.csv "https://coastwatch.pfeg.noaa.gov/erddap/griddap/esrlIcoads1ge.csv?$V"
python3 -I icoads_zonal.py icoads.csv
```

It prints `zonal-then-area: SST-Ta 0.760 K, qs-q 3.863 g/kg, RH(air)
80.07 %, q/qs(SST) 0.7690, SST 19.12 C`.

### icoads_zonal.py

```python
"""ICOADS 2005-2014 (every 3rd degree): zonal means per latitude row first, then
area-weighted over rows (removes the shipping-lane weighting in latitude).
Also the bulk L rho V_W (qs - q) with V_W = 9.144e-3 m/s, rho 1.22 kg/m3 (L&Y 2004 p.6),
L 2.5e6 J/kg (L&Y 2004 p.6). Run: python3 -I calc/icoads_zonal.py pdf/icoads.csv"""
import csv, math, sys
from collections import defaultdict
rows = defaultdict(lambda: [0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0])
with open(sys.argv[1]) as f:
    r = csv.reader(f); next(r); next(r)
    for row in r:
        try:
            lat = float(row[1]); smina, qsminq, rhum, sst, air, wspd, shum = (float(x) for x in row[3:10])
        except ValueError:
            continue
        if any(math.isnan(x) for x in (smina, qsminq, rhum, shum)):
            continue
        z = rows[lat]; z[0] += 1; z[1] += smina; z[2] += qsminq; z[3] += rhum; z[4] += shum / (shum + qsminq); z[5] += sst
        z[6] += wspd if not math.isnan(wspd) else 0
W = 0; acc = [0.0] * 5
for lat, z in rows.items():
    if z[0] < 30:
        continue
    w = math.cos(math.radians(lat)); W += w
    for i in range(5):
        acc[i] += w * z[i + 1] / z[0]
m = [a / W for a in acc]
print(f"zonal-then-area: SST-Ta {m[0]:.3f} K, qs-q {m[1]:.3f} g/kg, RH(air) {m[2]:.2f} %, q/qs(SST) {m[3]:.4f}, SST {m[4]:.2f} C")
print(f"bulk L rho V_W (qs-q) = {2.5e6*1.22*9.144e-3*m[1]*1e-3:.1f} W/m2 (ocean, product of means)")
```

The second line it prints (107.7 W m⁻²) is a product of means over the
ocean only, for scale; it is not used.

## Appendix: the zonal check of § 6.1, reproducible

The engine's side comes from a temporary patch of `water_cycle` (never
committed): per band-step, `L E = min(η A, L(T̄) ρ_a V [q*_s − RH
q*(T̄)])` with `ρ_a = p_s M_dry / (R T̄)`, `V` = 9.141e-3 m/s, `q*_s =
q*(T̄ + 0.76 K)` or 1 where it has no value, and a test that prints, on
`earth_profile()`, the annual and monthly band means of `L E` at share
0.500 without the limit and at 0.554 with it, `P − E`, `P` and the
band-steps where the limit binds.

ICOADS's side, about 90 MB (one request per year; the server refuses
the ten years in one):

```bash
for y in $(seq 2005 2014); do
  curl -s -o y$y.csv "https://upwell.pfeg.noaa.gov/erddap/griddap/noaa_psl_4b78_4d1d_ecdd.csv?lflx%5B($y-01-01T00:00:00Z):1:($y-12-01T00:00:00Z)%5D%5B(89.5):1:(-89.5)%5D%5B(0.5):3:(359.5)%5D"
done
python3 -I lflx_zonal.py y20*.csv
curl -s -o check2010.csv "https://coastwatch.pfeg.noaa.gov/erddap/griddap/esrlIcoads1ge.csv?lflx%5B(2010-01-01):1:(2010-07-01)%5D%5B(89.5):3:(-89.5)%5D%5B(0.5):3:(359.5)%5D,wspd%5B(2010-01-01):1:(2010-07-01)%5D%5B(89.5):3:(-89.5)%5D%5B(0.5):3:(359.5)%5D,qsminq%5B(2010-01-01):1:(2010-07-01)%5D%5B(89.5):3:(-89.5)%5D%5B(0.5):3:(359.5)%5D"
python3 -I lflx_check.py check2010.csv
```

`lflx_check.py` prints `7448 cells; ratio median 1.0 quartiles [0.95,
1.0, 1.044]`.

### lflx_zonal.py

```python
"""ICOADS R3 1-deg enhanced 'Latent Heat Parameter' lflx = W (qs - q), g/kg m/s
(ERDDAP upwell noaa_psl_4b78_4d1d_ecdd), 2005-2014, every latitude row, every 3rd
longitude. Per row and calendar month: mean over the cells and years that have a value
(rows with fewer than 30 values in a month dropped). Rows are averaged into the energy
balance's 36 bands (equal in x = sin(lat)), weighted by cos(lat), per month, then over
the months a band has. Flux: L rho C_E lflx with L = 2.5e6 J/kg, rho = 1.22 kg/m3
(Large & Yeager 2004 p. 6) and C_E = 1.1427e-3 (their Eqs. 6a-b at 8 m/s, study 51 sec. 3).
E (mm/yr) = flux / L * 3.15576e7 s.
Run: python3 -I calc/lflx_zonal.py data/y2005.csv ... data/y2014.csv"""
import csv, math, sys
from collections import defaultdict
L, RHO, CE, YEAR = 2.5e6, 1.22, 1.1427e-3, 3.15576e7
acc = defaultdict(lambda: [0, 0.0])  # (lat, month) -> n, sum
for path in sys.argv[1:]:
    with open(path) as f:
        r = csv.reader(f); next(r); next(r)
        for t, lat, lon, v in r:
            v = float(v)
            if math.isnan(v):
                continue
            a = acc[(float(lat), int(t[5:7]))]; a[0] += 1; a[1] += v
band = lambda lat: min(35, int((math.sin(math.radians(lat)) + 1) / (2 / 36)))
bm = defaultdict(lambda: [0.0, 0.0])  # (band, month) -> wsum, w
for (lat, m), (n, s) in acc.items():
    if n < 30:
        continue
    w = math.cos(math.radians(lat)); z = bm[(band(lat), m)]; z[0] += w * s / n; z[1] += w
print("band lat months LH(W/m2) E(mm/yr) JJA DJF")
for b in range(36):
    lat = math.degrees(math.asin(-1 + (b + 0.5) * 2 / 36))
    ms = {m: z[0] / z[1] for (bb, m), z in bm.items() if bb == b}
    if not ms:
        print(b, f"{lat:.1f}", 0); continue
    lh = lambda vals: L * RHO * CE * 1e-3 * sum(vals) / len(vals)
    ann = lh(ms.values())
    jja = lh([ms[m] for m in (6, 7, 8) if m in ms]) if any(m in ms for m in (6, 7, 8)) else float("nan")
    djf = lh([ms[m] for m in (12, 1, 2) if m in ms]) if any(m in ms for m in (12, 1, 2)) else float("nan")
    print(b, f"{lat:.1f}", len(ms), f"{ann:.1f}", f"{ann / L * YEAR:.0f}", f"{jja:.1f}", f"{djf:.1f}")
```

### lflx_check.py

```python
"""Checks that ICOADS's lflx ("Latent Heat Parameter", g/kg m/s) is the mean of
W (qs - q): the ratio lflx / (wspd * qsminq) over cells with all three and qsminq > 1 g/kg.
Run: python3 -I calc/lflx_check.py data/check2010.csv"""
import csv, math, sys, statistics
r = csv.reader(open(sys.argv[1])); next(r); next(r)
x = []
for row in r:
    l, w, q = (float(v) for v in row[3:6])
    if not any(math.isnan(v) for v in (l, w, q)) and q > 1:
        x.append(l / (w * q))
print(len(x), "cells; ratio median", round(statistics.median(x), 3), "quartiles", [round(v, 3) for v in statistics.quantiles(x, n=4)])
```
