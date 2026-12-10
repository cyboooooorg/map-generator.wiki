# Study: potassium in the radiogenic draw (issue #1092)

Status: decided 2026-12-09, option B (the user).

## Purpose

A drawn rocky planet's radiogenic abundance `a` is uniform in dex from
-0.5 to +0.5 around Earth's (`RADIOGENIC_HALF_RANGE_DEX`,
`crates/system/src/planet/draws.rs`). The code puts `a` on all four
heat-producing isotopes, K-40 included: `science::heat::radiogenic`
multiplies every isotope by it, and `science::heat::potassium_40_decayed`,
so the radiogenic Ar-40 of the air (`science::outgassing::radiogenic_argon`),
follows it too. `docs/science/planet-interiors.md` ("The heat inside")
writes `a` on every isotope, and study 29 says the abundance "scales U,
Th and K together". The study that set the bounds,
`docs/superpowers/studies/2026-11-21-planet-model-2a/draw-bounds.md`
section 3, says otherwise: "-0.5 to +0.5 dex for Th and U (heat from K
is not varied)". This study decides which law the draw follows.

## Origin of the current law

Legacy scaled the whole radiogenic power by one abundance
(`legacy-final:crates/mapgen/src/planet/heat.rs`, `radiogenic_w`:
`EARTH_RADIOGENIC_W * (silicate_kg / EARTH_SILICATE_KG) * abundance`),
its spread described as stars differing "in their thorium, uranium and
potassium" (`planet/inputs.rs` l.251), no source given for potassium. The
rewrite ported the law with the bounds of draw-bounds section 3, whose
source covers Th and U only.

## What the sources say

- **The bound's source varies Th and U only.** Nimmo et al. 2020
  (arXiv:2011.04791; ApJL 903, L37, doi:10.3847/2041-8213/abc251), p. 4-5:
  Th and U are r-process elements whose 1-99 % range of [Eu/Mg] is about
  -0.5 to +0.5 dex; "In contrast to Th and U, potassium is produced in
  type II supernovae (39K) and via s-process nucleosynthesis (40K).
  Because neither pathway is rare, spatial variations in potassium
  between stars are expected to be limited (Lugaro et al. 2018).
  However, rocky bodies in our Solar System exhibit large variations in K
  concentrations (McCubbin et al. 2012) because K is much more volatile
  [...] than U or Th." And: "While K might exhibit volatile-related
  variability between (or within) stellar systems, such variations are
  much harder to predict a priori, and the overall contribution of 40K to
  the present-day heat budget is in any case quite modest." Their
  models vary "(U,Th)" from 33 % to 300 % of terrestrial (Figure 1).
- **A planet's K cannot be read from its star.** Unterborn et al. 2022
  (arXiv:2204.04243, appendix A.3 and B.2): Earth's K is depleted against
  the Sun and CI chondrites, `f_K = 0.19`, "the Earth's depletion by a
  factor of 5 remains unexplained"; "Without knowledge of the mechanism
  that depletes K relative to Mg during planet formation, we cannot
  constrain fKplanet", so they hold `f_K` at Earth's; "unlike Th/Mg and
  U/Mg ratios, the K/Mg ratio of a planet cannot be expected to match its
  host-star". The Hypatia stars' K/Mg spans 0.35 to 3.63 times solar
  (95 %, 179 FGK stars, appendix A.4), but that is the star's, before
  any depletion.
- **The Solar System's bodies differ by their volatility, not by a
  pattern a draw could follow.** K/U, by mass: Earth about 13 800
  (Arevalo, McDonough & Luong 2009, EPSL 278, 361); about 12 000 in
  Jochum et al. 1983 (as Marty 2012, p. 15, quotes it). (Corrected
  2026-12-10, #1188: this line first gave Jochum's 12 000 to Arevalo;
  the conclusion does not change.) Venus about 7 000
  (Venera and Vega, Nikolaeva 1997), the Moon 2 000 to 2 500, Mercury
  8 000 to 17 000 (McCubbin et al. 2012, GRL 39, L09202), Mars about
  18 000 in the table of the Wikipedia article "K-U ratio" (uncited
  there), chondrites 63 000 to 70 000. A 2025 review (arXiv:2512.00373)
  notes no trend of K/U with distance from the Sun. Four planets and a
  moon make no distribution to draw from, and nothing ties a body's
  depletion to a quantity the generator draws.

## What it changes

Earth's present radiogenic power, 20.25 TW, is 19 % potassium (3.84 TW);
at formation K-40 made 46 % of it (48 of 104 TW). Over the ±0.5 dex draw
(computed from the constants of `science::heat`):

| | `a` = 10^-0.5 | `a` = 1 | `a` = 10^0.5 |
| --- | --- | --- | --- |
| Radiogenic power today, K with U and Th | 6.4 TW | 20.3 TW | 64.0 TW |
| Radiogenic power today, K at Earth's | 9.0 TW | 20.3 TW | 55.8 TW |
| Surface heat flow (plus about 26.4 TW of cooling), K with U and Th | 33 TW | 46.7 TW | 90 TW |
| Surface heat flow, K at Earth's | 35 TW | 46.7 TW | 82 TW |

The radiogenic Ar-40 of the air follows K only: with K at Earth's it
no longer depends on `a`, only on the silicate mass and the age. The
heat feeds the interior, melting and outgassing, so the change reaches
the system's planets and the worlds; it is measured with the code (oracle
and censuses), not here.

## Options

- **A. Keep K with U and Th.** Legacy's law. No source scales a
  planet's K with its star's r-process elements; Nimmo et al. say the
  opposite for the stars, and the bound's own section excludes K.
- **B. Hold K at Earth's, draw U and Th.** What draw-bounds section 3
  states and Nimmo et al. and Unterborn et al. do. `radiogenic` puts `a`
  on U-238, U-235 and Th-232; K-40 keeps Earth's abundance;
  `potassium_40_decayed` and the argon drop `a`. An asked `earth-like`
  (`a` = 1) does not move.
- **C. Give K its own spread.** A K/U or K/Mg draw would need a
  distribution of planets' K; the Solar System offers five bodies with no
  known cause tied to a drawn quantity, and Unterborn et al. found none
  to constrain it. It would be a calibration with nothing to calibrate
  against.

## Recommendation

Decided 2026-12-09: option B.

B: it follows the bound's source and the papers that model exoplanet
heat, needs no new number, and keeps K-40's share of Earth's budget. The
code, `docs/science/planet-interiors.md` ("The heat inside", the draw
table) and study 29's sentence are aligned in the same change, with
legacy's law recorded as a departure. What K a planet loses with its
volatility stays an open question for a later study, should a cause the
generator draws (formation temperature, distance from the ice line) be
found to set it.

## Sources

- Nimmo, F., Primack, J., Faber, S. M., Ramirez-Ruiz, E. & Safarzadeh,
  M. (2020). Radiogenic heating and its influence on rocky planet dynamos
  and habitability. *ApJL* 903, L37, doi:10.3847/2041-8213/abc251;
  arXiv:2011.04791, read.
- Unterborn, C. T., Foley, B. J., Desch, S. J. et al. (2022). Mantle
  degassing lifetimes through galactic time and the maximum age
  stagnant-lid rocky exoplanets can support temperate climates.
  arXiv:2204.04243, read.
- Arevalo, R., McDonough, W. F. & Luong, M. (2009). The K/U ratio of the
  silicate Earth. *EPSL* 278, 361-369, doi:10.1016/j.epsl.2008.12.023
  (as the Wikipedia article quotes it).
- McCubbin, F. M. et al. (2012). *GRL* 39, L09202,
  doi:10.1029/2012GL051711 (as Nimmo et al. and the Wikipedia article
  quote it).
- Wikipedia, "K-U ratio", revision of 2026-02-02, read 2026-12-09, for
  the Venus, Moon, Mars and chondrite K/U.
- Physicochemical controls on the compositions of the Earth and planets,
  arXiv:2512.00373 (2025), its search result only: no K/U trend with
  distance.
