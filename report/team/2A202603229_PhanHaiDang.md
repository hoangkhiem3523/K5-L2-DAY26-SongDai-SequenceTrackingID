# Báo cáo cá nhân — PhanHaiDang-2A202603229

## 1. Thông tin thành viên

- Họ tên: Phan Hải Đăng
- MSSV: 2A202603229
- Email: (theo danh sách lớp K5-L2)
- STT trong nhóm (khớp `<số>.json`): 3
- Khúc phụ trách (frame): 7–11 (5 frame; gối frame 7 với STT 2 và frame 11 với STT 4)
- Vai trò trong nhóm: Giữ sổ ID (`SO_ID.csv`) và kiểm chéo khúc 11–16 của STT 4 (Hoàng Bá Đạt)

## 2. Phần việc phụ trách

- Gán cuboid 3D (Phase 1, chế độ Shape) cho toàn bộ đối tượng hợp lệ trong khúc frame 7–11.
- Gộp Track (`M`) và gán `gid` (Phase 2) cho khúc frame 7–11, tiếp nhận `gid` từ STT 2 tại frame 7 và cấp `gid` mới (`16–20`) cho các đối tượng mới xuất hiện từ frame 8 trở đi vào `SO_ID.csv`.
- Kiểm chéo khúc frame 11–16 của STT 4 (Hoàng Bá Đạt) và ghi nhận kết quả vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia hiệu chỉnh độc lập frame 0 và frame 12 cùng nhóm để thống nhất lớp (`Truck` cho xe buýt/thùng trắng, `Van` cho xe VW T4 xanh) và kích thước khối.
- **Phase 1 (cuboid):** Hoàn thành gán cuboid ở chế độ Shape cho khúc frame 7–11 (không gán vật sau camera hoặc quá 40 m), xuất và nộp `nop_bai/p1/3.json` và bản gốc `nop_bai/p1/goc/3.json`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc 11–16 của STT 4 (Hoàng Bá Đạt), xác nhận đúng lớp (`Truck` cho xe thùng trắng), đúng hướng, không vẽ sau camera và khớp frame gối 11; cập nhật vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Hoàn thành gộp 18 Track và gán `gid` (`2–15` tiếp nối từ STT 2; `16–20` cấp mới) cho khúc frame 7–11, xử lý `truncated` ở mép ảnh và `Outside` khi vật rời khung hình, xuất và nộp `nop_bai/p2/3.json` và bản gốc `nop_bai/p2/goc/3.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/3.json`, `nop_bai/p2/goc/3.json`
- Bản sau sửa: `nop_bai/p1/3.json`, `nop_bai/p2/3.json`
- Ghi nhận khác: `SO_ID.csv` (`gid` 16–20), `KIEM_CHEO.md` (dòng `3 Đăng → 4 Đạt`, frame `11–16`)

## 5. Tự đánh giá và bài học rút ra

- Nắm vững quy tắc gán cuboid 3D theo trường nhìn camera (không gán vật phía sau camera dù có điểm LiDAR) và phân biệt rõ các lớp dễ nhầm (`Truck` vs `Van`, `Pedestrian` vs `Cyclist`).
- Hiểu rõ quy trình giữ `gid` liên tục qua các frame gối giữa các thành viên, cách dùng `truncated` khi vật chạm mép ảnh và `Outside (O)` khi vật rời hẳn khỏi khung nhìn.
