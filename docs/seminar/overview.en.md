# Tổng quan đề tài

**Vocabulary Expansion for Decoder-only LLMs on Tày-Nùng: Trade-off between Tokenization Efficiency and Language Modeling Quality**

*Mở rộng vocabulary cho LLM decoder-only trên tiếng Tày-Nùng: cân bằng giữa hiệu quả tokenization và chất lượng mô hình ngôn ngữ*

---

## 1. Bài toán

Tokenizer của các mô hình ngôn ngữ đa ngữ được huấn luyện trên dữ liệu phân bố không đều giữa các ngôn ngữ. Với ngôn ngữ ít tài nguyên như Tày-Nùng:

- Một từ bị tách thành nhiều subword token.
- Cùng một lượng nội dung cần nhiều token hơn so với ngôn ngữ phổ biến.
- Hệ quả: sequence dài hơn, chi phí cao hơn, chứa được ít nội dung hơn trong context window.

Hiện tượng này gọi là **tokenization premium** (hay tokenization inefficiency).

## 2. Motivation

**Bất bình đẳng về chi phí giữa các ngôn ngữ.** Với LLM, mọi thứ được tính theo token:

| Khía cạnh | Ảnh hưởng khi một từ cần nhiều token |
|---|---|
| Chi phí | API tính tiền theo token, nên người dùng Tày-Nùng trả nhiều hơn cho cùng nội dung |
| Tốc độ | Decoder sinh mỗi token là một lượt forward, nên càng nhiều token thì càng chậm |
| Context window | Cùng giới hạn token nhưng chứa được ít văn bản hơn |
| Chất lượng | Fertility càng cao thì độ chính xác của LLM càng thấp (xem *The Token Tax*, mục 6.1) |

**Vì sao chọn decoder-only.** Những vấn đề trên ảnh hưởng mạnh nhất đến LLM decoder-only (GPT, Qwen, Llama, Gemma), vì:

- prompt và câu trả lời nằm chung một chuỗi, cùng chiếm context window;
- output được sinh tuần tự từng token.

Encoder (BERT, RemBERT) xử lý cả câu trong một lượt và không sinh văn bản, nên chịu ảnh hưởng ít hơn.

**Vì sao chọn Tày-Nùng.** Đây là ngôn ngữ ít tài nguyên, viết bằng chữ Latin nhưng ít văn bản số chuẩn hóa. Corpus CKTN (2026) vừa được công bố nên có thể thực nghiệm trên dữ liệu thật.

**Vì sao chọn vocabulary expansion.** Phương pháp này bổ sung token phù hợp vào vocab hiện có của một model đã huấn luyện, không phải train tokenizer và model mới từ đầu.

## 3. Câu hỏi nghiên cứu

> **RQ:** Khi mở rộng vocabulary cho một LLM decoder-only nhỏ bằng token Tày-Nùng, số token giảm được bao nhiêu, và chất lượng mô hình hóa / hiểu ngôn ngữ Tày-Nùng có được giữ nguyên hoặc cải thiện không?

- **RQ1:** Thêm bao nhiêu token là đủ? Từ mức nào trở đi việc thêm token không còn mang lại lợi ích?
- **RQ2:** Khởi tạo embedding cho token mới theo cách nào hiệu quả hơn khi dữ liệu ít?
- **RQ3:** Phần cải thiện đến từ **vocab mới**, hay chỉ đến từ **việc continued pretraining trên dữ liệu Tày-Nùng**?

## 4. Kiến thức nền

### 4.1. Encoder và decoder trong Transformer

| | Encoder | Decoder |
|---|---|---|
| Attention mask | Hai chiều (nhìn cả trước và sau) | Một chiều / causal (chỉ nhìn token trước) |
| Đầu ra | Vector biểu diễn | Văn bản, sinh từng token |
| Ứng dụng | Phân loại, retrieval, NER | Chat, dịch, tóm tắt, sinh văn bản |

Ba họ kiến trúc:

- **Encoder-only:** BERT, XLM-R, RemBERT, CKTN-ELECTRA.
- **Encoder-decoder:** Transformer gốc, T5, mT5, NLLB. Decoder lấy thông tin từ encoder qua cross-attention.
- **Decoder-only:** GPT, Qwen, Llama, Gemma. Đây là kiến trúc của các LLM hiện nay. Prompt và output được nối thành một chuỗi duy nhất, và self-attention xử lý cả hai.

### 4.2. Vocabulary expansion tác động vào đâu

```
token IDs → [Embedding matrix] → N × Transformer block → [LM head] → xác suất trên vocab
               ↑ thêm k dòng        (W_Q, W_K, W_V... giữ nguyên)    ↑ thêm k dòng
```

- **Embedding matrix:** thêm một dòng cho mỗi token mới để model *đọc* được token đó.
- **LM head:** thêm một dòng cho mỗi token mới để model *sinh* được token đó.
- **Thân model:** không thay đổi kích thước, vì các ma trận ở đây làm việc trên vector chứ không phải trên token ID.

Thêm token không có nghĩa là model tự hiểu token đó. Cần **khởi tạo embedding** hợp lý và **continued pretraining** để model học cách dùng token mới.

## 5. Tài nguyên

### 5.1. Corpus CKTN (phần Tày-Nùng)

| Thông tin | Số lượng |
|---|---|
| Documents | 5,078 |
| Sentences | 68,487 |
| Subword tokens (BPE) | ~2.50M |
| Pretraining train / dev | 4,062 / 1,016 docs |
| Classification | 9 lớp; train / dev / test = 3,184 / 556 / 934 |
| Retrieval | 5,016 cặp summary–document |

- **Định dạng:** JSON với các trường `site, category, url, title, summary, tags, content`.
- **Nguồn:** tin tức từ VOV và trang Dân tộc & Miền núi, thu thập khoảng tháng 2/2026.
- **Tải về:**

```bash
pip install gdown
gdown --folder https://drive.google.com/drive/folders/1x9bP8J1vf3GdSyjZzaDpvH39YM3tI0qn -O corpus
```

### 5.2. Model và tokenizer

| Model | Loại | Tokenizer | Vai trò |
|---|---|---|---|
| Qwen2.5-0.5B | Decoder-only | BPE | **Model chính** (không gated, vừa Colab) |
| Llama-3.2-1B | Decoder-only | BPE | Lặp lại nếu đủ thời gian (gated) |
| Gemma-3-1B | Decoder-only | SentencePiece | Benchmark tokenizer (gated) |
| RemBERT | Encoder-only | SentencePiece | Benchmark tokenizer |
| CKTN-ELECTRA | Encoder-only | SentencePiece (+4,213 token) | Tham chiếu |

### 5.3. Kết quả tokenizer trên Tày-Nùng do CKTN báo cáo

| Model | Fertility ↓ | Continuation-token ratio ↓ |
|---|---:|---:|
| CKTN-ELECTRA | 1.24 | 5.6% |
| RemBERT | 1.80 | 44.5% |
| XLM-R | 1.92 | 11.0% |
| mBERT | 1.95 | 41.3% |

## 6. Nghiên cứu liên quan

Mức ưu tiên đọc: ⭐⭐⭐ đọc kỹ · ⭐⭐ đọc abstract + ý chính · ⭐ chỉ cần biết để nhắc tới.
Paper đánh dấu *(cần tải)* chưa có trong Drive.

### 6.0. Paper nền tảng của đề tài

**⭐⭐⭐ [Echoes Across Vietnam's Highlands, Delta, and Coast](docs/papers/corpus/2607.08362v5.pdf)** (Dinh, Vo et al., 2026)
Công bố CKTN, corpus và benchmark đầu tiên cho tiếng Chăm, Khmer và Tày-Nùng (44K documents, gồm các tác vụ pretraining, phân loại và retrieval). Nhóm tác giả mở rộng vocab RemBERT bằng một tokenizer Unigram phụ, khởi tạo token mới bằng trung bình subword, rồi pretrain tiếp kiểu ELECTRA có lọc theo chữ viết. Kết quả cho thấy fertility giảm rõ rệt và phân loại tốt nhất, nhưng chỉ làm trên encoder và chỉ báo cáo số gộp ba ngôn ngữ.

### 6.1. Tokenization premium: đo lường và hệ quả

**⭐⭐⭐ Petrov et al. 2023, [*Language Model Tokenizers Introduce Unfairness Between Languages*](https://arxiv.org/abs/2305.15425)** (NeurIPS) *(cần tải)*
Paper gốc định nghĩa tokenization premium: dùng văn bản song song để so số token cần cho cùng nội dung giữa các ngôn ngữ. Chênh lệch có thể lên đến hàng chục lần, kể cả với tokenizer được thiết kế đa ngữ. Tác giả lập luận rằng sự chênh lệch này gây bất công về chi phí, độ trễ và lượng ngữ cảnh, và kêu gọi thiết kế tokenizer công bằng hơn.

**⭐⭐ Ahia et al. 2023, [*Do All Languages Cost the Same?*](https://arxiv.org/abs/2305.13707)** (EMNLP) *(cần tải)*
Phân tích chi phí và chất lượng của API OpenAI trên 22 ngôn ngữ. Người dùng nhiều ngôn ngữ vừa bị tính tiền cao hơn cho cùng nội dung, vừa nhận kết quả kém hơn. Những người này thường ở các khu vực vốn khó chi trả cho API nhất, nên đây là trích dẫn chuẩn cho góc chi phí.

**⭐⭐ [The Token Tax: Systematic Bias in Multilingual Tokenization](docs/papers/token-premium-reduction/2509.05486v1.pdf)** (Lundin et al., 2025)
Đánh giá 10 LLM trên AfriMMLU (16 ngôn ngữ châu Phi). Fertility (token/từ) dự đoán khá chắc độ chính xác: fertility càng cao thì accuracy càng thấp, ở mọi model và mọi môn. Đây là bằng chứng rằng premium không chỉ tốn tiền mà còn làm model kém đi, và token gấp đôi thì chi phí huấn luyện tăng khoảng bốn lần.

**⭐⭐ [Measuring the Tokenization Premium: A Cost Audit for Underserved Language Communities](docs/papers/token-premium-reduction/2608.09046v1.pdf)** (Roy et al., 2026)
Đề xuất benchmark TEA, đo premium của tokenizer GPT-4o, Qwen2.5 và Mistral trên cùng một bộ nội dung dịch sang 5 ngôn ngữ. Với tokenizer Qwen2.5, tiếng Bengali tốn gấp khoảng 4.5 lần token so với tiếng Anh, làm context 128K chỉ còn tương đương khoảng 82K (với GPT-4o). Yoruba viết chữ Latin nhưng vẫn bị phạt nặng, cho thấy dùng chữ Latin không đảm bảo hiệu quả. Điều này liên quan trực tiếp đến Tày-Nùng.

**⭐⭐⭐ [Equity with Efficiency: An Empirical Study of Tokenizers for Multilingual LLMs](docs/papers/token-premium-reduction/2606.15044v1.pdf)** (Lee et al., 2026)
So sánh có hệ thống các tokenizer "công bằng" trên benchmark 11 ngôn ngữ Đông Nam Á, đánh giá cả độ nén, độ công bằng giữa các ngôn ngữ và hiệu năng downstream (train model 1.5B trên cùng dữ liệu). Parity-aware BPE nằm trên đường biên tối ưu giữa efficiency và equity. Kết luận: công bằng và hiệu quả không nhất thiết mâu thuẫn. Đây là mẫu tốt để thiết kế phần benchmark tokenizer, và rất gần khu vực ngôn ngữ của đề tài.

**⭐ [Tokenization Disparities as Infrastructure Bias](docs/papers/token-premium-reduction/2510.12389v1.pdf)** (Teklehaymanot & Nejdl, 2025)
Đo hiệu quả tokenization trên hơn 200 ngôn ngữ bằng tiktoken, với các chỉ số như token/câu và chi phí tương đối so với tiếng Anh. Ngôn ngữ chữ Latin thường hiệu quả hơn; ngôn ngữ không dùng chữ Latin hoặc giàu hình thái có thể tốn gấp 3–5 lần. Dùng làm một câu dẫn chứng rằng vấn đề mang tính hệ thống.

### 6.2. Vocabulary expansion cho LLM

**⭐⭐⭐ [Reducing Tokenization Premiums for Low-Resource Languages](docs/papers/token-premium-reduction/2601.13328v1.pdf)** (Churchill & Skiena, 2026)
Phân tích thiết kế tokenizer của 10 LM phổ biến và premium theo từng ngôn ngữ. Tác giả đề xuất thêm token post-hoc để gộp các ký tự đang bị tách thành nhiều token thành một token duy nhất, áp dụng cho 12 ngôn ngữ ít tài nguyên. Trên Llama 3.2 1B, input đã nén cho hidden state cuối gần giống input gốc, tức là nén không làm mất nhiều thông tin.

**⭐⭐⭐ [How Can We Effectively Expand the Vocabulary of LLMs with 0.01GB of Target Language Text?](docs/papers/vocabulary-expansion/2406.11477v2.pdf)** (Yamaguchi et al., 2024; CL 2026)
**Paper gần đề tài nhất.** Nghiên cứu vocab expansion cho LLM khi chỉ có khoảng 30K câu ngôn ngữ đích (tương đương quy mô Tày-Nùng), so sánh nhiều cách init (Random, Mean, Merge, FOCUS, Align) và nhiều chiến lược CPT. Kết quả là một bộ chiến lược giúp inference nhanh hơn mà downstream vẫn ngang baseline. Model dùng là Llama2 7B, Llama3 8B, Gemma2 9B; code public tại `github.com/gucci-j/lowres-cve`.

**⭐⭐⭐ [Exploring Design Choices for Building Language-Specific LLMs](docs/papers/vocabulary-expansion/2406.14670v2.pdf)** (Tejaswi et al., 2024)
Nghiên cứu có hệ thống cách chọn base model, mở rộng vocab và continued pretraining ảnh hưởng thế nào đến cả efficiency (số token) lẫn hiệu năng tác vụ. Ba phát hiện chính: hiệu năng ban đầu không dự đoán được hiệu năng sau khi adapt; mở rộng vocab kèm CPT cải thiện efficiency dễ dàng; cách init đơn giản nhất hoạt động tốt trong nhiều thiết lập. Đây là khung tham khảo cho thiết kế cấu hình A/B/C và RQ3.

**⭐⭐⭐ [In-Place Tokenizer Expansion for Pre-trained LLMs](docs/papers/vocabulary-expansion/2607.15232v1.pdf)** (Liquid AI, 2026)
Thay vì train tokenizer phụ, nhóm này **học tiếp các BPE merge** của tokenizer gốc trên dữ liệu mới. Nhờ vậy token cũ giữ nguyên và mỗi token mới có phân rã chính xác thành token cũ, rồi token mới được init bằng trung bình các sub-token đó. Huấn luyện hai giai đoạn: chỉ train embedding trước, sau đó CPT toàn model. Tiếng Việt giảm khoảng 2.6 lần số token. Paper cũng lập luận rằng với **model nhỏ**, ma trận embedding/LM head chiếm phần đáng kể chi phí, nên việc chọn đúng vocab càng quan trọng. Đây là cách chọn token phù hợp nhất cho Qwen (BPE).

### 6.3. Khởi tạo embedding cho token mới

**⭐⭐⭐ [An Empirical Comparison of Vocabulary Expansion and Initialization Approaches for Language Models](docs/papers/vocabulary-expansion/2407.05841v2.pdf)** (Mundra et al., 2024)
Chứng minh về lý thuyết rằng init embedding mới **nằm trong bao lồi** (convex hull) của embedding cũ là lựa chọn tốt, và đề xuất Constrained Word2Vec (CW2V). Thực nghiệm trên RoBERTa và LLaMA 2 với 4 ngôn ngữ và 5 tác vụ cho thấy CW2V ngang hoặc tốt hơn các phương pháp phức tạp. Các cách đơn giản như multivariate init cũng cho kết quả tương đương. Đây là cơ sở lý thuyết cho mean-of-subwords (trung bình nằm trong bao lồi).

**⭐⭐ [Beyond Initialization Loss: Token Embedding Initialization Strategies for LLM Vocabulary Extension](docs/papers/vocabulary-expansion/2608.03494v1.pdf)** (Joshi et al., NVIDIA, 2026)
So sánh hơn 20 cách init cho tiếng Hindi trên model 30B. Nhóm **ghép từ subword** (subword composition) thắng cả trung bình toàn vocab lẫn các phương pháp ngoài như FOCUS. Init khác nhau cho đầu vào (embedding) và đầu ra (LM head) còn tốt hơn nữa, đạt cùng loss với ít hơn 6 lần bước CPT. Lưu ý quan trọng: loss lúc vừa init **không** dự đoán được kết quả sau CPT; chạy CPT ngắn (~50 bước) mới là tín hiệu đáng tin để chọn cách init.

**⭐⭐ Dobler & de Melo 2023, [*FOCUS: Effective Embedding Initialization for Monolingual Specialization of Multilingual Models*](https://arxiv.org/abs/2305.14481)** (EMNLP) *(cần tải)*
Init token mới bằng tổ hợp có trọng số của các token chồng lấn giữa vocab cũ và mới. Trọng số được tính từ độ tương đồng trong một không gian embedding tĩnh (fastText) học trên dữ liệu ngôn ngữ đích. Đây là baseline init "thông minh" được nhiều paper ở trên so sánh, kể cả Yamaguchi và Joshi.

**⭐⭐ Minixhofer et al. 2022, [*WECHSEL: Effective Initialization of Subword Embeddings for Cross-Lingual Transfer*](https://arxiv.org/abs/2112.06598)** (NAACL) *(cần tải)*
Dùng embedding từ đa ngữ tĩnh để tìm token nguồn tương đồng với mỗi token đích, rồi init token đích bằng trung bình có trọng số của các token đó. Phương pháp chuyển được RoBERTa và GPT-2 sang ngôn ngữ mới với chi phí train thấp hơn nhiều so với train từ đầu. Đây là tiền thân của FOCUS, nhưng cần embedding đa ngữ, thứ mà Tày-Nùng gần như không có.

**⭐ [LGSE: Lexically Grounded Subword Embedding Initialization](docs/papers/vocabulary-expansion/2603.22629v1.pdf)** (Teklehaymanot et al., 2026)
Init token mới bằng cách tách từ thành hình vị (morpheme) rồi lấy trung bình embedding của các hình vị, kèm regularization giữ embedding mới gần điểm init. Phương pháp hiệu quả với ngôn ngữ giàu hình thái như Amharic, Tigrinya. **Ít phù hợp với Tày-Nùng**, vốn là ngôn ngữ đơn lập, gần như không biến đổi hình thái.

### 6.4. Hướng thay thế: chuyển giao từ ngôn ngữ khác

**⭐⭐ [Dictionaries to the Rescue: Cross-Lingual Vocabulary Transfer Using Bilingual Dictionaries](docs/papers/cross-lingual-transfer/2506.01535v1.pdf)** (Sakajo et al., 2025)
Chuyển vocab sang ngôn ngữ ít tài nguyên chỉ cần **từ điển song ngữ**, không cần corpus song song. Phương pháp tận dụng tính chất của BPE: xóa một subword thì tokenizer quay về subword ngắn hơn, nhờ đó ước lượng embedding của subword đích theo từng vòng lặp. **Hướng phát triển tiềm năng:** dùng từ điển Tày–Việt để init token Tày-Nùng từ embedding tiếng Việt (vốn đã được LLM học tốt).

**⭐⭐ [Trans-Tokenization and Cross-lingual Vocabulary Transfers](docs/papers/cross-lingual-transfer/2408.04303v1.pdf)** (Remy et al., COLM 2024)
Init embedding của ngôn ngữ đích bằng trung bình có trọng số các token nguồn tương đồng về nghĩa, dựa trên tài nguyên dịch giữa hai ngôn ngữ. Nhóm tác giả còn đề xuất Hydra LLM với nhiều bộ embedding/LM head hoán đổi được, và đạt dịch máy tốt cho tiếng Tatar theo kiểu zero-shot. Hướng này cần dữ liệu song ngữ Tày–Việt, hiện nhóm chưa có.

**⭐ [Model-Aware Tokenizer Transfer (MATT)](docs/papers/cross-lingual-transfer/2510.21954v2.pdf)** (Haltiuk & Smywiński-Pohl, 2025)
**Thay toàn bộ tokenizer** thay vì chỉ thêm token, dùng mục tiêu distill attention từ model gốc sang model với tokenizer mới. Cách này khôi phục phần lớn hiệu năng chỉ trong vài giờ GPU, tốt hơn các heuristic chỉ dựa vào độ tương đồng embedding. Dùng làm một dòng "hướng thay tokenizer hoàn toàn" trong bảng so sánh.

### 6.5. Phương pháp và đo lường

**⭐⭐ Rust et al. 2021, [*How Good is Your Tokenizer? On the Monolingual Performance of Multilingual Language Models*](https://arxiv.org/abs/2012.15613)** (ACL) *(cần tải)*
So sánh model đa ngữ với model đơn ngữ và chỉ ra rằng chất lượng tokenizer là một nguyên nhân chính khiến model đa ngữ kém hơn. Paper định nghĩa hai chỉ số **fertility** (số subword trên mỗi từ) và **tỉ lệ từ bị tách**, cũng là các metric đề tài đang dùng. Chỉ cần thay tokenizer đa ngữ bằng tokenizer chuyên cho ngôn ngữ đó đã cải thiện hiệu năng downstream.

**⭐⭐ Mielke et al. 2019, [*What Kind of Language Is Hard to Language-Model?*](https://arxiv.org/abs/1906.04726)** (ACL) *(cần tải)*
Nghiên cứu cách so sánh công bằng độ khó mô hình hóa giữa các ngôn ngữ khi tokenization khác nhau. Tác giả chỉ ra rằng perplexity theo token phụ thuộc vào cách tách, nên phải chuẩn hóa về một đơn vị không đổi (như ký tự hoặc tổng thông tin của cả câu). Đây là cơ sở để đề tài dùng **BPC** thay vì perplexity theo token.

**⭐⭐ Hu et al. 2021, [*LoRA: Low-Rank Adaptation of Large Language Models*](https://arxiv.org/abs/2106.09685)** *(cần tải)*
Đóng băng trọng số gốc và chỉ học thêm các ma trận hạng thấp chèn vào các lớp, giảm mạnh số tham số cần train. Phương pháp cho chất lượng gần bằng fine-tune toàn bộ, đủ nhẹ để chạy trên Colab. **Lưu ý:** LoRA mặc định không train embedding và LM head, nên phải mở thêm hai phần này (ví dụ `modules_to_save` trong PEFT) thì token mới mới học được.

### 6.6. Ngoài phạm vi (không cần đọc)

- [Prompt, Translate, Fine-Tune, Re-Initialize, or Instruction-Tune?](docs/papers/cross-lingual-transfer/2506.19187v1.pdf): so sánh các cách adapt LLM cho in-context learning ở ngôn ngữ ít tài nguyên.
- [Parallel Tokenizers](docs/papers/cross-lingual-transfer/2510.06128v3.pdf): gióng vocab giữa các ngôn ngữ bằng từ điển, rồi pretrain encoder từ đầu.

## 7. Khoảng trống và đóng góp

**So với CKTN:**

| CKTN đã làm | Đồ án này |
|---|---|
| Chỉ encoder-only (RemBERT) | **Decoder-only LLM** (Qwen), đúng đối tượng của motivation |
| Một cấu hình vocab (+4,213 token) | **Sweep k** → đường cong trade-off giữa efficiency và quality |
| Downstream chỉ báo cáo gộp 3 ngôn ngữ | Kết quả **riêng Tày-Nùng** |
| Không đo tokenizer của LLM | Benchmark Qwen, Llama, Gemma |

**So với các nghiên cứu vocab expansion cho LLM** (Yamaguchi, Tejaswi, In-Place):

| Các nghiên cứu trước | Đồ án này |
|---|---|
| Model lớn: Llama2 7B, Llama3 8B, Gemma2 9B (Yamaguchi); MoE 8B (In-Place) | Model **nhỏ 0.5–1B**, loại thực tế nhất để chạy local |
| Ngôn ngữ có sẵn benchmark và dữ liệu web (Hindi, tiếng Việt, Thai…) | **Tày-Nùng**: chưa có nghiên cứu nào cho LLM |
| — | Cấu hình đối chứng **B** (CPT không thêm vocab) để tách riêng tác động của vocab |

Một lưu ý từ CKTN: thêm vocab vào RemBERT là cần nhưng chưa đủ (macro-F1 chỉ tăng từ 0.0012 lên 0.0053). Vì vậy cách khởi tạo và cách huấn luyện quan trọng ngang với việc thêm token.

## 8. Phương pháp

1. **Benchmark tokenizer.** Đo fertility, continuation-token ratio và số token/document trên dev Tày-Nùng cho tất cả tokenizer ở mục 5.2.
2. **Chọn token mới.**
   - **Cách chính:** học tiếp các BPE merge của tokenizer Qwen trên tập train Tày-Nùng (theo *In-Place Tokenizer Expansion*). Mỗi token mới có phân rã chính xác thành token cũ, tiện cho việc init.
   - **Cách so sánh:** train tokenizer Unigram phụ rồi lọc theo tần suất và tính hợp lệ (theo CKTN).
   - Lấy top-k với k ∈ {1k, 2k, 4k, 8k}.
3. **Mở rộng model.** Thêm k dòng vào embedding và LM head, khởi tạo theo:
   - **mean-of-subwords:** trung bình embedding của các token cũ ghép thành token mới (được Tejaswi, Mundra và Joshi ủng hộ);
   - **random:** làm baseline.
4. **Continued pretraining** trên 4,062 docs train, hai giai đoạn:
   - chỉ train embedding + LM head trong vài trăm bước đầu;
   - sau đó dùng LoRA cho thân model, đồng thời vẫn train embedding và LM head.
5. **Đánh giá** theo mục 9.

### Các cấu hình so sánh

| Cấu hình | Mô tả | Mục đích |
|---|---|---|
| A | Qwen gốc, không train | Baseline |
| B | Qwen gốc + CPT, **không** thêm vocab | Đối chứng để tách tác động của CPT (RQ3) |
| C | Qwen + k token + CPT (4 mức k × 2 cách init) | Phương pháp chính (RQ1, RQ2) |

## 9. Đánh giá

| Trục | Metric |
|---|---|
| Efficiency | Fertility (token/từ), token/document, tốc độ sinh (token/s, số bước decode cho cùng nội dung) |
| Quality (intrinsic) | **Bits-per-character (BPC)** trên dev |
| Quality (downstream) | Classification accuracy và **macro-F1** trên test Tày-Nùng (9 lớp) |
| Tham chiếu | CKTN-ELECTRA trên riêng Tày-Nùng (script `eval_downstream_by_language.py`) |

**Lưu ý:**
- Không so sánh perplexity theo token giữa các vocab khác nhau, vì số token thay đổi theo vocab. BPC chuẩn hóa theo ký tự nên so sánh được (Mielke et al., 2019).
- Không chọn cách init dựa vào loss ngay sau khi init, vì chỉ số này không đáng tin (Joshi et al., 2026). Phải so sau ít nhất một đoạn CPT ngắn.

## 10. Kết quả mong đợi

- Bảng tokenization premium hiện tại của các LLM phổ biến trên Tày-Nùng.
- Đường cong fertility theo k, và BPC / macro-F1 theo k, chỉ ra điểm cân bằng.
- Kết luận về vai trò của vocab expansion so với chỉ CPT (cấu hình B so với C).
- So sánh hai cách khởi tạo embedding trong điều kiện ít dữ liệu.

Nếu kết quả cho thấy vocab expansion không có lợi so với chỉ CPT, đó vẫn là một đóng góp hợp lệ nhờ có thiết kế đối chứng.

## 11. Phạm vi và giới hạn

- **Không** nhằm tạo ra chatbot Tày-Nùng dùng được. Sản phẩm của đồ án là phép đo trade-off.
- Dữ liệu chỉ có văn phong báo chí nhà nước, không có văn bản thông thường hay code-switching.
- Tày và Nùng bị gộp chung nhãn `tay_nung`, nên không đánh giá riêng từng ngôn ngữ được.
- ~2.5M token là ít, nên kết luận chỉ áp dụng cho model nhỏ (0.5B–1B).
- Không có đánh giá chất lượng sinh văn bản bởi người bản ngữ.
- Corpus không có giấy phép riêng, bài gốc thuộc quyền của nơi đăng. Chỉ dùng cho nghiên cứu, không phân phối lại.

## 12. Tài nguyên tính toán

- Google Colab (T4) cho continued pretraining Qwen2.5-0.5B với LoRA cộng embedding/LM head.
- Máy local (RTX 3050 6GB) cho benchmark tokenizer và đánh giá.
- Llama và Gemma cần chấp nhận license trên Hugging Face trước khi tải.

## 13. Liên kết

- Paper CKTN: https://arxiv.org/abs/2607.08362
- Code và hướng dẫn tải corpus: https://github.com/nhatkhangcs/cktn-electra
- CKTN-ELECTRA: https://huggingface.co/nhatkhangdtp/CKTN-ELECTRA
- Code vocab expansion ít dữ liệu (Yamaguchi et al.): https://github.com/gucci-j/lowres-cve
- Thư mục paper của nhóm: https://drive.google.com/drive/folders/13sZqVhdbJ2kLE98gH8crwy1C_Zs552F_