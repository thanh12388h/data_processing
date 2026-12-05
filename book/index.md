# Đồ án Tiền xử lý dữ liệu

**Sinh viên:** Lỗ Chí Thành – **MSSV:** 24127541 · Môn: Data Mining and Applications

Quy trình tiền xử lý hoàn chỉnh trên hai dạng dữ liệu, mỗi chương gồm *lý thuyết → cài đặt → phân tích kết quả*:

| Phần | Dạng dữ liệu | Tập dữ liệu | Chương |
|---|---|---|---|
| (a) | Chuỗi thời gian | [Delhi Daily Climate](https://www.kaggle.com/datasets/yug201/daily-climate-time-series-data-delhi-india) (Kaggle, ~1.600 ngày) | [Chương 3](03_temporal_preprocessing.ipynb) |
| (b) | Văn bản | [IMDB 50K Reviews](https://huggingface.co/datasets/stanfordnlp/imdb) (Hugging Face, mẫu 20.000) | [Chương 6](06_text_preprocessing.ipynb) |
| – | Tổng hợp | So sánh, thảo luận, hạn chế | [Báo cáo](report.md) |

**Luồng chung:** EDA có kiểm định thống kê → xử lý có kiểm soát (giấu dữ liệu nhân tạo / ablation) → đánh giá định lượng bằng số liệu (RMSE, p-value, F1, silhouette…) → thảo luận.

Mọi kết quả số nằm trong biến Python `R`, được ghi ra `data/processed/*.json` và đọc lại ở chương Báo cáo; seed cố định `42`.
