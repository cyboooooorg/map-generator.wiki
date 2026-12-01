# Study: the column's upper atmosphere, per-level sunlight and a radiative-convective equilibrium (T11, issue #835)

> Written 2026-11-30 for issue #835, step 1 of track T11 (#757, roadmap
> #427). Study 40 (`40-column-stratosphere`) measured what the column's
> skin hold costs and left a general law to this track: the sunlight
> every absorber takes at each level, and a radiative-convective
> equilibrium (RCE) cheap enough for every planet. This study settles
> the method, measures it with three scratch probes, and puts the
> choices to the user. The reader's account will be a paragraph of
> `docs/science/radiative-transfer.md`, rewritten when the code lands.
>
> The user's decisions are dated in place (2026-11-30): option A for
> the coupling (§ 3), the cold trap's water (§ 5), the tests (§ 6),
> the scope (§ 7). mapgen2 reviewed the first version (wiki 1c744b6);
> its findings were measured by re-running two probes, and the study
> corrected: the cause of § 1's excess, § 3's "bistable" planet, § 5's
> floor, § 6's tier 1.

## Purpose and method

The column (`with_column`, `crates/science/src/radiation/column.rs`)
climbs the adiabats from the ground until the air reaches the skin,
`T_eff 2^-¼`, then holds the skin to the top, with the vapour, CO₂ and
N₂ at their cold trap's mixing ratio. Study 40 found it 7 to 9 K cold at
0.2 to 0.3 bar and 56 K cold at 1 hPa on Earth, with 9.3 ppmv of water
above the trap, and an RCE heated by ozone alone collapsing without
ozone (97 to 174 K on Earth, 45 to 65 K on Titan). Its probe took 2.3 to
3.6 s per column, against 3.5 ms for one `radiate`.

Three questions:

1. Can the code's own shortwave physics give the heating at each level,
   and does it match line-by-line codes?
2. Can an RCE be solved in a fraction of a second?
3. Where does the RCE enter the climate, and what does it cost the
   tests?

Sources were read in two passes, then three probes measured the code:
test modules appended in throwaway worktrees off `main` (30bc1ea1 and
1eae8e90), release builds unless said, nothing committed. Every number
below is a probe's output or read from a cited source; what was not
read is said under Sources.

## 1. Sunlight at each level

Today the shortwave returns column totals only (`Paths::budget` in
`shortwave.rs`: the Bond albedo and the air's absorbed share). Ozone is
one pure absorber on top at 223 K, Titan's haze one calibrated layer on
top (`veils.rs`), methane's near infrared a scalar share
(`methane.rs`), and the shortwave grid stops at 1 % of the surface
pressure (`Profile::SHORTWAVE`).

**The reference.** RFMIP's line-by-line shortwave fluxes (Pincus et al.
2020), as global means over its 100 sites in
`sw-lbl-models.nc` of `RobertPincus/rfmip-benchmark-paper-figures`:
upward and downward fluxes at 61 levels, nine realisations, 18
experiments. The probe checked how the mean is formed: the 51 sunlit
sites' weighted insolation is 335.189 W/m², the file's top downward
flux 335.185 (RFM-DISORT) and 334.647 (LBLRTM-12-8), so the night sites
count as zero. The heating of a layer is `(g / c_p) ΔF_net / Δp`, with
`g` 9.80665 m s⁻² and `c_p` 1004 J kg⁻¹ K⁻¹ for the references and the
probe alike.

**The probe.** Each sunlit site of `rfmip-profiles.tsv` (its ozone from
`rfmip-longwave.tsv`), at its own zenith angle and irradiance (RFMIP's
ESGF input file; the probe's insolation matches the repository's to
0.1 %), through the code's own k-tables, continua, Rayleigh, two-stream
layers (`layer_fast`) and random overlap, with ozone laid in every layer
by its own amount as a fourth overlap axis, from the ground to 0.01 Pa.
Fluxes at every interface come from one pass down and one recursion up
from the ground's albedo. Two variants: "zenith" scales each layer's
depths by `1 / (1.66 μ₀)` for the direct beam (approximate for the
reflected light), "diffuse" is the code's fixed slant of 1.66.

| Layer (hPa) | LBLRTM | RFM-DISORT | Probe, zenith | Probe, diffuse |
| --- | --- | --- | --- | --- |
| 0.956–1.345 | 9.107 | 9.058 | 10.498 | 10.427 |
| 8.84–10.95 | 2.419 | 2.503 | 2.709 | 2.504 |
| 31.96–39.60 | 0.752 | 0.779 | 0.771 | 0.675 |
| 87.7–104.2 | 0.210 | 0.214 | 0.181 | 0.158 |
| 188.6–214.1 | 0.258 | 0.259 | 0.214 | 0.205 |

In K/day. Over the 29 layers above 200 hPa the mean absolute error
against LBLRTM is 0.87 (diffuse) to 1.09 K/day (zenith), the two
line-by-line codes 0.30 apart; the top layer (above 0.2 hPa), where the
two references differ by a factor of 2.7, is no target.

**By absorber** (zenith, K/day): ozone 10.08 at 1 hPa, 2.50 at 10 hPa,
0.092 at 100 hPa; water 0.097, 0.039, 0.028; CO₂ 0.320, 0.168, 0.067.
The three sum to the full run within 0.006 K/day: they barely overlap.
With every absorber off the column absorbs nothing (Rayleigh conserves
energy). CKDMIP's line-by-line bands (Hogan & Matricardi 2020, present
day, μ₀ = 0.5) put 90 % of the heating at 1 hPa in the ultraviolet
bands of ozone, the same split.

**The Sun's share of the excess, measured.** The model's Sun carries
0.0259 of its light between 0.20 and 0.32 µm, TSIS-1 0.0198
(Coddington et al. 2021): +31 % in ozone's Hartley band, the known
departure of `crates/science/data/SPECTRA.md` (the 5772 K model Sun
puts 1.37 % of its light below 300 nm, TSIS-1 1.03 %), until now felt
only in the albedo. With ~90 % of the heating at 1 hPa in ozone's
ultraviolet, +31 % of light alone would give about +28 %, not +15 %:
the review's point, so the probe was run again with the Sun's shares
from `tsis-sun.tsv`, nothing else changed (K/day):

| Layer (hPa) | LBLRTM | Zenith, model Sun | Zenith, TSIS-1 | Diffuse, TSIS-1 |
| --- | --- | --- | --- | --- |
| 0.956–1.345 | 9.107 | 10.498 | 8.219 | 8.127 |
| 1.806–2.348 | 7.215 | 8.449 | 6.721 | 6.630 |
| 4.646–5.757 | 3.673 | 4.328 | 3.600 | 3.376 |
| 8.84–10.95 | 2.419 | 2.709 | 2.377 | 2.165 |
| 20.8–25.8 | 1.227 | 1.290 | 1.203 | 1.061 |
| 87.7–104.2 | 0.210 | 0.181 | 0.178 | 0.154 |

Above 200 hPa, the top layer left out, the mean absolute error against
LBLRTM falls from 0.448 to 0.203 K/day (zenith; RFM-DISORT is 0.066
from LBLRTM). Under TSIS-1 the 1 hPa layer is 9.8 % under LBLRTM, 10
hPa 1.7 % under, 100 hPa 15 % under with either Sun. So the model Sun
makes about half of the excess, and another error of the opposite sign
remains at 1 hPa, not identified: ozone's cross-sections at 233 instead
of 223 K (the only two temperatures of `ozone.tsv`) raise the 1 hPa
heating by 0.07 K/day only, and the line-by-line codes' own solar
spectrum is stated neither in `sw-lbl-models.nc` nor in its
repository. Nothing was fitted.

**Totals.** The probe absorbs 66.3 to 68.5 W/m² in the air against 72.05
(LBLRTM) and 72.23 (RFM-DISORT); `Paths::budget` on the same columns
66.38. The shortfall is in the troposphere (100 to 1000 hPa: 54.6
against 59.6), where the code has no O₂, CH₄ or N₂O shortwave
absorption: issues #653 and #715, not this study's. Above 200 hPa the
probe takes 14.2 to 15.5 W/m², the references 14.4 and 14.9.

**Cost.** Fluxes at every level take 6.8 ms per column against 5.0 ms
for `Paths::through` and `budget` today (+36 %), 65 % of it in the
layers and stacks of the 2563 g-point paths. Laying ozone in every
layer instead of on top moves the absorbed total by 0.11 W/m².

**The beam of a global-mean column.** Cronin (2014) shows that the
insolation-weighted cosine of the zenith angle, 2/3 over a sunlit
hemisphere with the beam set so that its flux times the cosine is
`S₀/4`, is the least biased single angle; the absorption-weighted one
ranges from 0.550 to 0.686 in his Table 1 (0.576 for RRTM's clear U.S.
Standard Atmosphere), and the daytime-weighted 1/2 biases the albedo
high. "To our knowledge, no studies of global-mean climate with
radiative–convective equilibrium models have used an
insolation-weighted cosine zenith angle of 2/3." The probes' heating
takes that beam (§ 3); #852's code lights it by diffuse light instead,
as the albedo (its design's decision 1, 2026-12-01: μ₀ dμ₀ over the
hemisphere is diffuse light, 1/1.66 = 0.60 inside Cronin's
0.550-0.686), which adds 3.6 % above 0.22 bar.

## 2. A cheap radiative-convective equilibrium

**Fluxes in two sweeps.** Study 40's probe summed the flux between
every pair of levels. The second probe sweeps once up and once down per
band and g-point, `F↑(i+1) = F↑(i) t + B̄ (1 − t)` with the Planck
source linear in level, diffusivity 1.66 and the same random overlap of
the gases as `radiate` (each bin's gases expanded as the product of
their 8 g-points). On study 40's CERES column it gives 261.2304 W/m²,
`radiate`'s value on this `main`, within 5e-5; but with every gas
expanded it takes 1543 ms. The cheap form expands at most three "key"
gases per bin (slant depth over 1e-2, largest first), takes weaker ones
(over 1e-6) as a layer-mean overlap and drops the rest: 261.2301 W/m²,
every level's net flux within 0.0003 W/m² of the full expansion, in
**16 ms** per sweep. (Corrected 2026-12-01, #852: unrounded, the code's
port misses `radiate` by 3.41e-4 W/m² at the top and the full
expansion by up to 3.26e-4 per level, so its tests hold 4e-4; on the
cloudy column it is within 2.5e-4.) Two key gases miss by 1.14 W/m²; four are exact in
91 ms. The thresholds were checked on Earth's air only.

**The solve.** Heating in, temperatures out, each level owning half of
each layer around it; convection as Manabe & Wetherald (1967) adjust
it, here `T = max(T_radiative, adiabat)` at fixed surface temperature,
the adiabat the column's own continued without the skin. Schemes tried
on Earth (81 levels, ozone heating as in study 40, 12.94 W/m²):

| Scheme | Iterations | Sweeps | Time | Converged |
| --- | --- | --- | --- | --- |
| Accelerated Λ-iteration (study 40's) | 26 | 27 | 0.56 s | yes |
| The same with Anderson mixing, depth 3 | 12 | 13 | 0.27 s | yes |
| Newton, banded Jacobian (3 or 5 diagonals) | 60 | 241–4168 | 5–75 s | no |
| Newton, full Jacobian | 5 | 356 | 6.2 s | yes |

Above the troposphere the radiative coupling between levels is not
local, so a banded Jacobian is wrong and a full one costs a sweep per
level; the Λ-iteration costs one sweep per step and wins. Newton
schemes are what PICASO (Mukherjee et al. 2023) and AGNI (Nicholls et
al. 2024) use; HELIOS marches in time with a step per layer (Malik et
al. 2017); petitCODE lets at most two layers turn convective per
iteration (Mollière et al. 2015). The two-layer limit never bound here.
None of these papers gives an iteration count to compare with.

The probe's numerical settings (`column_rce.rs`, uncommitted; the code
ports them): each step capped at 15 K, at most 60 iterations, the
tolerance 1e-4 of the outgoing flux, the mixing restarted from the plain
step when the largest gain grows past 1.5 times the last one, a ridge of
1e-10 K² on the mixing's normal equations, `lambda` floored at 1e-9
W/m²/K, a level radiative when over its adiabat by more than 1e-6 K, the
cold point the first local minimum walking up from the tropopause.
Earth, the M-dwarf Earth, the Earth without O₂, Mars and Titan all
converged under them (§ 9's table).

The probe's Earth profile matches study 40's RCE within 0.3 K from 0.29
to 0.001 bar (271.4 K at 1 hPa, 202.5 K at the cold point near 0.1
bar), its outgoing flux 260.645 W/m² (study 40: 260.66). Titan without
haze heating converges in 9 iterations and 19 ms, to study 40's
profile within 0.3 K. A tolerance of 0.002 W/m² is 8e-6 of Earth's
outgoing flux but 1e-3 of Titan's: the third probe scales it as 1e-4
of the outgoing flux (0.025 W/m² on Earth), which moves Earth's levels
by under 0.4 K and halves the sweeps.

## 3. Where it enters the climate: option A

**The user's decision, 2026-11-30: option A.** The climate's balance
converges as today, with the skin column; one RCE pass then sets the
profile above the first radiative level; the balance is solved again
under that profile; the passes repeat until the surface settles. The
root finders never call the RCE. Rejected: the RCE inside every column
call (with 0.16 to 0.56 s per RCE, hundreds of times the climate's
cost), and a semi-grey analytic profile (Robinson & Catling 2012,
2014), whose parameters are fitted per world (study 40, option b). A
slightly longer planet is accepted; test time is the constraint.

The third probe gave the column an RCE profile above the first
radiative level in place of the skin hold, wired the loop at the end of
the system engine's settled climate, and re-solved only the balance
under the settled albedo and emissivity (`under_light`): re-running the
whole climate agrees within 0.01 K and costs 3.7 times as much on Earth,
10 times on Titan. Heating: ozone per level, CO₂ and water near
infrared, through Cronin's beam (cosine 2/3; diffuse light in #852's
code, § 1), the ground reflecting at
the Bond albedo; no haze, methane or dust.

The shared reference planets of `crates/regression` hold one temperate
climate (the seed-7 Earth-like, with no O₂), seven steam runaways near
3000 K, two airless bodies and one more runaway: no Mars, Titan,
ozone Earth or M-dwarf Earth. The probe used the tier-1 fixtures
(Earth, Mars, Titan) and added Earth with 0.21 bar of O₂ and 300 DU,
and the same Earth round a 3300 K star at the same flux (71 DU).

| Planet | Surface (K) | Passes to 0.1 / 0.01 K | First radiative level | Cold point | T at 0.01 / 0.001 p_s | Outgoing (W/m²) |
| --- | --- | --- | --- | --- | --- | --- |
| Earth, 300 DU | 288.000 → 288.000 | 1 / 1 | 0.247 bar, 214.9 K | 0.098 bar, 206.4 K | 222.8 / 270.6 | 267.1 |
| Earth, no O₂ (fixture) | 288.000 → 288.001 | 1 / 1 | 0.138 bar, 196.0 K | 0.0044 bar, 146.1 K | 146.6 / 147.0 | 257.1 |
| Earth, M dwarf, 71 DU | 288.000 → 288.000 | 1 / 1 | 0.247 bar, 211.6 K | 0.0028 bar, 188.4 K | 190.1 / 191.8 | 285.8 |
| Mars | 215.737 → 217.234 | 2 / 2 | 0.0117 bar, 199.0 K | 0.0002 bar, 139.0 K | 139.0 / 144.3 | 110.1 |
| Titan | 92.421 → 96.097 | 6 / 8 | 0.999 bar, 87.4 K | top level, 44.7 K | 53.8 / 46.7 | 1.76 |

The Earths sit on the carbonate thermostat, so their surface does not
move: their CO₂ does. The ozone Earth's rises from 3.39e-4 to 4.47e-4
bar (+32 %, with § 5's water): a warmer stratosphere emits more, and
the thermostat answers with more CO₂. The ozone-free Earth's falls from
1.32e-2 to 2.30e-3 bar and the M-dwarf Earth's from 1.39e-5 to 7.5e-6:
their stratospheres, colder than the skin, emit less. Mars's surface
warms by 1.5 K under a middle atmosphere still about 40 K too cold
(§ 4).

Titan's passes shrink the error by about 0.4 per pass and oscillate.
Relaxing the profile between passes, `T ← T + w (T_RCE − T)`, settles it
to 0.1 / 0.01 K in 3 / 4 passes at `w` = 0.7 (6 / 8 at 1, 4 / 6 at 0.5,
6 / 10 at 0.3), all to 96.098 K.

An unregulated hot Earth (plates off, 52 bar of CO₂) flipped between
440.4 and 239.75 K at every pass. It is not two balances: under the
profile of either state the balance returns the other one at every
repeat, and 239.75 K is the grey body under its skin (201.58 × 2^¼), the
same for every profile, which reads as the balance finding no root and
falling back (not traced to the root finder). Relaxing does not settle
it. The loop therefore stops when the balance fails or the passes
oscillate, and keeps the skin column's climate for that planet (§ 8);
why the balance fails under that profile is left to an issue. The steam
runaways were skipped (a first try moved one from 3345 to 1509 K):
their column is study 41's and issue #781's, not this loop's.

## 4. Checks it was not fitted on

- **Earth, 300 DU, against the U.S. Standard Atmosphere** (AFGL
  `afglus`, Anderson et al. 1986, as in study 40): 206.5, 222.5 and
  270.65 K at 0.1, 0.01 and 0.001 bar against 216.7, 227.9 and 270.6.
  The upper stratosphere is right; the lower one stays 5 to 10 K cold,
  study 40's finding that a single column in radiative equilibrium is
  colder there than the observed mean.
- **M and K dwarfs.** Segura et al. (2005): the M-star planets have
  "cooler, almost isothermal stratospheres"; Rugheimer et al. (2015):
  "near isothermal stratospheres", where "additional heating is
  provided by stratospheric CH₄ and H₂O". The probe's M-dwarf Earth is
  isothermal near 190 K above 0.01 of its surface pressure; neither
  paper tabulates a temperature to compare.
- **No ozone.** The fixture Earth's stratosphere holds near 147 K,
  heated by CO₂ and water alone, where study 40's ozone-only RCE fell
  to 97 K: no collapse. No tabulated ozone-free profile was found
  (Arney et al. 2016 show an Archean haze making an inversion, in a
  figure).
- **Titan against Huygens.** HASI (Fulchignoni et al. 2005): "The
  temperature minimum of 70.43 ± 0.25 K is reached at the tropopause
  (~44 km, 115 hPa)", the stratopause 186 K at 250 km and 0.3 hPa;
  Cassini's radio occultations (Schinder et al. 2011, Table 3) 70.2 K at
  110 hPa, 141 K at 9.4 hPa, 172.8 K at 0.73 hPa. Without haze heating
  the probe is still on its adiabat at 115 hPa (62.6 K) and 43.8 K at
  0.3 hPa. McKay et al. (1989): "the most important factors
  controlling Titan's thermal structure are absorption of sunlight by
  the stratospheric haze and the pressure-induced gas opacity in the
  infrared". The haze is in scope (§ 7).
- **Mars against Viking** (Seiff & Kirk 1977, Table I): 184 and 173 K
  at 0.48 hPa, 157 and 164 K near 0.1 hPa; the probe 142.3 and 139.2,
  about 40 K cold, with no dust (§ 7).

## 5. The cold trap's water

The RCE moves the trap from the skin to the profile's cold point. The
water left above it depends on the humidity read there:

| Convention | Ozone Earth (cold point 206.4 K, 0.098 bar) |
| --- | --- |
| Today's: the first radiative level's water share carried up | 10.1 ppmv |
| The column's humidity law at the cold point (Manabe & Wetherald's eq. 2, `relative_humidity`) | 2.7 ppmv |
| Saturation over ice at the cold point, no humidity factor | 42.9 ppmv |
| Observed, MLS, 18 to 28 km | 4.5 ± 0.3 ppmv (Schoeberl & Dessler 2011) |

(The saturation is the third probe's, on § 3's profile; the second
probe's colder profile of § 2, 202.5 K near 0.1 bar, gives 23.8 to
26.4 ppmv.)

The humidity law, `h* (Q − 0.02) / 0.98`, is zero above 2 % of the
surface pressure, so a cold point higher up (the M-dwarf and ozone-free
Earths) leaves no water at all. Manabe & Wetherald (1967) met the same
case: "the stratosphere is very dry and its mixing ratio is
approximately 3 × 10⁻⁶ gm gm⁻¹ of air. We have therefore assumed that
the minimum value of mixing ratio r_min to be 3 × 10⁻⁶ gm gm⁻¹ of air"
(their eq. 3), about 4.8 ppmv. Saturation alone is right for the real
trap, the tropical cold point (Schoeberl & Dessler 2011: from 194 to
190 K at 100 hPa, ice saturation falls from 6.2 to 3.2 ppmv), but a
global-mean column's cold point (202.5 to 206.4 K) is far warmer than
the tropical one.

**The user's decision, 2026-11-30, as corrected by the review:** the
water above the cold point is

```text
min(saturation over ice at the cold point, max(humidity law at the cold point, r_min))
```

with `r_min` = 3 × 10⁻⁶ g/g, Manabe & Wetherald's floor, converted to
a volume mixing ratio by the air's own molar mass (4.82 ppmv in Earth's
air), the minimum kept above the cold point. The first version floored
the law without the saturation cap (the review): at a 146 K cold point
the ice saturates near 0.005 ppmv, so a bare floor would have put a
thousand times more water than the air can hold. On Earth-like airs the
floor binds (the law gives less), so the rule amounts to 4.8 ppmv
wherever the cold point is warm enough to hold it:

| Planet | Cold point | Saturation there | Rule |
| --- | --- | --- | --- |
| Earth, 300 DU | 0.0982 bar, 206.4 K | 42.90 ppmv | 4.82 ppmv |
| Earth, M dwarf | 0.0028 bar, 188.4 K | 88.85 ppmv | 4.81 ppmv |
| Earth, no O₂ | 0.0044 bar, 146.1 K | under 0.005 ppmv | under 0.005 ppmv |
| Mars | 0.0002 bar, 139.0 K | 0.02 ppmv | 0.02 ppmv at most |
| Titan | 0.0006 bar, 44.7 K | under 0.005 ppmv | none |

The floor is Earth's measurement (Mastenbrook 1963 and Houghton 1963
through Manabe & Wetherald), applied to every air: a departure, bounded
by the saturation, which keeps it from making water a cold trap cannot
hold. Changing the convention moves the ozone Earth's stratosphere by
0.6 K at 0.01 bar and its CO₂ by 5 % (the third probe).

## 6. Cost and tests

| Planet | Release, before → with the loop | Test build, before → with the loop | RCE per pass |
| --- | --- | --- | --- |
| Earth, no O₂ | 4.00 → 4.78 s | 10.16 → 11.65 s | 0.067 s |
| Earth, 300 DU | 4.36 → 4.99 s | 12.28 → 13.66 s | 0.078 s |
| Earth, M dwarf | 6.67 → 7.16 s | 18.40 → 19.49 s | 0.071 s |
| Mars | 0.027 → 0.111 s | 0.051 → 0.178 s | 0.025 s |
| Titan | 0.285 → 1.239 s | 0.674 → 2.528 s | 0.059 s |

The test build is the dev profile, `science` at opt-level 1 (#829).
One RCE there takes 0.049 (Mars) to 0.140 s (Earth with ozone, first
pass), 0.07 to 0.10 s warm.

**Tier 2** (`nextest` profile `tier2`, three test threads): 27.9 and
28.5 s in two runs without the loop, 32.8 and 29.6 s with it, against
its 8 min budget; only its one temperate planet pays. Its pinned values
(`the_reference_planets`) move and are re-pinned in the code's pull
request.

**Tier 1** pays too (the review): the system engine's own tier-1 tests
settle climates (`settled_tests.rs`, `chain_tests.rs`,
`life_tests.rs`), so the loop runs inside them. Measured with the third
probe's loop: 25.9 s of wall time without it, 45.0 s with it (the sum
of test times 77.0 to 134.1 s); 16 tests grow by more than 1 s, the
slowest `class_read_is_classified_without_its_chain` from 0.89 to 9.13
s, under the 10 s cap of #829. That loop ran a fixed five passes on
every settled climate, Venus and the chains' trial climates included,
with no stop when the surface settles: most of the growth is passes
that changed nothing.

**The user's decision, 2026-11-30 (tests, not planets, are the
constraint):** the loop adds at most 5 s to tier 1, measured in the
code's pull request, by: stopping when the surface moves under 0.01 K;
stopping when the passes oscillate or the balance fails, the planet
keeping its skin-column climate; relaxing the profile between passes
(`w` = 0.7, § 3); and running the RCE on the settled climate only,
never on trial climates. No existing test is removed. If the target is
missed, the slowest tests move to tier 2, with the user's agreement.

**Layout.** The RCE and the per-level sunlight live in `science`,
tested in tier 1 on constructed columns; the outer loop lives in the
system engine, so `science`'s balance tests never run it; the stop on
oscillation gets one small tier-1 test on a constructed case. Earth's
moist plateau constant (`EARTH_MOIST_PLATEAU`, #840) is solved in
`science` on the skin column and does not move unless `with_column`'s
own skin path changes.

## 7. Scope and departures

**The user's decision, 2026-11-30:**

- **Titan's haze** is laid out by height in this track, from a sourced
  profile: Doose et al. (2016) and Bézard et al. (2018) give the haze's
  optical-depth scale height, "from large values below 80 km to a value
  of 65 km at 120 km and an asymptotic value of 45 km at very high
  altitudes" (Bézard et al., read; Doose et al. through them). The
  haze enters each layer as its own extinction depth (absorbing and
  scattering, from today's calibrated `HAZE_ALBEDO` and
  `HAZE_ABSORPTION`), not as a fixed share of the absorbed light: the
  two-stream fluxes then put the absorption where the light still
  reaches, about `e^(−τ above) dτ` once the haze is a few optical
  depths thick (the review). Below 80 km the scale height is only
  "large" in Bézard et al.: Doose et al.'s own profile must be read
  before the code (a study item of #750). Its refit on Titan's albedo
  is #656.
- **Methane's near infrared** keeps today's scalar share, spread over
  the layers by methane's mass: a departure until its lines enter
  `shortwave.bin` (#721), before #752. It biases the stratosphere cold:
  most of the mass is low, while the saturated bands of a real methane
  air take their light high up (the review).
- **Mars's dust** is out of T11: the model carries no airborne dust.
  Issue #845, a study first.
- **The model Sun's ultraviolet** (+31 % at 0.20 to 0.32 µm against
  TSIS-1) stays the documented departure of `SPECTRA.md`. It makes about
  half of the heating's error above 200 hPa (§ 1: 0.448 against 0.203
  K/day under TSIS-1); at 1 hPa it turns a 9.8 % deficit into a 15 %
  excess, the deficit's own cause not identified.

**Departures kept.**

- A global-mean single column: the lower stratosphere 5 to 10 K under
  the observed mean, the cold point far warmer than the tropical one
  (hence the floor of § 5).
- Ozone's cross-sections held at 223 K (`ozone.rs`), as today.
  Superseded by #852's design (decision 2, 2026-12-01): eleven
  temperatures, 193 to 293 K, linear between them, held outside; each
  layer of the upper profile at its own temperature.
- The shortwave's slant: the direct beam scaled, the reflected light
  approximate, until a direct-beam source term (§ 8).
- The heating computed on the skin column's temperatures in the probe;
  the code recomputes it on the RCE profile at each pass.

## 8. What the code needs

1. **Sunlight per level** (`shortwave.rs`): ozone per layer as a fourth
   overlap axis (replacing `Air::ozone`, `Ozone::of` and the top layer),
   the fluxes at every interface (a pass down and a recursion up from
   the ground, in place of the two stacks of `Paths::through` and
   `budget`), the shortwave grid to the infrared column's top, the
   haze per layer, a direct-beam term, and an interpolating accessor
   for ozone's cross-sections in temperature.
2. **Infrared fluxes per level** (`column.rs`, beside `radiate`): the
   two-sweep form with three key gases per bin, from the same pieces
   (`Column::level`, `spectrum::fast_level`, `deepen`, `summed_bins`,
   `Depths::above`), with a layer-depth cache (about 3 MB for 80
   layers).
3. **The RCE** (`science`): Λ-iteration with Anderson mixing, a 15 K
   step cap, the convective floor, a tolerance of 1e-4 of the outgoing
   flux; tier-1 tests on constructed columns.
4. **`with_column`** takes the RCE profile above the first radiative
   level in place of the skin hold, with the cold traps on it (§ 5).
5. **The outer loop** (`system`, on the settled climate only): the
   balance re-solved under the settled albedo and emissivity, the
   profile relaxed between passes (`w` = 0.7), passes until the surface
   moves under 0.01 K, a cap, a stop when the passes oscillate or the
   balance fails (the planet keeps its skin-column climate), runaways
   and airless bodies skipped; at most 5 s more on tier 1 (§ 6).
   `system::ENGINE_VERSION` bumps; the pull request pastes `mise run
   test:heavy`.

The order of the track: this study, then the code in two pull requests
(the sunlight per level, then the RCE and the loop), then #750
(Titan against Huygens, with the haze) and #752 (the shortwave's skin
and cold trap, after #721).

## 9. The cloud in the equilibrium (added 2026-12-01, #852)

**Why.** The probes of §§ 2-3 swept the infrared of the RCE under a
clear sky, although the climate's column carries its water clouds
(`Sky::Cloudy`: a grey screen at `CLOUD_TOP_SHARE`, 0.58 of the surface
pressure, weighted by the cover times the emissivity). On the climate's
Earth column at 288 K the clear sweep sent out 264.36 W/m² where
`radiate` sends 237.58: the stratosphere of §§ 3-5 sat over a warmer
emitter than the climate's. The user chose on 2026-12-01 to bring the
cloud into the equilibrium now rather than leave it as a departure.

**The source.** Manabe & Wetherald (1967) put clouds in their RCE:
high, middle and low clouds of amounts 0.228, 0.090 and 0.313 at 10.0,
4.1 and 1.7 to 2.7 km (Table 1, p. 244), "full black" in the infrared,
the cirrus also "half black" (Table 9). "The influence of cloudiness
upon the equilibrium temperature is more pronounced in the troposphere
than in the stratosphere, where the influence decreases with increasing
altitude", and "middle and low clouds have a tendency to lower the
height of the tropopause" (pp. 253-254, Figs. 21-22). Their convective
constraint applies wherever radiation would exceed the critical lapse
rate, and "whenever the lapse rate is subcritical, the condition of
local radiative equilibrium is satisfied" (requirement 4, p. 242): a
layer radiation makes stable stays radiative, in the troposphere too.

**The probe.** The third probe's sweep (§ 3) took the column's cloud
both ways, as a thin grey screen at its top inside its layer: above it,
the upward light is `(1 − w) F↑clear + w F↑cloud`, the cloudy share
starting at the cloud top as a black body at its temperature; below it,
the downward light is `(1 − w) F↓clear + w F↓cloud`, the cloudy share
starting there downward (`w` the cover times the emissivity). Its
outgoing flux on the same column: 237.47 W/m², 0.11 under `radiate`
(which places the screen inside the layer's slant integral). A first
try with the upward half only gave a radiative layer under the cloud
and a cold point at 0.70 bar on the M-dwarf Earth: the energy the
screen absorbs from below was booked as the gas's heating.

**Stable pockets.** With the cloud, the RCE warms the air under the
screen above its adiabat: +0.84 K at 0.78 bar (Earth, 300 DU), +1.34 K
at 0.61 bar (Earth without O₂), +5.41 K at 0.70 bar (the M-dwarf
Earth), isolated layers under a convective troposphere. Taking the
lowest radiative level as the profile's base would hold the whole
troposphere above it at the pass's adiabat during the root search.
**The user's decision, 2026-12-01 (rule C):** the tropopause is the
base of the topmost unbroken radiative region; above it the column takes
the RCE's temperatures; below it, the current adiabat plus the RCE's
excess over its own adiabat (zero where convective), the humidity law
read at that temperature. Manabe & Wetherald's requirement 4 is kept,
and the troposphere still moves with the surface.

**Correction (2026-12-01, #852, the code's port).** The probe's
heating (`shortwave_layers`) left the clouds out of the sunlight;
the code's `upper_shortwave` reflects `cover × CLOUD_ALBEDO` of it at
the cloud tops, as the climate's albedo does. Under the screen that
cuts the heating by 21 to 23 % (1.4 to 1.8 W/m² per layer from 0.65 to
1.03 bar, Earth, 300 DU). The screen's back-radiation still adds 7.6 to
9.7 W/m² of infrared gain to those layers against a clear sky, but
with the shade they stay net losers on the adiabat: at 0.816 bar the
balance is 0.39 W/m² short of a surplus, less than the 1.4 to 1.8 the
shade takes away. **The mean Earth has no pocket** (single
solve from the skin column at 288 K, diffuse light). With the clouds
taken out of the code's sunlight the pocket comes back (+0.75 K at
0.816 bar), and the probe's own heating on the code's column gives
+0.89 K, so the cause is that input alone. The pockets in the table
below are the probe's and are to be measured again with the outer loop
(#852 part 2); rule C stays, for the cases where a pocket remains. The
same solve gives 275.3 K at 1 hPa, 203.5 K at 0.1 bar (13.2 K under the
U.S. Standard Atmosphere), a tropopause at 0.258 bar, 213.1 K, and a
cold point at 0.103 bar, 203.4 K.

Rule C also moves Titan: without haze heating its RCE sits on the
adiabat from 0.36 bar to 0.6 hPa (convective there, a radiative layer
up to 3.0 K over its adiabat from 1.01 to 0.51 bar under it), so its tropopause is at
0.6 hPa and the whole column follows the surface in the root search:
96.807 K instead of § 3's 96.097. Titan's haze (#750) is what gives it
a stratosphere.

**Results** (third probe off 1eae8e90 with the cloud and rule C, the
heating still Cronin's beam of § 3 with no cloud in the sunlight, see
the correction above, `w` = 0.7, the stop of § 6, the
cold trap of § 5):

| Planet | Surface (K) | Passes | Tropopause | Cold point | T at 0.01 / 0.001 p_s | CO₂ (bar), skin column → loop | Largest pocket |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Earth, 300 DU | 288.001 | 5 | 0.247 bar, 212.8 K | 0.098 bar, 202.9 K | 222.7 / 273.4 | 3.39e-4 → 3.86e-4 | 0.84 K |
| Earth, M dwarf, 71 DU | 288.000 | 3 | 0.220 bar, 208.3 K | 0.0062 bar, 184.3 K | 185.2 / 186.4 | 1.39e-5 → 8.25e-6 | 5.41 K |
| Earth, no O₂ | 288.000 | 8 | 0.138 bar, 196.5 K | 0.0044 bar, 146.1 K | 146.5 / 146.8 | 1.32e-2 → 2.33e-3 | 1.34 K |
| Mars | 215.737 → 217.235 | 3 | 0.0117 bar, 199.0 K | 0.0002 bar, 139.0 K | 139.0 / n/a | unchanged | none |
| Titan | 92.421 → 96.807 | 4 | 0.0006 bar, 44.7 K | 0.0001 bar, 42.3 K | 53.8 / 46.7 | none | 3.04 K |

Against the same probe under a clear sky and rule C: the ozone Earth's
tropopause 2.0 K colder, its cold point 3.4 K colder and lower (0.098
against 0.088 bar), 0.6 K colder at 0.01 p_s and 1.7 K warmer at
0.001 p_s; its CO₂ rises by 14 % instead of 33 %. The M-dwarf Earth's
tropopause rises from 0.247 to 0.220 bar and its stratosphere is 4.9 to
5.3 K colder. The Earth without O₂ moves by under 0.2 K. Mars and Titan
carry no water cloud (cover 0) and do not move. The stratosphere moves
less than the tropopause, as Manabe & Wetherald found; their lowered
tropopause is not reproduced on the M-dwarf Earth, whose surface is held
by the thermostat while theirs cooled.

**Against the U.S. Standard Atmosphere** (§ 4): 202.9, 222.7 and
273.4 K at 0.1, 0.01 and 0.001 bar against 216.7, 227.9 and 270.6. The
lower stratosphere is now 13.8 K cold at 0.1 bar, outside § 4's 5 to
10 K: a single global-mean column under a cloud screen at the global
mean cover, colder than the observed mean where the observed tropical
cold point is colder still (§ 5). The code lights the heating by
diffuse light, +3.6 % above 0.22 bar against this probe's beam (#852's
design, decision 1), which these figures do not include.

**Cost.** One RCE took 0.07 to 0.16 s (release), as in § 6; the passes
rose on the Earth without O₂ (6 to 8) and fell on the ozone Earth (9 to
5) under the stop of § 6 (the surface under 0.01 K and the profile
under 0.05 K at 0.01 p_s).

## Sources

1. Anderson, G. P., Clough, S. A., Kneizys, F. X., Chetwynd, J. H. &
   Shettle, E. P. 1986, *AFGL atmospheric constituent profiles
   (0–120 km)*, AFGL-TR-86-0110 (`afglus.dat`, as in study 40).
2. Arney, G. et al. 2016, "The Pale Orange Dot", *Astrobiology*
   (arXiv:1610.04515). Read, in part: the haze's inversion (Fig. 5,
   not tabulated).
3. Bézard, B., Vinatier, S. & Achterberg, R. K. 2018, "Seasonal
   radiative modeling of Titan's stratospheric temperatures at low
   latitudes", *Icarus* 302, 437, doi:10.1016/j.icarus.2017.11.034.
   Read, §§ 2–5 (the haze's scale heights, after Doose et al. 2016).
4. Coddington, O. M. et al. 2021, TSIS-1 HSRS, *Geophys. Res. Lett.*,
   doi:10.1029/2020GL091709 (as `tsis-sun.tsv`, `SPECTRA.md`).
5. Cronin, T. W. 2014, "On the choice of average solar zenith angle",
   *J. Atmos. Sci.* 71, 2994, doi:10.1175/JAS-D-13-0392.1. Read: §§ 1–3,
   Table 1, § 5.
6. Fulchignoni, M. et al. 2005, "In situ measurements of the physical
   characteristics of Titan's environment", *Nature* 438, 785,
   doi:10.1038/nature04314. Read: the temperature profile and Fig. 2.
7. Hogan, R. J. & Matricardi, M. 2020, "Evaluating and improving the
   treatment of gases in radiation schemes: the Correlated K-Distribution
   Model Intercomparison Project (CKDMIP)", *Geosci. Model Dev.* 13,
   6501, doi:10.5194/gmd-13-6501-2020. Read: § 3; its line-by-line
   shortwave fluxes (`ckdmip_evaluation1_sw_fluxes_present.h5`,
   aux.ecmwf.int/ecpds/home/ckdmip) split by band.
8. Jeevanjee, N., Held, I. & Ramaswamy, V. 2022, "Manabe's
   Radiative–Convective Equilibrium", *Bull. Amer. Meteor. Soc.*,
   doi:10.1175/BAMS-D-21-0351.1. Read: introduction, the convective
   constraint.
9. Malik, M. et al. 2017, "HELIOS", *Astron. J.* 153, 56
   (arXiv:1606.05474). Read: §§ 2.2.3–2.2.4.
10. Manabe, S. & Wetherald, R. T. 1967, "Thermal equilibrium of the
    atmosphere with a given distribution of relative humidity", *J.
    Atmos. Sci.* 24, 241. Read: § 2 (eqs. 1–3, Fig. 6), Appendix 1;
    for § 9, Table 1, § 4f, Tables 4 and 9, Figs. 21-22 (the scan GFDL
    hosts, `sm6701.pdf`, read by optical character recognition).
11. McKay, C. P., Pollack, J. B. & Courtin, R. 1989, "The thermal
    structure of Titan's atmosphere", *Icarus* 80, 23,
    doi:10.1016/0019-1035(89)90160-7. Read, in part: results, Table II,
    conclusions.
12. Mollière, P. et al. 2015, petitCODE (arXiv:1509.07523, *A&A*).
    Read: § 2.3, Appendix C.3–C.4.
13. Mukherjee, S. et al. 2023, PICASO 3.0 (arXiv:2208.07836, *ApJ*).
    Read: § 2.2.1.
14. Nicholls, H. et al. 2024, "Convective shutdown in the atmospheres
    of lava worlds", *MNRAS* (arXiv:2412.11987). Read: the solver.
15. Pincus, R. et al. 2020, "Benchmark calculations of radiative
    forcing by greenhouse gases", *J. Geophys. Res. Atmos.* 125,
    e2020JD033483, doi:10.1029/2020JD033483: `sw-lbl-models.nc` of
    `RobertPincus/rfmip-benchmark-paper-figures` (the paper itself not
    read for this study).
16. Robinson, T. D. & Catling, D. C. 2012, *ApJ* 757, 104, and 2014,
    *Nature Geosci.* 7, 12 (arXiv:1312.6859). Read: main text and
    Table 1 (2014).
17. Rugheimer, S. et al. 2015, *ApJ* 809, 57 (arXiv:1506.07202). Read:
    the stratosphere's text.
18. Schinder, P. J. et al. 2011, "The structure of Titan's atmosphere
    from Cassini radio occultations", preprint (NTRS 20110022593), *Icarus*.
    Read: Table 3.
19. Schoeberl, M. R. & Dessler, A. E. 2011, *Atmos. Chem. Phys.* 11,
    8433, doi:10.5194/acp-11-8433-2011. Read: the ice saturation at
    100 hPa, Table 1.
20. Segura, A. et al. 2005, *Astrobiology* 5, 706
    (arXiv:astro-ph/0510224). Read: Table 2, the stratosphere's text.
21. Seiff, A. & Kirk, D. B. 1977, "Structure of the atmosphere of Mars
    in summer at mid-latitudes", *J. Geophys. Res.* 82, 4364. Read:
    Tables I–III as published by NMSU's Planetary Atmospheres node
    (atmos.nmsu.edu, `marstemppres.txt`).
22. Serdyuchenko, A., Gorshelev, V., Weber, M., Chehade, W. & Burrows,
    J. P. 2014, *Atmos. Meas. Tech.* 7, 625,
    doi:10.5194/amt-7-625-2014: ozone's cross-sections at 223 and
    233 K, as `ozone.tsv` then (eleven temperatures, 193 to 293 K,
    since #852) (`serdyuchenkogorshelev5digits.dat`, IUP
    Bremen).
23. Wordsworth, R. & Pierrehumbert, R. T. 2013, *ApJ* 778, 154
    (arXiv:1306.3266). Read: introduction, §§ 2–3.

Not read: Manabe & Strickler 1964 (AMS refused the download); Tomasko
et al. 2008 (*Planet. Space Sci.* 56, 648 and 669; no open copy, only
through Bézard et al. 2018); Doose et al. 2016 (through Bézard et al.);
Toon et al. 1989; Forget et al. 1999 and González-Galindo et al. 2009
(Mars's near-infrared heating); Haqq-Misra et al. 2008; Anderson's
mixing (1965), used in the probe as a numerical method only. Nothing is
quoted from them.
