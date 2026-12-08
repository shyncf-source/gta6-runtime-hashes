# GTA VI runtime data dump: Xbox build 1.0.2.1

This repository holds data read from the memory of the running game (Xbox 1.0.2.1, under the larp emulator). We collected it while building an NPC AI mod.

We checked it against the public GTA VI modding projects we know of, such as VISE. Almost none of it is in them, so it may be useful to other people.

**How it was made:** see [METHOD.md](METHOD.md). **Contributing more indexes:** see [CONTRIBUTING.md](CONTRIBUTING.md). To build your own scanner with an AI assistant, use the prompt in [LLM_PROMPT.md](LLM_PROMPT.md).

**Download everything:** go to [Releases](../../releases/latest) and get the zip there. Each version of the data is one release.

## Files

The `.tsv` files are UTF-8 with a header row, one entry per line and tab-separated columns. GitHub shows them as searchable tables.

| File | Entries | Columns |
|---|---|---|
| [`data/texts.tsv`](data/texts.tsv) | 100,783 | `hash`, `text` (the game's text table) |
| [`data/streets.tsv`](data/streets.tsv) | 2,206 | `hash`, `street` |
| [`data/radio.tsv`](data/radio.tsv) | 1,695 | `hash`, `name` (song, artist or station) |
| [`data/scenarios.tsv`](data/scenarios.tsv) | 742 | `hash`, `scenario` (NPC scenario names, each checked against the game's own scenario table) |
| [`data/places.tsv`](data/places.tsv) | 1,283 | `name`, `x`, `y`, `z`, `label` (named map places) |
| [`data/districts.tsv`](data/districts.tsv) | 364 points, 35 districts | `district`, `x`, `y`, `nearest_place`. The district of any position is the district of its nearest points. |
| [`data/pois.tsv`](data/pois.tsv) | 1,385 | `name`, `x`, `y`, `z`, `kind`, `flags`, `label` (map points: businesses, missions, activities, homes…) |
| [`data/items.tsv`](data/items.tsv) | 749 in 5 lists | `list`, `item`, `text` (consumables, weapons, food…) |
| [`data/shops.tsv`](data/shops.tsv) | 152 | `type`, `subtype`, `name`, `x`, `y`, `z`, `id`, `label` |
| [`data/vehicles.tsv`](data/vehicles.tsv) | 327 | `model_hash` (64-bit), `model_name`, `model_name_guessed`, `label`, `text`, `make_label`, `make`, `class_label`, `class` |
| [`data/npc_outfits.json`](data/npc_outfits.json) | 64 | outfit hash (first 4 bytes of the look) and the full look bytes |
| [`data/meta.json`](data/meta.json) | — | counts, section descriptions, overlap check |

## Notes

- **Language:** the strings are the game's **Brazilian Portuguese (pt-BR)** localisation. The hashes do not depend on the language, so you can join them with the text of other languages.
- **Hashes:** 32-bit, upper-case hex, as the game stores them. Vehicle model keys are 64-bit (see METHOD.md).
- **Escapes:** a tab, newline or backslash inside a value is written as `\t`, `\n` or `\\`. Only two texts have one.
- **Source:** everything was observed live in memory. Nothing comes from static RE or from other projects' data.
- **Overlap with public projects** (checked 2026-12-08 on the v1 data; the NPC dialogue and subtitle lines added in v2 were not compared):

  | Section | Already public |
  |---|---|
  | texts | 24 of a 3,000 sample |
  | street names | 53 of 1,541 (1 hash) |
  | scenarios | 2 of 742 |
  | radio | 93 of 1,580 |
  | districts | 11 of 33 names, with no positions |

## Licence

This is shared for modding research and contains no game files. The strings and names are game text and belong to their owner. Credit is welcome but not required.
