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

All hashes in `data/` are written as 8-digit upper-case hex.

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

The district names kept are the game's region labels (`region_*_name`, resolved through the text table), plus place-name suffixes seen on at least two places far apart. The district of any position is the district of its nearest reference points.

### `npc_outfits.json`: NPC outfits

Outfits of NPCs found in memory. `look` is the 12-byte look value, and `outfit` is its first 4 bytes. An earlier version also listed "labels": 4-byte values near the outfit that matched the text table. They turned out to be coincidences (vehicle names, radio, UI text) and were removed.

## Checking against other projects

To see what is new, every value was searched for in the docs, SDK and profiles of the public GTA VI modding repos we know of. See `data/meta.json` for the numbers.
