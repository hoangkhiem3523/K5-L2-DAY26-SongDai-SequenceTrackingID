# Báo cáo cá nhân — Hoàng Thuận Thiên - 2A202603270

## 1. Thông tin thành viên

- Họ tên: Hoàng Thuận Thiên
- MSSV: 2A202603270
- Email: thienhoang20803@gmail.com
- STT trong nhóm (khớp `<số>.json`): 2 (`2.json`)
- Khúc phụ trách (frame): 3–7 (5 frame; gối frame 3 với STT 1 và frame 7 với STT 3)
- Vai trò trong nhóm: Giữ guideline (`QUYET_DINH.md`)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh đồng thuận frame 0 và frame 12, ghi chép và cập nhật đầy đủ các quyết định của nhóm vào `QUYET_DINH.md`.
- Gán cuboid 3D (Phase 1) và gộp Track + gắn `gid` (Phase 2) cho khúc frame 3–7.
- Kiểm chéo khúc frame 7–11 của STT 3 (Phan Hải Đăng) và phối hợp xử lý các bất đồng tại frame gối 3 và 7.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia gán độc lập frame 0 và frame 12, tổng hợp và ghi nhận 5 quy ước chính của nhóm vào `QUYET_DINH.md` (phân loại `Truck` cho xe thùng trắng, `Van` cho xe VW T4 xanh, ngưỡng ≥ 10 điểm LiDAR, xử lý `truncated` ở mép ảnh và không gán xe đạp dựng không người).
- **Phase 1 (cuboid):** Hoàn thành gán 67 cuboid chế độ Shape cho khúc frame 3–7 (lưu `nop_bai/p1/2.json` và bản gốc `nop_bai/p1/goc/2.json`), rà soát khớp kích thước, lớp và hướng với STT 1 tại frame 3 và STT 3 tại frame 7.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc 7–11 của STT 3 (Phan Hải Đăng), phát hiện và phối hợp xử lý các khác biệt về lớp (`Truck / Van` ở frame 7) và lọc bỏ các vật ngoài phạm vi 40 m / phía sau camera để đưa bất đồng Phase 1 về 0.
- **Phase 2 (tracking & `gid`):** Gộp 14 Track (`gid` 2–14 tiếp nối từ STT 1 và cấp mới `gid 15` cho xe hatchback đen đỗ bên trái thứ 4 bắt đầu từ frame 4), xử lý `truncated` cho nhóm người đi bộ mép phải ảnh, xuất và nộp `nop_bai/p2/2.json` cùng bản gốc `nop_bai/p2/goc/2.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/2.json`, `nop_bai/p2/goc/2.json`
- Bản sau sửa: `nop_bai/p1/2.json`, `nop_bai/p2/2.json`
- Ghi nhận khác: `QUYET_DINH.md` (5 quy ước), `SO_ID.csv` (`gid` 15), `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Hiểu rõ tầm quan trọng của việc ghi lại quy ước cụ thể ngay sau bước hiệu chỉnh (`QUYET_DINH.md`) giúp cả nhóm có căn cứ thống nhất khi gặp các ca ranh giới (`Truck` vs `Van`, `truncated` vs `Outside`).
- Thành thạo thao tác gán cuboid 3D trên CVAT, nối Track bằng `M` và kiểm tra liên tục `gid` qua 2 đầu frame gối (frame 3 và frame 7).
