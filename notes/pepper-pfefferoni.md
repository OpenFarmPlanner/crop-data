## Short Description
- `Pfefferoni` (also `Peperoni`, in this project the crop covering pointed
  mild-to-hot peppers) is `Capsicum annuum` - the same botanical species as
  sweet pepper (`Paprika`) and most garden chilies.
- `Pfefferoni`, `Peperoni`, `Paprika`, `Peperoncini`, `Chili` are largely
  regional/culinary names, not botanical ranks. The split between them is
  capsaicin content and fruit shape, bred within one species
  ([SRF Kassensturz](https://www.srf.ch/sendungen/kassensturz-espresso/services/espresso-aha/schlauer-i-d-wuche-peperoni-paprika-peperoncini-und-chili-was-ist-was),
  [capsup.at](https://www.capsup.at/blogs/news/paprika-chili-pfefferoni-pepperoni-peperoncini-hot-peppers-verschiedene-worter-mit-der-selben-bedeutung)).
- Very hot chilies from other species do exist - `Capsicum chinense`
  (Habanero), `C. baccatum` (Ají), `C. frutescens` (Tabasco) - but the
  project's `Pfefferoni` and its variety `Milder Spiral` are `C. annuum`.
- Life cycle: annual in cultivation. [NaturaDB -
  Paprika](https://www.naturadb.de/pflanzen/capsicum-annuum/) lists the plant
  as an annual and says the perennial plants are usually grown for one season
  only. Mapping question: the plant is botanically perennial, but recording it
  as perennial would trigger the planner's perennial logic (recurring harvest,
  standing time), so the cultivation cycle is used.

## Identity And Official Crop Species (Mapping Question)

The OpenFarmPlanner publish dialog offers no official crop species for
`Pfefferoni`; it only offers to suggest it as a new one. This is a mapping
question, documented here rather than decided silently.

- `Pfefferoni` is **not** a distinct botanical subspecies. It is a use/shape
  group inside `Capsicum annuum`.
- Crop-calendar logic (long early pre-cultivation, warmth requirement, growth
  duration, spacing, high nutrient demand) is essentially the same as for sweet
  pepper. The live records reflect this: `Pfefferoni` growth 75 days, harvest
  window 90 days, propagation 84 days, spacing 0.60 x 0.45 m, yield ~4 kg/m².

Recommended handling:

1. Prefer one official crop species **`Paprika` (`Capsicum annuum`)** that
   covers sweet pepper, `Pfefferoni`, and `C. annuum` chilies. Keep the
   project crop's display name `Pfefferoni` and link it to that species.
2. Do **not** create a separate official `Pfefferoni` species purely on the
   hot/sweet distinction - the planning values do not diverge enough to justify
   a parallel crop calendar.
3. If a genuinely different species is grown later (Habanero etc.), that needs
   its own crop identity because germination and season length differ.

The crop-species link cannot be set through the sync API token (it is ignored
on PATCH); this step has to be done in the OpenFarmPlanner UI.

## Sowing & Planting
- Sowing depth: about 1 cm, as stated with its source under `Germination`.

## Germination
- Optimal germination temperature: 25-28 °C; minimum: 16 °C
- Germination time: 10-20 days
- The ProSpecieRara row covers sweet and hot peppers together.
- Source: [ProSpecieRara - Angaben zur
  Pflanzenanzucht](https://cms.prospecierara.ch/assets/website/prospecierara.ch/Pflanzen/Wissen/20221214_Angaben_zur_Pflanzenzucht_by_ProSpecieRara.pdf)
  (row `Paprika, Chili`).
- Light requirement: dark germinator (`Dunkelkeimer`), sown about 1 cm deep
  ([Sativa Rheinau - Paprika und
  Peperoni](https://www.sativa-rheinau.ch/hausgarten/tipps/kulturblaetter/paprikapeperoni.html)).

## Site & Plant Health
- Light: full sun, as for sweet pepper of the same species (see
  `pepper-paprika.md`); the cultivation guidance there asks for a sunny, warm
  site.
- Water need: medium, from [NaturaDB -
  Paprika](https://www.naturadb.de/pflanzen/capsicum-annuum/) (`frisch`, for
  `Capsicum annuum`). The [Bingenheimer Saatgut Gemüsebauportal -
  Paprika](https://gemuesebauportal.bingenheimersaatgut.de/paprika) page asks
  for even watering over the whole surface and names scarce or uneven watering
  as a cause of blossom-end rot.
- Winter hardiness: not hardy; young plants should never be exposed to less
  than about 10 °C ([ProSpecieRara - Angaben zur
  Pflanzenanzucht](https://cms.prospecierara.ch/assets/website/prospecierara.ch/Pflanzen/Wissen/20221214_Angaben_zur_Pflanzenzucht_by_ProSpecieRara.pdf)).
- Pests and diseases: the [Hortipendium - Paprika
  Erwerbsanbau](https://www.hortipendium.de/Paprika_Erwerbsanbau) page names
  viruses, bacterial spot (Xanthomonas), grey mould (Botrytis), Rhizoctonia,
  and spider mites. The page covers `Capsicum annuum` peppers in general,
  sweet and hot. Local relevance depends on site and season. Structured
  catalogue links wait for crop-data issue #8.

## Crop Rotation
- Plant family: Solanaceae
- Nutrient demand: high, as documented elsewhere in this note; consistent with
  the [BUND Region Hannover - Stark-, Mittel- und Schwachzehrer im Gemüse- und
  Kräutergarten](https://bund-region-hannover.de/fileadmin/hannover/BUND_aktiv/Universum_Kleingarten/Publikationen_zum_Download/Handreichung_Stark-_Mittel-_und_Schwachzehrer.pdf)
  list.
- Rotation break: 3 years between two crops of this family on the same bed.
  The [Landwirtschaftskammer Schleswig-Holstein - Fruchtfolge im
  Garten](https://www.lksh.de/fileadmin/PDFs/Gartenbau/Fruchtfolge_im_Garten.pdf)
  sheet gives 3 years as the minimum break before the same species returns to
  a bed; no longer crop-specific break was found.

## Companion Planting

Over two irrigated seasons in India, chilli peppers grown in alternating rows with
bulb onions had lower insect infestation and higher fresh chilli yield than chilli
alone. The study distinguishes bulb onion as the companion crop without comparing sets
with seed-grown onions. [Aswathanarayanareddy et al. – Intercropping and pest infestation in irrigated chilli](https://arccjournals.com/journal/indian-journal-of-agricultural-research/ARCC2789)

A Sativa garden guide advises against pairing eggplants and peppers. In an Indian
chilli trial, eggplant was among the alternate-row treatments: all tested intercrops
had less pest infestation than sole chilli. The study did not establish the effect
on eggplant yield. A general rating for this pair remains open. [Aswathanarayanareddy et al. – Intercropping and pest infestation in irrigated chilli](https://arccjournals.com/journal/indian-journal-of-agricultural-research/ARCC2789)

### Existing garden tables

Evidence: from the [Sativa Rheinau - Paprika und
Peperoni](https://www.sativa-rheinau.ch/hausgarten/tipps/kulturblaetter/paprikapeperoni.html)
cultivation sheet (gardening guidance without reasons or trials), so the
reason is "other". The [Bayerische Gartenakademie - Mischkulturen im
Gemüsegarten, Merkblatt
2104](https://www.lwg.bayern.de/mam/cms06/gartenakademie/dateien/2104-2020.pdf)
states that neighbour effects are hard to prove; treat these entries as
gardening tradition. The sheet covers sweet and hot peppers (`Paprika und
Peperoni`).

Listed as good in these sources:
- Cabbage (`Kohl`): other.
- Cucumber (`Gurke`): other.

Listed as poor in these sources:
- Tomato: other.
- Potato (`Kartoffel`): other.

## Harvest & Use
- Pick at the full size and colour appropriate to the cultivar and use.
  Jalapeños can be picked green and Hungarian wax peppers yellow. Further
  ripening produces the cultivar’s mature colour. Clip the stem on types
  whose fruit does not separate readily. [University of Minnesota Extension – Growing peppers](https://extension.umn.edu/garden-and-home/yard-and-garden/gardening-in-minnesota/growing-peppers)

## Planning Value Derivations
- Thousand kernel weight: 7 g, the midpoint of the 6-8 g thousand kernel mass
  (125-166 seeds per gram) given by [Hortipendium - Chili
  (Erwerbsanbau)](https://www.hortipendium.de/Chili_Erwerbsanbau). The table
  covers all five cultivated `Capsicum` species together; the sweet pepper
  page gives the same range.

- Harvest duration review (2026-12-03): Repeated picking of one planting from
  August until the first cold nights, as for sweet pepper (see `pepper-paprika.md`). 90 days, inferred by analogy.
- No structured values are set from this note. The live `Pfefferoni` records
  already carry a complete field set; only the official crop-species link is
  open.

## Sources
- [Aswathanarayanareddy et al. – Intercropping and pest infestation in irrigated chilli](https://arccjournals.com/journal/indian-journal-of-agricultural-research/ARCC2789)
- [University of Minnesota Extension – Growing peppers](https://extension.umn.edu/garden-and-home/yard-and-garden/gardening-in-minnesota/growing-peppers)
- [Hortipendium - Chili (Erwerbsanbau)](https://www.hortipendium.de/Chili_Erwerbsanbau)
- [NaturaDB - Paprika](https://www.naturadb.de/pflanzen/capsicum-annuum/)
- [Bayerische Gartenakademie - Mischkulturen im Gemüsegarten, Merkblatt 2104](https://www.lwg.bayern.de/mam/cms06/gartenakademie/dateien/2104-2020.pdf)
- [Sativa Rheinau - Paprika und Peperoni](https://www.sativa-rheinau.ch/hausgarten/tipps/kulturblaetter/paprikapeperoni.html)
- [Bingenheimer Saatgut Gemüsebauportal - Paprika](https://gemuesebauportal.bingenheimersaatgut.de/paprika)
- [Hortipendium - Paprika Erwerbsanbau](https://www.hortipendium.de/Paprika_Erwerbsanbau)
- [SRF Kassensturz - Peperoni, Paprika, Peperoncini und Chili](https://www.srf.ch/sendungen/kassensturz-espresso/services/espresso-aha/schlauer-i-d-wuche-peperoni-paprika-peperoncini-und-chili-was-ist-was)
- [capsup.at - Paprika, Chili, Pfefferoni ... verschiedene Wörter](https://www.capsup.at/blogs/news/paprika-chili-pfefferoni-pepperoni-peperoncini-hot-peppers-verschiedene-worter-mit-der-selben-bedeutung)
- [Wikipedia - Liste der Paprika- und Chilisorten](https://de.wikipedia.org/wiki/Liste_der_Paprika-_und_Chilisorten)

## Research Status
- Verified the harvest stage for green and coloured peppers (2026-12-12).
- Researched on: 2026-09-04
- General crop note exists: not applicable (this is the general crop note)
- Open source conflicts: none botanical; the naming is regional.
- Open mapping questions: which official OpenFarmPlanner crop species
  `Pfefferoni` should link to. Recommendation: a single `Paprika`
  (`Capsicum annuum`) species. Needs a UI decision; not syncable via token.
- Harvest duration reviewed on 2026-12-03 (added: 90 days; see
  `docs/harvest-duration-audit.md`).
- Germination added on 2026-12-03.
- Companion planting added on 2026-12-03 from the Sativa pepper sheet.
- Crop rotation section added on 2026-12-03.
- Site and plant health section added on 2026-12-03 from statements already in
  this note; open items are marked in the section.
- Water need added on 2026-12-03 from NaturaDB.
- Thousand kernel weight added on 2026-12-03 from Hortipendium commercial
  cultivation data.
- Life cycle added on 2026-12-03.
- Harvest duration set to open on 2026-12-08: the earlier value was estimated
  or read off a calendar season, not taken from a source for one planting.
- Public-readiness: identity clarified; the structured record is already
  complete, only the crop-species link is open.
