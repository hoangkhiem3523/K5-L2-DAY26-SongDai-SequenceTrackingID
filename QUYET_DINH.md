# Sổ quyết định

| # | Frame, vật | Câu hỏi | Đã chốt | Người ghi |
|---|---|---|---|---|
| 1 | Frame 0–12, xe buýt/thùng trắng chạy giữa đường | Bộ nhãn chỉ có 5 lớp (không có `Bus`), gán lớp nào và chiều dài bao nhiêu? | Chốt lớp `Truck`; do chỉ thấy mặt sau nên dựng khối theo kích thước thật ~7.6 × 2.48 × 2.85 m, hướng `+X`. | Hoàng Thuận Thiên |
| 2 | Frame 0–12, xe VW T4 xanh chạy ngược chiều | Gán `Car` hay `Van`, bắt đầu gán từ frame nào? | Chốt lớp `Van` (minibus/xe thùng chở người cỡ nhỏ), bắt đầu gán khi cụm điểm vào ngưỡng ≤ 40 m từ xe ghi hình và có ≥ 10 điểm LiDAR. | Hoàng Thuận Thiên |
| 3 | Frame 0–3, 2 người đi sau xe hatchback xanh bên trái | Có thấy đầu trong ảnh RGB nhưng bị xe che tia LiDAR (< 10 điểm), có gán không? | Không gán ở các frame < 10 điểm LiDAR; khi sang các frame sau lộ đủ ≥ 10 điểm mới bắt đầu gán `Pedestrian`. | Hoàng Thuận Thiên |
| 4 | Frame 3–7, nhóm 5 người đi bộ vỉa hè phải ra mép phải ảnh | Khi người chạm mép phải ảnh camera xử lý thuộc tính thế nào? | Vẫn gán đủ kích thước thật, đặt `truncated = có`; khi rời hẳn khỏi khung ảnh camera thì không gán nữa. | Hoàng Thuận Thiên |
| 5 | Frame 0–24, xe đạp dựng cạnh gốc cây/bãi xe và trụ điện | Xe đạp dựng không người và các trụ đèn/biển báo có gán không? | Không gán xe đạp dựng không người; `Cyclist` chỉ gán người đang ngồi đạp xe (gộp 1 khối cả người và xe). | Hoàng Thuận Thiên |
