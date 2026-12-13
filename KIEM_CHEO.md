# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| 1 | 3 Đăng → 4 Đạt | 11–16 | Tất cả | Đúng lớp (xe thùng trắng thống nhất `Truck`), đúng hướng, không vẽ sau cam, khớp frame gối 11 | Đạt |
| P1 | Đạt (4) → Đức Anh (5) | 16–18 | Car (23.3, 6.5) & Pedestrian (24.6, 8.9) | Căn chỉnh lại kích thước/vị trí cho khớp frame gối 16 | Đã sửa |
| P1 | Đạt (4) → Đức Anh (5) | 19, 21–24 | Car (31.4, 6.9), Car (39.5, 6.8), Truck | Tinh chỉnh độ khít khối và vị trí theo quỹ đạo | Đã sửa |
| P2 | Đạt (4) → Đức Anh (5) | 16–24 | 10 Tracks (gid 8–18) | Đủ gid, giữ cố định kích thước, đúng Occluded (gid 11 f17–20) và Outside; Truck gid 9 giữ hết f24 theo SO_ID.csv | Đạt |
| P1 | Khiêm (1) → Thiên (2) | 3–7 | Ped3 (f5), Car4 (f4–7), Truck1 | Ped3 bị lệch tâm về phía Ped4 ở f5; điều chỉnh hướng Car4 về `+X` và siết cao độ đáy/nóc Truck1 | Đã sửa |
| P1 | Thiên (2) → Đăng (3) | 7–11 | Truck1 (gid 9), Ped ngoài FOV | Truck1 ở f7 bị gán `Van` thay vì `Truck`; bỏ 2 vật đã ra khỏi khung ảnh và vật vượt 40 m | Đã sửa |
| P1 | Đức Anh (5) → Khiêm (1) | 0–3 | Nhóm 5 Pedestrian, Truck1 | Siết lại `z_bottom` chạm khít vỉa hè/mặt đường và `z_top` ôm sát đỉnh đầu/nóc xe | Đã sửa |
| P2 | Khiêm (1) → Thiên (2) | 3–7 | 14 Tracks + 1 Shape (gid 1–15) | Khớp đủ `gid` tại frame gối 3 và 7, kích thước Track đồng nhất, bật `Outside` đúng frame rời vùng | Đạt |
| P2 | Thiên (2) → Đăng (3) | 7–11 | 15 Tracks + 3 Shapes (gid 2–20) | Chuẩn hóa kích thước lệch >15% ở frame gối 7 và 11, đồng bộ toàn bộ `gid` theo `SO_ID.csv` | Đã sửa |
| P2 | Đức Anh (5) → Khiêm (1) | 0–3 | 14 Tracks (gid 1–14) | Kiểm tra màu Instance liên tục qua 4 frame, không đổi ID hay đổi lớp giữa chừng | Đạt |
