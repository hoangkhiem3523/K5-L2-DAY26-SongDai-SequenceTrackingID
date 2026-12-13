# Báo cáo cá nhân — Hoàng Sỹ Khiêm (2A202603244)

## 1. Thông tin thành viên

- Họ tên: Hoàng Sỹ Khiêm
- MSSV: 2A202603244
- Email: hoangsikhiem3523@gmail.com
- STT trong nhóm (khớp `1.json`): 1
- Khúc phụ trách (frame): 0–3 (gối frame 3 với STT 2)
- Vai trò trong nhóm: Trưởng nhóm (`TEAM.md`, ghép `tools/ghep.py`, quản lý repo & nộp form Phase 1)

## 2. Phần việc phụ trách

Dựng khung repo công khai của nhóm SongDai, phân công 5 thành viên trong `TEAM.md`, gán cuboid 3D và tracking `gid` cho khúc đầu tiên (`frame 0–3`), kiểm chéo khúc `3–7` của STT 2, chạy `tools/ghep.py` ghép toàn bộ bài nhóm cho cả Phase 1 và Phase 2, xử lý toàn bộ sai lệch trong `khac_biet_p1.csv` / `khac_biet_p2.csv`, nộp form Phase 1 và chạy tự kiểm `tools/kiem_tra.py`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Gán mẫu frame 0, đối chiếu với nhóm để chốt các ca khó (xe thùng trắng gán `Truck`, VW T4 xanh gán `Van`, loại 2 người bị xe xanh che < 10 điểm LiDAR, đặt `truncated = có` cho người ở mép phải frame 3).
- **Phase 1 (cuboid):** Hoàn thành 56 cuboid trên 4 frame `0–3` (14 vật/frame: 3 Car, 1 Truck, 1 Van, 1 Cyclist, 8 Pedestrian), xuất bản gốc `nop_bai/p1/goc/1.json` và bản sau siết khít `nop_bai/p1/1.json`. Chạy ghép 5 thành viên, xử lý từ 54 dòng lệch xuống 0 dòng, xuất `nop_bai/p1/nhom.json` (266 cuboid) và commit `Phase 1` (`80d1bff`).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `3–7` của STT 2 (phát hiện và chỉnh tâm `Ped3` ở frame 5, hướng `Car4`, chiều cao `Truck1`), đồng thời siết lại cao độ đáy chạm mặt đường/vỉa hè và đỉnh ôm sát đầu/nóc cho toàn bộ 25 frame.
- **Phase 2 (tracking & `gid`):** Cấp bộ `gid` đầu tiên (`1`–`14`) cho khúc `0–3` (14 Track liên tục), phối hợp lập `SO_ID.csv` đủ 20 `gid` cho toàn chuỗi, chạy `tools/ghep.py --track` xử lý từ 19 dòng lệch xuống 0 dòng và xuất `nop_bai/p2/nhom.json` (20 Track hoàn chỉnh).

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/1.json`, `nop_bai/p2/goc/1.json`
- Bản sau sửa: `nop_bai/p1/1.json`, `nop_bai/p2/1.json`
- Sản phẩm ghép nhóm & sổ: `TEAM.md`, `nop_bai/p1/nhom.json`, `nop_bai/p2/nhom.json`, `SO_ID.csv`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Khó nhất khi làm nhóm 5 người trên dữ liệu 3D là đồng bộ ranh giới FOV camera, ngưỡng 40 m và kích thước vật tại 4 frame gối nhau (`3, 7, 11, 16`). Việc chốt sớm bảng `QUYET_DINH.md`, `SO_ID.csv` và kiểm tra trực quan 3 góc chiếu (Top/Side/Front) giúp giảm toàn bộ sai lệch về 0 và giữ ID liên tục xuyên suốt cả 25 frame.
