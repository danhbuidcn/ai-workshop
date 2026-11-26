# Gợi ý lại nội dung mục 2–8 trong proposals.md (theo ý owner + chat ChatGPT)
## Input
Owner (2026-11-26): Mục 1 owner đã tự viết. Gợi ý nội dung tiếp theo cho các mục còn lại (2–8). Có thể đọc nội dung session chat với ChatGPT.
## Context
- Sửa tại chỗ [proposals.md](proposals.md): GIỮ NGUYÊN mục 1 (owner viết). Viết lại mục 2–8. Nội dung mục 2–8 hiện có là do Claude gợi ý trước đó, owner chưa duyệt; được thay hoàn toàn (git giữ bản cũ).
- Phong cách theo mục 1 của owner: mỗi mục `# tên mục`, bên dưới `- ...` ngắn, là các ĐẦU MỤC/câu hỏi/ý lớn (ví dụ "Phản biện là gì?", "Mục tiêu: ..."), không viết dài thành đoạn giải thích. Mỗi đầu mục sau này sẽ thành 1–2 slide.
- 8 mục (owner đã chốt): 1 Tư duy phản biện · 2 AI là gì (kèm công cụ phổ biến) · 3 5 nguyên tắc khi làm việc với AI · 4 Prompt Engineering (C-T-R, ví dụ tốt/xấu, 4 năng lực cốt lõi) · 5 Context Engineering · 6 Demo: dùng Gemini miễn phí · 7 Tư duy giải quyết vấn đề bằng AI (sơ đồ Input → Understand → Plan → Execute → Review → Improve) · 8 Tổng kết. Không có mục thực hành riêng.
- Ràng buộc: owner trình bày trong 60 phút; người nghe non-tech; từ đơn giản; hạn chế câu vừa tiếng Việt vừa tiếng Anh (đặc biệt mục 3). Chỉ làm nội dung.
- Nguồn để lấy ý: [chatgpt-share.md](chatgpt-share.md), [chatgpt-follow-up.md](chatgpt-follow-up.md), [chatgpt-summary.md](chatgpt-summary.md), [proposals-v2.md](proposals-v2.md), và text các slide hiện có trong `lesson_1/index.html` + `lesson_1/outline/`. Chỉ đọc file đã lưu, không cần mở Chrome.
- Ràng buộc từng mục:
  - Mục 4: "4 năng lực cốt lõi" lấy từ slide hiện tại (khung 4D ở slide "Cách giao việc"). Dùng tên tiếng Việt, không để tên tiếng Anh trong ngoặc.
  - Mục 6: giữ TOÀN BỘ nội dung các slide Demo Gemini hiện có (Drive, sổ ghi chú, Instructions, soạn thư...). Không thêm Gem/Canvas/Deep Research nếu slide hiện tại chưa có.
  - Mục 2: slide 10 sẽ viết lại theo yêu cầu owner (xem [4_slide10-ai-explain.md](4_slide10-ai-explain.md)): ChatGPT/Gemini là gì, AI gồm những gì, từ đơn giản.
  - Mục 5: ví dụ 本宫不会放过你 có/không bối cảnh, người nói là phi tần (không phải Thái tử).
  - Mục 7: bám sơ đồ 6 bước; mỗi bước 1 dòng đời thường.
## Plan
- [x] Đọc các nguồn ở Context; gom ý nào ChatGPT góp ý đáng giữ cho từng mục
- [x] Viết lại mục 2–8 trong `proposals.md` theo phong cách mục 1 (đầu mục ngắn); giữ nguyên mục 1
- [x] Ghi vào mục Kết quả: mỗi mục lấy ý từ đâu (ChatGPT / slide cũ / mới), chỗ nào chưa chắc để owner quyết
- [x] Kiểm tra: đủ 8 mục, mục 1 không đổi, mục 6 khớp slide cũ, ít chữ, không lẫn Anh-Việt trong cùng câu; thêm dòng index
## Kết quả
**Đã làm** (2026-11-26): viết lại mục 2–8 trong [proposals.md](proposals.md); mục 1 giữ nguyên (đã so với bản cũ, giống 100%).
| Mục | Lấy ý từ |
|---|---|
| 2 AI là gì | Slide 10/11/12 hiện có + [4_slide10-ai-explain.md](4_slide10-ai-explain.md) (3 lớp, vỏ/bộ xử lý) + ChatGPT (ChatGPT là ứng dụng, không phải "AI chung"); công cụ từ slide Bản đồ AI |
| 3 Năm nguyên tắc | Slide 5 nguyên tắc hiện có, dịch sang tiếng Việt (bỏ câu tiếng Anh) |
| 4 Prompt | Slide C-T-R + 4 năng lực (tên tiếng Việt, không ngoặc Anh); ví dụ xấu/tốt từ bản cũ |
| 5 Context | Ví dụ 本宫不会放过你 (người nói là phi tần), từ ChatGPT + owner |
| 6 Demo Gemini | Toàn bộ slide Demo hiện có (tổng quan, 5 bước, 3 file mẫu). Bỏ dòng "Gem, Canvas, Deep Research" của bản cũ vì slide không có |
| 7 Giải quyết vấn đề | Sơ đồ 6 bước (từ chatgpt-summary), mỗi bước 1 ví dụ đời thường mới |
| 8 Tổng kết | Mới, bám 7 mục trên |

**Quyết định / chỗ owner cần xem:**
- Tên 6 bước dịch sang tiếng Việt (Đầu vào, Hiểu, Lập kế hoạch, Thực hiện, Kiểm tra, Cải thiện) để không lẫn Anh-Việt; nếu muốn giữ tên Anh cho sơ đồ thì đổi.
- Mục 2 đưa Perplexity vào danh sách công cụ vì slide Bản đồ AI có.
- Mục 4: không đưa Context/Task/Rules chữ Anh vào chữ Việt trong cùng câu, trừ tên công thức "C-T-R".
- Chưa kiểm tra slide hiện tại của mục 5 (slide ví dụ 2 cách hỏi ở mục 3 có thể gộp vào mục 4).
- Dòng index: ngày 2026-11-26 đã có dòng; không sửa wip/index.md theo yêu cầu.
