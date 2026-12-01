# Kế hoạch nội dung chuyên mục Giáo dục — Từ dòng lịch sử đến toàn cảnh hệ thống Việt Nam 2026

**Ngày lập:** 27/11/2026  
**Cập nhật:** 01/12/2026 — bổ sung bản đồ toàn hệ thống và chuyên đề thời sự tháng 12/2026  
**Chuyên mục:** `giao-duc` (Giáo dục)  
**Phạm vi mùa đầu:** 24 bài lịch sử / 6 chặng / 12 tuần, cộng **10 bài chuyên đề thời sự** trong tháng 12/2026  
**Nhịp xuất bản:** 2 bài/tuần (Thứ Tư và Chủ nhật); tháng 12/2026 chạy song song hai nhịp — lịch sử và thời sự  
**Tên hiển thị:** **Giáo dục — Từ trường học đến đời sống**

> **Cập nhật 27/11/2026:** bài 1 đã biên soạn và đưa vào `src/content/giao-duc/vi-sao-con-nguoi-bat-dau-lap-truong.md`, chuyên mục `giao-duc` đã khai báo trong `src/data/posts.ts`, xuất hiện trên menu, trang chủ (`CHỌN MỘT LỐI ĐI`, ô 08), trang `/chuyen-muc/giao-duc`, tìm kiếm, RSS và sitemap. `npm run build` thành công. Các bài 2–24 vẫn là dự kiến.

> **Cập nhật 30/11/2026:** đã biên soạn và đưa vào kho **4/24 bài** (chặng 1 hoàn thành). Các bài 2–4 giữ nguyên điểm dừng và câu hỏi mang về như lộ trình, `date` theo lịch gợi ý (06/12, 09/12, 13/12/2026). Mỗi bài có nguồn đối chiếu, ít nhất một liên kết nội bộ tới bài đã có, và tuân thủ cấu trúc 8 phần của kế hoạch. Bước tiếp theo là bài 5 (tu viện châu Âu trung cổ), dự kiến 16/12/2026; trước khi viết cần lập phiếu nguồn riêng theo mục 8.

> Đây là kế hoạch biên soạn. Các bài chưa viết giữ trong `docs/` dạng định hướng; khi hoàn tất được đưa vào `src/content/giao-duc/`.

> **Cấu trúc tài liệu.** Mục 1–12 là **Phần A — dòng lịch sử 24 bài**. Mục 13–20 là **Phần B — toàn cảnh hệ thống giáo dục Việt Nam 2026 và mười bài chuyên đề thời sự**, lập ngày 01/12/2026. Hai phần dùng chung giọng viết, cấu trúc bài và quy trình kiểm nguồn; khác nhau ở điểm dừng: Phần A dừng ở một mốc lịch sử, Phần B dừng ở một văn bản, một sự kiện hoặc một con số đang có hiệu lực.

## 1. Mục tiêu và phạm vi

Xây dựng một chuỗi bài tổng quát về **các vấn đề của giáo dục được nhìn theo dòng lịch sử thế giới**: vì sao con người lập trường, ai được phép học, người thầy được hiểu ra sao, nhà trường ra đời và thay đổi thế nào, và vì sao những câu hỏi cũ vẫn còn sống trong lớp học hôm nay.

Chuỗi không phải là giáo trình lịch sử giáo dục, cũng không nhằm liệt kê mốc năm sinh – năm mất của từng nhà tư tưởng. Mỗi bài đi từ một câu hỏi gần gũi của người đọc hiện đại, dừng lại ở một khoảnh khắc hoặc một ý niệm trong lịch sử, rồi trở về đời sống với một câu hỏi có thể mang theo.

Mùa đầu gồm **24 bài**, chia thành **6 chặng**: cổ đại, trung cổ, phục hưng – khai sáng, thế kỷ 19, thế kỷ 20 và đương đại. Người đọc có thể bắt đầu từ bất kỳ bài nào; khi đọc theo thứ tự, các bài tạo thành một mạch chuyển từ "học để sống" đến "học để cùng sống".

Từ 01/12/2026, tài liệu có thêm **Phần B** (mục 13–20): bản đồ năm tầng của hệ thống giáo dục Việt Nam, tám trụ cột vấn đề đang nổi lên trong năm 2026, và mười bài chuyên đề thời sự xuất bản trong tháng 12/2026. Phần B không thay đổi 24 bài của Phần A; hai phần chạy song song và liên kết chéo với nhau, để một bài về Bologna thế kỷ XII có thể được đọc cạnh một bài về học phí đại học năm 2026.

## 2. Về việc mở chuyên mục mới

Các tài liệu hiện hành (`AGENTS.md`, `docs/TAO-BAI-VIET.md`, `src/data/posts.ts`) ghi nhận **6 chuyên mục cố định**. Chuyên mục Giáo dục là một mở rộng có chủ đích theo yêu cầu biên tập. Trước khi đăng bài đầu tiên, cần hoàn tất:

1. Thêm vào `src/data/posts.ts` một dòng:
   `{ slug: 'giao-duc', name: 'Giáo dục', description: 'Nhìn lại việc học và dạy qua dòng lịch sử thế giới, để hiểu lớp học hôm nay rõ hơn.' }`
2. Tạo thư mục `src/content/giao-duc/` để lưu bài.
3. **Không cần sửa `src/content.config.ts`**: loader `glob` đã nhận mọi tệp `.md` trong `src/content`.
4. Sau khi thêm vào `posts.ts`, chuyên mục tự xuất hiện trên thanh điều hướng của `SiteHeader`, tự có trang `/chuyen-muc/giao-duc` (do `getStaticPaths()` tạo), tự nằm trong ô tìm kiếm, RSS, sitemap và trang chủ theo cơ chế hiện có của blog.
5. Cập nhật `docs/TAO-BAI-VIET.md` để danh sách 6 chuyên mục thành 7; nếu giữ nguyên văn bản "6 chuyên mục cố định" trong `AGENTS.md`, cần ghi chú rõ đây là chuyên mục thứ bảy được thêm theo kế hoạch này.
6. Mọi trang công khai mới (nếu có) đều dùng `BaseLayout` để bảo đảm header, footer và nút về đầu trang nhất quán. Kế hoạch này chưa dự kiến trang lộ trình riêng; nếu sau này cần sơ đồ 24 bài, lập kế hoạch riêng như trường hợp `/trang-tu`.

## 3. Đối tượng đọc và giọng viết

**Đối tượng:** giáo viên, phụ huynh, người đang học hoặc tự học, và độc giả quan tâm đến vì sao nhà trường lại như hiện nay. Không giả định người đọc có kiến thức chuyên ngành lịch sử giáo dục.

**Giọng viết:** điềm tĩnh, cụ thể, có người và có việc. Tiêu đề gợi một câu hỏi hoặc một lợi ích, không giật tít. Một bài giữ một ý chính; không biến lịch sử thành bài giảng, cũng không dùng quá khứ để kết án hiện tại. Tránh các từ tuyệt đối như "duy nhất", "chắc chắn", "luôn luôn"; không hứa hẹn thay đổi đời người.

## 4. Nguyên tắc biên tập riêng của chuyên mục

- **Đi từ hiện tại đến quá khứ, rồi trở lại hiện tại.** Mở bài bằng một tình huống lớp học, gia đình hoặc công việc; không mở bằng danh sách năm tháng.
- **Phân biệt tư tưởng với bằng chứng.** Khi kể về Socrates hay Khổng Tử, nói rõ đó là tư tưởng được truyền lại qua văn bản, không phải lời ghi âm hay sự kiện được xác minh từng chi tiết.
- **Không chỉ nhìn từ châu Âu.** Các chặng cổ đại và trung cổ luôn có đối trọng từ Trung Hoa, Ấn Độ và thế giới Hồi giáo. Không gộp các truyền thống thành "một lời dạy chung".
- **Không dùng thước đo một thời kỳ để chấm điểm thời kỳ khác.** Nói rõ điều kiện lịch sử (ai được học, học để làm gì, ai trả tiền cho việc học) trước khi nhận xét.
- **Giữ người học ở trung tâm.** Mỗi bài hỏi: điều này ảnh hưởng thế nào đến đứa trẻ, người thầy và người học trưởng thành đang ngồi trước trang viết?
- **Nguồn phải truy ngược được.** Ghi tên văn bản, người dịch/ấn bản (nếu trích), và đường dẫn hoặc số trang. Với tài liệu học thuật hiện đại, chỉ tóm lược và ghi rõ đây là diễn ý của người viết.
- **Tránh trích dài từ bản dịch có bản quyền.** Ưu tiên diễn giải bằng lời của blog; khi trích, dùng đoạn ngắn phục vụ bình luận và nêu nguồn ngay tại bài.

## 5. Cấu trúc một bài chuẩn

1. **Mở cảnh:** 100–150 từ, một người đang học hoặc đang dạy trong một tình huống cụ thể.
2. **Câu hỏi lịch sử:** một câu dẫn từ cảnh ấy sang vấn đề được xét trong bài.
3. **Dừng lại tại một mốc hoặc ý niệm:** kể lại bằng lời người viết, nêu thời kỳ, địa điểm và nguồn nền; chỉ đưa chi tiết thật sự cần phân tích.
4. **Đọc kỹ 2–3 ý:** giải thích thuật ngữ lần đầu xuất hiện (paideia, scribal school, madrasa, tự nhiên, trực quan, vùng phát triển gần…).
5. **Trở về lớp học hôm nay:** một liên hệ cụ thể, có thể là lớp học, gia đình hoặc nơi làm việc; phân biệt rõ đâu là lịch sử, đâu là đề xuất của người viết.
6. **Giới hạn cần lưu ý:** điều không nên suy diễn từ ví dụ lịch sử (ví dụ: không đồng nhất "để trẻ tự do" của Rousseau với việc không hướng dẫn).
7. **Câu hỏi mang theo:** 1–2 câu, có thể kèm một việc quan sát nhỏ, không bắt buộc bài nào cũng có bài tập.
8. **Nguồn và đường đọc tiếp:** văn bản/ấn bản đối chiếu, liên kết tới bài đã có trong chuyên mục hoặc các chuyên mục Đạo & đời, Phật giáo khi thật sự liên quan.

**Độ dài gợi ý:** 900–1.300 từ/bài. Bài mở đầu (bài 1) và bài tổng kết (bài 24) có thể ngắn hơn, khoảng 700–1.000 từ.

## 6. Lộ trình 24 bài

Tiêu đề và câu hỏi dưới đây là định hướng biên tập, có thể chỉnh khi viết nhưng giữ nguyên chặng và ý chính. Mỗi chặng 4 bài; bài 1 làm cửa vào chuỗi, bài 24 khép chuỗi.

### Chặng 1 — Khởi đầu: học để sống và để thành người (bài 1–4)

| Bài | Tiêu đề dự kiến | Điểm dừng lịch sử | Câu hỏi mang về |
|---:|---|---|---|
| 1 | Vì sao con người bắt đầu lập trường? | Trường văn thư ở Lưỡng Hà và Ai Cập cổ đại; chữ viết, sổ đất sét và nghề thầy tế | Khi mình dạy một người khác, mình đang truyền điều gì ngoài thông tin? |
| 2 | Paideia: người Hy Lạp cổ đại muốn đứa trẻ thành ai? | Socrates, Plato, Aristotle; Academy và Lyceum | Thành công mà mình đang hướng cho con mình được đo bằng gì? |
| 3 | Khổng Tử, Mạnh Tử: học để thành người, không chỉ để làm quan | Luận Ngữ, Mạnh Tử; giáo dục Nho học trong bối cảnh loạn lạc | Mình đang học để biết thêm, hay để được công nhận? |
| 4 | Ngồi dưới chân thầy: học bằng sống cùng người biết | Truyền thống guru–śiṣya và các trung tâm tu học Phật giáo ở Ấn Độ | Điều gì chỉ có thể học được khi ở bên một người giỏi, không phải chỉ đọc về họ? |

### Chặng 2 — Trung cổ: giữ tri thức trong khuôn đức tin (bài 5–8)

| Bài | Tiêu đề dự kiến | Điểm dừng lịch sử | Câu hỏi mang về |
|---:|---|---|---|
| 5 | Khi trường học là nơi giữ lửa | Tu viện châu Âu trung cổ; chép sách, latin và kỷ luật ngày giờ | Điều gì trong lịch hôm nay đang giữ mình khỏi rơi rạc? |
| 6 | Nhà thông thái và câu hỏi được phép hỏi | Bayt al-Hikma, Al-Azhar; dịch thuật và học vòng tròn trong thế giới Hồi giáo | Mình có đang đặt câu hỏi trước khi tìm câu trả lời không? |
| 7 | Bologna, Oxford: thầy trò tự quản và tấm bằng đầu tiên | Đại học trung cổ; guild giảng viên, sinh viên và bằng cấp | Bằng cấp đang đo năng lực hay đang đo thời gian ngồi học? |
| 8 | Học nghề, học trong bếp và trong nhà | Truyền nghề, học việc và giáo dục gia đình thời trung cổ | Kỹ năng nào mình đang có mà không nhớ từng được "dạy" lúc nào? |

### Chặng 3 — Phục hưng đến khai sáng: cá nhân và quốc gia (bài 9–12)

| Bài | Tiêu đề dự kiến | Điểm dừng lịch sử | Câu hỏi mang về |
|---:|---|---|---|
| 9 | Học lại tiếng người, không chỉ tiếng Latin | Phục hưng; Erasmus, Montaigne và ngôn ngữ bản địa | Mình có đang dùng ngôn ngữ của người khác để nghĩ về đời mình? |
| 10 | Khi đọc sách trở thành việc của mọi người | Cải cách tôn giáo, Luther và các trường dạy đọc phổ thông | Việc phổ biến tri thức mang theo trách nhiệm gì? |
| 11 | Comenius và giấc mộng dạy tất cả mọi người | *Didactica Magna*; sách in, hình ảnh và lớp học cho trẻ nhỏ | Mình đang dạy cho người trước mặt hay cho một "học sinh lý tưởng"? |
| 12 | Để trẻ lớn theo tự nhiên — và cái giá của tự do | Rousseau, *Émile*; giáo dục tự nhiên và giới hạn của nó | "Tự do" trong học tập cần có những giới hạn nào để không thành bỏ mặc? |

### Chặng 4 — Thế kỷ 19: nhà trường của quốc gia và công dân (bài 13–16)

| Bài | Tiêu đề dự kiến | Điểm dừng lịch sử | Câu hỏi mang về |
|---:|---|---|---|
| 13 | Trực quan, vui chơi và cái mầm non đầu tiên | Pestalozzi, Froebel; Kindergarten và đồ chơi giáo dục | Trẻ học bằng tay và bằng chơi ở chỗ nào trong ngày của mình? |
| 14 | Mô hình Phổ: trường bắt buộc, đồng nhất và cái được của nó | Cải cách giáo dục Phổ; phổ thông, kỷ luật, giáo viên được đào tạo | Mình đang giữ điều gì tốt từ kỷ luật mà không cần giữ sự cứng nhắc? |
| 15 | Kiến thức nào đáng học nhất? | Spencer và cuộc tranh luận kinh điển – khoa học trong thế kỷ 19 | Nếu chỉ dạy được một điều trong tuần này, mình chọn điều gì? |
| 16 | Môi trường chuẩn bị và đứa trẻ tự chọn | Montessori; đầu thế kỷ XX, nhưng bắt nguồn từ câu hỏi thế kỷ XIX về trẻ nhỏ | Mình đang sửa trẻ hay đang sửa chỗ trẻ ngồi? |

### Chặng 5 — Thế kỷ 20: học bằng làm, giải phóng và công bằng (bài 17–20)

| Bài | Tiêu đề dự kiến | Điểm dừng lịch sử | Câu hỏi mang về |
|---:|---|---|---|
| 17 | Học bằng làm: Dewey và trường học như xã hội nhỏ | John Dewey, Laboratory School ở Chicago; *Experience and Education* | Điều mình học hôm nay có chỗ nào được áp dụng ngay không? |
| 18 | Trẻ tự dựng hiểu biết; thầy là người nâng đỡ | Piaget và Vygotsky; kiến tạo và vùng phát triển gần | Mình đang giải thích thay người học, hay đang tạo chỗ cho họ tự hiểu? |
| 19 | Đừng "gửi" tri thức vào đầu người học | Paulo Freire, *Pedagogy of the Oppressed*; giáo dục đối thoại | Trong cuộc trò chuyện hôm nay, ai đang chỉ được nghe? |
| 20 | Ai được ngồi vào bàn học? | Phong trào dân quyền, *Brown v. Board of Education*; giáo dục nữ và bất bình đẳng tiếp cận | Cơ hội học tập ở nơi mình đang sống đang mở cho ai, khép với ai? |

### Chặng 6 — Đương đại: kế thừa và câu hỏi mới (bài 21–24)

| Bài | Tiêu đề dự kiến | Điểm dừng lịch sử | Câu hỏi mang về |
|---:|---|---|---|
| 21 | Học suốt đời: khi trường học không còn là một giai đoạn | UNESCO và báo cáo Faure, *Learning to Be*; Knowles và giáo dục người lớn | Việc tự học của mình đang có chỗ trong lịch hay chỉ là phần dư? |
| 22 | Điểm số đo được gì, bỏ sót gì | Từ bài kiểm tra truyền thống đến đánh giá năng lực và phản hồi | Điều gì mình giỏi mà không bao giờ xuất hiện trên bảng điểm? |
| 23 | Màn hình, MOOC và trí tuệ nhân tạo | Giáo dục mở, học trực tuyến và trợ lý AI trong lớp học | Khi câu trả lời ở ngay đầu ngón tay, mình còn cần người thầy để làm gì? |
| 24 | Mang câu hỏi lịch sử trở lại lớp học hôm nay | Tổng kết chuỗi; nối bài 1–23 | Trong các câu hỏi đã đi qua, câu nào vẫn đang chờ mình trả lời bằng việc làm? |

Các bài 13 và 16 cùng xoay quanh trẻ nhỏ nhưng khác điểm nhấn: bài 13 nói về trực quan và vui chơi, bài 16 nói về môi trường và quyền tự chọn. Các bài 18 và 19 cùng bàn về vai trò người thầy nhưng khác phạm vi: một bên là nhận thức, một bên là quyền và đối thoại. Khi biên soạn, ghi rõ đoạn/ý đang dùng để tránh lặp ví dụ.

## 7. Nhịp xuất bản và lịch gợi ý

Hai bài mỗi tuần, vào Thứ Tư và Chủ nhật. Ngày dưới đây là lịch nội dung; ngày đăng thực tế ghi trong frontmatter `date` của từng bài. Bản thảo hoàn chỉnh nên có trước ngày đăng ít nhất 7 ngày.

| Tuần | Bài | Ngày đăng gợi ý | Trọng tâm |
|---:|---|---|---|
| 1 | 1–2 | 02/12, 06/12/2026 | Vì sao lập trường; paideia |
| 2 | 3–4 | 09/12, 13/12 | Khổng Tử; học bên thầy |
| 3 | 5–6 | 16/12, 20/12 | Tu viện; nhà thông thái |
| 4 | 7–8 | 23/12, 27/12 | Đại học trung cổ; học nghề |
| 5 | 9–10 | 30/12/2026, 03/01/2027 | Tiếng bản địa; dạy đọc cho mọi người |
| 6 | 11–12 | 06/01, 10/01/2027 | Comenius; Rousseau |
| 7 | 13–14 | 13/01, 17/01 | Pestalozzi, Froebel; mô hình Phổ |
| 8 | 15–16 | 20/01, 24/01 | Spencer; Montessori |
| 9 | 17–18 | 27/01, 31/01 | Dewey; Piaget–Vygotsky |
| 10 | 19–20 | 03/02, 07/02/2027 | Freire; ai được ngồi vào bàn học |
| 11 | 21–22 | 10/02, 14/02 | Học suốt đời; đánh giá |
| 12 | 23–24 | 17/02, 21/02 | AI và màn hình; tổng kết |

Tuần 10 trùng dịp Tết; có thể dời hai bài sang tuần 9 hoặc giữ nguyên nếu bản thảo đã sẵn. Không đăng bài chưa kiểm nguồn chỉ để giữ nhịp.

Bảng trên là lịch của **Phần A**. Tháng 12/2026 có thêm **nhịp B** — mười bài chuyên đề thời sự xen vào các ngày Thứ Ba, Thứ Năm, Thứ Bảy; lịch đầy đủ đến 31/12 ở mục 17.

## 8. Nguồn và kiểm chứng

**Nguồn nền nên dùng khi lập dàn ý:**

- **Lịch sử giáo dục nói chung:** Encyclopaedia Britannica (mục *education, history of*), Stanford Encyclopedia of Philosophy (các mục Socrates, Plato, Aristotle, Rousseau, Dewey, Freire, Piaget, Vygotsky).
- **Văn bản cổ:** *Luận Ngữ*, *Mạnh Tử*; Plato (*Protagoras*, *Republic*), Aristotle (*Politics*); Comenius (*Didactica Magna*); Rousseau (*Émile*). Đối chiếu bản dịch đã chọn và ghi rõ dịch giả khi trích.
- **Hiện đại:** Dewey (*Experience and Education*), Freire (*Pedagogy of the Oppressed*), Montessori (*The Montessori Method*), báo cáo UNESCO (*Learning to Be*, 1972) và các văn bản về *Brown v. Board of Education*. Với tác phẩm còn bản quyền chỉ tóm lược, không sao chép nguyên đoạn dài.
- **Liên hệ Việt Nam:** khi nhắc đến giáo dục Việt Nam, dùng tư liệu có nguồn rõ ràng (văn bản pháp quy, công trình nghiên cứu); không kể giai thoại về thầy cô như sự kiện đã xác minh.

**Phiếu nguồn cho mỗi bài cần có:** tên văn bản/mốc, thời kỳ, nguồn tra cứu (đường dẫn hoặc số trang), người dịch hoặc ấn bản nếu trích, và một dòng ghi điều còn có thể hiểu khác. Lưu phiếu riêng trong `docs/` như cách làm của loạt Trang Tử.

## 9. Quy trình sản xuất

| Mốc | Việc cần làm | Kết quả |
|---|---|---|
| Trước 2 tuần | Chốt một cặp bài, lập phiếu nguồn, viết dàn ý | 2 dàn ý có nguồn |
| Trước 1 tuần | Viết bản nháp đầy đủ, tự rà trùng lặp | 2 bản nháp |
| Trước 2 ngày | Biên tập, kiểm nguồn, thêm liên kết nội bộ, đặt metadata | 2 bài sẵn sàng |
| Ngày đăng | Tạo tệp trong `src/content/giao-duc/`, chạy `npm run build` | Bài lên site |
| Sau 1 ngày | Đọc lại trên giao diện thật, sửa chính tả và liên kết | Bản ổn định |

Nhịp làm việc nên có vùng đệm 7 ngày: chốt và viết trước tuần kế tiếp. Sau bài 12 và bài 18, dừng rà soát một lần để loại bỏ ví dụ và kết luận lặp giữa các chặng.

## 10. Checklist trước khi đăng

- [ ] Frontmatter đủ `title`, `excerpt`, `date`, `category: "giao-duc"`, `tags`.
- [ ] Slug chữ thường, không dấu, gạch ngang; kiểm tra không trùng bài đã có.
- [ ] Bài mở bằng tình huống cụ thể, không phải danh sách năm tháng.
- [ ] Mỗi bài một ý chính; có ít nhất một liên hệ rõ với lớp học hoặc đời sống người đọc.
- [ ] Phân biệt rõ lời văn bản lịch sử với lời bình luận của người viết.
- [ ] Có nguồn truy ngược được; trích ngắn và ghi bản dịch/đường dẫn nếu có trích.
- [ ] Có câu hỏi hoặc việc quan sát để mang theo; không hứa hẹn kết quả tuyệt đối.
- [ ] Có ít nhất một liên kết nội bộ tới bài đã tồn tại; không liên kết tới bài chưa build.
- [ ] `npm run build` thành công; bài xuất hiện trên `/chuyen-muc/giao-duc`, trang chủ, tìm kiếm, `/rss.xml` và sitemap.

## 11. Theo dõi tiến độ

Dùng bốn trạng thái cho mỗi vị trí: `Chưa viết` → `Có dàn ý và nguồn` → `Có bản nháp` → `Đã biên tập và build`.

| Chặng | Số bài | Mục tiêu hoàn thành |
|---|---:|---|
| 1 (bài 1–4) | 4 | Trước 01/12/2026 |
| 2 (bài 5–8) | 4 | Trước 15/12/2026 |
| 3 (bài 9–12) | 4 | Trước 29/12/2026 |
| 4 (bài 13–16) | 4 | Trước 12/01/2027 |
| 5 (bài 17–20) | 4 | Trước 26/01/2027 |
| 6 (bài 21–24) | 4 | Trước 09/02/2027 |

Nếu tiến độ chậm, rút độ dài bài trước, nhưng không bỏ bước kiểm nguồn và rà trùng lặp.

## 12. Tiêu chí hoàn thành Phần A

- Đủ 24 bài, đúng 4 bài cho mỗi chặng; bài 24 khép được mạch từ bài 1.
- 100% bài có metadata hợp lệ, nguồn truy ngược được và ít nhất một liên kết nội bộ.
- Không có bài trùng tiêu đề, trùng ý chính hoặc trùng slug với nội dung đã xuất bản.
- Chuyên mục `giao-duc` đã được khai báo trong `posts.ts` và hiển thị đầy đủ trên điều hướng, trang chuyên mục, tìm kiếm, RSS và sitemap.
- `npm run build` thành công, không có liên kết nội bộ hỏng.

Tiêu chí cho Phần B nằm ở checklist mục 18 và bảng tiến độ mục 20.

## 13. Vì sao có thêm tầng thời sự

Mục 1–12 là **Phần A**: một dòng lịch sử tư tưởng, 24 bài, đi từ trường văn thư ở Lưỡng Hà đến lớp học có trợ lý AI. Phần A trả lời câu hỏi *vì sao trường học lại như hôm nay*.

Nhưng phần lớn người đọc chuyên mục đang sống trong một năm mà hệ thống giáo dục Việt Nam thay đổi ở tầng cấu trúc, không chỉ ở tầng ý niệm: ba luật sửa đổi có hiệu lực từ 01/01/2026, một đợt sáp nhập mạng lưới trường học, năm đầu thi hành Luật Nhà giáo, các quy định về trí tuệ nhân tạo trong giáo dục đại học, và một cuộc tranh luận chưa ngã ngũ về cách tính điểm tốt nghiệp. Một chuỗi lịch sử thuần túy, dù viết kỹ, vẫn có thể đẹp mà xa.

**Phần B** vì thế bổ sung hai thứ, không thay thế Phần A:

1. **Bản đồ hệ thống** (mục 14–15): hệ thống giáo dục Việt Nam hiện có những tầng nào, mỗi tầng đang được điều chỉnh bởi văn bản nào, và tám trụ cột vấn đề đang nổi lên trong năm 2026.
2. **Mười bài chuyên đề thời sự** (mục 16–20): mỗi bài lấy một văn bản, một sự kiện hoặc một con số đã công bố làm điểm dừng, rồi trở về cùng một câu hỏi — điều này thay đổi gì trong một ngày đi học, một buổi lên lớp, một gia đình đang chọn trường.

Ba nguyên tắc giữ cho tầng thời sự không trôi:

- **Có ngày.** Mỗi bài ghi ngày tra cứu và ngày hiệu lực của văn bản. Con số không có ngày thì không dùng.
- **Không thay thế lịch sử.** Bài thời sự liên kết về ít nhất một bài trong Phần A, để người đọc thấy câu hỏi hôm nay đã từng được hỏi ở đâu đó.
- **Không dự báo.** Chỉ nói điều văn bản đã quy định và điều dữ liệu đã cho thấy; hệ quả nêu ở dạng "có thể", kèm giới hạn của số liệu.

## 14. Bản đồ hệ thống giáo dục Việt Nam 2026

### 14.1. Năm tầng và một vành xuyên tầng

| Tầng | Cấp, bậc học | Văn bản neo | Điều đang thay đổi trong 2026 |
|---|---|---|---|
| 1 | Giáo dục mầm non (nhà trẻ, mẫu giáo; 3 tháng – 6 tuổi) | Luật Giáo dục; phổ cập mẫu giáo 5 tuổi | Sức ép thiếu lớp ở đô thị; chuẩn nghề nghiệp và biên chế giáo viên mầm non |
| 2 | Giáo dục phổ thông (tiểu học 5 năm, THCS 4 năm, THPT 3 năm) | Luật sửa đổi, bổ sung một số điều của Luật Giáo dục — hiệu lực 01/01/2026 | Không cấp bằng tốt nghiệp THCS, xác nhận vào học bạ; một bộ sách giáo khoa dùng chung; sáp nhập điểm trường |
| 3 | Giáo dục nghề nghiệp (sơ cấp, trung cấp, cao đẳng) | Luật Giáo dục nghề nghiệp (sửa đổi) — hiệu lực 01/01/2026 | Phân luồng sau THCS; liên thông với đại học; chuẩn đầu ra theo khung năng lực |
| 4 | Giáo dục đại học (đại học, thạc sĩ, tiến sĩ) | Luật Giáo dục đại học (sửa đổi); Nghị định 238/2025/NĐ-CP | Chấm dứt mô hình Hội đồng trường; tự chủ gắn trách nhiệm giải trình; học phí và chỉ tiêu |
| 5 | Giáo dục thường xuyên, học tập suốt đời | Quyết định 38/2026/QĐ-TTg — Khung cơ cấu hệ thống giáo dục quốc dân | 3.130 trung tâm học tập cộng đồng; dự thảo quy chế chung cho ba loại trung tâm; đề xuất Luật Học tập suốt đời |
| Vành | Giáo dục hòa nhập, giáo dục dân tộc, giáo dục quốc phòng – an ninh | Chỉ thị 14-CT/TW (22/9/2026) | Hơn 7 triệu người khuyết tật, khoảng 2,26 triệu trẻ khuyết tật; tỉ lệ tiếp cận giáo dục hòa nhập còn thấp so với nhu cầu |

**Đọc bảng này thế nào.** Năm tầng không phải năm bậc thang để leo lên; chúng là năm cửa vào cùng một hệ thống, và người học có thể đi qua nhiều cửa trong một đời. Một học sinh hết lớp 9 có thể vào THPT, vào trung cấp nghề, hoặc học tiếp ở trung tâm giáo dục thường xuyên. Một người 40 tuổi có thể quay lại cao đẳng. Điều đáng chú ý trong 2026 là các cửa này đang được nối lại bằng văn bản (liên thông, công nhận tín chỉ, khung trình độ), chứ không chỉ bằng thiện chí.

**Vành xuyên tầng** là phần dễ bị bỏ sót khi nhìn hệ thống từ trên xuống: giáo dục hòa nhập không phải một tầng riêng mà là điều kiện để mọi tầng hoạt động; giáo dục dân tộc quyết định ai đến được trường; giáo dục quốc phòng – an ninh là môn bắt buộc ở nhiều bậc. Khi viết về bất kỳ tầng nào, cần hỏi thêm: tầng ấy đang mở hay đang khép với người khuyết tật, người dân tộc thiểu số, người lớn tuổi đi học lại.

### 14.2. Ba thay đổi khung từ 01/01/2026

1. **Luật sửa đổi, bổ sung một số điều của Luật Giáo dục.** Từ 01/01/2026, học sinh hết lớp 9 không còn nhận bằng tốt nghiệp THCS mà được xác nhận vào học bạ; một bộ sách giáo khoa dùng chung được áp dụng. Đây là thay đổi nhỏ về giấy tờ nhưng lớn về cách hệ thống ghi nhận một chặng học.
2. **Luật Giáo dục đại học (sửa đổi).** Mô hình Hội đồng trường chấm dứt; tự chủ đi kèm trách nhiệm giải trình. Cùng với Nghị định 238/2025/NĐ-CP, khung này quyết định trường đại học lấy tiền từ đâu và báo cáo cho ai.
3. **Luật Giáo dục nghề nghiệp (sửa đổi), cùng hai nghị quyết** về cơ chế đặc thù và Chương trình mục tiêu quốc gia về giáo dục 2026–2035. Đây là phần khung cho phân luồng và cho hạ tầng giáo dục những năm tới.

Ngoài ba luật, **Quyết định 38/2026/QĐ-TTg** (ban hành 23/7/2026, hiệu lực 07/9/2026) quy định Khung cơ cấu hệ thống giáo dục quốc dân — tấm bản đồ pháp lý để đọc năm tầng ở mục 14.1. Khi có văn bản mới thay thế, cập nhật mục này trước, rồi mới sửa các bài đã đăng.

## 15. Tám trụ cột vấn đề

Tám trụ cột dưới đây là cách gom các sự kiện rời rạc của năm 2026 thành câu hỏi có thể viết. Mỗi bài thời sự chọn **một** trụ cột chính; các trụ cột khác chỉ nhắc, không triển khai, để bài không thành báo cáo tổng hợp.

| # | Trụ cột | Câu hỏi cốt lõi | Dữ kiện neo (2026) |
|---:|---|---|---|
| 1 | Quản trị và mạng lưới trường học | Sáp nhập để làm gì, và ai được lợi? | Giảm ít nhất 30% đầu mối so với 01/7/2025, hoàn thành trước 30/8/2026; đánh giá giai đoạn 1 trước 30/12/2026; Đồng Tháp từ 1.075 xuống 375 trường |
| 2 | Tài chính và tự chủ | Học phí đang nuôi trường hay nuôi ngân sách? | Học phí chiếm 68–90% tổng thu của nhiều trường; Nghị định 238/2025/NĐ-CP; công văn 01/11/2026 yêu cầu rà soát, thu tối đa 10 tháng/năm |
| 3 | Đội ngũ nhà giáo | Luật mới thay đổi gì trong một ngày làm việc của thầy cô? | Luật Nhà giáo 73/2025/QH15 hiệu lực 01/01/2026; lương cơ sở 2,53 triệu từ 01/7/2026; phụ cấp ưu đãi nghề 20–80%; Thông tư 93/2026/TT-BGDĐT yêu cầu hoàn thành bổ nhiệm, xếp lương trước 31/12/2026 |
| 4 | Dữ liệu và chuyển đổi số | Dữ liệu đã đủ tin để thay giấy tờ chưa? | 19 triệu học bạ số (98,5%); 11 triệu dữ liệu đồng bộ với VNeID; văn bằng số đạt trên 96%; 23 triệu văn bằng khớp dữ liệu dân cư (hội nghị 06/11/2026) |
| 5 | Thi, đánh giá, tuyển sinh | Một con điểm đang đo năng lực hay đo may mắn? | Học bạ chiếm 50% điểm xét tốt nghiệp THPT; đề xuất "neo" điểm học bạ vào phổ điểm thi (hội thảo 27/11/2026); lo ngại lạm phát điểm |
| 6 | Hướng nghiệp và phân luồng | Học nghề có còn là "đường lui"? | Thông tư 16/2026/TT-BGDĐT (24/3/2026) về hướng nghiệp, phân luồng; khoảng 21% học sinh vào giáo dục nghề nghiệp giai đoạn 2020–2025 |
| 7 | Trí tuệ nhân tạo và liêm chính học thuật | Khi máy viết được, nhà trường dạy gì? | Thông tư 49/2026/TT-BGDĐT (hiệu lực 15/8/2026): khung ứng dụng AI trong đại học, cao đẳng; sáu hành vi vi phạm liêm chính học thuật |
| 8 | Công bằng: hòa nhập, sức khỏe tâm thần, học suốt đời | Hệ thống có chỗ cho người không theo kịp? | Khoảng 1/5 thanh thiếu niên có vấn đề sức khỏe tâm thần (UNICEF); 38,5% trong khảo sát 409 học sinh 12–18 tuổi tại TP.HCM vượt ngưỡng bất ổn; 3.130 trung tâm học tập cộng đồng |

**Cách dùng.** Trước khi viết, đặt bài vào đúng một ô của bảng và viết câu hỏi cốt lõi thành câu hỏi của người đọc, không phải câu hỏi của cơ quan quản lý. Nếu một bài cần hai trụ cột mới đủ ý, tách thành hai bài hoặc bỏ bớt — không gộp, vì gộp là cách nhanh nhất để bài thời sự trở thành bản tin. Riêng **B1 là bài khung**, được phép chạm nhiều trụ cột vì nhiệm vụ của nó là vẽ bản đồ; các bài còn lại giữ đúng một trụ cột.

## 16. Mười bài chuyên đề thời sự tháng 12/2026

Mười bài dưới đây đi kèm 24 bài Phần A, không thay thế vị trí nào. Mỗi bài 1.000–1.400 từ — dài hơn bài lịch sử một chút vì phải chở thêm dữ kiện — cùng cấu trúc tám phần ở mục 5, nhưng phần 3 ("dừng lại tại một mốc") thay bằng "dừng lại ở một văn bản hoặc một sự kiện", và phần 6 ("giới hạn cần lưu ý") bắt buộc nêu giới hạn của số liệu.

| # | Ngày | Tiêu đề làm việc | Trụ cột | Dữ kiện neo |
|---:|---|---|---:|---|
| B1 | 03/12 | Không còn bằng tốt nghiệp THCS: bản đồ hệ thống giáo dục Việt Nam 2026 | 1, 3, 5 (bài khung) | Ba luật có hiệu lực 01/01/2026; Quyết định 38/2026/QĐ-TTg |
| B2 | 05/12 | Sáp nhập trường: khi ngôi trường gần nhà không còn ở đó | 1 | Giảm ít nhất 30% đầu mối; Đồng Tháp 1.075 → 375 trường; Cửa Lò 20 → 10 trường |
| B3 | 10/12 | Học bạ chiếm một nửa: điểm số đang đo gì? | 5 | Học bạ 50%; đề xuất neo điểm vào phổ điểm thi; lo lạm phát điểm (27/11/2026) |
| B4 | 12/12 | Học bạ số, VNeID và câu hỏi giấy tờ nào còn cần | 4 | 19 triệu học bạ số; 11 triệu dữ liệu đồng bộ VNeID; văn bằng số trên 96% |
| B5 | 15/12 | Học phí và tự chủ: trường đại học sống bằng gì? | 2 | Học phí 68–90% tổng thu; Nghị định 238/2025/NĐ-CP; công văn 01/11/2026 |
| B6 | 17/12 | Luật Nhà giáo năm đầu: thay đổi đi vào ngày thường | 3 | Lương cơ sở 2,53 triệu; phụ cấp 20–80%; Thông tư 93/2026 xếp lương trước 31/12/2026 |
| B7 | 19/12 | Khi máy viết được bài: AI và liêm chính học thuật | 7 | Thông tư 49/2026/TT-BGDĐT; sáu hành vi vi phạm liêm chính; công văn 7314/BGDĐT-GDĐH (16/10/2026) |
| B8 | 22/12 | Sau lớp 9, đi đâu: phân luồng và nỗi sợ "đường lui" | 6 | Thông tư 16/2026/TT-BGDĐT; khoảng 21% vào giáo dục nghề nghiệp 2020–2025 |
| B9 | 26/12 | Sức khỏe tâm thần học sinh: phòng học có chỗ cho sự im lặng | 8 | UNICEF: khoảng 1/5 thanh thiếu niên; khảo sát 409 học sinh TP.HCM: 38,5% vượt ngưỡng, khoảng 61% chưa từng được hỗ trợ |
| B10 | 29/12 | Hòa nhập và học suốt đời: hai cửa mở của hệ thống | 8 | Chỉ thị 14-CT/TW (22/9/2026); hơn 7 triệu người khuyết tật; 3.130 trung tâm học tập cộng đồng; đề xuất Luật Học tập suốt đời |

### 16.1. Ghi chú cho bốn bài khó nhất

- **B1 — bản đồ hệ thống.** Bài mở đường, dễ thành bài liệt kê. Cách giữ: chọn một tấm bằng làm vật dẫn — từ 01/01/2026, học sinh hết lớp 9 chỉ được xác nhận vào học bạ — rồi đi ngược lên năm tầng để trả lời "một chặng học được ghi nhận bằng gì, và vì sao cách ghi nhận lại quan trọng". Không đưa cả bảng ở mục 14.1 vào bài; chỉ giữ những tầng có liên quan tới tấm bằng.
- **B2 — sáp nhập trường.** Đây là bài dễ gây tranh cãi nhất. Nguyên tắc: nêu văn bản (Công văn 777/TTg-TCCV và 814/TTg-TCCV ngày 20/7/2026; Kế hoạch 1186/KH-BGDĐT ngày 26/6/2026; Công văn 4054/BGDĐT-GDPT ngày 30/6/2026), nêu mốc đánh giá giai đoạn 1 trước 30/12/2026, và nêu cả hai phía: chi phí vận hành giảm, khoảng cách đi học tăng. Không dùng một tỉnh làm đại diện cho cả nước; nếu dùng Đồng Tháp, ghi rõ đó là trường hợp đặc biệt về quy mô.
- **B3 — học bạ 50%.** Phải tách ba lớp: quy định đang áp dụng (học bạ 50%), đề xuất tại hội thảo 27/11/2026 (neo điểm học bạ vào phổ điểm thi), và ý kiến lo lạm phát điểm. Không viết như thể đề xuất đã thành quy định. Phần "giới hạn" cần nói rõ: một đề xuất tại hội thảo chưa phải là căn cứ pháp lý.
- **B7 — AI và liêm chính.** Tránh hai cực: "AI sẽ thay thầy" và "cấm AI là xong". Bám vào Thông tư 49/2026/TT-BGDĐT: khung cho phép dùng, sáu hành vi bị coi là vi phạm liêm chính, và trách nhiệm của cơ sở đào tạo. Câu hỏi mang về nên ở phía người học: việc gì mình phải tự làm mới còn ý nghĩa.

### 16.2. Liên kết chéo bắt buộc

| Bài Phần B | Liên kết tới Phần A | Vì sao |
|---|---|---|
| B1 | Bài 7 — Bologna, Oxford: tấm bằng đầu tiên | Bằng cấp là một phát minh lịch sử, không phải lẽ tự nhiên |
| B2 | Bài 14 — Mô hình Phổ: trường bắt buộc, đồng nhất | Cùng câu hỏi: đồng nhất để làm gì, và ai trả giá |
| B3 | Bài 22 — Điểm số đo được gì, bỏ sót gì | Đánh giá là vấn đề của mọi thời, không riêng 2026 |
| B4 | Bài 11 — Comenius và giấc mộng dạy tất cả mọi người | Dữ liệu là điều kiện mới của cùng giấc mộng ấy |
| B5 | Bài 20 — Ai được ngồi vào bàn học? | Học phí là cửa chặn hiện đại của câu hỏi tiếp cận |
| B6 | Bài 4 — Ngồi dưới chân thầy | Nghề thầy thay đổi theo thể chế, không chỉ theo lương |
| B7 | Bài 23 — Màn hình, MOOC và trí tuệ nhân tạo | Cùng chủ đề, khác điểm dừng: lịch sử và văn bản đang hiệu lực |
| B8 | Bài 8 — Học nghề, học trong bếp và trong nhà | Học nghề từng là đường chính, không phải đường lui |
| B9 | Bài 18 — Piaget, Vygotsky: trẻ tự dựng hiểu biết | Sức khỏe tâm thần là điều kiện của việc học, không phải phần thêm |
| B10 | Bài 21 — Học suốt đời: khi trường học không còn là một giai đoạn | Từ ý niệm UNESCO đến 3.130 trung tâm học tập cộng đồng |

## 17. Lịch đăng tháng 12/2026 — hai nhịp

Tháng 12 có hai nhịp chạy song song: **nhịp A** (lịch sử, Thứ Tư và Chủ nhật) và **nhịp B** (thời sự, chọn các ngày Thứ Ba, Thứ Năm, Thứ Bảy để không trùng). Bảng dưới là lịch đầy đủ đến 31/12/2026.

| Ngày | Thứ | Nhịp | Bài | Ghi chú |
|---|---|---|---|---|
| 02/12 | Tư | A | 1 — Vì sao con người bắt đầu lập trường? | Đã đăng |
| 03/12 | Năm | B | B1 — Không còn bằng tốt nghiệp THCS | Bài mở đường; xem ghi chú dời lịch bên dưới |
| 05/12 | Bảy | B | B2 — Sáp nhập trường | |
| 06/12 | CN | A | 2 — Paideia | Đã đăng |
| 09/12 | Tư | A | 3 — Khổng Tử, Mạnh Tử | Đã đăng |
| 10/12 | Năm | B | B3 — Học bạ chiếm một nửa | |
| 12/12 | Bảy | B | B4 — Học bạ số, VNeID | |
| 13/12 | CN | A | 4 — Ngồi dưới chân thầy | Đã đăng |
| 15/12 | Ba | B | B5 — Học phí và tự chủ | |
| 16/12 | Tư | A | 5 — Khi trường học là nơi giữ lửa | |
| 17/12 | Năm | B | B6 — Luật Nhà giáo năm đầu | |
| 19/12 | Bảy | B | B7 — AI và liêm chính học thuật | |
| 20/12 | CN | A | 6 — Nhà thông thái và câu hỏi được phép hỏi | |
| 22/12 | Ba | B | B8 — Sau lớp 9, đi đâu | |
| 23/12 | Tư | A | 7 — Bologna, Oxford | |
| 26/12 | Bảy | B | B9 — Sức khỏe tâm thần học sinh | |
| 27/12 | CN | A | 8 — Học nghề, học trong bếp | |
| 29/12 | Ba | B | B10 — Hòa nhập và học suốt đời | Bài khép nhịp B |
| 30/12 | Tư | A | 9 — Học lại tiếng người | |
| 31/12 | Năm | — | Không xếp bài giáo dục mới | Nhường chỗ cho cụm khép năm của kế hoạch tháng 12 |

**Ba ghi chú vận hành.**

1. **Tải biên tập.** Mỗi ngày có nhịp B là một ngày sáu bài trên site (năm luồng của kế hoạch tháng 12 cộng một bài giáo dục). Không cần đăng đúng giờ; chỉ cần không dồn hai bài giáo dục vào cùng một ngày.
2. **Nếu duyệt muộn.** B1 đặt ngày 03/12 chỉ hợp lý nếu phiếu nguồn chốt trong ngày 01/12 và bản nháp xong 02/12. Nếu muộn hơn, dời B1 sang 04/12 và giữ nguyên các bài sau; không dời cả chuỗi, vì sẽ chồng lên các slot lịch sử.
3. **Ngày 31/12 để trống.** Bài tổng kết năm, nếu muốn có, nên là quyết định riêng của tháng 1/2027 và viết sau khi đã thấy phản hồi của mười bài — tránh tổng kết khi chưa đọc hết.

Sau 31/12/2026, nhịp B tạm dừng để nhịp A đi hết chặng 2 và chặng 3. Nếu muốn mở nhịp B cho năm 2027, lập bản bổ sung cho tài liệu này, không sửa lịch đã đăng.

## 18. Quy tắc biên tập cho bài thời sự

Sáu quy tắc dưới đây bổ sung cho mục 4, chỉ áp dụng cho Phần B:

1. **Ghi ngày, không ghi "gần đây".** Mỗi dữ kiện có ngày ban hành, ngày hiệu lực hoặc ngày công bố. Nếu chỉ biết tháng, ghi tháng.
2. **Phân biệt bốn mức độ chắc chắn:** văn bản đã có hiệu lực / văn bản đã ban hành nhưng chưa hiệu lực / dự thảo đang lấy ý kiến / đề xuất tại hội thảo. Không nâng mức này lên mức kia trong câu văn.
3. **Số liệu phải có mẫu và phạm vi.** Khảo sát 409 học sinh tại TP.HCM không đại diện cho học sinh cả nước; tỉ lệ của một tỉnh không phải tỉ lệ quốc gia. Nêu rõ điều này ở phần "giới hạn cần lưu ý".
4. **Không chấm điểm tập thể.** Không dùng số liệu để kết luận một trường, một địa phương hay một nhóm giáo viên "tốt" hay "kém". Mô tả cơ chế, không quy kết con người.
5. **Không dự báo chính sách.** Nếu nêu hệ quả, dùng "có thể", "trong điều kiện hiện tại", và chỉ ra điều gì cần xảy ra để hệ quả đó thành hiện thực.
6. **Cập nhật công khai.** Khi văn bản thay đổi, thêm dòng "Cập nhật ngày…" ở đầu hoặc cuối bài; không sửa lặng lẽ để bài cũ trông như mới.

**Checklist riêng cho bài Phần B:**

- [ ] Có ngày tra cứu và ngày hiệu lực của văn bản chính.
- [ ] Phân biệt rõ quy định đang áp dụng với đề xuất.
- [ ] Có ít nhất một liên kết tới bài Phần A theo bảng 16.2.
- [ ] Phần "giới hạn cần lưu ý" nêu mẫu, phạm vi và điều chưa thể kết luận từ số liệu.
- [ ] Không có câu nào dự báo chắc chắn về chính sách tương lai.
- [ ] Có câu hỏi mang về nằm ở phía người học, phụ huynh hoặc giáo viên — không phải phía cơ quan quản lý.

## 19. Nguồn cho tầng thời sự

Mỗi bài Phần B cần một phiếu nguồn riêng trong `docs/`, theo cách làm của loạt Trang Tử. Phiếu ghi: văn bản, số hiệu, ngày ban hành, ngày hiệu lực, cơ quan ban hành, đường dẫn tra cứu, ngày tra cứu, và một dòng "điều còn có thể hiểu khác".

**Văn bản nền đã dùng trong tài liệu này:**

| Văn bản | Ngày | Dùng cho |
|---|---|---|
| Luật sửa đổi, bổ sung một số điều của Luật Giáo dục | Thông qua 10/12/2025, hiệu lực 01/01/2026 | B1, B3 |
| Luật Giáo dục đại học (sửa đổi) | Thông qua 10/12/2025, hiệu lực 01/01/2026 | B1, B5 |
| Luật Giáo dục nghề nghiệp (sửa đổi) | Thông qua 10/12/2025, hiệu lực 01/01/2026 | B1, B8 |
| Quyết định 38/2026/QĐ-TTg — Khung cơ cấu hệ thống giáo dục quốc dân | 23/7/2026, hiệu lực 07/9/2026 | B1, B10 |
| Nghị định 154/2025/NĐ-CP (thay Nghị định 178) | 2025 | B2 |
| Công văn 777/TTg-TCCV và 814/TTg-TCCV | 20/7/2026 | B2 |
| Kế hoạch 1186/KH-BGDĐT; Công văn 4054/BGDĐT-GDPT | 26/6/2026; 30/6/2026 | B2 |
| Nghị định 238/2025/NĐ-CP | 2025 | B5 |
| Công văn của Bộ GD-ĐT về rà soát học phí, thu tối đa 10 tháng/năm | 01/11/2026 | B5 |
| Luật Nhà giáo 73/2025/QH15 | Hiệu lực 01/01/2026 | B6 |
| Nghị định 161/2026/NĐ-CP (lương cơ sở 2,53 triệu); Nghị định 182/2026/NĐ-CP (phụ cấp ưu đãi nghề) | 2026 | B6 |
| Thông tư 93/2026/TT-BGDĐT | 2026 | B6 |
| Thông tư 49/2026/TT-BGDĐT — khung AI trong giáo dục đại học, cao đẳng | 30/6/2026, hiệu lực 15/8/2026 | B7 |
| Công văn 7314/BGDĐT-GDĐH; Công văn 6020/BGDĐT-KHCNTT | 16/10/2026; 08/9/2026 | B7 |
| Thông tư 16/2026/TT-BGDĐT — hướng nghiệp, phân luồng | 24/3/2026 | B8 |
| Chỉ thị 14-CT/TW về công tác người khuyết tật | 22/9/2026 | B10 |
| Nghị quyết 71-NQ/TW; Kết luận 91/KL/TW | 2026 | B5, B10 |

**Nguồn số liệu:** các hội nghị, hội thảo có công bố chính thức (hội thảo Giáo dục 2026 ngày 27/11/2026; hội nghị chuyển đổi số ngày 06/11/2026; hội thảo 25 năm giáo dục hòa nhập ngày 26/11/2026), báo cáo của UNICEF, và các khảo sát có nêu cỡ mẫu. Với số liệu chỉ xuất hiện trên báo, ghi tên bài và ngày đăng; không dùng số liệu không truy được về nguồn gốc.

## 20. Tiến độ tầng thời sự

Bốn trạng thái như mục 11: `Chưa viết` → `Có phiếu nguồn` → `Có bản nháp` → `Đã biên tập và build`.

| Bài | Ngày đăng | Chốt phiếu nguồn | Bản nháp | Biên tập và build | Trạng thái |
|---|---|---:|---:|---:|---|
| B1 | 03/12 | 01/12 | 02/12 | 02/12 | Chưa viết |
| B2 | 05/12 | 02/12 | 03/12 | 04/12 | Chưa viết |
| B3 | 10/12 | 06/12 | 08/12 | 09/12 | Chưa viết |
| B4 | 12/12 | 08/12 | 10/12 | 11/12 | Chưa viết |
| B5 | 15/12 | 11/12 | 13/12 | 14/12 | Chưa viết |
| B6 | 17/12 | 13/12 | 15/12 | 16/12 | Chưa viết |
| B7 | 19/12 | 15/12 | 17/12 | 18/12 | Chưa viết |
| B8 | 22/12 | 18/12 | 20/12 | 21/12 | Chưa viết |
| B9 | 26/12 | 22/12 | 24/12 | 25/12 | Chưa viết |
| B10 | 29/12 | 25/12 | 27/12 | 28/12 | Chưa viết |

Sau mỗi bài, ghi vào bảng này ngày thực tế và một dòng điều đã học được (ví dụ: "B3 — đề xuất tại hội thảo dễ bị đọc thành quy định; lần sau đặt câu hỏi rõ hơn ngay đoạn mở"). Đây là phần duy nhất của tài liệu được sửa thường xuyên.

## Mẫu frontmatter

```markdown
---
title: "Vì sao con người bắt đầu lập trường?"
excerpt: "Trước khi có lớp học, đã có người ngồi dạy người khác cách ghi nhớ. Điều họ truyền không chỉ là chữ viết."
date: "2026-12-02"
category: "giao-duc"
tags: ["giao-duc", "lich-su-giao-duc"]
---
```

Mẫu cho bài Phần B — thêm một tag thời sự để người đọc lọc được chuỗi chuyên đề:

```markdown
---
title: "Không còn bằng tốt nghiệp THCS: bản đồ hệ thống giáo dục Việt Nam 2026"
excerpt: "Từ 01/01/2026, học sinh hết lớp 9 không còn nhận bằng tốt nghiệp THCS. Một thay đổi nhỏ trong giấy tờ, nhưng là cửa vào để nhìn lại toàn bộ hệ thống."
date: "2026-12-03"
category: "giao-duc"
tags: ["giao-duc", "chinh-sach-giao-duc", "thoi-su-2026"]
---
```
