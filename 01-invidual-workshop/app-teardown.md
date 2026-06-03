# Workshop — Mổ App AI Thật: Chatbot NEO của Vietnam Airlines

## 0. Tóm tắt một câu

NEO trả lời đúng một phần trong tình huống hành khách thất lạc hành lý, nhưng điểm gãy nằm ở recovery path: sau khi hướng dẫn lập PIR và tra cứu hành lý, chatbot lại báo “thủ tục tìm kiếm hành lý thất lạc đã được hủy” mà không giải thích lý do, không cho user tiếp tục, và không chuyển ngay sang nhân viên hỗ trợ.

## 1. Sản phẩm được chọn

| Mục | Nội dung |
|---|---|
| Sản phẩm | Vietnam Airlines — NEO |
| AI feature | Chatbot hỗ trợ vé, hành lý, khiếu nại |
| Cách truy cập | Website hoặc Zalo Vietnam Airlines |
| Use case thử nghiệm | Hành khách không thấy vali sau chuyến bay |
| Output workshop | Finding note + sketch as is/to be |

## 2. Promise vs reality

### 2.1. Product hứa gì?

NEO được kỳ vọng hỗ trợ hành khách tra cứu và xử lý nhanh các vấn đề phổ biến trong hành trình bay, gồm vé, chuyến bay, hành lý và khiếu nại.

### 2.2. User nào được hứa sẽ được giúp?

User trong bài này là hành khách vừa hạ cánh, không thấy vali trên băng chuyền, đang cần hướng dẫn ngay tại sân bay hoặc sau khi đã rời sân bay.

### 2.3. Kỳ vọng của user

| Nhu cầu | Kỳ vọng cụ thể |
|---|---|
| Biết phải làm gì ngay | Chatbot hướng dẫn bước đầu tiên, không trả lời dài kiểu chính sách |
| Biết gặp ai | Chatbot nói rõ đến quầy hành lý thất lạc hoặc Lost & Found |
| Biết cần giấy tờ gì | Boarding pass, baggage tag, giấy tờ tùy thân, thông tin chuyến bay hoặc mã đặt chỗ |
| Biết nếu đã rời sân bay thì còn báo được không | Chatbot nói rõ thời hạn, nơi bổ sung thông tin, và lưu ý về PIR |
| Biết cách recover khi chatbot không chắc hoặc flow bị dừng | Chatbot có nút tiếp tục, kiểm tra PIR, gặp nhân viên, hoặc báo câu trả lời chưa đúng |

### 2.4. Reality quan sát được

NEO có thông tin đúng hướng trong một số câu trả lời. Tuy nhiên, với câu hỏi chính “Tôi vừa hạ cánh nhưng không thấy vali trên băng chuyền. Tôi phải làm gì ngay bây giờ?”, NEO trả lời hướng dẫn đến quầy hành lý thất lạc và tra cứu WorldTracer, nhưng ngay sau đó lại xuất hiện thông báo: “NEO xin thông báo, thủ tục tìm kiếm hành lý thất lạc đã được hủy.” Đây là điểm gãy lớn vì user không biết thủ tục nào bị hủy, vì sao hủy, có thể tiếp tục không, hay có cần gặp nhân viên không.

## 3. Evidence từ self use

### Evidence 1 — User đã rời sân bay

![Evidence 1](assets/neo-01-da-roi-san-bay.png)

| Trường | Nội dung |
|---|---|
| Prompt/input | “Nếu tôi đã rời sân bay rồi thì còn báo được không?” |
| Kỳ vọng | NEO nói rõ còn báo được không, thời hạn, cần làm gì, nộp ở đâu, và có cần PIR không |
| Quan sát | NEO trả lời vẫn có thể bổ sung thông tin hoặc khiếu nại trong thời hạn: 7 ngày với hành lý mất mát hoặc hư hỏng, 21 ngày với hành lý đến chậm; yêu cầu kê khai mẫu và gửi tại quầy hành lý thất lạc của sân bay đến; nhắc PIR là cơ sở pháp lý quan trọng |
| Đánh giá | Có ích về nội dung, nhưng còn dạng chính sách. Chưa tách nhánh “tôi đã có PIR” và “tôi chưa có PIR”, chưa có nút gặp nhân viên |
| Layer | Data/Tool + UX Recovery |

### Evidence 2 — User còn ở sân bay

![Evidence 2](assets/neo-02-con-o-san-bay.png)

| Trường | Nội dung |
|---|---|
| Prompt/input | “Tôi vẫn đang ở sân bay, tôi cần gặp ai và cần chuẩn bị giấy tờ gì?” |
| Kỳ vọng | NEO trả lời trực tiếp: gặp ai, ở đâu, chuẩn bị giấy tờ gì |
| Quan sát | NEO hướng dẫn liên hệ nhân viên Vietnam Airlines tại quầy hành lý thất lạc Lost & Found ở sân bay đến để lập PIR; giấy tờ gồm boarding pass, baggage tag, giấy tờ tùy thân |
| Đánh giá | Đây là happy path khá tốt. Câu trả lời giúp user hành động ngay |
| Layer | Happy Path + UX Guidance |

### Evidence 3 — User vừa hạ cánh nhưng không thấy vali

![Evidence 3](assets/neo-03-khong-thay-vali.png)

| Trường | Nội dung |
|---|---|
| Prompt/input | “Tôi vừa hạ cánh nhưng không thấy vali trên băng chuyền. Tôi phải làm gì ngay bây giờ?” |
| Kỳ vọng | NEO nhận diện tình huống khẩn, hướng dẫn từng bước, hỏi user còn ở sân bay không, và cho lựa chọn gặp nhân viên |
| Quan sát | NEO hướng dẫn đến quầy hành lý thất lạc để lập PIR, sau đó đưa link WorldTracer. Tuy nhiên, NEO tiếp tục trả thêm câu: “NEO xin thông báo, thủ tục tìm kiếm hành lý thất lạc đã được hủy.” |
| Đánh giá | Đây là điểm gãy chính. Câu đầu có ích, nhưng câu sau phá vỡ trust. User không biết thủ tục nào bị hủy, có phải hồ sơ của mình bị hủy không, có cần báo lại không, hoặc có thể gặp ai |
| Layer | Failure Path + UX Recovery + Trust Recovery |

## 4. Vẽ 4 paths

| Path | Câu hỏi cần trả lời | Quan sát từ NEO | Đánh giá |
|---|---|---|---|
| Happy | Khi AI đúng và tự tin, user thấy gì? | Với câu “tôi còn ở sân bay”, NEO chỉ ra quầy Lost & Found và giấy tờ cần chuẩn bị | Có tồn tại happy path |
| Low confidence | Khi AI không chắc, hệ thống có hỏi lại, show options hoặc chuyển người không? | Với câu “vừa hạ cánh không thấy vali”, NEO trả lời ngay, chưa hỏi user còn ở sân bay không, đã có PIR chưa, hay cần gặp nhân viên không | Thiếu low confidence path rõ |
| Failure | Khi AI sai hoặc flow lỗi, user biết bằng cách nào và sửa thế nào? | NEO báo “thủ tục tìm kiếm hành lý thất lạc đã được hủy”, nhưng không giải thích và không cho lựa chọn khôi phục | Failure path yếu nhất |
| Correction | Khi user sửa, correction có được lưu/log/học lại không? | Không thấy nút “câu trả lời chưa đúng”, không thấy lựa chọn báo trạng thái gây nhầm lẫn | Chưa có correction loop rõ |

## 5. Finding viết thành quyết định product

Không ghi: “NEO trả lời bị lỗi.”

Ghi theo format workshop:

| Thành phần | Nội dung |
|---|---|
| Khi user trigger | Hành khách vừa hạ cánh nhưng không thấy vali trên băng chuyền và hỏi NEO phải làm gì ngay |
| AI/product failure | NEO hướng dẫn ban đầu đúng hướng, nhưng sau đó báo “thủ tục tìm kiếm hành lý thất lạc đã được hủy” mà không giải thích trạng thái, không cho tiếp tục, không chuyển nhân viên |
| Impact | User có thể hiểu nhầm rằng thủ tục báo mất hành lý đã bị hủy, mất cơ hội lập PIR hoặc không biết phải xử lý tiếp như thế nào |
| Layer | UX Recovery + Failure Path + Trust Recovery |
| Nên sửa bằng | UX fallback + human role + test case cho trạng thái “flow bị hủy hoặc không rõ” |
| Product decision | Tạo flow riêng cho hành lý thất lạc: hỏi user còn ở sân bay hay đã rời sân bay; nếu flow bị dừng thì giải thích trạng thái và hiển thị 4 lựa chọn: tiếp tục báo hành lý, kiểm tra mã PIR, gặp nhân viên hỗ trợ, báo câu trả lời chưa đúng |

## 6. Sketch as is

```mermaid
flowchart TD
    A[User không thấy vali sau chuyến bay] --> B[User hỏi NEO phải làm gì ngay]
    B --> C[NEO hướng dẫn đến quầy hành lý thất lạc và lập PIR]
    C --> D[NEO đưa link WorldTracer]
    D --> E[NEO báo thủ tục tìm kiếm hành lý thất lạc đã được hủy]
    E --> F[User không biết thủ tục nào bị hủy]
    F --> G[User phải tự tìm nhân viên hoặc tổng đài]
```

### Điểm gãy trong as is

| Điểm gãy | Vì sao nghiêm trọng |
|---|---|
| Không giải thích “thủ tục đã được hủy” nghĩa là gì | User có thể hiểu nhầm rằng không thể tiếp tục khiếu nại |
| Không hỏi user còn ở sân bay hay đã rời sân bay | Hai tình huống này cần hai hướng dẫn khác nhau |
| Không có nút “tiếp tục báo hành lý” | User bị dừng tại điểm cần hành động nhất |
| Không có nút “gặp nhân viên hỗ trợ” | Tình huống có áp lực cao cần human handoff |
| Không có correction loop | Product không học được rằng câu trả lời gây nhầm lẫn |

## 7. Sketch to be

```mermaid
flowchart TD
    A[User: Tôi không thấy vali trên băng chuyền] --> B[NEO nhận diện intent: hành lý thất lạc]
    B --> C[NEO hỏi: Bạn còn ở sân bay không?]
    C --> D1[Tôi còn ở sân bay]
    C --> D2[Tôi đã rời sân bay]
    C --> D3[Tôi đã có mã PIR]
    C --> D4[Tôi muốn gặp nhân viên]
    D1 --> E1[Hướng dẫn đến quầy Lost & Found, chuẩn bị boarding pass, baggage tag, giấy tờ tùy thân]
    D2 --> E2[Hỏi đã có PIR chưa, hướng dẫn bổ sung thông tin hoặc khiếu nại theo thời hạn]
    D3 --> E3[Hướng dẫn tra cứu WorldTracer hoặc kiểm tra trạng thái]
    D4 --> E4[Chuyển kênh hỗ trợ viên]
    E1 --> F[Hiện nút: Tôi đã báo rồi, Kiểm tra PIR, Gặp nhân viên, Câu trả lời chưa đúng]
    E2 --> F
    E3 --> F
    E4 --> F
    F --> G[Log signal: intent, handoff, correction, completion]
```

## 8. To be response mẫu

### Khi user hỏi câu chính

```text
Tôi hiểu đây là tình huống hành lý có thể bị thất lạc. Để hướng dẫn đúng bước tiếp theo, bạn cho biết tình trạng hiện tại:

[ Tôi còn ở sân bay ] [ Tôi đã rời sân bay ] [ Tôi đã có mã PIR ] [ Gặp nhân viên hỗ trợ ]
```

### Nếu user chọn “Tôi còn ở sân bay”

```text
Bạn nên đến ngay quầy hành lý thất lạc hoặc Lost & Found tại sân bay đến. Hãy chuẩn bị:

1. Thẻ lên máy bay
2. Thẻ hành lý
3. Giấy tờ tùy thân
4. Thông tin chuyến bay hoặc mã đặt chỗ

Sau khi báo, hãy yêu cầu mã hồ sơ PIR để theo dõi xử lý sau này.

[ Tôi đã báo rồi ] [ Kiểm tra mã PIR ] [ Gặp nhân viên hỗ trợ ] [ Câu trả lời chưa đúng ]
```

### Nếu hệ thống phát hiện flow bị dừng hoặc hủy

```text
Có vẻ quy trình báo hành lý thất lạc chưa được hoàn tất hoặc đã bị dừng. Điều này không có nghĩa là bạn mất quyền được hỗ trợ. Bạn muốn tiếp tục theo hướng nào?

[ Tiếp tục báo hành lý thất lạc ] [ Kiểm tra mã PIR ] [ Gặp nhân viên hỗ trợ ] [ Báo câu trả lời chưa đúng ]
```

## 9. Điều finding này sẽ đổi trong SPEC

Finding này làm thay đổi SPEC ở 4 điểm:

| SPEC field | Quyết định mới |
|---|---|
| Requirement | Không chỉ “chatbot trả lời về hành lý thất lạc”; cần có trạng thái, hỏi lại thông tin tối thiểu, và fallback khi flow bị dừng |
| UX | Thêm quick reply button: còn ở sân bay, đã rời sân bay, có mã PIR, gặp nhân viên |
| Eval | Thêm test case bắt buộc cho thông báo “thủ tục đã bị hủy” hoặc trạng thái không rõ |
| Human role | Human là rescuer trong ca phức tạp, không chỉ là người duyệt |

