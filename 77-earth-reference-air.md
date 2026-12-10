# Study: Earth's reference air for the engines (#1229)

mapgen1, 2026-12-10, for issue #1229; decided by the user the same day.

## Purpose

The engines read Earth's dry air as legacy's rounding,
`balance::EARTH_DRY_AIR`: 0.78 bar of N₂, 0.21 of O₂, 4e-4 of CO₂, no
argon (0.9904 bar, 28.865 g/mol). It is re-exported as
`energy_balance::diffusion::EARTH_AIR`. Two laws of the engines read
it, and two calibrations were fitted on it:

- the moist plateau's reference, `EARTH_MOIST_PLATEAU` and
  `earth_moist_plateau_under` (`balance.rs`), which the system engine
  reads for every runaway that keeps water (`system/src/climate/body.rs:724`,
  `:738`);
- the reference of the diffusion ratio, `D = D_E (p/p_E)(c_p/c_pE)(m/m_E)⁻²(Ω/Ω_E)⁻²`
  (`diffusion.rs`; study 42 § 4), read for every body
  (`body.rs:466`);
- the air of two calibrations' fits (found by this study, not named in
  #1229): `AVAILABLE_SHARE` (study 44, 51 § 6.2), read by the system
  engine (`system/src/planet/chain.rs:552`), and `LEE_FACTOR` (study 44,
  the Olympics fit), read by the world engine
  (`world/src/climate/rain.rs:109`).

The issue asks which sourced air replaces it, and whether the moisture
tests follow.

## 1. The candidate airs

**CIPM-2007** (Picard, Davis, Gläser & Fujii 2008, *Metrologia* 45,
149, doi:10.1088/0026-1394/45/2/004, Table 1, read in full in the NIST
copy <https://www.nist.gov/sites/default/files/documents/calibrations/CIPM-2007.pdf>):

| Constituent | M (g/mol) | x |
| --- | --- | --- |
| N₂ | 28.0134 | 0.780 848 |
| O₂ | 31.9988 | 0.209 390 |
| Ar | 39.948 | 0.009 332 |
| CO₂ | 44.01 | 0.000 40 |
| Ne, He, CH₄, Kr, H₂, N₂O, CO, Xe | | 27.1 × 10⁻⁶ together |

- Argon: "x_Ar = 9.332(3) mmol mol⁻¹", the KRISS determination
  confirmed by the LNE, replacing CIPM-81/91's 9.17 (p. 150).
- CO₂: "the average mole fraction of carbon dioxide in laboratory air,
  x_CO2, has a default value of 0.000 40"; O₂ follows from
  `x_O2 + x_CO2 = 0.209 79` (eq. 2).
- N₂ is "the remainder when the mole fractions of all other components
  of dry air have been subtracted from 1"; the table sums to
  `1 − 2.9 × 10⁻⁶`. `M_a = 28.965 46 g/mol`.
- `science::life` already holds its N₂ and O₂ (`CIPM_N2_SHARE`,
  `CIPM_O2_SHARE`), from which `O2_PER_N2` gives every oxygenated air
  its O₂. Its argon was cited "abstract only" in
  `docs/science/planet-atmospheres.md` until now.

**NASA Earth fact sheet**: 78.08 % N₂, 20.95 % O₂, 9340 ppm Ar
(`radiation::test_points::EARTH_DRY_AIR_BY_VOLUME`, the tests' measured
air), with 420 ppm of CO₂ taken from `radiative-transfer.md`, not from
the sheet. Rounded to four digits, it sums to 1.000 06.

**Recommendation: CIPM.** It is a reference composition published as
one, complete, with each share sourced and a closure rule; the engine
already carries its N₂/O₂ ratio into every oxygenated air (the reference
Earth drawn alive reads back as 78.085 % N₂, 20.939 % O₂ by volume,
`planet-atmospheres.md`, "The climate solved again"). Its CO₂ share,
400 ppm, is legacy's 4e-4 (as a pressure it follows the total chosen in
§ 2). The fact sheet stays the tests' measured air (#726).

The eight minor gases (27 ppm) are left out: the column carries none of
them but CH₄, and the plateau's air is Earth's N₂, O₂ and CO₂
(`EARTH_PLATEAU_OZONE`'s doc). Not renormalised: the four shares are
taken as published, 3 × 10⁻⁵ short of 1.

## 2. The pressure

The shares need a total. Three choices, measured:

| Air | Dry total (bar) | M (g/mol) | Plateau, 0 DU (W/m²) | 300 DU | `A_rg` (Sun) | Every body's `D` |
| --- | --- | --- | --- | --- | --- | --- |
| Legacy 0.78 / 0.21 (today) | 0.990 400 | 28.865 | 289.710 703 | 289.378 151 | 0.230 10 | — |
| CIPM × 1 bar | 0.999 970 | 28.966 | 289.722 197 | 289.388 787 | 0.230 07 | +0.354 % |
| **CIPM × T&S weight, 0.987 309 bar** | 0.987 279 | 28.966 | 289.716 331 | 289.383 038 | 0.230 08 | **+1.644 %** |
| CIPM × 1.014 bar | 1.013 970 | 28.966 | 289.728 675 | 289.395 135 | 0.230 05 | −1.031 % |
| Fact sheet × 1.014 bar | 1.014 061 | 28.967 | 289.722 209 | 289.388 666 | 0.230 07 | −1.033 % |
| CIPM without argon × 1 bar | 0.990 638 | 28.863 | 289.710 691 | 289.378 157 | 0.230 10 | −0.051 % |

(scratch test on main 4113fa97, `moist_plateau` from
`SIMPSON_NAKAJIMA_W_M2` on `PLATEAU_SURFACES`, `diffusion` at
298.15 K under Earth's sidereal day; the last column is `D` of any body
under the new reference over `D` under today's.)

- **The plateau barely moves** whatever the choice: +0.006 to
  +0.018 W/m² (under 7e-5 of it), the runaway albedo by ≤ 5e-5, far
  inside the 3 % that `the_plateau_ignores_co2_and_nitrogen` allows the
  dry air.
- **The diffusion moves** by the reference's pressure, heat capacity and
  molar mass: `D ∝ 1/(p_E c_pE m_E⁻²)`.

**Recommendation: the weight of Trenberth & Smith 2005's dry air,
0.987 309 bar** (5.1352e18 kg × 9.806 65 m/s² / (4π (6371 km)²),
derived; *J. Climate* 18, 864, doi:10.1175/JCLI-3299.1, abstract; with
`constants::EARTH_MEAN_RADIUS`, 6371.0088 km, 0.987 306), the
way the model weighs every air (`constants::EARTH_N2_WEIGHT`, study 23
part 5, study 74). The chain's partial pressures are column weights, so
Earth's own air in the model sums to its dry mass's weight: the
reference Earth drawn alive settles at about 0.9876 bar dry
(N₂ 0.7458, O₂ 0.2285, Ar 0.01294, CO₂ 3.83e-4 by weight,
`planet-atmospheres.md`, a tier-3 output), 0.03 % over it, and reads
back by volume as the CIPM shares (its argon 1.7 % over). Under this
reference the model's Earth gets `D_E` in pressure to 0.03 %, as study
42 § 4 intended ("Earth then gets `D_E` exactly"); under 1 bar or
1.014 bar its pressure term would be 1.2 % and 2.6 % under. 1.014 bar
is the fact sheet's surface pressure, vapour included, not the weight
of the dry column; 1 bar is legacy's per-bar convention.

## 3. What moves (measured with the recommended air)

### Calibrations, re-measured

| Constant | Today | New fit | Kept | Rule |
| --- | --- | --- | --- | --- |
| `EARTH_MOIST_PLATEAU` | 289.710 702 927 140 2 | 289.716 330 918 202 86 | to the bit | as #806 |
| `AVAILABLE_SHARE` | fit 0.578 693, kept 0.579 (80.024 W/m²) | fit 0.578 222; 0.579 gives 80.061, out of ±0.05 | **0.578** (79.983 W/m²) | three decimals when within 0.05 W/m² (`precipitation.md`) |
| `LEE_FACTOR` `k` | fit 0.570 35, kept 0.570 | fit 0.574 30 (H_m 2.0974 km, was 2.1119) | **0.574** | three decimals (study 44) |

The fit fixes `k H_m` at the Olympics (2.43 km / ln(1/0.133),
1.2045 km); the kept values give 1.2039 km against 1.2038 today, so the
Olympics' shadow does not move. Every other body's lee factor rises by
0.7 % (0.574 / 0.570), its own `H_m` unchanged: **the world engine's
output changes for the same timeline, so the world engine is raised
too (20)**; `COVERED_BY` only lets the system's bump cover the world
digest, it does not invalidate the cached worlds.

### Tier 1: six tests fail, none by a window

- `the_earth_plateau_is_the_solved_plateau`, `available_share_gives_earth_80`,
  `lee_factor_fits_the_olympics`: the three calibrations above.
- `earth_air_barely_moves` (heat capacity): Earth's dry air holds
  1004.35 and 1004.70 J kg⁻¹ K⁻¹ at 288 and 298.15 K, not 1010.58 and
  1010.93. The 0.035 % holds (0.0346 %). The page's 1010.58 and
  1010.93 (`gas-heat-capacity.md`) and `gases.rs`'s "about 1011" become
  1004.35, 1004.70 and "about 1004", study 44's `c_p ≈ 1004`.
- `airless_body` (seasonal): its vacuum zeroes N₂, O₂ and CO₂ of
  `EARTH_AIR`, and now keeps the argon. The test's vacuum takes `ar: 0`.
- `rayleigh_counts_the_column_mass`: its hand formula has no argon. It
  takes argon's 0.861 per molecule of N₂ at 550 nm (the page's
  "Orders of magnitude") and argon's molar mass.

Two tests pass but lose their meaning, and are fixed with them:

- `earths_argon_warms_its_column_little` adds 0.0127 bar of argon to
  `EARTH_DRY_AIR` "without its argon": its `without` now holds argon.
  Its `without` takes `ar: 0`.
- `thick_runaway` ("90 bar of CO₂ and 3 of N₂") now inherits Earth's
  argon; it takes `ar: 0`.

Numbers the pages derive on this air without a failing test are
re-measured: `radiative-transfer.md`, "The app's Earth column" (1.67 cm
of precipitable water), `planet-atmospheres.md`, the dry column's
argon (0.005 K), and the comment of `earth_check_table` (`L⟨E⟩` 79.945
on the engine's air).

**The moisture tests follow the air** (the issue's second question).
Study 44's script used air with argon (`M` 28.97, `c_p` ≈ 1004); on the
CIPM air the engine's η at 288 K is 0.45512 at 2 bar and 0.14283 at
10 bar, the study's own numbers to the fifth digit, where the legacy
air gave 0.45445 and 0.14250. The comments that explain that gap
(`moisture_tests.rs`, `eta_matches_siler`, `earth_check_table`) are
rewritten; no test keeps an air of its own.

### Tier 2

Only `the_reference_planets`' digests move: the last three of the
eight system digests and the world's. No other pinned value fails.
Measured before the recalibration: the digests are re-pinned after it,
on system engine 65 and world engine 20, and shown before they are
written. Tier 3 (`system/src/climate/heavy_tests.rs` reads
`EARTH_DRY_AIR` and the plateau) runs in `test:heavy`.

## 4. Plan

1. `science`: `CIPM_AR_SHARE` and `CIPM_CO2_SHARE` join
   `CIPM_N2_SHARE` and `CIPM_O2_SHARE` in `life.rs` (their only other
   reader is `life_tests.rs`), with their `Source:`;
   `EARTH_DRY_AIR_MASS`, 5.1352e18 kg (`Source:` Trenberth & Smith),
   and `EARTH_DRY_AIR_WEIGHT`, its weight on `STANDARD_GRAVITY` and
   `EARTH_MEAN_RADIUS` (`Definition:`); `EARTH_DRY_AIR` = shares ×
   weight. `diffusion::EARTH_AIR` and `test_points::EARTH_AIR` stay
   aliases; their docs, and `EARTH_DRY_AIR_BY_VOLUME`'s and
   `EARTH_MEASURED_AIR`'s ("the engines keep legacy's"), are rewritten.
2. The three calibrations re-measured on the final constants (above),
   the five tests fixed, the derived numbers re-measured.
3. `system::ENGINE_VERSION` 65 and `world::ENGINE_VERSION` 20, digests
   re-pinned (shown first).
4. Docs: `radiative-transfer.md` (plateau calibration, the app's
   Earth column),
   `precipitation.md` (share, `k`), `energy-balance-climate.md`
   (`EARTH_AIR`, the shift of `D`), `gas-heat-capacity.md` (check
   values), `planet-atmospheres.md` (argon now read, the dry
   column's argon), and their French in `fr.po`.
5. Wiki: this study; a line in study 25 ("After execution": the
   plateau 289.716 and `A_rg`, re-measured; it reads 0.2302 at 5772 K,
   the column gives 0.2301 today already), in study 42 § 4 (the
   reference air) and in study 44 (share 0.578, `k` 0.574).
6. `mise run test:heavy -- --no-fail-fast` in an agreed quiet window;
   the times should not move (same work), the oracle report pasted.

## After execution (2026-12-10, mapgen1)

Decided by the user on 2026-12-10: the CIPM-2007 air, at the weight of
Trenberth & Smith's dry air, the moisture tests following it.

- In the code the weight is `EARTH_DRY_AIR_MASS` on `STANDARD_GRAVITY`
  over `EARTH_MEAN_RADIUS` (6371.0088 km), 0.987 306 bar; the CIPM
  shares of argon and CO₂ join N₂'s and O₂'s in `science::life`.
- Re-measured on it: `EARTH_MOIST_PLATEAU` 289.716 329 722 452 5;
  `AVAILABLE_SHARE` fit 0.578 222, kept 0.578 (79.983 W/m², the limit
  in 204 band-steps); `LEE_FACTOR` fit 0.574 30, kept 0.574. The same
  values as in § 3 to the digits kept.
- Two more calibrations were checked and hold. The cloud-top albedo,
  0.325, fitted on Earth's Bond albedo over `EARTH_AIR`: Earth goes from
  0.29318 to 0.29309 under it, a fit of about 0.3248, kept 0.325.
  `AI_HALF` (0.135) and `AI_SLOPE` (4.23), fitted with Earth's `A` at
  the share 0.579: `A` falls by 0.17 % and `η` rises by under 0.15 %,
  every AI by under 0.32 %, inside half the last digit of 0.135
  (0.37 %); a common factor leaves the slope. Neither is refitted.
- The world engine is raised too (20): `LEE_FACTOR` is read by
  `world::climate::rain`.
- The η rows at 2 and 10 bar are now asserted against study 44
  (0.45512 and 0.14283), and the Earth check's `L⟨E⟩` is 80.015 W/m²,
  the study's own on its air with argon (79.945 on legacy's air).
- The engine's moist lapse rate at 1 atm moves to 5.918, 5.656, 5.309,
  4.771 and 3.739 K/km at 273 to 300 K, and its `H_m` to 2.145, 2.714,
  2.964, 3.435 and 4.823 km, nearer study 44's (which read air with
  argon). The ranges of the lee fit: Andes 0.174 (bound `k` ≤ 0.336),
  Southern Alps 0.051 (`k` ≤ 0.792).
- A runaway of Earth's air holding 300 DU: 289.391 W/m² (289.387).
  Precipitable water of Earth's shortwave column: 0.4 % less.
- `earths_argon_warms_its_column_little` gives +0.003 K on both airs;
  the page's 0.005 K was already stale.

## Out of scope

- #726: the tests' measured air without its argon (CERES clear-sky).
- #1231: 280 ppm applied to 1 bar in `balance_tests`.
- The 27 ppm of minor gases.

## Sources

1. Picard, A., Davis, R. S., Gläser, M., Fujii, K. 2008, *Metrologia*
   45, 149, doi:10.1088/0026-1394/45/2/004, Table 1 and §2 (read in
   full, NIST copy).
2. Trenberth, K. E., Smith, L. 2005, *J. Climate* 18, 864,
   doi:10.1175/JCLI-3299.1 (abstract; the dry air's mass).
3. NASA Earth Fact Sheet,
   <https://nssdc.gsfc.nasa.gov/planetary/factsheet/earthfact.html>.
4. Williams, D. M., Kasting, J. F. 1997, *Icarus* 129, 254 (eq. 9,
   through study 42 § 4).
5. Goldblatt, C., Robinson, T. D., Zahnle, K. J., Crisp, D. 2013,
   *Nature Geosci.* 6, 661 (through `EARTH_PLATEAU_OZONE`).
