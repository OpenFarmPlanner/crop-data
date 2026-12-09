# Variety Batch December 2026 (ReinSaat Seed List)

Research session of 2026-12-09: a market garden's seed list, mostly organic
seed from [ReinSaat](https://www.reinsaat.at/), was researched variety by
variety. This document records the method, how seed-list names were mapped
to notes, and which names stayed unresolved. It contains no farm data and no
seed quantities.

## Method

- **ReinSaat first.** Each variety was looked up in the ReinSaat online shop
  (German pages, December 2026). The product page gives a description, the
  thousand kernel weight of the current seed lot, a cultivation calendar in
  half-month steps, and often group-level cultivation notes (spacing, sowing
  depth, germination temperature). Descriptions were paraphrased, never
  copied.
- **Other suppliers second.** Varieties that ReinSaat does not sell were taken
  from [Bingenheimer Saatgut](https://www.bingenheimersaatgut.de/) or
  [Sativa](https://www.sativa.bio/), and in two cases from a retailer's copy
  of the supplier text when the supplier page was gone.
- **General crop notes.** Crops without a general note got one, built from
  the repository's usual sources: Hortipendium home-garden and commercial
  pages, Sativa Rheinau cultivation sheets, the ProSpecieRara germination
  table, the BUND companion table, the BUND Hannover nutrient-demand list,
  the Landwirtschaftskammer Schleswig-Holstein rotation sheet and the DüV
  yield table.
- **Harvest window versus harvest duration.** The ReinSaat `Ernte` chart is
  recorded only as the harvest window (`Erntefenster`, calendar, regional).
  A harvest duration is recorded only where a source gives it for one
  planting, mainly the Hortipendium home-garden tables; otherwise it stays
  open (rule of 2026-12-08). Where ReinSaat writes `langes Erntefenster` in a
  variety description, this means that one planting stays harvestable for a
  long time. It is recorded as a qualitative hint on the harvest duration,
  without a number, and never as the planner's harvest window.
- **Inheritance.** A blank variety value inherits the general crop's value in
  the planner. Where an inherited value would not fit (for example the giant
  kohlrabi `Superschmelz` or bush beans with a long picking period), the
  note says so.
- **Group-level data.** ReinSaat shows the same cultivation notes, and often
  the same calendar, for all varieties of a group. Such data are labelled as
  group guidance in the variety notes, not as variety traits.
- **Seed type.** ReinSaat describes its range as open-pollinated, and no
  ReinSaat product page mentions F1 hybrids; ReinSaat varieties are recorded
  as open-pollinated on that basis. Bingenheimer states the same for its
  range on every page, but one database lists a Bingenheimer variety as F1;
  Bingenheimer and Sativa varieties are therefore left blank unless the
  product page itself states the seed type.

## Identity Decisions

- `Piro` and `Bijella` are oak-leaf lettuces (`Lactuca sativa var. crispa`)
  and go to leaf lettuce, not head lettuce.
- `Little Gem` is a romaine (`var. longifolia`), not a head lettuce.
- `Grazer Krauthäuptel 2` and the batavia `Maravilla de Verano` are kept under
  iceberg lettuce, as ReinSaat groups them; whether batavia needs its own crop
  is open.
- `Filderkraut` is a pointed cabbage (ReinSaat files it under `Spitzkraut`),
  not a white cabbage.
- `Ishikura Long White` is a bunching onion (`Allium fistulosum`), not a leek.
- `Black Turtle` is a black dry bean. It is filed under the dry-bean crop
  `kidney-bean.md` as a stopgap; the crop name does not fit (open question).
- `Rainbow` chard (Bingenheimer) is a mixture of four varieties.
- `Auslese Sommer` (Sativa, `SAT 23`) is now sold as `Fabio (SAT 23)`.
- `Rossa di Verona`: ReinSaat sells two selections (`Pasqualino` and `Romeo`)
  with different maturity; the note covers both until the selection is known.
- `Uchiki Kuri` is kept separate from `Hokkaido Orange`; the Hokkaido note
  lists it as a synonym, which should be revisited.
- Type-named products without a variety name (`Zuckerhut`, `Winterpostelein`,
  `Hirschhornwegerich`, `Rucola selvatica`, `Kultursauerampfer`, `Mizuna`,
  `Mibuna`, `Tatsoi`, `Dill`, `Kapuzinerkresse`) are documented in the
  general crop note only.

## Seed-List Names And Notes

| Seed-list name | Note | Source |
| --- | --- | --- |
| Bijella, Piro, Salad Bowl, Catalogna | `leaf-lettuce-*.md` (new general `leaf-lettuce.md`) | ReinSaat |
| Lucinde, Larissa | `head-lettuce-*.md` | ReinSaat |
| Little Gem, Forellenschluß | `romaine-lettuce-*.md` (new general) | ReinSaat |
| Mythos, Grazer Krauthäuptel 2, Maravilla de Verano | `iceberg-lettuce-*.md` (new general) | ReinSaat |
| Fuyumi, Hiromi | `chinese-cabbage-*.md` | ReinSaat |
| Endivien Bubikopf 2 | `endive-bubikopf-2.md` | ReinSaat |
| Zuckerhut | `sugarloaf-chicory.md` (new general) | ReinSaat |
| Radicchio Treviso 206 TT, Rossa di Verona | `radicchio-*.md` | ReinSaat |
| Catalogna Puntarelle di Galatina/Medusa | `puntarelle-galatina-medusa.md` | ReinSaat |
| Feldsalat Vit | `corn-salad-vit.md` (existing) | ReinSaat |
| Winterpostelein, Hirschhornwegerich, Rucola selvatica, Kultursauerampfer | `winter-purslane.md`, `buckshorn-plantain.md`, `wild-rocket.md`, `sorrel.md` (new generals) | ReinSaat |
| Noriko, Rocco, Blaro, Superschmelz | `kohlrabi-*.md` | ReinSaat |
| Auslese Sommer | `kohlrabi-fabio.md` | Sativa |
| Stangensellerie Tall Utah | `celery-tall-utah-52-70.md` | ReinSaat |
| Fenchel Lorenzo | `florence-fennel-lorenzo.md` | ReinSaat |
| Mangold Jessica, Lucullus, Magenta Sunset | `swiss-chard-*.md` | ReinSaat |
| Mangold Rainbow | `swiss-chard-rainbow.md` | Bingenheimer |
| Spinat Butterflay | `spinach-butterflay.md` | ReinSaat |
| Kletternder Spinat aus dem Kaukasus | `caucasian-spinach.md` (new general) | RHS, Fedco |
| Garnet Giant | `mustard-greens-garnet-giant.md` | ReinSaat |
| Grün im Schnee | `mustard-greens-green-in-snow.md` (existing) | ReinSaat |
| Mizuna, Mibuna, Tatsoi | `mizuna.md`, `mibuna.md`, `tatsoi.md` (new generals) | ReinSaat |
| Namenia | `turnip-greens-namenia.md` (new general `turnip-greens.md`) | ReinSaat |
| Pak Choi White Celery Mustard | `pak-choi-white-celery-mustard.md` | ReinSaat |
| Pak Choi Yorokobi | `pak-choi-yorokobi.md` | Bingenheimer |
| Buschbohnen Domino, Purple Queen, Faraday, Elmoro | `bush-bean-*.md` | ReinSaat |
| Stangenbohnen Kipfler Justi, Helda | `pole-bean-*.md` (new general `pole-bean.md`) | ReinSaat |
| Canadian Wonder, Black Turtle | `kidney-bean-*.md` | ReinSaat |
| Gemüsesoja Hokkai Green | `soybean-hokkai-green.md` (new general `soybean.md`) | Sativa, Bingenheimer text |
| Zuckererbse Norli | `sugar-pea-norli.md` | ReinSaat |
| Mairübe Blanc globe à collet violet | `turnip-blanc-globe-a-collet-violet.md` (new general `turnip.md`) | ReinSaat |
| Rettich Wiener Runder Kohlschwarzer, Münchner Bier | `large-radish-*.md` | ReinSaat |
| Zuckermais Tramunt, Damaun | `sweet-corn-*.md` | ReinSaat |
| Brokkoli Calinaro | `broccoli-calinaro.md` (new general `broccoli.md`) | Bingenheimer |
| Karfiol Tabiro | `cauliflower-tabiro.md` | ReinSaat |
| Grünkohl Rosco, Westlandse Winter | `curly-kale-*.md` | ReinSaat |
| Grünkohl Winter Red | `siberian-kale-winter-red.md` (existing) | ReinSaat |
| Rosenkohl Groninger | `brussels-sprouts-groninger.md` | ReinSaat |
| Rotkohl Granat, Rotkraut Rosamund | `red-cabbage-*.md` (new general) | ReinSaat |
| Spitzkohl Eersteling, Weißkraut Filderkraut | `pointed-cabbage-*.md` (new general) | Bingenheimer, ReinSaat |
| Weißkraut Türkis, Braunschweiger | `white-cabbage-*.md` | ReinSaat |
| Karotte Mirella, Nantaise 2/Milan, Rodelika | `carrot-*.md` | ReinSaat |
| Wurzelpetersilie Kinsky, Osborne | `parsley-root-*.md` | ReinSaat, Bingenheimer |
| Pastinake Aspra | `parsnip-aspra.md` | ReinSaat |
| Rote Rüben Forono, Karmazyn, Rote Kugel 2 | `beetroot-*.md` | ReinSaat |
| Tonda di Chioggia | `beetroot-chioggia.md` (existing) | ReinSaat |
| Porree Blaugrüner Herbst | `leek-blaugruener-herbst.md` (existing) | ReinSaat |
| Ishikura Long White | `spring-onion-ishikura-long-white.md` | ReinSaat |
| Kürbis Hokkaido Orange | `pumpkin-hokkaido.md` (existing) | ReinSaat |
| Kürbis Uchiki Kuri, Solor, Longue de Nice, Langer von Neapel, Gele Centenaar | `pumpkin-*.md` | ReinSaat |
| Zucchini Gold Rush, Cocozelle de Tripolis, Zuboda | `zucchini-*.md` | ReinSaat |
| Zucchini Solara | `zucchini-solara.md` | Bingenheimer |
| Auberginen Tarim (listed as long type), Cesky Rany, Luiza | `eggplant-*.md` | ReinSaat (Luiza via a retailer copy) |
| Gurke Marketmore, Shintokiwa, Saiko | `snake-cucumber-*.md` | ReinSaat |
| 21 tomato varieties | `salad-tomato-*.md`, `cherry-tomato-*.md`, `beefsteak-tomato-*.md` | ReinSaat |
| Tomate Sonnenherz | `beefsteak-tomato-sonnenherz.md` | Sativa |
| Petersilie Einfache Schnitt 3 | `flat-leaf-parsley-einfache-schnitt-3.md` | ReinSaat |
| Blattkoriander Thai | `coriander-blattkoriander-thai.md` | ReinSaat |
| Schnittlauch grobröhrig | `chives-broad-leaf.md` | ReinSaat |
| Basilikum Genovese, Thai Basilikum | `basil-*.md` (new general `basil.md`) | ReinSaat |
| Dill, Kapuzinerkresse | `dill.md`, `nasturtium.md` (new generals) | ReinSaat |
| Artemisia annua | `sweet-wormwood.md` (new general) | NaturaDB |
| Flowers | `cornflower.md`, `zinnia.md`, `valerian.md`, `morning-glory.md`, `moss-rose.md`, `snapdragon.md`, `blue-flax.md`, `nigella.md`, `globe-amaranth.md`, `celosia.md`, `ornamental-poppy.md`, `verbena.md`, `jacobs-ladder.md`, `california-poppy.md`, `nemesia.md`, `painted-daisy.md`, `coreopsis.md` | ReinSaat |
| Silphie durchwachsen | `cup-plant.md` (new general) | TFZ Bayern |

## Unresolved Names

No note was written for these names because the identity is unclear. Most
look like own-saved seed or generic shop names:

- Pole bean `von Harald`; zucchini `Ägypten`; eggplant `asiatischer Typ`
  (possibly another Asian type like `Tarim`); cucumbers `Rumänische Gurke`
  and `Russische Gurke`.
- Tomatoes `Orange Salattomate`, `Rote große Cocktail`, `Aroma Cocktail`,
  `Aroma selbstgezogen`, `Osttiroler` (own-saved and field), `Indian Red`,
  `Ungarische Cocktail` and `Gelbe Runde`. `Liguna` in seed lists is assumed
  to mean `Liguria`.
- Basil: own-saved mixes; `Basilikum Marseille` (Baumaux; the product could
  not be confirmed, and several French types share the name);
  `Zitronenbasilikum` (ReinSaat sells two lemon basils).
- `Majoran` (ReinSaat sells two marjorams; the general `marjoram.md` exists),
  `Bohnenkraut einjährig` (type-named product; the general
  `summer-savory.md` exists).
- Flowers `Tagetes groß, zweifärbig` (not a ReinSaat product; species open),
  `Kanadischer Mohn` (species unknown), `Königskerze` (ReinSaat sells four
  `Verbascum` species), `Strohblume gelb` (the general `strawflower.md`
  exists; variety unknown).

## Follow-Up

- Species proposals may be needed for leaf lettuce (`Pflücksalat`),
  Caucasian spinach, cup plant, valerian, perennial flax, celosia, Jacob's
  ladder, nemesia, painted daisy and others; check the live library first.
- Plant families missing from the planner list: Plantaginaceae,
  Papaveraceae, Convolvulaceae, Portulacaceae, Linaceae, Ranunculaceae,
  Verbenaceae, Polemoniaceae, Scrophulariaceae.
- Companion pairs in the new general notes are not yet mirrored in the
  partner notes.
