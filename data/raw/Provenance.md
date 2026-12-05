\# AmharicGPT-Small — Data Provenance

&nbsp;

\#\# Sources

\- \*\*Primary:\*\* \`rasyosef/amharic-news-category-classification\` — \*\*CC-BY-4.0\*\*

&nbsp;&nbsp;\- Attribution required on model publication.

&nbsp;&nbsp;\- 6 categories (Local News, Entertainment, Sports, Business, International, Politics).

&nbsp;&nbsp;\- Format: \`headline\\n\\narticle\` concatenated per document.

\- \*\*Secondary:\*\* \`addisai/wikipedia-amharic\` — \*\*Apache-2.0\*\*

&nbsp;&nbsp;\- Machine-translated from English (Nov 2023, Addis AI Aleph). Translationese risk noted.

&nbsp;&nbsp;\- Format: \`text\_amharic\` field per document.

&nbsp;

\#\# Excluded sources (and why)

\- \`Reubencf/Amharic\_corpus\` (MIT) — 11% empty, 15% dup, median 178 chars, political/church only.

\- \`rasyosef/amharic-sentences-corpus\` — sentence-level unit, unsuitable for document-level completion; license unclear.

\- \`Yimam et al. sentence corpus\` — same reasons.

&nbsp;

\#\# Cleaning pipeline

1\. Download raw layers unchanged to \`data/raw/\`.

2\. Filter each source:

&nbsp;&nbsp;&nbsp;\- Reject if Ethiopic ratio of non-space chars \< 50%.

&nbsp;&nbsp;&nbsp;\- Reject if non-Latin foreign-script ratio \> 5% (catches CJK, Thai, Malayalam, etc.).

&nbsp;&nbsp;&nbsp;\- Strip all characters not Ethiopic or allowed punctuation (Latin names, markup, digits outside numbers removed).

&nbsp;&nbsp;&nbsp;\- Normalize \`\\xa0\`→space, \`‹›\`→\`"\`, collapse whitespace.

&nbsp;&nbsp;&nbsp;\- Require ≥100 Ethiopic chars after strip.

3\. Cross-source deduplicate (MD5 of whitespace-normalized text).

4\. Subsample Wikipedia to hit news:wiki \= 70:30 by \*\*character count\*\*.

5\. Split 98/2 train/val by document (seed=42).

&nbsp;

\#\# Actual numbers (final)

\- Raw news downloaded: \*\*50,000\*\*

\- Raw wiki downloaded: \*\*15,000\*\*

\- After cleaning — news: \*\*49,361\*\* (dropped 610\)

\- After cleaning — wiki: \*\*13,689\*\* (dropped 1,311)

\- Cross-source duplicates removed: \*\*115\*\*

\- Final mix — news: \*\*49,246 docs / 69.6M chars\*\*

\- Final mix — wiki: \*\*5,192 docs / 29.9M chars\*\*

\- Total: \*\*54,438 docs / 99.4M chars\*\*

\- Character inventory: \*\*342 Ethiopic / 395 unique / 0 foreign-script\*\*

\- Train: \*\*53,350 docs / 97.5M chars\*\*

\- Val: \*\*1,088 docs / 2.0M chars\*\*

&nbsp;

\#\# Known limitations

\- Wikipedia source is machine-translated; \~30% of training text may carry translationese.

\- Both sources are news-adjacent register; general-domain completion is future work.

\- Day 2 candidate: add \`LocaleNLP/AfriCorpus-v1\` (Amharic, CC-BY-4.0) for general-domain text.

&nbsp;

\#\# Date built

\<2026-5-12\>

&nbsp;