# 81. The column's grid on condensing-CO₂ plateaus

Issue #1299: after #999 (study 79), the climate column's outgoing
longwave radiation (OLR) is smooth across CO₂'s condensation onset, but
on the 20 levels per decade of `LEVELS_PER_DECADE`
(`crates/science/src/radiation/column.rs`) it stays a little above a
converged grid. On the plateau of a thick condensing CO₂ air (Kasting
1991) the OLR barely rises with the surface temperature, so that small
excess moves the balance's root by kelvins. This study measures it over
CO₂ pressure, gravity and host, compares grids and records the choice
(track T11, #757).

Measured on main f125af87 (#999 merged) with throw-away probe code in a
worktree; no file of the repository changed, no system or world drawn.
Everything here is numerical: the reference is the same column on 160
levels per decade, not external data.

## 1. The cases

The air of study 79's case, `frozen_at(methane_earth_at(1.31365 AU,
3300 K), 19.75 bar)` (`crates/system/src/climate/heavy_tests.rs`):
weights 0.74584 N₂, 19.75 CO₂, 2.11450 CH₄, 0.00075 H₂O, 0.01294 Ar;
only the CO₂ weight changes from case to case, water follows the surface
temperature. The albedo (0.2555) and the emissivity (1) of that solve
are held in § 3 (a), as in study 79 § 6; § 3 (b) lets them free.

| Axis | Points |
| --- | --- |
| CO₂ | 2, 5, 10, 20, 50 bar (base 19.75) |
| Surface gravity | 0.38, 1, 2.5 g (only `ClimateInputs::gravity`; same partial pressures, so the column's mass goes as 1/g) |
| Host | 3300 K (base), 4500 K, 5772 K (`methane_earth_at(1 AU, host)` moved with `fixture::moved`) |
| Corners | 2 bar at 0.38 g; 50 bar at 2.5 g; 5 bar around 5772 K |
| Control | Earth (`earth()` fixture, 288 K, no CO₂ condensation) |

Placement, a probe setting: the base keeps 1.31365 AU; every other case
is moved (flux as 1/a²) until its 160-level root sits 6 K above $T_a$,
where the onset leaves the surface (the base's root is $T_a$ + 6.09 K).

The base air at the plateau's foot (247.94 K), as the probe printed it
and as the convergence test `the_co2_plateaus_grid_is_converged`
(`crates/science/src/balance_tests.rs`) holds it:

| Input | Value |
| --- | --- |
| Partial pressures (bar) | N₂ 0.9914310903494391, CO₂ 16.711651483892766, H₂O 0.0004768718341635826, CH₄ 4.908136580947572, Ar 0.012065600470670672, NH₃, SO₂, O₂ 0 |
| Light | 146.7863 W/m² |
| Internal heat | 0.09223245316462256 W/m² |
| Surface gravity | 9.87415 m/s² |
| Albedo (held) | 0.2555 |

Since `frozen_at` now finds the onset exactly (#999), the held albedo is
0.2555, not study 79's 0.2556, and every root lies 0.10 K above study
79's; the gaps between grids are unchanged (20 against 160 levels:
−1.512 K here, −1.514 K there).

## 2. The plateau and the departure

On the base, CO₂ saturates aloft from $T_a$ = 247.94 K to $T_b$ =
368.57 K (160 levels); the onset climbs from the surface (22.6 bar) to
0.86 bar. The OLR rises from 77.55 to 97.94 W/m², but not evenly:

| T (K) | 254.0 (root) | 260 | 278 | 308 | 338 | 356.5 |
| --- | --- | --- | --- | --- | --- | --- |
| dOLR/dT, 160 levels (W/m²/K) | 0.0134 | 0.0129 | 0.0116 | 0.0219 | 0.239 | 0.604 |

Study 79's "about 0.05 W/m² per K" was wrong by about four: its own
0.02 W/m² for 1.5 K gives 0.013.

Departure of the OLR from 160 levels (W/m²), over each case's plateau,
and the slope at the 160-level root:

| Case | Plateau (K) | Slope at root | 20: max / median | 40: max / median | 80: max / median |
| --- | --- | --- | --- | --- | --- |
| base | 247.9–368.6 | 0.0134 | 0.104 / 0.023 | 0.026 / 0.006 | 0.009 / 0.001 |
| CO₂ 2 bar | 195.5–272.1 | 0.0136 | 0.084 / 0.034 | 0.022 / 0.008 | 0.005 / 0.002 |
| CO₂ 5 bar | 210.1–310.3 | 0.0089 | 0.109 / 0.026 | 0.026 / 0.007 | 0.005 / 0.001 |
| CO₂ 10 bar | 225.8–338.7 | 0.0133 | 0.113 / 0.020 | 0.027 / 0.005 | 0.006 / 0.001 |
| CO₂ 20 bar | 248.4–368.5 | 0.0135 | 0.103 / 0.021 | 0.028 / 0.006 | 0.005 / 0.001 |
| CO₂ 50 bar | 284.4–418.1 | 0.0111 | 0.100 / 0.028 | 0.024 / 0.006 | 0.005 / 0.001 |
| 0.38 g | 247.9–381.2 | 0.0122 | 0.105 / 0.015 | 0.028 / 0.004 | 0.005 / 0.001 |
| 2.5 g | 247.9–353.7 | 0.0148 | 0.110 / 0.043 | 0.031 / 0.010 | 0.009 / 0.002 |
| 4500 K | 247.9–402.9 | 0.0144 | 0.103 / 0.038 | 0.027 / 0.010 | 0.006 / 0.002 |
| 5772 K | 247.9–368.6 | 0.0134 | 0.104 / 0.023 | 0.026 / 0.006 | 0.008 / 0.001 |
| 2 bar, 0.38 g | 195.5–299.3 | 0.0091 | 0.091 / 0.023 | 0.021 / 0.006 | 0.005 / 0.001 |
| 50 bar, 2.5 g | 284.4–405.9 | 0.0130 | 0.105 / 0.042 | 0.026 / 0.009 | 0.005 / 0.002 |
| Earth (control) | none | 2.03 | 0.286 / 0.129 | 0.068 / 0.015 | 0.041 / 0.005 |

Every departure is positive: a coarser grid always sends out more. With
the albedo held the host enters only through the light, so 5772 K
repeats the base.

**Why it grows up the plateau.** The departure at 20 levels is about
0.02 W/m² at the plateau's foot and 0.08–0.11 W/m² at its top. Clouds
play no part (cloudy and clear agree to 0.001 W/m²); water adds 0.01 to
0.03 W/m² at the top only: without any water the departure still grows
(base +0.020 to +0.085 W/m²). It follows CO₂'s onset as it climbs from
the surface to 0.5–1 bar, where the radiation to space sees the
condensing levels more and more (the slope grows 30 to 70 times over the
same range). Which band carries it was not measured.

In kelvins the top costs little: at the plateau's top the 20-level
excess is worth 0.09 to 0.27 K (40 levels: 0.02 to 0.05 K), against
0.7 to 2 K at its foot.

## 3. The balance's root

### (a) Albedo and emissivity held

Sign changes of the balance's excess on a 0.01 K scan, $T^*$ ± 10 K;
each grid has exactly one root in every case.

| Case | Root, 160 (K) | 80 − 160 | 40 − 160 | 20 − 160 |
| --- | --- | --- | --- | --- |
| base | 254.028 | −0.046 | −0.218 | −1.512 |
| CO₂ 2 bar | 201.518 | −0.039 | −0.174 | −0.680 |
| CO₂ 5 bar | 216.057 | −0.075 | −0.430 | −1.684 |
| CO₂ 10 bar | 231.768 | −0.079 | −0.262 | −1.300 |
| CO₂ 20 bar | 254.379 | −0.048 | −0.234 | −1.397 |
| CO₂ 50 bar | 290.363 | −0.096 | −0.330 | −1.956 |
| 0.38 g | 253.936 | −0.075 | −0.325 | −1.156 |
| 2.5 g | 253.936 | −0.071 | −0.309 | −1.536 |
| 4500 K | 253.936 | −0.039 | −0.204 | −1.407 |
| 5772 K | 253.936 | −0.042 | −0.217 | −1.511 |
| 2 bar, 0.38 g | 201.518 | −0.045 | −0.197 | −1.113 |
| 50 bar, 2.5 g | 290.363 | −0.099 | −0.453 | −2.040 |
| 5 bar, 5772 K | 216.057 | −0.075 | −0.430 | −1.684 |
| Earth (control) | 288.057 | −0.002 | −0.006 | −0.057 |

### (b) Albedo free

`frozen_at` at the case's CO₂, the climate's grid replaced wherever the
balance's OLR is computed; every solve converged.

| Case | T at 160 (K) | 80 − 160 | 40 − 160 | 20 − 160 | Note |
| --- | --- | --- | --- | --- | --- |
| base | 254.067 | −0.048 | −0.224 | −1.551 | |
| CO₂ 2 bar | 201.541 | −0.039 | −0.174 | −0.682 | |
| CO₂ 5 bar | 216.132 | −0.075 | −0.430 | −1.685 | |
| CO₂ 10 bar | 231.713 | −0.080 | −0.263 | −1.303 | |
| CO₂ 20 bar | 254.417 | −0.053 | −0.239 | −1.433 | |
| CO₂ 50 bar | 376.264 | −0.011 | −0.059 | −0.253 | high on the plateau |
| 0.38 g | 252.400 | −0.078 | −0.314 | −1.137 | |
| 2.5 g | 254.385 | −0.076 | −0.318 | −1.564 | |
| 4500 K | 276.202 | −0.001 | −0.007 | −0.024 | not frozen over |
| 5772 K | 238.860 | −0.008 | −0.033 | −0.248 | CO₂ collapsed to 15.14 bar |
| 2 bar, 0.38 g | 201.140 | −0.045 | −0.199 | −1.107 | |
| 50 bar, 2.5 g | 363.101 | −0.011 | −0.047 | −0.249 | |
| 5 bar, 5772 K | 208.013 | −0.006 | −0.025 | −0.124 | CO₂ collapsed to 4.43 bar |

Earth, free, stays at 288.000 K on every grid (its carbon thermostat
holds it); only its albedo moves, 0.31187 at 20 levels against 0.31205
at 160.

| Grid | Within 0.5 K, held / free | Within 0.1 K, held / free | Worst, held / free (K) |
| --- | --- | --- | --- |
| 20 | 0 / 5 of 13 | 0 / 1 of 13 | 2.040 / 1.685 |
| 40 | 13 / 13 | 0 / 5 | 0.453 / 0.430 |
| 80 | 13 / 13 | 13 / 13 | 0.099 / 0.080 |

## 4. Choosing the grid

**Not per surface temperature.** A rule that takes the finer grid
whenever the column at $T_s$ saturates CO₂ switches only at the
plateau's top, where saturation is ragged: on 20 and 40 levels it flips
seven times over 8 to 20 K above $T_b$ (within about 1 K on 160). Each
flip makes the OLR jump by −0.045 to +0.104 W/m² on a slope of 0.48 to
1.13 W/m²/K. Setting the absorbed light at 2000 levels across that band,
the switched OLR is crossed up to three times, where a fixed grid is
crossed once at most: the several roots #999 removed.

**Per planet, before the solve.** Below the plateau the surface sits on
CO₂'s saturation curve, so the column saturates CO₂ at every
temperature from the bracket's lowest end (the grey body of the dry air,
`bare`) up to the plateau's top. Measured: CO₂ saturates at `bare` in
all 13 cases, and at no temperature from `bare` to `bare` + 200 K on
Earth. A grid fixed from "CO₂ saturates in the column at the bracket's
lowest end" gives one root in every case. No existing function answers
it: the flag is internal to `with_column`.

## 5. Cost

Per OLR call, release, no cache, median of 7 runs of 41 calls across the
plateau, on a quiet machine:

| Case | 20 (ms) | 40 (ms) | 80 (ms) | 160 (ms) | 40 / 20 | 80 / 20 |
| --- | --- | --- | --- | --- | --- | --- |
| base | 1.210 | 2.050 | 3.743 | 7.160 | 1.69 | 3.09 |
| CO₂ 2 bar | 0.919 | 1.469 | 2.580 | 4.455 | 1.60 | 2.81 |
| CO₂ 50 bar | 1.428 | 2.448 | 4.558 | 8.775 | 1.71 | 3.19 |
| 2.5 g | 1.156 | 1.940 | 3.565 | 6.813 | 1.68 | 3.08 |
| 50 bar, 2.5 g | 1.536 | 2.678 | 5.037 | 9.739 | 1.74 | 3.28 |
| 5772 K | 1.199 | 2.030 | 3.719 | 7.550 | 1.69 | 3.10 |

How many planets of the oracle's seeds sit on such a plateau is not
known without a draw; the generation-time gate measures the cost on
develop.

## 6. Options

| Option | Worst root left | Cost on those planets |
| --- | --- | --- |
| A80: 80 levels per decade when CO₂ saturates at the bracket's lowest end | 0.099 K | ×2.8–3.3 per OLR call |
| A40: the same at 40 levels | 0.453 K | ×1.6–1.7 |
| B: 20 levels, a documented departure | 2.04 K, always too cold | none |

On 20 levels Earth's root sits 0.057 K under 160 levels; A80 brings the
plateau to the same order, A40 leaves up to eight times that.

## 7. Decision

The user's, 2026-12-12: **A80**, with its own constant (80 levels per
decade, a declared calibration held by this study and its own
convergence test), not shared with `PLATEAU_LEVELS_PER_DECADE` (the
moist plateau's, held by another test), so that neither moves the other
silently.

The grid follows the climate's path, and is fixed before any search
over the surface temperature, the CO₂ or the albedo's passes:

- **A collapse search of CO₂** (the frozen branch, its starts and the
  thaw search, and the carbon thermostat's hand-over to a collapse):
  decided at the search's entry from the CO₂ it holds, with the test
  below, and kept through the search. Study 81's thirteen cases hold 2
  to 140 bar there and take the finer grid; Earth's icy starts hold
  about 0.1 bar, far under the CO₂ where the test switches (20 bar for
  Earth), and keep 20 levels.
- **The carbon thermostat** and the maximum greenhouse it is capped by:
  20 levels, so that Earth's outputs do not move by a bit. Its regulated
  CO₂ can condense on these planets; the temperature is held at the
  thermostat's target, and one case lands on another root (#1311).
- **A dry body, or a wet one without plates** (balanced on its starting
  air, with no search over CO₂): decided once per planet with the same
  test.

The test: the air's CO₂ saturates in the 20-level column at the
planet's grey-body temperature under a zero albedo, at emissivity 1,
from its light and internal heat. That is the hottest the balance's
lowest end reaches at emissivity 1, except for a water runaway, whose
lowest end is its steam's boiling point, and an emissivity under
1 − albedo; there the test may give another grid, never a switching one.

Earlier rules were dropped. Once per planet from the starting air
everywhere: a plates world's starting air holds its whole carbon inventory
(52 bar on Earth), which saturates, so it would have put Earth and most
plates worlds on the finer grid. On each balance's air: the collapse search would switch grid between
its steps, a jump of about 1.5 K. The finer grid on every collapse
search: it also runs every wet body's icy starts, where nothing
condenses, at three times the cost. The maximum greenhouse on 20 levels and the upper profile's
RCE grid are left to #1310. It changes the system engine's output.

## Sources

- Kasting, J. F. (1991). CO₂ condensation and the climate of early Mars.
  *Icarus*, 94(1), 1–13. doi:10.1016/0019-1035(91)90137-I.
- Study 79 (the onset's sawtooth, issue #999).
- The column: `crates/science/src/radiation/column.rs`
  (`LEVELS_PER_DECADE`, `PLATEAU_LEVELS_PER_DECADE`, `with_column`), and
  `docs/science/radiative-transfer.md`, numerical choices.
