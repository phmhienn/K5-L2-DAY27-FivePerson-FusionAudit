# Báo cáo cá nhân — Đặng Minh Huy · 2A202603162

## 1. Thông tin thành viên

- Họ tên — Đặng Minh Huy
- MSSV — 2A202603162
- Email — huyd26566@gmail.com
- Vai trò — P2, chạy bộ kiểm tra và xuất bảng kết quả.

## 2. Phần việc và bằng chứng

- Xuất bảng cờ sequence 01–04 với số cờ lần lượt là 2, 0, 4 và 2. Lập bảng đúng/sai ban đầu tại mốc `lock-d27`. [Cờ seq01](../../ket-qua/flags_01.csv) · [Cờ seq02](../../ket-qua/flags_02.csv) · [Cờ seq03](../../ket-qua/flags_03.csv) · [Cờ seq04](../../ket-qua/flags_04.csv)
- Đối chiếu ngưỡng tốc độ xe con **50 m/s**. Cờ `implied_speed` ở seq03, cam01, track 4 và 6, bước chuyển frame 11–12, ghi khoảng 84 m/s. Nhật ký P3 xác nhận hai cờ thuộc cùng một sự kiện đổi ID. [Ngưỡng](../../ket-qua/thresholds.yaml) · [Nhật ký](../../ket-qua/audit_log.csv)
- Bảng tại thời điểm khóa ghi 4/8 cờ đúng. Kết quả sau khi P3 bổ sung bằng chứng và P4 đồng bộ là 8/8 cờ đúng. Seq02 có 0 cờ và vẫn Hold để hoàn tất kiểm mẫu ảnh. [Bảng kiểm định](../../ket-qua/check_report.md) · [QC6](../../ket-qua/qc6.csv)
- Cả xe đỗ và xe chạy cùng lệch ở seq01/cam03, phù hợp calibration. Ở seq03/cam05, trung vị chênh xe chạy−xe đỗ theo frame là 9,7 px, vượt ngưỡng 6 px và phù hợp lệch đồng bộ. [Bảng kiểm định](../../ket-qua/check_report.md)
- Sau mốc khóa, bộ kiểm tra xuất 3 cờ tự động cho sequence 05. Tôi đã mở ảnh trên CVAT và xác nhận **3/3 cờ đúng**: hình chiếu cam01 lệch từ frame 12 đến 19 (calibration 0,75° > 0,5°) và hai cuboid track 3, 8 đổi vị trí cho nhau ở frame 14–15 (hoán đổi ID). Nhật ký ghi 2 lượt (dòng 10–11, reviewer P2). [Kết quả holdout](../../ket-qua/flags_holdout.csv)

## 3. Exit ticket

1. Nhiều khả năng lệch thời gian giữa ảnh và LiDAR. Dùng mã `SNS`, hoặc `PRC` nếu ghép sai timestamp trong xử lý.
2. Để kiểm tra bộ ngưỡng đã khóa trên sequence mới và tránh chỉnh ngưỡng theo kết quả sequence 05.
3. Có thể do đổi ID giữa hai xe hoặc tâm hộp bị đặt sai. Mở frame có bước nhảy trên camera thấy rõ nhất. Hộp trùng xe khác là dấu hiệu đổi ID. Hộp lệch khỏi xe và cụm điểm LiDAR của xe đó là dấu hiệu sai tâm.
