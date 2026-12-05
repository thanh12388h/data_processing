```markdown
---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# Báo cáo: Phân tích so sánh và Thảo luận

Các bảng và chỉ số dưới đây được **đọc trực tiếp từ `data/processed/*.json`**, bảo đảm đồng bộ hoàn toàn với kết quả chạy mới nhất của Chương 3 và Chương 6.

```{code-cell} ipython3
:tags: [remove-input]
import json
from pathlib import Path
import pandas as pd
from IPython.display import display, Markdown

P = Path("../data/processed")
def load_json(name):
    f = P / name
    return json.loads(f.read_text(encoding="utf-8")) if f.exists() else {}

def show_table(rows, idx=None, fmt=4):
    if not rows:
        display(Markdown("_Không có dữ liệu bảng._"))
        return
    df = pd.DataFrame(rows)
    if idx and idx in df.columns:
        df = df.set_index(idx)
    display(df.round(fmt))

ts, tx = load_json("ts_results.json"), load_json("text_results.json")
if not ts or not tx:
    display(Markdown("> **Cảnh báo:** Chưa tìm thấy đầy đủ `ts_results.json` hoặc `text_results.json`. Hãy chạy hai notebook trước khi build book."))

```

---

## 1. Phần (a) – Dữ liệu chuỗi thời gian (Delhi Daily Climate, `meantemp`)

### 1.1 EDA & Khảo sát tính dừng sơ bộ (A1)

```{code-cell} ipython3
:tags: [remove-input]
if ts:
    d, r = ts["data"], ts["rolling"]
    display(Markdown(
        f"- **Quy mô:** `{d['n']}` ngày ({d['start']} → {d['end']}), tổng ô thiếu gốc toàn bảng: `{d['missing']}`.\n"
        f"- **Cấu trúc tương quan:** `NLAGS = {ts['acf_nlags']}`, tự tương quan mùa vụ năm `ACF(365) = {ts['acf_lag365']:.3f}`.\n"
        f"- **Thống kê trượt:** Trung bình nửa đầu/nửa sau = `{r['mean_h1']:.2f}` / `{r['mean_h2']:.2f} °C`; "
        f"biên độ dao động MA-90 = `{r['roll90_mean_range']:.2f} °C`; STD-90 biến thiên từ `{r['roll90_std_min']:.2f}` đến `{r['roll90_std_max']:.2f}`."
    ))

```

**Phân tích.** Giá trị $\text{ACF}(365)$ cao cùng sự dao động biên độ lớn của đường trung bình trượt 90 ngày cho thấy chu kỳ mùa vụ năm chi phối rõ rệt diễn biến nhiệt độ. Vì kỳ vọng và phương sai trượt không ổn định theo thời gian, chuỗi gốc có dấu hiệu vi phạm tính dừng yếu ngay từ bước khảo sát trực quan.

### 1.2 Nội suy khoảng trống 5% MCAR (A2)

```{code-cell} ipython3
:tags: [remove-input]
if ts:
    show_table(ts["interp"], "method")
    df_i = pd.DataFrame(ts["interp"]).set_index("method")
    lb_bad = [m for m in df_i.index if df_i.loc[m, "LjungBox_p"] < 0.05]
    display(Markdown(
        f"- **Tốt nhất (RMSE):** `{ts['interp_best']}` (`{df_i.RMSE.min():.4f}`) | "
        f"**Kém nhất:** `{df_i.RMSE.idxmax()}` (`{df_i.RMSE.max():.4f}`, cao gấp `{df_i.RMSE.max()/df_i.RMSE.min():.2f}×`).\n"
        f"- **Kiểm định Ljung-Box ($p < 0.05$, sai số còn tự tương quan):** `{lb_bad or 'Không có'}`."
    ))

```

**Phân tích.** Nhiệt độ ngày biến thiên trơn nên các phương pháp khai thác cả hai đầu khoảng trống (`linear`, `cubic_spline`) chính xác hơn `forward_fill` (vốn giữ nguyên giá trị cuối làm sai số tăng theo chiều dài đoạn khuyết). Đa thức bậc cao (`poly3`) dễ dao động mạnh ở khoảng trống dài (hiện tượng Runge). Kiểm định Ljung-Box trên sai số bổ sung tiêu chí đánh giá cấu trúc: nếu $p < 0.05$, phần dư điền khuyết vẫn còn tương quan chuỗi chưa được khai thác hết.

### 1.3 Kiểm định tính dừng và Phân rã chuỗi (A3 – A4)

```{code-cell} ipython3
:tags: [remove-input]
if ts:
    show_table(ts["stationarity"], "transform")
    display(Markdown(f"- **Biến đổi đầu tiên đạt đồng thuận dừng (ADF & PP $p<0.05$, KPSS $p>0.05$):** `{ts['stationary_choice']}` (Box-Cox $\\lambda = {ts['boxcox_lambda']:.3f}$)."))
    show_table(ts["decomp"], "method")
    df_d = pd.DataFrame(ts["decomp"]).set_index("method")
    best_rvr = df_d.loc[ts["decomp_best"], "resid_var_ratio"]
    display(Markdown(f"- **Phân rã tối ưu:** `{ts['decomp_best']}` với $\\text{{RVR}} = {best_rvr:.4f}$ (giải thích `{(1-best_rvr)*100:.1f}%` phương sai chuỗi)."))

```

**Phân tích.** ADF và PP kiểm định giả thuyết $H_0$ là *có nghiệm đơn vị* (không dừng), trong khi KPSS kiểm định $H_0$ là *dừng quanh hằng số*; kết luận dừng đáng tin cậy nhất khi cả ba đồng thuận (trường hợp mâu thuẫn thường liên quan đến *trend-stationary* hoặc thành phần mùa vụ). `log` và `Box-Cox` ổn định phương sai nhưng không khử mùa vụ; `diff` loại bỏ xu hướng/mùa vụ nhưng làm tăng phương sai nhiễu ngắn hạn. Với phân rã chuỗi, `STL_365` (LOESS, robust) hiệu quả hơn phân rã cổ điển và `STL_7` vì mùa vụ năm ($P=365$) có ý nghĩa vật lý với nhiệt độ, còn chu kỳ 7 ngày không phản ánh cơ chế khí hậu.

### 1.4 Đặc trưng thời gian, Phát hiện dị thường & Dự báo Random Forest (A5 – A7)

```{code-cell} ipython3
:tags: [remove-input]
if ts:
    ft = ts["features"]
    display(Markdown(
        f"- **Đặc trưng A5:** `{ft['n_time']}` đặc trưng thời gian (sin/cos chu kỳ $T \\in \\{{7, 12, 365.25\\}}$, `{ft['n_holidays']}` ngày lễ Ấn Độ, cuối tuần) "
        f"và `{ft['n_roll']}` đặc trưng cửa sổ trượt (7/14/30 ngày tính trên `shift(1)`).\n"
        f"- **Dị thường A6:** Số điểm phát hiện = `{ts['anomaly']['counts']}`."
    ))
    display(pd.DataFrame(ts["anomaly"]["jaccard"]).round(3))
    show_table(ts["forecast"], "model")
    display(Markdown(f"- **Bậc tự hồi quy từ PACF:** `p = {ts['pacf_p']}` | **Top-5 đặc trưng RF:** `{list(ts['top_features'].keys())[:5]}`."))

```

**Phân tích.**

* **Phát hiện dị thường:** Độ chồng chéo (Jaccard) giữa ba phương pháp ở mức thấp đến trung bình do mỗi cách tiếp cận đo một khía cạnh khác nhau: Z-score xét độ lệch biên độ trên chuỗi đã khử mùa vụ, Isolation Forest xét hình dạng cửa sổ trượt 7 ngày, còn STL-MAD tập trung vào phần dư. Các điểm được $\ge 2$ phương pháp cùng gắn cờ đáng tin cậy hơn và thường tương ứng với các đợt chuyển mùa, biến động thời tiết mạnh hoặc nhiễu đo.
* **Dự báo $t+1$ bằng Random Forest:** Với bài toán dự báo 1 bước trên chuỗi tự tương quan cao, baseline `naive (y[t-1])` đã là mốc đối chiếu mạnh. So sánh qua các nhóm đặc trưng (ablation) trên tập chia theo thời gian cho thấy giá trị thực sự của từng nhóm đặc trưng; đồng thời việc dùng `shift(1)` và fit STL chỉ trên tập train giúp loại bỏ rò rỉ dữ liệu từ tương lai.

---

## 2. Phần (b) – Dữ liệu văn bản (IMDB Movie Reviews)

### 2.1 Text EDA & Pipeline chuẩn hóa 8 bước (B1 – B2)

```{code-cell} ipython3
:tags: [remove-input]
if tx:
    show_table(tx["eda_mannwhitney"], "feature")
    z, ttr = tx["eda_zipf"], tx["eda_ttr"]
    display(Markdown(
        f"- **Zipf & TTR:** Độ dốc Zipf = `{z['slope']:.3f}` ($R^2 = {z['r2']:.3f}$, vocab thô `{z['vocab_raw']:,}`); "
        f"TTR tại `{ttr['equal_size_tokens']:,}` token = `{ttr['ttr_equal']}`."
    ))
    show_table(tx["pipeline"], "step", 2)

```

**Phân tích.** Với cỡ mẫu lớn, kiểm định Mann-Whitney U dễ trả về $p$-value nhỏ ngay cả khi khác biệt thực tế rất nhỏ, nên cần kết hợp *rank-biserial effect size* để đánh giá độ lớn khác biệt về độ dài giữa hai lớp. Độ dốc Zipf gần $-1$ cùng TTR tương đương giữa hai lớp cho thấy phân phối từ vựng có đuôi dài nhiều từ hiếm và độ phong phú từ không khác biệt lớn theo cảm xúc — lý do cần lọc `min_df=5`. Trong pipeline chuẩn hóa, thẻ HTML và ký tự đặc biệt/số tạo ra mức thu gọn từ vựng rõ rệt trên IMDB (nhờ gộp các biến thể dính dấu câu), trong khi giữ dấu nháy đơn trong từ (`don't`, `isn't`) bảo toàn ý nghĩa phủ định.

### 2.2 Tokenization, Stop words & Stemming/Lemmatization (B3 – B5)

```{code-cell} ipython3
:tags: [remove-input]
if tx:
    show_table(tx["tokenization"], "strategy")
    show_table(tx["stopwords"], "variant", 5)
    show_table(tx["stem"], "method", 5)

```

**Phân tích.**

* **Tokenization:** `word-level` có từ vựng lớn và chịu OOV trên tập test; `sentence-level` có OOV rất cao (phù hợp tách câu hơn là làm token đầu vào); `character-level` gần như không có OOV nhưng tạo chuỗi rất dài; **BPE (vocab 8.000)** cân bằng tốt giữa kích thước từ vựng, OOV và độ dài chuỗi.
* **Stop words:** Loại bỏ toàn bộ stop words làm tăng `mean_MI` chủ yếu do giảm mẫu số từ vựng (bỏ các từ có MI thấp), nhưng danh sách chuẩn chứa các từ phủ định (`not`, `no`, `n't`) mang thông tin cảm xúc quan trọng; do đó `no_stopwords_keep_negation` thường là lựa chọn cân bằng hơn cho phân loại cảm xúc.
* **Stemming vs. Lemmatization:** Stemmer (Porter, Snowball) có *collision rate* cao hơn WordNet Lemmatizer do cắt hậu tố mạnh, dễ sinh *over-stemming* (gộp nhầm các từ khác gốc nghĩa). Khi so sánh F1-macro 5-fold CV, cần đối chiếu chênh lệch trung bình với độ lệch chuẩn qua các fold trước khi kết luận.

### 2.3 Vector hóa & Phân tích không gian đặc trưng (B6)

```{code-cell} ipython3
:tags: [remove-input]
if tx:
    show_table(tx["vector"], "rep")

```

**Phân tích.** Tăng bậc n-gram của TF-IDF lên $n \le 3$ làm số chiều tăng mạnh và độ thưa rất cao, đổi lại nắm bắt được các cụm từ ngắn mang sắc thái cảm xúc/phủ định; ngược lại Word2Vec trung bình tạo vector dày đặc 100 chiều nhưng làm suy giảm sắc thái trật tự từ. Trên các biểu diễn từ vựng truyền thống, khoảng cách cosine cùng lớp so với khác lớp và `silhouette_score` đều nhỏ vì cấu trúc cụm tự nhiên chịu chi phối mạnh bởi *chủ đề phim* hơn là *cảm xúc*, trong khi `LogisticRegression` vẫn đạt F1 cao nhờ siêu phẳng phân tách tuyến tính theo các từ khóa cảm xúc.

---

## 3. Hạn chế

* **Dữ liệu chuỗi thời gian:** Chuỗi Delhi kéo dài khoảng 4,3 năm nên chu kỳ 365 ngày chỉ lặp lại khoảng 4 lần, khiến ước lượng thành phần mùa vụ cuối chuỗi kém ổn định; đồng thời khoảng trống mô phỏng theo MCAR chưa đại diện cho các trường hợp thiếu dữ liệu phụ thuộc trạng thái (MNAR) trong thực tế.
* **Thiếu nhãn dị thường:** Các điểm dị thường ở mục A6 chưa có nhãn sự kiện thực tế nên chỉ đánh giá qua mức độ đồng thuận giữa các phương pháp và đối chiếu mùa vụ.
* **Dữ liệu văn bản & thiết lập mô hình:** Thí nghiệm lấy mẫu 20.000/50.000 review, Word2Vec huấn luyện nội bộ trên tập cỡ vừa, và các chênh lệch F1 nhỏ chưa kèm kiểm định ý nghĩa thống kê cặp (như McNemar).
* **Cố định siêu tham số mô hình:** Không tinh chỉnh sâu siêu tham số bộ phân loại/hồi quy để chênh lệch kết quả phản ánh trực tiếp tác động của các bước tiền xử lý.

```

```