# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): FivePerson
- Lớp / Level: L2
- Nhánh thực hiện: A / B / C
- Repo nhóm: `K5-L2-DAY27-FivePerson-FusionAudit`

## Thành viên

Phân công dự kiến cho 5 thành viên. Dùng bí danh P1–P5 khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên               | MSSV        | Email                           | Bí danh | Vai trò                                                               |
| --: | -------------------- | ----------- | ------------------------------- | ------- | --------------------------------------------------------------------- |
|   1 | Phạm Trọng Hiện      | 2A202603218 | hienpt.uia@gmail.com            | P1      | Trưởng guideline, chọn ngưỡng và ghi lý do trong `thresholds.yaml`    |
|   2 | Đặng Minh Huy        | 2A202603162 | huyd26566@gmail.com             | P2      | Chạy `labkit` và `fusion_checks_l2.py`, xuất các bảng kết quả         |
|   3 | Võ Nguyễn Thành Phát | 2A202603195 | vonguyenthanhphat2905@gmail.com | P3      | Trưởng nhật ký, ghi `audit_log.csv` và quản lý 30 lượt mở ảnh         |
|   4 | Hà Thanh Tùng        | 2A202603036 | tunggc.161@gmail.com            | P4      | Trưởng QC, kiểm tra bằng chứng và hoàn thành `qc6.csv`, `decision.md` |
|   5 | Trương Tuấn Vũ       | 2A202603078 | tvu562005@gmail.com             | P5      | Điều phối thời gian, tổng hợp báo cáo nhóm và chuẩn bị 5 slide        |

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 4.
- Xe chạy track: 7.
- Nhân chứng đang bất đồng (nếu có): Ở frame 0, một số cạnh cuboid lệch nhẹ so với cụm điểm LiDAR.

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
