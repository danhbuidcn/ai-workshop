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
- [ ] Ghi `git rev-parse HEAD` (bản trước khi sửa) và tên slide 21, 22, 27, 28, 29, 30, 38, 39 hiện tại vào Kết quả
- [ ] Gộp slide 21 + 22 thành 1; áp dụng tiêu đề "Context" + dòng nhỏ giải thích cho slide ở ảnh
- [ ] Bỏ slide 27, 28, 29
- [ ] Đổi tiêu đề slide 30 thành "Demo: dùng Gemini miễn phí"
- [ ] Xoá slide 38, giữ slide 39 (sửa link/trỏ nếu cần)
- [ ] Đánh số lại, đồng bộ README, `outline/`, link Tổng kết, `proposals.md`
- [ ] Mở thử từng slide: không lỗi JS, không tràn chữ, link chạy; chụp ảnh slide đã sửa vào `wip/2026-11-26/img/`
- [ ] Ghi Kết quả: số slide trước/sau, tên slide gộp/bỏ; thêm dòng index
## Kết quả
