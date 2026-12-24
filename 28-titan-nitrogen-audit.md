# Study: Titan's nitrogen, audit for issue #679

> Corrected 2026-12-24 by [study 96](96-titan-organic-nitrogen) § 6: the
> shoreline now takes 22 % of what Titan outgasses, not 0.4 %, and the `ξ`
> that Erkaev et al. 2020's losses allow is 0.26 to 0.53 on the sourced
> Titan, not 0.18 to 0.36.

> Written 2026-11-24 for issue #679 (branch
> `fix/titan-nitrogen-inventory`, track #602, before planet PR 2d-4).
> The reference Titan of the rewrite held 2.876 bar of N₂ against the
> 1.384 bar measured by volume (1.418 bar by weight), and its climate
> settled at 104.8 K instead of 93.65 K. Updated 2026-11-25 after the
> end-of-branch review: `ξ` refitted on the weight, the escape losses of
> a later-outgassed air. The reader's article is
> `docs/science/planet-atmospheres.md`, sub-section *Titan's nitrogen (study 28)*.

## Purpose and method

Three questions, after a diagnosis of where the reference Titan's N₂
came from:

1. **The ice-N₂ gate**: at what formation temperature does ice trap N₂;
   which ice of the model is that cold (Pluto and Triton keep a
   primordial N₂, Titan does not); what the model has to read for it.
2. **The NH₃ to N₂ share `ξ`**: Glein 2015's mass balance, through
   Erkaev et al. 2020; the calibration on Titan and what was searched.
3. **The effect** on Earth, Mars, Venus, Callisto and a Triton-like
   body.

The project's rule applies: no value from memory; a value no source
sets is a labelled calibration with what was searched.

What "reached" means here, per source:

- **Read, full text** (arXiv preprints, text extracted): Scherf et al.
  2020 (arXiv:2011.00973); Erkaev et al. 2020 (arXiv:2010.12342);
  Mousis et al. 2009 (arXiv:0810.0308); Glein 2023 (arXiv:2306.06350);
  Öberg, Murray-Clay & Bergin 2011 (arXiv:1110.5567); Anderson, Mousis
  & Ronnet 2021 (arXiv:2102.03230, abstract and § 1-3).
- **Read, abstract**: Rubin et al. 2015 (Europe PMC record of the
  Science paper).
- **As quoted**: Glein 2015 (its eqs. 41-42 and its NH₃/H₂O range as
  Erkaev et al. 2020 § 4.2 print them); Niemann et al. 2005 and 2010
  (36Ar/14N, the 14N/15N of 167.7, through Scherf et al., Erkaev et al.
  and Mousis et al.); Mandt et al. 2014 and Miller et al. 2019 (through
  Scherf et al.); Andrews & Williams 2007 (through Öberg et al. 2011).
- **Record only** (Crossref title, no abstract): Bar-Nun, Kleinfeld &
  Kochavi 1988 (Phys. Rev. B 38, 7749); Owen & Bar-Nun 1995 (Icarus
  116, 215); Mousis, Gautier & Bockelée-Morvan 2002 (Icarus 156, 162);
  Glein 2015 (Icarus 250, 570); Mandt et al. 2014 (ApJL 788, L24).

Numbers marked "derived" were computed here, not read.

## Diagnosis

The trace of the reference Titan's air (`air_tests::planet(&TITAN)`,
0.0225 M⊕ at 9.57 au, 45 % water, all of it at the surface, a stagnant
lid, equilibrium 82.4 K) on `main` (81844560):

| Contribution | N₂ (bar) |
| --- | --- |
| Ice N₂, `ICE_N2` 1.4e-3 × 6.047e22 kg = 8.47e19 kg, weighing 14.5 bar | 99.8 % of it |
| Rock N₂, `ROCK_N2` 2e-6 × 7.39e22 kg | 0.005 |
| Times `LID_SHARE` 0.2, the share under the ocean 0.9946 (1.04 GPa) | 2.887 outgassed |
| Times the shoreline's share 0.9964 | 2.876 kept |
| NH₃ to N₂: 14.41 bar of NH₃ outgassed, held by the cold trap at 82 K to 2.2e-13 bar | 1.8e-13 |

The mole basis is right (0.089 mole % × 28.014/18.015 = 1.384e-3). The
reference trial's inputs are not the cause: the core fraction from 0.10
to 0.40 moves N₂ from 2.80 to 3.04 bar (−2.6 % to +5.6 %); the water
fraction from Fortes 2012's 0.211 (as Erkaev et al. 2020, Table 2,
tabulate it) to 0.50 moves it from 1.93 to 3.00 bar, and below 0.25
the methane is gone. Lowering `LID_SHARE` would halve the methane
supply (14.4 bar against the 12.2 bar the photolysis destroys) and move
Mars.

So the model's Titan held about twice Titan's nitrogen, and almost all
of it through a carrier Titan did not have: N₂ ice.

## Findings

### 1. Titan accreted almost no N₂; its N₂ came from NH₃

- **Argon.** "With a 36Ar/14N lower than the solar value by more than
  five orders of magnitude (Niemann et al. 2005), a very tight
  constraint is imposed on the origin of the bulk constituent of
  Titan's atmosphere, N₂" (Mousis et al. 2009, § 1). Scherf et al. 2020
  (§ 3): the ratio "is an indication that only an unsubstantial amount
  of N₂ could have been accreted during the formation of the Saturnian
  moon, since 36Ar is trapped in ices at much colder temperatures than
  N₂ (Bar-Nun et al., 1988; Owen and Bar-Nun, 1995; Niemann et al.,
  2005)". Aerosol trapping of argon is the caveat they name.
- **Isotopes.** Titan's 14N/15N, 167.7 ± 0.6 (Niemann et al. 2010), is
  close to cometary ammonia (about 136) and far from the Sun's 441 or
  Earth's 272 (Scherf et al., Table 1). "The most likely source of
  Titan's N₂-atmosphere must have been ammonia ices" (Mandt et al.
  2014, as Scherf et al. summarise it); refractory organics may add up
  to 50 % (Miller et al. 2019, same).
- **The conversion.** The NH₃ became N₂ by photolysis (Atreya et al.
  1978), by impacts (McKay et al. 1988; Sekine et al. 2011), or by
  decomposition in the interior and outgassing as N₂ (Glein 2015), all
  as Scherf et al. list them. The model's cold trap freezes the NH₃ at
  today's 82 K, so its photolysis route gives Titan nothing.
- **Formation.** Titan's building blocks were heated in Saturn's
  subnebula: "if planetesimals ultimately accreted by Titan experienced
  intrinsic temperatures of ~50 K during their migration in Saturn's
  subnebula, they are expected to release most of their CO, Ar and N₂",
  while CH₄ clathrate and NH₃ hydrate stay (Mousis et al. 2009,
  § 3.1). Anderson et al. 2021 (abstract) place them between the CO and
  N₂ icelines (outside) and the CH₄ clathrate iceline (inside).

### 2. The gate: ice traps N₂ below about 30 K

- Rubin et al. 2015 (abstract): comet 67P's N₂/CO, depleted 25 times
  against the protosolar value, "suggests that cometary grains formed
  at low-temperature conditions below ~30 kelvin".
- Glein 2023 (§ 3.1): "Accretion of N₂ can only occur at low
  temperatures (e.g., <30 K) because of the high volatility of N₂
  (Rubin et al., 2015)"; Pluto's N₂ needs at least about 45 %
  primordial N₂ or organic N, so "Pluto formed from building blocks that
  were cold enough to trap N₂ (e.g., <30 K)" (abstract).
- Mousis et al. 2009 (§ 2, Fig. 1): in the solar nebula at 9.5 au the
  ices other than CO₂ and CH₃OH form "at temperatures ranging between 20
  and 50 K"; N₂ is the coldest of them, a pure condensate (or, with
  full clathration, after CH₄ clathrate and NH₃ hydrate, which form
  warmer).

`NITROGEN_TRAPPING_TEMPERATURE` = 30 K, `Source:` Rubin et al. 2015 and
Glein 2023.

**What the model reads.** It has no disc: the ice line is 2.7 au times
the host's mass (`orbit::ice_line`, Ida & Lin 2005 as Kennedy & Kenyon
2008 quote it) and the equilibrium
temperature is today's. Today's equilibrium temperature is not the
disc's: with a 30 K line it would keep N₂ only beyond about 72 au
(derived, 255 K × a^-½), so Pluto and Triton would lose theirs, against
Glein 2023. The disc's midplane profile of Öberg et al. 2011 (eq. 1,
"the average T₀ is 200 K, and q = 0.62", Andrews & Williams 2007, a
large sample of discs) gives, derived:

| Body | Orbit (au) | Disc (K) | Traps N₂ |
| --- | --- | --- | --- |
| Earth | 1.0 | 200 | no |
| Mars | 1.52 | 154 | no |
| Jupiter (Callisto) | 5.2 | 72 | no |
| Saturn (Titan) | 9.57 | 49.3 | no |
| Uranus | 19.2 | 32.0 | no |
| Neptune (a Triton-like) | 30.07 | 24.2 | yes |
| Pluto | 39.5 | 20.5 | yes |

The 30 K line falls at `(200/30)^(1/0.62)` = 21.3 au. Titan at 49 K
sits close to the ~50 K Mousis et al. put its building blocks at.

`DISC_TEMPERATURE_AT_ONE_AU` = 200 K and `DISC_TEMPERATURE_INDEX` = 0.62,
`Source:` Andrews & Williams 2007 as Öberg et al. 2011 adopt them.

**Around another host** (revised 2026-11-25, user's decision). Öberg et
al. say only that "a more luminous star will heat the disk further".
The first version read the radius in units of the host's ice line
(`r = a × 2.7 au / ice_line`), a scaling with no source. It is replaced
by Hayashi's: a thin disc lit by its star has `T⁴ ∝ L a⁻²` (Hayashi
1981, eq. 2.3, not reached; as Ida & Lin 2005, eq. 4, and Kennedy &
Kenyon 2008, p. 3, quote it, both read), so at a fixed distance
`T ∝ L^¼`:

`T = 200 K (L / L☉)^¼ (r / 1 au)^-0.62`

`DISC_LUMINOSITY_INDEX` = 1/4, `Source:` Hayashi 1981. The N₂ line moves
as `L^(1 / (4 × 0.62))`, derived: 3.33 au round a host of 0.01 L☉,
21.3 au round the Sun, 33.2 au round a host of 3 L☉. Around the Sun
nothing moves. The gate reads the host's present luminosity (the
primary source, whose mass places the ice line): the timeline holds no
other, and Hayashi too took the young Sun's at today's "for
simplicity" (as `docs/science/giant-planet-placement.md` reads him). A
young star is brighter and an evolved one far brighter: a departure.

**Two discs, two epochs.** The model's ice line is where Hayashi's thin
disc, lit at the main-sequence luminosity, reaches water's 170 K: Ida &
Lin 2005 write `a_ice = 2.7 (L*/L☉)^½ au` (eq. 4) and `T = 170
(a/a_ice)^-½ K` (text of eq. 12); Kennedy & Kenyon 2008 locate the snow
line "where Tmid = 170 K" (p. 3, Fig. 1). The gate's disc is the
observed average midplane, colder: 108 K at 2.7 au, water's 135 K
snowline at 1.9 au. The two are not in conflict. A disc's snow line
moves inward as it ages; Kennedy & Kenyon's "crosses the 'canonical'
distance of 2.7 AU at 5 × 10⁵ yr" for the Sun, and differs from Ida &
Lin's because theirs "is based on the main-sequence luminosity [...]
and an optically thin disk" (p. 3). The ice line places where a
giant's core gathers ice; the gate asks how cold the ice was when it
formed.

Anchoring the gate on the ice line instead (170 K at the ice line) was
tried and rejected, derived:

| Body (au) | 170 K at 2.7 au, q = 0.62 | 170 K at 2.7 au, q = 0.5 | The gate |
| --- | --- | --- | --- |
| Sun's N₂ line | 44.3 au | 86.7 au | 21.3 au |
| Saturn, Titan (9.57) | 77.6 K | 90.3 K | 49.3 K |
| Neptune, Triton-like (30) | 38.2 K, no N₂ ice | 51.0 K, no N₂ ice | 24.2 K |
| Pluto (39.48) | 32.2 K, no N₂ ice | 44.5 K, no N₂ ice | 20.5 K |

Pluto and Triton would lose the N₂ ice Glein 2023 needs.

### 3. `ξ`: the share of the NH₃ that comes up as N₂

Glein 2015's mass balance, as Erkaev et al. 2020 print it (eq. 42):
`n_N2,atm = ε (ξ/2) (n_NH3/n_H2O) (f_H2O/µ_H2O) M_Titan`, with `ε` the
outgassing efficiency from Titan's 36Ar (their eq. 41, 0.8 to 4.8 % over
Fortes 2012's interiors, Table 2), `ξ` the reaction progress of
`2 NH₃ → N₂ + 3 H₂` (`ξ ≤ 1`), and NH₃/H₂O 0.2 to 1.5 mole %.

The model already carries `ε`: the regime's share (`LID_SHARE` 0.2)
times the share under the ocean. The new law takes `ξ` of the NH₃ the
interior brings up and sends it up as N₂ (`outgassing::decomposed`),
the rest staying NH₃ for the cold trap and the photochemistry as before.

**The target is a weight.** The chain's partial pressures are weights
(`column_pressure`, study 23 part 5), so Titan's N₂ target is the
measured 1.467 bar times the mass share of N₂ in an air of 5.65 % CH₄ by
volume, `0.9435 × 28.014 / (0.9435 × 28.014 + 0.0565 × 16.043)` =
0.9669: **1.418 bar** (derived; 1.384 bar by volume). Its CH₄ weighs
0.049 bar. The surface's composition stands for the column's.

**Calibration on Titan.** Titan's N₂ = its rock's 0.005 bar + `ξ` ×
0.8224 × 14.356 bar of NH₃ kept, so `ξ` = 1.413 / 11.807 = 0.1197,
kept as **0.120** (N₂ 1.422 bar, derived). The fit absorbs the reference
Titan's inputs, its 45 % water among them (Sohl et al. 2003 via
Mosqueira 2026; Fortes 2012's interiors hold 21 to 36 %, Erkaev et al.
2020, Table 2). The check against Glein: the model's `ε ξ` = 0.2 ×
0.120 = 2.4 %, inside the 0.8 to 4.8 % his `ε` gives at `ξ` = 1. The
check is a consistency, not a source.

**Escape, left out of the fit.** For an atmosphere outgassed after Titan
formed, Glein's case, Erkaev et al. 2020 (Table 3, "later origin") find
Titan lost 0.48 to 0.62 times its present air for a slowly rotating
young Sun and 0.48 to 2.02 for a moderate or fast one; 2.22 and 15.73
are their losses for an air present from the start. The model's
shoreline takes 0.4 % of Titan's air. With the later-origin loss
modelled, `ξ` would be 0.18 to 0.36 (derived). This departure is documented;
issue #658 holds the non-thermal loss.

### 4. Effects on the other reference bodies

Bare air before the climate, `main` against the branch (derived, the
chain run on the reference bodies):

| Body | N₂ before (bar) | N₂ after (bar) | Why |
| --- | --- | --- | --- |
| Titan | 2.876 | 1.422 | gate (no ice N₂) and `ξ` |
| Earth | 0.7458 | 0.6799, then 0.7458 after the refit | gate: its ocean carried 8.85 % of its N₂ |
| Venus | 1.754 | 1.754 | no ice |
| Mars | 3e-4 | 3e-4 | no ice |
| Callisto | 0.060 | 0.030 | gate, `ξ` adds some back |
| Triton-like (0.0036 M⊕ at 30 au) | 0.338 | 0.504 | keeps its ice N₂ (24 K), `ξ` adds its NH₃ |

- **Earth.** Earth's ocean in the model is its surface water, and its
  nitrogen is chondritic (Marty 2012, as Scherf et al. § 1 cite it):
  ice from a 200 K disc carries none. The 0.6799 bar stays inside the
  test's 10 % band. `NITROGEN_RECYCLED_UNDER_PLATES`, fitted on the
  same 0.746 bar, is refitted by its own method (Earth's N₂ is
  proportional to `1 − x`): `x = 1 − 0.1855 × 0.746 / 0.6799` = 0.7965,
  which gives 0.7458 bar. The NH₃ path does not move Earth: above NH₃'s
  triple point all its NH₃ became N₂ already.
- **Titan's climate on the chain's own air** (`settled`, derived): 94.24
  K, 1.512 bar, seas of hydrocarbons, against 104.84 K and 3.15 bar on
  `main`. Measured: 93.65 ± 0.25 K and 1.467 bar (Fulchignoni et al.
  2005). Its air keeps 0.091 bar of CH₄: the climate caps the CH₄ at its
  activity times its saturation pressure, a partial pressure, which
  compares with the 0.083 bar measured by volume (Niemann et al. 2010),
  while its N₂ is a weight (the measured air by weight: 1.418 bar of N₂
  and 0.049 bar of CH₄).
- **Migrated water worlds.** A water world that migrated in from beyond
  the ice line (`Drawn::is_water_world`) has its ice gated at its
  present orbit, warmer than where its ice formed, so it carries no N₂
  ice: a departure, as the ice line itself places bodies at their
  present orbit.
- **Triton-like.** Its climate does not move (38.17 K, 2.5e-5 bar: the
  N₂ frost sets its air).
- **CH₄** is untouched everywhere: the gate is N₂'s alone, and
  Titan's photolysed stock stays 2.11 bar.

## Summary

| Item | Value | Tag | Source, reach |
| --- | --- | --- | --- |
| `NITROGEN_TRAPPING_TEMPERATURE` | 30 K | `Source:` | Rubin et al. 2015 (abstract), Glein 2023 (read) |
| `DISC_TEMPERATURE_AT_ONE_AU` | 200 K | `Source:` | Andrews & Williams 2007 via Öberg et al. 2011 eq. 1 (read) |
| `DISC_TEMPERATURE_INDEX` | 0.62 | `Source:` | same |
| `DISC_LUMINOSITY_INDEX` | 1/4 | `Source:` | Hayashi 1981 eq. 2.3, as Ida & Lin 2005 and Kennedy & Kenyon 2008 quote it (read) |
| The host's luminosity the gate reads | present, the primary's | `Definition:` | the only one the timeline holds; Hayashi's own simplification |
| `AMMONIA_DECOMPOSED` (`ξ`) | 0.120 | `Calibration:` | fitted on Titan's 1.418 bar of N₂ by weight; Glein 2015's form via Erkaev et al. 2020 (read) |
| `NITROGEN_RECYCLED_UNDER_PLATES` | 0.8145 to 0.7965 | `Calibration:` (refit) | Earth's 0.746 bar, same method as study 23 |
| Titan's N₂ test target | 1.418 bar by weight within 10 % | `Source:` for the pressure and the CH₄ share, `Definition:` for the weight conversion and the 10 % tolerance round a fitted value | Fulchignoni et al. 2005, Niemann et al. 2010 |

## New calibrations

1. **`ξ` = 0.120**, on Titan alone. No measured `ξ` exists. Glein's
   model bounds it at 1; the fit leaves Titan's escape out and absorbs
   the reference Titan's inputs (its 45 % water).
2. **The refit of `NITROGEN_RECYCLED_UNDER_PLATES`**: not a new
   calibration, the same one on the same target after the gate took
   Earth's ice N₂.

## Contradictions found

- `docs/science/planet-atmospheres.md` said that "Titan's N₂ still comes
  from its ammonia" and that the rule's NH₃ "give[s] Titan its
  nitrogen". In the code the NH₃ gave 1.8e-13 bar and comet 67P's N₂
  ice gave everything. Corrected with the fix.
- The disc profile's water snowline (135 K, Öberg et al. Table 1) is at
  1.9 au; the model's ice line is 2.7 au (Ida & Lin 2005). Resolved as
  two epochs (finding 2, *Two discs, two epochs*): the ice line is
  Hayashi's main-sequence thin disc at 170 K, the gate's disc the
  observed average midplane, and Kennedy & Kenyon 2008's snow line
  moves between them as the disc ages.

## Decisions (user, 2026-11-24)

- Option 2 of the diagnosis: Titan's N₂ from its NH₃, the ice-N₂ gate
  and `ξ`, with this study first. Not chosen: refitting `ICE_N2` on
  Titan (1.9σ under comet 67P, and the carrier the argon rules out),
  and making the escape take the excess.
- After the end-of-branch review (2026-11-25): the Earth refit and the
  maximum greenhouse test's 1 % tolerance are kept (the noisy search is
  issue #689); `ξ` is refitted on Titan's N₂ by weight (0.120), and the
  escape range uses Erkaev et al.'s later-origin losses.
- Same day, after the self-audit: the disc keeps Öberg's profile and
  scales with the host as Hayashi's, `T ∝ L^¼` at a fixed distance,
  instead of the unsourced scaling through the ice line; anchoring it
  on the ice line was rejected (Pluto and Triton flip).

## Searched and not found

- A measured or bounded `ξ` for Titan or any icy body beyond Glein's
  `ξ ≤ 1` (Scherf et al. 2020, Erkaev et al. 2020, Glein 2023).
- A disc temperature profile tied to the 2.7 au ice line of Ida & Lin
  2005 that keeps Pluto's N₂ ice: Hayashi's own (q = ½) and Öberg's
  slope anchored at 170 K both lose it (finding 2).
- Hayashi 1981 itself (behind the publisher's wall): eq. 2.3 is read as
  Ida & Lin 2005 and Kennedy & Kenyon 2008 quote it.
- Bar-Nun et al. 1988 and Owen & Bar-Nun 1995's trapping temperatures:
  only their records were reached; the 30 K rests on Rubin et al. 2015
  and Glein 2023.

## Sources

- Anderson, S. E., Mousis, O. & Ronnet, T. 2021, Formation conditions of
  Titan and Enceladus' building blocks in Saturn's circumplanetary disk,
  PSJ, arXiv:2102.03230 (abstract and § 1-3 read).
- Andrews, S. M. & Williams, J. P. 2007, ApJ 659, 705 (as Öberg et al.
  2011 quote it, their reference list).
- Bar-Nun, A., Kleinfeld, I. & Kochavi, E. 1988, Trapping of gas
  mixtures by amorphous water ice, Phys. Rev. B 38, 7749,
  doi:10.1103/PhysRevB.38.7749 (record).
- Erkaev, N. V., Scherf, M., Thaller, S. E., Lammer, H., Mezentsev,
  A. V., Ivanov, V. A. & Mandt, K. E. 2020, Escape and evolution of
  Titan's N₂ atmosphere constrained by 14N/15N isotope ratios, MNRAS,
  arXiv:2010.12342 (read).
- Fortes, A. D. 2012, Titan's internal structure models (their water
  shares as Erkaev et al. 2020, Table 2, tabulate them).
- Fulchignoni, M. et al. 2005, Nature 438, 785, doi:10.1038/nature04314
  (93.65 ± 0.25 K, 1467 hPa; as study 19 checked it).
- Glein, C. R. 2015, Noble gases, nitrogen, and methane from the deep
  interior to the atmosphere of Titan, Icarus 250, 570,
  doi:10.1016/j.icarus.2015.01.001 (record; equations as Erkaev et al.
  2020 quote them).
- Glein, C. R. 2023, N₂ accretion, metamorphism of organic nitrogen, or
  both processes likely contributed to the origin of Pluto's N₂, Icarus,
  arXiv:2306.06350 (read).
- Hayashi, C. 1981, Prog. Theor. Phys. Suppl. 70, 35,
  doi:10.1143/PTPS.70.35, eq. 2.3 (not reached; as Ida & Lin 2005 and
  Kennedy & Kenyon 2008 quote it).
- Ida, S. & Lin, D. N. C. 2005, ApJ 626, 1045, doi:10.1086/429953,
  arXiv:astro-ph/0502566 (eq. 4 and the text of eq. 12 read).
- Kennedy, G. M. & Kenyon, S. J. 2008, ApJ 673, doi:10.1086/524130,
  arXiv:0710.1065 (p. 3 and Fig. 1 read).
- Mandt, K. E., Mousis, O., Lunine, J. & Gautier, D. 2014, Protosolar
  ammonia as the unique source of Titan's nitrogen, ApJL 788, L24,
  doi:10.1088/2041-8205/788/2/L24 (record; as Scherf et al. quote it).
- Marty, B. 2012, Earth Planet. Sci. Lett. 313-314, 56,
  doi:10.1016/j.epsl.2011.10.040 (Earth's nitrogen chondritic, as cited
  by Scherf et al. 2020, § 1).
- Mousis, O., Gautier, D. & Bockelée-Morvan, D. 2002, Icarus 156, 162,
  doi:10.1006/icar.2001.6782 (record).
- Mousis, O., Lunine, J. I., Thomas, C. et al. 2009, Clathration of
  volatiles in the solar nebula and implications for the origin of
  Titan's atmosphere, ApJ 691, 1780, doi:10.1088/0004-637X/691/2/1780,
  arXiv:0810.0308 (read).
- Niemann, H. B. et al. 2010, J. Geophys. Res. 115, E12006,
  doi:10.1029/2010JE003659 (5.65 % CH₄ at the surface, 14N/15N 167.7,
  36Ar 2.06e-7; as study 19 and the papers above quote it).
- Öberg, K. I., Murray-Clay, R. & Bergin, E. A. 2011, The effects of
  snowlines on C/O in planetary atmospheres, ApJL 743, L16,
  arXiv:1110.5567 (read).
- Owen, T. & Bar-Nun, A. 1995, Comets, impacts, and atmospheres, Icarus
  116, 215, doi:10.1006/icar.1995.1122 (record).
- Rubin, M. et al. 2015, Molecular nitrogen in comet
  67P/Churyumov-Gerasimenko indicates a low formation temperature,
  Science 348, 232, doi:10.1126/science.aaa6100 (abstract read).
- Scherf, M., Lammer, H., Erkaev, N. V., Mandt, K. E., Thaller, S. E. &
  Marty, B. 2020, Nitrogen atmospheres of the icy bodies in the solar
  system, Space Sci. Rev. 216, 123, doi:10.1007/s11214-020-00752-0,
  arXiv:2011.00973 (read).
- Sohl, F. et al. 2003, J. Geophys. Res. 108, doi:10.1029/2003JE002044
  (Titan's 50 to 60 wt % of rock and iron, via Mosqueira 2026,
  arXiv:2610.34081, Table A1, as study 23 read it).
