# TEAM · Track 5 · Day 11

- **Tên nhóm** tieuvuongquoc
- **Lớp** L3 - Track 5
- **Nhóm đọc chéo ma trận kiểm soát của chúng tôi** TreDL

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 11 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | nguyenhung1901 | | | TV1: Chu trình 1, cổng G1–G5, đăng ký DriverFast 2.0 và thử cổng từ chối, ma trận kiểm soát 8 dòng, điều phối và tổng hợp kết quả |
| 2 | hoangngochieu10012000 | | | TV2: Chu trình 2 (tái hiện V1–V8), điều tra T6, báo cáo vòng đời mục 1–5 (chốt mục 6 khi nhận ca thật từ TV4), Phần B mục 1 (PSI bootstrap) |
| 3 | buiquyanh9-ai | | | TV3: Chu trình 3 (bốn ngưỡng); theo dõi và áp ngưỡng sáu tháng; nhật ký giám sát và ghi chép Lab; Phần B mục 3 CUSUM và mục 4 lực kiểm định DI; bàn giao số liệu cho TV2/TV4 |
| 4 | ninhtrinhdev | | | TV4: Phần B mục 2–8 (ghép mục 3–4 từ bàn giao TV3), ghi nhận và phân tích ca thật mục 6, Charter (kế thừa Ngày 10 và bổ sung mục Vòng đời mô hình), Phần C và soát bài |

## Vai trong ba chu trình và Lab 11

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-11/lab-11.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Cổng và bằng chứng | nguyenhung1901 | hoangngochieu10012000 | buiquyanh9-ai |
| Chu trình 2 · Tái hiện quyết định | hoangngochieu10012000 | buiquyanh9-ai | ninhtrinhdev |
| Chu trình 3 · Ngưỡng | buiquyanh9-ai | ninhtrinhdev | nguyenhung1901 |
| Lab 11 | ninhtrinhdev | nguyenhung1901 | hoangngochieu10012000 |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @nguyenhung1901

- Việc đã làm: Hoàn thành G1–G5 trong `ngay-11/cong-phe-duyet.csv`, thực hiện huấn luyện và đăng ký DriverFast 2.0, kiểm tra một lần chuyển cổng bị từ chối trước khi đưa mô hình qua kiểm định và vận hành. Điền ma trận tám kiểm soát trong `capstone/khung-ai/ma-tran-kiem-soat.csv` và chuẩn bị tài liệu bàn giao cho nhóm.
- Điều học được: Phải tách người xây mô hình, người kiểm định và người phê duyệt. Mã băm, bằng chứng, trạng thái cùng lịch sử từ chối phải được giữ để kiểm toán. Mô hình qua cổng không có nghĩa kết quả kiểm định còn đúng mãi, nên cần giám sát và quyền dừng rõ ràng.

### @hoangngochieu10012000

- Việc đã làm: Hoàn thành bảng tái hiện quyết định V1–V8 trong `ngay-11/tai-hien.csv`, chạy điều tra tháng 6 bằng `scripts/tai_hien.py`, viết mục 1–5 trong `ngay-11/bao-cao-vong-doi.md`, chạy bootstrap PSI dưới H0 (`ket-qua/phan-b-psi-null.md`) và điền mục 1 Phần B trong `ngay-11/lab-11-phan-b/tra-loi.md`.
- Điều học được: Để tái hiện một quyết định cũ phải giữ đúng phiên bản mô hình, code đặc trưng, dữ liệu đầu vào và ngưỡng tại thời điểm chấm; ngoài ra, p-value nhỏ dưới H0 không đồng nghĩa với độ lớn trôi nghiêm trọng như nhau, và bất thường đầu ra khi đầu vào không đổi phải tra vết kiểm toán trước khi kết luận trôi.

### @buiquyanh9-ai

- Việc đã làm: Đặt bốn ngưỡng trong `ngay-11/nguong.csv`, chạy theo dõi và áp ngưỡng sáu tháng, điền `ngay-11/nhat-ky-giam-sat.csv` và `ngay-11/lab-11.md`; chạy CUSUM và bootstrap DI (Phần B mục 3–4) sau commit đăng ký trước, bàn giao số liệu cho TV2/TV4.
- Điều học được: Tỷ lệ duyệt đổi khi đầu vào không đổi thì phải kiểm tra cấu hình và nhật ký thay đổi trước khi nghĩ tới trôi; DI chỉ có ý nghĩa khi đi cùng cỡ mẫu và khoảng tin cậy.

### @ninhtrinhdev

- Việc đã làm: Phần B mục 2–8 (ghép mục 3–4 từ bàn giao TV3), ghi nhận và phân tích ca thật mục 6, Charter (kế thừa Ngày 10 và bổ sung mục Vòng đời mô hình), Phần C và soát bài.
- Điều học được: Một chỉ số vượt ngưỡng chưa đủ để kết luận hệ thống có vấn đề. Cần xem xét số lượng phép kiểm định, cỡ mẫu, khoảng tin cậy và đối chiếu với những thay đổi thực tế trong hệ thống trước khi đưa ra quyết định. Đồng thời, ngưỡng đánh giá cần được xác định trước khi quan sát kết quả để tránh lựa chọn tiêu chí theo hướng có lợi cho kết luận.
