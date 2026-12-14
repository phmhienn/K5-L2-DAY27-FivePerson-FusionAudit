# Báo cáo cá nhân — Phạm Trọng Hiện · 2A202603218

## 1. Thông tin thành viên

- Họ tên — Phạm Trọng Hiện
- MSSV — 2A202603218
- Email — hienpt.uia@gmail.com
- Vai trò — P1, phụ trách guideline và chọn ngưỡng.

## 2. Phần việc và bằng chứng

- Ghi nhận seq01, frame 0 và tổng hợp sức khỏe 41 track từ sequence 01–04 để chọn ngưỡng. [Ghi nhận T1](../../TEAM.md) · [Tệp ngưỡng](../../ket-qua/thresholds.yaml)
- Chọn `moving_px = 6 px` vì 230/240 mẫu chênh tối đa 5,82 px, còn 10 mẫu chênh từ 6,28 px. Chọn `size_cv = 0,05` vì 40/41 track có CV không quá 0,021, còn track 3 của seq01 có CV 0,1111. [Căn cứ chọn ngưỡng](../../ket-qua/thresholds.yaml)
- Đối chiếu cờ `calib_step` qua nhật ký P3. Tại seq01, cam03, frame 8, xe đỗ track 4 lệch 19,0 px và xe chạy track 9 lệch 21,3 px. Góc trung vị của đoạn 8–19 là 1,10°, vượt 0,5°. [Nhật ký](../../ket-qua/audit_log.csv) · [Bảng kiểm định](../../ket-qua/check_report.md)
- Làm rõ số liệu theo đúng đoạn lỗi. Seq01, cam03, frame 8–19 có cả hai nhóm xe lệch với trung vị 18,71/20,53 px, phù hợp calibration. Seq03, cam05, frame 0–9 có xe chạy lệch nhiều hơn xe đỗ, với trung vị 1,93/12,48 px theo thứ tự xe đỗ/xe chạy, phù hợp lỗi đồng bộ. [Bảng kiểm định](../../ket-qua/check_report.md)

## 3. Exit ticket

1. Ảnh và LiDAR có khả năng lệch thời gian. Mã `SNS`, hoặc `PRC` nếu lỗi nằm ở bước ghép dữ liệu.
2. Để sequence 05 đánh giá bộ ngưỡng đã chọn từ sequence 01–04 mà không dùng kết quả kiểm tra để chỉnh ngưỡng.
3. Có thể do hoán đổi ID hoặc gán sai tâm cuboid. Mở frame sau bước nhảy trên camera thấy rõ xe. Hộp khớp một xe khác gợi ý đổi ID. Hộp lệch khỏi thân xe và cụm điểm của xe mang ID đó gợi ý sai tâm.
