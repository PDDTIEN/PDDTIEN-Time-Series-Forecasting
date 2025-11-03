# README — Demand Forecasting Suite (ARIMA • ETS/Prophet • DeepAR • SBA/TSB • FINAL)

> Bộ notebook/pipe tối ưu mô hình dự báo cho ~nhiều SKU theo quy trình CV rolling-origin.  
> Mục tiêu: **mỗi SKU chọn 1 mô hình + 1 cấu hình tối ưu**, xuất dự báo & bảng tổng hợp.

---

## 1) Cấu trúc thư mục

```
root/
├─ ARIMA_ETS_PROPHET.ipynb   # Tối ưu & chọn mô hình giữa ARIMA, ETS, Prophet
├─ DEEP_AR.ipynb             # DeepAR (GluonTS/PyTorch) + CV + dự báo
├─ SBA_TBS.ipynb             # Intermittent demand: SBA (Croston/SBA) & TSB
├─ FINAL.ipynb               # Ghép kết quả, chọn best-per-SKU, xuất bảng cuối
├─ models/                   # NƠI LƯU OUTPUT (CSV/XLSX)
└─ scientific newspaper/     # Tài liệu/bài báo khoa học tham khảo
```

> **`models/`** chứa toàn bộ file trung gian & kết quả (ví dụ: `*_cv_steps`, `*_cv_best_models`, `*_full_fit_forecast_YYYY_MMtoMM`, leaderboard theo bucket, v.v.).

---

## 2) Dữ liệu đầu vào (chuẩn đề xuất)

- Bảng wide theo tháng: 1 dòng/SKU, cột thời gian dạng `Period[M]` hoặc `YYYY-MM`.
- Cột nhận diện: `SKU`.  
- (Tuỳ chọn) Meta: `ADI, ADT, CV2, PctZero, NonZeroCount, Bucket, ...` để phân loại chuỗi.
- Thiếu tháng đặc biệt (nếu có, ví dụ 2020-04/05) được đánh dấu để xử lý ngoại lệ/holiday.

> Bạn có thể đổi tên cột qua biến cấu hình trong từng notebook.

---

## 3) Quy trình tổng quát

### A. `ARIMA_ETS_PROPHET.ipynb`
- **Mục tiêu:** quét siêu tham số & **tối ưu** trên 3 họ mô hình:  
  - **ARIMA/SARIMA** (Statsmodels),  
  - **ETS** (Holt–Winters),  
  - **Prophet** (Facebook Prophet).
- **CV rolling-origin**: seed window cố định (ví dụ 48–54 tháng), `h=1..3`, `step=1`.  
- **Metric chủ đạo:** MAE (khuyến nghị) + báo cáo kèm MAPE/SMAPE/MASE (nếu cần).  
- **Output chính (mỗi họ mô hình):**
  - `*_cv_steps.*` — chi tiết từng bước CV.
  - `*_cv_best_models.*` — **cấu hình tốt nhất** theo SKU (1 SKU/1 cấu hình).
  - `*_full_fit_forecast_YYYY_MMtoMM.*` — fit lại **đến mốc train định sẵn** và dự báo `H` bước.
- **Gợi ý file hiện có (ví dụ):**  
  `ets_cv_steps`, `ets_cv_best_models`, `ets_full_fit_2019_01_to_2025_07_forecast_2025_08to10`,  
  `prophet_cv_summary`, `prophet_cv_best_models`, `prophet_full_fit_forecast_2025_10to11`,  
  `arima_cv_best_models`, …

### B. `DEEP_AR.ipynb`
- **Mục tiêu:** huấn luyện **DeepAR** (GluonTS/PyTorch) theo nhóm SKU (continuous/lumpy/…).
- **Thiết lập:** seed reproducible, NegativeBinomial/Gaussian output tuỳ phân phối, context length, epochs, LR, batch size, …  
- **CV / holdout:** tạo dataset `ListDataset` theo từng SKU, đánh giá bằng MAE/SMAPE.  
- **Output:** bảng **best config per SKU** cho DeepAR + dự báo `H` bước, lưu về `models/`.

### C. `SBA_TBS.ipynb`
- **Mục tiêu:** cho **intermittent demand** (nhiều số 0):  
  - **Croston/SBA** (dạng bias-adjusted),  
  - **TSB** (điều chỉnh xác suất có/không giao dịch).
- **Tối ưu:** quét lưới tham số (α, β, …), CV rolling-origin như trên.
- **Output:** `sba_cv_steps_*`, `tsb_cv_steps_*`, `*_cv_best_models_*`, và các file dự báo `*_full_fit_forecast_*`.

### D. `FINAL.ipynb`
- **Mục tiêu:** **tổng hợp cross-family** (ARIMA/ETS/Prophet/DeepAR/SBA/TSB) để **chọn 1 mô hình tối ưu nhất cho mỗi SKU**.
- **Logic chọn:** theo **metric chính** (mặc định MAE). Có thể ràng buộc theo bucket (ví dụ ưu tiên SBA/TSB cho `intermittent/lumpy`).
- **Output cuối:**
  - `best_model_overall_per_sku.*` — **SKU → (family, model_name, params, metric)**.
  - `forecast_YYYY_MMtoMM_overall.*` — **dự báo cuối** cho tất cả SKU theo mô hình đã chọn.
  - `model_leaderboard_*` theo bucket/toàn cục.

---

## 4) Tham số & biến cấu hình quan trọng

- `ID_COL = "SKU"`  
- `M_SEASON = 12` (dữ liệu tháng)  
- `FORECAST_H` (ví dụ 2 bước: 10/2025 & 11/2025)  
- `OUT_DIR = Path("models")`  
- (Tuỳ notebook) `SEED_START/SEED_END`, `CV_INIT`, `CV_STEP`, `CV_HS = (1,2,3)`  
- Prophet: `seasonality_mode`, `seasonality_prior_scale`, `changepoint_prior_scale`, holidays/window…  
- ETS: (trend, seasonal, damped), Box–Cox, bias removal…  
- ARIMA: (p,d,q)(P,D,Q)m + kiểm soát cảnh báo hội tụ.  
- DeepAR: epochs, learning rate, num_layers, hidden_size, distr output, context len.  
- SBA/TSB: lưới α/β hợp lý cho chuỗi thưa (thường α ≤ 0.3).

> Tất cả file notebook đều **lưu output vào `models/`** với tên có ý nghĩa (family + nội dung + mốc thời gian).

---

## 5) Đánh giá & tiêu chí chọn

- **Chính:** `MAE` (ổn định với outlier giá trị nhỏ).  
- **Phụ:** `MAPE/SMAPE/MASE` (lưu ý: MAPE **vấn đề** khi `y≈0`).  
- **Per-bucket rules (tuỳ chọn):**
  - `continuous/erratic`: ưu tiên ARIMA/ETS/Prophet/DeepAR.  
  - `intermittent/lumpy`: ưu tiên SBA/TSB; kiểm chứng thêm MAE/SMAPE.

---

## 6) Chạy theo đúng thứ tự

1. **Chuẩn bị dữ liệu** (wide → long nếu cần, đánh dấu tháng thiếu/holiday).  
2. Chạy **`ARIMA_ETS_PROPHET.ipynb`** → sinh các `*_cv_*` và `*_full_fit_forecast_*`.  
3. Chạy **`DEEP_AR.ipynb`** → kết quả DeepAR.  
4. Chạy **`SBA_TBS.ipynb`** → kết quả SBA/TSB.  
5. Chạy **`FINAL.ipynb`** → **gộp – chọn best per SKU – xuất dự báo cuối**.

> Có thể chạy độc lập từng notebook; `FINAL` chỉ cần các bảng `*_cv_best_models` và/hoặc `*_full_fit_forecast_*` tương ứng đã có trong `models/`.

---

## 7) Quy ước & thực hành tốt

- **Tái lập:** cố định `SEED`, tắt `cudnn.benchmark` với DeepAR để tái lập kết quả.  
- **An toàn giá trị:** chặn âm về `0`, có tuỳ chọn **làm tròn xuống** với SKU đếm.  
- **Giới hạn bùng nổ:** với ARIMA/Prophet, thêm ràng buộc/biến đổi (Box–Cox/Log1p) khi cần.  
- **Theo dõi log:** lưu cảnh báo hội tụ, ngoại lệ fit; ghi `*_cv_missing_report`.  
- **Tốc độ:** lọc bớt siêu tham số theo bucket; dùng multiprocessing nơi khả thi.

---

## 8) Tên file thường gặp trong `models/` (ví dụ trong ảnh)

- `*_cv_steps_*` — nhật ký CV chi tiết.  
- `*_cv_best_models.*` — **cấu hình tốt nhất theo SKU** của từng họ mô hình.  
- `*_cv_summary.*` — tổng hợp nhanh metric CV.  
- `*_full_fit_forecast_YYYY_MMtoMM.*` — dự báo sau khi fit lại.  
- `model_leaderboard_overall_*.*`, `model_compare_by_sku_*.*` — bảng xếp hạng/tổng hợp.  
- `deep_ar_forecast_2025-11_to_2026-02.*`, `best_model_full_fit_forecast_*.csv` …

---

## 9) Yêu cầu môi trường

- Python 3.10+  
- Thư viện chính: `pandas`, `numpy`, `statsmodels`, `prophet`, `gluonts`, `torch`, `tqdm`.  
- (GPU tuỳ chọn cho DeepAR) `torch` + CUDA phù hợp.

---

## 10) Thư mục `scientific newspaper/`

- Lưu **bài báo khoa học/tài liệu tham khảo**:  
  - Dự báo chuỗi thời gian, intermittent demand (Croston/SBA/TSB), DeepAR, đánh giá (MAE/SMAPE/MASE), CV rolling-origin, v.v.

---

## 11) Kết quả kỳ vọng

- **`FINAL`** trả về 2 file quan trọng:
  1. **`best_model_overall_per_sku.*`** — mỗi SKU 1 hàng: *family, model_id, params, metric*.  
  2. **`forecast_overall_YYYY_MMtoMM.*`** — bảng dự báo cuối cùng (mỗi SKU 1 dãy dự báo).

---

## 12) Troubleshooting nhanh

- **MAPE “khổng lồ”** khi `y≈0` → dùng MAE/SMAPE/MASE thay thế.  
- **ARIMA bùng nổ** → kiểm tra diff/seasonal diff, biến đổi log/Box–Cox, giới hạn outlier.  
- **DeepAR không tái lập** → kiểm tra seed & `cudnn` flags, cố định sampler.  
- **Thiếu file `*_cv_steps`** → chạy lại notebook tương ứng để tái sinh từ dữ liệu/summary.

---

> Mọi output luôn nằm ở **`models/`**.  
> Khi cần đổi mốc dự báo (ví dụ 08–10/2025 → 10–11/2025), cập nhật `FORECAST_H`, mốc train và **chạy lại notebook tương ứng**, sau đó chạy `FINAL` để tổng hợp.
