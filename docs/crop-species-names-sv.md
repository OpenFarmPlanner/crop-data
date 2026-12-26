# Crop Species Names: Swedish

Phase 1 reference for [issue #36](https://github.com/OpenFarmPlanner/crop-data/issues/36).
The [reference table](../data/crop-species-names-sv.csv) contains one `sv` row
per existing crop identity, with the same columns as the
[it/pt/nl table](crop-species-names-it-pt-nl.md#how-to-read-the-reference-table).
It is research, not a record of database writes or authorization to make them.

## Coverage

The table covers all **318 published crop identities** of the catalogue read
on 2026-12-26, following every pagination link. It has 316 Swedish names, two
documented scientific display labels and 140 search aliases. No Swedish
translation existed in the catalogue at that date.

A Swedish speaker has not yet checked the names. See
[Rows For A Swedish Speaker](#rows-for-a-swedish-speaker).

| Crop identity | Scientific display label | Reason |
| --- | --- | --- |
| Arracacha | Arracacia xanthorrhiza | No Swedish name in EPPO, the GBIF-hosted lists or the Swedish EU food nomenclature |
| Surinamspinat | Talinum fruticosum | As above; bärnstensvippa is a different species (*Talinum paniculatum*) |

## Language Rules

- `sv` means the usual names in Sweden (sv-SE). There is no `sv-FI` entry and
  no regional display key. Finland Swedish evidence (the bean list of
  [Ruokavirasto](https://www.ruokavirasto.fi/globalassets/tietoa-meista/asiointi/oppaat-ja-lomakkeet/yritykset/elintarvikeala/pakkausmerkinnat/luettelo_pavuista_ja_niiden_suositelluista_keittoajoista_1.pdf))
  is used only where it names the same crop.
- Names start with a capital letter and use the singular, except where Swedish
  has an established plural name (Röda vinbär, Svarta vinbär, Strandkämpar).

## Sources

1. [SKUD cultivar classification](https://movium.slu.se/media/4t2bgtrb/skud-del2-web.pdf)
   (Aldén and Ryman, published by SLU) names cultivar groups. It separates use
   forms that share one botanical name, such as lettuce, chicory, beet and
   cabbage types.
2. The Swedish Board of Agriculture's
   [list of vegetable genera and species](https://jordbruksverket.se/download/18.f254faf170c30ee8cf71b19/1583945177348/Slakten-och-arter-av-gronsaksvaxter-tom-30-juni.pdf).
3. The Swedish text of
   [Regulation (EC) No 396/2005, Annex I](https://publications.europa.eu/resource/cellar/14d3796e-a61a-11f1-b25c-01aa75ed71a1.0023.02/DOC_1),
   parts A and B, consolidated 2026-08-19.
4. Dyntaxa and GRIN Taxonomy names, read through [GBIF](https://www.gbif.org/),
   and the [EPPO Global Database](https://gd.eppo.int/), by scientific name.
5. Swedish seed suppliers, mainly [Nelson Garden](https://www.nelsongarden.se/)
   and [Lindbloms](https://www.lindbloms.se/), for trade forms.

The SKUD web database was not queried because its site excludes automated AI
access. Wikipedia and Wikidata were not used as evidence, and no name comes
from machine translation.

## Naming Decisions

- **Everyday word before botanical name.** Where the botanical lists prefer a
  wild-plant or technical name, the crop word is displayed and the other name
  is an alias: Timjan (Kryddtimjan), Sötpotatis (Batat), Vattenkrasse
  (Källfräne), Pak choi (Sellerikål), Romansallat (Bindsallat).
- **Chicory and endive.** Chicorée is Cikoriasallat, Radicchio is Rosensallat,
  Zuckerhut is Sockertoppssallat and Wegwarte is Cikoria. Endivesallat means
  forced witloof, not endive; endive is Endiv.
- **Beans.** Buskböna and Störböna describe the growth habit, Brytböna the
  green-pod use form.
- **Fennel.** Bare Fänkål names both forms, so it is an alias on Sötfänkål and
  on Kryddfänkål.
- **Cucumbers.** Schlangengurke is Slanggurka, Einlegegurke is Druvgurka and
  Snackgurke is Minigurka.
- **Rucola and Salatrauke** are two records for one botanical identity. They
  get Rucola and Senapskål; the duplicate suspect stays open.
- **Kohlröschen** is Blomsterkål in the EU nomenclature and at a Swedish
  supplier. Rosettkål can also mean tatsoi and is an alias on both records.
- **Rauweizen** is Engelskt vete. Dyntaxa uses emmervete for the whole species
  *Triticum turgidum*, but that name belongs to the separate Emmer record.
- **Nigersaat** is Nigerfrö. The older botanical-list name contains a racial
  slur. It is excluded from names, aliases and the candidates column.

## Rows For A Swedish Speaker

These rows have a source, but the fit to the crop or to everyday use is less
certain than for the rest:

| Crop identity | Selected name | Question |
| --- | --- | --- |
| Soßentomate | Plommontomat | Names the fruit shape; is there a usual word for sauce tomatoes? |
| Galizischer Kohl | Foderkål | Official name of the botanical group, but it suggests fodder use |
| Pfefferoni | Peperoni | Recommended by the [Swedish language council](https://frageladan.isof.se/faqs/15954); is Feferoni more usual for the pickled pepper? |
| Schnittkohl | Sibirisk bladraps | SKUD and EU name; is another name used in the seed trade? |
| Stielmus | Majrovsblast | EU food name; is it used for the crop? |
| Kohlröschen | Blomsterkål | Can it be confused with blomkål? |
| Skabiose | Fältvädd | Also names one wild species |
| Feldsalat | Vintersallat | Or Vårsallat or Mâchesallat in shops? |
| Wasserspinat | Sallatsipomea | GRIN name; is another name used in food shops? |
| Knollenziest | Korogi | Is it known under this name? |

## Phase 2 Handoff

Swedish must be enabled in the deployed application first
([planner#2895](https://github.com/OpenFarmPlanner/planner/pull/2895)). Then
follow [`PHASE2_SPECIES_PROMPT.md`](../PHASE2_SPECIES_PROMPT.md): read a fresh
catalogue, build the plan with `--enabled-languages sv`, show the full diff and
wait for explicit approval.

```sh
python3 -I scripts/plan_species_translations.py \
  --snapshot sync-private/catalogue.json --enabled-languages sv \
  --out sync-private/plan-sv.json
```

Rows match by German name **and** scientific name. The rename of
Schlangengurke planned in
[issue #34](https://github.com/OpenFarmPlanner/crop-data/issues/34) therefore
needs the same change in the `german_name` column of both name tables. Until
then the script stops with a coverage error. The Swedish name does not change.
