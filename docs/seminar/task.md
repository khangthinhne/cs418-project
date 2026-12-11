# Phân công Seminar: Vocabulary Expansion cho LLM trên tiếng Tày-Nùng

**Seminar:** sáng thứ 4, 16/12 · **Thời lượng:** 30–40 phút · **Tối đa:** 20 slide
**Tập dượt:** tối thứ 3, 15/12
**Tài liệu chung:** `overview.vi.md` · Paper: [Drive/papers](https://drive.google.com/drive/folders/13sZqVhdbJ2kLE98gH8crwy1C_Zs552F_)

> A: Đạt
> B: Nhi
> C: Quân

---

## 1. Tổng quan phân công

| Thứ tự nói | Người | Phần | Số slide | Thời lượng |
|---|---|---|---|---|
| 1 | **A** | Tiêu đề · Giới thiệu & động lực · Mô tả bài toán · Demo live | 6 | ~8 phút |
| 2 | **B** | Các hướng tiếp cận liên quan · Tài liệu tham khảo | 4 | ~7 phút |
| 3 | **C** | Dữ liệu CKTN · Benchmark tokenizer sơ bộ | 4 | ~8 phút |
| 4 | **Thịnh** | Phương pháp · Baseline · Độ đo · Kế hoạch phân tích · Hướng phát triển | 5 | ~9 phút |
| | | **Tổng** | **19** | **~32 phút + Q&A** |

Nếu 30–40 phút chưa tính Q&A, mỗi người nói dài thêm 1–2 phút bằng ví dụ, **không** thêm slide.

---

## 2. Việc cần làm ngay (trước buổi phổ biến thứ 6, 11/12)

- [ ] **Tất cả:** đọc file overview (PDF) mục 1–7. Mục 6 có tóm tắt từng paper và mức ưu tiên ⭐
- [ ] **C:** tạo tài khoản Hugging Face, accept license cho `meta-llama/Llama-3.2-1B` và `google/gemma-3-1b-pt` (Llama có thể mất vài giờ mới được duyệt)
- [ ] **C:** tải corpus:
  ```bash
  pip install gdown
  gdown --folder https://drive.google.com/drive/folders/1x9bP8J1vf3GdSyjZzaDpvH39YM3tI0qn -O corpus
  ```
- [ ] **Thịnh:** tải 7 paper bổ sung (mục 6) lên Drive

---

## 3. Chi tiết từng người

### A: Động lực & bài toán (slide 1–6)

**Nội dung slide**
1. Tiêu đề, tên nhóm, thành viên
2. Bối cảnh: LLM tính tiền, tốc độ và context theo token. Ngôn ngữ ít tài nguyên bị tách nhiều token hơn (tokenization premium)
3. Hậu quả: tốn chi phí, chậm hơn, ít context hơn, và **model kém chính xác hơn** (dẫn Token Tax)
4. Phát biểu bài toán + phạm vi (làm gì / không làm gì)
5. Input → Output + **ví dụ xuyên suốt**: một câu Tày-Nùng trước và sau khi mở rộng vocab
6. Sơ đồ minh họa bài toán

**Demo live (~2 phút, không tính slide):** trên Colab, tokenize câu ví dụ bằng Qwen và cho cả lớp thấy số token.

**Đọc**
- ⭐⭐⭐ Petrov et al. 2023: *Language Model Tokenizers Introduce Unfairness Between Languages* (tải bổ sung)
- ⭐⭐ Ahia et al. 2023: *Do All Languages Cost the Same?* (tải bổ sung)
- ⭐⭐ 2509.05486: *The Token Tax* (Drive)
- ⭐⭐ 2608.09046: *Measuring the Tokenization Premium (TEA)* (Drive)
- ⭐ 2510.12389: *Tokenization Disparities as Infrastructure Bias* (Drive, chỉ cần 1 câu)
- Hugging Face LLM Course, Chapter 6 (phần BPE, Unigram)

**Nhận từ C:** output tokenize thật của câu ví dụ (chậm nhất T7 20h)

---

### B: Related work (slide 7–9 + slide tài liệu tham khảo)

**Nội dung slide**
7. Hướng 1: **Vocabulary expansion** (CKTN, Yamaguchi, Churchill & Skiena, In-Place Expansion). Pipeline chung: chọn token → thêm vào embedding/LM head → init → CPT
8. Hướng 2: **Khởi tạo embedding** (mean-of-subwords, FOCUS, WECHSEL; kết quả từ Mundra và Joshi) và **hướng thay thế** (thay toàn bộ tokenizer: MATT, Trans-Tokenization; dùng từ điển song ngữ)
9. **Bảng so sánh** các hướng (ý tưởng / ưu / nhược / dùng cho decoder? / cần dữ liệu gì), rồi chốt **gap** của nhóm
- Slide cuối: tài liệu tham khảo của cả nhóm

**Đọc**
- ⭐⭐⭐ 2406.11477: *Yamaguchi et al., Expand the Vocabulary of LLMs with 0.01GB* (Drive)
- ⭐⭐⭐ 2406.14670: *Tejaswi et al., Design Choices for Language-Specific LLMs* (Drive)
- ⭐⭐⭐ 2407.05841: *Mundra et al., Vocabulary Expansion & Initialization* (Drive)
- ⭐⭐⭐ 2607.15232: *In-Place Tokenizer Expansion* (Drive)
- ⭐⭐⭐ 2601.13328: *Churchill & Skiena, Reducing Tokenization Premiums* (Drive)
- ⭐⭐ 2607.08362: *CKTN*, phần Method (Drive)
- ⭐⭐ FOCUS, WECHSEL: ý chính (tải bổ sung)
- ⭐⭐ 2506.01535: *Dictionaries to the Rescue*; 2408.04303: *Trans-Tokenization* (Drive)
- ⭐ 2510.21954: *MATT*; 2603.22629: *LGSE* (Drive, mỗi paper 1 dòng trong bảng)

**Gửi cho Thịnh:** bảng so sánh + điểm khác biệt giữa nhóm và Yamaguchi/CKTN (chậm nhất T7 20h)

---

### C: Dữ liệu & benchmark (slide 10–13)

**Nội dung slide**
10. Corpus CKTN: nguồn (VOV, Dân tộc & Miền núi), quy mô phần Tày-Nùng (5,078 docs, 68,487 câu, ~2.5M token), cấu trúc JSON, cách chia train/dev/test, **1 record mẫu**
11. Đặc điểm và hạn chế: chỉ có văn phong báo chí, Tày và Nùng bị gộp nhãn, 9 lớp category mất cân bằng (vẽ biểu đồ phân bố), không có giấy phép riêng. Nhấn mạnh **data liên quan Việt Nam** (được cộng điểm)
12. Benchmark tokenizer: bảng fertility, continuation-token ratio, token/doc cho Qwen2.5, Llama 3.2, Gemma 3, RemBERT, CKTN-ELECTRA
13. Nhận xét: model nào tách tệ nhất, vocab lớn hơn có giúp không, ví dụ từ bị tách vụn

**Code cần chạy**
- Thống kê corpus (số doc, độ dài, phân bố category)
- Fertility = tổng số token / tổng số từ (tách từ theo khoảng trắng), tính trên **toàn bộ** tập dev Tày-Nùng, không lấy trung bình theo câu
- Thêm tỉ lệ từ bị tách (% từ bị cắt thành ≥ 2 token) và token/document
- **Chuẩn hóa NFC** (`unicodedata.normalize("NFC", text)`) trước khi tokenize, nếu không số liệu có thể lệch
- Ghi rõ trên slide: "từ" của Tày-Nùng là âm tiết. Không khẳng định con số premium so với tiếng Anh, vì không có văn bản song song
- Nếu Llama chưa được duyệt: dùng `unsloth/Llama-3.2-1B` (cùng tokenizer) và ghi rõ nguồn

**Đọc**
- ⭐⭐⭐ 2607.08362: *CKTN*, phần corpus, tokenization, limitations (Drive) + README GitHub `nhatkhangcs/cktn-electra`
- ⭐⭐⭐ 2606.15044: *Equity with Efficiency* (Drive), để học cách thiết kế benchmark tokenizer
- ⭐⭐ Rust et al. 2021: *How Good is Your Tokenizer?* (tải bổ sung), nguồn định nghĩa fertility

**Gửi cho A và Thịnh:** số liệu benchmark + output tokenize câu ví dụ (chậm nhất **T7 20h**)
**Phương án dự phòng nếu trễ:** dùng bảng fertility trong paper CKTN (RemBERT / XLM-R / mBERT)

---

### Thịnh: Phương pháp & tổng hợp (slide 14–18)

**Nội dung slide**
14. Pipeline đề xuất: học tiếp BPE merge của Qwen trên data Tày-Nùng (theo In-Place) → chọn top-k token → thêm vào embedding + LM head → init mean-of-subwords → CPT 2 giai đoạn (chỉ embedding, rồi LoRA + embedding/LM head). Kiểm tra Qwen có dùng tied embeddings không
15. Thiết kế thí nghiệm: cấu hình **A** (Qwen gốc), **B** (CPT không thêm vocab, **baseline đối chứng**, cũng là điểm k = 0), **C** (sweep k ∈ {1k, 2k, 4k, 8k} × 2 cách init). Nếu thiếu GPU: sweep k chỉ với init mean, so init chỉ ở k = 4k (5 lần chạy thay vì 9). Câu ví dụ xuyên suốt: trước và sau
16. Độ đo: fertility, tốc độ sinh, **BPC** (giải thích vì sao không dùng perplexity theo token), macro-F1 classification; CKTN-ELECTRA làm tham chiếu
17. Kế hoạch phân tích: định lượng (đường cong theo k, ablation init, B vs C) và định tính (từ nào được gộp tốt hay sai, lỗi phân loại)
18. Hướng phát triển: init từ tiếng Việt qua từ điển Tày–Việt, dữ liệu song ngữ, tách riêng Tày và Nùng, model lớn hơn

**Đọc**
- ⭐⭐⭐ Yamaguchi (2406.11477), Tejaswi (2406.14670), In-Place Expansion (2607.15232) (Drive)
- ⭐⭐ Joshi et al. (2608.03494): bảng so sánh các cách init (Drive)
- ⭐⭐ Mielke et al. 2019 (BPC), LoRA (tải bổ sung)
- Code tham khảo: `github.com/gucci-j/lowres-cve`

**Việc tổng hợp**
- Chốt template slide và câu ví dụ xuyên suốt (T6)
- Ghép slide, viết câu chuyển ý giữa các phần, cắt bớt chữ (T2)
- Backup cho bất kỳ phần nào bị trễ

---

## 4. Lịch & deadline

| Ngày | Việc | Deadline |
|---|---|---|
| **T5 10/12** | Gửi phân công. C accept license + tải corpus | Đã qua |
| **T6 11/12** | Mọi người đọc overview. **Buổi phổ biến 45 phút** (Thịnh giải thích tổng quan, chốt câu ví dụ). Mọi người đọc paper phần mình. C chạy benchmark | — |
| **T7 12/12** | C gửi số liệu + output tokenize. B gửi bảng so sánh | **20h** |
| **CN 13/12** | Mỗi người làm slide + speaker notes phần mình | **23h** nộp nháp |
| **T2 14/12** | Thịnh ghép slide, góp ý buổi sáng. Mọi người sửa | **22h** chốt slide |
| **T3 15/12** | Ban ngày: tự tập, bấm giờ. **Tối: tập dượt cả nhóm**, hỏi chéo Q&A | Xong trước 23h |
| **T4 16/12** | **Seminar** | Sáng |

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

| Paper | arXiv | Folder |
|---|---|---|
| Petrov et al. 2023: Tokenizers Introduce Unfairness | 2305.15425 | `token-premium-reduction` |
| Ahia et al. 2023: Do All Languages Cost the Same? | 2305.13707 | `token-premium-reduction` |
| Rust et al. 2021: How Good is Your Tokenizer? | 2012.15613 | `token-premium-reduction` |
| Mielke et al. 2019: What Kind of Language Is Hard to Language-Model? | 1906.04726 | `token-premium-reduction` |
| Dobler & de Melo 2023: FOCUS | 2305.14481 | `vocabulary-expansion` |
| Minixhofer et al. 2022: WECHSEL | 2112.06598 | `vocabulary-expansion` |
| Hu et al. 2021: LoRA | 2106.09685 | `papers` |

Link tải: `https://arxiv.org/pdf/<số arXiv>`. Kiểm tra lại tiêu đề sau khi tải.

---

## 7. Quy ước chung

- **Một câu ví dụ Tày-Nùng xuyên suốt** từ slide A đến slide Thịnh
- Ưu tiên hình, bảng, sơ đồ; mỗi slide tối đa khoảng 30 chữ
- Hình hoặc bảng lấy từ paper phải **ghi nguồn** ngay trên slide
- Slide làm chung một file (Google Slides / Canva), dùng template Thịnh chốt