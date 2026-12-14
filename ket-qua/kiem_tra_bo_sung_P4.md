# Kiểm tra bổ sung P4 — sequence 02 và track 90

Đối chiếu trực tiếp labels.json, calib_log.json, detections_2d.json và điểm LiDAR với bộ ngưỡng ket-qua/thresholds.yaml. Không mở ảnh camera, không thêm lượt nhật ký, không chỉnh ngưỡng và không chạy sequence 05. Đã fetch origin; chưa có commit mới hơn 14bce58 tại thời điểm kiểm tra.

## Sequence 02

Chạy lại cả 6 luật trên dữ liệu thực hành: calib_step, moving_only, size_plausible, size_drift, implied_speed và no_support đều có 0 cờ.

| Camera | Mẫu residual | Frame có số đo / tổng | Residual trung vị theo frame lớn nhất (px) | Góc tương ứng (độ) | Chênh moving–static theo frame lớn nhất (px) |
| --- | ---: | --- | ---: | ---: | ---: |
| cam01 | 170 | 20/20 | 3,1603 | 0,1811 | 2,3232 |
| cam03 | 131 | 20/20 | 3,5988 | 0,2062 | 4,4822 |
| cam05 | 140 | 20/20 | 4,1343 | 0,2369 | 4,3207 |

Cả ba camera đều dưới ngưỡng góc 0,5° và chênh 6 px ở cả 20 frame có phép đo. Mỗi camera có cả nhóm đỗ/chạy để tính chênh tại 20/20 frame. Số mẫu chỉ gồm các hình chiếu được checker chấp nhận và ghép detection gần nhất trong cổng 120 px; không chứng minh mọi vật thể đều được đo hoặc ghép đúng.

**Kết luận:** kiểm tra số liệu tự động đạt các tiêu chí đang áp dụng, không phát hiện cảnh báo. Vẫn Hold trước Release vì nhật ký chưa có kiểm mẫu ảnh thực tế. Không đánh dấu checked hoặc tạo lượt xem giả từ kết quả script. Có thể xác nhận lại theo mẫu phù hợp trong CVAT khi nhóm có người mở ảnh và ghi nhật ký.

### Bổ sung kiểm toàn bộ track sequence 02

Đã kiểm 10 track × 20 frame (200 cuboid) và 190 bước chuyển giữa frame. Cả 10 track có đủ 20 frame; kích thước không đổi, yaw không nhảy. Tốc độ bước lớn nhất là 13,631 m/s, dưới ngưỡng 50 m/s. Mỗi cuboid có ít nhất 336 điểm sau lọc mặt đường, vượt ngưỡng 10 điểm. Cả 6 luật vẫn có 0 cờ. Bảng chi tiết: [seq02_kiem_toan_track.csv](seq02_kiem_toan_track.csv).

Riêng track 1: tốc độ trung vị 0,526 m/s, lớn nhất 1,355 m/s, 352–397 điểm hỗ trợ. Track 7: trung vị 13,055 m/s, lớn nhất 13,631 m/s, 348–618 điểm hỗ trợ. Nhóm đỗ/chạy được phân theo tốc độ trung vị track, không theo tốc độ của một bước riêng lẻ.

Không thấy dấu hiệu ID swap theo luật bước nhảy tốc độ; điều này không loại trừ mọi kiểu đổi ID giữa các xe ở gần nhau. Đây là kiểm bằng số liệu toàn chuỗi, không phải xác nhận đã xem toàn bộ ảnh camera trong CVAT. Tiếp tục phân biệt phạm vi đã đo với phạm vi đã kiểm mẫu trực tiếp.

## Sequence 04 — track 90

Track tồn tại frame 4–11 tại tâm (22; −9; −1,05) m, đáy hộp z=−1,8 m. Theo phép chiếu hình học, hộp có thể xuất hiện trên cam01 và cam05; điều này chưa chứng minh vật thật nhìn rõ trên ảnh.

| Frame | Điểm trong box trước lọc | Sau lọc điểm có z ≤ −1,6 m |
| --- | ---: | ---: |
| 4 | 39 | 0 |
| 5 | 37 | 0 |
| 6 | 32 | 0 |
| 7 | 37 | 0 |
| 8 | 39 | 0 |
| 9 | 36 | 0 |
| 10 | 40 | 0 |
| 11 | 33 | 0 |

Tất cả điểm trong box nằm trong khoảng z từ −1,8217 đến −1,7719 m, rất gần mặt đáy −1,8 m. Checker bỏ điểm không cao hơn đáy 0,2 m, vì vậy cả 8 frame còn 0 điểm, thấp hơn ngưỡng 10 điểm trong ít nhất 3 frame. Kết quả khớp nhật ký mới của P3.

**Kết luận:** cờ no_support đúng; số điểm thô không chứng minh có điểm thân xe. Dấu hiệu phù hợp nghi vấn box ma, nhưng chỉ từ số liệu này chưa loại trừ che khuất hoặc thiếu thu nhận LiDAR. Giữ Hold về nguyên nhân; chưa gán LBL/MDL cho track 90. Cần người kiểm đối chiếu vật thật trên cam01/cam05 ở frame 4–11 và tình trạng che khuất, ghi nhận theo quỹ lượt thực tế.

### Đối chiếu trực tiếp trong CVAT — task 60 / job 64

Đã mở frame 4, tìm thẻ đối tượng CVAT số 11 và kiểm thuộc tính track_id=90, kích thước 4,5 × 1,8 × 1,5 m. Chuyển màu theo Instance và quan sát các ô Top/Side/Front: điểm chủ yếu sát mặt đáy, không thấy cụm điểm tạo thân xe ở Side/Front. Quan sát phù hợp số đo 0 điểm sau lọc.

Chỉ kiểm frame 4; không sửa hoặc lưu nhãn. Chưa xác định chắc vị trí vật tương ứng trên ảnh cam01/cam05 do không có phép chiếu cuboid trong CVAT 2.83. Vì vậy chưa loại trừ che khuất/thiếu dữ liệu, tiếp tục Hold về nguyên nhân track 90. Đây không phải bằng chứng xác nhận ghost. Không tự thêm lượt mới vào audit_log do P3 quản lý; frame 4/cam01 đã có trong nhật ký, P3 cần đối chiếu các ảnh thực tế đã mở khi chốt ngân sách.

### Đối chiếu thêm track 90 với detection 2D

Đã chiếu cuboid track 90 lên cam01 và cam05 cho cả 8 frame 4–11 (16 trường hợp), rồi so với tất cả detection 2D từng ảnh. Khoảng cách tâm đến detection gần nhất là 146,941–158,919 px, đều lớn hơn cổng ghép 120 px; IoU lớn nhất chỉ 0,03986. Bảng chi tiết: [track90_doi_chieu_2d.csv](track90_doi_chieu_2d.csv).

Điều này bổ sung bằng chứng nghi box ma: không có điểm thân xe và không có detection gần hình chiếu. Tuy nhiên detection trong gói là mô phỏng, không phải nhãn chuẩn hoặc xác nhận vật thật; kết quả không loại trừ che khuất/thiếu detection. Track 90 tiếp tục Hold về nguyên nhân. Không chuyển các phép đo này thành lượt xem ảnh hoặc nhãn chuẩn.

Đã fetch lại origin/main khi được yêu cầu tự kiểm tiếp: chưa có commit mới hơn 14bce58, chưa có flags_holdout.csv. Kiểm data/ và Downloads vẫn chưa có gói sequence 05; holdout_groups.csv trong Downloads là bảng nhóm video của bài khác, không phải dữ liệu Day 27. Không dùng tệp đó cho bài này.

## Sequence 05

Chưa có data/sequence_05, chưa có ket-qua/flags_holdout.csv và chưa có kết quả hold-out trên origin/main. Downloads hiện chỉ có day27_practice.zip trong các tệp tên chứa day27. Chưa thể kiểm sequence 05; giữ Hold. Cần gói hold-out do coach cấp hoặc kết quả lần chạy duy nhất của P2. Không tạo kết quả thay thế hoặc chạy lại khi chưa rõ lịch sử chạy.
