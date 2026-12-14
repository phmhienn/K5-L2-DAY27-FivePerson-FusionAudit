# Bảng đúng/sai của bộ kiểm tra · Day 27

Đồng bộ theo nhật ký P3 tại commit 14bce58 và giải thích số liệu của P1 được chuyển lại trong trao đổi. Không chạy lại checker hoặc chỉnh ngưỡng cho sequence 01–04. Bốn cờ trước đây bị đánh dấu sai đã được cập nhật theo bằng chứng mới.

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03 frame 8–19; frame 8 track đỗ 4 lệch 19,0 px và track chạy 9 lệch 21,3 px |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05 frame 0–9; trung vị chênh theo frame 9,7 px |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | track 5 frame 0–19: dài 9,50 m vượt dải Car 3–6 m |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | track 3 frame 10–19: dài 4,352 → 5,440 m; tăng 25%; W/H không đổi |
| yaw_flip | 03 | 1 | 1 | 1 | 0 | 1/1 | track 2 frame 6–9: yaw −180° → 0°, trở lại −180° ở frame 10; xe không quay đầu |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | track 4 và 6 cùng báo khoảng 84 m/s tại bước chuyển 11–12; một sự kiện đổi ID |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | track 90 frame 4–11: 0 điểm/frame sau lọc mặt đường; xác nhận cờ thiếu hỗ trợ, chưa kết luận ghost |
| **Tổng** | 01–04 | **8** | **8** | **8** | **0** | **8/8** | 8 dòng cờ, không phải 8 sự kiện lỗi độc lập |

## Calibration và đồng bộ

**Seq01/cam03:** P3 xác nhận tại frame 8: xe đỗ track 4 lệch 19,0 px, xe chạy track 9 lệch 21,3 px; cả hai nhóm lệch từ frame 8–19. Theo P1, trung vị nhóm trong đúng đoạn 8–19 là xe đỗ 18,71 px và xe chạy 20,53 px. Script lấy residual trung vị của mọi vật thể từng frame, đổi góc bằng atan(residual/1000) × 180/π, rồi lấy trung vị 12 frame: 1,102838° ≈ 1,10°, vượt tiêu chí 0,5°. Các giá trị 15,84/13,28 px là trung vị hai nhóm trên toàn 0–19, không dùng để mô tả riêng đoạn lỗi.

**Seq03/cam05:** P3 ghi tại frame 0: track đỗ 4 lệch 4,4 px và track chạy 8 lệch 9,6 px. Đây là hai track làm minh chứng, không phải trung vị tất cả xe. Theo P1, trung vị nhóm đúng đoạn 0–9 là xe đỗ 1,93 px và xe chạy 12,48 px. Luật tính chênh trung vị xe chạy−xe đỗ riêng từng frame rồi lấy trung vị 10 giá trị: 9,665435 ≈ 9,7 px, vượt ngưỡng 6 px. Phép tính này khác lấy hiệu hai trung vị gộp. Các số 2,08/9,59 px thuộc toàn 0–19. Xác nhận chữ ký đồng bộ, chưa ước lượng độ trễ ms.

## Sequence không có cờ và ngưỡng

Sequence 02 có 0 cờ tự động nhưng chưa có lượt kiểm trong nhật ký. Kết luận hiện tại: **không phát hiện cảnh báo tự động; Hold chờ kiểm mẫu**, chưa đủ cơ sở gọi sạch hoặc Release. Giữ ngưỡng đã khóa; chưa có bằng chứng kiểm mẫu sequence sạch để đánh giá thêm độ nhạy.

## Lượt mở ảnh và giới hạn kết luận

Nhật ký có 10 dòng: seq01 dùng 2, seq02 dùng 0, seq03 dùng 4, seq04 dùng 2, seq05 dùng 2 (P2). Còn 20/30 lượt theo nhật ký hiện có. Hai trường track_id chứa 4|9 và 4|8 ghi hai track cùng xem trên một ảnh; tính mỗi ảnh một lượt, và khi rà giới hạn track phải tách dấu |. Nếu tính lượt cho cả hai track trong ảnh, mức tối đa hiện có là 2 lượt/track và 4 lượt/sequence, trong giới hạn 3 và 10. Cần giữ thống nhất cách ghi này với P3/coach vì labkit hiện coi cả chuỗi 4|9 là một khóa.

Precision 8/8 chỉ nói về mẫu cờ đã xác nhận; không chứng minh không bỏ sót và không phải recall. Hai cờ implied_speed là cùng một sự kiện ID swap. Cờ no_support đúng về số điểm nhưng chưa xác định nhãn ma, che khuất hay thiếu dữ liệu; track 90 vẫn Hold trong decision.md. Chưa báo recall vì không có mẫu số độc lập.

## Holdout · Sequence 05

Đã chạy một lần với bộ ngưỡng tại lock-d27. [flags_holdout.csv](flags_holdout.csv) có 3 cờ tự động, gồm calibration cam01 ở frame 12–19 (0,75°) và tốc độ track 3, 8 ở bước chuyển frame 14–15 (95 và 91 m/s). P2 đã xác nhận cả ba cờ trên CVAT: **3/3 đúng** (dòng 10–11 nhật ký).

- **`calib_step` cam01, frame 12–19 — đúng.** P2 mở hình chiếu cam01 hai phía frame 12 trên CVAT: bước nhảy lệch xuất hiện từ frame 12 và giữ đến frame 19, góc suy 0,75° vượt tiêu chí 0,5° (log ngoại tham số ghi bước xoay 0,70°). So khớp chữ ký calibration như seq01/cam03.
- **Track 3 và 8, frame 14–15 — đúng, một sự kiện hoán đổi ID.** Hai cuboid đổi vị trí cho nhau trên CVAT. Khoảng dịch chuyển khi giữ ID là 9,46 m và 9,09 m trong 0,10 s; ghép chéo 3→8 còn 0,04 m và 8→3 còn 0,65 m.
- Bộ kiểm tra giữ nguyên ngưỡng đã khóa vẫn bắt được lỗi calibration mới (cam01, biên độ 0,75° nhỏ hơn 1,10° của seq01) và sự kiện ID swap thứ hai. Holdout không phát hiện cờ sai; precision holdout 3/3.
## Kiểm số liệu bổ sung của P4

Đã chạy lại 6 luật trên sequence 02: đều 0 cờ. Theo từng frame, góc lớn nhất trên ba camera là 0,2369° và chênh moving–static lớn nhất 4,4822 px, dưới các ngưỡng 0,5° và 6 px. Track 90 có 0 điểm sau lọc trong 8 frame; các điểm thô đều sát mặt đáy. Đây là kiểm bằng số liệu, không phải lượt xác nhận ảnh; giữ Hold trước Release/khẳng định ghost.

Kiểm toàn bộ track seq02: 200 cuboid và 190 bước chuyển; mọi kích thước không đổi, yaw không nhảy; tốc độ lớn nhất 13,631 m/s và ít nhất 336 điểm hỗ trợ sau lọc. P4 đã mở track 1/7 ở frame 0/19 trong task 59/job 63, nhưng chưa chốt toàn bộ kiểm mẫu ảnh hay nhật ký. Không ghi thêm lượt thay P3; tiếp tục Hold trước Release.
