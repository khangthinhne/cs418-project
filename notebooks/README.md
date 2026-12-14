# Notebook seminar

[data_benchmark_colab.ipynb](data_benchmark_colab.ipynb) chạy trên **Google Colab CPU**,
không cần GPU hoặc tải trọng số model.

## Cách chạy

1. Mở https://colab.research.google.com/, chọn **File → Upload notebook**, tải file `.ipynb` này lên.
2. Chạy cell theo thứ tự. Mount Google Drive để lưu corpus và checkpoint.
3. Thêm secret `HF_TOKEN` (quyền Read, tài khoản đã được duyệt Llama/Gemma), hoặc nhập token vào ô ẩn.
4. Giữ mặc định `TEXT_FIELDS=['content']`. Nếu đã có câu ví dụ chung, điền `EXAMPLE_TEXT` ở cell cấu hình.
5. Chạy đến cuối; kiểm tra **5/5 tokenizer thành công**, rồi lấy ZIP hoặc kết quả trong
   `MyDrive/cs418-seminar/results/<run-id>/`.

Notebook tìm đúng `tay_nung_train.json` (4.062 records) và `tay_nung_dev.json` (1.016 records),
giữ nguyên split CPT và benchmark toàn bộ dev. Không tạo classification split từ các file này.
Nếu corpus thay đổi phiên bản, notebook dừng để xác minh thay vì bỏ dữ liệu ngầm.

## Kết quả

| File | Dùng cho |
|---|---|
| `corpus_summary.csv`, `record_preview.json` | Slide 10: quy mô và schema |
| `category_distribution.csv`, `category_distribution.png`, `document_lengths.png` | Slide 11: phân bố và độ dài |
| `benchmark_slide_table.csv`, `benchmark_comparison.png` | Slide 12: bảng và biểu đồ 5 tokenizer |
| `<model>/fragmented_examples.csv`, `example_tokenization.json`, `demo_token_counts.png` | Slide 13 và demo cho Đạt/Thịnh |
| `<model>/document_metrics.csv`, `<model>/word_metrics.csv` | Số liệu gốc để kiểm tra công thức |
| `manifest.json`, `<model>/completed.json`, `environment.txt`, `<model>/tokenizer_hashes.json` | Cấu hình, commit, hash và môi trường tái lập |
| `seminar_results.md`, `run_status.json` | Báo cáo hỗ trợ soạn slide và trạng thái hoàn tất |

**Fertility** là tổng token toàn document chia tổng âm tiết theo khoảng trắng sau NFC.

**Split-word ratio** là tỷ lệ lần xuất hiện âm tiết có ít nhất 2 token khi tokenize **độc lập, không leading space**;
đếm có trọng số tần suất, không phải tỷ lệ trên các từ duy nhất. Nó khác tokenization theo ngữ cảnh và
khác continuation-token ratio trong paper. Notebook báo UNK riêng để tránh hiểu nhầm một UNK là biểu diễn tốt.
Không thêm special tokens, không padding, không truncate, không lấy mẫu dev.

## Kiểm tra

Chạy kiểm tra offline bằng Python, không cần cài thêm thư viện:

```powershell
python -m unittest discover -s tests -v
```

Các kiểm tra dùng chính hàm trích từ notebook: NFC, schema, dữ liệu rỗng/trùng, mẫu số gộp theo tổng,
trọng số tần suất, UNK và tính nhất quán giữa các batch size. Chưa thay thế kiểm tra tích hợp trên Colab
với corpus thật và quyền HF cá nhân. Notebook không kèm số liệu benchmark giả.

Có thêm kiểm tra tích hợp tùy chọn với Transformers/SentencePiece: dựng tokenizer RemBERT nhỏ,
tái hiện lỗi `.keys()` từ config có danh sách special token, rồi kiểm tra bản sửa giữ nguyên ID,
output encode và khả năng save/reload. Khi chưa cài hai thư viện này, kiểm tra tích hợp được bỏ qua.

Nguồn cấu trúc corpus: [CKTN README](https://github.com/VILaR-Research-Group/cktn-electra).
Yêu cầu seminar: [task.md](../docs/seminar/task.md).
