# Báo Cáo Cá Nhân — Lab Day 08: RAG Pipeline

**Họ và tên:** Mã Khoa Học  
**Vai trò trong nhóm:**  Eval Owner 
**Ngày nộp:** 13/04/2026  
**Độ dài yêu cầu:** 500–800 từ

---

## 1. Tôi đã làm gì trong lab này? (100-150 từ)

> Mô tả cụ thể phần bạn đóng góp vào pipeline:
> - Sprint nào bạn chủ yếu làm?
> - Cụ thể bạn implement hoặc quyết định điều gì?
> - Công việc của bạn kết nối với phần của người khác như thế nào?

Trong lab này em tập trung ở Sprint 4, phụ trách phần evaluation và so sánh A/B giữa baseline dense và variant hybrid. Công việc chính của em là hoàn thiện `manual_eval.py` để chạy 10 câu hỏi test theo một quy trình thống nhất: gọi `rag_answer()`, chấm 4 metric (faithfulness, relevance, context recall, completeness), tổng hợp kết quả và xuất báo cáo markdown/csv trong thư mục `results/`. Em cũng thêm cấu hình baseline/variant rõ ràng, kiểm soát đúng nguyên tắc đổi một biến tại một thời điểm (dense vs hybrid, cùng top_k, không rerank), và có cơ chế fallback về dense trong eval khi hybrid hụt recall theo expected source. Sau khi chạy, em ghi lại scorecard thủ công và đối chiếu kết quả từng câu để rút ra insight. Phần này kết nối trực tiếp với retrieval/generation của các bạn khác vì eval là nơi xác minh thay đổi nào thực sự cải thiện chất lượng toàn pipeline.

---

## 2. Điều tôi hiểu rõ hơn sau lab này (100-150 từ)

> Chọn 1-2 concept từ bài học mà bạn thực sự hiểu rõ hơn sau khi làm lab.
> Ví dụ: chunking, hybrid retrieval, grounded prompt, evaluation loop.
> Giải thích bằng ngôn ngữ của bạn — không copy từ slide.

Sau lab này em hiểu rõ hơn mối quan hệ giữa retrieval quality và answer quality, đặc biệt qua metric context recall và faithfulness. Trước đây em hay nghĩ “retrieve đúng nguồn thì câu trả lời sẽ đúng”, nhưng kết quả cho thấy recall của cả baseline và variant đều 5.00/5 (trừ câu insufficient context không có expected source), trong khi faithfulness chỉ quanh 2.0/5. Điều đó nghĩa là hệ thống có thể lấy đúng tài liệu nhưng model vẫn diễn đạt lệch, thêm bớt, hoặc trả lời chưa bám chặt chứng cứ.

Em cũng hiểu hơn về evaluation loop thực dụng: không cần chờ một bộ judge quá phức tạp mới bắt đầu đo. Với heuristics ban đầu (SequenceMatcher), nhóm đã có thể tạo baseline định lượng, phát hiện điểm yếu theo từng metric và so sánh A/B có căn cứ. Từ đó, eval trở thành vòng lặp ra quyết định: chạy thử, đo, phân tích câu lỗi, rồi điều chỉnh retrieval/prompt một cách có mục tiêu thay vì tối ưu cảm tính.

---

## 3. Điều tôi ngạc nhiên hoặc gặp khó khăn (100-150 từ)

> Điều gì xảy ra không đúng kỳ vọng?
> Lỗi nào mất nhiều thời gian debug nhất?
> Giả thuyết ban đầu của bạn là gì và thực tế ra sao?

Điều gây bất ngờ nhất là hybrid không tự động tốt hơn dense ở mọi tiêu chí. Em kỳ vọng variant sẽ tăng đồng đều, nhưng thực tế chỉ nhích nhẹ ở faithfulness (2.00 -> 2.10), giữ nguyên completeness (3.00), và còn giảm relevance (2.80 -> 2.50). Câu q10 là ví dụ rõ: relevance giảm từ 3 xuống 1 dù context recall vẫn đạt 5. Điều này cho thấy việc trộn nhiều nguồn có thể làm nhiễu ngữ cảnh chọn lọc cho generation nếu chưa có bước rerank hoặc prompt constraint đủ chặt.

Khó khăn tốn thời gian nhất là debug chỗ “đúng nguồn nhưng điểm vẫn thấp”, đặc biệt các câu Access Control. Giả thuyết ban đầu của em là lỗi nằm ở indexing hoặc missing document, nhưng khi đọc lại logs và bảng điểm thì expected source đã được retrieve đầy đủ. Vấn đề thực tế nằm nhiều hơn ở cách model tổng hợp câu trả lời và cách heuristic similarity chấm điểm với câu dài/diễn đạt khác wording kỳ vọng.

---

## 4. Phân tích một câu hỏi trong scorecard (150-200 từ)

> Chọn 1 câu hỏi trong test_questions.json mà nhóm bạn thấy thú vị.
> Phân tích:
> - Baseline trả lời đúng hay sai? Điểm như thế nào?
> - Lỗi nằm ở đâu: indexing / retrieval / generation?
> - Variant có cải thiện không? Tại sao có/không?

**Câu hỏi:** q07 - "Approval Matrix để cấp quyền hệ thống là tài liệu nào?"

**Phân tích:**

Với baseline dense, câu q07 có bộ điểm 2/3/5/2 (Faithfulness/Relevance/Recall/Completeness). Hệ thống retrieve đúng nguồn (Recall = 5), nhưng câu trả lời lại theo hướng “không được đề cập cụ thể”, nên completeness thấp vì không nêu đúng mapping mà expected answer cần: tài liệu cũ đã đổi tên thành `Access Control SOP`. Đây là lỗi nằm ở tầng generation nhiều hơn indexing/retrieval: evidence đã có nhưng model không “chốt” đúng fact cần trả lời trực tiếp.

Ở variant hybrid, q07 chuyển thành 4/3/5/2. Faithfulness tăng mạnh vì câu trả lời bám vào chunk retrieve hơn (overlap cao), nhưng completeness vẫn 2 vì vẫn không trả lời đúng trọng tâm “tên tài liệu nào theo mapping mới”. Nói cách khác, variant giúp model grounded hơn vào ngữ liệu lấy về, nhưng chưa giải quyết được yêu cầu semantic chính của câu hỏi. Đây là dấu hiệu cho thấy cải thiện retrieval thôi chưa đủ; cần thêm bước đảm bảo answer extraction theo intent (ví dụ prompt ép trả lời theo format “Tên tài liệu: ...”, hoặc reranker ưu tiên chunk có cụm rename/mapping). Trường hợp này cũng minh họa vì sao phải nhìn đồng thời nhiều metric: nếu chỉ nhìn recall hoặc faithfulness thì dễ kết luận sai rằng câu đã “ổn”.

---

## 5. Nếu có thêm thời gian, tôi sẽ làm gì? (50-100 từ)

> 1-2 cải tiến cụ thể bạn muốn thử.
> Không phải "làm tốt hơn chung chung" mà phải là:
> "Tôi sẽ thử X vì kết quả eval cho thấy Y."

Nếu có thêm thời gian, em sẽ thử hai cải tiến có mục tiêu. Thứ nhất, thêm rerank nhẹ (cross-encoder hoặc rule-based ưu tiên chunk chứa từ khóa mapping như “tên mới”, “đổi thành”, “SOP”) vì các câu dạng định danh tài liệu đang bị trả lời lan man dù recall cao. Thứ hai, chỉnh prompt generation theo hướng “answer-first, cite-second”, bắt buộc nêu kết luận ngắn đúng trọng tâm trước rồi mới giải thích. Em chọn hai hướng này vì kết quả eval hiện tại cho thấy nút thắt nằm ở relevance/faithfulness của câu trả lời hơn là khả năng retrieve nguồn.

---

*Lưu file này với tên: `reports/individual/[ten_ban].md`*
*Ví dụ: `reports/individual/nguyen_van_a.md`*
