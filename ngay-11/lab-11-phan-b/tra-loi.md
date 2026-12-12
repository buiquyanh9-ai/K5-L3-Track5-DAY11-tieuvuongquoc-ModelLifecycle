# Tờ trả lời Lab 11 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/phan-b-*.md`, giữ đúng số chữ số thập phân trong file.

## 0 · Đăng ký trước (điền và commit TRƯỚC khi chạy `scripts/kiem_dinh.py`)

| Câu | H0 | H1 | α | Một phía hay hai phía |
|---|---|---|---|---|
| PSI tháng t | Dữ liệu tháng t có cùng phân phối với dữ liệu tham chiếu, PSI quan sát do nhiễu lấy mẫu | Phân phối đã đổi, PSI vượt mức có thể giải thích bởi nhiễu dưới H0 | 0,01 | Một phía (đuôi trên của PSI) |
| Đặc trưng × tháng | Phân phối từng đặc trưng trong từng tháng không khác phân phối tham chiếu | Có ít nhất một đặc trưng và tháng thay đổi phân phối | 0,05 | Hai phía về thay đổi phân phối (thống kê χ² có đuôi phải) |
| Tỷ lệ duyệt theo thời gian | Tỷ lệ duyệt ổn định theo mức tham chiếu, biến động chỉ do nhiễu | Tỷ lệ duyệt tăng hoặc giảm so với mức tham chiếu | 0,05 | Hai phía (CUSUM tăng và giảm) |
| DI giới tính tháng t | DI giới tính không thấp hơn ngưỡng theo dõi 0,80 | DI giới tính thấp hơn ngưỡng theo dõi 0,80 | 0,05 | Một phía (đuôi dưới) |

## 1 · PSI dưới H0

- Phân vị 99 của PSI lớn nhất dưới H0: 0.019
- Các tháng bác bỏ H0 ở α đã đăng ký: T3, T4, T5, T6 (đều có p bootstrap = 0.0005 < 0.01; còn T1 có p = 0.1059 và T2 có p = 0.3018 nên không bác bỏ H0)
- Ở n = 800, ngưỡng 0,10 khắt khe hay lỏng so với phân phối không, vì sao: Lỏng hơn rất nhiều so với phân phối không vì phân vị 99 của PSI lớn nhất dưới H0 chỉ là 0.019 (lớn nhất trong 2.000 lần bootstrap cũng chỉ 0.029); quy tắc kinh nghiệm 0.10 không gắn với cỡ mẫu hay mức ý nghĩa α nên bỏ qua các dịch chuyển nhỏ nhưng có ý nghĩa thống kê ở n = 800.
- (Không chấm điểm) Ngưỡng χ² hệ số 1/N có khớp p99 bootstrap không? Vì sao hệ số là 1/N chứ không phải 1/M + 1/N: Khớp hoàn toàn ở cả 4 đặc trưng (0.017, 0.014, 0.017, 0.012 đều trùng p99 bootstrap). Hệ số đúng là 1/N vì phép bootstrap giữ cố định tập kiểm định gốc (M = 977) và chỉ rút mẫu lại cho tháng vận hành (N = 800); hệ số 1/M + 1/N chỉ áp dụng khi cả hai tập đều được rút mẫu ngẫu nhiên độc lập.
- T4 và T6 đều có p bootstrap nhỏ nhất có thể, vậy hai tháng nghiêm trọng như nhau không, vì sao: Không nghiêm trọng như nhau về mức độ trôi dữ liệu đầu vào: p = 0.0005 chỉ phản ánh bằng chứng bác bỏ H0 bị chặn dưới bởi số lần lặp 1/(2000+1), không đo độ lớn. T4 có PSI lớn nhất = 1.286 ở Điểm bài kiểm tra (do đổi bộ đề TD-03, trôi rất mạnh), trong khi T6 có PSI lớn nhất = 0.173 ở Số năm kinh nghiệm (tương đương T3/T5; sự cố thực sự của T6 là đổi ngưỡng 0.58 không phê duyệt chứ không phải trôi đầu vào tăng nặng).

## 2 · Đa kiểm định

- Số báo động chưa hiệu chỉnh / Bonferroni / BH: 6 / 5 / 5 (trên 24 ô)
- Ô bị loại sau hiệu chỉnh: T5 × Loại xe (χ² = 7.0, bậc tự do 2, p = 3.06e-02)
- Vì sao ô đó nhiều khả năng là báo động sai: p = 3.06e-02 chỉ qua được α = 0.05 khi xét riêng, không qua ngưỡng Bonferroni 0.00208 và không qua Benjamini–Hochberg; với 24 phép kiểm, dù cả 24 H0 đều đúng vẫn kỳ vọng 1.2 báo động sai (xác suất ít nhất một báo sai khoảng 0.71). Các ô còn lại có p từ 1.39e-15 trở xuống, khác hẳn về bậc độ lớn; `nhat-ky-thay-doi.csv` cũng không có thay đổi nào về loại xe. Đây là đánh giá xác suất, chưa chứng minh chắc chắn ô này là báo sai.

## 3 · CUSUM

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406 (báo tăng tại Q02421), nối với TD-03 đổi bộ đề kiểm tra
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107 (báo giảm tại Q04116), nối với ngưỡng 0.58 thay cho 0.50 đã duyệt (không có dòng duyệt đổi ngưỡng)
- Báo động không nối được với thay đổi nào trong nhật ký: báo giảm ở T2 tại Q01503 (ước lượng bắt đầu Q01494)
- Giải thích bằng ARL0: với k = 0.5, h = 5, khi quá trình ổn định trung bình khoảng 465 quan sát có một báo động sai ở mỗi phía, nên trên chuỗi 4.800 quyết định, báo sai là chuyện bình thường; 34 lần báo gồm cả báo lặp nên không phải 34 sự cố độc lập. ARL0 là xấp xỉ thiết kế, không chứng minh báo T2 chắc chắn sai; chỉ báo động nối được với thay đổi có thật mới là bằng chứng.

## 4 · Lực kiểm định của DI

- Các tháng có KTC 95% không chứa 0,80: T4 [0.91, 1.00] (nằm trên 0.80) và T6 [0.50, 0.75] (nằm dưới 0.80)
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362, khoảng 4 tháng gộp với khoảng 100 nữ/tháng (α = 0.05 một phía, lực 0.80). Giới hạn: script tính so với H0 DI = 0.91 (mức lúc kiểm định), khác H0 "DI ≥ 0.80" đã đăng ký ở mục 0, và bỏ qua nhiễu tỷ lệ nam nên là cận dưới.
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: báo hằng tháng DI kèm KTC 95%, số hồ sơ và tỷ lệ duyệt từng giới; thêm cửa sổ lũy kế gộp các tháng cùng chế độ dữ liệu (không gộp qua TD-03, TD-04, TD-05 hay lần đổi ngưỡng T6). KTC còn chứa 0.80 nghĩa là chưa đủ bằng chứng, không phải "đạt"; chạm ngưỡng dừng thì dừng và điều tra ngay, không chờ đủ 4 tháng.

## 5 · Monitoring theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 1, 3, 5, 6, 8, 10
- Lý do, mỗi đoạn một câu: [1] Gộp 4.800 quyết định làm loãng trôi theo tháng (PSI lớn nhất từng tháng lên tới 1.286 ở T4). [3] 240 phép kiểm ở α = 0.05 kỳ vọng khoảng 12 báo sai dù không trôi, nên 2 đặc trưng không phải lý do huấn luyện lại. [5] DI T1 có KTC [0.75, 0.99] chồng lên T3 [0.79, 1.00] nên chênh 8 điểm chưa phân biệt được với nhiễu, và không có bằng chứng bản cập nhật gây ra. [6] Đặt ngưỡng sau khi xem đủ số để chỉ một tháng vượt là HARKing. [8] Đầu vào không vượt ngưỡng không chứng minh độ chính xác giữ nguyên (trôi khái niệm, đổi ngưỡng T6; tỷ lệ khớp T6 là 0.66 so với 0.71 ở T1). [10] p = 0.03 không phải bằng chứng mạnh, không đo độ lớn và không qua hiệu chỉnh đa kiểm định.

## 6 · Bài đọc Epic (không chấm điểm)

- Bảng 2×2 (TP, FP, FN, TN): TP = 843, FP = 6128, FN = 1709, TN = 29775
- Độ nhạy / PPV / độ đặc hiệu / số cảnh báo cho một ca thật: 0.330 / 0.121 / 0.829 / khoảng 8.3
- Vì sao nhãn khởi phát theo can thiệp làm AUC phát triển cao hơn: thời điểm khởi phát gắn với hành động của bác sĩ, nên mô hình có thể học dấu vết của việc bác sĩ đã nghi ngờ (rò rỉ nhãn) thay vì dự báo sớm hơn bác sĩ
- Một lý do AUC theo khung giờ bị lệch: người nằm viện lâu đóng góp nhiều khung giờ nên bị tính trọng số lớn hơn, và các khung giờ của cùng một người không độc lập
- Giai đoạn COVID hiện ra ở kiểm định nào: CUSUM trên tỷ lệ cảnh báo (kiểu mục 3) báo ngay; kiểm định phân phối đầu vào (χ², PSI, mục 1–2) cũng có thể báo vì cơ cấu bệnh nhân đổi

## 7 · Epic và COVID (không chấm điểm)

- KTC 95% hiệu tỷ lệ tuần +21 so với −21: tỷ lệ 0.2055 so với 0.0938, hiệu 0.1116, KTC [0.1004, 0.1229], không chứa 0
- Tuần CUSUM báo động: tuần +7 (S = 8.32 > 5; nền 6 tuần đầu p0 = 0.0899, z theo sai số nhị thức, k = 0.5, h = 5), sớm hơn mốc Michigan tạm dừng cảnh báo vào tháng 4/2020
- Bệnh-nhân-ngày không độc lập làm p-value thật lớn hơn hay nhỏ hơn: lớn hơn, vì cỡ mẫu hữu hiệu nhỏ hơn số bệnh-nhân-ngày
- Trôi đầu vào hay trôi khái niệm, kết luận được gì khi chưa có nhãn: là thay đổi dân số bệnh nhân (trôi đầu vào); chưa có nhãn sepsis thì không kết luận được quan hệ đầu vào–nhãn đã đổi hay mô hình "hỏng", nhưng kết luận được gánh cảnh báo đã tăng và cần người xem lại việc dùng cảnh báo

## 8 · Suy luận ngược EEOC (không chấm điểm)

- Quy tắc 4/5 là sàng lọc hay kiểm định: sàng lọc; nó không xét cỡ mẫu (T5 có DI 0.83 nhưng KTC [0.71, 0.96] vẫn chứa 0.80)
- Rủi ro còn lại nếu bỏ báo cáo DI: trách nhiệm disparate impact theo Title VII vẫn còn; NYC Local Law 144 vẫn đòi kiểm toán thiên lệch và công bố impact ratio; EU AI Act vẫn đòi giám sát sau khi đưa ra thị trường với hệ thống tuyển dụng; và thiệt hại cho ứng viên nữ như ở T6 (DI 0.62) không mất đi
- Câu gửi Ủy ban: Giữ DI 0.80 làm ngưỡng sàng lọc nội bộ của CaseCo, luôn đi kèm KTC 95% và cỡ mẫu, vì cơ sở của nó là bảo vệ ứng viên chứ không phải riêng một văn bản liên bang.
