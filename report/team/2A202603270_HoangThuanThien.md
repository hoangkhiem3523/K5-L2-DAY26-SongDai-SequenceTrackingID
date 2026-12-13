# Báo cáo cá nhân — Hoàng Thuận Thiên (2A202603270)

## 1. Thông tin thành viên

- Họ tên: (chờ thành viên tự điền)
- MSSV: (chờ thành viên tự điền)
- Email: (chờ thành viên tự điền)
- STT trong nhóm (khớp `2.json`): 2
- Khúc phụ trách (frame): 3–7 (gối frame 3 với STT 1, gối frame 7 với STT 3)
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`)

## 2. Phần việc phụ trách

Phụ trách gán cuboid 3D (Phase 1) và nối Track + `gid` (Phase 2) cho khúc `frame 3–7`, giữ và cập nhật sổ quyết định `QUYET_DINH.md` cho mọi tình huống biên ngoài guideline, và thực hiện kiểm chéo khúc `7–11` của STT 3.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tổng hợp kết quả so sánh của cả nhóm và ghi nhận 5 quyết định chuẩn vào `QUYET_DINH.md` (phân lớp `Truck`/`Van`, ngưỡng 10 điểm LiDAR cho người bị che sau xe xanh, quy tắc `truncated` ở mép ảnh, loại bỏ xe đạp dựng không người).
- **Phase 1 (cuboid):** Hoàn thành 67 cuboid trên 5 frame `3–7` (f3: 14, f4: 13, f5: 14, f6: 14, f7: 12), đảm bảo khớp 100% với STT 1 tại frame gối 3 và bổ sung `Car4` khi vào ngưỡng ≤ 40 m từ frame 4.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `7–11` của STT 3 (phát hiện `Truck1` bị gán nhầm `Van`, lọc bỏ các vật đã rời khỏi ảnh hoặc vượt 40 m) và tiếp thu góp ý từ STT 1 để chỉnh tâm `Ped3` ở frame 5 cùng hướng `Car4`.
- **Phase 2 (tracking & `gid`):** Kế thừa `gid` `1`–`14` từ STT 1 tại frame gối 3, cấp thêm `gid = 15` cho `Car4`, giữ đúng dạng Shape 1-frame có `gid = 1` cho `Ped5` tại frame 3 và đặt `Outside` đúng frame khi `Ped4` rời khung ảnh.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Sổ phụ trách & kiểm chéo: `QUYET_DINH.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Ghi rõ các ca biên vào `QUYET_DINH.md` ngay từ đầu giúp giảm mạnh tranh cãi về lớp (`Truck` vs `Van`) và vật bị che khuất. Ở Phase 2, việc xử lý đúng vật chỉ xuất hiện 1 frame tại điểm nối (`gid = 1` ở frame 3) giúp `tools/ghep.py --track` nối mượt với Track của STT 1 mà không bị tách ID.
