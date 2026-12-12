# Tờ trả lời Lab 11 · Phần C (thưởng, tối đa +10)

> Thay mỗi `…`. Giữ nguyên chữ trước dấu `:`. Số lấy từ `ket-qua/phan-c-*.md`, giữ đúng 3 chữ số thập phân.

## 1 · CBPE

- Tháng CBPE ước lượng lệch nhất: T4 (chênh +0.214)
- Độ chính xác ước lượng và thật của tháng đó: ước lượng 0.780, thật 0.566
- Giả định CBPE bị vi phạm và thay đổi nào trong nhật ký gây ra: quan hệ giữa điểm và nhãn không còn như tham chiếu (trôi khái niệm, dữ liệu rơi vào vùng mới) do TD-03 đổi bộ đề bài kiểm tra sang đề B
- CBPE có bắt được thay đổi ngưỡng T6 không, vì sao: không; T6 ước lượng 0.698, thật 0.664 (chênh +0.034), vì CBPE chỉ tính độ đúng kỳ vọng của đề xuất theo ngưỡng đang chạy, không so ngưỡng đó với ngưỡng đã duyệt

## 2 · Conformal

- q̂: 0.6767
- Tháng độ phủ thấp nhất và độ phủ: T4, 0.741
- Nhóm giới có độ phủ thấp hơn ngay cả ở T1: Nữ (0.848 so với Nam 0.911)
- Vì sao bảo đảm 90% không còn đúng ở tháng đó: bảo đảm chỉ đúng khi dữ liệu mới hoán đổi được với dữ liệu hiệu chuẩn T1; TD-03 đổi đề làm điểm bài kiểm tra đổi phân phối và đổi ý nghĩa
- Tín hiệu nào của conformal có ngay khi chưa có nhãn: số ca tập hai nhãn phải chuyển người; lưu ý ở T4 số này giảm còn 257 (T1: 379) dù độ phủ rơi, nên mô hình "tự tin" hơn đúng lúc nó sai nhiều hơn

## 3 · Ký số

- Tháng bị từ chối chạy: T6 (ngưỡng 0.58 khác ngưỡng đã ký 0.50)
- Số quyết định bị lật: 84
- Sửa ngưỡng trong file chữ ký thì kết quả là gì: đã thử đổi 0.50 thành 0.58: chữ ký báo SAI (tuyên bố bị sửa sau khi ký) và cả sáu tháng bị TỪ CHỐI chạy; sau đó xóa file và ký lại để khôi phục
- Một điểm OMS/Sigstore thật mạnh hơn HMAC của lab: ký bằng khóa bất đối xứng hoặc chứng thư ngắn hạn gắn danh tính và ghi nhật ký minh bạch (Rekor), nên người kiểm không cần giữ khóa bí mật chung và không tự giả được chữ ký

## 4 · Đề xuất cho Ủy ban

- Kết hợp ba kỹ thuật vào quy trình giám sát thế nào, mỗi kỹ thuật nói rõ giới hạn: (1) Ký số chặn trước khi nạp mọi cấu hình khác bản UB_AI đã duyệt; giới hạn: không phát hiện dữ liệu đầu vào đổi, và chỉ mạnh bằng cách giữ khóa. (2) Conformal chuyển ca tập hai nhãn cho VH và đo độ phủ theo giới khi nhãn về; giới hạn: mất bảo đảm khi dữ liệu không còn hoán đổi được, và bảo đảm chỉ là trung bình chung. (3) CBPE ước lượng độ chính xác trong lúc chờ nhãn; giới hạn: báo yên khi có trôi khái niệm (T4). Cả ba chỉ bổ sung, không thay PSI, tỷ lệ khớp, DI, lệch tỷ lệ duyệt và nhật ký thay đổi.
