# Method

Everything here was read from the memory of the **running** game (Xbox 1.0.2.1, under an emulator). Nothing was taken from static reverse engineering, from game files on disk, or from other projects' data.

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

Where a table holds only hashes, names are found by brute force over the game's own strings. Every identifier-like string found in the running game's memory (`[A-Za-z0-9_-]{2,40}`, about 4.1 million distinct strings) is a candidate. A candidate is kept only if its hash matches. Nothing is guessed: a column `*_guessed` says so explicitly where it applies.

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

### `places.tsv`: named map places

64-byte records, stored near the street table:

```
{ u32 text_label, 12 zero bytes, float x, float y, float z, ... }
```

The label is resolved through the text table. Records whose coordinates are not finite or fall outside the map are dropped.

### `scenarios.tsv`: NPC scenario names

1. **The game's scenario registry** is a sorted table of `{ u32 scenario_hash, u32 small_index }` pairs. It is found from one known hash: `stand_shopkeeper` = `0x2380A8BF`. The right hit is the one whose neighbours are ascending hashes with small indices.
2. **Candidate names** come from animation dictionary names. A scenario's name is its animation folder: `ambient@scenarios@sit@bench@drink@male_a@...` plays the scenario `sit_bench_drink`. That is the path after `ambient@scenarios@`, up to the first gender or variant folder, with `@` replaced by `_`. `itemuse_<name>` variants exist too.
3. A candidate is kept **only if its joaat is in the registry**, so every listed name is certain up to a 32-bit collision.

### `radio.tsv`: songs, artists, stations

These are entries of the text table that hold radio song titles, artists and station names, taken from the text table above.

### `districts.tsv`: position → district

The game's region polygons were not found in memory. Instead, many places carry their district in the name ("Fleeca - Washington Beach"). Every such place becomes a reference point of that district.

A district name is kept when it appears as a place-name suffix on at least two places more than 150 m apart, **or** when the game has a POI of kind 18 (the regions table) with exactly that name; that POI is then a reference point too. (The game's `region_*_name` strings were not found in memory, so no region label is used.) The district of any position is the district of its nearest reference points.

### `npc_outfits.json`: NPC outfits

Outfits of NPCs found in memory. `look` is the 12-byte look value, and `outfit` is its first 4 bytes. An earlier version also listed "labels": 4-byte values near the outfit that matched the text table. They turned out to be coincidences (vehicle names, radio, UI text) and were removed.

### `pois.tsv`: map points with a kind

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

`pois.tsv` and `places.tsv` are two different game tables that overlap. About half of the places sit within 15 m of a POI; the rest (bridges, depots, labs…) never get a map icon.

### `items.tsv`: item lists

The item database keeps sorted lists of u32 item hashes, and an item's hash is its text label. A list is accepted when:
- it is a strictly ascending run of at least 20 u32 values;
- more than 70% of its values are labels in the text table.

Addresses change between runs, so a list is identified by its first item hash and its length (for example `001C44E7+438`). Five lists were found, 749 items in total: consumables (438), two weapon and equipment lists (130 and 131), drinks and food (25), and melee weapons (25).

### `shops.tsv`: shops

20-byte records:

```
{ u32 shop_type, u32 flags, u32, u32 subtype, u32 shop_id }
```

In these records, bytes 1–3 of `flags` are equal and nonzero.

1. Start from a record whose type is `joaat("clothing")` and that has valid records on both sides.
2. Walk both ways while the records stay valid. This gives 152 shops.
3. **Name:** for each `shop_id`, the u32 8 bytes before an occurrence of that id in memory is a text label.
4. **Position:** taken from the POI with the same label. It is 0, 0, 0 when there is none.
5. **Type and subtype:** named from the game's strings, confirmed by joaat. They are left as hex when no string matches.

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
4. **Missing texts.** About 30 display names are not in our text table yet, so their `text` is empty.

**Cross-check (comparison only, not a source).** After the extraction, the keys were compared with a public native/model database. All 327 keys and all 327 names match.

## Checking against other projects

To see what is new, every value was searched for in the docs, SDK and profiles of the public GTA VI modding repos we know of. See `data/meta.json` for the numbers.
