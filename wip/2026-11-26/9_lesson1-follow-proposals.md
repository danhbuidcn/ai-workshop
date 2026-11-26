# Sửa lesson_1 theo proposals.md (8 mục, 60 phút)
## Input
Owner (2026-11-26): "sửa lại lession_1" — sửa thẳng `lesson_1/` theo nội dung đã chốt trong [proposals.md](proposals.md) (không tạo `lesson_1_new`).
## Context
- Owner chốt thêm 2 chỗ ở proposals.md (làm TRƯỚC khi sửa slide): (a) mục 3 GIỮ dòng "Ví dụ: cùng 1 việc, 2 cách hỏi" (slide ví dụ này giữ lại); (b) mục 8 (Tổng kết): tách 5 nguyên tắc thành 5 dòng riêng, mỗi dòng 1 nguyên tắc bằng tiếng Việt như mục 3.
- Nguồn nội dung: [proposals.md](proposals.md), 8 mục theo thứ tự: 1 Tư duy phản biện · 2 AI là gì · 3 5 nguyên tắc khi làm việc với AI · 4 Prompt Engineering · 5 Context Engineering · 6 Demo: dùng Gemini miễn phí · 7 Tư duy giải quyết vấn đề bằng AI · 8 Tổng kết. Buổi trình bày 60 phút, người nghe non-tech.
- Làm trên `lesson_1/` (index.html, ai.css, ai.js, README.md, outline/, img/). Git giữ bản cũ; ghi hash commit trước khi sửa vào Kết quả để owner so/khôi phục.
- Việc cần làm theo mục:
  - Slide "Bản đồ buổi học" (slide 3): đổi thành 8 mục như trên, hiện hết, tên và mô tả ngắn theo proposals.md; số/màu/tag `data-s` khớp.
  - Mục 1: giữ concept owner đã xây (phản biện là gì, 3 cấp độ, tại sao, mục tiêu "cái tôi phi lý", vì sao quan trọng với AI). Thêm/sửa slide cho đủ 5 đầu mục owner viết, dùng nội dung slide hiện có là chính.
  - Mục 2: viết lại slide "AI là gì" theo proposals.md mục 2 (AI gồm những gì, ChatGPT/Gemini là gì, công cụ phổ biến, vì sao AI sai, chốt). Từ đơn giản. BỎ slide "2 loại AI" và slide/chuyển phần "Bản đồ AI" cũ nếu trùng (gộp ý vào mục 2).
  - Mục 3: giữ slide "5 nguyên tắc = 5 ngón tay" (bố cục như ảnh owner đã gửi), nhưng chữ tiếng Việt, 5 câu như proposals.md mục 3; bỏ trích dẫn tiếng Anh. Các slide giải thích riêng từng nguyên tắc: rút gọn hoặc bỏ nếu proposals.md không có ý đó.
  - Mục 4: Prompt Engineering: C-T-R, ví dụ xấu/tốt, sửa từng bước, 4 năng lực cốt lõi (khung 4D, từ slide cũ, tên tiếng Việt).
  - Mục 5: Context Engineering: Context là gì, 3 phần, ví dụ 本宫 có/không bối cảnh (phi tần nói với cung nữ), câu hỏi cho lớp, chốt.
  - Mục 6: Demo Gemini miễn phí: GIỮ NGUYÊN toàn bộ slide hiện có (tổng quan, 5 bước, 3 file mẫu). Chỉ đổi số mục/tag. Không thêm Gem/Canvas/Deep Research.
  - Mục 7: slide mới: sơ đồ 6 bước dọc (Input → Understand → Plan → Execute → Review → Improve, mỗi bước có tiếng Việt như proposals.md), kèm ví dụ đời thường. Kiểu giao diện như ảnh owner gửi (tiêu đề đậm, dòng phụ nhạt, mũi tên ↓).
  - Mục 8: 1 slide Tổng kết theo proposals.md mục 8 (đủ 5 nguyên tắc, 4 năng lực, 6 bước). Bỏ phần "Bài tập cuối" và các slide thực hành riêng, vì owner không làm mục thực hành.
  - README.md và `outline/` cập nhật cho khớp: tên mục, số slide, tổng thời lượng 60 phút.
- Quy tắc slide: ít chữ, 1 ý/slide, tiêu đề nói kết luận, ưu tiên hình, chữ ≥ 12px, tên tác giả góc trái trên, phong cách PowerPoint hiện có; nút/link đang chạy phải còn chạy.
- Slide nào bị bỏ hoặc gộp phải liệt kê rõ trong Kết quả để owner kiểm tra.
- Plan [4_slide10-ai-explain.md](4_slide10-ai-explain.md) và [2_lesson1-new-1h.md](2_lesson1-new-1h.md) thay bằng plan này (không chạy riêng).
## Plan
- [x] Sửa `proposals.md`: mục 3 giữ dòng ví dụ; mục 8 tách 5 nguyên tắc thành 5 dòng (các mục khác không đổi); commit riêng
- [x] Ghi `git rev-parse HEAD` hiện tại (bản cũ) vào Kết quả; đọc `lesson_1/index.html`, README, outline; lập bảng slide cũ → giữ / sửa / gộp / bỏ / mới ngay trong Kết quả
- [x] Sửa slide "Bản đồ buổi học" theo 8 mục
- [x] Mục 1 và mục 2: sửa/bỏ/gộp slide theo Context
- [x] Mục 3: slide 5 ngón tay bằng tiếng Việt; rút các slide giải thích dư
- [x] Mục 4 và mục 5: Prompt Engineering, Context Engineering theo Context
- [x] Mục 6: đổi số/tag, giữ nguyên nội dung slide Demo Gemini
- [x] Mục 7: tạo slide 6 bước; mục 8: slide Tổng kết; bỏ slide Bài tập cuối/thực hành riêng
- [x] Đồng bộ README và outline; đánh số lại slide, mục lục, `data-s`, tag
- [x] Mở thử trên trình duyệt: duyệt từng slide, không lỗi JS, không tràn chữ, nút/link chạy; chụp ảnh slide chính vào `wip/2026-11-26/img/`
- [x] Ghi Kết quả: số slide trước/sau, danh sách slide bỏ/gộp/mới, chỗ cần owner xem kĩ; thêm dòng index
## Kết quả
### Tiến độ
- 2026-11-26: proposals.md đã sửa (commit d5a1682): mục 3 vốn đã có dòng ví dụ, mục 8 tách 5 dòng.
- Bản cũ để so/khôi phục: commit `67f1bb62f423cca383d221c0b4149ffbeee03ca4` (lesson_1 = 38 slide; README ghi 37, chưa tính slide Cảm ơn).
### Bảng slide cũ → mới
| Slide cũ | Việc |
|---|---|
| 1 Tiêu đề, 2 Học xong được gì | giữ |
| 3 Bản đồ buổi học | sửa: 8 mục mới |
| 4–8 Mục 1 (opener, phản biện, 3 cấp độ, tại sao, cái tôi phi lý) | giữ |
| (mới) Mục 1: "Vì sao quan trọng khi dùng AI" | mới |
| 9 Opener AI là gì | sửa nhẹ |
| 10 AI là gì (4 thẻ AI/LLM/Model/ChatGPT) | viết lại: 3 slide mới "AI là gì", "AI gồm những gì", "ChatGPT, Gemini là gì" |
| (mới) Công cụ phổ biến | mới, lấy ý slide "4 cái tên" |
| 11 Vì đoán nên có thể sai | sửa: thêm chốt |
| 12 2 loại AI | bỏ (ý "gợi ý video, lọc thư rác" gộp vào slide "AI là gì") |
| 13–14 Bản đồ AI (opener + 4 cái tên) | bỏ opener, slide 4 tên gộp vào "Công cụ phổ biến" |
| 15 Opener 5 nguyên tắc, 16 5 ngón tay | giữ opener (số mục 3); 5 ngón tay: chữ Việt |
| 17–21 5 slide giải thích từng nguyên tắc | bỏ (proposals không có ý này) |
| 22 Ví dụ cùng 1 việc, 2 cách hỏi | giữ (owner chốt) |
| 23 Opener Cách giao việc, 24 C-T-R, 25 4 năng lực | thành mục 4 Prompt Engineering: sửa C-T-R, 4 năng lực tiếng Việt; thêm ví dụ xấu, ví dụ tốt, sửa từng bước |
| (mới) Mục 5 Context Engineering | 5 slide mới |
| 26–32 Gemini (7 slide) | giữ nguyên nội dung, đổi số mục |
| (mới) Mục 7 | opener + sơ đồ 6 bước + ví dụ đời thường |
| 33 Tổng kết | sửa: 7 ô mục, đủ 5 nguyên tắc, 4 năng lực, 6 bước |
| 34–37 Bài tập cuối | bỏ |
| 38 Cảm ơn | giữ |
## Kết quả
Xong. Slide: 38 → 41 (mục 1–7 mỗi mục mở bằng 1 slide chuyển phần, mục 8 là 1 slide Tổng kết, thêm slide Cảm ơn). Lịch 60 phút: xem [README](../../lesson_1/README.md). Ảnh chụp slide chính: [img/](img/) (`lesson1-new-s*.png`). Mở bằng Chrome headless từng slide 1–41: không lỗi JS, mọi link trong Tổng kết trỏ đúng slide.

Commit: `d5a1682` (proposals), `30b346e` (bảng slide), rồi commit slide `Rewrite lesson_1 slides…` và `Update lesson_1 README and outline…`.

### Slide bỏ / gộp / mới (xem bảng ở trên)
- Bỏ: "2 loại AI", opener "Bản đồ AI", 5 slide giải thích từng nguyên tắc, 4 slide Bài tập cuối.
- Gộp: "4 cái tên hay gặp" → "Công cụ phổ biến" (mục 2); "Gmail lọc thư rác, gợi ý video" → slide "AI là gì".
- Mới: mục 1 "Vì sao quan trọng khi làm việc với AI"; mục 2 "AI gồm những gì", "ChatGPT, Gemini là ứng dụng"; mục 4 ví dụ xấu / ví dụ tốt / sửa từng bước; mục 5 (5 slide); mục 7 (3 slide); Tổng kết viết lại.
- Mục 6 (Gemini): giữ nguyên 7 slide, đổi số mục.

### Quyết định tôi tự làm (owner nên xem)
- Mục 1 slide mới: proposals chỉ có tiêu đề, nên tôi viết 3 ý (AI nói trôi chảy · có thể sai · bạn chịu trách nhiệm).
- Mục 4 "sửa từng bước": ví dụ nhận xét ("Giọng thân thiện hơn, rút còn 40 chữ, thêm dòng nhắc mang sổ liên lạc") do tôi viết.
- Mục 5: câu AI dịch ("Tôi sẽ không tha cho bạn." / "Bản cung sẽ không tha cho ngươi!") là minh hoạ; đáp án câu hỏi lớp (không dùng "bản cung", xưng "thần thiếp") do tôi thêm sau nút "Bấm xem đáp án".
- Mục 7: ví dụ đời thường cho 6 bước đặt ở slide thứ hai (cards), sơ đồ dọc ở slide thứ nhất.
- Tổng kết: 7 ô (mục 1–7), bấm ô hiện ý; 5 nguyên tắc 5 dòng riêng.
- Màu mục theo số mục (CSS `data-s`) giữ nguyên bảng màu cũ.

### Còn lại / lưu ý
- Khung đen (prompt) ở mục 5 chữ 15px (còn ≥ 12px nhưng nhỏ); chưa tăng được vì CSS cũ.
- File ảnh `wip/2026-11-26/img/` chỉ 7 slide chính, không chụp hết 41.
- Không sửa `wip/index.md` (theo quy định); dòng index trong [index.md](index.md) của ngày: coordinator cập nhật.
