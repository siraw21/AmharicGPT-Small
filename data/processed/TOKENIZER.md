# Character-Level Tokenizer

## Design
- **Unit:** one token = one Unicode character (Ethiopic script)
- **Vocab size:** 397 (395 regular chars + 2 special tokens)
- **Special tokens:** `<UNK>` = id 0, `<EOS>` = id 1
- **Context length:** 256 characters
- **Storage dtype:** uint16 (max id 396 < 65535)

## Vocabulary composition
- Ethiopic characters: 342
- Non-Ethiopic (punctuation, digits, whitespace): 53

## Files
- `vocab.json` — {"char2id": {...}, "special_tokens": ["<UNK>", "<EOS>"]}
- `train_tokens.npy` — shape (379434, 257), one row per training sample
- `val_tokens.npy` — shape (7705, 257), one row per validation sample

## Training convention
Each row is `context_length + 1` integers:
- Input for the model:  `row[:-1]`  (shape (256,))
- Target for the model: `row[1:]`   (shape (256,))

The model predicts `target[i]` from `input[:i+1]`.

## Token counts
- Train stream: 97,514,766 tokens (53,350 docs + EOS markers)
- Val stream:   1,980,370 tokens (1,088 docs + EOS markers)
- Train chunks: 379,434  (discarded tail: 228 tokens)
- Val chunks:   7,705  (discarded tail: 185 tokens)

## Why character-level
Amharic uses the Ge'ez script, which generic BPE tokenizers fragment
into many byte-level tokens. Character-level sidesteps tokenizer training
entirely and gives a compact 397-token vocabulary that maps 1:1 to
Unicode codepoints — no unknown-token risk on any char present in training.

## Why concatenate + chunk
Per-document padding wastes 30-50% of compute on short docs. Concatenating
all documents into one stream (with <EOS> between) uses every token
efficiently, letting a fixed-size context see real text 100% of the time.
