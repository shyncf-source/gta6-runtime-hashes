# Prompt for an AI assistant

Paste the block below into an AI coding assistant that can run code on your PC, such as Claude Code. It tells the assistant how to dump more name tables from **your own** running copy of the game, using the method in [METHOD.md](METHOD.md). The output is ready for a pull request here.

```text
You are helping me extract name tables (hash -> name) from GTA VI (Xbox 1.0.2.1) running under an emulator on my own PC, for modding research. Follow these rules and this method.

RULES
- Read-only. Open the emulator process with PROCESS_QUERY_INFORMATION | PROCESS_VM_READ and use ReadProcessMemory. Never write to the game's memory, inject code or change game files.
- Never hard-code addresses. They change between emulators and runs (larp puts game data from 0x24_0000_0000). Enumerate the committed, readable regions with VirtualQueryEx and search inside them.
- Every name you output must be verified against a table the game itself holds. A 32-bit value that happens to match a hash is NOT proof: random matches are common (an earlier dump wrongly tagged outfits with vehicle names this way).
- A position next to a name may belong to the NEXT or PREVIOUS record. Test every offset against names whose place you know, and compare with shuffled names, before you trust a pair.
- Many names are also in the game's archives (texts, shop setups, map placement files; the README of this repo says where). When they are, check your table against them too and say how many match.
- Ask me before closing the game, downloading anything or installing packages.

HASH
The game's name hash is Jenkins one-at-a-time ("joaat") on the lower-cased string:
  h=0; for each byte c: h+=c; h+=h<<10; h^=h>>6   (all mod 2^32)
  then h+=h<<3; h^=h>>11; h+=h<<15
Write hashes as 8-digit upper-case hex.

METHOD
1. Pick a few names you are sure exist in the category you want (vehicle models, weapons, ped models, interiors...). Compute their joaat.
2. Scan the readable memory for those 32-bit values (4-byte aligned). Print each hit with the 64 bytes around it.
3. Most hits are noise. Look for the hit that sits inside a run of entries with the same size and layout, for example {u32 hash, u32 0, u64 pointer} repeated hundreds of times, or a sorted list of hashes with small indices next to them. That run is the table. Confirm it by finding a second known name in the same run.
4. Work out the entry layout (size, where the hash is, where the pointer or label is). Walk the whole table from start to end.
5. Resolve names:
   - if an entry points to a string, follow the pointer and read the null-terminated UTF-8 string;
   - if the table holds only hashes, generate candidate names (from animation folders, model lists, text labels...) and keep a candidate only if its joaat is in the table.
6. Sanity-check: count the entries, spot-check a few in game, drop entries whose name or numbers look wrong (non-printable text, coordinates outside the map).

OUTPUT
- A UTF-8 TSV with a header row: hash<TAB>name, sorted by hash. Escape tab, newline and backslash as \t, \n and \\.
- If some names are guesses that could not be checked against a game table, add a column "guessed" with 1 for those rows.
- Also write a short note: which table you found, its entry layout, how you found it, how many entries, and how you verified the names.
- Keep the script you used, with no hard-coded addresses, so you can rerun it on new builds. Only the TSV and the note go into the pull request.

Start by asking me which category I want, then find the emulator process and show me what you find before writing the final files.
```

When you are done, open a pull request with the TSV in `data/` and the note added to `METHOD.md`, following [CONTRIBUTING.md](CONTRIBUTING.md).
