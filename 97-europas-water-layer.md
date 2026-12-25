# Study: the water layer of an asked Europa (issue #1462)

Status: decided 2026-12-24, option A of section 5, and the drawn moons left
to #1482 (the user).
Study on main d729bedf (system engine 106), read-only: measured with a
temporary probe, never committed. "Read" means the passage was opened;
"quoted" names the paper that quotes it. "Derived" numbers were computed here.

## 1. The question

An asked `europa-like` moon in its system has layers of iron and rock only:
no ice shell, no ocean. `how-many-moons.md` said that an asked moon's ice
share is its archetype's "whatever its host's ice line". What should the
model do, which other archetypes move, and what of a drawn moon just inside
the line?

## 2. The cause

- A Jupiter-like host's disc has its ice line at 10.5 to 12.8 planet radii
  (seeds 1 to 8); the asked Europa orbits at 9.1 to 9.8.
- Inside the line, an asked water share recorded the migration flag as an
  input `false`, the rule of an asked planet (Earth, Mars), whose water is
  bound in its mantle. `Drawn::is_water_world` was then false.
- The unit tests put an icy moon's line at 0 au, so their Europa had a shell.

## 3. What the sources give

| Quantity | Value | Source, reach |
| --- | --- | --- |
| Ice in Europa | 6 to 9 % | Kuskov & Kronrod 2005, quoted by Shibaike et al. 2019 § 1 and Shibaike & Alibert 2025 § 4.3.2 (read) |
| same | about 8 % | Schubert et al. 2004, quoted by Schneeberger et al. 2026 (read) |
| Moment of inertia | 0.346 ± 0.005 | Anderson et al. 1998, quoted by Kimura 2024 § 1 (read) |
| same, revised | 0.3547 ± 0.0024, a thinner hydrosphere | cited by Kimura 2024 § 1 (read) |
| Hydrosphere | 120 to 170 km | Kimura 2024 (read) |

The archetype's 6 to 10 % agrees. Its own source, Anderson et al. 1998, was
not reopened.

**The origin of this water is not settled.**

- Pebbles of 1 cm to 1 m lose their ice gradually as they drift in, over a
  zone about 3 Jupiter radii wide inside a fixed snowline (Ronnet et al.
  2017 § 3, Fig. 6, read). Europa could have had any share from 0 to 50 %
  there (§ 4.1), and the zones do not match the moons' present orbits.
- The snowline moves inward at the end of the growth, and a rocky Europa
  gathers a little ice (Shibaike et al. 2019, read).
- Hydrated silicates, up to about 13 % of water (Mousis et al. 2023;
  Bezacier et al. 2010), escape from a water atmosphere (Bierson & Nimmo
  2020), or a cold trap near 10 Jupiter radii (Schneeberger et al. 2026,
  read; the others quoted there).

No source gives a law of the share against the distance: an archetype can
only impose the observed one.

## 4. What the rule changes

Probe: the 7 moon archetypes alone and Io, Europa and Ganymede together,
seeds 1 to 8, with and without the rule. **Only `europa-like` moves**, on its
16 cases. Io has no ice; the others are beyond the line, Enceladus by 3 %
only on seed 7 (3.90 radii against 3.79).

| Europa asked alone, seeds 1 to 8 | Before | With the rule |
| --- | --- | --- |
| Layers | iron, rock | iron, rock, water, ice |
| Mean density, on average | 3.83 g/cm³ (3.34 to 4.21) | 3.10 g/cm³ (2.72 to 3.26) |
| Radiogenic flux, on average | 10.0 mW/m² | 8.0 mW/m² (study 94: 7.6 to 7.8) |
| Tide, seeds 2 to 8 | 0.6 to 2.0 TW | 0.9 to 2.6 TW (a larger radius) |
| Ice shell | none | 1.7 to 17.6 km |
| Ocean | none | 103 to 181 km |

Seed 1 has 12.9 TW in both, its 2:1 pair's heat, hence its 1.7 km. With Io
and Ganymede it has 1.10 TW and 14.9 km.

**For #1394**: in the systems, 11 of 16 shells are within 10 to 20 km and the
5 others are thinner. The 22 km of that issue is the unit fixture's
(18.6 km since #1354: study 98).

## 5. The options

- **A, chosen.** Inside the line, an asked moon with a pinned share above 0
  gets its migration flag as an input `true`, the mechanism of `ocean-world`.
  The trace keeps the host's real ice line. For a moon the flag means that
  its ice comes from beyond the line. Asked planets do not change.
- **B, rejected.** An ice line at 0 au, as for a capture: the same bodies,
  but the trace would say that Europa formed beyond the line.

## 6. Drawn moons just inside the line

14 of the 285 moons drawn round giants (free seeds 1 to 32, and three giant
archetypes over seeds 1 to 8) lie within 3 giant radii inside the line, 12 of
them distinct. They stay rocky, with 1e-5 to 1e-2 of water in their mantle.
A transition zone would need a width and a profile that no source gives
round giants in general: declared calibrations, left to #1482.

## Not reached

- Anderson et al. 1998, Schubert et al. 2004, Kuskov & Kronrod 2005, Bierson
  & Nimmo 2020 and Mousis et al. 2023: quoted.
- The effect on the maps of an asked Europa: the world oracle holds none.

## Sources

- Ronnet, T., Mousis, O. & Vernazza, P. 2017, *ApJ* 845, 92,
  arXiv:1707.05496 (§§ 3 and 4.1 read).
- Shibaike, Y. et al. 2019, *ApJ* 885, 79, arXiv:1909.00285 (parts read).
- Shibaike, Y. & Alibert, Y. 2025, arXiv:2508.05932 (§ 4.3.2 read).
- Schneeberger, A., Bennacer, Y. & Mousis, O. 2026, arXiv:2612.14767 (the
  discussion read).
- Kimura, J. 2024, arXiv:2403.01336 (§§ 1 and 2 read).
- Wiki study 94.
