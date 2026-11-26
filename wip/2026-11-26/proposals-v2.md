# Đề xuất v2: buổi 1 dài 1 giờ, học viên non-tech
Thay [proposals.md](proposals.md) (v1 tính 120 phút). Chưa sửa `lesson_1/`. Tick `[x]` mục đồng ý. Không dùng Harness / RAG / Agent / Tool Calling.
Nguồn: [chatgpt-follow-up.md](chatgpt-follow-up.md), [chatgpt-summary.md](chatgpt-summary.md), `lesson_1/index.html`. Không hỏi lại ChatGPT lần này (đủ căn cứ để tự viết).

**Mục tiêu duy nhất:** học viên về nhà biết giao một việc đời thường cho AI, và biết kiểm tra kết quả trước khi dùng.

## 1. Lộ trình 60 phút
| # | Phần | Phút | Slide | Tư duy cần đọng lại |
|---|---|---|---|---|
| 1 | Mở đầu: học xong được gì | 3 | 2 | AI là người giúp việc, không phải thầy bói |
| 2 | AI là gì, vì sao có thể sai | 7 | 3 | AI đoán chữ tiếp theo, nên có lúc sai mà vẫn tự tin |
| 3 | Giao việc rõ + đưa bối cảnh | 10 | 5 | Việc rõ + đủ thông tin = kết quả tốt |
| 4 | Demo trực tiếp: hỏi lại để chỉnh | 8 | 2 | Câu trả lời đầu chỉ là bản nháp |
| 5 | Kiểm tra và chịu trách nhiệm | 5 | 2 | Bạn là người duyệt, bạn ký tên |
| 6 | Thực hành 1 việc đời thường | 15 | 1 | Tự làm đủ 4 bước trên một việc của mình |
| 7 | Tổng kết | 2 | 1 | 4 câu nhớ về nhà |
| 8 | Hỏi đáp | 10 | 0 | |
| | **Tổng** | **60** | **16** | |

- [ ] **L1. Đồng ý lộ trình 60 phút ở trên** (16 slide, thực hành 15 phút, hỏi đáp 10 phút).
- Nếu chạy chậm: cắt demo (phần 4) còn 5 phút, hỏi đáp còn 7 phút. Không cắt thực hành.

## 2. Từng slide hiện có của `lesson_1`: giữ / rút / gộp / bỏ
Hiện có khoảng 36 slide (đã tính slide chuyển phần).

| Slide hiện có | Quyết định | Lý do |
|---|---|---|
| Tiêu đề "Làm việc với AI" | Giữ | Mở đầu |
| Học xong được gì | Giữ, viết lại 3 dòng | Nói đúng mục tiêu mới |
| Bản đồ buổi học | Rút còn 1 thanh 5 chặng (bỏ chữ dài) | Học viên biết đang ở đâu |
| Tư duy phản biện (chuyển phần) | Bỏ | Chuyển phần không có ý |
| Phản biện là gì | Bỏ | Định nghĩa trừu tượng |
| 3 cấp độ tư duy | Bỏ | Thuật ngữ, không giúp dùng AI |
| Tại sao phải phản biện | Gộp vào slide "AI có thể sai" | Cùng ý: đừng tin mù quáng |
| Mục tiêu: vượt qua "cái tôi phi lý" | Bỏ | Ngoài chủ đề buổi 1 giờ |
| AI là gì (chuyển phần) | Bỏ | Không có ý |
| 🧠 AI là gì? | Giữ, rút còn 3 ví dụ (lọc spam, gợi ý video, dịch) | Ví dụ quen thuộc |
| Vì đoán, nên có thể sai | Giữ | Gốc của ý "phải kiểm tra" |
| 2 loại AI | Bỏ | Thuật ngữ, không giúp dùng tốt hơn |
| Bản đồ AI (chuyển phần) + 4 cái tên hay gặp | Gộp 1 slide "ChatGPT, Gemini, Claude: cùng loại chatbot" | Chỉ cần biết tên công cụ |
| 5 nguyên tắc (chuyển phần) + 5 ngón tay | Bỏ | Thay bằng 4 ý ở mục 3 |
| NT1 "Claude bring intelligence…" | Gộp vào slide Bối cảnh | Câu tiếng Anh, bỏ bản gốc |
| NT2 "First response is a starting point" | Gộp vào slide Hỏi lại để chỉnh | Cùng ý |
| NT3 "Projects store knowledge…" | Bỏ | Khái niệm công cụ, để buổi sau |
| NT4 "Delegate what's repeatable…" | Gộp vào slide Giao việc rõ | Cùng ý giao việc |
| NT5 "Test before you trust" | Gộp vào slide Kiểm tra | Cùng ý |
| Ví dụ: cùng 1 việc, 2 cách hỏi | Giữ | Hình ảnh trước/sau rất mạnh |
| Cách giao việc (chuyển phần) | Bỏ | Chuyển phần |
| Công thức C-T-R | Giữ | Công thức ngắn, dễ nhớ |
| 4 năng lực cốt lõi | Bỏ | Lặp lại 4 ý của mục 3 |
| Gemini miễn phí: làm thật (chuyển phần) | Bỏ | Chuyển phần |
| Bước 1–5 (Drive, 3 file mẫu, nối Gemini, Instructions, soạn thư, đọc kỹ) | Rút: bỏ 1–4, giữ ý Bước 5 "Đọc kỹ rồi mới bấm Gửi" | Nối Drive cần cài đặt, mất >15 phút, quá kỹ thuật |
| 07 Tổng kết | Giữ, viết lại 4 câu | Gọn |
| Bài tập cuối (chuyển phần) | Bỏ | Chuyển phần |
| Bài tập | Giữ, viết lại (mục 6) | Dùng việc đời thường |
| Cách tôi xử lý bài tập | Bỏ khỏi buổi, giữ làm tài liệu gửi sau | Không đủ thời gian |

- [ ] **S1. Đồng ý bảng giữ/rút/gộp/bỏ** (từ ~36 còn 16 slide).
- [ ] **S2. Bỏ hẳn phần "Tư duy phản biện" (4 slide), chỉ giữ ý "AI có thể sai" trong phần 2.**
- [ ] **S3. Bỏ phần Gemini + Drive (bước 1–4); thay bằng thực hành chat thẳng** (xem mục 6). Slide cũ để lại cho buổi 2.

## 3. Danh sách 16 slide mới
Mỗi slide: tiêu đề nói kết luận, 1 ý, ít chữ, chữ ≥ 12px, ưu tiên hình.

| # | Tiêu đề slide | Nội dung gốc ngắn | Nguồn |
|---|---|---|---|
| 1 | Làm việc với AI | Tên buổi | Giữ |
| 2 | Hôm nay bạn sẽ biết giao việc cho AI | 3 dòng: giao việc rõ; kiểm tra kết quả; tự làm thử 1 việc | Sửa |
| 3 | AI giúp được nhiều việc quen thuộc | 3 ví dụ: lọc spam, gợi ý video, dịch | Rút |
| 4 | AI đoán chữ tiếp theo, nên có thể sai | Hình: ô gõ chữ gợi ý. Chữ "Có thể sai mà vẫn nói rất tự tin" | Giữ |
| 5 | ChatGPT, Gemini, Claude: bạn chọn cái nào cũng được | Logo 3 công cụ, 1 dòng | Gộp |
| 6 | Cùng một việc, hỏi khác thì ra khác | Ví dụ trước/sau (xem mục 4) | Giữ |
| 7 | Giao việc rõ: Bối cảnh – Việc – Kết quả mong muốn | Công thức C-T-R + 1 ví dụ | Giữ |
| 8 | AI không biết chuyện của bạn, hãy kể | Ví dụ 本宫 (mục 4), bản không bối cảnh | Mới |
| 9 | Có bối cảnh, AI hiểu đúng ý | Ví dụ 本宫, bản có bối cảnh | Mới |
| 10 | Giao việc cho AI như giao việc cho nhân viên mới | Hình: tờ giấy dặn việc. 3 dòng: dặn gì, cho xem gì, muốn ra sao | Gộp NT1+NT4 |
| 11 | Câu trả lời đầu chỉ là bản nháp | Demo: viết tin nhắn xin nghỉ, hỏi lại 2 lần | Gộp NT2 |
| 12 | Hỏi lại bằng lời thường: "ngắn hơn", "lịch sự hơn" | 4 câu hỏi lại mẫu | Mới |
| 13 | Kiểm tra trước khi dùng: số, tên, ngày, địa chỉ | Danh sách 4 thứ AI hay bịa | Gộp NT5 |
| 14 | Bạn gửi đi, bạn chịu trách nhiệm | Hình nút "Gửi". 1 dòng: AI soạn, bạn duyệt | Giữ ý bước 5 |
| 15 | Bài tập: nhờ AI giải 1 việc của chính bạn | Mục 6 | Sửa |
| 16 | 4 câu mang về nhà | Mục 7 | Giữ |

- [ ] **N1. Đồng ý 16 slide mới ở trên** (ghi chú slide muốn đổi: …).
- [ ] **N2. Slide 4 làm một hình duy nhất (ô gợi ý chữ trên điện thoại), không thêm sơ đồ AI → LLM → GPT.**

## 4. Ví dụ đời thường cho từng ý tư duy
| Ý tư duy | Ví dụ (không cần nền kỹ thuật) | Dùng ở slide |
|---|---|---|
| Giao việc rõ | Xấu: "Viết cho tôi cái email." Tốt: "Viết email 5 dòng xin chủ nhà giảm 500k tiền thuê, giọng lịch sự, mình ở 2 năm chưa trễ hạn." | 6, 7 |
| Đưa bối cảnh | Nhờ lên thực đơn: "Bữa tối cho 4 người, 1 người ăn chay, ngân sách 200k, có nồi chiên không dầu." | 10 |
| Lặp để chỉnh | Tin nhắn xin nghỉ học: bản 1 dài → "ngắn hơn" → "bớt trang trọng, giống nhắn cô giáo quen" | 11, 12 |
| Kiểm tra | Nhờ AI gợi ý lịch đi Đà Lạt 3 ngày: tự kiểm giờ mở cửa, giá vé, khoảng cách trên bản đồ | 13 |
| Chịu trách nhiệm | AI soạn đơn xin việc, bạn đọc lại tên công ty, chức danh, rồi mới bấm Gửi | 14 |

### Ví dụ 本宫不会放过你 (làm đúng)
Lỗi v1: ChatGPT cho người nói là Thái tử. Thực tế "Bản cung" (本宫) là cách **phi tần / hoàng hậu** tự xưng, không phải Thái tử (Thái tử tự xưng "Cô" hoặc "Bản cung" chỉ trong một số phim, dễ gây tranh cãi). Chọn người nói là phi tần.

- **Slide 8 (không bối cảnh):** Prompt: "Dịch sang tiếng Việt: 本宫不会放过你". Kết quả: "Tôi sẽ không tha cho anh." (sai vai, mất sắc thái cung đình, không biết ai nói với ai).
- **Slide 9 (có bối cảnh):** Prompt: "Đây là câu thoại phim cung đấu. Người nói là một phi tần quyền thế, người nghe là cung nữ vừa phản bội. Giọng lạnh, đe dọa. Dịch sang tiếng Việt." Kết quả: "Bản cung sẽ không tha cho ngươi!"
- Ý chốt: cùng câu, khác bối cảnh → khác kết quả.
- Lưu ý: người nghe là **cung nữ** hoặc **phi tần khác** đều hợp lý ("ngươi" dùng được cả hai); chọn một.

- [ ] **V1. Dùng ví dụ 本宫 với người nói là phi tần** (đã sửa lỗi v1).
- [ ] **V2. Thay bằng ví dụ khác, không cần chữ Hán** (đề xuất: "Mình sẽ nhớ chuyện này." — đe dọa nhẹ nếu người nói là sếp, lời cảm ơn nếu là bạn thân: bối cảnh quyết định ý nghĩa). Chọn **V1 hoặc V2**, không cả hai.

## 5. Bốn ý tư duy của buổi (thay "5 nguyên tắc")
1. **Giao việc rõ**: nói bạn muốn gì, cho ai, dài bao nhiêu.
2. **Kể bối cảnh**: AI không biết chuyện của bạn.
3. **Hỏi lại để chỉnh**: bản đầu là bản nháp.
4. **Kiểm tra và chịu trách nhiệm**: bạn là người duyệt cuối.

- [ ] **T1. Đồng ý 4 ý thay cho 5 nguyên tắc.** (Bỏ "Projects/Skills" khỏi buổi 1; "giao việc lặp lại" để buổi 2.)

## 6. Bài tập thực hành (1 slide, 15 phút)
**Tiêu đề:** Nhờ AI giải một việc của chính bạn.

Chọn 1 việc trong 4 việc (hoặc tự chọn):
- Soạn tin nhắn xin nghỉ / xin gia hạn.
- Lên thực đơn 3 bữa cho gia đình với ngân sách cho trước.
- Lên lịch đi chơi 1 ngày với bạn bè.
- Viết lời cảm ơn / lời xin lỗi cho một người cụ thể.

Làm 4 bước:
1. Viết prompt có Bối cảnh – Việc – Kết quả mong muốn (4 phút).
2. Hỏi lại ít nhất 1 lần để chỉnh (4 phút).
3. Kiểm tra 1 chi tiết (tên, số, ngày) (3 phút).
4. Ghi 1 dòng: bản nào bạn chọn dùng, vì sao (2 phút). 2 phút còn lại: 2 bạn chia sẻ.

Không cần tài khoản trả phí; dùng ChatGPT hoặc Gemini miễn phí.

- [ ] **B1. Đồng ý bài tập 4 việc, 4 bước, 15 phút.**
- [ ] **B2. Bài nộp:** chụp màn hình prompt đầu + kết quả cuối (không bắt buộc nộp trong buổi).

## 7. Slide tổng kết (4 câu mang về nhà)
1. Nói rõ bạn muốn gì.
2. Kể bối cảnh cho AI.
3. Câu đầu là nháp, hỏi lại để chỉnh.
4. Kiểm tra rồi mới dùng. Bạn chịu trách nhiệm.

- [ ] **K1. Đồng ý 4 câu tổng kết.**

## 8. Cần owner quyết (tách riêng)
1. **Ví dụ 本宫 hay ví dụ không chữ Hán?** (V1 / V2 ở mục 4). Học viên ngành ngôn ngữ thì V1 hợp; non-tech nói chung thì V2 dễ hơn.
2. **Bỏ hẳn Gemini + Drive khỏi buổi 1?** Đề xuất: bỏ, để dạy ở buổi 2 (có thời gian cài đặt). Nếu giữ, phải cắt thực hành.
3. **Hỏi đáp 10 phút có giữ nguyên?** Đề xuất giữ, vì đây là mức trên của gợi ý 5–10 phút; nếu cần thêm thời gian cho thực hành thì giảm còn 7 phút.
4. **Học viên có cần tài khoản ChatGPT/Gemini trước buổi không?** Đề xuất: gửi hướng dẫn tạo tài khoản miễn phí trước 1 ngày.
5. **Có chiếu Cách tôi xử lý bài tập** trong buổi không? Đề xuất: gửi file sau buổi.

## 9. Bước tiếp theo (sau khi owner duyệt)
- [ ] Tạo `lesson_1_new/` từ 16 slide ở mục 3 (xem [2_lesson1-new-1h.md](2_lesson1-new-1h.md)).
- [ ] Không sửa `lesson_1/`.
