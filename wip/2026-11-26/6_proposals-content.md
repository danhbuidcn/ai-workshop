# Viết nội dung buổi 1 vào proposals.md theo format mục
## Input
Owner (2026-11-26, lượt sau): "viết vào proposals.md" — bắt đầu với mục 1 (nội dung owner gửi). Owner đã ok plan này.
Owner (2026-11-26): Chốt 8 mục buổi 1 (sau khi gộp "Công cụ AI phổ biến" vào "AI là gì"). Viết lại [proposals.md](proposals.md) theo format:
```
# tên mục 1
- nội dung
# tên mục 2
- nội dung
```
Owner trình bày trong 60 phút. Chỉ cần làm nội dung, không làm phần thực hành riêng.
## Context
- Quyết định owner:
  - Mục 3 (công cụ phổ biến) gộp vào mục "AI là gì" (owner trả lời "ok" cho câu hỏi này; hiểu là đồng ý gộp).
  - "4 năng lực cốt lõi": lấy từ slide hiện tại trong `lesson_1/index.html`. Nghi là khung 4D nêu ở slide "Cách giao việc" (Bản đồ buổi học, mục 05). Worker đọc slide để xác nhận, không đoán.
  - Context tách riêng mục.
  - Không có mục thực hành riêng. Demo Gemini đã có sẵn, giữ nguyên.
- 8 mục (theo thứ tự):
  1. Tư duy phản biện: giữ concept owner đã xây (AI có thể sai, đừng tin tuyệt đối, kiểm tra).
  2. AI là gì: AI → học máy → mô hình ngôn ngữ → ứng dụng; kèm công cụ phổ biến (ChatGPT, Gemini, Claude) và slide 10 đã sửa theo yêu cầu owner (từ đơn giản, không song ngữ).
  3. 5 nguyên tắc khi làm việc với AI: giải thích bằng tiếng Việt dễ hiểu, hạn chế xen tiếng Anh.
  4. Prompt Engineering: C-T-R, ví dụ tốt/xấu, và 4 năng lực cốt lõi (lấy từ slide hiện tại).
  5. Context Engineering: Context là gì, Knowledge + Instructions + Prompt, ví dụ 本宫 có/không bối cảnh (người nói là phi tần, không phải Thái tử).
  6. Demo: dùng Gemini miễn phí: giữ toàn bộ các slide hiện có (tài liệu, Gem, Canvas, Deep Research, demo email).
  7. Tư duy giải quyết vấn đề bằng AI: sơ đồ 6 bước Input → Understand → Plan → Execute → Review → Improve, mỗi bước 1 dòng giải thích đời thường.
  8. Tổng kết: cả buổi trong 1 trang, nhắc 4 năng lực và 6 bước.
- **Mục 1 nguyên văn do owner viết (giữ đúng, ưu tiên hơn gợi ý):**
  - Phản biện là gì?
  - 3 cấp độ tư duy (lấy nội dung từ slide hiện tại)
  - Tại sao phải phát triển tư duy phản biện?
  - Mục tiêu: vượt qua "cái tôi phi lý"
  - Tại sao tư duy phản biện lại quan trọng khi làm việc với AI
  - Owner có ghi "..." nghĩa là còn ý khác sẽ bổ sung sau. Không tự thêm ý khác vào mục 1.
- **Mục 2–8:** dùng nội dung gợi ý owner đã thấy trong chat (AI là gì; 5 nguyên tắc; Prompt Engineering; Context; Demo Gemini; 6 bước; Tổng kết). Owner sẽ sửa sau trong file.
- Quy tắc: ngôn ngữ dễ hiểu cho người không rành công nghệ; mỗi mục ngắn, gạch đầu dòng; thuật ngữ giải thích 1 câu ở lần đầu; không mục thực hành.
- Format file: đúng khuôn trên, mỗi mục một `# ...`, bên dưới `- ...`. Không bảng, không checkbox (trừ khi owner yêu cầu).
- Không sửa `lesson_1/`.
## Plan
- [ ] Đọc các slide hiện tại trong `lesson_1/index.html` (chỉ text): "Cách giao việc" (4 năng lực / 4D), "Tư duy phản biện", "AI là gì", "Bản đồ AI", "5 nguyên tắc", "Context", "Dùng Gemini miễn phí", "Tổng kết"; ghi nguồn cho từng mục
- [ ] Viết `proposals.md` theo đúng format 8 mục ở Context (gạch đầu dòng, dễ hiểu)
- [ ] Tự kiểm: đủ 8 mục, đúng thứ tự, không có mục thực hành, không tiếng Anh lẫn tiếng Việt quá nhiều trong câu, mục 4 có đủ 4 năng lực
- [ ] Ghi Kết quả trong file này (danh sách nguồn slide, điểm chưa chắc); thêm dòng index
## Kết quả
