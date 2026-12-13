# Báo cáo nhóm — Day 26

## 1. Thông tin nhóm

- Tên nhóm: SongDai
- Số thành viên: 5
- Thành viên, MSSV, khúc frame và vai trò: xem [TEAM.md](../../TEAM.md)

## 2. Quy trình phối hợp và hiệu chỉnh

- **Hiệu chỉnh đồng thuận (frame 0 và frame 12):** Cả 5 thành viên gán độc lập frame 0 và frame 12 trên CVAT 2.81.0, sau đó đặt cạnh nhau để đối chiếu số lượng vật, tên lớp, kích thước, cao độ đáy và hướng mũi khối. Các điểm bất đồng ban đầu chủ yếu xoay quanh việc phân loại xe buýt/thùng trắng (`Truck` vs `Van`), xe VW T4 xanh (`Van` vs `Car`), xử lý người bị che khuất một phần (< 10 điểm LiDAR), người chạm mép ảnh và xe đạp dựng không người.
- **Các quy ước đã chốt trong [QUYET_DINH.md](../../QUYET_DINH.md):**
  1. Xe buýt/thùng trắng chạy giữa đường hướng `+X` (chỉ thấy mặt sau): thống nhất lớp `Truck`, dựng kích thước thật ~`7.6 × 2.48 × 2.85 m`.
  2. Xe VW T4 xanh chạy ngược chiều: thống nhất lớp `Van`, bắt đầu gán khi vào phạm vi ≤ 40 m và có ≥ 10 điểm LiDAR.
  3. Hai người đi bộ sau xe hatchback xanh bên trái (frame 0–3): không gán khi < 10 điểm LiDAR, chỉ bắt đầu gán `Pedestrian` khi lộ đủ ≥ 10 điểm.
  4. Nhóm người đi bộ chạm mép phải ảnh camera: vẫn gán đủ kích thước thật với `truncated = có`; khi rời hẳn khung ảnh camera thì ngừng gán (không gán vật phía sau camera `x < 0`).
  5. Xe đạp dựng cạnh gốc cây/bãi xe và trụ điện/biển báo: không gán; `Cyclist` chỉ gán người đang ngồi đạp xe (gộp chung 1 khối).
- **Phối hợp Phase 1 & Phase 2:** Chia 25 frame thành 5 khúc gối nhau 1 frame (`0–3`, `3–7`, `7–11`, `11–16`, `16–24`), giữ nguyên bản gốc cá nhân trong `nop_bai/p1/goc/` và `nop_bai/p2/goc/`. Thực hiện kiểm chéo vòng tròn (`1→2→3→4→5→1`), ghi nhận vào [KIEM_CHEO.md](../../KIEM_CHEO.md), cấp `gid` nối tiếp từ STT 1 đến STT 5 vào [SO_ID.csv](../../SO_ID.csv) (tổng 20 `gid`) và ghép chuỗi bằng `tools/ghep.py`.

## 3. Số liệu bất đồng trước và sau xử lý

Ghi nhận số dòng trong `khac_biet_p1.csv` (so sánh bản gốc `nop_bai/p1/goc/` và bản sau sửa `nop_bai/p1/`) và `khac_biet_p2.csv` (ghép `--track` Phase 2):

| Phase | Số dòng bất đồng ban đầu | Số dòng sau khi xử lý | Loại lỗi gặp nhiều nhất |
|---|---:|---:|---|
| Phase 1 (`khac_biet_p1.csv`) | 54 | 0 | Lệch kích thước > 15% (21), chỉ 1 người gán do khác phạm vi/vật sau camera (29), khác lớp `Truck`/`Van`/`Car` (4) |
| Phase 2 (`khac_biet_p2.csv`) | 19 | 0 lỗi `gid`/lớp/hướng (19 cảnh báo nhỏ tại frame gối) | Lệch kích thước > 15% giữa các khúc sau khi cố định theo Track (11), lệch 1 frame vào/ra tại frame gối (8); **0 lỗi** `thiếu gid`, `khác gid`, `một gid cho hai khối`, `một gid có nhiều lớp` |

- **Kết quả ghép cuối:**
  - Phase 1 ([nop_bai/p1/nhom.json](../../nop_bai/p1/nhom.json)): **266 cuboid** trên 25 frame (0–24), **0 dòng** bất đồng tại các frame gối (`3`, `7`, `11`, `16`).
  - Phase 2 ([nop_bai/p2/nhom.json](../../nop_bai/p2/nhom.json)): **20 Track** (`gid` 1–20) khớp hoàn toàn với [SO_ID.csv](../../SO_ID.csv), không vỡ Track, không tráo `gid` qua các frame gối.

## 4. Ba ca khó nhất

1. **Xe tải/xe buýt thùng trắng chạy giữa đường (`gid 9`, frame 0–24):**
   - *Ý kiến khác nhau:* Bộ nhãn chỉ có 5 lớp (không có `Bus`), nên ở bản gốc Phase 1 xảy ra bất đồng lớp `Truck / Van` giữa khúc STT 2–3 (frame 7) và STT 3–4 (frame 11). Ngoài ra xe chỉ lộ mặt sau nên chiều dài khối dễ bị co ngắn khác nhau giữa các thành viên.
   - *Cách nhóm chốt & lý do:* Thống nhất lớp `Truck` cho toàn chuỗi 25 frame, dựng chiều dài theo kích thước thật ~`7.6 × 2.48 × 2.85 m`, hướng `+X` và giữ `gid 9` liên tục đến hết frame 24 (đã ghi vào `QUYET_DINH.md` mục 1).
2. **Xe Van VW T4 xanh chạy ngược chiều (`gid 14`, frame 1–21):**
   - *Ý kiến khác nhau:* Dáng xe trung gian giữa xe con và xe thùng nên ở bản gốc Phase 1 bị gán lẫn `Van / Car` giữa STT 3–4 (frame 11) và STT 4–5 (frame 16).
   - *Cách nhóm chốt & lý do:* Chốt lớp `Van` (minibus/xe chở người cỡ nhỏ), chỉ bắt đầu gán khi vào vùng ≤ 40 m và có ≥ 10 điểm LiDAR (từ frame 1) và giữ thống nhất `gid 14` tới frame 21 (`QUYET_DINH.md` mục 2).
3. **Vật ở phía sau camera (`x < 0`), quá 40 m hoặc bị che khuất tạm thời (`gid 11` frame 17–20; nhóm người tại frame 7, 11, 16):**
   - *Ý kiến khác nhau:* Ở bản gốc Phase 1, một số thành viên (STT 3, STT 4) gán cả cụm điểm LiDAR phía sau camera (`x < 0`) hoặc ở khoảng cách > 45 m (`x ≈ 45–46 m`), gây ra 29 dòng chênh lệch "chỉ một người gán" tại các frame gối. Ở Phase 2, xe đen coupe (`gid 11`) bị che khuất trong các frame 17–20.
   - *Cách nhóm chốt & lý do:* Chỉ gán vật nằm trong trường nhìn camera phía trước, khoảng cách ≤ 40 m và ≥ 10 điểm LiDAR; đặt `truncated = có` khi chạm mép ảnh, đặt `Outside (O)` khi rời hẳn khung ảnh, và đánh dấu `Occluded (Q)` cho `gid 11` ở frame 17–20 để giữ nguyên một Track duy nhất xuyên suốt chuỗi.

## 5. Tổng hợp đóng góp

Chi tiết đóng góp của từng thành viên nằm trong [TEAM.md](../../TEAM.md) và các tệp `report/team/<MSSV>_<HoTen>.md`:
- [2A202603244_HoangSyKhiem.md](2A202603244_HoangSyKhiem.md) — STT 1 (frame 0–3): Trưởng nhóm, quản lý repo & `TEAM.md`, chạy `tools/ghep.py`, nộp form Phase 1, kiểm chéo khúc 3–7.
- [2A202603270_HoangThuanThien.md](2A202603270_HoangThuanThien.md) — STT 2 (frame 3–7): Giữ guideline, cập nhật `QUYET_DINH.md`, kiểm chéo khúc 7–11.
- [2A202603229_PhanHaiDang.md](2A202603229_PhanHaiDang.md) — STT 3 (frame 7–11): Giữ sổ `SO_ID.csv`, cấp `gid` mới (`16–20`), kiểm chéo khúc 11–16.
- [2A202603100_HoangBaDat.md](2A202603100_HoangBaDat.md) — STT 4 (frame 11–16): QC, tổng hợp `KIEM_CHEO.md`, kiểm chéo khúc 16–24.
- [2A202603209_NguyenDucAnh.md](2A202603209_NguyenDucAnh.md) — STT 5 (frame 16–24): Kiểm hướng & kích thước (`khac_biet*.csv`), viết `group_report.md`, kiểm chéo khúc 0–3.

## 6. Nếu làm lại (đề xuất bổ sung guideline)

1. **Chốt kích thước chuẩn (template dimensions) ngay sau bước hiệu chỉnh:** Với các vật lớn chỉ thấy một mặt (như `Truck` `gid 9`) hoặc cụm `Pedestrian` xa, nên ghi rõ bộ kích thước `(dài × rộng × cao)` chuẩn vào `QUYET_DINH.md` để giảm lỗi lệch kích thước > 15% tại frame gối ở cả Phase 1 và Phase 2.
2. **Nhấn mạnh điều kiện trường nhìn camera ngay từ đầu Phase 1:** Bổ sung checklist nhanh kiểm tra tọa độ `x > 0` (trước camera) và `distance ≤ 40 m` trước khi xuất bản gốc `goc/`, tránh tốn thời gian lọc lại các khối phía sau camera hoặc quá xa.
3. **Thống nhất quy tắc khóa kích thước Track khi chuyển từ Phase 1 sang Phase 2:** Khi dùng `M` gộp Track ở Phase 2, các thành viên kề nhau nên đối chiếu lại kích thước cuboid và trạng thái `Outside (O)` đúng tại frame gối trước khi xuất file cuối để `khac_biet_p2.csv` đạt 0 dòng cảnh báo.
