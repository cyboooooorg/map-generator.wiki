# Study: Titan's organic nitrogen (issue #690)

Status: decided 2026-12-24, option A of section 7, documentation only (the
user).
Read-only study on main 7f01c3e6 (system engine 105). No code changed.
"Read" means the text was opened; "abstract" and "quoted" say so. "Derived"
numbers were computed here.

## 1. The question

The model makes Titan's N₂ from the NH₃ of its ice, through the share `ξ`
decomposed inside (`AMMONIA_DECOMPOSED`, 0.224 since #534; the issue quotes
the older 0.120). Miller et al. 2019 give up to half of that N₂ to organics.
Is there a sourced organic nitrogen per kilogram of ice, how is it released,
and what does `ξ` become?

## 2. What the sources give

**There is no value per kilogram of ice.** Every source puts the organics in
the refractory part, the rock.

| Quantity | Value | Source, reach |
| --- | --- | --- |
| Organics in comet dust | 45 % by mass (67P) | Bardyn et al. 2017, quoted by Miller et al. 2019 § 2 (read) |
| Organics in Titan's core | 17 to 30 % | Reynard & Sotin 2023, quoted by Miller et al. 2025 § 4.3 (read) |
| same, with L/LL rock | 20 to 28 % | Dunaeva et al. 2025 (abstract) |
| same, with CI or CM rock | 10 to 22 % | same |
| Titan and Ganymede | 15 to 20 % | Néri et al. 2020 (abstract) |
| Titan; Ganymede | up to 40 %; 25 % | Delarue et al. 2025, EPSC-DPS2025-646 (abstract, read) |
| Titan | 45 % | Delarue et al. 2026 (abstract) |
| N in Murchison's organics | 2.84 % by mass | Okumura & Mimura 2011, quoted by Miller et al. 2019 § 2 |
| Titan's organic N, accreted | 1.2e21 kg, 133 times its air | Miller et al. 2019 § 2 (read) |

**Release.** Heat in the rocky core breaks the organics down.

| Experiment on Murchison's organics | N released, per kg of organics | Source |
| --- | --- | --- |
| Dry, 250 to 800 °C | 8e-3 kg, about 30 % of the N | Okumura & Mimura 2011, quoted by Miller et al. 2019 § 3.1 |
| In water, 350 °C, 3 kbar | 0.57 mol, 8.0e-3 kg, 32 % | Miller et al. 2025, Table 9 (read) |
| In water, 350 °C, 10 kbar | 0.54 mol, 7.6e-3 kg, 31 % | same |
| In water, 500 °C, 3 kbar | 0.72 mol, 1.01e-2 kg, 41 % | same |

- In water it comes out **as ammonia**: NH₃ exceeds the upper limit on N₂ by
  "closer to a factor of 100", so "subsequent alteration to N₂ either in the
  interior or at Titan's surface is likely required" (Miller et al. 2025,
  §§ 4.3 and 5). The organic nitrogen therefore needs `ξ` too.
- The outgassing efficiency is 1 to 6 %, from ⁴⁰Ar (same, § 4.3).
- Glein 2023 puts the heat needed at about 350 °C or more.

**The half.** It is an isotopic inference, not a budget. ¹⁴N/¹⁵N is 136 in
comets' NH₃, 231 (160 to 320) in organics and 168 on Titan, and ³⁶Ar/N agrees
(Miller et al. 2019, § 4.3). Miller et al. 2025 lower it to about 40 % with
the fractionation they measured. Erkaev et al. 2020 (§ 4.2, read) say the mix
might be "dominated by the NH₃ reservoir" once escape is counted.

## 3. What it does to `ξ`

Reference Titan, from a temporary probe in a tier 1 test, never committed:
9.02e22 kg of rock, 4.41e22 kg of water, 0.1998 of the volatiles released,
0.7787 of the air kept by the shoreline. At `ξ` = 1 its ice gives 6.297 bar
of N₂; the target less the rock's N₂ is 1.4135 bar.

Organic N goes with the rock, is released as NH₃ and shares the outgassing
and `ξ`. At 8e-3 kg of N per kg of organics (derived):

| Organics in the rock | N₂ at `ξ` = 1 | `ξ` refitted | Share of the N₂ made from NH₃ |
| --- | --- | --- | --- |
| none (today) | 0 | 0.224 | 0 % |
| 17 % | 3.04 bar | 0.151 | 33 % |
| 24 % (middle of the L/LL range) | 4.30 bar | 0.133 | 41 % |
| 30 % | 5.37 bar | 0.121 | 46 % |
| 45 % | 8.06 bar | 0.098 | 56 % |

With no new fitted number, the budget lands on the 40 to 50 % the isotopes
ask for. That is a consistency check in favour of Miller et al., not a proof:
the organics' share spans a factor of 2.6.

## 4. Which bodies would change

Titan does not move: it is what `ξ` is fitted on. For the others, the N₂ of
the ammonia route, times today's (derived; section 3's yield):

| Body | 17 % | 24 % | 45 % |
| --- | --- | --- | --- |
| Ganymede-like (water 0.40 to 0.50) | 0.91 to 0.83 | 0.89 to 0.79 | 0.85 to 0.71 |
| Callisto-like (0.45 to 0.55) | 0.87 to 0.80 | 0.84 to 0.76 | 0.77 to 0.66 |
| Triton-like (0.25 to 0.35), its NH₃ route only | 1.15 to 0.97 | 1.19 to 0.96 | 1.26 to 0.95 |
| Cold icy body given no organics | 0.67 | 0.59 | 0.44 |

- The Europa-like would outgas 2 to 5 times more, but the 0.120 to 0.224
  refit did not move its air (#534).
- Earth, Venus and Mars do not move if organics are kept to giants' moons.
- **Io must be excluded.** It has no ice and its heat pipes release 95 %: 24 %
  of organics would give it about 9 bar of N₂ before the shoreline. A rule
  would need both the chondritic mark (#1354) and a water layer.

**If organics went with the ice instead, nothing would change.** Reynard &
Sotin 2023 (abstract) hold that the carbonaceous matter "was originally mixed
with ice in a rock-free precursor". Organic N in proportion to the ice is a
constant factor on `ICE_NH3`, which the refit of `ξ` cancels exactly on every
body cold enough to freeze its NH₃.

So a reservoir only shows through the choice of what organics scale with, and
the sources support both choices.

## 5. Ganymede's 0.19 to 6.7 bar

The issue's second comment asks whether this is plausible. It is not:
Ganymede and Callisto are airless. An organic reservoir takes off 9 to 29 %
at Ganymede, where the drawn spread alone is 0.3 dex, a factor of 2. The cause
is the missing loss of moons' air to their giant's plasma (#658).

## 6. Found on the way

`planet-atmospheres.md` says the shoreline takes 0.4 % of Titan's air (true
at #679). It now takes 22 %. The escape range built on it, `ξ` 0.33 to 0.68,
counts that loss twice. With the losses of Erkaev et al. 2020 (0.48 to 2.02
times today's air) in place of the shoreline's, `ξ` is **0.26 to 0.53**
without organics, 0.15 to 0.31 with 24 % (derived). The same sentences stand
in the doc comment of `AMMONIA_DECOMPOSED`.

`ξ` stays under 1 in every case: nothing in the budget forces an organic
reservoir.

## 7. Options and decision

The user chose A on 2026-12-24.

- **A. Documentation only (recommended).** Record the sourced yield, the
  budget and the reading of `ξ` = 0.224 as an effective share that holds the
  organics' part (0.133 on ice and organics alike, at 24 %). Correct
  section 6. No engine change. Put this study on #658, where `ξ` must be
  refitted anyway once moons lose their air.
- **B. Organics in the rock of giants' icy moons.** One sourced yield (8e-3,
  Miller et al. 2025), one declared choice (24 %, the middle of Dunaeva et
  al.'s range for the L/LL rock of #1354), `ξ` = 0.133. System engine 107 or
  the next free, digests, tier 3. It moves the moons of section 4 by 11 to
  24 %, and takes 41 % of the ammonia N₂ from cold icy planets, which get no
  organics.
- **C. Organics in proportion to the ice.** Same worlds as A, one more
  constant. Rejected.

Why A: B's effect is smaller than the drawn scatter, its sign for planets
rests on a gate no source sets, and no observed body can test it, since the
moons it moves are airless.

## 8. Departures that would remain under A

- No organic nitrogen, methane (Miller et al. 2025 make CH₄ too) or heat of
  the organics; the L/LL rock of #1354 is counted free of organics, which
  overstates its radiogenic heat by up to their share.
- `ξ` has one value for all bodies, whatever their rock-to-ice ratio.

## Not reached

- The texts of Miller et al. 2026, Delarue et al. 2026 and Reynard & Sotin
  2023 (the publisher and HAL refuse automated reading): abstracts only. The
  last holds a composition per moon that could refine option B.
- Okumura & Mimura 2011, Bardyn et al. 2017 and Glein 2015: quoted.
- Any measurement of organics or organic nitrogen in a moon's rock.

## Sources

- Miller, K. E., Glein, C. R. & Waite, J. H. 2019, *ApJ* 871, 59,
  doi:10.3847/1538-4357/aaf561 (read in full).
- Miller, K. E., Foustoukos, D. I., Cody, G. & Alexander, C. M. O'D. 2025,
  *Geochim. Cosmochim. Acta* 390, doi:10.1016/j.gca.2024.12.026,
  arXiv:2412.14045 (§§ 1, 3.3, 4.3 and 5 read).
- Erkaev, N. V. et al. 2020, *MNRAS*, arXiv:2010.12342 (§§ 4.1 and 4.2 and
  Table 3 read).
- Scherf, M. et al. 2020, *Space Sci. Rev.* 216, 123, arXiv:2011.00973 (§ 3).
- Glein, C. R. 2023, *Icarus*, arXiv:2306.06350 (§ 3 read).
- Reynard, B. & Sotin, C. 2023, *EPSL* 612, 118172,
  doi:10.1016/j.epsl.2023.118172 (abstract).
- Néri, A. et al. 2020, *EPSL* 530, 115920, doi:10.1016/j.epsl.2019.115920
  (abstract).
- Dunaeva, A. N., Kronrod, V. A. & Kuskov, O. L. 2025, *Solar System
  Research* 59, 73, doi:10.1134/S0038094625600088 (abstract).
- Delarue, C. et al. 2025, EPSC-DPS2025-646 (abstract, read).
- Delarue, C. et al. 2026, *EPSL*, doi:10.1016/j.epsl.2026.120227 (abstract).
- Miller, K. E. et al. 2026, *Icarus* 449, 116961,
  doi:10.1016/j.icarus.2026.116961 (abstract).
- Wiki studies 28, 89 and 94.
