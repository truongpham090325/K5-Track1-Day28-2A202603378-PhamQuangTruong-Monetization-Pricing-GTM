# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng AI ghi âm, chuyển giọng nói thành văn bản và tóm tắt cuộc họp cho doanh nghiệp. | Phần mềm (ngân sách IT/SaaS) | Trưởng phòng IT và Phòng mua hàng (Procurement) | Tính năng ghi âm tích hợp sẵn của Google Meet, Microsoft Teams, Zoom hoặc công cụ giá rẻ 8–10 USD/ghế. |
| Câu B · nhận một phần việc đang có người làm | Thư ký biên bản tự động cho doanh nghiệp 40+ nhân sự: ghi nhận quyết định, đầu việc sau họp và gửi người dự trong 3 phút, thay 30 phút ghi chép thủ công mỗi cuộc họp. | Vận hành / nhân sự (chi phí giờ công họp của khối vận hành) | Giám đốc Vận hành (COO) hoặc Trưởng khối Kinh doanh / Dự án | Chi phí giờ công nhân sự văn phòng ngồi ghi chép biên bản (150.000đ/giờ × 0,5 giờ = 75.000đ/cuộc họp, tương đương 25,2 triệu/tháng cho 336 cuộc họp). |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Định vị theo túi vận hành và nhân sự giúp Harbor Docs được duyệt bởi COO hoặc Trưởng khối (người trực tiếp mất giờ công nhân viên và chịu hậu quả quên đầu việc sau họp) và được so với 25,2 triệu/tháng tiền công ghi chép thủ công, thay vì rơi vào túi phần mềm IT nơi 2/7 hợp đồng bị tắc ở phòng mua hàng và bị ép giá với tính năng miễn phí của Meet/Teams.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Ghi chép biên bản, tổng hợp quyết định, đầu việc (action items) và gửi lại cho toàn bộ người tham dự sau mỗi cuộc họp 45 phút. |
| 2. Hôm nay ai làm | Quản lý dự án (PM), thư ký cuộc họp hoặc chính nhân sự tham dự vừa họp vừa gõ tay rồi dành thêm thời gian chỉnh sửa và gửi email/chat. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Một doanh nghiệp điển hình 40 ghế có 336 cuộc họp/tháng × 30 phút ghi chép = 168 giờ công/tháng × 150.000đ/giờ = 25.200.000đ/tháng chi phí ẩn, chưa kể rủi ro bỏ sót cam kết với khách hàng. |
| 4. Ai duyệt khoản đó | Giám đốc Vận hành (COO) hoặc Trưởng phòng Ban (VP Operations / Head of Delivery) — người nắm ngân sách vận hành và năng suất đội ngũ. |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Ghi âm cuộc họp và chuyển giọng nói thành văn bản (xử lý sau họp) | Sản phẩm nhận | Xử lý tự động sau khi cuộc họp kết thúc, không cần trực tiếp thời gian thực. |
| Trích xuất tóm tắt, quyết định chính, danh sách đầu việc và gửi cho người dự | Sản phẩm nhận | Tự động gửi qua email/chat kèm mốc thời gian (timestamp) để đối chiếu. |
| Rà soát, chỉnh sửa thuật ngữ nội bộ hiếm hoặc chốt lại quyết định nhạy cảm | Vẫn để người | Người chủ trì xem lướt và sửa nhanh trước khi phát hành cho khách hàng bên ngoài. |
| Theo dõi tiến độ thực thi, đốc thúc và phê duyệt kết quả công việc sau họp | Vẫn để người | Quản lý dự án và nhân sự phụ trách tự theo dõi trên công cụ quản trị công việc. |

## Định nghĩa một job

- Một job là: Một cuộc họp được Harbor Docs ghi âm, tạo biên bản có cấu trúc (tóm tắt + đầu việc) gửi đi và có ít nhất một người tham dự mở xem hoặc chia sẻ biên bản đó trong vòng 7 ngày.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Khách trả tiền cho biên bản thực sự dùng được để tiết kiệm 30 phút ghi chép, không phải cho file âm thanh thô hay một lần gọi mô hình. |
| Đếm tự động được không? Đếm bằng gì? | Có. Đếm tự động bằng sự kiện log `minutes_opened` hoặc `minutes_shared` gắn với `meeting_id` (hiện đạt 85% số cuộc họp, tương đương 285,6 biên bản/tháng). |
| Viết thành câu chặt được không? | Có. Tiêu chí nhị phân rõ ràng: biên bản đã gửi và có ít nhất 1 lượt mở/chia sẻ bởi người tham dự trong 7 ngày sau họp. |
