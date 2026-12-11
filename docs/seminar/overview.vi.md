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

**Vì sao chọn decoder-only.** Ba vấn đề trên ảnh hưởng mạnh nhất đến LLM decoder-only (GPT, Qwen, Llama, Gemma), vì:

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

### 5.3. Nghiên cứu liên quan

-  [**Echoes Across Vietnam's Highlands, Delta, and Coast**](docs/papers/corpus/2607.08362v5.pdf) (Dinh, Vo et al., 2026). Công bố corpus CKTN và CKTN-ELECTRA:
  - mở rộng vocab RemBERT bằng SentencePiece Unigram phụ;
  - khởi tạo embedding token mới bằng trung bình subword;
  - continued pretraining kiểu ELECTRA.
- [**Reducing Tokenization Premiums for Low-Resource Languages**](docs/papers/token-premium-reduction/2601.13328v1.pdf) (Churchill & Skiena, 2026). Phân tích tokenization premium của 10 LM và đề xuất thêm token post-hoc, thử trên Llama 3.2 1B với 12 ngôn ngữ.

Kết quả tokenizer trên Tày-Nùng do CKTN báo cáo:

| Model | Fertility ↓ | Continuation-token ratio ↓ |
|---|---:|---:|
| CKTN-ELECTRA | 1.24 | 5.6% |
| RemBERT | 1.80 | 44.5% |
| XLM-R | 1.92 | 11.0% |
| mBERT | 1.95 | 41.3% |

## 6. Khoảng trống và đóng góp

| CKTN đã làm | Đồ án này |
|---|---|
| Chỉ encoder-only (RemBERT) | **Decoder-only LLM** (Qwen), đúng đối tượng của motivation |
| Một cấu hình vocab (+4,213 token) | **Sweep k** → đường cong trade-off giữa efficiency và quality |
| Downstream chỉ báo cáo gộp 3 ngôn ngữ | Kết quả **riêng Tày-Nùng** |
| Không đo tokenizer của LLM | Benchmark Qwen, Llama, Gemma |

Một lưu ý từ CKTN: thêm vocab vào RemBERT là cần nhưng chưa đủ (macro-F1 chỉ tăng từ 0.0012 lên 0.0053). Vì vậy cách khởi tạo và cách huấn luyện quan trọng ngang với việc thêm token.

## 7. Phương pháp

1. **Benchmark tokenizer.** Đo fertility, continuation-token ratio và số token/document trên dev Tày-Nùng cho tất cả tokenizer ở mục 5.2.
2. **Chọn token mới.**
   - Train một tokenizer phụ trên tập train Tày-Nùng.
   - Lọc theo tần suất và tính hợp lệ: loại token dính dấu câu, chỉ có chữ số, hoặc trùng với vocab cũ.
   - Lấy top-k với k ∈ {1k, 2k, 4k, 8k}.
3. **Mở rộng mode l.** Thêm k dòng vào embedding và LM head, khởi tạo theo:
   - **mean-of-subwords:** trung bình embedding của các subword cũ ghép thành token mới;
   - **random:** làm baseline.
4. **Continued pretraining** trên 4,062 docs train. Dùng LoRA cho thân model, đồng thời train embedding và LM head.
5. **Đánh giá** theo mục 8.

### Các cấu hình so sánh

| Cấu hình | Mô tả | Mục đích |
|---|---|---|
| A | Qwen gốc, không train | Baseline |
| B | Qwen gốc + CPT, **không** thêm vocab | Đối chứng để tách tác động của CPT (RQ3) |
| C | Qwen + k token + CPT (4 mức k × 2 cách init) | Phương pháp chính (RQ1, RQ2) |

## 8. Đánh giá

| Trục | Metric |
|---|---|
| Efficiency | Fertility (token/từ), token/document, tốc độ sinh (token/s, số bước decode cho cùng nội dung) |
| Quality (intrinsic) | **Bits-per-character (BPC)** trên dev |
| Quality (downstream) | Classification accuracy và **macro-F1** trên test Tày-Nùng (9 lớp) |
| Tham chiếu | CKTN-ELECTRA trên riêng Tày-Nùng (script `eval_downstream_by_language.py`) |

**Lưu ý:** không so sánh perplexity theo token giữa các vocab khác nhau, vì số token thay đổi theo vocab. BPC chuẩn hóa theo ký tự nên so sánh được.

## 9. Kết quả mong đợi

- Bảng tokenization premium hiện tại của các LLM phổ biến trên Tày-Nùng.
- Đường cong fertility theo k, và BPC / macro-F1 theo k, chỉ ra điểm cân bằng.
- Kết luận về vai trò của vocab expansion so với chỉ CPT (cấu hình B so với C).
- So sánh hai cách khởi tạo embedding trong điều kiện ít dữ liệu.

Nếu kết quả cho thấy vocab expansion không có lợi so với chỉ CPT, đó vẫn là một đóng góp hợp lệ nhờ có thiết kế đối chứng.

## 10. Phạm vi và giới hạn

- **Không** nhằm tạo ra chatbot Tày-Nùng dùng được. Sản phẩm của đồ án là phép đo trade-off.
- Dữ liệu chỉ có văn phong báo chí nhà nước, không có văn bản thông thường hay code-switching.
- Tày và Nùng bị gộp chung nhãn `tay_nung`, nên không đánh giá riêng từng ngôn ngữ được.
- ~2.5M token là ít, nên kết luận chỉ áp dụng cho model nhỏ (0.5B–1B).
- Không có đánh giá chất lượng sinh văn bản bởi người bản ngữ.
- Corpus không có giấy phép riêng, bài gốc thuộc quyền của nơi đăng. Chỉ dùng cho nghiên cứu, không phân phối lại.

## 11. Tài nguyên tính toán

- Google Colab (T4) cho continued pretraining Qwen2.5-0.5B với LoRA cộng embedding/LM head.
- Máy local (RTX 3050 6GB) cho benchmark tokenizer và đánh giá.
- Llama và Gemma cần chấp nhận license trên Hugging Face trước khi tải.

## 12. Liên kết

- Paper CKTN: https://arxiv.org/abs/2607.08362
- Code và hướng dẫn tải corpus: https://github.com/nhatkhangcs/cktn-electra
- CKTN-ELECTRA: https://huggingface.co/nhatkhangdtp/CKTN-ELECTRA
- Reducing Tokenization Premiums for Low-Resource Languages: https://arxiv.org/abs/2601.13328