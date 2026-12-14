# GTA VI runtime data dump: Xbox build 1.0.2.1

Names, texts, items, prices, shops and map positions of GTA VI (Xbox 1.0.2.1), linked by the game's own hashes.

The data was read from the memory of the running game and compared with the game's own files. Where the files had more, the tables were completed from them. Each section below says where its data comes from.

**How it was made:** [METHOD.md](METHOD.md). **Older changes:** [CHANGELOG.md](CHANGELOG.md). **Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md). To build your own scanner with an AI assistant, use [LLM_PROMPT.md](LLM_PROMPT.md).

**Download everything:** [Releases](../../releases/latest).

## What you can look up

| You have | You get | File |
|---|---|---|
| An item hash | internal name, shop name, variant, category, price, shop types | `data/items/` |
| A text hash | the text in Brazilian Portuguese | `data/texts.tsv` |
| A vehicle | its modification items and their prices | `data/item_links/vehicle_items.tsv` |
| A weapon | its sights, skins and kits | `data/item_links/weapon_items.tsv` |
| A store | its position and what it sells | `data/item_links/stores.tsv`, `stock_items.tsv` |
| A piece an NPC wears | its kind (shoes, hats, hair...) | `data/item_links/ped_kits.tsv` |
| A place name | its position and where that position comes from | `data/locations/` |
| A map pin | its own name, its kind ("Loja de armas") and position | `data/map_pins.tsv` |
| A floor | the position of its elevator stop | `data/elevator_stops.tsv` |

Example: `0008A1AE` is `GARMENT_S01_JACKETBOMBER_MR1_004_001_002`, "Corta-vento com zíper retrô" / "Retro Zipped Windbreaker", Earthy Green, category `ci_category_wardrobe_coats`, $35, sold in men's clothing stores.

## Items (new)

`data/items/` has one file per item group, 27,114 items in all: every item of the game's catalog. It replaces the four partial lists of 0.1.9, whose items are all included.

Columns: `hash`, `item`, `name_pt`, `variant_pt`, `name_en`, `variant_en`, `name_label`, `group`, `category_hash`, `category`, `buy_price`, `sell_price`, `shop_types`

| File | Items |
|---|---|
| `vehicle_mods.tsv` | 14,401 |
| `clothing.tsv` | 4,859 |
| `weapon_finishes.tsv` | 1,786 |
| `weapon_mods.tsv` | 1,555 |
| `cosmetics.tsv` (hair, make-up, tattoos, nails) | 1,452 |
| `commodities.tsv` (pelts, drugs, loot) | 689 |
| `fees.tsv` (food counters, drinks, services) | 598 |
| `collectibles.tsv` | 587 |
| `vehicles.tsv` | 388 |
| `documents.tsv` | 175 |
| `weapons.tsv` | 131 |
| `storage.tsv` (bank accounts, garages, trunks) | 130 |
| `consumables.tsv` | 83 |
| `phone_cases_and_themes.tsv` | 63 |
| `other.tsv` (properties, containers, missions, tools, ammo, valuables, vouchers and small groups) | 217 |

| Column filled in | Items |
|---|---|
| Internal name | 27,114 |
| Category with a name | 24,148 |
| Buy price | 24,450 |
| Shop name in Portuguese and English | 20,366 |
| Sell price | 6,022 |

Items with no shop name are mostly vehicle parts, weapon finishes, documents and collectibles.

## Item links (new)

| File in `data/item_links/` | Rows | Links |
|---|---|---|
| `vehicle_items.tsv` | 9,953 | item -> vehicle |
| `weapon_items.tsv` | 1,789 | sight, skin or kit -> weapon |
| `stores.tsv` | 1,226 | 667 stores -> position (637 have one) and stock lists. `position_from` says where it comes from |
| `stock_items.tsv` | 9,970 | stock list -> items, menu entry and price |
| `menu_items.tsv` | 639 | entry of a shop menu ("Jaqueta") -> its items |
| `categories.tsv` | 1,439 | category hash -> category name (1,194 named) |
| `ped_kits.tsv` | 52,701 | piece worn by NPCs -> category (36,326 named). Only 431 pieces have a name |
| `registry_only.tsv` | 5,477 | item names registered in the running game that are not in the catalog |

## Positions

| File | Rows | Content |
|---|---|---|
| `data/locations/` | 2,336 (was 4,328) | places the game itself positions, one file per kind of place |
| `data/map_pins.tsv` (new) | 1,155 | map pins: name, kind, position. 984 have a kind. `in_locations` says whether `locations/` has the same name within 60 m |
| `data/elevator_stops.tsv` (new) | 1,508 | elevator stops: floor name and position. `map_object` says whether an object of the map files stands there (777 do) |
| `data/districts.tsv` | 483 points, 36 districts (was 445) | district reference points. The district of any position is the district of its nearest points |

`position_check` in `locations/` says where a position comes from:

| Value | Rows | Meaning |
|---|---|---|
| `game_file` | 568 | matches the game's own shop and location setups, or an interior placed on the map |
| `game_table` | 1,598 | the game's own place, POI or shop table, read from memory |
| `checked_table` | 170 | a map table whose names match known positions in most of the cases that can be compared |

- Pins of missions, activities and gangs come and go during the game. `map_pins.tsv` shows the moment it was read.
- `~1~` in a name ("Estacionamento ~1~") is a number the game fills in.

### Why `locations/` is smaller

The confirmed places did not shrink: 2,326 in 0.1.9, 2,336 now. The 2,002 rows that left were never confirmed:

| Left `locations/` | Rows |
|---|---|
| Generic points ("Posto de gasolina", "Bar", "Terraço"...), many with the name of their neighbour | 1,583 |
| Names of map filters ("Estilo", "Roubos"...), which are not places | 419 |

1,267 of the 1,583 generic positions are still here, now with the name read from the same record: see `map_pins.tsv` and `elevator_stops.tsv`. The other 316 were not found in a good read.

## Corrections to 0.1.9

**If you use positions from 0.1.9 or older, please replace them.**

- **Many generic pins and floors had the name of their neighbour.** The scan took the position of the next record. We read the pin table again with the name and position of the same record. Of the 1,594 generic rows we checked, 832 had a wrong name, 425 were right and 337 could not be decided. A few mission and activity pins may have been right when they were first read. All of them are out of `locations/`; the right pairs are in `map_pins.tsv` and `elevator_stops.tsv`.
- **`near_game_location` and `unchecked` are gone.** The README called the first "strong" evidence. That was wrong: the place was real, but the name often was not.
- **Map filter pins removed.** "Estilo", "Roubos", "Comidas e bebidas" and similar names fit their positions no better than shuffled names.
- **Two district points removed:** Bayside (0, 1936) and Transversal (0, 1153). Their x was read as zero.
- **The method page was wrong** in saying that nothing comes from game files. Several sections were checked against them or read from them.
- **16 second positions removed.** The place has one map pin, and this other position was far from it.
- The player's own vehicles are no longer listed as places.

## Other lists

| File | Entries | Content |
|---|---|---|
| `data/texts.tsv` | 207,894 (was 169,053) | hash -> text in Brazilian Portuguese. About 36% of the game's texts |
| `data/label_tables/` | 7,593 (was 7,028) | names grouped by subject: animals, fish, weapons, characters, missions, menus... `mixed` holds names we could not sort |
| `data/streets.tsv` | 2,193 | streets, places and regions (`kind`) |
| `data/radio.tsv` | 1,695 | songs, artists and stations |
| `data/police_speech.tsv` | 6,937 | police and dispatch speech clips |
| `data/scenarios.tsv` | 743 (was 742) | NPC scenario names |
| `data/vehicles.tsv` | 327 | vehicle model -> name, make and class |
| `data/npc_outfits.json` | 64 | NPC outfits |
| `data/meta.json` | | counts and section notes |

## How sure is it?

- **Texts:** all 207,894 equal the game's language files.
- **Items:** every internal name hashes to its item. The 4,859 clothing names read from memory equal the ones in the files.
- **NPC pieces:** 22,935 categories read from memory equal the files; none differs.
- **Store positions:** 313 stores have both a setup in the game files and their own map pin. In 312 of them the two agree within 60 m.
- **Map pins:** 616 of 649 names that can be compared stand where the game itself puts them; shuffled names gave 12.
- **Elevator stops:** in 45 of 47 elevators with three or more ranked floors, the names rise with the height; shuffled names gave 3.
- **Category and shop-type names are deduced.** We combined words and kept a name only when its hash matched. Most describe their items well, but a few could be chance matches.
- **Prices come from the game's files** and were not compared with a shop screen in the game.

## Reading the game files directly

Much of this data can also be read straight from the game's archives with an RPF9 reader such as [SparkIV](https://github.com/reditec/SparkIV) (it exports the text tables as `key`, `table`, `text`; the `key` is the same hash as here):

| What | Where in the game files |
|---|---|
| All texts | `data.rpf\data\lang\<language>_final.rpf`, `pack\story000\story000.rpf\data\lang\<language>_story000.rpf` (story and mission dialogue), `pack\shared_minigame000\shared_minigame000.rpf\data\lang\<language>_minigame000.rpf`; 13 languages |
| `radio.tsv` | the `trackid` table of those files (1,703 keys; 1,695 are here) |
| `streets.tsv` | `common.rpf\data\levels\americas\locationnamelookups.meta`: map entity (`CustomEntity34_5464`) to text label (`LOCATION_RUSTYANCHOR_NAME`); `hash` here is `joaat` of the entity name |
| `scenarios.tsv` | the hashes (not the names) in `data.rpf\data\scenario\info\*.zmt`; all 743 are there |
| Shop and location positions | `script.rpf\levels\americas\script\parseddata_final.rpf` (see `position_check` = `game_file`) |
| Interior positions | `levels.rpf\levels\americas\map\environment\...\<area>_metadata.rpf`, files `*_milo_.zmap` (map placements; see METHOD.md) |

**Police speech (`police_speech.tsv`).** Read from the game files only, not from memory. The 36 police and dispatch voices each have a speech bank, `audio.rpf\sfx\Core.Speech.Ped.rpf\<voice>.awc`; the voice name is the same as the name of that voice's subtitle table in the language files. A bank stores each clip under a 32-bit hash. `speech` is the clip's name, `<CONTEXT>_<NN>` (for example `SHOTS_FIRED_02`), and `hash` is `joaat` of it, the hash the clip is stored under in that voice's bank (the same name has the same hash in every voice). 206 contexts are named, among them `DISPATCH_COPY`, `UNIT_READY`, `BACK_UP`, `OFFICER_DOWN`, `I_HAVE_VISUAL`, `LOST_VISUAL`, `SUSPECT_WENT_THAT_WAY` and `INITIATE_CONTACT_WITH_SUSPECT_ARMED`. The numbering of every context has no gaps. These are about a quarter of the 29,086 clips of these voices; the names of the rest, and of the central radio banks (`Core.Dispatch.Dispatch_central`, `Core.Dispatch.Dispatch_heli`), are not known. The bank does not say which subtitle a clip has.

## Notes

- **Format:** UTF-8 `.tsv` with a header row. A tab, newline or backslash inside a value is written as `\t`, `\n` or `\\`.
- **Language:** texts are the game's Brazilian Portuguese. Items also have the English name. Hashes do not depend on the language.
- **Hashes:** 32-bit, upper-case hex. Vehicle model keys are 64-bit.
- **Large files:** GitHub does not show the biggest tables in the browser. Download them from Releases.
- **Other projects:** no tables from other projects are included. The game files were opened with [SparkIV](https://github.com/reditec/SparkIV). Four NPC piece categories (`beardcolor`, `haircolor`, `mustachecolor`, `browscolor`) were named after a hint from [ExtendedShops](https://github.com/iMex6K/ExtendedShops) and confirmed here.
- **Also found elsewhere:** other public projects read the same game and files, so some of this data exists there too. For example, the 327 vehicle model names and keys are also in [VISE](https://github.com/letilav0/VISE). We have not measured the overlap for this version.

## Licence

Shared for modding research. It contains no game files. The texts and names belong to their owner. Credit is welcome but not required.
