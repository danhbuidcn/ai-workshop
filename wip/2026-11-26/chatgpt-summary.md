# Tóm tắt góp ý ChatGPT (từ [chatgpt-share.md](chatgpt-share.md))

## Hướng chung
- Chương trình 3 buổi. Buổi 1 = hiểu AI + Prompt + Context (mức cơ bản). Không dạy Agent, Harness, Tool Calling, RAG ở buổi 1.
- Phải phân biệt rõ AI, LLM, model, GPT, ChatGPT. ChatGPT không phải "AI" chung, cũng không phải Agent.

## Góp ý từng phần của buổi 1
| Phần | Góp ý của ChatGPT | Loại |
|---|---|---|
| 1 Tư duy phản biện (5 slide) | Rút còn 1 slide. Bỏ 3 cấp độ, ví dụ tảo hôn, cấp 3 "cao nhất" quá tuyệt đối | Đổi lớn |
| 2 AI là gì | Thiết kế lại: slide A "AI là gì" (ví dụ Gmail spam, YouTube, ChatGPT viết thư); slide B "ChatGPT thực chất là gì" (Bạn → ChatGPT app → GPT model). Sửa 3 câu dễ hiểu sai: "tự học", "đọc hàng tỉ trang", "GPT/Gemini/Claude là bộ não". Chưa nói Agent | Sửa câu: làm. Thêm slide: cần duyệt |
| 3 Bản đồ AI | Giữ 4 tên. Bỏ Codex, Claude Code. Không khẳng định Gemini đọc được Gmail/Drive/YouTube trong mọi trường hợp. Không xếp hạng | Sửa nhỏ: làm |
| 4 5 nguyên tắc (6 slide) | Rút còn 2 slide, giữ 4 ý. Projects/Skills chuyển sang buổi 2-3 | Đổi lớn |
| 5 Cách giao việc | Giữ, làm trọng tâm: C-T-R, ví dụ trước/sau, iteration. Context lúc đầu chỉ là "bối cảnh của 1 yêu cầu", sau đó mới nói Context Engineering | Giữ |
| 6 Gemini + Drive | Giữ làm demo chính. Nhấn 3 phần: Knowledge, Instructions, Prompt | Giữ / thêm 1 ý |
| 7-8 Tổng kết, bài tập | Bài tập cụ thể hơn: chọn 1 việc thật, viết prompt C-T-R, đưa context, sửa kết quả ≥1 lần, kiểm tra | Sửa vừa |

## Ví dụ Context (do owner đề xuất, ChatGPT đồng ý)
- Dịch 本宫不会放过你。Lần 1 không context; lần 2 có context (người nói: Thái tử, người nghe: cung nữ, cảnh hoàng cung, đang giận) → "Bản cung sẽ không tha cho ngươi!". Bảng so sánh Có/Không context. Hỏi cả lớp: Thái tử nói với Hoàng đế có dùng "bản cung" không?
- Dùng làm cầu nối Prompt → Context. Cần owner duyệt trước khi thêm slide.

## Buổi 2 (gợi ý, chờ owner chọn)
- Chủ đề: Từ Chatbot đến AI Workflow & Agent.
- Nội dung: ôn Prompt/Context/Instructions; AI Workflow (Input → Understand → Plan → Execute → Review → Improve); Chatbot vs Agent; Tool Calling; Harness (Context, Tools, Rules, Loop quanh model); Human in the Loop.
- Demo: trợ lý giáo viên (đọc danh sách học viên + quy định lớp → phân loại → viết email nháp → giáo viên duyệt và gửi). Nối tiếp demo Drive + Gemini của buổi 1.
## Buổi 3 (gợi ý)
- Knowledge Base/RAG, automation, xây AI Assistant cho 1 việc cụ thể, đánh giá + bảo mật + giới hạn quyền.
- ChatGPT cũng nói nên có phần Safety & Privacy (4 nguyên tắc) và Evaluation (checklist Accuracy/Context/Completeness/Tone/Source). Chưa rõ buổi nào.

## Nguyên tắc slide ChatGPT đề xuất thêm (chờ owner duyệt, chưa là quy tắc)
- Đối tượng người không chuyên công nghệ, tiếng Việt đơn giản.
- Ít thuật ngữ tiếng Anh nếu không cần.
- Có thể gộp, xoá, hoặc chuyển slide sang buổi sau; không giữ mọi kiến thức cũ.
- Không thêm khái niệm chỉ để nghe "chuyên sâu".
- Mô hình giảng dạy phải ghi chú "đây là cách minh hoạ, không tuyệt đối".
