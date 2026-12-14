# Báo cáo nhóm · Day 27 · Kiểm định hợp nhất Camera–LiDAR

## T1 · Nhóm và ghi nhận ban đầu

- Nhóm FivePerson, lớp L2A. Thực hiện **nhánh A**, dùng bộ kiểm tra có sẵn với ngưỡng chọn từ sequence 01–04.
- Seq01, frame 0 — Track 4 là xe đỗ, track 7 là xe chạy. Một số cạnh cuboid lệch nhẹ so với cụm điểm LiDAR. [Ghi nhận T1 và phân công](../../TEAM.md)

## T2 · Sức khỏe track và ngưỡng

Đã tổng hợp **41 track** từ sequence 01–04, lần lượt **10, 10, 10 và 11**. Ngưỡng calibration giữ ở **0,5°** theo tiêu chí lô. Các ngưỡng sau được khóa tại `lock-d27`. Bảng track [01](../../ket-qua/track_health_01.csv), [02](../../ket-qua/track_health_02.csv), [03](../../ket-qua/track_health_03.csv), [04](../../ket-qua/track_health_04.csv). · [Tệp ngưỡng](../../ket-qua/thresholds.yaml)

| Ngưỡng | Căn cứ |
| --- | --- |
| Calibration kéo dài từ **3 frame** | Bỏ qua dao động 1–2 frame. Đoạn bất thường được ghi nhận dài 12 frame ở seq01 và 10 frame ở seq03. |
| Chênh xe chạy−xe đỗ **6 px** | 230/240 mẫu chênh tối đa 5,82 px. 10 mẫu còn lại chênh từ 6,28 px. |
| Phân loại xe chạy khi vượt **1 m/s** | Vận tốc trung vị của xe đỗ tối đa 0,75 m/s, của xe chạy từ 6,77 m/s. |
| Hệ số biến thiên kích thước **0,05** | 40/41 track có CV không quá 0,021. Track 3 của seq01 có CV 0,1111. |
| Bước nhảy yaw **120°** | 40/41 track giữ nguyên hướng. Track 2 của seq03 lật 180°. |
| Tốc độ tối đa xe con **50 m/s** | 765/767 phép đo không quá 14,07 m/s. Hai bước nhảy còn lại khoảng 84 m/s. |
| Thiếu điểm trong ít nhất **3 frame** | Bỏ qua thiếu điểm ngắn 1–2 frame. Track 90 của seq04 thiếu điểm trong 8 frame. |

## T3 · Cờ và xác nhận

| Sequence | Cờ đúng/đã xem | Lượt mở ảnh theo nhật ký |
| --- | ---: | ---: |
| [01](../../ket-qua/flags_01.csv) | 2/2 | 2 |
| [02](../../ket-qua/flags_02.csv) | 0 cờ | 0 |
| [03](../../ket-qua/flags_03.csv) | 4/4 | 4 |
| [04](../../ket-qua/flags_04.csv) | 2/2 | 2 |
| **Tổng** | **8/8** | **8/30** |

Sau khi đối chiếu bằng chứng mới, bốn cờ từng ghi sai được xác nhận đúng, đưa kết quả từ **4/8 lên 8/8**. Hai cờ tốc độ cùng thuộc một sự kiện hoán đổi ID. Chưa có mẫu số độc lập để tính recall. [Nhật ký](../../ket-qua/audit_log.csv) · [Kết quả kiểm định](../../ket-qua/check_report.md)

- **Calibration · Seq01, cam03, frame 8–19** — Xe đỗ và xe chạy cùng lệch, trung vị lần lượt **18,71 px** và **20,53 px**. Góc lệch **1,10°** vượt **0,5°**.
- **Đồng bộ · Seq03, cam05, frame 0–9** — Trung vị xe đỗ **1,93 px**, xe chạy **12,48 px**. Trung vị chênh xe chạy−xe đỗ tính theo từng frame là **9,7 px**, vượt **6 px**.
- **Seq02** — 0 cờ tự động. Giữ nguyên ngưỡng và chờ hoàn tất kiểm mẫu ảnh trước khi bàn giao.

## T4 · Kiểm tra trên sequence 05

Bộ kiểm tra chạy **một lần** trên sequence 05 với ngưỡng tại `lock-d27` và xuất **3 cờ tự động**. [Kết quả holdout](../../ket-qua/flags_holdout.csv)

| Cờ | Phạm vi | Giá trị và ngưỡng | Kết luận |
| --- | --- | --- | --- |
| `calib_step` | cam01, frame 12–19 | **0,75°** > 0,5° | **Đúng** — lỗi calibration (SNS) |
| `implied_speed` | track 3, frame 14–15 | **95 m/s** > 50 m/s | **Đúng** — hoán đổi ID với track 8 |
| `implied_speed` | track 8, frame 14–15 | **91 m/s** > 50 m/s | **Đúng** — cùng sự kiện ID swap với track 3 |

P2 đã mở ảnh trên CVAT và xác nhận **3/3 cờ đúng** (2 lượt, nhật ký dòng 10–11): hình chiếu cam01 lệch từ frame 12 đến 19 (góc suy 0,75°, log ghi bước xoay 0,70°); hai cuboid track 3 và 8 đổi vị trí cho nhau ở frame 14–15, khoảng cách ghép chéo 0,04 m so với 9,46 m khi giữ ID. Holdout không phát hiện cờ sai: bộ ngưỡng đã khóa vẫn bắt được lỗi calibration mới (biên độ nhỏ hơn seq01) và sự kiện ID swap thứ hai. seq05/cam01 chuyển sang Rework; cam03, cam05 giữ Hold vì chưa có cờ và chưa kiểm mẫu. [Đối chiếu số liệu](../../ket-qua/check_report.md) · [QC6](../../ket-qua/qc6.csv)

## T5 · Quyết định bàn giao và đóng góp

**6 Rework, 9 Hold, 0 Release** trên 15 cặp sequence–camera sau khi xác nhận holdout (seq05/cam01 chuyển Hold → Rework). Điều kiện theo [QC6](../../ket-qua/qc6.csv) và [hồ sơ bàn giao](../../ket-qua/decision.md).

| Phạm vi | Quyết định | Bằng chứng và điều kiện |
| --- | --- | --- |
| Seq01, cam03, frame 8–19 | Rework · SNS | Hiệu chỉnh calibration tại đoạn lệch 1,10° rồi kiểm lại cả hai nhóm xe theo ngưỡng 0,5°. |
| Seq01, track 3, frame 10–19 | Rework · LBL | Chiều dài tăng từ 4,352 m lên 5,440 m. Sửa kích thước theo vật thật và kiểm lại toàn track. |
| Seq02, cả ba camera | Hold | 0 cờ tự động. Hoàn tất kiểm mẫu ảnh và ghi nhật ký trước khi bàn giao. |
| Seq03, track 2, frame 6–9 | Rework · LBL | Yaw lật 180° khi xe vẫn cùng hướng. Sửa yaw và kiểm hai biên đoạn lỗi. |
| Seq03, track 4 và 6, bước chuyển 11–12 | Rework · LBL | Hai track đổi vị trí, tạo bước nhảy khoảng 84 m/s. Sửa liên kết ID và kiểm lại toàn quỹ đạo. |
| Seq03, cam05, frame 0–9 | Rework · SNS | Kiểm timestamp và sửa ghép thời gian. Đo lại chênh xe chạy−xe đỗ theo ngưỡng 6 px. |
| Seq04, track 5, frame 0–19 | Rework · LBL | Cuboid dài 9,50 m, vượt dải 3–6 m. Đo lại vật thật và kiểm lớp nhãn. |
| Seq05, cam01, frame 12–19 | Rework · SNS | P2 xác nhận trên CVAT. Hiệu chỉnh calibration đoạn 0,75° rồi kiểm lại theo 0,5°. |
| Seq05, track 3 và 8, bước chuyển 14–15 | Rework · LBL | P2 xác nhận hai cuboid đổi vị trí trên CVAT. Sửa liên kết ID và kiểm lại toàn quỹ đạo. |
| Seq04, track 90, frame 4–11 | Hold | Còn 0 điểm sau lọc mặt đường trong 8 frame. Đối chiếu vật thật và khả năng che khuất để xác định nguyên nhân. |

Các phạm vi thiếu bằng chứng còn lại giữ **Hold** đến khi kiểm mẫu.

| Thành viên | Đóng góp |
| --- | --- |
| [P1 · Phạm Trọng Hiện](2A202603218_PhamTrongHien.md) | Ghi nhận T1, tổng hợp sức khỏe track và chọn ngưỡng. |
| [P2 · Đặng Minh Huy](2A202603162_DangMinhHuy.md) | Xuất bảng cờ sequence 01–04 và lập bảng đúng/sai ban đầu tại mốc khóa. |
| [P3 · Võ Nguyễn Thành Phát](2A202603195_VoNguyenThanhPhat.md) | Ghi các lượt mở ảnh và cập nhật bằng chứng xác nhận cờ. |
| [P4 · Hà Thanh Tùng](2A202603036_HaThanhTung.md) | Kiểm tra bằng chứng, cập nhật kết quả xác nhận và hoàn thành QC6, quyết định bàn giao. |
| [P5 · Trương Tuấn Vũ](2A202603078_TruongTuanVu.md) | Tổng hợp báo cáo nhóm theo ngưỡng, bảng cờ, nhật ký và hồ sơ QC. |

## T6 · Trình bày và nộp bài

Đã chuẩn bị [bản trình bày 5 slide](../../ket-qua/present.pdf). Slide 4 trình bày 3 cờ tự động của sequence 05 và trạng thái xác nhận. Trạng thái nộp LMS chưa được xác minh.
