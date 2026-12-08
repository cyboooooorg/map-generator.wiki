# Study: sub-Saturns of 20 to 30 Earth masses (issue #1122)

Status: option A decided by the user on 2026-12-08 (§ 5).

## Purpose and method

Since #1108 (study 64, option A) every planet drawn between 10 and 30 M⊕
is an ice giant: an envelope uniform from 0.09 to 0.20
(`crates/system/src/planet/envelope.rs`); from 30 M⊕ it is a gas giant
on Thorngren et al. 2016's fit. Planets of 20 to 30 M⊕ with more gas
(sub-Saturns) are never drawn. This study asks:

1. what share of planets of 20 to 30 M⊕ are sub-Saturns, and with how
   much gas;
2. which radius source covers them;
3. what bounds the envelope law (`science::envelope::envelope_thickness`)
   in mass, apart from the classification edge `GAS_GIANT_MIN_MASS`.

Papers were read in full text (arXiv PDF text layer, extracted with
PDFKit) unless marked "abstract". Archive counts are ours, from the NASA
Exoplanet Archive's `pscomppars` table, queried 2026-12-08.

## 1. How much gas the planets of 20 to 30 M⊕ carry

- **Petigura et al. 2017**, Table 7 (sub-Saturns of 4 to 8 R⊕ with
  densities to 50 %, envelope `fenv` from a two-component model on the
  Lopez & Fortney 2014 grid). The rows of 20 to 30 M⊕:

  | Planet | M (M⊕) | R (R⊕) | fenv |
  | --- | --- | --- | --- |
  | K2-24 b | 21.0 | 5.68 | 28.4 % |
  | GJ 436 b | 22.1 | 4.17 | 12.6 % |
  | Kepler-56 b | 22.1 | 6.51 | 26.3 % |
  | Kepler-25 c | 24.6 | 5.20 | 21.4 % |
  | Kepler-4 b | 24.5 | 4.00 | 6.7 % |
  | HAT-P-11 b | 25.7 | 4.73 | 17.1 % |
  | K2-24 c | 27.0 | 7.82 | 57.3 % |

  Two of seven lie in the engine's ice-giant range (0.09 to 0.20), one
  under it, three between 21 and 28 %, one at 57 %.
- **Millholland, Petigura & Batygin 2020** (abstract): tidal heating
  inflates many sub-Saturns; with it K2-19 b needs about 10 % of gas
  instead of about 50 %, and most envelope-rich planets of 4 to 8 R⊕ have
  10 to 20 %. A large radius alone does not mean a large envelope.
- **Hallatt & Lee 2022**: sub-Saturns span "~5-50 M⊕" (§ 1, a premise)
  and occur at "roughly a few percent of solar-type stars" inside 1 au;
  their occurrence is given in radius and period, not in mass.
- **Archive count** (ours): planets of 15 to 50 M⊕ with a measured mass
  (`pl_bmassprov = 'Mass'`) known to 30 % and a radius:

  | M (M⊕) | R < 5 R⊕ | R ≥ 5 R⊕ | Share ≥ 5 |
  | --- | --- | --- | --- |
  | 15-20 | 30 | 14 | 32 % |
  | 20-25 | 22 | 9 | 29 % |
  | 25-30 | 11 | 9 | 45 % |
  | 30-40 | 4 | 21 | 84 % |
  | 40-50 | 8 | 12 | 60 % |

  A selection-biased sample (transits with a measured mass favour hot,
  inflated planets), split by radius, not by envelope: not an occurrence
  rate, and by Millholland et al. not a split by gas either.

No paper gives the share of sub-Saturns against Neptunes at a given mass
(§ Searched and not found).

## 2. Radius sources for 20 to 30 M⊕ with 20 to 60 % of gas

- **Lopez & Fortney 2014**: the published tables (in the repo) stop at
  20 M⊕ and 20 % of gas. Their § 3 says the grid covered "0.01-60%
  H/He", but only up to 20 % is published; no data URL is given.
- **Fortney et al. 2007** (in the repo, the 25 files of J. J. Fortney's
  page): between 16.68 and 27.83 M⊕ only the core-free and the 10 M⊕
  cores have rows, at every distance from 1 Gyr. With a 10 M⊕ core the
  gas share is tied to the mass: 40.0 % at 16.68 M⊕, 53.6 % at 21.54,
  64.1 % at 27.83. The 25 M⊕ core starts at 27.83 M⊕ (10 % of gas).
  Nothing covers 20 to 50 % of gas at 20 to 27 M⊕.
- **Baraffe et al. 2008** (A&A 482, 315, files on I. Baraffe's page):
  Z = 0.5 at 10 and 20 M⊕, then 50 M⊕; one irradiation (a Sun at
  0.045 au). Already set aside in study 62, § 4 (one distance, no
  licence).
- **Linder et al. 2019** (A&A 623, A85, VizieR J/A+A/623/A85): 20 M⊕
  with 52 % of envelope, 50 M⊕ with 63 %, fixed by formation; no stellar
  irradiation ("stellar irradiation was neglected").
- **Chen & Rogers 2016** (MESA, Zenodo 2618873) and **Howe, Burrows &
  Verne 2014**: tables not opened; coverage unconfirmed.

The observed sub-Saturns of 20 to 30 M⊕ (21 to 28 % of gas, § 1) fall in
the gap between Lopez & Fortney's 20 % and Fortney's 54 %.

## 3. The envelope law's mass range

`envelope_thickness` reads Lopez & Fortney's tables to 20 M⊕ and scales
the thickness by their Eq. 3's `(M/20)^−0.21` above (study 64, § 4). Its
range ends where the classification starts: it refuses masses above
`GAS_GIANT_MIN_MASS`. Lopez & Fortney fit Eq. 3 on their models of 1 to
20 M⊕ ("We covered planets from 1-20 M⊕", § 3) and state no range for it:
"We fit power-laws only to the evolution after 100 Myr" and "the results
of these fits are only meant to be a rough approximation of the full
models" (§ 3.1, ar5iv). The extrapolation is checked against three
measured planets up to 26.2 M⊕ (study 64, § 4; the test
`neptunes_are_read_above_the_tables`).

## 4. What the engine would need for sub-Saturns

1. A share of sub-Saturns against Neptunes at 20 to 30 M⊕: none
   published; the archive count is biased and splits by radius.
2. A radius for 20 to 54 % of gas: no published table; an interpolation
   between Lopez & Fortney at 20 % and Fortney et al. at 54 % would join
   two model families with no source for the join.

## 5. Options

- **A.** Sub-Saturns of 20 to 30 M⊕ are not drawn (a departure,
  documented); radius unchanged; one calibrated bound for the envelope
  law.
- **B.** Drawn where tables exist (54 to 100 % of gas, Fortney 2007),
  with a share from the archive count: a calibrated share from a biased
  count, and planets unlike the observed 21 to 28 %.
- **C.** Drawn with 20 to 54 % of gas, the radius interpolated between
  two model families: a calibrated share and a calibrated join.

**Decision (user, 2026-12-08): A.** The engine keeps drawing every
planet of 10 to 30 M⊕ as an ice giant. The envelope law gets its own
upper bound, a calibration at 30 M⊕: the extrapolation holds within one
sigma on three measured planets to 26.2 M⊕ and within 2 % on K2-27 b at
30.9 M⊕ (study 64, § 4), and no source bounds it further. A test keeps
the draw inside the law's range, so moving `GAS_GIANT_MIN_MASS` above
the bound fails instead of widening the extrapolation unchecked.

## 6. Effect

None on the generated systems: the bound equals today's edge.

## Searched and not found

- The share of sub-Saturns against Neptunes as a function of mass, raw
  or corrected for bias (Hallatt & Lee 2022, Otegi et al. 2020, Lozovsky
  et al. 2018, Millholland et al. 2020 abstract, Emsenhuber et al. 2021
  NGPPS II, which classes planets by mass only: "Neptunian to 30 M⊕,
  Sub-giant to 300 M⊕", § 7.1).
- A published, irradiated radius grid for 20 to 30 M⊕ with 20 to 54 % of
  gas.
- A validity range for Lopez & Fortney 2014's Eq. 3 beyond the 1 to
  20 M⊕ of the models it was fitted on.

## Sources

- Baraffe, I., Chabrier, G. & Barman, T. 2008, A&A 482, 315,
  [arXiv:0802.1810](https://arxiv.org/abs/0802.1810).
- Emsenhuber, A. et al. 2021, A&A 656, A70 (NGPPS II),
  [arXiv:2007.05562](https://arxiv.org/abs/2007.05562).
- Fortney, J. J., Marley, M. S. & Barnes, J. W. 2007, ApJ 659, 1661,
  [doi:10.1086/512120](https://doi.org/10.1086/512120).
- Hallatt, T. & Lee, E. J. 2022, ApJ 924, 9,
  [arXiv:2105.12746](https://arxiv.org/abs/2105.12746).
- Linder, E. F. et al. 2019, A&A 623, A85,
  [arXiv:1812.02027](https://arxiv.org/abs/1812.02027).
- Lopez, E. D. & Fortney, J. J. 2014, ApJ 792, 1,
  [arXiv:1311.0329](https://arxiv.org/abs/1311.0329).
- Lozovsky, M. et al. 2018, ApJ 866, 49,
  [arXiv:1808.09872](https://arxiv.org/abs/1808.09872).
- Millholland, S., Petigura, E. & Batygin, K. 2020, ApJ 897, 7,
  [arXiv:2005.11209](https://arxiv.org/abs/2005.11209) (abstract).
- NASA Exoplanet Archive, Planetary Systems Composite Parameters,
  [TAP service](https://exoplanetarchive.ipac.caltech.edu/TAP/sync),
  queried 2026-12-08.
- Otegi, J. F., Bouchy, F. & Helled, R. 2020, A&A 634, A43,
  [arXiv:1911.04745](https://arxiv.org/abs/1911.04745).
- Petigura, E. A. et al. 2017, AJ 153, 142,
  [arXiv:1702.00013](https://arxiv.org/abs/1702.00013).
- Thorngren, D. P. et al. 2016, ApJ 831, 64,
  [arXiv:1511.07854](https://arxiv.org/abs/1511.07854).
- Study 62 (giants below the giant mass), study 64 (Neptunes above
  20 Earth masses).
