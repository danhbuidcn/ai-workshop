# Sửa proposals.md: rút mục 2–3, 5 nguyên tắc tiếng Việt, tên 6 bước, tổng kết
## Input
Owner (2026-11-26) trả lời 4 điểm sau khi đọc [proposals.md](proposals.md):
1. Bỏ "Hai loại AI" khỏi mục 2.
2. Rút bớt mục 2 và mục 3 cho vừa 60 phút.
3. Giữ ý của slide cũ "5 nguyên tắc = 5 ngón tay" (ảnh owner gửi); chỉ cần trình bày 5 nội dung dễ hiểu bằng tiếng Việt (áp dụng cho mục 3 và phần tóm tắt ở mục 8).
4. Tên 6 bước ở mục 7: như ảnh sơ đồ owner đã gửi.
## Context
- 5 nguyên tắc trên slide cũ (tiếng Anh, nguồn Claude 101 của Anthropic): (1) AI mang trí thông minh, bạn mang bối cảnh và chuyên môn; (2) câu trả lời đầu tiên là điểm xuất phát, không phải đáp án cuối; (3) kho tài liệu chứa kiến thức, kỹ năng làm việc thực hiện việc; (4) việc lặp lại thì giao AI, việc cần phán đoán thì giữ; (5) thử trước khi tin, tin rồi vẫn kiểm tra.
- Bản tiếng Việt đề xuất cho 5 nguyên tắc (worker viết lại cho dễ hiểu hơn nếu cần, không dùng tiếng Anh):
  1. AI giỏi viết và suy luận. Bối cảnh công việc chỉ bạn biết, nên bạn phải nói cho AI.
  2. Câu trả lời đầu tiên chỉ là bản nháp, chưa phải bản cuối.
  3. Chỗ chứa tài liệu và chỗ chỉ cách làm việc là hai thứ khác nhau.
  4. Việc lặp lại thì giao AI. Việc cần phán đoán thì bạn giữ.
  5. Thử trước khi tin. Tin rồi vẫn kiểm tra tiếp.
- Tên 6 bước mục 7 theo ảnh: Input (Nhận yêu cầu) → Understand (Hiểu vấn đề) → Plan (Lập kế hoạch) → Execute (Thực hiện bằng AI và công cụ) → Review (Kiểm tra kết quả) → Improve (Điều chỉnh). Giữ ví dụ đời thường đang có (đưa đề bài, hỏi lại, danh sách đi chợ, nấu từng món, nếm món, nêm lại).
- Chỉ sửa `wip/2026-11-26/proposals.md`. Mục 1 giữ nguyên, các mục 4, 5, 6 không đụng. Không sửa `lesson_1/`.
- Phong cách: giữ như hiện tại, đầu mục ngắn; mỗi mục không dài hơn mục 1 quá nhiều.
## Plan
- [x] Mục 2: bỏ "Hai loại AI"; rút còn khoảng 6 đầu mục, vẫn có: AI là gì, AI gồm những gì, ChatGPT/Gemini là gì, công cụ phổ biến, vì sao AI có thể sai, chốt
- [x] Mục 3: viết đúng 5 nguyên tắc bằng tiếng Việt như Context, mỗi nguyên tắc 1 dòng, không tiếng Anh; bỏ dòng thừa
- [x] Mục 7: đổi tên 6 bước theo ảnh (tiếng Anh kèm tiếng Việt)
- [x] Mục 8: tóm tắt 5 nguyên tắc đủ 5 ý bằng tiếng Việt, giữ các ý tóm tắt khác ngắn gọn
- [x] Kiểm tra: đủ 8 mục, mục 1/4/5/6 không đổi, mục 3 đủ 5 dòng, không "Hai loại AI"; ghi Kết quả, thêm dòng index
## Kết quả
- Đã sửa [proposals.md](proposals.md): mục 2 còn 6 đầu mục (bỏ "Hai loại AI", gộp 2 dòng công cụ và 2 dòng "sai"); mục 3 viết lại 5 nguyên tắc tiếng Việt, bỏ chữ thừa; mục 7 đổi tên 6 bước theo ảnh (Input … Improve); mục 8 đủ 5 ý nguyên tắc.
- Kiểm tra: 8 mục, mục 1/4/5/6 không đổi (git diff), mục 3 đủ 5 dòng, không còn "Hai loại AI".
- Quyết định: mục 3 giữ dòng "5 nguyên tắc = 5 ngón tay" và "Ví dụ: cùng 1 việc, 2 cách hỏi". Không sửa `wip/index.md`.
