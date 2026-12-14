# Báo cáo cá nhân — Võ Nguyễn Thành Phát · 2A202603195

## 1. Thông tin thành viên

- Họ tên — Võ Nguyễn Thành Phát
- MSSV — 2A202603195
- Email — vonguyenthanhphat2905@gmail.com
- Vai trò — P3, phụ trách nhật ký và quỹ lượt mở ảnh.

## 2. Phần việc và bằng chứng

- Ghi **8/30 lượt mở ảnh** trong nhật ký, gồm 2 lượt ở seq01, 4 lượt ở seq03 và 2 lượt ở seq04. Hai dòng có hai ID ghi bằng dấu `|` là hai track quan sát trên cùng một ảnh. [Nhật ký](../../ket-qua/audit_log.csv)
- Xác nhận `size_drift` tại seq01, cam01, track 3, frame 10–19. Chiều dài tăng từ 4,352 m lên 5,440 m, tức 25%, trong khi chiều rộng và chiều cao giữ nguyên. [Nhật ký](../../ket-qua/audit_log.csv) · [Cờ seq01](../../ket-qua/flags_01.csv)
- Cập nhật nhận định về `no_support` tại seq04, cam01, track 90, frame 4–11. Sau khi lọc điểm mặt đường, cả 8 frame còn 0 điểm, dưới ngưỡng 10 điểm trong ít nhất 3 frame. Xác nhận cờ thiếu điểm và giữ Hold về nguyên nhân. [Nhật ký](../../ket-qua/audit_log.csv) · [Ngưỡng](../../ket-qua/thresholds.yaml) · [Quyết định](../../ket-qua/decision.md)
- Phân biệt hai họ lỗi bằng mẫu ảnh. Ở seq01/cam03/frame 8, xe đỗ và xe chạy cùng lệch 19,0/21,3 px, phù hợp calibration. Ở seq03/cam05/frame 0, xe đỗ lệch 4,4 px và xe chạy lệch 9,6 px, phù hợp lệch đồng bộ khi đối chiếu với kết quả toàn đoạn. [Nhật ký](../../ket-qua/audit_log.csv) · [Bảng kiểm định](../../ket-qua/check_report.md)

## 3. Exit ticket

1. Nghi lệch thời gian giữa camera và LiDAR. Mã `SNS`, hoặc `PRC` nếu bước đồng bộ của quy trình xử lý sai.
2. Để tránh dùng kết quả sequence 05 chỉnh ngưỡng và giữ được giá trị kiểm tra độc lập của sequence này.
3. Có thể do nhầm ID hoặc tâm cuboid đặt sai. Mở frame ngay sau bước nhảy. Hộp ôm một xe khác gợi ý nhầm ID, còn hộp lệch khỏi xe đang theo dõi và cụm điểm LiDAR gợi ý sai tâm.
