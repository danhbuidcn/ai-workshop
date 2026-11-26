# Sửa lesson_1 sau khi owner review (gộp, bỏ, đổi tiêu đề, hàng ngang)
## Input
Owner (2026-11-26) sau khi xem `lesson_1` (41 slide), nhận xét "dài quá":
1. Slide 21 và 22 gộp làm 1.
2. Slide ở ảnh owner gửi (tiêu đề "Context (bối cảnh) là thông tin AI cần biết để làm đúng việc", 3 thẻ Tài liệu / Chỉ dẫn cách làm / Câu hỏi lúc này): tiêu đề chỉ để "Context", bên dưới thêm dòng chữ nhỏ hơn giải thích.
3. Bỏ slide 27, 28, 29.
4. Slide 30 đổi tiêu đề từ "Gemini miễn phí: làm thật" thành "Demo: dùng Gemini miễn phí".
5. ~~Slide 38 viết theo hàng ngang~~ → đổi ý: XOÁ slide 38, GIỮ slide 39 (không viết lại 38).
## Context
- Số slide ở trên là số trong bộ 41 slide HIỆN TẠI của `lesson_1/index.html`, tính TRƯỚC khi sửa bất cứ thứ gì. Làm theo thứ tự: ghi lại tên 5 slide (21, 22, 27, 28, 29, 30, 38, 39) vào Kết quả trước, rồi mới sửa (số sẽ dịch sau khi bỏ/gộp).
- Slide ở ảnh: tìm theo chữ tiêu đề ở mục 2; có thể trùng với slide 21 hoặc 22 (khi gộp 21+22, giữ đúng bố cục 3 thẻ của ảnh, tiêu đề "Context", dòng nhỏ bên dưới "là thông tin AI cần biết để làm đúng việc").
- Gộp 21+22: giữ ý chính của cả hai, 1 ý/slide, ít chữ; bỏ ý trùng. Nếu không gộp gọn được, làm tốt nhất rồi ghi rõ trong Kết quả để owner quyết.
- Slide 27, 28, 29 thuộc phần Gemini (hiện "giữ nguyên toàn bộ"); owner đã chốt bỏ 3 slide này. Ghi tên 3 slide bị bỏ vào Kết quả. Các slide Demo Gemini còn lại giữ nguyên.
- Slide 38: XOÁ. Slide 39: GIỮ nguyên. Ghi tên 38 và 39 vào Kết quả trước khi xoá; nếu 39 trùng ý với 38 hoặc link Tổng kết trỏ vào 38 thì trỏ lại sang 39. Không viết lại bố cục 38 thành hàng ngang nữa.
- Sau khi bỏ/gộp: đánh số lại slide, mục lục, `data-s`, tag, link trong Tổng kết, README và `outline/` cho khớp; cập nhật `wip/2026-11-26/proposals.md` (mục 5, mục 6, mục 8 nếu đổi) cho khớp.
- Không đổi nội dung nào khác ngoài 5 việc trên. Quy tắc slide cũ vẫn áp dụng (ít chữ, chữ ≥ 12px, nút/link chạy).
## Plan
- [x] Ghi `git rev-parse HEAD` (bản trước khi sửa) và tên slide 21, 22, 27, 28, 29, 30, 38, 39 hiện tại vào Kết quả
- [x] Gộp slide 21 + 22 thành 1; áp dụng tiêu đề "Context" + dòng nhỏ giải thích cho slide ở ảnh
- [x] Bỏ slide 27, 28, 29
- [x] Đổi tiêu đề slide 30 thành "Demo: dùng Gemini miễn phí"
- [x] Xoá slide 38, giữ slide 39 (sửa link/trỏ nếu cần)
- [x] Đánh số lại, đồng bộ README, `outline/`, link Tổng kết, `proposals.md`
- [x] Mở thử từng slide: không lỗi JS, không tràn chữ, link chạy; chụp ảnh slide đã sửa vào `wip/2026-11-26/img/`
- [x] Ghi Kết quả: số slide trước/sau, tên slide gộp/bỏ; thêm dòng index
## Kết quả
- Bản trước khi sửa: `dc72401eb884521374b799b552856da804f94aeb`. 41 slide → 36 slide.
- Tên slide cũ: 21 = Ví dụ xấu (`s4-xau`), 22 = Ví dụ tốt (`s4-tot`), 27 = Không có bối cảnh, 28 = Thêm bối cảnh, 29 = Câu hỏi cho cả lớp, 30 = Gemini miễn phí: làm thật (chuyển phần), 38 = Giải quyết vấn đề bằng AI: 6 bước (sơ đồ dọc), 39 = 6 bước, như nấu một bữa cơm.
- Gộp 21+22 → slide 21 "Ví dụ: prompt xấu và prompt tốt" (hai cột; ví dụ tốt rút gọn chữ). Slide ảnh của owner là slide 26 cũ (`s5-la`), không trùng 21/22: nay là slide 25, tiêu đề "Context" + dòng nhỏ "là thông tin AI cần biết để làm đúng việc".
- Bỏ 27, 28, 29. Slide 30 đổi tiêu đề "Demo: dùng Gemini miễn phí" (nay là slide 26). Xoá 38, giữ 39 (nay là 34).
- Link Tổng kết: `s5-co` → `s5-la`; `s7-6buoc` → `s7-vidu` (mục 7 giờ có 2 ý cùng trỏ slide 34).
- Số mới: mục 4 = 19–23, mục 5 = 24–25, mục 6 = 26–32, mục 7 = 33–34, Tổng kết = 35, Cảm ơn = 36. Đã sửa README, `outline/`, `proposals.md`. Số slide tự đếm từ HTML nên không phải sửa mục lục.
- Chụp ảnh slide 21, 25, 26, 34, 35 bằng Chrome headless: [wip/2026-11-26/img/](img/). Không tràn chữ. Không có Playwright nên chưa bấm thử link Tổng kết bằng máy; đã kiểm bằng đọc code (`data-to` trỏ id còn tồn tại).
- Việc còn lại: CSS `.flow6` không còn dùng (để nguyên, ngoài phạm vi). Mục lục mở đầu (slide 3) không đổi vì chỉ nêu 8 mục.
