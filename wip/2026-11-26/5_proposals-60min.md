# Sửa proposals.md: lộ trình 60 phút, giữ ý tưởng của owner
## Input
Owner (2026-11-26): Ý tưởng lộ trình và format ok (tỉ lệ giải thích / demo / thực hành, số slide, nguyên tắc). Sửa lại [proposals.md](proposals.md) cho mượt hơn: câu chữ, giao diện, slide bên trong. Thời lượng: 60 phút (chốt sau khi owner trả lời "60p"). Giữ toàn bộ slide liên quan demo Gemini miễn phí. Bỏ "bài tập tự làm", thay bằng bài tập tư duy giải quyết vấn đề.
## Context
- Ý tưởng owner (giữ nguyên): 3 buổi (1 Prompt & Context, 2 Workflow & Agent, 3 AI Assistant), tỉ lệ giải thích/demo/thực hành 30/30/40 · 25/35/40 · 20/25/55; số slide không tính slide tiêu đề và chuyển phần; 5–10 phút cuối hỏi đáp; ưu tiên kết quả học tập hơn tiến độ trình chiếu.
- Thời lượng: owner chốt 60 phút. Mặc định hiểu là MỖI BUỔI 60 phút, 3 buổi giữ nguyên. Chi tiết nội dung buổi 2–3 chỉ đổi thời lượng, không viết lại ở lượt này.
- Concept buổi 1 đã gợi ý cho owner: "Dùng AI như trợ lý: biết giao việc, cho đủ bối cảnh, tự kiểm tra kết quả."
- Bảng buổi 1, 60 phút (owner duyệt ý tưởng, chưa duyệt số phút chính xác):
  - Mở đầu: không tin tuyệt đối, phải kiểm tra (gộp tư duy phản biện) — 2 phút
  - AI là gì: AI → học máy → LLM → ứng dụng (ChatGPT, Gemini, Claude), sửa theo slide 10 — 6 phút
  - Cách giao việc: nguyên tắc (1 slide, 3 ý: giao rõ, cho đủ bối cảnh, kiểm tra) + Prompt C-T-R, ví dụ tốt/xấu, lặp để chỉnh (tên phần "Cách giao việc (Prompt Engineering)") — 6 phút
  - Context: là gì, ví dụ 本宫 có/không bối cảnh (người nói đúng sắc thái), Knowledge + Instructions + Prompt — 4 phút
  - Demo: Gemini miễn phí + Drive, soạn email cá nhân hóa — GIỮ TOÀN BỘ slide liên quan — 18 phút
  - Thực hành: một việc thật, có đầu ra cụ thể — 17 phút
  - Tổng kết + bài tập tư duy giải quyết vấn đề — 2 phút
  - Hỏi đáp — 5 phút
  - Tổng 60 phút. Tỉ lệ giải thích 18 / demo 18 / thực hành 17+ (lệch nhẹ khỏi 30/30/40 vì 60 phút; ghi rõ trong file).
- Số slide buổi 1: 8–10 slide (không tính tiêu đề, chuyển phần) — tỉ lệ theo 60 phút so với 12–15 của 120 phút. Không cắt slide Gemini.
- Mục đích: câu chữ dễ hiểu cho người không rành công nghệ; giao diện mượt, không tràn chữ; không đổi slide khác ngoài các mục trên.
## Plan
- [ ] Đọc [proposals.md](proposals.md) và [proposals-v2.md](proposals-v2.md) (để lấy slide cũ, không lấy phần kỹ thuật không cần); liệt kê slide buổi 1 trong `lesson_1/` và map vào bảng trên
- [ ] Sửa `proposals.md` tại chỗ (không tạo file mới): đổi lộ trình sang 60 phút/buổi theo Context; sửa câu chữ mượt; giữ mục checkbox để owner tick; bỏ bài tập cũ, thêm bài tập tư duy giải quyết vấn đề
- [ ] Ghi mục "Cần owner quyết" tách riêng: (1) buổi 2–3 có giữ 60 phút không; (2) tên "Prompt Engineering" có để trong ngoặc không; (3) Gemini có cần tài khoản trước buổi không
- [ ] Không sửa `lesson_1/`, không tạo `lesson_1_new/` ở lượt này
- [ ] Kiểm tra: tổng phút buổi 1 = 60; số slide 8–10; không mâu thuẫn với Context
- [ ] Ghi Kết quả trong file này; thêm dòng index
## Kết quả
