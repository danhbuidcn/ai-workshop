# Viết proposals-v2.md: đề xuất buổi 1 trong 1 giờ cho người non-tech
## Input
Owner (2026-11-26): Viết `proposals-v2.md` để owner duyệt, sau đó mới tạo `lesson_1_new`. Ràng buộc: buổi chia sẻ 1 giờ, học viên non-tech, chỉ tập trung tư duy dùng AI để giải việc đời thường.
## Context
- Chỉ ĐỌC và viết file `.md`. KHÔNG sửa `lesson_1/`, không tạo `lesson_1_new/`.
- Nguồn: [proposals.md](proposals.md) (v1, tính 120 phút/buổi nên không khớp), [chatgpt-follow-up.md](chatgpt-follow-up.md), [chatgpt-summary.md](chatgpt-summary.md), `lesson_1/index.html` + `outline/` (để biết từng slide hiện có).
- Ràng buộc: tổng ≤ 60 phút (gồm thực hành và 5–10 phút hỏi đáp); từ đời thường; không Harness/RAG/Agent/Tool Calling; nguyên tắc slide: bỏ thông tin vô nghĩa, ít chữ, 1 ý/slide, tiêu đề nói kết luận, ưu tiên hình/ví dụ, không lặp ý, chữ ≥ 12px.
- Chrome của owner đang mở cổng 9222 (đã đăng nhập ChatGPT, chat "Bổ sung nội dung workshop AI"). Dùng nếu cần hỏi lại ChatGPT với ràng buộc trên (nối bằng `connect_over_cdp`, không launch Chrome). Không bắt buộc: có thể tự viết nếu đủ căn cứ. Cửa sổ Chrome không tắt. Chrome không mở được thì làm không cần ChatGPT, ghi rõ trong file.
- Sai sót đã biết ở v1: ví dụ 本宫不会放过你 do ChatGPT đặt người nói là Thái tử; "Bản cung" thường do phi tần nói. Chọn người nói đúng sắc thái hoặc đề xuất ví dụ thay thế.
## Plan
- [x] Đọc nguồn trên; liệt kê slide hiện có của `lesson_1` (số, tên, ý chính) để đề xuất bám theo
- [x] (Tuỳ chọn, bỏ qua: đủ căn cứ) hỏi lại ChatGPT với ràng buộc 1 giờ/non-tech/tư duy đời thường; lưu hỏi/đáp vào `wip/2026-11-26/chatgpt-follow-up-v2.md`
- [x] Viết `wip/2026-11-26/proposals-v2.md`:
  - Bảng lộ trình 60 phút: từng phần, số phút, số slide, mục tiêu tư duy; tổng = 60
  - Với mỗi slide hiện có: giữ / rút / gộp / bỏ, 1 dòng lý do
  - Slide mới đề xuất (nếu có), nội dung gốc ngắn
  - Ví dụ đời thường cho mỗi ý tư duy (giao việc rõ, bối cảnh, lặp để chỉnh, kiểm tra, chịu trách nhiệm); ví dụ 本宫 làm đúng
  - Bài tập 1 slide, dùng việc đời thường (không chỉ ngôn ngữ)
  - Mỗi đề xuất có checkbox `- [ ]` để owner tick, mục "cần owner quyết" tách riêng
- [x] Không sửa `lesson_1/`; ghi Kết quả (dòng index: coordinator thêm, worker không sửa `wip/index.md`)
## Kết quả
- Đã viết [proposals-v2.md](proposals-v2.md): lộ trình 60 phút (tổng = 60, 16 slide), bảng giữ/rút/gộp/bỏ cho ~36 slide cũ, 16 slide mới, ví dụ đời thường, ví dụ 本宫 (người nói là phi tần), bài tập 15 phút, mục "Cần owner quyết".
- Quyết định tự làm: không hỏi lại ChatGPT (đủ căn cứ); bỏ phần Gemini + Drive khỏi buổi 1; thay 5 nguyên tắc bằng 4 ý.
- Còn lại: owner tick checkbox trong proposals-v2.md; coordinator thêm dòng vào `wip/2026-11-26/index.md`; sau đó tạo `lesson_1_new`.
