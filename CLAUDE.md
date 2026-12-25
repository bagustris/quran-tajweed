# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Tajweed annotation data for the Qur'an (riwayat hafs). The pre-built output is `output/tajweed.hafs.uthmani-pause-sajdah.json`. The classifier can regenerate this file from a Tanzil.net Uthmani text input.

> **Note:** This project is not actively maintained. The [Quran.com API](https://quran.api-docs.io/v4/quran/get-uthmani-script-of-ayah) is the recommended alternative.

## Running the Classifier

```bash
# Generate tajweed annotations from Tanzil.net "Text (with aya numbers)" format
python tajweed_classifier.py < quran-uthmani.txt > output/tajweed.hafs.uthmani-pause-sajdah.json
```

The classifier expects input lines in the format `surah|ayah|text` (pipe-delimited), skipping lines that don't match. It uses `multiprocessing.Pool` for parallel ayah processing. Decision trees are loaded from `rule_trees/*.json`.

## Architecture

### Two-file structure

- **`tree.py`** — pure data structures: `Exemplar` (feature vector), `BooleanTreeNode` / `FinalTreeNode`, and `tree2json` / `json2tree` serializers.
- **`tajweed_classifier.py`** — everything else: feature extraction, exemplar generation, tree traversal, and the main classification pipeline.

### Decision tree pairs per rule

Each tajweed rule has two decision trees: a **start** tree and an **end** tree, stored as `rule_trees/<rule>.start.json` and `rule_trees/<rule>.end.json`. Classification walks the text character by character, using the start tree to open an annotation and the end tree (shared across all rules via a single `"END"` exemplar generator) to close it.

### Feature extraction (`attributes_for`)

Features are extracted per character position within a sliding window. The attribute naming convention is:

- `0_<attr>` — the current character/letter
- `-N_<attr>` — N letters behind (lookbehind)
- `N_<attr>` — N letters ahead (lookahead), with no plus sign, e.g. `1_has_explicit_sukoon`

A "letter" is a base Unicode character plus any following combining diacritics (`Mn` category), except dagger alif (`ٰ`) which counts as its own base character. Context window sizes per rule are defined in `context_size_map` inside `exemplars_for`.

### Basmala handling

For surahs other than 1 and 9, ayah 1 has its basmala (first 4 words) stripped before classification. The offset is saved and re-applied to all annotation indices before returning.

## Output JSON schema

```json
[
  {
    "surah": 1,
    "ayah": 1,
    "annotations": [
      { "rule": "madd_6", "start": 245, "end": 247 }
    ]
  }
]
```

`start` and `end` are Unicode codepoint offsets (not byte offsets) into the Tanzil.net Uthmani text. Use the pinned copy of `quran-uthmani.txt` referenced in the README — the Tanzil encoding has changed since the annotations were generated.
