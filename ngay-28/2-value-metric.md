# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Mọi lượt giải đáp đều lưu vết đầy đủ trong PostgreSQL (`chat_sessions`, `chat_messages`, `llm_usage`) kèm citation `[cite:...]` trỏ trực tiếp trang PDF/mốc video. Báo cáo eval live đa tài liệu (`P-080/eval/results/cost_performance_report.md`, 05/12/2026) đo được `faithfulness = 95,8%`, `helpfulness = 97,5%`, `homework_block_rate = 100%`, `no_hallucination = 100%`. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | AI tự giải đáp hoàn thành **67,5%** (27/40 cases) trên bộ đa tài liệu 5 PDF (và **96,7%** trên bộ đơn tài liệu `eval/results/report.md`), nhưng bắt buộc cần giảng viên/thủ thư duyệt HITL khi nạp học liệu mới và vẫn cần TA xử lý 32,5% ca khó/abstain hoặc thiếu citation. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Nectir AI | Trợ lý AI học thuật theo khóa học tích hợp LMS (iframe / LTI 1.3) cho Khoa và Trường đại học | Gói theo Khoa / Trường (Department Plan & Institution Plan, tùy chỉnh theo quy mô sinh viên) | Báo giá theo hợp đồng (custom institutional quote) | https://www.nectir.io/pricing | 15/12/2026 |
| MagicSchool AI | Bộ công cụ & trợ lý AI Raina cho giảng viên, phòng học sinh viên kèm dashboard quản trị & guardrail cho trường học | Ghế giáo viên (cá nhân) / Hợp đồng theo quy mô trường-quận (Enterprise) | Plus: 12,99 USD/tháng (hoặc 99,96 USD/năm); Enterprise: báo giá theo trường/quận | https://www.magicschool.ai/pricing | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: **Hybrid — tính theo lượt giải đáp học thuật hoàn thành** (gói nền Khoa cam kết mức sử dụng chuẩn 4.050 lượt hoàn thành/tháng cho quy mô 1.000 sinh viên, vượt hạn mức tính theo đơn giá lượt hoàn thành).
2. Attribution và autonomy, bằng chứng: Attribution ở mức **Cao** (đếm tự động qua log `chat_messages`, kiểm chứng bằng citation `[cite:...]` và eval `faithfulness = 95,8%`, `homework_block_rate = 100%`), còn Autonomy ở mức **Trung bình** (67,5% pass trên bộ 40 cases đa tài liệu ngày 05/12/2026, vẫn cần HITL duyệt học liệu và TA nhận ca abstain).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không lệch về bản chất — ma trận với Attribution Cao × Autonomy Trung bình gợi ý Usage/Hybrid; chọn **Hybrid** neo trên lượt hoàn thành thay vì bán thuần theo ghế (như MagicSchool Plus) để chặn rủi ro sinh viên dùng dồn mùa thi làm vỡ biên chi phí LLM, đồng thời giữ khung dự toán cố định hàng kỳ cho Phòng Tài chính đại học dễ ký hợp đồng (giống cách Nectir AI đóng gói theo Khoa).

## Nếu chọn hybrid

- Phần nền cố định mua được: Hạ tầng triển khai riêng cho 1 Khoa (tối đa 1.000 tài khoản sinh viên, không giới hạn giảng viên/thủ thư, tối đa 8 học phần nạp PDF/Video qua Vision OCR & Deepgram STT), cổng kiểm duyệt HITL, tích hợp LMS và hạn mức 4.050 lượt giải đáp hoàn thành/tháng (kèm rate limit 60 lượt/giờ/SV từ `src/api/rate_limit.py` để chống lạm dụng).
