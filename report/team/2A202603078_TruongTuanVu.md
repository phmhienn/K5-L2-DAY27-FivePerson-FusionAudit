# Báo cáo cá nhân — Trương Tuấn Vũ · 2A202603078

## 1. Thông tin thành viên

- Họ tên — Trương Tuấn Vũ
- MSSV — 2A202603078
- Email — tvu562005@gmail.com
- Vai trò — P5, điều phối, tổng hợp báo cáo nhóm và chuẩn bị 5 slide.

## 2. Phần việc và đóng góp

- Tổng hợp kết quả kiểm định sequence 01–04 và quyết định bàn giao vào [báo cáo nhóm](group_report.md).
- Ngưỡng đối chiếu — `moving_px = 6 px`. Có 230/240 mẫu chênh lệch tối đa 5,82 px. [Ngưỡng và lý do](../../ket-qua/thresholds.yaml)
- Cờ đối chiếu từ nhật ký P3 — Seq03, cam05, frame 0–9, `moving_only`. Ở frame 0, xe đỗ track 4 lệch 4,4 px và xe chạy track 8 lệch 9,6 px. Trung vị chênh tính theo từng frame trong cả đoạn là 9,7 px, vượt ngưỡng 6 px. [Nhật ký](../../ket-qua/audit_log.csv)
- Kết luận sau khi đối chiếu QC — Giữ **Hold** cho seq02. Kết quả 0 cờ vẫn cần kiểm mẫu ảnh và hoàn tất nhật ký trước khi bàn giao. [Quyết định](../../ket-qua/decision.md)
- Dấu hiệu phân biệt — Cả xe đỗ và xe chạy cùng lệch gợi ý lỗi calibration. Xe chạy lệch nhiều hơn xe đỗ gợi ý lệch đồng bộ. [Kết quả kiểm định](../../ket-qua/check_report.md)

## 3. Exit ticket

1. Khả năng cao ảnh và LiDAR lệch thời gian. Mã `SNS`, hoặc `PRC` nếu lỗi nằm ở bước ghép dữ liệu.
2. Để đánh giá trên dữ liệu chưa dùng chọn ngưỡng và tránh chỉnh ngưỡng theo kết quả của sequence 05.
3. Có thể do nhầm ID giữa hai xe hoặc đặt sai tâm cuboid. Mở frame ngay sau bước nhảy trên camera thấy rõ xe. Nếu cuboid khớp xe khác thì nghi nhầm ID. Nếu ID vẫn theo đúng xe nhưng tâm cuboid lệch khỏi thân xe và cụm điểm LiDAR thì nghi đặt sai tâm.
