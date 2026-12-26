# Study: the ice shell of an asked Europa (issue #1394)

Status: decided 2026-12-26 (the user): the engine does not change, the docs
are corrected, and the icy `k2/Q` gets its own study (#1494).
Study on main 2118ae41 (system engine 108), read-only: measured with a
temporary probe, never committed. "Read" means the passage was opened,
"abstract" that only the abstract was, "summary" that an automatic summary of
the page was read, not its text. "Derived" numbers were computed here.

## 1. The question

#1394 said that an asked Europa has a 22 km shell where 10 to 20 km were
expected, at 45 mW/m². Which term is short: the tide, the pair's heat, the
host's `k2/Q` or the ice's rheology? Is the target right?

## 2. Where the target came from

- **10 to 20 km** is a unit test of the legacy crate: the conductive law at
  100 K and 45 mW/m². Legacy's test of the asked Europa itself took 5 to
  40 km (`legacy-final:crates/mapgen/src/system.rs`, `europa_shell_and_ocean`).
- **45 mW/m²** has no source. It is close to the model's own tide on Europa's
  orbit (35 mW/m²) plus its rock's heat, 8 mW/m² (a reading, not stated
  there).
- The test cites Hussmann et al. 2006 for a lid of 10 to 30 km. That paper's
  title is about medium-sized satellites and trans-neptunian objects; it was
  not reached. Hussmann et al. 2002 is the one on Europa.
- Kimura 2024 explores tidal fluxes; its abstract names 10, 20 and "≥ 50"
  mW/m² as cases, not a range that Europa is known to have.

## 3. What the sources give

| Source | Shell | Heat flux | Reach |
| --- | --- | --- | --- |
| Levin et al. 2025, Juno's microwave radiometer | conductive, 29 ± 10 km, pure ice | 15 to 35 mW/m² | read, Methods excepted |
| Howell 2021, Monte Carlo | total 23 to 47 km, most likely 24.3; conductive part 10.4 | 24.5 mW/m² | abstract; the last two, summary |
| Wakita et al. 2024, ringed basins | total over 20 km, a lid of 6 to 8 km | 86 mW/m² for a 6 km lid | read in part |
| Hussmann et al. 2002, equilibrium | around 30 km | around 20 mW/m² | abstract, on an index's page |
| Quick & Marsh 2015, 1 TW of tides | about 28 km | not found | abstract, quoted by a search |
| Ojakangas & Stevenson 1989 | at most 25 km | not found | abstract |
| Silber & Johnson 2017, crater shapes | conductive, 8 km | not noted | read, for `planet-interiors.md` |
| Schenk 2002, crater shapes | warm ice at 7 to 8 km; 19 to 25 km in all, as Wakita et al. quote it | not found | abstract |
| Ruiz et al. 2007 | some tens of km | 70 mW/m² or more, from the geology | read in part |

- Juno saw one region (about 10° S to 30° N, 60° W to 40° E). Its ± 10 km
  is mostly a systematic term. A salinity of 15 mg/kg takes off about 5 km. A
  convecting layer below would add to the total.
- **The sources disagree.** The craters and the geology (Wakita et al.,
  Silber & Johnson, Schenk, Ruiz et al.) want 6 to 8 km of cold ice and more
  heat; Juno and the equilibrium models a thicker, cooler shell. None gives
  the 10 to 20 km of the issue as Europa's own.

## 4. What the model gives

Asked alone, and with Io and Ganymede ("trio"), seeds 1 to 8:

| Seed | Orbit, 10³ km | Tide, TW | Shell alone, km | Shell in the trio, km |
| --- | --- | --- | --- | --- |
| 1 | 634 | 12.9 (trio: 1.10) | 1.7 | 14.9 |
| 2 | 664 | 1.21 | 14.7 | 14.7 |
| 3 | 667 | 1.63 | 11.5 | 11.5 |
| 4 | 672 | 1.52 | 13.4 | 13.4 |
| 5 | 628 | 2.03 | 9.4 | 9.4 |
| 6 | 649 | 1.14 | 15.0 | 15.0 |
| 7 | 679 | 0.91 (trio: 1.15) | 17.6 | 16.0 |
| 8 | 577 | 2.61 | 7.7 | 7.7 |

- **The own tide leads in 15 cases of 16**; the pair's heat is 0.03 to
  0.45 TW there.
- **Seed 1 alone** takes its pair's 12.9 TW: Europa is then its host's
  innermost regular moon, and the lock gives the host a `k2/Q` of 2.4e-4, 21
  times Jupiter's. With Jupiter's 1.102e-5 the pair would give 0.60 TW, under
  the own tide's 1.33 TW, and the shell about 13.6 km (derived). This is #1395.
- **Seeds 5 and 8** orbit closer than Europa's 671 000 km: the axis is drawn
  in radii of the host, and the heat goes as a^-7.5. Seed 5 also has an
  eccentricity of 0.0098.
- **Rheology** plays no part: none of these shells convects.

With Europa's own mass, radius, orbit and 7.9 mW/m² of rock (derived, the
shell law of the model):

| Icy `k2/Q` | Tide | Shell |
| --- | --- | --- |
| 2.5e-3 (the model) | 1.06 TW, 35 mW/m² | 16 km |
| 1.5e-3 | 0.64 TW, 21 mW/m² | 23 km |
| 1.0e-3 | 0.42 TW, 14 mW/m² | 30 km |

Juno's range, 39 to 19 km, takes 0.6e-3 to 2.0e-3, for 17 to 36 mW/m² in all:
Juno's own 15 to 35 mW/m². The model's 2.5e-3 is just past it.

So the model lies between the two groups of section 3, and is too warm
against Juno: the opposite of what the issue asked.

## 5. The chain test's 22 km

The fixture gives 18.6 km today, over 141 km of ocean. Its 22.1 km (22.2 at
engine 82) became 18.6 km with the chondritic rock (#1354, commit 72a48df5):
measured on both
sides of that merge, the radiogenic heat goes from 90 to 237 GW, the tide
staying at 0.765 TW. Its seed, 16, draws a body of 55 % iron, 1462 km in
radius against Europa's 1561 km, so its tide is 28 % under Europa's.

The test asserts an ocean and no vents, which hold. It is left as it is.

## 6. The options

- **A, chosen.** No engine change. The docs state the gap to Juno; #1394 is
  closed; the icy `k2/Q` gets its own study (#1494).
- **B, not taken.** `ICY_K2_OVER_Q` near 1.0e-3, fitted on Juno. One constant
  serves every icy body, and Titan's measured Im(k2) is 0.135 ± 0.035
  (Petricca et al. 2025, study 89), some 50 times the constant: a fit on
  Europa takes Titan further away. The ages of the ice lids are fitted on
  Europa's 35 mW/m² too (`ICE_LID_HALF_FLUX`), and would have to be fitted
  again.

## Not reached

- Juno's conductivity law (Methods); Hussmann et al. 2006; the full texts of
  Hussmann et al. 2002, Howell 2021 and Quick & Marsh 2015.
- The effect of another `k2/Q` on the drawn icy moons.

## Sources

- Levin, S. M. et al. 2025, *Nature Astronomy* 10, 84,
  doi:10.1038/s41550-025-02718-0 (PMC12827049).
- Howell, S. M. 2021, *The Planetary Science Journal* 2, 129,
  doi:10.3847/PSJ/abfe10.
- Wakita, S. et al. 2024, *Science Advances* 10, eadj8455,
  doi:10.1126/sciadv.adj8455.
- Hussmann, H., Spohn, T. & Wieczerkowski, K. 2002, *Icarus* 156, 143,
  doi:10.1006/icar.2001.6776.
- Quick, L. C. & Marsh, B. D. 2015, *Icarus* 253, 16,
  doi:10.1016/j.icarus.2015.02.016.
- Ojakangas, G. W. & Stevenson, D. J. 1989, *Icarus* 81, 220,
  doi:10.1016/0019-1035(89)90052-3.
- Silber, E. A. & Johnson, B. C. 2017, *Journal of Geophysical Research:
  Planets* 122, 2685, doi:10.1002/2017JE005456.
- Schenk, P. M. 2002, *Nature* 417, 419, doi:10.1038/417419a.
- Ruiz, J. et al. 2007, *Icarus* 190, 145, doi:10.1016/j.icarus.2007.03.015.
- Kimura, J. 2024, arXiv:2403.01336.
- Wiki studies 89, 94 and 97.
