# 86. A grey ground under the RCE column

Issue #1369 (track T11, #757, step 22i): a study written before the code (CLAUDE.md, No invented
data, rule 1). The free radiative-convective equilibrium of study
[83](83-rce-sets-surface-temperature) (`science::radiation::rce_free`) solves its column over a
black ground. Since study 83's PR 2b (branch `feat/rce-sets-surface`, not merged) the climate's loop
takes its surface from that solve, so a body whose settled emissivity is under one loses it.

## How to read this study

Every value below is tagged with how it was read:

- **Read**: the primary text or code was read in this study's literature pass, and the line or
  equation was recorded there.
- **Measured**: a probe or census on the code, at the commit named.
- **Code**: read in the code at `main` 061fda71 (file and function given).

Not read: a textbook statement of Kirchhoff's law for a grey surface (Pierrehumbert 2010, Petty
2006, Liou 2002 were not opened in this pass), Fu et al. 1997 (its open copy did not serve), RRTMG's
`setcoef`, where the emissivity enters its surface Planck term.

## 1. What the code does

**Code.** The free RCE iterates on the fluxes of `Sweep::fluxes`
(`crates/science/src/radiation/column_sweep.rs`). For each bin and each point of the product of its
key gases' g-points, `sweep_streams` starts the upward stream at the ground from the lowest level's
Planck flux, `F↑(0) = B(T₀)`, sweeps it up layer by layer, `F↑(i+1) = F↑(i) t + B̄ (1 − t)`, then
sweeps the downward stream from space. Two other paths send up a black ground's light:

- `rest`, the ground's flux in the bins a cold column does not sum (`summed_bins`) and in the tail,
  added to every level's upward flux: the column is taken as transparent there;
- the tail through the near infrared (`beyond::level_fluxes`), which runs the same `sweep_streams`
  on its own layer depths.

The ground's block budget of `solve_rce_free` (study 83 § 17) reads the ground's net infrared,
`n₀ = F↑(0) − F↓(0)`, from these fluxes, so it takes whatever boundary they hold.

**Code.** A grey ground already exists, for tests only: `Ground` (`column.rs`, `#[cfg(test)]`) under
`radiate`'s sum to space, for the RFMIP field test. `radiate` does not hold the downward flux, so
`Ground::sent` reflects that of an isothermal air at the ground's temperature, an upper bound
measured at +0.0956 W/m² on RFMIP's field (`docs/science/radiative-transfer.md`, "The radiation on
RFMIP's field").

**Code.** The skin balance (`science::balance`'s solve, `system`'s `climate::wet::wet_balance`)
takes the emissivity as `ε · OLR(T_s) = absorbed`: it scales the air's emission too. Out of this
study's scope (§ 5, #1381).

## 2. Measured

**Measured** (study 83 PR 2b's census, 669 bodies: tier 2's seed 7 and the oracle's seeds; issue
#1369): 85 loops run on a ground with ε from 0.80 (N₂ frost, `N2_ICE_EMISSIVITY`) to 0.90. On the
14 that settle, the loop's surface is 0 to 3.3 K under the skin climate's, and within 0.13 K of the
skin climate solved again at ε = 1: the whole difference is the black ground. These bodies sit at 35
to 62 K, where 2 to 3 K moves N₂'s frost.

## 3. What the literature does

The ground of a two-stream longwave model emits `ε B(T_s)` and reflects `1 − ε` of the downward flux
that reaches it: an opaque surface absorbs what it does not reflect, and absorbs as it emits
(Kirchhoff's law). The radiation codes and the land model read here all write it the same way:

- **Read.** RTE+RRTMGP (Pincus, Mlawer & Delamere 2019), `rte/kernels/mo_rte_solver_kernels.F90`,
  `lw_solver_noscat_oneangle`, per g-point and per angle:

  ```fortran
  sfc_albedo(:)    = 1._wp - sfc_emis(:,igpt)
  gpt_flux_up   (:,sfc_level) = gpt_flux_dn(:,sfc_level)*sfc_albedo(:) + &
                                sfc_emis(:,igpt) * sfc_src   (:,igpt)
  ```

  The downward sweep runs first, from the top boundary, then the upward one from this value.
- **Read.** RRTMG_LW (Mlawer et al. 1997; Iacono et al. 2008), `src/rrtmg_lw_rtrnmc.f90`, `rtrnmc`,
  per g-point at one diffusivity angle: `reflect = 1._rb - semiss(iband)`,
  `radlu = rad0 + reflect * radld`, the emissivity "applied to plankbnd and dplankbnd_dt when they
  are defined in subroutine setcoef" (its comment; `setcoef` not read).
- **Read.** CLM5 technical note (Lawrence et al. 2018), § 2.4.2 "Longwave Fluxes", eq. (2.4.12),
  the ground without vegetation:
  `L↑ = (1 − ε_g) L↓_atm + ε_g σ (T_g^n)⁴ + 4 ε_g σ (T_g^n)³ (T_g^{n+1} − T_g^n)`, "the first term
  is the atmospheric longwave radiation reflected by the ground", the second "the longwave radiation
  emitted by the ground" (the third linearises it in time).
- **Read** (the page already cites it). RFMIP (Pincus et al. 2016) prescribes each site's surface
  emissivity (0.98 on the present-day field) to the line-by-line and band codes it compares; the
  rewrite's RFMIP test reflects with the upper bound above.

All of them reflect per spectral point (per g-point in the correlated-k codes) and at the angle the
stream is carried at: the reflection is diffuse and taken at the diffusivity angle. The sweep's
streams are the product of the key gases' g-points at `DIFFUSIVITY`, so the same condition applies
per stream.

**The emissivity is grey.** The model's emissivities are bolometric: `N2_ICE_EMISSIVITY` 0.80
(Lellouch et al. 2011 via Meza et al. 2019), `frost_emissivity` mixing it with a black ground by the
N₂ frost's cover. N₂ ice's emissivity depends on grain size and wavelength (Stansberry, Pisano &
Yelle 1996: 0.85 for pure β-N₂ at 1 cm grains, 0.40 at 1 mm), and no per-band emissivity of the
model's frosts is sourced. The column takes the one value in every band, as RRTMG and RTE take one
per band when given no more.

## 4. Options

1. **A grey ground in the sweep** (taken). `sweep_streams` sweeps down first, then up from
   `ε B(T₀) + (1 − ε) F↓(0)` per stream. `rest` becomes `ε · rest`: the column is transparent in
   those bins, so nothing comes down to reflect. The tail's near infrared follows through
   `sweep_streams`; its scattering part and the intervals it leaves out, clear, take `ε B` too, and
   the cloud's light down in the scattering part is not reflected (that part holds no downward
   flux). With
   ε = 1 the fluxes are bit for bit today's (`1 · B + 0 · F↓`), so the held equilibrium and the
   engines do not move. The Λ diagonal is kept: it is an approximate operator, and it does not count
   the path of a level's own light reflected by the ground and taken back by the level.
2. **Scale the column's outgoing flux by ε**, as the skin balance does. Wrong under an opaque air:
   it scales the air's emission, which the ground's emissivity does not touch.
3. **A per-band emissivity.** No per-band value of the model's frosts is sourced; a grey ε is what
   the bolometric values support.

## Decisions

The user's decisions of 2026-12-17:

1. The grey ground goes into `solve_rce_free` only. `solve_rce` (the held surface, the upper profile
   of the current loop) stays black: giving it ε would move the engines, and PR 2b replaces its use
   in the loop.
2. The skin balance's `ε · OLR` is not touched here: issue #1381.
3. The question gets this Wiki study.

From the issue (the user's decision of 2026-12-16): its own science PR before study 83's PR 2b; PR
2b then passes the body's emissivity and measures the ε < 1 bodies again.

## 5. Left open

- The skin balance's `ε · OLR` (#1381).
- A per-band emissivity of the frosts, if a source gives one.
- The light scattered back down in the tail's scattering part, the air's and the cloud's, not
  reflected (§ 4, option 1): that part holds no downward flux; only columns that sum every bin,
  hot ones, reach it.
- The upper bound of the test-only `Ground` under `radiate`: the sweep now holds the downward flux,
  so the RFMIP test could reflect the real one; not needed for #1369.

## Sources

- Iacono, M. J., Delamere, J. S., Mlawer, E. J., Shephard, M. W., Clough, S. A. & Collins, W. D.
  2008, Radiative forcing by long-lived greenhouse gases: calculations with the AER radiative
  transfer models, *J. Geophys. Res.* 113, D13103, doi:10.1029/2008JD009944. Code: RRTMG_LW,
  <https://github.com/AER-RC/RRTMG_LW>, `src/rrtmg_lw_rtrnmc.f90` (read 2026-12-17).
- Lawrence, D. et al. 2018, *Technical Description of version 5.0 of the Community Land Model
  (CLM)*, NCAR, § 2.4.2, eq. (2.4.12),
  <https://escomp.github.io/CTSM/release-clm5.0/tech_note/Radiative_Fluxes/CLM50_Tech_Note_Radiative_Fluxes.html>
  (read 2026-12-17).
- Lellouch, E. et al. 2011, *Icarus* 214, 701 (not read; through Meza et al. 2019).
- Meza, E. et al. 2019, arXiv:1903.02315, § 4.
- Mlawer, E. J., Taubman, S. J., Brown, P. D., Iacono, M. J. & Clough, S. A. 1997, Radiative
  transfer for inhomogeneous atmospheres: RRTM, a validated correlated-k model for the longwave,
  *J. Geophys. Res.* 102, 16663, doi:10.1029/97JD00237.
- Pincus, R., Forster, P. M. & Stevens, B. 2016, The Radiative Forcing Model Intercomparison Project
  (RFMIP), *Geosci. Model Dev.* 9, 3447, doi:10.5194/gmd-9-3447-2016.
- Pincus, R., Mlawer, E. J. & Delamere, J. S. 2019, Balancing accuracy, efficiency, and flexibility
  in radiation calculations for dynamical models, *J. Adv. Model. Earth Syst.* 11, 3074,
  doi:10.1029/2019MS001621. Code: RTE+RRTMGP,
  <https://github.com/earth-system-radiation/rte-rrtmgp>, `rte/kernels/mo_rte_solver_kernels.F90`
  (read 2026-12-17).
- Stansberry, J. A., Pisano, D. J. & Yelle, R. V. 1996, *Planet. Space Sci.* 44, 945.
- Wiki study [83](83-rce-sets-surface-temperature), the free RCE and PR 2b's census.
