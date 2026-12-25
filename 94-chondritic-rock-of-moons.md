# Study: U, Th and K of the moons' chondritic rock (issue #1354)

Status: decided 2026-12-23, the four recommendations of section 7 (the user):
D1 A (L/LL), D2 core plus mantle, D3 B (every moon of a giant), D4 potassium
in heat and argon.
Read-only study on main a9ce76a5 (system engine 102). No code changed.
"Read" means the table or text was opened; "abstract" and "quoted" say so.

## 1. The question, and a premise to correct

Every body takes Earth's silicate abundances per kilogram of mantle: U 20
ng/g, Th 80 ng/g, K 280 µg/g (`science::heat`). The seven asked moon
archetypes pin U and Th at 0 dex. The issue expects chondritic rock to hold
less U and Th, so that the moons' heat is **overstated**.

It is the reverse. Three things act together:

1. Bulk silicate Earth is 2.65 times CI in U and Th partly because CI is
   20 to 29 % water and other volatiles (section 2), and because Earth put its
   iron in a core. Compared per kilogram of *dry rock and iron*, much of the
   gap closes.
2. K is 1.9 to 3.1 times Earth's (CI, L), and K-40 makes half of a
   chondrite's heat today and over 80 % of it at formation.
3. The code heats the mantle only, `(1 - cmf)(1 - w) M`, while a moon's
   `cmf` is drawn from 0 to 0.8. U, Th and K are lithophile: a larger core
   concentrates them in the silicate, it does not remove them. An asked
   Ganymede loses up to 80 % of its radiogenic heat to that draw.

## 2. Measured abundances

| Material | U ng/g | Th ng/g | K µg/g | K/U | Source |
| --- | --- | --- | --- | --- | --- |
| Earth's silicate, code | 20 | 80 | 280 | 14 000 | `science::heat` |
| CI, whole rock | 8.16 ± 1.06 | 29.8 ± 3.0 | 539 ± 48 | 66 000 | Lodders 2021, Table 1 (2σ), read |
| CI, whole rock | 7.8 | 29.3 | 552 | 71 000 | McDonough 2025, Table 3, read |
| CM | 11 | 42 | 410 | 37 000 | Lodders 2021, Table 1, read |
| CV | 16 | 59 | 310 | 19 000 | same |
| H | 13 | 40 | 760 | 58 000 | same |
| L | 13 | 40 | 880 | 68 000 | same |
| LL | 13 | 46 | 860 | 66 000 | same |

Lodders gives typical uncertainties under 10 % outside CI. McDonough & Sun
1995 was not opened: McDonough 2025 is its author's update.

**CI made dry (derived).** CI holds 1.85 % H, 3.46 % C and 0.27 % N
(McDonough 2025). Removing H as water, C and N leaves 0.80 of the mass; the
sum of its oxides, FeS and FeO gives 0.71. Dry CI is then U 10 to 11, Th 37
to 41, K 690 to 780. The ordinary chondrites, already dry, land at 13, 40 to
46 and 860 to 880: the two routes agree within about 30 %.

## 3. Which chondrite the moons are made of

- **Kuskov & Kronrod 2006** (COSPAR abstract, read): ice-free Io, Europa's
  rock-iron core and those of Ganymede and Callisto are alike and "may be
  described by the composition close to a material of the L/LL type
  chondrites", Fe/Si 0.9 to 1.3, with no iron-silicon fractionation in
  Jupiter's nebula.
- **Io**: the same authors' L/LL (2000, 2001) against the CM2 or CV3 of Sohl
  et al. 2002, as Schaefer & Fegley 2004 quote both (read). K/S in Io's
  plasma torus is close to CI, so nothing shows Io depleted in K.
- **Titan**: Kronrod et al. 2020 (abstract, read) take L/LL.
  Fortes 2012 (abstract, study 89) takes a hydrated CI core.
- **Europa**: Kimura 2024 (Table 3, read) runs both CI and ordinary
  chondrites.
- **Potassium far out**: Nimmo et al. 2024 (section 3, read) hold K
  chondritic beyond 10 au, where moderately volatile elements condense
  whole, unlike in the terrestrial planets, about 7 times poorer in K/U.
  Their uncertainty is 30 %, the CI to CM spread.

No measurement of U, Th or K in any moon's rock exists. The choice between
chondrite groups is a model's, from density and moment of inertia.

## 4. Heat per kilogram

Computed with the constants and half-lives of `science::heat`, in
1e-12 W/kg, by age of the body:

| Material (per kg of) | 4.567 Gyr | 4 | 2 | 1 | Formation |
| --- | --- | --- | --- | --- | --- |
| Earth's silicate, code (silicate) | 5.03 | 5.67 | 10.2 | 15.4 | 25.8 |
| the same, `cmf` 0.4 (rock and iron) | 3.02 | 3.40 | 6.1 | 9.3 | 15.5 |
| CI, whole (hydrated rock) | 3.42 | 4.21 | 10.1 | 16.6 | 28.5 |
| CI, dry at 0.71 (rock and iron) | 4.82 | 5.96 | 14.3 | 23.7 | 40.8 |
| L (rock and iron) | 5.32 | 6.61 | 16.1 | 26.7 | 46.1 |
| LL (rock and iron) | 5.41 | 6.68 | 16.0 | 26.4 | 45.5 |

At the draw's mean `cmf` of 0.4, L rock makes 1.8 times the code's heat
today and 3.0 times at formation.

## 5. Checks against published values

L/LL rock on the archetypes' masses and water shares, at 4.567 Gyr
(derived), against the code at `cmf` 0 and 0.8:

| Moon | Code, `cmf` 0 to 0.8 | L/LL | Published |
| --- | --- | --- | --- |
| Callisto | 3.7 to 0.7 mW/m² | 3.9 to 4.0 | 3.3 to 3.7, radiogenic (Kuskov & Kronrod 2006) |
| Titan | 5.45 mW/m² (`cmf` pinned at 0) | 5.8 to 5.9 | about 5.8, freezing heat included, L/LL (Kronrod et al. 2020) |
| Titan | 454 GW | 481 to 489 GW | 300 to 500 GW (arXiv:2312.05723, appendix D, read) |
| Enceladus | 0.35 to 0.07 GW | 0.37 to 0.38 | under 0.3 GW (quoted in arXiv:2505.14743) |
| Ganymede | 4.7 to 0.9 mW/m² | 5.0 to 5.1 | not found |
| Europa | 7.2 to 1.4 mW/m² | 7.6 to 7.8 | not found |
| Io | 450 to 90 GW | 477 to 485 GW | not found; its tides are about 1e14 W |

L/LL is slightly high on Callisto (6 to 20 %) and on Enceladus (25 %). CI
whole is low on Callisto (2.5) and inside Enceladus's bound (0.24 GW).

**Titan's argon, a check independent of the heat.** The existing test
`venus_titan_and_mars_hold_their_argon` prints 6.10e15 mol, 0.54 of
Huygens's, with Earth's K. The law is linear in K: L/LL gives 1.7 times the
measured value, CI whole 1.05. Both stay inside the test's factor of 3. The
share degassed is itself a model's, so this does not choose between them.

## 6. What a change would move

- **Ice shells** conduct their heat, so their thickness goes roughly as the
  inverse of the flux: thinner for Ganymede, Callisto and Triton, most where
  the drawn core is large. Titan's flux rises 7 %. Europa and Enceladus
  follow their tides; Europa's 22 km
  (#1394) falls to 18.6 km (measured since, study 98).
- **Surface ages.** `ICE_LID_HALF_FLUX` is fitted with Callisto at 2 to 5
  mW/m²; L/LL gives 3.6 to 4.4 over its water range, inside, so the
  calibration stands. Young moons move more: a 1 Gyr Callisto (`cmf` 0.2)
  goes from about 9 to 20 mW/m², from 0.6 to 0.06 of a rock lid's age.
- **Argon** of the giants' moons rises by 3.1 times, more where `cmf` > 0.
- **Not moved**: planets, rocky planets' moons, asteroids.

The thicknesses and ages are estimates. They would be measured on tier 3's
asked moons, before and after, as the plan's first gate.

## 7. Decisions

**D1. Composition.**

- **A. L/LL (recommended)**: U 13, Th 43, K 870, the mean of the two groups.
  It is the only group sourced for all four Galilean moons, and is used for
  Titan. It is measured dry, with its iron, which is the model's rock and
  core, so no conversion is needed. High by 6 to 25 % on the two checks.
- B. CI, dried: needs our own conversion (0.71 to 0.80), 10 % under A.
- C. CI whole, for Titan's hydrated core only: best on argon, but cuts
  Titan's heat by a third and thickens a shell study 89 found too thick.

**D2. Mass heated.** Recommended: core plus mantle, `(1 - w) M`, for heat and
argon alike, since the abundances are per kilogram of whole rock. The heat
then no longer depends on the drawn `cmf`. The alternative, a fixed factor
per kilogram of silicate, keeps the 0 to 80 % loss of section 1.

**D3. Which bodies.**

- A. The seven asked archetypes only. A drawn Ganymede would then have other
  rock than an asked one.
- **B. Every moon of a giant, drawn, asked or captured (recommended).** The
  drawn ±0.5 dex keeps scaling U and Th around the chondritic value; asked
  moons stay at 0 dex. Moons of rocky planets keep Earth's values.
- C. Also every planet formed beyond the ice line. The argument of Nimmo et
  al. holds for them, but it changes planets and worlds: left to #707.

**D4. Potassium.** Recommended: chondritic with U and Th, in heat and argon.
#707 keeps the planets' own potassium.

## 8. Cost

- `science::heat` and `science::outgassing`: three sourced constants and the
  rock's kind in `radiogenic`, `potassium_40_decayed`, `radiogenic_argon`.
- `crates/system`: a mark set where a giant's moons are built (two of the
  three callers of `placed_moon`), read by `planet/heat.rs` and
  `planet/air.rs`; the seven archetype comments.
- System engine 104, to confirm with mapgen1; new digests; tier 3.
- `planet-interiors.md`, `planet-atmospheres.md`, `how-many-moons.md` and
  `fr.po`.

## 9. Departures that would remain

- One composition for all moons, where chondrites span 3.3 to 5.4e-12 W/kg.
- Water bound in hydrated rock (Titan's core, perhaps 10 % and more) is
  counted as rock, which overstates its heat by that share.
- K leached into the ocean (30 % on Titan, Lunine & Castillo-Rogez 2011,
  abstract) still heats the body, but not from its core.
- The drawn `cmf` of 0 to 0.8 is itself not L/LL (20 to 22 % iron in all,
  Lodders 2021). It still shapes the structure, no longer the heat.

## Sources

- Lodders, K. 2021, *Space Sci. Rev.* 217, 44, Table 1 (read, NSF copy).
- McDonough, W. F. 2025, arXiv:2505.02641, Tables 3 and 8 (read).
- Kuskov, O. L. & Kronrod, V. A. 2006, COSPAR2006-A-00761 (abstract, read).
- Schaefer, L. & Fegley, B. 2004, arXiv:astro-ph/0409482 (read).
- Kronrod, V. A., Dunaeva, A. N., Gudkova, T. V. & Kuskov, O. L. 2020,
  *Solar System Research* 54, 405, doi:10.1134/S0038094620050044 (abstract,
  read).
- Kimura, J. 2024, arXiv:2403.01336, Table 3 (read).
- Nimmo, F., Lunine, J., Zahnle, K. & Stixrude, L. 2024, *PSJ* 5, 109,
  doi:10.3847/PSJ/ad3b93 (read).
- Resonant stratification in Titan's global ocean, arXiv:2312.05723,
  appendix D (read).
- Geodetic exploration of Enceladus's interior, arXiv:2505.14743 (read, for
  the radiogenic bound it quotes from Vance 2007 and Roberts & Nimmo 2008).
- Lunine, J. I. & Castillo-Rogez, J. 2011, EPSC-DPS2011-681 (read).
- Wiki studies 76 (potassium) and 89 (Titan's interior).
