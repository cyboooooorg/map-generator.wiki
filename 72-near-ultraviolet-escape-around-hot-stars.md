# Study: near-ultraviolet escape around A and B stars (issue #701)

Status: decided by the user on 2026-12-09 (Decisions, below).

Study for issue #701, part (a) of #497: the envelope escape driven by the
near-ultraviolet light of stars too hot for a corona. Parts (b) and (c) are
[study 69](69-escape-of-giants-and-naked-cores) and #1151.

State of the model read on `main` 790eddeb:

- `crates/science/src/xuv.rs`: a star at or above `DYNAMO_LIMIT` (7 200 K)
  has no corona (`has_corona`), so its `XUV` band is 0; the Lyman α band
  is kept.
- `crates/system/src/planet/escape.rs`: the envelope loses
  `η π R³ F_XUV / (G M K)` (Owen & Wu 2017 eq. 19, `η = 0.1`, Erkaev et al.
  2007's `K`, study 69), on the body the boil-off left, from the XUV
  fluence alone. A planet round an A or B star loses nothing to escape.
- `crates/science/src/stellar`: drawn hosts reach 8 M☉, so the B stars;
  only the super-Earth and hot-Neptune archetypes bound their host's class
  (`HOST_CLASSES`, study 63).

Every paper below was read in its arXiv PDF; quotes are from the extracted
text (superscripts restored).

## 1. The mechanism

García Muñoz & Schneider 2019 (ApJL 884, L43, arXiv:1910.00267), § 1:
"Balmer continuum absorption (n=2→∞; λ<3646 Å), facilitated by large
column abundances of thermospheric H(2), will tap into the enormous
reservoir of energy in the stellar NUV emission". The hot stars
("Teff>8,200 K") "present high levels of near-ultraviolet … emission but
are not expected to be particularly strong EUV emitters (Fossati et al.
2018)". At 1 AU from KELT-9 (PHOENIX LTE, Husser et al. 2013,
Teff = 10 200 K): "F⋆LyC=3.8 and F⋆BaC=2.9×10^7 erg s−1 cm−2"; the Sun:
"4.4 and 7.1×10^4". In § 4: "the stellar EUV radiation becomes of second
order importance", the full model's ṁ is "larger by up to two orders of
magnitude than what is predicted if only the stellar EUV spectrum is
considered", and "tesc becomes on the order of Gigayears for Mp/MJ ≲ 1.20"
(planets of 1.20 to 2.88 M_J at 0.025 and 0.035 AU). The paper warns
against a parameterisation: it shows "the importance of physically-motivated
hydrodynamic escape models as opposed to parameterizations based on e.g.
energy-limited escape", and an estimate "would require estimating how much
of the NUV stellar energy is contributing to the escape, for which there
may not exist a simple answer". The upper boundary sits near L1
(`r_L1/R_p = 2.65`), with the star's tidal terms in the force.

Fossati et al. 2018 (ApJL 868, L30, arXiv:1811.05460): "for intermediate-mass
stars (IMS) cooler than ≈8250 K, the X-ray and EUV (XUV) fluxes are on
average significantly higher than those of solar-like stars, while for
hotter IMS … it is the opposite" (abstract), a "sharp boundary at
8000–8500 K" (§ 2). Table 1, non-LTE PHOENIX, fluxes at 0.03 AU in
erg cm⁻² s⁻¹:

| Star | XUV < 912 Å (< 750 Å) | FUV 912–1800 Å | NUV 1800–3000 Å |
| --- | --- | --- | --- |
| 15 000 K | 6×10⁶ (4×10⁵) | 2×10¹¹ | 1×10¹¹ |
| 10 000 K | 4000 (60) | 6×10⁹ | 1×10¹⁰ |
| 7 400 K | 7800 (6500) | 3×10⁷ | 1×10⁹ |
| Sun | 2400 (2000) | 3×10⁴ | 3×10⁷ |

KELT-9 b: XUV energy-limited "probably closer to 10^10 g s−1"; UV and
optical heating "drives mass-loss rates of ≈10^11 g s−1", WASP-33 b
"≈10^11 g s−1". § 4: "the energy-limited approach alone is not applicable
to many UHJs, as it may underestimate escape rates"; § 3: "mass-loss rates
are suppressed unless the planet is also subject to significant Roche lobe
overflow".

Giacalone et al. 2022 (ApJL 935, L10, arXiv:2208.06396), § 5, apply García
Muñoz & Schneider's model to HD 56414 b ("we applied the same model"),
with "a PHOENIX LTE spectrum with Teff = 8600 K, log g = 4.0" and "an XUV
flux of 3.6 erg cm−2 s−1 at 1 AU"; "the mass loss rate is dominated by
photons in the near ultraviolet". Star (Table 1): 1.89 M☉, 1.751 R☉,
8 500 K, 14.39 L☉, 420 ± 140 Myr; planet 3.71 R⊕ at 0.229 AU. Their Fig. 4
(read off the plot, planets of HD 56414 b's radius):

| a (AU) | 8 M⊕ | 14 M⊕ | 24 M⊕ |
| --- | --- | --- | --- |
| 0.06 | 34 | 10.3 | 3.2 |
| 0.229 | 2.7 | 0.72 | 0.22 |

in M⊕ Gyr⁻¹. The text says an 8 M⊕ planet at 0.229 AU with "a
core-to-envelope mass fraction of∼10%" "could lose an over a third of its
atmospheric mass over 1 Gyr" (≥ 0.27 M⊕ Gyr⁻¹), a tenth of the plotted
2.7; the paper does not resolve it. Over the plot the rate goes as about
`a^-2` (the flux) and about `M^-2` at fixed radius, steeper than the
energy-limited `M^-1`.

Mitani et al. 2021 (arXiv:2005.08676) give an energy-limited law for the
far ultraviolet (6-13.6 eV), but its heating is photoelectric on dust,
efficient only above a dust-to-gas ratio of 10⁻⁵ to 10⁻⁴; below it "the
mass-loss rate is equal to that of the EUV-only case". A different
mechanism, not taken.

## 2. Measured rates

| Planet | Host | Ṁ (g s⁻¹) | Source |
| --- | --- | --- | --- |
| KELT-9 b | 9 600 ± 400 K (Wyttenbach Table 1) | 10^12.8±0.3 (LTE), 10^14.3 (NLTE) | Wyttenbach et al. 2020, arXiv:2004.13733, abstract |
| KELT-9 b | | ≳ 10^13, "much above" needs "an unphysically high base pressure" | Zhang et al. 2026, arXiv:2606.23899, § 6 |
| KELT-9 b | | 10^12-10^12.5 (Mg II, Fe II) | Baldwin et al. 2025, quoted by Zhang et al. 2026 |
| WASP-33 b | A5 | 10^11.8 +0.6 −0.5 | Yan et al. 2021, arXiv:2011.07888 |

Zhang et al. give KELT-9 b a Roche filling factor of 0.39 (`ξ ≈ 2.56`,
`K ≈ 0.445`).

## 3. No published loss law

No paper read gives a formula for the NUV-driven loss: García Muñoz &
Schneider 2019 and Giacalone et al. 2022 solve a hydrodynamic NLTE model,
and the first argues against a parameterisation. No paper gives an
efficiency for an energy-limited NUV law, nor a share of the Balmer
continuum in a star's light against its temperature (Fossati et al. 2018
tabulate four stars, in bands that stop at 3000 Å).

What an energy-limited NUV term would need, measured on the anchors above
(inference, this study):

- With `F_BaC` of García Muñoz & Schneider scaled to KELT-9 b (Wyttenbach
  et al. 2020, Table 1: 2.44 M_J, 1.783 R_J, 0.0346 AU) and `K = 0.445`,
  the measured rates give `η_NUV` = 8.7×10⁻⁷ (Baldwin, low), 5.5×10⁻⁶
  (Wyttenbach LTE), 8.7×10⁻⁶ (Zhang) and 1.7×10⁻⁴ (Wyttenbach NLTE).
  At `η_NUV` = 3.5×10⁻⁵ KELT-9 b would lose 4×10¹³ g s⁻¹, 27 % of its
  mass per Gyr, against Zhang et al.'s "∼8% of its total mass in 1 Gyr".
- HD 56414 b at 0.229 AU, 8 M⊕, with the Planck share below 3646 Å at
  8 500 K (0.296, a definition, below): `η_NUV` ≥ 3.5×10⁻⁵ from the text,
  3.5×10⁻⁴ from the plot (with the Planck share; § 6 redoes it with the
  PHOENIX share: 4.4×10⁻⁵).
- The planets sit at `log φ` = 13.38 (KELT-9 b) and 12.13 (HD 56414 b,
  cgs). Salz et al. 2016 (study 69, § 1.2) find the XUV efficiency falls
  steeply above `log φ` 13.1; the spread of the two anchors is of that
  kind, and #1151 decides whether `η` follows `φ`.
- The Balmer share: the Planck fraction below 3646 Å is 0.084 at 5 772 K,
  against 0.052 for the Sun from García Muñoz & Schneider's `F_BaC` at
  1 AU over the solar constant (1361 W m⁻²); it is 0.296 at 8 500 K and
  0.428 at 10 200 K. No paper read gives the share of an A star (García
  Muñoz & Schneider do not give KELT-9's radius). The grid the papers use,
  PHOENIX of Husser et al. 2013, can be integrated for a table against
  temperature.

## 4. How it would combine

- **XUV.** García Muñoz & Schneider treat EUV and NUV in one model, with
  the EUV of second order round hot stars. In the model the XUV band is 0
  while a star has no corona, so a NUV term counted only then never adds
  to it: one band per stellar regime, switched on the same `has_corona`.
  Round cooler stars the Balmer absorption needs a hot, H(2)-rich
  thermosphere, and for HD 209458 b the difference is "moderate" (§ 4):
  no NUV term there.
- **Roche factor.** The same `K` (Erkaev et al. 2007): García Muñoz &
  Schneider's boundary is at L1, and Fossati et al. 2018 use eq. 1 with `K`.
- **Boil-off.** Unchanged and before (Tang et al. 2024 is bolometric); the
  NUV loss is taken on the body it left, like the XUV loss.
- **Runaway of puffy giants** (Thorngren et al. 2023) reads the total
  flux: unchanged.
- **Steam of a runaway greenhouse.** The mechanism is the absorption by
  excited hydrogen in a H/He thermosphere; no paper read applies it to
  steam: no NUV term there.

## 5. The 7 200 to 8 250 K window

Fossati et al. 2018 put the XUV drop at about 8 250 K (8 000 to 8 500 K),
the model at 7 200 K (Gray & Nagel 1989's granulation boundary). Their
7 400 K star emits more XUV than the Sun at the same distance, though a
small share of its light (2×10⁻⁴ of its FUV, Table 1). The model gives
that window no XUV; with the decision below it gets the Balmer term,
counted while a star has no corona. Moving `DYNAMO_LIMIT` would hand those stars the
saturated share of a young solar-type star (5.2×10⁻⁴ of `L_ZAMS`), not
their own. Left to an issue.

## Candidate changes

| # | Value or law | Source | Domain | Sourced or calibration |
| --- | --- | --- | --- | --- |
| 1 | Band: 912 Å ≤ λ < 3646 Å | Balmer limit (García Muñoz & Schneider 2019 § 1; Giacalone et al. 2022 § 5); Lyman limit below, the XUV | — | Definition |
| 2a | Balmer share against Teff from PHOENIX spectra (Husser et al. 2013), log g 4.0, [Fe/H] 0, integrated | The grid both papers use | 7 200 K to the grid's top | Sourced (a table computed from a published grid) |
| 2b | Alternative: Planck fraction below 3646 Å | Planck's law | +60 % for the Sun; A stars unchecked | Definition |
| 3 | Energy-limited NUV loss `η_NUV π R³ F_BaC / (G M K)`, on the NUV fluence, counted only while the host has no corona | Form: Owen & Wu 2017 eq. 19, Erkaev 2007 eq. 11; switch: `has_corona` | Hosts above 7 200 K; anchors at 8 500 and 9 600 K; above 10 200 K extrapolated | The form is sourced for XUV only; its use for the NUV is a calibration |
| 4a | `η_NUV` = 3.5×10⁻⁵ (4.4×10⁻⁵ with the PHOENIX share, § 6, the value decided) | Giacalone et al. 2022 § 5 text (8 M⊕ at 0.229 AU, lower bound); inside KELT-9 b's measured span (9×10⁻⁷ to 1.7×10⁻⁴) | Neptunes of 8-14 M⊕ | Calibration |
| 4b | `η_NUV` ≈ 6×10⁻⁶ | KELT-9 b, Wyttenbach 2020 LTE and Zhang 2026 | Giants; under-strips Neptunes 6× (text) to 60× (plot) | Calibration |
| 4c | `η_NUV` against `log φ`, log-linear between the two anchors | Both anchors | `log φ` 12.1-13.4 | Calibration, two points; belongs with #1151 |
| 5 | No NUV term; document the domain (escape is a lower bound round hosts above 7 200 K) | García Muñoz & Schneider 2019 § 4 | — | Nothing invented |

## 6. The Balmer share from PHOENIX

`∫ F_λ dλ` from 912 to 3646 Å over `σ T_eff⁴`, on the HiRes spectra of
Husser et al. 2013 (PHOENIX-ACES-AGSS-COND-2011, `Z-0.0`, log g 4.0,
trapezoids on the grid's wavelengths; script in the PR):

| T_eff (K) | 7 000 | 7 200 | 7 600 | 8 000 | 8 400 | 8 800 | 9 200 | 9 600 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Share | 0.1185 | 0.1299 | 0.1497 | 0.1799 | 0.2117 | 0.2457 | 0.2874 | 0.3299 |

| T_eff (K) | 10 000 | 10 400 | 10 800 | 11 200 | 11 600 | 12 000 |
| --- | --- | --- | --- | --- | --- | --- |
| Share | 0.3709 | 0.4103 | 0.4483 | 0.4846 | 0.5107 | 0.5430 |

Checks: the grid's whole spectrum holds 96 to 98 % of `σ T⁴` (it stops at
5.5 µm); at 5 800 K the share is 0.057 at log g 4.0 (0.059 at 4.5), against 0.052 for the Sun from
García Muñoz & Schneider's `F_BaC`; log g 4.5 moves it by under 3 %
(5 800, 8 400, 10 000 K). The Planck fraction overstates it by a third at
8 500 K (0.296 against 0.220): the Balmer jump. The grid stops at 12 000 K.

With this share at 8 500 K (0.220) and HD 56414 b's `K` (`ξ` = 23.5,
`K` = 0.936), Giacalone et al.'s text gives `η_NUV` ≥ 4.4×10⁻⁵ (Table 1's
8 500 K; at the 8 600 K of the spectrum their model ran, 0.227, it gives
4.3×10⁻⁵, which 4.4×10⁻⁵ still meets). At that
value KELT-9 b loses 5×10¹³ g s⁻¹, 35 % of its mass per Gyr, against
Zhang et al.'s about 8 %: within the measured span (§ 2), above its middle.

## Decisions (user, 2026-12-09)

- 2a, 3 and 4a: an energy-limited NUV loss
  `η_NUV π R³ F_BaC / (G M K)`, on the Balmer-continuum fluence (912 to
  3646 Å), counted only while the host has no corona, with the share of
  § 6 and `η_NUV = 4.4×10⁻⁵` (calibration on Giacalone et al. 2022's
  text, a lower bound). Same `K`; boil-off, runaway of puffy giants and
  steam unchanged.
- Above 12 000 K the share comes from the ATLAS9 `ck04models` spectra
  (Castelli & Kurucz 2003, log g 4.0) up to 27 000 K, through the same
  pipeline as the shortwave's spectra (`tools/stellar-spectra`, which
  already reads them), instead of being held at PHOENIX's last value: at
  [Fe/H] 0 it steps from 0.543 (12 000 K) to 0.633 (13 000 K), against
  0.076 and 0.055 for the neighbouring steps, and reaches 0.92 at
  27 000 K. Whether `η` follows `φ` (4c) goes to #1151.
- The 7 200 to 8 250 K window is #1165.

## Searched and not found

- A loss law, scaling or efficiency for Balmer-driven (NUV) escape: not in
  García Muñoz & Schneider 2019, Fossati et al. 2018, Giacalone et al.
  2022, Mitani et al. 2021, Giacalone & Dressing 2024 (arXiv:2411.13363,
  qualitative § 7.2), Wyttenbach et al. 2020, Yan et al. 2021, Fossati et
  al. 2021 (arXiv:2106.11263), Zhang et al. 2026; nor in a web search of
  2020-2026 population studies.
- A Balmer-continuum share of the bolometric light against Teff: not
  tabulated in any paper read.
- The rates of García Muñoz & Schneider's Fig. 4: plot only, not read off.
- Not read: Fossati et al. 2020 (A&A 643, A131, no arXiv id found), Huang
  et al. 2023 (arXiv:2304.07352, an F host), Baldwin et al. 2025 (quoted
  only), Saidel et al. 2025 (arXiv:2510.05240).

## Sources

- Baldwin et al. 2025, quoted in Zhang et al. 2026, § 6.
- Erkaev, N. V. et al. 2007, A&A 472, 329, arXiv:astro-ph/0612729.
- Fossati, L. et al. 2018, ApJL 868, L30, "Extreme-ultraviolet Radiation
  from A-stars: Implications for Ultra-hot Jupiters", arXiv:1811.05460.
- Fossati, L. et al. 2021, A&A 653, A52, arXiv:2106.11263.
- García Muñoz, A. & Schneider, P. C. 2019, ApJL 884, L43, "Rapid Escape of
  Ultra-hot Exoplanet Atmospheres Driven by Hydrogen Balmer Absorption",
  arXiv:1910.00267.
- Giacalone, S. et al. 2022, ApJL 935, L10, "HD 56414 b: A Warm Neptune
  Transiting an A-type Star", arXiv:2208.06396.
- Giacalone, S. & Dressing, C. D. 2024, AJ, "Small and Close-In Planets are
  Uncommon Around A-type Stars", arXiv:2411.13363.
- Gray, D. F. & Nagel, T. 1989, ApJ 341, 421.
- Castelli, F. & Kurucz, R. L. 2003, IAU Symposium 210, A20,
  "New Grids of ATLAS9 Model Atmospheres", arXiv:astro-ph/0405087.
- Husser, T.-O. et al. 2013, A&A 553, A6, "A new extensive library of
  PHOENIX stellar atmospheres and synthetic spectra", arXiv:1303.5632.
- Mitani, H. et al. 2021, "Atmospheric Escape of Close-in Giants around
  Hot Stars: Far-Ultraviolet Radiation and Photoelectric Heating Effect",
  arXiv:2005.08676.
- Owen, J. E. & Wu, Y. 2017, ApJ 847, 29, arXiv:1705.10810.
- Salz, M. et al. 2016, A&A 585, L2, arXiv:1511.09348.
- Wyttenbach, A. et al. 2020, A&A, "Mass-loss rate and local thermodynamic
  state of the KELT-9 b thermosphere from the hydrogen Balmer series",
  arXiv:2004.13733.
- Yan, F. et al. 2021, A&A, "Detection of the hydrogen Balmer lines in the
  ultra-hot Jupiter WASP-33b", arXiv:2011.07888.
- Zhang et al. 2026, arXiv:2606.23899 (KELT-9 b Hα airglow).
