# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Có thể xảy ra sai sót với tên riêng, số liệu nói nhanh hoặc thuật ngữ chuyên ngành, nên Harbor Docs không cam kết tỷ lệ lỗi bằng 0 mà kiểm soát bằng 3 lớp: (1) mọi đầu việc và quyết định trong biên bản đều gắn mốc thời gian (timestamp) dẫn thẳng về đoạn âm thanh gốc để người họp bấm nghe kiểm chứng trong 5 giây; (2) cơ chế chế độ nháp (draft-first) cho phép người chủ trì duyệt trước khi phát hành cho đối tác bên ngoài; (3) đội QA nội bộ kiểm tra mẫu định kỳ theo chuẩn eval (hiện đạt 85% biên bản được mở/chia sẻ) và tự động gắn cờ cảnh báo khi chất lượng âm thanh thấp.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không. Toàn bộ file ghi âm cuộc họp, bản gỡ băng (transcript), biên bản và danh sách người tham dự của doanh nghiệp được xử lý qua API thương mại có điều khoản zero-data-retention / không dùng dữ liệu khách hàng để huấn luyện mô hình (ghi rõ trong Phụ lục Xử lý Dữ liệu — DPA). File ghi âm và biên bản được mã hóa khi truyền (TLS 1.3) và khi lưu trữ (AES-256), tách biệt hoàn toàn theo từng doanh nghiệp (tenant isolation), và quản trị viên có quyền tự thiết lập lịch tự động xóa ghi âm gốc sau 30, 90 hoặc 365 ngày.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Doanh nghiệp luôn giữ toàn quyền sở hữu dữ liệu và có thể tự xuất toàn bộ kho dữ liệu bất cứ lúc nào bằng nút "Xuất toàn bộ dữ liệu" (One-click Export) ra định dạng mở tiêu chuẩn: file âm thanh `.mp3/.wav`, bản gỡ băng và biên bản dạng `.docx`, `.md`, `.json`. Trong hợp đồng dịch vụ cam kết thông báo trước tối thiểu 60 ngày nếu ngừng cung cấp dịch vụ, duy trì cổng tải dữ liệu đọc-chỉ suốt thời gian chuyển đổi và cấp chứng nhận xóa sạch dữ liệu (Certificate of Destruction) sau khi khách xác nhận đã tải xong.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Báo cáo kiểm thử trên tập cuộc họp mẫu tiếng Việt/Anh: tỷ lệ biên bản được mở hoặc chia sẻ đạt 85%, danh sách lỗi thường gặp ở phòng ồn và quy tắc gắn cờ cảnh báo. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Phụ lục DPA mẫu và bảng phân định trách nhiệm khi sai lệch biên bản; người làm: Founder + cố vấn pháp lý, deadline 25/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Tài liệu quy trình chế độ nháp (draft-first), quyền thu hồi biên bản và nút ngắt bot ghi âm khẩn cấp; người làm: Tech Lead, deadline 28/12/2026. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Bảng tính `3-cost-price.xlsx`: chi phí 6.356đ/job hoàn thành, giá bán 180.000đ/ghế, biên lãi gộp 74,8%, ngưỡng chịu tải tới 13,2 ghế dùng nặng/40 ghế. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Đã có | Dashboard vận hành theo dõi tỷ lệ mở biên bản (85%), phân bổ ghế dùng nặng (4/40 ghế), tỷ lệ deal tắc ở procurement (2/7) và đường chạy tiền mặt 9 tháng. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng 4 chỉ số gửi COO: số biên bản được dùng, tổng giờ công ghi chép tiết kiệm, tiền công quy đổi so với phí phần mềm và mức độ sử dụng theo phòng ban. |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số biên bản họp thực tế được mở hoặc chia sẻ | 286 biên bản (trên 336 cuộc họp) | Chứng minh nhân viên thực sự dùng sản phẩm hàng ngày chứ không mua bỏ không. |
| Tổng giờ công ghi chép tiết kiệm được | 143 giờ công (286 biên bản × 30 phút) | Quy đổi trực tiếp ra năng suất làm việc trả lại cho đội ngũ quản lý và nhân sự. |
| Giá trị tiết kiệm quy ra tiền so với chi phí gói | 21.420.000 đ tiết kiệm / 7.200.000 đ chi phí (ROI 3,0 lần) | Trả lời ngay câu hỏi của COO và tài chính: bỏ 1 đồng mua Harbor Docs thu về gần 3 đồng giờ công. |
| Tỷ lệ ghế đang dùng và cảnh báo ghế dùng nặng | 26/40 ghế hoạt động (4 ghế vượt 15 cuộc/tháng) | Giúp lãnh đạo quản lý giấy phép minh bạch, tránh lãng phí ghế không dùng và chủ động điều phối hạn mức. |
