# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 6.356 đ | cost, B40 |
| Giá sàn (3 ×) | 19.069 đ / job (136.155 đ / ghế) | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 17.640.000 đ / tháng (441.000 đ / ghế) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 180.000 đ / ghế / tháng | price, B6 |
| Biên lãi gộp | 74,8% | price, B21 |
| Ngưỡng sống còn | 13,2 ghế dùng nặng | price, B34 |
| Eval hiện tại | 4,0 ghế dùng nặng | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,1325 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,1325 USD | cost, B20 |
| Cache tiết kiệm | 0,0% | cost, B21 |
| Tổng chi phí một tháng | 1.815.396 đ | cost, B38 |
| Chi phí mỗi job thử | 5.403 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Khách hàng (người dự họp) tự xem và chỉnh nhanh biên bản nếu cần, không có ca chuyển nhân sự hỗ trợ bên Harbor Docs, nên chỉ tính chi phí QA nội bộ khoán 200.000đ/tháng vào chi phí sản phẩm.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công ra 12,6–17,6 triệu/tháng (50–70% của 25,2 triệu tiền công ghi chép 336 cuộc họp), còn trần theo giá trị chỉ ra 2,1–5,4 triệu/tháng (10–25% của 21,42 triệu thời gian tiết kiệm trên 285,6 biên bản được mở), chênh nhau hơn 3 lần; chọn cách **Nhân công** vì khách hàng doanh nghiệp dễ tự kiểm nhất từ lịch họp và mức lương 150.000đ/giờ, đồng thời trần theo giá trị (133.875đ/ghế) thấp hơn cả giá sàn 136.155đ/ghế.

## Ngưỡng sống còn

- Một câu: Ở giá đề xuất 180.000đ/ghế/tháng, ngưỡng sống còn để giữ biên lãi gộp ≥ 60% là tối đa 13,2 ghế dùng nặng (40 cuộc họp/tháng) trong gói 40 ghế, trong khi thực tế hiện tại mới có 4 ghế (dư 9,2 ghế an toàn — cải thiện rõ so với giá cũ 120.000đ/ghế vốn chỉ chịu tối đa 4,9 ghế là gãy mô hình), và cơ chế hạn mức Hybrid 15 cuộc họp/ghế sẽ chặn triệt để rủi ro vượt ngưỡng.
