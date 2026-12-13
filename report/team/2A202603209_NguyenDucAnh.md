# Báo cáo cá nhân — Nguyễn Đức Anh (2A202603209)

## 1. Thông tin thành viên

- Họ tên: (chờ thành viên tự điền)
- MSSV: (chờ thành viên tự điền)
- Email: (chờ thành viên tự điền)
- STT trong nhóm (khớp `5.json`): 5
- Khúc phụ trách (frame): 16–24 (gối frame 16 với STT 4)
- Vai trò trong nhóm: Kiểm hướng & kích thước (`khac_biet*.csv`) + Viết báo cáo nhóm (`report/team/group_report.md`)

## 2. Phần việc phụ trách

Phụ trách gán cuboid 3D và tracking `gid` cho đoạn cuối dài 9 frame (`16–24`), thực hiện kiểm chéo khúc `0–3` của STT 1, rà soát sai lệch hướng và kích thước trong `khac_biet_p1.csv` / `khac_biet_p2.csv`, và tổng hợp báo cáo nhóm `report/team/group_report.md`.

## 3. Đóng góp cụ thể

- **Hiệu chỉnh (frame 0 và 12):** Tham gia đối chiếu chuẩn lớp, kích thước và hướng trên frame mẫu; xác định rõ hướng quay đuôi (`+X`) của xe đỗ thứ 4 (`Car4`, `gid = 15`) khi nhìn cận cảnh ở các frame cuối để đồng bộ ngược lại cho đầu chuỗi.
- **Phase 1 (cuboid):** Hoàn thành 62 cuboid trên 9 frame `16–24` (bám theo độ dốc mặt đường tăng dần từ `z = -0.57` lên `+0.49`), tách rõ 3 người đi bộ đi ngược chiều sát nhau trên vỉa hè phải và đánh dấu `truncated = có` cho `Car2` (f17–18) và `Van1` (f20–21).
- **Kiểm chéo & sửa lỗi:** Kiểm chéo khúc `0–3` của STT 1 (góp ý siết đáy hộp sát vỉa hè và đỉnh hộp sát đầu/nóc), đồng thời rà bảng `khac_biet_p1.csv` / `khac_biet_p2.csv` để đồng bộ kích thước và loại bỏ sai lệch > 15% tại các frame gối.
- **Phase 2 (tracking & `gid`):** Nối 10 Track liên tục trên khúc `16–24` theo đúng `SO_ID.csv` (`gid` `8, 9, 11, 12, 13, 14, 15, 16, 17, 18`), đánh dấu `Occluded` cho `Car3` (`gid = 11`) bị `Van1` che ở frame `17–20` và giữ nguyên `gid = 15` cho `Car4` khi hiện lại từ frame 19.

## 4. Bằng chứng

- Bản gốc cá nhân: `nop_bai/p1/goc/5.json`, `nop_bai/p2/goc/5.json`
- Bản sau sửa: `nop_bai/p1/5.json`, `nop_bai/p2/5.json`
- Báo cáo & kiểm chéo: `report/team/group_report.md`, `KIEM_CHEO.md`

## 5. Tự đánh giá và bài học rút ra

Đoạn `16–24` có số vật ít hơn nhưng độ dốc mặt đường thay đổi mạnh và có nhiều ca che khuất tạm thời (`Car3`, `Car4`), nên việc kiểm tra đồng thời 3 hình chiếu và giữ cố định `gid` qua khoảng che khuất là yếu tố quyết định để không bị đứt Track khi ghép toàn nhóm.
