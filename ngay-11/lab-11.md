# Ghi chép Lab 11

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Tháng 3 và tháng 4 đều có PSI cao. Vì sao nhóm xử lý hai tháng khác nhau: T3 có PSI 0.17 do cơ cấu kinh nghiệm thay đổi sau TD-02; khớp 0.69 và DI 0.99 nên điều tra ở mức CANH_BAO. T4 có PSI 1.29 do TD-03 đổi đề kiểm tra; khớp 0.57 và lệch duyệt 0.32 cùng chạm DUNG nên CHU_HT tạm dừng trong 24 giờ và chuyển VH xét thủ công. Đây là quyết định đề xuất trên dữ liệu mô phỏng; nhật ký không chứng minh nhóm đã thực sự dừng hệ thống ở quá khứ.
- Tháng 6 không có biểu đồ trôi nào giải thích được tỷ lệ duyệt giảm. Điều gì trong vết kiểm toán đã giải thích, và nếu không có sổ đăng ký thì sao: PSI T5/T6 là 0.18/0.17 nhưng ngưỡng T6 thành 0.58 thay vì 0.50 được duyệt ở TD-01; không có thay đổi ngưỡng tương ứng được phê duyệt. Kết quả tái hiện T6 của TV2 ghi 84 đề xuất đổi (36 nữ; 48 nam); DI còn 0.62 nên CHU_HT phải tạm dừng và khôi phục cấu hình đã duyệt trong 24 giờ. Thiếu sổ đăng ký và vết cấu hình sẽ khó đối chiếu đúng phiên bản đã duyệt và phân biệt lỗi thay đổi với trôi dữ liệu.
- Một ngưỡng nhóm đặt ở chu trình 3 mà sau Lab nhóm muốn sửa, và vì sao: Nhóm muốn bổ sung điều kiện cỡ mẫu và KTC cho cảnh báo DI 0.85: T5 có DI 0.83 nhưng KTC 95% [0.71; 0.96] còn chứa 0.80, nên cần điều tra thay vì khẳng định vi phạm công bằng. T6 có DI 0.62 và KTC [0.50; 0.75] cho tín hiệu mạnh hơn; vẫn giữ ngưỡng dừng 0.80 để bảo vệ ứng viên trong lúc điều tra. Đây là đề xuất cải tiến cho kỳ sau; không đổi ngưỡng hiện tại theo kết quả vừa xem và không sửa mức tháng bằng tay.

## Nguồn đã kiểm lại

- `du-lieu/ba-bieu-do.md`, `du-lieu/vai-tro.csv`: mốc khớp 0.69; DI 0.91 và quyền CHU_HT/RR_AI/UB_AI. Ngưỡng vận hành do TV3 đề xuất: PSI 0.10/0.25; khớp 0.65/0.60; DI 0.85/0.80; lệch duyệt 0.08/0.15. Đây là ngưỡng quản trị mô phỏng; khớp với nhân viên không phải nhãn kết quả thật và không đủ để kết luận trôi khái niệm.
- `python scripts/theo_doi.py` → `ket-qua/theo-doi.csv`, `ket-qua/theo-doi.md`; `python scripts/ap_nguong.py` → `ket-qua/canh-bao.md`: kiểm lại đủ bốn chỉ số và sáu mức BINH_THUONG/BINH_THUONG/CANH_BAO/DUNG/CANH_BAO/DUNG; dùng giá trị chưa làm tròn khi áp ngưỡng.
- `du-lieu/nhat-ky-thay-doi.csv`: TD-01 ngưỡng 0.50; TD-02 cơ cấu kinh nghiệm; TD-03 đổi đề; TD-04 quy đổi điểm; TD-05 chiến dịch nữ lái xe. Kết quả tái hiện T6 được TV2 bàn giao trong `ngay-11/bao-cao-vong-doi.md`; đối chiếu lại bằng `python scripts/tai_hien.py --thang T6`.
- Đăng ký trước: commit `c60d5a1` có mục 0 trước commit `89ea414` chứa kết quả PSI. TV3 chỉ chạy `python scripts/kiem_dinh.py cusum` và `python scripts/kiem_dinh.py co-mau` sau mốc đó; đầu ra lần lượt ở `ket-qua/phan-b-cusum.md`, `ket-qua/phan-b-co-mau.md` (hạt giống 11; 2000 bootstrap cho DI).
- Hạn chế Phần B: mục 0 đăng ký DI theo H0 ngưỡng 0.80 nhưng script cỡ mẫu dùng H0 DI = 0.91; không sửa hồi tố đăng ký trước. KTC 95% bootstrap là hai phía; bảng cỡ mẫu là kiểm định một phía với lực 0.80 và bỏ qua nhiễu tỷ lệ nam. Chi tiết và đáp án chờ TV4 ghép nằm trong `ngay-11/ban-giao-tv3.md`.

## Phần TV4

- Phần B mục 2–8 và Phần C: số lấy từ `ket-qua/phan-b-*.md`, `ket-qua/phan-c-*.md`; `python scripts/kiem_dinh.py da-kiem` và `python scripts/nang_cao.py tat-ca` chạy sau mốc đăng ký trước. Mục 6–7 Phần B tính từ số trong README Phần B và `du-lieu/epic-covid-canh-bao.csv`.
- Mục 6 báo cáo (ca thật): `97` email trước 9:30 và việc người nhận thường không xem khớp lệnh SEC (trang 6 file PDF, https://www.sec.gov/litigation/admin/2013/34-70694.pdf). Gần `400.000` hồ sơ New York và kết luận không có bằng chứng vi phạm khớp báo cáo NYDFS (trang 7 file PDF, https://www.dfs.ny.gov/system/files/documents/2021/03/rpt_202103_apple_card_investigation.pdf). Ba thành phần SR 11-7 khớp theo trích đoạn của công cụ tìm kiếm, **chưa mở được toàn văn**: trang SR 11-7 trên federalreserve.gov trả 404, văn bản đã được thay bằng SR 26-2 ngày 17/4/2026 (https://www.federalreserve.gov/supervisionreg/srletters/SR2602.htm).
- Charter: các mục Ngày 2–10 chép từ Charter Ngày 10 trong bộ tài liệu nền (tiêu đề ghi "Nhóm 3sum"); đường dẫn tương đối của fork cũ đổi thành chữ thường vì file không có trong repo này.
