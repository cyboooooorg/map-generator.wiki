# Study: stellar spectra against the black body, audit for issue #655

> Written 2026-11-25 for issue #655 (branch `feat/science-stellar-spectrum`,
> track #602, radiation studies 33 to 36 after study 32). The shortwave of
> the rewrite weights its 240 bands (0.2 to 5 µm, even in ln λ) with a
> black body at the star's effective temperature
> (`science::radiation::starlight::star_bands`, ported from
> `legacy-final`). This study re-measures the issue's numbers for the Sun,
> chooses a spectral library for every host the system engine draws,
> measures how far each host departs from its black body in the app's own
> shortwave, and outlines the change. No code was written; the probes
> were scratch tests, reverted. The reader's article is
> `docs/science/stellar-spectra.md` (*Is a star's light a black
> body?*), linked from `docs/science/radiative-transfer.md`.
>
> Superseded in part on 2026-12-02 by study 47
> ([47-stellar-ultraviolet](47-stellar-ultraviolet), issue #877): the
> table's ultraviolet below 320 nm is now corrected to measured stars,
> the measured Sun is TSIS-1 HSRS version 2 (no black-body continuation
> past 2730 nm), and `GAP_CLOSED` is replaced by
> `SUN_ULTRAVIOLET_TOLERANCE`.

## Purpose and method

Five questions, from the brief:

1. **The Sun**: TSIS-1 HSRS (Coddington et al. 2021) against a 5772 K
   black body on the model's bands; the issue's numbers re-measured
   with the science crate.
2. **A library by T_eff**: PHOENIX, BT-Settl, ATLAS9, MUSCLES and
   Mega-MUSCLES, CALSPEC: coverage of 0.2-5 µm, T_eff range against the
   hosts, licensing, size once binned, interpolation.
3. **How far each host departs** from its black body, Rayleigh-weighted
   and in the water bands, and the effect on the Bond albedo.
4. **The effect on Earth**: Bond albedo, `CLOUD_ALBEDO`, the climate at
   280 ppm.
5. **An implementation outline.**

Method. Spectra were downloaded to a scratchpad: TSIS-1 HSRS 1 nm
(`tsis1_hsrs_1nm.csv`, LISIRD), 21 PHOENIX-ACES-AGSS-COND-2011 HiRes
spectra (2400 to 12 000 K, log g 4.0 to 5.0, [M/H] −1, 0, +0.5) with
their wavelength grid, and eight ATLAS9 `ck04models` spectra
(3500 to 27 000 K). A stdlib Python script read the FITS files and
integrated each spectrum over the 240 bands (each sample times its cell
width), normalised to 1. A black body integrated over each band gives
the app's centre-point weights to under 0.0001 of albedo (0.1701 both
ways). TSIS-1 ends at 2730 nm; it was continued either by the 5772 K
black body or by the PHOENIX Sun (interpolated linearly between 5700 and
5800 K), each scaled to TSIS-1 over 2600-2730 nm: the two continuations
differ by 0.0001 in albedo and 0.15 W/m² in absorption.

The weights were fed to the app's shortwave (`Paths::through` and
`budget`) through a scratch test on main (`1e122416`): Earth's air at
77 % relative humidity over 288 K, its cloud cover from the law
(0.6816), a ground of 0.122, the Sun's 340.25 W/m². The reference
Earth's climate (`system::planet::settled_tests::earth_has_its_climate`,
release build) was run with the Sun's bands read from a file and the
cloud albedo overridden, through a temporary hook, reverted.

## Findings

### 1. The Sun

| On the 240 bands | Black body 5772 K | TSIS-1 HSRS | PHOENIX 5772 K |
| --- | --- | --- | --- |
| Share below 300 nm | 2.99 % | 1.03 % | 1.37 % |
| Share below 400 nm | 12.31 % | 8.19 % | 8.92 % |
| Share below 500 nm | 24.48 % | 21.67 % | 22.17 % |
| Share beyond 1 µm | 27.91 % | 29.86 % | 29.99 % |
| Rayleigh weight, mean (550/λ)⁴ | 1.728 | 1.186 | 1.267 |
| Earth's clear-sky albedo | 0.1701 | 0.1554 | 0.1577 |
| Air's absorption, clear sky, W/m² | 48.41 | 51.06 (BB tail), 50.91 (PHOENIX tail) | 51.23 |
| Air's absorption at 2.5 cm of water | 52.70 | 55.47 / 55.31 | 55.63 |
| Cloudy sky at the fit point | 0.2931 | 0.2810 / 0.2812 | 0.2827 |
| Cloud albedo that gives 0.29308 | 0.2760 | 0.3017 / 0.3014 | 0.2982 |

The issue's numbers hold: 12.3 % against 8.2 % below 400 nm, 3.0 %
against 1.0 % below 300 nm, a clear-sky albedo of 0.170 to 0.155
(−0.0147) and an absorption of 48.4 to 51.1 W/m². The PHOENIX Sun closes
85 % of the Rayleigh weight's gap and 84 % of the clear-sky albedo's;
it is 0.0023 brighter in the clear sky and 0.0017 in the cloudy sky
than the measured Sun. At 2.5 cm of water every spectrum but the black
body lies above the 48-54 W/m² window of the absorption test (55.3 to
55.6), as the shortwave study already noted (#654 and the test's window
must be revisited together).

### 2. Spectral libraries

The app draws main-sequence hosts from 0.08 to 8 M☉ at [Fe/H] −1 to
+0.5: 2340 to about 27 000 K. The libraries read for study 35:

| Library | T_eff (K) | [M/H] | 0.2-5 µm | Terms stated |
| --- | --- | --- | --- | --- |
| PHOENIX-ACES-AGSS-COND-2011 (Husser et al. 2013) | 2300-7000 by 100, 7000-12 000 by 200 | −4 to +1 (by 0.5 from −2) | yes (500 Å to 5.5 µm) | citation only |
| BT-Settl, AGSS2009 grid (Allard et al. 2012), through the SVO server | 400-70 000 (uneven) | −4 to +0.5 | yes | none found |
| ATLAS9 `ck04models` (Castelli & Kurucz 2003), STScI | 3500-50 000 | −2.5 to +0.5 | yes (0.1-10 µm, coarse) | none found |
| MUSCLES, Mega-MUSCLES (France et al. 2016; Wilson et al. 2025) | 23 M and K dwarfs, 2600-5200 | the stars' | observed to 0.57 µm, PHOENIX beyond | CC BY 4.0 (MAST) |
| CALSPEC (Bohlin, Gordon & Tremblay 2014) | standards (G dwarfs P330E, P177D; Vega) | the stars' | observed to about 2.5 µm, model beyond | citation only |
| TSIS-1 HSRS (Coddington et al. 2021) | the Sun | solar | 202-2730 nm, 0.3 % from 460 to 2365 nm, 1.3 % outside | none found; paper CC BY |

PHOENIX covers the hosts up to 12 000 K at the stellar tables' four
metallicities; ATLAS9 or BT-Settl the rest. PHOENIX and ATLAS9 agree on
the cloudy albedo within 0.0014 at 10 000 and 12 000 K. Below 4000 K
they part by 0.004 to 0.008, and ATLAS9 has no model below 3500 K.
MUSCLES's spectra beyond 0.57 µm are PHOENIX models, so they cannot
check PHOENIX where an M dwarf's light lies; its observed ultraviolet
matters for photochemistry, not for the albedo. None of the libraries
states a licence beyond asking to be cited.

### 3. How far each host departs from its black body

The hosts the system engine draws (`crates/system/src/star.rs`):
main-sequence stars only, 0.08 to 8 M☉, [Fe/H] −1 to +0.5
(`science::stellar`). Their T_eff in the stellar tables runs from
2343 K (`stellar-low-mass.tsv`, 0.08 M☉ at 10 Gyr) to 26 900 K
(log T_eff 4.429, `stellar-tracks.tsv`, 8 M☉ at [Fe/H] −1). No white
dwarf, brown dwarf or giant is drawn (`StarPhase` has one value,
`MainSequence`).

Measured on the bands, solar metallicity, PHOENIX to 12 000 K (log g 5.0
below 4000 K, 4.5 to 6500 K, 4.0 above), ATLAS9 above (log g 4.0):

| T_eff (K) | Below 400 nm, BB / spectrum | Beyond 0.7 µm, BB / spectrum | Rayleigh weight, BB / spectrum | Clear-sky air absorption W/m², BB / spectrum |
| --- | --- | --- | --- | --- |
| 2400 | 0.02 % / 0.00 % | 97.3 % / 99.4 % | 0.058 / 0.044 | 144.0 / 119.7 |
| 2600 | 0.05 % / 0.02 % | 95.8 % / 99.3 % | 0.080 / 0.048 | 135.7 / 124.9 |
| 3000 | 0.23 % / 0.10 % | 91.6 % / 96.7 % | 0.139 / 0.089 | 119.7 / 120.6 |
| 3300 | 0.52 % / 0.25 % | 87.8 % / 93.0 % | 0.202 / 0.139 | 108.6 / 112.7 |
| 3600 | 1.01 % / 0.43 % | 83.4 % / 88.6 % | 0.285 / 0.196 | 98.3 / 104.9 |
| 4000 | 2.05 % / 0.66 % | 77.2 % / 82.8 % | 0.431 / 0.270 | 86.0 / 96.4 |
| 4500 | 4.06 % / 1.50 % | 69.4 % / 73.9 % | 0.683 / 0.429 | 72.8 / 81.9 |
| 5000 | 6.83 % / 3.48 % | 61.8 % / 65.0 % | 1.022 / 0.679 | 61.8 / 67.7 |
| 6500 | 18.3 % / 14.8 % | 43.2 % / 43.5 % | 2.581 / 2.074 | 38.9 / 39.9 |
| 7200 | 24.2 % / 18.4 % | 36.6 % / 36.3 % | 3.532 / 2.906 | 32.0 / 31.8 |
| 8000 | 30.8 % / 23.1 % | 30.7 % / 29.8 % | 4.714 / 4.016 | 26.0 / 25.2 |
| 10 000 | 44.8 % / 35.5 % | 20.7 % / 20.3 % | 7.72 / 6.96 | 16.6 / 16.3 |
| 12 000 | 54.7 % / 47.8 % | 15.1 % / 15.1 % | 10.36 / 10.06 | 11.7 / 11.7 |
| 15 000 (ATLAS9) | 64.3 % / 59.8 % | 10.6 % / 10.8 % | 13.40 / 13.43 | 8.0 / 8.0 |
| 20 000 (ATLAS9) | 72.6 % / 71.0 % | 7.2 % / 7.1 % | 16.60 / 17.07 | 5.3 / 5.1 |
| 27 000 (ATLAS9) | 78.0 % / 78.9 % | 5.3 % / 4.8 % | 19.01 / 20.03 | 3.8 / 3.3 |

Every star from 3000 to 12 000 K is redder than its black body for
Rayleigh scattering by 3 to 37 %; above 15 000 K it is slightly bluer.
Below 3000 K the spectrum puts more light beyond 0.7 µm and yet the air
absorbs less of it: at 2600 K, 10.8 W/m² less (the light falls between
the planet's absorption bands; the study did not split the star's
bands by molecule). ATLAS9 and PHOENIX agree where they overlap
(10 000 K: cloudy albedo 0.4009 and 0.4012; 12 000 K: 0.4477 and
0.4491). For M dwarfs they part: ATLAS9 at 3500 and 3750 K (0.2207,
0.2227) is brighter than PHOENIX at 3600 K (0.2171), and its Rayleigh
weight at 3500 K (0.188) is close to PHOENIX's at 3600 K (0.196). The
two libraries differ by about 0.004 to 0.008 of albedo there; neither
was checked against a measured M dwarf.

**The Bond albedo.** Earth's air and cover, first with today's
`CLOUD_ALBEDO` (0.276) under the black body, then under the spectrum
with the cloud albedo refitted on the PHOENIX Sun (0.2982), which is the
state after #655 lands. The difference is today's error for that host
once the Sun's own error is absorbed by the fit:

| T_eff (K) | Black body, 0.276 | Spectrum, 0.2982 | Error of today |
| --- | --- | --- | --- |
| 2400 | 0.1860 | 0.2137 | −0.028 |
| 2600 | 0.1924 | 0.2101 | −0.018 |
| 3000 | 0.2052 | 0.2140 | −0.009 |
| 3300 | 0.2147 | 0.2207 | −0.006 |
| 3600 | 0.2240 | 0.2276 | −0.004 |
| 4000 | 0.2365 | 0.2353 | +0.001 |
| 4500 | 0.2521 | 0.2499 | +0.002 |
| 5000 | 0.2679 | 0.2667 | +0.001 |
| 5772 | 0.2931 | 0.2931 | 0 (the fit) |
| 6500 | 0.3172 | 0.3178 | −0.001 |
| 7200 | 0.3401 | 0.3374 | +0.003 |
| 8000 | 0.3652 | 0.3596 | +0.006 |
| 10 000 | 0.4200 | 0.4097 | +0.010 |
| 12 000 | 0.4619 | 0.4565 | +0.005 |
| 15 000 | 0.5052 | 0.5045 | +0.001 |
| 20 000 | 0.5469 | 0.5537 | −0.007 |
| 27 000 | 0.5761 | 0.5911 | −0.015 |

The cloud albedo refitted on TSIS-1 (0.3014) gives values 0.0015 higher
throughout. Before any refit (both at 0.276) the error is the Sun's
−0.0104 plus these.

Late M dwarfs (2400 to 2600 K) have the largest error, 0.018 to 0.028:
6 to 10 W/m² at Earth's flux, about 3 to 5 K at the column's
2.0 W/m²/K (study 32). G and K hosts are within 0.002, mid-M within
0.009, A stars within 0.010, the hottest B stars 0.015.

Linear interpolation in T_eff over gaps of 600 to 1500 K
(2400-3000, 3000-3600, 4000-5000, 6500-8000 K) misses the cloudy albedo
by 0.0001 to 0.0036 (worst at 2600 K, where the spectrum's trend turns)
and the air's absorption by up to 4.9 W/m². At PHOENIX's own 100 K step
the error is far smaller.

Metallicity, at 5800 K: [M/H] −1 gives 0.2927 (+0.009 against solar's
0.2836), +0.5 gives 0.2785 (−0.005). At 3300 K: 0.2127 and 0.2082
against 0.2103 (±0.002). Surface gravity: log g 4.0 against 4.5 at
5800 K, 0.0001; 4.5 against 5.0 at 3300 K, 0.0005. The hosts' [Fe/H]
(−1 to +0.5) moves a G host's albedo as much as the black body's error
on a mid-M dwarf: the library should be read in T_eff and [M/H], at
one log g per T_eff.

**Published comparisons.** Shields et al. (2013, Table 2: SMART, 1 bar,
Earth-like gases and a 64 % cloud cover) give an ocean planet's Bond
albedo with clouds of 0.329, 0.319, 0.302 and 0.234 round an F2V
(HD 128167), the Sun, a K2V (HD 22049) and an M dwarf (AD Leo), and
0.193, 0.142, 0.119 and 0.074 with Rayleigh scattering alone, all
spectra normalised to 1360 W/m². Kopparapu et al. (2013, §4.1) used the
BT-Settl grid from 2600 to 7200 K and give the trend, not a table: the
albedo "is higher if the host star is an F-star and lower if its
primary is an M-star". With an ocean of 0.0707 (Shields's Rayleigh-off
G value) under Earth's Rayleigh depth, the app gives 0.161 (6500 K),
0.134 (PHOENIX Sun), 0.109 (5000 K) and 0.080 (3300 K); the black body
gives 0.174, 0.146, 0.121 and 0.083. Both sets fall from F to M as
Shields's do; the set-ups differ (surface reflectance, geometry), so
this checks the trend, not the values. No paper read quantifies the
black body's error by T_eff. Wordsworth et al. (2010, §3.1) only state
that AD Leo (about 3400 K) gives lower albedos than the 3700 K black
body of Kasting et al. (1993), a comparison that mixes two
temperatures.

### 4. Light outside the bands

The bands' weights sum to 1: the app puts all of a star's light in
0.2-5 µm. The share actually there (black body): 94.5 % at 2400 K,
99.3 % at 5772 K, 93.2 % at 10 000 K, 72.6 % at 15 000 K, 51.9 % at
20 000 K, 32.0 % at 27 000 K; ATLAS9 at 27 000 K, 26.8 %; PHOENIX at
2400 K, 99.2 % (the rest beyond 5 µm). Above about 20 000 K most of a
B star's light is far ultraviolet, which an O₂ or CO₂ air absorbs high
up and a bare rock or a thin N₂ air would partly reflect. Spreading it
over 0.2-5 µm is a separate, larger departure for B hosts than the
spectrum's shape; it is not part of #655 and needs its own issue and
study (what absorbs below 200 nm, and how the climate counts it).

### 5. The effect on Earth

Measured on main (the reference Earth held at 288 K by its thermostat;
the 285.82 K of study 32 is planet PR 2d-4's state, not on main):

| Case | Bond albedo at 288 K | Climate at 280 ppm |
| --- | --- | --- |
| Black body, `CLOUD_ALBEDO` 0.276 (today) | 0.29529 | 287.11 K |
| TSIS-1, 0.276 | 0.28515 | 289.04 K |
| TSIS-1, refitted 0.3014 | 0.29600 | 287.01 K |
| PHOENIX 5772 K, 0.276 | 0.28634 | 288.87 K |
| PHOENIX 5772 K, refitted 0.2982 | 0.29576 | 287.04 K |

The cloud cover is 0.6816 in each case. Without a refit, the measured
Sun lowers the reference Earth's Bond albedo by 0.010 and warms its
280 ppm climate by 1.9 K. With the refit that the cloud fit's own
comment requires, the effect on Earth is −0.1 K: #655 does not by
itself remove Earth's cold bias. It moves 2.5 W/m² of the clear sky's
absorption from the ground to the air, and it removes the Sun-fitted
error that every other host inherits (section 3). Expected on planet
PR 2d-4's Earth (estimated, not run: the same shifts on its state):
Bond albedo 0.304-0.306 to about 0.294-0.296 without a refit (about
+1.7 K at 2.0 W/m²/K), and back to within 0.001 of today with it.

What #655 needs from the other studies, in order: the cloud albedo is
refitted once, after 33 (#654, water column) and 34 (#653, ozone, O₂,
aerosols), on the Sun the app will then use. Ozone absorbs below 340 nm,
where the black body puts three times the measured Sun's light: with
ozone and the black body together the air absorbs 67 W/m² (shortwave
study, `radiative-transfer.md`), so #653 must not land with the black
body Sun alone in its test. The clear-sky window of
`albedo_tests.rs` (0.1567-0.1707) carries a +0.0147 term for the black
body; it drops with #655.

## Implementation outline

1. **Data** (`crates/science/data/stellar-spectra.tsv`, with a section in
   a provenance file `SPECTRA.md` beside `STELLAR.md`): the band shares of
   PHOENIX-ACES-AGSS-COND-2011, binned on the 240 bands, for T_eff
   2300 to 12 000 K (100 K to 7000 K, 200 K above, PHOENIX's own steps)
   at [M/H] −1, −0.5, 0, +0.5 (the stellar tables' four), one log g per
   T_eff (5.0 below 4000 K, 4.5 to 7000 K, 4.0 above: to be confirmed
   against the stellar tables' log g at each T_eff); and ATLAS9
   `ck04models` above 12 000 K to 27 000 K (1000 K steps, its four
   metallicities `ckm10`, `ckm05`, `ckp00`, `ckp05`). About 73 PHOENIX
   and 16 ATLAS9 temperatures × 4 metallicities × 240 shares: 85 000
   numbers, about 850 KB as `%.6g` text, 340 KB as f32 binary. A coarser
   PHOENIX step (200 K throughout) halves it. Each row's header gives
   the source file name; `SPECTRA.md` gives the citation, the licence,
   the download URL and a SHA-256 of each source file.
2. **Tool**: `tools/stellar-spectra` (Rust, like `tools/opacity-table`
   and `tools/stellar-grid`): reads the FITS files, integrates each over
   the bands (sample times its cell width, as the study's probe), writes
   the table; a `--check` mode re-derives the band edges from
   `starlight::band_edge_m`.
3. **Law**: `star_bands(star_k, metallicity)` interpolates the shares
   linearly in T_eff and [M/H] between the four neighbouring rows, then
   renormalises; below 2300 K or above 27 000 K it clamps to the edge
   row (no host is drawn outside). The Rayleigh scale of each band is
   unchanged. `shortwave_budget` takes the metallicity with the star's
   temperature (a new `Dex` argument, or a `Star { teff, metallicity }`
   input), and `ShortwaveCache`'s key grows by one value. The
   flux-weighted sum over several stars (#592) stays with the climate,
   which calls the shortwave once per star.
4. **The Sun.** One code path for every star: the Sun is the library's
   5772 K, [M/H] 0 row interpolation, not TSIS-1 (recommendation below).
   TSIS-1 is the test's measured reference.
5. **Calibration**: `CLOUD_ALBEDO` refitted on Earth's 0.293 under the
   new Sun (0.2982 with PHOENIX on today's air; the value moves again
   with #653 and #654), its `Calibration:` comment updated.
6. **Versions**: the spectrum changes every planet's albedo and
   temperature: `system::ENGINE_VERSION` +1 (it is 3 today; caches are
   invalidated, never migrated). Whether `world::ENGINE_VERSION` (1)
   must move too depends on how the world cache is keyed on the
   timeline it reads: to check when coding. No `FORMAT` change: the
   inputs do not change and the table is read at build time
   (`include_str!`/`include_bytes!` like `opacity.bin`).
7. **Tests** (tier 1 unless said):
   - the bands carry all the light, and the table's rows each sum to 1;
   - the library's 5772 K, [M/H] 0 Sun against TSIS-1 HSRS (Coddington
     et al. 2021): share below 400 nm 8.19 % (`Source:`), tolerance the
     PHOENIX-TSIS gap measured here (8.92 %, so ±1 point: a
     `Calibration:`-free tolerance needs the user's decision); share
     below 300 nm 1.03 %;
   - Earth's clear-sky albedo window recomputed without the black-body
     term (+0.0147 dropped from `CLEAR_SKY_ALBEDO_LOW`/`HIGH`);
   - interpolation: a row skipped and rebuilt from its neighbours within
     a stated tolerance (a `Definition:` of the test);
   - Kopparapu's and Shields's trend: the clear-sky and cloudy albedo
     fall monotonically from 7200 to 2600 K at equal flux under Earth's
     air (Kopparapu et al. 2013, §4.1);
   - tier 2: the reference systems' regression values move once, with
     the engine version.

Rebase points: #711 (`fix/climate-column-olr`) rewrites
`radiative-transfer.md` around the shortwave departures; this branch
touches only one bullet there. #712 (`fix/climate-thermostat-absorbed`)
does not touch the shortwave.

## Summary

- The issue's solar numbers are confirmed by the science crate.
- PHOENIX (to 12 000 K) and ATLAS9 (above) cover every host the app
  draws; MUSCLES and CALSPEC do not cover the T_eff grid and are tests,
  not tables.
- After the cloud refit, Earth barely moves (−0.1 K at 280 ppm); the
  coolest M dwarfs' planets gain 0.02 to 0.03 of Bond albedo, A hosts
  lose up to 0.010, B hosts gain up to 0.015.
- Metallicity matters as much as the black body's error for G hosts.
- A separate, larger departure for B hosts: the light outside 0.2-5 µm.

## New calibrations

Seven values are fitted on study 35's measurements, each because no
published value was found (the code's `Calibration:` comments and the
pages' calibration sections say what was searched):

1. `CLOUD_ALBEDO` 0.296 (it was 0.276 under the black body): refitted on
   Earth's 0.293 under the table's Sun. The refit was forced: with 0.276
   the table's Sun gives Earth 0.2835, outside the Bond albedo test's
   0.0015 (`EARTH_BOND_TOLERANCE`). (0.2982 at the time of the study;
   0.29633 after the binning by overlap and main's #711.)
2. `SNOWBALL_WARM_BAR` 10.2 bar (12.4 before): refitted on Earth's dated
   snowball share, `d⊕` 0.1468 bar (with main's argon, #694), `W` 10.22,
   Earth's chance 0.0140.
3. `GAP_CLOSED` 0.80: the share of the black body's ultraviolet excess
   over TSIS-1 the table's Sun must remove (measured 82 % below 400 nm
   and 83 % below 300 nm).
4. `TSIS_CLEAR_SKY_TOLERANCE` 0.003: Earth's clear sky under the table's
   Sun against TSIS-1 (measured 0.0023: 0.1579 against 0.1556).
5. `INTERPOLATED_ALBEDO` 0.001, four times over two steps: a row rebuilt
   from its neighbours (measured 0.0019 at most over two steps).
6. `CO2_RANGE_TOLERANCE_W_M2` 0.14: the column's error against LBLRTM
   from 0.5x to 8x CO₂ (0.0763) plus RRTMGP's (0.0622).
7. `WATER_TOLERANCE_W_M2` 0.30: the column's error on +4 K at constant
   relative humidity (0.2550) plus RRTMGP's (0.0445).

## Contradictions found

- The 285.82 K and the Bond albedo 0.304-0.306 of the brief are planet
  PR 2d-4's state; on main the reference Earth gives 0.2953 at 288 K and
  287.11 K at 280 ppm.

## Decisions (user)

Decided by the user on 2026-11-25, on the study's recommendations:

1. **Library**: PHOENIX-ACES-AGSS-COND-2011 below 12 000 K, ATLAS9
   `ck04models` above.
2. **The Sun** comes from the library (one code path for every star);
   TSIS-1 HSRS is the test's reference.
3. **Data**: the binned band shares are shipped with full citation; the
   raw spectra never are.
4. **Metallicity** is read now (T_eff and [M/H]).
5. **Order**: study 33 (#654), then 35 (#655), then 34 (#653, the ozone
   shortwave with the #705 refit), then 36 (#703).
6. **The light outside 0.2-5 µm** of hot hosts gets its own issue, filed
   by the main session.
7. **`CLOUD_ALBEDO`**: #705 refits it on the climate's own ground
   (0.1445). This change refits it only if its tests need it to stay
   honest. They did: with the black body's 0.276, Earth's Bond albedo
   under the table's Sun is 0.2835, outside `EARTH_BOND_TOLERANCE`
   (0.0015), so the refit (0.296) was forced.
8. **The TSIS-1 test's tolerance**: two assertions, each a
   `Calibration:` on what was measured here. (a) The library Sun closes
   at least 80 % of the black body's gap to TSIS-1 on the shares below
   400 nm and below 300 nm (measured 82 % and 83 %: (12.31 − 8.92) /
   (12.31 − 8.19) and (2.99 − 1.37) / (2.99 − 1.03)). (b) Earth's clear-sky
   albedo under the library Sun lies within 0.003 of its value under
   TSIS-1 (measured 0.0023).
9. **The clear-sky absorption window** (48-54 W/m² at 2.5 cm, decided on
   2026-11-23) is retired, not widened (2026-11-25, option A). Under the
   library Sun the column absorbs 55.63 W/m². The window rested on Kim &
   Ramanathan's rounded "about 50" W/m² for water, and no line-by-line
   reference on H₂O and CO₂ alone exists (below). The total is tested
   with #715 on RFMIP's field once ozone and O₂ are in (#653). Earth's
   Bond albedo test still guards the shortwave budget.
10. **Sensitivity tests** on RFMIP-IRF's 51 sunlit profiles against
    LBLRTM-12-8's rad-irf fluxes: differences of experiments that change
    only CO₂ or only water, so that the gases the column lacks cancel.
    The tolerance is RRTMGP's error on the same difference where the
    column meets it (`Source:`), otherwise a `Calibration:` on what was
    measured.

## A line-by-line source for the clear-sky absorption

Searched on 2026-11-25:

- **RFMIP-IRF** (Pincus et al. 2016; LBLRTM-12-8 and RTE-RRTMGP-181204
  fluxes on ESGF, SHA-256 checked): 18 experiments, none removing H₂O,
  O₃ or O₂, so only differences compare like for like. Weighted over the
  field, W/m²:

  | Difference | Column | LBLRTM | RRTMGP |
  | --- | --- | --- | --- |
  | Pre-industrial to present-day CO₂ | 0.2079 | 0.2008 | 0.1679 |
  | 0.5x to 8x CO₂ | 2.1535 | 2.0772 | 2.1394 |
  | +4 K to +4 K at constant RH (water) | 3.9548 | 4.2098 | 4.1653 |

  The column meets RRTMGP's error on the present-day CO₂ only; on the
  16-fold CO₂ it is 0.077 off (RRTMGP 0.062), on the water 6 % short
  (RRTMGP 1 %).
- **CKDMIP** (Hogan & Matricardi 2020): per-gas spectral optical depths
  (109 GB in the shortwave) and software to compute fluxes; no absorbed
  flux per gas is tabulated.
- **ICRCCM** (Fouquart, Bonnel & Ramaswamy 1991, doi:10.1029/90JD00290,
  Tables 3-4): water-only line-by-line absorption on the AFGL
  atmospheres, ground 0.2, no scattering: mid-latitude summer 172.4/178.2
  W/m² at 30° and 67.1/69.6 at 75°; tropical 187.8/195.4 and 72.3/75.7;
  sub-Arctic winter 94.5/99.7 and 39.3/41.1 (two line-by-line codes). 1982
  lines; Freidenreich & Ramaswamy 2005 (doi:10.1029/2004JD005471) show the
  later lines, continuum and solar spectrum move the absorptance by about
  5 %. The column takes no zenith angle (fixed diffusivity 1.66).

## Searched and not found

- A published Bond albedo error of the black body against a stellar
  spectrum, by T_eff (Kopparapu et al. 2013, Shields et al. 2013,
  Rugheimer et al. 2013, Wordsworth et al. 2010 read; Godolt et al.
  2015, Rushby et al. 2019, Kopparapu et al. 2017 not opened).
- A measured spectrum of a late M dwarf covering 0.2-5 µm against which
  to check PHOENIX at 2400-2600 K.

## Sources

- Allard, F., Homeier, D., Freytag, B. 2012, Phil. Trans. R. Soc. A 370,
  2765, doi:10.1098/rsta.2011.0269 (BT-Settl).
- Bohlin, R. C., Gordon, K. D., Tremblay, P.-E. 2014, PASP 126, 711,
  doi:10.1086/677655 (CALSPEC).
- Castelli, F. & Kurucz, R. L. 2003, IAU Symp. 210, A20,
  arXiv:astro-ph/0405087 (`ck04models`, STScI reference atlases).
- Coddington, O. M. et al. 2021, Geophys. Res. Lett. 48, e2020GL091709,
  doi:10.1029/2020GL091709 (TSIS-1 HSRS, LISIRD `tsis1_hsrs_1nm.csv`).
- Fouquart, Y., Bonnel, B., Ramaswamy, V. 1991, J. Geophys. Res. 96,
  8955, doi:10.1029/90JD00290 (ICRCCM shortwave, Tables 3-4).
- Fraknoi, A. et al. 2022, Astronomy 2e, OpenStax, §17.3.
- France, K. et al. 2016, ApJ 820, 89, doi:10.3847/0004-637X/820/2/89
  (MUSCLES).
- Freidenreich, S. M., Ramaswamy, V. 2005, J. Geophys. Res. 110,
  doi:10.1029/2004JD005471.
- Hogan, R. J., Matricardi, M. 2020, Geosci. Model Dev. 13, 6501,
  doi:10.5194/gmd-13-6501-2020 (CKDMIP).
- Husser, T.-O. et al. 2013, A&A 553, A6, doi:10.1051/0004-6361/201219058
  (PHOENIX-ACES-AGSS-COND-2011, HiRes FITS).
- Kasting, J. F., Whitmire, D. P., Reynolds, R. T. 1993, Icarus 101,
  108, doi:10.1006/icar.1993.1010 (as cited by Wordsworth et al. 2010;
  not read).
- Kopparapu, R. K. et al. 2013, ApJ 765, 131, §4.1 (arXiv:1301.6674v2).
- Mlawer, E., Pernak, R. 2019, AER LBLRTM model output prepared for
  CMIP6 RFMIP rad-irf, ESGF, doi:10.22033/ESGF/CMIP6.2528 (CC BY-NC-SA
  4.0).
- Pincus, R. 2019, RTE-RRTMGP-Consortium RTE+RRTMGP (2018-12-04
  full-resolution) model output prepared for CMIP6 RFMIP rad-irf, ESGF,
  doi:10.22033/ESGF/CMIP6.10173 (CC BY-NC-SA 4.0).
- Pincus, R., Forster, P. M., Stevens, B. 2016, Geosci. Model Dev. 9,
  3447, doi:10.5194/gmd-9-3447-2016 (RFMIP; input4MIPs
  UColorado-RFMIP-1-2, CC BY-SA 4.0 by the stricter reading).
- Pincus, R., Mlawer, E. J., Delamere, J. S. 2019, J. Adv. Model. Earth
  Syst. 11, 3074, doi:10.1029/2019MS001621.
- Rugheimer, S. et al. 2013, Astrobiology 13, 251, §3
  (arXiv:1212.2638).
- Shields, A. L. et al. 2013, Astrobiology 13, 715, §2.4.1 and Table 2
  (arXiv:1305.6926).
- Wilson, D. J. et al. 2025, ApJ 978, 85, doi:10.3847/1538-4357/ad9251
  (Mega-MUSCLES).
- Wordsworth, R. D. et al. 2010, A&A 522, A22, §3.1 (arXiv:1005.5098).
- Study 32 (longwave against CERES): the 2.0 W/m²/K slope.

## After the end-of-branch review (2026-11-25)

- The table bins each sample's cell by overlap with the bands (ATLAS9's
  coarse grid had a sawtooth); the albedos by host move by 0.001 at most
  (15 000 to 27 000 K).
- TSIS-1 is binned on the same bands and committed for the tests
  (`tsis-sun.tsv`); both clear-sky albedos are computed in the test. The
  clear-sky window test is retired (decision of the user), and Kim &
  Ramanathan's water test keeps only its reflected half.
- The RFMIP flux files (CC BY-NC-SA 4.0) leave no derived data in the
  repository: the tests quote the six weighted differences above; the
  profiles ship under CC BY-SA 4.0.
- The reference Earth: Bond albedo 0.2961 at 288 K and 287.27 K at
  280 ppm, against 0.2965 and 287.20 K under the black body on main
  with Earth's argon (#694).
