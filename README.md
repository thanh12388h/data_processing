# Đồ án Tiền xử lý dữ liệu – Data Mining and Applications

| Thông tin | Chi tiết |
|---|---|
| **Sinh viên** | Lỗ Chí Thành – `24127541` |
| **Repository** | https://github.com/thanh12388h/data_processing |
| **Jupyter Book** | https://thanh12388h.github.io/data_processing/ |
| **Đề bài / Lab Book** | [Course Lab Book – Tiền xử lý dữ liệu](https://hcmus-cs-ta.github.io/lab-book/data-mining/projects/preprocessing/) |

## Nội dung đồ án
- **Phần (a) – Chuỗi thời gian (`book/03_temporal_preprocessing.ipynb`):** EDA (ACF/PACF, rolling stats), nội suy 5% MCAR + Ljung-Box, kiểm định tính dừng (ADF, KPSS, PP) & biến đổi, phân rã STL, trích xuất đặc trưng chu kỳ/ngày lễ/cửa sổ trượt, phát hiện dị thường, dự báo Random Forest (ablation) và Granger causality.
- **Phần (b) – Văn bản (`book/06_text_preprocessing.ipynb`):** Text EDA (Mann-Whitney U, TTR, định luật Zipf), pipeline chuẩn hóa 8 bước, so sánh 4 chiến lược tokenization (OOV rate), loại bỏ stop words (MI & Naive Bayes), stemming vs lemmatization (collision rate & 5-fold CV), vector hóa (BoW, TF-IDF, Word2Vec, t-SNE, silhouette) và Sentence Transformer (`all-MiniLM-L6-v2`).
- **Báo cáo tổng hợp (`book/report.md`):** Đọc trực tiếp kết quả từ `data/processed/*.json`, phân tích so sánh và thảo luận.

## Dữ liệu & Tài nguyên ngoài
| Phần | Tập dữ liệu | Nguồn | Mô tả |
|---|---|---|---|
| **(a)** | Daily Climate Time Series – Delhi | [Kaggle](https://www.kaggle.com/datasets/yug201/daily-climate-time-series-data-delhi-india) | Dữ liệu ngày (01/2013 – 04/2017): `meantemp` (mục tiêu), `humidity`, `wind_speed`, `meanpressure`. |
| **(b)** | IMDB 50K Movie Reviews | [Hugging Face](https://huggingface.co/datasets/stanfordnlp/imdb) | Phân loại cảm xúc 2 nhãn (`neg`/`pos`); lấy mẫu phân tầng 20.000 review, chia train/test 80/20. |

* **Lưu ý dữ liệu:** Không push dữ liệu thô (`data/raw/`) lên GitHub. Hai notebook tự động tải dữ liệu qua `kagglehub` và `datasets` khi chạy lần đầu.
* **Thư viện chính:** `numpy`, `pandas`, `scipy`, `statsmodels`, `arch`, `scikit-learn`, `holidays`, `networkx`, `nltk`, `tokenizers`, `gensim`, `wordcloud`, `sentence-transformers`, `jupyter-book`.

## Cài đặt môi trường & Build Book
```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 1. Chạy lần lượt 2 notebook để sinh output và data/processed/*.json
jupyter nbconvert --to notebook --execute --inplace book/03_temporal_preprocessing.ipynb
jupyter nbconvert --to notebook --execute --inplace book/06_text_preprocessing.ipynb

# 2. Build Jupyter Book (report.md tự đọc JSON đã sinh)
jupyter-book build book
# Mở kết quả tại: book/_build/html/index.html