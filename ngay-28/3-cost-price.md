# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 978 đ | cost, B40 |
| Giá sàn (3 ×) | 2.933 đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 4.667 đ (18.900.000 đ / tháng) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 3.000 đ | price, B6 |
| Biên lãi gộp | 67,4% | price, B21 |
| Ngưỡng sống còn | 55,0% | price, B34 |
| Eval hiện tại | 67,5% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0034 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0033 USD | cost, B20 |
| Cache tiết kiệm | 3,2% | cost, B21 |
| Tổng chi phí một tháng | 3.960.081 đ | cost, B38 |
| Chi phí mỗi job thử | 660 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Đội trợ giảng (TA) và giảng viên của Khoa là người nắm chuyên môn từng môn học nên tự xử lý các ca AI abstain/chuyển người và duyệt học liệu HITL; nếu Owlly tự nhận phần chuyển người (Biến thể B) sẽ tốn thêm 16.250.000 đ/tháng làm vỡ hoàn toàn biên lãi gộp, vì vậy Owlly chỉ chịu chi phí QA nội bộ (900.000 đ/tháng) để kiểm soát chất lượng model và trích dẫn.

## Giá trần: chọn cách nào

- Lý do chọn: Tính theo **nhân công** (50–70% lương 6 TA bán thời gian = 27.000.000 đ/tháng) cho trần 13,5 – 18,9 triệu đ/tháng (4.667 đ/lượt hoàn thành); tính theo **giá trị** (10–25% giá trị giờ công tiết kiệm 101,25 triệu/tháng) cho trần 10,1 – 25,3 triệu đ/tháng — hai mức cao chênh nhau ~6,4 triệu/tháng. Chọn cách **Nhân công** vì Trưởng Khoa và Phòng Tài chính nhìn thấy ngay bảng lương 6 TA trên sổ sách để tự kiểm và so sánh, thay vì tranh cãi về cách quy đổi giờ tự học tiết kiệm của sinh viên.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn là containment ≥ **55,0%** (để giữ biên lãi gộp ≥ 60% ở giá 3.000 đ/lượt, tổng 12,15 triệu đ/tháng), trong khi eval live đa tài liệu hiện tại là **67,5%** (dư **12,5 điểm %**); dù đã an toàn, Owlly vẫn ưu tiên nâng containment vượt 85% bằng cách bật đúng Model Cascade (`gpt-4o` cho bước sinh citation) và giảm vòng lặp thừa khi `NO_EVIDENCE` như đã phân tích trong `P-080/eval/results/cost_performance_report.md`.
