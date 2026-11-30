# Study: laying the zonal climate out on the map

> Written 2026-11-29 for W3a, the spatial temperature (issue #797; design
> `docs/superpowers/specs/2026-11-28-w3-spatial-climate-design.md`,
> section *What `world` does (W3a)*; studies issue #795, roadmap track
> #602). The system PR (#796, study 42) publishes a latitude and season
> profile of the surface temperature, over land and over sea, at the
> datum (sea level, or the relief's mean on a dry world). W3a turns it
> into a temperature per cell and season step. This study settles the
> three things the design leaves to it: how the temperature falls with
> height above the datum, over what distance the coast damps the land's
> seasons, and the tolerance of the check that the map's mean, brought
> back to the datum, matches the timeline's. The reader's article will be
> `docs/science/surface-temperature.md`.
>
> The calibrations below were put to the user before drafting and chosen
> on 2026-11-29: the lapse rate as a share of the dry adiabat set by the
> surface pressure; the coastal reach fitted on station normals; the
> tolerance derived, not calibrated.

## Purpose and method

The design fixes the frame: a cell's temperature at a season step is the
zonal value of its latitude, over land or sea by `relief.sea` (the mask
is the authority), cooled with its height above the datum, with the
land's seasonal swing damped toward the sea's near the coast
(`stats::distance_to`). `world` reads only `timeline` and `science`; it
never feeds back into the system, so nothing here changes the planet's
mean or its ice line.

Sources were searched in two passes (notes in the session scratchpad,
not committed). The status of each is given under Sources. Two papers
the first pass named were not reached in either: Rolland 2003 (Alps
lapse rates) and Manabe & Wetherald 1967 (the 6.5 K/km of
radiative-convective models); the AMS site refuses automated fetches.
Nothing is quoted from them; where they would matter, Minder et al. 2010
and Forget et al. 2013, which cite them or cover the same ground, are
used.

## 1. The surface lapse rate is not the air's

A lapse rate of the free air is the fall of the air's temperature with
height. The map needs another quantity: how much colder the *ground* of
a high cell is than the ground of a low one, in the time mean. Fan et
al. 2023 name it the surface lapse rate, `Γ_s = −dT_s/dZ_s`, the slope of
a regression of the time-mean surface temperature on the surface
elevation (their eq. 4), and its ratio to the dry adiabat
`Γ_ad = g / c_p` (their eq. 1, "for a well-mixed, isolated atmospheric
column without condensible species, the lapse rate is the dry adiabat"),
the relative surface lapse rate `γ = Γ_s / Γ_ad` (their eq. 5).

Why they differ: the ground's temperature is set by its own energy
budget, `SW + LW_a = σ T_s⁴ + SH` (Fan et al. 2023, eqs. 6–7). The air
reaches it through its longwave emission `LW_a` and the sensible heat
`SH`. Where the air is thin and transparent, "the major balance is
between surface emission ... and shortwave absorption", so "γ is close
to zero" (p. 5): a mountaintop gets the same sunlight as a plain and is
as warm. Where it is thick or opaque, the air's longwave heating is
weaker over highlands, and highlands are colder (p. 5). Wordsworth 2016
gives the same mechanism for early Mars: in a thick atmosphere
"sensible and radiative atmospheric heat exchange are significant and
drive Ts towards the local air temperature Ta".

### Earth

Minder, Mote & Lundquist 2010 (Cascades, several data sets) find "annual
mean lapse rates of 3.9–5.2 °C km⁻¹, substantially smaller than the
often-assumed 6.5 °C km⁻¹" (abstract), with "no data set" reaching
6 °C km⁻¹ for daily-mean temperatures (§3.1). The rate swings with the
season and the time of day: "smallest (2.5–3.5 °C km⁻¹) in late-summer
minimum temperatures, and largest (6.5–7.5 °C km⁻¹) in spring maximum
temperatures" (abstract); on the lee side it varies "by about
4 °C km⁻¹" through the year, against about 1 °C km⁻¹ on the windward
side (§3.3), because cold continental air pools in the basins. Their
conclusion: "the expedient assumption of a uniform and constant surface
lapse rate of 6.5 °C km⁻¹ is a poor one" ([46]), and "6.5 °C km⁻¹ is
not representative even of mean surface conditions" in other ranges
([47]). The 6.5 itself is a free-air value: "using free atmosphere lapse
rates for estimating surface conditions implicitly assumes that terrain
and surface processes are unimportant ... which is only occasionally a
good approximation" ([3]).

Forget et al. 2013 sum up the Earth case: "surface temperature lapse
rates ranging between around −3 and −6.5 K/km have been reported (See
Minder et al., 2010, and references therein), while the reference dry
atmospheric lapse rate is −9.8 K/km" (p. 11). On Earth, then, γ is
about 0.3 to 0.66, and 0.40 to 0.53 for Minder's annual windward means
(derived: 3.9 and 5.2 over 9.8).

### Mars, and the transition

Present-day Mars (about 6 mbar): "the atmosphere is too thin to affect
the surface temperature. The local topography has no significant effect
on surface temperature" (Forget et al. 2013, p. 11). Fan et al. 2023
agree ("the idea that 'mountaintops are cold' does not apply to Mars
today", p. 2), and Spiga et al. observe that "values of surface
temperature TS are similar in low plains (Amazonis) and in high plateaus
(Tharsis)". The free air of Mars does cool with height (Leovy 2001,
Table 1: 2.5 K/km over the lowest scale height, against a dry adiabat
of 4.3 K/km; Seiff & Kirk 1977: about 1.6 K/km above the boundary
layer); the ground does not follow it.

Forget et al. 2013 measure the transition in a 3D GCM of a dense CO₂
early Mars (obliquity 25°, circular orbit, surface pressures 0.1 to
7 bar), regressing the annual mean surface temperature on the ground's
altitude below 30° of latitude: "the surface temperature lapse rate
quickly decreases with increasing pressure. The effect is already
significant (−1.5 K/km) for Ps = 0.5 bar, and reaches an asymptotic
value (−2.5 K/km) above about 2 bars. This is half the theoretical dry
atmospheric lapse rate equal to −5.05 K/km in our model" (p. 11). That
is γ = 0.30 at 0.5 bar and γ = 0.50 above 2 bar (derived). Their
Figure 7 plots the other pressures; its points are not tabulated.

Fan et al. 2023 map γ over the surface pressure and the longwave
optical depth τ of dry gray-gas planets: "γ increases with τ and ps ...
When τ ≤ 0.01, we find γ ≈ 0 for all values of ps. When τ > 1, γ is
close to saturation" (p. 4), with γ → 100 % at 5 bar and τ = 5, and
single points such as 37 % at τ = 0.1, 1 bar, 15 % at 0.1 bar and 7 %
at τ = 0.01 (p. 4). "The greenhouse effect dominates and is more
robust" than the pressure (p. 4). These are GCM grid points, not a
law; no closed form was found in either pass.

### The law (user's choice of 2026-11-29)

    Γ_s = γ(p_s) · g / c_p

with `g / c_p` the dry adiabat of the planet's own air at the datum
(`Definition:`; the science crate already has it, private, in
`radiation::column::lapse`) and γ interpolated on Forget et al. 2013's
values, linearly in `log p_s`:

| `p_s` | γ | From |
| --- | --- | --- |
| ≤ 0.01 bar | 0 | Present-day Mars, "no significant effect" (Forget 2013; Fan 2023) |
| 0.5 bar | 0.30 | Forget 2013, −1.5 over −5.05 K/km |
| ≥ 2 bar | 0.50 | Forget 2013, −2.5 over −5.05 K/km |

The two end points and the 0.5 bar point are sourced; the lower bound of
0.01 bar (where γ leaves 0) and the interpolation between the points
are a `Calibration:` (Fig. 7's points are not tabulated; Fan et al.'s
7 % at τ = 0.01 and 1 bar, and γ ≈ 0 for τ ≤ 0.01, support a near-zero
γ for thin air).

**The Earth check**, not fitted on: at 1 bar the interpolation gives
γ = 0.40 (derived, halfway between 0.5 and 2 bar in `log p`), so
`Γ_s` = 0.40 × 9.77 = 3.9 K/km with `c_p` = 1004 J kg⁻¹ K⁻¹, at the
lower end of Minder et al.'s annual windward means (3.9–5.2) and inside
the −3 to −6.5 K/km Forget et al. quote for Earth. With the `c_p` the
map will use, the reference Earth's air (study 37's gases, argon
included, through `Weights::partial_pressures`): about 1004.7, so
`g / c_p` = 9.76 K/km and `Γ_s` = 3.90 K/km (derived, mapgen1), the
lower edge of the same range. (`balance::EARTH_DRY_AIR`, 1011, has no
argon: a test air, not the reference planet's.)

**Why not the moist adiabat.** The design asked whether moist or dry.
The pseudo-adiabat of saturated air falls more slowly than the dry one
because condensation "releases latent heat. This latent heat offsets
some of the adiabatic cooling" (Cassano, ATOC 3050 notes, ch. 4,
p. 12); it "typically has values of 4 to 7 K km⁻¹" (p. 13), and
"from about 3 to 9 °C km⁻¹ for mid-latitude surface conditions" (Minder
et al. 2010, [3]). It is the free air's rate where it is saturated. It
is not the ground's: Forget et al. 2013 find the same half of the dry
adiabat on a dry CO₂ planet as on Earth, so the halving on Earth is not
only the water's (they note that "on the Earth water condensation can
decrease the lapse rate by a factor of two", p. 11; both effects give
about the same number on Earth). A moist-adiabat law would also need a
coupling to the ground (Fan et al.'s γ in τ, which only GCM points
give) and would tie the ground's rate to the surface temperature, a
dependence no source read gives for the ground.

## 2. The coast damps the land's seasons

What is known. The seasonal cycle "is much stronger over land and sea
ice" (Dwyer et al. 2012, p. 5). Stine, Huybers & Fung 2009 measure it
per unit of insolation: "Ocean points have a mean gain of
28 °C (kW m⁻²)⁻¹ ...; in comparison, the more rapidly adjusting land
has a mean gain of 74 °C (kW m⁻²)⁻¹" (p. 3), with mean lags of 56 and
29 days. Over land, "75% of the variance in this index is explained by
the distance between a grid point and the coast to its west" (p. 3;
supplement R = 0.88), the response saturating over thousands of
kilometres (Fig. 2, Fig. S2); "the relationship ... holds best in
Eurasia". Dwyer et al. 2012 give the mechanism: "temperature over land
responds more quickly than over ocean, and this effect is propagated
downwind" (p. 5). No e-folding distance in kilometres was found in
either pass (Stine, McKinnon et al. 2013, Dwyer, Stonevicius et al.
2018, Mikolaskova 2009, web searches for "e-folding" and "per 100 km").
The continentality indices (Conrad, Gorczynski, Kerner; Stonevicius et
al. 2018 eq. 1, Mikolaskova 2009 p. 2) classify stations by their
annual range; they give no distance.

### The fit (user's choice of 2026-11-29)

Since no distance is published, it is fitted on station normals, a
`Calibration:` against measured data. Twenty low stations (below 500 m)
from the Atlantic to Lake Baikal, 48 to 57 °N, all from one data set and
one period: NOAA NCEI, *WMO Climatological Standard Normals 1991–2020*
(accession 0253808, v3.3, file `wmo_normals_9120_TAVG.csv`, monthly mean
temperature). Chelyabinsk and Novosibirsk are not in it (Kurgan stands
in for the first). The distance to the sea is the great-circle distance
to the nearest coast of any sea (Natural Earth 10 m land polygons; the
Caspian and the Aral counted as lakes), the one `stats::distance_to`
gives the map; the distance to the Atlantic coast along the parallel is
fitted too, for comparison.

| Station | WMO | Lat. | Lon. | Elev. (m) | Range (°C) | Sea (km) | West (km) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Valentia Observatory | 03953 | 51.9 | −10.2 | 24 | 8.0 | 2 | 2 |
| Brest-Guipavas | 07110 | 48.5 | −4.4 | 94 | 10.0 | 5 | 53 |
| Rennes-St Jacques | 07130 | 48.1 | −1.7 | 36 | 13.1 | 53 | 221 |
| Paris-Montsouris | 07156 | 48.8 | 2.3 | 75 | 15.5 | 152 | 430 |
| Strasbourg-Entzheim | 07190 | 48.5 | 7.6 | 150 | 18.1 | 385 | 911 |
| Wuerzburg | 10655 | 49.8 | 10.0 | 268 | 18.5 | 411 | 688 |
| Praha-Ruzyne | 11518 | 50.1 | 14.3 | 364 | 19.6 | 390 | 1423 |
| Krakow-Balice | 12566 | 50.0 | 19.5 | 237 | 20.9 | 479 | 1796 |
| Warszawa-Okecie | 12375 | 52.1 | 20.6 | 106 | 21.2 | 266 | 2083 |
| Minsk | 26850 | 53.9 | 27.6 | 156 | 22.8 | 414 | 2468 |
| Kyiv | 33345 | 50.4 | 30.5 | 167 | 24.5 | 359 | 2530 |
| Kursk | 34009 | 51.8 | 36.2 | 246 | 26.2 | 530 | 3189 |
| Samara | 28900 | 53.2 | 50.2 | 136 | 31.4 | 1023 | 3987 |
| Orenburg | 35121 | 51.7 | 55.1 | 117 | 34.3 | 1242 | 4488 |
| Ufa-Dioma | 28722 | 54.7 | 55.8 | 104 | 32.0 | 1383 | 4148 |
| Kurgan | 28661 | 55.5 | 65.4 | 71 | 35.2 | 1237 | 4483 |
| Omsk | 28698 | 55.0 | 73.4 | 121 | 36.3 | 1249 | 5214 |
| Tomsk | 29430 | 56.5 | 84.9 | 141 | 36.3 | 1267 | 5640 |
| Krasnoyarsk | 29570 | 56.0 | 92.8 | 277 | 34.7 | 1464 | 6151 |
| Irkutsk | 30710 | 52.3 | 104.3 | 467 | 36.6 | 1788 | 7798 |

The range is the warmest month's mean less the coldest's. The fit uses
Stine et al.'s gain instead, so that the stations' latitudes do not
matter: the amplitude of the first annual harmonic of the twelve monthly
means (corrected for the monthly averaging by sinc(π/12)), over the
amplitude of the first annual harmonic of the daily-mean top-of-air
insolation at the station's latitude (obliquity 23.44°, circular orbit,
1361 W m⁻²). The model is the damping the map will apply,

    G(d) = G_sea + (G_land − G_sea) · (1 − exp(−d / L)),

fitted by least squares, `L` on a 10 km grid and the two gains linear
in it (script `coastfit.py`, session scratchpad, not committed):

| Distance | `L` (km) | `G_sea` | `G_land` | R² | r.m.s. |
| --- | --- | --- | --- | --- | --- |
| Nearest sea (the map's) | 680 (560–850) | 24.5 | 89.2 | 0.94 | 4.9 |
| Atlantic, along the parallel | 3300 (2650–4250) | 26.2 | 93.0 | 0.94 | 4.8 |

Gains in °C (kW m⁻²)⁻¹; the range of `L` is where the residual sum of
squares stays within a factor `1 + 1/(n − 3)` of its minimum (about one
standard error). `L` is stable to dropping Paris (urban), Tomsk (56.5 °N)
and Irkutsk (467 m, Baikal): 680 km (540–900); and to keeping the
stations up to 55 °N: 690 km (560–910).

**Checks it was not fitted on.** The fitted sea gain, 24.5, is Stine et
al.'s mean over ocean points, 28 (sd 15), within its spread; fixing
`G_sea` at 28 gives `L` = 800 km. The fitted inland gain, 89, is above
Stine et al.'s mean over all land points, 74, as it should be: their
mean counts the coasts. The legacy reach of 400 km (`CONTINENTALITY_KM`, `legacy-final`
crates/mapgen/src/climate.rs:210) is
below the fitted range.

**The map's law.** The map uses the nearest-sea distance, so
`L = 680 km`. Both distances fit equally well on this transect, but the
Atlantic one is not the map's: it needs a wind direction, which W3a does
not have.

**Keeping #796's land mean.** #796's land column is the band's mean over
all its land, coasts included, as Stine et al.'s 74 is. If the map
damped the column's swing toward the sea's near the coast, the band's
land would swing less than #796 says. So the map spreads the column's
land swing over the band's land by the weight `w(d) = 1 − exp(−d / L)`
normalised by its mean over that band's land cells:
`T(d) = T_sea + (T_land − T_sea) · w(d) / ⟨w⟩` per season step, so that
the band's land mean is #796's. On this transect, `⟨w⟩` would be
(74 − 24.5)/(89.2 − 24.5) = 0.77 (derived, with Stine et al.'s land mean).

**Where the land and sea swings come from.** They are #796's: its two
columns (land and sea, coupled by ν, study 42 §7) give each band a land
and a sea seasonal cycle. The map adds no ratio of its own. Stine et
al.'s gain ratio, 74/28 = 2.6 (derived), is a check on #796's two
columns at the northern mid-latitudes, not a number the map uses.

## 3. The check of the map's mean

The design's tier-2 assertion: the map's annual mean temperature,
brought back to the datum by `Γ_s`, matches the timeline's global mean.
It checks the code, not the physics: with the same co-albedo over land
and sea and a linear model, the two columns of #796 have the same
annual mean in each band, so neither the mask nor the coastal damping
(which damps a swing, not a mean) moves the annual mean. What can move
it is numerical:

1. **The interpolation between bands.** Linear interpolation of a
   profile `T(x)` between bands `h` apart errs by at most
   `h² max|T''| / 8` (the standard bound of linear interpolation,
   `Definition:`).
2. **The grid's quadrature.** The map's mean is an area-weighted sum
   over cells; the timeline's is the profile's exact mean. Their
   difference is the quadrature error of the grid on the profile, which
   the test computes on the profile itself.

So the tolerance is derived, not calibrated (user's choice of
2026-11-29): the test computes both terms for the profile it checks and
asserts within their sum. Hijmans et al. 2005's "<0.3 °C in most areas"
(§3.3) is the cross-validation error of interpolating station data, a
different quantity; it is not used.

## 4. Decisions for #797, calibrations and departures

**Decided:**

1. `Γ_s = γ(p_s) · g / c_p`, γ from the table of section 1, `p_s` and
   `c_p` the datum's (read from the timeline; its temperature, the
   planet's global mean surface temperature, is study 45, § 4).
2. The cell's annual and seasonal temperature falls by `Γ_s` times its
   height above the datum; under the sea the mask gives the sea's value
   at the sea's surface, not cooled with the sea floor's depth.
3. The land and sea seasonal cycles are #796's two columns.
4. The coastal damping: `w(d) = 1 − exp(−d / L)`, `L = 680 km`, `d`
   the distance to the nearest sea cell (`stats::distance_to`), the
   land swing normalised by the band's mean `w` over land (section 2).
5. The tier-2 tolerance is the derived bound of section 3.

**Calibrations:**

- γ's lower pressure bound (0.01 bar) and its interpolation in `log p`
  between Forget et al. 2013's points (section 1).
- The coastal e-folding distance, 680 km (560–850), fitted on twenty
  stations of the NCEI 1991–2020 normals (section 2).

**Departures** (the reader's page lists them):

- γ depends on the pressure only. Fan et al. 2023 find the greenhouse
  (τ) the stronger control, with γ near 1 for thick, opaque air; Titan's
  lowest 2 km follow the dry adiabat (Griffith et al. 2008, through
  Horst 2017). The map caps γ at Forget et al.'s 0.50, so Venus and
  Titan get mountaintops warmer than they should.
- One `Γ_s` for the whole year and every place: no seasonal or diurnal
  cycle of the rate, no cold-air pooling, no windward and lee contrast
  (Minder et al. 2010 §3.3).
- Venus's real-gas adiabat: at about 90 bar `g / c_p` of an ideal gas is
  not exact (Dutt & Limaye 2018, citing Staley 1970).
- The coast acts in every direction: no prevailing wind, so a west
  coast and an east coast damp alike (Stine et al. 2009 find the
  westward distance the control). One transect, in Eurasia, where
  Stine et al. say the relation "holds best".
- The normalisation by `⟨w⟩` assumes the band's land cells sample the
  distances; a band with one small island has `⟨w⟩` near 0 and the
  column's swing as is.

**Relied on from #796:** equal land and sea annual means in each band
(one co-albedo per band, no per-column non-linear term, equal-time
steps); mapgen1 confirmed it holds by construction and proposed a
tier-2 assertion on #796's side (comment on #796); #819 added it
(`land_and_sea_annual_means_are_equal`, `crates/regression/tests/planets.rs`).

**Left to the plan of #797:** making the dry adiabat public in
`science` (one code path with `radiation::column`); the interpolation
between bands; the names and codes of the fields.

## 5. Checked against what #819 publishes (2026-11-30)

#796 merged as #819 (`ec5d3346`, engine 6). Against its timeline
(`crates/timeline/src/planet.rs`, `Surface.zonal`):

- *As assumed.* `SeasonalProfile` holds a land row and a sea row for 36
  bands equal in `x = sin φ` and 12 equal-time steps from the northern
  spring equinox; the published ice is the one the albedo used; the
  equal annual means are tested in tier 2 (above).
- *The profile holds band means.* Each value is "the band's mean over
  `x` and the step's mean over time", not a value at the band's centre.
  A scheme that places the means at the centres adds the gap between a
  band's mean and its centre value, at most `h² max|T''| / 24` (derived:
  the mean of a quadratic over an interval of width `h` exceeds its
  centre value by `h² T'' / 24`). The tolerance of section 3 adds that
  term; it stays derived.
- *`c_p` is not published.* The timeline publishes the surface pressure
  and each gas as a weight, `m_i g / (4 π R²)` in bar, not a partial
  pressure (`Atmosphere`, issue #749); `world` converts the whole air
  (`science::radiation::gases::Weights::partial_pressures`) and takes
  its dry `c_p` from that (decision 1 reads "from the timeline" in that
  sense). A body without air still publishes an `Atmosphere`, with
  `p_s` = 0 (`system::planet::chain`): the map sets γ = 0 for any
  `p_s` ≤ 0.01 bar before taking `log p_s`. A test of #797 should use a
  CO₂-rich air mixed with N₂: on Earth, reading the weights as partial
  pressures moves `c_p` by only 0.5 % (1004.7 against 999.3, mapgen1).
- *The tolerance's variable.* `h = 1/18` in `x = sin φ` and
  `T'' = d²T/dx²`; `max|T''|` is estimated by second differences of the
  band means over `h²`, an estimate near a kink (the ice edge, the
  sea-ice step), not a bound. The `h²/8` bound is the error theorem of
  polynomial interpolation (Burden, Faires & Burden 2016, § 3.1), not a
  definition. Interpolating in φ makes the bands unequal (about 3.2° at
  the equator, 19.2° for the polar band); poleward of the outermost band
  centres (`|x| > 1 − 1/36`) the scheme extrapolates and the bound does
  not hold: the plan of #797 needs a term or a scheme there.
- *Tidally locked planets.* `Surface.zonal` is `None` for them (#604):
  what the map shows there is left to the plan of #797.
- *`radiation::column::lapse`* gives `dT / d ln p` with the molar `c_p`;
  with the hydrostatic `d ln p / dz = −g M / (R T)` it is `g / c_p` per
  metre, so the one code path holds.

## Sources

1. Fan, S., Jansen, M. F., Mischna, M. A. & Kite, E. S. 2023, "Why are
   mountaintops cold?",
   *Geophys. Res. Lett.* 50, e2023GL106683. Read, full text.
2. Forget, F., Wordsworth, R., Millour, E., Madeleine, J.-B., Kerber,
   L., Leconte, J., Marcq, E. & Haberle, R. M. 2013, "3D modelling of
   the early Martian climate under a denser CO₂ atmosphere:
   Temperatures and CO₂ ice clouds", *Icarus* 222, 81 (arXiv
   1210.4216). Read, in part (surface lapse rate, p. 11, and Fig. 6–7
   captions).
3. Minder, J. R., Mote, P. W. & Lundquist, J. D. 2010, "Surface
   temperature lapse rates over complex terrain: Lessons from the
   Cascade Mountains", *J. Geophys. Res.* 115, D14122. Read, full text
   (author copy).
4. Wordsworth, R. D. 2016, "The climate of early Mars", *Annu. Rev.
   Earth Planet. Sci.* 44 (arXiv 1606.02813). Read, full text
   (section on surface temperature).
5. Spiga, A., Forget, F., Lewis, S. R. & Hinson, D. P. 2010, the
   structure and dynamics of the Martian boundary layer, 19th AMS
   Symposium on Boundary Layers and Turbulence, Keystone, paper 4A.6
   (<https://ams.confex.com/ams/pdfpapers/173485.pdf>). Read, full text
   (short).
6. Leovy, C. 2001, "Weather and climate on Mars", *Nature* 412, 245.
   Read, in part (introduction box, Table 1).
7. Seiff, A. & Kirk, D. B. 1977, "Structure of the atmosphere of Mars
   in summer at mid-latitudes", *J. Geophys. Res.* 82, 4364. Read, in
   part (abstract, Fig. 3, discussion).
8. Cassano, J., ATOC 3050 lecture notes, ch. 4 "Water Vapor",
   University of Colorado Boulder. Read, in part (pp. 11–13).
9. Stine, A. R., Huybers, P. & Fung, I. Y. 2009, "Changes in the phase
   of the annual cycle of surface temperature", *Nature* 457, 435, and
   supplement. Read, full text.
10. Dwyer, J. G., Biasutti, M. & Sobel, A. H. 2012, "Projected changes
    in the seasonal cycle of surface temperature", *J. Climate* 25,
    6359. Read, full text.
11. McKinnon, K. A., Stine, A. R. & Huybers, P. 2013, *J. Climate* 26, 7852
    (the spatial structure of the annual cycle). Read, full text (searched; no distance scale).
12. Stonevicius, E. et al. 2018, *Adv. Meteorol.* 5746191 (continentality
    indices). Read, full text.
13. Mikolášková, K. 2009, "A regression evaluation of thermal
    continentality", *Geografie* 114(4), 350–362,
    doi:10.37040/geografie2009114040350. Read, full text.
14. Hijmans, R. J., Cameron, S. E., Parra, J. L., Jones, P. G. & Jarvis,
    A. 2005, "Very high resolution interpolated climate surfaces for
    global land areas", *Int. J. Climatol.* 25, 1965. Read, full text.
15. Dutt, A. & Limaye, S. 2018, the real-gas adiabatic lapse rate of
    Venus (arXiv 1806.06835). Read, full text.
16. Horst, S. M. 2017, "Titan's atmosphere and climate", arXiv
    1702.08611. Read, full text
    (Griffith et al. 2008 through it).
17. NOAA NCEI, *WMO Climatological Standard Normals 1991–2020*,
    accession 0253808, v3.3, `wmo_normals_9120_TAVG.csv`
    (<https://www.ncei.noaa.gov/products/wmo-climate-normals>). Read,
    the twenty stations of section 2.
18. Natural Earth, 10 m land polygons (`ne_10m_land`), for the
    distances of section 2.
19. Study 42, [a seasonal energy balance profile for the climate
    solver](42-seasonal-energy-balance) (the two columns, §7).
20. Not reached: Rolland 2003 (*J. Climate* 16, 1032), Manabe &
    Wetherald 1967 (*J. Atmos. Sci.* 24, 241), Sagan & Pollack 1968,
    Zurek 1992, Legates & Willmott 1990, Driscoll & Yee Fong 1992.
