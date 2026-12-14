# Changes

## 0.1.11: last version

- **The project is finished.** The README now points to two projects that cover more and were still being updated.
- **Elevators:** `elevators.tsv` is new, with 473 elevators. `elevator_stops.tsv` now comes from the game's elevator file instead of memory and grows from 1,508 to 1,941 stops, 86 of the new ones with a name.
- **7 wrong stops removed.** Their positions are not in the game's elevator file, and six of them had a height of 0.
- **`map_object` is gone** from `elevator_stops.tsv`. It was a check for the memory reading and is no longer needed. `elevator` and `stop` are new columns.
- **Cities and districts:** `locations/` and `map_pins.tsv` have `city` and `district`.
- **Wording:** the README of 0.1.10 called all positions in `locations/` confirmed. That was too strong for the 170 `checked_table` rows.

## 0.1.10

`items/` became the full catalog (27,114 items) and replaced the four partial lists of 0.1.9. `item_links/`, `map_pins.tsv` and `elevator_stops.tsv` were new. `texts.tsv` grew to 207,894, `label_tables/` to 7,593 and `districts.tsv` to 483 points.

Why `locations/` got smaller:

Places with a checked source did not shrink: 2,326 in 0.1.9, 2,336 in 0.1.10. The 2,002 rows that left had no such source:

| Left `locations/` | Rows |
|---|---|
| Generic points ("Posto de gasolina", "Bar", "Terraço"...), many with the name of their neighbour | 1,583 |
| Names of map filters ("Estilo", "Roubos"...), which are not places | 419 |

1,267 of the 1,583 generic positions stayed, now with the name read from the same record: see `map_pins.tsv` and `elevator_stops.tsv`. The other 316 were not found in a good read.

Corrections to 0.1.9:

**If you use positions from 0.1.9 or older, please replace them.**

- **Many generic pins and floors had the name of their neighbour.** The scan took the position of the next record. We read the pin table again with the name and position of the same record. Of the 1,594 generic rows we checked, 832 had a wrong name, 425 were right and 337 could not be decided. A few mission and activity pins may have been right when they were first read. All of them are out of `locations/`; the right pairs are in `map_pins.tsv` and `elevator_stops.tsv`.
- **`near_game_location` and `unchecked` are gone.** The README called the first "strong" evidence. That was wrong: the place was real, but the name often was not.
- **Map filter pins removed.** "Estilo", "Roubos", "Comidas e bebidas" and similar names fit their positions no better than shuffled names.
- **Two district points removed:** Bayside (0, 1936) and Transversal (0, 1153). Their x was read as zero.
- **The method page was wrong** in saying that nothing comes from game files. Several sections were checked against them or read from them.
- **16 second positions removed.** The place has one map pin, and this other position was far from it.
- The player's own vehicles are no longer listed as places.

Some claims about generic map points in the versions below were corrected here.

## 0.1.9

More of the running game was read. `texts.tsv` grows to 169,053 (all checked again against the language files, none differs), `locations/` to 4,328, `label_tables/` to 7,028 and `districts.tsv` to 445 points. `police_speech.tsv` is new and is counted in `meta.json`.

## 0.1.8

`streets.tsv` gets `kind` and `label` columns and loses 13 rows that are not names in the game (eleven `_`, one vehicle name, one `FFFFFFFF` hash); every remaining row matches the game's `locationnamelookups.meta`. Locations get the `game_file` check: 566 positions match the game's shop and location setups or its interiors placed on the map, and 41 were moved to the setups. `items/` loses the list-start markers (`00000000`, `00000001`, `00000002`), which are not items, and the lists that only repeat items of larger lists (`food_and_drink_2`, `weapons_and_variants`, and copies seen under other ids): 4 lists, 613 items.

## 0.1.7

- `label_tables/` has new columns: each name is **one row** (`label`, `text`, `tables`) in one category, even when the game repeats it in many tables; `tables` lists every `table_id:index`. In 0.1.6 each table entry was its own row (`table`, `index`, `label`, `text`).
- A full check of the data found names split across several label hashes at the same spot, a few map tables read with the wrong field order (impossible heights), and placeholder spots shared by many unrelated names. Same-name rows in `locations/` are now merged and those positions are left out (METHOD.md); `meta.json` counts what was removed.
- Each name gets a second look after the table vote, so characters, tasks, numbered pickups and shops along roads land in the right `label_tables/` file. New category: `player_stats`.

## 0.1.6

`places.tsv`, `pois/`, `shops/` and `map_points/` are merged into `locations/`. The game keeps the same place in several tables (named places, map POIs, the shop table and other map tables); each real location is now **one row**, and `sources` says where it was found: `place`, `poi`, `shop` and `map:<table ids>`. POI and shop fields are kept in their own columns. Place names that already have a position were removed from `label_tables/`; the rest are in `label_tables/place_names.tsv`.

The map-point coordinates in 0.1.4 and 0.1.5 were shifted by one record (most points had the position of their neighbour). The scanner now picks the coordinate offset that matches known positions; 99% of the points that can be checked sit within 60 m of the game's own POI or place position.
