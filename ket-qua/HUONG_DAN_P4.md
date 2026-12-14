# Hướng dẫn P4 — Hà Thanh Tùng

## Cập nhật theo nhật ký mới của Phát — commit 14bce58

Đã đồng bộ flags và check_report: 8/8 cờ đúng, 0 sai. QC6 có 5 dòng Rework và 10 dòng Hold. Hai cờ track 4/6 là một sự kiện ID swap. Track 90 xác nhận thiếu hỗ trợ nhưng vẫn Hold về nguyên nhân; seq04/cam01 Rework do track 5.

P1 đã làm rõ số liệu đúng khoảng frame và phép tính. P3 đã bổ sung track và bằng chứng cho các cờ trước đây bị bác bỏ. Không còn chờ giải thích các mục này. Việc còn lại: kiểm mẫu seq02 và các phạm vi chưa kiểm; phân biệt nguyên nhân track 90; thống nhất cách ghi nhiều track trong một ảnh; nhận flags_holdout.csv đúng quy trình. P4 chưa xem lại ảnh hoặc chạy hold-out. Xem decision.md để biết phạm vi và điều kiện cụ thể.

## 1. Nhận đầu vào từ nhóm

| Người | Cần nhận | Kiểm gì |
| --- | --- | --- |
| P1 — Hiện | thresholds.yaml đã chốt và lý do | calib_deg giữ 0.5; lý do dựa trên số liệu; đúng bản khóa |
| P2 — Huy | track_health_01..04.csv; flags_01..04.csv | Cờ có seq / camera hoặc track / khoảng frame / rule / value |
| P3 — Phát | audit_log.csv; checked/correct đã thống nhất với P2 | Mỗi lượt có track_id / reason / finding; cờ đã xem có bằng chứng |
| P2 sau lock-d27 | flags_holdout.csv | Chạy đúng một lần sau tag; không tự chạy lại sequence_05 |
| P5 — Vũ | Mốc chốt báo cáo | Gửi kết luận có số và điều kiện để đưa vào slide |

P4 không tự ghi thêm lượt vào nhật ký do P3 quản lý. Nếu cần xem ảnh, phối hợp P3 trước; không đưa ảnh dữ liệu lab vào AI.

## 2. Kiểm từng nhận định

1. Tìm dòng cờ và ghi tên tệp / số dòng để truy lại.
2. Đối chiếu checked=yes và correct=yes/no với nhật ký. Cờ chưa xác nhận không tính là lỗi thật.
3. Kiểm đúng camera / track và frame. Cờ camera có thể không có track_id, nhưng lượt xác nhận trong nhật ký vẫn cần track.
4. So xe đỗ / xe chạy cùng camera và đoạn frame bằng số px trước khi phân loại calibration hay đồng bộ.
5. Cờ no_support chỉ là nghi vấn: ít điểm có thể do che khuất hoặc vật xa. Cờ implied_speed cũng chưa chứng minh ID swap.
6. Nếu thiếu bằng chứng, giữ Hold và ghi cần kiểm gì tiếp.

## 3. Điền qc6.csv

QC6 có 15 dòng tương ứng 5 sequence × 3 camera, đã cập nhật theo kết quả nhận được. Sequence 05 vẫn là dòng chờ, chưa chạy hay phân tích hold-out. Số 0 ở camera chưa xem không chứng minh dữ liệu sạch.

| Cột | Cách điền |
| --- | --- |
| seq / cam | Giữ đúng sequence_01..05 và cam01 / cam03 / cam05 |
| calib_step_frame | Frame bắt đầu calibration đã xác nhận; để trống nếu chưa xác định hoặc không có lỗi này; frame 0 hợp lệ |
| sync_signature | co: có bằng chứng đồng bộ; khong: đã kiểm và không thấy chữ ký đồng bộ; chua_kiem: chưa kiểm đủ |
| flags_confirmed | Số dòng cờ checked=yes và correct=yes liên quan camera này |
| flags_false | Số dòng cờ checked=yes và correct=no liên quan camera này |
| main_root_cause | SNS / PRC cho đồng bộ; SNS cho calibration; LBL cho lỗi nhãn / ID; LBL hoặc MDL cho ghost. Hold chưa kiểm được để trống |
| verdict | Release / Hold / Rework theo bằng chứng |
| condition | Hold: cần kiểm thêm gì; Rework: sửa phạm vi nào và kiểm lại theo tiêu chí nào |

Cờ track có cam trống không được tự nhân vào cả 3 camera. Dùng nhật ký để xác định camera đã xác nhận; ghi cách quy cờ vào camera trong decision.md. Giữ chi tiết lỗi track tại decision.md. Không cộng ba camera để suy ra tổng lỗi độc lập nếu cùng một cờ xuất hiện nhiều dòng.

Nếu một camera có nhiều nguyên nhân, main_root_cause là nguyên nhân chính; ghi đủ nguyên nhân và phạm vi khác trong decision.md. Kiểm CSV vẫn đủ 9 cột; dùng dấu ngoặc kép quanh nội dung chứa dấu phẩy. Khi lưu bằng Excel, chọn CSV UTF-8 và kiểm tra vẫn dùng dấu phẩy làm dấu phân cách.

## 4. Viết decision.md

Thay dòng chờ bằng kết luận có cấu trúc: sequence → camera/track → frame đầu–cuối → số đo so với ngưỡng → mã gốc → quyết định → điều kiện → tệp và dòng bằng chứng.

Ví dụ CHỈ MINH HỌA, không phải kết quả của nhóm: một camera từ frame F đến G; xe đỗ lệch X px và xe chạy lệch Y px; so với ngưỡng đã khóa; nguyên nhân SNS nếu đã xác nhận calibration; Rework phần camera đó; hiệu chỉnh rồi chạy lại phép đo và xác nhận đạt tiêu chí. Điền F/G/X/Y bằng số thật và thêm dòng nhật ký.

- Release: đã kiểm đủ mẫu và số đo đạt tiêu chí. Không có cờ tự động chưa đủ để Release.
- Hold: thiếu bằng chứng hoặc còn hai giả thuyết; ghi cụ thể cần số liệu / lượt kiểm nào.
- Rework: lỗi đã xác nhận; nêu đơn vị nhỏ nhất cần sửa và điều kiện kiểm lại. Track lỗi không mặc nhiên yêu cầu sửa cả sequence.

## 5. Kiểm hồ sơ và bàn giao

Từ gốc project, kiểm riêng cấu trúc QC6 bằng PowerShell:

```powershell
python -c "from pathlib import Path; from labkit.__main__ import check_qc6; p=[]; check_qc6(Path('ket-qua'), p); print('\n'.join(p) if p else 'QC6: cấu trúc hợp lệ; cần kiểm nội dung bằng chứng'); raise SystemExit(bool(p))"
```

Lệnh này không kiểm kết luận đúng hay sai. Khi cả nhóm hoàn tất đủ hồ sơ mới chạy:

```powershell
python -m labkit --checkpoint submit
```

Trước bàn giao P5: QC6 khớp decision.md; mọi Hold/Rework có điều kiện; số đếm khớp cờ và nhật ký; các nhận định có số liệu và nguồn; báo cáo cá nhân thay hết mục CHỜ / CHƯA bằng trạng thái thực tế. Nếu thực sự chưa làm, ghi rõ chưa làm thay vì tạo bằng chứng.

## 6. Báo cáo cá nhân

Mở report/team/2A202603036_HaThanhTung.md, bổ sung email, công việc thực tế, một cờ đã xem, lần đổi ý nếu có và dòng bằng chứng. Phần Exit ticket là câu trả lời tham khảo để tự đọc hiểu và kiểm lại. Ghi cách kiểm gợi ý AI thực sự đã thực hiện.

## Bổ sung kiểm toàn chuỗi sequence 02

Đã kiểm 10 track × 20 frame, 190 bước chuyển: 0 cờ, kích thước/yaw ổn định, tốc độ tối đa 13,631 m/s, tối thiểu 336 điểm hỗ trợ. Xem seq02_kiem_toan_track.csv. P4 đã mở track 1 và 7 tại frame 0/19; chưa chốt kiểm mẫu ảnh và nhật ký nên vẫn Hold trước Release. Track 90 tiếp tục Hold về nguyên nhân, sequence 05 vẫn chờ dữ liệu/kết quả.
