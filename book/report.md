# Chương 3 – Báo cáo: Phân tích so sánh và Thảo luận

Chương này tổng hợp kết quả của Chương 1 (chuỗi thời gian) và Chương 2 (văn bản). Các số liệu bên dưới lấy từ output đã chạy trong hai notebook tương ứng (cũng được lưu tại `data/processed/ts_results.json` và `data/processed/text_results.json`).

## 1. Phần (a) – Dữ liệu chuỗi thời gian (Delhi, 2013–2024)

**Dữ liệu thực tế sử dụng:** file `kaggel_weather_2013_to_2024.csv`, tần suất ngày, từ 2013-04-14 đến 2024-11-30 (4.249 ngày sau khi chuẩn hoá về lịch ngày liên tục). Chuỗi mục tiêu là cột `tempmax` (nhiệt độ cao nhất ngày, °C); trong notebook chuỗi này được đặt tên biến là `meantemp` do hàm nạp dữ liệu ánh xạ theo từ khoá `temp`. Khoảng 16% số ngày bị thiếu ở dạng lịch liên tục.

### 1.1 EDA và khảo sát tính dừng sơ bộ (A1)

ACF tại lag 365 bằng 0.76 và ACF suy giảm chậm trong 36 lag đầu, cho thấy mùa vụ năm chi phối diễn biến nhiệt độ. Đường trung bình trượt 90 ngày dao động trong biên độ 20.3 °C, độ lệch chuẩn trượt 90 ngày thay đổi từ 1.45 đến 8.33. Trung bình nửa đầu và nửa sau chuỗi gần như bằng nhau (31.54 và 31.28 °C), nên không có xu hướng dài hạn rõ rệt.

Về trực quan, kỳ vọng trượt không hằng số do mùa vụ. Tuy nhiên ở mục 1.3, cả ba kiểm định đều kết luận chuỗi gốc dừng. Hai kết quả này không mâu thuẫn: mùa vụ năm là thành phần **tất định** và ổn định qua các năm, nên chuỗi không có nghiệm đơn vị. ADF/PP/KPSS kiểm tra nghiệm đơn vị, không kiểm tra mùa vụ. Vì vậy vẫn cần phân rã (mục 1.3) để loại mùa vụ trước khi phát hiện dị thường và xây dựng đặc trưng.

### 1.2 Nội suy khoảng trống 5% MCAR (A2)

| Phương pháp | MAE | RMSE | RMSE std | Ljung-Box p |
|---|---|---|---|---|
| forward_fill | 2.076 | 2.872 | 0.248 | 0.000 |
| **linear** | **1.475** | **2.112** | 0.110 | 0.000 |
| poly2 | 2.139 | 3.096 | 0.267 | 0.000 |
| poly3 | 2.225 | 3.183 | 0.310 | 0.000 |
| cubic_spline | 1.896 | 2.621 | 0.196 | 0.000 |

**Phân tích.** Nội suy tuyến tính tốt nhất (RMSE 2.11 °C), forward fill kém hơn vì giữ nguyên giá trị cuối nên sai số tăng theo độ dài khoảng trống. Đa thức bậc 2 và 3 kém nhất do dao động mạnh ở khoảng trống dài (hiện tượng Runge). Ljung-Box bác bỏ H0 cho cả năm phương pháp: sai số điền khuyết vẫn còn tự tương quan, tức là không phương pháp nội suy đơn thuần nào khai thác hết cấu trúc chuỗi.

**Lưu ý phương pháp luận.** Chuỗi "ground truth" được tạo bằng cách nội suy tuyến tính các ngày thiếu thật trước khi tạo khoảng trống nhân tạo, nên phương pháp `linear` có thể được lợi một phần khi so sánh.

### 1.3 Kiểm định tính dừng và phân rã chuỗi (A3 – A4)

| Kiểm định trên chuỗi gốc | p-value | Kết luận |
|---|---|---|
| ADF (H0: có nghiệm đơn vị) | 0.0001 | Bác bỏ H0 → dừng |
| KPSS (H0: dừng quanh hằng số) | 0.10 (cận trên bảng tra) | Không bác bỏ → dừng |
| PP (H0: có nghiệm đơn vị) | 0.0000 | Bác bỏ H0 → dừng |

Cả 8 biến đổi đã thử (log, Box-Cox với λ = 1.452, diff1, diff2, log+diff1, boxcox+diff1, seasonal_diff365) đều dừng theo cả ba kiểm định. Do chuỗi gốc đã dừng nên không bắt buộc biến đổi. Log và Box-Cox chỉ ổn định phương sai, còn differencing làm tăng phương sai nhiễu ngắn hạn.

| Phân rã | Residual variance ratio |
|---|---|
| Additive (P = 365) | 0.133 |
| Multiplicative (P = 365) | 0.134 |
| STL_365 (robust) | 0.127 |
| STL_7 (robust) | 0.074 |

**Phân tích.** Trong ba phương pháp dùng chu kỳ năm, STL_365 có RVR nhỏ nhất (trend + mùa vụ giải thích khoảng 87% phương sai) và bền vững với ngoại lai nhờ LOESS robust. STL_7 có RVR nhỏ hơn nhưng không phải vì phân rã tốt hơn: với chu kỳ 7 ngày, thành phần "mùa vụ" linh hoạt đến mức hấp thụ cả biến động ngắn hạn, và chu kỳ tuần không có ý nghĩa vật lý với nhiệt độ. Vì vậy RVR chỉ nên so sánh giữa các phân rã cùng chu kỳ. STL_365 được chọn để tạo chuỗi deseasonalized và detrended cho các bước sau.

### 1.4 Đặc trưng thời gian, phát hiện dị thường và dự báo (A5 – A7)

**Đặc trưng thời gian.** 8 đặc trưng thời gian (sin/cos cho thứ, tháng, ngày trong năm; ngày lễ Ấn Độ với 209 ngày; cuối tuần) và 15 đặc trưng cửa sổ trượt (mean, std, min, max, skew với cửa sổ 7/14/30), tất cả tính trên chuỗi dịch 1 bước để tránh rò rỉ.

| Phương pháp dị thường | Số điểm |
|---|---|
| Z-score trên chuỗi deseasonalized (\|z\| > 3) | 92 |
| Isolation Forest trên cửa sổ 7 ngày (contamination 1%) | 43 |
| STL residual, modified Z-score (\|M\| > 3.5) | 316 |

Jaccard: Z-score – Isolation Forest 0.311; Z-score – STL 0.291; Isolation Forest – STL 0.122.

**Phân tích dị thường.** Độ chồng chéo thấp đến trung bình vì ba phương pháp đo ba khía cạnh khác nhau: mức lệch sau khử mùa vụ, hình dạng cửa sổ 7 ngày, và phần dư. STL-MAD phát hiện nhiều điểm nhất vì ngưỡng dựa trên MAD của phần dư nhỏ, nên nhạy với nhiễu ngắn hạn. Các điểm có phần dư lớn nhất tập trung vào tháng 5–6 (ví dụ 2021-05-19, 2017-05-22, 2024-06-18), là giai đoạn tiền gió mùa khi mưa giông có thể làm nhiệt độ cao nhất giảm đột ngột hoặc nắng nóng cực đoan đẩy nhiệt độ lên cao. Điểm được từ hai phương pháp trở lên cùng gắn cờ đáng tin cậy hơn.

| Mô hình dự báo t+1 (test 20% cuối) | MAE | RMSE |
|---|---|---|
| Naive y[t−1] | 1.414 | 1.925 |
| RF lags (p = 14 từ PACF) | 1.463 | 1.949 |
| **RF lags + time** | **1.394** | **1.868** |
| RF lags + time + rolling | 1.390 | 1.869 |
| RF full (+ decomp) | 1.386 | 1.875 |

**Phân tích dự báo.** Chỉ dùng lag, Random Forest còn kém baseline naive, vì giá trị hôm qua đã là dự báo rất mạnh với chuỗi tự tương quan cao. Thêm đặc trưng thời gian giảm RMSE khoảng 3% so với naive, và đây là nhóm đóng góp rõ nhất. Rolling và thành phần phân rã giảm MAE thêm rất ít, còn RMSE gần như không đổi; mức chênh này nhỏ, chưa được kiểm định thống kê nên không nên kết luận mạnh. Đặc trưng quan trọng nhất: `lag1`, `roll7_mean`, `seas_doy`, `roll7_max`, `deseas_lag1`. STL chỉ fit trên tập train và mọi đặc trưng đều dịch 1 bước, nên kết quả không bị rò rỉ dữ liệu tương lai.

## 2. Phần (b) – Dữ liệu văn bản (IMDB Movie Reviews)

**Dữ liệu:** lấy mẫu phân tầng 20.000 trên 50.000 review (cân bằng hai nhãn), chia train/test 80/20 (16.000/4.000).

### 2.1 Text EDA và pipeline chuẩn hoá (B1 – B2)

| Độ dài | Trung vị neg | Trung vị pos | Mann-Whitney p | Rank-biserial r |
|---|---|---|---|---|
| Số từ | 173 | 173 | 0.778 | +0.003 |
| Số ký tự | 968 | 975 | 0.948 | −0.001 |

Không có khác biệt có ý nghĩa về độ dài giữa hai lớp, và effect size gần 0 xác nhận khác biệt thực tế không đáng kể. TTR trên cùng 500.000 token: neg 0.0527, pos 0.0558, nên độ phong phú từ vựng gần như không phân biệt nhãn. Zipf: độ dốc −1.15 (R² = 0.998), dữ liệu tuân theo luật Zipf tốt và có đuôi dài nhiều từ hiếm, nên cần lọc `min_df`.

Pipeline 8 bước giảm từ vựng từ 214.409 xuống 68.039 (−68.3%). Bước loại ký tự đặc biệt và số giảm mạnh nhất (−60.2%) vì gộp các biến thể dính dấu câu (`good.`, `good,`, `good!`). Bước loại HTML giảm 5.9%, chủ yếu do thẻ `<br />`. URL, mention, hashtag gần như không có trong IMDB nên tác động xấp xỉ 0. Độ dài trung bình chỉ giảm từ 232.5 xuống 231.0 từ, tức là pipeline không làm mất nội dung chính. Dấu nháy đơn trong từ (`don't`, `isn't`) được giữ lại để bảo toàn nghĩa phủ định.

### 2.2 Tokenization, stop words và stemming/lemmatization (B3 – B5)

| Tokenization | Kích thước từ vựng | OOV trên test (%) | Độ dài trung bình |
|---|---|---|---|
| Word (NLTK) | 84.187 | 1.12 | 264 |
| Sentence | 190.562 | 96.84 | 12 |
| Character | 128 | ≈ 0 | 1.280 |
| **Subword BPE (8k)** | 7.947 | ≈ 0 | 302 |

BPE cân bằng tốt nhất: từ vựng cố định nhỏ, gần như không có OOV, chuỗi ngắn hơn character-level 4.2 lần. Sentence-level có OOV gần 97% vì hầu hết câu là duy nhất, nên chỉ phù hợp để tách câu chứ không làm đơn vị từ vựng.

| Stop words | Từ vựng (min_df=5) | mean MI | NB accuracy | NB F1-macro |
|---|---|---|---|---|
| Giữ nguyên | 22.042 | 0.00016 | 0.8365 | 0.8364 |
| Bỏ stopwords NLTK | 21.858 | 0.00015 | 0.8495 | 0.8495 |
| Bỏ stopwords, giữ từ phủ định | 21.877 | 0.00015 | 0.8498 | 0.8497 |

Loại stop words chỉ giảm 0.8% kích thước từ vựng và MI trung bình gần như không đổi, vì MI trung bình bị chi phối bởi hàng nghìn từ hiếm. Trên IMDB, loại stop words **có** cải thiện F1 của Naive Bayes khoảng 1.3 điểm phần trăm, do stopwords tần suất cao làm nhiễu ước lượng xác suất của mô hình multinomial. Giữ lại từ phủ định chỉ hơn 0.0002, mức không đáng kể. Do đó không thể kết luận loại stop words *luôn* cải thiện: kết quả phụ thuộc mô hình và tác vụ; với mô hình có trật tự từ hoặc n-gram, việc mất `not` sẽ quan trọng hơn.

| Chuẩn hoá từ | Số gốc | Collision rate | LR CV F1 (5-fold) |
|---|---|---|---|
| Không | 74.876 | 0.000 | 0.8835 ± 0.0071 |
| Porter | 53.085 | 0.291 | 0.8818 ± 0.0056 |
| Snowball | 46.750 | 0.376 | 0.8818 ± 0.0070 |
| **WordNet Lemmatizer** | 67.787 | 0.095 | **0.8842 ± 0.0054** |

Stemmer gộp mạnh hơn nhiều (Snowball gộp 37.6% từ), gây over-stemming như `general`/`generalization` hoặc `animal`/`animated`. Lemmatizer bảo thủ hơn và cho F1 cao nhất, nhưng mọi chênh lệch F1 (dưới 0.003) đều nhỏ hơn độ lệch chuẩn qua các fold, nên về mặt thống kê bốn phương án tương đương nhau.

### 2.3 Vector hoá và phân tích không gian đặc trưng (B6)

| Biểu diễn | Số chiều | Sparsity | Cosine cùng lớp | Cosine khác lớp | Silhouette (SVD50, cosine) | Silhouette (t-SNE 2D) | LR F1 test |
|---|---|---|---|---|---|---|---|
| BoW | 19.801 | 0.9933 | 0.553 | 0.551 | 0.013 | 0.003 | 0.865 |
| TF-IDF n=1 | 19.801 | 0.9933 | 0.140 | 0.138 | 0.025 | 0.004 | 0.876 |
| TF-IDF n≤2 | 104.914 | 0.9974 | 0.064 | 0.062 | 0.026 | 0.029 | 0.882 |
| **TF-IDF n≤3** | 170.739 | 0.9980 | 0.049 | 0.048 | 0.026 | 0.013 | **0.883** |
| Word2Vec (mean) | 100 | 0.0000 | 0.966 | 0.964 | 0.051 | 0.056 | 0.848 |

**Phân tích.** Tăng bậc n-gram làm số chiều tăng gần 9 lần và độ thưa tiến tới 99.8%, đổi lại F1 tăng nhẹ nhờ bắt được cụm như `not good`. Word2Vec trung bình cho vector dày đặc 100 chiều và silhouette cao nhất, nhưng F1 thấp nhất vì phép lấy trung bình làm mất trật tự từ và tín hiệu phủ định. Khoảng cách cosine cùng lớp và khác lớp chênh nhau rất ít (0.001–0.003) và silhouette đều gần 0: cảm xúc không phải cấu trúc cụm nổi trội trong không gian từ vựng, vì nội dung phim chi phối. Tuy vậy, Logistic Regression vẫn đạt F1 khoảng 0.88. Silhouette đo tính cụm, còn F1 đo tính khả tách tuyến tính; hai tiêu chí này khác nhau.

## 3. Hạn chế

- **Dữ liệu chuỗi thời gian:** mô tả ban đầu nhắm tới bộ Delhi Daily Climate 2013–2017, nhưng file được nạp là bộ thời tiết Delhi 2013–2024, và chuỗi mục tiêu thực tế là nhiệt độ cao nhất ngày (`tempmax`) do hàm nạp ánh xạ cột theo từ khoá. Khoảng 16% ngày bị thiếu được nội suy tuyến tính để tạo chuỗi đầy đủ, điều này có thể ưu ái phương pháp `linear` ở A2.
- **Khoảng trống mô phỏng:** cơ chế MCAR chưa đại diện cho các trường hợp thiếu phụ thuộc trạng thái (MNAR) trong thực tế, ví dụ cảm biến hỏng trong thời tiết cực đoan.
- **Thiếu nhãn dị thường:** các điểm dị thường ở A6 chưa có nhãn sự kiện thực tế nên chỉ được đánh giá qua mức đồng thuận giữa các phương pháp.
- **Phần nâng cao chưa thực hiện:** Granger causality (phần a) và Sentence Transformer (phần b).
- **Văn bản và thiết lập mô hình:** lấy mẫu 20.000/50.000 review, Word2Vec huấn luyện nội bộ trên tập vừa phải, các chênh lệch F1 nhỏ chưa có kiểm định cặp (như McNemar).
- **Siêu tham số cố định:** không tinh chỉnh bộ phân loại/hồi quy, để chênh lệch kết quả phản ánh trực tiếp tác động của tiền xử lý.