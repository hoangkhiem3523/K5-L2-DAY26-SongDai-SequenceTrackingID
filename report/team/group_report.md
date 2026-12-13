# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: SongDai (K5-L2)
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

Cả nhóm 5 thành viên thống nhất bộ chuẩn trên frame 0 và frame 12 trước khi chia khúc theo bảng 5 người (`0–3`, `3–7`, `7–11`, `11–16`, `16–24`, gối 1 frame tại các mốc `3, 7, 11, 16`). Các điểm bất đồng chính ở giai đoạn hiệu chỉnh gồm: phân loại xe buýt/thùng trắng giữa đường (`Truck` thay vì `Van`), phân loại xe VW T4 xanh (`Van` thay vì `Car`), quy tắc loại bỏ vật dưới 10 điểm LiDAR hoặc ngoài góc nhìn camera (như 2 người bị xe xanh che ở frame 0–3, các vật sau lưng xe ghi hình, xe đạp dựng không người), và đánh dấu `truncated = có` khi người đi bộ chạm mép phải ảnh. Toàn bộ 5 quy ước đã được ghi nhận trong [QUYET_DINH.md](../../QUYET_DINH.md).

## 3. Số liệu bất đồng trước và sau xử lý

Số dòng báo cáo trong `khac_biet_p1.csv` và `khac_biet_p2.csv` ở lần ghép đầu tiên và sau khi cả nhóm rà sửa kiểm chéo:

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 54 | 0 | Gán thừa vật ngoài FOV camera / > 40 m, lệch kích thước > 15%, khác lớp `Truck`/`Van` và `Car`/`Van` tại frame gối |
| Phase 2 (`khac_biet_p2.csv`) | 19 | 0 | Lệch kích thước Track > 15% giữa 2 người kề nhau tại frame gối `7, 11, 16` và dư vật ngoài khúc/FOV tại frame gối |

## 4. Ba ca khó nhất

1. **Xe buýt/thùng trắng chạy giữa đường (frame 0–24, `gid = 9`):** Bộ nhãn chỉ có 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`), không có lớp `Bus`, đồng thời LiDAR chỉ quét được mặt đuôi xe. Ban đầu có thành viên gán `Van` và dựng chiều dài/chiều cao khác nhau. Nhóm đối chiếu kích thước thực (> 6 × 2.3 m), chốt lớp `Truck`, giữ cố định kích thước `6.50 × 2.42 × 2.66 m` và ép đáy chạm mặt đường xuyên suốt 25 frame.
2. **Xe đỗ thứ 3 (`gid = 11`, frame 0–24) và thứ 4 (`gid = 15`, frame 4–24) bị che khuất hoàn toàn giữa chuỗi:** Khi xe Van xanh (`gid = 14`) và xe đạp (`gid = 10`) đi ngang qua ở các frame `7` và `17–20`, hai xe đỗ phía sau bị che khuất tạm thời rồi hiện lại. Ban đầu dễ bị tách thành 2 `gid` khác nhau (`gid = 15` và `gid = 21`). Nhóm kiểm tra vị trí cố định trên bản đồ 3D, gộp về chung một Track (`gid = 11` và `gid = 15`) và đánh dấu `Occluded` cho các frame bị che khuất.
3. **Đoạn đường lên dốc mạnh từ frame 16–24 (`z` mặt đường tăng từ `-0.57` lên `+0.49`) và nhóm 3 người đi ngược chiều sát nhau (`gid = 12, 13, 18`):** Độ cao mặt đường thay đổi liên tục khiến hộp dễ bị lơ lửng hoặc chìm xuống đất, còn 3 người đi vai kề vai dễ bị dính cụm điểm LiDAR. Nhóm fit mặt đất cục bộ theo từng frame để đáy hộp luôn chạm đất, tách cụm theo phần đầu/vai để giữ đúng 3 Track riêng biệt không nhảy ID.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và 5 tệp báo cáo cá nhân trong `report/team/<MSSV>_<HoTen>.md`. Toàn bộ 5 thành viên đều có tệp gốc nguyên vẹn trong `nop_bai/p1/goc/` và `nop_bai/p2/goc/`, tham gia kiểm chéo vòng tròn ghi nhận tại [KIEM_CHEO.md](../../KIEM_CHEO.md), và đồng bộ đủ 20 `gid` trong [SO_ID.csv](../../SO_ID.csv).

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. Bổ sung quy ước rõ cho nhóm xe buýt/xe khách cỡ vừa khi bộ nhãn không có lớp `Bus` (quy về `Truck` hay `Van`) và bảng kích thước mặc định cho vật chỉ thấy một mặt (rear-only).
2. Quy định bước lọc cứng góc nhìn camera (FOV) và ngưỡng 40 m ngay từ đầu Phase 1 để tránh gán nhầm vật sau lưng xe hoặc ngoài ảnh ở các frame gối.
3. Thống nhất kích thước `(l, w, h)` của từng vật ngay sau khi chốt `nhom_p1.json` để sang Phase 2 không phát sinh lỗi lệch > 15% tại các frame nối.
