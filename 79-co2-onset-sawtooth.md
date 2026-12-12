# 79. The outgoing radiation's sawtooth at CO₂'s condensation onset

Issue #999: the climate column's outgoing longwave radiation (OLR) is not
monotonic in the surface temperature where a thick CO₂ air condenses
aloft. It carries a sawtooth whose period is one level step of the
pressure grid, so the balance can have several roots. This study
measures the sawtooth, finds its cause, compares three fixes and records
the one #999 adopts (track T11, #757).

Measured on main 5f7e519c, with throw-away probe code in a worktree; no
file of the repository changed. Everything here is numerical: the
reference is the same column on a finer grid, not external data.

## 1. The case

`frozen_at(methane_earth_at(1.31365 AU, 3300 K), 19.75 bar)` from
`crates/system/src/climate/heavy_tests.rs`, the methane Earth of the
heavy tests, with its albedo and emissivity held:

| Quantity | Value |
| --- | --- |
| Air (`Weights`, as the climate holds them) | 0.746 N₂, 19.75 CO₂, 2.11 CH₄, 0.0007 H₂O |
| Air as partial pressures (`Weights::partial_pressures`) | 0.992 bar N₂, 16.715 bar CO₂, 4.899 bar CH₄, 0.0007 bar H₂O; 22.606 bar in all |
| Albedo, emissivity | 0.2556, 1 |
| Light, skin temperature | 146.78 W/m², 189.67 K |
| Clouds | none (full-sky OLR equals clear-sky) |

Below about 248 K the surface sits on CO₂'s saturation curve. Above it
CO₂ first saturates a little above the surface (layers 0 to 2), and the
OLR lies on a plateau rising about 0.013 W/m² per K at its foot (an
earlier version of this page said 0.05; measured in study 81): the
plateau of a thick condensing CO₂ air (Kasting 1991).

## 2. The sawtooth against the grid

OLR from 246 to 254 K by 0.05 K, at four grids
(`LEVELS_PER_DECADE`, `crates/science/src/radiation/column.rs`):

| Levels per decade | Peak to corner (W/m²) | Falling steps (of 160) | Most departure from 160 levels (W/m²) | Most departure of T one decade up (K) |
| --- | --- | --- | --- | --- |
| 20 (main) | 0.0130 | 28 | 0.0537 | 0.027 |
| 40 | 0.0006 | 13 | 0.0112 | 0.0068 |
| 80 | monotonic | 0 | 0.0027 | 0.0017 |
| 160 | reference | 0 | 0 | 0 |

The corners sit exactly where the onset crosses a level: at 20 levels
the only minimum is at 251.30 K, where the onset passes from layer 0
(fraction f = 0.985 of the step) to layer 1 (f = 0.0003); at 40 levels
the minima at 249.6, 251.3 and 253.0 K are the three crossings. The
peaks sit near f = 0.67 at 20 levels and f = 0.85 at 40.

## 3. The cause

**Not the layer that holds the onset.** A level inserted exactly at the
onset, with the temperature kinked or taken as a chord and the CO₂
interpolated or not, gives an OLR bit-identical to main at 20, 40 and 80
levels: the onset lies in layers 0 to 2, under opaque layers the
radiation that reaches space no longer sees.

**The onset's place.** The step in which CO₂ first saturates is split
where it does, the excess `ln(p_CO₂ / p_sat)` taken linear across the
step (`with_column`). Along the dry adiabat the excess is curved, so the
linear fraction misses the onset by up to about 0.01 of a step. The miss
vanishes at both ends of the step, so it repeats once per step. An onset
placed too early switches the air too soon to CO₂'s shallower
pseudo-adiabat, and every level above is up to 0.026 K too warm:

| T_s (K) | f linear | f exact | T one decade up: main / exact / 160 levels (K) | OLR − 160 levels: main / exact (W/m²) |
| --- | --- | --- | --- | --- |
| 248.00 | 0.0187 | 0.0193 | 200.3480 / 200.3461 / 200.3447 | +0.0225 / +0.0201 |
| 249.50 | 0.4587 | 0.4650 | 200.3874 / 200.3624 / 200.3611 | +0.0520 / +0.0199 |
| 251.25 | 0.9852 | 0.9774 | 200.3829 / 200.3812 / 200.3799 | +0.0222 / +0.0200 |
| 253.00 | 0.4830 | 0.4935 | 200.4258 / 200.4000 / 200.3984 | +0.0537 / +0.0204 |

"Exact" is the fraction found by bisection on the step's own dry path.
With it, what is left against 160 levels is a constant +0.020 W/m², with
no oscillation. Splitting the onset step into 16 sub-steps gives the
same: the midpoint step's own error is negligible.

## 4. Three fixes

Against 160 levels, over the same scan; cost per OLR call in release,
without cache, median of 7 runs of 41 calls, two runs:

| Fix | Monotonic | Peak to corner (W/m²) | Most departure (W/m²) | ms per call |
| --- | --- | --- | --- | --- |
| main, 20 levels | no | 0.0130 | 0.0537 | 0.99 / 0.92 |
| (a) a level inserted at the onset | no (main's) | 0.0130 | 0.0537 | 0.94 / 0.92 |
| (b) 40 levels where CO₂ saturates | no | 0.0006 | 0.0112 | 1.62 / 1.56 |
| (b) 80 levels where CO₂ saturates | yes | 0 | 0.0027 | 2.88 / 2.87 |
| (c) exact onset, 20 levels | yes | 0 | 0.0207 | 0.92 / 0.94 |
| (c) exact onset, 40 levels | yes | 0 | 0.0045 | not timed |

A clean (a) would also have to give the column per-layer spans
(`Column::span`, the cloud's placement, `column_sweep.rs`), for no gain
here.

## 5. Water's and N₂'s onsets

Their steps are split by the same linear rule.

| Case | Onset | Crosses a level in the scan | Monotonic at 20 levels | OLR 20 − 160 levels (W/m²) |
| --- | --- | --- | --- | --- |
| Earth-like, 280-300 K (0.78 bar N₂, 0.21 O₂, 400 ppm CO₂, water) | water, layer 0, f 0.47 to 0.55 | no | yes | 0.26-0.55 full sky, 0.11-0.24 clear; the wiggles are not tied to the onset |
| Titan's reference air, 88-100 K (1.42 bar N₂, 0.044 CH₄) | N₂, layer 4 to 10 | yes, one level per about 2 K | yes | 0.0016-0.0061 |

On Titan the departure dips exactly where N₂'s onset crosses a level
(88.55 and 90.40 K): N₂'s split saws too, by about 0.0045 W/m² of a
1.6-2.3 W/m² OLR, too little to break monotonicity. Water's onset was
not measured where it crosses a level.

Measured again on #999's branch, for its tests (main's code, scan by
0.05 K):

- Titan's surface air of the radiation tests (`TITAN_SURFACE_AIR`,
  1.467 bar with 5.65 % methane), not the system's reference Titan
  above: N₂'s onset crosses a level near 88.5 K (the rise per step jumps
  from 0.00094 to 0.00229 W/m² between 88.45 and 88.55 K) and near
  90.35 K (0.00132 to 0.00282 between 90.30 and 90.40 K).
- Water's onset on Earth-like airs (`EARTH_AIR`, water held at 0.002 bar
  over 262-276 K and at 0.005 bar over 276-290 K, clear and saturated
  profiles): main and the exact onset give nearly the same largest
  change of the rise (0.0202 and 0.0202, 0.063 and 0.065, 0.0155 and
  0.0102, 0.067 and 0.071 W/m² per step), and the OLR never falls. The
  water onset's error is lost under the column's own variation; no test
  bounds it.

## 6. The balance

Sign changes of the balance's excess over 240-260 K by 0.01 K, albedo
and emissivity held; absorbed light 77.624 W/m² at 19.70 bar and 77.631
at 19.75 bar (251 K):

| Variant | Roots at 19.70 bar | Roots at 19.75 bar |
| --- | --- | --- |
| main, 20 levels | 251.642 | 251.611 |
| (c) exact onset, 20 levels | 252.699 | 252.410 |
| (b) 40 levels where CO₂ saturates | 253.451 | 253.351 |
| (b) 80 levels where CO₂ saturates | 254.025 | 253.864 |
| main, 160 levels | 254.164 | 253.924 |

On main 5f7e519c the absorbed light sits just above the sawtooth's peak
at 19.75 bar (77.6296 W/m²), so the three roots #999 found on #955's
branch do not show here; they come back wherever the absorbed light
crosses the teeth. The plateau is so flat that the constant 0.02 W/m²
left by (c) still puts the root about 1.5 K under 160 levels' (main:
about 2.5 K).

## 7. Decision

The user's, 2026-12-12:

- #999 finds each onset's fraction exactly, by bisection on the step's
  own path, for water, CO₂ and N₂ through one shared function: the
  sawtooth goes, the cost does not move, and no number is added (the
  bisection runs to the resolution of an `f64`).
- The grid's convergence on condensing-CO₂ plateaus (the 0.02 W/m² and
  1.5 K left) is its own issue, #1299: a finer grid there would be a
  declared calibration.

## Sources

- Kasting, J. F. (1991). CO₂ condensation and the climate of early Mars.
  *Icarus*, 94(1), 1–13. doi:10.1016/0019-1035(91)90137-I.
- The column: `crates/science/src/radiation/column.rs` (`with_column`,
  `LEVELS_PER_DECADE`), and `docs/science/radiative-transfer.md`,
  numerical choices.
