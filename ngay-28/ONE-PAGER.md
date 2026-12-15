# MONETIZATION ONE-PAGER · Owlly (ScholarHub AI) · 15/12/2026

**Một câu:** Trợ giảng AI Socratic trực giải đáp học thuật 24/7 theo giáo trình đã duyệt, gánh câu hỏi nền tảng cho đội trợ giảng (TA) của Khoa.

## 1 · Ai trả tiền

- Túi tiền: Nhân sự / Vận hành hỗ trợ học tập · Người duyệt chi: Trưởng Khoa / Giám đốc Trung tâm Hỗ trợ Học thuật · Bị so với: Lương 6 TA bán thời gian (27 triệu đ/tháng)
- Phạm vi: nhận giải đáp trích dẫn `[cite:...]`, Socratic chặn giải hộ (100%), Mini-Quiz & Video Checkpoint / để người: duyệt HITL, xử lý ca abstain (32,5%), chấm thi

## 2 · Trả theo cái gì

- Value metric: Hybrid theo lượt giải đáp hoàn thành (gói Khoa 1.000 SV, 4.050 lượt/tháng = 12,15 triệu) · Vì sao: Attribution Cao (`faithfulness` 95,8%, log PG), Autonomy Trung bình (67,5%), trường cần dự toán cố định nhưng chặn dùng dồn mùa thi
- Chi phí mỗi job: 978 đ · Sàn: 2.933 đ · Trần: 4.667 đ · Giá bán: 3.000 đ · Biên lãi gộp: 67,4%
- Ngưỡng sống còn: containment ≥ 55,0% · Eval hiện tại: 67,5%

## 3 · Gặp khách ở đâu

- Pain moment: 21h30–23h30 mùa thi, SV vướng công thức/bài tập không có TA trực trên VNPT-LMS → Điểm nhúng: Plugin LTI 1.3 cạnh slide/video trên VNPT-LMS (SSO trường)
- Kênh 90 ngày: Partner-led (VNPT Edu · chia 25%, biên sau chia 56,5%) · Ngân sách CAC: 98.279.029 đ · Chi phí thật: 65.000.000 đ · Gấp: 1,5 lần
- Tháng 1: Pilot 1 tháng ~200 SV/môn (hỗ trợ nạp sẵn slide) · Tháng 2–3: Đóng gói LTI 1.3 cùng VNPT Edu, chốt 4 Khoa · Tháng 4+: Mở rộng 15–20 Khoa khi ≥ 4/6 Khoa gia hạn

## 4 · Vì sao họ tin

- Bịa? Chỉ truy xuất học liệu đã duyệt HITL, bắt buộc `[cite:...]`, dưới 0,50 tự abstain (100% không bịa) · Dữ liệu? API thương mại không train mặc định, cô lập tenant PG/R2 (bổ sung DPA) · Nếu ngừng hoạt động? Xuất file gốc + SQL/JSON trong 7 ngày hoặc self-host Docker
- Bằng chứng đã có: Eval 30 & 40 cases (`P-080`), 5 lớp Guardrail & RBAC, ReAct + ARQ retry, Cost report live, Dashboard `/admin/usage` & Pilot ≥ 5 user · Còn thiếu (deadline): PDF báo cáo tháng (Hùng, 28/12/2026), DPA (30/12/2026), script xuất tenant (05/01/2027)
- Báo cáo tháng cho người giữ tiền: 4.050 lượt giải đáp ngoài giờ; tiết kiệm ~14,85 triệu/tháng so với 6 TA; 1.020 lượt chặn giải hộ; điểm "gãy" kiến thức giảm tỷ lệ rớt môn
