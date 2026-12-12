# History and Related Work — Nhi

## Presentation Summary

This section traces how research moved from shared multilingual tokenizers to expanding the vocabulary of pretrained models. It compares ways to select new tokens, initialize their embeddings, and train the model further. Using Qwen2.5-0.5B and the Tày–Nùng subset of CKTN, our project asks how many tokens to add, how to initialize them with limited data, and what vocabulary expansion contributes beyond continued pretraining (CPT).

## Slide 7 · From Subwords to Low-Resource LLM Adaptation

**On the slide.** Read the three columns from left to right and the milestones in each column from top to bottom. Each milestone shows its year and authors. The final milestone connects CKTN to our research question on a small decoder.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Arial", "primaryColor": "#e4f0ec", "primaryTextColor": "#182630", "primaryBorderColor": "#94b8ac", "lineColor": "#156858", "clusterBkg": "#f8faf7", "clusterBorder": "#c8dcd4"}}}%%
flowchart TB
    subgraph A["Tokenizer foundations"]
        direction LR
        A1["2016–18 · BPE and Unigram<br/>Sennrich, Kudo"] --> A2["2019–20 · Shared vocabulary<br/>mBERT, XLM-R"] --> A3["2020–21 · Encoder expansion<br/>Wang, Chau, Rust"]
    end
    subgraph B["Model adaptation"]
        direction LR
        B1["2022–23 · Embedding initialization<br/>WECHSEL, FOCUS"] --> B2["2023 · Measuring tokenization premium<br/>Petrov, Ahia"] --> B3["2023–24 · Decoder expansion<br/>Cui, Tejaswi, Mundra"]
    end
    subgraph C["Low-resource and Tày–Nùng"]
        direction LR
        C1["2024 · Expansion with about 30,000 sentences<br/>Yamaguchi, preprint"] --> C2["2025–26 · Refining the pipeline<br/>Token selection, initialization, and CPT"] --> C3["2026 · CKTN for Tày–Nùng<br/>An open question for small decoders"]
    end
    A --> B --> C
    classDef focus fill:#104a40,color:#ffffff,stroke:#104a40;
    class C3 focus;
```

**Speaker script.** Thanks, Đạt. That example showed how even a short piece of text can turn into quite a few tokens. So why does the tokenizer split it that way, and what can we change?

Let’s start with the first column. In 2016, Sennrich and colleagues used BPE for machine translation. The idea was that if the model came across a rare word, it could still represent it using smaller pieces. Kudo’s work on Unigram and SentencePiece came later. Then models like mBERT and XLM-R started sharing one vocabulary across languages, and some languages ended up being split into more pieces. Wang and Chau tried adding tokens to mBERT and training it further on the target language. Rust and colleagues compared how differently tokenizers split the same language.

In the middle column, WECHSEL and FOCUS asked where the initial vectors for new tokens should come from. Petrov and Ahia measured how token counts varied when tokenizers processed equivalent content in different languages. Chinese LLaMA was an early example of adding tokens to an already trained decoder.

On the right, Yamaguchi and colleagues tried vocabulary expansion with about thirty thousand sentences. More recent work examines individual steps. In-Place looks at how to select tokens, and Joshi and colleagues look at how to evaluate their initial embeddings. For Tày–Nùng, CKTN gives us a dataset and an encoder result we can use as a reference. We want to try vocabulary expansion on a small decoder. So what does it take to add a token to that model?

**Sources.** The early milestones are from [Sennrich et al., ACL 2016](https://aclanthology.org/P16-1162/), [Kudo, ACL 2018](https://aclanthology.org/P18-1007/), [Kudo & Richardson, EMNLP 2018](https://aclanthology.org/D18-2012/), [Wang et al., Findings EMNLP 2020](https://aclanthology.org/2020.findings-emnlp.240/), [Chau et al., Findings EMNLP 2020](https://aclanthology.org/2020.findings-emnlp.118/), and [Cui, Yang & Yao, 2023 preprint](https://arxiv.org/abs/2304.08177). For later milestones, see Petrov §§3–5, Yamaguchi §§3–7, Smith §§2–4, Joshi §5, Churchill §4, and CKTN v5 §§3–4.

## Slide 8 · How to Add Tokens to a Pretrained Model

**On the slide.** The top row shows the four steps. The middle panel explains the information each initialization method uses and highlights findings from Mundra and Joshi. The bottom row shows approaches for transferring a tokenizer or its vocabulary.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Arial", "primaryColor": "#e4f0ec", "primaryTextColor": "#182630", "primaryBorderColor": "#94b8ac", "lineColor": "#156858", "clusterBkg": "#f8faf7", "clusterBorder": "#c8dcd4"}}}%%
flowchart TB
    subgraph P["Vocabulary expansion pipeline"]
        direction LR
        A["Select tokens"] --> B["Add embedding / LM head rows"] --> C["Initialize"] --> D["CPT"]
    end
    subgraph I["Information for initialization"]
        direction LR
        M["Mean-of-subwords<br/>e12 = (e1 + e2) / 2"]
        F["FOCUS<br/>Target-language fastText"]
        W["WECHSEL<br/>Cross-lingual embeddings"]
    end
    P -. "Initialization step" .-> I
    subgraph T["Tokenizer and vocabulary transfer"]
        direction LR
        T1["MATT<br/>Attention"]
        T2["Trans-Tokenization<br/>Translation data"]
        T3["Sakajo et al.<br/>Bilingual dictionary"]
    end
    classDef focus fill:#104a40,color:#ffffff,stroke:#104a40;
    class C focus;
```

**Speaker script.** Let’s follow the top row. First, we choose which tokens to add. CKTN trains a separate tokenizer and uses it to find pieces to add to the original vocabulary. In-Place keeps the existing BPE merges and learns new ones on the target text. That gives us a way to trace each new token back to the pieces that formed it.

Second, we add the weights the model needs to read the new token and select it when generating text. Qwen2.5-0.5B shares weights between its input embeddings and its language-model head, so one new row serves both purposes.

So what goes into that row? Look at the example in the middle. We merge the two pieces on the left to form a new token. A simple way to initialize that token is to average the two existing vectors. That’s *mean-of-subwords*. Mundra and colleagues give a geometric reason to try it. The average stays inside the convex hull of the existing vectors. FOCUS uses fastText trained on the target language to find similar tokens. WECHSEL uses embeddings that have been aligned across two languages.

The last step is continued pretraining, or CPT. This gives the model a chance to learn how to use the new tokens in real sentences. In their Hindi experiments, Joshi and colleagues found that measuring loss after a short training run was more useful for comparing initialization methods than measuring it right after adding the tokens.

At the bottom are three ways to transfer a tokenizer or vocabulary. MATT uses attention from the original model. Trans-Tokenization uses translation data, and Sakajo and colleagues use a bilingual dictionary. These methods need different resources, which is what we’ll look at on the next slide.

**Sources.** CKTN v5 §3.2, In-Place §§2–4, Tejaswi Table 5, Mundra §3, FOCUS Figure 1, WECHSEL §3, Joshi §5 and Table 1, Trans-Tokenization §3, MATT §§3–4, and Sakajo §3. The diagram is based on these descriptions and the [Qwen configuration](https://huggingface.co/Qwen/Qwen2.5-0.5B/blob/main/config.json).

## Slide 9 · Comparing the Approaches and Defining Our Research Question

**On the slide.** The table compares each method’s idea, strengths, limitations, evidence on decoders, and data requirements. The strip at the bottom states our research question for Qwen2.5-0.5B and Tày–Nùng. The table below expands on the short entries shown on the slide.

| Method | Main idea | Strength | Limitation | Decoder evidence | Resources needed |
|---|---|---|---|---|---|
| In-Place | Continue learning BPE merges from the original tokenizer | New tokens can be decomposed into existing pieces for initialization | Depends on BPE and pre-tokenization rules. A larger vocabulary may reduce decoding throughput | LFM2 | Checkpoint and raw text |
| Auxiliary tokenizer · CKTN, Yamaguchi | Learn target-language pieces and select candidates to add | Picks up common pieces in the target corpus | Requires integrating Unigram scores or BPE rules. Rare pieces may get too few training updates | Yamaguchi used Llama and Gemma. CKTN used a RemBERT encoder | Raw text to train the auxiliary tokenizer and continue pretraining |
| FOCUS / WECHSEL | Use similarity between tokens to transfer their vectors | Uses semantic relationships for initialization | Depends on the quality of the auxiliary embeddings | WECHSEL used GPT-2. Yamaguchi tested FOCUS on Llama 2 | Target-language fastText or aligned source and target embeddings |
| MATT | Align text spans and transfer attention behavior to the new tokenizer | Uses information from inside the original checkpoint | Requires running a teacher and student and aligning spans | Gemma 3 and Qwen3 | Original checkpoint and raw text |
| Trans-Tokenization | Align subwords using translation data | Uses translation evidence to transfer embeddings | Depends on translation coverage and quality | Mistral | Translation data |
| Bilingual dictionary · Sakajo et al. | Infer subword mappings from dictionary entries and BPE rules | Works with word pairs in place of parallel sentences | Depends on dictionary coverage | Llama 3.1 | Bilingual dictionary |
| LGSE | Compose embeddings from morphemes and apply regularization | Uses morpheme boundaries | Requires a morphological segmenter | The original study used an XLM-R encoder | Morphological segmentation resources and target-language text |

**Speaker script.** I’d focus on the two columns on the right. Which decoders have these methods been tested on? And do we have the data they need?

The first two approaches can work with raw text, which we already have. Continuing the BPE merges also lets us trace each new token back to its original pieces, so it’s straightforward to initialize it by averaging their vectors. Further down the table, FOCUS and WECHSEL need auxiliary embeddings. MATT needs a pass through the original model to collect attention signals. Sakajo’s method depends on dictionary coverage. The LGSE study used an XLM-R encoder and needed a morphological segmenter.

So what are we still trying to find out? CKTN tested vocabulary expansion on an encoder for Tày–Nùng. The average number of pieces went from about 1.80 to 1.24. Yamaguchi tested different numbers of new tokens on decoders, and Han ran experiments on Qwen for other languages. With Qwen2.5-0.5B, we want to know what happens to quality when the same Tày–Nùng text uses fewer tokens. We’ll use bits per character to evaluate language modeling and macro-F1 to evaluate topic classification.

To see where any improvement comes from, we’ll start with the original Qwen model and compare it with two versions trained further on Tày–Nùng. One keeps the original vocabulary, and the other gets new tokens. Comparing those two versions will help us see what the added tokens contribute. Before we get into the experiment, I’ll hand over to Quân, who’ll introduce the Tày–Nùng dataset and show how the current tokenizers split the text.

**Sources.** CKTN v5 Tables 1, 9, and 11, Yamaguchi’s journal version §§6.3 and 7.4 and Figures 3 and 5, and Han §§3–4, Figure 2, and Appendix B. See also the [project’s experimental design](../overview.vi.md#8-phương-pháp).

## Slide 19 · References

**On the slide.** Each entry shows the authors and year and links to the original paper. The left column contains seven sources on motivation, data, and evaluation metrics. The right column contains seven sources on vocabulary expansion and training. The first two groups in the [reference list](#references) follow the same order as the slide.

**Speaker script.** These are the main sources we used. CKTN is where our Tày–Nùng data comes from, and the Yamaguchi paper is one of the studies we used to design the experiment. You can click the authors’ names on the slide to open the papers. Thank you for listening. We’re happy to take questions.

**Sources.** See the [reference list](#references) for paper titles, publication details, and links.

## References

### Slide 19 · Motivation, Data, and Evaluation

- Petrov, A., et al. (2023). *Language Model Tokenizers Introduce Unfairness Between Languages*. NeurIPS. [Original paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/74bb24dca8334adce292883b4b651eda-Abstract-Conference.html).
- Ahia, O., et al. (2023). *Do All Languages Cost the Same? Tokenization in the Era of Commercial Language Models*. EMNLP. [Original paper](https://arxiv.org/abs/2305.13707).
- Lundin, J. M., et al. (2025). *The Token Tax: Systematic Bias in Multilingual Tokenization*. arXiv. [Original paper](https://arxiv.org/abs/2509.05486).
- Dinh, A. T. D., Vo, K. N. H., Doan, V. C., Ta, T. T., & Lam, K. D. A. (2026). *Echoes Across Vietnam’s Highlands, Delta, and Coast: A Multilingual Corpus for Cham, Khmer, and Tay-Nung*. arXiv v5. [Original paper](https://arxiv.org/html/2607.08362v5) · [Local PDF, v5](../../papers/corpus/2607.08362v5.pdf).
- Lee, K. S. J. W., et al. (2026). *Equity with Efficiency: An Empirical Study of Tokenizers for Multilingual Large Language Models*. arXiv. [Original paper](https://arxiv.org/abs/2606.15044v1).
- Rust, P., et al. (2021). *How Good is Your Tokenizer? On the Monolingual Performance of Multilingual Language Models*. ACL. [Original paper](https://aclanthology.org/2021.acl-long.243/).
- Mielke, S. J., et al. (2019). *What Kind of Language Is Hard to Language-Model?* ACL. [Original paper](https://aclanthology.org/P19-1491/).

### Slide 19 · Vocabulary Expansion and Training

- Yamaguchi, A., Villavicencio, A., & Aletras, N. (2026). *How Can We Effectively Expand the Vocabulary of LLMs with 0.01GB of Target Language Text?* Computational Linguistics 52(1). [Published version](https://aclanthology.org/2026.cl-1.9/) · [Experiment code](https://github.com/gucci-j/lowres-cve).
- Tejaswi, A., Gupta, N., & Choi, E. (2024). *Exploring Design Choices for Building Language-Specific LLMs*. Findings EMNLP. [Original paper](https://aclanthology.org/2024.findings-emnlp.614/).
- Smith, J. T. H., et al. (2026). *In-Place Tokenizer Expansion for Pre-trained LLMs*. arXiv. [Original paper](https://arxiv.org/abs/2607.15232v1).
- Mundra, N., et al. (2024). *An Empirical Comparison of Vocabulary Expansion and Initialization Approaches for Language Models*. CoNLL. [Original paper](https://aclanthology.org/2024.conll-1.8/).
- Han, A., Chen, A., Sun, Y., & Zhao, X. (2026). *Scaling Laws or Threshold Effects: Exploring the Optimal Vocabulary Size for Balancing Performance and Efficiency in Low-Resource Languages*. Findings ACL. [Original paper](https://aclanthology.org/2026.findings-acl.1588/).
- Joshi, R., et al. (2026). *Beyond Initialization Loss: A Systematic Study of Token Embedding Initialization Strategies for LLM Vocabulary Extension*. arXiv. [Original paper](https://arxiv.org/abs/2608.03494).
- Hu, E. J., et al. (2022). *LoRA: Low-Rank Adaptation of Large Language Models*. ICLR. [Original paper](https://arxiv.org/abs/2106.09685).

### Slide 7 · Historical Milestones

- Sennrich, R., Haddow, B., & Birch, A. (2016). *Neural Machine Translation of Rare Words with Subword Units*. ACL. [Original paper](https://aclanthology.org/P16-1162/).
- Kudo, T. (2018). *Subword Regularization: Improving Neural Network Translation Models with Multiple Subword Candidates*. ACL. [Original paper](https://aclanthology.org/P18-1007/).
- Kudo, T., & Richardson, J. (2018). *SentencePiece: A Simple and Language Independent Subword Tokenizer and Detokenizer for Neural Text Processing*. EMNLP System Demonstrations. [Original paper](https://aclanthology.org/D18-2012/).
- Devlin, J., et al. (2019). *BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding*. NAACL. [Original paper](https://aclanthology.org/N19-1423/) · [mBERT](https://github.com/google-research/bert/blob/master/multilingual.md).
- Conneau, A., et al. (2020). *Unsupervised Cross-lingual Representation Learning at Scale*. ACL. [Original paper](https://aclanthology.org/2020.acl-main.747/).
- Wang, Z., Lipton, Z. C., & Tsvetkov, Y. (2020). *Extending Multilingual BERT to Low-Resource Languages*. Findings EMNLP. [Original paper](https://aclanthology.org/2020.findings-emnlp.240/).
- Chau, E. C., Lin, L. H., & Smith, N. A. (2020). *Parsing with Multilingual BERT, a Small Corpus, and a Small Treebank*. Findings EMNLP. [Original paper](https://aclanthology.org/2020.findings-emnlp.118/).
- Cui, Y., Yang, Z., & Yao, X. (2023, first preprint). *Efficient and Effective Text Encoding for Chinese LLaMA and Alpaca*. arXiv. [Original paper](https://arxiv.org/abs/2304.08177).
- Churchill, G., & Skiena, S. (2026). *Reducing Tokenization Premiums for Low-Resource Languages*. arXiv. [Original paper](https://arxiv.org/abs/2601.13328v1).

### Slides 8–9 · Initialization and Tokenizer Transfer

- Dobler, K., & de Melo, G. (2023). *FOCUS: Effective Embedding Initialization for Monolingual Specialization of Multilingual Models*. EMNLP. [Original paper](https://aclanthology.org/2023.emnlp-main.829/).
- Minixhofer, B., Paischer, F., & Rekabsaz, N. (2022). *WECHSEL: Effective Initialization of Subword Embeddings for Cross-Lingual Transfer of Monolingual Language Models*. NAACL. [Original paper](https://aclanthology.org/2022.naacl-main.293/).
- Haltiuk, M., & Smywiński-Pohl, A. (2025, first preprint). *Model-Aware Tokenizer Transfer*. arXiv. [Version 2](https://arxiv.org/abs/2510.21954v2).
- Remy, F., et al. (2024). *Trans-Tokenization and Cross-lingual Vocabulary Transfers: Language Adaptation of LLMs for Low-Resource NLP*. COLM. [Original paper](https://arxiv.org/abs/2408.04303v1).
- Sakajo, H., et al. (2025). *Dictionaries to the Rescue: Cross-Lingual Vocabulary Transfer for Low-Resource Languages Using Bilingual Dictionaries*. Findings ACL. [Original paper](https://aclanthology.org/2025.findings-acl.1333/).
- Teklehaymanot, H. K., et al. (2026). *LGSE: Lexically Grounded Subword Embedding Initialization for Low-Resource Language Adaptation*. arXiv. [Original paper](https://arxiv.org/abs/2603.22629).
- Qwen Team. *Qwen2.5-0.5B*. [Checkpoint configuration with `tie_word_embeddings: true`](https://huggingface.co/Qwen/Qwen2.5-0.5B/blob/main/config.json).

### Additional Sources from the Team Outline

- Roy, A., Roy, P., & Patel, H. (2026). *Measuring the Tokenization Premium: A Cost Audit for Underserved Language Communities*. arXiv. [Original paper](https://arxiv.org/abs/2608.09046).
- Teklehaymanot, H. K., & Nejdl, W. (2025). *Tokenization Disparities as Infrastructure Bias: How Subword Systems Create Inequities in LLM Access and Efficiency*. arXiv. [Original paper](https://arxiv.org/abs/2510.12389).
