# Biên bản kiểm chéo

| Phase | Người kiểm → chủ khúc | Frame | Vật | Vấn đề | Đã sửa |
|---|---|---|---|---|---|
| P1 | Khiêm (1) → Thiên (2) | 3–7 | Tất cả (67 khối) | Đúng lớp (`Truck` xe thùng trắng, `Van` VW T4 xanh), độ khít khối và hướng đạt, khớp frame gối 3 | Đạt |
| P1 | Thiên (2) → Đăng (3) | 7–11 | Xe thùng trắng (32.1, 0.4) & nhóm vật xa/sau cam | Khác lớp `Truck / Van` ở frame 7 và lọc bớt các khối ngoài vùng 40 m / sau camera (216 → 66 khối) | Đã sửa |
| P1 | Đăng (3) → Đạt (4) | 11–16 | Tất cả | Đúng lớp (xe thùng trắng thống nhất `Truck`), lọc bỏ vật sau camera (`x < 0`), đúng hướng, khớp frame gối 11 | Đã sửa |
| P1 | Đạt (4) → Đức Anh (5) | 16–18 | Car (23.3, 6.5) & Pedestrian (24.6, 8.9) | Căn chỉnh lại kích thước/vị trí cho khớp frame gối 16 | Đã sửa |
| P1 | Đạt (4) → Đức Anh (5) | 19, 21–24 | Car (31.4, 6.9), Car (39.5, 6.8), Truck | Tinh chỉnh độ khít khối và vị trí theo quỹ đạo | Đã sửa |
| P1 | Đức Anh (5) → Khiêm (1) | 0–3 | Tất cả (56 → 55 khối) | Loại bỏ 1 khối dư chưa đủ điều kiện, khớp kích thước và hướng tại frame gối 3 | Đã sửa |
| P2 | Khiêm (1) → Thiên (2) | 3–7 | 14 Tracks (gid 2–15) | Khớp `gid` tiếp nối từ STT 1 (`2–14`), cấp mới `gid 15` từ frame 4 đúng `SO_ID.csv`, đúng `truncated` mép phải | Đạt |
| P2 | Thiên (2) → Đăng (3) | 7–11 | 18 Tracks (gid 2–20) | Khớp `gid` nối từ frame 7, cấp mới `gid 16–20` đúng `SO_ID.csv`, không trùng/thiếu `gid` | Đạt |
| P2 | Đăng (3) → Đạt (4) | 11–16 | 14 Tracks (gid 6–14, 16–20) | Đủ `gid` khớp `SO_ID.csv`, không tráo ID tại frame gối 11, giữ ổn định lớp và hướng | Đạt |
| P2 | Đạt (4) → Đức Anh (5) | 16–24 | 10 Tracks (gid 8–18) | Đủ gid, giữ cố định kích thước, đúng Occluded (gid 11 f17–20) và Outside; Truck gid 9 giữ hết f24 theo SO_ID.csv | Đạt |
| P2 | Đức Anh (5) → Khiêm (1) | 0–3 | 14 Tracks (gid 1–14) | Khởi tạo đủ 14 `gid` gốc khớp `SO_ID.csv`, hướng và kích thước ổn định qua frame 0–3 | Đạt |
