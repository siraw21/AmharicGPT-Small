# AmharicGPT-Small — Project State

## Goal

Build a small character-level Amharic text-completion model from scratch. Learner: beginner. Approach: learning by building, step-by-step, no wasted work.

## Progress

- **Day 1–2 — Dataset**: COMPLETE

  - Sources: rasyosef/amharic-news-category-classification (CC-BY-4.0), addisai/wikipedia-amharic (Apache-2.0)  
  - Mix: 70/30 news/wiki by character count, cross-deduped  
  - Total: 54,438 docs / 99.4M chars / 342 Ethiopic chars, 0 foreign-script  
  - Split: 53,350 train / 1,088 val (seed=42)  
  - Files: data/processed/{train,val,mixed\_clean}.jsonl  
  - Docs: data/raw/PROVENANCE.md  
- **Day 3 — Tokenization**: COMPLETE

  - Character-level tokenizer, vocab size 397 (395 regular \+ <UNK> + <EOS>)  
  - Context length: 256  
  - Concatenate \+ chunk with <EOS> between docs  
  - train\_tokens.npy: (379,434, 257\) uint16  
  - val\_tokens.npy:   (7,705, 257\) uint16  
  - Files: data/processed/{vocab.json, train\_tokens.npy, val\_tokens.npy, TOKENIZER.md}  
- **Day 4–5 — GPT architecture**: COMPLETE

  - MiniGPT: embedding → 4 transformer blocks → lm\_head  
  - Config: d\_model=128, num\_heads=4, num\_layers=4, \~1.5M params  
  - Causal mask verified (past cannot see future)  
  - Forward/backward verified, gradients flow to all params  
  - Generate method produces valid (nonsense) Amharic  
  - Checkpoint save/load verified (init\_model.pt)  
- **Day 6–7 — Training**:  COMPLETE
- Config B: d_model=192, num_heads=6, num_layers=6, ~3.2M params
  - 15,000 steps, batch 32, warmup 200, cosine decay LR (3e-4 → 3e-5)
  - AdamW, weight_decay=0.1, grad_clip=1.0
  - Best val loss: 1.7759 | Training time: 29.4 minutes
  - Memorization check: 0/10 ✅ | Repetition score: ___ (fill after run)
  - Generated text at T=0.7 is coherent news-style Amharic
  - Checkpoints: checkpoints/best.pt, latest.pt, loss_curve.png

&nbsp;  
- **Day 8 — Evaluation**: COMPLETE
  - BPC: 2.562 | Char perplexity: 5.91 | Memorization: 0/10
  - Qualitative: 6/12 (T=0.7), 5/12 (T=1.0) — grammatical sentences, topic drifts after ~50-80 chars
  - Register bias confirmed (news-dominant even on sport/religion prompts)
  - <EOS><EOS>boundary correctly learned
  - File: EVALUATION.md

- **Day 9–10 — Publish**: planned

## How to load data (for any Day 4+ session)

```
import numpy as np, json

PROJECT_ROOT = '/content/drive/MyDrive/AmharicGPT-Small'
train = np.load(f'{PROJECT_ROOT}/data/processed/train_tokens.npy', mmap_mode='r')
val   = np.load(f'{PROJECT_ROOT}/data/processed/val_tokens.npy',   mmap_mode='r')
vocab = json.load(open(f'{PROJECT_ROOT}/data/processed/vocab.json'))
char2id = vocab['char2id']
id2char = {v: k for k, v in char2id.items()}

# One training batch (input, target):
x = train[i, :-1]   # shape (256,) uint16
y = train[i, 1:]    # shape (256,) uint16
```

## Key constraints

- Character-level only (no BPE / sentencepiece)  
- Context length 256 (do not change mid-training; can revisit to 512 later)  
- Model target: \~5–15M parameters (small, fast on Colab free tier)  
- Learning by building — explain *why* each choice, not just *how*

## Repo

- GitHub: [https\://github.com/siraw21/AmharicGPT-Small](https://github.com/siraw21/AmharicGPT-Small)  
- Drive: /content/drive/MyDrive/AmharicGPT-Small

## Environment quirks learned

- Colab runtime resets lose everything not on Drive — always mount first  
- Linux filenames are case-sensitive: Provenance.md \!= PROVENANCE.md  
- GitHub blocks files \>100 MB — .npy and .jsonl are .gitignore'd  
- is\_ethiopic / encode / decode helpers must be redefined per notebook (or moved to src/amharic\_utils.py at start of Day 4\)

## What the next session should do

Start Day 4: implement the GPT architecture.

1. Token embedding layer (397 \-\> d\_model) \+ positional embedding  
2. Single-head self-attention  
3. Multi-head self-attention  
4. Feed-forward block  
5. Residual connections \+ layer norm  
6. Full transformer stack  
7. Output projection (d\_model \-\> 397\)  
8. Cross-entropy loss  
9. Forward \+ backward pass on a sample batch

Deliverable: a working model that runs forward and backward and shows decreasing loss over a handful of batches.