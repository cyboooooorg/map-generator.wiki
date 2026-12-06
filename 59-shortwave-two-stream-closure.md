# Study: the shortwave's two-stream closure and the light at the top, for issues #989 and #727

> Written 2026-12-06 for issues #989 and #727 (track T11, #757), and
> #988 for its size. Study 57 § 4c found that the shortwave's two-stream
> layers cross diffuse light at the diffusivity 1.66 where CKDMIP's
> reference takes 2, about −0.058 K/day at 9 hPa; issue #727 found that
> the same layers reflect Rayleigh light 17 % too weakly in a thin
> layer, about −0.0028 of Earth's clear-sky albedo. Both are the closure
> of the two-stream layer. This study measures the closures against an
> exact multi-stream column on the shortwave column's own optical depths,
> for the albedo, the light the air absorbs and each layer's heating.
> No repository code was changed; the probes are an uncommitted patch in
> a detached worktree at main `055a47c7` and scratch scripts (appendix).

## Summary

- **Setting the diffusivity to 2 is wrong.** It is the exact slant of
  isotropic light through a thin layer, but once the diffuse light has
  crossed absorbing layers it is no longer isotropic. Over Earth's
  column the factor 2 overshoots: the air absorbs 3.8 % more than the
  exact column, the clear-sky albedo is 0.0034 too high (§ 4), about
  1.7 times the error of 1.66, in the other direction.
- **The closure goes with the light at the top.** Five published
  closures were run under diffuse light and under the hemisphere's four
  beams (§§ 3-5). The exact column gives the same totals under both
  lights (0.14179 and 0.14187); the two-stream layers do not.
- **Under the four beams, PIFM, Eddington and the hemispheric closure
  heat every layer from 1 to 300 hPa within 2.1 % of the exact column**
  (main: up to −4.8 %). Zdunkowski's PIFM is chosen among them: clear-sky
  albedo −0.0010, cloudy −0.0005, the air's absorption −0.5 % and
  −0.2 % (main: −0.0020, 0.0000, −2.3 %, −2.7 %). Eddington's albedo
  lies nearer (−0.0004, +0.0005), but its `γ₂` is −1/4 in a purely
  absorbing layer, which then reflects a negative share, the unphysical
  contribution Heng et al. (2014, § 5.1) point out; the hemispheric
  closure's albedo lies 0.0020 under.
  PIFM is ecRad's closure and CKDMIP's reference's, and the code already
  takes its `γ₃`.
- **On the engine** (a prototype, § 6): Earth's settled equilibrium
  warms by 0.90 K at 1 hPa, 1.19 K at 0.01 bar and 0.66 K at 0.1 bar.
  The gap to RFMIP's global mean at 0.01 bar falls from −2.06 to
  −0.87 K; 1 hPa (+1.58 K) and 0.1 bar (+0.40 K) stay in their windows.
  Earth's Bond albedo falls from 0.2929 to 0.2923: `CLOUD_ALBEDO` is
  refitted. The upper air census takes 17 % longer.
- **The light past 5 µm (#988)** biases the Bond albedo up by about
  0.0013 to 0.0015 under the Sun and 0.006 to 0.011 under M dwarfs
  (§ 7). It is left to its own study and pull request.
- **Decided** (the user, 2026-12-06): one pull request for #989 and
  #727, PIFM under the four beams for the albedo and the heating; #988
  deferred.

## 1. The question

The shortwave's layers (`shortwave::layer`, `beam_layer`) are the
two-stream solution of Meador & Weaver (1980), with the hemispheric
coefficients of Toon et al. (1989) at the longwave's diffusivity `D` =
1.66 in place of their 2: `γ₁ = D (1 − ω/2)`, `γ₂ = D ω/2`, `γ₃ = 1/2`.
One number sets two things in a thin layer:

- **absorption** of diffuse light, `1.66 τ`, where isotropic light
  takes `2 τ` (study 56 § 1, `2 E₃(τ) ≈ 1 − 2τ`): issue #989;
- **Rayleigh reflection** of diffuse light, `0.83 τ`, where the exact
  layer reflects about `τ`: issue #727 (study 34's exact column, the
  page's "The two-stream layer reflects too little").

The albedo and the heating's total are lit by diffuse light at the top
(#851, study 56's option B); the heating's shape by the four
Gauss-Legendre beams of the sunlit hemisphere
(`HEMISPHERE_BEAMS`, #954).

## 2. The exact column

A scalar adding-doubling column (`exact2.py`), its operators acting on
intensities at 16 Gauss-Legendre cosines per hemisphere:

- the azimuthal mean of Rayleigh's phase function,
  `p₀(μ, μ′) = 1 + ½ P₂(μ) P₂(μ′)` (no polarization);
- each homogeneous layer started at a depth of at most 10⁻⁶ by single
  scattering, its direct transmission exact (`e^{−δ/μ}`), then doubled;
- layers added from the ground up, a Lambertian ground, and the clouds'
  pair as a Lambertian layer of reflectance `r` and transmission
  `1 − r`, as the code lays it (`Stack::over`);
- the four beams as extra cosines of weight 10⁻¹⁰, lit at
  `1/(2 w μ)` so that each carries a unit flux: their fluxes are exact
  to the weight's order.

Checks: a pure absorber transmits `2 E₃(τ)` within 3 × 10⁻⁶ from τ =
0.01 to 3; a thin Rayleigh layer (τ = 0.01) reflects 0.973 τ of
diffuse light; 8, 16 and 24 streams give the same albedo within 10⁻⁵ and
the same air within 3 × 10⁻⁵ (on the 7-layer `Profile::SHORTWAVE`
column). The exact column lit by diffuse light and
by the four beams gives the same totals within 0.0001 of the light, as
it should (diffuse light is the beams' mean weighted by `2μ`).

**The paths.** The shortwave column's own layers: a probe records, for
each path of `walk` (each band and each combination of g-points), its
weight, its band's Rayleigh scale and each layer's absorption and
Rayleigh depth. Earth's air at 77 % humidity, 300 DU, the Sun's bands,
a ground of 0.122, on the climate's clear grid (`Profile::CLEAR`, 82
layers to 0 bar, 4711 paths), clear and under Earth's cloud layer
(cover × `CLOUD_ALBEDO` = 0.2202). A Python port of the code's two-stream
layer and adding (`ts_fluxes`) reproduces the Rust fluxes of every beam
to 10⁻⁸; the closures below change only `γ₁` and `γ₂`. The comparison
isolates the closure: the exact and two-stream columns share the
spectrum, the layers and the clouds.

## 3. The closures

For `g` = 0 (Rayleigh), `ω` the single scattering albedo:

| Closure | `γ₁` | `γ₂` | Pure absorber | Thin Rayleigh layer reflects | Source |
| --- | --- | --- | --- | --- | --- |
| Main, `D` = 1.66 | `1.66 (1 − ω/2)` | `0.83 ω` | `e^{−1.66τ}` | `0.83 τ` | Elsasser's factor in Toon's form |
| Hemispheric | `2 − ω` | `ω` | `e^{−2τ}` | `τ` | Toon et al. 1989, Table 1 |
| Quadrature | `√3 (1 − ω/2)` | `(√3/2) ω` | `e^{−√3τ}` | `0.87 τ` | Meador & Weaver 1980, Table 1 |
| Eddington | `(7 − 4ω)/4` | `(4ω − 1)/4` | `1.75 τ`, and `γ₂ < 0` | `0.75 τ` | Meador & Weaver 1980 |
| PIFM | `2 − 1.25 ω` | `0.75 ω` | `e^{−2τ}` | `0.75 τ` | Zdunkowski et al. 1980, via ecRad |

The first four as tabulated by Heng et al. (2014, Table 3, `γa`, `γs`
over `μ̄`), checked there; PIFM from ecRad's
`calc_two_stream_gammas_sw` (`radiation_two_stream.F90`, read
2026-12-06): `γ₁ = 2 − ω (1.25 + 0.75 g)`, `γ₂ = ω (0.75 − 0.75 g)`,
`γ₃ = 1/2 − 0.75 g μ₀`. All keep `γ₁ − γ₂ ∝ 1 − ω`, so a conservative
layer conserves light. The beam's `γ₃` = 1/2 for all (Rayleigh).

## 4. The totals

Shares of the light at the top. Under "diffuse", the closure is lit by
diffuse light (the albedo's set-up on main); under "beams", by the four
beams. The exact column: clear 0.14179 albedo, 0.19547 air; cloudy
0.28292 and 0.18027.

| Closure, light | Clear albedo | Clear air | Cloudy albedo | Cloudy air |
| --- | --- | --- | --- | --- |
| Main, diffuse | −0.0020 | −2.3 % | 0.0000 | −2.7 % |
| Main, beams | −0.0002 | −1.2 % | +0.0009 | −1.4 % |
| Hemispheric, diffuse | +0.0034 | +3.8 % | +0.0016 | +3.7 % |
| Hemispheric, beams | −0.0020 | −0.5 % | −0.0021 | −0.2 % |
| Quadrature, diffuse | −0.0008 | −1.0 % | +0.0003 | −1.3 % |
| Quadrature, beams | −0.0006 | −1.0 % | +0.0003 | −1.1 % |
| Eddington, diffuse | −0.0232 | +8.2 % | −0.0175 | +7.5 % |
| Eddington, beams | −0.0004 | −0.5 % | +0.0005 | −0.3 % |
| PIFM, diffuse | −0.0079 | +3.7 % | −0.0062 | +3.7 % |
| PIFM, beams | −0.0010 | −0.5 % | −0.0005 | −0.2 % |

Reading:

- The diffusivity alone does not decide it: 2 overshoots the air under
  diffuse light as much as 1.66 undershoots it.
- Under diffuse light the quadrature does best; PIFM and Eddington,
  which reflect diffuse Rayleigh light at `0.75 τ` (Eddington's `γ₂`
  negative where the layer mostly absorbs), fall far under it, and the
  hemispheric closure absorbs too much.
- Under the beams every closure lies within 0.0021 of the exact albedo;
  the beams' direct part is exact and the closure only carries the
  scattered light.
- Issue #727's bias (main under diffuse light, −0.0020 here, −0.0028 in
  study 34's set-up) is mostly the light at the top: main's own layers
  lit by the beams give −0.0002. (Study 34's single beam at
  `μ₀` = 2/3 fell 0.0075 under: the hemisphere's four beams are not one
  beam.)

## 5. The layers

Each layer's absorption against the exact column's under the beams,
per cent, at the layers nearest 1, 9.5, 47, 95 and 300 hPa. "B" is
main's rule (the beams' shape scaled to the diffuse light's total,
study 56); "C" the beams alone.

| Closure, rule | Clear sky | Cloudy |
| --- | --- | --- |
| Main, B | −1.4, −3.1, −4.8, −4.6, −1.8 | −1.6, −3.6, −5.3, −5.2, −2.2 |
| Main, C | −0.2, −1.9, −3.6, −3.5, −0.7 | −0.3, −2.2, −4.0, −3.9, −0.8 |
| Hemispheric, B | +4.2, +3.6, +2.6, +2.4, +3.9 | +3.8, +3.7, +2.8, +2.5, +3.7 |
| Hemispheric, C | −0.1, −0.7, −1.6, −1.8, −0.4 | −0.1, −0.2, −1.1, −1.3, −0.1 |
| Quadrature, B | −0.2, −1.6, −3.1, −3.1, −0.6 | −0.4, −2.0, −3.6, −3.5, −0.8 |
| Quadrature, C | −0.2, −1.7, −3.2, −3.1, −0.6 | −0.2, −1.8, −3.4, −3.3, −0.7 |
| Eddington, B | +8.7, +8.2, +6.9, +6.5, +8.4 | +7.8, +7.9, +6.6, +6.1, +7.7 |
| Eddington, C | −0.1, −0.5, −1.8, −2.1, −0.4 | 0.0, 0.0, −1.2, −1.6, −0.1 |
| PIFM, B | +4.2, +3.6, +2.6, +2.3, +3.9 | +3.8, +3.7, +2.8, +2.4, +3.7 |
| PIFM, C | −0.1, −0.6, −1.6, −1.9, −0.4 | −0.1, −0.1, −1.0, −1.4, −0.2 |

By band (clear sky, each band's beams scaled to that band's own
diffuse total under B, against the exact column), main under B: the
Chappuis band (440-625 nm) heats 14.2 to 18.1 % under it, 345-440 nm
19 to 23 % under it, 625-780 nm 5 to 7 %, the ultraviolet under 345 nm
within 0.4 % down to 9.5 hPa and 4 to 16 % under it from 47 to 300 hPa,
the near infrared within 2 %. The thin visible bands carry the
diffuse light's error, as study 57 § 4c found. PIFM under C: Chappuis
−1.1 to −4.9 %, 625-780 nm −0.4 to −1.4 %, 345-440 nm −4.7 to −9.5 %
(a band that heats little), the ultraviolet −0.1 % at 1 and 9.5 hPa,
−1.6 % at 47 hPa and −10 % at 300 hPa (a layer the ultraviolet barely
reaches), the near infrared within 0.6 %.

**Against study 57.** CKDMIP's reference is itself a two-stream PIFM
column under exact beams (Hogan & Matricardi 2020, § 3.5), and study
57's column was lit by 24 beams (rule C). At 9.5 hPa main under C lies
1.9 % under the exact column and PIFM under C 0.6 %: against a PIFM
reference main's closure should lie about 1.3 % under, and study 57
§ 4c measured 1.2 % (the factor set to 2). The two studies agree. On
the engine, where main lights the layers by rule B, the closure and the
diffuse total together put 9.5 hPa 3.1 % under the exact column; most
of study 57's other absorbers are in since #955, the light past 5 µm
(§ 7) is not.

## 6. On the engine: a prototype

An uncommitted patch: PIFM in `layer`, `layer_fast` and `direct`
(`k² = (1 − ω)(4 − ω)`, from the absorption); the albedo's paths walked
under each of the four beams, weighted, and the budget lit by them
(`Stack::on`); the heating taken from the beams directly, unscaled, its
total and the haze's slab theirs.

**Earth's equilibrium** (`rce_tests`, the settled loop; passes 4, 2, 0
on both):

| Level | Main | Prototype | RFMIP global mean |
| --- | --- | --- | --- |
| 1 hPa | 262.86 K | 263.76 K | 262.18 K |
| 3 hPa | 248.74 K | 249.83 K | |
| 0.01 bar | 226.43 K | 227.62 K | 228.49 K |
| 0.03 bar | 213.80 K | 214.89 K | |
| 0.1 bar | 205.33 K | 205.99 K | 205.59 K |
| 0.2 bar | 208.25 K | 208.60 K | |

The stratopause (5 K window) and 0.1 bar (3.5 K window) hold; 0.01 bar
comes to 0.87 K under RFMIP. Before `CLOUD_ALBEDO`'s refit.

**Earth's budget**: Bond albedo 0.29292 → 0.2923 (Stephens et al.
2015's 0.293 is `CLOUD_ALBEDO`'s target; 0.2929 and 0.2923 as
`earth_keeps_its_bond_albedo` prints them); clear sky 260.700 →
261.074 W/m², the clouds' effect 25.720 W/m² unchanged.

**The upper air census** (`the_upper_air_census`, the carbon cycle
holding 288 K), before the refit:

| Air | CO₂ held, main | Prototype | Albedo, main | Prototype |
| --- | --- | --- | --- | --- |
| Earth, no O₂ | 1.4588e-3 bar | 1.5488e-3 | 0.3094 | 0.3105 |
| Earth, 0.21 bar O₂ | 4.2203e-4 bar | 4.3028e-4 | 0.2932 | 0.2925 |
| Earth, 0.21 bar O₂, 3300 K host | 8.401e-6 bar | 7.247e-6 | 0.2453 | 0.2435 |
| Mars | | | 0.2484 | 0.2491 |
| Titan | | | 0.2721 | 0.2719 |

Every case settles (Earth without O₂ in five passes, four on main);
Titan's profile moves by 0.1 K; #850's 52 bar Earth still fails at its
first pass, as its test asks.

**Cost**: the census in release, 26.4 s on main, 30.8 s on the
prototype (+17 %), one run each after a warm-up. The albedo's paths are
walked four times; the depths of a path do not depend on the beam, so
the pull request can compute them once.

**Tests the prototype fails**, as expected: the layer's limits (1.66's
`e^{−Dτ}` and `(D/2)τ`), the diffuse light's budget closure and the
albedo's diffuse set-up, and the beam's budget closure, an artefact of
the probe, whose paths hold the four beams (`shortwave_tests.rs`);
Earth's pinned
co-albedos (`earth_co_albedos`), and one reference planet of tier 2
(MGS 20230 b: 128 ice cells against 134).

## 7. The light past 5 µm (#988)

The star's shares are normalised over 0.2-5 µm (`stellar-spectra.tsv`):
the light past 5 µm is spread over the bands and reflected as they are
(about 0.29 on Earth), where the air and the ground absorb it (the
longwave column takes the ground and the clouds as black there). Its
share, from Planck's law at the effective temperature (a definition;
CKDMIP's Sun gives 0.457 % against Planck's 0.52 % at 5772 K). The
albedo effect, `ΔA ≈ −f A`, takes the light as absorbed whole, with
`A` = 0.29 (Earth under the Sun) to 4000 K and 0.245 (Earth under the
census's 3300 K host) below:

| Host | Past 5 µm | Bond albedo if it is absorbed, about |
| --- | --- | --- |
| 5772 K | 0.52 % (CKDMIP 0.457 %) | −0.0015 (−0.0013) |
| 4000 K | 1.4 % | −0.004 |
| 3300 K | 2.4 % | −0.006 |
| 2600 K | 4.5 % | −0.011 |
| 2300 K | 6.1 % | |

In Earth's stratosphere it heats 0.025 K/day at 9 hPa (study 57 § 4).
Two designs were weighed: a share with no reflection, split by the
longwave column's transmissions (A), or the star's spectrum extended
past 5 µm (PHOENIX HiRes stops at 5.5 µm) as a downward flux at the top
of the longwave column, band by band (B). B is the physics; it needs
other stellar models and the longwave solver, and is #988's own study.

## 8. Decisions

The user's decisions (2026-12-06):

- one pull request for #989 and #727;
- the shortwave's layers take PIFM (`γ₁`, `γ₂` and `γ₃` from ecRad);
  the albedo and the heating are lit by the four beams of
  `HEMISPHERE_BEAMS`, the diffuse light and option B of study 56
  retired; the longwave keeps 1.66 (`column::beyond`'s scattering part
  keeps its own `D`);
- `CLOUD_ALBEDO` refitted by its bisection on Earth's Bond albedo 0.293
  (0.323 to 0.325, which gives 0.29318), and the boil tests'
  `BOILING_MASS` re-checked (#727's comments; its five boil tests pass);
  `SNOWBALL_WARM_BAR` left to #998 (amended by the user on 2026-12-06:
  the pair barely moves, `d` 0.107319 to 0.107233 bar, and its drift
  from its doc comment's 0.1116 bar is main's);
- #988 deferred, with § 7's numbers;
- a diffusivity that depends on depth (#989's third option) not
  pursued, nor looked for in the literature: § 4 shows that the error
  lies in the closure and the light at the top together, which a factor
  alone does not mend.

## Calibrations

None new. The pull request refits `CLOUD_ALBEDO` by its documented
method (0.325); `SNOWBALL_WARM_BAR` is left to #998.

## Searched and not found

- **A published exact column on these optical depths.** None: the
  exact column is the study's own (§ 2), checked against `2 E₃` and its
  own convergence. Study 34's adding-doubling was not kept.
- **Zdunkowski et al. (1980) itself.** Not opened; PIFM is read from
  ecRad's code, which cites it.

## Sources

- Meador, W. E. & Weaver, W. R. (1980). Two-stream approximations to
  radiative transfer in planetary atmospheres: a unified description of
  existing methods and a new improvement. *J. Atmos. Sci.* 37, 630-643.
  doi:10.1175/1520-0469(1980)037<0630:TSATRT>2.0.CO;2
- Toon, O. B., McKay, C. P., Ackerman, T. P. & Santhanam, K. (1989).
  Rapid calculation of radiative heating rates and photodissociation
  rates in inhomogeneous multiple scattering atmospheres. *JGR* 94,
  16287-16301. doi:10.1029/JD094iD13p16287
- Zdunkowski, W. G., Welch, R. M. & Korb, G. (1980). An investigation of
  the structure of typical two-stream methods for the calculation of
  solar fluxes and heating rates in clouds. *Contrib. Atmos. Phys.* 53,
  147-166. Read through ecRad.
- Heng, K., Mendonça, J. M. & Lee, J.-M. (2014). Analytical models of
  exoplanetary atmospheres. II. Radiative transfer via the two-stream
  approximation. *ApJS* 215, 4. arXiv:1405.0026, Table 3.
- Hogan, R. J. & Bozzo, A. (2018). A flexible and efficient radiation
  scheme for the ECMWF model. *JAMES* 10, 1990-2008.
  doi:10.1029/2018MS001364. Code: [ecRad](https://github.com/ecmwf-ifs/ecrad),
  `radiation/radiation_two_stream.F90`, `calc_two_stream_gammas_sw`,
  read 2026-12-06.
- Hogan, R. J. & Matricardi, M. (2020). Evaluating and improving the
  treatment of gases in radiation schemes: the Correlated K-Distribution
  Model Intercomparison Project (CKDMIP). *GMD* 13, 6501-6521.
  doi:10.5194/gmd-13-6501-2020
- Stephens, G. L. et al. (2015). The albedo of Earth. *Rev. Geophys.*
  53, 141-163. doi:10.1002/2014RG000449
- Wiki studies 34 (#727), 56 (#954) and 57 (#955).

## Appendix: the probes

An uncommitted patch on main `055a47c7`, in
`crates/science/src/radiation/`:

- `shortwave.rs`: a thread-local `RECORD` that `walk`'s `emit` fills
  with each path's weight, Rayleigh scale, layer count, cloud index and
  each layer's absorption and Rayleigh depth; for § 6, PIFM in `layer`,
  `layer_fast` and `direct`, and the paths walked under the four beams
  when `PROBE_C` is set.
- `albedo.rs`: under `PROBE_C`, `upper_shortwave_lit` takes the beams'
  layers, total and haze unscaled.
- `shortwave_tests.rs`: `probe_989_dump_paths` writes the paths of
  Earth's column (`PROBE_OUT`; `PROBE_CLEAR` for the climate's clear
  grid) and prints the Rust budgets and fluxes.
- `rce_tests.rs`: `probe_989_settled` prints the settled loop's
  temperatures.

Scratch scripts (Python, NumPy): `exact2.py` (the exact column and the
two-stream port), `schemes.py` (the closures), `run2.py` and `run3.py`
(the totals), `heat.py` (the layers). Run with `--ignored --nocapture`
in release.
