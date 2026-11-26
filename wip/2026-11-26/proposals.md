# Tư duy phản biện
- Phản biện là gì?
- 3 cấp độ tư duy (lấy nội dung từ slide hiện tại)
- Tại sao phải phát triển tư duy phản biện?
- Mục tiêu: vượt qua "cái tôi phi lý"
- Tại sao tư duy phản biện lại quan trọng khi làm việc với AI
# AI là gì
- AI là gì? Máy làm việc cần đầu óc người. Ví dụ: lọc thư rác, gợi ý video, dịch chữ.
- AI gồm những gì? Từ lớn đến nhỏ: AI → máy tự học từ dữ liệu → mô hình ngôn ngữ lớn (máy đọc rất nhiều chữ, đoán chữ tiếp theo) → ứng dụng để bạn trò chuyện.
- ChatGPT, Gemini là gì? Là ứng dụng để bạn gõ câu hỏi. Bên trong là mô hình. Như điện thoại: ứng dụng là vỏ, mô hình là bộ xử lý.
- Công cụ phổ biến: ChatGPT (OpenAI), Gemini (Google), Claude (Anthropic), Perplexity (tìm tin, ghi nguồn). Cách dùng giống nhau, chọn 1–2 cái cho quen tay.
- Vì sao AI có thể sai? AI đoán chữ nghe hợp lý nhất, không phải chữ đúng nhất. Ví dụ: nhờ 3 bài báo, AI đưa đủ tên bài, tác giả, năm, nhưng tìm không ra bài nào.
- Chốt: AI bắt chước rất giỏi, nhưng không biết mình đúng hay sai
# 5 nguyên tắc khi làm việc với AI
- 5 nguyên tắc = 5 ngón tay
- 1. AI giỏi viết và suy luận. Bối cảnh công việc chỉ bạn biết, nên bạn phải nói cho AI.
- 2. Câu trả lời đầu tiên chỉ là bản nháp, chưa phải bản cuối.
- 3. Chỗ chứa tài liệu và chỗ chỉ cách làm việc là hai thứ khác nhau.
- 4. Việc lặp lại thì giao AI. Việc cần phán đoán thì bạn giữ.
- 5. Thử trước khi tin. Tin rồi vẫn kiểm tra tiếp.
- Ví dụ: cùng 1 việc, 2 cách hỏi
# Prompt Engineering
- Prompt là gì? Là câu bạn viết để giao việc cho AI.
- Công thức C-T-R: Context (bối cảnh), Task (việc cần làm), Rules (quy tắc)
- Ví dụ xấu: "Viết thông báo cho phụ huynh về buổi họp lớp."
- Ví dụ tốt: có đủ bối cảnh, việc rõ, quy tắc rõ
- Sửa từng bước: nhận xét cụ thể để AI sửa tiếp
- 4 năng lực cốt lõi khi làm việc với AI:
  - Giao việc đúng: việc nào giao AI, việc nào người giữ
  - Mô tả rõ: nói với AI cho hiệu quả, chính là công thức C-T-R
  - Đánh giá: xét chất lượng, độ đúng, độ phù hợp của kết quả
  - Có trách nhiệm: dùng AI cẩn thận, minh bạch, tự chịu trách nhiệm
# Context Engineering
- Context (bối cảnh) là gì? Là thông tin AI cần biết để làm đúng việc.
- Context gồm 3 phần: tài liệu, chỉ dẫn cách làm, câu hỏi lúc này
- Ví dụ không có bối cảnh: dịch 本宫不会放过你 sang tiếng Việt. AI dịch trơn, sai cách xưng hô.
- Ví dụ có bối cảnh: người nói là phi tần, nói với cung nữ, đang giận, cảnh hoàng cung. AI dịch: "Bản cung sẽ không tha cho ngươi!"
- Câu hỏi cho cả lớp: phi tần nói với Hoàng đế có dùng "bản cung" không?
- Chốt: cùng một câu, thêm bối cảnh thì kết quả khác hẳn
# Demo: dùng Gemini miễn phí
- Việc làm thật: gửi thư nhắc lịch cho 3 học viên theo 1 mẫu
- Tổng quan 5 bước: Drive → sổ ghi chú → chỉ dẫn → soạn thư → đọc kỹ rồi gửi
- Bước 1: kho tài liệu trên Drive. Tạo 1 thư mục, bỏ 3 file vào.
- 3 file mẫu: quy định lớp, mẫu thư nhắc lịch, danh sách học viên
- Bước 2: nối Drive vào Gemini. Sổ ghi chú mới → Thêm nguồn → Thêm từ Drive → chọn 3 file → Chèn. Sổ ghi chú là kho kiến thức của Gemini.
- Bước 3: viết chỉ dẫn cho sổ ghi chú (Cài đặt sổ ghi chú → ô Chỉ dẫn → Lưu)
- Bước 4: nhờ Gemini soạn thư nháp cho An, Bình, Chi (mỗi người 1 thư, cùng 1 mẫu)
- Bước 5: đọc kỹ thư nháp trong Gmail, đúng rồi mới bấm Gửi
- Chốt: AI soạn nhanh, người gửi chịu trách nhiệm
- Áp dụng 4 năng lực vừa học: giao việc, mô tả, đánh giá, chịu trách nhiệm
# Tư duy giải quyết vấn đề bằng AI
- Sơ đồ 6 bước: Input (Nhận yêu cầu) → Understand (Hiểu vấn đề) → Plan (Lập kế hoạch) → Execute (Thực hiện bằng AI và công cụ) → Review (Kiểm tra kết quả) → Improve (Điều chỉnh)
- Input (Nhận yêu cầu): nói rõ việc cần làm và thông tin đang có. Như đưa đề bài cho người giúp việc.
- Understand (Hiểu vấn đề): làm rõ mình muốn gì. Chưa rõ thì nhờ AI hỏi ngược. Như hỏi lại "ý chị là sao?".
- Plan (Lập kế hoạch): chia việc thành các bước nhỏ. Như viết danh sách đi chợ.
- Execute (Thực hiện bằng AI và công cụ): nhờ AI làm từng bước. Như nấu từng món theo danh sách.
- Review (Kiểm tra kết quả): xem kết quả có đúng ý không. Như nếm món trước khi dọn.
- Improve (Điều chỉnh): sửa và thử lại đến khi dùng được. Như nêm lại cho vừa miệng.
# Tổng kết
- Tư duy phản biện: tin vì có bằng chứng, luôn kiểm tra kết quả của AI
- AI là gì: máy đoán chữ giỏi, nhưng có thể sai
- 5 nguyên tắc:
  - Nói bối cảnh cho AI: bối cảnh công việc chỉ bạn biết
  - Câu trả lời đầu là bản nháp
  - Tài liệu và cách làm việc là hai thứ khác nhau
  - Việc lặp lại giao AI, việc cần phán đoán bạn giữ
  - Thử trước khi tin, tin rồi vẫn kiểm tra
- Prompt: công thức C-T-R và 4 năng lực
- Context: cho AI đủ bối cảnh thì kết quả tốt hơn
- Giải quyết vấn đề: 6 bước từ nhận yêu cầu đến điều chỉnh
