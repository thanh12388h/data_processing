# Đồ án Tiền xử lý dữ liệu

**Mã nguồn:** [github.com/thanh12388h/data_processing](https://github.com/thanh12388h/data_processing)

**Sinh viên:** Lỗ Chí Thành – **MSSV:** 24127541 · Môn: Data Mining

**Mã nguồn:** [github.com/thanh12388h/data_processing](https://github.com/thanh12388h/data_processing)

Quy trình tiền xử lý hoàn chỉnh trên hai dạng dữ liệu, mỗi chương gồm *lý thuyết → cài đặt → phân tích kết quả*:

| Phần | Dạng dữ liệu | Tập dữ liệu | Chương |
|---|---|---|---|
| (a) | Chuỗi thời gian | Thời tiết Delhi theo ngày, 2013–2024 (4.249 ngày; file `kaggel_weather_2013_to_2024.csv`), chuỗi mục tiêu: nhiệt độ cao nhất ngày | [Chương 1](03_temporal_preprocessing.ipynb) |
| (b) | Văn bản | [IMDB 50K Reviews](https://huggingface.co/datasets/stanfordnlp/imdb) (Hugging Face, mẫu phân tầng 20.000) | [Chương 2](06_text_preprocessing.ipynb) |
| – | Tổng hợp | So sánh, thảo luận, hạn chế | [Chương 3 – Báo cáo](report.md) |

**Luồng chung:** EDA có kiểm định thống kê → xử lý có kiểm soát (che dữ liệu nhân tạo, ablation) → đánh giá định lượng (RMSE, p-value, F1, silhouette…) → thảo luận.

Mọi kết quả số nằm trong biến Python `R`, được ghi ra `data/processed/*.json`; seed cố định `42`.