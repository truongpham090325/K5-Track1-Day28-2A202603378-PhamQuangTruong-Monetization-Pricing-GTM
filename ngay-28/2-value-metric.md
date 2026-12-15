# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Log hệ thống đo chính xác 85% biên bản AI tạo ra được người dự mở hoặc chia sẻ (285,6/336 cuộc họp/tháng), nhưng không thể chứng minh trực tiếp doanh thu hay quyết định kinh doanh đến từ biên bản. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Cao | AI tự động ghi âm, chuyển giọng nói thành chữ, viết biên bản có cấu trúc và gửi người dự mà không cần nhân sự can thiệp trong luồng xử lý; người dùng chỉ mở xem hoặc chỉnh nhỏ nếu cần. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Fireflies.ai | Ghi âm, chuyển giọng nói thành chữ và tạo biên bản tóm tắt cuộc họp cho đội nhóm doanh nghiệp | Hybrid: theo ghế / tháng kèm hạn mức lưu trữ và AI credits | Pro 10 USD/ghế/tháng (năm) hoặc 18 USD (tháng); Business 19 USD/ghế/tháng (năm); Enterprise 39 USD/ghế/tháng | https://fireflies.ai/pricing | 15/12/2026 |
| Otter.ai | Ghi chép tự động, tóm tắt biên bản và trích xuất đầu việc sau họp cho nhóm và doanh nghiệp | Hybrid: theo ghế / tháng kèm hạn mức phút ghi âm | Pro 8,33 USD/ghế/tháng (năm, tối đa 1.200 phút); Business 19,99 USD/ghế/tháng (năm, không giới hạn phút họp); Enterprise báo giá riêng | https://otter.ai/pricing | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Chọn Hybrid — tính phí nền theo ghế/tháng (180.000đ/ghế/tháng, gói doanh nghiệp 40 ghế) kèm hạn mức sử dụng 15 cuộc họp/ghế/tháng (gộp chung thành quỹ 600 cuộc họp/tháng cho toàn doanh nghiệp, vượt hạn mức tính thêm 15.000đ/cuộc họp).
2. Attribution và autonomy, bằng chứng: Attribution ở mức Trung bình (log đo được 85% biên bản được mở/chia sẻ nhưng không gắn được trực tiếp với doanh thu) và Autonomy ở mức Cao (AI xử lý trọn luồng sau họp không cần người), nên không chọn Outcome để tránh tranh chấp quy kết và không giữ thuần Seat không giới hạn vì 1 ghế dùng nặng 40 cuộc họp đã tốn 144.690đ tiền API+retry.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Ma trận Attribution Trung bình × Autonomy Cao nghiêng về thuần Usage, nhưng Harbor Docs giữ nền cố định theo ghế (Hybrid) vì doanh nghiệp B2B quen lập ngân sách theo đầu người hàng năm (như Fireflies.ai và Otter.ai) để dễ dự toán chi phí, đồng thời trần hạn mức cuộc họp giúp chặn rủi ro lỗ khi tỷ lệ ghế dùng nặng tăng cao.

## Nếu chọn hybrid

- Phần nền cố định mua được: 1 ghế người dùng/tháng (đã gồm quyền kết nối lịch họp, ghi âm, viết biên bản tự động, lưu trữ 12 tháng và chia sẻ nội bộ) kèm hạn mức 15 cuộc họp/ghế/tháng (được gộp chung toàn công ty, tức 600 cuộc họp/tháng cho gói 40 ghế); vượt hạn mức tính phí phụ trội 15.000đ/cuộc họp hoặc nâng gói mở rộng.
