# Method & Evaluation — Thịnh

## Summary of this part

This part answers the question: **how can Qwen2.5-0.5B use fewer tokens for Tày–Nùng without understanding it worse, and how do we know for sure that the improvement comes from the new vocabulary?** Today Qwen needs on average 1.97 tokens per Tày–Nùng syllable and splits 91% of syllables into pieces (Quân's measurements). We propose continuing Qwen's BPE merges on Tày–Nùng data, adding k new tokens, initializing them with the mean of their subwords, and then running continued pretraining. The experimental design includes a control configuration (CPT without new vocabulary) and sweeps k to find the balance point between token count and quality.

## Slide 14: Proposed pipeline

**On the slide:**
- A 5-step horizontal diagram:
  1. Continue Qwen's BPE merges on the 4,062 training articles
  2. Take the first k merges as new tokens
  3. Add k rows to the embedding matrix (Qwen2.5-0.5B uses tied embeddings, so the LM head automatically gains k columns)
  4. Mean-of-subwords initialization
  5. Two-stage CPT: (a) train embeddings only, (b) LoRA + embeddings
- One line of numbers below the diagram: **Qwen today: 1.97 tokens/syllable · 91% of syllables split · 858 tokens/article**
- A before/after example on the team's shared example sentence

**Script:**
Nhi introduced the ways to add tokens to an existing model, and Quân showed that Qwen spends about 1.97 tokens per Tày–Nùng syllable, the highest of the 5 tokenizers measured. Here is how we will do it on Qwen.

The first step is choosing the tokens. Instead of training a separate tokenizer like CKTN, we follow the In-Place approach: keep Qwen's existing BPE merges unchanged and learn new merges on the Tày–Nùng training set. Because each merge joins two existing tokens, every new token can be split exactly back into old tokens. This matters a lot for the initialization step.

Step two: Qwen2.5-0.5B shares one matrix for the input embeddings and the output LM head. Adding k rows to this matrix means the model can both read and generate the new tokens.

Step three: each new row is initialized as the average of the vectors of the old tokens it is built from. As Nhi mentioned, the average always lies within the region of the old embeddings, so the model understands a new token "approximately right" from the start.

Finally, continued pretraining on Tày–Nùng text, in two stages. For the first few hundred steps only the embeddings are trained, so the new vectors settle without disturbing the rest of the model. Only then do we open LoRA on the model body. Note that LoRA does not train the embeddings by default, so they must be declared explicitly; otherwise the new tokens stay frozen at their initial values.

**Sources:**
- Qwen numbers: Quân's benchmark on the full Tày–Nùng dev set (1,016 articles, 442,120 syllables), file `benchmark_slide_table.csv`
- Token selection and two-stage CPT: In-Place Tokenizer Expansion (arXiv 2607.15232), §§2–4
- Tied embeddings: Qwen2.5-0.5B `config.json` (`tie_word_embeddings: true`)
- Mean-of-subwords: Mundra et al. (CoNLL 2024), §3
- LoRA and `modules_to_save`: Hu et al. (ICLR 2022); PEFT documentation

## Slide 15: Experimental design

**On the slide:**
- A table of 3 configurations:

| Configuration | Description | Question it answers |
|---|---|---|
| A | Original Qwen, no training | Starting point |
| B | CPT on the same data, **no** new vocabulary (k = 0) | Does the improvement come from reading more data? |
| C | Add k ∈ {1k, 2k, 4k, 8k} tokens + CPT, mean init (and random at k = 4k) | How many tokens are enough? Which init is better? |

- One line: **B vs. C = the contribution of the new vocabulary**
- One line: 5 CPT runs (k = 0, 1k, 2k, 4k, 8k with mean init) + 1 run with random init at k = 4k

**Script:**
To know whether the new vocabulary really helps, we need a fair comparison. Configuration A is the original Qwen. Configuration B is trained further on exactly the same Tày–Nùng data but keeps the vocabulary unchanged. Configuration C is both trained further and given new tokens.

If C beats A, we cannot conclude anything yet, because the model gets better simply by reading more Tày–Nùng. Only if C beats B is the difference the contribution of the vocabulary.

We sweep four values of k: 1, 2, 4 and 8 thousand tokens, and B is exactly the point k = 0. Why this range: Han et al. (Findings ACL 2026) tried many vocabulary sizes on Qwen2.5 for Mongolian, Tibetan and Uyghur. They found that with byte-level BPE like Qwen's, performance first drops and then rises, and that a clear improvement only appears past about 3,000 tokens per language. Our four levels sit on both sides of that threshold, so we can check whether the pattern repeats for a Latin-script language.

To compare the two initializations, we add one run with random init at k = 4,000. That makes 6 CPT runs in total, which fits on Colab.

**Sources:**
- Control design: following Tejaswi et al. (Findings EMNLP 2024)
- The ~3,000 tokens per language threshold and the "drop then rise" pattern with BBPE: Han et al. (Findings ACL 2026), abstract; https://aclanthology.org/2026.findings-acl.1588/
- Sweeping the number of tokens in a low-resource setting: Yamaguchi et al. (Computational Linguistics 2026)

## Slide 16: Metrics

**On the slide:**
- Two columns:
  - **Efficiency:** fertility (tokens/syllable), split-syllable rate, tokens/article, number of decoding steps and tokens/second when generating the same passage
  - **Quality:** BPC on the dev set, macro-F1 on topic classification
- Formula: BPC = total NLL / (number of characters × ln 2)
- One line: CKTN-ELECTRA (fertility 1.23) as a reference point from an encoder

**Script:**
We measure two axes at once. Measuring only the number of tokens is meaningless: merging a whole article into one token gives the fewest tokens, but the model learns nothing.

The efficiency axis uses exactly the metrics Quân just presented, measured on the expanded tokenizer, plus real text-generation speed, measured on the same GPU for content of the same length.

The quality axis has two measures. The first is bits-per-character. We do not use perplexity because perplexity is computed per token: when the vocabulary changes, the same sentence has a different number of tokens, so the perplexities of two models are no longer comparable. BPC divides the total loss by the number of characters, which does not depend on the tokenizer. The second is macro-F1 when fine-tuning on classifying news articles by topic, using CKTN's classification set. We use macro-F1 instead of accuracy because the topics differ widely in number of articles, as Quân's chart just showed.

CKTN-ELECTRA is a reference point: it already reaches a fertility of 1.23, which shows how low vocabulary expansion could bring the token count on this same data.

**Sources:**
- Fertility, split-syllable rate: Rust et al. (ACL 2021); exact measurement following Quân's notebook
- BPC and the problem of comparing perplexity across tokenizations: Mielke et al. (ACL 2019)
- Classification set and CKTN-ELECTRA numbers: CKTN v5 (arXiv 2607.08362); Quân's benchmark

## Slide 17: Analysis plan

**On the slide:**
- Two sketch plots (no numbers yet): fertility vs. k (expected to decrease, flattening as k grows) and BPC/macro-F1 vs. k (hypothesis: improves, then may plateau or drop)
- Three analysis questions:
  1. B vs. C: how much does the vocabulary contribute?
  2. Mean vs. random at k = 4k: does initialization matter when data is scarce?
  3. Qualitative: which new tokens make sense and which are bad merges; which topics do classification errors fall into?

**Script:**
We will analyze the results in two ways.

Quantitatively, the first plot is fertility vs. k. The hypothesis is that fertility drops quickly at first and then slows down. The second plot is quality vs. k. The hypothesis is that quality improves and then may plateau or drop, because the larger k is, the more rare tokens there are, and each rare token appears only a few times in roughly 1.8 million training syllables. The best point for this problem is where fertility has already dropped a lot but quality has not started going down.

Qualitatively, we will read the list of new tokens to see whether they match real Tày–Nùng syllables or words, or are just meaningless fragments. We will also look at which topics the misclassified articles fall into.

One thing Quân discovered: Qwen splits every digit into its own token, so dates and amounts of money push fertility up sharply. In the analysis, we will also report fertility computed only on alphabetic syllables, to separate the effect of digits from the effect of Tày–Nùng itself.

**Sources:**
- Example of digits split one character at a time: `Qwen2_5-0_5B/fragmented_examples.csv` in Quân's results
- Training set size (1,761,540 syllables): Quân's `corpus_summary.csv`

## Slide 18: Future work and limitations

**On the slide:**
- **Future work:** initialize new tokens from Vietnamese via a Tày–Việt dictionary · collect parallel data · separate Tày and Nùng · try 1–3B models
- **Limitations:** news register only · Tày and Nùng merged together · ~1.8M training syllables · no native speakers evaluating generated text · 3 duplicate articles between train and dev

**Script:**
The most immediate direction is to make use of Vietnamese. Tày–Nùng uses a Latin script close to the Vietnamese alphabet and has many Vietnamese loanwords, and Qwen has learned Vietnamese fairly well. The method of Sakajo et al. uses a bilingual dictionary to initialize new tokens from tokens of a source language. With a Tày–Việt dictionary, we could try this instead of subword averaging.

The project also has limitations we should state clearly. The data is only state news. Tày and Nùng share a single label. The amount of data is small, so the conclusions only apply to small models. Quân also found 3 articles with duplicate content between train and dev, so we will remove them from the dev set before computing BPC. Thank you, teachers and classmates, for listening.

**Sources:**
- Bilingual dictionary: Sakajo et al. (Findings ACL 2025)
- Train/dev duplicates: Quân's `duplicate_texts.csv`

## Possible Q&A questions

- **What if C is only slightly better than B?** → That is still a valid result: it means that with this little data, the main benefit of vocabulary expansion is fewer tokens (faster, cheaper), not better understanding. The control design lets us say that with confidence.
- **Why not retrain the tokenizer from scratch for Tày–Nùng?** → Replacing the whole tokenizer makes every old embedding meaningless and requires pretraining almost from scratch, which needs far more data and GPU than this project has. Adding tokens only changes the two ends of the model; the body keeps the knowledge it has learned.
- **What effect do tied embeddings have?** → One new row is used for both reading and generating, so input and output cannot be initialized separately (Joshi et al. found separate init helps). When configuring LoRA, we must check that the shared matrix is not accidentally split in two.
- **Why Qwen and not Gemma, which has lower fertility?** → Qwen is the smallest model at 0.5B, is not gated, fits on Colab, and has the highest premium, so it has the most room for improvement. Gemma 1B and Llama 1B can be used to repeat the experiment if time allows.

## References

- Dinh, A. T. D., et al. (2026). *Echoes Across Vietnam's Highlands, Delta, and Coast: A Multilingual Corpus for Cham, Khmer, and Tay-Nung*. arXiv v5. https://arxiv.org/abs/2607.08362
- Han, A., Chen, A., Sun, Y., & Zhao, X. (2026). *Scaling Laws or Threshold Effects: Exploring the Optimal Vocabulary Size for Balancing Performance and Efficiency in Low-Resource Languages*. Findings ACL. https://aclanthology.org/2026.findings-acl.1588/
- Hu, E. J., et al. (2022). *LoRA: Low-Rank Adaptation of Large Language Models*. ICLR. https://arxiv.org/abs/2106.09685
- Joshi, R., et al. (2026). *Beyond Initialization Loss: A Systematic Study of Token Embedding Initialization Strategies for LLM Vocabulary Extension*. arXiv. https://arxiv.org/abs/2608.03494
- Mielke, S. J., et al. (2019). *What Kind of Language Is Hard to Language-Model?* ACL. https://aclanthology.org/P19-1491/
- Mundra, N., et al. (2024). *An Empirical Comparison of Vocabulary Expansion and Initialization Approaches for Language Models*. CoNLL. https://aclanthology.org/2024.conll-1.8/
- Qwen Team. *Qwen2.5-0.5B*, `config.json`. https://huggingface.co/Qwen/Qwen2.5-0.5B/blob/main/config.json
- Rust, P., et al. (2021). *How Good is Your Tokenizer? On the Monolingual Performance of Multilingual Language Models*. ACL. https://aclanthology.org/2021.acl-long.243/
- Sakajo, H., et al. (2025). *Dictionaries to the Rescue: Cross-Lingual Vocabulary Transfer for Low-Resource Languages Using Bilingual Dictionaries*. Findings ACL. https://aclanthology.org/2025.findings-acl.1333/
- Smith, J. T. H., et al. (2026). *In-Place Tokenizer Expansion for Pre-trained LLMs*. arXiv. https://arxiv.org/abs/2607.15232
- Tejaswi, A., Gupta, N., & Choi, E. (2024). *Exploring Design Choices for Building Language-Specific LLMs*. Findings EMNLP. https://aclanthology.org/2024.findings-emnlp.614/
- Yamaguchi, A., Villavicencio, A., & Aletras, N. (2026). *How Can We Effectively Expand the Vocabulary of LLMs with 0.01GB of Target Language Text?* Computational Linguistics 52(1). https://aclanthology.org/2026.cl-1.9/