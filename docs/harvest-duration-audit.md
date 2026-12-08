# Harvest Duration Audit (2026-12)

The harvest duration must describe **one planting**: from its first usable
harvest to its last harvest of acceptable quality (see "Harvest Duration Means
One Planting" in [`rules/crop-research.md`](rules/crop-research.md)). Several
notes derived it instead from a calendar harvest season ("harvest July to
October") taken from seed catalogues such as
[ReinSaat](https://www.reinsaat.at/) or from harvest charts. Such ranges span
successive sowings and early and late varieties, so they overstate the
window.

This audit lists every note's current value, the harvest logic it should
follow, and a verdict. Variety notes follow their general crop unless noted.

Verdicts:

- **ok**: derived from the harvest logic of one planting, or from a source
  that states a per-planting duration.
- **plausible, recheck source**: the logic of one planting can genuinely span
  most of the season (repeated picking until frost, field storage over
  winter), but the value was read off a calendar season. Keep until a
  per-planting source or an explicit derivation replaces it.
- **wrong basis, re-research**: a calendar season or an unsourced stored value
  was converted to days for a crop whose single planting is harvestable for
  a much shorter time.
- **gap**: no value documented.

## Results

| Note | Value (days) | Harvest logic | Verdict | Reason |
|---|---|---|---|---|
| bush-bean | 11 | repeated picking | ok | [LWG Bayern](https://www.lwg.bayern.de/gartenakademie/gartendokumente/infoschriften/064339/index.php) gives 8-14 days per sowing. |
| shelling-pea | 21 | repeated picking | ok | Source gives 2-3 weeks of picking per sowing. |
| sugar-pea | none -> 21 | repeated picking | filled 2026-12-03 |  |
| fava-bean | 21 | repeated picking | ok | Inferred per sowing, documented. |
| kidney-bean | 60 -> 14 | single harvest (dry beans) | fixed 2026-12-03 | Unsourced stored value; dry beans are lifted within a few weeks. |
| head-lettuce | 7 | single harvest | ok | |
| pak-choi | 10 | single harvest | ok | |
| endive | 18 | single harvest | ok | |
| radicchio | 30 -> 21 | two to three harvest passes | fixed 2026-12-03 | FiBL: two to three passes per planting are normal. |
| puntarelle | 30 -> 14 | single harvest | fixed 2026-12-03 | Copied from a stored value without a source. |
| corn-salad | 60 -> 30 | single cut or field storage over winter | fixed 2026-12-03 | Inferred; autumn sowings stand in the bed over winter, summer sowings bolt quickly. |
| corn-salad (Vit) | 90 | field storage over winter | plausible, justified 2026-12-03 | Read off an October-to-March harvest chart spanning sowings. |
| spinach | 21 | single or repeated cut | ok | Short before bolting. |
| swiss-chard | 120 | repeated cutting until frost | plausible, justified 2026-12-03 | One planting is cut until frost, but no source gives the length. |
| mustard-greens | 90 -> 45 | repeated cutting | fixed 2026-12-03 | Inferred without a per-planting source; bolting limits spring sowings. |
| siberian-kale | 120 | repeated cutting over winter | plausible, justified 2026-12-03 | Taken from a November-to-March category range on [ReinSaat](https://www.reinsaat.at/shop/DE/kohlgewaechse/gruenkohl_schnittkohl/). |
| curly-kale | 150 | repeated picking over winter | plausible, justified 2026-12-03 | Calendar-derived; one planting is picked through winter. |
| brussels-sprouts | 60 | repeated picking | plausible, justified 2026-12-03 | Calendar-derived. Saxon cultivation guidance reportedly gives about 2.5 months per maturity group; not yet verified. |
| flowersprout | 60 | repeated picking | plausible, justified 2026-12-03 | Calendar-derived from one variety's October-November period. |
| white-cabbage | 45 -> 21 | single harvest | fixed 2026-12-03 | Unsourced stored value. |
| savoy-cabbage | 60 -> 30 | single harvest | fixed 2026-12-03 | Unsourced stored value. |
| kohlrabi | 14 | single harvest | ok | |
| florence-fennel | 14 | single harvest | ok | [Hortipendium](https://www.hortipendium.de/Knollenfenchel_im_Hausgarten) gives 14-17 days per sowing. |
| celery | 21 | single harvest | ok | Inferred per planting, documented. |
| celeriac | 28 | field storage until frost | ok | Inferred per planting, documented. |
| beetroot | 30 | single harvest, some field holding | ok | Inferred per sowing. |
| rutabaga | 60 | field storage | plausible, justified 2026-12-03 | Calendar-derived (October-November). |
| parsley-root | 60 | field storage | plausible, justified 2026-12-03 | Calendar-derived (October-December). |
| potato | 30 | single lift | ok | Inferred per planting. |
| leek | 90 | field storage | plausible, justified 2026-12-03 | Compromise between summer and winter types. |
| leek (Krypton) | 45 | field storage, summer type | plausible, justified 2026-12-03 | Read off a mid-July-to-August catalogue range. |
| leek (Pluston) | 180 | field storage over winter | plausible, justified 2026-12-03 | October-to-April range of a winter type. |
| spring-onion | 30 | single pull | ok | Inferred. |
| chives | 180 -> none | perennial, repeated cutting | fixed 2026-12-03 | Replaced by the recurring harvest period `04-01/10-31`. |
| coriander | 60 -> 14 | usually one cut | fixed 2026-12-03 | Commercial guidance: weekly sowings, mostly one cut because it bolts. |
| curly-parsley | 84 | repeated cutting | ok | Derived from cut intervals. |
| flat-leaf-parsley | 70 | repeated cutting | ok | Derived from cut intervals. |
| leaf-parsley | 105 | repeated cutting | ok | Derived from cut intervals. |
| summer-savory | 90 | repeated cutting | plausible, justified 2026-12-03 | One planting cut July to September; aroma drops after flowering. |
| beefsteak-tomato | 70 | repeated picking until frost | plausible, justified 2026-12-03 | One planting is picked until frost; value read off the season. |
| cherry-tomato | 80 | repeated picking until frost | plausible, justified 2026-12-03 | As above. |
| salad-tomato | 70 | repeated picking until frost | plausible, justified 2026-12-03 | As above. |
| sauce-tomato | 60 | repeated picking until frost | plausible, justified 2026-12-03 | As above. |
| pepper-paprika | 90 | repeated picking until frost | plausible, justified 2026-12-03 | August-to-October season of one planting. |
| pepper-chili | 100 | repeated picking until frost | plausible, justified 2026-12-03 | As above. |
| pepper-pfefferoni | none -> 90 | repeated picking | filled 2026-12-03 |  |
| eggplant | none -> 75 | repeated picking | filled 2026-12-03 | Variety note uses 75 days. |
| pickling-cucumber | 45 -> 75 | repeated picking | fixed 2026-12-03 | LWG trial: 23 picks over 92 days from one planting; the old value was too short. |
| snake-cucumber | 60 | repeated picking | plausible, justified 2026-12-03 | Conservative per-planting value, documented. |
| snake-cucumber (Arola) | 75 -> 60 | repeated picking | fixed 2026-12-03 | Lengthened from a "harvest into autumn" remark. |
| melon | 28 | repeated picking | ok | Inferred per planting. |
| pumpkin | 28 | one or two passes | ok | Inferred per planting. |
| ornamental-pumpkin | 28 | one or two passes | ok | Reuses pumpkin. |
| ginger | 60 -> 30 | single lift, stepwise | fixed 2026-12-03 | Read off a September-to-December season. |
| turmeric | 30 | single lift | ok | Inferred. |
| strawflower | none -> 90 | repeated cutting of flowers | filled 2026-12-03 |  |

## New Notes (2026-12-03)

Crops that existed only as live records got a first, partial note focused on
calendar values, so their harvest duration has a documented basis.

| Note | Value (days) | Harvest logic | Verdict | Reason |
|---|---|---|---|---|
| carrot | 30 | single pull or field holding | new, inferred | Bunching carrots over a few weeks; storage carrots held until lifting. |
| parsnip | 120 | field storage over winter | new, inferred | Lifted as needed from late autumn through winter. |
| radish | 7 | single pull | new, sourced | About 4 days in summer, about 10 in spring and autumn before roots turn pithy. |
| large-radish | 14 | single pull | new, inferred | Summer types turn pithy; winter types hold longer (identity question). |
| cauliflower | 14 | several passes | new, inferred | Curds mature unevenly and lose quality quickly. |
| chinese-cabbage | 14 | single harvest | new, inferred | Heads bolt or develop tipburn within one to two weeks. |
| zucchini | 75 | repeated picking until frost | new, inferred | Picked every one to two days until early frost. |
| sweet-corn | 7 | single harvest at milk ripeness | new, inferred | Milk ripeness is a short stage. |
| marjoram | 60 | up to three cuts | new, inferred | Hortipendium: up to three cuts before flowering. |
| borage | none | leaves and flowers | gap | No per-planting source found. |
| buckwheat | none | depends on use | gap | Grain vs. green manure is an open mapping question. |
| winter-cress | none | winter field storage | gap | Only retail sources found. |

## Next steps

1. Re-research every "wrong basis" row first, then the "plausible, recheck
   source" rows, crop by crop, with per-planting evidence.
2. Fill the gaps.
3. Live records may hold calendar-season values that never came from these
   notes; they are checked privately before any sync.

## Review of 2026-12-08: sourced values only

After the owner decided to keep only harvest durations that a source states for
one planting, every value was checked again. Values that were estimated or read
off a calendar season are now open. Re-sourced values come mostly from the
Hortipendium home-garden planning tables (J. Schlaghecken, DLR Rheinpfalz).

| Note | Value (days) | Basis |
|---|---|---|
| radish | 7 | Hortipendium table: 7 days in the main season, 8-10 in spring and autumn |
| bush-bean | 11 | LWG Bayern: 8-14 days per sowing |
| shelling-pea (and `Maxigold`) | 12 | Hortipendium table for `Maxigold`: 9-14 days, 12 for April sowings |
| florence-fennel | 14 | Hortipendium: about 14-17 days per sowing |
| head-lettuce | 14 | Hortipendium table: about 2 weeks per planting |
| kohlrabi (and `Eder`) | 10 | Hortipendium table: 10-15 days, 10 in the main season |
| cauliflower | 14 | Hortipendium: harvest period of one stand usually 10-14 days |
| chinese-cabbage | 10 | Hortipendium table: 10-15 days, 10 for June and July plantings |
| radicchio | 21 | Hortipendium: two to three weeks; FiBL: two to three passes |
| large-radish | 14 | Hortipendium table: 14 days for every sowing date |
| zucchini | 56 | Hortipendium table: "8 weeks or longer" |
| snake-cucumber, pickling-cucumber (and varieties) | 56 | Hortipendium table: "8 weeks or longer, if the plants stay healthy" |
| swiss-chard (and `Bright Lights`) | 20 | Hortipendium table: "20 days or longer" |
| curly-kale (and `Winterbor`) | 60 | Hortipendium table: "60 days or longer" for 1 June plantings |
| parsnip | 130 | Hortipendium table: from mid/late October "until the end of winter" |
| parsley-root | 140 | Hortipendium table: from October "until the end of winter" |

Now open (no per-planting source): all tomatoes, peppers and eggplant,
pumpkin, ornamental pumpkin, melon, beetroot, carrot, celeriac, celery, potato,
kidney bean, fava bean, sugar pea, spinach, endive, Brussels sprouts,
Kohlröschen, Siberian kale, leek, rutabaga, spring onion, mustard greens,
coriander, marjoram, summer savory, strawflower, ginger, turmeric, sweet corn,
puntarelle, white cabbage, savoy, pak choi, corn salad, the three leaf
parsleys, and their varieties.
