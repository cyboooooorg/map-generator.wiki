# Study: the present air an archetype promises (issue #1079)

Status: decided by the user on 2026-12-09: option A, with `venus-like`
taken in and `ocean-world`'s CO2 factor back to the draw. Earth's
targets corrected the same day to the model's weight (below).

## Purpose

The design says an asked archetype describes the body today, and that the
engine searches backwards for the birth inventories that give that
present state. Today an archetype sets fixed factors on the volatile
formation rules instead (#695 part 2): `earth-like` 1 on CO2, N2 and NH3,
`mars-like` 0.4 on CO2 and 0.3 on N2 (legacy's calibration), and
`ocean-world` 1 on CO2. The user decided on 2026-12-09 that an
`earth-like` is roughly today's Earth, give or take what life changes, and
a `mars-like` roughly today's Mars. This study measures how far the
factors leave each archetype from that body, whether the present air can
be reached by moving a birth inventory, and what the targets are.

## Method

- Main 790eddeb, system engine 54, release CLI, seeds 1-16, one asked
  planet per system; the present air is the last keyframe's
  `surface.atmosphere` (`surface_pressure` and `partial`).
- Response to the factors: a scratch build reads the asked factors from
  environment variables (not committed); `mars-like` seeds 1, 3 and 8
  with both factors scaled by 0.03 to 10, and `earth-like` seeds 1, 2 and
  13 with the N2 factor from 0.5 to 2 and the CO2 factor from 0.1 to 30.
- The model's surface pressure is the weight of the column over a
  smooth sphere, `p = Σ w` (`docs/science/planet-atmospheres.md`,
  "pressures are weights"), and its partial pressures are shares by
  mass, not by volume.

## Results

### The present air today

| Archetype | Median | Range, seeds 1-16 | Body |
| --- | --- | --- | --- |
| `mars-like` | 7.7 mbar | 4.1 to 29 mbar | 6.36 mbar |
| `earth-like`, N2 | 0.7458 bar | 0.7458 bar on every seed | 0.746 bar (below) |
| `earth-like`, CO2 | 0.012 bar | 0.0009 to 0.040 bar | 0.00063 bar (below) |
| `earth-like`, total | 0.79 bar | 0.78 to 1.00 bar (1.00 with life's O2) | 0.987 bar dry |
| `venus-like` (no factor) | 59 bar | 28 to 188 bar | 92 bar |
| `ocean-world` | 0.20 bar | 0.12 to 0.38 bar | none observed |

### Response to the birth factors

- `mars-like`: the present pressure is proportional to the common factor
  over the whole range, a factor of 300 (seed 1: CO2 = 0.00945 × k bar,
  the total 0.00961 × k bar, within 1 %, for a factor k). The spread
  between seeds, a factor of 7, comes from each seed's planet, not from
  the factors.
- `earth-like`, N2: the present N2 is proportional to its factor,
  0.7458 × k bar on all three seeds.
- `earth-like`, CO2: the factor has no effect from 0.1 to 30 (the present
  CO2 moves by less than 1e-7 bar): the climate's carbon cycle sets the
  present CO2 whatever the birth inventory.
- `venus-like` (no factor today, its scatter drawn): with its CO2 and
  N2 factors set to 1 instead of drawn, seeds 5, 11 and 12 give 89.9,
  91.8 and 108.5 bar; the present CO2 is proportional to the CO2 factor
  (0.3 to 3) and the N2 to the N2 factor. The drawn scatter, not the
  planet, makes most of its 28-188 bar spread.
- `ocean-world`: its CO2 factor is not monotonic. On seed 1 the present
  CO2 is 0.071 bar at 0.1, 0.340 bar at 1 and the same at 10; on seed 9
  it is 0.091 bar at 0.1 and 0.054 bar at 1 and at 10. Above about 1 the
  climate sets the CO2, below it the inventory does, and the factor 1
  sits on that edge.
- The air before the climate is not the present one: `earth-like` seed 1
  keeps 0.484 bar of N2 at the shoreline (`planet.air.kept.n2`) and has
  0.746 bar after the climate (`planet.climate.air.n2`); `mars-like`
  keeps the same CO2 at both stages. A search on the air before the
  climate would miss Earth's target.

## The targets

- **Earth.** Dry air by volume, N2 78.08 %, O2 20.95 %, Ar 9340 ppm, CO2
  420 ppm (NASA Earth Fact Sheet); dry air's mass is 5.1352e18 kg
  (Trenberth & Smith 2005). The model weighs a gas as `m g / (4 π R²)`
  on a smooth sphere, so dry air weighs 0.987 bar (9.80665 m/s², 6371
  km). By mass, N2 is 75.51 % of dry air (molar masses 28.0134, 31.9988,
  39.948 and 44.0095 g/mol), so N2 weighs 0.746 bar, study 23's target,
  which `NITROGEN_RECYCLED_UNDER_PLATES` is fitted on. Today's 420 ppm
  of CO2 weighs 0.630 mbar.
- *Corrected 2026-12-09, before the code merged:* this study first took
  Trenberth & Smith's global mean surface pressure, 985.50 hPa (983.05
  hPa dry), which gives 0.742 bar and 0.627 mbar. That pressure is lower
  than the weight because the relief lifts the real surface; the model
  has no relief under its air, and the repository already used 0.746
  bar. The two differ by 0.5 %; no outcome changes.
- **Mars.** 6.36 mbar at the mean radius, 4.0 to 8.7 mbar with the
  seasons; by volume CO2 95.1 %, N2 2.59 %, Ar 1.94 % (NASA Mars Fact
  Sheet). By mass N2 is 1.67 % of the air; `mars-like` seed 1 has 1.5 %.
- **Venus.** 92 bar; by volume CO2 96.5 %, N2 3.5 % (NASA Venus Fact
  Sheet). By mass N2 is 2.3 % of the air, 2.1 bar; `venus-like` seeds 5
  and 11 have 2.0 % and 2.6 %.

## Reading

- The backward search of the design reduces here to one proportional
  step: run the chain with the starting factor, scale the factor by
  target over result, run again. The response is proportional, so the
  second run lands within 1 %; a third run, through the secant of the
  last two in log-log, covers a response that is not.
- `earth-like`'s N2 already lies 0.03 % from Earth's 0.746 bar: the
  search leaves its factor at 1. Its total pressure lacks O2 when
  the drawn life makes none; that is life's part (#527), outside the
  search.
- `earth-like`'s CO2 cannot be reached by a birth inventory: it is 1.4
  to 64 times Earth's weight today on seeds 1-16. Following the
  design, the search records it as an unreachable target with its cause
  (the carbon cycle), not as a silent miss. Why the carbon cycle settles
  that high is a separate question.
- `mars-like`'s spread, 4.1 to 29 mbar, closes to the target on every
  seed. Measured after the code (#1079, seeds 1-16): `mars-like` 6.35
  to 6.39 mbar, `venus-like` 91.7 to 92.8 bar, every target reached.
- Cost: the search runs again only when the first run misses the
  tolerance. `earth-like`'s N2 is within 1 % from the start, so it costs
  no extra run today; `mars-like` and `venus-like` need one more chain on
  every placement try of the asked planet that misses, not only the kept
  one, since each try is classified through the chain (up to 20 tries a
  slot; corrected 2026-12-09 after review). Measured by `test:heavy`
  over seeds 1-16: the system step of `mars-like` takes 26.5 s of CPU
  instead of 16.8 s (1.05 s a seed before), that of `venus-like` 16.0 s
  instead of 11.8 s; with the world, 1.05 and 1.10 of their time,
  inside the generation-time gate's margin. The runs of one search are
  sequential, each factor follows from the last result; running them in
  parallel would not lower the CPU time that the gate measures.

## Options

- **A. A secant search on the full chain.** Targets: `earth-like` N2
  0.746 bar, CO2 recorded as unreachable; `mars-like` total 6.36 mbar by
  one factor common to CO2 and N2 (their ratio kept). Tolerance 1 % (the
  target defines the archetype; the seasons' range does not apply to an
  annual mean). At most three runs; a miss is an outcome with its cause.
  The fixed factors become the starting point.
- **B. Refit the fixed factors once (a calibration).** No extra run, but
  the factors drift whenever a law upstream changes, which is what #1079
  was filed against, and `mars-like`'s 7-fold spread stays.
- **C. Search on the air before the climate.** No extra climate run, but
  it misses Earth's N2 by the climate's factor of 1.5 (above).

`venus-like` was left out of #1079 as filed (92 bar, today 28 to
188 bar); the user decided on 2026-12-09 to take it in: total 92 bar by
one factor common to CO2 and N2, as `mars-like`, starting at 1 (the
rule). `ocean-world` has no body to aim at and its CO2 factor sits on
the edge between the inventory and the climate (above): the user decided
on 2026-12-09 to drop the factor, so its CO2 scatter is drawn again.
`earth-like`'s CO2 departure is #1168.

## Decision

- Option A for `earth-like` (N2 0.746 bar), `mars-like` (6.36 mbar) and
  `venus-like` (92 bar); `earth-like`'s CO2 recorded as unreachable, its
  cause the carbon cycle (#1168).
- `earth-like`'s CO2 factor goes back to the draw (it has no effect on
  the present air); its NH3 factor stays at 1 (#695 part 2).
- `ocean-world`: no target, its CO2 factor removed.

## Sources

- NASA NSSDCA, *Earth Fact Sheet*, last updated 2024-11-15, read
  2026-12-09.
- NASA NSSDCA, *Mars Fact Sheet*, last updated 2025-05-19, read
  2026-12-09.
- NASA NSSDCA, *Venus Fact Sheet*, last updated 2024-01-11, read
  2026-12-09.
- Trenberth, K. E. & Smith, L. (2005). The mass of the atmosphere: a
  constraint on global analyses. *Journal of Climate* 18, 864-875.
  doi:10.1175/JCLI-3299.1.
