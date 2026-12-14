# Quyết định bàn giao · Day 27

Người tổng hợp: Hà Thanh Tùng · 2A202603036 · P4.

Căn cứ: nhật ký P3 tại commit 14bce58; flags và check_report đã đồng bộ theo nhật ký; giải thích phép tính của P1 do thành viên chuyển lại. P4 đối chiếu hồ sơ, chưa trực tiếp xem lại ảnh hoặc chạy sequence 05.

Có 8/8 cờ được xác nhận đúng, 0 cờ sai. Hai cờ tốc độ thuộc một sự kiện đổi ID. Cờ thiếu điểm đúng về phép đo, chưa đủ kết luận nguyên nhân ghost. Không đồng nhất số cờ với số lỗi độc lập.

| Sequence | Đơn vị (camera/track/đoạn) | Quyết định | Con số làm bằng chứng | Điều kiện |
| --- | --- | --- | --- | --- |
| sequence_01 | track 3, frame 10–19; LBL; xem tại cam01 | Rework | flags_01.csv dòng 3; audit_log.csv dòng 3: dài 4,352 → 5,440 m, tăng 25%; CV 0,1111 | Sửa chiều dài theo vật thật; kiểm sự nhất quán toàn track và chạy lại size_drift theo ngưỡng đã khóa |
| sequence_01 | cam03, frame 8–19; SNS | Rework | flags_01.csv dòng 2: 1,10° > 0,5°; audit_log.csv dòng 2: frame 8 track đỗ 4 lệch 19,0 px và track chạy 9 lệch 21,3 px; P1: trung vị nhóm đoạn lỗi 18,71/20,53 px | Hiệu chỉnh calibration đúng đoạn; kiểm lại xe đỗ và xe chạy đạt dung sai 0,5°; kiểm các biên trước/sau đoạn sửa |
| sequence_01 | cam05 và phần ngoài các phạm vi đã xác nhận | Hold | Chưa có lượt xác nhận cam05; chưa kiểm đủ phần còn lại | Bổ sung mẫu có số liệu; chưa Release cả sequence |
| sequence_02 | cam01 / cam03 / cam05 | Hold | 10 track × 20 frame, 190 bước chuyển: kích thước không đổi; yaw không nhảy; tốc độ tối đa 13,631 m/s; ít nhất 336 điểm hỗ trợ; 6 luật đều 0 cờ; góc tối đa 0,2369° và chênh tối đa 4,4822 px | Đã đạt kiểm số liệu toàn chuỗi; P4 đã mở track 1 và 7 tại frame 0/19 trên CVAT nhưng chưa chốt nhận xét toàn mẫu hoặc nhật ký. Hoàn thiện kiểm mẫu ảnh theo camera và ghi nhận thực tế trước Release |
| sequence_03 | track 2, frame 6–9; LBL; cam01 | Rework | flags_03.csv dòng 3; audit_log.csv dòng 5: yaw −180° → 0° ở frame 6, trở về ở frame 10 trong khi xe không quay đầu | Sửa yaw khớp hướng thật; kiểm toàn track và hai biên frame 5–6, 9–10; không còn bước nhảy sai vượt 120° |
| sequence_03 | track 4 và 6, bước chuyển 11–12; LBL; cam01 | Rework | flags_03.csv dòng 4–5; audit_log.csv dòng 6–7: track 4 x=23,030 → 31,476 m; track 6 x=31,536 → 23,092 m trong 0,1 s, cùng khoảng 84 m/s | Sửa một sự kiện hoán đổi ID giữa hai track; kiểm liên kết từ frame 12 trở đi và toàn quỹ đạo; tốc độ không vượt 50 m/s và ID nhất quán |
| sequence_03 | cam05, frame 0–9; SNS, đồng bộ có thể thuộc PRC | Rework | flags_03.csv dòng 2 và audit_log.csv dòng 4: trung vị chênh theo frame 9,7 px > 6 px; P1: trung vị nhóm đoạn 0–9 là 1,93/12,48 px | Kiểm timestamp và sửa ghép thời gian; xác nhận lại chênh xe chạy−xe đỗ không quá 6 px với cùng cách tính; chưa suy ra độ trễ ms |
| sequence_03 | cam03 và phần ngoài các phạm vi đã xác nhận | Hold | Chưa có lượt cam03; các cờ chỉ xác nhận các đoạn nêu trên | Bổ sung kiểm mẫu trước Release; không coi các frame còn lại tự động sạch |
| sequence_04 | track 5, frame 0–19; LBL; cam01 | Rework | flags_04.csv dòng 2; audit_log.csv dòng 8: dài 9,50 m, vượt dải Car 3–6 m | Đo lại vật thật, kiểm lớp và khả năng gộp nhiều vật; sửa đúng nguyên nhân rồi kiểm toàn track; không ép về 6 m chỉ để qua ngưỡng |
| sequence_04 | track 90, frame 4–11; nguyên nhân chưa rõ; cam01 | Hold | flags_04.csv dòng 3; audit_log.csv dòng 9: trước lọc có 39/37/32/37/39/36/40/33 điểm, sau lọc mặt đường còn 0 mỗi frame, dưới 10 điểm trong 8 frame | Cờ no_support được xác nhận đúng. Đã kiểm trực tiếp: điểm thô đều sát đáy, z từ −1,8217 đến −1,7719 m; không có điểm thân xe sau lọc. Cần đối chiếu vật thật và che khuất trước khi chốt ghost; chưa gán LBL/MDL cho track này |
| sequence_04 | cam03 / cam05 và phạm vi còn lại | Hold | Nhật ký chưa có lượt hai camera này | Kiểm bổ sung theo phạm vi; không mở rộng lỗi track 5 thành lỗi toàn sequence |
| sequence_05 | cam01, frame 12–19; SNS | Rework | [flags_holdout.csv](flags_holdout.csv) dòng 2: 0,75° > 0,5°; nhật ký dòng 10: P2 đã mở hình chiếu cam01 hai phía frame 12 trên CVAT, lệch xuất hiện từ frame 12 và giữ đến 19 | Hiệu chỉnh calibration đúng đoạn; kiểm lại đạt 0,5°; kiểm các biên frame 11–12 và 19–20 |
| sequence_05 | track 3 và 8, bước chuyển 14–15; LBL | Rework | [flags_holdout.csv](flags_holdout.csv) dòng 3–4: 95 và 91 m/s > 50 m/s; nhật ký dòng 11: P2 mở frame 14–15 trên CVAT, hai cuboid đổi vị trí cho nhau; ghép chéo 3→8 cách 0,04 m so với 9,46 m khi giữ ID | Sửa một sự kiện hoán đổi ID giữa hai track; kiểm liên kết từ frame 15 trở đi và toàn quỹ đạo; tốc độ không vượt 50 m/s và ID nhất quán |
| sequence_05 | cam03, cam05 và các phạm vi còn lại | Hold | Chưa có cờ gắn riêng cam03 hoặc cam05 | Kiểm mẫu ảnh trước khi xét Release |

## Quy ước QC6 và ngân sách

QC6 có 15 dòng: 5 Rework, 10 Hold; chưa có Release. Cờ track không có camera được quy vào cam01 theo nhật ký, không nhân lên các camera khác. flags_confirmed cộng lại bằng 8, flags_false bằng 0. Số 0 ở camera chưa kiểm không có nghĩa sạch.

seq04/cam01 ghi Rework do lỗi kích thước track 5, main_root_cause=LBL chỉ áp dụng lỗi này. Track 90 vẫn Hold riêng theo bảng trên. sync_signature=khong ở seq01/cam03 chỉ phản ánh chữ ký đoạn 8–19 phù hợp calibration, không chứng minh toàn camera không có lỗi đồng bộ. Các camera chưa đủ kiểm chứng đồng bộ để chua_kiem, kể cả camera có lỗi nhãn đã xác nhận.

Nhật ký ghi 8 lượt, còn 22 lượt theo hồ sơ. 4|9 và 4|8 là hai track quan sát trong cùng ảnh, không tự tách thành hai lần mở ảnh; tách các ID để rà giới hạn theo track thì mức tối đa là 2 lượt/track. Mỗi sequence tối đa hiện là 4 lượt. Cần P3/coach xác nhận quy ước track ghép; không tự thêm hoặc bớt lượt đã xem.

## Việc còn lại

- P3/P2 bổ sung kiểm mẫu sequence 02 và các phạm vi chưa kiểm trong quỹ còn lại; kiểm nguyên nhân thiếu hỗ trợ của track 90. Chỉ ghi lượt thực tế.
- Đã xong: P2 xác nhận 3/3 cờ holdout đúng trên CVAT và ghi 2 lượt vào nhật ký (dòng 10–11, reviewer P2). Còn 20/30 lượt. Quy ước reviewer nhiều người cần thống nhất lại với P3/coach vì khuyến nghị là một người duy nhất ghi nhật ký.
- Ngưỡng và nội dung phát hiện cờ giữ nguyên. Chỉ checked/correct được đồng bộ theo nhật ký mới. Không thay tag lock-d27. Nhật ký bổ sung sau tag không tự chứng minh thời điểm xem; nhóm cần xác nhận thời điểm thực tế nếu coach hỏi.
- P5 dùng các phạm vi Rework và Hold trong bảng, không trình bày 8 cờ là 8 lỗi độc lập hoặc 8/8 là không bỏ sót.

## Kiểm tra bổ sung bằng số liệu

Đã kiểm độc lập sequence 02 và track 90 bằng số liệu, với các kết quả tổng hợp ghi trong hồ sơ này. Sequence 02 đạt các phép kiểm số hiện có nhưng còn thiếu kiểm mẫu ảnh; track 90 xác nhận không có điểm trên mặt đáy quá 0,2 m trong 8 frame nhưng chưa rõ nguyên nhân. Cả hai tiếp tục Hold ở các phạm vi tương ứng. Phần kiểm bổ sung này không phát sinh lượt mở ảnh.

Đối chiếu bổ sung track 90: ở 16 hình chiếu (cam01/cam05 × frame 4–11), detection gần nhất cách tâm 146,941–158,919 px, vượt cổng ghép 120 px; IoU lớn nhất 0,03986. Kết hợp 0 điểm thân xe làm tăng nghi vấn ghost nhưng detection mô phỏng không thay được kiểm vật thật, nên giữ Hold về nguyên nhân.
