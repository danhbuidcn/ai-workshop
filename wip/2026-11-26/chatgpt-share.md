# Chat ChatGPT (share link) - bản lưu

Nguồn: https://chatgpt.com/share/6b07e8f9-03dc-83ec-abb9-c73c3b016c89 (đọc 2026-11-26, trang share đọc được không cần đăng nhập). Văn bản thô, đã bỏ dòng trống thừa.

Đây là bản sao của một cuộc trò chuyện ChatGPT được chia sẻ. Bản sao này sẽ không được thêm vào bộ nhớ.
Báo cáo hội thoại
Hôm nay 11:04
tối nay tôi sharing cho một số bạn ngành ngôn ngữ về kỹ năng dùng AI. tôi dự định đi theo slide bên dưới
ngoài ra tôi sẽ trình bày thêm về ý tưởng, cách tôi làm việc và các loại VD: prompt engineer, context, harness, loop. tôi muốn bổ sung kiến thức. theo bạn, tôi nên tìm hiểu thêm / trình bày thêm những nội dung gì
[https://danhbuidcn.github.io/ai-workshop/lesson_1/index.html#1](https://danhbuidcn.github.io/ai-workshop/lesson_1/index.html#1)
Đã xử lý trong 22s
Tôi đã xem toàn bộ slide của bạn. Theo tôi, nội dung hiện tại có nền tảng khá tốt và phù hợp với người không chuyên công nghệ.
Điểm tôi muốn bạn bổ sung là một bước chuyển tư duy:
Từ “biết cách hỏi AI” → “biết cách tổ chức AI làm việc cùng mình”.
Đây cũng là điểm thú vị nhất bạn có thể chia sẻ từ kinh nghiệm của một software engineer.
1. Đánh giá nội dung hiện tại
Slide đã bao phủ khá tốt 5 vấn đề:
Nội dung
Đánh giá
AI là gì, vì sao AI sai
Đủ
Critical thinking
Rất cần thiết
Prompt C-T-R
Đủ cho người mới
Context, Project, Skill
Có nền tảng
Thực hành Gemini + Drive
Rất tốt
Tôi không khuyên bạn thêm nhiều lý thuyết AI nữa.
Thay vào đó, nên bổ sung 5 chủ đề dưới đây.
2. Những chủ đề nên bổ sung
① Prompt Engineering vs Context Engineering
Đây là chủ đề nên ưu tiên đầu tiên.
Hai khái niệm này khác nhau:
Prompt Engineering
Context Engineering
Cách giao việc
Cách cung cấp thông tin
Tôi muốn AI làm gì?
AI cần biết những gì?
Context, Task, Rules
Tài liệu, lịch sử, dữ liệu, quy tắc
Ví dụ: Bạn muốn AI dịch một tài liệu tiếng Anh sang tiếng Việt.
Prompt Engineering: Yêu cầu dịch tự nhiên, đúng ngữ cảnh.
Context Engineering: Cung cấp thuật ngữ chuyên ngành, đối tượng đọc, tài liệu tham khảo, phong cách dịch trước đây.
Thông điệp: Không phải cứ viết prompt dài là AI sẽ thông minh hơn. Quan trọng là cung cấp đúng thông tin AI cần.
② AI Workflow – Quy trình làm việc với AI
Đây là phần tôi nghĩ bạn nên demo trực tiếp.
Thay vì:
Cách dùng AI thông thường
Người dùng hỏi
AI trả lời
Người dùng sử dụng kết quả
Hãy chuyển sang:
Cách làm việc có quy trình
01
Understand
Hiểu vấn đề cần giải quyết
02
Plan
Lập kế hoạch thực hiện
03
Execute
AI thực hiện từng bước
04
Review
Con người kiểm tra
05
Improve
Điều chỉnh và làm lại
Bạn có thể gọi đây là AI Workflow hoặc Agent Loop.
Ví dụ cho sinh viên ngành ngôn ngữ:
AI phân tích yêu cầu dịch.
AI lập danh sách thuật ngữ.
AI dịch từng phần.
AI kiểm tra tính nhất quán.
Người dịch review và quyết định bản cuối.
③ AI Agent và Harness
Đây là kiến thức khá thú vị để giới thiệu, nhưng không cần đi quá sâu kỹ thuật.
AI Agent: AI không chỉ trả lời mà còn có thể thực hiện nhiều bước để đạt mục tiêu.
Harness: Hệ thống bao quanh AI để điều khiển cách AI làm việc.
Có thể giải thích bằng ví dụ:
Model = Bộ não.
Prompt/Context = Thông tin đầu vào.
Tools = Công cụ làm việc.
Harness = Quy trình, luật và môi trường làm việc.
Human = Người giám sát và chịu trách nhiệm.
Ví dụ: Thay vì nhờ AI viết email, bạn có thể xây dựng một workflow:
Đọc danh sách học viên → Cá nhân hóa email → Tạo bản nháp → Người dùng duyệt → Gửi
Đây là cách chuyển AI từ chatbot thành trợ lý công việc.
④ Human in the Loop – Con người vẫn là trung tâm
Tôi rất muốn bạn nhấn mạnh phần này.
AI có thể:
Viết bản dịch.
Tóm tắt tài liệu.
Đề xuất cách diễn đạt.
Phát hiện lỗi ngữ pháp.
Nhưng con người phải:
Kiểm tra ý nghĩa.
Đánh giá sắc thái văn hóa.
Xác nhận nguồn.
Chịu trách nhiệm với kết quả.
Đặc biệt với ngành ngôn ngữ, một bản dịch đúng ngữ pháp chưa chắc đã đúng ngữ cảnh.
⑤ AI không chỉ là Chatbot
Giới thiệu cho các bạn biết AI có nhiều cách sử dụng:
Cách sử dụng
Ví dụ
Chat
Hỏi đáp, brainstorm
Research
Tìm hiểu một chủ đề
Knowledge Base
Đọc và hỏi trên tài liệu
Automation
Tự động hóa công việc
Agent
Tự thực hiện nhiều bước
AI Coding
Tạo công cụ riêng bằng AI
Không cần demo tất cả. Chỉ cần cho họ thấy phạm vi ứng dụng rộng hơn việc mở ChatGPT và đặt câu hỏi.
3. Nội dung đặc biệt phù hợp với sinh viên ngành ngôn ngữ
Đây là phần tôi nghĩ sẽ giúp buổi sharing gần gũi hơn.
Thay vì chỉ lấy ví dụ lập trình, hãy dùng những công việc các bạn có thể gặp sau khi ra trường.
Công việc
Có thể dùng AI như thế nào?
Biên dịch
Dịch, so sánh nhiều bản dịch
Phiên dịch
Đóng vai người nói để luyện tập
Giảng dạy
Soạn giáo án, tạo bài kiểm tra
Content
Viết, chỉnh sửa, bản địa hóa nội dung
Nghiên cứu
Tìm tài liệu, tổng hợp, đối chiếu nguồn
Văn phòng
Email, báo cáo, biên bản họp
Tuyển dụng
Viết CV, luyện phỏng vấn ngoại ngữ
Một demo rất hay:
Đưa cùng một đoạn tiếng Anh cho AI dịch theo 3 cách:
Dịch sát nghĩa.
Dịch tự nhiên như người bản xứ.
Dịch cho khách hàng doanh nghiệp.
Sau đó hỏi cả lớp:
Bản nào đúng nhất?
Bản nào phù hợp nhất?
Có trường hợp nào bản dịch đúng ngữ pháp nhưng sai văn hóa không?
Qua đó, các bạn sẽ hiểu AI không thay thế kiến thức chuyên môn. Người có kiến thức chuyên môn sẽ biết đánh giá AI tốt hơn.
4. Hai nội dung không nên bỏ qua
A. AI Safety & Privacy
Đưa ra 4 nguyên tắc:
Không đưa mật khẩu, thông tin cá nhân nhạy cảm vào AI.
Không đưa tài liệu nội bộ chưa được phép chia sẻ.
Không tin nguồn tham khảo AI tự đưa ra khi chưa kiểm tra.
Không sử dụng nội dung AI tạo ra mà không kiểm tra bản quyền và tính chính xác.
B. Evaluation – Đánh giá chất lượng đầu ra
Hướng dẫn các bạn xây dựng checklist:
Tiêu chí
Câu hỏi
Accuracy
Có đúng không?
Context
Có đúng ngữ cảnh không?
Completeness
Có thiếu thông tin không?
Tone
Có đúng giọng điệu không?
Source
Có nguồn kiểm chứng không?
Đây là kỹ năng quan trọng hơn việc biết hàng trăm prompt mẫu.
UNESCO cũng xây dựng khung năng lực AI cho sinh viên dựa trên 4 chiều: tư duy lấy con người làm trung tâm, đạo đức AI, kỹ thuật và ứng dụng AI, thiết kế hệ thống AI. Điều này khá tương đồng với hướng bạn đang xây dựng: hiểu → áp dụng → sáng tạo. 
UNESCO
+1
5. Tôi sẽ tổ chức phần sharing của bạn như thế nào?
Vì slide hiện tại đã có 8 phần, tôi không khuyên thêm một loạt slide mới. Hãy giữ slide chính và thêm phần chia sẻ kinh nghiệm thực tế ở cuối.
Phần bổ sung đề xuất – 15 đến 20 phút
5 phút – Từ Prompt đến Context
Cho xem cùng một prompt, nhưng hai kết quả khác nhau khi có và không có context.
5 phút – Từ Chatbot đến AI Workflow
Demo một quy trình dịch thuật có AI thực hiện nhiều bước và người kiểm duyệt.
5 phút – Agent, Tools, Harness, Loop
Giải thích bằng sơ đồ đơn giản.
5 phút – Human in the Loop
Cho cả lớp đánh giá một kết quả AI và tìm lỗi.
6. Những kiến thức bạn nên tìm hiểu thêm trước buổi sharing
Tôi xếp theo mức độ ưu tiên:
Chủ đề
Cần hiểu đến mức nào?
Prompt Engineering
Thành thạo
Context Engineering
Hiểu sâu, có ví dụ
AI Workflow / Agent Loop
Vẽ được quy trình
AI Agent / Tool Calling
Hiểu cách AI sử dụng công cụ
Harness Engineering
Hiểu kiến trúc tổng quan
RAG / Knowledge Base
Biết cách AI sử dụng tài liệu riêng
Human in the Loop
Biết cách kiểm soát AI
AI Evaluation
Biết cách kiểm tra đầu ra
Tài liệu tham khảo:
OpenAI – Prompt Engineering .
UNESCO – AI Competency Framework .
Anthropic – Building Effective Agents .
7. Một thông điệp tôi muốn bạn truyền tải
Tôi nghĩ bạn nên kết thúc bằng một sơ đồ như sau:
AI Literacy
Năng lực làm việc trong thời đại AI
Prompt
Biết giao việc
Context
Biết cung cấp thông tin
Workflow
Biết tổ chức công việc
Evaluation
Biết kiểm tra kết quả
Human Judgment
Con người quyết định và chịu trách nhiệm
Quan điểm cá nhân của tôi: Đừng cố biến sinh viên ngành ngôn ngữ thành người biết kỹ thuật AI.
Hãy giúp họ trở thành người:
Biết đặt vấn đề.
Biết sử dụng AI để tăng năng suất.
Biết tổ chức AI giải quyết công việc.
Biết đánh giá kết quả bằng chuyên môn của mình.
Đó mới là lợi thế cạnh tranh lâu dài.
8. Ba câu hỏi để bạn đào sâu tiếp
AI Agent hoạt động thế nào? Model → Context → Tools → Loop → Result.
Context Engineering và Harness Engineering khác nhau thế nào? Có thể vẽ sơ đồ kiến trúc từ đơn giản đến nâng cao.
Làm thế nào để thiết kế một AI Workflow thực tế cho ngành ngôn ngữ? Ví dụ: trợ lý dịch thuật, trợ lý giáo viên hoặc trợ lý nghiên cứu.
Tôi đặc biệt khuyên bạn đào sâu câu số 2. Đây là phần giúp bạn chia sẻ được kinh nghiệm thực tế của một software engineer mà sinh viên không cần biết lập trình vẫn hiểu được.
đánh giá về slide, tôi thấy rằng về việc giải thích AI là gì có vẻ vẫn khó hiểu.&#x20;
\=> tôi muốn bạn review lại slide, tôi dự định có 3 buổi sharing, slide đó là buổi 1
Prompt Engineering => Context Engineering => v.v.v trình bày qua không trình bày sâu. ở mức các bạn ấy thì chỉ cần làm đến context là đủ rồi.&#x20;
bạn sẽ đóng vai người review để giao tiếp với claude. góp ý cho slide. có thể xóa bớt text, slide hoặc đẩy nội dung sang buổi 2, nếu nhiều concept quá
② AI Workflow => tôi nghĩ cách trình bày này ok thay vì trình bày nội dung như slide.&#x20;
Harness: Hệ thống bao quanh AI để điều khiển cách AI làm việc. => cần phải cho hcoj viên biến AI là gì, chatgpt sẽ là AI, LLM hay agent hay là thứ gì ?
bạn có thể review và chỉ ra những điểm cần sửa ở buổi 1, gợi ý nội dung cho buổi 2.
Đã xử lý trong 25s
Tôi đồng ý với hướng điều chỉnh của bạn. Sau khi xác định đây là chương trình gồm 3 buổi sharing, tôi nghĩ cần thay đổi cách thiết kế: không nên cố nhồi tất cả kiến thức AI vào buổi 1.
Tôi sẽ review với vai trò người phản biện nội dung, không phải người viết lại slide cho đẹp.
Mục tiêu của tôi là:
Học viên hiểu đúng AI trước khi học cách sử dụng AI.
Buổi 1 chỉ cần đưa học viên từ Prompt Engineering đến Context Engineering.
Các khái niệm Agent, Harness, Tool Calling, Workflow nâng cao được giới thiệu đúng thời điểm.
Mỗi buổi có một kết quả học tập rõ ràng.
1. Trước tiên, cần giải quyết một vấn đề nền tảng: ChatGPT thực chất là gì?
Tôi nghĩ đây là phần slide cần sửa quan trọng nhất.
Nếu học viên chưa phân biệt được AI, LLM, ChatGPT và Agent thì khi bạn nói Harness, Context Engineering hay AI Workflow, họ sẽ không biết những khái niệm này đang nằm ở đâu.
Một mô hình giải thích đơn giản nên là:
AI – Trí tuệ nhân tạo
Lĩnh vực tạo ra hệ thống có khả năng thực hiện các nhiệm vụ cần trí tuệ
LLM – Large Language Model
Một loại mô hình AI chuyên xử lý và tạo ngôn ngữ
ChatGPT
Sản phẩm AI của OpenAI, sử dụng các mô hình như GPT để phục vụ người dùng
Lưu ý: Đây là sơ đồ quan hệ đơn giản để giảng dạy, không phải cấu trúc phân cấp tuyệt đối.
Cần nói rõ thêm:
Khái niệm
Hiểu đơn giản
AI
Lĩnh vực trí tuệ nhân tạo
LLM
Một loại mô hình AI xử lý ngôn ngữ
GPT
Họ mô hình AI của OpenAI
ChatGPT
Sản phẩm để con người tương tác với AI
AI Agent
Hệ thống dùng AI để thực hiện mục tiêu qua nhiều bước
Harness
Hệ thống điều khiển, cung cấp công cụ và giới hạn cách AI hoạt động
Một điểm rất quan trọng: ChatGPT không đồng nghĩa với Agent.
Khi bạn hỏi ChatGPT một câu và nó trả lời: đây là tương tác chatbot thông thường.
Khi một hệ thống dùng LLM, tự lập kế hoạch, gọi công cụ, quan sát kết quả rồi tiếp tục hành động: đó là cách hoạt động mang tính Agent.
Và Harness không phải một loại AI. Nó là phần hệ thống bao quanh model/agent để vận hành chúng.
2. Review trực tiếp slide buổi 1
Tôi đã đọc nội dung các slide, từ phần mở đầu đến bài tập cuối. Có một số điểm cần chỉnh khá rõ.
Giữ lại Cần chỉnh Nên chuyển hoặc bỏ
Phần 1 – Tư duy phản biện
Hiện tại: 4 slide, giải thích phản biện, 3 cấp độ tư duy, mục tiêu phát triển tư duy phản biện.
Cần rút gọn mạnh
Vấn đề:
Đang dành quá nhiều thời gian giải thích khái niệm.
Phân biệt phản biện và tư duy phản biện chưa thực sự cần thiết cho mục tiêu buổi học.
Cách khẳng định cấp 3 là cấp tư duy cao nhất hơi tuyệt đối.
Ví dụ tảo hôn không cần thiết để giải thích kỹ năng sử dụng AI.
Tôi đề xuất chỉ giữ 1 slide:
Tư duy phản biện khi dùng AI
Không tin vì AI nói rất tự tin.
Không chấp nhận kết quả chỉ vì nó đúng với suy nghĩ của mình.
Luôn hỏi: Có bằng chứng không? Có thiếu góc nhìn nào không?
Người dùng chịu trách nhiệm với kết quả cuối cùng.
Thông điệp: AI giúp bạn suy nghĩ nhanh hơn, không suy nghĩ thay bạn.
Phần 2 – AI là gì?
Cần thiết kế lại
Slide hiện tại có 4 khái niệm AI, LLM, Model, Agent. Nội dung có ý đúng nhưng dễ tạo hiểu nhầm.
Có 3 vấn đề:
1. "AI là chương trình máy tính biết tự học"
Cách giải thích này quá đơn giản và chưa chính xác cho mọi loại AI. Không phải AI nào cũng tự học trong lúc sử dụng.
Nên sửa thành:
AI (Artificial Intelligence) là công nghệ giúp máy tính thực hiện những nhiệm vụ thường cần đến trí tuệ con người, như nhận diện hình ảnh, hiểu ngôn ngữ, dự đoán và tạo nội dung.
2. "AI đã đọc hàng tỷ trang chữ"
Câu này dễ khiến học viên nghĩ AI giống con người đọc sách và ghi nhớ toàn bộ nội dung.
Nên sửa:
LLM được huấn luyện trên lượng lớn dữ liệu để học các mẫu và mối quan hệ trong ngôn ngữ. Khi trả lời, nó tạo ra nội dung dựa trên những gì đã học và ngữ cảnh được cung cấp.
3. "GPT, Gemini, Claude là bộ não của AI"
Cần phân biệt tên sản phẩm và tên model.
Ví dụ:
Tên
Là gì?
OpenAI
Công ty
GPT
Họ mô hình AI
ChatGPT
Sản phẩm ứng dụng AI
Google
Công ty
Gemini
Họ mô hình và sản phẩm AI
Anthropic
Công ty
Claude
Họ mô hình và sản phẩm AI
Tôi đề xuất thay phần này bằng 2 slide
Slide A: AI là gì?
Dùng ví dụ đời thường:
Gmail lọc email spam → AI nhận diện và phân loại.
YouTube đề xuất video → AI dự đoán sở thích.
ChatGPT viết email → AI tạo nội dung.
Sau đó kết luận:
AI không phải một ứng dụng duy nhất. Nó là một lĩnh vực công nghệ có nhiều cách ứng dụng khác nhau.
Slide B: ChatGPT thực chất là gì?
Bạn – Người sử dụng
ChatGPT – Ứng dụng
Giao diện chat, quản lý hội thoại, cung cấp tính năng và công cụ
GPT Model (LLM)
Xử lý đầu vào và tạo câu trả lời
Có thể kết hợp thêm tools, tìm kiếm, xử lý file và các thành phần khác
Cách giải thích cho học viên:
ChatGPT là ứng dụng mà chúng ta sử dụng.
GPT là mô hình AI xử lý yêu cầu.
LLM là loại mô hình mà GPT thuộc về.
AI là lĩnh vực công nghệ rộng hơn LLM.
Chưa cần giới thiệu Agent và Harness ở đây. Chỉ cần nhắc rằng AI có thể tiến xa hơn việc trả lời câu hỏi, và chúng ta sẽ tìm hiểu ở buổi sau.
Phần 3 – Bản đồ AI
Giữ nhưng rút gọn
Hiện tại có 4 sản phẩm ChatGPT, Gemini, Claude, Perplexity.
Tôi đề xuất:
Giữ 4 cái tên.
Bỏ thông tin Codex và Claude Code vì chưa liên quan đến mục tiêu buổi 1.
Không nên khẳng định Gemini đọc được Gmail, Drive, YouTube trong mọi trường hợp vì còn phụ thuộc tài khoản và quyền kết nối.
Không nên cố xếp hạng sản phẩm nào tốt nhất.
Chỉ cần học viên biết: Có nhiều ứng dụng AI, mỗi ứng dụng có thế mạnh riêng. Kỹ năng sử dụng quan trọng hơn việc trung thành với một công cụ.
Phần 4 – 5 nguyên tắc
Rút từ 6 slide xuống 2 slide
Đây là phần có nhiều kiến thức tốt nhưng đang hơi nặng.
Tôi đề xuất giữ 4 nguyên tắc:
AI có khả năng xử lý, nhưng bạn phải cung cấp context.
Kết quả đầu tiên chỉ là bản nháp.
Giao việc cho AI nhưng phải kiểm tra kết quả.
Việc cần phán đoán và trách nhiệm phải có con người quyết định.
Nguyên tắc Projects và Skills nên chuyển sang buổi 2 hoặc 3. Học viên chưa cần phân biệt hai khái niệm này ở buổi đầu.
Phần 5 – Cách giao việc
Giữ và làm trọng tâm
Đây là nội dung quan trọng nhất của buổi 1.
Giữ:
C-T-R.
Ví dụ trước và sau khi cải thiện prompt.
Iteration.
Tuy nhiên, cần thay đổi cách giải thích Context.
Ở phần Prompt Engineering, Context chỉ là thông tin bối cảnh được đưa vào một yêu cầu cụ thể.
Sau đó mới giới thiệu Context Engineering:
Không chỉ viết một prompt tốt, mà còn biết chuẩn bị và tổ chức toàn bộ thông tin để AI có thể thực hiện công việc tốt hơn.
Đây là bước chuyển tư duy quan trọng nhất của buổi 1.
Phần 6 – Gemini và Google Drive
Giữ làm demo chính
Tôi đánh giá đây là phần thực hành có giá trị nhất.
Vì sao?
Học viên có thể nhìn thấy sự khác nhau giữa:
Chỉ đưa một câu prompt.
Cung cấp tài liệu tham khảo.
Cung cấp hướng dẫn cố định.
Yêu cầu AI thực hiện dựa trên dữ liệu có sẵn.
Đây chính là cách giới thiệu Context Engineering thông qua trải nghiệm, không phải lý thuyết.
Tuy nhiên, tôi muốn bạn nhấn mạnh 3 thành phần:
Một AI có đủ thông tin để làm việc
Knowledge
Tài liệu, dữ liệu tham khảo
Instructions
Quy tắc, hướng dẫn, cách làm việc
Prompt
Yêu cầu công việc hiện tại
Đây là ba thứ học viên có thể tự chuẩn bị để cải thiện kết quả AI.
Lưu ý: Đây là cách mô hình hóa để giảng dạy, không phải ba thành phần bắt buộc trong mọi hệ thống AI.
Phần 7 – Tổng kết và Phần 8 – Bài tập
Giữ
Nhưng bài tập cuối hiện tại hơi rộng: "Dùng AI để học và làm việc hiệu quả hơn".
Nên giao một nhiệm vụ cụ thể:
Hãy chọn một công việc bạn thường làm trong học tập hoặc công việc. Sử dụng AI để thực hiện công việc đó bằng cách:
Viết prompt theo C-T-R.
Cung cấp context cần thiết.
Điều chỉnh kết quả ít nhất một lần.
Kiểm tra kết quả trước khi sử dụng.
Như vậy, bạn có thể đánh giá được học viên đã hiểu bài hay chưa.
3. Đề xuất cấu trúc mới cho buổi 1
Tôi muốn thay đổi thứ tự hiện tại một chút để học viên đi từ hiểu đến làm.
BUỔI 1 – AI Literacy & Prompt Engineering
Nền tảng
Mục tiêu: Biết AI là gì, biết giao việc và biết cung cấp context.
Mở đầu: Tư duy khi sử dụng AI
1 slide – Không tin tuyệt đối, phải biết kiểm tra.
AI là gì?
2 slide – AI, LLM, Model, ChatGPT và các ứng dụng AI.
Các công cụ AI phổ biến
1 slide – ChatGPT, Gemini, Claude, Perplexity.
Prompt Engineering
3 slide – C-T-R, ví dụ tốt/xấu, Iteration.
Context Engineering
2 slide – Context là gì, cách tổ chức Knowledge + Instructions + Prompt.
Thực hành
4–5 slide – Gemini + Drive, soạn email cá nhân hóa.
Tổng kết và bài tập
2 slide – Thực hành độc lập.
Tôi sẽ bỏ phần giải thích 3 cấp độ tư duy, 4 năng lực và 5 nguyên tắc chi tiết. Những ý hay vẫn được giữ lại nhưng phân bổ vào các phần khác.
4. Buổi 2 nên trình bày gì?
Đây là phần bạn có thể chia sẻ kiến thức từ góc nhìn software engineer.
Tôi đề xuất chủ đề:
BUỔI 2
Từ Chatbot đến AI Workflow & Agent
Không chỉ biết hỏi AI, mà biết tổ chức AI giải quyết một công việc hoàn chỉnh.
Các nội dung chính
1. Ôn lại Prompt và Context
Prompt cung cấp yêu cầu.
Context cung cấp thông tin.
Instructions cung cấp quy tắc.
2. AI Workflow
Đây là phần quan trọng nhất.
AI Workflow
Input
Nhận yêu cầu
Understand
Hiểu vấn đề
Plan
Lập kế hoạch
Execute
Thực hiện bằng AI và công cụ
Review
Kiểm tra kết quả
Improve
Điều chỉnh
3. AI Agent là gì?
So sánh:
Chatbot
Agent
Nhận câu hỏi
Nhận mục tiêu
Trả lời
Lập kế hoạch
Chủ yếu phản hồi
Có thể gọi công cụ
Người dùng điều khiển từng bước
Có thể tự thực hiện nhiều bước
4. Tool Calling
Giải thích cho học viên:
AI không tự nhiên có thể gửi email, đọc file hay truy cập lịch.
Nó cần được cung cấp công cụ và quyền sử dụng công cụ đó.
Ví dụ:
User → AI → Tool (Gmail) → Kết quả → AI → User
5. Harness Engineering
Đây là lúc bạn mới giới thiệu Harness.
Ví dụ một hệ thống trợ lý giáo viên:
AI Assistant
Harness – Hệ thống vận hành
Context
Tools
Rules
Loop
LLM / Model
Xử lý và đưa ra quyết định tiếp theo
Sơ đồ khái niệm đơn giản, các thành phần thực tế có thể được tổ chức khác nhau.
Một điểm cần phân biệt: Harness không nhất thiết chỉ bao quanh Agent. Nó cũng có thể quản lý cách một ứng dụng LLM thông thường vận hành.
6. Human in the Loop
Con người kiểm tra và phê duyệt trước những hành động quan trọng.
Demo buổi 2
Tôi đề xuất một bài thực hành duy nhất:
Xây dựng AI Assistant cho giáo viên.
Đọc danh sách học viên.
Đọc quy định lớp học.
Phân loại học viên cần nhắc nhở.
Cá nhân hóa nội dung email.
Tạo bản nháp.
Giáo viên kiểm tra và gửi.
Bài này nối tiếp trực tiếp demo Drive + Gemini ở buổi 1, nhưng nâng cấp từ hỏi đáp sang quy trình nhiều bước.
5. Tổng thể chương trình 3 buổi
Buổi
Chủ đề
Học viên đạt được
1
AI Literacy & Prompt/Context Engineering
Biết sử dụng AI hiệu quả
2
AI Workflow & Agent
Biết tổ chức AI giải quyết công việc
3
AI Application & Automation
Biết xây dựng ứng dụng/workflow AI thực tế
Buổi 3 có thể đi vào:
Knowledge Base và RAG.
Automation và kết nối các ứng dụng.
Xây dựng AI Assistant cho một công việc cụ thể.
Đánh giá, bảo mật và giới hạn quyền của AI.
6. Nội dung gửi Claude để chỉnh sửa slide
Tôi nghĩ không nên yêu cầu Claude tự do thiết kế lại toàn bộ. Hãy đưa cho Claude vai trò reviewer, các quyết định nội dung và phạm vi rõ ràng.
Bạn có thể gửi prompt này:
Đang viết
Task: Review và tái cấu trúc AI Workshop – Lesson 1
Bạn đóng vai trò Instructional Designer và AI Education Reviewer.
Tôi đang xây dựng chương trình sharing gồm 3 buổi dành cho sinh viên ngành Ngôn ngữ, không có nền tảng lập trình.
Slide hiện tại: https://danhbuidcn.github.io/ai-workshop/lesson_1/index.html
1. Mục tiêu chương trình
Buổi 1 – AI Literacy & Prompt/Context Engineering
Hiểu AI là gì.
Phân biệt AI, LLM, Model, GPT, ChatGPT và AI Agent.
Biết Prompt Engineering.
Biết Context Engineering ở mức cơ bản.
Thực hành sử dụng AI với tài liệu và instructions.
Buổi 2 – AI Workflow & Agent
Hiểu AI Workflow.
Hiểu Agent, Tool Calling, Harness, Loop.
Biết cách tổ chức AI thực hiện một công việc nhiều bước.
Có demo thực tế.
Buổi 3 – AI Application & Automation
Knowledge Base, RAG.
Automation.
Xây dựng AI Assistant phục vụ một công việc cụ thể.
Đánh giá và kiểm soát AI.
2. Yêu cầu review buổi 1
Review toàn bộ slide hiện tại và thực hiện các thay đổi sau:
A. Đơn giản hóa phần giải thích AI
Giải thích AI bằng ví dụ đời thường.
Phân biệt rõ AI, LLM, Model, GPT, ChatGPT.
Không để học viên hiểu ChatGPT chính là AI hoặc AI Agent.
Giải thích bằng sơ đồ trực quan, ít chữ.
B. Giảm số lượng concept
Prompt Engineering là kiến thức chính.
Context Engineering là bước tiếp theo.
Chỉ giới thiệu Context Engineering ở mức cơ bản.
Không đi sâu Agent, Harness, Tool Calling, RAG ở buổi 1.
Không đưa quá nhiều thuật ngữ tiếng Anh nếu không cần thiết.
C. Tái cấu trúc các phần hiện tại
Rút gọn phần Critical Thinking.
Giữ phần AI Hallucination nhưng giải thích đơn giản.
Rút gọn phần giới thiệu các ứng dụng AI.
Rút gọn 5 nguyên tắc sử dụng AI.
Giữ C-T-R và Iteration.
Giữ demo Gemini + Google Drive vì đây là phần thực hành quan trọng.
Làm rõ sự khác nhau giữa Prompt và Context.
Giữ bài tập cuối nhưng phải đánh giá được khả năng viết prompt và cung cấp context.
D. Nguyên tắc thiết kế
Đối tượng: Người không chuyên công nghệ.
Dùng tiếng Việt đơn giản.
Ưu tiên hình ảnh, sơ đồ, ví dụ.
Mỗi slide chỉ truyền tải một thông điệp chính.
Xóa text thừa, không cố giữ mọi kiến thức từ slide cũ.
Có thể gộp, xóa hoặc chuyển slide sang buổi 2 và buổi 3.
Không thêm concept chỉ để làm nội dung có vẻ chuyên sâu.
3. Cách làm việc
Trước tiên, KHÔNG chỉnh sửa code hoặc slide ngay.
Hãy trả về một bảng review gồm:
Slide hiện tại	Vấn đề	Đề xuất	Lý do
Phân loại từng slide:
KEEP: Giữ.
MODIFY: Chỉnh sửa.
MERGE: Gộp.
REMOVE: Xóa.
MOVE: Chuyển sang buổi khác.
Sau đó đề xuất cấu trúc slide mới cho buổi 1, gồm:
Thứ tự slide.
Tiêu đề.
Nội dung chính.
Ví dụ hoặc hình ảnh cần có.
Thông điệp học viên cần nhớ.
Chỉ bắt đầu chỉnh sửa khi tôi đồng ý với cấu trúc mới.
7. Kết luận của tôi
Có 3 quyết định tôi khuyên bạn chốt:
Buổi 1: Đừng dạy học viên cách xây dựng AI. Hãy dạy họ cách làm việc với AI.
Buổi 2: Bắt đầu giới thiệu cách AI vận hành như một hệ thống: Workflow, Agent, Tools, Harness, Loop.
Buổi 3: Đưa kiến thức vào một sản phẩm hoặc ứng dụng thực tế.
Điều quan trọng nhất: Sau buổi 1, học viên phải tự tin mở ChatGPT/Gemini, biết giao việc, cung cấp tài liệu và đánh giá kết quả. Nếu đạt được điều đó thì buổi 1 đã thành công.
tôi nghĩ là về context, có thể lấy ví dụ tiếng trung dịch ra tiếng việt.
nếu đưa AI dịch thuần có một số từ nó sẽ dịch sang "cô" . nhưng nếu mình cung cấp ngữ cảnh, nó AI sẽ hiểu là nhân xưng cô tức là "thái tử" có thể dịch thành "bản cung, ta"
Tôi thấy đây là một ví dụ rất tốt để dạy Context Engineering, đặc biệt với sinh viên ngành Ngôn ngữ. Vì nó cho thấy một điều: cùng một từ, nhưng ngữ cảnh khác nhau có thể dẫn đến cách dịch hoàn toàn khác nhau.
Tôi đề xuất dùng ví dụ này làm demo chính khi chuyển từ Prompt Engineering sang Context Engineering.
1. Minh họa vấn đề
Ví dụ từ tiếng Trung: 本宫 (běn gōng).
Nếu chỉ yêu cầu:
Dịch 本宫 sang tiếng Việt.
AI có thể dịch theo nghĩa gần mặt chữ hoặc đưa ra bản dịch thiếu ngữ cảnh như "cung này", "ta" hoặc "bản cung".
Nhưng trong ngữ cảnh phim cổ trang, đây có thể là cách một nhân vật hoàng tộc tự xưng.
Cách dịch cần phụ thuộc vào:
Nhân vật là ai?
Giới tính, địa vị thế nào?
Đang nói với ai?
Quan hệ giữa hai nhân vật?
Phong cách bản dịch là gì?
Ví dụ, nếu nhân vật là Thái tử, có thể chọn "bản cung" hoặc "ta" tùy quy ước dịch và bối cảnh.
2. Demo trực quan trên slide
Tôi đề xuất chia thành 2 lần tương tác với AI:
Lần 1 – Không có Context
Prompt
Dịch câu sau sang tiếng Việt:
本宫不会放过你。
Kết quả: AI có thể dịch chưa phù hợp với vai vế nhân vật.
Lần 2 – Có Context
Prompt
Bạn là biên dịch viên chuyên dịch phim cổ trang Trung Quốc.
Context:
Người nói là Thái tử.
Người nghe là một cung nữ.
Bối cảnh hoàng cung.
Nhân vật có địa vị cao và đang tức giận.
Nhân vật tự xưng theo phong cách cổ trang.
Hãy dịch câu sau sang tiếng Việt:
本宫不会放过你。
Bản dịch tham khảo: "Bản cung sẽ không tha cho ngươi!"
Lưu ý: Đây là ví dụ minh họa; cách xưng hô cuối cùng còn phụ thuộc thiết lập nhân vật và phong cách dịch.
3. Từ ví dụ này, giải thích Context Engineering
Bạn có thể trình bày một bảng rất dễ hiểu:
Không có Context
Có Context
Chỉ biết câu cần dịch
Biết câu chuyện
Không biết người nói
Biết nhân vật
Không biết vai vế
Biết quan hệ
Không biết phong cách
Biết phong cách dịch
Thông điệp cần chốt:
Prompt nói cho AI biết bạn muốn làm gì. Context giúp AI hiểu bạn đang làm việc trong hoàn cảnh nào.
4. Một điểm tôi muốn bạn khai thác thêm
Có thể hỏi cả lớp:
Nếu cùng một nhân vật Thái tử, nhưng nói chuyện với Hoàng đế thì có nên dùng "bản cung" không?
Câu hỏi này giúp học viên nhận ra Context không chỉ là thông tin về nhân vật mà còn bao gồm:
Người nói.
Người nghe.
Quan hệ giữa hai người.
Hoàn cảnh giao tiếp.
Quy tắc ngôn ngữ.
Đây chính là kiến thức chuyên môn ngành Ngôn ngữ được sử dụng để điều khiển chất lượng AI.
Tôi khuyên bạn lấy ví dụ này làm cầu nối chính giữa Prompt Engineering và Context Engineering trong buổi 1. Nó gần gũi, dễ hiểu và giúp học viên thấy ngay giá trị của kiến thức chuyên ngành khi sử dụng AI.
Nếu bạn muốn, tôi có thể:
Gợi ý chi tiết phần slide giải thích AI cho buổi 1
Phát triển kế hoạch nội dung cho buổi 2 về AI Workflow và Agent
Soạn thảo prompt gửi Claude để review và chỉnh sửa slide buổi 1
