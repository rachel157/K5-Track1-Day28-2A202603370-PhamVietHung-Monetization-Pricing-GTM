# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng quản trị học liệu và chatbot AI RAG đa phương thức cho sinh viên đại học | Phần mềm | Phòng CNTT / Ban chuyển đổi số | ChatGPT miễn phí, NotebookLM, hoặc plugin LMS giá rẻ vài trăm nghìn/tháng |
| Câu B · nhận một phần việc đang có người làm | Trợ giảng AI Socratic trực giải đáp học thuật 24/7 theo đúng giáo trình đã duyệt, gánh phần câu hỏi nền tảng cho đội trợ giảng (TA) của Khoa | Nhân sự / Vận hành hỗ trợ học tập | Trưởng Khoa / Giám đốc Trung tâm Hỗ trợ Học thuật (phối hợp Phòng Tài chính) | Chi phí thuê đội trợ giảng (TA) bán thời gian (6 TA × 4,5 triệu = 27 triệu đ/tháng) và giờ công giảng viên trực ngoài giờ |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Nếu đứng ở túi **phần mềm** (Câu A), ngân sách phần mềm trường thường khóa sổ sớm và Owlly bị Phòng CNTT đem so trực tiếp với ChatGPT miễn phí hoặc diễn đàn cũ bị "đắp chiếu". Khi định vị ở túi **nhân sự / vận hành hỗ trợ học tập** (Câu B), người ký séc là Trưởng Khoa / Phó Trưởng Khoa hoặc Giám đốc Trung tâm Hỗ trợ Học thuật — người đang trực tiếp đau đầu vì quá tải câu hỏi lặp lại mùa ôn thi, chi phí thuê TA cao (27 triệu đ/tháng cho 6 TA), rủi ro sinh viên bẻ lái AI ngoài giải hộ bài tập và tỷ lệ rớt môn đại cương. Giá của Owlly (12,15 triệu đ/tháng, tương đương chi phí ~3–4 TA) rẻ hơn một nửa ngân sách thuê 6 TA nên rất dễ giải trình với Ban Giám hiệu.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trực giải đáp câu hỏi kiến thức nền tảng theo giáo trình/slide/video bài giảng và hướng dẫn phương pháp làm bài tập (không đưa đáp án) cho sinh viên ngoài giờ lên lớp, đặc biệt 19h–23h và 2 tuần trước kỳ thi. |
| 2. Hôm nay ai làm | Đội trợ giảng (TA) bán thời gian của Khoa, cố vấn học tập tại Trung tâm Hỗ trợ Học thuật và giảng viên phụ trách môn (trả lời rải rác qua diễn đàn LMS, Zalo lớp, email). |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Một Khoa quy mô ~1.000 sinh viên (5–8 học phần đại cương) thuê khoảng 6 TA bán thời gian × 4.500.000 đ/người/tháng = **27.000.000 đ/tháng** (chưa kể ~2–3 giờ/tuần của mỗi giảng viên trả lời câu hỏi lặp lại và tỷ lệ sinh viên bỏ cuộc/gian lận bằng AI ngoài khi hỏi tối muộn không ai đáp). |
| 4. Ai duyệt khoản đó | Trưởng Khoa hoặc Giám đốc Trung tâm Hỗ trợ Học thuật đề xuất từ ngân sách hỗ trợ đào tạo/TA hàng kỳ, Phó Hiệu trưởng phụ trách Đào tạo và Phòng Tài chính phê duyệt. |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi tra cứu định nghĩa, định lý, công thức, nội dung slide/PDF/video bài giảng có trích dẫn trang/mốc giây | Sản phẩm nhận | Hybrid RAG + Reranker chỉ truy xuất học liệu đã duyệt (`approved`), trích dẫn `[cite:...]` |
| Hướng dẫn từng bước (Socratic) khi sinh viên hỏi bài tập về nhà hoặc đề trắc nghiệm | Sản phẩm nhận | Socratic Guardrail 2 tầng (`homework_block_rate = 100%`), không đưa đáp án chép sẵn |
| Tạo Mini-Quiz 3 câu và Video Checkpoint tương tác ôn bài theo bài giảng | Sản phẩm nhận | Tự động sinh qua ARQ Worker, chấm điểm server-side |
| Kiểm duyệt (HITL) học liệu mới, đóng góp của sinh viên và cập nhật phiên bản giáo trình | Vẫn để người | Giảng viên / Thủ thư duyệt `Approve/Reject` trên cổng HITL trước khi index vào Qdrant |
| Xử lý các câu hỏi nằm ngoài giáo trình, thắc mắc điểm số, hoặc ca AI trả về `insufficient_evidence` (abstain) | Vẫn để người | TA hoặc giảng viên môn học tiếp nhận (~32,5% ca trên bộ đa tài liệu hiện tại) |
| Chấm bài thi, đồ án cuối kỳ và tư vấn tâm lý/lộ trình học vụ cá nhân | Vẫn để người | Nằm ngoài phạm vi trợ giảng AI, yêu cầu trách nhiệm học thuật của giảng viên |

## Định nghĩa một job

- Một job là: Một lượt giải đáp học thuật hoàn thành của sinh viên trên Owlly, trong đó hệ thống trả lời đúng câu hỏi có trích dẫn hợp lệ `[cite:...]` trỏ về học liệu đã duyệt (hoặc kích hoạt hướng dẫn Socratic đúng chuẩn cho bài tập), không rơi vào `insufficient_evidence` (abstain) và sinh viên không phải bấm chuyển câu hỏi đó sang TA/giảng viên trong cùng phiên.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Mỗi lượt giải đáp hoàn thành đồng nghĩa với 1 câu hỏi của sinh viên được giải quyết chuẩn giáo trình, bảo vệ liêm chính học thuật mà TA không phải trực trả lời. |
| Đếm tự động được không? Đếm bằng gì? | Đếm tự động 100% bằng bản ghi trong PostgreSQL (`chat_messages` + `llm_usage` của repo `P-080`): lọc các lượt có `verdict != 'insufficient_evidence'`, có citation hợp lệ hoặc `stage == 'socratic_hint'`, và không phát sinh ticket chuyển TA (`suggestions` / escalate). |
| Viết thành câu chặt được không? | Có: "1 lượt hỏi học thuật được Owlly trả lời có trích dẫn kiểm chứng hoặc hướng dẫn Socratic, không abstain và không chuyển TA trong cùng phiên." |
