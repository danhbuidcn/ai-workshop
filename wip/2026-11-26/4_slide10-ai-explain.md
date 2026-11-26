# Sửa phần giải thích slide 10 "AI là gì": dễ hiểu cho người dùng hằng ngày
## Input
Owner (2026-11-26): Slide hiện tại ok rồi. Chỉ cần sửa phần giải thích của slide 10 để mọi người hiểu: ChatGPT, Gemini (người ta chat hằng ngày) là gì; AI bao gồm những gì. Dùng từ đơn giản.
## Context
- Slide 10 là slide "AI là gì" trong `lesson_1/index.html` (đã đổi ở lần sửa trước, xem [1_chatgpt-follow-up.md](1_chatgpt-follow-up.md) và [chatgpt-summary.md](chatgpt-summary.md) mục slide 10/14). Slide 14 "Bản đồ AI" liên quan, chỉ đọc, không sửa trừ khi mâu thuẫn với slide 10.
- Chỉ sửa text giải thích của slide 10. Giữ bố cục, tên tác giả, phong cách PowerPoint, số slide (37). Không đổi slide khác.
- Nội dung cần có (từ đơn giản, ví dụ đời thường):
  - AI là gì: máy làm việc giống việc cần đầu óc người (ví dụ: lọc thư rác, gợi ý video, dịch chữ).
  - AI gồm những gì: nhóm lớn (AI nói chung) → học máy → mô hình ngôn ngữ lớn (LLM, máy học đọc rất nhiều chữ để đoán chữ tiếp theo) → ứng dụng để bạn chat.
  - ChatGPT, Gemini, Claude là gì: ứng dụng chat để bạn gõ câu hỏi. Đằng sau là mô hình (GPT, Gemini, Claude). Ví dụ: như điện thoại là vỏ, bên trong là bộ xử lý.
  - Người dùng cần biết: các ứng dụng này khác nhau về tên, nhưng cách dùng giống nhau.
- Quy tắc slide: ít chữ, 1 ý chính, không thuật ngữ khó (nếu có, giải thích 1 câu), chữ ≥ 12px, tiêu đề nói kết luận.
- Cần chốt (owner trả lời trước khi làm): sửa trực tiếp `lesson_1` (mặc định, vì owner nói slide hiện tại ok) hay sửa trong `lesson_1_new` (xem [2_lesson1-new-1h.md](2_lesson1-new-1h.md)).
## Plan
- [ ] Đọc slide 10 và slide 14 hiện tại trong nơi đã chốt; ghi lại đoạn cũ vào mục Kết quả (để owner so)
- [ ] Viết lại phần giải thích slide 10 theo Context: 3 lớp (AI → mô hình ngôn ngữ → ứng dụng chat), mỗi lớp 1 dòng ví dụ đời thường
- [ ] Đồng bộ README và `outline/` nếu có mô tả slide 10 (chỉ chỗ đó)
- [ ] Mở thử trên trình duyệt, chụp ảnh slide 10 vào `wip/2026-11-26/img/`, kiểm tra không tràn, không lỗi JS, số slide vẫn 37
- [ ] Ghi đoạn cũ/đoạn mới và lý do vào mục Kết quả; thêm dòng index
## Kết quả
