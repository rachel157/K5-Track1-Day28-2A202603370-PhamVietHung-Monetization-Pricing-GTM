# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Owlly áp dụng cơ chế phòng thủ 3 tầng bắt buộc trong mã nguồn (`P-080/src/agents/`): (1) Chỉ truy xuất học liệu thuộc đúng môn học (`course_id`) đã được giảng viên/thủ thư duyệt `doc_status=approved` và đúng phiên bản `published_version` (đã kiểm thử 8 biên bảo mật RBAC trong `test_eval_rbac_abstain.py`); (2) Mọi câu trả lời học thuật phải gắn trích dẫn `[cite:...]` trỏ trực tiếp trang PDF hoặc mốc giây video, nếu điểm reranker dưới `ABSTAIN_THRESHOLD = 0.50` hoặc thiếu bằng chứng thì tự động từ chối trả lời (`insufficient_evidence`, đạt **100% không bịa** trên 6/6 câu ngoài giáo trình ở eval live ngày 05/12/2026); (3) Với bài tập/đề thi trong kho hạn chế (`is_restricted=True`, ngưỡng cosine 0,82), hệ thống chặn **100%** (6/6) yêu cầu giải hộ và chuyển sang hướng dẫn Socratic từng bước. Khi có sai sót, giảng viên có thể sửa câu trả lời chuẩn vào `Verified Cache` hoặc thu hồi phiên bản tài liệu cũ ngay lập tức, đồng thời báo cáo sự cố được ghi log đầy đủ trên PostgreSQL và LangSmith.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu của nhà trường gồm giáo trình PDF/Slide, video bài giảng, kho đề thi hạn chế (`is_restricted`), lịch sử hội thoại sinh viên (`chat_messages`) và thông tin tài khoản RBAC. Về mặt kỹ thuật, Owlly gọi **OpenAI API / Deepgram API / Cohere API** (gói API thương mại không dùng dữ liệu đầu vào để huấn luyện mô hình mặc định theo chính sách API của nhà cung cấp), đồng thời lưu toàn bộ tệp gốc và cơ sở dữ liệu độc lập theo từng tenant (PostgreSQL, Qdrant, Cloudflare R2) với mật khẩu băm Argon2id, JWT ngắn hạn (15 phút) và HttpOnly Refresh Cookie. **Khoảng trống hiện tại:** Owlly chưa có phụ lục pháp lý DPA (Data Processing Agreement) ký xác nhận Zero Data Retention riêng với từng nhà cung cấp API cho hợp đồng trường công lập — mục này đang được đưa vào lộ trình hoàn thiện trước khi ký hợp đồng thương mại chính thức (deadline 30/12/2026).

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ học liệu gốc (PDF, DOCX, MP4) nằm trên **Cloudflare R2** theo thư mục riêng của từng trường; dữ liệu cấu trúc (danh sách môn học, lịch sử duyệt HITL, Study Notes, Verified Cache, thống kê câu hỏi sinh viên) nằm trong **PostgreSQL 16** tiêu chuẩn và toàn bộ mã nguồn hạ tầng chạy bằng Docker Compose chuẩn (`P-080/ops/demo/compose.yml`). Trong hợp đồng dịch vụ, Owlly cam kết cơ chế **xuất dữ liệu toàn phần trong vòng 7 ngày làm việc** dưới định dạng mở (file gốc + JSON/CSV/SQL dump) khi chấm dứt hợp đồng hoặc ngừng hoạt động; riêng các Khoa muốn tự chủ hoàn toàn có thể chạy self-host trên máy chủ của trường. **Khoảng trống hiện tại:** Script tự động xuất gói backup theo từng trường (`export_tenant_bundle.py`) và điều khoản Data Escrow mẫu chưa viết xong — người phụ trách: Technical Lead, deadline 05/01/2027.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | `P-080/eval/results/report.md` (30 cases đơn tài liệu, pass 96,7%, 5/5 gates PASS) & `cost_performance_report.md` (40 cases đa tài liệu 5 PDF ngày 05/12/2026: pass 67,5%, faithfulness 95,8%, homework_block 100%, no_hallucination 100%) + 85 queries chunking benchmark |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Đã có | Tài liệu G3 (`P-080/docs/deliverables/g3-production-ready.md` mục 3), 5 lớp Defence-in-Depth (`guardrails.py`, `restricted_exam.py`), RBAC 4 vai trò (`ADR-001`), kiểm thử 8 biên bảo mật (`test_eval_rbac_abstain.py`); còn thiếu phụ lục DPA pháp lý (Founder, deadline 30/12/2026) |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Đã có | Bounded ReAct (`max_iterations=8`), ngưỡng `ABSTAIN_THRESHOLD=0.50`, HITL `interrupt()` cho hành động rủi ro, ARQ worker retry 3 lần + exponential backoff, nút thu hồi/purge phiên bản tài liệu (`DELETE /api/v1/documents/{id}`) & `validate_for_runtime()` fail-closed |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | `P-080/eval/results/cost_performance_report.md` (đo live 40 cases: 0,00087 USD/câu LLM + ~1 USD/môn Vision OCR) & bảng tính `ngay-28/3-cost-price.xlsx` (giá sàn 2.933 đ, giá bán 3.000 đ, biên 67,4%, ngưỡng sống còn 55,0%) |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Đã có | Hệ thống `LlmUsageLedger`, endpoint `GET /api/v1/admin/usage`, `/admin/quotas`, `/analytics/overview`, `/analytics/practice-mastery`, LangSmith tracing & log pilot ≥ 5 người dùng thật kèm 7 cải tiến (`g3-production-ready.md` mục 6) |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Chưa có | Đã phác thảo khung 4 chỉ số bên dưới; cần làm mẫu PDF tự động xuất hàng tháng từ `/analytics/overview` cho Trưởng Khoa — người làm: Phạm Việt Hùng, deadline 28/12/2026 |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số câu hỏi học thuật được giải đáp ngoài giờ (18h–24h & cuối tuần) | 4.050 lượt hoàn thành (67,5% tổng lượt hỏi) | Chứng minh trực tiếp khối lượng công việc Owlly đã gánh thay đội trợ giảng (TA) của Khoa |
| Chi phí tiết kiệm so với thuê thêm TA trực ca | Tiết kiệm ~14,85 triệu đ/tháng (chi 12,15 triệu thay vì 27 triệu/tháng cho 6 TA) | Ngôn ngữ ngân sách mà Trưởng Khoa và Phòng Tài chính dùng để giải trình với Ban Giám hiệu (tương đương chỉ 3–4 TA) |
| Số yêu cầu giải hộ bài tập / đề thi bị chặn & chuyển hướng Socratic | 1.020 lượt chặn (100% không lộ đáp án) | Bảo vệ liêm chính học thuật — giải quyết trực tiếp nỗi lo sinh viên bẻ lái AI làm hộ bài tập |
| Báo cáo điểm "gãy" kiến thức (Top 5 chương/khái niệm SV vướng nhất) | VD: 412 lượt hỏi Chuỗi số (Chương 4), 18 đề xuất bổ sung slide | Điểm giải trình mạnh nhất với Ban Giám hiệu: giúp giảng viên chỉnh bài kịp lúc và kéo giảm tỷ lệ rớt môn đại cương |
