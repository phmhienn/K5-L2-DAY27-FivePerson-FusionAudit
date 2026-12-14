# Bảng đúng/sai của bộ kiểm tra · Day 27

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03 frame 8–19, mọi xe kể cả xe đỗ lệch khớp ảnh |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05 frame 0–9, chỉ xe chạy lệch |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | track 5, l=9,50 m ngoài dải 3–6 m |
| size_drift | 01 | 1 | 1 | 0 | 1 | 0/1 | track 3 frame 10–19: trên CVAT box ổn, 25% là biến thiên đo đạc |
| yaw_flip | 03 | 1 | 1 | 0 | 1 | 0/1 | track 2 frame 6–9: hướng thật không lật 180° |
| implied_speed | 03 | 2 | 2 | 1 | 1 | 1/2 | track 4 đúng (nhảy vị trí = ID switch); track 6 sai |
| no_support | 04 | 1 | 1 | 0 | 1 | 0/1 | track 90 frame 4–11: trên CVAT vẫn có điểm LiDAR trong box |
| **Tổng** | 01–04 | 8 | 8 | 4 | 4 | **4/8** | quỹ 30 lượt, đã dùng 8 lượt |

Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó:

- **sequence_02: 0 cờ, sạch.** Không chỉnh ngưỡng vì ba sequence còn lại vẫn bắt được 4 lỗi thật; nếu nới thêm thì bỏ sót, còn 4/8 đúng cho thấy ngưỡng đang nhạy với biến thiên nhỏ (size_drift 25%, no_support) chứ không quá lỏng với lỗi lớn (calibration, đồng bộ, kích thước 9,5 m, ID switch).

Phân biệt đồng bộ và calibration: xe đỗ track lệch trung vị 15,8 px so với xe chạy track 13,3 px trên **cam03** seq01 frame 8–19 — mọi xe kể cả xe đỗ đều lệch, xuất hiện bước nhảy ở frame 8 rồi giữ nguyên → **calibration** (1,10°, kéo dài 12 frame). Trái lại trên **cam05** seq03 frame 0–9: xe đỗ track lệch 2,1 px, xe chạy track lệch 9,6 px, chênh moving–static 9,7 px chỉ tăng theo tốc độ → **đồng bộ thời gian**.

Nhánh C: recall = … / … (mẫu số = số lỗi nhóm đã xác nhận; đây là ước lượng).
