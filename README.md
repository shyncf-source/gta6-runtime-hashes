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
| [`data/texts.tsv`](data/texts.tsv) | 169,053 | `hash`, `text` (the game's text table) |
| [`data/streets.tsv`](data/streets.tsv) | 2,193 | `hash`, `street`, `kind` (`location` 1,686, `street` 411, `region` 96: the file name is historic), `label` (the name's text label) |
| [`data/radio.tsv`](data/radio.tsv) | 1,695 | `hash`, `name` (song, artist or station; the game's `trackid` text table) |
| [`data/scenarios.tsv`](data/scenarios.tsv) | 742 | `hash`, `scenario` (NPC scenario names, each checked against the game's own scenario table; every hash is also in the game's scenario definition files) |
| [`data/districts.tsv`](data/districts.tsv) | 445 points, 35 districts | `district`, `x`, `y`, `nearest_place`. The district of any position is the district of its nearest points. |
| [`data/vehicles.tsv`](data/vehicles.tsv) | 327 | `model_hash` (64-bit), `model_name`, `model_name_guessed`, `label`, `text`, `make_label`, `make`, `class_label`, `class` |
| [`data/police_speech.tsv`](data/police_speech.tsv) | 6,937 (537 speech names, 36 voices) | `hash`, `speech`, `voice`: police and dispatch speech clips with a known name (see below) |
| [`data/npc_outfits.json`](data/npc_outfits.json) | 64 | outfit hash (first 4 bytes of the look) and the full look bytes |
| [`data/meta.json`](data/meta.json) | — | counts, section descriptions, overlap check |

### Lists split by category

Each of these folders has one file per category. All files in a folder have the same columns. The category names were given by us from the content of each table; the game does not name them (see METHOD.md).

| Folder | Entries | Columns | Categories |
|---|---|---|---|
| [`data/locations/`](data/locations) | 4,328 locations | `name`, `x`, `y`, `z`, `label`, `sources`, `poi_kind`, `poi_flags`, `shop_type`, `shop_subtype`, `shop_id`, `position_check` (`game_file`, `game_table`, `checked_table`, `near_game_location` or `unchecked`, see below) | `places` (named places with no more specific type), `food`, `restaurants_and_bars`, `clothing_stores`, `convenience_stores`, `liquor_stores`, `gun_stores`, `pawn_shops`, `electronics_stores`, `sports_stores`, `souvenir_shops`, `jewelry_stores`, `tattoo_parlors`, `gyms`, `banks`, `loans`, `gas_stations`, `ev_chargers`, `pay_n_spray`, `vehicle_workshops`, `impound_lots`, `shooting_ranges`, `boats`, `building_floors`, `districts`, `areas`, `road_segments`, `venues`, `properties`, `pool_tables`, `story_missions`, `missions`, `side_jobs`, `challenges`, `activities`, `contacts`, `pickups`, `collectibles`, `criminal_businesses`, `meditation_and_vehicles`, `interactables`, `map_filters`, `other_businesses` |
| [`data/label_tables/`](data/label_tables) | 7,028 names | `label`, `text`, `tables` (every `table_id:index` where it was found) | `animals`, `animal_quality` (pelts as Imaculada / Boa / Arruinada), `fish`, `treasures`, `weapons`, `inventory_items`, `shop_items`, `scavenge_items`, `clothing`, `liveries_and_patterns`, `skin_tones`, `vehicles`, `vehicle_makes`, `vehicle_classes`, `photo_collections`, `card_variants`, `radio_stations`, `water_bodies`, `roads_and_landmarks`, `road_segments`, `road_signs`, `bus_routes`, `place_names` (places with no position), `speakers`, `npc_roles`, `missions_and_objectives`, `races_and_activities`, `phone_and_social`, `map_filters`, `ui_menus`, `player_stats` |
| [`data/items/`](data/items) | 613 in 4 lists | `list`, `item`, `text` | `food_and_drink`, `weapons_and_variants_2`, `melee_weapons`, `weapons` |

**Changed in 0.1.6:** `places.tsv`, `pois/`, `shops/` and `map_points/` are merged into `locations/`. The game keeps the same place in several tables (named places, map POIs, the shop table and other map tables); each real location is now **one row**, and `sources` says where it was found: `place`, `poi`, `shop` and `map:<table ids>`. POI and shop fields are kept in their own columns. Place names that already have a position were removed from `label_tables/`; the rest are in `label_tables/place_names.tsv`.

**Checked against the game files.** Every key in `texts.tsv` was looked up in the game's own pt-BR language files (`brazilian_final`, `brazilian_story000`, `brazilian_minigame000`): 169,012 are there and all of them are identical; the other 41 are short activity and challenge names (such as "Medite" or "Nado (300 m)") whose table is not in those files, so they are read from memory only (read with the escapes described under the file format below: a backslash in a text is written `\\`). The game has about 579,000 pt-BR texts, so `texts.tsv` holds about a quarter of them.

The other lists were checked the same way: every `vehicles.tsv` model hash is the MurmurHash3 of its model name and every model has its model file in the game's vehicle archives; every item of every list in `items/` is in the game's item catalog; all `npc_outfits.json` outfits are in the game's population profiles; 453 of the 686 label tables with 5 or more labels have most of their labels in one game data file (the rest, mostly dialogue speaker lists, exist only at run time). Positions are the part the files confirm least: only `game_file` locations are checked against them.

**Reading the game files directly.** These lists are collected from the running game and keep growing, but much of the text can also be read straight from the game's archives with an RPF9 reader such as [SparkIV](https://github.com/reditec/SparkIV) (it exports the text tables as `key`, `table`, `text`; the `key` is the same hash as here):

| What | Where in the game files |
|---|---|
| All texts | `data.rpf\data\lang\<language>_final.rpf`, `pack\story000\story000.rpf\data\lang\<language>_story000.rpf` (story and mission dialogue), `pack\shared_minigame000\shared_minigame000.rpf\data\lang\<language>_minigame000.rpf`; 13 languages |
| `radio.tsv` | the `trackid` table of those files (1,703 keys; 1,695 are here) |
| `streets.tsv` | `common.rpf\data\levels\americas\locationnamelookups.meta`: map entity (`CustomEntity34_5464`) to text label (`LOCATION_RUSTYANCHOR_NAME`); `hash` here is `joaat` of the entity name |
| `scenarios.tsv` | the hashes (not the names) in `data.rpf\data\scenario\info\*.zmt`; all 742 are there |
| Shop and location positions | `script.rpf\levels\americas\script\parseddata_final.rpf` (see `position_check` = `game_file`) |
| Interior positions | `levels.rpf\levels\americas\map\environment\...\<area>_metadata.rpf`, files `*_milo_.zmap` (map placements; see METHOD.md) |

**Police speech (`police_speech.tsv`).** Read from the game files only, not from memory. The 36 police and dispatch voices each have a speech bank, `audio.rpf\sfx\Core.Speech.Ped.rpf\<voice>.awc`; the voice name is the same as the name of that voice's subtitle table in the language files. A bank stores each clip under a 32-bit hash. `speech` is the clip's name, `<CONTEXT>_<NN>` (for example `SHOTS_FIRED_02`), and `hash` is `joaat` of it, the hash the clip is stored under in that voice's bank (the same name has the same hash in every voice). 206 contexts are named, among them `DISPATCH_COPY`, `UNIT_READY`, `BACK_UP`, `OFFICER_DOWN`, `I_HAVE_VISUAL`, `LOST_VISUAL`, `SUSPECT_WENT_THAT_WAY` and `INITIATE_CONTACT_WITH_SUSPECT_ARMED`. The numbering of every context has no gaps. These are about a quarter of the 29,086 clips of these voices; the names of the rest, and of the central radio banks (`Core.Dispatch.Dispatch_central`, `Core.Dispatch.Dispatch_heli`), are not known. The bank does not say which subtitle a clip has.

What the files do not give is how the hashes connect at run time: which label a POI, shop, map point or item list uses, its position and category, and the vehicle, make and class links. That is what this repository adds.

**How sure are the positions?** `position_check` in `locations/` says where each position comes from:
- `game_file` (567): checked against the game's own files, read from its archives. Either a shop and location setup file (`parseddata_final.rpf`) of one of the location's labels is within 60 m (51 records that were farther off were moved to it), or an interior placed on the map (`*_milo_.zmap`) that holds one of its labels is within 60 m. 333 locations match both, 154 a setup only, 79 an interior only.
- `game_table` (1,613): the game's own place, POI or shop table, read from memory.
- `checked_table` (146): a generic map table whose labels land within 60 m of the game's own positions for most of the names that can be compared.
- `near_game_location` (1,674): a generic map point with nothing to compare by name, but within 60 m of a location the game places itself (mostly generic blips such as "Academia" or "Alto-falante" sitting on a real business). A random point on the map is that close to one only about 5% of the time, so this is strong but indirect evidence.
- `unchecked` (328): nothing to compare against (mostly building floors and generic place blips). Inside the map and at a possible height, but not proven. Leave these out if you need checked data only.

**Changed in 0.1.9:** more of the running game was read. `texts.tsv` grows to 169,053 (all checked again against the language files, none differs), `locations/` to 4,328, `label_tables/` to 7,028 and `districts.tsv` to 445 points. `police_speech.tsv` is new (see below) and is counted in `meta.json`.

**Changed in 0.1.8:** `streets.tsv` gets `kind` and `label` columns and loses 13 rows that are not names in the game (eleven `_`, one vehicle name, one `FFFFFFFF` hash); every remaining row matches the game's `locationnamelookups.meta`. Locations get the `game_file` check (see below): 566 positions match the game's shop and location setups or its interiors placed on the map, and 41 were moved to the setups. `items/` loses the list-start markers (`00000000`, `00000001`, `00000002`), which are not items, and the lists that only repeat items of larger lists (`food_and_drink_2`, `weapons_and_variants`, and copies seen under other ids): 4 lists, 613 items.

**Changed in 0.1.7:**
- `label_tables/` has new columns: each name is **one row** (`label`, `text`, `tables`) in one category, even when the game repeats it in many tables; `tables` lists every `table_id:index`. In 0.1.6 each table entry was its own row (`table`, `index`, `label`, `text`).
- A full check of the data found names split across several label hashes at the same spot, a few map tables read with the wrong field order (impossible heights), and placeholder spots shared by many unrelated names. Same-name rows in `locations/` are now merged and those positions are left out (METHOD.md); `meta.json` counts what was removed.
- Each name gets a second look after the table vote, so characters, tasks, numbered pickups and shops along roads land in the right `label_tables/` file. New category: `player_stats`.

**Fixed in 0.1.6:** the map-point coordinates in 0.1.4 and 0.1.5 were shifted by one record (most points had the position of their neighbour). The scanner now picks the coordinate offset that matches known positions; 99% of the points that can be checked sit within 60 m of the game's own POI or place position.

`locations` (the `map:` part) and `label_tables` come from a generic scan for any table of text labels (METHOD.md). A table id is its first label and its stride in bytes.

## Notes

- **Language:** the strings are the game's **Brazilian Portuguese (pt-BR)** localisation. The hashes do not depend on the language, so you can join them with the text of other languages.
- **Hashes:** 32-bit, upper-case hex, as the game stores them. Vehicle model keys are 64-bit (see METHOD.md).
- **Escapes:** a tab, newline or backslash inside a value is written as `\t`, `\n` or `\\`.
- **Source:** everything was observed live in memory. Nothing comes from static RE or from other projects' data.
- **Overlap with public projects** (checked 2026-12-08 against VISE and the other public repos we know of):

  | Section | Already public |
  |---|---|
  | texts | 24 of a 3,000 sample (0.1 data) |
  | street names | 53 of 1,541 (1 hash) |
  | scenarios | 2 of 742 |
  | radio | 93 of 1,580 |
  | districts | 11 of 33 names, with no positions |
  | POIs (now in locations) | 24 of 1,136 |
  | shops (now in locations) | 1 of 139 |
  | items | 22 of 595 |
  | vehicles | **all 327** model names and 64-bit keys are already in VISE's static asset catalog. What this repo adds is the runtime confirmation, the pt-BR names, make and class. |
  | other locations, label_tables | not compared yet |

## Licence

This is shared for modding research and contains no game files. The strings and names are game text and belong to their owner. Credit is welcome but not required.
