# Study: the simple-to-complex crater transition at low gravity (issue #1147)

Status: option A1 decided by the user on 2026-12-08 (§ 5, § 6).

## Purpose and method

`science::craters::transition_km` puts the simple-to-complex transition
of a dry rock crust at `D_t = 9.0 Y / (ρ g)` (O'Keefe & Ahrens 1993's law, as the
page "Impact craters" cites it), with one effective strength
`ROCK_STRENGTH` = 12.5 MPa and ρ = 2800 kg/m³. The strength is
calibrated on Earth (4.1 km at 9.8 m/s², the top of its 2 to 4 km) and
Mercury (10.9 km at 3.70 m/s², Barnouin et al. 2012). It leaves a body
at the Moon's 1.62 m/s² at 24.8 km, against the Moon's measured 15 to
17.5 km. Moons keep the lunar transition; a planet at low gravity does
not, and its complex craters come out deeper than any measured (study
66 § 2). This study asks what the measurements say a planet at low
gravity should get.

Papers were read in full text unless marked "abstract" or "secondary".

## 1. Measured transitions

- **Moon.** Pike 1980 (USGS Prof. Paper 1046-C, read): "Eleven changes
  in the shape of fresh impact craters on the Moon occur within a
  diameter range of 10 to 30 km (average, 17.5 km)" (abstract); "it is
  more realistic to think in terms of a diameter range (about 10-20 km)"
  (p. C31); the depth/diameter inflection lies "near 15 km" (p. C32),
  where the code's `MOON_TRANSITION_KM` = 15 comes from. LOLA and MLA
  give "near 16 km" (Talpe 2012, MIT thesis, abstract); "~16 km in
  maria and ~18 km in Highlands" (Chandnani et al. 2019,
  arXiv:1906.08826, § 3.4.1, citing Pike 1980's 16 and 21 km).
- **Mercury.** 10.9 km (Barnouin et al. 2012, as the code cites it);
  "near 8 km, 2 km smaller than previously determined" (Talpe 2012,
  abstract); 10.4 ± 4 km (Pike 1988, secondary).
- **Mars.** 5.8 ± 2 km (Pike 1988, secondary); 8.0 ± 0.5 km (Garvin &
  Frawley 1998, secondary).
- **Earth.** 2 to 4 km (Dence 1972), about 3 km (Osinski et al. 2022),
  as the code cites them.
- **Across bodies.** "The correlation or scaling of transition diameters
  to surface gravity is near -0.65 rather than -1, perhaps due to
  increased porosity on lower gravity bodies" (Schenk et al. 2021,
  Icarus 359, 114343, abstract; the table of their transitions was not
  obtained). Mercury's transition lies above Mars's at the same gravity;
  Silber et al. 2017 (JGR Planets 122, 800, abstract) find a higher
  impact velocity moves the transition to larger sizes.

## 2. The strength each measurement asks

`Y = D_t ρ g / 9.0` (our arithmetic, ρ = 2800 kg/m³):

| Body | g (m/s²) | D_t (km) | Y (MPa) |
| --- | --- | --- | --- |
| Earth | 9.8 | 3 (2 to 4) | 9.1 (6.1 to 12.2) |
| Mars | 3.71 | 8.0 (Garvin); 5.8 (Pike) | 9.2; 6.7 |
| Mercury | 3.70 | 10.9 (Barnouin); 8 (Talpe) | 12.5; 9.2 |
| Moon | 1.62 | 17.5 (Pike, mean); 15 (inflection) | 8.8; 7.6 |

Earth's central 3 km, Mars by Garvin & Frawley, Mercury by Talpe and the
Moon's mean all ask 8.8 to 9.2 MPa; only Barnouin et al.'s Mercury asks
12.5 MPa, and Mercury's faster impacts are a published reason for it to
lie high (Silber et al. 2017). The code's own calibration comment notes
that Earth's 3 km "would take 9.2 MPa and put Mercury at 8.0 km".

At 9.2 MPa the law gives 3.0 km on Earth, 8.0 km on Mars and Mercury,
and 18.3 km on the Moon (inside Pike's 10 to 20 km, 5 % above his
17.5 km mean). Schenk et al.'s −0.65 would also fit a lower Moon, but
their exponent is fitted mostly on icy and small bodies (Ceres, Vesta,
Saturn's moons), from an abstract.

## 3. Reading

The 24.8 km is not a lunar property the model misses: it comes from
fitting the one strength on Mercury's high value. A strength fitted on
Earth's central value (9.2 MPa) puts the Moon, Mars and Talpe's Mercury
within their measurements, and leaves Barnouin's Mercury 27 % low,
which a published effect (impact speed) explains. The complex craters
of a planet at the Moon's gravity would then be about 1.36 times
shallower at a given diameter (24.8 / 18.3: the model scales Pike's
depths with the transition), and the Moon analogue's span would fall
(study 66 § 3).

## 4. Searched and not found

- Schenk et al. 2021's table of transitions (full text refused to
  automated downloads; the user has no access).
- Kalynn et al. 2013 (GRL 40, 38; LOLA depths of 111 lunar craters),
  Pike 1977 and Pike 1988 in full text.
- A published effective strength of a planetary crust, or a law of the
  transition with porosity.

## 5. Options

- **A.** Refit `ROCK_STRENGTH` on Earth's central 3 km (9.2 MPa): Moon
  18.3 km, Mars and Mercury 8.0 km; Mercury's worlds get more complex
  craters, the Moon analogue's span falls (to be measured), and the
  `mercury-like` census moves.
- **B.** Fit a power law of gravity through the measurements (the
  −0.65 of Schenk et al. if their table is ever read): needs the table.
- **C.** Keep 12.5 MPa and document the departure: planets at low
  gravity keep craters deeper than measured.

A changes the worlds of every dry-rock archetype; not before the #866
reference, and the user decides any census that moves.

**Decision (user, 2026-12-08): A.**

## 6. The wet crust (added after the decision)

Mars does not take dry rock's strength: the engine gives it a crust rich
in volatiles, `WET_ROCK_WEAKENING` = 1.5 times weaker, fitted on the gap
Barnouin et al. 2012 set between Mercury (10.9 km) and Mars (7.2 km).
Option A reads that gap as Mercury's fast impacts, and Talpe's Mercury at
8 km closes it: at 9.2 MPa a 1.5 weakening would put Mars at 5.3 km,
outside Garvin & Frawley's 8.0 ± 0.5 km (inside Pike 1988's 5.8 ± 2 km),
and none puts it at 8.0 km.

- **A1.** 9.2 MPa and no weakening (1.0): Mars at 8.0 km.
- **A2.** 9.2 MPa and the 1.5 kept: Mars at 5.3 km.

**Decision (user, 2026-12-08): A1.** The Mercury test reads Pike 1988's
10.4 ± 4 km (secondary), which holds Talpe's 8 km and Barnouin's 10.9 km,
and the Moon is checked at Pike 1980's 10 to 20 km. The crater census's
Moon analogue then falls to 14.1 km, which study 70 measures against.

## Sources

- Chandnani, M. et al. 2019, [arXiv:1906.08826](https://arxiv.org/abs/1906.08826).
- Dence, M. R. 1972, 24th Int. Geol. Congr., as cited in the page
  "Impact craters".
- Garvin, J. B. & Frawley, J. J. 1998, GRL 25, 4405 (secondary).
- Osinski, G. R. et al. 2022, as cited in the page "Impact craters".
- Pike, R. J. 1980, *Geometric interpretation of lunar craters*, USGS
  Prof. Paper 1046-C, [PDF](https://pubs.usgs.gov/pp/1046c/report.pdf).
- Pike, R. J. 1988, in *Mercury*, Univ. Arizona Press, 165 (secondary).
- Schenk, P. et al. 2021, Icarus 359, 114343,
  [ADS](https://ui.adsabs.harvard.edu/abs/2021Icar..35914343S)
  (abstract).
- Silber, E. A. et al. 2017, JGR Planets 122, 800,
  [arXiv:1704.04247](https://arxiv.org/abs/1704.04247) (abstract).
- Talpe, M. 2012, MIT thesis,
  [DSpace](https://dspace.mit.edu/entities/publication/b2131035-99d1-4d74-a470-c60b6d900e11)
  (abstract).
- Study 66, issues #1127, #1147.
