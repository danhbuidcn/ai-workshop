# Chat tiếp với ChatGPT: hỏi thêm về slide, lộ trình, format
## Owner duyệt (2026-11-26)
Owner cho phép: copy `Profile 6` ("Văn Thượng") từ `~/.config/google-chrome` sang một thư mục riêng ngoài repo (ví dụ `~/.cache/pw-vanthuong`, quyền 700), rồi mở bản copy bằng Playwright (Chrome thật, `channel=chrome`, dùng `--user-data-dir` riêng, không phải thư mục mặc định). Chỉ để chat với ChatGPT. Không đưa bản copy vào repo/git, không ghi cookie ra log. Xong việc thì xoá bản copy. Nếu bản copy mất đăng nhập: dừng, báo owner.

## Owner duyệt lần 2 (2026-11-26)
Cách copy profile đã thử, mất đăng nhập. Owner chọn: đăng nhập một lần trong profile riêng của Playwright.
- Mở cửa sổ có giao diện (headed) bằng Playwright, Chrome thật (`channel=chrome`), `--user-data-dir=~/.cache/pw-chatgpt` (quyền 700, ngoài repo, KHÔNG xoá khi xong để dùng lại), vào https://chatgpt.com/ .
- Giữ cửa sổ mở, kiểm tra mỗi vài giây xem đã đăng nhập chưa (tối đa 10 phút). Owner tự gõ tài khoản/mật khẩu/mã 2FA. Worker không đọc, không ghi lại, không đoán mật khẩu.
- Đăng nhập xong thì làm tiếp từ bước 2: chat theo danh sách 8 câu hỏi.
- Quá 10 phút chưa đăng nhập: đóng cửa sổ, dừng, báo owner.
- Không dùng profile Chrome của owner.

**Cập nhật owner:** đã đăng nhập xong. Chat cần chat tiếp là chat có tên "Bổ sung nội dung workshop AI" (tìm trong thanh bên lịch sử), không tạo chat mới.

**Cập nhật owner (lần 6):** owner báo đã đăng nhập trong cửa sổ lần trước nhưng worker không nhận ra. Profile `~/.cache/pw-chatgpt` có thể đã lưu phiên đăng nhập: mở lại, nếu thấy ô nhập chat hoặc danh sách chat ở thanh bên thì coi là đã đăng nhập, làm tiếp ngay. Đừng chỉ dựa vào việc nút "Đăng nhập" biến mất; chụp ảnh màn hình để kiểm tra. Chưa thấy đăng nhập thì chờ owner (owner đang ngồi trước máy), tối đa 10 phút. Chat cần chat tiếp: "Bổ sung nội dung workshop AI".

## Đổi cách mở browser (2026-11-26, lần 7) — chờ owner ok
Vấn đề: Chrome do Playwright mở (có cờ automation) bị Cloudflare chặn, chatgpt.com kẹt "Just a moment…" và reload liên tục.
Cách mới: Chrome THƯỜNG (không cờ automation) tự mở riêng, Playwright chỉ nối vào bằng CDP (`chromium.connect_over_cdp`).
- Owner chạy: `google-chrome --user-data-dir=$HOME/.cache/pw-chatgpt --remote-debugging-port=9222 --remote-debugging-address=127.0.0.1 --no-first-run https://chatgpt.com/` (profile riêng, không phải thư mục mặc định, nên Chrome 149 cho phép cổng debug; chỉ nghe trên localhost).
- Owner tự đăng nhập ChatGPT một lần, để cửa sổ mở.
- Worker nối vào `http://127.0.0.1:9222`, mở chat "Bổ sung nội dung workshop AI", chat theo 8 câu hỏi. Không tự launch Chrome, không đóng cửa sổ của owner.
- Vẫn bị Cloudflare chặn: dừng, báo owner chọn cách tự chat.

**Ràng buộc owner thêm (2026-11-26):** buổi chia sẻ chỉ gói trong 1 giờ; học viên không rành công nghệ (non-tech). Khi hỏi ChatGPT và viết `proposals.md`: đề xuất phải vừa 1 giờ (ghi thời lượng từng phần, tổng ≤ 60 phút), dùng từ đời thường, không thuật ngữ khó, cắt bớt nội dung nếu thừa. Đề xuất nào làm tăng thời lượng phải nói rõ bỏ phần nào để bù.

**Trọng tâm nội dung (owner, 2026-11-26):** chỉ tập trung vào TƯ DUY sử dụng AI để giải quyết vấn đề trong cuộc sống (cách nghĩ, cách hỏi, cách kiểm tra kết quả, ví dụ đời thường). Không đi sâu kiến thức kĩ thuật/công cụ. Khi hỏi ChatGPT và viết `proposals.md`: mỗi slide/phần phải trả lời được "giúp người nghe tư duy hoặc giải quyết việc đời thường thế nào". Phần nào chỉ là kiến thức kĩ thuật, không phục vụ mục tiêu này → đề xuất bỏ hoặc rút gọn.

## Câu hỏi cho ChatGPT
1. Gửi nguyên tắc slide của owner (ít chữ, 1 ý/slide, tiêu đề là kết luận, ưu tiên hình, không lặp, chữ ≥12px). Hỏi: với nguyên tắc này, phần 1 (tư duy phản biện) rút còn 1 slide thì giữ ý gì, bỏ ý gì?
2. Phần 2 "AI là gì": 2 slide A/B có đủ không? Slide 12 "2 loại AI" nên giữ, gộp hay bỏ?
3. Phần 4 "5 nguyên tắc": rút còn 2 slide thì giữ 4 ý nào; Projects/Skills chuyển buổi 2 hay 3?
4. Ví dụ Context 本宫不会放过你: đặt ở slide nào, mấy slide, có thay cho phần nào cũ không?
5. Phần 7–8 tổng kết + bài tập: đề xuất 1 slide tổng kết, 1 slide bài tập.
6. Lộ trình tổng 3 buổi: thứ tự, thời lượng mỗi buổi, Safety & Privacy và Evaluation đặt buổi nào?
7. Buổi 2 (Workflow, Agent, Harness) và buổi 3 (RAG, automation): có quá tải không, cắt gì?
8. Format buổi học: tỉ lệ nói/demo/thực hành, số slide mỗi buổi.
## Input
Owner (2026-11-26): Đã đóng Chrome. Chat tiếp với ChatGPT (tài khoản thuongvip99nd@gmail.com, profile Chrome "Văn Thượng"). Nếu cần sửa slide nào, hoặc sửa lộ trình / format nào thì báo owner để owner review. Không tự sửa phần lớn.
## Context
- Việc trước: [0_chatgpt-review-fix-slides.md](0_chatgpt-review-fix-slides.md). Đã có [chatgpt-share.md](chatgpt-share.md) (chat đã lưu) và [chatgpt-summary.md](chatgpt-summary.md) (tóm tắt, gồm danh sách đổi lớn chưa làm và gợi ý buổi 2, 3).
- Lần trước Chrome đang mở nên profile bị khoá, chưa chat tiếp được. Giờ Chrome đã đóng. Mở Chrome bằng Playwright với profile "Văn Thượng" (đã đăng nhập). Chỉ dùng để chat; không đổi cài đặt, không xoá chat. Nếu chat cũ (link share) là bản chỉ-đọc, mở chat gốc trong lịch sử hoặc tạo chat mới và dán ngữ cảnh cần thiết.
- Nguyên tắc slide của owner: bỏ thông tin vô nghĩa, ít chữ, mỗi slide 1 ý, tiêu đề nói kết luận, ưu tiên hình, không lặp ý, chữ không nhỏ hơn 12px.
- Quyền sửa: sửa được lỗi nhỏ rõ ràng (chính tả, chữ thừa). Mọi thay đổi slide lớn, lộ trình (thứ tự/số phần/thời lượng), format buổi học: KHÔNG sửa, chỉ ghi đề xuất vào file để owner duyệt.
## Plan
- [x] Đọc `chatgpt-summary.md` và `chatgpt-share.md`; lập danh sách câu hỏi cần ChatGPT làm rõ (mục 1–9 chưa làm, slide 12 "2 loại AI", buổi 2–3, lộ trình tổng, format)
- [x] (xong: nối Chrome của owner qua CDP 9222, hỏi đủ 8 câu, đã lưu [chatgpt-follow-up.md](chatgpt-follow-up.md)) Mở Playwright với profile "Văn Thượng", chat tiếp với ChatGPT từng câu hỏi; gửi nguyên tắc slide của owner; lưu hỏi/đáp vào `wip/2026-11-26/chatgpt-follow-up.md`
- [x] (xong: [proposals.md](proposals.md), 14 mục có checkbox) Viết `wip/2026-11-26/proposals.md` cho owner duyệt, mỗi đề xuất 1 mục: slide nào / lộ trình / format nào, sửa gì, vì sao, trước-sau ngắn. Có checkbox duyệt cho từng mục
- [x] (không có lỗi nhỏ cần sửa) Chỉ sửa trực tiếp lỗi nhỏ rõ ràng; ghi lại đã sửa gì
- [x] Ghi kết quả ở mục Kết quả; thêm dòng vào `wip/2026-11-26/index.md`
## Kết quả
- Nối vào Chrome thường của owner qua CDP (`127.0.0.1:9222`, đã đăng nhập, không bị Cloudflare chặn), mở chat "Bổ sung nội dung workshop AI", hỏi đủ 8 câu. Không đóng cửa sổ của owner, không còn tiến trình của mình.
- Hỏi/đáp nguyên văn: [chatgpt-follow-up.md](chatgpt-follow-up.md). Đề xuất để owner duyệt: [proposals.md](proposals.md) (A: slide buổi 1, B: lộ trình, C: buổi 2–3, D: format).
- Không sửa slide nào (đều là đổi lớn).
- Quyết định của mình: coi mục "lần 7" là đã duyệt; ChatGPT tự mâu thuẫn về Harness (câu 6 giữ, câu 7 bỏ) → để owner quyết ở mục C2. Ví dụ 本宫 cần owner kiểm tra sắc thái (ai nói câu này).
- Còn lại: owner tick các mục trong proposals.md; sau đó mới sửa slide.
