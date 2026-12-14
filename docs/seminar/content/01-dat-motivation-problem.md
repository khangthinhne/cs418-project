# Motivation and Problem Description — Đạt

## Presentation Summary

This opening section motivates why subword tokenization creates an unequal computational and accuracy burden—the *tokenization premium*—for low-resource languages on decoder-only large language models (LLMs). Using Tày–Nùng from Vietnam's CKTN corpus as our case study, we show that standard LLM tokenizers split over 86–91% of standalone Tày–Nùng syllables into multiple pieces, inflating API costs, generation latency, context consumption, and downstream error rates. We then formulate our core problem: expanding the BPE vocabulary of a compact decoder-only LLM (`Qwen2.5-0.5B`) with Tày–Nùng tokens and measuring the resulting trade-off between tokenization efficiency and language modeling quality against a controlled continued-pretraining baseline.

---

## Slide 1 · Title and Team

**On the slide.** Project title, course information, group name, and team members.

- **Title:** Vocabulary Expansion for Decoder-only LLMs on Tày–Nùng: Trade-off between Tokenization Efficiency and Language Modeling Quality
- **Course:** CS418 — Natural Language Processing (Final Project Seminar)
- **Group:** `[Group Number / Team Name]`
- **Team Members:**
  1. `[Full Name — Đạt]` (`[Student ID]`)
  2. `[Full Name — Nhi]` (`[Student ID]`)
  3. `[Full Name — Quân]` (`[Student ID]`)
  4. `[Full Name — Thịnh]` (`[Student ID]`)

**Speaker script.** Good morning everyone, and welcome to our seminar presentation. Today our group will present our final project direction: *Vocabulary Expansion for Decoder-only LLMs on Tày–Nùng: Trade-off between Tokenization Efficiency and Language Modeling Quality*.

Our group includes 4 members: `[Full Name — Đạt]`, `[Full Name — Nhi]`, `[Full Name — Quân]`, and `[Full Name — Thịnh]`. Now, let's begin with why tokenization is a critical bottleneck for low-resource languages.

**Sources.** Project title and team division from [overview.en.md](../overview.en.md) and [task.md](../task.md).

---

## Slide 2 · Context: LLMs Run on Tokens, Not Words

**On the slide.** Contrast how subword tokenizers treat high-resource versus underrepresented languages, highlighting that Latin script alone does not prevent over-fragmentation.

- **Tokens are the atomic currency of LLMs:** API billing, memory footprint, context limits, and autoregressive decoding steps all scale with token count.
- **Uneven vocabulary allocation:** Multilingual tokenizers learn merge rules from skewed web corpora, reserving most vocabulary slots for high-resource languages (Petrov et al., 2023; Teklehaymanot & Nejdl, 2025).
- **Tokenization premium:** Encoding equivalent semantic content can take up to **15× more tokens** across languages (Petrov et al., 2023), and **4.5×** on Qwen2.5 for Bengali vs. English (Roy et al., 2026).
- **Latin script is no guarantee:** Yoruba (2.37× penalty on GPT-4o; Roy et al., 2026) and Tày–Nùng (**1.97 tokens/syllable**, **91.1% split words** on `Qwen2.5-0.5B`) use Latin script with tone diacritics and distinct consonant clusters (`sl-`, `phj-`, `mj-`, `oọ`) that get shattered into byte/character pieces.

| Language / Tokenizer Setting | Metric | Observed Disparity | Source |
|---|---|---|---|
| Shan vs. English (`cl100k_base` / GPT-4) | Parallel token ratio | **15.05×** more tokens | Petrov et al. (2023), Table 1 |
| Bengali vs. English (`Qwen2.5`) | Token Fertility Ratio (TEA) | **4.50×** more tokens | Roy et al. (2026), Table 1 |
| Yoruba (Latin script) vs. English (`GPT-4o`) | Token Fertility Ratio (TEA) | **2.37×** more tokens | Roy et al. (2026), Table 1 |
| Tày–Nùng dev set (`Qwen2.5-0.5B` vs. `CKTN-ELECTRA`) | Fertility (tokens / syllable) | **1.97** vs. **1.23** (91.1% vs. 18.4% split) | Team benchmark on CKTN dev |

**Speaker script.** When we interact with a large language model, we think in words and sentences, but the model operates strictly on subword tokens.

Because standard BPE and Unigram tokenizers are trained on web-scale corpora dominated by English and a handful of high-resource languages, vocabulary slots are distributed very unevenly. Petrov and colleagues coined the term *tokenization premium* to describe how the exact same sentence translated into another language can require up to fifteen times as many tokens—well before the neural network even processes a single weight. Across more than two hundred languages, this disparity acts as a systemic infrastructure bias.

One common misconception is that only non-Latin scripts suffer from this problem. However, recent audits demonstrate that Yoruba, despite using the Latin alphabet, suffers a 2.37x token penalty on GPT-4o—worse than several non-Latin scripts—because its tonal diacritics and orthographic patterns are underrepresented. We see the exact same phenomenon in Tày–Nùng, an indigenous Tai–Kadai language group spoken by over 2.8 million people in northern Vietnam. Tày–Nùng uses a Latin orthography with Vietnamese-style tone marks alongside distinctive clusters like *sl-*, *phj-*, and double vowels like *oọ*. On our CKTN development set benchmark, Qwen2.5 splits over 91 percent of standalone Tày–Nùng syllables into two or more fragments, averaging nearly two tokens for every single monosyllabic word.

**Sources.** Petrov et al. (2023), §§1, 3–4, Table 1 (pp. 1–3); Teklehaymanot & Nejdl (2025), Abstract & §VI (pp. 1, 4–5); Roy et al. (2026), Abstract, §§5.1, 6.2, Table 1 (pp. 1, 3–5); Dinh, Vo et al. (2026) [CKTN v5], §1, Appendix D–E (pp. 2, 17, 19); preliminary team benchmark on CKTN Tày–Nùng dev (`1,016` docs, NFC-normalized).

---

## Slide 3 · Consequences: The Four-Fold "Token Tax" on Decoder LLMs

**On the slide.** Four compounding penalties of over-fragmentation, plus an architectural contrast showing why **decoder-only** LLMs suffer far more than encoders.

```mermaid
flowchart LR
    F["High Subword Fragmentation<br/>(High Fertility on Tày–Nùng)"] --> C1["1. Higher Financial & Compute Cost<br/>2–5× API bill (Ahia et al., 2023) · 2× tokens ⇒ 4× O(n²) training cost"]
    F --> C2["2. Higher Decoding Latency<br/>Autoregressive generation runs 1 forward pass / token"]
    F --> C3["3. Shrunken Effective Context<br/>128K nominal ⇒ ~82K–54K equivalent (Roy et al., 2026)"]
    F --> C4["4. Lower Model Accuracy ('Token Tax')<br/>−8 to −18 accuracy pts / +1.0 fertility (Lundin et al., 2025)"]

    classDef source fill:#7f1d1d,color:#ffffff,stroke:#f87171,stroke-width:2px;
    classDef penalty fill:#fff1f2,color:#111827,stroke:#e11d48,stroke-width:1.5px;
    class F source;
    class C1,C2,C3,C4 penalty;
```

- **Why Decoder-only LLMs (Qwen, Llama, Gemma) are hit hardest:**
  - *Encoders* (BERT, RemBERT, CKTN-ELECTRA) read the input bidirectionally in **one parallel forward pass** and output representation vectors.
  - *Decoders* pack **prompt + generated response into one shared context window** and generate output **sequentially, one token at a time**—paying memory-bandwidth and latency costs at every step (Smith et al., 2026).

**Speaker script.** Why does splitting a syllable into two or three pieces matter in practice? Prior studies identify four compounding consequences—often summarized as the *Token Tax*.

First is financial and computational cost. Ahia and colleagues analyzed commercial APIs across 22 languages and uncovered a "doubled unfairness": speakers of underrepresented languages—often in lower-income regions—are charged two to five times more per request for the exact same task. And for model training, because Transformer self-attention scales quadratically with sequence length, doubling the token count quadruples training compute and energy costs.

Second is latency. Every extra subword fragment stretches inference time, which hurts real-time applications such as voice assistants, educational tutors, or local public-service chatbots.

Third is context window shrinkage. A model advertised with a 128K-token context window does not hold 128K tokens' worth of English information in an over-fragmented language: even a 1.56x penalty shrinks a 128K window to 82K equivalent tokens, and for Yoruba it drops below half, truncating few-shot examples and retrieved documents.

Fourth—and most importantly—over-fragmentation directly hurts model accuracy. In *The Token Tax*, Lundin and colleagues evaluate 10 LLMs across 16 languages and show that fertility reliably predicts accuracy degradation: every additional token per word reduces downstream accuracy by 8 to 18 percentage points, explaining up to 50% of the variance.

Crucially, all four penalties hit *decoder-only* LLMs much harder than encoders. An encoder like RemBERT processes a document in a single parallel pass. A decoder like Qwen or Llama shares a single causal sequence for both prompt and completion, and must execute a separate memory-bandwidth-bound forward pass for every single generated subword. That is why adapting a decoder-only LLM—rather than stopping at an encoder—is essential.

**Sources.** Petrov et al. (2023), §5.1–5.3, Fig. 2 (pp. 6–8); Ahia et al. (2023), §§4.2–4.4, Figs. 4–7 & 10, Table 1 (pp. 5–8); Lundin et al. (2025) [*The Token Tax*], §§1, 3.2, 4, Fig. 2, Tables 1–3 (pp. 1–4, 6–7); Roy et al. (2026), §5.2, Table 2 (pp. 3, 5); Smith et al. (2026) [*In-Place Tokenizer Expansion*], §§1, 7 (pp. 1–2, 10–11).

---

## Slide 4 · Problem Statement and Project Scope

**On the slide.** Formal problem statement, three research questions (RQ1–RQ3), and a clear boundary between what is in scope and out of scope.

- **Problem Statement:** Given a pretrained compact decoder-only LLM (`Qwen2.5-0.5B`) and a small monolingual Tày–Nùng corpus (~4K training documents / ~2.5M subword tokens from CKTN), expand the model's BPE vocabulary by $k$ Tày–Nùng tokens and adapt the model via initialization + continued pretraining (CPT) to **reduce tokenization fertility while preserving or improving intrinsic language modeling and downstream classification quality**.
- **Research Questions:**
  - **RQ1 (Vocabulary budget $k$):** How many added tokens ($k \in \{1\text{k}, 2\text{k}, 4\text{k}, 8\text{k}\}$) reach the sweet spot before diminishing returns or sparse-update degradation set in?
  - **RQ2 (Starting vectors for new tokens):** With only ~2.5M tokens, is initializing new token embeddings by averaging their existing subword pieces (*mean-of-subwords*) better than starting from random?
  - **RQ3 (Causal attribution):** Do quality gains come from the **expanded vocabulary itself**, or merely from **continued pretraining on Tày–Nùng text** (isolated via $k=0$ CPT control baseline **B**)?

- **In Scope:**
  - Benchmark 5 tokenizers (`Qwen2.5`, `Llama-3.2`, `Gemma-3`, `RemBERT`, `CKTN-ELECTRA`) on Tày–Nùng.
  - Expand `Qwen2.5-0.5B` via continued BPE merges + embedding/LM-head resize + 2-stage LoRA CPT.
  - Quantify the efficiency–quality trade-off using Fertility, Decode Speed, **BPC**, and 9-class **Macro-F1**.
  - Compare Base (**A**), CPT-only control (**B**, $k=0$), and Expanded + CPT (**C**).
- **Out of Scope:**
  - **Not a production Tày–Nùng chatbot:** Our deliverable is measuring the efficiency–quality trade-off, not building an instruction-tuned assistant.
  - **Not separating Tày vs. Nùng:** Both varieties are merged under a single `tay_nung` label in CKTN's ~2.5M-token news corpus.

**Speaker script.** This brings us to our problem formulation. Instead of training a language model from scratch—which is impossible with only 2.5 million tokens—we study *vocabulary expansion* for a compact, locally deployable decoder-only model: `Qwen2.5-0.5B`, using the Tày–Nùng portion of the newly released 2026 CKTN benchmark.

Our overarching goal is not simply to compress token counts—because compressing tokens is trivial if we do not care whether the model still understands the language. Rather, we measure the *trade-off* between tokenization efficiency and language modeling quality across three concrete research questions. First, RQ1 asks how many new tokens—1k, 2k, 4k, or 8k—we should add before each token appears too rarely in our small corpus to learn good representations. Second, RQ2 asks how to set the starting vectors for new tokens when data is scarce—specifically, whether giving them a head start by averaging the embeddings of their existing subwords beats starting from random. Third, RQ3 asks a crucial scientific control question: if performance improves after expansion and continued pretraining, how much of that improvement actually comes from the *new vocabulary*, versus simply exposing Qwen to Tày–Nùng text during continued pretraining? We answer this by introducing a strict $k=0$ control baseline that undergoes the exact same continued pretraining without adding any tokens.

To keep the project realistic for a single-GPU Colab budget, we also define strict boundaries. Our deliverable is a rigorous empirical measurement of the efficiency–quality curve—evaluated via fertility, decoding speed, bits-per-character, and 9-class news classification Macro-F1—not an end-user Tày–Nùng chat assistant, nor a dialectal split between Tày and Nùng, which are grouped under a single label in CKTN.

**Sources.** Problem formulation, RQs, and scope adapted from [overview.en.md](../overview.en.md) (§§3, 7–11) and [LM-code_requirements.pdf](../../requirements/LM-code_requirements.pdf) (Part I §1 & Part II §2, pp. 1, 3); CKTN corpus constraints from Dinh, Vo et al. (2026), §3.1 & Limitations (pp. 4, 10).

---

## Slide 5 · Input → Output and Running Tày–Nùng Example

**On the slide.** Explicit Input → Output specification paired with our group's **running Tày–Nùng example** from the CKTN dev set, comparing actual `Qwen2.5-0.5B` fragmentation against reference expanded tokenization (`CKTN-ELECTRA` / target post-expansion behavior).

- **System Input:**
  1. Pretrained decoder-only checkpoint $M_0$ (`Qwen2.5-0.5B`, $|V_0| = 151,665$, tied embeddings) + original byte-level BPE tokenizer $T_0$.
  2. Unlabeled Tày–Nùng pretraining corpus $D_{\text{train}}$ (`4,062` VOV news articles, NFC-normalized) and budget $k \in \{1\text{k}, 2\text{k}, 4\text{k}, 8\text{k}\}$.
- **Desired Output:**
  1. Expanded BPE tokenizer $T_k$ ($|V_k| = |V_0| + k$) that merges frequent Tày–Nùng syllables into single tokens while preserving existing IDs.
  2. Adapted decoder checkpoint $M_k$ (resized tied embedding/LM head + 2-stage CPT) + trade-off curves on $D_{\text{dev}}$ / $D_{\text{test}}$.
- **Running Example (CKTN Tày–Nùng dev, VOV4 headline — 11 whitespace units):**
  > **`THEN BÌNH LIÊU CHANG 60 PI TẲNG CÓ SLẢNH QUẢNG NINH`**
  > *(Meaning: "Bình Liêu Then singing across 60 years since the founding of Quảng Ninh province")*

| Tokenizer | Token Count | Tokenized Pieces (`Ġ` / `▁` = leading space; byte-BPE pieces shown in readable Unicode) |
|---|---:|---|
| **`Qwen2.5-0.5B` (Before — actual)** | **27 tokens** *(2.45 tok/unit)* | `[THEN]` `[ B][Ì][NH]` `[ LI][Ê][U]` `[ CH][ANG]` `[ ][6][0]` `[ PI]` `[ T][Ẳ][NG]` `[ C][Ó]` `[ SL][Ả][NH]` `[ QU][Ả][NG]` `[ N][IN][H]` *(raw byte-BPE pieces: `ĠB`, `ÃĮ`, `NH`, ..., `ĠSL`, `áº¢`, `NH`)* |
| **`CKTN-ELECTRA` (Expanded encoder ref. — actual)** | **16 tokens** *(1.45 tok/unit)* | `[▁THEN]` `[▁BÌNH]` `[▁LI][Ê][U]` `[▁CHANG]` `[▁60]` `[▁PI]` `[▁T][Ẳ][NG]` `[▁C][Ó]` `[▁SLẢNH]` `[▁QUẢNG]` `[▁NINH]` |
| **`Qwen2.5-0.5B + k` (Target After Expansion)** | **~12–15 tokens** *(~1.1–1.4 tok/unit)* | Frequent Tày–Nùng syllables & names merged into whole units: `[THEN]` `[ BÌNH]` `[ LIÊU]` `[ CHANG]` `[ ][6][0]` `[ PI]` `[ TẲNG]` `[ CÓ]` `[ SLẢNH]` `[ QUẢNG]` `[ NINH]` |

- **Note on everyday lowercase Tày–Nùng vocabulary (from CKTN dev `word_metrics.csv`):** Even the most frequent native Tày–Nùng words in the corpus—such as `pỉ noọng` ("brothers & sisters / compatriots", 5,870 & 6,177 occurrences), `slảnh` ("province", 1,667), `hẩư` ("for / to give", 3,250), `thâng` ("to / arrive", 2,894), and `nặm mường` ("country / homeland", 1,723 & 676)—are split into **2–3 tokens** by `Qwen2.5-0.5B` (`[p][ỉ]`, `[no][ọng]`, `[sl][ảnh]`, `[h][ẩ][ư]`, `[th][â][ng]`, `[n][ặ][m]`), whereas `CKTN-ELECTRA` encodes each of them as **1 single token** (`[▁pỉ]`, `[▁noọng]`, `[▁slảnh]`, `[▁hẩư]`, `[▁thâng]`, `[▁nặm]`).

**Speaker script.** To make this concrete: we take `Qwen2.5-0.5B` (151,665 tokens), 4,062 Tày–Nùng training documents, and a budget $k$, and output an expanded tokenizer $T_k$, an adapted decoder $M_k$, and its efficiency–quality results.

Look at our running example on the slide, taken directly from a VOV4 article in the CKTN development set: *"THEN BÌNH LIÊU CHANG 60 PI TẲNG CÓ SLẢNH QUẢNG NINH"*, which means *"Bình Liêu Then singing across 60 years since the founding of Quảng Ninh province."* It contains just 11 whitespace-delimited units—mostly monosyllabic Tày–Nùng words like *chang* ("in/during"), *pi* ("year"), *tẳng có* ("founding/establishing"), and *slảnh* ("province").

On `Qwen2.5-0.5B` today, those 11 units explode into **27 tokens**—breaking *TẲNG* into `T` + `Ẳ` + `NG` and *SLẢNH* into `SL` + `Ả` + `NH`. Even common lowercase words like *pỉ noọng*, *slảnh*, and *hẩư* are split into 2–3 pieces. By contrast, `CKTN-ELECTRA` compresses this headline to **16 tokens** and keeps those core words whole. Our goal is to bring that same compact segmentation to our Qwen decoder without hurting language modeling quality.

**Sources.** Actual tokenization outputs from team benchmark artifacts (`example_tokenization.json`, `record_preview.json`, and `word_metrics.csv` in `cs418-seminar/results/20261213-213836-561227/`); `Qwen/Qwen2.5-0.5B` revision `060db649`; `nhatkhangdtp/CKTN-ELECTRA` revision `7fee200f`.

---

## Slide 6 · Visual Overview of the Problem & Live Tokenization Demo

**On the slide.** Architecture-level diagram illustrating *where* vocabulary expansion modifies a decoder-only Transformer and *what* trade-off it creates, serving as the visual anchor before the 2-minute live Colab demo.

```mermaid
flowchart TB
    subgraph BEFORE["Current State: Unadapted Qwen2.5-0.5B (|V| = 151,665)"]
        direction LR
        B1["Tày–Nùng Text<br/>(11 units)"] --> B2["Original BPE<br/>27 fragmented tokens<br/>[ SL][Ả][NH] [ T][Ẳ][NG]"] --> B3["Decoder Forward × 27<br/>Long sequence · High latency<br/>Weak subword semantics"]
    end
    subgraph ARCH["Where Vocabulary Expansion Modifies the Decoder"]
        direction LR
        A1["Extended BPE (+k merges)<br/>[ SLẢNH] [ TẲNG]"] --> A2["Input Embedding Matrix<br/>+k new rows (init & train)"] --> A3["24 × Transformer Blocks<br/>Fixed dimensions (W_Q, W_K, W_V, MLP)<br/>Adapted via LoRA in Stage 2"] --> A4["Output LM Head<br/>+k new rows (tied weights in Qwen2.5-0.5B)"]
    end
    subgraph GOAL["Project Objective: Quantify the Efficiency–Quality Trade-off"]
        direction LR
        G1["Efficiency Gain ↓<br/>Lower Fertility & Decode Steps"] <--> G2["Sweet Spot k*?<br/>Controlled vs. CPT-only (k = 0)"] <--> G3["Modeling Quality ↑/=<br/>Lower BPC · Higher Macro-F1"]
    end
    BEFORE --> ARCH --> GOAL

    classDef bad fill:#fee2e2,color:#111827,stroke:#dc2626,stroke-width:1.5px;
    classDef mod fill:#d1fae5,color:#064e3b,stroke:#059669,stroke-width:1.5px;
    classDef body fill:#e0f2fe,color:#0c4a6e,stroke:#0284c7,stroke-width:1.5px;
    classDef goal fill:#fef3c7,color:#111827,stroke:#d97706,stroke-width:1.5px;
    classDef focus fill:#0f766e,color:#ffffff,stroke:#14b8a6,stroke-width:2px;

    class B1,B2,B3 bad;
    class A1,A2,A4 mod;
    class A3 body;
    class G1,G3 goal;
    class G2 focus;
    style BEFORE fill:#1e293b,color:#f8fafc,stroke:#64748b,stroke-width:1.5px
    style ARCH fill:#1e293b,color:#f8fafc,stroke:#64748b,stroke-width:1.5px
    style GOAL fill:#1e293b,color:#f8fafc,stroke:#64748b,stroke-width:1.5px
```

- **Live Demo Plan (~2 minutes, no extra slide; backup screenshot ready):**
  - Open the team's Google Colab benchmark notebook (`notebooks/quan_data_benchmark_colab.ipynb`, which produced the outputs in `cs418-seminar/results/20261213-213836-561227/`).
  - Run the example tokenization cell on `"THEN BÌNH LIÊU CHANG 60 PI TẲNG CÓ SLẢNH QUẢNG NINH"` (NFC-normalized) to show token counts, token IDs, and raw pieces side by side across `Qwen/Qwen2.5-0.5B` (27 tokens) and `nhatkhangdtp/CKTN-ELECTRA` (16 tokens) — plus `Llama-3.2-1B`, `Gemma-3-1B`, and `RemBERT`.
  - **Fallback if offline:** Display pre-rendered `demo_token_counts.png` and formatted token output from `example_tokenization.json`.

**Speaker script.** Since we have already covered the details in the previous slides, I'll use this diagram for a quick summary of how vocabulary expansion maps onto `Qwen2.5-0.5B`: instead of modifying the 24 Transformer blocks, adding $k$ tokens only appends $k$ rows to the tied embedding/LM-head matrix so the model can read and generate them—creating a direct trade-off between shorter sequences and sufficient training signal per token.

*[Switch to Colab window (`notebooks/quan_data_benchmark_colab.ipynb`) / backup visual for ~1.5–2 minutes]*
Let's see that fragmentation live. Running our NFC-normalized headline on `Qwen2.5-0.5B` gives **27 tokens** (*SLẢNH* splits into 3 pieces, *TẲNG* into 3, with byte-level `áº¢` representing `Ả`), whereas `CKTN-ELECTRA` encodes the exact same text in **16 tokens**, keeping `▁SLẢNH`, `▁BÌNH`, and `▁QUẢNG` whole.

Next, I'll hand over to Nhi to cover how vocabulary expansion evolved and how existing approaches compare.

**Sources.** Architecture diagram synthesized from [overview.en.md](../overview.en.md) (§4.2), [`Qwen/Qwen2.5-0.5B` `config.json`](https://huggingface.co/Qwen/Qwen2.5-0.5B/blob/main/config.json) (`tie_word_embeddings: true`, `num_hidden_layers: 24`), Dinh, Vo et al. (2026) [CKTN v5], Appendix C Table 9 (p. 16), and Smith et al. (2026), Fig. 1 & §7.1 (pp. 2, 11). Demo artifacts from `notebooks/quan_data_benchmark_colab.ipynb` and `cs418-seminar/results/20261213-213836-561227/` (`example_tokenization.json`, `demo_token_counts.png`).

---

## Anticipated Q&A Questions

### Team-Wide Core Questions Relevant to Motivation & Problem Scope

- **How do encoder and decoder architectures differ, and why did we choose a decoder-only LLM instead of an encoder like CKTN-ELECTRA?**
  → Encoders use bidirectional self-attention to process the entire input in a single parallel forward pass and output vector representations for tasks like classification or retrieval. Decoders use causal (unidirectional) attention to generate text token-by-token, placing both the prompt and generated response inside a single shared context window. Consequently, the tokenization premium—per-token API/compute cost, sequential decoding latency, and context window exhaustion—affects decoder-only LLMs far more severely than encoders. Moreover, CKTN already established an encoder benchmark for Tày–Nùng, whereas decoder adaptation for Tày–Nùng remains completely unexplored.

- **If we add new Tày–Nùng tokens to the tokenizer and resize the embedding matrix, does the LLM automatically understand them?**
  → No. A newly added row in the embedding matrix and LM head starts with no contextual alignment to the frozen Transformer layers (resulting in an immediate zero-shot quality drop, as documented by Smith et al., 2026, Fig. 3). The model requires sensible embedding initialization (such as *mean-of-subwords*, which keeps new vectors inside the convex hull of existing embeddings) followed by continued pretraining (CPT) on Tày–Nùng text. In fact, CKTN's ablation on RemBERT (Table 9) showed that vocabulary expansion with naive MLM alone lifted Macro-F1 only from `0.0012` to `0.0053`, proving that initialization and training dynamics are just as critical as adding tokens.

- **What is the difference between BPE and SentencePiece, and why do Qwen's raw token pieces look garbled (like `áº¢`)?**
  → Byte-Pair Encoding (BPE; Sennrich et al., 2016) is a bottom-up merge algorithm that iteratively merges the most frequent adjacent symbol pairs. SentencePiece (Kudo & Richardson, 2018) is a tokenization software framework that runs either BPE or Unigram LM directly on raw Unicode text, encoding whitespace as `▁` (U+2581). Qwen2.5, Llama 3.2, and GPT-4 use **byte-level BPE** (Radford et al., 2019): text is first converted into raw UTF-8 bytes (256 base tokens, guaranteeing zero `<unk>` tokens) and mapped to printable characters (where `Ġ` denotes a leading space `0x20`). Multi-byte Unicode characters like `Ả` (`0xE1 0xBA 0xA2`) appear as `áº¢` in the raw vocabulary string representation, even though decoding reconstructs the exact Unicode character—and in `Qwen2.5-0.5B`, all three bytes of `Ả` have already been merged into a single vowel-token (`126884`), just not merged with surrounding Tày–Nùng consonants (`SL` + `Ả` + `NH`).

### Three Challenging Deep-Dive Questions for Slides 1–6

- **Q1: You cite Petrov et al. (2023) and Roy et al. (2026) for cross-lingual tokenization premiums relative to English, yet on Tày–Nùng you report fertility (1.97 tokens/syllable) rather than a multiplier over English. Why can't you claim "Tày–Nùng costs 2× more than English"?**
  → *Answer:* Cross-lingual tokenization premium (or parity $|t(s_A)| / |t(s_B)|$ in Petrov et al., 2023, §3) strictly requires a **parallel translation corpus** (such as FLORES-200 or TEA) so that semantic information content is held constant across languages. No parallel Tày–Nùng–English corpus currently exists—CKTN consists of monolingual broadcast/news articles. Furthermore, Tày–Nùng is an isolating, monosyllabic language where each whitespace-delimited unit is a single syllable/morpheme, whereas an English whitespace word can pack multiple morphemes (e.g., *unfairness*). Comparing tokens-per-whitespace-unit directly against English would conflate orthographic word boundaries with semantic density. Therefore, we strictly use **within-language fertility** and **tokens per document** on the exact same 1,016 Tày–Nùng dev documents across tokenizers (e.g., `858.1` tokens/doc on `Qwen2.5-0.5B` vs. `533.7` on `CKTN-ELECTRA`—a **1.61×** sequence inflation on identical text).

- **Q2: Why doesn't sharing the Latin script and Vietnamese-style tone diacritics allow Qwen2.5—which already supports Vietnamese reasonably well—to tokenize Tày–Nùng efficiently?**
  → *Answer:* As Roy et al. (2026, §6.2) demonstrate with Yoruba and Petrov et al. (2023, Appendix B) show with Swiss German and French-based Creoles, sharing a script or even a related orthography does not guarantee subword coverage. BPE merges specific character *co-occurrence sequences* seen frequently during tokenizer training. While Qwen2.5 has single tokens for common Vietnamese syllables (and individual accented vowels like `Ả` or `Ẳ`), Tày–Nùng phonology features onset clusters (`sl-`, `phj-`, `mj-`, `bj-`, `khj-`), rhymes, and long-vowel spellings (`oọ` in `noọng`) that never occur in standard Vietnamese, as well as distinct tonal combinations on familiar bases (`tẳng`, `hẩư`, `lườn`, `pỉ`). Consequently, BPE stops merging once it hits an unfamiliar consonant–rime boundary, splitting `slảnh` into `sl` + `ảnh` and `hẩư` into `h` + `ẩ` + `ư`.

- **Q3: On a compact 0.5B decoder model, doesn't expanding the vocabulary increase memory footprint and slow down every decoding step, potentially canceling out the latency benefit of fewer tokens?**
  → *Answer:* Yes—and recognizing that exact physical trade-off is a major reason our project sweeps $k \in \{1\text{k}, 2\text{k}, 4\text{k}, 8\text{k}\}$ rather than adding 50k+ tokens. As Smith et al. (2026, §7) show, batch-1 autoregressive decoding is memory-bandwidth-bound, and the LM-head projection reads the entire $|V| \times d$ matrix at every generated token; doubling a compact model's vocabulary from 65K to 128K reduces raw tokens/second by ~7–9%. However, end-to-end user speed depends on **characters per second** $= (\text{chars/token}) \times (\text{tokens/sec})$. In our design, `Qwen2.5-0.5B` starts at $|V_0| = 151,665$ (hidden size $d = 896$, tied embeddings), and we add at most $k = 8,000$ tokens—only a **5.3% increase** in embedding/LM-head rows (~14 MB in FP16), whereas compressing Tày–Nùng fertility from ~1.97 toward ~1.25–1.35 cuts sequence length and forward passes by **30–37%**, yielding a strong net speedup if language modeling quality holds.

---

## References

- Ahia, O., Kumar, S., Gonen, H., Kasai, J., Mortensen, D. R., Smith, N. A., & Tsvetkov, Y. (2023). *Do All Languages Cost the Same? Tokenization in the Era of Commercial Language Models*. Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing (EMNLP), pp. 9904–9923. https://arxiv.org/abs/2305.13707
- Dinh, A. T. D., Vo, K. N. H., Doan, V. C., Ta, T. T., & Lam, K. D. A. (2026). *Echoes Across Vietnam's Highlands, Delta, and Coast: A Multilingual Corpus for Cham, Khmer, and Tay-Nung*. arXiv preprint arXiv:2607.08362v5. https://arxiv.org/abs/2607.08362
- Hugging Face. (2024). *Hugging Face LLM Course, Chapter 6: The Hugging Face Tokenizers Library (Byte-Pair Encoding & Unigram Tokenization)*. https://huggingface.co/learn/llm-course/chapter6/1
- Kudo, T., & Richardson, J. (2018). *SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer for Neural Text Processing*. Proceedings of EMNLP 2018: System Demonstrations, pp. 66–71. https://aclanthology.org/D18-2012/
- Lundin, J. M., Zhang, A., Karim, N., Louzan, H., Wei, V., Adelani, D., & Carroll, C. (2025). *The Token Tax: Systematic Bias in Multilingual Tokenization*. arXiv preprint arXiv:2509.05486. https://arxiv.org/abs/2509.05486
- Petrov, A., La Malfa, E., Torr, P. H. S., & Bibi, A. (2023). *Language Model Tokenizers Introduce Unfairness Between Languages*. Advances in Neural Information Processing Systems 36 (NeurIPS 2023), pp. 36963–36990. https://arxiv.org/abs/2305.15425
- Qwen Team. (2024). *Qwen2.5-0.5B Model & Tokenizer Configuration*. Hugging Face Hub. https://huggingface.co/Qwen/Qwen2.5-0.5B
- Roy, A., Roy, P., & Patel, H. (2026). *Measuring the Tokenization Premium: A Cost Audit for Underserved Language Communities*. arXiv preprint arXiv:2608.09046. https://arxiv.org/abs/2608.09046
- Rust, P., Pfeiffer, J., Vulić, I., Ruder, S., & Gurevych, I. (2021). *How Good is Your Tokenizer? On the Monolingual Performance of Multilingual Language Models*. Proceedings of ACL-IJCNLP 2021 (Volume 1: Long Papers), pp. 3118–3135. https://arxiv.org/abs/2012.15613
- Sennrich, R., Haddow, B., & Birch, A. (2016). *Neural Machine Translation of Rare Words with Subword Units*. Proceedings of ACL 2016 (Volume 1: Long Papers), pp. 1715–1725. https://aclanthology.org/P16-1162/
- Smith, J. T. H., Dakhran, T., Cabrera, A., Lee, S. S., Pak, P., Tadimeti, A., Seyde, T., Labonne, M., Amini, A., & Lechner, M. (2026). *In-Place Tokenizer Expansion for Pre-trained LLMs*. arXiv preprint arXiv:2607.15232. https://arxiv.org/abs/2607.15232
- Teklehaymanot, H. K., & Nejdl, W. (2025). *Tokenization Disparities as Infrastructure Bias: How Subword Systems Create Inequities in LLM Access and Efficiency*. arXiv preprint arXiv:2510.12389. https://arxiv.org/abs/2510.12389
