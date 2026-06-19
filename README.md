# Day 17 - Group Studio

## Thông tin nhóm / học viên

| Trường | Nội dung |
|---|---|
| Mã học viên | `2A202600808` |
| Họ tên | `Nguyễn Minh Đức` |
| Tên nhóm | `Phân tích AI Trợ Lý Học Ngoại Ngữ Qua Hội Thoại` |
| Vai trò của bạn trong dự án | Thành viên nhóm phụ trách phân tích hypothesis, rà prototype và chuẩn bị nội dung trao đổi nội bộ |
| Link repo / board / frame | Prototype local trong repo: [`./prototype/index.html`](./prototype/index.html) |
| Link ảnh / screenshot artifact | [`Prototype 1`](./prototype/screenshots/prototype-1-wizard-of-oz-tested.png), [`Prototype 2`](./prototype/screenshots/prototype-2-partner-pool-tested.png), [`Prototype 3`](./prototype/screenshots/prototype-3-omegle-tested.png) |

---

## Đề tài nhóm

| Trường | Nội dung |
|---|---|
| Lĩnh vực | Giáo dục - Học ngoại ngữ |
| Tên dự án | AI Trợ Lý Học Ngoại Ngữ Qua Hội Thoại |
| Người dùng chính | Học sinh cấp 2 |
| Trình độ mục tiêu | A1 - B1 |
| Trạng thái dự án | Đang test prototype discovery. Đã có static 2-phone simulator cho 3 prototype và đã tự kiểm tra flow hoạt động. |

---

## 1. Bối cảnh

Nhóm đang xây dựng một sản phẩm AI hỗ trợ học ngoại ngữ thông qua hội thoại cho học sinh cấp 2.

### Hypothesis ban đầu

> Học sinh sẽ học ngoại ngữ tốt hơn khi có thể thực hành hội thoại bất cứ lúc nào với AI.

Sau khi thảo luận, nhóm nhận thấy phần quan trọng không phải là "AI" tự nó, mà là khả năng tạo ra **cơ hội thực hành thường xuyên**.

### Hypothesis được làm rõ

> Học sinh cấp 2 gặp khó khăn trong việc thực hành giao tiếp ngoại ngữ vì khó tìm được người luyện tập cùng đúng thời điểm. Nếu có một đối tác hội thoại luôn sẵn sàng, các em sẽ thực hành thường xuyên hơn và cải thiện khả năng giao tiếp.

---

## 2. JTBD Checkpoint

| Câu hỏi | Nội dung |
|---|---|
| `Core JTBD` hiện tại là gì? | Giúp học sinh cấp 2 có cơ hội luyện giao tiếp ngoại ngữ thường xuyên, đúng lúc, ít áp lực và phù hợp với nhu cầu thực hành của các em. |
| `Current workflow` hiện tại là gì? | Học sinh muốn luyện nói -> tìm người/công cụ để luyện -> bắt đầu hội thoại -> nhận phản hồi hoặc tự nhận ra lỗi -> tiếp tục luyện hoặc dừng lại. |
| `Pain step` đau nhất là gì? | Khó tìm được người luyện tập cùng đúng thời điểm; học sinh cũng có thể ngại nói sai hoặc sợ bị đánh giá khi luyện với người thật. |
| `AI leverage point` nằm ở bước nào? | AI có thể đóng vai đối tác hội thoại luôn sẵn sàng, phản hồi tức thì, không phán xét, và có thể gợi ý/sửa lỗi nhẹ nhàng. |
| Điểm còn mơ hồ nhất trước khi vào phần hypothesis | Chưa rõ giá trị chính mà học sinh cần là: người thật để kết nối, cơ hội luyện tập đúng lúc, hay môi trường an toàn không bị đánh giá. |

### Tóm tắt JTBD

> Người học không chỉ cần một chatbot. Các em cần một cách luyện giao tiếp dễ bắt đầu, có người phản hồi đúng lúc, và đủ an toàn để không sợ sai.

---

## 3. Mục tiêu Discovery

Trước khi xây dựng hệ thống AI hoàn chỉnh, nhóm cần kiểm chứng:

1. Học sinh có thực sự muốn luyện giao tiếp thường xuyên không?
2. Thiếu người luyện tập có phải là rào cản chính không?
3. Người dùng có chấp nhận luyện tập với AI thay vì người thật không?

Để trả lời các câu hỏi trên, nhóm lựa chọn 3 prototype chi phí thấp.

---

## 4. Một Hypothesis Quan Trọng

| Câu hỏi | Nội dung |
|---|---|
| Hypothesis được chọn là gì? | Học sinh cấp 2 sẽ thực hành giao tiếp ngoại ngữ thường xuyên hơn nếu có một đối tác hội thoại luôn sẵn sàng, dễ bắt đầu và không tạo áp lực bị đánh giá. |
| Hypothesis này thuộc phần nào của dự án? | Core learning loop: học sinh bắt đầu luyện -> duy trì hội thoại -> nhận phản hồi -> muốn luyện tiếp. |
| Nếu hypothesis sai thì chuyện gì sập / yếu đi? | Nếu học sinh không thực sự muốn luyện thường xuyên, hoặc rào cản chính không phải thiếu partner đúng lúc, thì hướng AI Speaking Partner sẽ yếu. Sản phẩm có thể trở thành một chatbot thú vị nhưng không tạo thói quen học. |
| Vì sao chọn hypothesis này? | Đây là giả định nền của toàn bộ sản phẩm. Nếu không chứng minh được nhu cầu luyện tập thường xuyên và giá trị của đối tác hội thoại luôn sẵn sàng, việc build hệ thống AI hoàn chỉnh có thể quá sớm. |

### Hypothesis Card

```text
Hypothesis:
Học sinh cấp 2 sẽ luyện giao tiếp ngoại ngữ thường xuyên hơn
nếu có một đối tác hội thoại luôn sẵn sàng, dễ bắt đầu,
và không tạo áp lực bị đánh giá.

Rủi ro nếu sai:
AI speaking partner không giải quyết pain chính.
Người dùng có thể không quay lại luyện sau vài lần thử.

Tín hiệu đúng:
Học sinh chủ động bắt đầu phiên luyện, hoàn thành phiên,
và muốn quay lại hoặc đặt lịch/luyện tiếp.
```

---

## 5. Current Approach Hiện Tại

| Câu hỏi | Nội dung |
|---|---|
| Dự án đã từng làm / đang định làm gì để test hypothesis này? | Nhóm đã làm một static 2-phone simulator trong thư mục `prototype`, gồm 3 flow: Wizard of Oz Chat, Human Partner Pool và Omegle for English. Prototype dùng để test nhu cầu luyện tập, khả năng ghép partner và mức chấp nhận partner luôn sẵn sàng trước khi build AI speaking system hoàn chỉnh. |
| Cách đó có cần build gì tương đối lớn không? | Có thể có. Nếu build hệ thống AI hoàn chỉnh, nhóm cần UI, chatbot logic, prompt, voice/text input, feedback engine, tracking tiến bộ và kiểm soát nội dung phù hợp học sinh. |
| Cách đó tốn gì? | Time, design, code, prompt tuning, nội dung hội thoại, vận hành test, kiểm soát an toàn nội dung, và có thể cần voice/speech nếu test speaking thật. |
| Vì sao cách hiện tại đang đắt hoặc chậm? | Vì nhóm có thể phải build nhiều phần trước khi biết hypothesis cốt lõi có đúng không: học sinh có thực sự muốn luyện thường xuyên với một partner luôn sẵn sàng không. |
| Câu hỏi cần tự ép mình hỏi lại | Còn cách nào rẻ hơn để test nhu cầu luyện tập, rào cản tìm partner và mức chấp nhận AI trước khi build hệ thống AI hoàn chỉnh không? |

### Current Approach Snapshot

```text
Current approach:
Nhóm hiện đã làm static 2-phone simulator: `prototype/index.html`. App mô phỏng 2 tài khoản học sinh/operator trên cùng một màn hình để demo 3 discovery prototypes.

Ví dụ:
Build end-to-end flow:
chọn chủ đề -> chat/luyện nói với AI -> nhận feedback -> xem tiến bộ.

Vấn đề:
Cách này có thể quá đắt nếu chưa biết học sinh có muốn luyện thường xuyên
và có chấp nhận partner không phải người thật hay không.
```

---

## 6. Ba Cách Rẻ Hơn Để Test Cùng Hypothesis

| Cách | Tên prototype | Loại artifact | Câu hỏi chính cần học |
|---|---|---|---|
| A | Wizard of Oz - Giả lập AI | Landing/chat interface + người thật trả lời phía sau | Nếu có một partner luôn sẵn sàng, học sinh có dùng không? |
| B | Human Partner Pool | Form đăng ký + ghép cặp thủ công | Học sinh có thật sự muốn luyện giao tiếp với người khác không? |
| C | Omegle for English | Flow "Find Partner" + ghép cặp thủ công | Thiếu người luyện đúng thời điểm có phải rào cản lớn nhất không? |

---

## 7. Prototype A - Wizard of Oz / Giả lập AI

### Mục tiêu

Kiểm chứng:

> Nếu có một AI luôn sẵn sàng trò chuyện, học sinh có thực sự sử dụng không?

### Cách triển khai

Xây dựng một giao diện đơn giản:

- Landing page
- Telegram Bot
- Discord Bot
- Messenger
- Static 2-phone simulator trong `prototype/index.html`

Người dùng tin rằng họ đang nói chuyện với AI. Thực tế phía sau là thành viên nhóm trả lời thủ công.

### Flow

```text
Student
    ↓
Chat Interface
    ↓
Team vận hành
    ↓
Phản hồi như AI
```

### Ví dụ hội thoại

```text
Học sinh:
Hello

Hệ thống:
Hi! How was your day?

Học sinh:
I went to school.

Hệ thống:
Great!

You can also say:
"I went to school today."

What subject do you like most?
```

### Metrics

- Activation Rate
- Số phiên chat
- Số tin nhắn mỗi phiên
- Thời lượng phiên
- Retention Rate

### Insight kỳ vọng

Nếu người dùng sử dụng thường xuyên, điều đó cho thấy:

> Người dùng thực sự muốn có một đối tác luyện tập luôn sẵn sàng.

### Artifact A

| Hạng mục | Nội dung |
|---|---|
| Đã có artifact chưa? | Có |
| Artifact là gì? | Static 2-phone simulator - màn hình `Wizard of Oz Chat`, có Phone A là Minh và Phone B là AI Coach/operator. |
| Link / ảnh / frame | Prototype: [`./prototype/index.html`](./prototype/index.html); ảnh: [`prototype-1-wizard-of-oz-tested.png`](./prototype/screenshots/prototype-1-wizard-of-oz-tested.png) |

---

## 8. Prototype B - Human Partner Pool

### Mục tiêu

Kiểm chứng:

> Học sinh có thực sự muốn luyện giao tiếp với người khác hay không?

### Cách triển khai

Tạo form đăng ký:

- Tên
- Trình độ
- Khung giờ rảnh
- Lớp, trường, mức độ ngại nói, mục tiêu học, khung giờ rảnh, thông tin liên hệ phụ huynh nếu test với học sinh thật

Nhóm vận hành sẽ ghép cặp thủ công.

### Flow

```text
Student A
Student B

↓

Google Meet
15 phút
```

### Chủ đề hội thoại

Ví dụ:

- Favorite movie
- Dream vacation
- Future career
- School life
- Chủ đề đang có trong prototype: Favorite movie, School life, Dream vacation, Future career

### Metrics

- Booking Rate
- Show-up Rate
- Session Completion Rate
- Rebooking Rate
- Retention Rate

### Insight kỳ vọng

Nếu học sinh không muốn tham gia ngay cả khi có người thật miễn phí, thì vấn đề có thể không nằm ở việc thiếu đối tác luyện tập.

### Artifact B

| Hạng mục | Nội dung |
|---|---|
| Đã có artifact chưa? | Có |
| Artifact là gì? | Static 2-phone simulator - màn hình `Human Partner Pool`, có form join pool, thông tin level/free time/topic, tạo match và đánh dấu completed. |
| Link / ảnh / frame | Prototype: [`./prototype/index.html`](./prototype/index.html); ảnh: [`prototype-2-partner-pool-tested.png`](./prototype/screenshots/prototype-2-partner-pool-tested.png) |

---

## 9. Prototype C - Omegle for English

### Mục tiêu

Kiểm chứng:

> Thiếu người luyện tập đúng thời điểm có phải là rào cản lớn nhất hay không?

### Ý tưởng

Xây dựng phiên bản cực đơn giản của Omegle dành riêng cho người muốn luyện tiếng Anh.

Người dùng nhấn:

```text
Find Partner
```

Hệ thống sẽ ghép với một người học khác đang online.

Ban đầu việc ghép cặp có thể thực hiện thủ công bằng:

- Discord
- Google Sheet
- Admin Match
- Static 2-phone simulator trong `prototype/index.html`; nếu test thật có thể dùng Discord + Google Sheet + admin match

Không cần xây backend phức tạp.

### Flow

```text
Find Partner
    ↓
Waiting
    ↓
Matched
    ↓
10-15 phút hội thoại
```

### Metrics

| Nhóm metric | Nội dung |
|---|---|
| Activation | Bao nhiêu người thực sự bấm tìm partner |
| Match Rate | Bao nhiêu người tìm được partner |
| Time To Match | Mất bao lâu để được ghép cặp |
| Conversation Duration | Thời lượng hội thoại trung bình |
| Match Completion Rate | Đã match thì có thực sự tham gia cuộc gọi không |
| Retention | Người dùng có quay lại sử dụng không |

### Insight kỳ vọng

Nếu người dùng thích mô hình này:

> Pain point thực sự là không tìm được người luyện tập đúng lúc.

Khi đó AI có thể trở thành giải pháp thay thế để giải quyết bài toán:

- Không cần chờ match
- Không phụ thuộc người khác online
- Không bị hủy giữa chừng
- Luôn sẵn sàng 24/7

### Artifact C

| Hạng mục | Nội dung |
|---|---|
| Đã có artifact chưa? | Có |
| Artifact là gì? | Static 2-phone simulator - màn hình `Omegle for English`, có nút Find Partner, trạng thái matched, chat giữa Minh và Linh. |
| Link / ảnh / frame | Prototype: [`./prototype/index.html`](./prototype/index.html); ảnh: [`prototype-3-omegle-tested.png`](./prototype/screenshots/prototype-3-omegle-tested.png) |

---

## 10. Bảng So Sánh Trade-off

| Tiêu chí | A - Wizard of Oz | B - Human Partner Pool | C - Omegle for English |
|---|---|---|---|
| Nhanh hơn current approach ở đâu? | Không cần build AI thật; chỉ cần chat interface và người vận hành. | Không cần AI hoặc app; chỉ cần form và vận hành ghép cặp. | Không cần backend phức tạp; có thể ghép cặp thủ công bằng Discord/Sheet. |
| Rẻ hơn current approach ở đâu? | Rẻ hơn về AI/backend, nhưng tốn công vận hành thủ công. | Rẻ nhất về công nghệ, nhưng tốn công điều phối người thật. | Rẻ hơn app hoàn chỉnh, nhưng cần đủ người online để test. |
| Gần với hành vi thật tới đâu? | Gần với trải nghiệm AI partner nếu giao diện đủ giống chatbot. | Gần với nhu cầu luyện với người thật, chưa test AI. | Gần với hành vi tìm partner đúng lúc. |
| Học được điều gì rõ nhất? | Học sinh có dùng một partner luôn sẵn sàng không. | Học sinh có thật sự muốn luyện giao tiếp với người khác không. | Rào cản lớn có phải là khó tìm người đúng thời điểm không. |
| Giới hạn lớn nhất | Người vận hành phía sau có thể làm trải nghiệm tốt hơn AI thật. | Không kiểm tra việc chấp nhận AI thay người thật. | Cần mật độ người dùng đủ lớn; nếu ít người, match fail có thể làm sai lệch kết quả. |

### Chốt nhanh

- **Cách thuyết phục nhất khi chia sẻ nội bộ:** Wizard of Oz, vì nó trực tiếp cho thấy trải nghiệm "luôn có người/AI phản hồi" và kiểm tra được người học có tiếp tục luyện khi nhận phản hồi ngay không.
- **Cách dễ bị nhóm phản biện nhất:** Wizard of Oz, vì người thật đứng sau có thể tạo phản hồi tốt hơn AI thật; cần nói rõ đây là test desirability/behavior, chưa phải test technical feasibility của AI.

---

## 11. Cách Diễn Giải Kết Quả

### Trường hợp A - Omegle thành công

Người dùng thích luyện với người thật.

Feedback có thể là:

```text
Em thích được nói chuyện với người thật.
Em thích kết bạn.
```

Insight:

```text
Core Value = Human Connection
```

Khi đó sản phẩm nên nghiêng về Community hoặc Social Learning hơn là AI.

### Trường hợp B - Omegle thành công nhưng gặp vấn đề vận hành

Feedback có thể là:

```text
Khó tìm người online.
Chờ match lâu.
Người kia bỏ giữa chừng.
```

Insight:

```text
Core Value = Practice Opportunity
```

Khi đó AI là lời giải hợp lý vì có thể thay thế những hạn chế của người thật.

### Trường hợp C - Wizard of Oz thành công

Người dùng không quan tâm phía sau là AI hay người.

Feedback có thể là:

```text
Em chỉ cần có người phản hồi.
Em muốn luyện bất cứ lúc nào.
```

Insight:

```text
Practice > Human Interaction
```

Đây là tín hiệu rất mạnh cho hướng AI Speaking Partner.

### Trường hợp D - Người dùng thích AI hơn người thật

Feedback có thể là:

```text
Em ngại nói sai.
Em sợ bị đánh giá.
Em không muốn bật camera.
```

Insight:

```text
Core Value = Safe Practice Environment
```

AI có lợi thế vì:

- Không phán xét
- Không gây áp lực xã hội
- Có thể luyện tập không giới hạn

---

## 12. Chuẩn Bị Chia Sẻ Nội Bộ Với Nhóm 3 Người

Phần này dùng cho buổi trao đổi nhanh giữa 3 thành viên trong nhóm, không phải phần đứng thuyết trình chính trước lớp. Mục tiêu là giúp cả nhóm thống nhất hypothesis, bằng chứng từ prototype và điểm cần phản biện trước khi chọn hướng tiếp theo.

| Phần | Thời lượng gợi ý | Nội dung trao đổi với nhóm |
|---|---:|---|
| 1 | 20-30s | Nhắc lại JTBD: học sinh cấp 2 cần cơ hội luyện giao tiếp đúng lúc, ít áp lực, không bị đánh giá. |
| 2 | 20-30s | Chốt hypothesis đang test: nếu có partner luôn sẵn sàng, học sinh sẽ luyện thường xuyên hơn. |
| 3 | 30-45s | Nêu current approach: nếu build AI speaking partner hoàn chỉnh ngay thì tốn nhiều UI, AI logic, prompt, feedback và tracking trước khi biết nhu cầu có thật không. |
| 4 | 90s | Cùng nhóm đi qua 3 prototype đã test: Wizard of Oz, Human Partner Pool, Omegle for English. |
| 5 | 30-45s | So sánh trade-off: Wizard of Oz test desirability mạnh; Partner Pool test nhu cầu human connection; Omegle test pain thiếu người luyện đúng lúc. |
| 6 | 20-30s | Đề xuất điểm nhóm cần thống nhất: nên ưu tiên hướng AI partner, community partner, hay hybrid. |

### Chuẩn bị trước khi chia sẻ nội bộ

| Câu hỏi | Nội dung |
|---|---|
| Bạn sẽ mở link / frame nào khi trao đổi với nhóm? | [`./prototype/index.html`](./prototype/index.html), bắt đầu từ sidebar để lần lượt mở Wizard of Oz, Partner Pool, Omegle English. |
| Bạn muốn nhóm phản biện mạnh nhất vào chỗ nào? | Prototype nào test đúng hypothesis mạnh nhất: học sinh cần partner luôn sẵn sàng, hay thật ra cần human connection/community? Ngoài ra, Wizard-of-Oz có đang overestimate chất lượng AI vì người thật trả lời phía sau không? |
| Nếu chỉ có 30 giây để mở đầu với nhóm, bạn sẽ nói gì? | Mình đã chạy thử 3 prototype để kiểm tra cùng một hypothesis: học sinh cấp 2 có cần một đối tác luyện tiếng Anh luôn sẵn sàng hay không. Kết quả cho thấy Wizard of Oz test tốt mong muốn có phản hồi ngay, Partner Pool kiểm tra nhu cầu luyện với người thật, còn Omegle kiểm tra pain thiếu người luyện đúng thời điểm. |

### Câu hỏi muốn nhóm phản biện

1. Trong 3 prototype, cách nào chứng minh mạnh nhất rằng pain thật là thiếu đối tác luyện tập đúng thời điểm?
2. Nếu học sinh thích Human Partner Pool hơn Wizard of Oz, nhóm nên pivot sang community/social learning hay vẫn giữ hướng AI speaking partner?

---

## 13. Ghi Nhận Sau Khi Chia Sẻ Nội Bộ

| Câu hỏi | Nội dung |
|---|---|
| Phản biện quan trọng nhất vừa nhận là gì? | Nhóm cần phân biệt rõ học sinh thích “có phản hồi ngay” vì sự tiện lợi của AI hay vì cảm giác an toàn khi không bị người thật đánh giá. Nếu không tách rõ hai động lực này, nhóm có thể chọn sai hướng sản phẩm. |
| Trong 3 cách test, cách nào bị hỏi nhiều nhất? | Wizard of Oz bị hỏi nhiều nhất, vì phản hồi do người thật đứng sau có thể tốt hơn AI thật. Nhóm cần nói rõ đây là prototype để test desirability và hành vi luyện tập, chưa phải test năng lực kỹ thuật của AI. |
| Cần chỉnh gì trên board / artifact? | Cần làm rõ mỗi prototype test phần nào của hypothesis, thêm một dòng metric kỳ vọng cho từng prototype, và đặt 3 screenshot cạnh nhau để nhóm dễ so sánh. |
| Điều gì muốn giữ nguyên sau phản biện? | Giữ hypothesis trung tâm là “partner luyện tập luôn sẵn sàng”, giữ 3 hướng test rẻ hơn thay vì build full app ngay, và giữ Wizard of Oz làm prototype chính để kiểm tra nhu cầu phản hồi tức thì. |

---

## 14. Kết Quả Tự Chạy Và Kiểm Tra Prototype

| Prototype | Trạng thái tự kiểm tra | Bằng chứng / metric quan sát được | Artifact dùng trong tài liệu |
|---|---|---|---|
| A - Wizard of Oz Chat | Đã chạy được. Đã nhập câu từ phía học sinh, gửi quick reply từ phía operator/AI Coach và bấm Like feedback. | Metrics hiển thị: `3 Messages`, `1 Feedback`, `1 Minutes`. | [`prototype-1-wizard-of-oz-tested.png`](./prototype/screenshots/prototype-1-wizard-of-oz-tested.png) |
| B - Human Partner Pool | Đã chạy được. Đã điền form cho 2 học sinh, tạo match và đánh dấu buổi luyện completed. | Metrics hiển thị: `2 Signups`, `1 Matches`, `1 Completed`. | [`prototype-2-partner-pool-tested.png`](./prototype/screenshots/prototype-2-partner-pool-tested.png) |
| C - Omegle for English | Đã chạy được. Đã bấm Find Partner ở 2 phía, hệ thống chuyển sang matched và gửi được tin nhắn qua lại. | Metrics hiển thị: `0 Queue`, `1 Matched`, `2 Messages`. | [`prototype-3-omegle-tested.png`](./prototype/screenshots/prototype-3-omegle-tested.png) |

---

## 15. Checklist Trước Khi Nộp

- [x] Tôi đã checkpoint lại `JTBD`
- [x] Tôi đã chọn đúng `1 hypothesis`
- [x] Tôi đã ghi lại `current approach hiện tại của dự án`
- [x] Tôi đã nghĩ ra **ít nhất 3 cách rẻ hơn để test cùng hypothesis đó**
- [x] Tôi đã mô tả artifact cho cả 3 cách
- [x] Tôi đã có bảng so sánh trade-off
- [x] Tôi đã chuẩn bị phần chia sẻ nội bộ với nhóm 3 người
- [x] Tôi đã điền thông tin cá nhân / nhóm
- [x] Tôi đã dán link artifact / ảnh / frame thật
- [x] Tôi đã ghi nhận sau khi chia sẻ nội bộ


