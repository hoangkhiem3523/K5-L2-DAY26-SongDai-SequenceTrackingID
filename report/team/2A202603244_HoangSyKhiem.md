# Báo cáo cá nhân — Hoàng Sỹ Khiêm - 2A202603244

## 1. Thông tin thành viên

- Họ tên: Hoàng Sỹ Khiêm
- MSSV: 2A202603244
- Email: hoangsikhiem3523@gmail.com
- STT trong nhóm (khớp `<số>.json`): 1 (`1.json`)
- Khúc phụ trách (frame): 0–3 (4 frame; gối frame 3 với STT 2)
- Vai trò trong nhóm: Trưởng nhóm (`TEAM.md`, ghép tệp bằng `tools/ghep.py`, quản lý repo & nộp form Phase 1)

## 2. Phần việc phụ trách

- Fork repo đề gốc sang `K5-L2-DAY26-SongDai-SequenceTrackingID` ở chế độ `public`, mời đủ 5 thành viên, khởi tạo các tệp sổ từ `mau/` và điền bảng phân công trong `TEAM.md`.
- Tham gia hiệu chỉnh chung frame 0 và frame 12 cùng cả nhóm.
- Gán cuboid 3D (Phase 1) và gộp Track + cấp `gid` khởi đầu (Phase 2) cho khúc frame 0–3.
- Kiểm chéo khúc frame 3–7 của STT 2 (Hoàng Thuận Thiên), chạy `tools/ghep.py` và `tools/kiem_tra.py`, quản lý mốc push commit `Phase 1` và nộp form Phase 1.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán độc lập frame 0 và frame 12 trên CVAT, cùng cả nhóm thống nhất lớp `Truck` cho xe thùng trắng, `Van` cho xe VW T4 xanh và ngưỡng ≥ 10 điểm LiDAR đối với 2 người đi bộ phía sau xe hatchback xanh.
- **Phase 1 (cuboid):** Gán đầy đủ cuboid chế độ Shape cho khúc frame 0–3 (56 cuboid ở bản gốc `nop_bai/p1/goc/1.json`, tinh chỉnh còn 55 cuboid khớp hoàn toàn frame gối 3 ở `nop_bai/p1/1.json`), chạy `tools/ghep.py` ghép bản nhóm `nop_bai/p1/nhom.json` (266 cuboid, 0 lỗi bất đồng) và push commit `Phase 1` đúng hạn.
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc 3–7 của STT 2 (Hoàng Thuận Thiên) ở cả Phase 1 và Phase 2, rà soát độ khít khối, đúng lớp (`Truck`, `Van`), khớp frame gối 3 và điều chỉnh lại 1 khối dư ở khúc 0–3 theo góp ý từ STT 5.
- **Phase 2 (tracking & `gid`):** Gộp 14 Track và khởi tạo cấp `gid` từ `1` đến `14` vào `SO_ID.csv` cho khúc frame 0–3 (`nop_bai/p2/1.json` và `nop_bai/p2/goc/1.json`), sau đó chạy `tools/ghep.py --track` ghép thành công 20 Track thống nhất toàn chuỗi vào `nop_bai/p2/nhom.json`.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Ghi nhận khác: `TEAM.md`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `SO_ID.csv` (`gid` 1–14), `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

- Nắm vững quy trình tổ chức nhóm gán nhãn 3D theo khúc gối frame, sử dụng `tools/ghep.py` để phát hiện bất đồng tại điểm nối và `tools/kiem_tra.py` để kiểm soát chất lượng bài nộp trước khi push.
- Rút kinh nghiệm cần chốt rõ bộ `gid` khởi đầu và kích thước chuẩn của từng đối tượng ngay khi kết thúc Phase 1 để quá trình bàn giao sang các thành viên khúc sau ở Phase 2 diễn ra trơn tru, hạn chế lệch kích thước tại frame gối.
