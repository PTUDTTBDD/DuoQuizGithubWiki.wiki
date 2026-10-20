# 2.1 Project Direction (Định hướng dự án)

**Tên dự án:** DuoQuiz  
**Nhóm:** Thanh tịnh gặp 5 yêu tinh  
**Cơ sở cập nhật:** Project Idea Card ban đầu và mục **2.7 Evidence Evaluation & Product Decisions**.

## 2.1.1. Tổng quan và định hướng

**DuoQuiz** là ứng dụng hỗ trợ sinh viên đại học tự kiểm tra và ôn lại kiến thức thông qua câu hỏi trắc nghiệm do AI tạo từ slide bài giảng. Sản phẩm hướng đến việc giảm công sức tự soạn câu hỏi, giúp người học nhận ra những phần kiến thức chưa nắm vững và có thể đối chiếu đáp án với trang slide nguồn.

Trong *Project Idea Card*, nhóm nhấn mạnh cơ chế tự nhắc ôn bằng thông báo trên điện thoại để kéo những sinh viên thiếu chủ động quay lại học. Sau khi đánh giá kết quả khảo sát và phỏng vấn tại mục 2.7, nhóm điều chỉnh trọng tâm sang **quiz bám sát slide, ôn lại câu trả lời sai và kiểm chứng nội dung AI bằng trang nguồn**. Thông báo nhắc ôn vẫn được giữ ở mức tối giản, nhưng không còn là giá trị khác biệt chính.

**Thông điệp định hướng:** *“Biết mình hổng chỗ nào trước khi quá muộn.”*

## 2.1.2. Vấn đề cần giải quyết (Problem Statement)

Sinh viên phải phân bổ thời gian cho nhiều môn học, bài tập và hạn nộp khác nhau. Việc đọc hoặc nghe giảng có thể tạo cảm giác đã hiểu bài, trong khi những phần chưa nắm vững chỉ bộc lộ khi người học thử giải bài, làm đề hoặc trả lời câu hỏi.

Bằng chứng tại mục 2.7 cho thấy:

- **18/24** sinh viên bắt đầu ôn trong vòng 7 ngày trước kỳ thi; **11/24** bắt đầu vào ngày thi hoặc trước 1–2 ngày (EV-Q6).
- Trong 20 người từng ôn sát ngày thi, **12/20** nêu lý do bận deadline từ môn khác và **6/20** cho biết không rõ mình đang hổng phần kiến thức nào (EV-Q4).
- **8/10** người được phỏng vấn kể rằng họ chỉ phát hiện chỗ hổng khi làm đề cũ, làm quiz hoặc giải thích lại kiến thức cho bạn (EV-PV2, EV-PV4, EV-PV5, EV-PV7–EV-PV10).
- Chỉ **7/24** người cho biết môn ôn sát ngày thi nhất có kết quả kém hơn mong đợi; do đó không thể khẳng định ôn muộn luôn dẫn đến điểm số kém (EV-Q2).

**Vấn đề trọng tâm sau điều chỉnh:** Sinh viên thường phát hiện phần kiến thức chưa nắm vững khi đã gần kỳ thi, khiến thời gian còn lại để ôn lại và khắc phục các lỗ hổng trở nên hạn chế.

DuoQuiz **không** đặt mục tiêu loại bỏ áp lực deadline, thay thế việc học từ tài liệu gốc hay bảo đảm nâng cao điểm thi. Sản phẩm tập trung tạo điều kiện để người học **tự kiểm tra sớm hơn** thông qua các phiên ôn ngắn.

## 2.1.3. Người dùng mục tiêu (Target Users)

**Nhóm người dùng chính** là sinh viên đại học sử dụng slide bài giảng để học và ôn tập, đặc biệt những người có thời gian học hạn chế hoặc gặp khó khăn trong việc tự kiểm tra, ôn lại kiến thức.

Idea Card ban đầu mô tả đối tượng là “sinh viên có ý định học nhưng thiếu sự chủ động”. Dữ liệu nghiên cứu cho thấy cách mô tả này cần được mở rộng: không phải mọi sinh viên đều thiếu chủ động và một số người vẫn hài lòng với công cụ ôn tập hiện có. Vì vậy, nhóm ưu tiên **nhu cầu và tác vụ** thay vì giả định một đặc điểm hành vi chung cho tất cả người dùng:

- Muốn tự tạo câu hỏi ôn tập từ slide mà không phải soạn thủ công toàn bộ nội dung.
- Muốn sớm biết phần nào mình chưa hiểu hoặc chưa nhớ.
- Muốn ôn lại những câu từng trả lời sai.
- Muốn kiểm tra xem câu hỏi và lời giải do AI tạo có bám đúng tài liệu môn học hay không.

Trong giai đoạn MVP, phạm vi hỗ trợ được ưu tiên cho **slide nhiều văn bản**. Những môn có nhiều sơ đồ, hình vẽ hoặc công thức phức tạp vẫn là nhu cầu thực tế nhưng chưa thể được cam kết xử lý đầy đủ.

## 2.1.4. Bối cảnh sử dụng (Usage Context)

Idea Card ban đầu nhấn mạnh việc ôn “mọi lúc, mọi nơi”, đặc biệt trong khoảng chờ ngắn, với phiên ôn kéo dài 1–2 phút. Tuy nhiên, mục 2.7 ghi nhận rằng:

- **13/24** người từng xem lại bài trên điện thoại lúc chờ trong 7 ngày gần nhất, nhưng chỉ **4 người** thực hiện từ ba lần trở lên (EV-Q8).
- Một số người được phỏng vấn gặp khó khăn khi đọc slide trên điện thoại do chữ nhỏ hoặc điều kiện di chuyển (EV-PV6, EV-PV8, EV-PV9).
- Thời lượng phiên ôn mong muốn trong phỏng vấn dao động khoảng **3–15 phút**, trong đó **khoảng 5 phút** là lựa chọn phổ biến; không ai đề xuất 1–2 phút.

Theo quyết định GĐ2, **bối cảnh chính** của DuoQuiz là buổi tối tại nhà hoặc ký túc xá, khi sinh viên có thời gian tập trung hơn; **phiên ôn mặc định khoảng 5 phút**. Ôn tập trong các khoảng nghỉ hoặc lúc chờ đợi là bối cảnh bổ sung, không phải giả định nền tảng của sản phẩm.

*Ví dụ tình huống dự kiến:* Sau khi học chương về phân trang bộ nhớ, sinh viên dành khoảng 5 phút buổi tối làm quiz từ slide Hệ điều hành. Nếu trả lời sai, sinh viên mở trang slide liên quan để xem lại rồi tiếp tục làm câu khác. Đây là **kịch bản thiết kế minh họa**, chưa phải hành vi đã quan sát được trong thử nghiệm sản phẩm.

## 2.1.5. Cách giải quyết hiện tại (Current Approaches)

Sinh viên hiện sử dụng nhiều phương pháp và công cụ để học, ôn tập hoặc tự kiểm tra kiến thức. Nhóm không kết luận các giải pháp hiện có đều thất bại; mục tiêu là xác định khoảng trống mà DuoQuiz có thể đáp ứng.

| Phương pháp / công cụ | Giá trị đang cung cấp | Hạn chế liên quan đến định hướng DuoQuiz |
| --- | --- | --- |
| Đọc slide, làm đề cũ | Bám sát nội dung học và giúp người học tự kiểm tra. | Nhiều người chỉ phát hiện chỗ hổng khi bắt đầu làm đề hoặc quiz, có thể đã gần kỳ thi (GĐ1). |
| Quizlet, Anki | Cho phép tạo thẻ và ôn tập kiến thức. | Công sức tự soạn thẻ/câu hỏi khiến một số người nản hoặc ngừng dùng; **5/10** người phỏng vấn từng gặp khó khăn này (GĐ3). |
| NotebookLM | Đã hỗ trợ tạo quiz từ tài liệu; một số người vẫn hài lòng và tiếp tục sử dụng. | Một số người không quay lại ôn quiz cũ; **3** người phỏng vấn kể đã quên ôn lại do không được nhắc (GĐ3). |
| ChatGPT/Gemini | Hỗ trợ giải thích kiến thức và tạo nội dung học tập theo yêu cầu. | Câu trả lời AI có thể sai hoặc không khớp slide; người học phải tự kiểm chứng (GĐ5). |

Ở mục 2.7, **10/10** người được phỏng vấn từng gặp AI trả lời sai về môn học; **5/10** đã phát hiện sai bằng cách đối chiếu với slide hoặc lời giải của giảng viên (EV-PV3, EV-PV7–EV-PV10). Đồng thời, **11/24** người khảo sát chọn khả năng tự tạo quiz từ slide là tính năng giá trị nhất, còn **5/24** chọn dẫn về đúng trang nguồn (EV-Q21).

Những dữ liệu trên tạo cơ sở để thử nghiệm quy trình **tự tạo quiz + ôn lại câu sai + đối chiếu trang nguồn**, nhưng chưa chứng minh rằng người dùng sẽ chuyển từ công cụ hiện tại sang DuoQuiz.

## 2.1.6. Hướng giải pháp (Proposed Solution)

DuoQuiz được định hướng hỗ trợ một quy trình ôn tập liên tục từ tài liệu đã học đến tự kiểm tra và ôn lại:

1. **Đưa tài liệu vào hệ thống.** Người học cung cấp slide bài giảng. MVP ưu tiên tài liệu nhiều chữ; các trang không xử lý được phải được thông báo rõ. Nhóm dự kiến dùng OCR có sẵn của Docling để nhận diện chữ trong ảnh, nhưng chưa có thử nghiệm đầy đủ trên slide thật (GĐ4).
2. **Sinh câu hỏi bám tài liệu.** AI tạo câu hỏi trắc nghiệm **bốn lựa chọn**, kèm giải thích, bám nội dung một trang slide (F2, F3). Nhóm không hứa câu hỏi giống cấu trúc đề thi thực tế của từng giảng viên.
3. **Tự kiểm tra trong phiên ngắn.** Người dùng làm quiz, nhận biết những câu mình trả lời sai và xem giải thích. Phiên ôn mặc định khoảng 5 phút (GĐ2).
4. **Đối chiếu trang slide nguồn.** Khi cần xác minh, người dùng mở đúng trang liên quan (F6); ứng dụng dự kiến phóng to đoạn chứa nội dung cần xem (F7), đồng thời cho phép xem toàn trang và chuyển trang để giữ ngữ cảnh. Đây là quyết định thiết kế cần được thử nghiệm, không phải tính năng đã được người dùng xác nhận là hiệu quả (GĐ5).
5. **Ôn lại câu sai.** Các câu từng trả lời sai được đưa trở lại trong các lượt ôn tiếp theo (F4). Thông báo nhắc ôn (F5) chỉ được sử dụng tối giản: **tối đa một lần/ngày**, mặc định buổi tối, có thể chọn giờ hoặc tắt.

**Giá trị sản phẩm ưu tiên** là giảm công sức soạn câu hỏi, giúp phát hiện lỗ hổng kiến thức sớm hơn và hỗ trợ kiểm chứng nội dung do AI tạo. So với định hướng ban đầu, **thông báo nhắc ôn không còn là trung tâm của đề xuất giá trị**.

## 2.1.7. Bảng thay đổi so với Project Idea Card

Bảng dưới đây đối chiếu các nội dung **thực sự xuất hiện trong Project Idea Card gốc** với quyết định sau nghiên cứu ở mục 2.7.

| Nội dung | Project Idea Card ban đầu | Định hướng sau mục 2.7 | Căn cứ |
| --- | --- | --- | --- |
| **Vấn đề** | Sinh viên có ảo giác “đã hiểu”, thiếu cơ chế nhắc ôn đúng lúc, không đủ thời gian ôn. | Tập trung vào việc **phát hiện lỗ hổng kiến thức quá muộn**; không khẳng định ôn trễ luôn dẫn đến kết quả kém. | GĐ1 – Sửa; EV-Q2, EV-Q4, EV-Q6, phỏng vấn |
| **Người dùng** | Sinh viên có ý định học nhưng thiếu chủ động. | Sinh viên cần tự kiểm tra kiến thức, giảm công tự soạn câu hỏi và ôn lại phần chưa vững; không mặc định tất cả đều thiếu chủ động. | GĐ1, GĐ3 – Sửa |
| **Bối cảnh** | Giữa/cuối kỳ; ôn khi chờ xe, xếp hàng và các khoảng rảnh 1–2 phút. | Ưu tiên **buổi tối tại nhà/ký túc xá**, phiên mặc định **khoảng 5 phút**; khoảng chờ là bối cảnh phụ. | GĐ2 – Sửa; EV-Q8, phỏng vấn |
| **Công cụ hiện có** | ChatGPT/NotebookLM cần người dùng chủ động mở; Quizlet/Anki phải tự soạn thẻ. | Thừa nhận NotebookLM đã tạo quiz và vẫn có người hài lòng; tập trung bổ sung **ôn lại câu sai và đối chiếu nguồn**. | GĐ3 – Sửa |
| **Giá trị cốt lõi** | Tự sinh quiz từ slide và **chủ động nhắc ôn theo lịch** bằng spaced repetition/notification. | Ưu tiên **quiz bám slide, giải thích, mở nguồn và ôn lại câu sai**; thông báo chỉ hỗ trợ. Không mặc định đã có thuật toán spaced repetition hoàn chỉnh. | GĐ3, GĐ5 và quyết định về thông báo |
| **Trang slide nguồn** | Mỗi câu quiz gắn số trang nguồn; khi sai có thể mở trang cần xem lại. | **Giữ và nâng mức ưu tiên**, bổ sung phóng to vùng chứa nội dung liên quan (F6, F7); cần đo hiệu quả thực tế. | GĐ5 – Giữ tạm thời; GĐ2 – Sửa |
| **Thông báo** | Push notification thường xuyên là ưu thế cốt lõi của mobile và là cơ chế kéo người dùng quay lại. | **Tối đa 1 lần/ngày**, mặc định buổi tối, cho chọn giờ hoặc tắt; không xem thông báo là giá trị khác biệt chính. | Giả định thông báo – Sửa; EV-Q15, EV-Q16 |
| **Đầu vào / xử lý slide** | Upload PDF/PPTX hoặc chụp ảnh slide; AI sinh quiz từ từng trang. | Chỉ cam kết hướng đến **slide nhiều chữ** trong MVP; thử OCR với chữ trong ảnh, thông báo trang bỏ qua; xử lý sơ đồ bằng VLM (F12) để sau MVP. | GĐ4 – Sửa; EV-Q18, EV-Q24 |
| **Giả định rủi ro nhất** | Người dùng thiếu chủ động sẽ phản hồi notification và quay lại làm quiz (mục tiêu thử nghiệm ban đầu: ≥ 3/5 người trong một tuần). | Chuyển trọng tâm kiểm chứng sang giả định **trang nguồn giúp sinh viên tin tưởng và sử dụng quiz do AI tạo**. Giả định này chỉ được **giữ tạm thời**. | GĐ5; giả định thông báo |
| **Thu phí** | Idea Card không xác định phương án thu phí. | **MVP miễn phí**; mức sẵn sàng chi trả chưa được xác minh, cần điều tra thêm. | GĐ6 – Điều tra thêm |

**Thay đổi cốt lõi:** DuoQuiz chuyển từ định hướng *“tự động nhắc để sinh viên quay lại học”* sang *“giúp sinh viên tự kiểm tra, ôn lại câu sai và xác minh kiến thức qua slide nguồn”*. Cơ chế dẫn về trang nguồn **đã có trong Idea Card**, nhưng được nâng từ chức năng hỗ trợ thành một phần trọng tâm của MVP và của giả định cần kiểm chứng.

## 2.1.8. Giới hạn và hướng kiểm chứng

Định hướng sau mục 2.7 là quyết định phát triển **có điều kiện**, không phải kết quả đã được xác nhận bằng thử nghiệm sản phẩm. Khảo sát có 24 phản hồi hợp lệ và phỏng vấn 10 sinh viên, nhưng toàn bộ dữ liệu chủ yếu do người tham gia tự kể; mẫu còn nhỏ, nghiêng về sinh viên khoa Máy tính và một số câu hỏi có tính gợi ý.

Các giới hạn sản phẩm được giữ rõ ràng:

- MVP chỉ ưu tiên sinh câu hỏi tốt từ **slide nhiều chữ**, chưa cam kết bao phủ đầy đủ sơ đồ hoặc công thức phức tạp.
- Câu hỏi AI phải có khả năng đối chiếu với slide, nhưng việc có trang nguồn **không đồng nghĩa câu hỏi luôn đúng**.
- Chưa cam kết mô phỏng đề thi thật, nâng điểm thi hoặc giải quyết áp lực deadline của sinh viên.
- Tốc độ tạo quiz và độ mượt của ứng dụng là những rủi ro kỹ thuật quan trọng cần kiểm tra.
- Thu phí không nằm trong MVP; khả năng người dùng sẵn sàng trả tiền chưa được kiểm chứng.

Đối với giả định then chốt **GĐ5**, mục 2.7 quy định các dấu hiệu đánh giá khi có MVP:

| Chỉ số | Ngưỡng/định hướng quyết định theo 2.7 |
| --- | --- |
| Tỷ lệ lượt trả lời sai có mở trang nguồn | **≥ 30%:** ủng hộ việc sử dụng tính năng đối chiếu; **≤ 10%:** bỏ F7 theo tiêu chí đã đặt. |
| Tỷ lệ câu hỏi bị người dùng báo sai (F9) | **≤ 10%:** chấp nhận được; **≥ 20%:** dừng để sửa phần sinh câu hỏi. |

Những ngưỡng trên đo hành vi mở nguồn và phản hồi về chất lượng quiz; chúng **không trực tiếp chứng minh** tính năng dẫn nguồn làm tăng niềm tin lâu dài hoặc cải thiện kết quả học tập. Nhóm cần tiếp tục quan sát người dùng thật trong quá trình thử nghiệm MVP.

## 2.1.9. Kết luận

DuoQuiz tiếp tục theo đuổi mục tiêu hỗ trợ sinh viên ôn tập từ slide bài giảng, nhưng điều chỉnh trọng tâm theo bằng chứng nghiên cứu: **phát hiện lỗ hổng kiến thức sớm, giảm công tạo quiz, đưa câu sai quay lại và cho phép kiểm chứng nội dung AI với trang slide gốc**.

Thông báo nhắc ôn được giữ ở mức tối giản thay vì là nền tảng chính của sản phẩm. Định hướng này sẽ được triển khai trong phạm vi MVP và kiểm tra tiếp bằng hành vi sử dụng thực tế trước khi kết luận về hiệu quả.

---
