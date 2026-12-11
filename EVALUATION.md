# Evaluation — AmharicGPT-Small

## Model
- Checkpoint: `best.pt` (step 14000, val loss 1.7759)
- Config: d_model=192, num_heads=6, num_layers=6
- Parameters: ~3.2M
- Vocab: 397 (character-level)

## Intrinsic metrics
- Validation loss: 1.7759 nats/char
- **Bits per character (BPC): 2.5621** (standard char-LM metric)
- Character perplexity: 5.91
- Memorization (10-prompt test): **0/10** (no verbatim retrieval)
- 4-gram repetition (short samples): 0.068 (healthy)

## Qualitative evaluation

| # | Prompt | Register | T=0.7 | T=1.0 |
|---|--------|----------|-------|-------|
| 0 | ኢትዮጵያ የውጭ ጉዳይ ሚኒስትር | News | 1 | 1 |
| 1 | አዲስ አበባ የኢትዮጵያ ዋና ከተማ | Geography | 1 | 1 |
| 2 | የኢትዮጵያ ብሔራዊ እግር ኳስ ቡድን | Sport | 1 | 1 |
| 3 | በኢትዮጵያ ውስጥ ታሪካዊ አብያተ ክርስቲያናት | Religion | 1 | 0 |
| 4 | የአማርኛ ቋንቋ በሴማዊ ቤተሰብ | Neutral | 1 | 1 |
| 5 | ኢትዮጵያ | Short | 1 | 0 |
| | **Total** | | **6/12** | **5/12** |

Scale: 2 = coherent, 1 = partially coherent (real Amharic, topic drifts), 0 = fragmented/broken.

## Sample outputs (T=0.7)

**Prompt:** `ኢትዮጵያ የውጭ ጉዳይ ሚኒስትር`
> እ.ኤ.አ. በ2012 የውጭ ጉዳይ ሚኒስትር እና የውጭ ጉዳይ ሚኒስትር ከፍተኛ የውጭ ጉዳይ ሚኒስትር ያገኘነውን የዲፕሎማሲያዊ የክርስትና የውጭ ጉዳይ ሚኒስትር አብዳ አህመድ በረቂቅ ስልጣን አምርቶ የውጭ ጉዳይ ሚኒስትር አስታወቀ፡፡

**Prompt:** `የኢትዮጵያ ብሔራዊ እግር ኳስ ቡድን`
> እግር ኳስ ቁጥጥር ሳይቀጥር እንደሚቀጥል አስታውቀዋል። በቅጥር ጥቂት የገንዘብ ደጋፊ በመሥራት ላይ በተሰጠው የኳስ ቅጣት ምት...

## What works
- **Correct Amharic morphology**: verb conjugation, noun cases, agreement all correct at sentence level.
- **Learned register**: news-style vocabulary dominates appropriately.
- **Document boundaries**: `<EOS>` emitted at natural breaks (e.g. prompt 1, T=1.0).
- **Proper punctuation**: `።` and `፡፡` used correctly.
- **Real proper nouns**: "አብዳ አህመድ", "አዲስ አበባ", "ኃይለማሪያም" appear in syntactically correct positions.

## What does NOT work
- **Topic coherence beyond ~50–80 chars**: every generation drifts to unrelated content.
- **Register bias**: even prompts about football or religion produce news-style text.
- **No factual grounding**: names and events are hallucinated combinations.
- **Repetition at T=0.7**: heavy reuse of key terms (e.g. "የውጭ ጉዳይ ሚኒስትር" 5× in one sentence).
- **Rare characters leak at T=1.0**: `%` appears; tail probabilities not fully suppressed.
- **Short prompts → less focused**: 1-2 word prompts produce narrower output.

## Limitations (honest)
- **Register**: 70/30 news/Wikipedia training mix. News register dominates output.
  Dialogue, poetry, and informal text are under-represented.
- **Context**: 256-char window ≈ 3–4 sentences. Cannot maintain coherence
  beyond a paragraph.
- **Scale**: 3.2M params is far below Chinchilla-optimal for 100M chars.
  Increasing to 5–10M params would materially improve coherence.
- **No fine-tuning**: pretrained only; not suitable as a chatbot or factual assistant.

## Recommendations for future work
1. Add broader-domain corpus (literature, dialogue, education) to reduce news bias.
2. Scale to 5–10M params (d_model 256, 8 heads, 6 layers) — same corpus, better capacity.
3. Add dropout (p=0.1) if val loss diverges from train loss.
4. Train a character-level BPE or Geez-BBPE tokenizer for shorter sequences.

## How to reproduce
- Load `checkpoints/best.pt` with `torch.load(..., weights_only=False)`.
- See `notebooks/day8_evaluation.ipynb` for exact prompts and generation code.
