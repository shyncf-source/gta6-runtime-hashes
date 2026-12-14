# Older changes

For 0.1.10 see the README. Some claims about generic map points below were corrected there.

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
