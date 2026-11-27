# Study: ozone, O₂ and aerosols in the climate column, audit for issues #653 and #704

> Written 2026-11-25 for issues #653 (the shortwave lacks ozone, O₂
> absorption and aerosols) and #704 (ozone in the longwave), branch
> `feat/science-ozone`, track #602, before the rest of planet PR 2d-4,
> whose `Modern` biosphere gives an air O₂ (`O2_PER_N2` × N₂). The
> reference Earth settles at 285.82 K at 280 ppm, under the 286 to
> 290 K window, with a Bond albedo of 0.304 to 0.306 against the
> observed 0.2915 to 0.293 (study 32). This study asks how much ozone an
> oxygen air holds against its O₂ and its star, what ozone, O₂ and
> aerosols absorb, and what adding them does to Earth. No code was
> committed. The reader's article is `docs/science/ozone.md`.

## Purpose and method

Six questions, from the brief:

1. **The ozone column** against O₂ and the host's ultraviolet, and its
   vertical profile.
2. **Ozone's optics**: shortwave cross-sections and the 9.6 µm band.
3. **O₂'s absorption**: A, B and γ bands and the collision pairs.
4. **Aerosols**: whether a generated planet should carry one.
5. **The effect on Earth**: Bond albedo, clear-sky absorption, OLR,
   the settled temperature, `CLOUD_ALBEDO`.
6. **The scope** of the change and its version consequences.

What "reached" means here:

- **Read, full text**: Cooke et al. 2022 (arXiv:2102.11675); Kozakis et
  al. 2022 (arXiv:2208.09415); Rugheimer et al. 2013, 2015a, 2015b
  (arXiv); Segura et al. 2005 (arXiv); Gregory et al. 2021 (Oxford ORA);
  Serdyuchenko et al. 2014 and Gorshelev et al. 2014 (AMT, open); Hogan
  & Matricardi 2020 (GMD, open); Kinne 2019 (MACv2); Bellouin et al.
  2020; Kopparapu et al. 2013; Way et al. 2017; Boutle et al. 2020
  (PMC); Jaeglé et al. 2011; Loftus et al. 2019 (first 60 %); WMO 2014
  chapter 2.
- **Read, data**: Serdyuchenko et al.'s cross-sections
  (`serdyuchenkogorshelev5digits.dat`, IUP Bremen, SHA-256 `4dfbf021…`);
  TSIS-1 HSRS (`tsis1_hsrs_1nm.csv`, Coddington et al. 2021); the AFGL
  profiles in libRadtran (`afglus.dat`, `afglms.dat`, `afglt.dat`, mirror
  `ashiklom/libradtran` at `208f5465`); HITRAN2024's line-by-line API
  (line counts for O₃ ids 16-20 and O₂ ids 36-38) and its CIA files
  `O2-O2_2024.cia`, `O2-N2_2024.cia`, `O2-air_2024.cia` with the 2024
  readme; the MPI-Mainz atlas's O₃ listing.
- **As quoted**: Kiehl & Trenberth 1997 (Tables 3 and 4, as
  `radiative-transfer.md` already reads them), Kim & Ramanathan 2008
  (Tables 2 and 3b, same), Schmidt et al. 2010 (Table 1, study 32),
  Segura et al. 2003, Kasting & Donahue 1980 and Levine et al. 1979
  (through Cooke et al.'s ratios), Zender 1999 (abstract).
- **Not reached**: Segura et al. 2003, Kasting & Donahue 1980, Kasting
  et al. 1985 (blocked), the JPL evaluation 19-5 (server unreachable),
  Kinne et al. 2013 (403), Anderson et al. 1986 itself (its tables only
  through libRadtran).

"Measured" means a scratch probe of the shortwave column on `main`
(1e122416): a pure ozone absorber above the column, per band, removed
before the commit (patch kept in the session scratchpad). "Derived"
means computed here from read values; "estimated" means a slope times a
read value, not run.

## Diagnosis

The probe, on Earth's air (`EARTH_AIR`, 0.78 bar N₂, 0.21 O₂, 400 ppm)
at 77 % over 288 K, ground 0.122, the law's cover 0.6816 and
`CLOUD_ALBEDO` 0.276, 340.25 W/m². Ozone: Serdyuchenko et al.'s 223 K
cross-section, each band's depth $-\ln\langle e^{-1.66\tau}\rangle/1.66$
weighted by TSIS-1 within the band:

| Sun | Ozone | Clear albedo | Clear air absorbs | All-sky albedo (0.122) | All-sky (0.1445) | `CLOUD_ALBEDO` for 0.293 |
| --- | --- | --- | --- | --- | --- | --- |
| 5772 K black body | none | 0.1701 | 48.41 | 0.2931 | 0.3042 | 0.2758 |
| 5772 K black body | 300 DU | 0.1412 | 66.96 | 0.2597 | 0.2703 | 0.3509 |
| TSIS-1 | none | 0.1554 | 51.06 | 0.2810 | 0.2923 | 0.3015 |
| TSIS-1 | 300 DU | 0.1409 | 61.90 | 0.2626 | 0.2736 | 0.3425 |

The study of PR 2b-2 found the same clear-sky values (0.1412, 0.1409,
10.8 W/m²); this probe reproduces them and adds the all-sky columns.

## Findings

### 1. The ozone column against O₂ and the star

**Against O₂, for the Sun** (columns in DU, 1 DU = 2.687e16 cm⁻²):

| O₂ (PAL) | Cooke et al. 2022, 3-D | Kozakis et al. 2022, 1-D (fit) | Rugheimer et al. 2015b, 1-D |
| --- | --- | --- | --- |
| 1 | 279 | 192 | 197 |
| 0.25 | | 210 (maximum) | |
| 0.1 | 169 | 199 | 157 |
| 0.01 | 66 | 108 | 22 |
| 0.001 | 18 | 24 | |

- Cooke et al. (§3.1, p. 9) recover the preindustrial column "in both
  magnitude and latitudinal variation"; earlier models give 1.46 to 2.43
  times their column at 10 % PAL and 1.83 to 2.89 times at 1 % (Way et
  al. 2017, Segura et al. 2003, Kasting & Donahue 1980, Levine et al.
  1979). Their column rises monotonically; 1-D models peak between 10
  and 100 % PAL.
- Kozakis et al. (Table 3) fit a fifth-degree polynomial in $\log_{10}$
  of the O₂ mixing ratio for five hosts (G0V, Sun, K2V, K5V, M5V),
  0.01 to 150 % PAL; the values above are that fit, checked here against
  their Table 2 and text. Hot hosts peak at 25 % PAL, K5V and M5V rise
  to 150 % (§4.1).
- Rugheimer et al. 2015b change the epoch's other gases with the O₂.
- Gregory et al. 2021 find a plateau above a mixing ratio of 1e-2 and
  few stable states between low and high ozone (§3, §4.5); no table.

**Against the star, at present O₂** (Rugheimer et al. 2013, Table 2,
the planet given the Sun's total light):

| $T_\text{eff}$ (K) | 7000 | 6750 | 6500 | 6250 | 6000 | 5800 | 5750 | 5500 | 5250 | 5000 | 4750 | 4500 | 4250 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DU | 447 | 409 | 357 | 309 | 272 | 197 | 190 | 119 | 153 | 123 | 97 | 97 | 130 |
| Ratio to their Sun | 2.26 | 2.08 | 1.81 | 1.57 | 1.38 | 1 | 0.96 | 0.60 | 0.77 | 0.62 | 0.49 | 0.49 | 0.66 |

M dwarfs depend on activity more than temperature: Segura et al. 2005
(Table 2) give 164 DU for AD Leo, 484 for GJ 643 and 45, 89 and 119 DU
for quiescent model stars of 3100, 3400 and 3650 K, against 313 for the
Sun in the same model; Rugheimer et al. 2015a (Table 3) 2.3e18 to 4.1e18
cm⁻² for active M0-M9 and 1.7e18 down to 1.1e16 for inactive ones.

**No published formula gives the column against O₂ and the star
together**, and the only 1-D Sun columns at present O₂ (192 to 197 DU;
313 for Segura et al. 2005) bracket the observed 300 loosely.

**Earth's profile** (derived from the AFGL files): 346 DU (U.S.
Standard), 336 (mid-latitude summer), 284 (tropical); 78 to 88 % above
100 hPa; number density highest at 22 to 25 km, 26 to 40 hPa;
ozone-weighted temperature 225 to 232 K. NASA's Ozone Watch: "roughly
300 Dobson Units"; Kim & Ramanathan 2008 (Table 2) take 300 ± 30.

### 2. Ozone's optics

- **Shortwave**: Serdyuchenko et al. 2014, 213 to 1100 nm, 193 to 293 K
  in 10 K steps, systematic 1.2 to 2.6 %, statistical under 1 to 2.2 %
  (Table 2), up to 30 % in 350-450 nm and past 900 nm. Read in the file:
  Hartley peak 1.165e-17 cm² at 255.3 nm (223 K), Chappuis 5.16e-21 at
  602.5 nm, 320 nm 2.70e-20 (223 K) and 3.20e-20 (293 K). The
  temperature matters only in the Huggins band; the probe moves by 0.0002
  of albedo or less from 223 to 243 K. HITRAN has no O₃ line above about
  7000 cm⁻¹: the shortwave needs the cross-sections. The data page states
  no licence; the paper is CC BY 3.0. JPL 19-5 was not reached.
- **Longwave**: HITRAN2024 lists O₃ (ids 16-20) with 73 494 lines in
  950-1200 cm⁻¹, 32 299 in 600-800, 110 714 below 300; the API serves
  them in the form `tools/opacity-table/fetch.sh` uses (413 lines in
  1040-1041 cm⁻¹), TIPS at `q16.txt` to `q20.txt`. Earth: 4.2 W/m²
  all-sky (Schmidt et al. 2010) to 8 clear, 10 with overlaps (Kiehl &
  Trenberth 1997); study 32 measured the column 7.7 W/m² over Chou et al.
  2001 in 980-1100 cm⁻¹ on the mid-latitude summer profile. No newer
  global-mean line-by-line clear-sky number was found (Hogan &
  Matricardi 2020's Table 4 has no O₃).

### 3. O₂'s absorption

HITRAN2024 (ids 36-38): A band 470 lines (12 900-13 300 cm⁻¹), B band
356 (ending near 14 558 cm⁻¹), γ 163, 1.27 µm 1169. Collision pairs:
`O2-O2_2024.cia` 1150-33 670 cm⁻¹ (1.27 µm, A, B, 630, 577, 477 nm and
bluer), `O2-N2_2024.cia` and `O2-air_2024.cia` 1300-13 840 cm⁻¹. On
Earth, Hogan & Matricardi 2020 (Table 4, line by line, clear, daytime
mean 680.5 W/m², collision pairs included): +1.25 W/m² at the top and
−4.3 at the surface, so 5.55 absorbed, 2.8 W/m² of 340.25 (derived),
−0.0018 of clear-sky albedo. Kiehl & Trenberth: 2 W/m². Zender 1999
(abstract): the collision pairs 0.75 to 1.2 W/m². No split by band was
found. `shortwave.bin` starts at 0.7 µm (14 364 cm⁻¹): the B and γ
bands and the visible collision pairs lie outside it.

### 4. Aerosols

Earth: optical depth 0.12 at 550 nm, single-scattering albedo 0.94
(Kinne 2019, abstract, Table 2): sulphate 0.037, dust 0.031, sea salt
0.028, organics 0.022, soot 0.012 (Table 1); anthropogenic 0.031 to 0.040
(§4). Clear sky: 5.9 W/m² reflected, 4.8 absorbed (Kim & Ramanathan
2008, Table 3b); all-sky top 3.0 W/m². Yu et al. 2006: −5.5 ± 0.2 W/m²
over oceans, −4.9 ± 0.7 over land.

For other planets: ROCKE-3D calls sulphate, dust and sea salt
"ubiquitous" but volcanic sources elsewhere "virtually unknown" (Way et
al. 2017, §4.6); dust is "very sensitive to the fraction of the surface
covered by land" (Boutle et al. 2020) but emergent from a full scheme;
sea-salt sources are fitted to Earth (Jaeglé et al. 2011); Loftus et al.
2019 find a sustained sulphate haze incompatible with surface water.
Kopparapu et al. 2013 carry no aerosol and fold clouds into a surface
albedo. **No law gives a column's aerosol from what the generator
knows.**

### 5. The effect on Earth

| Change | Clear albedo | Clear air absorbs | All-sky Bond (climate's 0.1445) | Absorbed W/m² | Temperature | How |
| --- | --- | --- | --- | --- | --- | --- |
| Ozone 300 DU, black body, no refit | −0.0289 | +18.55 | 0.3042 → 0.2703 | +11.5 | about +5.8 K | measured; ΔT estimated |
| Ozone 300 DU, TSIS-1 (after #655), no refit | −0.0145 | +10.84 | 0.2923 → 0.2736 | +6.4 | about +3.2 K | measured; ΔT estimated |
| Ozone with `CLOUD_ALBEDO` refitted on 0.122 | | | 0.3041 → 0.3025 (BB), 0.3039 → 0.3029 (TSIS) | +0.4 to +0.5 | about +0.2 K | measured; ΔT estimated |
| O₂ bands and pairs | −0.0018 | +2.8 | about −0.0015 | about +0.5 | about +0.25 K | estimated (Hogan & Matricardi) |
| Aerosols, if added | +0.017 | +4.8 | about +0.009 | about −3.0 | about −1.5 K | estimated (Kim & Ramanathan) |
| Ozone longwave | | | | OLR −4.2 all-sky (−8 to −10 clear) | about +2.1 K | estimated (Schmidt; Kiehl & Trenberth) |

Temperatures at study 32's all-sky slope, 2.0 W/m²/K, not run. The
oxygenated reference Earth of 2d-4 (285.82 K) is not on `main`.

**Clear-sky checks.** TSIS-1 with ozone absorbs 61.90 W/m²; with O₂'s
2.8 and the aerosols' 4.8, 69.5 against Kim & Ramanathan's 72.1 ± 3
(derived): within. Clear-sky albedo 0.1409 − 0.0018 (O₂) + 0.017
(aerosols) + 0.0028 (two-stream closure, #655) ≈ 0.159 against the
observed 0.149 to 0.156 (derived).

**`CLOUD_ALBEDO`** goes from 0.276 to 0.351 (black body and ozone) or
0.343 (TSIS-1 and ozone), measured; O₂ would raise it a little more,
aerosols lower it, if added.

**The main finding for the 285.82 K.** `CLOUD_ALBEDO` is fitted to
0.293 over a ground of 0.122 (CERES's clear-sky surface), but the
climate's cover gives Earth a ground of 0.1445 (sunlight-weighted). With
any absorber set, a refit on 0.122 leaves that Earth at 0.302 to 0.304:
**adding ozone, O₂ or the measured Sun does not cure the cold bias if
the refit keeps its recipe.** The bias is the two grounds. Without a
refit, ozone overshoots (+5.8 K under the black body).

### 6. Ozone's column versus its effect

Under TSIS-1, clear-sky absorption rises with the column almost
logarithmically: 3 DU 1.75 W/m², 10 DU 2.95, 30 DU 4.33, 60 DU 5.50,
100 DU 6.64, 150 DU 7.84, 300 DU 10.84, 450 DU 13.46 (measured). The
Hartley band saturates first. All-sky, 150 instead of 300 DU raises the
albedo by 0.0046. Mixing the ozone into the top 10 % of the air's mass
instead of above it moves the albedo by 0.0003. The host matters most:
with 300 DU under a black body the all-sky albedo falls by 0.0033 at
3400 K, 0.0109 at 4500 K, 0.0334 at 5772 K and 0.0539 at 6500 K
(measured). **The shortwave needs the column only to a factor of two;
the longwave and the host's spectrum matter more.**

## Summary

| Item | Value | Tag | Source |
| --- | --- | --- | --- |
| Earth's ozone column | 300 DU (±30) | `Source:` | NASA Ozone Watch; Kim & Ramanathan 2008, Table 2 |
| Dobson unit | 2.687e16 cm⁻² | `Definition:` | Cooke et al. 2022, §3.1 |
| Ozone above 100 hPa, temperature | 78-88 %, 225-232 K | `Source:` (derived) | AFGL profiles |
| Column against O₂, Sun | 279, 169, 66, 18 DU at 1, 0.1, 0.01, 0.001 PAL | `Source:` | Cooke et al. 2022, §3.1 |
| Column against host, present O₂ | ratio 0.49 to 2.26 for 4250-7000 K | `Source:` | Rugheimer et al. 2013, Table 2 |
| Quiescent M dwarfs | 45-119 of 313 DU | `Source:` | Segura et al. 2005, Table 2 |
| O₃ cross-sections | 213-1100 nm, 193-293 K | `Source:` | Serdyuchenko et al. 2014 |
| O₃ lines | ids 16-20 | `Source:` | HITRAN2024 |
| O₂ lines, pairs | ids 36-38; O2-O2, O2-N2 2024 CIA | `Source:` | HITRAN2024; Karman et al. 2019 |
| O₂'s absorption on Earth | 2.8 W/m², −0.0018 clear albedo | `Source:` (derived) | Hogan & Matricardi 2020, Table 4 |
| Ozone's shortwave on Earth | 10.84 W/m² clear (TSIS), 13.9 | measured; `Source:` | probe; Kiehl & Trenberth 1997 |
| Ozone's longwave on Earth | 4.2 to 10 W/m² | `Source:` | Schmidt et al. 2010; Kiehl & Trenberth 1997 |
| Aerosols on Earth | 0.12 at 550 nm; 5.9 reflected, 4.8 absorbed | `Source:` | Kinne 2019; Kim & Ramanathan 2008 |
| Aerosols on generated planets | none | departure | none found |

## New calibrations

Proposed, none adopted:

1. **The ozone column of a `Modern` air**:
   $N_{O_3} = 300\ \text{DU} \times r(T_\text{eff})$, with $r$ the
   ratio of Rugheimer et al. 2013's column to their Sun's, interpolated
   in $T_\text{eff}$ between 4250 and 7000 K; below 4250 K, Segura et al.
   2005's quiescent ratios (45, 89, 119 of 313 DU at 3100, 3400,
   3650 K); held at the ends. Searched and not found: a column against
   O₂ and stellar ultraviolet together, a 3-D model for other hosts, a
   1-D model whose Sun gives the observed 300 DU. It is a calibration
   because it rescales a model's ratio to an observation. The shortwave
   needs it only to a factor of two (finding 6).
2. **The column against O₂**, only if the air's O₂ becomes continuous
   (2d-4 gives `Oxidising` none and `Modern` 0.268 × N₂): Cooke et al.
   2022's four points over its own 279 DU, log-log.
3. **The vertical place of ozone**: above the air (shortwave), and for
   the longwave a shape (AFGL U.S. Standard, scaled to the column) in
   pressure. On another surface pressure or O₂ the layer moves (Kozakis
   et al. 2022, §4.1, Fig. 4); no law for it was found. Needed only for
   #704.
4. **`CLOUD_ALBEDO`** is refitted in the same change (#653, #705): the
   ground it is fitted over is the open question below. Study 35
   refitted it first, to 0.296 with the measured Sun; it moves again
   with #653 and #705 (ground 0.1445).

## Contradictions found

- Study 32 and the brief put the 285.82 K on the missing shortwave
  absorbers. The probe shows that with `CLOUD_ALBEDO` refitted over
  0.122, the climate's Earth (ground 0.1445) stays at 0.302 to 0.304
  whatever absorbers are added: the bias is the two grounds.
- Under the 5772 K black body, ozone absorbs 18.6 W/m² clear, against
  10.8 under TSIS-1 and Kiehl & Trenberth's 13.9: ozone before #655
  would put the wrong light in the right place.
- Plan 2d-4 gives an `Oxidising` air no O₂ at all, so no ozone; Cooke
  et al. give 66 DU at 1 % PAL and 18 DU at 0.1 % PAL. A planet between
  2.2 and 4.0 Gyr after life has no ozone in the app.
- `radiative-transfer.md` says Kiehl & Trenberth's 13.9 W/m² "uses older
  cross-sections"; the study read no source for the reason. Their
  geometry and 342 W/m² differ too.
- 1-D models give the Sun 192 to 197 DU (Kozakis; Rugheimer), against
  the observed 300: the absolute columns of the host grid cannot be used
  as they stand.
- The column's isothermal skin stratosphere (214 K for Earth) is colder
  than the ozone layer (225 to 232 K): its 9.6 µm band would emit 28 to
  41 % less at the band's centre (Planck ratios, derived) and overstate
  ozone's longwave greenhouse.

## Implementation outline

**PR 1, ozone in the shortwave** (#653, after #655, with the
`CLOUD_ALBEDO` refit of #705 or just before it):

- *Data*: `crates/science/data/ozone-serdyuchenko.tsv`, the 223 K (or
  233 K) cross-section reduced per band of the 240 to a few sub-band
  points (a k-distribution of σ, like the line table's g-points), with
  its SHA-256 and the reduction in `OPACITY.md`; built by
  `tools/opacity-table --ozone` from the IUP file.
- *Law*: `science::radiation::ozone` (or `science::ozone`):
  `ozone_column(o2_bar, star_k) -> f64` with the calibration above,
  `Calibration:` doc comments, and the per-band transmission.
- *Plug*: `Air` gains the column; `Paths::through` puts a pure absorber
  above the column (the probe's `Stack::EMPTY.over(0, e^{-Dτ})` on top).
  `AirKey` needs no new field: the column is a function of O₂ and the
  star, both already in the key.
- *Cause*: the Bond albedo's cause tree gains an ozone node, from the
  computation that sets the column (one code path).
- *Versions*: `system::ENGINE_VERSION` 3 → 4 (every oxygenated planet,
  and every wet planet through the refit). No timeline field unless the
  viewer needs the column. The rewrite has no `FORMAT`.
- *Tests*: tier 1, the cross-section peaks against Serdyuchenko et al.
  (`Source:`); the column 300 DU at 5772 K and $r$ at Rugheimer's
  temperatures (`Source:`); ozone's clear-sky absorption on Earth with
  TSIS-1 in 10 to 14 W/m² (the probe's 10.84, Kiehl & Trenberth's 13.9);
  the clear-sky albedo is tested against TSIS-1 computed in the test
  (tolerance 0.003; ozone's +0.0145 is a sourced value); the total
  absorption is tested against LBLRTM through #715 (study 35 retired
  the fixed window; the sourced value was H₂O + CO₂ + O₃, 72.1 − 4.8 −
  2.8 = 64.5 ± 3 W/m², Kim & Ramanathan, Hogan & Matricardi). Tier 2: the reference
  Earth's 286-290 K with its oxygen.

**PR 2, ozone in the longwave** (#704), with study 36's gases (#703):
one regeneration of `opacity.bin` with an O₃ set (ids 16-20), the
column's vertical shape (calibration 3), test against the clear-sky OLR
window of study 32 narrowed by 4.2 to 10 W/m².

**PR 3, O₂'s bands** (#653's last part), small: `shortwave.bin`
extended below 0.7 µm (to 0.6 µm for the B and γ bands), an O₂ line
set and the O2-O2 and O2-N2 pairs; test −0.0018 ± 0.0005 of clear-sky
albedo and 2.8 W/m² (Hogan & Matricardi). It can ride with #655 if that
PR extends the table.

**Aerosols**: no PR; a documented departure (`ozone.md`, "Where it
would depart"), the aerosols staying in `CLOUD_ALBEDO`.

**Rebase**: #711 rewrites much of `radiative-transfer.md`; this branch
touches one bullet of "What we do not know" there. #712 touches the
system climate only.

## Open questions for the user

1. **Order: ozone before or after the measured spectrum (#655)?** Under
   the black body ozone takes 18.6 W/m² instead of 10.8. Recommended:
   35 (#655) before ozone's shortwave, or both in one PR.
2. **Which ground does `CLOUD_ALBEDO` fit over?** 0.122 (CERES clear-sky
   surface) or the climate's own cover (0.1445). Recommended: the
   climate's own ground, so that the reference Earth meets 0.293 by
   construction; otherwise no absorber cures the 285.82 K. For #705.
3. **The column's calibration** (300 DU × Rugheimer's ratio, Segura's
   M dwarfs). Recommended, since the shortwave needs it only to a
   factor of two.
4. **Ozone for `Oxidising` airs**: give them some O₂ (and Cooke et al.'s
   column), or keep none. Recommended: keep 2d-4 as planned, file an
   issue.
5. **Aerosols**: documented departure, an Earth-calibrated constant, or
   a dust/sea-salt law. Recommended: departure; no law exists.
6. **Split**: three PRs (ozone SW, ozone LW with #703, O₂ bands).
   Recommended.

## Decisions (user)

The user decided on 2026-11-25, following every recommendation above:

1. **Order.** The measured Sun (#655, study 35) lands before ozone's
   shortwave. The radiation studies' pull requests go in the order 33,
   35, 34, 36.
2. **`CLOUD_ALBEDO`.** #705 refits it over the climate's own ground
   (0.1445, the cover's sunlight-weighted albedo), not CERES's 0.122.
3. **The column.** Calibration 1 is adopted: 300 DU times Rugheimer et
   al. 2013's ratio to their Sun at the host's temperature (4250 to
   7000 K), Segura et al. 2005's quiescent M-dwarf ratios below 4250 K,
   held at the ends; none without O₂.
4. **`Oxidising` airs.** Planet PR 2d-4 keeps them without O₂, so
   without ozone; the main session files an issue.
5. **Aerosols.** A documented departure (`docs/science/ozone.md`, "Where
   it would depart"): no background aerosol, its effect on Earth left in
   `CLOUD_ALBEDO`.
6. **Split.** Three pull requests: ozone's shortwave with the #705
   refit; ozone's longwave with study 36's #703, so that `opacity.bin`
   is rebuilt once; O₂'s bands.

The first pull request, ozone's shortwave with the #705 refit, is
implemented: see "After the implementation (2026-11-26)" below.

## Searched and not found

- A formula for the ozone column against stellar ultraviolet.
- A 3-D column against O₂ for hosts other than the Sun.
- A global-mean line-by-line clear-sky OLR with ozone removed.
- A split of O₂'s solar absorption between its bands and pairs.
- A law for a background aerosol from ocean, land or volcanism.
- The tables of Segura et al. 2003 and Kasting & Donahue 1980.

## Sources

- Anderson, G. P. et al. 1986, AFGL-TR-86-0110 (libRadtran's
  `data/atmmod`, mirror `ashiklom/libradtran` at `208f5465`).
- Bellouin, N. et al. 2020, Rev. Geophys. 58, e2019RG000660.
- Boutle, I. A. et al. 2020, Nat. Commun. 11, 2731.
- Coddington, O. M. et al. 2021, Geophys. Res. Lett. 48, e2020GL091709.
- Cooke, G. J. et al. 2022, R. Soc. Open Sci. 9, 211165.
- Gordon, I. E. et al. 2026, JQSRT 353, 109807 (HITRAN2024).
- Gorshelev, V. et al. 2014, Atmos. Meas. Tech. 7, 609.
- Gregory, B. S., Claire, M. W., Rugheimer, S. 2021, EPSL 561, 116818.
- Hogan, R. J., Matricardi, M. 2020, Geosci. Model Dev. 13, 6501.
- Jaeglé, L. et al. 2011, Atmos. Chem. Phys. 11, 3137.
- Karman, T. et al. 2019, Icarus 328, 160.
- Keller-Rudek, H. et al. 2013, Earth Syst. Sci. Data 5, 365.
- Kiehl, J. T., Trenberth, K. E. 1997, BAMS 78, 197.
- Kim, D., Ramanathan, V. 2008, J. Geophys. Res. 113, D02203.
- Kinne, S. 2019, Tellus B 71, 1623639.
- Kopparapu, R. K. et al. 2013, ApJ 765, 131.
- Kozakis, T., Mendonça, J. M., Buchhave, L. A. 2022, A&A 665, A156.
- Loftus, K., Wordsworth, R. D., Morley, C. V. 2019, ApJ 887, 231.
- NASA Ozone Watch, ozonewatch.gsfc.nasa.gov (read 2026-11-25).
- Rugheimer, S. et al. 2013, Astrobiology 13, 251.
- Rugheimer, S. et al. 2015a, ApJ 809, 57.
- Rugheimer, S. et al. 2015b, ApJ 806, 137.
- Schmidt, G. A. et al. 2010, J. Geophys. Res. 115, D20106.
- Segura, A. et al. 2005, Astrobiology 5, 706.
- Serdyuchenko, A. et al. 2014, Atmos. Meas. Tech. 7, 625.
- Way, M. J. et al. 2017, ApJS 231, 12.
- WMO 2014, Scientific Assessment of Ozone Depletion, chapter 2.
- Yu, H. et al. 2006, Atmos. Chem. Phys. 6, 613.
- Zender, C. S. 1999, J. Geophys. Res. 104, 24471 (abstract).

## After the implementation (2026-11-26)

The first pull request (branch `feat/science-ozone`) shipped:

- **Cross-sections.** `crates/science/data/ozone.tsv`: Serdyuchenko et
  al. 2014's file, reduced by `tools/opacity-table --ozone` to the
  k-tables' eight g-points on each of the 240 albedo bands, at 223 and
  233 K, with its SHA-256 and terms in `OPACITY.md`. The layer is a pure
  absorber above the air at 223 K (`OZONE_LAYER_K`, labelled a
  calibration); 233 K absorbs 0.33 % more.
- **The column.** `ozone_column(o2, star)` is calibration 1. Its ratios
  are the table's cm⁻² columns over the Sun's 5.3e18, so the 7000 K
  ratio is 2.26 and the 5250 K ratio 0.77 (the 2.27 and 0.78 above were
  rounded from DU; corrected in the table). The Sun is placed at
  5772 K. The climate computes the column once per star and records it
  as a cause of the Bond albedo (`planet.climate.ozone-column`); without
  air or with a column that is not finite it counts as none.
- **Earth.** 300 DU take 10.83 W/m² of the measured Sun (TSIS-1) in
  the clear sky, inside the test window of 10 to 14 W/m² (the lower end
  the probe's value rounded down, decided with the user). The TSIS
  clear-sky test keeps its 0.003 tolerance: 0.1403 under the table's
  Sun against 0.1411.
- **Refits.** `CLOUD_ALBEDO` 0.296 → 0.322, by its method over the
  climate's own ground (0.1445) with ozone in (0.32233; 0.322 gives
  0.29286). `SNOWBALL_WARM_BAR` 10.2 → 10.1 bar (d⊕ 0.1458 bar, Earth's
  chance 0.0141). #705's longwave refit on CERES stays open.
- **The reference Earth** still holds no O₂ until planet PR 2d-4, so no
  ozone, and comes out brighter: Bond albedo 0.3070 (0.2961 before),
  thermostat CO₂ 4.206e-3 bar (2.058e-3). On Earth's measured air with
  its ozone the Bond albedo is 0.2913 and the climate at 280 ppm is
  288.02 K (287.27 before).
- **The boil fixture.** The F0V planet of the two boil tests left the
  boil band at Earth's mass (Bond albedo 0.340 → 0.3515); the tests now
  take half Earth's mass, a test input (0.7 Earth masses does not boil,
  measured).
- **Not changed.** `ENGINE_VERSION` stays 3 until 2d-4 wires
  `planet::climate` into the chain. `ShortwaveCache`'s `AirKey` grew to
  13 slots, the column being an argument of `shortwave_budget`. No
  clear-sky absorption window came back (the total is #715), and no
  tier-2 test holds the reference Earth's temperature (the 286-290 K
  check is tier 3).

## The modern O₂ (2026-11-27)

The "0.268 × N₂" of the implementation outline, point 2, is the mole
ratio. Planet PR 2d-4 gives a `Modern` air O₂ at 0.306 of its N₂ by
weight, which is the same air: 0.2285 bar of O₂ beside 0.746 bar of N₂
by weight on the reference Earth (study
[27](27-life-and-class-audit), "After the decisions").

## Ozone's longwave (2026-11-27, issue #704)

With methane's and N₂O's lines, on branch
`feat/climate-methane-ozone-lines` (issue #704; details in
[36-longwave-gases-audit](36-longwave-gases-audit), "The second pull
request", and the decisions of
[40-column-stratosphere](40-column-stratosphere)), measured after #741:

- **Lines.** HITRAN2024's ozone lines (ids 16-20, 446 231 read), air
  broadened, are `opacity.bin`'s set 6 (`O3_SET`, counted from 0).
- **Layout (this study's calibration 3, `ozone.md`'s calibration 5).**
  The column is laid on `afglus.dat`'s mixing ratio against the
  pressure (42 rows, 0-80 km), scaled to the air's column from its
  surface to space; each level holds `x(p) p`, at the column's own
  temperatures. The 42 rows hold 342.9 DU on the standard gravity
  (343.2 on 9.798 m/s²), 0.89 % under the 346 DU this study integrated
  from the whole file; the test's 1 % is a calibration. Around several
  stars the infrared takes the stars' columns weighted by their light
  (`ozone.md`'s calibration 7, as methane's loss, `life-gases.md`'s
  calibration 2). The ozone-free moist plateau is
  a definition (`EARTH_PLATEAU_OZONE`; `ozone.md`'s calibration 6 was
  withdrawn in #765). A runaway's plateau floor is Earth's air's
  plateau under the body's own ozone (#761, decided by the user on
  2026-11-27): 300 DU lower it by 0.354 W/m².
- **Earth.** 300 DU take 8.366 W/m² of the CERES test's clear column
  with N₂O (8.371 without), inside this study's 4.185 to 10 W/m². On
  RFMIP's 100 sites, with their own columns (294.6 DU on average) and
  temperatures, 7.46 W/m²: the column's stratosphere at the skin
  temperature adds about 0.9 W/m² ("No ozone heating"; study 40 found
  that an ozone-heated stratosphere does not close the CERES gap).
- **Effect.** The reference bodies hold no O₂ until planet PR 2d-4, so
  none moves. With all three gases and the clouds' infrared emissivity
  refitted on CERES (`CLOUD_EMISSIVITY` 0.848, #705), Earth's measured
  air at 280 ppm settles at 289.39 K, inside its 286 to 290 K window
  (290.95 K before the refit), and `CLOUD_ALBEDO`'s fit stands at
  0.322. The CERES clear-sky test, 3.41 W/m² under its window, was
  removed by the user's decision after study 40; its gap goes to track
  T11 (#757), and the column's radiation is held on RFMIP's field.
