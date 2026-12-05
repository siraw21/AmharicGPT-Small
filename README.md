# # AmharicGPT-Small

Small Amharic character-level text-completion model.

## Data
- Raw datasets, cleaning rules, licenses, and retention rates: see `data/raw/PROVENANCE.md`.
- Processed training data: `data/processed/train.jsonl`, `data/processed/val.jsonl` (not committed to git — see `.gitignore`).

## Structure
- `data/raw/` — untouched source files + PROVENANCE.md
- `data/processed/` — cleaned, deduplicated, split
- `notebooks/` — exploration
- `src/` — training code (Day 3+)
- `checkpoints/` — model checkpoints (Day 3+)
