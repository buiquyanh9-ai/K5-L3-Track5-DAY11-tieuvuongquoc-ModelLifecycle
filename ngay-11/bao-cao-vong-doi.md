# Báo cáo vòng đời DriverFast 2.0 · Lab 11

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/`. Mã viết hoa chép đúng. Chạy `python3 scripts/kiem_vong_doi.py`.

## 1. Sổ đăng ký mô hình

- Phiên bản đang vận hành và 8 ký tự đầu của mã băm mô hình: DriverFast 2.0 (`v2`, trạng thái `VAN_HANH`), 8 ký tự đầu mã băm mô hình là `2d8267ed` (mô phỏng trên fixture 4 đặc trưng của Ngày 11 gồm thêm `nam_kinh_nghiem`, khác bản v2 3 đặc trưng ở Ngày 10).
- Lần chuyển giai đoạn bị cổng từ chối, và vì sao: Bước 2 chuyển `PHAT_TRIEN->VAN_HANH` do `NHOM_PT` tự gửi kèm `EV-KD` bị cổng `TU_CHOI` vì ba lý do: nhảy cóc giai đoạn (đang ở `PHAT_TRIEN` phải qua `KIEM_DINH` trước), vi phạm phân tách nhiệm vụ (`NHOM_PT` không được tự duyệt mô hình của mình), và thiếu bằng chứng `EV-CN`, `EV-GS`.
- Ai duyệt đưa vào vận hành, dựa trên bằng chứng nào: `UB_AI` (Ủy ban Quản trị AI) duyệt chuyển `KIEM_DINH->VAN_HANH` ở bước 4 dựa trên bằng chứng `EV-CN`, `EV-GS`, `EV-KD`, `EV-NK` (sau khi `CHU_HT` chuyển sang `KIEM_DINH` với `EV-CB`, `EV-DS`, `EV-MC`).

## 2. Sáu tháng giám sát

- Tháng đầu tiên chạm ngưỡng dừng, và chỉ số nào: T4 — chạm ngưỡng dừng (`DUNG`) ở cả ba chỉ số theo `ngay-11/nguong.csv`: `PSI_DAU_VAO` (`1.29` ≥ `0.25` tại đặc trưng điểm bài kiểm tra), `TY_LE_KHOP` (`0.57` ≤ `0.60`) và `LECH_TY_LE_DUYET` (`0.32` ≥ `0.15`, tỷ lệ duyệt `0.87` so với mốc `0.55`); `CHU_HT` tạm dừng trong 24 giờ và chuyển `VH` xét thủ công.
- Tháng 4: nguyên nhân tìm thấy trong nhật ký thay đổi (ghi mã TD-..): `TD-03` (`DU_LIEU_NGUON`) — Phòng Đào tạo đổi bộ đề bài kiểm tra lái xe và luật sang đề B (Trưởng phòng Đào tạo duyệt, không báo cho chủ mô hình), khiến phân phối điểm bài kiểm tra dịch chuyển mạnh (`PSI = 1.29`), tỷ lệ đề xuất duyệt tăng vọt lên `0.87` và tỷ lệ khớp với nhân viên giảm xuống `0.57`.
- Tháng 5: nhóm nào bị ảnh hưởng, con số nào cho thấy: Nhóm ứng viên nữ bị ảnh hưởng sau chiến dịch hợp tác với Hội Nữ lái xe (`TD-05`, không báo cho chủ mô hình): số ứng viên nữ tăng lên `283` người, tỷ lệ ứng viên nữ mới vào nghề (≤ 2 năm kinh nghiệm) tăng vọt lên `0.77` (nam chỉ `0.20`), kéo tỷ lệ đề xuất duyệt của nữ xuống `0.47` (nam `0.56`) và `DI_GIOI_TINH` giảm xuống `0.83` (chạm mức `CANH_BAO` ≤ `0.85`, KTC 95% `[0.71, 0.96]` vẫn chứa `0.80` nên `RR_AI` mở điều tra theo cơ cấu kinh nghiệm thay vì kết luận vi phạm ngay).

## 3. Điều tra tháng 6

- So với tháng 5, đầu vào có trôi thêm không (PSI hai tháng): Không trôi thêm — PSI lớn nhất của T5 là `0.18` và T6 là `0.17` (đều ở đặc trưng số năm kinh nghiệm), gần như đi ngang nên trôi đầu vào không giải thích được mức giảm tỷ lệ duyệt và DI ở T6.
- Nguyên nhân tìm thấy bằng `tai_hien.py --thang T6`: `THAY_DOI_KHONG_DUYET` — toàn bộ `800` quyết định tháng T6 dùng ngưỡng `0.58` thay vì ngưỡng được duyệt `0.50`, và `du-lieu/nhat-ky-thay-doi.csv` không có dòng nào phê duyệt đổi ngưỡng (ví dụ quyết định `Q04002` có điểm `0.5534` bị đề xuất `TU_CHOI` ở ngưỡng `0.58` thay vì `DUYET` ở ngưỡng `0.50`).
- Số hồ sơ bị đề xuất khác đi, và nhóm nào chịu nhiều hơn: `84` hồ sơ bị đề xuất khác đi (`36` nữ, `48` nam; trong đó nhân viên vẫn đảo và duyệt `44` hồ sơ). Về số tuyệt đối nam nhiều hơn (`48` so với `36`), nhưng tính theo tỷ lệ trên từng nhóm thì ứng viên nữ chịu tác động nặng hơn (`36/268 = 13.4%` nữ so với `48/532 = 9.0%` nam), làm `DI_GIOI_TINH` tụt xuống `0.62`.
- Thay đổi này lẽ ra phải qua ai, và phải ghi ở đâu: Thay đổi ngưỡng của hệ thống cấp 3 phải do `CHU_HT` đề xuất, qua kiểm định/đánh giá của `KD` và `RR_AI`, được `UB_AI` phê duyệt (không do `NHOM_PT` hay IT tự chỉnh), và phải ghi đầy đủ trong `du-lieu/nhat-ky-thay-doi.csv` (loại `NGUONG`, báo cho chủ mô hình) cùng hồ sơ kiểm soát thay đổi gắn với sổ đăng ký mô hình.

## 4. Giám sát của con người

- Kiểu giám sát (TRONG_VONG hoặc TREN_VONG) và vì sao: TRONG_VONG vì DriverFast 2.0 hỗ trợ quyết định tuyển dụng (hệ thống rủi ro cao cấp 3) tác động trực tiếp đến cơ hội nghề nghiệp của từng ứng viên; mỗi hồ sơ cần nhân viên xem đề xuất kèm giới hạn mô hình để ra quyết định cuối và ngăn thiên lệch tự động hóa.
- Ai được đảo một đề xuất của mô hình: `VH` (Nhân viên tuyển dụng — người trong vòng quyết định) có quyền xem đề xuất của mô hình, đảo đề xuất và quyết định cuối cùng cho từng hồ sơ.
- Ai được dừng mô hình, trong bao lâu kể từ khi chạm ngưỡng dừng: `CHU_HT` (Trưởng phòng Tuyển dụng tài xế) có quyền tạm dừng ngay, `RR_AI` (Trưởng phòng Rủi ro AI) có quyền yêu cầu tạm dừng và `UB_AI` quyết định dừng/ngừng dùng; thực hiện tạm dừng hoặc khôi phục trong vòng `24` giờ kể từ khi chạm ngưỡng dừng.
- Tỷ lệ đảo đề xuất tháng 1 và tháng 4, và nó cho biết gì: Tháng 1 là `0.29` và tháng 4 là `0.43`; ở tháng 1 nhân viên duy trì mức phản biện ổn định (không đóng dấu tự động cho máy), còn bước nhảy lên `0.43` ở tháng 4 là tín hiệu sớm cho thấy mô hình đang lệch mạnh khỏi đánh giá thực tế do bộ đề mới `TD-03` (tuy nhiên không suy ra trôi khái niệm chỉ từ tỷ lệ khớp/đảo của nhân viên khi chưa có nhãn kết quả thật).
- Tiêu chí huấn luyện lại và tiêu chí ngừng dùng: Chỉ huấn luyện lại khi đã xác định rõ nguyên nhân gốc rễ, trôi dữ liệu/khái niệm kéo dài và có đủ nhãn kết quả thật mới (không huấn luyện lại mù quáng ở T4 hay T6), phiên bản mới phải đi lại từ cổng G2–G4. Ngừng dùng (do `UB_AI` quyết định) khi mục đích nghiệp vụ không còn, dữ liệu không còn được phép dùng, hoặc không thể khắc phục sai lệch hiệu năng/công bằng về trong ngưỡng cho phép.

## 5. Đề xuất cho Ủy ban

- Đề xuất (TIEP_TUC, TIEP_TUC_CO_DIEU_KIEN, TAM_DUNG hoặc KHOI_PHUC): KHOI_PHUC
- Ba việc phải làm, mỗi việc có người chịu và hạn: (1) `CHU_HT` khôi phục ngay ngưỡng duyệt về `0.50` đã được phê duyệt, chuyển `VH` xét thủ công trong lúc kiểm tra và rà soát lại `84` hồ sơ T6 bị ảnh hưởng (hạn: `24` giờ); (2) `RR_AI` và `KT_NB` điều tra lỗ hổng kiểm soát thay đổi ở T6 và thiết lập hợp đồng dữ liệu bắt buộc báo trước cho thay đổi nguồn như `TD-03`, `TD-05` (hạn: `5` ngày làm việc); (3) `CHU_HT` và `KD` đánh giá lại công bằng giới (theo dõi DI kèm KTC 95% và gộp mẫu cùng chế độ dữ liệu, không gộp mù qua các thay đổi nguồn sau `TD-05`) để báo cáo `UB_AI` tại kỳ rà soát G5 trước mọi cập nhật tiếp theo (hạn: `15` ngày làm việc).

## 6. Đối chiếu ca thật

> Đọc `ngay-11/ca-that.md` và nguồn gốc trong đó. Số lấy từ văn bản gốc (lệnh SEC, báo cáo NYDFS, SR 11-7), không lấy từ báo chí.


- Knight Capital: loại sự cố theo mã của lab, và tháng DriverFast giống nhất: `THAY_DOI_KHONG_DUYET`, giống T6 (một thay đổi đưa vào vận hành ngoài kiểm soát: ở Knight là triển khai sót một máy chủ làm mã Power Peg cũ chạy lại, ở DriverFast là ngưỡng `0.58` chưa ai duyệt)
- Knight Capital: số email cảnh báo gửi trước giờ mở cửa, và vì sao không ai dừng hệ thống: `97` email tự động nhắc tới lỗi "Power Peg disabled"; email không được thiết kế là cảnh báo hệ thống có người chịu và hành động, người nhận thường không xem, nên không ai coi đó là lệnh dừng
- Apple Card: số hồ sơ NYDFS phân tích, và kết luận (VI_PHAM hoặc KHONG_VI_PHAM): gần `400.000` người nộp đơn ở New York; `KHONG_VI_PHAM` luật cho vay công bằng (một khiếu nại lan truyền mạnh không phải bằng chứng thống kê)
- SR 11-7: ba thành phần của thẩm định mô hình: (1) đánh giá tính hợp lý về khái niệm; (2) giám sát liên tục, gồm kiểm tra quy trình và so chuẩn; (3) phân tích kết quả, gồm kiểm định ngược. Theo `du-lieu/tom-tat-vong-doi-mo-hinh.md`, SR 11-7 đã được thay bằng SR 26-2 năm 2026
- SR 11-7: chỉ số nào trong `nguong.csv` đóng vai phân tích kết quả, và giới hạn của nó khi nhãn về muộn: `TY_LE_KHOP`, gần nhất vì so đề xuất với một "kết quả"; nhưng kết quả đó là quyết định cuối của nhân viên (đã nhìn thấy đề xuất), không phải năng lực lái xe thật. Khi nhãn thật về muộn hàng tháng thì không kiểm định ngược kịp, nên phải dựa vào chỉ số thay thế (PSI, lệch tỷ lệ duyệt) và không kết luận trôi khái niệm chỉ từ tỷ lệ khớp
