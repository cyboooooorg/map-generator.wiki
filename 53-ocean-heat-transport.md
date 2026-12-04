# Study: the ocean's share of the heat transport (issue #943)

Issue: [#943](https://github.com/cyboooooorg/map-generator/issues/943),
the ocean's share of the low-latitude heat transport in the zonal water
cycle. It follows the tropical finding of the evaporation limit's study
(issue [#937](https://github.com/cyboooooorg/map-generator/issues/937),
study 51) and builds on W3b
([#798](https://github.com/cyboooooorg/map-generator/issues/798),
study 44). Reference page:
[Where does the rain fall, and how much?](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/precipitation.md),
"How much of the heat the ocean carries" and "The ocean's share of the
transport".

## Purpose and method

The system engine evaporates, per latitude band and season step, `L E =
η(T̄, p_s)·A` with `A = AVAILABLE_SHARE × absorbed sunlight`
(`water_cycle` in `crates/science/src/energy_balance/moisture.rs`). `A`
follows the sunlight, so it peaks at the equator, and so does `E`:
114.7 W m⁻² at 1.6° against 105.7 at 17.8° on the engine's Earth
profile. The ocean's latent heat has its tropical minimum there
instead (§ 1). The transport `F` the water cycle partitions includes
the ocean (§ 1), "all taken as the atmosphere's" (the module's
departure).

Method:

1. Research on 2026-12-04: the sources' PDFs extracted to text; every
   quote below is from that text, with its page checked there. Every
   DOI checked on Crossref.
2. Each option evaluated on the engine's Earth profile (the one of
   `available_share_gives_earth_80`) through a temporary patch of the
   tests of `moisture.rs`, never committed (Appendix).
3. The zonal shape of `E` compared with ICOADS, the column of study 51
   § 6.1; its split into wind and deficit computed from open data
   (Appendix).
4. The user decided (§ 6); the decided law was then reproduced on the
   engine at `main` 47b6bc25 (§ 5, § 7).

## 1. The question

- **The engine's `F` is the total.** Its diffusion coefficient `D_E`
  (0.494, a calibration) is fitted to Earth's observed temperatures,
  which the ocean and the air shape together. Earth's annual `F` is
  3.50 PW at 30°, 3.85 PW at 41.8° (the probe); the observed total
  peaks near 5.5 PW at 35° (Enderton & Marshall 2009, p. 1593).
- **The ocean enters at one place.** The available energy `A` of the
  evaporation; the ocean share is one value per planet (liquid or
  frozen sea, #794) and no depth is stored.
- **The observed minimum comes from the wind.** ICOADS (own
  computation, `zonal_vars.py`, 2005–2014): latent heat 117.5 W m⁻² at
  1.6° against 152.3 at 17.8°, a ratio of 0.77; wind 5.89 against
  7.61 m s⁻¹ (0.77); deficit `q_s − q` 5.74 against 5.68 g kg⁻¹ (1.01).
  The engine has no wind. What it can carry is where the energy goes:
  the heat the ocean exports from the equator is not spent on
  evaporation there.

## 2. Sources

Quotes are verbatim from the extracted text; page numbers are those
printed on the page. The extraction lost the degree sign and the
mathematical symbols; they are restored in brackets where needed.

- **Held 2001** (*J. Atmos. Sci.* 58, 943).
  - p. 943: "a useful starting point is the observation that the
    oceanic mass transport is strongly coupled to the atmospheric mass
    transport, since the near-surface branches of both the atmospheric
    and oceanic overturnings can be thought of as the Ekman drift
    associated with the same surface stress."
  - p. 943: "In a GCM that we have recently examined, 70% of the stress
    averaged from 20[°]N to 20[°]S is felt by the ocean"; Trenberth and
    Solomon (1994) "find no more than 20 W m[⁻²] being transported out
    of the equatorial belt (10[°]N–10[°]S) by the atmosphere".
  - p. 944: "One can also set the energy transport in the wind-driven
    oceanic overturning cells in the Tropics equal to [β] S_O V, where
    S_O is the gross oceanic stability and [β] is the fraction of the
    total stress that is exerted on the ocean."
  - p. 944: "The partitioning of the seasonally or interannually
    varying energy transports in the two media will generally be
    different."
  - p. 946: "Since c_O [≈] 4c_p and [Γ_d ≈] 3[Γ_m], and given the
    estimate [β ≈] 0.7, one has [γ ≈] 1"; "At y [=] ⅓ (corresponding
    to 10[°] latitude), the prediction is that the atmosphere
    transports 3/13 [≈] 23% and the oceans 10/13 [≈] 77% of the
    energy."
  - p. 947: "we should always expect the oceans to dominate the
    poleward energy flux out of the deep Tropics, but we should also
    expect the atmosphere to catch up as one approaches the latitude of
    the maximum Hadley cell energy flux"; "it is best to think of these
    considerations as providing a framework for discussion and analysis
    rather than as a convincing theory for the partitioning of the
    flux."
- **Trenberth & Caron 2001** (*J. Climate* 14, 3433).
  - p. 3433: "poleward ocean heat transports are dominant only between
    0 and 17[°]N. At 35[°] latitude, at which the peak total poleward
    transport in each hemisphere occurs, the atmospheric transport
    accounts for 78% of the total in the Northern Hemisphere and 92% in
    the Southern Hemisphere."
  - p. 3439: "For the 'World Ocean' (Fig. 6, bottom panel) at 24[°]N,
    values range from 1.5 [±] 0.3 PW (Macdonald and Wunsch 1996) to 2.0
    [±] 0.3 PW"; the 1.22 [±] 0.42 PW at 14.5° N on the same page is
    Klein et al.'s (1995) **Atlantic** section, not the world ocean.
- **Rose & Marshall 2009** (*J. Atmos. Sci.* 66, 2828).
  - p. 2835: with the ice a perfect insulator and "the underlying ocean
    temperature T_o [=] T_f everywhere under the ice, then the ocean
    heat transport goes to zero at the ice edge."
  - p. 2836: "In practice m* is an adjustable parameter that sets the
    magnitude of the ocean heat transport (the shape being set by the
    wind)."
- **Merlis, Schneider, Bordoni & Eisenman 2013**, Part I (*J. Climate*
  26, 740), p. 741: a prescribed "ocean energy flux divergence ('Q
  flux' …) that is time independent and similar to the zonal mean of
  estimates based on reanalyses"; Part II (*J. Climate* 26, 754),
  p. 756, Eq. 2: `∇·F_o(φ) = Q₀ (1/cos φ)(1 − 2φ²/φ₀²) exp(−φ²/φ₀²)`,
  "inspired by reanalysis estimates (Bordoni 2007)"; p. 757, Eq. 3:
  `Q_SH` = 50 W m⁻² and `φ_SH` = 16° over the ocean hemisphere.
- **Enderton & Marshall 2009** (*J. Atmos. Sci.* 66, 1593), p. 1593:
  the total transport is "peaking at [∼]5.5 PW at 35[°] in both
  hemispheres".

## 3. Held's law, reconstructed

The extracted text kept Held's words and lost his symbols. The
equations below were reconstructed from his steps and checked against
his own figure, 3/13 at `y = 1/3` with `γ = 1` (the probe prints
0.230769 against 3/13 = 0.230769). The review (mapgen1, 2026-12-04)
confirmed it by an independent derivation from Held's assumptions
alone: uniform subsidence `V = 1 − y`, the subducted water returning
at the mean temperature poleward of `y`, and `T_s = T₀ − ΔT y²` give
`S_O = c_O ΔT (1 + y − 2y²)/3` and `f_A = 3γy²/(1 + y + (3γ − 2)y²)`
exactly.

- `y`: latitude over the Hadley edge, 0 at the equator, 1 at the edge.
- Surface temperature `T_s = T_s(0) − ΔT y²` (Eq. 5).
- Atmosphere: the gross stability is the moist static energy drop from
  the ITCZ, `S_A = c_p (Γ_d/Γ_m) ΔT y²` (Eqs. 3–6), from `c_p + L
  dq_s/dT = c_p Γ_d/Γ_m` at saturation (Eq. 3).
- Ocean: with uniform subsidence (`V = 1 − y`) and Klinger & Marotzke's
  subduction, `S_O = c_O ΔT (1 + y − 2y²)/3` (Eq. 9).
- The same mass `V` in both, the ocean's times `β`; `γ = c_p Γ_d /
  (β c_O Γ_m)` (Eq. 11).
- The atmosphere's share, `f_A = S_A/(S_A + β S_O)`:

  `f_A(y) = 3γy² / (1 + y + (3γ − 2)y²)` (Eq. 12).

At `γ = 1`, Eq. 13: `3y²/(1 + y + y²)`; at `y = 1/3`, `(1/3)/(13/9) =
3/13`.

**In the engine.** `γ = (dh/dT)/(β c_O)` with `dh/dT = c_p + L_v RH
dq*/dT` (`Saturation::energy_slope`, the moist static energy's slope at
the engine's 80 % relative humidity; Held's Eq. 2 with `H` = 0.8) and
`c_O` = `SEAWATER_HEAT_CAPACITY` (TEOS-10). On Earth, at the annual
mean edge temperature and `β` = 0.7: 1.331 at 0°, 1.285 at 9.6°, 1.207
at 16.1°, 1.098 at 22.9°, 1.035 at 26.4° (Held: about 1).

## 4. The options

Earth profile of `available_share_gives_earth_80`, `Φ_w` = 30°. Each
`F_O` removed from `A` (`A = share·absorbed − ∇·F_O`), `P − E` and the
band temperatures unchanged unless marked. RMS: the shape (annual band
means over their mean) against ICOADS over 44° S–59° N, at the share
refit to 80 W m⁻²; "cap": with #937's evaporation limit (not yet in the
engine). Ratio: `E(1.6°)/E(17.8°)`, ICOADS 0.77.

| Option | `F_O` peak (PW) | Ocean share 3/10/16/26° | RMS no cap / cap | Ratio no cap / cap | Share no cap / cap |
| --- | --- | --- | --- | --- | --- |
| None (the engine) | 0 | 0 | 0.129 / 0.160 | 1.09 / 1.09 | 0.500 / 0.554 |
| Held on `F`, annual, `β` 0.7 (**decided**) | 1.12 at 12.8° | 96/75/48/12 % | 0.080 / 0.102 | 0.80 / 0.88 | 0.502 / 0.579 |
| Held on `F`, per step (`y` from `x₀`), `β` 0.7 | 0.90 at 16.1° | 58/53/40/16 % | 0.081 / 0.123 | 0.91 / 0.98 | 0.502 / 0.581 |
| Held on `F`, annual, `β` 0.3 | 0.78 at 9.6° | 92/56/29/6 % | 0.069 / 0.113 | 0.81 / 0.87 | 0.501 / 0.567 |
| Held on `w F` only, per step, `β` 0.7 | 0.49 at 12.8° | 30/30/21/5 % | 0.093 / 0.138 | 0.97 / 1.02 | 0.501 / 0.568 |
| Held on `w F` only, annual, `β` 0.7 | 0.50 at 9.6° | 53/36/17/2 % | 0.083 / 0.127 | 0.90 / 0.95 | 0.500 / 0.561 |
| Merlis Q flux, 50 W m⁻², 16° (Earth's) | 1.50 at 12.8° | 144/107/58/12 % | 0.080 / 0.095 | 0.64 / 0.77 | 0.502 / 0.588 |
| Held on `F`, `F_O` out of the Hadley flux too | as decided | as decided | as decided | as decided | as decided |

Ocean shares are read at the band edges 3.2°, 9.6°, 16.1° and 26.4°.
The last row is Held's own coupling: with one mass flux `V = F/(S_A
+ βS_O)` for both cells, the air's moisture transport scales with
`f_A`, so `P − E` moves too and the ITCZ dries (`P − E` at 2° from
+0.54 to −1.67 mm a day), the wrong sign. Rejected; keeping `P − E` is
a departure from Held (§ 8).

- **Held on `w F` only.** Held works in the tropics, where "the eddy
  heat fluxes in the Tropics are small" (p. 944): his share is of the
  total. The engine's Hadley weight `w` lets the eddies carry part of
  the tropical `F`, which no source supports; the ocean comes out
  weaker than Trenberth & Caron's.
- **Merlis's Q flux.** Earth's reanalysis, prescribed: not a law for
  another planet. Kept as a check: Held's law reaches its RMS (0.080).
- **Rose & Marshall's gyres.** `F_O ∝ m* (curl τ)²`, with `m*` an
  adjustable parameter and a wind the engine does not have.

## 5. The decided law on Earth

`F_O = (1 − f_A(y)) F̄` inside the Hadley cell, 0 beyond, `F̄` the
annual mean edge flux, `γ` at the annual mean edge temperature, `β` the
open-sea share (0.7, the ice edge at `x_s` = 0.893 lies outside the
cell). Derived:

| Edge | `F` (PW) | `γ` | Ocean's share | `F_O` (PW) |
| --- | --- | --- | --- | --- |
| 3.2° | 0.47 | 1.326 | 0.960 | 0.45 |
| 6.4° | 0.94 | 1.310 | 0.863 | 0.81 |
| 9.6° | 1.39 | 1.285 | 0.739 | 1.03 |
| 12.8° | 1.83 | 1.250 | 0.607 | 1.11 |
| 16.1° | 2.23 | 1.207 | 0.478 | 1.07 |
| 19.5° | 2.61 | 1.156 | 0.356 | 0.93 |
| 22.9° | 2.95 | 1.098 | 0.238 | 0.70 |
| 26.4° | 3.25 | 1.035 | 0.121 | 0.39 |
| 30.0° | 3.50 | – | 0 | 0 |

The mean of the per-step share times the per-step `F` (the probe's
first form) gives the same within 0.01 PW (peak 1.12 PW, RMS 0.080).

Against observation: the ocean dominates up to about 15.5°
(interpolated), against Trenberth & Caron's 17° N. At 24° N the
observed world ocean carries 1.5–2.0 PW, the engine 0.70 to 0.39
(22.9° to 26.4°): the engine's total is low (3.50 PW at 30° against
5.5 PW at 35°) and its ocean has no gyre. At 35° the engine's ocean
carries nothing, the observed one 22 % in the north and 8 % in the
south.

The zonal shape of `E` (annual band mean over the mean across 44° S–59°
N, at the refit share; "cap" with #937's limit):

| Band | No ocean | With `F_O` | No ocean, cap | With `F_O`, cap | ICOADS |
| --- | --- | --- | --- | --- | --- |
| 1.6° | 1.25 | 0.98 | 1.35 | 1.15 | 1.00 |
| 8.0° | 1.23 | 1.11 | 1.33 | 1.27 | 1.14 |
| 14.5° | 1.18 | 1.21 | 1.28 | 1.35 | 1.26 |
| 17.8° | 1.15 | 1.23 | 1.24 | 1.32 | 1.29 |
| 21.2° | 1.11 | 1.24 | 1.17 | 1.25 | 1.26 |
| 24.6° | 1.06 | 1.23 | 1.09 | 1.16 | 1.19 |
| 28.2° | 1.01 | 1.22 | 0.99 | 1.05 | 1.11 |
| 31.9° | 0.94 | 0.94 | 0.88 | 0.90 | 1.05 |
| 35.7° | 0.87 | 0.87 | 0.77 | 0.78 | 0.96 |
| 44.0° | 0.70 | 0.70 | 0.55 | 0.55 | 0.54 |
| 59.4° | 0.42 | 0.42 | 0.26 | 0.26 | 0.41 |

RMS: 0.129 → 0.079 without the cap, 0.160 → 0.103 with it (0.080 and
0.102 in the first form). `E` at 1.6° over 17.8°: 1.09 → 0.80 without
the cap (90.4 against 113.3 W m⁻²), 0.88 with it; ICOADS 0.77. The
ocean's heat converges poleward of 12.8°, most near the Hadley edge,
which lifts the 24.6° and 28.2° bands past ICOADS without the cap.
`A` stays at or above 0 in every band and step. Study 51 printed the
baseline RMS as 0.128 with its own script on the same column; the
0.001 is not traced.

## 6. Decision (user, 2026-12-04)

Held's Eq. 12 on the annual mean total `F`, `γ` from the engine, `β`
the open (ice-free) sea share, 0 without a sea; `F_O = 0` at an
ice-covered edge (Rose & Marshall 2009); `F_O` removed from `A` only
(`A = share·absorbed − ∇·F_O`), `P − E` and the band temperatures
unchanged (`P − E` a departure from Held, § 8). Departure: Held's `β` is the
fraction of the surface stress felt by the ocean (0.7), here taken as
an area share.

The runs at `β` 0.3 and 0.1 (§ 4) are sensitivity runs: `β` 0.3 fits
Earth's shape better (RMS 0.069 against 0.080) but has no source, so
it was not taken; `β` is the open-sea share by decision.

## 7. The refit of `AVAILABLE_SHARE`

Same procedure as the existing calibration (study 44, study 51 § 6):
bisection on the global annual `L⟨E⟩` = 80 W m⁻² with the engine's
clamp (`E ≥ −(P − E)`), `L` at each band's temperature.

| Case | Fit | Rounded | `L⟨E⟩` at the rounded share |
| --- | --- | --- | --- |
| No ocean, no cap (the engine) | 0.499946 | 0.500 | 80.009 |
| No ocean, cap (#937) | 0.553975 | 0.554 | 80.002 |
| Ocean, no cap (this study) | 0.501507 | 0.5015 | 79.999 |
| Ocean, cap | 0.578693 | 0.579 | 80.024 |

With the ocean and no cap, three decimals miss the test's 0.05 W m⁻²
(0.501: 79.919; 0.502: 80.079), so the share is kept to four, 0.5015.
No band-step is clamped in any case. #937 lands after this study and
refits again (0.579 with both). Correction (2026-12-04): the cap rows took
a relative humidity of 0.8; with study 51's decided 0.801 the fit with
both is 0.580694, **0.581** (80.023 W m⁻²; study 51 § 6.2).

## 8. Departures

- **No gyres or deep overturning.** Nothing past the Hadley edge, where
  the observed ocean carries 22 % of the total at 35° N.
- **An annual mean.** `F_O` is the same in every step; Held's argument
  is about the annual mean and he warns the seasonal partition differs.
- **`β` as an area share** (§ 6).
- **Held's own caveat:** "a framework … rather than … a convincing
  theory" (p. 947), with its loopholes: land stresses, the geostrophic
  part of the ocean's flow, an ocean `ΔT` smaller than the air's.
- **`P − E` unchanged.** It does not follow from Held: his shared
  mass flux `V = F/(S_A + βS_O)` scales the air's moisture transport
  with `f_A` (§ 4, last row: ITCZ `P − E` +0.54 → −1.67 mm a day).
  Kept because the engine's total `F` is low (3.50 PW at 30° against
  5.5 PW observed at 35°) and its `P − E` is what study 44 calibrated.
- **Two gross stabilities for one Hadley cell.** `f_A` takes Held's
  `S_A = (dh/dT) ΔT y²` (0 at the ITCZ, 23.9 kJ/kg at 30°), the engine's
  moisture flux its own `h_T − h` (23.4 and 50.8 kJ/kg). Measured
  (mapgen1's review): with the engine's `h_T − h` in the partition
  (`ΔT` 8.844 K fitted on the edge temperatures 0–30°), the ocean's
  share is 27/26/20/6 % at 3/10/16/26°, `F_O` peaks at 0.44 PW at 16.1°,
  it never dominates, the shape RMS is 0.101 / 0.137 (no cap / cap)
  against 0.079 / 0.103, and `E(1.6°)/E(17.8°)` is 1.00 / 1.03 against
  0.80 / 0.88 (ICOADS 0.77). Decision (user, 2026-12-04): keep Held's
  form; the engine's large equatorial stability goes to #947.
  Probe: `research/oht/calc/probe943_stability.*`.
- **The ocean's heat is not fed back** into the sea's column or its
  temperatures; only `A` moves.
- **`A` can go negative** on a planet whose ocean divergence exceeds
  `share × absorbed`; not on Earth. Decision (user, 2026-12-04): `A` is
  bounded below at 0 there (no source covers it); the existing clamp
  keeps `P ≥ 0`.
- **`F` stays the dry-diffusive total**, low on Earth (3.50 PW at 30°),
  so `F_O` is low too.

## 9. Not found

- Czaja & Marshall 2006 (the ocean's and atmosphere's shares by
  latitude): text not reached.
- Trenberth & Fasullo 2017, Vallis & Farneti 2009, Lindzen & Farrell
  1977: not reached.
- A table of the observed zonal ocean heat transport by latitude
  (Trenberth & Caron give it as figures; only the 24° N sections and
  the Atlantic's 14.5° N are in the text).
- A planet-general law for the gyres' transport (Rose & Marshall's
  `m*` is tuned).

## Sources

- Enderton, D., Marshall, J. (2009). *Journal of the Atmospheric
  Sciences* 66, 1593.
  [doi:10.1175/2008JAS2680.1](https://doi.org/10.1175/2008JAS2680.1).
  p. 1593 read (open MIT copy).
- Freeman, E., et al. (2017). *International Journal of Climatology* 37,
  2211. [doi:10.1002/joc.4775](https://doi.org/10.1002/joc.4775). The
  ICOADS Release 3 data set (`esrlIcoads1ge` on NOAA's ERDDAP).
- Held, I. M. (2001). *Journal of the Atmospheric Sciences* 58, 943.
  [doi:10.1175/1520-0469(2001)058<0943:TPOTPE>2.0.CO;2](https://doi.org/10.1175/1520-0469(2001)058%3C0943:TPOTPE%3E2.0.CO;2).
  Read whole; equations reconstructed (§ 3).
- Merlis, T. M., Schneider, T., Bordoni, S., Eisenman, I. (2013a).
  *Journal of Climate* 26, 740.
  [doi:10.1175/JCLI-D-11-00716.1](https://doi.org/10.1175/JCLI-D-11-00716.1).
  The model section read.
- Merlis, T. M., Schneider, T., Bordoni, S., Eisenman, I. (2013b).
  *Journal of Climate* 26, 754.
  [doi:10.1175/JCLI-D-12-00149.1](https://doi.org/10.1175/JCLI-D-12-00149.1).
  Eqs. 2–3 read.
- Rose, B. E. J., Marshall, J. (2009). *Journal of the Atmospheric
  Sciences* 66, 2828.
  [doi:10.1175/2009JAS3039.1](https://doi.org/10.1175/2009JAS3039.1).
  pp. 2828–2836 read (open MIT copy).
- Trenberth, K. E., Caron, J. M. (2001). *Journal of Climate* 14, 3433.
  [doi:10.1175/1520-0442(2001)014<3433:EOMAAO>2.0.CO;2](https://doi.org/10.1175/1520-0442(2001)014%3C3433:EOMAAO%3E2.0.CO;2).
  Read whole.

Also opened, not used for a number: Forget & Ferreira 2019 (*Nature
Geoscience* 12, 351,
[doi:10.1038/s41561-019-0333-7](https://doi.org/10.1038/s41561-019-0333-7)),
Donohoe et al. 2024 (*Geophysical Research Letters* 51,
[doi:10.1029/2023GL106639](https://doi.org/10.1029/2023GL106639)).

## Appendix: the probe

A test added to `crates/science/src/energy_balance/moisture_tests.rs`
(`#[ignore]`, run with `cargo test -p science --lib probe_oht --
--ignored --nocapture`), then reverted. It reads the test module's
`earth_profile()`, `inputs(&profile, share)`, `transport`, `edge_x`,
`band_mean` and `Saturation`, builds each `F_O` per edge and step, and
for each one bisects the share that gives 80 W m⁻² and prints the
shape against the ICOADS column. The decided law, as probed (condensed):

```rust
// Held 2001 eq. 12: atmosphere's share; 1 past the Hadley edge.
let f_a = |y: f64, gamma: f64| if y >= 1.0 { 1.0 }
    else { 3.0 * gamma * y * y / (1.0 + y + (3.0 * gamma - 2.0) * y * y) };
// Open-sea share at an edge: the sea share where free of ice, else 0.
let open = |e: usize| match ext.edge {
    Edge::None => OCEAN,
    Edge::Cap(xs) => if edge_x(e).abs() < xs { OCEAN } else { 0.0 },
    Edge::Belt(xs) => if edge_x(e).abs() > xs { OCEAN } else { 0.0 },
    Edge::Global => 0.0,
};
for e in 0..ZONAL_EDGES {
    let beta = open(e);
    if beta <= 0.0 { continue }
    let y = edge_x(e).asin().abs() / phiw;
    let tm = mean over steps of profile.edge_mean[e][s];
    let gamma = Saturation::at(Kelvin(tm), p, air)?.energy_slope()
        / (beta * SEAWATER_HEAT_CAPACITY);
    fo[e] = (1.0 - f_a(y, gamma)) * mean over steps of profile.edge_flux[e][s];
}
// Then, per band b and step s:
// A = share * absorbed[b][s] - (fo[b + 1] - fo[b]) / (2/36)
// L E = eta(T̄) * A, raised to -(P - E) where needed (the engine's clamp).
```

The cap (#937) in the probe: `L E = min(η A, L ρ_a V [q*(T̄ + 0.76) −
0.8 q*(T̄)])`, `V` = 9.141 × 10⁻³ m s⁻¹, study 51's decided law.

## Appendix: the ICOADS wind and deficit, reproducible

ICOADS R3 1° enhanced monthly summaries (`esrlIcoads1ge`), 2005–2014,
every second latitude row (−88.5° to 89.5°), every third longitude,
one CSV per year (`v2005.csv` … `v2014.csv`) with `lflx, wspd, qsminq,
smina, rhum, cldc, upstr`. Run `python3 -I zonal_vars.py v2005.csv …
v2014.csv`; the rows used: band 18 (1.6°) `LH 116.8`, `wspd 5.89`, `dq
5.74`; band 23 (17.8°) `LH 149.8`, `wspd 7.61`, `dq 5.68`. Its `LH`
differs from study 51's column (117.5 and 152.3) by the sampling (every
latitude row there); the ratios agree (0.78 and 0.77).

### zonal_vars.py

```python
"""ICOADS R3 1-deg enhanced (ERDDAP coastwatch esrlIcoads1ge), 2005-2014, every 2nd latitude
row, every 3rd longitude. Per latitude row and calendar month: the mean of each variable over
the cells where lflx has a value (same sampling; rows with < 15 values dropped). Rows into the
energy balance's 36 bands (equal in sin lat), cos-lat weighted, per month; annual = mean of the
months the band has; JJA, DJF. LH = L rho C_E lflx (L 2.5e6, rho 1.22, C_E 1.1427e-3).
Also W*dq = wspd*qsminq (product of means) to split lflx into wind and deficit.
Run: python3 -I zonal_vars.py v2005.csv ... v2014.csv"""
import csv, math, sys
from collections import defaultdict
V = ["lflx", "wspd", "qsminq", "smina", "rhum", "cldc", "upstr"]
acc = defaultdict(lambda: [0] + [0.0] * len(V))
for p in sys.argv[1:]:
    with open(p) as f:
        r = csv.reader(f); next(r); next(r)
        for row in r:
            vals = [float(v) for v in row[3:]]
            if math.isnan(vals[0]) or any(math.isnan(v) for v in vals[1:6]):
                continue
            vals[6] = 0.0 if math.isnan(vals[6]) else vals[6]
            a = acc[(float(row[1]), int(row[0][5:7]))]; a[0] += 1
            for i, v in enumerate(vals): a[1 + i] += v
band = lambda lat: min(35, int((math.sin(math.radians(lat)) + 1) / (2 / 36)))
bm = defaultdict(lambda: [0.0] * (len(V) + 1))
for (lat, m), a in acc.items():
    if a[0] < 15: continue
    w = math.cos(math.radians(lat)); z = bm[(band(lat), m)]
    for i in range(len(V)): z[i] += w * a[1 + i] / a[0]
    z[-1] += w
K = 2.5e6 * 1.22 * 1.1427e-3 * 1e-3
print("band lat n | LH ann JJA DJF | wspd ann JJA DJF | dq g/kg ann JJA DJF | smina ann | rhum ann | cldc ann | upstr ann")
for b in range(36):
    lat = math.degrees(math.asin(-1 + (b + 0.5) * 2 / 36))
    ms = {m: [z[i] / z[-1] for i in range(len(V))] for (bb, m), z in bm.items() if bb == b}
    if not ms: continue
    def mean(i, months=None):
        xs = [ms[m][i] for m in (months or ms) if m in ms]
        return sum(xs) / len(xs) if xs else float("nan")
    J, D = (6, 7, 8), (12, 1, 2)
    print(b, f"{lat:6.1f}", len(ms), "|", *(f"{K*mean(0,s):6.1f}" for s in (None, J, D)), "|",
          *(f"{mean(1,s):5.2f}" for s in (None, J, D)), "|", *(f"{mean(2,s):5.2f}" for s in (None, J, D)), "|",
          f"{mean(3):5.2f}", "|", f"{mean(4):5.1f}", "|", f"{mean(5):4.2f}", "|", f"{mean(6):6.2f}")
```
