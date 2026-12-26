# Plant-family Names

The [reference data](../data/plant-family-names.csv) records all 16 existing
family identities in the seven current application languages and in Swedish,
which is planned with planner#2895. German and English labels
are preserved. The table below supplies the 96 other language labels; it does
not change botanical identities, crop memberships or rotation values.

Research status is separate from live deployment. Each row records its direct
source and selection rationale. `preserve` means an existing approved label,
`reviewed` means a sourced vernacular recommendation, and `scientific-label`
means an intentionally retained scientific name.

| Botanical identity | French | Spanish | Italian | Portuguese | Dutch | Swedish |
| --- | --- | --- | --- | --- | --- | --- |
| Amaranthaceae | Amarantacées | Amarantáceas | Amarantacee | Amarantáceas | Amarantenfamilie | Amarantväxter |
| Amaryllidaceae | Amaryllidacées | Amarilidáceas | Amarillidacee | Amarilidáceas | Narcisfamilie | Amaryllisväxter |
| Apiaceae | Ombellifères | Umbelíferas | Apiacee | Apiáceas | Schermbloemenfamilie | Flockblommiga |
| Asteraceae | Composées | Compuestas | Asteracee | Asteráceas | Asterfamilie | Korgblommiga |
| Boraginaceae | Borraginacées | Boragináceas | Boraginacee | Boragináceas | Ruwbladigenfamilie | Strävbladiga |
| Brassicaceae | Crucifères | Crucíferas | Brassicacee | Brassicáceas | Kruisbloemenfamilie | Korsblommiga |
| Caprifoliaceae | Caprifoliacées | Caprifoliáceas | Caprifogliacee | Caprifoliáceas | Kamperfoeliefamilie | Kaprifolväxter |
| Cucurbitaceae | Cucurbitacées | Cucurbitáceas | Cucurbitacee | Cucurbitáceas | Komkommerfamilie | Gurkväxter |
| Fabaceae | Légumineuses | Leguminosas | Fabacee | Leguminosas | Vlinderbloemenfamilie | Ärtväxter |
| Lamiaceae | Labiatacées | Labiadas | Labiate | Lamiáceas | Lipbloemenfamilie | Kransblommiga |
| Malvaceae | Malvacées | Malváceas | Malvacee | Malváceas | Kaasjeskruidfamilie | Malvaväxter |
| Montiaceae | Montiacées | Montiáceas | Montiacee | Montiaceae | Bronkruidfamilie | Källörtsväxter |
| Poaceae | Graminées | Gramíneas | Graminacee | Poáceas | Grassenfamilie | Gräs |
| Polygonaceae | Polygonacées | Poligonáceas | Poligonacee | Poligonáceas | Duizendknoopfamilie | Slideväxter |
| Solanaceae | Solanacées | Solanáceas | Solanacee | Solanáceas | Nachtschadefamilie | Potatisväxter |
| Tropaeolaceae | Tropaeolacées | Tropeoláceas | Tropeolacee | Tropeoláceas | Klimkersfamilie | Krasseväxter |

The Portuguese Montiaceae label intentionally uses the scientific family name.
A verified Portugal-standard vernacular form was not established; inventing a
Portuguese suffix would not improve accuracy. This is not an English label or
an English fallback, but it is not counted as a verified native common name.
The Italian Montiacee is attested in an Italian botanical identification guide.

## Evidence and scope

The [UPOV multilingual family index](https://www.upov.int/edocs/mdocs/upov/es/caj_48/caj_48_4_annex_i.pdf)
supplies French and Spanish names for 15 families. It includes established
alternative labels such as Ombellifères, Crucifères and Légumineuses. Its old
family circumscription is not adopted: names do not authorize moving crops.
Montiaceae is checked separately against the
[French botanical society nomenclature](https://www.sbco.fr/Evaxiana/Evaxiana09.pdf)
and a [University of Córdoba botanical publication](https://www.uco.es/servicios/ucopress/kfile.php?filePath=L3Zhci93d3cvZGF0YS9rYWxhbW8vZmlsZXMvYm9vay82NTUvZnJvbnQucGRm).

The [Naktuinbouw Dutch standard names list](https://www.naktuinbouw.nl/download?id=d3YxM1FhakZ1SmxsL3p3ejI3Qk5vT2FYeFBPTDhBPT0%3D)
establishes all 16 Dutch labels. Italian wording is checked against the
[Olivetti botanical family-name list](https://www.dizionario-italiano.it/dizionario-italiano.php?lemma=ACEA100),
[Treccani Labiate](https://www.treccani.it/enciclopedia/labiate_%28Enciclopedia-Italiana%29/),
[Treccani Tropeolacee](https://www.treccani.it/vocabolario/tropeolacee/),
[ARPA Puglia Graminacee](https://www.arpa.puglia.it/pagina3421_graminacee.html),
[ARPA Lazio Polygonaceae](https://www.arpalazio.it/documents/20124/69790/Guida_Fot_Piante.pdf)
and [the Italian Montiacee identification entry](https://www.riconoscerelepiante.it/3659/lewisia-cotyledon-levisia.html).
Portuguese rows link the applicable government agricultural guides,
Flora de Portugal, Portuguese dictionaries or botanical teaching materials.
Names are factual nomenclature; no source descriptions are copied.

Swedish labels are listed in Dyntaxa, read through
[GBIF](https://www.gbif.org/dataset/de8934f4-a136-481c-a87a-b0b202b80a31).
Where Dyntaxa prefers a newer name but lists the established one as an
equivalent, the established one is used, for example Korsblommiga instead of
Kålväxter, which growers also use for cabbage crops only. Several labels are
also in the
[Svensk Botanik family list](https://svenskbotanik.se/wp-content/uploads/2025/04/2-familjelista-uppdaterad-250303.pdf).

## Phase 2

The translation action from
[planner PR #1147](https://github.com/OpenFarmPlanner/planner/pull/1147)
ships in [planner v1.171.0](https://github.com/OpenFarmPlanner/planner/releases/tag/v1.171.0).
It provides the supported write path:
`PATCH /plant-families/{botanical_name}/translations/`, with a translations map.
It requires an administrator using a write-scoped dedicated catalogue token or
an authorized admin session. Project tokens cannot write family names.

Before each PATCH, compare a fresh GET with the reviewed before-image. Send only
the labels that are new in the target environment and preserve all omitted
labels. Send Swedish only when the deployed release supports it. Read back all
languages, compare family identity and rotation values, and confirm a
repeat plan has no changes. Do not use SQL, seed edits or data migrations for
this backfill. Private IDs, credentials and operational logs stay in ignored
`sync-private/`.
