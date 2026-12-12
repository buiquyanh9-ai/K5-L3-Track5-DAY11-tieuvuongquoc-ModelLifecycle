# Bàn giao TV3 · Ngưỡng, giám sát và kiểm định tuần tự

Phạm vi theo `Phan_cong_4_nguoi_Day11_ModelLifecycle.md`: hoàn thành ngưỡng, nhật ký, ghi chép Lab và kết quả Phần B mục 3–4. Theo yêu cầu bổ sung, đã điền phân công TV3, mục INDIVIDUAL trong TEAM và chuẩn bị bài cá nhân tại `ngay-11/ca-nhan/buiquyanh9-ai.md`. Không chỉnh tờ trả lời Phần B, Charter, ca thật hoặc Phần C. Các hành động trong nhật ký là phương án xử lý tình huống mô phỏng, không phải bằng chứng đã thực hiện ngoài thực tế.

## Cho TV2 · Số và mức đã chốt

Nguồn: `ket-qua/theo-doi.md`, `ket-qua/canh-bao.md` sinh từ script gốc.

| Tháng | PSI lớn nhất | Khớp | DI | Lệch duyệt | Mức | Hành động / người quyết |
|---|---:|---:|---:|---:|---|---|
| T1 | 0.01 | 0.71 | 0.91 | 0.05 | BINH_THUONG | TIEP_TUC / CHU_HT |
| T2 | 0.01 | 0.72 | 0.90 | 0.04 | BINH_THUONG | TIEP_TUC / CHU_HT |
| T3 | 0.17 | 0.69 | 0.99 | 0.07 | CANH_BAO | DIEU_TRA / RR_AI |
| T4 | 1.29 | 0.57 | 0.99 | 0.32 | DUNG | TAM_DUNG / CHU_HT |
| T5 | 0.18 | 0.64 | 0.83 | 0.02 | CANH_BAO | DIEU_TRA / RR_AI |
| T6 | 0.17 | 0.66 | 0.62 | 0.14 | DUNG | KHOI_PHUC / CHU_HT |

Ngưỡng cảnh báo/dừng: PSI 0.10/0.25; khớp 0.65/0.60; DI 0.85/0.80; lệch duyệt 0.08/0.15. T4 là lần đầu chạm dừng, ở PSI, khớp và lệch duyệt; T6 dừng do DI, còn lệch duyệt chỉ cảnh báo. CHU_HT tạm dừng trong 24 giờ, RR_AI được yêu cầu dừng, VH xét thủ công và UB_AI quyết định việc đưa vào vận hành/ngừng dùng theo thẩm quyền.

Mục 2 báo cáo TV2 đã khớp các ngưỡng này; TV2 có thể bỏ câu ghi chú chờ đối chiếu khi ghép. Tỷ lệ đảo T1/T4 là 0.29/0.43. Không suy ra trôi khái niệm chỉ từ độ khớp nhân viên; cần nhãn kết quả thật. T5 cần điều tra công bằng theo cơ cấu kinh nghiệm sau TD-05, chưa kết luận nguyên nhân hay vi phạm từ một tỷ số DI.

## Cho TV4 · Đáp án Phần B mục 3

- Điểm bắt đầu ước lượng của thay đổi ở T4 (mã quyết định): Q02406 (báo tăng tại Q02421); nối với TD-03 đổi bộ đề kiểm tra.
- Điểm bắt đầu ước lượng của thay đổi ở T6 (mã quyết định): Q04107 (báo giảm tại Q04116); nối với cột ngưỡng 0.58 thay cho 0.50 đã duyệt, không có dòng duyệt đổi ngưỡng.
- Báo động không nối được với thay đổi nào trong nhật ký: T2, báo giảm tại Q01503, điểm bắt đầu ước lượng Q01494. Chưa có thay đổi đối ứng trong nhật ký; coi là báo động cần kiểm tra, có thể do nhiễu.
- Giải thích bằng ARL0: hướng dẫn bài cho ARL0 xấp xỉ 465 quan sát mỗi phía với k = 0.5 và h = 5; trên 4800 quyết định, báo sai có thể xuất hiện ngay cả khi ổn định. Đây là xấp xỉ thiết kế, không phải xác suất hậu nghiệm rằng báo T2 là sai; không coi 34 lần báo (gồm báo lặp) là 34 sự cố độc lập. Script dùng chuỗi Bernoulli chuẩn hóa nên cần hiệu chuẩn bằng mô phỏng nếu dùng thực tế.

Nguồn số: `ket-qua/phan-b-cusum.md`; ARL0 lấy từ hướng dẫn `ngay-11/lab-11-phan-b/README.md`. Điểm bắt đầu chỉ là ước lượng từ CUSUM, không phải thời điểm thay đổi cấu hình đã xác minh. T3 giảm nối TD-02; T5 giảm có thể nối TD-04/TD-05, cần điều tra để phân biệt tác động quy đổi điểm với thay đổi cơ cấu.

## Cho TV4 · Đáp án Phần B mục 4

- Các tháng có KTC 95% không chứa 0,80: T4 [0.91, 1.00] và T6 [0.50, 0.75]. Chỉ T6 có cả khoảng nằm dưới 0.80; T4 nằm trên. T1 [0.75, 0.99], T2 [0.78, 0.99], T3 [0.79, 1.00], T5 [0.71, 0.96] đều chứa 0.80.
- Số ứng viên nữ cần để phát hiện DI = 0,80: 362, xấp xỉ 4 tháng nếu khoảng 100 nữ/tháng, với α = 0.05 một phía và lực 0.80 theo bảng script. Bảng so với H0 DI = 0.91, lấy p_nam = 0.59 từ T1–T2, bỏ qua nhiễu tỷ lệ nam nên là cận dưới; không phải cỡ mẫu để bác bỏ H0 DI ≥ 0.80 khi DI thật đúng bằng 0.80.
- Nhóm đề xuất giám sát DI thế nào cho Ủy ban: báo hằng tháng DI cùng KTC, số hồ sơ và tỷ lệ duyệt từng giới; bổ sung cửa sổ lũy kế hoặc gộp mẫu cùng chế độ dữ liệu để đủ lực kiểm định. Không gộp mù qua TD-03/TD-04/TD-05 hoặc đổi ngưỡng T6 vì có thể che mất thay đổi; theo dõi riêng từng chế độ và cơ cấu kinh nghiệm. KTC chứa 0.80 là chưa đủ bằng chứng, không chứng minh an toàn; khi chạm ngưỡng dừng vẫn bảo vệ ứng viên và điều tra ngay, không chờ đủ bốn tháng.

Nguồn: `ket-qua/phan-b-co-mau.md` (2000 lần bootstrap phân tầng, hạt giống 11). **Giới hạn cần giữ khi ghép:** mục 0 đã đăng ký H0 DI ≥ 0.80, nhưng tính cỡ mẫu của script dùng H0 DI = 0.91; KTC xuất ra là hai phía 95%. Không sửa hồi tố mục 0, không trình bày bảng cỡ mẫu này như kiểm định đúng giả thuyết một phía đã đăng ký.

## Kiểm tra và phần còn lại

- `python scripts/kiem_nguong.py --du`: không còn lỗi hình thức.
- `python scripts/kiem_vong_doi.py`: chỉ còn 5 lỗi mục 6 ca thật thuộc bàn giao TV4 → TV2; phần nhật ký và ngưỡng không báo lỗi.
- `python scripts/tai_hien.py --thang T6`: đối chiếu 800 quyết định dùng ngưỡng khác phê duyệt; 84 đề xuất đổi gồm 36 nữ và 48 nam; nhân viên vẫn duyệt 44 hồ sơ. Script trả dấu lỗi để thể hiện sự cố dữ liệu mô phỏng.
- TV4 ghép mục 3–4 vào tờ trả lời, hoàn thiện phần sở hữu và QA toàn dự án. TEAM đã bổ sung phần TV3; các vai còn trống cần thành viên thực tế xác nhận. Không commit/push các thay đổi đang có sẵn trong workspace.
