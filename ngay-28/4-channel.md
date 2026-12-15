# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 21h30–23h30 các tối trong 2 tuần trước kỳ thi giữa kỳ / cuối kỳ |
| Khách đang làm gì | Sinh viên đang mở slide PDF Giải tích / môn đại cương và video bài giảng để ôn thi nhưng vướng công thức hoặc bài tập, nhắn hỏi nhưng TA đã hết giờ trực; cùng lúc giảng viên nhận hàng chục tin nhắn lặp lại về cùng một chương trên nhóm lớp |
| Đang nhìn vào app, kênh nào | Trang khóa học trên hệ thống LMS của trường (VNPT-LMS / Moodle) nơi lưu slide PDF, video bài giảng và diễn đàn hỏi đáp môn học |

## Điểm nhúng

- Sản phẩm nằm ở: Plugin tích hợp **LTI 1.3 / iframe** nhúng trực tiếp bên cạnh trình xem tài liệu & bài giảng trong trang môn học của **VNPT-LMS** (đăng nhập SSO bằng tài khoản sinh viên/giảng viên của trường, tự động đồng bộ danh sách môn học `course_id` và vai trò RBAC, không bắt sinh viên rời khỏi màn hình bài học đang mở).

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 12.150.000 đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 467,3 USD | channel, B14 |
| Ngân sách CAC | 98.279.029 đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 65.000.000 đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 1,5 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 56,5% | channel, B18 |

- Kết luận vùng chết: Doanh thu 1 Khoa là **467,3 USD/tháng**, nằm giữa **vùng chết (50–1.000 USD/tháng)**. Dù ngân sách CAC 12 tháng (98,3 triệu đ) gấp 1,5 lần chi phí đi bán trực tiếp (65 triệu đ), chu kỳ duyệt mua của trường đại học kéo dài 10–14 tuần nên nếu tự nuôi đội sales riêng đi gõ cửa từng Khoa sẽ rất dễ đứt dòng tiền; ngược lại, đi qua đối tác LMS đang có sẵn hợp đồng với nhà trường giúp cắt mạnh CAC trực tiếp mà vẫn giữ biên lãi gộp khỏe ở mức **56,5%** (trên mốc an toàn 50%) sau khi chia 25% doanh thu.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Doanh thu 1 Khoa (12,15 triệu đ ≈ 467,3 USD/tháng) nằm trong vùng chết, không đủ nuôi đội sales trực tiếp đi mở từng trường với chu kỳ 10–14 tuần. Đi qua kênh **Partner-led** với nhà cung cấp LMS đại học giúp tận dụng quan hệ sẵn có với Ban Giám hiệu/Trưởng Khoa, xuất hiện đúng Pain moment trên trang môn học LMS, và sau khi chia 25% doanh thu biên lãi gộp vẫn đạt **56,5%** (trên mốc 50%).
- Tên công ty đối tác: VNPT Edu (VNPT-LMS)
- Đối tác được gì ngoài hoa hồng: Có ngay mô-đun **Trợ giảng AI Socratic chống gian lận & kiểm duyệt HITL** đóng gói sẵn để nâng cấp gói LMS truyền thống, tạo lợi thế đấu thầu khi gia hạn hợp đồng chuyển đổi số với các trường đại học mà không phải tự nuôi đội AI/RAG.
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất kho học liệu đã được chuẩn hóa Vision OCR/LaTeX, hệ thống Video Checkpoint & Verified Cache tích lũy theo từng môn của các Khoa đang dùng, khiến giảng viên phản ứng khi phải quay lại trả lời thủ công và đối tác mất điểm khác biệt AI trước đối thủ LMS khác.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | Pilot 1 tháng trên 1–2 môn đại cương (~200 SV/môn, không ràng buộc hợp đồng năm) | Founder / Product Lead (Hùng) + 1 kỹ sư tích hợp | Owlly hỗ trợ nạp sẵn slide/đề cương ban đầu để giảng viên không ngại nhập liệu; chốt 3 chỉ số cổng: tỷ lệ SV tham gia, tỷ lệ câu hỏi tự động xử lý thành công (containment ≥ 80%), và phản hồi giảm tải từ GV/TA |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | Ký thỏa thuận phân phối pilot với VNPT Edu và triển khai thêm 4 Khoa trả phí (tổng ≥ 5 Khoa, ~60,8 triệu đ MRR) | Founder (đối tác & thương mại) + Technical Lead (tích hợp LTI 1.3) | Đóng gói plugin LTI 1.3 cho VNPT-LMS, đồng tổ chức 2 buổi demo cho Trưởng Khoa trong mạng lưới VNPT Edu; theo dõi đèn báo sớm Day 27: tỷ lệ duyệt học liệu trong 48h, containment hàng tuần ≥ 75%, tỷ lệ SV quay lại tuần 2 ≥ 40% |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | Mở rộng sang 15–20 Khoa khối Kỹ thuật – Tự nhiên (Toán, Lý, Tin học) tại 4–5 trường ĐH | Đội Partner Success (2 người) + Founder | Chỉ mở rộng khi đạt đủ 3 điều kiện cổng: (1) ≥ 4/6 Khoa đầu gia hạn sang học kỳ kế tiếp, (2) containment đa tài liệu ổn định ≥ 80% sau khi bật Cascade `gpt-4o`, (3) thời gian onboarding 1 Khoa mới ≤ 5 ngày làm việc |
