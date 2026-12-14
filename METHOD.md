# Method

The project is finished (last version: 0.1.11). This page stays as a record of how the data was made.

The data comes from two places, both Xbox 1.0.2.1:

- **The memory of the running game** (under an emulator): texts, streets, radio, scenarios, districts, vehicles, outfits, places, map pins, label tables and the internal names of items.
- **The game's own files:** item catalog, prices, shop stock, store setups, worn pieces, police speech, elevators, cities and districts. The files were also used to check the memory data.

Until 0.1.9 this page said that nothing came from game files. That was wrong. No tables come from other projects.

## How the memory is read

- An external process reads the game's memory with `OpenProcess(PROCESS_QUERY_INFORMATION | PROCESS_VM_READ)` + `ReadProcessMemory`. Nothing is written or injected.
- Memory is read in 64 KiB pages and parsed offline (plain Python, `struct`).
- **Addresses differ between emulators and runs.** On the emulator the first dump was made with, the tables sat around `0x1_2000_0000`–`0x1_C100_0000`. Under larp the game data starts at `0x24_0000_0000`. Don't hard-code addresses. Walk the mapped regions (`VirtualQueryEx`) and find each table by the **shape of its entries**, as described below.

## Hash

The game's 32-bit names hash is **Jenkins one-at-a-time ("joaat") on the lower-cased string**:

```python
def joaat(s):
    h = 0
    for c in s.lower().encode():
        h = (h + c) & 0xFFFFFFFF; h = (h + (h << 10)) & 0xFFFFFFFF; h ^= h >> 6
    h = (h + (h << 3)) & 0xFFFFFFFF; h ^= h >> 11
    return (h + (h << 15)) & 0xFFFFFFFF
```

All 32-bit hashes in `data/` are written as 8-digit upper-case hex.

**Model keys are different.** Vehicle model keys are 64-bit: the low 64 bits of murmur3 x64 128 (seed 0) of the lower-case model name, the same value `GET_ENTITY_MODEL` returns. They are written as 16-digit upper-case hex.

## Names from the game's own strings

Where a table holds only hashes, names are found by brute force over the game's own strings. Every identifier-like string found in the running game's memory (`[A-Za-z0-9_-]{2,40}`, about 4.1 million distinct strings) is a candidate. A candidate is kept only if its hash matches. In `vehicles.tsv`, the column `model_name_guessed` says whether a name was guessed (none was). Item category names are a different case: see "Category names" below.

## Sections

### `texts.tsv`: the text table

A label index of 16-byte entries:

```
{ u32 label_hash, u32 0, u64 p }
```

`p` points at `{ u64 host_pointer, u64 pointer_to_utf8_string }`. To find the index, scan for runs of entries that have a zero second word and a `p` landing in one compact string pool, then follow the pointers and read the null-terminated UTF-8 strings. The strings are whatever language the game runs in; this dump is pt-BR. The hashes are the same in every language.

### `streets.tsv`: street names

A table of 16-byte entries:

```
{ u32 street_hash, u32 0, u32 label_hash, u32 0 }
```

`label_hash` is resolved through the text table.

Checked against the game files: `street_hash` is `joaat` of a map entity name from `common.rpf\data\levels\americas\locationnamelookups.meta` (`CustomEntity19_*`, `CustomEntity34_*`), and `label_hash` is `joaat` of the text label the file gives it. 2,193 of the 2,206 rows match the file exactly. The file's labels say what each one is: 1,691 `LOCATION_*`, 410 `STREET_*`, 96 `REGION_*` (and 147 `INVALID_*` with no text), so this list holds far more than streets. The 13 rows not in the file are not real names (eleven `_`, one vehicle name, one `FFFFFFFF` hash) and are left out; `INVALID_*` entries are left out too. `kind` comes from the label's prefix (`LOCATION_`, `STREET_`, `REGION_`) and `label` is the text label, which the memory table and the file both give.

### Named map places (`place` in `locations/`)

64-byte records, stored near the street table:

```
{ u32 text_label, 12 zero bytes, float x, float y, float z, ... }
```

The label is resolved through the text table. Records whose coordinates are not finite or fall outside the map are dropped.

### `scenarios.tsv`: NPC scenario names

1. **The game's scenario registry** is a sorted table of `{ u32 scenario_hash, u32 small_index }` pairs. It is found from one known hash: `stand_shopkeeper` = `0x2380A8BF`. The right hit is the one whose neighbours are ascending hashes with small indices.
2. **Candidate names** come from animation dictionary names. A scenario's name is its animation folder: `ambient@scenarios@sit@bench@drink@male_a@...` plays the scenario `sit_bench_drink`. That is the path after `ambient@scenarios@`, up to the first gender or variant folder, with `@` replaced by `_`. `itemuse_<name>` variants exist too.
3. A candidate is kept **only if its joaat is in the registry**, so every listed name is certain up to a 32-bit collision.
4. Checked against the game files: every one of the 743 hashes is stored in the scenario definition files `data.rpf\data\scenario\info\*.zmt` (a random 32-bit value turns up there about 0.15% of the time). The files hold only hashes, not the names. One known collision: `0x60CA0367` is both `sit_chair_attable_interested_forward_drink` (this list) and `standard_3lyr`, a string from elsewhere in the game.

### `radio.tsv`: songs, artists, stations

These are entries of the text table that hold radio song titles, artists and station names, taken from the text table above.

Checked against the game files: all 1,695 are keys of the `trackid` text table (1,703 keys).

### `districts.tsv`: position → district

The game's region polygons were not found in memory; since 0.1.11 the `district` columns use the ones in the game files (see "Cities and districts"). In this list, many places carry their district in the name ("Fleeca - Washington Beach"). Every such place becomes a reference point of that district.

A district name is kept when it appears as a place-name suffix on at least two places more than 150 m apart, **or** when the game has a POI of kind 18 (the regions table) with exactly that name; that POI is then a reference point too. (The game's `region_*_name` strings were not found in memory, so no region label is used.) The nearest reference point gives the district of a position. For the 1,266 places with a drawn district, it agrees in 1,057 (83%).

### `npc_outfits.json`: NPC outfits

Outfits of NPCs found in memory. `look` is the 12-byte look value, and `outfit` is its first 4 bytes. An earlier version also listed "labels": 4-byte values near the outfit that matched the text table. They turned out to be coincidences (vehicle names, radio, UI text) and were removed.

### Map POIs (`poi` in `locations/`)

24-byte records:

```
{ u32 flags, u32 text_label, u32 kind, float x, float y, float z }
```

A record is valid when:
- bytes 1–3 of `flags` are equal and nonzero;
- `kind` < 256;
- the label is in the text table;
- |x|, |y| < 20000 and |z| < 3000.

Only runs of at least 3 valid records, 24 bytes apart, are kept. The game keeps several copies of each table, so rows are de-duplicated by (label, rounded x, rounded y). Templates at the origin (|x| and |y| < 50) are dropped.

`kind` is the game's number. The meanings below are **inferred** from the names in each kind, not read from the game:

| Kind | Looks like |
|---|---|
| 5, 7, 8, 28, 30 | missions, challenges and jobs |
| 9 | contacts |
| 12, 18 | places, regions and activities |
| 19 | pool tables |
| 21 | businesses and services |
| 24 | interaction points (drive-thru speakers, counters) |
| 25 | homes and garages |

Each kind gives the location's category, named from the table above. Kind 21 mixes every kind of business, so it is split by name: first by name patterns (for example `Carregador de veículo elétrico` → `ev_chargers`, `Academia` → `gyms`), then by the category of a map-table point with the same name. Names that match nothing go to `other_businesses`.

POIs and named places are two different game tables that overlap. About half of the places sit within 15 m of a POI; the rest (bridges, depots, labs…) never get a map icon.

### `items/` and `item_links/`: the item catalog

1. **Catalog:** `catalog_sp.zmt` in the game's item database lists 27,114 items. Each has a key, a category, a group, tags and text labels for its name and its variant (colour). These files are 16-byte block headers followed by typed blocks; pointers pack a block number and an offset.
2. **Internal names** (`GARMENT_S01_...`) come from the running game's memory. A name is kept only when its joaat is the item's key. All 27,114 have one.
3. **Shop names** are the item's text labels, looked up in the Portuguese and English language files.
4. **Prices:** `catalog_price_sp.zmt` has a buy and a sell table. `buy_price` is the default shop price, or the counter, drink or vehicle price when there is no default one.
5. **Shops:** `catalog_shop_sp.zmt` has the shop types, the stock lists and the menu entry of each item. A store is linked to a stock list when the list's hash occurs in the store's setup file (`parseddata_final.rpf`). The store's position comes from that setup, else from its own map pin, else from its only place in `locations/`; a store with several possible places has none.
6. **Worn pieces** (`ped_kits.tsv`) come from the game's kit files: piece, category and base piece.
7. **`registry_only.tsv`** holds item names found in the running game's registry that are not in the catalog.

**Category names.** The files hold only hashes. We combined words from the items' own names into candidates (`ci_category_wardrobe_coats`) and kept a candidate when its joaat matched. 1,194 of the 1,439 categories have a name. A few could be chance matches. Shop types (`st_...`) were found the same way; six have no name. `st_wardrobe_*` is probably the player's own wardrobe, not a shop.

### `map_pins.tsv`: the pins of the map

The running game keeps its pins in one pool of 336-byte records:

| Offset from the name | Field |
|---|---|
| +0 | place name (text label) |
| +8 | float x, y, z |
| +56 | kind of pin (text label) |

Either name can be empty. The offsets were settled by position: 616 of the 649 names that can be compared stand where the game's own places put them; the next best offset has 68 and shuffled names 12. Between two reads 132 pins changed their name, and 130 of them changed their kind too, which ties both fields to the same record. The player's own destination marker is left out.

### `elevators.tsv` and `elevator_stops.tsv`

Both come from `elevators.zmt` in the game files. It has the block layout of the item catalog: a list of blocks with type and size, and pointers that pack a block number (low 20 bits) and an offset.

- **Stops** are 112-byte records: float x, y, z at +0, name label at +40, floor number at +44.
- **Elevators** are 128-byte records with a pointer to their stops and a count. The 473 elevators cover the 1,941 stops, each exactly once.
- Until 0.1.10 the stops were read from memory. 1,501 of those 1,508 stops are in the file at the same position. The other 7 were removed.
- **Building:** elevators are in the same building when their stops are inside the same interior area of the game (same 64-bit key and position). 69 elevators are in no such area.
- **Building name:** deduced, as `name_from` says. A name that comes from a place is kept only when the place is inside the same interior area and at most 50 m from the elevator. These areas can be large and reach a neighbour, so a name can still be wrong.

### Cities and districts

`americascommon.rpf` holds the areas the game draws on its map, as polygons with a text label. `city` uses the layer `map_regions_40_city_town_rural`, or `map_regions_20_counties` where there is no city. `district` uses the named areas of `map_regions_50_neighborhoods`; most areas of that layer have no text, so many places have no district. When areas overlap, the smallest one is used.

Check: 310 places name their own city or district and the game draws it too. 307 of them are inside that area.

### Shops (`shop` in `locations/`)

20-byte records:

```
{ u32 shop_type, u32 flags, u32, u32 subtype, u32 shop_id }
```

In these records, bytes 1–3 of `flags` are equal and nonzero.

1. Start from a record whose type is `joaat("clothing")` and that has valid records on both sides.
2. Walk both ways while the records stay valid. This gives 148 shops.
3. **Name:** for each `shop_id`, the u32 8 bytes before an occurrence of that id in memory is a text label.
4. **Position:** taken from the POI with the same label. It is 0, 0, 0 when there is none.
5. **Type and subtype:** named from the game's strings, confirmed by joaat. They are left as hex when no string matches.
6. **Category:** from the shop type (for example `ammunation` → `gun_stores`). Types left as hex got a name from their shops (for example `51029D88` → `pawn_and_gun`).

### `vehicles.tsv`: vehicle models

1. **Model infos.** Every model info starts with a 64-bit header, and 8 bytes later comes the model's 64-bit key. In the header, bits 48–63 are `0x0B00`, bits 16–31 are `0x0140`, and bits 32–47 are a running index. About 17,700 model infos match this shape.
2. **The vehicle pool.** Model infos sit in pools with a fixed stride. The vehicle pool has a stride of 0x430 bytes and 327 objects. In it, u32 values at fixed offsets are labels found in the text table, and that link is what identifies the pool as the vehicles:

   | Offset | Label |
   |---|---|
   | +0x10 | short name |
   | +0xC0 | display name |
   | +0xC4 | make |
   | +0xC8 | class |

3. **Model names.** Every game-memory string whose 64-bit model key is one of the 327 keys in the pool becomes a model name. All 327 were confirmed this way, so `model_name_guessed` is `no` everywhere. Names are lower case, because the key ignores case.
4. **Missing texts.** 29 display names are not in our text table, so their `text` is empty.

**Cross-check (comparison only, not a source).** After the extraction, the keys were compared with a public native/model database. All 327 keys and all 327 names match.

### Any table of labels: `map:` in `locations/`, and `label_tables/`

The sections above each needed a known entry shape. This scan finds tables of text labels **whatever their layout**.

1. **Label hits.** Read every u32 in the game's data regions and keep the ones that are hashes in the text table. One pass finds about 490,000 hits.
2. **Tables.**
   - For each stride from 4 to 4092 bytes (multiples of 4), chain hits that are exactly one stride apart.
   - A chain of at least 8 labels, with at least 60% of them distinct, is a table.
   - Each label belongs to one table: the one with the smallest stride.
   - About 16,500 tables are found, about 12,100 after removing copies and subsets.
3. **Table id.** The id is the first label hash + the stride (for example `C6B06619+24`). When a table grows in a later pass, it keeps its old id if it has the same kind and stride and shares at least half of its labels (Jaccard ≥ 0.5) or contains at least 80% of the old labels. So ids stay the same between passes.
4. **Coordinates.**
   - Read the records around each label: one stride before and one stride after.
   - Look for a float triple {x, y, z} at a fixed offset from the label. A candidate offset needs, in at least 80% of the records, |x| and |y| < 20,000, |z| < 3,000, a point away from the origin, and x values that vary between records.
   - Several offsets can pass: the end of the previous record also holds a position. Each candidate is scored by how many labels land within 60 m of the same label's position in the named-places or POI tables, and the best one wins. Tables with no such reference use the smallest non-negative offset.
   - A table with at least 3 referenced labels is rejected when fewer than 60% of them hit at its best offset.
   - (0.1.4 and 0.1.5 took the first offset that passed, which was usually the previous record's position. Fixed in 0.1.6: 99% of checkable points now hit.)

**What this scan gets wrong.** A float triple that looks right at one offset can belong to the **next** record. Generic names ("Academia", "Terraço") have no known position to expose the mistake. In 0.1.9, of 1,594 such rows, 832 had a wrong name, 425 were right and 337 could not be decided. Since 0.1.10 a map-table point is published only when its table matches known positions (`checked_table`); pins and floors come from their own tables, described above.

**Map points** are the records of every table with a coordinate offset. Some tables pass the float test but hold other numbers, so a whole table is rejected when any of these holds:
- more than 50% of records have y == 0, or more than 50% have z == 0 (on-screen layout, such as elevator menus);
- more than 50% of consecutive records have z[i] == x[i+1] (floats read at the wrong stride);
- x is strictly monotonic and the table has more than 5 records;
- more than 50% of records hold small whole numbers (0–1000) in x, y and z (colours or stats, for example 200/200/200).

Single points with x == y == z are dropped too, and points are de-duplicated by (label, x/10, y/10).

**Label tables** are the other tables with at least 15 labels. A table id with a `b` suffix is a different table that starts with the same label at the same stride (for example another page of the map-icon name array).

In `label_tables/`, each label is one row: a label found in several tables is listed once, with every `table_id:index` in the `tables` column. Its category is the one its own text matches (for example a vehicle name inside an animal list goes to `vehicles`); otherwise the most specific category of its tables.

**Left out of both:**
- tables whose labels are mostly vehicle names (live vehicles in the world);
- dialogue-like tables: median text longer than 40 characters, or more than 20% of texts with emoji, hashtags or @handles, or more than 25% of texts that end like a sentence or look like chat lines.

**Categories.** The game does not say what a table is, so each table got a category from its content:
- **Seed tables:** some tables were read and named by hand (for example a list of fish). All their texts form the vocabulary of that category.
- **Known sections:** texts already in `pois`, `shops`, `places`, `streets`, `radio`, `vehicles` and the item lists count for `locations`, `road_segments`, `radio_stations`, `vehicles` and `shop_items`.
- **Patterns:** a few categories are found by the shape of the text, for example `(Imaculada)` / `(Boa)` / `(Arruinada)` for `animal_quality`, `↔` for `bus_routes`, or `Nº andar` for `building_floors`.
- A table goes to the category that matches **at least 60% of its texts**, or to a family of close categories that does (for example species plus species with pelt quality). A few tables with mixed content were assigned by hand, and a `b` table the vote can't place takes the category of the table with the same first label and stride.
- After the table vote, each name gets a second look, for mistakes found by checking samples by hand: numbered pickups ("Colchão 292 - Little Cuba") go to `scavenge_items`; tasks written as orders ("Participe de uma corrida de rua") and a short list of character names and mission words go to `missions_and_objectives`; names in road-segment tables without a ` - A`-style segment letter go to `roads_and_landmarks` (streets) or `place_names` (shops and areas along the road); a vehicle model inside a make list goes to `vehicles`.
- Remaining label tables with a 16-byte stride hold dialogue speaker names and go to `speakers`; remaining map tables count as generic places.

The categories are our reading of the content, not game data. If you find a table in the wrong file, please open an issue.

### `locations/`: one row per real location

The game keeps the same place in several tables: named places, map POIs, the shop table and many generic map tables. They are merged:

1. Rows with the same visible name are grouped, even when the game uses several label hashes for that name. The `label` column keeps the hash of the record the position came from; the others are in `texts.tsv`.
2. Within a group, rows closer than 60 m horizontally and 15 m in height are one location (the height check keeps stacked floors of one building apart).
3. The position comes from the most precise source: POI, then named place, then map table, then shop.
4. `sources` lists every table the location was found in: `place`, `poi`, `shop` and `map:<table ids>`. POI kind and flags and shop type, subtype and id are kept in their own columns.
5. Shop and location setups from the game files (`script.rpf\levels\americas\script\parseddata_final.rpf`, one file per setup) give the game's own position for a label: the setup's file name is the location's text label (`joaat("bar_sb_40_sg96557")` is the label of "Bar VIP Açaí Dreams"). The interior position, or else the first placed item, is used. Before grouping, a record whose label has a setup 60 m or more away is moved to the setup (51 records; for example "Restaurante Hotel High Tide" had been placed 5 km from its hotel).
6. Interiors placed on the map confirm positions too. The map placement archives (`levels.rpf\levels\americas\map\environment\...\<area>_metadata.rpf`, 256 archives, 83,352 `.zmap` files) hold 2,237 interior files named `*_milo_.zmap` (for example `ss_68_interior_ss68_lqr_1_gfa_bespoke_milo_.zmap`, a liquor store). A `.zmap` is a resource: a table of blocks at the pointer at `0x48` (count: u16 at `0x5A`), entries `{ u32 type, u32 size, u64 pointer }`, pointers `0x5xxxxxxx` (offset = pointer & `0x0FFFFFFF`). Blocks of type `CE501483` are arrays of placed entities of `0x90` bytes, the position at `+0x48`. The entities of one interior file are within about 60 m of each other, so their centre is the interior's position (1,746 interior files have entities). The interior's name label is a u32 somewhere in the same file. A file also holds a few values that equal text keys by chance, so interiors only confirm and never move a position: a location counts as confirmed when one of its labels is in an interior file and that interior is within 60 m. When this was measured (0.1.8), 412 locations matched an interior (79 of them had no setup). Control: with every record moved 1 km or 3 km in a random direction, 0 match; with the labels given to other interiors at random, 2 match.
7. `position_check` says where the position comes from: `game_file` when a setup or an interior of one of the location's labels is within 60 m; `game_table` when it comes from a place, POI or shop record; `checked_table` when it comes from a map table where at least 3 labels also have a game position and 60% or more of them land within 60 m of it. Points with none of these are not published. When a place has one map pin and two positions, the one far from the pin is dropped if other names share its exact spot or the name says the district (16 rows; positions confirmed by the files are kept). Map filter names ("Estilo", "Roubos") and the player's own vehicles are left out too.
8. The category is, in order: the POI's category (kind, or the business split by name), the shop type, the most common category of its map tables, else `places`.

Positions that are not real world positions are left out first:

- a map table where 30% or more of the rows have an impossible height (below −60 m or above 700 m) or `x`/`y` exactly 0 is dropped whole; these tables are read with the wrong field order;
- single rows with an impossible height or a zero axis lose their position;
- a spot (rounded to 1 m) shared by 10 or more different names is a placeholder the game uses for things it hasn't placed yet, so those rows lose their position too.

A name left with no position is not a location; it stays in `texts.tsv` and `label_tables/`. `meta.json` (`locations_fake_positions_removed`) counts what was removed.

Label-table entries whose label already has a position here are removed from `label_tables/`; place names with no position are in `label_tables/place_names.tsv`.
