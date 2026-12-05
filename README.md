# Đồ án Tiền xử lý dữ liệu – Chuỗi thời gian & Văn bản

- **Sinh viên:** Lỗ Chí Thành
- **MSSV:** 24127541
- **Môn:** Data Mining and Applications
- **Book (GitHub Pages):** https://thanh12388h.github.io/data_processing/

## Nội dung

| Phần | Dạng dữ liệu | Notebook |
|---|---|---|
| (a) | Chuỗi thời gian | `book/03_temporal_preprocessing.ipynb` |
| (b) | Văn bản | `book/06_text_preprocessing.ipynb` |
| – | Báo cáo so sánh, thảo luận | `book/report.md` |

## Mô tả dữ liệu

**Phần (a) – Thời tiết Delhi theo ngày (2013–2024).**
File `kaggel_weather_2013_to_2024.csv` (3.557 dòng, 29 cột), lấy từ Kaggle. Sau khi chuẩn hoá về lịch ngày liên tục: 4.249 ngày, từ 2013-04-14 đến 2024-11-30, khoảng 16% ngày bị thiếu. Chuỗi mục tiêu: nhiệt độ cao nhất ngày (`tempmax`, °C). Các biến phụ: độ ẩm, tốc độ gió, áp suất mực nước biển.
Mã tải dữ liệu nằm trong hàm `load()` của notebook Chương 3. Nếu thư mục `data/raw/` chưa có file CSV, hàm sẽ tải bằng `kagglehub`.

**Phần (b) – IMDB Dataset of 50K Movie Reviews.**
50.000 review, 2 nhãn (positive/negative): https://huggingface.co/datasets/stanfordnlp/imdb
Notebook lấy mẫu phân tầng 20.000 review, chia train/test 80/20. Nếu không có file CSV cục bộ, notebook tự tải bản gốc Stanford (`aclImdb_v1.tar.gz`, khoảng 80 MB).

Dữ liệu thô không được đưa vào repository.

## Cài đặt môi trường

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

## Chạy và build book

```bash
# 1. Chạy hai notebook (Restart & Run All) để tạo data/processed/*.json
jupyter nbconvert --to notebook --execute --inplace book/03_temporal_preprocessing.ipynb
jupyter nbconvert --to notebook --execute --inplace book/06_text_preprocessing.ipynb

# 2. Build book
jupyter-book build book/

# 3. Xuất bản lên GitHub Pages
ghp-import -n -p -f book/_build/html
```

## Cấu trúc repository

```
├── README.md
├── requirements.txt
├── book/
│   ├── _config.yml
│   ├── _toc.yml
│   ├── index.md
│   ├── 03_temporal_preprocessing.ipynb
│   ├── 06_text_preprocessing.ipynb
│   └── report.md
└── data/
    ├── raw/          # dữ liệu gốc (không push lên repo)
    └── processed/    # kết quả số dạng JSON
```

## Tài nguyên ngoài

- IMDB 50K: https://huggingface.co/datasets/stanfordnlp/imdb
- Bản gốc Stanford: https://ai.stanford.edu/~amaas/data/sentiment/