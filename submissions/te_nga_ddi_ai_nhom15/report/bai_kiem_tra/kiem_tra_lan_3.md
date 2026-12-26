# Bài kiểm tra lần 3 — <mã nhóm> — <topic_slug>
- Fork: <URL> · Nhánh: <gd6-evaluation-xai | gd7-ieee-paper>
- Thành viên (MSSV hoặc alias) và vai trò:
- SHA nộp KT2: <40 ký tự> · Link KT1 trên Drive: <link>

## 0. Nối Bài kiểm tra 1 và 2
### 0.1. Truy vết cam kết
| Cam kết | Nguồn (KT1 mục… / KT2 mục…) | Nội dung đã cam kết | Hiện trạng | Bằng chứng |
|---|---|---|---|---|
| Bài toán (quần thể, X, Y) | KT1 Phần I | | | |
| Metric chính + lý do FP/FN | KT1 Phần I | | | |
| Gap G1 | KT1 II.2 / KT2 A3 | | | |
| Baseline | KT1 II.2 | | | |
| Cách chia tập / leakage | KT1 Phần IV | | | |
| Giảm nguy cơ PROBAST+AI | KT2 C3 | | | |
### 0.2. Sổ thay đổi và đính chính
| # | Thay đổi / đính chính | So với (KT1/KT2, mục) | Lý do | Bằng chứng (SHA, file) |
|---|---|---|---|---|

## A. Pipeline end-to-end và tái lập
### A1. Bản đồ pipeline
(chèn sơ đồ Mermaid ở đây)
| Bước | Script / notebook | Đầu vào | Đầu ra (file, checksum) | Nhánh | Phụ trách |
|---|---|---|---|---|---|
|Dữ liệu gốc|---|CDC/NCHS|DEMO_B.xpt; BAQ_B.xpt; RXQ_RX_B.xpt|---|Đạt|
|Làm sạch + đặc trưng + thống kê|nhanes_pipeline.py|3 file .xpt|nhanes_model_dataset.csv; class_associations.csv; pair_interactions.csv|---|Minh|
|Phân tích khám phá|nhanes_eda.py|3 file .xpt|6 bảng CSV + 6 hình PNG trong eda_output/|---|Đạt|
|So sánh 7 mô hình|model_benchmark.py|3 file .xpt|model_benchmark.csv|---|Minh|
|Huấn luyện mô hình cuối|train_fall_model.py|3 file .xpt|fall_risk_model.joblib|---|Minh|
|Hiệu chuẩn|calibration_check.py|3 file .xpt|calibration_metrics.csv; calibration_curve.png	|---|Đạt|
|Chọn ngưỡng|threshold_tuning.py|3 file .xpt|threshold_results.csv|---|Đạt|
|Luật hard-stop|hard_stops.py|Danh sách thuốc|hard_stop_log.csv|---|Đạt|		
|Chương trình dự đoán|predict_fall_risk.py|.joblib + nhập liệu|_predictions.csv|---|Minh|
### A2. Điểm kiểm soát
| Bước phụ thuộc dữ liệu | Fit trên tập nào | file:dòng |
|---|---|---|
|StandardScaler (chuẩn hoá)|Chỉ fit trên phần train của từng fold, qua make_pipeline|train_fall_model.py:52, :57–58|
|Hệ số hồi quy logistic|Từng fold train (CV); mô hình cuối fit lại trên toàn bộ sau khi đã đo|train_fall_model.py:58, :87|
|Ngưỡng nguy cơ cao (0.054)|Dự đoán out-of-fold của toàn bộ tập|train_fall_model.py:61–62|
|Ngưỡng (bản kiểm chứng)|Chọn trên 75% train, áp dụng lên 25% test chưa dùng|threshold_tuning.py:88–98, :102–103|
|Lọc cặp thuốc min_count=10|Toàn bộ dữ liệu, không nhìn nhãn → không rò rỉ|nhanes_pipeline.py:189–196|
|Trọng số khảo sát|Quy tắc cố định của NCHS, không ước lượng từ dữ liệu|nhanes_pipeline.py:134–141|
- assert không trùng ID (file:dòng): nhanes_pipeline.py:205 — assert df.SEQN.is_unique. Kèm theo: :204 (tuổi trong khoảng 40–85), :207 (kiểm tra skip pattern BAQ010/BAQ020C), :141 (không thiếu trọng số).
- T0 và các biến có tại T0: T0 = thời điểm phỏng vấn tại nhà (một lần duy nhất). Có tại T0: tuổi, giới (DEMO_B); thuốc kê đơn dùng trong 30 ngày trước T0 (RXQ_RX_B); 15 lớp FRID và n_rx suy ra từ đó.
- Ngưỡng quyết định chọn trên tập nào (file:dòng): train_fall_model.py:61–62
### A3. Tái lập từ clone sạch
- Lệnh tái lập:
  pip install numpy pandas scikit-learn statsmodels matplotlib joblib xgboost interpret
  python nhanes_pipeline.py   --data nhanes      
  python nhanes_eda.py        --data nhanes      
  python train_fall_model.py  --data nhanes      # -> fall_risk_model.joblib
  python calibration_check.py                    
  python threshold_tuning.py  --data nhanes      
  python ablation_study.py    --data nhanes
  python acb_score.py         --data nhanes    
  python model_benchmark.py                      
  python predict_fall_risk.py                    
- Môi trường (Python, requirements, seed, phần cứng, thời gian chạy): Python 3.13.18. Requirement: numpy / pandas / scikit-learn	2.5.3 / 3.0.5 / 1.9.1, scipy / statsmodels / joblib	1.18.1 / 0.15.0 / 1.6.0. Seed: Cố định trong code: random_state=0…4 (train_fall_model.py:56–57), random_state=0…2 (model_benchmark.py). Không có seed truyền qua dòng lệnh. Phần cứng:	2 nhân CPU, 7 GB RAM, không GPU. Tổng thời gian chạy: 88 giây cho cả 7 script

| Chỉ số | KT2 B1 | Báo cáo hiện tại | Chạy lại (24/12, SHA) | Chênh lệch và lý do |
|---|---|---|---|---|
|n / số ca ngã|---|3.471 / 264|3.471 / 264|Khớp|
|ROC-AUC (LR L2)|---|0.744|0.745|+0.001 — báo cáo lấy từ model_benchmark.py (3×5 CV); chạy lại lấy từ train_fall_model.py (5×5 CV). Cùng mô hình, khác số lần lặp.|
|Brier|---|0.0667|0.0666|−0.0001 — cùng lý do trên|
|Brier skill score|---|+0.052|+0.052|Khớp|
|Calibration slope|---|0.90|0.90 (benchmark: 0.889)|Khớp. Con số 0.89 trong bảng benchmark là cùng đại lượng với 3 lần lặp.|
|CITL|---|−0.00|−0.00|Khớp|
|Ngưỡng nguy cơ cao|---|0.054|0.054|Khớp|
|Recall tại ngưỡng|---|80%|80% (held-out: 77–88%)|Khớp trên cùng tập|


## B. Review
### B1. Review tự động
- SHA được review: SHA-256 · Ngày chạy: 25/12/2026 · Lệnh: ruff check --select=E,F,W,B,SIM,C4,ARG,PD --ignore=E501 *.py · bandit -r .

| Tiêu chí (M1–M4, FINAL) | 🟢/🟡/🔴 | Ghi chú |
|---|---|---|
|M1 — Lint & bảo mật|🟡|83 cảnh báo ruff, 0 lỗi cú pháp, 0 lỗ hổng bandit mức trung/cao. 62/83 là E402 có chủ đích. Không có cảnh báo nào làm sai kết quả.|
|M2 — Rò rỉ dữ liệu|🟡|Scaler fit đúng trong từng fold; có assert ID duy nhất; không dùng SMOTE/imputer. Nhưng ngưỡng quyết định được chọn và báo cáo trên cùng một tập (LEAK-01).|
|M3 — Tái lập|🟡|Seed cố định, chạy lại 25/12 cho checksum trùng khớp hoàn toàn, 88 giây.|
|M4 — Báo cáo chỉ số|🟡|Có ROC-AUC, PR-AUC, Brier, Sens, Spec, PPV, NPV, ma trận nhầm lẫn, đường hiệu chuẩn. Thiếu F1 và khoảng tin cậy 95%.|
|FINAL|🟡|Đủ chuẩn nộp báo cáo môn học. Chưa đủ chuẩn tái lập để công bố|
### B2. Xử lý phát hiện
| Mã check | Mức (❌/⚠️) | file:dòng | Lỗi thật / dương tính giả | Hành động (SHA sửa / giải trình) | Người xử lý | Kết quả review lại |
|---|---|---|---|---|---|---|
|LEAK-01|⚠️|train_fall_model.py:61–62|Lỗi thật về phương pháp, nhưng dương tính giả về độ chệch. Đo được: ngưỡng chọn trên train, đánh giá trên 25% chưa dùng (10 lần chia) cho recall 81,4% ± 4,6%, cao hơn con số in-sample 80,3%. Độ chệch ≈ 0; vấn đề thật là phương sai lớn (74–88%).|Báo cáo khoảng 74–88% thay vì "80%". Không cần sửa code.|Minh|---|
|SEL-01|⚠️|model_benchmark.py (toàn file)|Lỗi thật. 7 mô hình được so sánh trên cùng một CV rồi chọn L1 làm mô hình cuối → chênh lệch 0,006 AUC nằm trong nhiễu (±0,005).|Ghi rõ "so sánh nội bộ", không tuyên bố L1 vượt trội|Minh|---|	
|B112|⚠️|nhanes_pipeline.py:226|Dương tính giả hiện tại, rủi ro tiềm ẩn. except Exception: continue nuốt lỗi âm thầm → nếu fit thất bại, cặp bị loại lặng lẽ và Bonferroni chia sai. Đã kiểm chứng: 61/61 fit thành công, pair_interactions.csv đúng 61 dòng.|Thay continue bằng ghi log. Bắt buộc sửa trước khi gộp 3 chu kỳ hoặc chuyển sang MIMIC|Minh|---|	
|B023|⚠️|hard_stops.py:147|Dương tính giả. Lambda bắt biến vòng lặp r, nhưng .map() chạy ngay trong vòng lặp. Đã kiểm chứng hai phiên bản cho kết quả giống hệt: 82 / 34 / 15 / 34.|Thêm _r=r để phòng ngừa|Đạt|---|		
|B101 ×5|⚠️|nhanes_pipeline.py:141,204,205,207; fall_pipeline.py:206|Lỗi thật mức nhẹ. Các assert kiểm tra dữ liệu sẽ bị xoá khi chạy python -O.|Chuyển sang if ...: raise ValueError(...)|Minh|---|		
|F401 ×3|⚠️|hard_stops.py:128, nhanes_pipeline.py:17, threshold_tuning.py:29|Lỗi thật (hình thức) — import thừa|ruff check --fix|Minh|---|	
|E402 ×62|⚠️|8 file|Dương tính giả. Do sys.path.insert(0, HERE) bắt buộc chạy trước import nội bộ.|Giải trình + thêm # noqa: E402|Đạt|---|	
|B905/E702/F541/C408/PD009/B007 ×17|⚠️|nhiều vị trí|Hình thức, không ảnh hưởng kết quả|ruff check --fix|Đạt|---|	
### B3. Review nội bộ qua PR
| PR (link) | Tác giả | Reviewer | Nội dung review chính | Commit sửa | Bài học |
|---|---|---|---|---|---|

Không áp dụng — dự án không dùng git; review được thực hiện trực tiếp theo mục B2.
### B4. Biomedical Reproducibility Checklist
| Mục | Đạt / Chưa | Bằng chứng | Kế hoạch nếu Chưa |
|---|---|---|---|
|Dữ liệu được phép dùng; nguồn, phiên bản, link; không định danh|Một phần|NHANES thuộc phạm vi công cộng Hoa Kỳ, đã khử định danh (SEQN chỉ là số thứ tự khảo sát). Nguồn + chu kỳ ghi ở Ch. 2 §I|Thiếu link tải, ngày tải, checksum trong repo. Checksum đã tính ở mục A1 → đưa vào README|
|Chia theo bệnh nhân + assert|Đạt|nhanes_pipeline.py:205 assert df.SEQN.is_unique; mỗi người đúng 1 dòng; StratifiedKFold trên SEQN duy nhất|---|
|Scaler/Imputer/chọn đặc trưng/SMOTE chỉ fit trên Train|Một phần|Scaler: make_pipeline (train_fall_model.py:52). Không dùng imputer (complete-case) hay SMOTE. Lọc cặp min_count=10 không nhìn nhãn → không rò rỉ|Ngưỡng quyết định chọn trên toàn bộ OOF (LEAK-01) → chuyển sang quy trình của threshold_tuning.py|
|Cố định random seed|Đạt|random_state=0–4 (train_fall_model.py:56–57), 0–2 (model_benchmark.py). Chạy lại 25/12: mọi checksum đầu ra trùng khớp|Nên bổ sung tham số --seed dòng lệnh|
|requirements.txt cố định phiên bản; README có lệnh tái lập|Chưa|Cả hai file không tồn tại|Tạo ngay — đã có đủ phiên bản: Python 3.13.18, numpy 2.5.3, pandas 3.0.5, scikit-learn 1.9.1, scipy 1.18.1, statsmodels 0.15.0, joblib 1.6.0|
|Sens, Spec, F1, ROC-AUC, PR-AUC + 95% CI|Một phần|Sens 80,3% · Spec 55,0% · PPV 12,8% · NPV 97,1% · ROC-AUC 0,745 · PR-AUC 0,196 · Brier 0,0666|Thiếu F1 và 95% CI (hiện chỉ có SD qua các lần lặp).Bổ sung bằng bootstrap 1.000 lần|
|XAI + phân tích lỗi|Một phần|XAI có: đóng góp log-odds từng biến cho từng bệnh nhân (predict_fall_risk.py), EBM term importances|Phân tích lỗi chưa có. Cần mô tả 52 ca âm tính giả: tuổi, số thuốc, lớp FRID|
|Số liệu truy vết được tới output|Đạt|Mọi số trong báo cáo đều sinh từ CSV trong output_nhanes/ và eda_output/|---|
|Trích dẫn có trong .bib, DOI đã xác minh|Chưa|Không có file .bib|DOI của 18 tài liệu đã xác minh trực tiếp từ PDF ở lượt trước → sinh references.bib|
|AI Disclosure + docs/ai_disclosure_log.md|Đạt|Đã có khai báo phụ lục Group15_Appendix|---|
### B5. Review lại y văn
- Bài thêm / bỏ giữa KT1 và KT2, lý do:
| # bài | Số liệu trong ma trận | Vị trí trong PDF gốc | Khớp? |
|---|---|---|---|
|Xue 2021|n = 1.764; 545 ca chấn thương do ngã|Tr. 1 (Abstract, Methods + Results); xác nhận lại tr. 2 ("After exclusions, the analytic sample included 1764 participants") và tr. 5 (Bảng 1: "Fall injury (N = 545) / No Fall injury (N = 1219)")|Khớp|
|Gong 2025	n = 109; 76,1% dùng FRID; 59,6% polypharmacy|Tr. 1 (Abstract: "In total, 109 patients were included. At admission, 76.1% were used FRIDs and 59.6% were polypharmacy"); xác nhận lại tr. 2 (Baseline) và tr. 3 (mục Use of FRIDs and polypharmacy)|Khớp|
|Wong 2023|Polypharmacy OR 2,140 (1,190–3,870), p = 0,01|Tr. 1 (Key Results) và tr. 6, bảng hồi quy đa biến: "Polypharmacy (Y/N) 2.140 (1.190; 3.870) 0.012*"|Khớp|
- Cách chọn ngẫu nhiên 3 số liệu: Lập danh sách 19 ô dữ liệu trong ma trận, đánh số 0–18. Chọn bằng random.Random(20261225).sample(range(19), 3), seed = ngày chạy (25/12/2026) để tái lập. Kết quả: chỉ số 2, 8, 12 → P01, P05, P07. Mỗi số liệu được tìm ngược trong file .txt trích từ PDF gốc, ghi số trang và câu chứa nó; chỉ tính khớp khi tìm thấy ở ít nhất 2 vị trí độc lập (abstract + phần kết quả/bảng).
- Kết quả kiểm DOI (--online): Giải mã qua api.crossref.org/works/{doi}. 12/15 resolve thành công và khớp tác giả + năm + tạp chí. Ba DOI không truy vấn được (lỗi 4xx, đã thử lại): Peterson 10.1007/s00228-026-04000-2, Liu 10.3389/fpubh.2025.1628493, Dinh 10.3389/fphar.2020.577747. DOI của cả ba in rõ trong chính PDF nên nhiều khả năng đúng, nhưng phải đánh dấu "chưa xác minh online" trong .bib.
- So sánh với y văn bằng kết quả cuối:
  Kết quả cuối của dự án: ROC-AUC 0,745 · Brier 0,0666 · calibration slope 0,90 · Sens 80,3% · Spec 55,0% · PPV 12,8% · NPV 97,1% · n = 3.471, 264 ca.
- Các điểm không công bằng:
  Định nghĩa kết cục khác nhau theo mức độ nặng.
  Thiết kế khác nhau.
  Khoảng tuổi khác nhau.
  Hệ phân loại thuốc khác nhau.
## C. Quản lý dự án
### C1. Kế hoạch so với thực tế
| Việc | Phụ trách | Mốc | Ngày dự kiến (KT2) | Ngày xong | Bằng chứng | Lệch (ngày) + lý do |
|---|---|---|---|---|---|---|
|Hoàn thành phê duyệt y văn (>=10 bài)|Minh|M1|Tuần 3|Tuần 3|Review paper|Hoàn thành đúng hạn|
|Hoàn tất EDA và tiền xử lí dữ liệu|Đạt|M2|Tuần 6|Tuần 12|nhanes_model_dataset.csv|6 tuần (thay đổi hoàn toàn dataset)|
|Phát triển đánh giá model baseline|Minh + Đạt|M3|Tuần 10|Tuần 12|model.benchmark.py|2 tuần (kết hợp hoàn thành với mục tiêu M4)|
|Hoàn thiện model cuối và tinh chỉnh siêu tham số|Minh|M4|Tuần 12|Tuần 12|train_fall_model.py; fall_risk_model.joblib|Hoàn thành đúng hạn|
|Thí nghiệm cắt bỏ và diễn giải model|Minh + Đạt|M5|Tuần 14|Tuần 15|ablation_study; Group15_Appendix.docx TRIPOD+AI #16|1 tuần (Hoàn thiện cùng report)|
|Đánh giá cuối cùng, hiệu chỉnh, hoàn thiện báo cáo|Đạt|M6|Tuần 15|Tuần 15|calibration_check.py, các report|Hoàn thành đúng hạn|
### C2. Kỷ luật Git
| Nhánh | Có? | SHA cuối |
|---|---|---|
|gd5-proposed-model|Có|f80457794b2a8bdb9a7870c1150c9e074dd4c4c1|
|gd6-evaluation-xai|Có|d92bccbafefd3279af8b358f2086b863e4c1a144|
- Issue báo cáo tuần: 2 / 15 tuần
- Commit đúng quy ước: …% (lệnh đếm: 35)
- Commit theo thành viên (alias): Minh
### C3. Vai trò và đóng góp
| Vai trò CRediT | MSSV/alias | Sản phẩm chính | Bằng chứng | Khác KT1? |
|---|---|---|---|---|
|Trần Quang Minh|202414856|nhanes.pipeline.py; model_benchmark.py; train_fall_model.py; predict_fall_risk.py|Mục phụ trách, bản đồ pipeline|---|
|Lê Huy Đạt|202414856|nhanes_eda.py; calibration_check.py; threshold_tuning.py; hard_stop.py|Mục phụ trách, bản đồ pipeline|---|
### C4. Rủi ro và nhật ký quyết định
| Rủi ro (KT2 B5) | Điều đã xảy ra | Cách xử lý | Bằng chứng |
|---|---|---|---|
|Dataset (MIMIC-IV DEMO) chỉ ghi nhận 100 record bệnh nhân|Quá ít dữ liệu để train model|Chuyển hoàn toàn sang bộ dữ liệu NHANES (>3000 người)|Dataset|
|Chưa có đầu ra đánh giá model|Không có cách để xác minh hiệu suất model|So sánh hiệu suất giữa các model khác nhau và lựa chọn cho model cuối cùng|model_benchmark.py; train_fall_model.py|
|Không có kết quả cắt bỏ|Khó xác minh được ảnh hưởng của từng đầu vào cho tỉ lệ té ngã|Tiến hành thí nghiệm cắt bỏ, đối chiếu so sánh kết quả cắt bỏ|ablation_study.py|
|Nguồn và định nghĩa high_fall_risk không được ghi nhận trong CSV|Không xác định rõ ràng ngưỡng quyết định nguy cơ cao té ngã|Thêm tính năng phân ngưỡng tỉ lệ nguy cơ té ngã|threshold_tuning.py|
|Công thức cho fall_risk_score chưa được ghi nhận|Không xác định rõ ràng công thức được sử dụng tính điểm té ngã|Liệt công thức tính điểm té ngã rõ ràng trong report|Group 15 - Report.docx|
|Phương pháp tính ACB không được ghi nhận trong dataset được xử lí|Không xác định rõ ràng công thức tính điểm ACB trong chương trình|Lập công thức tính điểm ACB, chỉ giữ lại bảng các thông số, không sử dụng làm kết quả xác định|acb_score.py|


| Ngày | Quyết định | Phương án đã cân nhắc | Lý do chọn | Bằng chứng |
|---|---|---|---|---|
|10/11|Thay đổi hoàn toàn dataset|Chuyển sang bộ dữ liệu NHANES 2001-2002 (n>3000)|Dữ liệu MIMIC-IV DEMO quá ít để sử dụng|Dataset NHANES 2001-2002|
|18/11|Tiến hành so sánh các model khác nhau nhằm lựa chọn model hiệu quả nhất|Đối chiếu 6 model, chọn Logistic Regression L2|ROC-AUC không quá chênh lệnh giữa các model, chọn model dễ sử dụng nhất|model_benchmark.py; train_fall_model.py|
|20/11|Thêm tính năng phân ngưỡng tỉ lệ nguy cơ té ngã|Chọn threshold ở mức 0.054 (default 0.5)|Đẩy Recall lên 80% (kết quả 80.3%)|threshold_tuning.py|
|20/11|Lập công thức tính điểm ACB, chỉ giữ lại bảng các thông số, không sử dụng làm kết quả xác định|Chuyển từ tính nguy cơ té ngã bằng điểm ACB thành tính điểm tỉ lệ thuần|Điểm ACB không quá ảnh hưởng đến kết quả té ngã được ghi nhận|acb_score.py|
|25/11|Tiến hành thí nghiệm cắt bỏ, đối chiếu so sánh kết quả cắt bỏ|---|So sánh mối quan hệ của nhiều thông số khác nhau với điểm té gã|ablation_study.py|
|30/11|Liệt công thức tính điểm té ngã rõ ràng trong report|---|Hoàn thiện đầy đủ methodology|Group 15 - Final Report.docx|
- Rủi ro còn lại đến Final:

## D. Quản lý dữ liệu nghiên cứu
### D1. Vòng đời dữ liệu
| Giai đoạn / lớp ngang | Nhóm đã làm gì | Bằng chứng | Khoảng trống |
|---|---|---|---|
| 1. Lập kế hoạch / DMP | | | |
| 2. Thu thập | | | |
| 3. Xử lý và làm sạch | | | |
| 4. Chuẩn hóa | | | |
| 5. Phân tích và tái lập | | | |
| 6. FAIR và chia sẻ | | | |
| 7. Lưu trữ và hủy an toàn | | | |
| Lớp ngang: quản trị | | | |
| Lớp ngang: bảo mật, riêng tư | | | |
| Lớp ngang: pháp lý, đạo đức | | | |
| Lớp ngang: Data Steward | | | |
### D2. DMP rút gọn (≤ 2 trang)
1. Loại dữ liệu:
2. Công cụ, phần mềm, mã nguồn:
3. Chuẩn dữ liệu:
4. Bảo tồn, kho lưu trữ, thời hạn:
5. Truy cập, tái sử dụng, quyền riêng tư:
6. Giám sát thực hiện:
### D3. Protocol – DMP – CRF và từ điển dữ liệu
| Vai trò | Tài liệu của nhóm (đường dẫn) |
|---|---|
| Protocol | |
| DMP | |
| CRF / bảng biến | |
| Tên biến | Định nghĩa | Kiểu | Đơn vị | Miền giá trị / mã hóa | Có tại T0? | Nguồn (cột/thẻ gốc) | % thiếu |
|---|---|---|---|---|---|---|---|
### D4. Truy vết nguồn gốc
- Sơ đồ luồng số lượng (n bệnh nhân / n mẫu):
- Phiên bản + checksum (so với KT2 C1):
| Quyết định làm sạch | Số mẫu bị ảnh hưởng | file:dòng | Lý do |
|---|---|---|---|
### D5. Lỗi thượng nguồn
- Lỗi:
- Phát hiện ở đâu, khi nào:
- Gốc ở giai đoạn:
- Chi phí sửa:
- Mục DMP lẽ ra đã chặn:

## E. Tổng hợp và tự thẩm định
### E1. Chuỗi lập luận
| Câu hỏi (KT1) | Gap | Phương pháp | Kết quả (metric chính, 95% CI) | Hạn chế |
|---|---|---|---|---|
- Kết quả có trả lời câu hỏi lâm sàng ở KT1 không:
### E2. PROBAST+AI lần 2
| Miền | Nguy cơ ở KT2 | Nguy cơ hiện nay | Lý do thay đổi | Bằng chứng |
|---|---|---|---|---|
| Người tham gia và nguồn dữ liệu | | | | |
| Biến dự báo | | | | |
| Kết cục | | | | |
| Phân tích | | | | |
### E3. Ba điểm yếu lớn nhất
| # | Điểm yếu | Bằng chứng | Ảnh hưởng tới kết luận | Sửa trước Final? |
|---|---|---|---|---|

## F. Khai báo dùng AI
| Công cụ | Dùng cho phần nào | Nhóm đã kiểm chứng lại bằng cách nào |
|---|---|---|
