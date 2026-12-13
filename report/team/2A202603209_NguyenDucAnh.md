# Báo cáo cá nhân — Nguyễn Đức Anh - 2A202603209

## 1. Thông tin thành viên

- Họ tên: Nguyễn Đức Anh
- MSSV: 2A202603209
- Email: nguyenducanhhd3838@gmail.com
- STT trong nhóm (khớp `<số>.json`): 5 (`5.json`)
- Khúc phụ trách (frame): 16–24 (9 frame; gối frame 16 với STT 4)
- Vai trò trong nhóm: Kiểm hướng & kích thước (`khac_biet*.csv`) + Viết báo cáo nhóm (`report/team/group_report.md`)

## 2. Phần việc phụ trách

- Tham gia hiệu chỉnh chung frame 0 và frame 12 theo `GUIDELINE.md` để thống nhất tiêu chuẩn vẽ cuboid và phân loại 5 lớp.
- Gán cuboid 3D (Phase 1) và gộp Track + gắn `gid` (Phase 2) cho khúc cuối frame 16–24.
- Kiểm chéo khúc frame 0–3 của STT 1 (Hoàng Sỹ Khiêm), rà soát sai lệch hướng/kích thước từ `khac_biet_p1.csv`, `khac_biet_p2.csv` và tổng hợp báo cáo nhóm `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia gán độc lập frame 0 và frame 12, đối chiếu với nhóm để chốt hướng mũi khối `+X` cho xe thùng trắng (`Truck`) và tiêu chí loại bỏ vật ra khỏi trường nhìn camera.
- **Phase 1 (cuboid):** Gán đầy đủ 62 cuboid chế độ Shape cho 9 frame cuối 16–24 (`nop_bai/p1/goc/5.json` và `nop_bai/p1/5.json`), phối hợp cùng STT 4 (Hoàng Bá Đạt) tinh chỉnh lại kích thước/vị trí cho khớp frame gối 16 và quỹ đạo di chuyển ở các frame 19, 21–24.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc 0–3 của STT 1 (Hoàng Sỹ Khiêm), đối chiếu hướng mũi khối, kích thước và số lượng vật (điều chỉnh từ 56 xuống 55 khối ở bản sau sửa Phase 1); phân tích file `khac_biet_p1.csv` (giảm từ 54 xuống 0 dòng) và `khac_biet_p2.csv` (0 lỗi `gid`/lớp/hướng).
- **Phase 2 (tracking & `gid`):** Gộp 10 Track (`gid` `8, 9, 11, 12, 13, 14, 15, 16, 17, 18`) khớp `SO_ID.csv` cho khúc 16–24, xử lý đúng `Occluded` cho xe đen coupe `gid 11` (frame 17–20), `Outside` cho các vật rời khung hình và giữ `Truck` `gid 9` tới hết frame 24; xuất `nop_bai/p2/5.json` và `nop_bai/p2/goc/5.json`, đồng thời hoàn thiện `report/team/group_report.md`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Ghi nhận khác: `report/team/group_report.md`, `KIEM_CHEO.md`, `SO_ID.csv`

## 5. Tự đánh giá và bài học rút ra

- Nắm chắc cách căn chỉnh hướng và kích thước khối 3D ổn định theo quỹ đạo dài (9 frame cuối 16–24) cũng như cách đánh dấu `Occluded (Q)` khi vật bị che khuất tạm thời để không làm đứt Track.
- Hiểu cách đọc và phân tích báo cáo bất đồng `khac_biet_p1.csv`, `khac_biet_p2.csv` nhằm phối hợp cả nhóm xử lý triệt để các lỗi tại frame gối trước khi nộp bài.
