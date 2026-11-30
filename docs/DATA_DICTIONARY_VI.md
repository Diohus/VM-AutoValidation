# Từ điển dữ liệu và danh mục chỉ số xét nghiệm

Tài liệu này mô tả **dữ liệu giả lập đang có trong prototype LabReview** để mentor có thể đọc schema, biết mỗi chỉ số mang ý nghĩa gì và hiểu các bảng thống kê trên tab **Dữ liệu**. Đây không phải schema LIS/F9/F4 thật của Vinmec, cũng không phải dữ liệu bệnh viện.

> Tất cả người bệnh, kết quả, lỗi và QC bên dưới do chương trình sinh ra. Khoảng tham chiếu, máy và các ngưỡng chỉ minh họa; chưa được khoa xét nghiệm phê duyệt. Không dùng để ra quyết định cho người bệnh.

## Tóm tắt bộ demo hiện tại

Thống kê được tính từ `data/synthetic/dataset.json` và `data/synthetic/results_long.csv` hiện có trong checkout này. Chạy `npm run generate` sẽ sinh lại bộ demo theo seed cố định; ngày sinh dữ liệu nằm trong `meta.generatedAt`.

| Thành phần | Số lượng hiện tại | Ý nghĩa |
|---|---:|---|
| Người bệnh giả lập | 3.000 | Mã giả `SBJ-…`; không có tên hay mã người bệnh thật |
| Phiếu xét nghiệm | 19.004 | 11.249 train, 3.867 validation, 3.852 test, 36 kịch bản demo |
| Dòng kết quả | 191.372 | Mỗi dòng là một phép đo của một chỉ số trong một phiếu |
| Bản ghi QC | 6.097 | Trạng thái QC giả lập theo máy và chỉ số |
| Chỉ số trong catalog | 23 | 12 hóa sinh và 11 huyết học/CBC |
| Panel mô phỏng | 3 | Hóa sinh cơ bản, hóa sinh mở rộng, CBC |

### Số phiếu và kết quả theo panel

| Panel | Nhóm | Chỉ số trong panel | Số phiếu | Dòng kết quả |
|---|---|---:|---:|---:|
| `CHEM_BASIC` | Hóa sinh cơ bản | 6 | 4.646 | 27.876 |
| `CHEM_EXT` | Hóa sinh mở rộng | 12 | 5.558 | 66.696 |
| `CBC` | Huyết học | 11 | 8.800 | 96.800 |

Một panel chỉ chứa các chỉ số đã chỉ định trong panel đó. Vì thế 23 là **tổng số mã chỉ số khác nhau trong catalog demo**, không phải số cột xét nghiệm của một phiếu hay số chỉ số của hệ thống LIS bệnh viện.

### Chia tập và trạng thái kết quả

| Tập | Số phiếu | Ghi chú |
|---|---:|---|
| `train` | 11.249 | Dùng trong huấn luyện/benchmark theo pipeline |
| `val` | 3.867 | Dùng chọn cấu hình/ngưỡng |
| `test` | 3.852 | Đánh giá giữ riêng theo người bệnh |
| `scenario` | 36 | Ca demo dựng sẵn, không dùng để đánh giá mô hình |

| Trạng thái dòng kết quả | Số dòng |
|---|---:|
| `RESULTED` | 191.257 |
| `PENDING` | 41 |
| `TRANSMISSION_ERROR` | 39 |
| `FAILED` | 35 |

## Danh mục 23 chỉ số xét nghiệm

Khoảng tham chiếu nam/nữ bên dưới được chép từ `config/analytes.json`; đây là **giá trị minh họa trong bộ sinh dữ liệu**, không phải khoảng tham chiếu đã xác nhận tại Vinmec. “Chỉ số tính” nghĩa là prototype sinh theo quan hệ toán học minh họa, không sinh độc lập.

| Mã | Tên hiển thị | Nhóm | Đơn vị | Máy mô phỏng | Tham chiếu nam | Tham chiếu nữ | Loại sinh |
|---|---|---|---|---|---:|---:|---|
| `GLU` | Glucose | Hóa sinh | mmol/L | COBAS_C303 | 3,9–6,1 | 3,9–6,1 | Phân bố log-normal |
| `URE` | Ure | Hóa sinh | mmol/L | COBAS_C303 | 2,5–7,5 | 2,5–7,5 | Phân bố log-normal |
| `CRE` | Creatinine | Hóa sinh | µmol/L | COBAS_C303 | 62–106 | 44–80 | Phân bố log-normal |
| `NA` | Natri | Hóa sinh | mmol/L | COBAS_ISE | 136–145 | 136–145 | Phân bố gần chuẩn |
| `K` | Kali | Hóa sinh | mmol/L | COBAS_ISE | 3,5–5,1 | 3,5–5,1 | Phân bố gần chuẩn |
| `CL` | Clo | Hóa sinh | mmol/L | COBAS_ISE | 98–107 | 98–107 | Phân bố gần chuẩn |
| `CA` | Calci toàn phần | Hóa sinh | mmol/L | COBAS_C303 | 2,15–2,55 | 2,15–2,55 | Phân bố gần chuẩn |
| `MG` | Magie | Hóa sinh | mmol/L | COBAS_C303 | 0,66–1,07 | 0,66–1,07 | Phân bố gần chuẩn |
| `ALB` | Albumin | Hóa sinh | g/L | COBAS_C303 | 35–52 | 35–52 | Phân bố gần chuẩn |
| `ALP` | ALP | Hóa sinh | U/L | COBAS_C303 | 40–129 | 35–104 | Phân bố log-normal |
| `AST` | AST | Hóa sinh | U/L | COBAS_C303 | 0–40 | 0–32 | Phân bố log-normal |
| `ALT` | ALT | Hóa sinh | U/L | COBAS_C303 | 0–41 | 0–33 | Phân bố log-normal |
| `WBC` | Bạch cầu | Huyết học/CBC | G/L | DXH_690T | 4–10 | 4–10 | Phân bố log-normal |
| `RBC` | Hồng cầu | Huyết học/CBC | T/L | DXH_690T | 4,5–5,9 | 3,9–5,2 | Phân bố gần chuẩn |
| `HGB` | Hemoglobin | Huyết học/CBC | g/L | DXH_690T | 130–170 | 120–155 | Chỉ số tính |
| `HCT` | Hematocrit | Huyết học/CBC | L/L | DXH_690T | 0,40–0,50 | 0,36–0,46 | Chỉ số tính |
| `MCV` | Thể tích trung bình hồng cầu | Huyết học/CBC | fL | DXH_690T | 80–100 | 80–100 | Phân bố gần chuẩn |
| `MCH` | Lượng Hb trung bình/hồng cầu | Huyết học/CBC | pg | DXH_690T | 27–33 | 27–33 | Chỉ số tính |
| `MCHC` | Nồng độ Hb trung bình hồng cầu | Huyết học/CBC | g/L | DXH_690T | 320–360 | 320–360 | Chỉ số tính |
| `RDW` | RDW-CV, độ phân bố kích thước hồng cầu | Huyết học/CBC | % | DXH_690T | 11,5–14,5 | 11,5–14,5 | Phân bố gần chuẩn |
| `PLT` | Tiểu cầu | Huyết học/CBC | G/L | DXH_690T | 150–400 | 150–400 | Phân bố log-normal |
| `NEU` | Bạch cầu trung tính | Huyết học/CBC | % | DXH_690T | 40–75 | 40–75 | Phân bố gần chuẩn |
| `LYM` | Lympho | Huyết học/CBC | % | DXH_690T | 20–45 | 20–45 | Phân bố gần chuẩn |

Quan hệ CBC được dùng khi sinh dữ liệu: `HCT = RBC × MCV / 1000`; `HGB = HCT × MCHC`; `MCH = HGB / RBC`. Mục đích là tránh sinh các chỉ số liên quan như những biến độc lập.

## Cấu trúc file dữ liệu

### `data/synthetic/dataset.json`

JSON có bốn phần gốc:

| Phần | Cấu trúc / ý nghĩa |
|---|---|
| `meta` | Seed, ngày sinh dữ liệu, ngày demo, tỷ lệ lỗi được cài và phiên bản catalog |
| `subjects[]` | Người bệnh giả: `token`, `sex`, `age`, `split` |
| `reports[]` | Phiếu xét nghiệm, gồm panel, mẫu, kết quả, bối cảnh, nhãn giả lập và hành động người duyệt mô phỏng |
| `qcLog[]` | Sự kiện QC giả: thời điểm `at`, `instrument`, `test`, `level`, `status`, `note` |

Các trường chính trong `reports[]`:

| Trường | Ý nghĩa |
|---|---|
| `reportId`, `version` | Mã phiếu giả và phiên bản phiếu |
| `subjectToken`, `encounterId`, `orderId` | Mã giả để nối người bệnh, lượt khám và chỉ định trong bộ mô phỏng |
| `panel`, `panelName`, `discipline`, `orderedTests` | Loại panel, nhóm xét nghiệm và các chỉ số được chỉ định |
| `ward` | Nơi điều trị mô phỏng: `OPD` ngoại trú, `IPD` nội trú, `ER` cấp cứu |
| `specimen` | `specimenId`, loại mẫu, thời điểm lấy/nhận và HIL (nếu có) |
| `results[]` | Các phép đo thuộc phiếu; xem bảng trường kết quả bên dưới |
| `instrumentFlags[]` | Cờ cảnh báo chung do máy mô phỏng gửi |
| `context` | Tuổi/nhóm tuổi, giới, nhịn ăn, truyền dịch, bệnh nền, thuốc và sự kiện giả lập đã biết tại thời điểm đó |
| `split` | `train`, `val`, `test` hoặc `scenario` |
| `truth` | Ground truth do generator cài vào; không phải nhãn đã được chuyên gia xác minh |
| `reviewer` | Hành động người duyệt mô phỏng, không đồng nghĩa với kết luận đúng/sai |
| `scenario` | Nội dung/kỳ vọng của ca demo; chỉ có ở một số phiếu |

Trường trong từng `results[]`:

| Trường | Ý nghĩa |
|---|---|
| `test` | Mã chỉ số, ví dụ `GLU`, `WBC` |
| `status` | `RESULTED`, `PENDING`, `FAILED` hoặc `TRANSMISSION_ERROR` |
| `value`, `unit` | Giá trị và đơn vị. Giá trị rỗng/null không được hiểu là 0 |
| `instrument` | Máy mô phỏng tạo kết quả |
| `measuredAt`, `run` | Thời điểm đo và lượt chạy |
| `flags[]` | Cờ gắn với phép đo |

Trường `truth` có `errors[]` (có thể nhiều lỗi trên một phiếu), `sampleError` (lỗi mẫu chính), `analytical`, `dataIssue`, `criticalValue`, `pathologyFlag`, `requiresReview` và `details`. Các nhãn này tồn tại để đánh giá logic trên dữ liệu giả lập; không phải bằng chứng một sai sót thật đã xảy ra.

### `data/synthetic/results_long.csv`

Đây là dạng **long/tidy**: một dòng cho mỗi phép đo của một phiếu. `report_id` và `specimen_id` lặp lại qua nhiều chỉ số trong cùng phiếu; `test` cho biết cột tương đương nào được đo và `value` giữ kết quả. File có 23 cột mô tả mỗi dòng, nhưng chỉ số xét nghiệm không được trải thành 23 cột riêng.

| Cột CSV | Ý nghĩa |
|---|---|
| `report_id` | Mã phiếu giả |
| `subject_token` | Mã người bệnh giả |
| `split` | Phân tập train/validation/test/kịch bản |
| `discipline` | `CHEM` hoặc `HEME` |
| `panel` | Mã panel |
| `ward` | `OPD`, `IPD` hoặc `ER` |
| `specimen_id` | Mã mẫu giả |
| `collected_at` | Thời điểm lấy mẫu |
| `test` | Mã chỉ số xét nghiệm |
| `status` | Trạng thái kết quả |
| `value` | Giá trị đo; trống nếu chưa có giá trị |
| `unit` | Đơn vị đo |
| `instrument` | Máy mô phỏng |
| `measured_at` | Thời điểm đo |
| `flags` | Cờ của chỉ số và cờ chung của máy, ghép bằng `|` |
| `hil_h`, `hil_l`, `hil_i` | Chỉ số tan máu, vàng và đục mỡ ở mẫu; được lặp lại trên các dòng thuộc cùng phiếu |
| `truth_sample_error` | Nhãn lỗi mẫu chính do generator cài |
| `truth_data_issue` | Nhãn vấn đề dữ liệu do generator cài |
| `truth_critical` | Cờ giá trị tới hạn giả lập |
| `truth_requires_review` | Cờ phiếu cần giữ lại theo ground truth mô phỏng |
| `reviewer_action` | Hành động người duyệt mô phỏng |

### `features.jsonl` của benchmark

`data/synthetic/bench/features.jsonl` là file **một dòng cho mỗi phiếu benchmark**, không phải file kết quả thô hay catalog xét nghiệm. Bản hiện tại có 63.235 dòng: 33.767 CHEM và 29.468 HEME. Hợp các tên trường trên toàn file gồm 126 trường: 9 `meta_*`, 7 `label_*`, 4 `rule_*` và 106 `f_*`.

- `meta_*`: mã phiếu/người giả, phân tập, panel, nhóm, mức phủ dữ liệu và việc có lịch sử.
- `label_*`: ground truth giả lập dùng cho huấn luyện/đánh giá; không phải cột feature đầu vào.
- `rule_*`: quyết định nền của bộ rule để so sánh.
- `f_*`: đặc trưng được tính từ kết quả/lịch sử trước thời điểm đo, ví dụ giá trị chuẩn hóa (`z`), biến động so lịch sử (`d`, `ad`), trạng thái có lịch sử, mức pha loãng và chênh lệch giữa chỉ số.

CHEM và HEME có các tập feature khác nhau; do đó 106 là số tên `f_*` trong hợp toàn file, không phải 106 xét nghiệm trên mỗi phiếu. Mỗi dòng CHEM có 60 feature, mỗi dòng HEME có 54 feature. Các cột `label_*` tuyệt đối không được xem là đầu vào mô hình.

### Danh sách feature đầu vào ML

Các tên dưới đây bỏ tiền tố `f_` trong JSONL. Tập dùng chung có 8 feature cho cả CHEM và HEME.

| Tên | Ý nghĩa trong code |
|---|---|
| `hist_avail` | `1` nếu có ít nhất một chỉ số hiện tại so được với kết quả trước hợp lệ trong cửa sổ 90 ngày; ngược lại `0`. Không chỉ kiểm tra xem hồ sơ có bất kỳ lịch sử nào hay không. |
| `n_deltas` | Số chỉ số có cặp kết quả hiện tại và trước đó dùng được; `null` nếu không có cặp nào. |
| `delta_ms` | Trung bình bình phương các `d_*` dùng được (`sum(d²) / n`); `null` nếu không có delta. Đây là mức thay đổi tổng hợp, không phải xác suất. |
| `delta_max_abs` | Giá trị tuyệt đối lớn nhất trong các `d_*` dùng được; `null` nếu không có delta. |
| `log_days_since_prev` | `ln(1 + số ngày)` của khoảng cách ngắn nhất giữa lần đo hiện tại và lần đo trước trong các chỉ số so được; `null` nếu không có cặp lịch sử. |
| `acute_setting` | `1` khi khoa/phòng mô phỏng là nội trú (`IPD`) hoặc cấp cứu (`ER`); ngược lại `0`. |
| `age_dec` | Tuổi chia 10 (ví dụ 60 tuổi thành `6`); `null` nếu thiếu tuổi. |
| `sex_m` | `1` nếu nam (`M`), `0` nếu nữ (`F`). |

Với **mỗi mã chỉ số trong nhóm xét nghiệm**, code tạo bốn feature:

| Mẫu tên | Ví dụ | Ý nghĩa |
|---|---|---|
| `m_<test>` | `m_GLU` | Có kết quả hiện tại dùng được (`1`) hay không (`0`). Chỉ tính dùng được nếu trạng thái là `RESULTED`, giá trị số hợp lệ, không âm và đơn vị khớp catalog. Test không được chỉ định, thiếu kết quả, sai đơn vị hoặc không parse được thì `0`. |
| `z_<test>` | `z_GLU` | Kết quả hiện tại được chuẩn hóa tương đối với tâm quần thể giả lập, tính theo đơn vị CVg. Với phân bố log-normal dùng log; các biến khác dùng độ lệch tuyến tính. `null` nếu không có kết quả dùng được. |
| `d_<test>` | `d_GLU` | Thay đổi có hướng giữa kết quả hiện tại và kết quả hợp lệ gần nhất của cùng chỉ số trong 90 ngày trước đó, chuẩn hóa theo biến thiên phân tích và trong cá thể. Dương là tăng; âm là giảm. `null` nếu không có cặp so sánh. |
| `ad_<test>` | `ad_GLU` | Độ lớn tuyệt đối của `d_<test>`; `null` nếu không có cặp so sánh. |

CHEM có 12 chỉ số × 4 feature = 48 feature theo chỉ số; HEME có 11 × 4 = 44. Cộng 8 feature dùng chung và các feature riêng:

| Nhóm | Feature riêng | Tổng số feature |
|---|---|---:|
| Hóa sinh (CHEM) | `dilution_score`, `na_cl_gap`, `k_minus_ca`, `k_minus_alp` | 8 + 48 + 4 = **60** |
| Huyết học/CBC (HEME) | `recent_transfusion`, `mchc_dev` | 8 + 44 + 2 = **54** |

| Feature riêng | Nhóm | Ý nghĩa trong code |
|---|---|---|
| `dilution_score` | CHEM | Trung bình các `d_*` hóa sinh có lịch sử, bỏ qua `NA`, `CL` và `GLU`; dùng để mô phỏng thay đổi đồng loạt gợi ý pha loãng. `null` nếu không có cặp phù hợp. |
| `na_cl_gap` | CHEM | Natri trừ Clo (`NA − CL`) ở kết quả hiện tại; `null` nếu thiếu một trong hai chỉ số. |
| `k_minus_ca` | CHEM | `z_K − z_CA`, so mức chuẩn hóa của Kali với Calci; `null` nếu thiếu một trong hai. |
| `k_minus_alp` | CHEM | `z_K − z_ALP`, so mức chuẩn hóa của Kali với ALP; `null` nếu thiếu một trong hai. |
| `recent_transfusion` | HEME | `1` nếu có sự kiện truyền máu được ghi nhận trong 14 ngày trước thời điểm đo và thông tin đã biết tại thời điểm đó; ngược lại `0`. |
| `mchc_dev` | HEME | `abs(MCHC − 333) / 10`; `null` nếu MCHC hiện tại không dùng được. |

Delta chỉ dùng kết quả trước có thời điểm đo **sớm hơn** kết quả hiện tại, cùng chỉ số, giá trị số không âm, đúng đơn vị và trong cửa sổ 90 ngày. Không có lịch sử phù hợp thì delta là `null`, không điền `0`; `0` chỉ có nghĩa mức chênh lệch tính ra bằng 0. Với biến log-normal phép so sánh dùng log-ratio có epsilon theo độ phân giải; các biến khác dùng chênh lệch chia cho độ lệch chuẩn của sai khác.

Trong file benchmark, `meta_*`, `label_*`, `rule_*` là metadata/nhãn/đường cơ sở để lập benchmark, **không phải feature đầu vào**. Pipeline lấy feature từ `src/core/features.js`, dùng chung cho xuất dữ liệu và suy luận runtime.

## Bảng thống kê nhãn hiện tại

Các số lỗi dưới đây đếm phiếu theo từng nhãn trong `truth.errors`; một phiếu có thể mang nhiều nhãn nên **không cộng các dòng này để suy ra tổng phiếu lỗi**.

| Nhãn lỗi mẫu | Số phiếu có nhãn |
|---|---:|
| Nhầm mẫu (`wbit`) | 524 |
| Tan máu (`hemolysis`) | 430 |
| Kết cụm tiểu cầu (`plt_clump`) | 184 |
| Lỗi phân tích đơn chỉ số (`analytical_single`) | 183 |
| Chậm xử lý (`delayed`) | 166 |
| Nhiễm EDTA (`edta`) | 112 |
| QC không đạt trong lúc đo (`qc_window`) | 109 |
| Lẫn NaCl (`saline`) | 100 |
| Thiếu thể tích (`short_sample`) | 29 |
| Lẫn glucose 5% (`d5w`) | 28 |
| Cục đông (`clot`) | 24 |

Lỗi dữ liệu giả lập: `missing_result` 115 phiếu, `hil_missing` 62 phiếu, `unit_error` 29 phiếu. QC có 6.073 lượt PASS và 24 lượt FAIL. Đây là tỷ lệ được làm giàu để prototype có ca kiểm tra, không ước lượng tỷ lệ lỗi ở bệnh viện.

## Dùng các số liệu này đúng cách

1. **Danh mục xét nghiệm** ở `config/analytes.json` xác định tên, đơn vị, panel và các khoảng/ngưỡng mô phỏng.
2. **Kết quả thô giả lập** ở `dataset.json`/`results_long.csv` là phép đo theo từng phiếu.
3. **Feature mô hình** ở benchmark là biến đầu vào được dẫn xuất; khác với số lượng xét nghiệm.
4. **Dashboard tab Dữ liệu** đọc thống kê từ bộ demo lúc server khởi động; nút tải CSV cung cấp bảng long-format để mở bằng Excel/Power Query.
5. Muốn phát biểu về số chỉ số thực sự ở F9/F4 cần danh mục/đặc tả được IT hoặc khoa xác nhận. Project không chứa dữ liệu xuất từ F9/F4 và không chứng minh LIS thực tế có bao nhiêu assay.

### Nguồn triển khai trong repository

- Danh mục/panel: `config/analytes.json`
- Sinh `dataset.json` và `results_long.csv`: `scripts/generate-data.mjs`
- Sinh feature benchmark: `scripts/export-features.mjs`, `src/core/features.js`
- Giao diện thống kê: tab **Dữ liệu** trong app LabReview
