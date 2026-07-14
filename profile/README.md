# ChậmLại.vn xin chào!

**Trợ lý AI giúp người Việt — đặc biệt là người lớn tuổi — kiểm tra một tin nhắn đáng ngờ có phải lừa đảo hay không.**

Dán bất kỳ văn bản đáng ngờ nào (SMS, tin nhắn Zalo, "hợp đồng kỳ nghỉ", việc nhẹ lương cao...) vào [demo.chamlai.vn](https://demo.chamlai.vn) và nhận về đánh giá tiềm tàng (đỏ/vàng/xanh), các dấu hiệu đáng ngờ bằng ngôn ngữ đời thường, và việc nên làm tiếp theo. Không cần đăng nhập.

> ⚠️ ChậmLại.vn là công cụ tham khảo, không thay thế tư vấn pháp lý. Công cụ không bao giờ khẳng định "an toàn 100%" và không kết luận về cá nhân hay tổ chức cụ thể.

## Câu chuyện

Câu chuyện bắt đầu vào tháng 6/2026, VTV ra mắt phóng sự **[Đặc biệt "Bẫy 2": Góc khuất tàn nhẫn đằng sau những hợp đồng "sở hữu kỳ nghỉ"](https://vtv.vn/vtv-dac-biet-bay-2-tap-1-goc-khuat-tan-nhan-dang-sau-nhung-hop-dong-so-huu-ky-nghi-100260607013500505.htm)**. Phóng sự này đã gây shock cho toàn bộ xã hội Việt Nam thời bấy giờ, bởi vì những thanh niên sức dài vai rộng lại nhẫn tâm đi lừa hết tiền tích cóp cả đời của các cụ ông cụ bà. Đến cả cái xe máy cũ nát, thậm chí là người đã mất rồi mà chúng nó còn không tha. Thật sự gây ra bức xúc cực lớn trong xã hội. Đó là nguồn gốc của ý tưởng cho dự án ChậmLại.vn - một chatbot AI miễn phí, mã nguồn mở, liên tục được tăng cường truy vấn (RAG) bởi những kịch bản lừa đảo mới nhất dành cho người dân Việt Nam.

Tuy nhiên, khi pipeline RAG được hoàn thiện và được tiến hành đo benchmark với generic AI miễn phí ngoài kia, kết quả lại không được như kỳ vọng: Cả 2 đều cho ra số điểm gần như bằng nhau, thậm chí ChậmLại.vn còn thua thiệt ở một số hạng mục. Mình nhìn [kết quả](https://github.com/chamlai-vn/chamlai-vn-backend/blob/main/benchmark/results/20260709-132400) mà... chán vl.

Khi này, mình mới nhận ra một điều rằng: Công nghệ đã đủ tốt để phát hiện lừa đảo, nhưng nó chỉ là **THỨ YẾU**. Quan trọng nhất vẫn là con người phải **BIẾT NGHI NGỜ**. Paste tin nhắn vào chatbot thì dễ, nhưng cái khó là làm sao để mọi người **CẢNH GIÁC** ngay từ giây đầu tiên nhận được cuộc gọi, tin nhắn, email, link lạ, lời mời tham gia hợp đồng sở hữu kỳ nghỉ, hay là bán hàng đa cấp.

Thôi thì, thời gian & tiền bạc ra đi, nhưng kiến thức thì ở lại. Dù giờ ChậmLại.vn chỉ còn đóng vai trò như một Portfolio Artifact, nhưng giờ mình đã nắm chắc full pipeline RAG production qua hơn tháng hardcore rồi.

Anyway, hãy luôn cảnh giác trước các thủ đoạn lừa đảo qua mạng, và luôn theo dõi VTV, A05 để luôn cập nhập những tin tức mới nhất nhé!

## Cách hoạt động

Đây là một hệ thống RAG (Retrieval-Augmented Generation), không phải model tự chấm điểm từ đầu:

1. Văn bản đáng ngờ được embed và tìm kiếm hybrid (semantic + lexical) trên tập dữ liệu gồm 124 bài cảnh báo lừa đảo đã được gắn nhãn, tổng hợp từ các nguồn uy tín (VTV, CAND, Cục An toàn thông tin...).
2. Các bài viết liên quan nhất được đưa vào ngữ cảnh cho Claude.
3. Claude chấm điểm dựa trên ngữ cảnh đó, trả về JSON có cấu trúc: mức rủi ro, dấu hiệu đáng ngờ, mẫu lừa đảo trùng khớp, hành động nên làm, và nguồn tham khảo.

## Công nghệ

* **Backend**: Go, PostgreSQL + pgvector, Voyage AI embeddings, Claude API. Chi tiết kiến trúc xem [chamlai-vn-backend](https://github.com/chamlai-vn/chamlai-vn-backend).
* **Website chatbot**: Claude Design + Flutter/Dart
* **Landing page**: Claude Design + HTML/CSS/JS

## Repos trong org

| Repo                                                                             | Nội dung                                                               |
| -------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| [chamlai-vn-backend](https://github.com/chamlai-vn/chamlai-vn-backend)           | Service RAG: pipeline retrieval + chấm điểm, API, corpus scam patterns |
| [chamlai-vn-landing-page](https://github.com/chamlai-vn/chamlai-vn-landing-page) | Trang giới thiệu sản phẩm                                              |
| [chamlai-vn-flutter](https://github.com/chamlai-vn/flutter)                      | Website chatbot được xây dựng bằng Flutter                             |

## Liên hệ

- LinkedIn: [/in/nvbien2000](https://www.linkedin.com/in/nvbien2000)
- Email: nvbien.contact@gmail.com
