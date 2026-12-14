# CKTN Data & Preliminary Tokenizer Benchmark — Quân

## Tóm tắt phần trình bày (Executive Summary)

This section examines the Tày–Nùng portion of the CKTN benchmark (5,078 news articles; 2.20M whitespace syllable units in `content`) and evaluates how five tokenizers—three decoder-only LLMs (`Qwen2.5-0.5B`, `Llama-3.2-1B`, `Gemma-3-1B`) and two multilingual encoders (`RemBERT`, `CKTN-ELECTRA`)—segment the full 1,016-article pretraining development set under NFC normalization. We find that all three decoder LLMs severely over-fragment Tày–Nùng syllables (`86.94%–91.09%` isolated split rate; `811.1–858.1` tokens/article), with our target model `Qwen2.5-0.5B` fragmenting worst (`1.9720` fertility, `+60.8%` more tokens/article than `CKTN-ELECTRA`'s `533.7`), while `Gemma-3-1B` (`262,145` vocab > `CKTN-ELECTRA`'s `254,513`) demonstrates that language-specific vocabulary allocation—not raw vocabulary size—drives compression efficiency.

---

## Slide 10: CKTN Tày–Nùng Corpus & Benchmark Splits

**Nội dung trên slide (On-slide content):**
- **Subtitle:** First public digital Tày–Nùng corpus in Vietnam · 100% VOV4 broadcast news (Feb 2026).
- **Card 1 — Corpus Scale & Pretraining Split (80 / 20):**
  - `5,078` news articles · `2.20M` whitespace syllables (`1,761,537` train + `442,120` dev); paper totals: `68,487` sentences · `2.50M` (`2,495,431`) BPE tokens.
  - Proportional 80/20 bar: `4,062` train articles (`1.76M` syllables, for CPT) vs. `1,016` dev articles (`442,120` syllables, fully benchmarked).
  - Dev article length: mean `435.2` · median `239.0` · max `3,149` syllables/article.
- **Card 2 — Downstream Benchmark Splits (Separate Protocols):**
  - 9-Class Category Classification: `3,184` train | `556` dev | `934` test (`4,674` docs across top 9 categories).
  - Summary–Article Retrieval: `5,016` matched pairs (`70/30` document-level split).
  - Note: The `80/20` CPT split is drawn independently of the 9-class classification split (`seed 42`).
- **Right Card — JSON Record Schema (Dev Sample #0) & Measurement Protocol:**
  - Seven fields: `site` (`"VOV"`), `category` (`"TIN_TUC_SU_KIEN"`), `url`, `title` (`"THEN BÌNH LIÊU CHANG 60 PI TẲNG CÓ SLẢNH..."`), `summary`, `tags`, and highlighted `content` (`"THEN BÌNH LIÊU CHANG 60 PI TẲNG CÓ SLẢNH QUẢNG NINH\nBoong hây xày tẻo mừa..."`).
  - Benchmark rule: `content` field only (avoids double-counting `title`/`summary`) → Unicode `NFC` normalization → tokenize full article without truncation or special tokens.

**Lời nói (Speaker notes — ~2 minutes):**
> Moving from related work to our empirical setup, let us first look at the data we use: the Tày–Nùng portion of the newly released CKTN corpus, which is the first publicly available task-ready digital corpus for Tày–Nùng in Vietnam, collected around February 2026. Although the full three-language CKTN benchmark aggregates five outlets—including Voice of Vietnam and the Ethnic Minority and Mountainous Regions portal—Table 4 of the CKTN paper and our own metadata inspection confirm that 100 percent of the 5,078 Tày–Nùng articles come from VOV4, Vietnam's national ethnic-minority broadcast service.
>
> It is important to distinguish the two data splits shown on the left. For unsupervised continued pretraining, CKTN partitions all 5,078 articles 80/20 into 4,062 training and 1,016 development articles. Across the `content` field alone, we measure 2.20 million whitespace-delimited syllable units—specifically 442,120 units in the dev set, with a median article length of 239 syllables and a long tail up to 3,149 syllables—whereas the paper reports 68,487 sentences and roughly 2.50 million subword tokens. Downstream evaluation uses separate protocols: category classification keeps the nine largest categories with 3,184 train, 556 dev, and 934 test documents, while retrieval uses 5,016 summary–article pairs.
>
> On the right, each JSON record contains seven fields. In our preliminary tokenizer benchmark, we strictly extract `content` only, normalize it to Unicode NFC so precomposed and decomposed Vietnamese-style tone marks are treated identically, and encode full articles without truncation or special tokens so that `title` and `summary` text are never double-counted.

**Nguồn (Sources):**
- Dinh, Vo et al. (2026), *CKTN v5* (`arXiv:2607.08362v5`): Section 3.1 (p. 4), Limitations (p. 10), Appendix A (p. 13), Table 4 (p. 14), and Appendix F (pp. 20–21).
- Direct measurement on official CPT splits (`tay_nung_train.json`, `tay_nung_dev.json`): `corpus_summary.csv`, `site_distribution.csv`, `record_preview.json`.

---

## Slide 11: Category Imbalance & Corpus Characteristics

**Nội dung trên slide (On-slide content):**
- **Subtitle:** Top 2 broadcast sections hold `54.2%` of articles · `15.4×` max-to-min skew across `13` raw categories.
- **Left Card — Horizontal Bar Chart of All 13 Raw Categories in Tày–Nùng CPT Corpus (`n = 5,078`):**
  - *Top 2 dominant (`54.2%`):* Daily Radio Program `1,574 (31.0%)`, News & Events `1,179 (23.2%)`.
  - *Ranks 3–9 (retained in 9-class classification task, `4,674` docs total across top 9):* Tày–Nùng Music `496 (9.8%)`, New Music `287 (5.7%)`, Tourism `212 (4.2%)`, Farmers' Friend `202 (4.0%)`, Ethnic Culture `192 (3.8%)`, Good People & Deeds `191 (3.8%)`, Health & Life `173 (3.4%)`.
  - *Ranks 10–13 (excluded tail):* Policy & Law `168 (3.3%)`, Folk Songs `158 (3.1%)`, Listeners & Program `144 (2.8%)`, Village Stories `102 (2.0%)`.
  - Note: Classification retains top 9 classes (`4,674` docs) and evaluates with Macro-F1 due to heavy skew.
- **Right Column — Highlight & Three Limitations:**
  - *Vietnam Ethnic Minority Relevance:* `>2.8M` Tày & Nùng speakers in northern Vietnam; Latin tone orthography with distinct clusters (`sl-`, `phj-`) and `18.2%` `"Việt Nam"` administrative loanword contact.
  - *1 · Formal Broadcast Register Only:* State-media news articles & timestamps; lacks informal speech or everyday code-switching.
  - *2 · Tày and Nùng Share One Label:* Two related Kra-Dai varieties merged under `"tay_nung"`; no variety-level split.
  - *3 · Licensing & Overlap Caveats:* No standalone corpus license beyond public URLs · `3` exact train/dev duplicate texts kept as-is.

**Lời nói (Speaker notes — ~2 minutes):**
> Slide 11 highlights both why this corpus matters for Vietnamese NLP and the data constraints we must keep in mind when interpreting results. First, on the top right, Tày and Nùng together represent over 2.8 million speakers across northeastern Vietnam—making them Vietnam's largest ethnic-minority language cluster. Linguistically, Tày–Nùng uses a Latin-based orthography with Vietnamese-style tone diacritics, which creates moderate lexical overlap on administrative terms—for instance, "Việt Nam" appears in 18.2 percent of articles—while retaining distinctive Kra-Dai consonant clusters like `sl-` and `phj-` that standard multilingual tokenizers rarely allocate dedicated tokens to.
>
> At the same time, our audit of all 5,078 CPT records exposes four practical limitations. First, on the left chart, topic coverage across the 13 raw website categories is heavily skewed toward broadcast journalism: Daily Radio Program with 1,574 articles and News & Events with 1,179 articles account for 54.2 percent of the entire sub-corpus—a 15.4-to-1 ratio over Village Stories at 102 articles. Because the four smallest categories have only 102 to 168 documents each, the CKTN classification benchmark retains only the top nine classes and uses Macro-F1 rather than accuracy as its primary metric.
>
> Second, because every text comes from state radio and news portals, the corpus reflects formal journalistic register—including datelines and timestamps—rather than everyday conversational Tày–Nùng. Third, Tày and Nùng are grouped under a single `"tay_nung"` label, preventing variety-specific analysis. Finally, the dataset carries no standalone license separate from the public institutional URLs, and our SHA-256 check found 3 exact duplicate article texts across train and dev, which we preserve untouched so our numbers remain 100 percent reproducible on the official split.

**Nguồn (Sources):**
- Dinh, Vo et al. (2026), *CKTN v5*: Section 3.1 (p. 4), Limitations & Ethical Statement (p. 10), Table 6 & Table 7 (p. 15, loanword penetration), Appendix D (p. 17, `sl-`/`phj-` orthography), and Appendix E (pp. 18–20, `>1.8M` Tày and `>1.0M` Nùng demographic context).
- Direct measurement on CPT corpus: `category_distribution.csv`, `duplicate_texts.csv`. *(Note: Table 6 on p. 15 of CKTN v5 prints train-only counts `1,248 / 951 / 397 / 233 / 170` despite its "Train + Dev combined" caption; our chart reports the verified `train + dev` totals summing to `5,078`.)*

---

## Slide 12: Tokenizer Benchmark on Full Development Set

**Nội dung trên slide (On-slide content):**
- **Subtitle:** `1,016` dev articles · `442,120` whitespace units (`≈` Tày–Nùng syllables) · `NFC` · no truncation · `0% UNK`.
- **6-Column Benchmark Table (sorted by Fertility ↓):**

| Tokenizer | Architecture & Type | Vocab Size | Fertility ↓ | Split Syllables ↓ | Tokens / Article ↓ |
|---|---|---:|---:|---:|---:|
| **CKTN-ELECTRA** | Encoder · SP Unigram (+4.2K) | 254,513 | **1.2265** | **18.44%** | **533.7** *(reference)* |
| RemBERT | Encoder · SP Unigram | 250,300 | 1.7766 | 59.19% | 773.1 |
| Gemma-3-1B | Decoder · SentencePiece | **262,145** *(largest)* | 1.8640 | 86.94% | 811.1 |
| Llama-3.2-1B | Decoder · Byte-level BPE | 128,256 | 1.9003 | 91.04% | 826.9 |
| **Qwen2.5-0.5B ★** | Decoder · Byte-level BPE | 151,665 | **1.9720** | **91.09%** | **858.1** *(+61% vs CKTN)* |

- **Three Metric Definition Cards:**
  - *Pooled Fertility:* Total dev tokens ÷ `442,120` syllables (`871.9K` Qwen vs. `542.3K` CKTN).
  - *Isolated Split Rate:* `%` syllable occurrences split into `≥2` tokens when encoded independently without leading space (distinct from paper's continuation-token ratio).
  - *0.00% UNK Across All 5:* Decoders never emit `UNK`—they shatter accented vowels into raw UTF-8 bytes or characters.
- **Bottom Summary Banner:**
  - *Decoders Split 87%–91% of Syllables:* `811–858` tokens/article vs. `534` for `CKTN-ELECTRA`.
  - *Measurement Scope & Caveat:* Measures Tày–Nùng compression only; no parallel English premium claim.

**Lời nói (Speaker notes — ~2 minutes):**
> With those measurement rules fixed, Slide 12 presents our tokenizer benchmark across all 1,016 development articles—442,120 whitespace-delimited units in total. In Tày–Nùng orthography, whitespace separates monosyllabic morphemes rather than multi-syllable words, so each unit approximates a syllable, including attached punctuation in raw news text. Following Rust et al. (2021), we compute pooled corpus-level fertility—total document tokens divided by total syllables—so short headlines do not receive the same weight as 3,000-syllable radio transcripts. For split-syllable rate, we encode each unique unit in isolation without a leading space and weight by dev frequency, ensuring a consistent cross-tokenizer metric across both fast byte-level BPE and slow SentencePiece models. Note that this is an occurrence-weighted split-syllable rate, so it should not be equated with the paper's token-level continuation-token ratio of 5.6 percent and 44.5 percent.
>
> Looking at the table, the divide between domain-adapted encoders and general-purpose decoder LLMs is stark. Every modern decoder LLM splits between 86.9 percent and 91.1 percent of Tày–Nùng syllable occurrences. Our target base model, Qwen2.5-0.5B, has the highest fertility at 1.9720—requiring 858.1 tokens per article, or 61 percent more tokens than CKTN-ELECTRA's 533.7. Notice also that all five tokenizers record 0.00 percent UNK tokens: zero UNK does not mean good coverage, because byte-level BPE falls back to individual UTF-8 bytes. Finally, because CKTN has no parallel English translations, we report exact Tày–Nùng compression metrics without claiming a numerical English tokenization premium ratio.

**Nguồn (Sources):**
- Rust et al. (2021), *How Good is Your Tokenizer?* (ACL, `arXiv:2012.15613`), Section 3 (pp. 3120–3121) for fertility and split-word definitions.
- Lee et al. (2026), *Equity with Efficiency* (`arXiv:2606.15044v1`), for intrinsic compression vs. downstream evaluation framing.
- Dinh, Vo et al. (2026), *CKTN v5*, Table 1 (p. 8) and Appendix F Eq. (7)–(9) (p. 21) for reference encoder tokenization metrics (`1.2414` vs. `1.8021` fertility when truncated/evaluated under paper protocol).
- Direct measurement: `benchmark_slide_table.csv`, `benchmark_all_models.csv`.

---

## Slide 13: Fragmentation Anatomy & Key Takeaways

**Nội dung trên slide (On-slide content):**
- **Subtitle:** Running headline (`11` units): `"THEN BÌNH LIÊU CHANG 60 PI TẲNG CÓ SLẢNH QUẢNG NINH"`.
- **Side-by-Side Tokenization Anatomy Cards:**
  - **Left — Qwen2.5-0.5B (Target Decoder): `27 tokens`** (`9` of `11` units split · accented vowels shattered into UTF-8 byte tokens):
    - `SLẢNH` → `[ĠSL]` `[áº¢]` `[NH]` *("Ả" → raw UTF-8 bytes)*
    - `CHANG / BÌNH` → `[ĠCH]` `[ANG]` · `[ĠB]` `[ÃĮ]` `[NH]`
    - `TẲNG` → `[ĠT]` `[áº²]` `[NG]` *("Ẳ" → raw UTF-8 bytes)*
    - Full dev average: `858.1` tokens/article · `91.09%` syllables split.
  - **Right — CKTN-ELECTRA (+4,213 Tokens): `16 tokens (-41%)`** (`8` of `11` units kept whole · preserves Tày–Nùng syllable boundaries):
    - `SLẢNH` → `[▁SLẢNH]` *1 whole syllable ("province")*
    - `CHANG / BÌNH` → `[▁CHANG]` · `[▁BÌNH]`
    - `TẲNG` → `[▁T]` `[Ẳ]` `[NG]` *3 Unicode chars (rare vowel)*
    - Full dev average: `533.7` tokens/article (`-38%`) · `18.44%` syllables split.
- **Three Synthesis Takeaway Cards:**
  1. *Worst Fragmenter: Qwen2.5* — `1.97` fertility (`1.61×` CKTN); dates & attached punctuation hit `12–23` tokens.
  2. *Big Vocab ≠ Low Fertility* — `Gemma-3` (`262K` > `CKTN` `255K`) still splits `86.9%` (`811` tok/doc). Domain coverage matters.
  3. *Compression ≠ Understanding* — In CKTN, vocab alone gave `0.005` Macro-F1 without calibrated CPT (Table 9).
- **Bottom Transition Banner (to Slides 14–18):**
  - *Next → Proposed Method (Slides 14–18):* Expand `Qwen2.5-0.5B` via In-Place BPE merges.
  - *Core Trade-off Question:* How much can `k ∈ {1K, 2K, 4K, 8K}` cut tokens while improving BPC & Macro-F1?

**Lời nói (Speaker notes — ~2 minutes):**
> Slide 13 zooms into a concrete 11-syllable VOV4 headline from our dev set—`"THEN BÌNH LIÊU CHANG 60 PI TẲNG CÓ SLẢNH QUẢNG NINH"`—to see *why* decoder fragmentation happens. On the left, Qwen2.5-0.5B breaks these 11 units into 27 tokens, splitting 9 out of 11 syllables. Look closely at genuine Tày–Nùng words such as `SLẢNH` ("province") and `TẲNG` ("establish"): those symbols `áº¢` and `áº²` are not encoding corruption—they are GPT-2-style byte-level BPE representations of raw UTF-8 byte pairs because Qwen lacks pre-merged tokens for Tày–Nùng consonant clusters combined with tone-marked vowels. Even unaccented `NINH` splits into three pieces (`ĠN`, `IN`, `H`). On the right, CKTN-ELECTRA—with just 4,213 added domain pieces—compresses the exact same headline into 16 tokens, keeping 8 of 11 units whole, including `▁SLẢNH` and `▁CHANG`, while rare tonal forms like `TẲNG` still split cleanly into three Unicode characters.
>
> Stepping back, three takeaways bridge our data analysis to our proposed method. First, Qwen2.5-0.5B fragments Tày–Nùng worst at 1.97 fertility—and in raw broadcast text, date ranges and phone numbers with attached punctuation split into 12 to 23 single-digit tokens. Second, a larger vocabulary does not automatically solve fragmentation: Gemma-3-1B has 262,145 tokens—larger than both RemBERT and CKTN-ELECTRA—yet still splits 86.9 percent of syllables and needs 811 tokens per article. What matters is targeted vocabulary allocation for Tày–Nùng. Third, compression alone is not language understanding: Table 9 of CKTN shows that adding vocabulary to RemBERT without an effective training recipe still collapsed at 0.0053 Macro-F1. That directly motivates Thịnh's section next: how much can we compress Qwen2.5-0.5B via In-Place BPE expansion across `k` from 1K to 8K while preserving or improving BPC and downstream Macro-F1?

**Nguồn (Sources):**
- Direct measurement: `example_tokenization.json`, `Qwen2_5-0_5B/fragmented_examples.csv`, `CKTN-ELECTRA/fragmented_examples.csv`.
- Dinh, Vo et al. (2026), *CKTN v5*, Appendix C Table 9 (p. 16) for the RemBERT vocabulary-augmentation ablation (`0.0012 → 0.0053` Macro-F1 under MLM vs. `0.7103` under calibrated RTD).

---

## Câu hỏi Q&A có thể gặp (Anticipated Q&A)

- **Q1: Why do Qwen2.5 and Llama-3.2 display garbled-looking tokens like `ÃĮ` or `áº¢` on Slide 13—is that a Unicode normalization bug?**
  → **Answer:** No, every string was normalized to `NFC` beforehand (`decoded` output matches the input character-for-character). `Qwen2.5` and `Llama-3.2` use GPT-2-style **byte-level BPE**, which maps all 256 raw UTF-8 byte values to printable Latin/extended-Latin symbols (e.g., `Ġ` = leading space `0x20`; `ÃĮ` = UTF-8 bytes `0xC3 0x8C` of `Ì`; `áº¢` = 3-byte UTF-8 sequence `0xE1 0xBA 0xA2` of `Ả`). Whenever an accented syllable is absent from BPE merges, the vowel shatters into multi-byte UTF-8 fragments.
- **Q2: Why does your RemBERT/CKTN-ELECTRA split-syllable ratio (`59.19%` / `18.44%`) differ from CKTN Table 1's Continuation-Token Ratio (`44.54%` / `5.61%`)—and why is your fertility slightly lower (`1.2265` vs. `1.2414`)?**
  → **Answer:** Two deliberate methodological differences:
  1. **Different denominator & unit:** CKTN's Continuation-Token Ratio (`CTR`, Appendix F Eq. 9, p. 21) is $\sum (|\text{tok}(w)| - 1) / \sum |\text{tok}(w)|$, whose denominator is *total subword tokens*, whereas our `split_word_ratio_pct` follows Rust et al. (2021) and measures the *percentage of whitespace-unit occurrences* that fragment into $\ge 2$ tokens when tokenized in isolation without a leading space.
  2. **Scope & truncation:** We measure `content` only across the 1,016 dev docs without the 512-token truncation used in CKTN's model scripts (Appendix F, p. 20), and whitespace tokenization leaves attached punctuation on words (e.g., `Quảng Ninh.`), which consistently adds a punctuation token to isolated units.
- **Q3: Why did you compute pooled corpus fertility (`total tokens / total syllables`) instead of averaging sentence-level or document-level fertility?**
  → **Answer:** Dev document lengths span two orders of magnitude (`median 239`, `mean 435.2`, `max 3,149` syllables). Unweighted per-sentence or per-document averaging over-weights short headlines and metadata lines; pooled fertility weights every syllable equally and reflects true total token cost and CPT compute across the corpus.
- **Q4 (Hard Q&A): You found 3 exact duplicate `content` texts between `tay_nung_train.json` and `tay_nung_dev.json`, and CKTN notes that the 80/20 CPT split is independent of the 9-class classification split. Doesn't that risk data leakage when evaluating your expanded Qwen models?**
  → **Answer:** Great catch—this affects our evaluation design in two ways:
  1. For **intrinsic BPC** on CPT dev (`1,016` docs), 3 overlapping articles out of 1,016 (`0.3%`) have negligible impact on corpus-level fertility, though Thịnh's CPT evaluation can additionally report BPC with those 3 SHA-256 hashes excluded as a sensitivity check.
  2. More importantly, because CKTN's 80/20 CPT split (`4,062` train) was drawn independently of the 9-class classification test set (`934` test; CKTN Limitations, p. 10 & Appendix F, p. 21), some classification test articles appear *unlabeled* inside CPT train. That matches CKTN-ELECTRA's own protocol (allowing fair comparison to CKTN), and in our own Qwen experiments we will explicitly check overlap hashes between CPT train and classification test and ensure **zero label leakage**.
- **Q5 (Hard Q&A): Since Tày–Nùng shares Latin script and ~18% administrative loanword hit rate with Vietnamese, how much of Qwen's fragmentation comes from native Tày–Nùng words versus Vietnamese loanwords or numbers/punctuation?**
  → **Answer:** Both contribute, in different ways. Qwen2.5's byte-level BPE fragments *even common Vietnamese-diacritic syllables* (`BÌNH` → `ĠB | ÃĮ | NH`, `QUẢNG` → `ĠQU | áº¢ | NG`) as well as native Tày–Nùng clusters (`SLẢNH` → `ĠSL | áº¢ | NH`, `TẲNG` → `ĠT | áº² | NG`), driving the 91.09% split rate. Meanwhile, `fragmented_examples.csv` shows that the *most extreme* per-unit token counts (`12–23` tokens) are dates, phone numbers, and decree codes (`(20/10/1930-20/10/2025)` → 23 tokens) because Qwen splits digits individually. This directly informs our candidate token filter in Method: when selecting top-`k` Tày–Nùng merges, we should inspect whether digits/punctuation dominate merges or whether In-Place BPE naturally prioritizes high-frequency Tày–Nùng syllables.
- **Q6 (Hard Q&A): Notice `zero_token_word_occurrences = 2` for `RemBERT` and `CKTN-ELECTRA` in `benchmark_all_models.csv`, while `0` for all three decoders. What caused that?**
  → **Answer:** Slow `RemBertTokenizer` applies SentencePiece NFKC/whitespace-control character normalization, which strips two standalone invisible/control-like whitespace units in `dev` to empty token lists (`[]`), whereas Hugging Face fast byte-level BPE tokenizers encode every non-whitespace byte sequence into at least one byte token. Two occurrences out of `442,120` (`0.00045%`) do not affect any 4-decimal metric, and our notebook explicitly logs `zero_token_word_occurrences` rather than silently dropping them.

---

## Code & số liệu (Code & Data Reproducibility)

- **Notebook in repository:** `notebooks/data_benchmark_colab.ipynb`
- **Archived Google Drive run & artifacts:** `cs418-seminar/results/20261213-213836-561227` (packaged as `20261213-213836-561227.zip`; run started `2026-12-14T00:52:30.787524+07:00`, config fingerprint `611bc5802782cfc4e98ee3e145a413f98d094d8ec1350f2eba4756ea5fe1825c`).
- **Software environment (`manifest.json` / `environment.txt`):**
  - Python `3.13.18` · `transformers==4.57.6` · `huggingface_hub==0.36.2` · `tokenizers==0.22.2` · `sentencepiece==0.2.3` · `protobuf==6.33.6` · `pandas==2.2.3` · `matplotlib==3.10.0`.
- **Verified Corpus Files (`TEXT_FIELDS=['content']`, Unicode `NFC`):**
  - `tay_nung_train.json`: `4,062` docs · `12,885,720` bytes · SHA256 `2e166cdae443526f09f8f1589d1ebd7c958325b7d0b74f34bc962eae0ffbd531` · `7,834,276` chars · `1,761,537` whitespace units (`mean 433.66`, `median 241.0`, `max 3,766`).
  - `tay_nung_dev.json`: `1,016` docs · `3,227,812` bytes · SHA256 `8f0ef87952460d011fd74c17aa3bcfdc50a656657efe1818b7742649f2677bee` · `1,963,218` chars · `442,120` whitespace units (`mean 435.16`, `median 239.0`, `max 3,149`).
  - Exact `content` SHA256 overlaps between `train` and `dev`: `3` (retained without modification).
- **Exact Tokenizer Revisions & Raw Benchmark Table (`benchmark_all_models.csv`):**

| Model | Hugging Face Repo | Commit SHA (`revision`) | Tokenizer Class (`is_fast`) | Base Vocab | Total Vocab (`len`) | Dev Docs | Whitespace Units | Total Tokens | Fertility | Tok / Doc | Split Units (%) | Split Occurrences | Zero-Tok Units | UNK (%) |
|---|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **CKTN-ELECTRA** | `nhatkhangdtp/CKTN-ELECTRA` | `7fee200f5d34` | `RemBertTokenizer` (`False`)* | 254,513 | 254,513 | 1,016 | 442,120 | 542,272 | **1.2265** | **533.73** | **18.4371%** | 81,514 | 2 | 0.00% |
| **RemBERT** | `google/rembert` | `65da5133da36` | `RemBertTokenizer` (`False`) | 250,300 | 250,300 | 1,016 | 442,120 | 785,462 | 1.7766 | 773.09 | 59.1939% | 261,708 | 2 | 0.00% |
| **Gemma-3-1B** | `google/gemma-3-1b-pt` | `fcf18a2a879a` | `GemmaTokenizerFast` (`True`) | 262,144 | 262,145 | 1,016 | 442,120 | 824,103 | 1.8640 | 811.13 | 86.9361% | 384,362 | 0 | 0.00% |
| **Llama-3.2-1B** | `meta-llama/Llama-3.2-1B` | `4e20de362430` | `PreTrainedTokenizerFast` (`True`) | 128,000 | 128,256 | 1,016 | 442,120 | 840,147 | 1.9003 | 826.92 | 91.0447% | 402,527 | 0 | 0.00% |
| **Qwen2.5-0.5B** | `Qwen/Qwen2.5-0.5B` | `060db6499f32` | `Qwen2TokenizerFast` (`True`) | 151,643 | 151,665 | 1,016 | 442,120 | 871,869 | **1.9720** | **858.14** | **91.0891%** | 402,723 | 0 | 0.00% |

*\*Note on `CKTN-ELECTRA`: Loaded with `use_fast=False` per author README; `extra_special_tokens` list in `tokenizer_config.json` was translated to `additional_special_tokens` for `transformers 4.57.6` compatibility and verified to preserve all `254,513` original SentencePiece + added token IDs exactly (`all_original_token_ids_preserved=True`). Full 40-char commit SHAs: `CKTN-ELECTRA`=`7fee200f5d342cc0ea2d277366f10451702e2289`, `RemBERT`=`65da5133da36e29dfca67d4f0dd9f7f9db21b563`, `Gemma-3-1B`=`fcf18a2a879aab110ca39f8bffbccd5d49d8eb29`, `Llama-3.2-1B`=`4e20de362430cd3b72f300e6b0f18e50e7166e08`, `Qwen2.5-0.5B`=`060db6499f32faf8b98477b0a26969ef7d8b9987`.*

- **Raw Category Distribution (`category_distribution.csv`, full CPT corpus `n = 5,078`):**

| Rank | Raw Category Tag | English Label | Train | Dev | Total | Share (%) |
|---:|---|---|---:|---:|---:|---:|
| 1 | `CHUONG_TRINH_PHAT_THANH_HANG_NGAY` | Daily Radio Program | 1,248 | 326 | **1,574** | 31.00% |
| 2 | `TIN_TUC_SU_KIEN` | News & Events | 951 | 228 | **1,179** | 23.22% |
| 3 | `AM_NHAC_TAY_NUNG` | Tày–Nùng Music | 397 | 99 | **496** | 9.77% |
| 4 | `CA_NHAC_MOI` | New Music | 233 | 54 | **287** | 5.65% |
| 5 | `DU_LICH` | Tourism | 170 | 42 | **212** | 4.17% |
| 6 | `BAN_CUA_NHA_NONG` | Farmers' Friend | 162 | 40 | **202** | 3.98% |
| 7 | `TIM_HIEU_VAN_HOA_DAN_TOC_ANH_EM` | Ethnic Culture | 154 | 38 | **192** | 3.78% |
| 8 | `NGUOI_TOT_VIEC_TOT` | Good People & Deeds | 150 | 41 | **191** | 3.76% |
| 9 | `SUC_KHOE_VA_DOI_SONG` | Health & Life | 140 | 33 | **173** | 3.41% |
| 10 | `CHINH_SACH_PHAP_LUAT` | Policy & Law | 135 | 33 | **168** | 3.31% |
| 11 | `DAN_CA` | Folk Songs | 129 | 29 | **158** | 3.11% |
| 12 | `THINH_GIA_VOI_CHUONG_TRINH` | Listeners & Program | 119 | 25 | **144** | 2.84% |
| 13 | `CHUYEN_BAN_LANG` | Village Stories | 74 | 28 | **102** | 2.01% |
| — | **Total** | — | **4,062** | **1,016** | **5,078** | **100.00%** |

- **Running Example Tokenization Across All 5 Models (`example_tokenization.json`):**
  - Input (`11` whitespace units): `"THEN BÌNH LIÊU CHANG 60 PI TẲNG CÓ SLẢNH QUẢNG NINH"`
  - `Qwen2.5-0.5B` (`27` tokens): `['THEN', 'ĠB', 'ÃĮ', 'NH', 'ĠLI', 'ÃĬ', 'U', 'ĠCH', 'ANG', 'Ġ', '6', '0', 'ĠPI', 'ĠT', 'áº²', 'NG', 'ĠC', 'Ãĵ', 'ĠSL', 'áº¢', 'NH', 'ĠQU', 'áº¢', 'NG', 'ĠN', 'IN', 'H']`
  - `Llama-3.2-1B` (`27` tokens): `['THEN', 'ĠB', 'ÃĮ', 'NH', 'ĠLI', 'ÃĬ', 'U', 'ĠCH', 'ANG', 'Ġ', '60', 'ĠPI', 'ĠT', 'áº', '²', 'NG', 'ĠC', 'Ãĵ', 'ĠSL', 'áº¢', 'NH', 'ĠQU', 'áº¢', 'NG', 'ĠN', 'IN', 'H']`
  - `Gemma-3-1B` (`26` tokens): `['TH', 'EN', '▁B', 'Ì', 'NH', '▁LI', 'Ê', 'U', '▁CHANG', '▁', '6', '0', '▁PI', '▁T', 'Ẳ', 'NG', '▁C', 'Ó', '▁SL', 'Ả', 'NH', '▁QU', 'Ả', 'NG', '▁NIN', 'H']`
  - `RemBERT` (`25` tokens): `['▁THE', 'N', '▁B', 'Ì', 'NH', '▁LI', 'Ê', 'U', '▁C', 'HANG', '▁60', '▁PI', '▁T', 'Ẳ', 'NG', '▁C', 'Ó', '▁SL', 'Ả', 'NH', '▁QU', 'Ả', 'NG', '▁N', 'INH']`
  - `CKTN-ELECTRA` (`16` tokens): `['▁THEN', '▁BÌNH', '▁LI', 'Ê', 'U', '▁CHANG', '▁60', '▁PI', '▁T', 'Ẳ', 'NG', '▁C', 'Ó', '▁SLẢNH', '▁QUẢNG', '▁NINH']`

---

## Tài liệu tham khảo (References)

- Anh Trac Duc Dinh, Khang Nhat Hoang Vo, Vinh Cong Doan, Tai Tien Ta, and Khoa Duc Anh Lam (2026). *Echoes Across Vietnam's Highlands, Delta, and Coast: A Multilingual Corpus for Cham, Khmer, and Tay-Nung*. arXiv preprint. https://arxiv.org/abs/2607.08362v5
- Phillip Rust, Jonas Pfeiffer, Ivan Vulić, Sebastian Ruder, and Iryna Gurevych (2021). *How Good is Your Tokenizer? On the Monolingual Performance of Multilingual Language Models*. In Proceedings of ACL-IJCNLP 2021 (Volume 1: Long Papers), pages 3118–3135. https://arxiv.org/abs/2012.15613
- En-Shiun Annie Lee et al. (2026). *Equity with Efficiency: An Empirical Study of Tokenizers for Multilingual LLMs*. arXiv preprint. https://arxiv.org/abs/2606.15044v1
- Hyung Won Chung, Thibault Févry, Henry Tsai, Melvin Johnson, and Sebastian Ruder (2021). *Rethinking Embedding Coupling in Pre-trained Language Models (RemBERT)*. In Proceedings of ICLR 2021. https://arxiv.org/abs/2010.12821
- Taku Kudo and John Richardson (2018). *SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer for Neural Text Processing*. In Proceedings of EMNLP 2018: System Demonstrations, pages 66–71. https://arxiv.org/abs/1808.06226
