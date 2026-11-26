# Tư duy phản biện
- Phản biện là gì?
- 3 cấp độ tư duy (lấy nội dung từ slide hiện tại)
- Tại sao phải phát triển tư duy phản biện?
- Mục tiêu: vượt qua "cái tôi phi lý"
- Tại sao tư duy phản biện lại quan trọng khi làm việc với AI
# AI là gì
- AI (trí tuệ nhân tạo): công nghệ giúp máy làm việc cần đầu óc người. Ví dụ: Gmail lọc thư rác, YouTube gợi ý video, dịch chữ.
- AI gồm các lớp, từ lớn đến nhỏ: AI nói chung → học máy (máy tự học từ dữ liệu) → mô hình ngôn ngữ lớn (máy đọc rất nhiều chữ để đoán chữ tiếp theo) → ứng dụng để bạn trò chuyện.
- Ví dụ đời thường: như điện thoại có vỏ bên ngoài, bên trong là bộ xử lý. Ứng dụng là vỏ, mô hình là bên trong.
- Công cụ phổ biến: ChatGPT (hãng OpenAI), Gemini (Google), Claude (Anthropic). Tên khác nhau, cách dùng giống nhau.
- Vì AI đoán chữ nên có lúc bịa ra điều không có thật mà vẫn nói rất tự tin.
- Chốt: AI bắt chước rất giỏi, nhưng không biết mình đúng hay sai.
# 5 nguyên tắc khi làm việc với AI
- 1. AI giỏi viết và suy luận, nhưng hoàn cảnh công việc chỉ bạn biết. Bạn cho đủ thông tin, AI mới làm tốt.
- 2. Câu trả lời đầu tiên chỉ là bản nháp. Cứ nhờ sửa tiếp: "ngắn hơn", "thân thiện hơn".
- 3. Kho tài liệu (nơi để thông tin) và cách làm việc (quy trình lặp lại) là hai thứ khác nhau. Nên dùng cả hai.
- 4. Việc lặp lại, có khuôn mẫu thì giao AI. Quyết định cần chịu trách nhiệm thì bạn giữ.
- 5. Thử trước khi tin: cho AI làm một việc bạn đã biết đáp án, xem có đúng không. Sau đó vẫn kiểm tra mỗi lần.
# Prompt Engineering
- Prompt là câu bạn viết để giao việc cho AI.
- Công thức C-T-R: Context (bối cảnh: bạn là ai, cho ai, tình huống gì), Task (việc cần làm, 1 việc rõ ràng), Rules (quy tắc: dài bao nhiêu, giọng gì).
- Ví dụ xấu: "Viết thông báo cho phụ huynh về buổi họp lớp."
- Ví dụ tốt: nói rõ giáo viên lớp 7A, họp 19h thứ Sáu phòng 204 (Context); viết thông báo mời họp (Task); dưới 60 chữ, giọng thân thiện, thiếu thông tin thì hỏi lại (Rules).
- Lặp để chỉnh: nhận xét cụ thể để AI sửa tiếp.
- 4 năng lực cốt lõi khi làm việc với AI:
  - Giao việc đúng (Delegation): chọn việc nào giao AI, việc nào người giữ.
  - Mô tả rõ (Description): nói với AI cho hiệu quả, chính là công thức C-T-R.
  - Đánh giá (Discernment): xét chất lượng, độ đúng, độ phù hợp của kết quả.
  - Có trách nhiệm (Diligence): dùng AI cẩn thận, minh bạch, tự chịu trách nhiệm.
# Context Engineering
- Context (bối cảnh) là thông tin AI cần biết để làm đúng việc.
- Gồm 3 phần: Knowledge (tài liệu, kiến thức), Instructions (chỉ dẫn cách làm), Prompt (câu hỏi lúc này).
- Ví dụ không có bối cảnh: nhờ "Dịch 本宫不会放过你 sang tiếng Việt." AI dịch trơn, sai cách xưng hô.
- Ví dụ có bối cảnh: người nói là phi tần trong hoàng cung, nói với cung nữ, giọng đe dọa. AI dịch: "Bản cung sẽ không tha cho ngươi!"
- Chốt: cùng một câu, thêm bối cảnh thì kết quả khác hẳn.
# Demo: dùng Gemini miễn phí
- Giữ toàn bộ các slide hiện có.
- Việc làm thật: soạn thư nhắc lịch cho 3 học viên theo 1 mẫu.
- Bước 1: bỏ 3 file (quy định lớp, mẫu thư, danh sách học viên) vào thư mục Google Drive.
- Bước 2: nối Drive vào Gemini bằng sổ ghi chú. Sổ ghi chú là kho kiến thức của Gemini.
- Bước 3: viết Instructions (chỉ dẫn) cho sổ ghi chú.
- Bước 4: nhờ Gemini soạn thư nháp cho An, Bình, Chi.
- Bước 5: đọc kỹ thư nháp trong Gmail, đúng rồi mới bấm Gửi. AI soạn nhanh, người gửi chịu trách nhiệm.
- Cũng giới thiệu: tài liệu, Gem, Canvas, Deep Research (theo slide hiện có).
# Tư duy giải quyết vấn đề bằng AI
- 6 bước: Input → Understand → Plan → Execute → Review → Improve.
- Input (đầu vào): nói rõ việc cần làm và thông tin đang có.
- Understand (hiểu): làm rõ mình muốn gì. Chưa rõ thì nhờ AI hỏi ngược.
- Plan (lập kế hoạch): chia việc thành các bước nhỏ.
- Execute (thực hiện): viết prompt, nhờ AI làm từng bước.
- Review (kiểm tra): kết quả có đúng ý mình không, có chỗ nào sai không.
- Improve (cải thiện): sửa lại và thử tiếp cho đến khi dùng được.
# Tổng kết
- Tư duy phản biện: tin vì có bằng chứng, luôn kiểm tra kết quả AI.
- AI là gì: máy đoán chữ giỏi, nhưng có thể sai.
- 5 nguyên tắc: cho đủ thông tin, coi bản đầu là bản nháp, giữ quyết định quan trọng, thử trước khi tin.
- 4 năng lực: giao việc đúng, mô tả rõ, đánh giá, có trách nhiệm.
- Prompt C-T-R và Context: cho AI đủ bối cảnh thì kết quả tốt hơn.
- 6 bước: Input → Understand → Plan → Execute → Review → Improve.
