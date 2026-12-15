# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 16h30 chiều thứ Tư (hoặc ngay phút cuối giữa 2 cuộc họp liên tiếp trong ngày) |
| Khách đang làm gì | Quản lý dự án (PM) vừa kết thúc cuộc họp 45 phút với 6 thành viên, cần chốt 5 đầu việc và gửi biên bản nhưng không kịp ghi tay vì 17h phải vào cuộc họp tiếp theo |
| Đang nhìn vào app, kênh nào | Cửa sổ Google Meet và lịch Google Calendar trên trình duyệt máy tính |

## Điểm nhúng

- Sản phẩm nằm ở: Ứng dụng add-on trên Google Workspace Marketplace gắn trực tiếp vào Google Calendar và Google Meet (tự động tham gia lịch họp theo quy tắc và gửi biên bản ngay vào email/luồng chat sau họp).

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 7.200.000 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 276,9 USD | channel, B14 |
| Ngân sách CAC | 64.615.248 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 47.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 1,4 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 74,8% | channel, B18 |

- Kết luận vùng chết: Doanh thu 276,9 USD/tháng nằm trọn trong vùng chết (50–1.000 USD/tháng); dù ngân sách CAC 12 tháng (64,6 triệu) gấp 1,4 lần chi phí Sales-led (47 triệu), thời gian hoàn vốn CAC lên tới 8,7 tháng và chu kỳ bán mất 14 tuần (với 2/7 hợp đồng chết ở phòng mua hàng) nên mô hình Sales-led không khả thi khi tiền công ty chỉ còn đủ chạy 9 tháng.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: PLG
- Lý do bằng số: Với doanh thu 7.200.000đ/tháng (276,9 USD/tháng) trong vùng chết và runway chỉ còn 9 tháng, Harbor Docs không thể nuôi đội bán hàng tốn 47.000.000đ/khách và chờ 14 tuần chốt deal; PLG qua Google Workspace Marketplace giúp trưởng nhóm tự cài ngay tại pain moment trên Google Calendar, dùng thử miễn phí 5 cuộc họp đầu rồi nâng cấp tự phục vụ gói phòng ban (giảm CAC xuống dưới 10 triệu và rút chu kỳ chuyển đổi xuống dưới 2 tuần).
- Tên công ty đối tác: Không áp dụng
- Đối tác được gì ngoài hoa hồng: Không áp dụng
- Nếu họ bỏ mình ngày mai, họ mất gì: Không áp dụng

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 10 đội nhóm dùng thử (mỗi nhóm 5–15 người), đạt tỷ lệ mở/chia sẻ biên bản ≥ 85% | Founder + Product Manager | Cài đặt tận tay add-on Google Calendar cho 10 nhóm quen, theo dõi log từng cuộc họp, phỏng vấn trực tiếp để tinh chỉnh mẫu biên bản và đóng gói bộ tài liệu an toàn dữ liệu rút ngắn bước duyệt IT. |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 150 đội nhóm cài mới từ Google Workspace Marketplace, chuyển đổi 15 khách trả phí (≥ 180.000đ/ghế, gói 15–40 ghế) | Growth Lead + 1 Kỹ sư tích hợp | Mở luồng tự phục vụ (miễn phí 5 cuộc họp, tự nâng cấp bằng thẻ/chuyển khoản), kích hoạt viral loop ở chân mỗi biên bản gửi đi; theo dõi đèn báo sớm Day 27: tỷ lệ mở biên bản (≥ 85%), số ghế dùng nặng (> 15 cuộc họp/tháng) và tỷ lệ kích hoạt trong 48 giờ. |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | 40 khách hàng doanh nghiệp trả phí, CAC tự phục vụ < 10.000.000đ và thời gian hoàn vốn < 3 tháng | CEO + Growth Lead | Chỉ mở rộng sang Microsoft Teams Marketplace và gói doanh nghiệp lớn (100+ ghế) sau khi ngách đội dự án/agency dùng Google Workspace đạt tỷ lệ gia hạn tháng 3 ≥ 90% và biên lãi gộp duy trì ≥ 70%. |
