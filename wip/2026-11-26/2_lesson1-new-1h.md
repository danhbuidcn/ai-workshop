# Tạo lesson_1_new: bản buổi 1 gói trong 1 giờ, cho người non-tech
## Input
Owner (2026-11-26): Giữ nguyên nội dung `lesson_1`. Tạo `lesson_1_new` để owner tự xem và review. Buổi chia sẻ chỉ 1 giờ, học viên non-tech, nội dung chỉ tập trung vào tư duy dùng AI để giải việc đời thường.
## Context
- **Chưa chạy.** Chỉ làm sau khi owner duyệt `proposals-v2.md` (plan [3_proposals-v2.md](3_proposals-v2.md)). Khi chạy: làm theo các mục owner đã tick trong `proposals-v2.md`, ưu tiên hơn gợi ý A1–A5 bên dưới.
- `lesson_1/` (index.html, ai.css, ai.js, README.md, outline/, img/, sample_docs/, sources/): KHÔNG sửa, KHÔNG xoá, KHÔNG ghi đè. Chỉ đọc.
- `lesson_1_new/`: bản copy từ `lesson_1`, rồi sửa trong đó. Mở độc lập được (đường dẫn tương đối đúng).
- Tài liệu tham khảo: [chatgpt-summary.md](chatgpt-summary.md), [chatgpt-follow-up.md](chatgpt-follow-up.md), [proposals.md](proposals.md) (chỉ lấy mục A1–A5 liên quan buổi 1; bỏ các mục lộ trình 120 phút B/D vì không khớp 1 giờ; không đưa Harness/RAG/Agent vào).
- Ràng buộc:
  - Tổng thời lượng ≤ 60 phút gồm cả thực hành và hỏi đáp (5–10 phút cuối). Ghi thời lượng từng phần.
  - Non-tech: từ đời thường, không thuật ngữ khó (nếu bắt buộc thì giải thích 1 câu bằng ví dụ).
  - Trọng tâm: tư duy dùng AI (giao việc rõ, cung cấp bối cảnh, lặp lại để chỉnh, kiểm tra kết quả, chịu trách nhiệm) qua ví dụ đời thường. Phần chỉ là kiến thức kĩ thuật/công cụ → bỏ hoặc rút còn tối đa 1 slide.
  - Nguyên tắc slide: bỏ thông tin vô nghĩa, ít chữ, mỗi slide 1 ý, tiêu đề nói kết luận, ưu tiên hình/ví dụ, không lặp ý, chữ ≥ 12px.
- Gợi ý từ ChatGPT đã có (owner chưa duyệt từng mục; worker áp dụng vì hợp ràng buộc 1 giờ): A1 rút phần tư duy phản biện còn 1 slide; A2 bỏ slide "2 loại AI"; A3 rút 5 nguyên tắc còn ~2 slide; A4 thêm 2 slide ví dụ Context 本宫不会放过你 (có/không context; xưng hô "Bản cung" thường do phi tần nói, KHÔNG phải Thái tử: chọn người nói đúng sắc thái hoặc đổi ví dụ cho khỏi sai); A5 1 slide tổng kết + 1 slide bài tập.
- Giữ lại từ `lesson_1` những phần hợp (3W2H, C-T-R, ví dụ thực hành, tên tác giả góc trái trên, phong cách PowerPoint). Nút/liên kết đang chạy phải còn chạy.
## Plan
- [ ] Đọc `lesson_1/index.html`, `README.md`, `outline/`; lập bảng: slide cũ → giữ / rút / bỏ / gộp, kèm thời lượng, trong `lesson_1_new/CHANGES.md`
- [ ] Copy `lesson_1/` sang `lesson_1_new/` (đủ file để mở độc lập)
- [ ] Sửa `lesson_1_new/index.html` (+ `ai.css`, `ai.js`) theo bảng: cắt, gộp, thêm slide mới; chữ đời thường, ít chữ, 1 ý/slide
- [ ] Cập nhật `lesson_1_new/README.md` và `outline/` cho khớp (số slide, thời lượng, tổng ≤ 60 phút)
- [ ] Mở thử `lesson_1_new/index.html`: duyệt từng slide, không lỗi JS, link/nút còn chạy, không tràn slide; chụp vài ảnh vào `wip/2026-11-26/img/`
- [ ] Xác nhận `lesson_1/` không đổi (`git diff --stat -- lesson_1` rỗng)
- [ ] `CHANGES.md` ghi rõ: slide nào đổi, vì sao, phần nào "cần owner xem kĩ" (ví dụ 本宫). Ghi Kết quả ở dưới, thêm dòng index
## Kết quả
