# GTA VI runtime data dump: Xbox build 1.0.2.1

This repository holds data read from the memory of the running game (Xbox 1.0.2.1, under the larp emulator). We collected it while building an NPC AI mod.

We checked it against the public GTA VI modding projects we know of, such as VISE. Almost none of it is in them, so it may be useful to other people.

**How it was made:** see [METHOD.md](METHOD.md). **Contributing more indexes:** see [CONTRIBUTING.md](CONTRIBUTING.md). To build your own scanner with an AI assistant, use the prompt in [LLM_PROMPT.md](LLM_PROMPT.md).

**Download everything:** go to [Releases](../../releases/latest) and get the zip there. Each version of the data is one release.

## Files

The `.tsv` files are UTF-8 with a header row, one entry per line and tab-separated columns. GitHub shows them as searchable tables. Exact counts for each release are in [`data/meta.json`](data/meta.json).

### Single lists

| File | Entries | Columns |
|---|---|---|
| [`data/texts.tsv`](data/texts.tsv) | 115,970 | `hash`, `text` (the game's text table) |
| [`data/streets.tsv`](data/streets.tsv) | 2,206 | `hash`, `street` |
| [`data/radio.tsv`](data/radio.tsv) | 1,695 | `hash`, `name` (song, artist or station) |
| [`data/scenarios.tsv`](data/scenarios.tsv) | 742 | `hash`, `scenario` (NPC scenario names, each checked against the game's own scenario table) |
| [`data/places.tsv`](data/places.tsv) | 1,442 | `name`, `x`, `y`, `z`, `label` (named map places) |
| [`data/districts.tsv`](data/districts.tsv) | 433 points, 35 districts | `district`, `x`, `y`, `nearest_place`. The district of any position is the district of its nearest points. |
| [`data/vehicles.tsv`](data/vehicles.tsv) | 327 | `model_hash` (64-bit), `model_name`, `model_name_guessed`, `label`, `text`, `make_label`, `make`, `class_label`, `class` |
| [`data/npc_outfits.json`](data/npc_outfits.json) | 64 | outfit hash (first 4 bytes of the look) and the full look bytes |
| [`data/meta.json`](data/meta.json) | — | counts, section descriptions, overlap check |

### Lists split by category

Each of these folders has one file per category. All files in a folder have the same columns. The category names were given by us from the content of each table; the game does not name them (see METHOD.md).

| Folder | Entries | Columns | Categories |
|---|---|---|---|
| [`data/map_points/`](data/map_points) | 3,997 points | `name`, `x`, `y`, `z`, `label`, `table` | `locations`, `building_floors`, `food`, `restaurants_and_bars`, `clothing_stores`, `convenience_stores`, `liquor_stores`, `gun_stores`, `pawn_shops`, `electronics_stores`, `sports_stores`, `souvenir_shops`, `salons_and_barbers`, `tattoo_parlors`, `banks`, `gas_stations`, `ev_chargers`, `pay_n_spray`, `vehicle_workshops`, `garages`, `boats`, `districts`, `areas`, `road_segments`, `venues`, `missions`, `races_and_activities`, `criminal_businesses`, `meditation_and_vehicles`, `building_types`, `map_filters` |
| [`data/label_tables/`](data/label_tables) | 19,836 names in 625 tables | `table`, `index`, `label`, `text` | `animals`, `animal_quality` (pelts as Imaculada / Boa / Arruinada), `fish`, `treasures`, `weapons`, `inventory_items`, `shop_items`, `scavenge_items`, `clothing`, `liveries_and_patterns`, `skin_tones`, `vehicles`, `vehicle_makes`, `vehicle_classes`, `photo_collections`, `card_variants`, `radio_stations`, `water_bodies`, `roads_and_landmarks`, `road_segments`, `road_signs`, `bus_routes`, `locations`, `speakers`, `npc_roles`, `missions_and_objectives`, `races_and_activities`, `phone_and_social`, `map_filters`, `ui_menus` |
| [`data/pois/`](data/pois) | 1,385 | `name`, `x`, `y`, `z`, `kind`, `flags`, `label` | by `kind`; kind 21 (businesses) is split by name: `ev_chargers`, `gas_stations`, `banks`, `food`, `restaurants_and_bars`, `clothing_stores`, `gyms`, `loans`, `impound_lots`, `jewelry_stores`, `tattoo_parlors`… and `other_businesses`. Other kinds: `areas`, `story_missions`, `missions`, `side_jobs`, `challenges`, `activities`, `contacts`, `venues`, `properties`, `pool_tables`, `interactables`, `pickups`, `collectibles` |
| [`data/shops/`](data/shops) | 152 | `type`, `subtype`, `name`, `x`, `y`, `z`, `id`, `label` | by `type`: `convenience`, `bar`, `clothing`, `barber`, `ammunation`, `pawn_and_gun`, `thrift`, `sporting_goods`, `discount`, `workshop` |
| [`data/items/`](data/items) | 769 in 6 lists | `list`, `item`, `text` | `food_and_drink`, `food_and_drink_2`, `weapons`, `weapons_and_variants`, `weapons_and_variants_2`, `melee_weapons` |

**Changed in v4:** `pois.tsv`, `shops.tsv` and `items.tsv` are now the folders `pois/`, `shops/` and `items/`. The columns did not change; to get the old single file, join the files of the folder. `map_points/` and `label_tables/` are new.

`map_points` and `label_tables` come from a generic scan for any table of text labels (METHOD.md). The `table` column is the table's id: its first label and its stride in bytes. A label can appear in several tables, for example a shop that is both on the map and in a menu.

## Notes

- **Language:** the strings are the game's **Brazilian Portuguese (pt-BR)** localisation. The hashes do not depend on the language, so you can join them with the text of other languages.
- **Hashes:** 32-bit, upper-case hex, as the game stores them. Vehicle model keys are 64-bit (see METHOD.md).
- **Escapes:** a tab, newline or backslash inside a value is written as `\t`, `\n` or `\\`.
- **Source:** everything was observed live in memory. Nothing comes from static RE or from other projects' data.
- **Overlap with public projects** (checked 2026-12-08 against VISE and the other public repos we know of):

  | Section | Already public |
  |---|---|
  | texts | 24 of a 3,000 sample (v1 data) |
  | street names | 53 of 1,541 (1 hash) |
  | scenarios | 2 of 742 |
  | radio | 93 of 1,580 |
  | districts | 11 of 33 names, with no positions |
  | pois | 24 of 1,136 |
  | shops | 1 of 139 |
  | items | 22 of 595 |
  | vehicles | **all 327** model names and 64-bit keys are already in VISE's static asset catalog. What this repo adds is the runtime confirmation, the pt-BR names, make and class. |
  | map_points, label_tables | not compared yet (new in v4) |

## Licence

This is shared for modding research and contains no game files. The strings and names are game text and belong to their owner. Credit is welcome but not required.
