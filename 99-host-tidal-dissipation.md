# Study: the two k2/Q of a giant planet (issue #1395)

Decision (the user's, 2026-12-26): option B, system engine 110.
Study on main f4a2dc7a (system engine 108), read-only: measured with a
temporary probe on `crates/regression/tests/moons_census.rs`, never
committed. "Read" means the passage was opened, "quoted" names the paper
that quotes it. "Derived" numbers were computed here.

## 1. What the sources give

| Planet, frequency | k2/Q | Source, reach |
| --- | --- | --- |
| Jupiter, one Q for all moons | (1.102 ± 0.203)e-5 | Lainey et al. 2009, quoted by Lainey 2016, table 1 (read); Park et al. 2025 agree, quoted by Lainey et al. 2025 |
| Saturn, one Q | (2.3 ± 0.7)e-4 | Lainey et al. 2012 (read) |
| Saturn, one Q | (1.59 ± 0.74)e-4 | Lainey et al. 2015, quoted by Lainey 2016, table 1 (read) |
| Saturn at Enceladus | 1.2e-4 to 5.0e-4, with 3 to 55 GW in Enceladus | Lainey et al. 2020, table 1, preprint (read; derived with their k2) |
| Saturn at Tethys | 5.5e-5 | same |
| Saturn at Rhea | (1.40 ± 0.34)e-3 | same |
| Saturn at Titan | (3.08 ± 0.55)e-3 (3 sigma), k2 0.382, Q 124 ± 22 | same, radio tracking (read) |
| Saturn at Titan | about 6e-3, Q 61 (+240/-31) | same, astrometry (read; k2/Q derived) |
| Saturn at Titan, against | Q about ten times larger | Jacobson 2022, quoted by Lainey et al. 2025 |
| Uranus | 4.4e-4 (Q 678 ± 231, k2 0.3) | Jacobson & Park 2025, quoted by Lainey et al. 2025 |
| Uranus, against | 5e-6 to 7e-6 (Q 15 000 to 20 000, k2 0.1) | Ćuk et al. 2020 (read) |
| Neptune | 1.1e-5 to 4.5e-5 | Zhang & Hamilton, quoted by Ćuk & Agrusa 2026 |
| Hot Jupiters | 4.7e-6 to 4.7e-5 (Q' = 10^(5 ± 0.5)) | Mahmud et al. 2023, quoted by Lainey et al. 2025 |
| Hot Jupiters, against | 7.5e-8 to 7.5e-7 (Q' 2e6 to 2e7) | O'Connor & Hansen 2018, same |

**It depends on the moon.** Saturn's k2/Q changes by a factor of about 50
from Tethys to Titan (Lainey et al. 2020). Fuller et al. 2016 lock each
moon at its own frequency; in a resonant chain the inner moon pushes the
others, and Jupiter's Q at Europa is then above 1e4 (sect. 4.2), a k2/Q
under 3.8e-5 (derived, k2 0.38).

## 2. The bound on the moons' masses

Seven tests of the tier-3 census: 86 distinct giants, 2 without a moon.
Moons lost to the bound, on the 90 distinct drawn chains (355 moons):

| k2/Q in `max_moon_mass` | Moons lost | Giants touched |
| --- | --- | --- |
| Jupiter's 1.102e-5 (today) | 0 | 0 |
| Saturn's 1.59e-4 or 2.3e-4 | 2 | 1 |
| Ice giants 4.4e-4, gas giants Jupiter's | 2 | 1 |
| The cap, 3e-3 | 2 | 1 |
| Locked on the innermost moon | 0 | 0 |

- The one giant is free seed 27's ice giant, 11 Earth masses at 0.20 au:
  it loses its moons above 1.9e-5. The next one needs 1.2e-2.
- Two Triton-like captures at 0.09 au are lost in every case, today
  included. No asked moon is ever lost.
- A moon of a giant close to its star is usually stopped by the reach (0.36
  of the Hill radius) before the bound counts.

**A locked value has no place there.** Barnes & O'Brien 2002 integrate a Q
"independent of the tidal forcing frequency" (sect. 3.1). Under a lock the
migration time is about the planet's age whatever the moon's mass, so no
mass bound follows. The circularity needs no solving.

## 3. The resonance heat

146 distinct drawn pairs: the inner moon is the giant's innermost in 51, and
the pair's heat leads the own tide in 23 of these. The lock's median there
is 7.6e-6; 3 of 51 are above Saturn's 2.3e-4, one is at the cap.
Jupiter's constant instead of the lock would change the heat by more than 2
in 44 pairs of 146, and would give Enceladus 1.2 to 2.1 GW: the lock stays.

11 drawn pairs belong to a chain that starts outside the innermost moon.
They take that moon's lock, where Fuller et al. would lock their own.

## 4. Seed 1's Europa

- `europa-like` is the only archetype that is a member of a Laplace chain,
  not its innermost, and has an outer partner. Asked alone, it is its host's
  innermost regular moon on 1 seed of 8, and then sets a k2/Q of 2.4e-4.
- The real Europa is pushed by Io. Under Fuller et al.'s bound the pair gives
  at most 2.1 TW, not 12.9.
- With Jupiter's constant: 0.60 TW, under its own tide, and a shell of about
  13.6 km instead of 1.7 (derived). Juno has 29 ± 10 km.
- Locking every moon at its own frequency would be worse: 11 to 15 TW on all
  eight seeds.
- `enceladus-like` and `io-like` are the innermost of their real chains: their
  lock is right.

## 5. The cap

3e-3 is Lainey et al. 2020's Im(k2) of Saturn at Titan's frequency from radio
tracking, (3.08 ± 0.55)e-3. Legacy's Q 124 and k2 0.38, "not found" until now,
are that paper's. The same paper's astrometry gives twice as much, far less
tightly: Q 61 (+240/-31), a k2/Q of about 6e-3 (derived), consistent within 2
sigma. Jacobson 2022 finds about a tenth. So 3e-3 is the best constrained value,
not a limit of structure, nor the largest value reported. No source found gives
a bound from the host's structure. It binds 2 of the 84 giants with moons.

## 6. The options

- **A.** No engine change: the docs say why the two values stay, and give the
  cap its source.
- **B, taken.** A, and an asked moon that its archetype puts inside a
  Laplace chain does not set its host's lock: in the innermost slot, its host
  keeps Jupiter's measured value. Moves `europa-like` alone. System engine
  110.
- **C, not advised.** Lock each drawn chain on its own innermost moon: sourced,
  but it moves 11 pairs of 146 on a mechanism still disputed.

## 7. Option B, measured

Asked Europas, seeds 1 to 8, before and after on the same commit: seeds 2 to 8
are identical. Seed 1:

| | Before | After |
| --- | --- | --- |
| Host's k2/Q | 2.36e-4 | 1.102e-5 |
| Pair heat | 12.9 TW | 0.60 TW |
| Own tide | 1.33 TW | 1.33 TW |
| Ice shell, mean | 1.7 km | 13.8 km |
| Ice shell, poles | 0.8 km | 7.3 km |
| Geysers | yes | no |

The same rule holds for `ganymede-like`, the other archetype inside a Laplace
chain: innermost, it no longer locks its host for the pairs farther out. No
such case came up in the census.

## Not reached

- Jacobson 2022, Jacobson & Park 2025, Park et al. 2025, Mahmud et al. 2023
  and O'Connor & Hansen 2018: quoted. Lainey et al. 2020: the submitted
  version.
- How often a Europa asked alone is innermost, beyond eight seeds.

## Sources

- Lainey, V. et al. 2025, *Space Science Reviews* 221, 93, arXiv:2603.01796.
- Lainey, V. et al. 2020, *Nature Astronomy* 4, 1053, arXiv:2006.06854.
- Lainey, V. 2016, arXiv:1604.04184.
- Lainey, V. et al. 2012, arXiv:1204.0895.
- Fuller, J., Luan, J. & Quataert, E. 2016, *MNRAS* 458, 3867,
  arXiv:1601.05804.
- Barnes, J. W. & O'Brien, D. P. 2002, *ApJ* 575, 1087,
  arXiv:astro-ph/0205035.
- Ćuk, M. et al. 2020, arXiv:2005.12887.
- Ćuk, M. & Agrusa, H. F. 2026, arXiv:2604.13200.
- Wiki studies 97 and 98.
