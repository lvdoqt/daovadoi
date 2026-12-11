# Kế hoạch nội dung chuyên mục Giáo dục — Ba bài mỗi ngày, từ 01/12/2026

**Ngày lập:** 27/11/2026  
**Viết lại:** 05/12/2026  
**Hiệu lực:** 01/12/2026 – 31/12/2026  
**Chuyên mục:** `giao-duc` (Giáo dục)  
**Tên hiển thị:** **Giáo dục — Từ trường học đến đời sống**  
**Nhịp mới:** 3 bài/ngày × 31 ngày = **93 bài** — mỗi ngày đúng một bài lịch sử, một bài hiện đại, một bài thời sự  
**Tổng tải trên site:** 8 bài/ngày (năm luồng của kế hoạch tháng 12 cộng ba bài giáo dục)

> **Thay đổi so với bản trước.** Bản lập 27/11/2026, cập nhật 01/12/2026 chạy hai nhịp: lịch sử hai bài mỗi tuần và thời sự mười bài trong tháng. Bản này thay bằng ba luồng hằng ngày. Không bài nào bị xóa: 24 bài lịch sử cũ được giữ làm xương sống, kéo thành 31 bài bằng bảy bài mới và một bài tổng kết; mười bài thời sự cũ được kéo thành 31 bài; luồng Hiện đại là luồng hoàn toàn mới. Hai bản không chạy song song — bản này thay thế phần lịch của bản cũ từ 01/12/2026.

> **Cần làm ngay (trước 06/12/2026).** Bốn bài lịch sử đã đăng giữ nguyên nội dung nhưng đổi `date` để khớp nhịp mới: bài 1 `02/12 → 01/12`, bài 2 `06/12 → 02/12`, bài 3 `09/12 → 03/12`, bài 4 `13/12 → 04/12`. Đồng thời bổ sung các vị trí 01–05/12 còn trống của hai luồng Hiện đại và Thời sự. Ghi rõ ngày thực tế trong frontmatter; không dời bài cũ sang tháng khác chỉ để "đủ lịch".

> **Cấu trúc tài liệu.** Mục 1–6 là quy tắc chung. Mục 7, 8, 9 là ba bảng lịch của ba luồng. Mục 10–12 là nguồn, quy trình và checklist. Mục 13–16 là tiến độ, tiêu chí và mẫu frontmatter.

## 1. Mục tiêu và phạm vi

Chuyên mục Giáo dục trả lời ba câu hỏi bằng ba nhịp riêng, cùng đi vào một ngày đi học:

1. **Lịch sử** — *vì sao trường học lại như hôm nay?* Đi từ trường văn thư Lưỡng Hà đến lớp học có trợ lý AI, dừng ở một mốc hoặc một văn bản có năm tháng.
2. **Hiện đại** — *cách đang được dùng hôm nay hoạt động ra sao?* Giải thích một ý niệm hoặc một cách làm đang hiện diện trong lớp học, không kể lại tiểu sử của người phát minh ra nó.
3. **Thời sự** — *điều gì vừa đổi trong hệ thống quanh mình?* Dừng ở một văn bản, một con số hoặc một sự kiện có ngày, rồi trở về với người học, giáo viên và phụ huynh.

Ba luồng đọc độc lập. Khi đọc cùng một ngày, người đọc thấy một tam giác: quá khứ giải thích, hiện đại chỉ cách làm, thời sự cho thấy điều đang thay đổi. Khi đọc theo tháng, mỗi luồng tự tạo một mạch riêng.

Phạm vi của bản này chỉ là **tháng 12/2026**. Sau 31/12, lập bản bổ sung cho tháng 1/2027; không sửa lịch đã đăng để "kéo dài cho đủ".

## 2. Chuyên mục và hạ tầng

Chuyên mục `giao-duc` đã có trong `src/data/posts.ts`, thư mục `src/content/giao-duc/` đã tồn tại, và loader `glob` trong `src/content.config.ts` đã nhận mọi tệp `.md`. Không cần sửa ba nơi này khi lập lịch mới.

Mọi bài đều nằm trong Content Collections, tự xuất hiện trên thanh điều hướng, trang `/chuyen-muc/giao-duc`, trang chủ, tìm kiếm, `/rss.xml`, `/sitemap.xml` và `/sitemap`. Mọi trang công khai mới (nếu có) dùng `BaseLayout` để giữ header, footer và nút về đầu trang nhất quán. Kế hoạch này không dự kiến trang lộ trình riêng; nếu sau này cần sơ đồ 31 bài, lập kế hoạch riêng như trường hợp `/trang-tu`.

## 3. Đối tượng và giọng viết

**Đối tượng:** giáo viên, phụ huynh, người đang học hoặc tự học, và độc giả quan tâm đến vì sao nhà trường lại như hiện nay. Không giả định người đọc có kiến thức chuyên ngành lịch sử giáo dục hay luật học.

**Giọng viết:** điềm tĩnh, cụ thể, có người và có việc. Tiêu đề gợi một câu hỏi hoặc một lợi ích, không giật tít. Một bài giữ một ý chính. Tránh từ tuyệt đối ("duy nhất", "chắc chắn", "luôn luôn"), không hứa thay đổi đời người, không dùng danh ngôn không rõ nguồn. Riêng bài thời sự: không chấm điểm một trường, một địa phương hay một nhóm giáo viên bằng số liệu, và không dự báo chính sách.

Vì mỗi ngày có ba bài cùng chủ đề lớn, cần thêm một quy tắc: **ba bài cùng ngày không được dùng chung một tình huống mở đầu**. Nếu bài lịch sử mở bằng một đứa trẻ đi thi, bài hiện đại và bài thời sự cùng ngày phải mở ở chỗ khác — bàn học, phòng họp, hay một dòng văn bản.

## 4. Ba luồng — định nghĩa và ranh giới

| Luồng | Trả lời câu gì | Điểm dừng | Không làm | Số bài |
|---|---|---|---|---:|
| **Lịch sử** | Vì sao lại như vậy? | Một mốc, một văn bản, một trường phái có năm/thời kỳ | Không viết lại tiểu sử nhân vật khi đã có bài khác; không dùng quá khứ để kết án hiện tại | 31 |
| **Hiện đại** | Cách này hoạt động ra sao hôm nay? | Một ý niệm, một cách làm, một nghiên cứu đang được áp dụng | Không kể lại câu chuyện phát minh; không trùng điểm dừng với bài lịch sử cùng chủ đề | 31 |
| **Thời sự** | Điều gì vừa đổi, và đổi ở đâu? | Một văn bản, một con số, một sự kiện có ngày | Không nâng đề xuất thành quy định; không dự báo; không gộp hai dữ kiện vào một bài | 31 |

**Ranh giới dễ vượt nhất là giữa Lịch sử và Hiện đại.** Ví dụ: bài lịch sử 22 kể Piaget và Vygotsky như một chặng của tư tưởng thế kỷ XX; bài hiện đại H7 chỉ giải thích cách "nâng đỡ" được dùng trong một tiết học hôm nay, không kể lại tiểu sử hay năm tháng. Tương tự, bài lịch sử 26–28 đi theo mạch lịch sử của công cụ và đánh giá; bài hiện đại H14–H19 và H20–H25 chỉ nói cách làm đang dùng. Khi viết, ghi một dòng ở đầu dàn ý: *bài này dừng ở …; các bài cùng chủ đề dừng ở …*.

Ranh giới giữa Hiện đại và Thời sự: bài hiện đại nói về **cách làm** (phản hồi, gọi lại, nâng đỡ…), bài thời sự nói về **một quyết định hoặc một con số có ngày**. "AI và liêm chính học thuật" xuất hiện ở cả hai: bài hiện đại H24 giải thích cơ chế, bài thời sự 25/12 dừng ở Thông tư 49/2026/TT-BGDĐT và sáu hành vi bị coi là vi phạm. Không bài nào được thay bài nào.

## 5. Nguyên tắc biên tập riêng của chuyên mục

- **Đi từ hiện tại đến quá khứ, rồi trở lại hiện tại.** Mở bài bằng một tình huống lớp học, gia đình hoặc công việc; không mở bằng danh sách năm tháng. Riêng bài thời sự được mở bằng một dòng văn bản hoặc một con số có ngày.
- **Phân biệt tư tưởng với bằng chứng.** Khi kể về Socrates hay Khổng Tử, nói rõ đó là tư tưởng được truyền qua văn bản, không phải lời ghi âm hay sự kiện được xác minh từng chi tiết.
- **Không chỉ nhìn từ châu Âu.** Các chặng cổ đại và trung cổ luôn có đối trọng từ Trung Hoa, Ấn Độ và thế giới Hồi giáo. Không gộp các truyền thống thành "một lời dạy chung".
- **Không dùng thước đo một thời kỳ để chấm điểm thời kỳ khác.** Nói rõ điều kiện lịch sử (ai được học, học để làm gì, ai trả tiền) trước khi nhận xét.
- **Giữ người học ở trung tâm.** Mỗi bài hỏi: điều này ảnh hưởng thế nào đến đứa trẻ, người thầy và người học trưởng thành đang ngồi trước trang viết?
- **Nguồn phải truy ngược được.** Ghi tên văn bản, người dịch/ấn bản nếu trích, đường dẫn hoặc số trang. Với tài liệu học thuật hiện đại, chỉ tóm lược và ghi rõ đây là diễn ý của người viết.
- **Tránh trích dài từ bản dịch có bản quyền.** Ưu tiên diễn giải bằng lời của blog; khi trích, dùng đoạn ngắn phục vụ bình luận và nêu nguồn ngay tại bài.
- **Mỗi bài một liên kết về luồng khác.** Bài lịch sử liên kết tới bài hiện đại cùng chủ đề; bài hiện đại liên kết tới bài lịch sử; bài thời sự liên kết tới ít nhất một bài lịch sử theo bảng 9.1. Đây là cách ba luồng không rời rạc dù đăng cùng ngày.

## 6. Cấu trúc bài và độ dài

Cả ba luồng dùng khung tám phần; chỉ khác ở phần 3 và phần 6.

| Phần | Lịch sử | Hiện đại | Thời sự |
|---|---|---|---|
| 1. Mở cảnh | 100–150 từ, một người đang học/dạy | 100–150 từ, một tình huống lớp học hoặc tự học | Một dòng văn bản/con số có ngày, rồi một cảnh |
| 2. Câu hỏi | Từ cảnh sang vấn đề lịch sử | Từ cảnh sang cơ chế của cách làm | Từ dữ kiện sang câu hỏi của người học |
| 3. Điểm dừng | Một mốc/ý niệm, nêu thời kỳ, địa điểm, nguồn nền | Một ý niệm/cách làm, nêu nguồn nghiên cứu hoặc thực hành | Một văn bản/sự kiện/con số, nêu ngày ban hành, ngày hiệu lực, ngày tra cứu |
| 4. Đọc kỹ 2–3 ý | Giải thích thuật ngữ lần đầu (paideia, madrasa, kindergarten…) | Giải thích thuật ngữ (gọi lại, nâng đỡ, phản hồi định hình…) | Giải thích thuật ngữ pháp quy và phân biệt bốn mức chắc chắn |
| 5. Trở về hôm nay | Liên hệ lớp học/gia đình; tách lịch sử với đề xuất | Liên hệ một tiết học/buổi tự học; tách nghiên cứu với gợi ý | Liên hệ một ngày đi học/lên lớp/chọn trường |
| 6. Giới hạn | Điều không nên suy diễn từ ví dụ lịch sử | Điều nghiên cứu chưa chứng minh; không hứa kết quả | Mẫu, phạm vi, điều chưa kết luận được từ số liệu |
| 7. Câu hỏi mang về | 1–2 câu, có thể kèm việc quan sát nhỏ | 1–2 câu, hướng vào cách học của người đọc | 1–2 câu, hướng vào người học/phụ huynh/giáo viên |
| 8. Nguồn và đọc tiếp | Văn bản/ấn bản + liên kết nội bộ | Nguồn nghiên cứu + liên kết nội bộ | Phiếu nguồn + liên kết nội bộ |

**Độ dài gợi ý:** lịch sử 900–1.300 từ; hiện đại 800–1.200 từ; thời sự 1.000–1.400 từ (dài hơn vì chở thêm dữ kiện). Bài tổng kết 31/12 của cả ba luồng có thể rút xuống 700–1.000 từ để nhường chỗ cho cụm khép năm của kế hoạch tháng 12. Khi quá tải, rút độ dài trước, nhưng không bỏ bước kiểm nguồn.

## 7. Luồng Lịch sử — 31 bài

Giữ 24 mốc của bản cũ, thêm bảy bài (mã **M**) và một bài tổng kết. Bài 1–4 đã có; bài 5 trở đi viết mới. Mỗi ngày một bài, 01–31/12/2026.

### Chặng 1 — Cổ đại (01–05/12)

| Ngày | Bài | Tiêu đề làm việc | Điểm dừng | Câu hỏi mang về |
|---|---:|---|---|---|
| 01/12 | 1 | Vì sao con người bắt đầu lập trường? | Trường văn thư Lưỡng Hà, Ai Cập; sổ đất sét, nghề thầy tế | Khi dạy người khác, mình truyền gì ngoài thông tin? |
| 02/12 | 2 | Paideia: người Hy Lạp muốn đứa trẻ thành ai? | Socrates, Plato, Aristotle; Academy và Lyceum | Thành công mình hướng cho con được đo bằng gì? |
| 03/12 | 3 | Khổng Tử, Mạnh Tử: học để thành người | *Luận Ngữ*, *Mạnh Tử* trong bối cảnh loạn lạc | Mình học để biết thêm hay để được công nhận? |
| 04/12 | 4 | Ngồi dưới chân thầy: học bằng sống cùng người biết | Guru–śiṣya và trung tâm tu học Phật giáo ở Ấn Độ | Điều gì chỉ học được khi ở bên một người giỏi? |
| 05/12 | 5 **M** | Khoa cử: khi học là con đường đi quan | Trung Hoa Tùy–Đường; thi tuyển, bằng cấp và dịch vụ công | Mình đang học vì nghề hay vì cái bằng mở cửa nghề? |

### Chặng 2 — Trung cổ (06–10/12)

| Ngày | Bài | Tiêu đề làm việc | Điểm dừng | Câu hỏi mang về |
|---|---:|---|---|---|
| 06/12 | 6 | Khi trường học là nơi giữ lửa | Tu viện châu Âu; chép sách, latin, kỷ luật ngày giờ | Điều gì trong lịch hôm nay giữ mình khỏi rơi rạc? |
| 07/12 | 7 | Nhà thông thái và câu hỏi được phép hỏi | Bayt al-Hikma, Al-Azhar; dịch thuật và học vòng tròn | Mình có đặt câu hỏi trước khi tìm câu trả lời không? |
| 08/12 | 8 | Bologna, Oxford: thầy trò tự quản và tấm bằng đầu tiên | Guild giảng viên, sinh viên; bằng cấp trung cổ | Bằng đang đo năng lực hay đo thời gian ngồi học? |
| 09/12 | 9 | Học nghề, học trong bếp và trong nhà | Truyền nghề, học việc, giáo dục gia đình | Kỹ năng nào mình có mà không nhớ từng được dạy? |
| 10/12 | 10 **M** | Sách chép tay và người được phép đọc | Scriptorium, danh mục sách, người đọc trước Gutenberg | Ai đang quyết định mình được đọc gì hôm nay? |

### Chặng 3 — Phục hưng đến khai sáng (11–15/12)

| Ngày | Bài | Tiêu đề làm việc | Điểm dừng | Câu hỏi mang về |
|---|---:|---|---|---|
| 11/12 | 11 | Học lại tiếng người, không chỉ tiếng Latin | Erasmus, Montaigne; ngôn ngữ bản địa | Mình có đang dùng ngôn ngữ của người khác để nghĩ về đời mình? |
| 12/12 | 12 | Khi đọc sách trở thành việc của mọi người | Cải cách tôn giáo, Luther; trường dạy đọc phổ thông | Phổ biến tri thức mang theo trách nhiệm gì? |
| 13/12 | 13 | Comenius và giấc mộng dạy tất cả mọi người | *Didactica Magna*; sách in, hình ảnh, lớp trẻ nhỏ | Mình dạy cho người trước mặt hay cho "học sinh lý tưởng"? |
| 14/12 | 14 | Để trẻ lớn theo tự nhiên — và cái giá của tự do | Rousseau, *Émile*; giới hạn của giáo dục tự nhiên | "Tự do" cần giới hạn nào để không thành bỏ mặc? |
| 15/12 | 15 **M** | Ai được học chữ? Giáo dục nữ và những cửa vẫn đóng | Trường nữ ở châu Âu và Trung Hoa thế kỷ 18 | Cánh cửa nào trong đời mình vẫn đang đóng với ai đó? |

### Chặng 4 — Thế kỷ 19 (16–20/12)

| Ngày | Bài | Tiêu đề làm việc | Điểm dừng | Câu hỏi mang về |
|---|---:|---|---|---|
| 16/12 | 16 | Trực quan, vui chơi và cái mầm non đầu tiên | Pestalozzi, Froebel; Kindergarten, đồ chơi giáo dục | Trẻ học bằng tay và bằng chơi ở chỗ nào trong ngày? |
| 17/12 | 17 | Mô hình Phổ: trường bắt buộc, đồng nhất | Cải cách Phổ; phổ thông, kỷ luật, giáo viên được đào tạo | Mình giữ gì tốt từ kỷ luật mà không giữ sự cứng nhắc? |
| 18/12 | 18 | Kiến thức nào đáng học nhất? | Spencer và tranh luận kinh điển – khoa học thế kỷ 19 | Nếu chỉ dạy được một điều tuần này, mình chọn gì? |
| 19/12 | 19 | Môi trường chuẩn bị và đứa trẻ tự chọn | Montessori; câu hỏi thế kỷ XIX về trẻ nhỏ | Mình đang sửa trẻ hay đang sửa chỗ trẻ ngồi? |
| 20/12 | 20 **M** | Trường dạy nghề và nhà máy: kỹ năng vào chương trình | Cách mạng công nghiệp, trường kỹ thuật thế kỷ 19 | Chương trình hôm nay đang chuẩn bị cho công việc nào? |

### Chặng 5 — Thế kỷ 20 (21–25/12)

| Ngày | Bài | Tiêu đề làm việc | Điểm dừng | Câu hỏi mang về |
|---|---:|---|---|---|
| 21/12 | 21 | Học bằng làm: Dewey và trường học như xã hội nhỏ | Laboratory School, *Experience and Education* | Điều học hôm nay có chỗ áp dụng ngay không? |
| 22/12 | 22 | Trẻ tự dựng hiểu biết; thầy là người nâng đỡ | Piaget, Vygotsky; kiến tạo, vùng phát triển gần | Mình giải thích thay người học hay tạo chỗ cho họ tự hiểu? |
| 23/12 | 23 | Đừng "gửi" tri thức vào đầu người học | Freire, *Pedagogy of the Oppressed*; giáo dục đối thoại | Trong cuộc trò chuyện hôm nay, ai chỉ được nghe? |
| 24/12 | 24 | Ai được ngồi vào bàn học? | *Brown v. Board of Education*; phong trào dân quyền | Cơ hội học ở nơi mình sống mở cho ai, khép với ai? |
| 25/12 | 25 | Học suốt đời: khi trường không còn là một giai đoạn | UNESCO, báo cáo Faure *Learning to Be*; Knowles | Tự học của mình có chỗ trong lịch hay chỉ là phần dư? |

### Chặng 6 — Đương đại và tổng kết (26–31/12)

| Ngày | Bài | Tiêu đề làm việc | Điểm dừng | Câu hỏi mang về |
|---|---:|---|---|---|
| 26/12 | 26 | Điểm số đo được gì, bỏ sót gì | Từ bài kiểm tra truyền thống đến đánh giá năng lực | Điều mình giỏi mà không xuất hiện trên bảng điểm là gì? |
| 27/12 | 27 | Màn hình và MOOC: lớp học vượt ra khỏi phòng | Giáo dục mở, học trực tuyến | Khi bài giảng ở khắp nơi, người thầy còn làm gì? |
| 28/12 | 28 **M** | Trợ lý máy tính bước vào lớp học | Lịch sử công cụ dạy học: máy chiếu, bảng tương tác, trợ lý AI | Công cụ mới đổi chỗ người thầy hay đổi chỗ việc thầy làm? |
| 29/12 | 29 **M** | Từ lớp học đến cộng đồng: giáo dục người lớn | Hình thành trung tâm học tập cộng đồng | Người lớn quay lại học cần điều gì ngoài một chỗ ngồi? |
| 30/12 | 30 **M** | Chuẩn, kiểm định và xếp hạng | Sự hình thành chuẩn chất lượng và kiểm định trường | Trường học đang phải chứng minh điều gì với ai? |
| 31/12 | 31 | Mang câu hỏi lịch sử trở lại lớp học hôm nay | Tổng kết bài 1–30; nối lại sáu chặng | Câu hỏi nào trong tháng vẫn chờ mình trả lời bằng việc làm? |

Các bài 27 và 28 cùng mạch công nghệ nhưng khác điểm dừng: bài 27 nói về **không gian học** (mở, trực tuyến), bài 28 nói về **công cụ hỗ trợ**. Các bài 25 và 29 cùng nói học suốt đời nhưng khác phạm vi: một bên là ý niệm UNESCO, một bên là thiết chế cộng đồng. Khi biên soạn, ghi rõ đoạn đang dùng để tránh lặp ví dụ.

## 8. Luồng Hiện đại — 31 bài

Mỗi bài giải thích một cách làm đang dùng, không kể lại lịch sử phát minh. Năm nhóm, chạy từ 01 đến 31/12. Mã `H` để phân biệt với bài lịch sử cùng ngày.

### Nhóm A — Cách người học tiếp nhận (H1–H6)

| Ngày | Mã | Tiêu đề làm việc | Ý chính | Câu hỏi mang về |
|---|---|---|---|---|
| 01/12 | H1 | Học rải rác: nhắc lại sau một khoảng cách | Xem lại theo khoảng cách thay vì đọc lại ngay | Mình đang ôn theo cảm giác hay theo lịch? |
| 02/12 | H2 | Gọi lại thay vì đọc lại | Tự nhắc trước khi mở sách | Mình có thể tắt sách và kể lại điều vừa đọc không? |
| 03/12 | H3 | Đan xen các dạng bài | Trộn chủ đề để phân biệt và nhớ lâu hơn | Mình có đang học một dạng duy nhất mãi không? |
| 04/12 | H4 | Chữ và hình đi cùng nhau | Kết hợp lời và hình thay vì chỉ đọc | Điều mình vẽ lại được là gì? |
| 05/12 | H5 | Học sâu và học bề mặt | Phân biệt hiểu cấu trúc với nhận diện lại | Mình đang trả lời hay đang hiểu? |
| 06/12 | H6 | Siêu nhận thức: biết mình đang biết gì | Tự đánh giá trước khi tin vào cảm giác "đã xong" | Điều mình tưởng mình hiểu có bền không? |

### Nhóm B — Cách người dạy tổ chức (H7–H13)

| Ngày | Mã | Tiêu đề làm việc | Ý chính | Câu hỏi mang về |
|---|---|---|---|---|
| 07/12 | H7 | Nâng đỡ rồi buông dần | Trợ giúp vừa đủ, rồi rút đi | Mình đang làm thay người học hay đỡ họ làm? |
| 08/12 | H8 | Lớp đảo: chuyện gì xảy ra trước giờ học | Đọc/xem trước, dùng giờ học để làm | Phần "về nhà" của mình đang chiếm bao nhiêu sức? |
| 09/12 | H9 | Học qua dự án: bắt đầu từ một câu hỏi | Dự án có sản phẩm và có câu hỏi dẫn | Mình có đang làm dự án chỉ để có sản phẩm đẹp? |
| 10/12 | H10 | Học hợp tác: cần vai rõ, không chỉ cần nhóm | Nhóm hoạt động khi có trách nhiệm riêng | Trong nhóm của mình, ai đang làm thay ai? |
| 11/12 | H11 | Phản hồi định hình: sửa trong lúc còn sửa được | Phản hồi ngắn, cụ thể, kịp thời | Mình nhận phản hồi trước hay sau khi quá muộn? |
| 12/12 | H12 | Thiết kế ngược: nghĩ về cuối trước | Xác định kết quả rồi mới chọn cách dạy | Mình đang dạy theo nội dung hay theo điều muốn người học làm được? |
| 13/12 | H13 | Thiết kế phổ quát cho người học | Một bài học có nhiều cách tiếp cận ngay từ đầu | Ai đang bị loại trước khi bước vào bài học? |

### Nhóm C — Đánh giá và ghi nhận (H14–H19)

| Ngày | Mã | Tiêu đề làm việc | Ý chính | Câu hỏi mang về |
|---|---|---|---|---|
| 14/12 | H14 | Đánh giá để học, không chỉ để xếp | Phản hồi quan trọng hơn con điểm cuối | Điểm số cuối có giúp mình sửa gì không? |
| 15/12 | H15 | Rubric: nói rõ "đạt" trông như thế nào | Tiêu chí được công bố trước | Mình có biết người chấm mong gì không? |
| 16/12 | H16 | Danh mục học tập: giữ lại quá trình | Tập hợp sản phẩm và phản hồi theo thời gian | Điều mình làm được mà bài thi không chứa là gì? |
| 17/12 | H17 | Tín chỉ và đơn vị học trình | Đo lượng học bằng đơn vị, không chỉ bằng năm | Mình đang đếm giờ hay đếm điều đã làm được? |
| 18/12 | H18 | Chứng chỉ vi mô và học phần ngắn | Ghi nhận một năng lực hẹp, có thể xếp chồng | Mình cần bằng lớn hay một kỹ năng cụ thể? |
| 19/12 | H19 | Giáo dục theo năng lực: học đến khi làm được | Tiêu chuẩn đầu ra thay vì thời gian ngồi | Điều gì mình "xong" mà vẫn chưa làm được? |

### Nhóm D — Công nghệ và dữ liệu (H20–H25)

| Ngày | Mã | Tiêu đề làm việc | Ý chính | Câu hỏi mang về |
|---|---|---|---|---|
| 20/12 | H20 | Lớp học phối hợp: trực tiếp và trực tuyến | Kết hợp hai môi trường thay vì chọn một | Phần nào của bài nên diễn ra ở nhà, phần nào ở lớp? |
| 21/12 | H21 | Tài liệu giáo dục mở | Dùng, sửa và chia sẻ tài liệu có giấy phép rõ | Mình đang dùng tài liệu của ai, theo điều kiện gì? |
| 22/12 | H22 | Phân tích học tập: dữ liệu nói gì về người học | Dữ liệu chỉ là tín hiệu, không phải kết luận | Con số nào đang khiến mình hiểu sai một người? |
| 23/12 | H23 | Máy như trợ lý học tập | Dùng để gợi ý, giải thích, đặt câu hỏi lại | Mình có dùng máy để tránh nghĩ không? |
| 24/12 | H24 | AI và liêm chính học thuật như một thói quen | Ghi nguồn, phân biệt ý mình với ý máy | Đoạn nào trong bài của mình là của mình thật? |
| 25/12 | H25 | Dữ liệu học sinh và quyền riêng tư | Thu ít đi, dùng đúng mục đích, có thể xóa | Mình có biết dữ liệu của mình được giữ bao lâu không? |

### Nhóm E — Người học và hệ thống (H26–H31)

| Ngày | Mã | Tiêu đề làm việc | Ý chính | Câu hỏi mang về |
|---|---|---|---|---|
| 26/12 | H26 | Tư duy phát triển: nhìn lại cách mình nói với mình | Thay nhãn cố định bằng mô tả quá trình | Câu "mình kém môn này" đang nói về điều gì? |
| 27/12 | H27 | Lớp học hòa nhập: cùng học, không phải cùng một cách | Điều chỉnh cách tiếp cận cho từng người | Ai trong lớp đang phải theo kịp một nhịp không hợp? |
| 28/12 | H28 | Dạy học đáp ứng văn hóa | Dùng trải nghiệm của người học làm chất liệu | Ví dụ trong bài có giống đời người học không? |
| 29/12 | H29 | Sức khỏe tâm thần là điều kiện của học | Nhịp, ngủ, và chỗ được im lặng | Lịch hôm nay có chỗ cho một ngày chậm không? |
| 30/12 | H30 | Gia đình và trường: cùng một câu hỏi, hai chỗ trả lời | Trao đổi thông tin thay vì chỉ nhận thông báo | Mình đang được hỏi hay chỉ được báo? |
| 31/12 | H31 | Ba mươi mốt cách làm – chọn một cho tháng 1 | Tổng kết luồng Hiện đại | Cách nào trong tháng mình sẽ thử giữ thêm một tuần? |

H31 và bài lịch sử 31 cùng tổng kết nhưng khác phạm vi: bài lịch sử nhìn lại sáu chặng, H31 nhìn lại ba mươi mốt cách làm. Không bài nào viết lại bài kia.

## 9. Luồng Thời sự — 31 bài

Mỗi bài dừng ở **một** dữ kiện. Dữ kiện trong bảng dưới được kế thừa từ bản kế hoạch trước (có ngày và nguồn nền); khi viết phải lập phiếu nguồn riêng và đối chiếu lại. Mức chắc chắn: **HL** = đã có hiệu lực; **BB** = đã ban hành, chưa hiệu lực; **DT** = dự thảo đang lấy ý kiến; **HT** = đề xuất tại hội thảo hoặc ý kiến chuyên gia. Không nâng mức này lên mức kia.

### 9.1. Lịch 31 ngày

| Ngày | Tiêu đề làm việc | Dữ kiện neo | Mức | Trụ cột |
|---|---|---|---|---|
| 01/12 | Không còn bằng tốt nghiệp THCS | Luật 123/2025/QH15, hiệu lực 01/01/2026: xác nhận vào học bạ | HL | Đánh giá |
| 02/12 | Ba luật giáo dục cùng có hiệu lực | Luật 123/2025/QH15, 124/2025/QH15, 125/2025/QH15, hiệu lực 01/01/2026 | HL | Khung |
| 03/12 | Một bộ sách giáo khoa dùng chung | Luật 123/2025/QH15 Điều 32; Quyết định 3588/QĐ-BGDĐT (26/12/2025), dùng từ năm học 2026-2027 | HL | Chương trình |
| 04/12 | Bản đồ hệ thống giáo dục quốc dân | Quyết định 38/2026/QĐ-TTg, 23/7/2026, hiệu lực 07/9/2026 | HL | Khung |
| 05/12 | Sáp nhập mạng lưới trường: giảm đầu mối | Giảm ít nhất 30% đầu mối so với 01/7/2025, trước 30/8/2026 | HL | Mạng lưới |
| 06/12 | Đồng Tháp: 1.075 xuống 375 trường | Trường hợp quy mô lớn; không đại diện cho cả nước | HL | Mạng lưới |
| 07/12 | Đánh giá giai đoạn 1 trước 30/12/2026 | Mốc rà soát sau sáp nhập | HL | Mạng lưới |
| 08/12 | Cửa Lò: 20 xuống 10 trường | Trường hợp quy mô nhỏ hơn, đối chiếu với 06/12 | HL | Mạng lưới |
| 09/12 | Học phí nuôi trường đại học | Học phí chiếm 68–90% tổng thu của nhiều trường | HL | Tài chính |
| 10/12 | Tự chủ đi cùng giải trình | Nghị định 238/2025/NĐ-CP; Hội đồng trường chấm dứt | HL | Tài chính |
| 11/12 | Học phí thu tối đa mười tháng | Công văn Bộ GD-ĐT 01/11/2026 yêu cầu rà soát | HL | Tài chính |
| 12/12 | Luật Nhà giáo năm đầu áp dụng | Luật 73/2025/QH15, hiệu lực 01/01/2026 | HL | Nhà giáo |
| 13/12 | Lương cơ sở từ 01/7/2026 | Nghị định 161/2026/NĐ-CP, mức 2,53 triệu | HL | Nhà giáo |
| 14/12 | Phụ cấp ưu đãi nghề 20–80% | Nghị định 182/2026/NĐ-CP | HL | Nhà giáo |
| 15/12 | Xếp lương, bổ nhiệm trước 31/12 | Thông tư 93/2026/TT-BGDĐT | HL | Nhà giáo |
| 16/12 | Học bạ số: 19 triệu hồ sơ | Tỷ lệ 98,5% theo công bố ngành | HL | Dữ liệu |
| 17/12 | 11 triệu dữ liệu đồng bộ với VNeID | Hội nghị chuyển đổi số 06/11/2026 | HL | Dữ liệu |
| 18/12 | Văn bằng số và dữ liệu dân cư | Trên 96% văn bằng số; 23 triệu văn bằng khớp dữ liệu (06/11/2026) | HL | Dữ liệu |
| 19/12 | Học bạ chiếm một nửa điểm tốt nghiệp | Quy định hiện hành: 50% | HL | Đánh giá |
| 20/12 | Neo điểm học bạ vào phổ điểm thi | Đề xuất tại hội thảo 27/11/2026 | HT | Đánh giá |
| 21/12 | Lạm phát điểm: tách ba lớp | Quy định / đề xuất / ý kiến lo ngại — không gộp | HT | Đánh giá |
| 22/12 | Hướng nghiệp, phân luồng sau lớp 9 | Thông tư 16/2026/TT-BGDĐT, 24/3/2026 | HL | Phân luồng |
| 23/12 | Khoảng 21% học sinh vào giáo dục nghề nghiệp | Số liệu giai đoạn 2020–2025, cần nguồn công bố | HL | Phân luồng |
| 24/12 | Khung ứng dụng AI trong đại học, cao đẳng | Thông tư 49/2026/TT-BGDĐT, hiệu lực 15/8/2026 | HL | Trí tuệ nhân tạo |
| 25/12 | Sáu hành vi vi phạm liêm chính học thuật | Thông tư 49/2026/TT-BGDĐT | HL | Trí tuệ nhân tạo |
| 26/12 | Công văn 7314/BGDĐT-GDĐH | 16/10/2026, hướng dẫn liên quan tới AI và học thuật | HL | Trí tuệ nhân tạo |
| 27/12 | Sức khỏe tâm thần thanh thiếu niên | UNICEF: khoảng 1/5 có vấn đề | HL | Công bằng |
| 28/12 | Khảo sát 409 học sinh 12–18 tuổi tại TP.HCM | 38,5% vượt ngưỡng; nêu rõ cỡ mẫu và phạm vi | HL | Công bằng |
| 29/12 | Hòa nhập: hơn 7 triệu người khuyết tật | Chỉ thị 14-CT/TW, 22/9/2026; khoảng 2,26 triệu trẻ | HL | Công bằng |
| 30/12 | 3.130 trung tâm học tập cộng đồng | Cùng đề xuất Luật Học tập suốt đời | HL | Học suốt đời |
| 31/12 | Khép tháng: điều gì đã đổi trong ba mươi ngày | Tổng kết 01–30/12; không dự báo tháng 1 | HL | Tổng kết |

### 9.2. Liên kết chéo bắt buộc với luồng Lịch sử

| Ngày | Liên kết tới bài lịch sử | Vì sao |
|---|---|---|
| 01/12 | Bài 8 — Bologna, Oxford: tấm bằng đầu tiên | Bằng cấp là phát minh lịch sử, không phải lẽ tự nhiên |
| 04/12 | Bài 1 — Vì sao lập trường; bài 30 — Chuẩn và kiểm định | Bản đồ hệ thống nối từ chỗ bắt đầu đến chỗ chứng minh chất lượng |
| 05–08/12 | Bài 17 — Mô hình Phổ | Cùng câu hỏi: đồng nhất để làm gì, ai trả giá |
| 09–11/12 | Bài 24 — Ai được ngồi vào bàn học | Học phí là cửa chặn hiện đại của câu hỏi tiếp cận |
| 12–15/12 | Bài 4 — Ngồi dưới chân thầy | Nghề thầy đổi theo thể chế, không chỉ theo lương |
| 16–18/12 | Bài 13 — Comenius và giấc mộng dạy tất cả mọi người | Dữ liệu là điều kiện mới của giấc mộng ấy |
| 19–21/12 | Bài 26 — Điểm số đo được gì, bỏ sót gì | Đánh giá là vấn đề của mọi thời |
| 22–23/12 | Bài 9 — Học nghề, học trong bếp và trong nhà | Học nghề từng là đường chính, không phải đường lui |
| 24–26/12 | Bài 27 — Màn hình và MOOC; bài 28 — Trợ lý máy tính | Cùng chủ đề, khác điểm dừng: lịch sử và văn bản hiệu lực |
| 27–29/12 | Bài 22 — Trẻ tự dựng hiểu biết | Sức khỏe và hòa nhập là điều kiện của học |
| 30/12 | Bài 25 — Học suốt đời | Từ ý niệm UNESCO đến 3.130 trung tâm |
| 31/12 | Bài 31 — Mang câu hỏi lịch sử trở lại lớp học | Khép cả ba luồng bằng một câu hỏi, không bằng danh sách |

### 9.3. Bốn bài dễ trượt nhất

- **01–04/12 (bài khung).** Dễ thành bài liệt kê luật. Cách giữ: chọn một tấm bằng làm vật dẫn — từ 01/01/2026 học sinh hết lớp 9 chỉ được xác nhận vào học bạ — rồi đi ngược lên các tầng. Không đưa toàn bộ bản đồ vào một bài.
- **05–08/12 (sáp nhập).** Nêu cả hai phía: chi phí vận hành giảm, khoảng cách đi học có thể tăng. Ghi rõ Đồng Tháp là trường hợp đặc biệt về quy mô, Cửa Lò là quy mô nhỏ hơn. Không dùng một tỉnh đại diện cho cả nước.
- **19–21/12 (điểm số).** Tách ba lớp: quy định đang áp dụng (học bạ 50%), đề xuất tại hội thảo 27/11/2026, và ý kiến lo lạm phát điểm. Không viết đề xuất như thể đã thành quy định.
- **24–26/12 (AI).** Tránh hai cực "máy thay thầy" và "cấm là xong". Bám vào Thông tư 49/2026/TT-BGDĐT: khung được phép dùng, sáu hành vi bị coi là vi phạm, trách nhiệm của cơ sở đào tạo. Câu hỏi mang về đặt ở phía người học.

## 10. Quy tắc biên tập cho luồng Thời sự

Bảy quy tắc bổ sung cho mục 5, chỉ áp dụng cho luồng Thời sự:

1. **Ghi ngày, không ghi "gần đây".** Mỗi dữ kiện có ngày ban hành, ngày hiệu lực hoặc ngày công bố. Chỉ biết tháng thì ghi tháng.
2. **Giữ đúng bốn mức chắc chắn.** HL / BB / DT / HT như bảng 9.1. Không nâng mức trong câu văn, kể cả khi có vẻ "chắc chắn sẽ thế".
3. **Số liệu phải có cỡ mẫu và phạm vi.** Khảo sát 409 học sinh tại TP.HCM không đại diện cho học sinh cả nước; tỉ lệ một tỉnh không phải tỉ lệ quốc gia. Nêu ở phần "giới hạn".
4. **Một bài một dữ kiện.** Nếu cần hai dữ kiện mới đủ ý, tách thành hai ngày hoặc bỏ bớt. Gộp là cách nhanh nhất để bài thời sự thành bản tin.
5. **Không chấm điểm tập thể.** Mô tả cơ chế, không quy kết một trường, một địa phương hay một nhóm giáo viên tốt/kém.
6. **Không dự báo chính sách.** Nếu nêu hệ quả, dùng "có thể", "trong điều kiện hiện tại", và chỉ ra điều gì cần xảy ra để hệ quả đó thành hiện thực.
7. **Cập nhật công khai.** Khi văn bản thay đổi, thêm dòng "Cập nhật ngày…" ở đầu hoặc cuối bài; không sửa lặng lẽ để bài cũ trông như mới.

**Checklist riêng cho bài Thời sự:**

- [ ] Có ngày tra cứu và ngày hiệu lực của văn bản chính.
- [ ] Phân biệt rõ quy định đang áp dụng, văn bản chưa hiệu lực, dự thảo và đề xuất hội thảo.
- [ ] Có ít nhất một liên kết tới bài lịch sử theo bảng 9.2.
- [ ] Phần "giới hạn" nêu cỡ mẫu, phạm vi và điều chưa kết luận được.
- [ ] Không có câu dự báo chắc chắn về chính sách tương lai.
- [ ] Câu hỏi mang về nằm ở phía người học, phụ huynh hoặc giáo viên.

## 11. Nguồn và kiểm chứng

**Lịch sử.** Encyclopaedia Britannica (mục *education, history of*); Stanford Encyclopedia of Philosophy (Socrates, Plato, Aristotle, Rousseau, Dewey, Freire, Piaget, Vygotsky); văn bản cổ *Luận Ngữ*, *Mạnh Tử*, Plato (*Protagoras*, *Republic*), Aristotle (*Politics*), Comenius (*Didactica Magna*), Rousseau (*Émile*); hiện đại Dewey, Freire, Montessori, UNESCO (*Learning to Be*, 1972), tư liệu *Brown v. Board of Education*. Khi trích bản dịch có bản quyền, dùng đoạn ngắn và nếu rõ dịch giả, ấn bản.

**Hiện đại.** Mỗi bài cần một nguồn nền có tên tác giả hoặc tổ chức và năm công bố, hoặc một tài liệu hướng dẫn chính thức. Với cách làm chỉ là thực hành phổ biến, ghi rõ *đây là gợi ý của người viết, không phải khuyến cáo có nguồn*. Không gán một kỹ thuật cho một nhà khoa học khi chưa kiểm chứng; không dùng tên nghiên cứu để tạo vẻ uy tín.

**Thời sự.** Giữ bảng văn bản nền của bản trước và bổ sung phiếu nguồn cho từng bài:

| Văn bản | Ngày | Dùng cho ngày |
|---|---|---|
| Luật sửa đổi, bổ sung một số điều của Luật Giáo dục | Thông qua 10/12/2025, hiệu lực 01/01/2026 | 01, 02, 03 |
| Luật Giáo dục đại học (sửa đổi) | Thông qua 10/12/2025, hiệu lực 01/01/2026 | 02, 10 |
| Luật Giáo dục nghề nghiệp (sửa đổi) | Thông qua 10/12/2025, hiệu lực 01/01/2026 | 02, 23 |
| Quyết định 38/2026/QĐ-TTg — Khung cơ cấu hệ thống giáo dục quốc dân | 23/7/2026, hiệu lực 07/9/2026 | 04, 30 |
| Nghị định 154/2025/NĐ-CP; Công văn 777/814/TTg-TCCV (20/7/2026); Kế hoạch 1186/KH-BGDĐT (26/6/2026); Công văn 4054/BGDĐT-GDPT (30/6/2026) | 2025–2026 | 05–08 |
| Nghị định 238/2025/NĐ-CP; Công văn rà soát học phí (01/11/2026) | 2025; 01/11/2026 | 09–11 |
| Luật Nhà giáo 73/2025/QH15; Nghị định 161/2026/NĐ-CP; Nghị định 182/2026/NĐ-CP; Thông tư 93/2026/TT-BGDĐT | Hiệu lực 01/01/2026; 2026 | 12–15 |
| Số liệu học bạ số, VNeID, văn bằng số | Hội nghị 06/11/2026 | 16–18 |
| Quy định học bạ 50%; hội thảo 27/11/2026 | 2026 | 19–21 |
| Thông tư 16/2026/TT-BGDĐT | 24/3/2026 | 22–23 |
| Thông tư 49/2026/TT-BGDĐT; Công văn 7314/BGDĐT-GDĐH (16/10/2026); Công văn 6020/BGDĐT-KHCNTT (08/9/2026) | 30/6/2026, hiệu lực 15/8/2026; 2026 | 24–26 |
| Báo cáo UNICEF; khảo sát 409 học sinh TP.HCM | Có công bố kèm cỡ mẫu | 27–28 |
| Chỉ thị 14-CT/TW (22/9/2026); số liệu hòa nhập 26/11/2026 | 2026 | 29–30 |
| Nghị quyết 71-NQ/TW; Kết luận 91/KL/TW | 2026 | 02, 30 |

Nguồn số liệu khác: hội nghị, hội thảo có công bố chính thức; báo cáo UNICEF; khảo sát có nêu cỡ mẫu. Số liệu chỉ xuất hiện trên báo thì ghi tên bài và ngày đăng; không dùng số liệu truy không về nguồn gốc.

**Phiếu nguồn** lập riêng cho mỗi bài trong `docs/`, theo cách làm của loạt Trang Tử. Phiếu ghi: văn bản/mốc, số hiệu, ngày ban hành, ngày hiệu lực, cơ quan, đường dẫn, ngày tra cứu, và một dòng *điều còn có thể hiểu khác*. Với luồng Hiện đại, phiếu ghi tên nghiên cứu/tài liệu, năm, và đoạn đang diễn ý.

## 12. Quy trình sản xuất ba luồng

Mỗi ngày có ba slot. Chốt cả ba cùng lúc, viết cùng nhịp, nhưng kiểm nguồn riêng từng slot.

| Mốc | Việc cần làm | Kết quả |
|---|---|---|
| D−10 | Chốt ba đề tài; lập ba phiếu nguồn; ghi dòng "điểm dừng" của mỗi bài | 3 dàn ý có nguồn |
| D−5 | Viết ba bản nháp; tự rà trùng lặp trong ngày và với bảy ngày trước | 3 bản nháp |
| D−2 | Biên tập; kiểm nguồn; thêm liên kết nội bộ; đặt metadata | 3 bài sẵn sàng |
| D | Tạo tệp trong `src/content/giao-duc/`; chạy `npm run build`; kiểm tra bài trên chuyên mục và RSS | 3 bài lên site |
| D+1 | Đọc lại trên giao diện thật; sửa chính tả và liên kết | Bản ổn định |

Vùng đệm mười ngày là bắt buộc: với 93 bài, kỷ luật quan trọng hơn tốc độ. Rà soát và loại ví dụ lặp vào các ngày **07/12, 14/12, 21/12, 28/12** — bốn lần dừng giữa tháng. Nếu quá tải: rút độ dài (lịch sử về 700, hiện đại về 600, thời sự về 800 từ), giữ nguyên ba slot và giữ nguyên kiểm nguồn. Không đăng bài chưa kiểm chứng chỉ để đủ lịch.

Không cần đăng đúng giờ cố định. Chỉ cần một ngày không có quá ba bài giáo dục, và bài 31/12 ngắn lại để nhường chỗ cho cụm khép năm.

## 13. Theo dõi tiến độ

Bốn trạng thái cho mỗi slot: `Chưa viết` → `Có dàn ý và nguồn` → `Có bản nháp` → `Đã biên tập và build`.

| Tuần | Ngày | Lịch sử | Hiện đại | Thời sự | Tổng | Mốc hoàn thành |
|---|---|---:|---:|---:|---:|---|
| 1 | 01–07/12 | 7 | 7 | 7 | 21 | Trước 06/12 |
| 2 | 08–14/12 | 7 | 7 | 7 | 21 | Trước 13/12 |
| 3 | 15–21/12 | 7 | 7 | 7 | 21 | Trước 20/12 |
| 4 | 22–28/12 | 7 | 7 | 7 | 21 | Trước 27/12 |
| 5 | 29–31/12 | 3 | 3 | 3 | 9 | Trước 30/12 |
| **Tổng** | **01–31/12** | **31** | **31** | **31** | **93** | |

Bảng trên là mục tiêu; chi tiết từng vị trí nằm ở bảng mục 7, 8 và 9. Sau mỗi tuần, ghi một dòng điều đã học được vào cuối tài liệu (ví dụ: "Tuần 1 — bài thời sự dễ trượt thành liệt kê luật; tuần 2 thử mở bằng một dòng học bạ"). Đây là phần được sửa thường xuyên nhất.

## 14. Checklist trước khi đăng

**Chung cho ba luồng:**

- [ ] Frontmatter đủ `title`, `excerpt`, `date`, `category: "giao-duc"`, `tags`.
- [ ] Slug chữ thường, không dấu, nối bằng gạch ngang; kiểm tra không trùng bài đã có.
- [ ] Đúng một bài cho mỗi luồng trong ngày; bài 31/12 đã rút độ dài.
- [ ] Mở bằng tình huống cụ thể, không phải danh sách năm tháng; ba bài cùng ngày không dùng chung một cảnh mở đầu.
- [ ] Một bài một ý chính; có ít nhất một liên hệ với lớp học hoặc đời sống người đọc.
- [ ] Phân biệt rõ lời văn bản/nghiên cứu với lời bình luận của người viết.
- [ ] Có nguồn truy ngược được; trích ngắn và ghi bản dịch/đường dẫn nếu có trích.
- [ ] Có câu hỏi hoặc việc quan sát để mang theo; không hứa kết quả tuyệt đối.
- [ ] Có ít nhất một liên kết nội bộ tới bài đã tồn tại; không liên kết tới bài chưa build.
- [ ] `npm run build` thành công; bài xuất hiện trên `/chuyen-muc/giao-duc`, trang chủ, tìm kiếm, `/rss.xml` và sitemap.

**Riêng luồng Lịch sử:** dòng "điểm dừng" ghi trong dàn ý; không lặp mốc với bài cùng chặng; có đối trọng không phải châu Âu ở chặng 1–2.

**Riêng luồng Hiện đại:** nguồn nền có tên và năm, hoặc ghi rõ đây là gợi ý của người viết; không kể lại tiểu sử người phát minh; không trùng điểm dừng với bài lịch sử cùng chủ đề.

**Riêng luồng Thời sự:** theo checklist bảy quy tắc ở mục 10.

## 15. Tiêu chí hoàn thành

- Đủ **93 bài** trong tháng 12/2026: đúng 31 bài mỗi luồng, đúng ba bài mỗi ngày từ 01 đến 31/12.
- Bốn bài lịch sử đã đăng được đổi `date` theo nhịp mới mà không đổi nội dung.
- 100% bài có metadata hợp lệ, nguồn truy ngược được, ít nhất một liên kết nội bộ tới bài đã tồn tại.
- Bài lịch sử và bài hiện đại cùng chủ đề không trùng điểm dừng; bài thời sự không nâng mức chắc chắn và không dự báo.
- Không có bài trùng tiêu đề, trùng ý chính hoặc trùng slug với nội dung đã xuất bản.
- Chuyên mục `giao-duc` hiển thị đầy đủ trên điều hướng, trang chuyên mục, tìm kiếm, RSS và sitemap.
- `npm run build` thành công; không có liên kết nội bộ hỏng.

## 16. Mẫu frontmatter

**Bài lịch sử** (thêm tag chặng để người đọc lọc theo giai đoạn):

```markdown
---
title: "Khoa cử: khi học là con đường đi quan"
excerpt: "Trước khi có bằng cấp hiện đại, Trung Hoa đã có một cái bảng xếp hạng những người học. Điều nó đo không chỉ là chữ viết."
date: "2026-12-05"
category: "giao-duc"
tags: ["giao-duc", "lich-su-giao-duc", "co-dai"]
---
```

**Bài hiện đại:**

```markdown
---
title: "Gọi lại thay vì đọc lại"
excerpt: "Đóng sách lại và tự kể lại điều vừa đọc — một cách nhỏ để biết mình đang nhớ hay chỉ đang nhận ra."
date: "2026-12-02"
category: "giao-duc"
tags: ["giao-duc", "hoc-tap-hien-dai", "cach-hoc"]
---
```

**Bài thời sự:**

```markdown
---
title: "Không còn bằng tốt nghiệp THCS"
excerpt: "Từ 01/01/2026, học sinh hết lớp 9 chỉ được xác nhận vào học bạ. Một đổi thay nhỏ trong giấy tờ, nhưng là cửa vào để nhìn lại toàn bộ hệ thống."
date: "2026-12-01"
category: "giao-duc"
tags: ["giao-duc", "chinh-sach-giao-duc", "thoi-su-2026"]
---
```

---

### Nhật ký rà soát

- **05/12/2026 — viết lại kế hoạch.** Chuyển từ hai nhịp sang ba luồng hằng ngày; kéo 24 bài lịch sử thành 31, mười bài thời sự thành 31, thêm 31 bài hiện đại. Ghi chú việc đổi `date` của bốn bài đã đăng và việc bổ sung các vị trí 01–05/12.
- **11/12/2026 — viết đủ đến hôm nay (01–11/12, 33 bài).** Bổ sung 20 bài còn thiếu của 05–11/12 (Lịch sử 6–11, Hiện đại H5–H11, Thời sự 05–11/12); phiếu nguồn tại `PHIEU-NGUON-GIAO-DUC-05-11-12-2026.md`. Hai lưu ý nguồn: ngày văn bản học phí 10 tháng là 26/10/2026 (01/11 là ngày báo chí đưa tin); bài Thời sự 05–11/12 tạm liên kết tới bài đã có thay cho các bài Lịch sử 17, 24 chưa xuất bản theo bảng 9.2, cần bổ sung khi các bài đó lên. Tuần 1 học được: bài Thời sự dễ trượt thành liệt kê tỷ lệ phần trăm — giữ đơn vị ("đầu mối" ≠ điểm trường) và ghi mức chắc chắn ngay trong bài.
