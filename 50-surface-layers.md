# Study: surface layers of the map (issue #862)

Issue: [#862](https://github.com/cyboooooorg/map-generator/issues/862)
(W4b), the surface layers of the map: what fills the seas, seasonal
snow, the ground's material and the vegetation cover. Track T0
([#602](https://github.com/cyboooooorg/map-generator/issues/602)); it
builds on W4a ([#861](https://github.com/cyboooooorg/map-generator/issues/861),
study 48). Sand is split off to
[#924](https://github.com/cyboooooorg/map-generator/issues/924), CO₂
frost to [#818](https://github.com/cyboooooorg/map-generator/issues/818).
Reference page:
[What covers the ground: rock, soil, ice, snow or plants?](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/surface-layers.md).

## Purpose and method

The map has a relief (W2) and a climate (W3, W4a): every cell has a
height, a temperature and a precipitation in twelve season steps, and
the statistics of W4a. Issue #862 asks for the layers a reader expects
on top: what liquid fills the sea, where snow lies and for how long,
whether the ground is ice, bare rock, regolith, soil or salt, and how
much of it plants cover. No legacy biome is ported (architecture design,
"Surface layers").

Method:

1. For each layer, search the literature for a law that reads what the
   map has (relief, monthly climate, the planet's state on the
   timeline), and read it in the source.
2. Where no published law exists, fit one on open data (vegetation
   against aridity, § 4.2) or mark the value as a calibration (§ 6).
3. Put the choices to the user (2026-12-02 and 2026-12-03), then write
   down the rules W4b implements (§ 8).

Every claim below says what it rests on. A claim seen only in a
search-engine summary, not in the document, is marked as such, and
nothing in the rules relies on it.

## 1. Surface liquid

The timeline already says what fills the oceans: `SurfaceLiquid.kind`,
one of water, hydrocarbons, nitrogen or lava (`timeline::planet`,
`LiquidKind`). The map's sea mask (W2) says where the sea is. The layer
copies the kind onto the sea cells and stores 0 on land. No science is
involved: it is the timeline's value laid on the mask.

## 2. Seasonal snow and perennial ice

### 2.1 What a monthly model can do

The map has twelve steps, each the mean of a twelfth of the orbit. A
snowpack must be stepped through them.

- **McCabe & Markstrom (2007)**, USGS monthly water balance model, read.
  Precipitation is all snow below a threshold, all rain above another,
  with a linear ramp between: "Within the range defined by Tsnow and
  Train, the amount of precipitation that is snow decreases linearly
  from 100 percent to 0 percent". Melt takes a fraction of the pack each
  month, capped: "meltmax is often set to 0.5". Its equations are images
  in the PDF and were not read as equations. Being a fraction of the
  store, the melt never empties a pack in a finite number of steps, so
  the model cannot count snow-free time. Not used.
- **Bartolini, Allamano, Laio & Claps (2011)**, HESS 15, 1661, read
  (pp. 1663-1664, Eqs. 2-8). The pack follows
  "SWEj = SWEj-1 - Mact,j + NTj.Pj": new snow is "the precipitation Pj
  fallen during the fraction of month with negative temperatures NTj".
  The within-month temperature is spread: "a constant temperature
  within the month is inappropriate to describe the processes of snow
  accumulation and melting"; "the average daily temperature T is
  assumed to follow a logistic distribution" (Eq. 2), of mean µj and
  scale sj "directly related to the standard deviation of the daily
  temperature within the month, σj" by sj = (√3/π)·σj (Eq. 3), with
  "σj = σ ... σ will be treated as a model parameter to be calibrated".
  The cold share is "computed as the probability to have T < 0 °C"
  (Eq. 4), NTj = 1/(1 + e^(µj/s)) (the PDF text of the equation is
  garbled; this is the logistic's cumulative at 0); "During this time,
  precipitation falls as snow". Potential melt "is modelled as a
  parabolic function of temperature, Mpot,j = c.(T+j)^2.PTj" (Eq. 6),
  with PTj = 1 - NTj, "where c is a coefficient expressing the melting
  rate ... (T+j)^2, which is used as a proxy for melting energy, is the
  squared average temperature (conditional above zero)", Eq. 7:
  the integral of T² p over (0, ∞) divided by the integral of p over
  (0, ∞), closed form with the dilogarithm Li2. It is the mean of T²
  over the positive part, not the square of the mean; times PTj it is
  the expectation E[(T+)²] of the whole distribution, which is
  c·∫0^∞ T² p dT. "Mact,j" is the potential melt if the pack "is
  sufficient to sustain snowmelt", else the pack (Eq. 8). There is no
  melt threshold other than 0 °C. Eq. 6 carries no days: with c in
  mm/°C² day it is a rate per day, and a step's melt is the rate times
  its days (our reading; the paper is monthly). Values (Sect. 3.1): "the
  standard deviation of daily temperature σ is assumed to be 3 °C and
  the melting rate c is set to 0.7 mm/°C² day, corresponding, for
  T+j = 5 °C, to a melt factor of 3.5 mm/°C day"; the regional
  calibration over 39 basins gives "σ = 3 °C and c = 0.22 mm/°C² day",
  smaller than the reference 0.7 because the time scale is monthly; one
  basin's global minimum was c = 0.1 and σ = 2 °C. "The calibration
  grid varies σ between 1 and 10 °C". The paper has no worked number of
  its own. Computed from Eq. 2: at µ = 0, σ = 3 °C, N = 1/2 and
  E[T² | T > 0] = σ² = 9 °C², so 30 days at c = 0.7 melt
  0.7 × 9 × 0.5 × 30 = 94.5 mm; at µ = 5 °C, 708 mm. The spread is
  logistic, not normal. Validated on the runoff of 40 Alpine catchments, not on
  snow duration.

No monthly model validated on the duration of snow cover was found.

### 2.2 The rule

The pack is stepped through the twelve steps with Bartolini et al.'s
equations, c = 0.22 mm °C⁻² day⁻¹ and σ = 3 °C (their regional
calibration, Sect. 4.2; user, 2026-12-03, over the reference case's
0.7), spun up over two years so the first
year does not start bare. A step's melt is the rate times the step's
length in days, so a step of another planet's year melts in proportion
to its duration. Snow is water snow only: the layer needs the water
cycle (a world without one has no precipitation, as in W4a).

The map stores the number of days per year the ground holds snow, a
statistic stored exactly, like `climate.warm-season`.

A cell whose pack is never emptied by melt and sublimation (§ 2.5) is
not seasonal snow: it is perennial ice, and its material is ice
(§ 3.1).

### 2.3 Cross-check: the climate at the equilibrium line

Ohmura, Kasser & Funk (1992), read, fit the annual precipitation P at
the equilibrium line of 70 glaciers against the summer temperature T of
the free atmosphere at that height: "P = a + bT + cT2, whereby a = 645,
b = 296 and c = 9, and P and T are in mm w.e. and C, respectively. The
standard error of estimate is 200 mm w.e." T is the mean of the three
summer months in the free air, not the ground's. The reference page
uses it to check where the rule's perennial ice begins; it is not a
second code path.

### 2.4 CO₂ frost

Mars's seasonal caps are CO₂ deposited from the air: "The seasonal
polar caps extend to latitudes of 50 [deg] in the middle of polar
winter" (Hu, Cahoy & Zuber 2012, read, citing Kieffer et al. 2000 and
Kieffer & Titus 2001). A rule from the step's temperature and the
CO₂ frost pressure (`science::volatiles::co2_frost_pressure`) would
need the zonal profile to carry the caps first; that is #818, and this
layer leaves CO₂ frost to it.

### 2.5 Sublimation of the pack (issue #979)

Issue: [#979](https://github.com/cyboooooorg/map-generator/issues/979).
The rule of § 2.2 calls a cell perennial when its pack ends the year
larger than it started. Below 0 °C nothing melts, and the pack had no
other loss, so any snowfall made ice: in the W4b oracle (develop
9e31c72f, seeds 1-12), 10 Mars-like bodies of 12 had ice on 99 % of
their land or more; legacy-final had none. The climate engine snows
about 0.2 to 150 mm of water a year on them (7e-9 to 4.7e-6
kg m⁻² s⁻¹ of `climate.precipitation.mean`; about 0.7 mm on seed 1).
Issue #936 had set a sublimation term aside (2026-12-04) because the surface
layers' η·A/L was 7-100× above Mars's measured rates.

#### What Mars receives

1 pr-µm = 1 g m⁻² = 1 µm of liquid water ("1 pr-µm = 1 g m−2", Spiga
et al. 2017).

- Global annual mean water vapour column: 13 pr-µm. Smith (2002), TES:
  "The annually-averaged total amount of water vapor is ...
  1.9x10^15 g (equivalent to ... 13 pr-µm) for ... the entire globe";
  read (NTRS preprint).
- Column in fall and winter at middle and high latitudes: below
  5 pr-µm (Smith 2002, read).
- Ice in a night cloud over Phoenix (68° N): "the amount of ice water
  integrated in the vertical ... is 1.9 g m−2", sublimated in the
  morning (Whiteway et al. 2009, read).
- Frost at Viking Lander 2 (48° N): "almost continuous early frost
  10–20 µm thick, and later patchy frost probably 100–200 µm thick"
  (Svitek & Murray 1990 as quoted by Schorghofer 2020, § 4; read in
  Schorghofer).
- Net accumulation of the north polar layered deposits: 0.55 mm a⁻¹ of
  ice and dust (Hvidberg et al. 2012, abstract only).
- Present ice budget of the LMD GCM: the north cap accumulates above
  80° N; "in southern polar regions, ice is accumulating at a rate of
  0.5 mm per year" (Navarro et al. 2014, read, arXiv 1310.1010).
- Where ice lasts: "ice is unstable outside polar regions" (Naar et al.
  2023, read).

No published annual snowfall per m² was found. Reading the table, the
real deposition away from the poles is seasonal frost of tens to
hundreds of µm that sublimates every year, and the net accumulation is
of the order of 0.5 mm a year at the poles only. The engine's 0.2 to
150 mm a year is 20 to 10⁴ times the mid-latitude deposition. That is
filed as [#983](https://github.com/cyboooooorg/map-generator/issues/983)
(option c below).

#### Three options

- **(a) A sublimation term in the pack.** The physics that is missing:
  on Mars the seasonal frost goes back to the air by sublimation, not
  by melting.
- **(b) A minimum net accumulation for perennial ice.** No source gives
  one. Dome C keeps an ice sheet with about 25 mm a year, so a
  threshold would have to be below it, and the wetter Mars-like bodies
  would stay ice. Ohmura, Kasser & Funk's equilibrium line (§ 2.3)
  gives about 15 m a year at −60 °C, far outside its data. Not used.
- **(c) The snowfall itself is too high** (#983). True, but without an
  ablation term even 10 µm a year makes ice, so it cannot fix #979
  alone; and #973 finds the evaporation limit about 20× too low on
  Mars, so where the engine's water comes from is a study of its own.

Decision (user, 2026-12-05): (a).

#### The law

Free convection over a horizontal surface, the law used for exposed
ice on Mars since Ingersoll (1970). Schorghofer (2020, ApJ 890, 49),
read, writes the vapour flux as

$$
E = C\, D \left(\frac{\Delta\rho}{\rho}\,\frac{g}{\nu^2}\right)^{1/3}
\left(\frac{\nu}{D}\right)^{1/3} \Delta\rho_w
$$

(his Eq. 19, with $\mathrm{Sh} = C\,\mathrm{Gr}^{1/3}\mathrm{Sc}^{1/3}$,
Eq. 15), where $D$ is the diffusivity of water vapour in the air, $\nu$
the kinematic viscosity, $g$ the gravity, $\Delta\rho_w$ the vapour
density at the surface minus far away, and the buoyancy of humid air
(Eq. 18)

$$
\frac{\Delta\rho}{\rho} = \frac{(M - M_w)\, p_w}{M p_0 - (M - M_w)\, p_w}
$$

with $M$ the air's molar mass, $M_w$ water's, $p_w$ the vapour
pressure over the ice and $p_0$ the surface pressure. The length scale
of the surface cancels.

Eq. 18 stays finite as $p_w \to p_0$, but "in the limit p_w → p_0, the
sublimation rate must diverge", so Schorghofer rewrites it (his § 2.3,
read in the journal PDF):

$$
\frac{\Delta\rho}{\rho} = \frac{p_w}{p_0 - p_w}
\left(1 - \frac{M_w}{M_1}\right) \qquad (29)
$$

"which gives almost identical results for small p_w, but diverges at
p_w = p_0, as desired", and adopts

$$
E_c = 0.14\, D_m (\rho_w - \rho_\infty)
\left[\frac{g}{\nu^2}\,\frac{p_w}{p_0 - p_w}
\left(1 - \frac{M_w}{M_1}\right) \cos\theta\right]^{1/3}
\mathrm{Sc}^{1/3} \qquad (30)
$$

"the proposed new parameterization", with $M_1$ the air's molar mass,
$\rho_\infty$ the vapour density of the air and θ the slope. The map
uses Eq. 30 on a flat surface ($\cos\theta = 1$) into a dry air
($\rho_\infty = 0$) (user, 2026-12-05, after the branch's review; the
first version used Eq. 18 and jumped to unbounded at $p_w = p_0$). At
small $p_w$, Eq. 29 is $(1 - M_w/M)\, p_w / p_0$, Eq. 18's limit.

His Table 2 compares the prefactors: Ingersoll
(1970) 0.17, from Jakob (1949), "It is unclear how the factor 0.17 was
derived"; Fujii & Imura (1972) 0.13; Mills (2001) 0.14, "used in
Dundas & Byrne (2010)"; Hecht (2002) 0.15 Sc^(1/3); Incropera et al.
(2007) 0.15. "In this work we adopt C = 0.14." So does the map
(decision, user, 2026-12-05). With Sc ≈ 0.6, $C\,\mathrm{Sc}^{1/3}$
≈ 0.12 for H₂O in CO₂, "lower than the 0.17 used by Ingersoll".

- **Dry far field.** $\Delta\rho_w$ is the saturation vapour density
  over ice at the step's temperature, as Ingersoll's "surroundings ...
  almost completely dry" (his Eq. 2). Mars's air holds about 0.13 Pa of
  vapour (Schorghofer & Aharonson 2005, from TES), against 0.7 Pa over
  ice at 210 K: the dry far field overstates the flux by about a fifth
  there, and keeps sublimating near 198 K where real ice is in balance.
- **No thermal buoyancy.** Eq. 17's temperature-driven term needs the
  ice colder or warmer than the air; the map has one temperature per
  cell and step.
- **Air lighter than vapour.** When $M < M_w$ (an air of CH₄ or NH₃),
  Eq. 18 is negative: the humid air is stably stratified and there is
  no free convection. The flux is zero.
- **Vapour pressure at the total pressure.** "In the limit p_w → p_0,
  the sublimation rate must diverge" (Schorghofer 2020, § 2.3): Eq. 30
  grows without bound as $p_w$ nears $p_0$, and at and beyond
  $p_w \geq p_0$ (zero pressure included) the ice boils and the pack
  sublimates whole.
- **No dry gas.** An air of vapour alone above $p_w$ is supersaturated
  over the ice: nothing sublimates, the flux is zero (user,
  2026-12-05).
- **Only the cold share.** Above 0 °C the pack melts (§ 2.1). The
  step's sublimation is the expectation of $E$ over the days below
  0 °C of the step's logistic temperature (σ = 3 °C), as the melt is
  over the days above: $\int_{-\infty}^{0} E(T)\,p(T)\,dT$ times the
  step's length.

#### Transport properties

**Viscosity of each gas.** The first-order Chapman-Enskog viscosity,
"η × 10⁶ = 26.693 √(MT) / (σ² Ω^(2,2)\*)" (Svehla 1962, Eq. 1, read; in
micropoise, M in g/mol, T in K, σ in Å), with Neufeld, Janzen & Aziz's
collision integral "Ω = [A(T\*)^−B] + C[exp(−DT\*)] + E[exp(−FT\*)] ...
A = 1.16145, B = 0.14874, C = 0.52487, D = 0.77320, E = 2.16178, and
F = 2.43787 ... applicable from 0.3 ≤ T\* ≤ 100 with an average
deviation of only 0.064%" (Poling, Prausnitz & O'Connell 2001, Eq.
9-4.3, read), T\* = T / (ε/k). The Lennard-Jones parameters are Svehla's
Table I(a), read, each a "Least-squares fit of experimental viscosity
data" (method 1); Poling et al. use the same values (their Example
11-1 for N₂ and CO₂).

| Gas | M (g/mol) | σ (Å) | ε/k (K) | Fuller volume |
| --- | --- | --- | --- | --- |
| N₂ | 28.0134 | 3.798 | 71.4 | 18.5 |
| CO₂ | 44.0095 | 3.941 | 195.2 | 26.9 |
| H₂O | 18.0153 | 2.641 | 809.1 | 13.1 |
| CH₄ | 16.0425 | 3.758 | 148.6 | 25.14 (C + 4 H) |
| NH₃ | 17.0305 | 2.900 | 558.3 | 20.7 |
| SO₂ | 64.0638 | 4.112 | 335.4 | 41.8 |
| O₂ | 31.9988 | 3.467 | 106.7 | 16.3 |
| Ar | 39.948 | 3.542 | 93.3 | 16.2 |

**Viscosity of the air.** Wilke (1950), read, as Poling Eqs. 9-5.13 to
9-5.15: $\eta_m = \sum_i y_i \eta_i / \sum_j y_j \phi_{ij}$,
$\phi_{ij} = [1 + (\eta_i/\eta_j)^{1/2}(M_j/M_i)^{1/4}]^2 / [8(1 +
M_i/M_j)]^{1/2}$. Wilke "compared values with data on 17 binary systems
and reported an average deviation of less than 1%" (Poling). Then
$\nu = \eta_m / \rho$.

**Diffusivity of vapour in each gas.**

- N₂ and CO₂: Burgess (2024, NIST TN 2279), read, fits
  $\ln D = A + B/T + C \ln T$ (cm² s⁻¹ at 101.325 kPa) to Hellmann's
  (2019) first-principles values: H₂O-N₂ A = −10.324, B = −84.181,
  C = 1.620 (150-2000 K); H₂O-CO₂ A = −10.298, B = −180.060,
  C = 1.597 (250-2000 K); 2-3 %. D scales as 1/p.
- O₂ and Ar: N₂'s fit. Fuller's correlation puts H₂O-Ar within 1.6 % of
  H₂O-N₂ at 273 K (computed).
- CH₄, NH₃, SO₂: no pair data was found. Fuller, Schettler & Giddings
  (1966), read, as Poling Eq. 11-4.4: $D = 0.00143\,T^{1.75} /
  [P\,M_{AB}^{1/2}(\Sigma_v{}_A^{1/3} + \Sigma_v{}_B^{1/3})^2]$ (cm² s⁻¹,
  bar, $M_{AB} = 2[1/M_A + 1/M_B]^{-1}$), "average absolute error of
  about 4%", volumes of Table 11-1. Used as a ratio to the nearest
  fitted pair (N₂ for CH₄ and NH₃, CO₂ for SO₂): Fuller overstates
  H₂O-CO₂ by 27 % at 298 K and 60 % at 200 K against Burgess, so the
  ratio is the safer use.
- In the air: Blanc's law for a dilute component, $1/D_{im} =
  \sum_j x_j / D_{ij}$ (Poling Eq. 11-7.4, read; Blanc 1908, read).

Checks against references (computed with the laws above):

| Quantity | Laws above | Reference |
| --- | --- | --- |
| η N₂, 300 K | 17.69 µPa s | 17.88 (Lemmon & Jacobsen 2004) |
| η CO₂, 300 K | 15.18 µPa s | 15.02 at 0.1 MPa (Fenghour, Wakeham & Vesovic 1998, Appendix IV) |
| η air (Wilke), 300 K | 18.35 µPa s | 18.52 (Lemmon & Jacobsen 2004) |

#### Orders of magnitude

Computed with the law and the properties above, the vapour pressure
over ice of Wagner et al. (2011), the map's
`science::water::sublimation_pressure`:

| Case | Without spread | Logistic, σ = 3 °C |
| --- | --- | --- |
| Mars, 610 Pa, 200 K | 0.15 mm per Mars year | 0.18 |
| Mars, 610 Pa, 210 K | 1.05 | 1.22 |
| Mars, 610 Pa, 220 K | 6.2 | 7.0 |
| Earth air, −30 °C | 0.014 mm a day | 0.015 |
| Earth air, −10 °C | 0.17 mm a day | 0.18 |

Measured, for comparison:

- Earth: "Mean surface sublimation rates range from 0.08–0.15 mm d−1
  and 15–27 mm yr−1 at the six sites" of tundra and taiga in Alaska,
  "21 % of the measured solid precipitation" (Stockert, Euskirchen &
  Stuefer 2025, abstract read), with wind and humid air.
- Mars, laboratory: pure ice at −15 °C in CO₂ at Mars pressure,
  $E = 0.68 + 0.025\,V$ mm h⁻¹ (Chittenden et al. 2008, abstract only);
  the law at −15 °C, 700 Pa of CO₂ and Earth gravity gives 0.12 mm h⁻¹,
  5.6× lower. Zero-wind rates "4-10 times higher than predicted by
  theory" (Chittenden et al., abstract only); Douglas & Mellon (2019),
  read, measure wedge ice in a permafrost tunnel sublimating about 4×
  faster than their free-convection model.

So without wind and the diurnal cycle the law is low: no wind (forced
convection, which dominates on Earth, and on Mars above about 2 m/s
according to Naar et al. 2026, citing Hecht 2002), no diurnal cycle
(sublimation rises about 6× from 210 to 220 K, and Mars's days swing
tens of K), and below the few laboratory measurements. Its dry far
field errs the other way near the frost point: about a fifth too high
at 210 K on Mars, and still sublimating near 198 K where real ice is in
balance (above). It is a lower bound for wind and the diurnal cycle,
not near the frost point: a bound neither way. No factor is fitted to
those two measurements (decision, user, 2026-12-05).

**What it will do on the map.** A Mars-like cell averaging 210 K loses
about 1 mm a Mars year; one at 220 K, about 7 mm. The engine's snowfall
there is 0.2 to 150 mm a year: the driest bodies lose their ice outside
the cold latitudes, the wetter ones keep it until #983 brings the
snowfall down. On Earth, the ice sheets (−30 to −50 °C, 25 to 300 mm
of snow a year) lose under 6 mm a year and stay; the census's
perennial ice (21.0 % of land against 12.5 %) may fall a little.

#### Departures

- No wind, no diurnal cycle, dry far field (above).
- Below about 10 Pa the mean free path nears the boundary layer's
  scale and the continuum laws fail; above a few tens of bars the
  gases are dense and the dilute-gas viscosity and diffusivity
  understate. Both are outside the law and recorded as such.
- H₂O-CO₂ below 250 K extrapolates Burgess's fit.
- The Lennard-Jones model fits polar gases (H₂O, NH₃, SO₂) worse;
  they are minor gases of the map's atmospheres.

### 2.6 Snowfall on the Mars-like bodies (issue #983)

Issue: [#983](https://github.com/cyboooooorg/map-generator/issues/983).
§ 2.5 found the engine snowing 20 to 10⁴ times Mars's mid-latitude
deposition on its Mars-like bodies, and the coldest cells of the wettest
one (seed 6) getting 0.003 mm a year. This section finds where that
snow comes from, seed by seed, before any law is chosen.

#### Where the snow comes from

The chain, read in the code (main `fe45ee4a`):

1. The system engine's `water_cycle` (`science::energy_balance::moisture`)
   gives per band and step the evaporation `E`, the smaller of the
   Penman share `η A / L` and the bulk limit `ρ_a V [q*(T̄ + ΔT) −
   RH q*(T̄)]` (study 51), over every band as over a wet surface
   (study 44, O1), and `P − E` from the latent part of the energy
   transport, `F RH (dq*/dT)/(dh/dT)` (study 44 § 2).
2. The timeline carries `E` and `P − E`; `P = max(E + (P − E), 0)`.
3. The world spreads each band's `P` over its cells by the inland decay
   and the relief, keeping the band's mean (`world::climate::rain`).
   No cell's temperature or saturation enters.
4. The snowpack takes `P` times the snow share of the cell's step
   temperature, less the melt and the sublimation of § 2.5.

#### Measured, seed by seed

The system engine of main `fe45ee4a` (`map-generator system --seed N
--archetype mars-like=1`), the Mars-like planet of each seed, annual
means; the column is the water's partial pressure over gravity; the
residence time is the column over the global `E`; the transport is
`Σ|P − E| / ΣE` over the bands and steps.

| Seed | p_s (kPa) | T_s (K) | Rotation (h) | Column (pr-µm) | Sea share | Ice share | Global P (mm/a) | P in the band containing 47.5° (46.2-51.1°, mm/a) | Coldest band: T (K), P (mm/a) | Residence (d) | Transport / E |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 56.6 | 197 | 4.7 | 29.3 | 1.000 | 1.00 | 0.81 | 0.19 | 161, 0.035 | 13.2 | 0.9 % |
| 2 | 90.2 | 241 | 1.4 | 4900 | 0.014 | 0.08 | 106 | 20.6 | 189, 2.56 | 16.9 | 0.1 % |
| 3 | 6.98 | 194 | 1.8 | 11.6 | 0.163 | 0.87 | 0.94 | 0.86 | 169, 1.82 | 4.5 | 0.1 % |
| 4 | 18.9 | 193 | 4.2 | 18.1 | 1.000 | 1.00 | 0.55 | 0.30 | 164, 0.18 | 12.1 | 0.6 % |
| 5 | 128 | 232 | 5.5 | 1890 | 0.074 | 0.43 | 34.5 | 5.17 | 187, 0.44 | 20.1 | 2.0 % |
| 6 | 294 | 263 | 1.8 | 43800 | 0.002 | 0.00 | 152 | 8.1 | 187, 0.025 | 105 | 1.2 % |
| 7 | 3.09 | 216 | 4.0 | 319 | 0.029 | 0.13 | 11.5 | 9.84 | 190, 9.33 | 10.2 | 0.3 % |
| 8 | 31.5 | 191 | 2.4 | 6.27 | 0.294 | 1.00 | 0.74 | 0.65 | 163, 1.22 | 3.1 | 0.2 % |
| 9 | 3.5 | 218 | 3.6 | 454 | 0.014 | 0.06 | 17.6 | 16.8 | 192, 5.71 | 9.4 | 0.2 % |
| 10 | 0.90 | 201 | 2.2 | 41.9 | 0.133 | 0.58 | 1.76 | 1.49 | 177, 2.29 | 8.7 | 0.1 % |
| 11 | 8.36 | 188 | 7.1 | 7.91 | 1.000 | 1.00 | 0.43 | 0.39 | 164, 0.19 | 6.7 | 1.8 % |
| 12 | 0.74 | 200 | 3.0 | 36.9 | 0.123 | 0.57 | 1.84 | 1.73 | 177, 4.39 | 7.3 | 0.2 % |

Mars: 0.6 kPa, about 210 K, 24.6 h, 13 pr-µm (Smith 2002, § 2.5).

What the table shows (derived):

- **The archetype is not Mars.** The pressure spans 0.7 kPa to 2.9 bar
  and the mean temperature 188 to 263 K; seeds 1, 4, 8 and 11 are
  covered by ice, seeds 3, 10 and 12 by more than half. Only seeds 10
  and 12 have Mars's pressure. Seeds 2, 5 and 6 are thick, mild
  planets whose 8 to 21 mm a year near 47.5° compare with cold Earth
  climates, not with Mars.
- **The snow is the band's own evaporation falling back.** In every
  band `P/E` is 1.00 within 1-2 %: the transport moves 0.1 to 2 % of
  `E`. The snowfall is the gross exchange of each band with its air,
  not water brought from elsewhere.
- **Why the transport is so weak: the spin.** Every seed turns in 1.4
  to 7.1 h, a primordial spin with no tidal spin-down (#953). The
  energy balance's `D` goes with the period squared (Williams &
  Kasting 1997, #816), so it is 12 to 300 times below a 24.6 h Mars.
  The same holds on the earth-like reference (1.49 h, #949): its
  `|P − E|` is 0.7 % of `E` too, and #949 measured its transport
  about 50 times below the science tests' Earth profile.
- **The turnover is Earth's.** The vapour stays 3 to 20 days in the air
  (seed 6: 105), like Earth's 8.9 days (Trenberth 1998, as cited by
  van der Ent & Tuinenburg 2017, abstract read). On Mars, a GCM fitted to Viking
  moves "roughly 1.5 10^15 g of water ... backward and forward between
  the hemispheres each year" (Richardson & Wilson 2002, p. 7-11) out
  of a vapour load of "1-2 10^15 g" (p. 7-2): 10 pr-µm a year over the
  globe, a residence of 460 to 920 days (derived). On the thin seeds
  (3, 8, 10, 11, 12) the engine turns its air over 50 to 300 times
  faster.

#### Against what reference

- *Dry Mars.* The real Mars exposes ice on its caps only; the rest of
  its surface is dry. Its gross exchange per year is about 10 pr-µm
  of the globe (above), its net accumulation 0.5 mm a year at the
  poles (§ 2.5).
- *Exposed ice on Mars.* Per square metre of exposed ice, the summer
  sublimation is 43 to 62 µm of ice a sol (Naar et al. 2026; Dundas &
  Byrne 2010; study 51), so tens of mm over a Martian year: a planet
  covered by ice exchanges far more per square metre than Mars's
  globe does. The engine's 0.4 to 1.8 mm a year on its ice-covered
  thin seeds (1, 3, 4, 8, 10, 11, 12) is not above that; the bulk
  limit is itself 20 times too low on Mars (#973).
- *The cold end on Earth.* The accumulation of the Antarctic interior
  follows the saturation vapour pressure at the top of the inversion:
  "The saturation vapour pressure over ice was then calculated for
  this temperature ... sets an upper limit to the amount of vapour
  available for precipitation ... first suggested by Robin (1977)"
  (Fortuin & Oerlemans 1990, p. 80), with `T_f = 0.67 T_s + 88.9 K`
  (Jouzel & Merlivat 1984, as given by Fortuin & Oerlemans' Eq. 1). Ice cores and GCMs give
  "5±1% K⁻¹" (Frieler et al. 2015). Dome C receives about 25 mm w.e. a
  year at −54.5 °C (Stenni et al. 2016), Dome F 27.3 mm at −57.7 °C
  (Dittmann et al. 2016), 40 % of it clear-sky. Anchored on Dome C
  and scaled by the ice saturation pressure (Murphy & Koop 2005) at
  `T_f`: 0.15 mm a year at a 161 K surface, 0.75 at 177 K, 1.9 at
  187 K, 91 at 237 K (derived, Earth's air; a check, not a law for
  other air). Seed 6's coldest band (187 K) gets 0.025 mm, 75 times
  less; its 237 K band gets 7.6.

So the "20 to 10⁴" of § 2.5 mixes three cases:

1. **Dry land evaporating like the sea** (seeds 2, 5, 6, 7, 9: sea and
   ice under 45 %, often under 15 %). Their land evaporates `η A` or
   the bulk limit as if wet (study 44 O1); its rain is its own
   recycled evaporation. That is #824, the supply limit on land
   evaporation, still without a sourced law.
2. **Ice-covered thin planets** (1, 3, 4, 8, 10, 11, 12). Their gross
   exchange is not above what exposed ice does on Mars; they are icy
   worlds, not Mars. Their perennial ice is a matter of the ablation
   (§ 2.5, #990), not of the snowfall.
3. **The coldest cells get nothing** because nothing carries vapour to
   them: the fast spins leave no transport (#953), and the latent share
   of the transport, `RH (dq*/dT)/(dh/dT)`, vanishes in cold air. A
   real cold trap is fed by vapour carried from warmer air, as the
   inversion law above and the Mars GCMs say: "The downward flux ... is
   calculated from the vapor pressure difference between the lowest
   model level and the condensation point pressure" (Richardson &
   Wilson 2002, p. 7-5).

#### Against Earth's cold end, seed by seed

The inversion law above, anchored on Dome C (25 mm a year at
218.65 K) and scaled by the ice saturation pressure at `T_f`, against
the engine's `P` at the band's zonal mean temperature
`T̄ = (1 − f_W) T_L + f_W T_W` (derived; mm a year):

| Seed | T̄ at 47.5° (band 46.2-51.1°, K) | Engine | Law | Ratio | Coldest band T̄ (K) | Engine | Law | Ratio |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 185 | 0.19 | 1.54 | 0.12 | 161 | 0.035 | 0.15 | 0.23 |
| 2 | 223 | 20.6 | 34.8 | 0.59 | 189 | 2.56 | 2.25 | 1.1 |
| 3 | 185 | 0.86 | 1.61 | 0.53 | 169 | 1.82 | 0.33 | 5.6 |
| 4 | 183 | 0.30 | 1.35 | 0.22 | 164 | 0.18 | 0.20 | 0.89 |
| 5 | 217 | 5.17 | 21.5 | 0.24 | 187 | 0.44 | 1.91 | 0.23 |
| 6 | 237 | 8.1 | 92 | 0.088 | 187 | 0.025 | 1.89 | 0.013 |
| 7 | 207 | 9.84 | 10.2 | 0.96 | 190 | 9.33 | 2.41 | 3.9 |
| 8 | 181 | 0.65 | 1.11 | 0.59 | 163 | 1.22 | 0.18 | 6.7 |
| 9 | 209 | 16.8 | 12.2 | 1.4 | 192 | 5.71 | 2.83 | 2.0 |
| 10 | 193 | 1.49 | 3.12 | 0.48 | 177 | 2.29 | 0.75 | 3.1 |
| 11 | 180 | 0.39 | 0.98 | 0.40 | 164 | 0.19 | 0.20 | 0.96 |
| 12 | 192 | 1.73 | 3.05 | 0.57 | 177 | 4.39 | 0.75 | 5.9 |

In the band containing 47.5° the engine is at or below Earth's cold end on every seed
(0.09 to 1.4 times). Its coldest bands range from 0.013 to 6.7
times. The coldest band is the first of the two hemispheres' at the
lowest mean; the table is the output of the tier-3 census
`the_mars_like_snowfall_census` (#983), which takes the ice
saturation pressure from IAPWS (`science::water`), within 1 % of
Murphy & Koop's here. Measured against an Earth-like cold climate, the Mars-like
snowfall is not in excess; it is in excess only against the dry Mars,
whose surface has no sea and almost no exposed ice. The law is
Earth's, for air fed by an ocean, so this is a check, not a law
for other air.

#### What the supply limit (#824) would do

Budyko's curve, `E/P = [φ tanh(1/φ)(1 − e^(−φ))]^(1/2)`, `φ = E_p/P`
(Budyko 1974, as printed by Gerrits et al. 2009, Table 1, and Moussa
& Lhomme 2016, Table 1), holds "at mean annual scales" where the
storage term is zero (Greve et al. 2016, p. 2196). In a zonal band,
every drop evaporated falls back in the band (`P = E + (P − E)`), so
with a wet share `f` (sea and ice) evaporating `E_p` and the land on
Budyko's curve, the band's annual `P` solves `P = f E_p + (1 − f) P
B(E_p/P) + (P − E)`. With no transport (derived):

| `f` | 0.71 | 0.30 | 0.13 | 0.03 | 0.01 | 0.002 | 0 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `P / E_p` | 0.90 | 0.70 | 0.55 | 0.37 | 0.28 | 0.19 | 0 |

The arid end of the curve, `B ≈ 1 − 1/(6φ²)`, recycles almost all
of what the land receives, so a band with 0.2 % of sea still keeps a
fifth of its potential. On the dry seeds (2, 5, 6, 7, 9) the limit
would lower `P` 2 to 5 times. Since they are already at or below
Earth's cold end, that takes them further from it. On Earth (`f` ≈
0.71) it lowers the band evaporation by about a tenth, so
`AVAILABLE_SHARE` would be refit, and so would the vegetation fit,
whose PET uses the share (`AI_HALF`, `AI_SLOPE`). Observed land
`E/P` is 0.61 (Rodell et al. 2015, p. 8302: land P, E and runoff
"116 500 ± 5100, 70 600 ± 5000, and 45 900 ± 4400 km3 yr-1").
No paper applying Budyko's curve to latitude bands or season
steps was found.

#### The options

- **(a) Correct the precipitation or humidity law for thin, cold air.**
  No source gives `P(T, p_s)` or a humidity law for thin air (study
  44 § 1 and study 51 § 9, searched again here). The measured
  reference is one planet's GCM output (Richardson & Wilson 2002), so
  a change would be a calibration on Mars. Lowering `RH` raises the
  bulk deficit and the evaporation; #973 raises the limit by about 20
  on Mars. Each would raise the recycled snowfall, the opposite of
  #983. The part of (a) that physics supports is the supply: dry land
  evaporates what it receives, not what a sea would (#824). A
  Budyko-type bound, `E ≤ P` over land in the long run, is the
  supply's limit; its zonal and seasonal form and its shape parameter
  are not sourced yet (#824).
- **(b) A cold-trap deposition.** The law is sourced in its form
  (deposition where the air's vapour exceeds the saturation at the
  surface, Richardson & Wilson 2002; the inversion law on Earth,
  Fortuin & Oerlemans 1990), but it needs the vapour of the air that
  reaches the cold surface, which the engine has only through its
  transport, and the transport is almost nil while the spins are
  primordial (#953). Done in `world` alone, as a weight within the
  band, it can only move a band's snow, not bring any from warmer
  bands: and Earth's inversion law gives a cold cell less of its
  band's snow, not more.
- **(c) Both.**

Not found: a vapour residence time or a global annual deposition for
Mars stated in a paper (the 10 pr-µm and the 460-920 days are derived
from Richardson & Wilson's GCM); Montmessin et al. 2004 (not
retrieved); a column-times-mixing law for a cold trap (Jakosky 1983b's
1.4-4.1 10^14 g a year net loss to the south cap depends "mainly on the
vigor of atmospheric mixing", as cited by Richardson & Wilson, p. 7-2).

Decision (user, 2026-12-06): (a) through #824 first. The supply
limit's effect and the cold-end comparison above were measured after
that decision and submitted again to the user, who then decided
(2026-12-06): #983 is closed as diagnosed, with a tier-3 census of the
snowfall against Earth's cold end (`the_mars_like_snowfall_census`),
without a Mars-exchange line (the 10 µm a year is a GCM's output, not
a law to print against). #824 keeps its own priority, detached from
#983; the cold trap waits on #953.

## 3. Material

One class per cell, the dominant material: ice, regolith, rock, soil or
salt. Sand is deferred (§ 3.6) and keeps a reserved code.

### 3.1 Ice

The perennial pack of § 2.2: a pack never emptied by melt and
sublimation (§ 2.5).

### 3.2 Regolith

- **Airless bodies.** Bart (2025), PSJ 6, 36, read: "A fresh basalt
  unit or other new solid surface will have no regolith atop it. But a
  regolith will immediately start to develop as meteorites bombard the
  solid surface". On the Moon, "both younger and older lunar surfaces
  have median regolith depths ranging from about 3 to 9 m". A
  least-squares line of depth against age over 2-4 Gyr mare units
  "gives an equation of y= 1.45x + 0.724", but "the R2 value of this
  line is only 0.082": no usable law of thickness with age.
- **Mercury.** Joulaud et al. (CRPG page, read): "No correlation
  between regolith thickness and surface age can be established",
  median 4.6 m in the smooth plains and 3.7 m in the intercrater plains,
  one region.
- **Mars.** Fassett et al. (poster, NTRS, read; not peer reviewed):
  "unmantled bedrock exposures are more common on Mars than the Moon";
  "On Mars, the regolith in some locations is weathering-limited";
  "Some young terrains are very deeply buried by dust". The mantle is
  set by the transport of fines, not only by age.
- **Venus.** The EnVision proposal (arXiv 1703.09010, read) leaves open
  whether the lander images show "a surface weathering veneer on
  otherwise intact lava flows, or thick accumulations of aeolian or
  pyroclastic deposits".

Rule: on a body with no atmosphere, or an atmosphere without a water
cycle, the ground is regolith (unless it is ice, salt or young rock). A
world whose only liquid cycle is another liquid's, as a methane one,
gets regolith too: the divide is the water cycle, not any liquid cycle.
Under a water cycle, land whose every season step is at or below 0 °C
is regolith too (§ 3.4, #992, world engine 13).

### 3.3 Rock

Bart (2025) supports only that a fresh surface starts bare. No age was
found below which bare rock dominates a surface: Bart's data start at
2 Gyr, the lunar growth rates of about a metre per Gyr were seen only in
search summaries, Fassett et al.'s 0.8 m Gyr⁻¹ is a poster's
order of magnitude, and the classic texts (Shoemaker, Hörz, Quaide &
Oberbeck, McKay) were not obtained.

Venus gives the age scale of a resurfaced world. Kane et al. (2019,
arXiv 1908.02783, read): "only ~1000 impact craters are preserved on the
surface of Venus, yielding a remarkably young average age for the planet
of ~750 Ma (Schaber et al., 1992; McKinnon et al., 1997)". 0.75 Gyr is
the anchor for the calibrated age of the rule below; Schaber and
McKinnon were not read.

Rule (decided 2026-12-04): a terrain unit renewed by lava (`Episodic`,
`HeatPipe` or `TidalEpisode`) more recently than 0.75 Gyr is young
lava; `Plates` (sea floor), `Formation`, `IceLid`, `LiquidCycle` and
`VolatileIce` do not count. The age is a calibration (§ 6). The planet
gives the share of its surface that is young lava, and the map applies
that share to the land cells left, as if the unit spread evenly between
land and sea (calibration). The relief of W2 records no age of a lava
surface and no position of a unit, so the rock cells are taken in a
chosen order: cells with a cone (W2's volcano height above 0) by
height, then the rest by distance to the nearest cone, and on a body
with no cone by height, highest first (calibration, the order).

On Earth, bare bedrock is a matter of slope and erosion: "the percentage
of outcropping bedrock increases with catchment erosion rate"
(Dixon & von Blanckenburg 2012, read), and in southern California
"for hillslopes with mean hillslope angles greater than 35° there is a
strong positive relationship between the fraction of exposed bedrock
and mean hillslope angle" (Neely, DiBiase et al., preprint, read). Those
slopes are measured on 1 m LiDAR over catchments of about a square
kilometre, not on cells of about 15 km, so no slope rule is taken.

### 3.4 Soil

Land with a water cycle that is neither ice, rock nor salt. Dixon &
von Blanckenburg (2012) give the global soil production rates: "range
from 1 to 1300 t km-2 yr-1 ... median of 70 t km-2 yr-1 (equivalent to
27 mm ky-1)". No primary source was read for the conditions of
pedogenesis or for the planetary use of the word "soil" (only secondary
sources were seen); the first rule used the water cycle (not any liquid
cycle) as the divide between soil and regolith, a choice of the
project. Since #992 (below), soil also needs a season step above 0 °C.

#### Soil or regolith on a cold world (issue #992)

The rule above is a shortcut taken at the scale of the body: as soon as
the engine publishes a water cycle (`rain` in `world::surface::layers`),
every cell of land that is neither ice, salt nor rock is soil. It reads
no quantity of the cell: neither its temperature, nor liquid water, nor
life. Since #979 sublimates the snowpack, the land of the Mars-like
bodies freed of ice became soil.

**What the word means.** The sources split on a definition, not on a
measured threshold:

- *Process definition.* Certini & Ugolini (2013, Geoderma 192, 378;
  abstract read) look for a definition of soil that also holds for the
  loose surfaces of other rocky bodies. Certini et al. (2020, Planetary
  and Space Science 186, 104922; abstract read, full text refused with
  HTTP 403) find the sediment at Gusev, Meridiani and Gale "consistent
  with pedogenesis" and call it soil. Soil Taxonomy widened its
  definition to "areas of Antarctica where pedogenesis occurs but where
  the climate is too harsh to support the higher plant forms" (9th and
  11th editions of the Keys, as quoted in search results; the NRCS
  text was refused with HTTP 403). Under this definition, the surface
  of real Mars is soil too.
- *Traditional definition.* In its "traditional meaning, soil is the
  natural medium for the growth of land plants" (Keys to Soil
  Taxonomy, 13th ed. 2022, as quoted in search results). The planetary
  usage calls the material of Mars and of the Moon regolith, as legacy
  did.

**What forms soil: liquid water.** In the McMurdo Dry Valleys, "the
presence of liquid water is considered to be a primary limiting
resource in biological and geochemical processes", and "Soil moisture
also controls geological and physical processes such as chemical
weathering" (Levy 2021, Antarctic Science 33, 533, p. 533; read).
"Liquid water is available in summer through melting of near-surface
permafrost and light snowfalls"; "only during the short summer do the
air and ground temperatures rise above 0 °C" (Hopkins et al. 2006,
Proc. R. Soc. B 273, 2687, § 1; read). Amundson et al. (2008, GCA 72,
3845; abstract read) find on Mars "the presence of small amounts of
liquid water even in relatively recent Martian history", and "a
pedogenic origin is consistent with observed Martian geology and
geochemistry". The limit of the liquid-water rule: in University
Valley, "temperatures are below zero throughout the entire year,
preventing free flowing water. Nonetheless, UV – the best Mars analog
location – shows soil pedogenesis, salt distribution, and living
microbes, each requiring water", by thin films condensed from vapour
(Tamppari et al., LPSC abstract, not peer reviewed; read). No source
gives an amount of liquid water, a number of thawed days or an age
below which the ground stays regolith.

**Measured** (main 6d8d357c, 15 km, the Mars-like planet of
`map-generator system --seed N --archetype mars-like=1`, a throwaway
tier-3 measurement not kept). Shares of land; "thawed" is the share of
the soil cells with at least one of the twelve season steps above
0 °C, that is a summer warmth index above 0 (§ 4.1). Every thawed cell
also receives precipitation.

| Seed | Ice | Soil | Of the soil, thawed | Soil mean T (K) |
| --- | --- | --- | --- | --- |
| 1 | 98.7 | 1.3 | 0 | 201 |
| 2 | 54.2 | 45.8 | 68.2 | 252 |
| 3 | 74.7 | 25.3 | 0 | 194 |
| 4 | 98.2 | 1.8 | 0 | 196 |
| 5 | 87.0 | 13.0 | 1.0 | 235 |
| 6 | 32.3 | 67.7 | 88.3 | 282 |
| 7 | 12.5 | 87.5 | 0 | 215 |
| 8 | 71.2 | 28.8 | 0 | 192 |
| 9 | 22.5 | 77.5 | 1.3 | 218 |
| 10 | 18.0 | 82.0 | 0 | 200 |
| 11 | 95.9 | 4.1 | 0 | 190 |
| 12 | 15.1 | 84.9 | 0 | 200 |

No regolith, rock or salt on any seed. The earth-like reference
(MGS 20230 b, seed 7): ice 17.0 %, soil 81.0 %, salt 2.0 %; 94.8 % of
its soil is thawed.

Legacy-final on the same seeds (about 15 km, cos-weighted, measured by
the oracle): no water and no ice; DustPlain 53-76 % (median 68.4 %),
RockyWaste 9-16 % (13.3 %), Mountain 9-38 % (18.3 %). No soil-like
biome on any seed.

**The options.**

- **(a) Soil where the cell thaws.** Soil where the summer warmth index
  of the cell is above 0 (at least one step's mean above 0 °C, the
  melting point: a definition), regolith elsewhere. It reads the
  liquid water the sources name, at the cell, from the SWI the
  vegetation already computes (one code path), and it is the line
  where the cold limit of the plants (§ 4.1, CAVM) leaves 0. With it,
  the Mars-like soil becomes regolith on ten seeds, and stays soil on
  31 % of the land of seed 2 and 60 % of seed 6, the two warm, thick
  seeds. The earth-like reference loses 5.2 % of its soil (4.2 % of
  its land) to regolith, on land too cold to thaw that is not ice.
  Taking the threshold at the mean of a season step is a calibration:
  a cell whose monthly mean stays below 0 °C can still thaw on warm
  days (Hopkins et al. 2006) and form soil by thin films (University
  Valley).
- **(b) Soil only with life.** Soil on a body with a biosphere
  (Jenny's organisms, the traditional definition). The earth-like
  references are `Lifeless`, so their land would all become regolith,
  and Earth's paleosols formed before land plants contradict it. No
  cell-level reading.
- **(c) Keep the water cycle.** Take the process definition: Mars-like
  surfaces are soil, as Certini et al. (2020) would call real Mars.
  #992 is closed with no engine change; only the page says which
  definition the map uses.

Recommended: (a). It is the only option that reads a physical quantity
of the cell, it gives legacy's and the planetary usage's answer on the
cold seeds, and it keeps soil where liquid water and plants are
possible.

Decision (user, 2026-12-06): (a). Soil where the cell's summer warmth
index is above 0, regolith elsewhere; world engine 13 (branch
`fix/992-thawed-soil`). The threshold on the season step's mean is a
calibration (§ 6).

After #985 pinned the Mars-like composition (system engine 28, main
1c21f441), the census on the #992 branch gives, per seed 1-12, ice
0.1-25.5 %, regolith 74.5-99.9 % and soil 0-2.1 % of the land: the
seeds 2 and 6 of the table above no longer thaw.

#### Soil without a thawed step (issue #1005)

Issue #992 lays regolith where no season step's mean is above
0 °C (calibration 7). #1005 asks whether a sourced criterion lets cold
ground that never thaws for a month still form soil.

**What the sources say.**

- *University Valley is called soil, with no thaw at all.* Goordial et
  al. (2016, ISME J 10, 1613; full text read, PMC4918446): "mean
  temperature −23 °C; no degree days above freezing" (abstract); "The
  mean annual air temperature was −23.4±0.9 °C, with the maximum hourly
  value always below −2.8 °C. The mean annual soil surface temperature
  ranged between −23.5 °C and −26.5 °C, with the mean daily values
  remaining below 0 °C [...] as such the soils are perennially cryotic
  lacking a seasonal thaw layer. Maximum hourly ground surface
  temperatures rose above 0 °C only for a few hours during clear summer
  days due to solar insolation, accounting for <1% of the year (<80
  total h per year)." Bulk water ("temperature > −15 °C, RH >95%") is
  present "for ∼0.84% of the year (74 h per year)". Of the Dry Valleys
  as a whole, the same paper writes of "a layer of dry cryotic soil".
- *Thin films are not the path there.* Same paper: "Thin films of water
  do not appear to be a relevant source of water in University Valley";
  the ice "originates from vapour deposition rather than liquid water".
  This corrects the reading of Tamppari et al. used for #992.
- *The coldest valleys are soil too.* Kounaves et al. (2010, Environ.
  Sci. Technol. 44, 2360; full text read): mean annual temperatures
  "about −20 °C in the lower valleys [...] to about −33 °C in the upper
  valleys (Beacon, University)"; samples come "from pits dug in all
  three of the microclimate zones [...] subxerous (wetter coastal),
  xerous (inland), and ultraxerous (highlands)", described by "soil
  horizons". Bockheim (1997, SSSAJ 61, 224; abstract seen through a
  search summary only) classes such soils as Gelisols, failing the
  aridic regime "because of the very cold temperatures".
- *The only temperature zonation is geomorphic.* Salvatore & Levy
  (2021, ch. 11 of an Elsevier Mars-analog volume,
  doi:10.1016/B978-0-12-820245-6.00011-2; read), after Marchant & Head
  (2007, Icarus 192, 187; not read): zones "defined [...] by summer
  temperatures. The Stable Upland Zone occurs where temperatures are
  <−10° C, the Intermediate Mixed Zone [...] −10° C to −5° C, and the
  Coastal Thaw Zone [...] exceeding −5° C". In the Stable Upland Zone
  "the air temperature rarely exceeds 0° C and geomorphic evidence for
  liquid water on the surface is virtually absent". It sorts landforms,
  not soil from regolith.
- *Aridity changes the process, not the word.* Ewing et al. (2006, GCA
  70, 5293; not read, seen only through a citing paper) set the
  hyperarid transition at P/PET < 0.05, where salts accumulate instead
  of weathering leaching: a change of soil process, not a limit of soil.

**Not found.** A temperature, a number of thawed days or hours, an
amount of liquid water or a surface age below which the literature
stops calling cold ground soil. Every site read, down to a mean annual
−33 °C, is described as soil. Campbell & Claridge (1987), the original
Marchant & Head (2007), Bockheim's age stages and Ewing et al. (2006)
were not obtained.

**What the engine can read.** Twelve season-step means per cell, and,
for the snowpack, a logistic spread of daily means within a step
(σ = 3 °C, Bartolini et al. 2011; `science::surface::snowpack`), which
gives an expected number of days whose mean is above 0 °C. It has no
diurnal range (#990), no ground-over-air warming and no ground humidity.
University Valley's thaw is hours of ground surface on clear days, with
daily means below 0 °C: none of the engine's quantities sees it.

**Measured** (main 055a47c7, 15 km, a throwaway tier-3 probe not kept).
Regolith under a water cycle, as a share of land; the warmest step's
mean of those cells; the share of land whose warmest step is above −5,
−10 and −15 °C; the share with at least 1 expected day a year whose
mean is above 0 °C (σ = 3 °C). The Mars-like planets are those of
`the_mars_like_material_census`; the earth-like is the reference MGS
20230 b (seed 7).

| Seed | p (Pa) | Regolith | Warmest step (°C) | Mean T (°C) | > −5 | > −10 | > −15 | ≥ 1 d |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 2481 | 83.1 | −37.8 to 0.0 | −54.5 | 3.1 | 14.7 | 31.7 | 3.7 |
| 2 | 461 | 98.9 | −45.8 to −1.6 | −58.7 | 2.0 | 5.7 | 22.9 | 2.4 |
| 3 | 2190 | 95.2 | −32.0 to −7.4 | −54.9 | 0.0 | 2.2 | 30.1 | 0.0 |
| 4 | 2390 | 85.8 | −34.9 to 0.0 | −54.8 | 3.1 | 10.4 | 30.7 | 3.4 |
| 5 | 663 | 99.2 | −43.4 to −0.9 | −57.9 | 2.5 | 6.4 | 24.9 | 2.8 |
| 6 | 3818 | 88.9 | −26.2 to −4.2 | −54.5 | 0.1 | 3.3 | 15.4 | 0.3 |
| 7 | 2439 | 96.5 | −26.9 to −6.8 | −55.1 | 0.0 | 1.6 | 5.7 | 0.0 |
| 8 | 4482 | 74.5 | −32.0 to −0.6 | −54.6 | 1.9 | 12.8 | 30.6 | 2.4 |
| 9 | 3842 | 75.2 | −34.5 to 0.0 | −53.2 | 3.5 | 24.9 | 32.2 | 4.3 |
| 10 | 1417 | 98.5 | −26.5 to −13.6 | −56.1 | 0.0 | 0.0 | 0.8 | 0.0 |
| 11 | 1036 | 99.8 | −33.4 to −6.3 | −57.0 | 0.0 | 2.4 | 6.5 | 0.0 |
| 12 | 708 | 99.9 | −36.0 to −10.4 | −57.8 | 0.0 | 0.0 | 4.1 | 0.0 |
| Earth-like 7 | 107152 | 4.2 | −33.2 to 0.0 | −43.9 | 1.1 | 2.0 | 2.7 | 1.3 |

The regolith of the Mars-like planets has a mean annual temperature
of −53 to −59 °C, 20 to 35 °C colder than University Valley (−23 °C)
and the upper valleys (−33 °C); only their warmest edges come near it.
The earth-like's regolith (−44 °C on average, 9 mm a year of
precipitation) is an ice-free polar desert. Seed 2's surface pressure,
461 Pa, is below water's triple point (611.657 Pa, IAPWS R10-06;
`science::water::TRIPLE_POINT_PRESSURE`), where liquid water cannot
exist at any temperature; the surface layers do not read that.

**The options.**

- **(a) Keep calibration 7, close #1005.** No source gives a cold
  limit to read in its place. The pages cite Goordial et al. (2016)
  for University Valley instead of the abstract, and drop the
  thin-film reading. Engines unchanged.
- **(b) Soil wherever the water cycle runs.** Follow the soil
  literature: no floor found, soil down to −33 °C a year. Back to the
  rule before #992: the Mars-like land becomes soil again (75 to 100 %
  of it), against legacy and planetary usage, which call it regolith.
  World engine 14.
- **(c) Soil where the warmest step is above −10 °C.** The bound of the
  Stable Upland Zone, read through a secondary source; a zonation of
  landforms used as a soil line, so a calibration still. It adds soil
  on 0 to 25 % of the Mars-like land (median about 6 %) and on 2 % of
  the earth-like's. World engine 14.
- **(d) Soil from the expected days above 0 °C (σ = 3 °C).** It reuses
  the snowpack's spread, but needs a number of days no source gives,
  and University Valley has no day whose mean is above 0 °C: it would
  stay regolith. Rejected.

Recommended: (a). The sources say cold ground is soil, but none gives a
line the engine can read, and the two rules that read something ((c),
(d)) would replace one calibration with another, not with a source.

Decision (user, 2026-12-06): (a). Calibration 7 stays; the page cites
Goordial et al. (2016) for University Valley in place of Tamppari et
al.'s abstract and drops the thin-film reading (branch
`docs/1005-cold-soil-sources`). The engines are unchanged.

### 3.5 Salt

**Closed basins.** Barnes, Lehman & Mulla (2014), read: depressions are
"low areas within a digital elevation model that are surrounded by
higher terrain, with no outlet to lower areas"; their priority-flood
algorithm floods "DEMs inwards from their edges using a priority queue"
so that "every cell is guaranteed to drain", in "O(n) and O(n log2 n)
time" for integer and float data. On the map, the sea cells are the
sinks; a depression filled without reaching the sea is a closed basin.

**Lake or salt.** Huybers, Rupper & Roe (2015), read, balance a closed
lake: inflow "I = alpha P (A_B - A_L)", where "A_B is the entire
catchment area of the lake" and α "reflects the fact that much of the
precipitation that falls into the basin is lost to evapotranspiration
or groundwater percolation"; "For the GSL an alpha of 0.13". The lake
also gains the rain on its own surface and loses its evaporation E. At
steady state (derived here from Huybers et al. 2015's balance, not
printed in the paper):

$$
\alpha P (A_B - A_L) + P A_L = E A_L
$$

so

$$
\frac{A_L}{A_B} = \frac{\alpha P}{E - (1-\alpha) P}
$$

The lake fits inside its basin ($A_L/A_B \le 1$) only when $E \ge P$;
when $E \le P$ the water would rise past the rim and the basin
overflows, so it is not closed. As E grows past P the lake's share of
its basin falls continuously; the equation draws no line between a
terminal lake and a playa.

> **Superseded in the engine** (#408, #1298, #1302): the inflow is no longer α P (A_B − A_L) but the routed runoff of the catchment, less that of the lake's own cells; P and E are the lake cells' area means, not the basin's; the lake floods from its pit as it is sized (study [80](80-flow-routing-and-runoff) §§ 8.2 and 8.4). The balance itself, Huybers, Rupper & Roe (2015)'s, is unchanged.

Rule (decision 7): a closed basin with $E \le P$ overflows and gets no
salt (its ground stays soil, or regolith if it never thaws, § 3.4). In
a closed basin with $E > P$, the lowest
cells in the order of filling, over the share $A_L/A_B$ of the basin's
area, are salt: terminal salt lakes and playas together, since the map
has no lake layer. α = 0.13 is a calibration on one basin (§ 6). A
first version of the rule, "playa when E > (1−α)P", was wrong: between
$(1-\alpha)P$ and $P$ the formula gives a lake larger than its basin.

**The evaporation E** (decision 8). The map has no evaporation of open
water per cell; the timeline's `ZonalWater` holds an evaporation per
latitude band and step, a band mean of the zonal water cycle, not that
of a lake in a given basin. E is the engine's PET of § 4.2, $\sum \min(\eta(T,
p_s) A / L(T), E_{max}(T)) \Delta t$ (capped by the bulk limit since
decision 12), averaged over the basin, weighted by area, over
the year. It has no advection or vapour-pressure-deficit term, so a hot
basin evaporates less than a real lake would, which gives fewer salt
cells. (The first version of the rule used Thornthwaite's PET, which
also runs low in arid climates: Aschonitis et al. 2022, § 4.2.) PET is
also the loss of a vegetated land surface, not of a lake; no source was
read on how the two compare.

**Earth anchors.** "Global endorheic basins ... cover a fifth of the
Earth's land surface but nearly half of its water-stressed regions";
Table 1 gives 32.67 × 10⁶ km² (Wang et al. 2018, read). In the western
United States, salt pans and playas cover "a total area of ~10 thousand
km2" within an endorheic region of "an area of ~700 thousand km2"
(Safaee & Wang 2020, PANGAEA, read), about 1.4 %, one region. No global
area of playas was found.

Mars has chloride deposits "in the middle to low latitudes all around
the planet within ancient, heavily cratered terrain" (THEMIS press page
on Osterloo et al. 2008; the paper was not read).

### 3.6 Sand, deferred to #924

Sand needs loose grains of a size the wind can move, wind above the
threshold of motion, and a dry, bare surface (Kok, Parteli, Michaels &
Karam 2012, read; Lancaster 2023, excerpt read: dunes are governed by
"the supply of sediment of a size suitable for transport by the wind,
the existence of wind energy ... and the susceptibility of the surface
to entrainment"). "The majority of desert dunes (>95%) occur in
accumulations known as sand seas or ergs" (Lancaster 2023). The map has
no wind field, and no rule without one was found; the dune mobility
index of Lancaster (1988) also needs the wind, and "The index is,
however, untested and unverified" (Lancaster & Helm 2000, abstract).
Sand is left to #924 with a reserved code.

### 3.7 Water below the triple point (issue #1011)

Under water's triple-point pressure, 611.657 Pa (IAPWS R10-06(2009),
Table 1; `science::water::TRIPLE_POINT_PRESSURE`), liquid water cannot
exist at any temperature: ice turns straight to vapour. A body whose
surface pressure is lower has ice and vapour only.

**What the engines already do there** (main 8579c850, read):

- `science::water::boiling_temperature` is `None` below it, so
  `science::surface::liquid` never returns water and the timeline's
  `surface.liquid` is `None`: the world draws no sea (its sea mask
  reads `liquid.ocean_share`).
- The frozen-sea share of #794 (`water.ocean_share`) is published: an
  ice cover holds below the triple point (an ice shell is a solid).
  Only the system engine reads it.
- The zonal water cycle runs. Mars has one with no liquid: vapour from
  the caps moved by the circulation (§ 2.6, Richardson & Wilson 2002,
  pp. 7-2 and 7-11), ice falling from clouds onto the ground ("Fall
  streaks in the cloud structure traced the precipitation of ice
  crystals toward the ground", Whiteway et al. 2009, abstract, read),
  frost at Viking Lander 2 (§ 2.5). The engine's cycle stands for it;
  its departures are § 2.6's.
- The snowpack's melt has no effect of its own: below the triple point
  the frost point is under 0 °C, and the pack's sublimation is
  unbounded above it (§ 2.5), before any melt.

**What has no meaning there.** Soil, "where liquid water can weather
the ground" (§ 3.4), and salt, the floor of a closed-basin lake (§ 3.5):
both need liquid water at the surface. The map reads soil from the
summer warmth index and salt from a basin's `E > P`, neither of which
reads the pressure.

**Measured** (throwaway tier-3 probe, main 8579c850): Mars-like seeds 1
to 12, the tier-2 references and the systems of 60 default seeds. Bodies
below the triple point with water and a cycle (none in the references):

| Body | p (Pa) | Frozen sea | T (K) | Soil, salt |
| --- | --- | --- | --- | --- |
| MGS 19340 c (mars-like, seed 2) | 461 | 0.0048 | 214 | 0 %, 0 % |
| MGS 99401 d (default seed 15) | 0.7 | 1.0 | 143 | (all cold) |
| MGS 99401 e (default seed 15) | 1.9 | 0.0066 | 133 | (all cold) |
| MGS 85937 e (default seed 60) | 108 | 0.070 | 178 | (all cold) |

The nearest above: mars-like seed 5 (663 Pa, warmest step −0.9 °C)
and seed 12 (708 Pa).

**Options.**

- **(A) No water cycle below the triple point** (legacy cut it at
  0.01 bar, `LIQUID_WATER_BAR`, a rounding with no source). Measured:
  MGS 19340 c goes from 1.1 % to 100 % ice, because the world's no-cycle
  path lays ice from the `Global` edge and ignores the reach-capped
  share, 0.0213 (#1018). It also drops a snowfall Mars has.
- **(B) Keep the cycle and the frozen sea; publish whether liquid water
  can stand at the surface**, from the same law as `surface.liquid`
  (`boiling_temperature(p)` has a value), with the pressure as its
  cause; the world lays no soil and no salt where it cannot. No world
  measured above changes; it guards a body just under the triple point
  with a step above 0 °C.
- **(C) Pages only.** The soil and salt hole stays in the code.

Decision (user, 2026-12-06): (B). System engine 32, world engine 14.

## 4. Vegetation

The cover is a share of the cell, 0 to 1:

$$
f = \min(f_w, f_c)
$$

with $f_w$ the water limit (§ 4.2) and $f_c$ the cold limit (§ 4.1).

### 4.1 The cold limit

**Source.** Walker et al. (2005), the Circumpolar Arctic Vegetation Map
(CAVM), Table 1 (p. 270), read from the page. Its SWI is the "Sum of
mean monthly temperatures greater than 0°C, modified from Young (1971)";
Walker et al. (2003) define it the same way.

| Subzone | SWI (°C month) | Horizontal structure (verbatim) |
| --- | --- | --- |
| A | < 6 | "<5% cover of vascular plants, up to 40% cover by mosses and lichens." |
| B | 6-9 | "5-25% cover of vascular plants, up to 60% cover of cryptogams." |
| C | 9-12 | "5-50% cover of vascular plants, open patchy vegetation." |
| D | 12-20 | "50-80% cover of vascular plants, interrupted closed vegetation." |
| E | 20-35 | "80-100% cover of vascular plants, closed canopy." |

No continuous law of cover against SWI was found. Walker et al. (2003)
and Raynolds, Walker & Maier (2006) relate SWI to leaf area, NDVI and
phytomass, not to cover; Raynolds et al. (2008) is paywalled and was not
read.

**Law.** $f_c$ is linear between the midpoints of each subzone's SWI and
cover ranges, through (0; 0), and 1 from SWI = 35:

| SWI (°C month) | 0 | 3 | 7.5 | 10.5 | 16 | 27.5 | 35 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $f_c$ | 0 | 0.025 | 0.15 | 0.275 | 0.65 | 0.9 | 1 |

The midpoints are a calibration (§ 6).

**Another year** (decision 9). SWI is the warmth accumulated over a
window of max(P, 365.25 d), as W4a counts its warm season (study 48,
decision 3; `climate-classes.md`, "The growing season as a duration"):
each step's temperature above 0 °C counts for max(P, 365.25 d)/12 of
time, in months of 30.4375 days:

$$
SWI = \sum_{j} \max(T_j, 0) \,
\frac{\max(P,\ 365.25\ \text{d})}{12 \times 30.4375\ \text{d}}
$$

A short year is repeated over one Earth year, so a 40-day year with
Earth's monthly temperatures has Earth's SWI; a long year is counted
whole, so a 30-year orbit gathers 30 years of warmth. On Earth the
factor is 1.

**What it counts.** CAVM counts vascular plants; mosses and lichens are
counted apart. The water-limit data below (CGLS) count moss and lichen
as vegetation. The fit uses only cells with SWI above 35, where the two
agree that the cover is not limited by cold.

### 4.2 The water limit

No published global law of vegetation cover against aridity was found.

- Berdugo et al. (2020), abstract only: "abrupt decays in plant
  productivity, soil fertility, and plant cover and richness at aridity
  values of 0.54, 0.7, and 0.8, respectively". Their aridity is
  1 − AI (Berdugo et al. 2022, read: "we added aridity, measured as
  1-aridity index"), so these are AI of 0.46, 0.30 and 0.20, inferred
  from the 2022 paper's definition. No cover value on either side was
  obtained. Their AI is Zomer et al. (2008)'s, a "Modified
  Hargreaves-Thornton" PET, not Thornthwaite's.
- Sankaran et al. (2005), read: an upper bound of woody cover on mean
  annual precipitation in Africa, "Cover(%) = 0.14(MAP) - 14.2" between
  101 and 650 mm. Regional, woody only, a 99th quantile.
- Good & Caylor (2011): a logistic upper bound in Africa; the equations
  are images and their form was not read.
- Hirota et al. (2011), Staver et al. (2011): no equation, not openly
  readable. Donohue's foliage-cover equation and Eagleson's optimality
  were not found.

So the project fitted its own law on open Earth data.

#### Data

- **Land cover.** Copernicus Global Land Service, Land Cover 100 m,
  collection 3, v3.0.1, epoch 2019 (Buchhorn et al. 2020), Zenodo record
  3939050,
  [doi:10.5281/zenodo.3939050](https://doi.org/10.5281/zenodo.3939050),
  licence CC-BY 4.0. Six cover-fraction layers (% per pixel of 1/1008°,
  about 100 m, 255 = no data): Bare, Snow, PermanentWater,
  SeasonalWater, BuiltUp, Crops. All six MD5 sums match the record.
  CGLS covers 80° N to 60° S.
- **Climate.** WorldClim 2.1 monthly normals 1970-2000 at 10′, mean
  temperature and precipitation (Fick & Hijmans 2017,
  [doi:10.1002/joc.5086](https://doi.org/10.1002/joc.5086)), free for
  non-commercial and academic use with attribution. Only the fitted
  coefficients leave the analysis.
- **Grid.** A WorldClim 10′ cell is exactly 168 × 168 CGLS pixels, so
  no resampling: each layer is averaged over its valid pixels in each
  cell (840 × 2160 cells, 80° N to 60° S).

#### The vegetated share

In each cell:

- the dry ground share D = 100 − snow − permanent water − seasonal
  water − built-up;
- the vegetation V = max(0, 100 − bare − snow − permanent water −
  seasonal water − built-up);
- the **vegetated share of dry ground** V / D: the share of the dry,
  snow-free, unbuilt ground that is not bare. Crops count as vegetation
  in V; the cells with many crops are filtered out instead. Moss and
  lichen count as vegetation.

#### Aridity

AI = P / PET, with P the annual precipitation and PET the climate
engine's evaporation law (study 44 § 1; Siler, Roe, Armour & Feldl 2018,
Eqs. 10-13), summed over the 12 months:

$$
PET = \sum_{\text{12 months}} \min\!\Big(\eta(T, p_s)\,\frac{A}{L(T)},\;
E_{max}(T)\Big)\,\Delta t
$$

with $E_{max}$ the bulk limit of the wind the water cycle puts on its
own $E$ since #937 (study 51 § 3; `evaporation_limit`,
$\rho_a V [q^*(T + \Delta T) - RH\,q^*(T)]$): the same `min`, the same
function and constants (decision 12, 2026-12-05). It binds where the
air is cold for its $A$: at 1 atm of Earth's dry air, $E_{max} < \eta
A / L$ up to 261 K at $A$ = 50 W m⁻², 283.5 K at 100 and 301.5 K at
200 (never at 10); on the fit's land, in 58 % of the month-cells.

$\eta A$ is already a Penman-type potential: $A$ includes Siler's wind
term $\kappa$ (study 44 O8), so no Priestley-Taylor factor goes on top.
1 kg m⁻² is 1 mm. (This replaces Thornthwaite-Willmott, issue #933; see
"Why Thornthwaite was dropped" below. The fit's script reproduces the
old Thornthwaite fit exactly, 4.057 and 0.1568, RMSE 0.0510.)

**Earth's A.** The engine's $A$ is `AVAILABLE_SHARE` (0.579 since
#937, 0.500 before; a calibration of study 44 § 1 and study 51) times the sunlight absorbed at the top of
the atmosphere, per band of the engine's 36 equal-sin(lat) bands and 12
steps. For Earth the absorbed sunlight is observed: CERES EBAF-TOA
Ed4.2.1
([doi:10.5067/TERRA-AQUA-NOAA20/CERES/EBAF_L3B004.2.1](https://doi.org/10.5067/TERRA-AQUA-NOAA20/CERES/EBAF_L3B004.2.1);
Loeb et al. 2018,
[doi:10.1175/JCLI-D-17-0208.1](https://doi.org/10.1175/JCLI-D-17-0208.1)),
through the open obs4MIPs copy CERES-EBAF-4-2-1 (v20260220: `rsdt`,
`rsut`) from ESGF ORNL, no login, SHA-256 matched. Absorbed =
`rsdt` − `rsut`, the 2001-2024 climatology per calendar month, zonal
mean, averaged over each band by overlap in sin(lat); A = 0.579 × that.
Global annual means: absorbed 241.6, solar 340.5, A 139.9 W m⁻² (120.8
at 0.500).

Per cell: T is WorldClim's monthly mean, A the band value read linearly
between band centres (as the rain is, extrapolated poleward), p_s =
1 atm, Earth's dry air. The port of η and L reproduces the engine's
tests: η(288 K) = 0.62255 at 1 atm, 0.45445 at 2 bar, 0.14250 at
10 bar. The extrapolated A dips below 0 in polar night (10 501
cell-months, minimum −0.49 W m⁻²): it is set to 0, and W4b clamps the
interpolated A at 0 the same way.

**Edge rule.** η is defined while water can stay at the surface,
$e_s < p_s$. Its edge is the temperature $T_e(p_s)$ where the engine's
own saturation curve reaches $p_s$: the boiling point at and above
water's triple-point pressure (611.657 Pa), the frost point under it
(the curve over ice, latent heat of sublimation). There $q^* = 1$, not
∞, so η tends to $\eta_e = 1/(1 + c_p/(\alpha L))$ with $\alpha$, $L$,
$c_p$ at $T_e$: about 0.9877 at 1 atm of Earth's dry air, the closed
form with IAPWS's slope of the saturation curve at the normal boiling
point. Above $T_e$, η holds $\eta_e$ and $L$ stays $L(T)$, so PET is
continuous. $\eta_e$ is computed once per world. Only a step
temperature that is not finite is an error.

This rule is a choice made by the main session on 2026-12-04, not a
decision of the user (decision 11); it differs from the engine's own
$E$, which stops at $e_s \ge p_s$ (study 44, O6).

$E_{max}$ has no value above $T_e$ either. It holds its edge value
$E_e = \rho_a(T_e)\,V\,(1 - RH)$, its limit from below: both humidities
reach $q^* = 1$ (`evaporation_limit_at_edge`), so PET is continuous.
Without it, PET would jump at $T_e$ wherever the cap binds under it:
×2.5 at 600 Pa (1.21 to 3.03 mm a day at $A$ = 100 W m⁻²). In the last
kelvin under $T_e$ the cap falls with $T$ (1.61 then 1.21 mm a day at
600 Pa), the bulk formula's own shape. This rule is the user's
decision (decision 12, 2026-12-05). Both edge values are computed once
per world.

**Why Thornthwaite was dropped.** Its hot branch leaves its data:

- Thornthwaite & Mather (1957, p. 209 and p. 226, Table 5) give "the
  universal relation for values of temperature over 80°F or 26.5°C",
  rows 26.5 to 38.0 °C; the table ends at 38.0 °C (6.1 mm/day at
  34.4-36.1, 6.2 at 36.2-38.0).
- Willmott's quadratic (−415.85 + 32.24 T − 0.43 T² for T ≥ 26.5 °C,
  1984 manuscript, NASA-CR-173289 appendix 2, p. 3, no upper limit)
  peaks at T* = 37.49 °C (6.28 mm/day), the end of the table's plateau;
  its decline and its zero at 58.42 °C are extrapolation (derived).
  32.24 against Table 5: RMSE 2.6 mm/month (32.25: 2.9).
- Thornthwaite was fitted on US catchments at 29-43° N (van Wijk & de
  Vries 1954, p. 107).
- It underestimates PET in dry places: Aschonitis et al. (2022, p. 164)
  "overestimates ... in humid climates, and underestimates it in arid
  climates"; against the ASCE-standardized Penman-Monteith (formerly FAO-56) its AI is 0.169 too high at
  non-humid stations (Table 2, RMSE 0.194). A new law means a refit.

On Earth the hottest WorldClim monthly mean is 39.55 °C (Sahara); 1 543
cells have a month at or above 37.5 °C, and holding Thornthwaite's PET
at its peak would have changed annual PET by at most 0.16 % (mean
0.012 %), so the old fit was not the issue on Earth; the other planets
were.

SWI is the sum of the monthly temperatures above 0 °C.

#### Filters

A cell is kept when every layer has more than half of its 28 224 pixels
valid (this drops most coastal cells), WorldClim has all twelve months,
and D ≥ 10 %: 525 031 cells. No cell has PET = 0 with the engine law (678 cells had it with
Thornthwaite's). The fit set then keeps:

- SWI > 35 °C month, so the cold limit (§ 4.1) does not act;
- crops ≤ 20 % of the cell (10 % and 50 % as sensitivity).

Main set: 359 881 cells.

#### Binning and fit

26 bins of AI, log-spaced from 0.02 to 10; bins with fewer than 30
cells dropped. In each bin, the 25th, 50th, 75th and 90th percentiles of
the vegetated share. Each form is fitted by unweighted least squares
(`scipy.optimize.curve_fit`) to the 26 bin medians, and to the bin 90th
percentiles as a "potential cover" variant.

**Refit with the engine's PET (#933, 2026-12-04).** Same data, selection
and binning, only PET changes. Main set, 359 881 cells, unweighted least
squares on the bin medians (or the 90th percentiles):

| Fit | Engine: s, AI₅₀ | RMSE | R² | Thornthwaite: s, AI₅₀ | RMSE | R² |
| --- | --- | --- | --- | --- | --- | --- |
| median, all bins | 4.191, 0.1480 | 0.0460 | 0.9877 | 4.057, 0.1568 | 0.0510 | 0.9851 |
| median, AI ≤ 3 | 4.191, 0.1480 | 0.0176 | 0.9984 | 4.057, 0.1568 | 0.0193 | 0.9981 |
| p90, all bins | 3.311, 0.0858 | 0.0220 | 0.9962 | 3.225, 0.0839 | 0.0152 | 0.9982 |

Crossings of 0.05 / 0.5 / 0.9 by the binned median: engine
0.081 / 0.147 / 0.274, Thornthwaite 0.083 / 0.160 / 0.306; p90 (engine)
0.024 / 0.087 / 0.148. Crop-threshold sensitivity of the engine fit:
crops ≤ 10 %: s 4.294, AI₅₀ 0.1507; crops ≤ 50 %: s 4.219, AI₅₀ 0.1443.
Other forms on the median: Weibull a 0.1729, b 2.976, RMSE 0.0520;
$1 - e^{-k\,AI}$ RMSE 0.131; $AI/(AI+K)$ RMSE 0.176. The logistic stays.
Outside the bins: 15 132 cells below AI 0.02, 5 above 10; the median
falls above AI ≈ 3 (3 001 cells) and the monotone law is kept.

Annual PET of the fit's cells (mm), 5th / 25th / 50th / 75th / 95th
percentile: engine 365 / 519 / 1060 / 1444 / 1548; Thornthwaite
420 / 500 / 799 / 1306 / 1653. The shift of ln AI from Thornthwaite to
the engine: median −0.066, 10th percentile −0.33, 90th percentile +0.16.
The vegetated shares of dry ground (0.786 and 0.736, § 7) do not
depend on PET and stay.

**Refit with the cap and the share 0.579 (2026-12-05, decision 12).**
Same data, selection and binning; PET as above, $A$ = 0.579 × CERES.
The port of the limit matches the engine's `evaporation_limit` to 9
digits (250, 288 and 300 K at 1 atm), and the scripts with share 0.500
and no cap reproduce the fit of 2026-12-04 exactly (4.191, 0.1480).
Main set, logistic in ln AI:

| PET | Median: s, AI₅₀ | RMSE | R² | Median AI ≤ 3: RMSE | p90: s, AI₅₀ | Median crosses 0.05 / 0.5 / 0.9 |
| --- | --- | --- | --- | --- | --- | --- |
| capped, share 0.579 (the law) | 4.233, 0.1350 | 0.0394 | 0.9907 | 0.0179 | 3.263, 0.0769 | 0.075 / 0.132 / 0.253 |
| uncapped, share 0.579 | 4.347, 0.1285 | 0.0461 | 0.9873 | 0.0142 | 3.271, 0.0741 | 0.071 / 0.128 / 0.237 |
| uncapped, share 0.500 | 4.191, 0.1480 | 0.0460 | 0.9877 | 0.0176 | 3.311, 0.0858 | 0.081 / 0.147 / 0.274 |

Crops ≤ 10 % with the cap: s 4.401, AI₅₀ 0.1377. Annual PET of the
fit's cells with the cap (mm), 5th / 25th / 50th / 75th / 95th
percentile: 304 / 432 / 987 / 1562 / 1767 (uncapped at 0.579:
423 / 601 / 1228 / 1672 / 1792). Outside the bins: 16 482 cells below
AI 0.02, 45 above 10. The vegetated shares of dry ground do not change.

The tables from here to "The law" are the Thornthwaite fit, kept as the
superseded first version. Main set, crops ≤ 20 %, Thornthwaite PET:

| Form | Parameters | Median: RMSE | Median: R² | p90: parameters | p90: RMSE | p90: R² |
| --- | --- | --- | --- | --- | --- | --- |
| logistic in ln AI, $1/(1+(AI/AI_{50})^{-s})$ | s = 4.057, AI₅₀ = 0.1568 | 0.0510 | 0.9851 | s = 3.225, AI₅₀ = 0.0839 | 0.0152 | 0.9982 |
| Weibull $1-e^{-(AI/a)^b}$ | a = 0.1836, b = 2.893 | 0.0560 | 0.9820 | a = 0.1034, b = 2.197 | 0.0214 | 0.9964 |
| $1-e^{-k\,AI}$ | k = 4.309 | 0.1305 | 0.9021 | k = 8.352 | 0.0932 | 0.9308 |
| $AI/(AI+K)$ | K = 0.1555 | 0.1751 | 0.8237 | K = 0.07544 | 0.1435 | 0.8362 |

(A Hill function $AI^n/(AI^n+K^n)$ was fitted too: it is the logistic in
ln AI written another way, with the same parameters and errors.)

Restricted to the bins with AI ≤ 3, the median logistic keeps the same
parameters with RMSE 0.0193 and R² 0.9981; the Weibull has RMSE 0.0322
and R² 0.9946.

The one-parameter forms fail because the transition is sharp: the
median goes from 0.069 at AI 0.095 to 0.994 at AI 0.50.

![Vegetated share of dry ground against AI with the engine's PET,
the law of this study: median and 90th percentile per bin, fit and
residuals. Crops ≤ 20 %, SWI >
35.](50-vegetation-fit-engine-pet.png)

![Superseded: the same with Thornthwaite's PET. Quartiles, median and
90th percentile per bin, with the logistic and exponential fits (left);
residuals of the median fits (right). Crops ≤ 20 %, SWI >
35.](50-vegetation-fit.png)

#### The law

$$
f_w = \frac{1}{1 + \left(AI / 0.135\right)^{-4.23}}
$$

the logistic in ln AI fitted to the bin medians with the engine's
capped PET at the share 0.579: the typical land at that aridity (RMSE
0.039 over the bins, R² 0.991). It gives 0.48 at AI 0.132, 0.93 at AI
0.253 and 0.08 at AI 0.075. (Uncapped at 0.500 the fit was 0.148 and
4.19, RMSE 0.046; with Thornthwaite's PET 0.157 and 4.06, RMSE 0.051.) Above
AI ≈ 3 the observed median falls (0.982 at AI 4.3, 0.779 at AI 8.9, 66
cells with Thornthwaite's PET): those cells are cold or high, where PET
is small and something else limits the cover. The law is monotone and
keeps rising to 1 there; that decline is not modelled.

AI at which the curve of bin values crosses 0.05, 0.5 and 0.9
(interpolated between bins), Thornthwaite fit (the engine's are above):

| Set | Median: 0.05 / 0.5 / 0.9 | p90: 0.05 / 0.5 / 0.9 |
| --- | --- | --- |
| crops ≤ 20 % (main) | 0.083 / 0.160 / 0.306 | 0.026 / 0.083 / 0.171 |
| crops ≤ 10 % | 0.087 / 0.162 / 0.311 | 0.026 / 0.085 / 0.176 |
| crops ≤ 50 % | 0.080 / 0.155 / 0.290 | 0.026 / 0.081 / 0.153 |
| crops ≤ 20 %, 32.25 | 0.082 / 0.159 / 0.306 | 0.026 / 0.083 / 0.170 |

#### Sensitivity

Thornthwaite fit (the engine's two variants are in the refit paragraph).

| Variant | Cells | Median logistic s, AI₅₀ | RMSE | R² |
| --- | --- | --- | --- | --- |
| crops ≤ 20 % (main) | 359 881 | 4.057, 0.1568 | 0.0510 | 0.9851 |
| crops ≤ 10 % | 322 388 | 4.363, 0.1613 | 0.0516 | 0.9849 |
| crops ≤ 50 % | 424 465 | 4.031, 0.1510 | 0.0516 | 0.9845 |
| crops ≤ 20 %, hot branch 32.25 | 359 881 | 4.059, 0.1566 | 0.0509 | 0.9851 |

The crops filter moves the midpoint by under 5 % and the slope by under
8 %. Switching 32.24 for 32.25 changes AI by at most 0.19 % and the
coefficients in their fourth digit.

#### Limits

- **Spread.** In the transition the cells of one bin differ widely (at
  AI 0.12: 25th percentile 0.03, 75th 0.56). The law is the typical
  land, not a prediction for one place.
- **Periods.** The climate is the 1970-2000 normal, the land cover 2019.
- **PET.** No advection or vapour-pressure-deficit term: the dry air of
  a hot desert adds nothing, so hot deserts are capped near 1770 mm a
  year, the 95th percentile of the capped PET at the share 0.579 (1550
  uncapped at 0.500); they stay in the bins where $f_w \approx 0$.
- **A.** The fit used CERES's observed A. The earth-like reference
  planet (seed 7, a generated planet, not Earth) has a global mean A of
  127.2 W m⁻² at the share 0.579 (109.9 at 0.500), against CERES ×
  0.579 = 139.9 W m⁻² for Earth (120.8 at 0.500); the tier-3 census
  prints both. In that census the bulk limit caps the PET in 25.9 % of
  the planet's land steps. On the living reference Earth instead (1 au,
  e = 0.0167, 23.44°, perihelion at 282.9° from the spring equinox;
  tier-3 `the_reference_earth_available_energy_against_ceres`, #935)
  the global annual A is 139.0 against 139.9 W m⁻² and the absorbed
  sunlight 240.1 against 241.6, but band by band A is 23 % under CERES
  at the equator, 11 to 15 % over it in the band just inside the
  Hadley cell's edge (28°; the edge is at 30.1°) and 9 to 32 % over it in the bands centred 44° to 59°. Two causes: the
  engine's albedo has no latitude shape (#801; its tropics absorb 9 to
  24 W m⁻² less, the bands centred 44° to 59° 18 to 42 more), and A inside the Hadley
  cell carries the ocean's transport (study 53; −31 W m⁻² at the
  equator, +27 at the edge), which the fit's A from CERES does not.
  Decision (#935): f_w stays fitted on CERES's A; the band gaps of the
  absorbed sunlight go to #801, the ocean term to #1067. Band and step
  tables: `ceres_steps.py` below.
- **Periods.** CERES covers 2001-2024, WorldClim 1970-2000. Calendar
  month lengths are used, not year/12 (under 1 % expected). p_s is
  1 atm everywhere. The obs4MIPs copy is under CC BY 4.0 (its
  `license` attribute: "Data in this file produced by NASA-LaRC are
  licensed under a Creative Commons Attribution 4.0 International
  License"; checked for #935).
- **Earth's plants.** The fit is Earth's present vegetation, human use
  included where crops stay under 20 %.
- **Comparison.** The median crosses 0.5 at AI 0.13 (0.15 uncapped); Berdugo et al.'s
  cover decay at AI 0.20 (inferred) is near, but their AI uses another
  PET, so the two cannot be compared closely.

### 4.3 The life stage

Vegetation is stored only on a world whose biosphere stage is Modern
(`timeline::planet::Biosphere::Modern`); elsewhere it is not stored.

- Modern starts at 4.0 Gyr (`science::life::MODERN_OXYGEN_AFTER_GYR`,
  from Lyons, Reinhard & Planavsky 2014: about 0.6 Ga on Earth), so
  about 570 Ma in Earth's history.
- Land plants: "the origin of crown embryophytes is dated to 515.1 Ma to
  470.0 Ma"; cryptospores "from the Middle Ordovician [Dapingian;
  469 Ma]"; "The first unequivocal embryophyte body fossil taxon,
  Cooksonia cf. pertoni, appears in the Wenlock [minimum age of
  426.9 Ma]" (Morris et al. 2018, read). The oldest fossil forest known
  is Late Middle Devonian (Stein et al. 2007, abstract).
- Before: the Oxidising stage stands for the air after the Great
  Oxidation Event, whose onset Gumsley et al. (2017, abstract) date
  "between ca. 2,460 and 2,426 Ma" (the engine starts the stage at
  2.2 Gyr, `science::life::OXYGEN_AFTER_GYR`).
  Strother et al. (2011, abstract) found eukaryotes "living in
  freshwater aquatic and subaerially exposed habitats during the
  Proterozoic era", 1.2-1.0 Gyr ago, but "Direct evidence of fossils
  within rocks of non-marine origin in the Precambrian is exceedingly
  rare". No source was found for how much land such life covered.
- Today, "Biocrusts, such as lichens and algae, cover 12% of Earth's
  land surface" (Rodriguez-Caballero et al. 2018, abstract). The layer
  does not map them.

So Modern begins some 55 to 100 Myr before land plants appear on Earth
(570 against 515-470 Ma); the user chose Modern only (2026-12-03).

## 5. What we do not know

- **How much liquid water makes soil.** No amount of water, number of
  thawed days or age was found that turns regolith into soil (§ 3.4).
- **Snow duration.** No monthly snow model validated on the duration of
  cover was found; Bartolini et al. is validated on runoff. The scale σ
  is taken as their reference 3 °C (their calibrations give 2 °C and
  3 °C). A step in which the pack empties part-way counts for
  min(1, (pack at its start + its snowfall) / its loss) of its length,
  the loss being its potential melt plus its sublimation (§ 2.5), and 0
  when the sublimation is unbounded (decided 2026-12-04, a definition of
  the page, with the sublimation 2026-12-05); the paper has no such
  rule.
- **Sublimation.** No pure-ice measurement at zero wind and Mars
  pressure agrees with the free-convection law: the few found are about
  4-6× higher (§ 2.5). No published annual snowfall per m² on Mars was
  found. Hecht (2002), Chittenden et al. (2008) and Dundas & Byrne
  (2010) were not read in full.
- **Rock against regolith.** No age below which bare rock dominates, on
  any body: the 0.75 Gyr of the rule is Venus's mean surface age, a
  calibration (§ 6). Where young lava lies on a body, and how it splits
  between land and sea, are choices (§ 6), not findings. Mars's mantle depends on dust transport, which the map does
  not model.
- **Salt.** No global area of playas; the lake balance rests on one
  basin's α; the map has no open-water evaporation, and the PET that
  stands for it has no advection (§ 3.5).
- **PET beyond Earth.** Decided: the engine's law (decision 11, issue
  [#933](https://github.com/cyboooooorg/map-generator/issues/933)).
  Not found: any PET law tested above about 40 °C or against pressure;
  the originals of Milly & Dunne, Penman and Priestley-Taylor were not
  read (seen through Maes et al. 2019).
- **Sand.** No rule without a wind field (#924).
- **Vegetation off Earth.** Both limits are Earth's plants. Whether
  other life follows the same water and warmth limits, no source says.
  Whether a short year's warmth, repeated over an Earth year, means the
  same to plants as Earth's summer, no source says either.
- **Life on land before plants.** No source for the cover of
  Precambrian microbial crusts.

## 6. Calibrations

Each value below is fitted or chosen because no published value was
found. They are the seven of the reference page, in its order; each has a
`Calibration:` doc comment in the code (updated 2026-12-04).

1. **The age of young lava, 0.75 Gyr** (§ 3.3). Fitted against nothing:
   Venus's mean surface age, the one resurfacing age found. Searched:
   Bart 2025 (no law, no data under 2 Gyr), Joulaud et al. (no age
   correlation on Mercury), Fassett et al. (poster), lunar growth rates
   (search summaries only); Shoemaker, Hörz, Quaide & Oberbeck and McKay
   not obtained. Not found: an age below which bare rock dominates.
2. **The rock placement order** (§ 3.3). Where young lava lies on a body
   is chosen, not measured: nearest the cones, the highest cone first,
   then the highest ground. No study was made of where young flows lie.
3. **The young-lava share of the land** (§ 3.3). The planet gives the
   share of its surface that is young lava; the map applies it to the
   land cells, as if the unit spread evenly between land and sea.
   Nothing was found on how lava splits between land and sea.
4. **Runoff share, α = 0.13** (salt, § 3.5), the Great Salt Lake's value
   in Huybers et al. 2015. Searched: Mason et al. 1994 (abstract only),
   Street-Perrott (not found), Bracht-Flyr et al. 2013 (named in a
   search summary, not read). Not found: α for other basins or a global
   value.
5. **The CAVM midpoints** ($f_c$, § 4.1). Searched: Walker et al. 2003
   (LAI, NDVI and phytomass against SWI, no cover), Raynolds et al. 2006
   (NDVI per subzone, phytomass), Raynolds et al. 2008 (paywalled, not
   read). Not found: a continuous relation of vascular cover to SWI.
6. **The water-limit law** ($f_w$, § 4.2: `AI_HALF` and `AI_SLOPE`),
   fitted here on CGLS-LC100 and WorldClim. Searched: Berdugo et al.
   2020 and 2022, Sankaran et al. 2005, Good & Caylor 2011, Hirota et
   al. 2011, Staver et al. 2011, Donohue's foliage-cover equation,
   Eagleson. Not found: a global law of cover against aridity.

7. **Soil at a season step's mean** (§ 3.4, #992). Soil needs one
   season step whose mean is above 0 °C (the melting point, a
   definition); reading it on the step's mean rather than on warm days
   is chosen. Searched: Levy 2021, Hopkins et al. 2006, Tamppari et al.,
   Goordial et al. 2016, Kounaves et al. 2010, Salvatore & Levy 2021
   (#1005: soil is described with no thaw at all, down to −33 °C a
   year, but with no line),
   Amundson et al. 2008 and Certini et al. 2020 (abstracts). Not found:
   an amount of liquid water, a number of thawed days, a temperature or
   an age that turns regolith into soil. Tamppari et al.'s thin-film
   reading is withdrawn: Goordial et al. 2016 find thin films not
   relevant in University Valley.

The melt rate, c = 0.22 mm °C⁻² day⁻¹, is not in this list: it is a
published value (the regional calibration of Bartolini et al. 2011), so
its doc comment starts with `Source:`.

## 7. Earth references for the tier-3 census

Printed next to the reference worlds' values, with no tolerance:

| Quantity | Earth | Source |
| --- | --- | --- |
| Perennial ice, share of land | 12.5 % | "Ice sheets and glaciers currently cover 12.5% of Earth's land surface (Bamber and others, 2018)", as cited in a Cambridge journal page; Bamber et al. not read |
| Northern Hemisphere snow extent, January | 46.6 × 10⁶ km² | Robinson (1993), 1972-1991 mean, read |
| Same, 1991-2020 | 47.24 × 10⁶ km² | Rutgers Global Snow Lab monthly table (NH SCE CDR v01r01, includes Greenland), our mean of its rows |
| Vegetated share of dry ground, SWI > 35, crops ≤ 20 % | 0.786 | § 4.2, cos-weighted |
| Vegetated share of dry ground, SWI ≤ 35 | 0.736 | § 4.2, cos-weighted |
| Endorheic share of land | a fifth (32.67 × 10⁶ km²) | Wang et al. (2018), read |

Global shares from the fit (fractions of cell area, cos φ weighted;
the last column is V/D):

| Set | Cells | Vegetation | Bare | Snow | Water | Vegetated share of dry |
| --- | --- | --- | --- | --- | --- | --- |
| SWI > 35, crops ≤ 10 % | 322 388 | 0.740 | 0.232 | 0.001 | 0.022 | 0.765 |
| SWI > 35, crops ≤ 20 % | 359 881 | 0.759 | 0.212 | 0.001 | 0.022 | 0.786 |
| SWI > 35, crops ≤ 50 % | 424 465 | 0.785 | 0.183 | 0.000 | 0.022 | 0.815 |
| SWI > 35, all cells | 455 840 | 0.795 | 0.172 | 0.000 | 0.022 | 0.826 |
| SWI ≤ 35, all cells | 69 191 | 0.674 | 0.225 | 0.038 | 0.063 | 0.736 |

(The SWI ≤ 35 set barely changes with the crops filter: 69 180 cells at
10 %, 69 191 above.)

## 8. Decisions (user, 2026-12-02 to 2026-12-05; review, 2026-12-04)

1. **Surface liquid.** Categorical, one byte, on sea cells from
   `SurfaceLiquid.kind` (water, hydrocarbons, nitrogen, lava); 0 on
   land. No science.
2. **Seasonal snow.** A statistic: the number of days the ground holds
   snow per year, stored exactly (like `climate.warm-season`). The pack
   is stepped through the 12 season steps, spun up over two years.
   Snowfall and melt from Bartolini et al. (2011): melt c·(T⁺)²,
   c = 0.22 mm °C⁻² day⁻¹ (the regional calibration; user, 2026-12-03,
   over the reference case's 0.7), with the sub-monthly temperature
   distribution (logistic, σ = 3 °C). Water snow only; it needs the water cycle. A cell whose
   pack never melts out is perennial ice (material), not seasonal snow.
   Ohmura, Kasser & Funk (1992) is a cross-check in the page, not a
   second code path. CO₂ frost is left to #818.
3. **Material.** Categorical, one byte, the dominant material: ice,
   regolith, rock, soil, salt; sand deferred to #924 with a reserved
   code.
   - Ice: the perennial pack.
   - Regolith: no atmosphere, or an atmosphere without a water cycle
     (a methane cycle alone gives regolith too).
   - Rock: a terrain unit renewed by lava more recently than 0.75 Gyr
     (a calibration), placed as § 3.3 says (decided 2026-12-04).
   - Soil: land with a water cycle, neither ice, rock nor salt.
     Amended 2026-12-06 (#992, § 3.4): soil needs a season step above
     0 °C; land under a water cycle without one is regolith.
   - The rules apply in this order: sea, ice, salt, rock, regolith,
     soil (decided 2026-12-04).
   - Salt: closed basins found by priority-flood depression filling on
     the height grid with the sea as sink (Barnes et al. 2014). Salt
     rule as corrected by decision 7. Tier-3 census against Wang et
     al. (2018).
4. **Vegetation cover**, 0-1, stored as U16 over [0, 1] (not one
   byte; decided 2026-12-04): f = min(f_w, f_c), only at the
   biosphere stage Modern; not stored otherwise.
   - f_w = 1/(1 + (AI/0.135)^(−4.23)) (a calibration: `AI_HALF`,
     `AI_SLOPE`; 0.157 and 4.06 before decision 11, 0.148 and 4.19
     before decision 12), AI = P/PET, the engine's capped PET (§ 4.2), the law monotone above AI ≈ 3. Data CGLS-LC100 v3.0.1 2019 and WorldClim
     2.1 10′; cells with crops ≤ 20 %, SWI > 35.
   - f_c: CAVM Table 1, linear between midpoints (0; 0), (3; 0.025),
     (7.5; 0.15), (10.5; 0.275), (16; 0.65), (27.5; 0.9), (35; 1), 1
     beyond; the midpoints a calibration. SWI = sum of monthly mean
     temperatures above 0 °C, its window as decision 9.
5. **Earth tier-3 census**, printed next to the reference, no
   tolerance: the table of § 7.
6. **Life stage**: Modern only.
7. **Salt, corrected** (2026-12-03). The closed-lake balance gives
   $A_L/A_B = \alpha P/(E - (1-\alpha)P)$; a basin overflows (no salt,
   it stays soil) when $E \le P$. In each closed basin with $E > P$,
   the lowest cells in filling order, over the share $A_L/A_B$ of the
   basin's area, are salt (terminal salt lakes and playas together; the
   map has no lake layer). α = 0.13 (calibration). A lake larger than
   the depression's floor would rise above its spill level: the basin
   spills and gets no salt either (decided 2026-12-04). The earlier
   "playa when E > (1−α)P" was wrong.
8. **E of a basin** (2026-12-03, PET changed by decision 11): the
   engine's PET (the vegetation's formula), averaged over the basin by
   area. It has no advection, so fewer salt cells. Since #1302, averaged over the lake's cells (study 80 § 8.4).
9. **SWI window** (2026-12-03): as W4a's warm season (study 48), the
   warmth accumulated over max(P, 365.25 d): a short year repeated over
   one Earth year, a long year counted whole.
10. **Thornthwaite on another planet** (2026-12-04, superseded by
    decision 11): a year was read as 12 steps of P/12, the heat index
    summed over those steps, and the day length taken from the solar
    declination at the step's middle on a circular orbit.
11. **PET from the climate engine** (2026-12-04, user; issues #933 and
    #862). The PET itself is the user's decision; its edge rule is not
    (the main session chose it, 2026-12-04; § 4.2). The engine's PET comes before W4b: $\sum \eta(T, p_s) A / L(T)
    \Delta t$ (study 44 § 1, Siler et al. 2018) replaces
    Thornthwaite-Willmott, whose hot branch leaves its data (§ 4.2).
    $A$ is published by PR #934 (`ZonalWater::available`). Earth's $A$
    for the fit is CERES EBAF-TOA Ed4.2.1 × 0.500. $f_w$ refitted:
    AI₅₀ 0.148, slope 4.19. Edge rule (§ 4.2: $T_e(p_s)$, boiling or
    frost point), polar clamp of $A$ at 0 and the error as § 4.2 says. On another planet a year is 12 steps of P/12,
    and $A$ keeps Earth's ratio of available energy to absorbed
    sunlight. This closes the open #933 line of § 5.
12. **PET capped by the bulk limit** (2026-12-05, user; issues #937
    and #862). The PET takes the water cycle's `min(η A / L,
    evaporation_limit)` at the cell's temperature (§ 4.2), and above
    $T_e$ the limit holds its edge value $\rho_a(T_e) V (1 - RH)$, as
    η holds $\eta_e$. Earth's $A$ for the fit is CERES × 0.579 (the
    share of #937). $f_w$ refitted: AI₅₀ 0.135, slope 4.23.

13. **Sublimation of the pack** (2026-12-05, user; issue #979, § 2.5).
    Option (a), not a threshold (b); the snowfall excess (c) is #983.
    Free convection, Schorghofer (2020) Eqs. 19 and 29-30 with C = 0.14
    (Mills 2001), dry far field, no wind, no diurnal cycle, over the
    cold share of each step's logistic; growing without bound as the
    vapour pressure nears the surface pressure, the whole pack at and
    beyond it; none when the air is lighter than vapour or has no dry
    gas (amended after the branch's review, same day). Viscosity:
    Chapman-Enskog with Neufeld et al.'s collision integral and Svehla's
    Lennard-Jones parameters, Wilke's mixture. Diffusivity: Burgess
    (2024) for N₂ (also O₂, Ar) and CO₂, Fuller's ratio for CH₄, NH₃ (to
    N₂) and SO₂ (to CO₂), Blanc's law in the mixture. No factor fitted
    to the laboratory rates. Without wind and the diurnal cycle the law
    is low; its dry far field makes it high near the frost point: a
    bound neither way. The vegetation fit is on WorldClim and CGLS, not
    on the engine, so AI₅₀ and the slope do not move.
14. **Water below the triple point** (2026-12-06, user; issue #1011,
    § 3.7): option (B). The cycle and the frozen sea stay; the system
    engine publishes whether liquid water can stand at the surface,
    from the law `surface.liquid` reads, and the world lays no soil and
    no salt where it cannot (system engine 32, world engine 14).

### Open for the design

Nothing is left open for the design: how a part-melted step counts, the
age of fresh rock and what the rock rule reads, the order in which the
material rules apply, and which PET law the map uses (decision 11) are
decided above (2026-12-04). What is not
known is in § 5.

## Sources

Titles are given only where the document read shows them; the others
are cited by authors, year, journal, volume and first page.

- Amundson, R., et al. (2008). "On the in situ aqueous alteration of
  soils on Mars". *Geochimica et Cosmochimica Acta* 72, 3845.
  [USGS record](https://www.usgs.gov/publications/situ-aqueous-alteration-soils-mars).
  Abstract only.
- Aschonitis, V., et al. (2022). *Earth System Science Data* 14, 163.
  [Article](https://essd.copernicus.org/articles/14/163/2022/essd-14-163-2022.html).
  Thornthwaite's equations and Willmott's adjustment read; the arid
  bias read in the article (ESSD 14, 163, p. 164, Table 2).
- Bamber, J. L., et al. (2018), as cited for the ice share of land by a
  page of Cambridge Core.
  [Page](https://www.cambridge.org/core/product/202DD32784F5798505B1CCAB279225E4).
  Bamber et al. not read.
- Barnes, R., Lehman, C., Mulla, D. (2014). *Computers & Geosciences*
  62, 117. [arXiv:1511.04463](https://arxiv.org/abs/1511.04463). Read.
- Bart, G. D. (2025). *The Planetary Science Journal* 6, 36.
  [doi:10.3847/PSJ/ada24e](https://doi.org/10.3847/PSJ/ada24e). Read.
- Bartolini, E., Allamano, P., Laio, F., Claps, P. (2011). *Hydrology
  and Earth System Sciences* 15, 1661.
  [PDF](https://hess.copernicus.org/articles/15/1661/2011/hess-15-1661-2011.pdf).
  Eqs. 2-8 read.
- Berdugo, M., et al. (2020). *Science*.
  [doi:10.1126/science.aay5958](https://doi.org/10.1126/science.aay5958).
  Abstract only.
- Berdugo, M., et al. (2022). "Prevalence and drivers of abrupt
  vegetation shifts in global drylands". *PNAS*.
  [PMC9618119](https://pmc.ncbi.nlm.nih.gov/articles/PMC9618119/). Read.
- Blanc, A. (1908). *Journal de Physique Théorique et Appliquée* 7, 825.
  Read; the mixture law as Poling et al. (2001) Eq. 11-7.4.
- Bockheim, J. G. (1997). *Soil Science Society of America Journal* 61,
  224. Abstract seen through a search summary only.
- Buchhorn, M., et al. (2020). Copernicus Global Land Service: Land
  Cover 100m: collection 3: epoch 2019: Globe, V3.0.1. Zenodo.
  [doi:10.5281/zenodo.3939050](https://doi.org/10.5281/zenodo.3939050).
  CC-BY 4.0.
- Burgess, D. R. (2024). NIST Technical Note 2279.
  [doi:10.6028/NIST.TN.2279](https://doi.org/10.6028/NIST.TN.2279). Read: the
  H₂O-N₂ and H₂O-CO₂ diffusivity fits, from Hellmann (2019, the H₂O-CO₂
  paper read, the H₂O-N₂ one not), and the only H₂O-N₂ value it prints,
  0.254 cm² s⁻¹ at 298 K (Table 1a).
- Certini, G., Ugolini, F. C. (2013). "An updated, expanded, universal
  definition of soil". *Geoderma* 192, 378.
  [doi:10.1016/j.geoderma.2012.07.008](https://doi.org/10.1016/j.geoderma.2012.07.008).
  Abstract only.
- Certini, G., et al. (2020). "Disambiguating the soils of Mars".
  *Planetary and Space Science* 186, 104922.
  [doi:10.1016/j.pss.2020.104922](https://doi.org/10.1016/j.pss.2020.104922).
  Abstract only; the postprint was refused (HTTP 403).
- Chittenden, J. D., et al. (2008). *Icarus* 196, 477. Abstract only.
- Dittmann, A., et al. (2016). *Atmospheric Chemistry and Physics* 16,
  6883. Read: Dome F accumulation 27.3 mm w.e. a year at −57.7 °C;
  synoptic events 60 % and diamond dust about 40 % of the year's
  precipitation (§ 2.6).
- Dixon, J. L., von Blanckenburg, F. (2012). *Comptes Rendus
  Geoscience* 344, 597.
  [doi:10.1016/j.crte.2012.10.012](https://doi.org/10.1016/j.crte.2012.10.012).
  Read.
- Douglas, T. A., Mellon, M. T. (2019). *Nature Communications* 10,
  1716. [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC6461685).
  Read (Europe PMC text).
- EnVision proposal (2017).
  [arXiv:1703.09010](https://arxiv.org/abs/1703.09010). Read, p. 7.
- Ewing, S. A., et al. (2006). *Geochimica et Cosmochimica Acta* 70,
  5293. Not read: the P/PET < 0.05 threshold seen through a citing
  paper.
- Fassett, C. I., et al. Conference poster on the depth to bedrock on
  Mars.
  [NTRS PDF](https://ntrs.nasa.gov/api/citations/20170012357/downloads/20170012357.pdf).
  Read; not peer reviewed.
- Fenghour, A., Wakeham, W. A., Vesovic, V. (1998). *Journal of
  Physical and Chemical Reference Data* 27, 31. Read: the CO₂
  viscosity at 300 K and 0.1 MPa, 15.02 µPa s (Appendix IV), used as a
  check.
- Fick, S. E., Hijmans, R. J. (2017). WorldClim 2.1. *International
  Journal of Climatology*.
  [doi:10.1002/joc.5086](https://doi.org/10.1002/joc.5086).
- Fortuin, J. P. F., Oerlemans, J. (1990). *Annals of Glaciology* 14,
  78. Read: p. 80, Eq. 1 (`T_f = 0.67 T_s + 88.9`, after Jouzel &
  Merlivat 1984) and the saturation pressure at `T_f` as the upper
  limit of the vapour available, after Robin 1977 (§ 2.6).
- Frieler, K., et al. (2015). *Nature Climate Change* 5, 348. Read:
  Antarctic accumulation "5±1% K⁻¹" (§ 2.6).
- Fuller, E. N., Schettler, P. D., Giddings, J. C. (1966). *Industrial
  & Engineering Chemistry* 58(5), 18. Read; used as Poling et al. (2001)
  Eq. 11-4.4 and Table 11-1.
- Gerrits, A. M. J., Savenije, H. H. G., Veling, E. J. M., Pfister, L.
  (2009). *Water Resources Research* 45, W04403. Read: Table 1, p. 2,
  Budyko's (1974) curve (§ 2.6).
- Good, S. P., Caylor, K. K. (2011). *PNAS* 108, 4902.
  [PMC3064349](https://pmc.ncbi.nlm.nih.gov/articles/PMC3064349/).
  Equations not read (images).
- Goordial, J., et al. (2016). *The ISME Journal* 10, 1613.
  [PMC4918446](https://pmc.ncbi.nlm.nih.gov/articles/PMC4918446/).
  Read: abstract, site climate and unfrozen water.
- Greve, P., et al. (2016). *Hydrology and Earth System Sciences* 20,
  2195. Read: p. 2196, the steady state of the supply limit at mean
  annual scales (§ 2.6).
- Gumsley, A. P., et al. (2017). *PNAS* 114, 1811.
  [doi:10.1073/pnas.1608824114](https://doi.org/10.1073/pnas.1608824114).
  Abstract.
- Hellmann, R. (2019). *Fluid Phase Equilibria* 485, 251.
  [doi:10.1016/j.fluid.2018.11.033](https://doi.org/10.1016/j.fluid.2018.11.033).
  Read (preprint): Table 4, the dilute-gas ρ_m D of H₂O in CO₂; the
  map's diffusivity is within 1.4 % of it at 250, 273.15 and 298.15 K
  (the `x1 → 0` column).
- Hijmans, R. J. R package `meteor`, `pet.R`.
  [Source](https://rdrr.io/cran/meteor/src/R/pet.R).
- Hopkins, D. W., et al. (2006). "Controls on the distribution of
  productivity and organic resources in Antarctic Dry Valley soils".
  *Proceedings of the Royal Society B* 273, 2687.
  [PMC1635502](https://pmc.ncbi.nlm.nih.gov/articles/PMC1635502). § 1 read.
- Hu, R., Cahoy, K., Zuber, M. T. (2012). *Journal of Geophysical
  Research* 117, E07002.
  [NTRS PDF](https://ntrs.nasa.gov/api/citations/20140005989/downloads/20140005989.pdf).
  Read.
- Huybers, K., Rupper, S., Roe, G. H. (2015). *Climate Dynamics*.
  [PDF](https://earthweb.ess.washington.edu/roe/GerardWeb/Publications_files/HuybersRupperRoe_Lakes_ClimDyn15.pdf).
  Read.
- Hvidberg, C. S., et al. (2012). *Icarus* 221, 405. Abstract only.
- IAPWS R10-06(2009), Revised Release on the Equation of State 2006
  for H₂O Ice Ih, Table 1: the triple point, 273.16 K and 611.657 Pa,
  as `science::water` takes it (`TRIPLE_POINT_PRESSURE`).
- Ingersoll, A. P. (1970). *Science* 168, 972; reprinted in IAU
  Symposium 40 (1971), 247. The reprint read.
- Joulaud, et al. Regolith thickness across the Borealis Planitia
  region of Mercury, CRPG.
  [Page](https://crpg.univ-lorraine.fr/regolith-thickness-across-the-borealis-planitia-region-of-mercury/).
  Read.
- Kane, S. R., et al. (2019). Venus as a Laboratory for Exoplanetary
  Science. *J. Geophys. Res. Planets*. arXiv:1908.02783.
- Kok, J. F., Parteli, E. J. R., Michaels, T. I., Karam, D. B. (2012).
  *Reports on Progress in Physics*.
  [arXiv:1201.4353](https://arxiv.org/abs/1201.4353). Read.
- Kounaves, S. P., et al. (2010). *Environmental Science & Technology*
  44, 2360. Read.
- Lancaster, N. (2023). *Geomorphology of Desert Dunes*. Cambridge
  University Press, ch. 1.
  [Excerpt](https://assets.cambridge.org/97811084/20884/excerpt/9781108420884_excerpt.pdf).
- Lancaster, N., Helm, P. (2000). *Earth Surface Processes and
  Landforms*. [USGS record](https://pubs.usgs.gov/publication/70022901).
  Abstract.
- Lemmon, E. W., Jacobsen, R. T. (2004). *International Journal of
  Thermophysics* 25, 21. Read: N₂ and air viscosities used as checks.
- Levy, J. (2021). "Episodic basin-scale soil moisture anomalies
  associated with high relative humidity events in the McMurdo Dry
  Valleys, Antarctica". *Antarctic Science* 33, 533.
  [doi:10.1017/S0954102021000341](https://doi.org/10.1017/S0954102021000341).
  Read, pp. 533-535.
- Loeb, N. G., et al. (2018). *Journal of Climate* 31, 895.
  [doi:10.1175/JCLI-D-17-0208.1](https://doi.org/10.1175/JCLI-D-17-0208.1).
  Data: CERES EBAF-TOA Ed4.2.1,
  [doi:10.5067/TERRA-AQUA-NOAA20/CERES/EBAF_L3B004.2.1](https://doi.org/10.5067/TERRA-AQUA-NOAA20/CERES/EBAF_L3B004.2.1),
  the obs4MIPs copy (`rsdt`, `rsut`).
- Lyons, T. W., Reinhard, C. T., Planavsky, N. J. (2014). *Nature* 506,
  307. [doi:10.1038/nature13068](https://doi.org/10.1038/nature13068).
  As cited by `science::life`.
- Maes, W. H., et al. (2019). *Hydrology and Earth System Sciences* 23,
  925. [doi:10.5194/hess-23-925-2019](https://doi.org/10.5194/hess-23-925-2019).
  Radiation-driven methods best, temperature-based lowest correlation.
- Marchant, D. R., Head, J. W. (2007). *Icarus* 192, 187. Not read:
  its zones quoted by Salvatore & Levy (2021).
- McCabe, G. J., Markstrom, S. L. (2007). USGS Open-File Report
  2007-1088.
  [PDF](https://pubs.usgs.gov/of/2007/1088/pdf/of07-1088_508.pdf).
  Read; equations not extracted.
- Morris, J. L., et al. (2018). *PNAS* 115, E2274.
  [doi:10.1073/pnas.1719588115](https://doi.org/10.1073/pnas.1719588115).
  Read.
- Moussa, R., Lhomme, J.-P. (2016). *Hydrology and Earth System
  Sciences* 20, 4867. Read: Table 1, p. 4868 (§ 2.6).
- Murphy, D. M., Koop, T. (2005). *Quarterly Journal of the Royal
  Meteorological Society* 131, 1539. The ice saturation pressure, Eq. 7,
  used for the derived scaling of § 2.6.
- Naar, J., et al. (2023). SF2A 2023, 387. Read.
- Navarro, T., et al. (2014). *Journal of Geophysical Research:
  Planets* 119, 1479. [arXiv:1310.1010](https://arxiv.org/abs/1310.1010).
  Read.
- Neely, A. B., DiBiase, R. A., et al. "Bedrock fracture density
  controls on hillslope erodibility in steep, rocky landscapes".
  Preprint. [NSF PAR](https://par.nsf.gov/servlets/purl/10133074). Read.
- Ohmura, A., Kasser, P., Funk, M. (1992). "Climate at the equilibrium
  line of glaciers". *Journal of Glaciology* 38(130), 397.
  [PDF](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/8DCF1C24E32A6781CC365853535CD16F/S0022143000002276a.pdf/climate-at-the-equilibrium-line-of-glaciers.pdf).
  Read.
- Poling, B. E., Prausnitz, J. M., O'Connell, J. P. (2001). *The
  Properties of Gases and Liquids*, 5th ed. McGraw-Hill. Read: Eqs.
  9-3.9, 9-4.3, 9-5.13 to 9-5.15, 11-4.4, 11-7.4, Table 11-1; Appendix
  B not read.
- Raynolds, M. K., Walker, D. A., Maier, H. A. (2006). *Remote Sensing
  of Environment* 102, 271.
  [PDF](https://www.geobotany.uaf.edu/library/pubs/RaynoldsMK2006_RSE102_271.pdf).
  Read.
- Richardson, M. I., Wilson, R. J. (2002). *Journal of Geophysical
  Research* 107(E5), 5031.
  [PDF](https://www.gfdl.noaa.gov/bibliography/related_files/richardson0202.pdf).
  Read: pp. 7-2, 7-5, 7-11, 7-12 (the hemispheric exchange, the
  surface deposition scheme, the net loss to the south cap; § 2.6).
- Robinson, D. A. (1993). *Annals of Glaciology* 17.
  [PDF](https://climate.rutgers.edu/stateclim_v1/robinson_pubs/refereed/Robinson_1993_hemispheric.pdf).
  Read.
- Rodell, M., et al. (2015). *Journal of Climate* 28, 8289. Read:
  § 5a, p. 8302, the global land water budget (§ 2.6).
- Rodriguez-Caballero, E., et al. (2018). *Nature Geoscience* 11, 185.
  [doi:10.1038/s41561-018-0072-1](https://doi.org/10.1038/s41561-018-0072-1).
  Abstract.
- Rutgers University Global Snow Lab. Monthly area of snow extent (NH
  SCE CDR v01r01).
  [Table](https://climate.rutgers.edu/snowcover/table_area.php?ui_set=1&ui_sort=0),
  fetched 2026-12-03.
- Safaee, S., Wang, J. (2020). PANGAEA.
  [doi:10.1594/PANGAEA.913152](https://doi.org/10.1594/PANGAEA.913152).
  Read.
- Salvatore, M. R., Levy, J. S. (2021). "The McMurdo Dry Valleys of
  Antarctica: a geological, environmental, and ecological analog to the
  Martian surface and near surface", ch. 11, Elsevier.
  [doi:10.1016/B978-0-12-820245-6.00011-2](https://doi.org/10.1016/B978-0-12-820245-6.00011-2).
  Read: § on the microclimate zones, p. 302, and Table 11.1.
- Sankaran, M., et al. (2005). *Nature* 438, 846.
  [Repository PDF](https://researchspace.csir.co.za/bitstream/handle/10204/2072/sankaran_2005.pdf).
  Read.
- Schorghofer, N. (2020). *The Astrophysical Journal* 890, 49.
  [doi:10.3847/1538-4357/ab612f](https://doi.org/10.3847/1538-4357/ab612f).
  Read.
- Schorghofer, N., Aharonson, O. (2005). *Journal of Geophysical
  Research* 110, E05003. Read.
- Siler, N., Roe, G. H., Armour, K. C., Feldl, N. (2018). *Climate
  Dynamics* 52, 3983.
  [doi:10.1007/s00382-018-4359-0](https://doi.org/10.1007/s00382-018-4359-0).
  Eqs. 10-13.
- Smith, M. D. (2002). *Journal of Geophysical Research* 107(E11).
  Read (NTRS preprint).
- Spiga, A., et al. (2017). *Nature Geoscience* 10, 652. Read (HAL).
- Stein, W. E., et al. (2007). *Nature* 446, 904.
  [doi:10.1038/nature05705](https://doi.org/10.1038/nature05705).
  Abstract.
- Stenni, B., et al. (2016). *The Cryosphere* 10, 2415. Read: § 1, p. 2418,
  Dome C at −54.5 °C (10 m) and about 25 mm w.e. a year (§ 2.6).
- Stockert, F., Euskirchen, E. S., Stuefer, S. L. (2025). *The
  Cryosphere* 19, 1739. Abstract read.
- Strother, P. K., et al. (2011). *Nature* 473, 505.
  [doi:10.1038/nature09943](https://doi.org/10.1038/nature09943).
  Abstract.
- Svehla, R. A. (1962). NASA Technical Report R-132. Read: Eq. 1 and
  Table I(a).
- Tamppari, L. K., et al. "McMurdo Dry Valleys, Antarctica – A Mars
  Phoenix Mission Analog". Lunar and Planetary Science Conference
  abstract. [NSF PAR](https://par.nsf.gov/servlets/purl/10322589).
  Read; not peer reviewed.
- Thornthwaite, C. W. (1948). *Geographical Review* 38, 55.
  [doi:10.2307/210739](https://doi.org/10.2307/210739). Not read.
- Thornthwaite, C. W., Mather, J. R. (1957). *Publications in
  Climatology* 10(3), pp. 209 and 226 (Table 5). Read.
- van der Ent, R. J., Tuinenburg, O. A. (2017). *Hydrology and Earth
  System Sciences* 21, 779. Abstract read: Earth's mean residence time
  of atmospheric water, 8.9 days after Trenberth 1998 (§ 2.6).
- van Wijk, W. R., de Vries, D. A. (1954). *Netherlands Journal of
  Agricultural Science* 2, 105.
  [doi:10.18174/njas.v2i2.17849](https://doi.org/10.18174/njas.v2i2.17849).
  p. 107 read.
- Walker, D. A., et al. (2003). *Journal of Geophysical Research*
  108(D2), 8169.
  [doi:10.1029/2001JD000986](https://doi.org/10.1029/2001JD000986).
  Read.
- Walker, D. A., et al. (2005). *Journal of Vegetation Science* 16, 267.
  [PDF](https://www.geobotany.uaf.edu/library/pubs/WalkerDA2005_jvs16_267.pdf).
  Table 1 read (p. 270).
- Wang, J., et al. (2018). *Nature Geoscience* 11, 926.
  [PMC6267997](https://pmc.ncbi.nlm.nih.gov/articles/PMC6267997/). Read.
- Whiteway, J. A., et al. (2009). *Science* 325, 68. Read.
- Wilke, C. R. (1950). *Journal of Chemical Physics* 18, 517.
  [doi:10.1063/1.1747673](https://doi.org/10.1063/1.1747673). Read.
- Willmott, C. J., Rowe, C. M., Mintz, Y. (1985). *Journal of
  Climatology* 5, 589.
  [doi:10.1002/joc.3370050602](https://doi.org/10.1002/joc.3370050602).
  Read in the 1984 manuscript, NASA-CR-173289 (NTRS 19840009661),
  appendix 2, p. 3.
- Zomer, R. J., et al. (2008). *Agriculture, Ecosystems & Environment*
  126, 67. As cited by Berdugo et al. (2022); not read.
- Zomer, R. J., et al. (2022). *Scientific Data* 9, 409.
  [PMC9287331](https://pmc.ncbi.nlm.nih.gov/articles/PMC9287331/). Read.

## Appendix: the vegetation fit, reproducible

The scripts below reproduce the superseded Thornthwaite fit. The
engine-PET refits (#933, then decision 12) use the same data and
binning with `pet.py`, `ceres_bands.py` and `analyse.py`, not
reproduced here; for decision 12 `pet.py` gains `limit` (a port of
`bulk_limit`) and `analyse.py` reads the share and the cap from the
environment (`SHARE=0.579 CAP=1`).

Python 3 with numpy, scipy, rasterio and matplotlib. Layout: `data/`
for the downloads, `scripts/` for the code, run from the parent
directory. `data/rec.json` is the Zenodo record's metadata,
`https://zenodo.org/api/records/3939050`, saved first:

```bash
mkdir -p data scripts
curl -sSL -o data/rec.json https://zenodo.org/api/records/3939050
bash scripts/download.sh
for l in Bare Snow PermanentWater SeasonalWater BuiltUp Crops; do
  python3 -I scripts/aggregate.py "$l"
done
python3 -I scripts/climate.py   # self-check of the PET
python3 -I scripts/analyse.py   # tables, fits, fit_median_p90.png
```

### download.sh

```bash
#!/bin/bash
# Downloads CGLS-LC100 2019 layers + WorldClim 2.1 10', verifies md5.
cd "$(dirname "$0")/../data"
python3 -I - <<'PY'
import json,subprocess,hashlib,os
r=json.load(open('rec.json'))
want=['Bare','Snow','PermanentWater','SeasonalWater','BuiltUp','Crops']
for f in r['files']:
    if '2019' in f['key'] and any(f'_{w}-CoverFraction' in f['key'] for w in want):
        k=f['key']
        subprocess.run(['curl','-sSL','-C','-','--retry','5','-o',k,f['links']['self']],check=True)
        h=hashlib.md5()
        with open(k,'rb') as fh:
            for b in iter(lambda:fh.read(1<<24),b''):h.update(b)
        print(k,'md5',h.hexdigest()==f['checksum'].split(':')[1],flush=True)
PY
for v in tavg prec; do curl -sSL -C - --retry 5 -O https://geodata.ucdavis.edu/climate/worldclim/2_1/base/wc2.1_10m_$v.zip; unzip -oq wc2.1_10m_$v.zip -d wc_$v; done
echo DONE
```

### aggregate.py

```python
"""Aggregate a CGLS-LC100 layer (1/1008 deg, 80N..60S) to WorldClim 10' cells (168x168 px, exact).
Output data/agg_<layer>.npz: mean (valid pixels, %), n (valid pixels per cell). Rows = lat 80N..60S (840 rows)."""
import sys, glob, numpy as np, rasterio
layer = sys.argv[1]
f = glob.glob(f'data/PROBAV*_{layer}-CoverFraction-layer_EPSG-4326.tif')[0]
K = 168; R = 840; C = 2160
S = np.zeros((R, C), np.float64); N = np.zeros((R, C), np.int32)
with rasterio.open(f) as d:
    assert (d.width, d.height) == (C*K, R*K)
    for r in range(R):
        a = d.read(1, window=((r*K, (r+1)*K), (0, C*K))).reshape(K, C, K)
        v = a != 255
        N[r] = v.sum(axis=(0, 2))
        S[r] = np.where(v, a, 0).astype(np.uint32).sum(axis=(0, 2))
        if r % 100 == 0: print(layer, r, flush=True)
np.savez_compressed(f'data/agg_{layer}.npz', mean=np.where(N > 0, S/np.maximum(N, 1), np.nan), n=N)
```

### climate.py

```python
"""Thornthwaite PET, AI and SWI from 12 monthly T (degC) and P (mm) arrays (vectorised)."""
import numpy as np
MD = np.array([31,28,31,30,31,30,31,31,30,31,30,31])
MID = np.array([15.5,45,74.5,105,135.5,166,196.5,227.5,258,288.5,319,349.5])  # mid-month day of year (non-leap)
C2 = 32.24  # Willmott et al. 1985 (see report for the 32.25 variant)

def daylength_hours(lat_deg, doy):
    # Spencer-free simple: Cooper declination; N = 24/pi * acos(-tan(phi) tan(dec)) clipped for polar day/night
    dec = np.radians(23.45) * np.sin(2*np.pi*(284+doy)/365.0)
    x = -np.tan(np.radians(lat_deg))[..., None] * np.tan(dec)
    return 24/np.pi*np.arccos(np.clip(x, -1, 1))

def pet_monthly(T, lat, c2=C2):
    """T: (n,12) degC, lat: (n,) deg. Returns (n,12) mm/month, corrected for day length and month length."""
    Tp = np.where(T > 0, T, 0.0)
    J = ((Tp/5.0)**1.514).sum(axis=1, keepdims=True)
    a = 6.75e-7*J**3 - 7.71e-5*J**2 + 1.792e-2*J + 0.49239
    with np.errstate(divide='ignore', invalid='ignore'):
        pet = 16.0*(10*Tp/J)**a
    pet = np.where(J > 0, pet, 0.0)
    hot = -415.85 + c2*Tp - 0.43*Tp**2
    pet = np.where(Tp >= 26.5, hot, pet)
    pet = np.where(Tp <= 0, 0.0, pet)
    N = daylength_hours(lat, MID)
    return pet * (N/12.0) * (MD/30.0)

def indices(T, P, lat, c2=C2):
    pet = pet_monthly(T, lat, c2).sum(axis=1)
    swi = np.where(T > 0, T, 0.0).sum(axis=1)
    with np.errstate(divide='ignore', invalid='ignore'):
        ai = np.where(pet > 0, P.sum(axis=1)/pet, np.nan)
    return ai, swi, pet

if __name__ == '__main__':  # self-check against Thornthwaite's textbook case: constant 15 degC at 0 deg lat
    T = np.full((1,12), 15.0); out = pet_monthly(T, np.array([0.0]))
    print(out.sum(), 'mm/yr for T=15 equator (expected ~ 700-760 order)')
    assert 650 < out.sum() < 800
    T = np.full((1,12), 30.0); h = pet_monthly(T, np.array([0.0])).sum()
    print(h); assert 1500 < h < 2000
```

(The self-check bounds are loose sanity checks of the code, not sourced
values.)

### analyse.py

```python
import numpy as np, rasterio, json, sys
sys.path.insert(0, 'scripts')
from climate import indices
from scipy.optimize import curve_fit
import matplotlib; matplotlib.use('Agg'); import matplotlib.pyplot as plt
L = ['Bare','Snow','PermanentWater','SeasonalWater','BuiltUp','Crops']
g = {l: np.load(f'data/agg_{l}.npz') for l in L}
R0, R1 = 60, 900
def wc(v):
    out = []
    for m in range(1, 13):
        with rasterio.open(f'data/wc_{v}/wc2.1_10m_{v}_{m:02d}.tif') as d:
            a = d.read(1).astype(np.float64); nd = d.nodata
            a[(a == nd) | (a < -1e30)] = np.nan; out.append(a)
    return np.stack(out, -1)
T = wc('tavg')[R0:R1]; P = wc('prec')[R0:R1]
lat = 90 - (np.arange(R0, R1) + 0.5)/6.0
LAT = np.repeat(lat[:, None], 2160, 1)
npx = g['Bare']['n'].astype(float)
ok = npx >= 0.5*168*168
for l in L: ok &= g[l]['n'] > 0.5*168*168
ok &= ~np.isnan(T).any(-1) & ~np.isnan(P).any(-1)
M = {l: g[l]['mean'] for l in L}
veg = np.clip(100 - M['Bare'] - M['Snow'] - M['PermanentWater'] - M['SeasonalWater'] - M['BuiltUp'], 0, None)
den = 100 - M['Snow'] - M['PermanentWater'] - M['SeasonalWater'] - M['BuiltUp']
ok &= den >= 10          # at least 10 % of the cell is dry, snow-free, unbuilt ground
vs = np.clip(veg/np.where(den > 0, den, np.nan), 0, 1)
bs = np.clip(M['Bare']/np.where(den > 0, den, np.nan), 0, 1)
wgt = np.cos(np.radians(LAT))*npx/(168*168)
def run(c2):
    ai = np.full(ok.shape, np.nan); swi = ai.copy(); pet = ai.copy()
    a, s, p = indices(T[ok], P[ok], LAT[ok], c2)
    ai[ok], swi[ok], pet[ok] = a, s, p
    return ai, swi, pet
AI, SWI, PET = run(32.24)
AI25, _, _ = run(32.25)
print('land cells', ok.sum(), 'PET==0 cells', (ok & (PET <= 0)).sum(), 'max |dAI| 32.25 vs 32.24', np.nanmax(np.abs(AI25-AI)/AI))
R = []
def w(*a):
    s = ' '.join(str(x) for x in a); print(s); R.append(s)

# global shares (cos-weighted land area; cells with valid land, PET>0 not needed)
land = ok.copy()
def share(mask, label):
    ww = wgt[mask]; W = ww.sum()
    w(f'| {label} | {mask.sum()} | {np.sum(ww*veg[mask]/100)/W:.3f} | {np.sum(ww*M["Bare"][mask]/100)/W:.3f} | {np.sum(ww*M["Snow"][mask]/100)/W:.3f} | {np.sum(ww*(M["PermanentWater"][mask]+M["SeasonalWater"][mask])/100)/W:.3f} | {np.sum(ww*vs[mask])/W:.3f} |')
w('GLOBAL_SHARES  (fractions of cell area, cos-weighted; last col = vegetated share of dry ground)')
w('| set | cells | veg | bare | snow | water | veg share of dry |'); w('|---|---|---|---|---|---|---|')
for cr in (10, 20, 50, 101):
    base = land & (M['Crops'] <= cr) if cr < 101 else land
    nm = f'crops<={cr}' if cr < 101 else 'all cells (crops incl.)'
    share(base & (SWI > 35), f'SWI>35, {nm}'); share(base & (SWI <= 35), f'SWI<=35, {nm}')
w('')

edges = np.logspace(np.log10(0.02), np.log10(10), 27)
ctr = np.sqrt(edges[:-1]*edges[1:])
def f_logi(x, s, a50): return 1/(1+np.exp(-s*(np.log(x)-np.log(a50))))
def f_exp(x, k): return 1-np.exp(-k*x)
def f_weib(x, a, b): return 1-np.exp(-(x/a)**b)
def f_hyp(x, K): return x/(x+K)
def f_hyp2(x, K, n): return x**n/(x**n+K**n)
forms = {'logistic ln AI (s, AI50)': (f_logi, [1.5, 0.3]), '1-exp(-k AI) (k)': (f_exp, [3.]),
         'Weibull 1-exp(-(AI/a)^b) (a,b)': (f_weib, [0.3, 1.]), 'AI/(AI+K) (K)': (f_hyp, [0.2]),
         'Hill AI^n/(AI^n+K^n) (K,n)': (f_hyp2, [0.2, 2.])}
def fit(x, y, f, p0):
    p, _ = curve_fit(f, x, y, p0=p0, maxfev=20000); r = y - f(x, *p)
    return p, np.sqrt(np.mean(r**2)), 1 - np.sum(r**2)/np.sum((y-y.mean())**2)
def table(cr, tag, plot=False):
    m = ok & (SWI > 35) & (M['Crops'] <= cr) & np.isfinite(AI)
    a, v = AI[m], vs[m]; b = np.digitize(a, edges)-1
    rows = []
    for i in range(len(ctr)):
        s = v[b == i]
        if len(s) >= 30: rows.append((ctr[i], len(s), *np.percentile(s, [25, 50, 75, 90])))
    rows = np.array(rows)
    w(f'### {tag}: crops<={cr}%, SWI>35: {m.sum()} cells')
    w('| AI (bin centre) | n | p25 | median | p75 | p90 |'); w('|---|---|---|---|---|---|')
    for r in rows: w(f'| {r[0]:.3f} | {int(r[1])} | {r[2]:.3f} | {r[3]:.3f} | {r[4]:.3f} | {r[5]:.3f} |')
    res = {}
    for q, col in (('median', 3), ('p90', 5)):
        w(f'Fits to bin {q}:'); w('| form | params | RMSE | R2 |'); w('|---|---|---|---|')
        for nme, (f, p0) in forms.items():
            try:
                p, rm, r2 = fit(rows[:, 0], rows[:, col], f, p0)
                w(f'| {nme} | {", ".join(f"{x:.4g}" for x in p)} | {rm:.4f} | {r2:.4f} |'); res[(q, nme)] = p
            except Exception as e: w(f'| {nme} | fail {e} | | |')
        w('')
    w('Restricted to AI<=3 (bins above are depressed by cold/high-relief cells where Thornthwaite PET is small):')
    kk = rows[:, 0] <= 3
    for q, col in (('median', 3), ('p90', 5)):
        for nme in ('logistic ln AI (s, AI50)', 'Weibull 1-exp(-(AI/a)^b) (a,b)'):
            f, p0 = forms[nme]; p, rm, r2 = fit(rows[kk, 0], rows[kk, col], f, p0)
            w(f'| {q} AI<=3 | {nme} | {", ".join(f"{x:.4g}" for x in p)} | RMSE {rm:.4f} | R2 {r2:.4f} |')
    w('')
    for q, col in (('median', 3), ('p90', 5)):
        xs = np.logspace(-2, 1.3, 4000); y = np.interp(np.log(xs), np.log(rows[:, 0]), rows[:, col])
        cr_ = []
        for lv in (0.05, 0.5, 0.9):
            i = np.where(y >= lv)[0]; cr_.append(f'{xs[i[0]]:.3f}' if len(i) else 'n/a')
        w(f'AI where {q} crosses 0.05 / 0.5 / 0.9 (interpolated bins): ' + ' / '.join(cr_))
    w('')
    if plot:
        fig, ax = plt.subplots(1, 2, figsize=(11, 4.2), dpi=100)
        x = rows[:, 0]; xs = np.logspace(-2, 1, 300)
        ax[0].fill_between(x, rows[:, 2], rows[:, 4], color='0.85', label='p25-p75')
        ax[0].plot(x, rows[:, 3], 'ko', ms=4, label='median'); ax[0].plot(x, rows[:, 5], 'b^', ms=4, label='p90')
        for q, c in (('median', 'k'), ('p90', 'b')):
            for nme, ls in (('logistic ln AI (s, AI50)', '-'), ('1-exp(-k AI) (k)', '--')):
                if (q, nme) in res: ax[0].plot(xs, forms[nme][0](xs, *res[(q, nme)]), c+ls, lw=1, label=f'{q} {nme.split(" (")[0]}')
        ax[0].set_xscale('log'); ax[0].set_xlabel('AI = P/PET (Thornthwaite)'); ax[0].set_ylabel('vegetated share of dry ground'); ax[0].legend(fontsize=7); ax[0].set_title(f'crops<={cr}%, SWI>35')
        for nme, mk in (('logistic ln AI (s, AI50)', 'o'), ('1-exp(-k AI) (k)', 's'), ('Weibull 1-exp(-(AI/a)^b) (a,b)', '^')):
            if ('median', nme) in res: ax[1].plot(x, rows[:, 3]-forms[nme][0](x, *res[('median', nme)]), mk+'-', ms=3, lw=.7, label=nme.split(' (')[0])
        ax[1].axhline(0, c='k', lw=.5); ax[1].set_xscale('log'); ax[1].set_xlabel('AI'); ax[1].set_ylabel('median - fit'); ax[1].legend(fontsize=7); ax[1].set_title('residuals of the median fits')
        fig.tight_layout(); fig.savefig('fit_median_p90.png'); plt.close(fig)
    return rows, res
for cr in (20, 10, 50): table(cr, 'MAIN' if cr == 20 else 'SENS', plot=(cr == 20))
# 32.25 sensitivity
AI_save = AI; AI = AI25; w('--- with 32.25 coefficient ---'); table(20, 'C2=32.25'); AI = AI_save
open('analysis_out.txt', 'w').write('\n'.join(R))
```

`analysis_out.txt` holds every table of § 4.2 and § 7, bin by bin.

### ceres_steps.py (#935)

CERES's absorbed sunlight per engine band and season step, the table
`CERES_ABSORBED` of `crates/system/src/planet/climate/ceres_tests.rs`
(values under 0 set to 0 there). Python 3 with numpy and netCDF4; the
two files from ESGF ORNL, SHA-256
`3e4cd4ad8f1c283369cd2dd385ac3f655c4e10c9ed2a6b954b829097a61125e8`
(`rsdt`) and
`6869b2207d86ec6581a6518f63b65f41fc209dda4ea5e64afbf6f3b6d47ea592`
(`rsut`):

```bash
B=https://esgf-node.ornl.gov/thredds/fileServer/user_pub_work/obs4MIPs/NASA-LaRC/CERES-EBAF-4-2-1/mon
mkdir -p ceres
for v in rsdt rsut; do
  curl -sSL -o ceres/${v}_mon_CERES-EBAF-4-2-1_NASA-GISS_gn_200003-202509.nc \
    $B/$v/gn/v20260220/${v}_mon_CERES-EBAF-4-2-1_NASA-GISS_gn_200003-202509.nc
done
shasum -a 256 ceres/*.nc
python3 -I scripts/ceres_steps.py ceres
```

It prints the global means (absorbed 241.6, solar 340.5 W m⁻²) and the
36 rows, south first, of 12 steps from the northern spring equinox.

```python
"""CERES EBAF-TOA Ed4.2.1 absorbed sunlight (rsdt - rsut), 2001-2024
climatology, per engine band (36, equal in sin(lat), south first) and
season step (12, from the northern spring equinox)."""
import sys, numpy as np, netCDF4
d = sys.argv[1]
f = lambda v: netCDF4.Dataset(f"{d}/{v}_mon_CERES-EBAF-4-2-1_NASA-GISS_gn_200003-202509.nc")
dt, ut = f("rsdt"), f("rsut")
t = netCDF4.num2date(dt["time"][:], dt["time"].units, dt["time"].calendar)
lat = dt["lat"][:].astype(float)
absorbed = (dt["rsdt"][:] - ut["rsut"][:]).astype(float).mean(axis=2)  # zonal mean, (time, lat)
solar = dt["rsdt"][:].astype(float).mean(axis=2)
years = np.array([x.year for x in t]); months = np.array([x.month for x in t])
keep = (years >= 2001) & (years <= 2024)
clim = np.array([absorbed[keep & (months == m)].mean(axis=0) for m in range(1, 13)])  # (12, 180)
sclim = np.array([solar[keep & (months == m)].mean(axis=0) for m in range(1, 13)])
# 1-degree cells: edges in sin(lat)
edges = np.sin(np.radians(np.linspace(-90, 90, 181)))
bands = np.linspace(-1, 1, 37)
w = np.zeros((36, 180))
for b in range(36):
    lo, hi = bands[b], bands[b + 1]
    w[b] = np.clip(np.minimum(edges[1:], hi) - np.maximum(edges[:-1], lo), 0, None)
w /= w.sum(axis=1, keepdims=True)
month_band = clim @ w.T  # (12, 36)
solar_band = sclim @ w.T
# Steps: equal twelfths of a 365.2422-day year from the equinox (day 78.5
# counted from 0, 20 March 12h). Months by calendar length (non-leap).
ml = np.array([31, 28, 31, 30, 31, 30, 31, 31, 30, 31, 30, 31], float)
mstart = np.concatenate([[0], np.cumsum(ml)])
year, eq = 365.2422, 78.5
def step_mean(series):
    out = np.zeros((12, 36))
    for s in range(12):
        a, b = eq + s * year / 12, eq + (s + 1) * year / 12
        tot = 0.0
        for m in range(12):
            for shift in (0, 365):
                lo, hi = max(a, mstart[m] + shift), min(b, mstart[m + 1] + shift)
                if hi > lo:
                    out[s] += (hi - lo) * series[m]; tot += hi - lo
        out[s] /= tot
    return out
steps = step_mean(month_band)
print("global absorbed (month-length weighted):", (month_band.mean(axis=1) * ml).sum() / ml.sum())
print("global solar:", (solar_band.mean(axis=1) * ml).sum() / ml.sum())
print("global absorbed over steps:", steps.mean())
np.save(f"{d}/steps.npy", steps); np.save(f"{d}/months.npy", month_band)
for b in range(36):
    print(f"[{', '.join(f'{steps[s, b]:.1f}' for s in range(12))}],")
```
