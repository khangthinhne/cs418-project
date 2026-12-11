# Phân công Seminar: Vocabulary Expansion cho LLM trên tiếng Tày-Nùng

**Seminar:** sáng thứ 4, 16/12 · **Thời lượng:** 30–40 phút · **Tối đa:** 20 slide
**Deadline nháp slide:** **20h thứ 2, 14/12** · **Góp ý:** sáng thứ 3 · **Tập dượt:** tối thứ 3
**Tài liệu chung:** file overview (PDF) · Paper: [Drive/papers](https://drive.google.com/drive/folders/13sZqVhdbJ2kLE98gH8crwy1C_Zs552F_)

---

## 1. Tổng quan phân công

| Thứ tự nói | Người | Phần | Số slide | Thời lượng |
|---|---|---|---|---|
| 1 | **Đạt** | Tiêu đề · Giới thiệu & động lực · Mô tả bài toán · Demo live | 6 | ~8 phút |
| 2 | **Nhi** | Lịch sử phát triển · Các hướng tiếp cận liên quan · Tài liệu tham khảo | 4 | ~7 phút |
| 3 | **Quân** | Dữ liệu CKTN · Benchmark tokenizer sơ bộ | 4 | ~8 phút |
| 4 | **Thịnh** | Phương pháp · Baseline · Độ đo · Kế hoạch phân tích · Hướng phát triển | 5 | ~9 phút |
| | | **Tổng** | **19** | **~32 phút + Q&A** |

Mỗi người tự tìm hiểu, **tự làm slide** và **tự thuyết trình** phần của mình. Nếu 30–40 phút chưa tính Q&A, mỗi người nói dài thêm 1–2 phút bằng ví dụ, **không** thêm slide.

---

## 2. Deliverable của mỗi người

Mỗi người nộp **2 thứ**, hạn **20h thứ 2, 14/12**:

1. **Slide** phần mình trong file slide chung
2. **File nội dung markdown** trong repo, tại `docs/seminar/content/`:

| Người | File |
|---|---|
| Đạt | `docs/seminar/content/01-dat-motivation-problem.md` |
| Nhi | `docs/seminar/content/02-nhi-related-work.md` |
| Quân | `docs/seminar/content/03-quan-data-benchmark.md` |
| Thịnh | `docs/seminar/content/04-thinh-method-evaluation.md` |

File markdown là **nguồn nội dung** cho slide: slide chỉ có ý chính và hình, còn file markdown ghi đầy đủ những gì sẽ nói và nguồn của từng ý. File này cũng dùng lại khi viết báo cáo ACL cuối kỳ, nên cần viết cẩn thận.

**Mẫu file** (giữ đúng các mục):

```markdown
# <Tên phần> — <Tên người>

## Tóm tắt phần trình bày
2–3 câu: phần này trả lời câu hỏi gì, kết luận chính là gì.

## Slide <số>: <tiêu đề slide>
**Nội dung trên slide:** các ý chính / mô tả hình, bảng
**Lời nói (speaker notes):** đoạn văn sẽ nói, khoảng 1–2 phút
**Nguồn:** paper / số liệu / hình lấy từ đâu (kèm số trang hoặc bảng)

## Slide <số>: ...
(lặp lại cho từng slide)

## Câu hỏi Q&A có thể gặp
- Câu hỏi 1 → ý trả lời
- Câu hỏi 2 → ý trả lời
- Câu hỏi 3 → ý trả lời

## Tài liệu tham khảo
- Tác giả (năm). *Tên paper*. Hội nghị. Link arXiv
```

Riêng **Quân** thêm mục `## Code & số liệu`: đường dẫn notebook/script, phiên bản tokenizer đã dùng, và bảng số liệu gốc.

---

## 3. Lịch & deadline

| Ngày | Việc | Deadline |
|---|---|---|
| **T6 11/12** | Mọi người đọc overview (mục 1–7). Buổi phổ biến. Quân accept license Hugging Face + tải corpus | Tối nay |
| **T7 12/12** | Đọc paper phần mình, bắt đầu làm slide. Nhi gửi bảng so sánh cho Thịnh | **20h** |
| **CN 13/12** | Quân gửi số liệu benchmark + output tokenize cho Đạt và Thịnh. Mọi người tiếp tục làm slide | **20h** |
| **T2 14/12** | Mỗi người **xong bản nháp slide** trong file chung + **nộp file markdown** `docs/seminar/content/` | **20h** |
| **T3 15/12** (sáng) | Thịnh góp ý từng phần | 12h |
| **T3 15/12** (chiều) | Mọi người sửa slide theo góp ý, tự tập phần mình và bấm giờ. Thịnh ghép slide, thống nhất format, viết câu chuyển ý | Trước giờ tập |
| **T3 15/12** (tối) | **Tập dượt cả nhóm**, hỏi chéo Q&A, sửa lần cuối | Trước 23h |
| **T4 16/12** | **Seminar** | Sáng |

**Nháp xong lúc 20h thứ 2** nghĩa là: slide đủ nội dung, đủ hình/bảng, có ghi nguồn, và file markdown đủ các mục theo mẫu. Sáng thứ 3 chỉ còn sửa theo góp ý, không bắt đầu phần mới.

---

## 4. Chi tiết từng người

### Đạt: Động lực & bài toán (slide 1–6)

**Slide cần làm**
1. Tiêu đề, tên nhóm, thành viên
2. Bối cảnh: LLM tính tiền, tốc độ và context theo token. Ngôn ngữ ít tài nguyên bị tách nhiều token hơn (tokenization premium)
3. Hậu quả: tốn chi phí, chậm hơn, ít context hơn, và **model kém chính xác hơn** (dẫn Token Tax)
4. Phát biểu bài toán + phạm vi (làm gì / không làm gì)
5. Input → Output + **ví dụ xuyên suốt**: một câu Tày-Nùng trước và sau khi mở rộng vocab
6. Sơ đồ minh họa bài toán

**Demo live (~2 phút, không tính slide):** trên Colab, tokenize câu ví dụ bằng Qwen và cho cả lớp thấy số token. Chuẩn bị sẵn ảnh chụp màn hình phòng khi mất mạng.

**Đọc**
- ⭐⭐⭐ Petrov et al. 2023: *Language Model Tokenizers Introduce Unfairness Between Languages* (cần tải)
- ⭐⭐ Ahia et al. 2023: *Do All Languages Cost the Same?* (cần tải)
- ⭐⭐ *The Token Tax* (Drive)
- ⭐⭐ *Measuring the Tokenization Premium (TEA)* (Drive)
- ⭐ *Tokenization Disparities as Infrastructure Bias* (Drive, chỉ cần 1 câu)
- Hugging Face LLM Course, Chapter 6 (phần BPE, Unigram)

**Nhận từ Quân:** output tokenize thật của câu ví dụ (CN 20h). Trong lúc chờ, làm trước các slide còn lại

---

### Nhi: Lịch sử & related work (slide 7–9 + slide tài liệu tham khảo)

**Slide cần làm**
7. **Lịch sử phát triển** (timeline): từ subword tokenizer đến vocab expansion cho LLM ít tài nguyên. Câu chuyện: tokenizer chia vocab không đều → nhận ra vấn đề → thêm token vào encoder → học cách init → chuyển sang LLM → bối cảnh ít dữ liệu → gap Tày-Nùng
8. **Các hướng tiếp cận**: pipeline vocab expansion (chọn token → thêm vào embedding/LM head → init → CPT); các cách init (mean-of-subwords, FOCUS, WECHSEL; kết quả từ Mundra và Joshi); hướng thay thế (thay toàn bộ tokenizer: MATT, Trans-Tokenization; dùng từ điển song ngữ)
9. **Bảng so sánh** các hướng (ý tưởng / ưu / nhược / dùng cho decoder? / cần dữ liệu gì), rồi chốt **gap** của nhóm
- Slide cuối: tài liệu tham khảo của cả nhóm (gom từ mục *Tài liệu tham khảo* trong file markdown của mọi người)

**Timeline gợi ý cho slide 7**

| Giai đoạn | Mốc chính | Ý nghĩa |
|---|---|---|
| 2016–2018: subword ra đời | BPE cho dịch máy (Sennrich et al.); Unigram & SentencePiece (Kudo) | Cắt từ thành mảnh để xử lý từ lạ, nền của mọi tokenizer hiện nay |
| 2019–2020: model đa ngữ dùng chung vocab | mBERT, XLM-R | Một vocab chia cho 100+ ngôn ngữ, ngôn ngữ ít dữ liệu nhận rất ít token |
| 2020–2021: mở rộng vocab cho encoder | Wang et al. 2020, Chau et al. 2020 (thêm token cho mBERT); Rust et al. 2021 | Ý tưởng *thêm token* vào model có sẵn thay vì train lại |
| 2022–2023: khởi tạo thông minh | WECHSEL (2022), FOCUS (2023) | Trọng tâm chuyển sang: token mới nên bắt đầu từ đâu |
| 2023: đặt tên vấn đề | Petrov et al., Ahia et al. | "Tokenization premium" được lượng hóa (Đạt đã giải thích, ở đây chỉ ghi mốc) |
| 2023–2024: sang LLM decoder | Chinese LLaMA (Cui et al. 2023); Tejaswi et al., Mundra et al. (2024) | Áp dụng cho LLM, nhưng chủ yếu với ngôn ngữ nhiều dữ liệu |
| 2024: bối cảnh ít dữ liệu | Yamaguchi et al. (~30K câu) | Nghiên cứu kỹ vocab expansion cho LLM khi data rất ít |
| 2025–2026: tinh chỉnh từng khâu | In-Place BPE expansion, Joshi (20+ cách init), MATT, Dictionaries, Churchill & Skiena | Tối ưu chọn token, init, huấn luyện |
| 2026: ngôn ngữ thiểu số Việt Nam | CKTN (encoder) | **Gap:** chưa có decoder LLM cho Tày-Nùng |

**Kiểm tra trước khi đưa lên slide:** tác giả và năm của Sennrich, Kudo, Wang 2020 (*Extending Multilingual BERT to Low-Resource Languages*), Chau 2020, Cui 2023 (Chinese LLaMA). Wang 2020 và Chau 2020 được trích dẫn trong phần references của *Dictionaries to the Rescue* (Drive), có thể lần theo đó. Các mốc cũ chỉ cần đọc abstract và trích dẫn, không cần đọc kỹ.

**Đọc**
- ⭐⭐⭐ *Yamaguchi et al., Expand the Vocabulary of LLMs with 0.01GB* (Drive)
- ⭐⭐⭐ *Tejaswi et al., Design Choices for Language-Specific LLMs* (Drive)
- ⭐⭐⭐ *Mundra et al., Vocabulary Expansion & Initialization* (Drive)
- ⭐⭐⭐ *In-Place Tokenizer Expansion* (Drive)
- ⭐⭐⭐ *Churchill & Skiena, Reducing Tokenization Premiums* (Drive)
- ⭐⭐ *CKTN*, phần Method (Drive)
- ⭐⭐ FOCUS, WECHSEL: ý chính (cần tải)
- ⭐⭐ *Dictionaries to the Rescue*, *Trans-Tokenization* (Drive)
- ⭐ *MATT*, *LGSE* (Drive, mỗi paper 1 dòng trong bảng)
- ⭐ Sennrich et al. (BPE), Kudo (Unigram/SentencePiece), Wang et al. 2020, Chau et al. 2020, Cui et al. 2023: chỉ đọc abstract cho timeline

**Gửi cho Thịnh:** bảng so sánh + điểm khác biệt giữa nhóm và Yamaguchi/CKTN (T7 20h)

---

### Quân: Dữ liệu & benchmark (slide 10–13)

**Làm ngay hôm nay**
- Tạo tài khoản Hugging Face, accept license cho `meta-llama/Llama-3.2-1B` và `google/gemma-3-1b-pt` (Llama có thể mất vài giờ mới được duyệt)
- Tải corpus:
  ```bash
  pip install gdown
  gdown --folder https://drive.google.com/drive/folders/1x9bP8J1vf3GdSyjZzaDpvH39YM3tI0qn -O corpus
  ```

**Slide cần làm**
10. Corpus CKTN: nguồn (VOV, Dân tộc & Miền núi), quy mô phần Tày-Nùng (5,078 docs, 68,487 câu, ~2.5M token), cấu trúc JSON, cách chia train/dev/test, **1 record mẫu**
11. Đặc điểm và hạn chế: chỉ có văn phong báo chí, Tày và Nùng bị gộp nhãn, 9 lớp category mất cân bằng (vẽ biểu đồ phân bố), không có giấy phép riêng. Nhấn mạnh **data liên quan Việt Nam** (được cộng điểm)
12. Benchmark tokenizer: bảng fertility, tỉ lệ từ bị tách, token/doc cho Qwen2.5, Llama 3.2, Gemma 3, RemBERT, CKTN-ELECTRA
13. Nhận xét: model nào tách tệ nhất, vocab lớn hơn có giúp không, ví dụ từ bị tách vụn

**Code cần chạy**
- Thống kê corpus (số doc, độ dài, phân bố category)
- Fertility = tổng số token / tổng số từ (tách theo khoảng trắng), tính trên **toàn bộ** tập dev Tày-Nùng, không lấy trung bình theo câu
- Tỉ lệ từ bị tách (% từ bị cắt thành ≥ 2 token) và token/document
- **Chuẩn hóa NFC** (`unicodedata.normalize("NFC", text)`) trước khi tokenize
- Ghi rõ trên slide: "từ" của Tày-Nùng là âm tiết. Không khẳng định con số premium so với tiếng Anh, vì không có văn bản song song
- Nếu Llama chưa được duyệt: dùng `unsloth/Llama-3.2-1B` (cùng tokenizer) và ghi rõ nguồn

**Đọc**
- ⭐⭐⭐ *CKTN*, phần corpus, tokenization, limitations (Drive) + README GitHub `nhatkhangcs/cktn-electra`
- ⭐⭐⭐ *Equity with Efficiency* (Drive), để học cách thiết kế benchmark tokenizer
- ⭐⭐ Rust et al. 2021: *How Good is Your Tokenizer?* (cần tải), nguồn định nghĩa fertility

**Gửi cho Đạt và Thịnh:** số liệu benchmark + output tokenize câu ví dụ (**CN 20h**)
**Phương án dự phòng nếu trễ:** dùng bảng fertility trong paper CKTN (RemBERT / XLM-R / mBERT)

---

### Thịnh: Phương pháp & tổng hợp (slide 14–18)

**Slide cần làm**
14. Pipeline đề xuất: học tiếp BPE merge của Qwen trên data Tày-Nùng (theo In-Place) → chọn top-k token → thêm vào embedding + LM head → init mean-of-subwords → CPT 2 giai đoạn (chỉ embedding, rồi LoRA + embedding/LM head). Kiểm tra Qwen có dùng tied embeddings không
15. Thiết kế thí nghiệm: cấu hình **A** (Qwen gốc), **B** (CPT không thêm vocab, **baseline đối chứng**, cũng là điểm k = 0), **C** (sweep k ∈ {1k, 2k, 4k, 8k} × 2 cách init). Nếu thiếu GPU: sweep k chỉ với init mean, so init chỉ ở k = 4k (5 lần chạy thay vì 9). Câu ví dụ xuyên suốt: trước và sau
16. Độ đo: fertility, tốc độ sinh, **BPC** (giải thích vì sao không dùng perplexity theo token), macro-F1 classification; CKTN-ELECTRA làm tham chiếu
17. Kế hoạch phân tích: định lượng (đường cong theo k, ablation init, B vs C) và định tính (từ nào được gộp tốt hay sai, lỗi phân loại)
18. Hướng phát triển: init từ tiếng Việt qua từ điển Tày–Việt, dữ liệu song ngữ, tách riêng Tày và Nùng, model lớn hơn

**Đọc**
- ⭐⭐⭐ Yamaguchi, Tejaswi, In-Place Expansion (Drive)
- ⭐⭐ Joshi et al.: bảng so sánh các cách init (Drive)
- ⭐⭐ Mielke et al. 2019 (BPC), LoRA (cần tải)
- Code tham khảo: `github.com/gucci-j/lowres-cve`

**Việc tổng hợp**
- Tạo file slide chung + template, tạo thư mục `docs/seminar/content/` trong repo, chốt câu ví dụ xuyên suốt (T6)
- Góp ý từng phần (sáng T3)
- Ghép slide, viết câu chuyển ý, cắt bớt chữ (chiều T3)
- Kiểm tra 4 file markdown đủ mục, nội dung khớp với slide
- Backup cho bất kỳ phần nào bị trễ

---

## 5. Chuẩn bị Q&A (ai cũng phải trả lời được)

| Câu hỏi có thể gặp | Ý chính để trả lời |
|---|---|
| Encoder và decoder khác gì? Vì sao chọn decoder? | Encoder đọc hai chiều để hiểu, decoder đọc một chiều để sinh. Premium ảnh hưởng nặng nhất ở decoder: tính tiền theo token, sinh từng token, context window |
| Thêm token thì model có tự hiểu không? | Không. Cần init embedding + CPT. CKTN cho thấy chỉ thêm vocab là chưa đủ |
| Fertility đo gì? Có hạn chế gì? | Số token trung bình mỗi từ (âm tiết). Chỉ đo độ nén, không đo chất lượng, và không so được giữa ngôn ngữ nếu không có văn bản song song |
| Continued pretraining khác fine-tuning thế nào? | CPT: văn bản thô, không nhãn, đoán token kế tiếp, để học ngôn ngữ. Fine-tuning: dữ liệu có nhãn, để học một tác vụ. Đồ án dùng CPT để dạy token mới, fine-tuning phân loại để đánh giá |
| BPE và SentencePiece khác gì? | BPE là thuật toán (gộp cặp phổ biến nhất). SentencePiece là thư viện, bên trong chạy BPE hoặc Unigram, coi khoảng trắng là ký tự `▁` |
| Vì sao không dùng perplexity? | Số token đổi theo vocab nên perplexity theo token không so được. BPC chuẩn hóa theo ký tự |
| Baseline là gì? | Cấu hình B: CPT trên cùng data nhưng **không** thêm vocab, để tách tác động của vocab |
| Khác gì Yamaguchi / CKTN? | Decoder nhỏ (0.5–1B) thay vì 7–9B hoặc encoder; ngôn ngữ chưa ai làm; có đối chứng B; đánh giá riêng Tày-Nùng |
| Data có vấn đề gì? | Chỉ văn phong báo chí, Tày và Nùng gộp chung, ~2.5M token, nhãn mất cân bằng |

Mỗi người soạn thêm **3 câu hỏi khó** cho phần mình trước buổi tập dượt.

---

## 6. Paper cần tải bổ sung lên Drive

| Paper | arXiv | Folder | Người đọc |
|---|---|---|---|
| Petrov et al. 2023: Tokenizers Introduce Unfairness | 2305.15425 | `token-premium-reduction` | Đạt |
| Ahia et al. 2023: Do All Languages Cost the Same? | 2305.13707 | `token-premium-reduction` | Đạt |
| Rust et al. 2021: How Good is Your Tokenizer? | 2012.15613 | `token-premium-reduction` | Quân |
| Mielke et al. 2019: What Kind of Language Is Hard to Language-Model? | 1906.04726 | `token-premium-reduction` | Thịnh |
| Dobler & de Melo 2023: FOCUS | 2305.14481 | `vocabulary-expansion` | Nhi |
| Minixhofer et al. 2022: WECHSEL | 2112.06598 | `vocabulary-expansion` | Nhi |
| Hu et al. 2021: LoRA | 2106.09685 | `papers` | Thịnh |

Link tải: `https://arxiv.org/pdf/<số arXiv>`. Ai đọc paper nào thì tự tải paper đó, kiểm tra lại tiêu đề sau khi tải.

---

## 7. Quy ước làm slide

- Làm chung **một file slide** (Google Slides / Canva) theo template Thịnh tạo. Mỗi người chỉ sửa phần slide của mình
- **Một câu ví dụ Tày-Nùng xuyên suốt** từ slide của Đạt đến slide của Thịnh
- Ưu tiên hình, bảng, sơ đồ; mỗi slide tối đa khoảng 30 chữ, phần giải thích để trong speaker notes
- Hình hoặc bảng lấy từ paper phải **ghi nguồn** ngay trên slide
- Mục *Tài liệu tham khảo* trong file markdown của mỗi người là nguồn để Nhi gom thành slide tài liệu tham khảo, nên phải ghi đủ tác giả, năm, tên paper, link