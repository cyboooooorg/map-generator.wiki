# Study: where the hot Neptune lives (issue #1100, hot-neptune part)

Issue: [#1100](https://github.com/cyboooooorg/map-generator/issues/1100).
Previous study on this family: study 62, "giants that escape below 20
Earth masses" (issue #1045). Reference pages:
[What are planets made of?](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/planet-interiors.md)
(classes, hot Neptune at about line 1489) and
[Planet atmospheres](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/planet-atmospheres.md)
(envelope escape).

## Purpose and method

The asked hot-neptune archetype (`crates/system/src/archetype.rs`: period
2 to 8 days, 10 to 30 M⊕, no host constraint, free eccentricity; legacy
`archetypes/hot-neptune.toml`, reference GJ 436 b) gives a hot Neptune on
9 seeds of 16 (main, engine 46). This study asks what the literature says
a real hot Neptune is, so that the archetype places its planet where such
planets exist, with sourced values only.

Method: read the desert, ridge and savanna papers (§ 2), the host stars
(§ 1), the masses (§ 3), the eccentricities (§ 4) and the ages (§ 5); count
the confirmed planets in the NASA Exoplanet Archive as an illustration
only (§ 0); then list what the engine may do (§ 6).

Every quote below was read in the paper's own text (the arXiv PDF
converted to text). Page or section is given with each quote. What could
not be read is listed in "Not accessed".

## 0. The archive counts used below

Not a paper: a count, with its query, so that it can be replayed. NASA
Exoplanet Archive, table `pscomppars` (composite parameters), TAP
service, queried 2026-12-08.

```sql
select pl_name,hostname,pl_orbper,pl_bmasse,pl_bmassprov,pl_rade,
       pl_orbeccen,pl_insol,st_teff,st_mass,st_age,st_spectype,
       discoverymethod
from pscomppars
where pl_orbper between 2 and 8 and pl_bmasse between 10 and 40
```

It returns 242 planets. `pl_bmassprov` says where the mass comes from:
126 are "M-R relationship" (a mass inferred from the radius: not a
measurement, dropped from every count that uses the mass), 96 are
"Mass" and 20 are "Msini". The 116 measured ones ("Mass" and "Msini")
are called the measured sample below; 24 of the 242 were found by radial
velocity, 218 by transit. Two further queries, same table:
`pl_orbper between 2 and 8 and pl_rade between 3.5 and 6` (133 rows) and
`pl_orbper between 2 and 8 and st_mass >= 1.6` (41 rows). The archive is
not corrected for completeness or detection bias: it shows where planets
exist, not how often.

## 1. Host stars of hot Neptunes

**Archive count (§ 0).** In the 242 planets of 10 to 40 M⊕ at 2 to 8
days, the host mass runs from 0.11 to 1.49 M⊙ (1.37 M⊙ in the measured
sample). Host-mass bins, measured sample (all 242 in brackets): under 0.6
M⊙ 19 (29); 0.6 to 0.9 M⊙ 38 (73); 0.9 to 1.2 M⊙ 48 (115); 1.2 to 1.6 M⊙
11 (24); 1.6 M⊙ and above 0 (0). The hottest host has Teff 6747 K
(Kepler-644, M-R mass); the hottest of the measured sample 6400 K. Of the
measured sample, 18 hosts are under 4000 K (M dwarfs), 15 above 6000 K,
none above 6500 K. For the radius-selected query (3.5 to 6 R⊕, 132 rows),
the maximum host mass is 1.45 M⊙, Teff 6572 K. The third query finds 40
planets at 2 to 8 days around hosts of 1.6 M⊙ or more (up to 2.78 M⊙, Teff
up to 9360 K): all are giants of 11.7 R⊕ or more except one 1.39 R⊕
planet (Kepler-1394 b); none is a Neptune. This is a count, not a
conclusion: A and B stars are also fewer, rotate fast and are hard for
transit and radial-velocity surveys.

**M dwarfs host many.** GJ 436 b itself orbits an M dwarf: Maness et al.
2007 (PASP; arXiv:astro-ph/0608260): the stellar mass is "M⋆ = 0.44 ±
0.04 M⊙" from the JHK calibrations (stellar-parameters section). The measured
sample has 18
hot Neptunes around stars under 4000 K (GJ 436, GJ 3470, TOI-3884, K2-25,
LHS 3154, TOI-674...).

**Dependence on the host.** Osborn et al. 2026 (arXiv:2603.12345,
Introduction, p. 2) quote Szabó & Kálmán (2019): "Approximately 60% of
planets with host stars colder than 5600 K have orbital periods less than
10 days, but for host stars hotter than 5600 K, this drops to ∼10%" (for
Neptune-sized planets in the desert region), and the same paper: the
boundaries depend on the host "in order of decreasing significance,
effective temperature, metallicity, log g, and stellar mass". Second hand:
the Szabó & Kálmán paper was not read.

**A and B stars.** Giacalone et al. 2022 (ApJL, arXiv:2208.06396),
abstract: "HD 56414 b ... a Neptune-size (Rp = 3.71 ± 0.20 R⊕) planet with
a 29-day orbital period transiting a young (Age = 420 ± 140 Myr) A-type
star ... one of the hottest stars (Teff = 8500 ± 150 K) to host a known
sub-Jovian planet". Sect. 5: it is "one of only 16 confirmed transiting
planets orbiting an A-type star (which we define as any star with 7500 K ≤
Teff ≤ 10500 K) and one of only four confirmed sub-Jovian planets orbiting
an A-type star" (the others: Kepler-1115 b, 23.6 d; Kepler-462 b, 84.7 d;
Kepler-462 c, 207.6 d). They conclude the two shortest-period ones,
"despite the bias that planets with shorter orbital periods are more
likely to transit and are easier to detect, may indicate that sub-Jovian
planets with Porb <20 days are intrinsically rare around these hot
stars". Their photoevaporation model (with the near-UV continuum of an
A-type star) finds "close-in Neptune-size planets with masses < 14 M⊕ are
susceptible to total atmospheric stripping over 1 Gyr" and (Sect. 5)
"Neptune-size planets within 0.1 AU of A-type stars are rare due to rapid
stripping of their atmospheres", unless "typically more massive than 14
M⊕". So no confirmed Neptune of 2 to 8 days around an A or B star was
found (archive count and this paper), and the one model read predicts it
should be rare.

**Sample cut.** Owen & Lai 2018 (arXiv:1807.00012, Sect. 2) work on "a wide
stellar mass cut on the sample, retaining those planets whose stellar
hosts have masses between 0.4 and 1.6 M⊙" and still find "a clear
sub-jovian desert": a choice of theirs, not a finding on where Neptunes
live.

## 2. The desert, the ridge and the savanna

All boundaries below are in the period-radius or period-mass plane, a few
in insolation. The desert is a deficit, "not completely dry" (Mazeh et
al. 2016, Sect. 3.2, p. 4).

### Szabó & Kiss 2011

arXiv:1012.4791 (the 2010 preprint). Abstract: "there is
not one hot Neptune with an orbital period less than 2.5 days", and "no
planets with mass between 0.02-0.8 MJ or with radius between 0.25-1.0 RJ
are known with Porb < 2.5 days". The second cluster of planets (super-
Earths, hot Neptunes and hot Jupiters) has a "surprisingly narrow period
distribution (3.7±0.8 days)". (0.02 to 0.8 MJ is 6 to 254 M⊕: the whole
engine range of 10 to 30 M⊕ is inside.) Discussion: "the incident UV flux is
low around the host M dwarf star and the atmosphere can survive", for
GJ 1214 b.

### Lundkvist et al. 2016

"Hot super-Earths stripped by their host stars", Nature Communications
(arXiv:1604.05220). Abstract: "We do not find any exoplanets with
radii between 2.2 and 3.8 Earth radii with incident flux above 650 times
the incident flux on Earth." Sample: 157 Kepler planets around 102
asteroseismic host stars; the desert is modelled "as a simple box region"
(main text, after Fig. 2). Introduction: "The simulations by ref. 1 show a
deficit in the number of exoplanets with radii between 1.8 and 4 R⊕ ...
comparatively rare for fluxes exceeding 100 F⊕", and the earlier
"sub-Jovian pampas or sub-Jovian desert extends from 3 to 10 R⊕ for periods
shorter than 2.5 days". This is a result on 2.2 to 3.8 R⊕ planets, below
the Neptunes (4 R⊕ and up) of the issue; the archive now holds planets of
that size above 650 F⊕ (TOI-132 b, 3.42 R⊕, 860 F⊕), as the paper's box is
a Kepler-sample statement.

### Mazeh, Holczer & Faigler 2016

A&A 589, A75 (arXiv:1602.07843). With M = log10(Mp/MJup), P = log10(Porb/d)
(Sect. 3):

- Upper boundary, period-mass (Sect. 3.1.2, Eq. 9; also abstract: "a
  planetary mass that is inversely proportional to the planetary orbital
  period"): M = −(1.14 ± 0.14) P + (0.230 ± 0.045), i.e. Eq. 18,
  "Mp/MJup ≃ (1.7 ± 0.2)(Porb/d)^−1.14±0.14", fitted for 0.1 ≤ Mp/MJup ≤ 1.
- Lower boundary, period-mass (Sect. 3.2, Eq. 10): "M = 0.98P − 1.85", from
  "a very small number of planets" (53 in the circle): "the lower, somewhat
  blurred, boundary" (abstract).
- Period-radius (R = log10(Rp/R⊕), Sect. 5): upper R = −0.33 P + 1.17 (Eq.
  14), lower R = 0.68 P (Eq. 16), with "∆ = 0.10 ± 0.02. The relatively
  high value of ∆ indicates that the desert is not as dry in the
  period-radius plane" (Sect. 5.2).
- Extent: "The upper and lower boundaries in both the period-mass and
  period-radius planes intersect at ∼ 10 d. However ... it is not clear that
  the desert extends up to this period. The boundaries we derived ...
  delineate the boundaries of the desert at shorter periods, below ∼ 5 d"
  (Sect. 6); Fig. 1 "suggests a clear contrast of planetary occurrence
  between the desert and its surroundings in the range that extends up to
  5-10 d" (Sect. 3.2).

Applying their two period-mass lines to the engine's 2 to 8 days (our
arithmetic, 1 MJup = 317.8 M⊕): the desert holds masses between 8.9 and
245 M⊕ at 2 d, 13.2 and 154 M⊕ at 3 d, 21.7 and 86 M⊕ at 5 d, 34.5 and 50
M⊕ at 8 d. The asked band of 10 to 30 M⊕ is therefore inside the desert
at 2 to 3 days and mostly below its lower line at 5 to 8 days (where the
desert is anyway "not clear"). The lower line is the weak one (53
planets, a fit they call blurred), and the fit was made at the masses the
paper states for the upper line only.

### Castro-González et al. 2024

A&A, accepted 4 Aug 2024 (arXiv:2409.10517), "Mapping the exo-Neptunian
landscape. A
ridge between the desert and savanna"; Kepler DR25 occurrence, corrected
for transit and detection probability. Abstract: "an overdensity of planets
separating the Neptunian desert from the savanna (3.2 days ⪅ Porb ⪅ 5.7
days) that stands out at a 4.7σ level above the desert and at a 3.5σ
level above the savanna, which we propose to call the Neptunian ridge".
Sect. 3.1 (5.5 to 8.5 R⊕): "a quasi-flat region at Porb ⪅ 3.2 days, a
steep frequency increase at 3.2 days ⪅ Porb ⪅ 5.7 days, and a milder
increase at Porb ⪆ 5.7 days". Sect. 4, Eqs. 6 to 9 (LR = log10(Rp/R⊕), LP =
log10(Porb/d)): upper limit LR = −0.43 LP + 1.14 (LP in [0.12, 0.47]),
lower limit LR = +0.55 LP + 0.36 (LP in [−0.30, 0.47]), and "LP = +0.47,
if LR ∈ [0.61, 0.92]" for the Neptunian domain, so the Neptunian desert
ends at P = 10^0.47 = 2.95 d (4.1 to 8.3 R⊕). They find that 2.2 % of the
close-in population lies in Mazeh's desert, "while only 0.1 % lies inside
our boundaries. Hence, our desert represents the close-in region of the
period-radius space where there are no planets at a 3σ level", and "our
revised boundaries do not penetrate into the savanna", unlike Mazeh's
(which reach "≃6 days to ≃15 days", Sect. 3.1). Of the engine's 2 to 8
days, the desert is thus 2 to 2.95 days for a Neptune of 4.1 to 8.3 R⊕;
3.2 to 5.7 days is the ridge, where Neptunes pile up; beyond 5.7 days is
the savanna. Their Table 1 and the occurrence are in period and radius
only: they give no insolation. Their Section 5 on eccentricity is in § 4.

### Osborn et al. 2026 (insolation, FGK against M dwarfs)

A&A, arXiv:2603.12345v1, "Confirmation of the hot super-Neptune TOI-672 b
with NIRPS and HARPS. Insights into the Neptunian desert around M dwarfs".
Abstract: "the boundary ridge shifts slightly inward from 3.3 ±1.4 days for
FGK host stars to 2.2 ±1.0 days for M dwarf host stars; these values do not
statistically significantly differ from each other". Discussion (p. 18
to 19): "we estimate the instellation at which the desert opens to be
830.7 ±0.1 S⊕ around FGK stars compared to 57.8 ±0.2 S⊕ around M dwarfs",
the M dwarf sample having a mean mass of "0.43 ±0.13 M⊙". Their Fig. 16
draws the boundaries in instellation-radius. They add that "At an
instellation of ∼ 800 S⊕ ..., a Neptune around an average M dwarf in our
sample would experience tidal disruption due to its proximity to the Roche
radius of its star". The number to read: for FGK hosts the desert opens
near 830 F⊕; for M dwarfs near 58 F⊕.

### What the sources say in insolation

- Where Neptunes are found (archive, § 0, measured sample of 10 to 40 M⊕ at
  2 to 8 days, 115 with a flux): 3.7 to 2061 F⊕; 10th percentile 27,
  median 185, 90th percentile 790; 15 above 650 F⊕, 8 above 1000, 1 above
  2000. Radius-selected (3.5 to 6 R⊕, all periods under 100 d, 411
  planets with a flux): per flux bin 0 to 3: 18; 3 to 10: 47; 10 to 30:
  78; 30 to 100: 104; 100 to 300: 100; 300 to 650: 31; 650 to 1000: 16;
  1000 to 2000: 15; 2000 to 5000: 2; above 5000: 0.
- Where they are absent: above about 650 to 830 F⊕ they become rare
  (Lundkvist: none of 2.2 to 3.8 R⊕ above 650 F⊕ in their Kepler sample;
  Osborn: the desert opens at 830 F⊕ for FGK); above 2000 F⊕ there are 2 of
  411 and nothing above 5000 F⊕ in the archive.
- At the same period, the flux depends on the host: for the Sun,
  2 to 8 days is 1034 to 163 F⊕ (our arithmetic, Kepler's law with
  S = a^−2); GJ 436 b, 2.64 d around a 0.44 M⊙ star, gets 29 F⊕ (archive).
  The period band alone thus puts a planet inside or outside the desert
  according to its star: the reason Osborn et al. and the papers they cite
  (Kanodia et al. 2021; Powers et al. 2023) move to insolation.

## 3. Masses of known hot Neptunes

- **GJ 436 b.** Maness et al. 2007 (abstract): "minimum mass, M sin i =
  0.0713 MJUP = 22.6 MEarth, period, P = 2.6439 d, and e = 0.16±0.02" (the
  earlier Butler et al. 2004 value was 0.066 MJup, introduction of Maness).
  Archive: 22.1 M⊕, 4.17 R⊕, 29 F⊕, e = 0.138, host 0.47 M⊙, age 6 Gyr (the
  reference behind the archive's value is not one I read: Trifonov et al.
  2018 and Bean et al. 2008 were not accessed). GJ 436 b is above 20 M⊕, the
  engine's gas-giant threshold, and still a Neptune (4.17 R⊕).
- **LTT 9779 b.** Fernández Fernández et al. 2023 (MNRAS, arXiv:2310.13171,
  Sect. 1): "Its measured mass (29.30 +0.78 −0.81 ME) and radius (4.72 ±0.23
  RE) require a very low density (1.53 ±0.23 g cm−3)", period 0.79 d, host
  G7V, M⋆ = 1.02 M⊙, Teff 5480 K, age 2.0 (+1.3 −0.9) Gyr (Table 1; from
  Jenkins et al. 2020, not read). Its period is under the engine's 2 days.
- **TOI-849 b.** Cited in Fernández Fernández et al. 2023 (Sect. 1) as "an
  ultra-short-period Neptune consistent with a rocky density and hence a
  high-mass core (TOI-849b, Armstrong et al. (2020); TOI-332b, Osborn et al.
  (2023))"; archive: 41.8 M⊕, 3.64 R⊕, 0.77 d. Armstrong et al. 2020 was
  not accessed. TOI-332 b (archive): 57.2 M⊕, 0.78 d. Both under 2 days.
- **Others, archive, P = 2 to 8 d and 3.4 to 6.4 R⊕**: HAT-P-11 b 25 M⊕,
  4.36 R⊕, 4.9 d; K2-25 b 24.5 M⊕, 3.44 R⊕, 3.5 d; TOI-132 b 22.4 M⊕, 3.42
  R⊕, 2.1 d; TOI-674 b 23.6 M⊕, 5.25 R⊕, 2.0 d; TOI-1728 b 26.8 M⊕, 5.05
  R⊕, 3.5 d; GJ 3470 b 13.9 M⊕, 4.57 R⊕, 3.3 d; LHS 3154 b 13.2 M⊕ (Msini),
  3.69 R⊕, 3.7 d.
- **Count against the engine's 20 M⊕.** Measured sample, 2 to 8 d,
  10 to 40 M⊕ (116): 10 to 20 M⊕ 63, 20 to 30 M⊕ 37, 30 to 40 M⊕ 16; so 53
  of 116 (46 %) are at or above 20 M⊕, 16 at or above 30 M⊕. Median radius
  per mass bin (those with a radius): 10 to 15 M⊕ 2.9 R⊕, 15 to 20 M⊕ 3.7,
  20 to 25 M⊕ 4.0, 25 to 30 M⊕ 5.0, 30 to 40 M⊕ 6.7. Of the 107 with R below
  8 R⊕, 45 are at or above 20 M⊕. So the planets of 20 to 30 M⊕ are
  Neptune-sized (4 to 5 R⊕, not Jupiter-sized): the real 10 to 30 M⊕ range
  is populated on both sides of the engine's 20 M⊕ switch. The legacy range
  is a good fit to the data; what is wrong, if anything, is that the engine
  draws a 20 to 30 M⊕ planet as a gas giant (Thorngren et al. 2016 heavy
  mass, `GAS_GIANT_MIN_MASS`) with an envelope of up to 0.8, where
  GJ 436 b (22 M⊕, 4.2 R⊕) and its kin are Neptunes. That is a question for
  the interior model, not for this archetype's mass band (see § 6).

## 4. Eccentricities and tidal circularisation

- **GJ 436 b.** Maness et al. 2007: "e = 0.16±0.02"; "The noncircular
  orbit contrasts with the tidally circularized orbits of all close-in
  exoplanets, implying either ongoing pumping of eccentricity by a more
  distant companion, or a higher Q value for this low-mass planet" (abstract);
  "Among the 23 exoplanets with periods under 4 d, this eccentricity is
  the highest ..., and only one other planet may have an eccentricity as
  high as 0.10. Tidal circularization is thought to be responsible for the
  nearly circular orbits of the short period planets ... the tidal Q value
  is high enough to avoid tidal circularization during the 3-10 Gyr age of
  this system" (discussion of the eccentricity). Archive: 0.138. (Correia et al.
  2020, A&A 635,
  A37, was not accessed: its content is cited second hand below.)
- **Neptunes at the desert edge.** Castro-González et al. 2024 (Sect. 5):
  "Correia et al. (2020) found that Neptunian planets at the edge of the
  desert, with Porb ⪅ 5 days (corresponding to the newly identified ridge),
  have moderate (e ⪅ 0.3) but non-zero eccentricities. This suggests that
  HEM [high-eccentricity migration] is also the main channel bringing
  Neptunes to the ridge ... the Neptunes observed in the ridge today may
  have arrived recently enough through HEM that their orbit has not yet
  circularised". Castro-González 2026 (arXiv:2611.03643, Introduction, p.
  1): "Jovian planets in the pileup typically follow nearly circular orbits,
  whereas those just beyond it have a broader eccentricity range (Correia et
  al. 2020)".
- **Tidal circularisation, formula.** Castro-González et al. 2026
  (arXiv:2604.16300, Appendix A.2, Eq. A.7, after Owen & Lai 2018): the
  largest semi-major axis from which tides circularise an orbit within the
  system age is acirc = 0.05 au (tsys/1 Gyr)^1/7 (Q′p/10^5)^−1/7
  (M⋆/M⊙)^2/7 (a0/1 au)^−1/7 (Mp/MJ)^−1/7 (Rp/RJ)^5/7 (a high-eccentricity
  migration estimate, not a decay rate for a given e). The Q′ of a Neptune
  is not given in the papers read; no timescale is computed here.
- **Archive count (§ 0).** Measured sample with an eccentricity (112
  planets): median 0.049; 16 above 0.2; 7 above 0.3; 4 above 0.4; the
  largest 0.577 (GJ 724 b, Msini, 5.1 d, M dwarf). 35 % have e exactly 0
  (a fit constrained to zero, or reported as such), and the median of the
  non-zero values is 0.09. By period bin: 2 to 3 d, 6 planets, median 0.03,
  maximum 0.22; 3 to 4 d, 26, median 0.08, maximum 0.45; 4 to 6 d, 50, median
  0.03, maximum 0.58; 6 to 8 d, 30, median 0.05, maximum 0.25.
  Planets above 0.3: TOI-1272 b, K2-25 b (0.43, age 0.73 Gyr), HD 18599 b,
  GJ 724 b, TIC 365102760 b, HD 134060 b, HD 12235 b.

## 5. Ages

No paper read says that hot Neptunes in the desert are young or old.
What was found:

- Owen & Lai 2018 (discussion, last section) propose as a test that "The
  close-in giant
  planet frequency should be lower around younger stars, as they don't
  reach their current orbits until late-times", and that the lower
  boundary "should appear at larger radii around younger stars as the
  planets are still losing mass": predictions, not a census.
- Archive (§ 0), measured sample with an age (103): 12 under 1 Gyr, 22 from
  1 to 3 Gyr, 32 from 3 to 6, 28 from 6 to 10, 9 above 10 Gyr; median 4.4
  Gyr, 10th percentile 0.7, 90th 9.0. The young ones (under 1 Gyr)
  include K2-25 b (0.73 Gyr), HIP 67522 b, HD 63433 b, Kepler-411 b and c,
  TOI-1749 c. GJ 436 b: 6 Gyr (archive); LTT 9779 b: 2.0 Gyr (above).
- Giacalone et al. 2022 treat an A-type star's "typical 1-Gyr main sequence
  lifetime" (abstract): the age of a hot Neptune is bounded by its host's
  lifetime, so a host-mass bound (§ 1) bounds the age too.

No age bound is justified by the sources: the ages of the observed sample
span the whole range a star of 0.1 to 1.4 M⊙ can have.

## 6. What the engine may do

Context from the census of seeds 1 to 16 (given in the task): the five
seeds that come out a hot-Neptune class around hosts of 1.69 to 4.94 M⊙
(seeds 5, 6, 8, 13, 16) all get 3145 to 117566 F⊕, above the observed
maximum of about 2400 F⊕ (§ 2) and, for four of them, host masses (2.0 to
4.9 M⊙) where no Neptune of 2 to 8 days is known (§ 1). The four that fit
the real population (seeds 3, 10, 14, 15: 5 to 292 F⊕, hosts 0.13 to 1.13
M⊙) are the ones that look like GJ 436 b. The seeds that fail to give the class
have 340 to 3600 F⊕ (2, 4, 7, 11, hosts 0.89 to 1.24 M⊙: the planet is
stripped or drawn a giant) or 2×10^5 to 4×10^5 F⊕ (1, 12, hosts 4.9 and 7.2
M⊙).

| Option | Value | Source or status |
| --- | --- | --- |
| Host classes | `HOST_CLASSES`: ("hot-neptune", 4): M, K, G and F (up to 1.61 M⊙, `CLASS_BOUNDS`) | Counted (§ 1): the host of every hot Neptune of 2 to 8 d in the archive is 1.49 M⊙ or less (1.37 for measured masses); Giacalone et al. 2022 Sect. 5: Neptune-size planets within 0.1 AU of A-type stars "are rare". No paper gives the F limit: it is the class that contains the observed maximum. A calibration of the bound, from a count. |
| Host classes, stricter | 3 (M, K, G, up to 1.06 M⊙) as super-earth | Would drop 11 of the 116 measured hot Neptunes (the 1.2 to 1.6 M⊙ bin) that do exist; not needed by the data. |
| Insolation upper cap | 2000 F⊕ (alternatives: 830 F⊕ for FGK) | Osborn et al. 2026: the desert opens at 830.7 ±0.1 F⊕ around FGK stars; Lundkvist et al. 2016: 650 F⊕ for 2.2 to 3.8 R⊕. The archive shows planets above both (15 of 115 measured above 650 F⊕, 1 above 2000), so the desert is a deficit, not a wall: a cap at the observed maximum is a count (calibration); a cap at 830 F⊕ is sourced but excludes 12 real ones. For the Sun, 2 d is 1034 F⊕. |
| Insolation lower bound | none | The archive goes down to 3.7 F⊕ (LHS 3154 b); the lowest Osborn M dwarf boundary is 57.8 F⊕, but those planets exist below it. No bound is justified. |
| Period or flux band | keep 2 to 8 d (legacy) and add the flux cap, or replace by a flux band | Sourced only as a pair: Castro-González et al. 2024 put the ridge at 3.2 to 5.7 d and the desert's Neptunian edge at 2.95 d for FGK-like Kepler hosts; Osborn et al. 2026 find the ridge at 2.2 ±1.0 d for M dwarfs (not significantly different). Keep 2 to 8 d; the data support the period range on both sides of 3 d. |
| Period lower limit | 2 d unchanged | Szabó & Kiss 2011: none under 2.5 d at the time; Castro-González 2024: the desert is under 2.95 d for 4.1 to 8.3 R⊕. Planets under 2 d exist (LTT 9779 b, TOI-849 b) but are called ultra-hot: out of the archetype. |
| Mass range | 10 to 30 M⊕ unchanged | Data (§ 3): the measured sample is 63 / 37 / 16 in 10-20 / 20-30 / 30-40 M⊕; GJ 436 b is 22 M⊕, LTT 9779 b 29 M⊕. No reason to shrink it to 10 to 20 M⊕, which would drop 46 % of real Neptunes. The issue is the engine's switch to a gas giant from 20 M⊕, a separate question. |
| Eccentricity | draw in (0, 0.3] (or 0 to 0.3) | Castro-González et al. 2024 Sect. 5 (citing Correia et al. 2020, not read): Neptunes at the desert edge have "e ⪅ 0.3"; archive: 105 of 112 at or below 0.3, median 0.05. GJ 436 b 0.16 ±0.02 (Maness et al. 2007). The shape of the draw (uniform, Rayleigh) is not in any paper read: a calibration against the archive count (median 0.05, 90th percentile 0.24). Seeds 1, 2, 7 drew 0.51 to 0.52, outside the observed 90th percentile. |
| Eccentricity, free (today) | no bound | No source for e above 0.3 apart from the 7 archive planets (0.34 to 0.58). |
| Age | none | § 5: no source; the host-mass bound is enough. |
| Mass-radius structure of 20 to 30 M⊕ | not part of the archetype | See § 3: observed 20 to 30 M⊕ planets are 4 to 5 R⊕; whether to draw them as ice giants of 20 to 30 M⊕ is the interior model's call (Thorngren et al. 2016, Helled et al. 2011, already cited in the reference page). Worth its own issue. |

What would be a calibration, because no paper gives it:

1. The upper host mass (F class, 1.61 M⊙): from the observed maximum host
   mass of 1.49 M⊙, plus the model of Giacalone et al. 2022 for A-type
   stars.
2. The insolation cap, if set at the observed maximum instead of the
   830 F⊕ of Osborn et al.
3. The shape of the eccentricity draw.

What is sourced: the 0.3 limit on e (via Castro-González et al. 2024), the
830 F⊕ and 58 F⊕ desert openings (Osborn et al. 2026), the 650 F⊕ box
(Lundkvist et al. 2016), the ridge 3.2 to 5.7 d (Castro-González et al.
2024), the 10 to 30 M⊕ range (count of the archive, GJ 436 b, LTT 9779 b).

## 7. The flux cap weighed for issue #1111

After #1100 and #1108, seed 1 of 16 still ended a lava world: a 15 M⊕
planet at 3065 F⊕ around a 1.37 M⊙ host of 6730 K, its envelope
stripped by the XUV escape. On main 51ebd010 (system engine 50), seeds
1 to 200 of `--archetype hot-neptune=1` gave 189 hot Neptunes, 7 lava
worlds, 3 runaway greenhouses and 1 steam world. The failures were
placed at 499 to 3873 F⊕ and weighed 10.0 to 15.8 M⊕.

The cap read: Osborn et al. 2026 (A&A, arXiv:2603.12345, Sect. 6,
p. 19), read in the paper: "we estimate the instellation at which the
desert opens to be 830.7 ±0.1 S⊕ around FGK stars compared to 57.8 ±0.2
S⊕ around M dwarfs", M dwarfs being hosts under 3900 K (Sect. 6). They
add that "present day bolometric instellation is not the main driver of
the location of the desert": the XUV history is.

Checked on the 200 seeds (our arithmetic, the cap's period from the
host's luminosity and mass by Kepler's law):

- 6 of the 11 failures were placed above the cap; the other 5 (499 to
  681 F⊕, 10.0 to 13.0 M⊕) were stripped under it.
- Around 15 hosts of 200 (bright F hosts), the cap's period lies past
  the archetype's 8 days (17.7 d for a 1.59 M⊙ host of 20 L⊙), so the
  asked planet would find no orbit; 9 with the band widened to the
  class's 10 days.
- No M-dwarf host put its planet above 57.8 S⊕.

Decision (user, 2026-12-08): no cap. An asked `hot-neptune` spends a
try whose planet ends another class (`KEPT_CLASSES`,
`crates/system/src/archetype.rs`), and is refused with `NoRoom` once its
20 tries are spent. With system engine 51 the 200 seeds all end hot
Neptunes, none refused. Hot Neptunes kept around hosts at or above
7200 K, which emit no XUV in the engine, reach 7619 F⊕, above the
archive's highest (§ 2): a question of the XUV model, left to
[#497](https://github.com/cyboooooorg/map-generator/issues/497).

## Searched and not found

- A paper that states the host-star mass or spectral-type range of hot
  Neptunes of 10 to 30 M⊕ at 2 to 8 days. Only the Szabó & Kálmán
  60 %/10 % temperature statement (second hand) and the counts of § 0.
- A published insolation limit above which no Neptune of 10 to 30 M⊕
  survives at 2 to 8 days, as opposed to 2.2 to 3.8 R⊕ (Lundkvist) or the
  desert opening (Osborn).
- A tidal circularisation time for a Neptune of 10 to 30 M⊕ at 2 to 8
  days with a Q′ taken from a measurement.
- A paper that says hot Neptunes of the desert are young or old.

## Not accessed

- Correia, Bourrier & Delisle 2020 (A&A 635, A37): its arXiv number could
  not be found (the arXiv search by title and author returned nothing; the
  API was rate-limited); known only from Castro-González et al. 2024 and
  2026.
- Szabó & Kálmán 2019; Bourrier et al. 2023 (the savanna); Jenkins et al.
  2020 (LTT 9779 b); Armstrong et al. 2020 (TOI-849 b); Trifonov et al.
  2018, Bean et al. 2008 and Lanotte et al. 2014 (GJ 436 b); Hallatt & Lee
  2022; Kanodia et al. 2021; Powers et al. 2023. Their values appear only
  as quoted by a paper listed in "Sources", or from the archive.
- The published A&A and MNRAS versions: every quote is from the arXiv
  version (so page numbers are those of the arXiv PDF).

## Sources

- Castro-González, A., Bourrier, V., Lillo-Box, J., Delisle, J.-B.,
  Armstrong, D. J., Barrado, D. & Correia, A. C. M. 2024, "Mapping the
  exo-Neptunian landscape. A ridge between the desert and savanna", A&A
  arXiv:2409.10517 (A&A, accepted 4 August 2024; volume and page not checked).
- Castro-González, A. 2026, "The Neptunian ridge through the lens of
  TESS", A&A (Letter), arXiv:2611.03643v2.
- Castro-González, A. et al. 2026, "The Neptunian ridge as a natural
  outcome of high-eccentricity tidal migration", arXiv:2604.16300.
- Fernández Fernández, J., Wheatley, P. J., King, G. W. & Jenkins, J. S.
  2023, "Survival in the Neptune desert: LTT 9779 b kept its atmosphere
  thanks to an unusually X-ray faint host star", MNRAS, arXiv:2310.13171.
- Giacalone, S. et al. 2022, "HD 56414 b: A Warm Neptune Transiting an
  A-type Star", ApJL, arXiv:2208.06396.
- Lundkvist, M. S. et al. 2016, "Hot super-Earths stripped by their host
  stars", Nature Communications, arXiv:1604.05220 (volume and article number not
  checked).
- Maness, H. L., Marcy, G. W., Ford, E. B., Hauschildt, P. H., Shreve, A.
  T., Basri, G. B., Butler, R. P. & Vogt, S. S. 2007, "The M Dwarf GJ 436
  and its Neptune-Mass Planet", PASP 2007, arXiv:astro-ph/0608260 (volume and
  page not checked).
- Mazeh, T., Holczer, T. & Faigler, S. 2016, "Dearth of short-period
  Neptunian exoplanets: a desert in period-mass and period-radius planes",
  A&A 589, A75, arXiv:1602.07843.
- Osborn, A. et al. 2026, "Confirmation of the hot super-Neptune TOI-672 b
  with NIRPS and HARPS. Insights into the Neptunian desert around M
  dwarfs", A&A, arXiv:2603.12345v1.
- Owen, J. E. & Lai, D. 2018, "Photoevaporation and high-eccentricity
  migration created the sub-Jovian desert", MNRAS, doi:10.1093/mnras/sty1760,
  arXiv:1807.00012.
- Szabó, Gy. M. & Kiss, L. L. 2011, "A short-period censor of sub-Jupiter
  mass exoplanets with low density", ApJ 2011 (L44, as recalled, not checked), arXiv:1012.4791.
- NASA Exoplanet Archive, table `pscomppars`, TAP query of 2026-12-08
  (§ 0), <https://exoplanetarchive.ipac.caltech.edu/> (counts only).
