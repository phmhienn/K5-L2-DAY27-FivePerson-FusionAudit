# Báo cáo cá nhân — Hà Thanh Tùng · 2A202603036

Đã tổng hợp hồ sơ theo nhật ký mới của Phát tại commit 14bce58 và giải thích số liệu của Hiện.

## 1. Thông tin thành viên

- Họ tên: Hà Thanh Tùng
- MSSV: 2A202603036
- Email: tunggc.161@gmail.com
- Bí danh và vai trò: P4 — Trưởng QC; kiểm bằng chứng, hoàn thành qc6.csv và decision.md.

## 2. Phần việc phụ trách và đóng góp cụ thể

- Đối chiếu 8 cờ với nhật ký mới, cập nhật checked/correct và bảng precision thành 8/8 cờ đúng, 0 cờ sai. Hai cờ tốc độ thuộc cùng một sự kiện hoán đổi ID.
- Hoàn thành QC6 cho 5 sequence × 3 camera: 5 dòng Rework và 10 dòng Hold. Chưa có phạm vi đủ kiểm chứng để Release.
- Giữ ngưỡng P1 đã khóa, không tự điều chỉnh. Track 5 seq04 dài 9,50 m vượt trần Car 6 m; track 4 và 6 seq03 có bước chuyển khoảng 84 m/s vượt ngưỡng 50 m/s.
- Một cờ đã trực tiếp xem: sequence 03, track 4 và 6, bước chuyển frame 11–12 trong CVAT 3D, task 58 / job 62. Tôi thấy hai cuboid đổi vị trí và kích thước cho nhau: track 4 đổi từ L/W/H = 4,42/1,93/1,46 m sang 4,48/1,85/1,49 m; track 6 đổi ngược lại. Kết hợp số liệu bước nhảy khoảng 84 m/s trong nhật ký dòng 6–7, tôi xác nhận lỗi hoán đổi ID, mã LBL, và đề nghị sửa liên kết hai track rồi kiểm lại toàn quỹ đạo.
- Điều chỉnh sau bằng chứng mới: ban đầu giữ Hold cho size drift và yaw flip vì nhật ký bác bỏ nhưng số liệu bất thường. Phát đã bổ sung chiều dài tăng 4,352 → 5,440 m và yaw nhãn lật khi xe không quay đầu; cập nhật hai phạm vi này sang Rework.
- Phân biệt calibration và đồng bộ: seq01/cam03 đoạn 8–19 có trung vị xe đỗ 18,71 px và xe chạy 20,53 px; seq03/cam05 đoạn 0–9 có xe đỗ 1,93 px và xe chạy 12,48 px. Đây là trung vị nhóm theo P1, khác số đo từng track ở một frame trong nhật ký P3.
- Phép tính đã làm rõ: góc calibration trung vị theo frame là 1,102838°; trung vị chênh xe chạy−xe đỗ theo frame là 9,665435 px. Không dùng số toàn 20 frame để mô tả riêng đoạn lỗi.

## 3. Bằng chứng và việc còn lại

- Tệp phụ trách: ket-qua/qc6.csv, ket-qua/decision.md; đã đồng bộ flags_01..04.csv và check_report.md theo nhật ký mới.
- Nguồn đối chiếu: audit_log.csv tại commit 14bce58, flags_01..04.csv, thresholds.yaml, track_health_01..04.csv và giải thích bổ sung của P1.
- Track 90 seq04 có 0 điểm sau lọc mặt đường trong 8 frame: xác nhận cờ no_support đúng, nhưng giữ Hold vì chưa rõ ghost hay che khuất/thiếu dữ liệu. QC6 seq04/cam01 vẫn Rework do lỗi riêng track 5; hai quyết định được tách trong decision.md.
- Sequence 02 đã kiểm 200 cuboid và 190 bước chuyển: kích thước không đổi, yaw không nhảy, tốc độ lớn nhất 13,631 m/s và tối thiểu 336 điểm hỗ trợ sau lọc. Cả 6 luật có 0 cờ. Tôi đã mở track 1 và 7 tại frame 0 và 19 trong task 59/job 63; kích thước hiển thị ở hai đầu không đổi. Chưa hoàn tất nhận xét kiểm mẫu ảnh và nhật ký nên vẫn Hold trước Release. Các camera và đoạn chưa đủ kiểm chứng cũng Hold. Ở thời điểm P4 lập quyết định ban đầu, chưa có kết quả sequence 05. [Kết quả holdout bổ sung](../../ket-qua/flags_holdout.csv)
- Nhật ký ghi 8/30 lượt; còn 22 theo hồ sơ. Hai dòng ghi hai track cùng ảnh bằng dấu |; cần thống nhất quy ước với P3/coach và kiểm giới hạn theo từng ID.
- Điều kiện bàn giao: sửa đúng phạm vi lỗi đã xác nhận rồi kiểm lại; bổ sung bằng chứng cho các phạm vi Hold. Không suy ra không bỏ sót từ precision 8/8.

- Đã kiểm bổ sung bằng số liệu: sequence 02 có 0 cờ ở cả 6 luật; góc theo frame lớn nhất 0,2369° và chênh lớn nhất 4,4822 px, đều dưới ngưỡng. Track 90 có 0 điểm sau lọc trong cả 8 frame; điểm thô đều sát mặt đáy. Giữ Hold vì kiểm mẫu ảnh seq02 và nhật ký chưa hoàn tất, còn nguyên nhân track 90 chưa rõ.

## 4. Exit ticket

1. Nhiều khả năng ảnh và LiDAR bị lệch thời gian, mã `SNS` hoặc `PRC`. Xe đỗ vẫn khớp vì không đổi vị trí, còn xe chạy đã di chuyển.
2. Để đánh giá công cụ trên sequence mới mà không chỉnh ngưỡng theo kết quả. Tag `lock-d27` lưu bộ ngưỡng đã chọn từ sequence 01–04.
3. Có thể do nhầm ID giữa hai xe hoặc đặt sai tâm cuboid. Mở frame bị cờ trên camera thấy rõ xe. Hộp ôm xe khác gợi ý nhầm ID, còn hộp lệch khỏi xe và cụm điểm LiDAR gợi ý sai tâm.
