# Contributing

**The project is finished and no longer takes contributions.** For current work, see [Florinida Research Library](https://github.com/ItsMK1/florinida-research-library) and [Kerosene Research](https://kerosene.gg/research/).

The format rules below are kept for anyone who wants to continue the data in a fork.

- **Format:** UTF-8 TSV with a header row, `hash<TAB>value`, hash as 8-digit upper-case hex. Escape a tab, newline or backslash inside a value as `\t`, `\n` or `\\`. Keep rows sorted by hash.
- **New sections:** in your fork, add a new file in `data/`, for example `data/peds.tsv`. Add a row for it in the README table and a short note in `METHOD.md` saying how it was obtained.
- **Game build:** say which build the data comes from. Everything here is Xbox 1.0.2.1. If it comes from another build, say so.
- **Certainty:** say whether each name was **checked** against a game table (as in `scenarios.tsv`) or only guessed. Mark guesses with a `guessed` column. When the same data is in the game's archives (texts, setups, map files: see "Reading the game files directly" in the README), check it there too and say so.
- **No game files:** do not include extracted files, audio, models or textures. Only hashes, names and numbers.
