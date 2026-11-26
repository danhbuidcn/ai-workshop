# Hỏi ChatGPT review slide buổi 1, sửa html, gợi ý buổi 2
## Input
Owner (2026-11-26): Đã chat với ChatGPT để review slide buổi 1 và gợi ý nội dung buổi 2. Link chat: https://chatgpt.com/share/6b07e8f9-03dc-83ec-abb9-c73c3b016c89 . Muốn Claude tự giao tiếp với ChatGPT (qua Playwright) để sửa lại file html. Dùng tài khoản thuongvip99nd@gmail.com, trình duyệt có profile "Văn Thượng". Ghi thêm nguyên tắc slide: hạn chế thông tin vô nghĩa, ít chữ, v.v.
## Context
- Link share chỉ có nội dung khi chạy JavaScript (curl chỉ trả 3 KB khung). Phải dùng Playwright.
- Owner cho phép dùng profile Chrome "Văn Thượng" (đã đăng nhập ChatGPT) để đọc chat cũ và chat tiếp với ChatGPT. Chỉ dùng cho việc này. Không đổi cài đặt tài khoản, không xoá chat.
- Profile Chrome thường bị khoá nếu Chrome đang mở. Nếu bị khoá: báo owner đóng Chrome (hoặc dùng bản copy profile), không tự tắt Chrome.
- File slide buổi 1: `lesson_1/index.html` (+ `ai.css`, `ai.js`, `README.md`, `outline/`). Plan cũ: `wip/2026-11-20/1_session1-rework.md`.
- Chưa chốt: có tạo slide buổi 2 hay không. Việc này chỉ đưa gợi ý của ChatGPT vào file `.md`, chờ owner chọn.
### Nguyên tắc slide (owner đưa ra, áp dụng khi sửa)
- Bỏ thông tin vô nghĩa: mỗi dòng phải giúp người nghe hiểu hoặc làm được gì đó, không thì xoá.
- Ít chữ: mỗi slide 1 ý chính; tối đa khoảng 5 gạch đầu dòng, mỗi dòng ngắn; ý dài chuyển sang lời nói hoặc handout.
- Tiêu đề nói ra kết luận, không đặt tên chung chung.
- Ưu tiên hình, sơ đồ, ví dụ thật hơn đoạn văn.
- Không lặp ý giữa các slide.
- Chữ đủ lớn, đọc được từ cuối phòng (không nhỏ hơn 12px, theo plan cũ).
(Owner có thể bổ sung "v.v." thêm; worker ghi các nguyên tắc ChatGPT đề xuất thêm vào mục riêng để owner duyệt, không tự nâng thành quy tắc.)
## Plan
- [x] Mở Playwright bằng profile Chrome "Văn Thượng", vào link share, lưu toàn bộ chat ra `wip/2026-11-26/chatgpt-share.md`
- [x] Tóm tắt góp ý review buổi 1 (từng slide) và gợi ý buổi 2 vào `wip/2026-11-26/chatgpt-summary.md`
- [x] Hỏi tiếp ChatGPT khi góp ý chưa rõ hoặc chưa theo nguyên tắc slide ở Context (gửi nguyên tắc cho nó). Lưu hỏi/đáp vào `chatgpt-share.md`
- [x] Lập danh sách sửa cho `lesson_1/index.html` (slide nào, sửa gì, vì sao). Ghi vào file kết quả. Việc nào đổi nội dung lớn hoặc mơ hồ thì đánh dấu "cần owner duyệt", không tự làm
- [x] Sửa `lesson_1/index.html` (và `ai.css`/`ai.js` nếu cần) theo danh sách việc rõ ràng; giữ số slide và README khớp nhau
- [x] Mở thử trong trình duyệt, duyệt từng slide, không lỗi JS, chụp vài ảnh vào `wip/2026-11-26/img/`
- [x] Ghi kết quả + việc còn chờ owner ở mục Kết quả; thêm dòng vào `wip/2026-11-26/index.md`
## Kết quả

### Đã làm
- Chat đã lưu: [chatgpt-share.md](chatgpt-share.md). Tóm tắt: [chatgpt-summary.md](chatgpt-summary.md).
- Sửa `lesson_1/index.html` slide 10 (AI là gì) và slide 14 (Bản đồ AI), cùng `README.md`, `outline/02`, `03`, `07`. Vẫn 37 slide. Ảnh kiểm tra: `img/s2-ai.png`, `img/s3-bando.png`; không lỗi JS.
  - Slide 10: viết lại thẻ AI, LLM, Model (bỏ "tự học", "đọc hàng tỉ trang", "bộ não"); thay thẻ Agent bằng thẻ "ChatGPT (ứng dụng)" để phân biệt ứng dụng và model.
  - Slide 14: bỏ Codex, Claude Code; Gemini "kết nối Gmail, Drive nếu bạn cấp quyền".

### Quyết định của worker
- Profile "Văn Thượng" (Profile 6) bị khoá vì Chrome đang mở, không tắt Chrome. Dùng bản copy nhỏ (cookie, storage) ở `/tmp/aw-pw`. Bản copy không đăng nhập được ChatGPT (không giải mã được cookie), nhưng trang share đọc được không cần đăng nhập.
- Bước "hỏi tiếp ChatGPT" bỏ qua: không đăng nhập được, và chat đã có đủ góp ý. Không gửi gì lên ChatGPT. Nguyên tắc slide chưa gửi cho ChatGPT.
- Chỉ sửa việc rõ ràng, nhỏ. Việc đổi lớn để chờ owner duyệt (bên dưới). Chưa tạo slide buổi 2.

### Cần owner duyệt (chưa làm)
1. Phần 1 Tư duy phản biện: rút 5 slide còn 1 (bỏ 3 cấp độ, ví dụ tảo hôn).
2. Phần 4: rút 6 slide còn 2 (4 ý); chuyển nguyên tắc 3 "Projects/Skills" sang buổi 2-3.
3. Thêm slide "ChatGPT thực chất là gì" (sơ đồ Bạn → Ứng dụng → Model) và slide "AI là gì" bằng ví dụ đời thường (Gmail, YouTube).
4. Thêm demo Context "本宫不会放过你" (có/không context) làm cầu nối Prompt → Context ở phần 5.
5. Phần 6: nhấn 3 phần Knowledge / Instructions / Prompt.
6. Phần 8: bài tập cụ thể hơn (1 việc thật, C-T-R, sửa ≥1 lần, kiểm tra).
7. Slide 12 "2 loại AI" và `outline/03` mục 2b (nói miệng về Codex/Claude Code) chưa chỉnh.
8. Nguyên tắc slide thêm của ChatGPT: xem cuối [chatgpt-summary.md](chatgpt-summary.md).
9. Buổi 2, 3: chọn có làm không (gợi ý trong summary).
