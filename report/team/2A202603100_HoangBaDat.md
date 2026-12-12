# Báo cáo cá nhân — Hoàng Bá Đạt - 2A202603100

## 1. Thông tin thành viên

- Họ tên: Hoàng Bá Đạt
- MSSV: 2A202603100
- Email: hdat2031@gmail.com
- STT trong nhóm (khớp `<số>.json`): 4 (`4.json`)
- Khúc phụ trách (frame): 11–16 (6 frame, gối frame 11 với STT 3 và frame 16 với STT 5)
- Vai trò trong nhóm: QC (`KIEM_CHEO.md`)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh chung ở frame 0 và frame 12 theo `GUIDELINE.md` để thống nhất lớp, kích thước, hướng và ngưỡng gán (≤ 40 m, ≥ 10 điểm LiDAR, thấy trong ảnh camera).
- Gán cuboid 3D (Phase 1) và gộp Track + gắn `gid` (Phase 2) cho khúc frame 11–16.
- Thực hiện vai trò QC: kiểm chéo khúc 16–24 của STT 5 (Nguyễn Đức Anh) và tổng hợp biên bản kiểm chéo vào `KIEM_CHEO.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12 trên CVAT, đối chiếu với cả nhóm để thống nhất 5 lớp (`Car`, `Van`, `Truck`, `Pedestrian`, `Cyclist`) và quy ước cắt bỏ vật đã rời khung ảnh camera.
- **Phase 1 (cuboid):** Gán đầy đủ 6 frame 11–16 (129 cuboid trong bản gốc `nop_bai/p1/goc/4.json`), điền đủ thuộc tính `occlusion`, `truncated`, `uncertain`, để trống `gid`, và phối hợp rà soát khớp 2 frame gối 11 và 16 trước mốc commit `Phase 1`.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc 16–24 của STT 5 (Đức Anh) cả ở Phase 1 (rà soát 16 khối đã căn chỉnh kích thước/vị trí cho khớp frame gối 16 và quỹ đạo) lẫn Phase 2 (xác nhận đủ 10 Track với `gid 8–18`, cố định kích thước, đúng `Occluded` và `Outside`), cập nhật vào `KIEM_CHEO.md`.
- **Phase 2 (tracking & `gid`):** Gộp Track bằng công cụ Merge (`M`) và điền đủ 14 `gid` (`6, 7, 8, 9, 10, 11, 12, 13, 14, 16, 17, 18, 19, 20`) khớp `SO_ID.csv` cho khúc 11–16 (`nop_bai/p2/4.json` và `nop_bai/p2/goc/4.json`); ghép thử 5 thành viên đạt 0 lỗi thiếu `gid`, 0 lỗi trùng `gid` và 0 lỗi khác `gid`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/4.json`, `nop_bai/p2/goc/4.json`
- Bản sau sửa: `nop_bai/p1/4.json`, `nop_bai/p2/4.json`
- Ghi nhận khác: `TEAM.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Nắm vững quy trình gán cuboid 3D trên 3 hình chiếu (Top, Side, Front) đối chiếu ảnh camera và cách gộp Track (`M`) gắn `gid` thống nhất theo nhóm trên CVAT.
- Rút kinh nghiệm cần thống nhất kỹ frame gối và kiểm tra `mutable` của `gid` sau khi Merge để tránh tách Track lẻ từng frame, đồng thời luôn giữ nguyên bản gốc trong `goc/` và không giải nén file backup trực tiếp vào thư mục Git.
