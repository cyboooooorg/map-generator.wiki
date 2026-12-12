# Study: named biomes of the map (issue #863)

Issue: [#863](https://github.com/cyboooooorg/map-generator/issues/863)
(W4c), a named biome per cell for labels and legends, derived from the
climate class (W4a, [#861](https://github.com/cyboooooorg/map-generator/issues/861),
study [48](48-koppen-off-earth)) and the surface layers (W4b,
[#862](https://github.com/cyboooooorg/map-generator/issues/862), study
[50](50-surface-layers)). Track T0
([#602](https://github.com/cyboooooorg/map-generator/issues/602)); the
legacy oracle ([#865](https://github.com/cyboooooorg/map-generator/issues/865))
compares worlds through the legacy-to-named mapping of § 6. Reference
page:
[Which biome is it?](https://github.com/cyboooooorg/map-generator/blob/main/docs/science/biomes.md).

## Purpose and method

The architecture design ("Surface layers (#424), built directly") asks
for a named biome derived from climate and surface, and drops the
legacy's invented biomes. The map already has, per cell, the
Köppen-Geiger class (0 sea, 1-30 land), the sea's liquid, the sea ice,
the ground's material and the vegetation cover. The question is which
names to give, and by which rule each name follows from those fields,
with no value of our own.

Method:

1. Read the legacy biome model at `legacy-final` (§ 1), to know what is
   dropped and to build the oracle's mapping.
2. Search the literature for a published correspondence from Köppen
   classes to vegetation formations (§ 2), for a published threshold
   that tells a vegetated cell from a bare one (§ 3), and for the names
   planetary science gives to surfaces Earth lacks (§ 4).
3. Put the choices to the user (2026-12-07), then write down the rules
   W4c implements (§ 5).

Every claim says what it rests on. A claim seen only in a secondary
source is marked as such, and no rule relies on it alone.

## 1. The legacy biomes

`legacy-final:crates/mapgen/src/biome.rs` has 43 biomes (`Biome`, ids
0-42) chosen by `BiomeRules::choose`: water by elevation, shores and
wetlands by distance to the coast and moisture, highlands (mountain,
snow) by elevation, then the land by temperature and moisture bands,
then volcanic and cryovolcanic overrides. The exotic biomes (acid seas,
glacial plains, dust plains, rocky wastes, hydrocarbon seas) come from
per-look `[remap]` tables chosen from the planet's class
(`planet/interim.rs`, `base_of`).

Only the thresholds taken from Köppen are cited (EF, ET and A by Kottek
et al. 2006; the B ratios by Kottek et al., Table 1). The moisture bands
(taiga, forest, jungle, wetland), the shore, highland and snow-line
elevations and all the volcanic zones carry no source. The remaps read
the planet's class, which the rewrite forbids the map to read. Nothing
of it is ported.

## 2. From climate classes to vegetation

### 2.1 Köppen's classes are vegetation classes

Köppen drew his classes to follow the vegetation zones, and the names
of the current version say so: Beck et al. (2023), Table 1, name Af
"rainforest", Aw "savannah", BW "desert", BS "steppe", ET "tundra" and
EF "frost" (read; the same names are in the project's `science::koppen`
doc comments). Beck et al. (2018) describe the scheme as a way to map
biome distributions empirically (search-engine summary of the article,
not relied on).

### 2.2 Bailey's divisions, keyed on Köppen

Bailey (1980), *Description of the ecoregions of the United States*
(USDA Misc. Publ. 1391, public-domain scan on the Internet Archive, read
in full in its OCR text), splits the land into domains and divisions
and says: "Climate descriptions are based largely on Koppen's
classification, summarized in Appendix 1." Each division names its
Köppen type and its vegetation (quotes from the OCR, the scan's
spelling kept):

| Division | Köppen | Vegetation (Bailey 1980) |
| --- | --- | --- |
| 1200 Tundra | "that Koppen designated by symbol ET" | "grasses, sedges, and lichens, with willow shrubs" |
| 1300 Subarctic | "classified as Dfc by Koppen" | "a great belt of needleleaf forest, often referred to as boreal forest" |
| 2100 Warm Continental | "lies in the Dfb" | "Needleleaf and mixed needleleaf-deciduous forest" |
| 2200 Hot Continental | "classified as Dfa" | "winter deciduous forest, dominated by tall, broadlead trees" |
| 2300 Subtropical | "within the Cfa climate" | "Forest is the natural vegetation" |
| 2400 Marine | "Cfb — temperate and rainy, with warm summers" | "needleleaf forest" |
| 2500 Prairie | "not designated as a separate variety in the Koppen system" | "tall grasses" |
| 2600 Mediterranean | "Csa, a temperate rainy climate with dry, hot summers" | "hardleaved evergreen trees and shrubs called sclerophyll forest" |
| 3100 Steppe | "classified the climate as BSk" | "steppe, sometimes called shortgrass prairie, and semidesert" |
| 3200 Desert | "Koppen's B W climates" | "dry-desert … providing almost negligible ground cover" |
| 4100 Savanna | "classified the tropical wet-dry climate as Aw" | "tropical savanna" |
| 4200 Rainforest | "Af climate" | "a rainforest, or selva vegetation type" |

Bailey (1989) extends the scheme to the continents
(*Environmental Conservation* 16, 307; not read: its publisher's page
and the Forest Service's copies refused the fetch). The Wikipedia
"Biome" article lists the 1989 divisions with Köppen-Trewartha letters
(secondary, not relied on). The FAO's review of ecological zoning
(FRA 2000, Annex B, read) confirms that Bailey's domains and divisions
are climatic, "based on Köppen and Trewartha's work".

### 2.3 What Bailey does not cover

Bailey's 1980 divisions name one Köppen type each, the one found in the
United States. The map has the thirty classes of Beck et al. The rule
of § 5 extends each division to the classes that share the letters it
is keyed on, a choice of the project, not of Bailey:

- **Cs** (Csa, Csb, Csc) with Mediterranean: the s (dry summer) is
  what makes Bailey's sclerophyll forest;
- **Cfa and Cwa** with Subtropical: a hot summer (a) and a winter above
  0 °C;
- **Cfb, Cfc, Cwb, Cwc** with Marine: a temperate winter and a summer
  under 22 °C;
- **D·a and D·b** (Dsa, Dsb, Dwa, Dwb, Dfa, Dfb): the continental
  forests. Bailey splits them (Dfb warm continental, Dfa hot
  continental); the user chose one continental forest for both
  (2026-12-07);
- **D·c and D·d** with Subarctic: the boreal forest;
- **Am** with Rainforest: Bailey has no monsoon division; Am is
  Köppen's tropical forest climate with a short dry season, and Beck et
  al. class it with Af among the A forests;
- **BSh and BSk** with Steppe, **BWh and BWk** with Desert: Bailey 1980
  has only the cold steppe (BSk) and "B W"; the hot and cold variants
  share the vegetation he describes.

Bailey's Prairie has no Köppen type of its own, so it has no code; its
cells fall in Steppe or in a forest by their class. EF has no division
(Bailey's Polar domain has only Tundra and Subarctic); its land is ice
or bare (§ 5).

### 2.4 Other schemes, not taken

- **Whittaker (1975)**: biomes on a plane of annual temperature and
  precipitation. It would be a second classification of the climate,
  in conflict with Köppen's, which the map already stores; and its
  boundaries exist only as digitized polygons.
- **Holdridge (1967)**: life zones from biotemperature, precipitation
  and the PET ratio, a third classification of the same climate.
- **WWF terrestrial biomes** (Olson et al. 2001, 14 biomes): mapped
  from ecoregions drawn by experts, not from a climate rule. Its names
  confirm Bailey's formations (boreal forests/taiga, tundra,
  Mediterranean forests, woodlands and scrub, deserts and xeric
  shrublands; list read in the Wikipedia article, secondary).

## 3. Vegetated or bare

The vegetation layer (W4b) is the share of ground plants cover, 0 to 1.
The land-cover legends of MODIS give the threshold under which ground is
bare: Sulla-Menashe & Friedl (2022), *MODIS Collection 6.1 Land Cover
Type Product User Guide*, Table 3 (IGBP legend), class 16 "Barren: At
least 60% of area is non-vegetated barren (sand, rock, soil) areas with
less than 10% vegetation"; the FAO LCCS legends (Tables 8 to 10) use the
same 10 %. Class 15 "Permanent Snow and Ice" and class 17 "Water
Bodies" match the map's ice material and sea. Read in full.

The map's cover is one share per cell, so the 60 % of area of the
legend's wording is the cell itself: a land cell is bare when its cover
is under 0.1.

Bailey's desert has vegetation "providing almost negligible ground
cover": a desert is defined by its climate, not by its cover, and Mars
is a desert. The user chose that BW land stays a desert with or without
plants (2026-12-07).

## 4. Surfaces Earth lacks

The IAU's descriptor terms (Gazetteer of Planetary Nomenclature, USGS
Astrogeology for the IAU WGPSN, read) describe morphology, not origin:

- *mare*: "on Titan, large expanses of dark materials thought to be
  liquid hydrocarbons";
- *lacus*: "on Titan, a "lake" or small, dark plain with discrete,
  sharp boundaries";
- *fluctus*: "Flow terrain";
- *planitia*: "Low plain".

No descriptor exists for frost or ice plains. These terms name
features, not cells, so the map does not use them as biome names: it
names what the layers say in plain words, a hydrocarbon sea, a nitrogen
sea, a lava sea, lava flows, a regolith plain, a salt flat. The CO₂ and
N₂ frost plains need a frost layer that waits for
[#818](https://github.com/cyboooooorg/map-generator/issues/818).

Lopes et al. (2020), the geomorphological map of Titan, was not reached
(publisher login).

## 5. The rules

Decided by the user on 2026-12-07 (approach "Köppen formations with
surface overrides", the four temperate and continental forests kept
apart, the desert rule, the names). The first rule that holds gives the
code. The domain stores the code; the names live in `adapters`.

| Code | Biome | Rule | Source |
| --- | --- | --- | --- |
| 0 | none | land with no material layer | definition |
| 1 | ocean | sea, liquid water, no sea ice | IGBP 17 |
| 2 | sea ice | sea, liquid water, sea ice | W3's sea-ice field |
| 3 | hydrocarbon sea | sea, liquid hydrocarbons | IAU *mare* on Titan |
| 4 | nitrogen sea | sea, liquid nitrogen | W4b |
| 5 | lava sea | sea, liquid lava | W4b |
| 6 | ice sheet | material ice | IGBP 15 |
| 7 | salt flat | material salt | W4b |
| 8 | lava flows | material rock (young lava) | W4b, IAU *fluctus* |
| 9 | regolith plain | material regolith | W4b |
| 10 | desert | soil and class BW | Beck, Bailey 3200 |
| 11 | bare ground | soil with no vegetation layer, cover < 0.1, no class, or EF | IGBP 16 |
| 12 | tropical rainforest | Af, Am | Beck, Bailey 4200 |
| 13 | savanna | Aw | Beck, Bailey 4100 |
| 14 | steppe | BSh, BSk | Beck, Bailey 3100 |
| 15 | mediterranean scrub | Csa, Csb, Csc | Bailey 2600 |
| 16 | subtropical forest | Cfa, Cwa | Bailey 2300 |
| 17 | oceanic forest | Cfb, Cfc, Cwb, Cwc | Bailey 2400 |
| 18 | continental forest | Dsa, Dsb, Dwa, Dwb, Dfa, Dfb | Bailey 2100, 2200 |
| 19 | taiga | Dsc, Dsd, Dwc, Dwd, Dfc, Dfd | Bailey 1300 |
| 20 | tundra | ET | Beck, Bailey 1200 |
| 21 | lake | a liquid off the connected sea, checked first | study [80](80-flow-routing-and-runoff) § 8, #1298 |

Notes:

- A sea cell takes the liquid of `surface.liquid`; a sea cell of a body
  with no liquid code (none known) is 0.
- A body without a zonal climate stores only the liquid: its sea cells
  get 1 to 5, its lakes 21, its land 0.
- Sand (reserved, [#924](https://github.com/cyboooooorg/map-generator/issues/924))
  follows the soil rules until it is laid.
- The only number is 0.1, the IGBP threshold. The class codes are those
  of Beck et al.

## 6. The legacy-to-named mapping (oracle, #865)

The legacy biomes of relief and shore (mountain, snow on highland,
beach, wetland, river) have no named counterpart: the named biome
reads only climate and surface. The oracle reports their share apart.
The lakes map to 21 lake since #1298 (study
[80](80-flow-routing-and-runoff) § 8), which holds any liquid, iced
or not.
The four forests 15-18 are grouped as "temperate forests" for Forest.

| Legacy | Named |
| --- | --- |
| DeepOcean, Ocean | 1 ocean |
| SeaIce, FrozenOcean | 2 sea ice |
| HydrocarbonSea | 3 hydrocarbon sea |
| MagmaSea | 5 lava sea |
| IceCap, GlacialPlain, Snow | 6 ice sheet |
| LavaField, Volcano | 8 lava flows |
| RockyWaste, DustPlain | 9 regolith plain |
| Desert | 10 desert |
| ScorchedWaste, AshLand, AcidFlatland | 11 bare ground |
| Jungle | 12 tropical rainforest |
| Savanna | 13 savanna |
| Plain, Shrubland | 14 steppe |
| Forest | 15-18, temperate forests |
| Taiga | 19 taiga |
| Tundra | 20 tundra |
| Lake, FrozenLake, HydrocarbonLake | 21 lake (#1298) |
| Beach, Wetland, Mountain, River, AcidSea, DeepAcidSea, CausticLake, AcidRiver, AcidShore, ToxicSwamp, FreshIceFlow, CryovolcanicPlain | unmapped, share reported apart |
| GiantZone, GiantBelt, GiantStorm, GiantPolar | excluded (no surface) |

## Searched and not found

- Bailey (1989) and Bailey's Forest Service web edition (Appendix 1,
  "Koppen group and types / Ecoregion equivalents"): fetch refused.
- A published rule that extends Bailey's divisions to all thirty
  classes of Beck et al.: none found; § 2.3 is the project's.
- A published naming scheme for non-Earth surface cells: none; the IAU
  terms name features.

## Sources

- Bailey, R. G. (1980). *Description of the ecoregions of the United
  States*. USDA Forest Service, Miscellaneous Publication 1391.
  [Internet Archive](https://archive.org/details/descriptionofeco1391bail_0).
  Read in full (OCR text).
- Bailey, R. G. (1989). "Explanatory supplement to ecoregions map of
  the continents". *Environmental Conservation* 16, 307–309.
  [doi:10.1017/S0376892900009711](https://doi.org/10.1017/S0376892900009711).
  Not read.
- Beck, H. E., et al. (2023). "High-resolution (1 km) Köppen-Geiger
  maps for 1901–2099 based on constrained CMIP6 projections".
  *Scientific Data* 10, 724.
  [doi:10.1038/s41597-023-02549-6](https://doi.org/10.1038/s41597-023-02549-6).
  Table 1 read (study 48).
- FAO (2001). *FRA 2000: Global ecological zoning for the Global Forest
  Resources Assessment 2000*, Annex B.
  [Page](https://www.fao.org/4/ac632e/AC632E07.htm). Read.
- IAU WGPSN, USGS Astrogeology Science Center. *Gazetteer of Planetary
  Nomenclature: Descriptor Terms (Feature Types)*.
  [Page](https://planetarynames.wr.usgs.gov/DescriptorTerms). Read.
- Kottek, M., et al. (2006). "World map of the Köppen-Geiger climate
  classification updated". *Meteorologische Zeitschrift* 15, 259–263.
  [doi:10.1127/0941-2948/2006/0130](https://doi.org/10.1127/0941-2948/2006/0130).
  As cited by the legacy.
- Olson, D. M., et al. (2001). "Terrestrial ecoregions of the world: a
  new map of life on Earth". *BioScience* 51, 933–938. List of biomes
  read through Wikipedia's "Biome" article only.
- Sulla-Menashe, D., Friedl, M. A. (2022). *MODIS Collection 6.1 (C61)
  Land Cover Type Product User Guide*. NASA LP DAAC.
  [PDF](https://lpdaac.usgs.gov/documents/1409/MCD12_User_Guide_V61.pdf).
  Tables 3 and 8-10 read.
- Wikipedia, "Biome" (Bailey 1989 table, WWF and Whittaker lists).
  [Article](https://en.wikipedia.org/wiki/Biome). Secondary.
