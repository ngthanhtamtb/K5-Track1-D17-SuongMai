# K5-Track1-Day17-SuongMai

## 1. Case đã chọn

- **Case 5 — Ghi chú: Gom việc từ ghi chú**
  - **Mô tả:** Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: (1) tìm câu có dạng việc cần làm, (2) đoán hạn chót nếu có nhắc ngày giờ, (3) gom thành danh sách việc cần làm xếp theo hạn, (4) đặt nhắc việc cho từng mục (người dùng có thể sửa, xoá hoặc bỏ nhắc từng mục).
  - **Người phù hợp để phỏng vấn:** Trong 7 ngày gần đây đã ghi lại một việc cần làm (bằng ghi chú, ảnh chụp hoặc tin nhắn tự gửi) rồi sau đó phải tìm lại.
  - **Danh sách thành viên:** Xem tại [TEAM.md](TEAM.md)

---

## 2. Problem Hypothesis Brief

*(Kết quả Chặng 1 của nhóm — đi ngược chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence)*

- **Solution (Năng lực cần tạo ra — không nhắc tên feature/công nghệ):** Giúp người hay ghi nhanh thông tin lộn xộn trong ngày có thể nhanh chóng nhận diện và quay lại đúng các đầu việc cần làm trước hạn mà không bị sót hoặc mất công lục tìm.
- **Change (Chuỗi thay đổi hành vi ngầm tin):**
  1. Người dùng vẫn ghi chú vội bằng nhiều dạng (chữ, ảnh chụp, tin nhắn tự gửi) trong lúc bận.
  2. Cuối ngày họ không cần tự đọc lại hay chép tay sang danh sách việc.
  3. Họ tin tưởng các đầu việc và hạn chót được gom lại đủ chính xác để xem nhanh và xử lý.
  4. Kết quả: giảm tình trạng sót việc/trễ hạn và tiết kiệm công lục tìm ghi chú cũ.
- **Actor ưu tiên:** Người đi làm / sinh viên hay ghi nhanh việc lặt vặt bằng điện thoại trong ngày (đã lưu và phải tìm lại ít nhất 1 đầu việc trong 7 ngày gần đây). *(Các actor khác có thể mở rộng sau: quản lý nhóm, freelancer nhiều dự án).*
- **Situation & JTBD:**
  > Khi tôi đang bận/vội trong ngày và chỉ kịp lưu nhanh một đầu việc (bằng ghi chú, ảnh chụp màn hình hoặc tin nhắn tự gửi), tôi muốn đến lúc cần xử lý có thể nhìn thấy và nhớ ra việc đó đúng hạn, để không bị quên việc, trễ deadline hoặc mất công lục tìm giữa đống thông tin lộn xộn.
- **2 giả thuyết Pain cạnh tranh nhau:**
  - **Giả thuyết A (Đầu việc bị chìm & không rà lại cuối ngày):** Người dùng ghi vội lẫn lộn nhiều thứ trong ngày nhưng tối không có thói quen/thời gian dọn lại, nên đầu việc bị trôi chìm và họ bị sót việc hoặc mất nhiều thời gian lục tìm khi sát giờ.
  - **Giả thuyết B (Phân mảnh đa kênh & cách tự xoay xở hiện tại đã đủ dùng):** Thực tế đầu việc không nằm tập trung trong một app ghi chú cá nhân (chủ yếu nằm rải rác ở Zalo chat với người khác, ảnh chụp, email) hoặc họ đã có cách tự xoay xở đủ ổn (tìm theo từ khoá, ghim tin nhắn, đặt báo thức), nên gom ghi chú cuối ngày trong 1 app không đánh trúng nút thắt chính.
- **Problem Hypothesis chốt để kiểm chứng:**
  > Người dùng ghi nhanh việc bằng chữ/ảnh/tin nhắn tự gửi trong 7 ngày gần đây gặp tình trạng đầu việc bị trôi lẫn trong ghi chú và không được rà lại đúng lúc, dẫn đến phải lục tìm vất vả hoặc sót/trễ việc (Giả thuyết A) — thay vì tìm lại dễ dàng hoặc việc bị quên chủ yếu nằm ngoài app ghi chú (Giả thuyết B).

### Bảng Evidence cần kiểm chứng

| Bằng chứng làm nhóm TIN Giả thuyết A hơn | Bằng chứng làm nhóm NGHI NGỜ A / ủng hộ B |
| --- | --- |
| Kể được cụ thể lần gần nhất mất nhiều phút lục tìm hoặc bị sót/trễ việc vì ghi chú vội bị trôi. | Tìm lại rất nhanh (vài giây cuộn/search) và hiếm khi sót việc. |
| Thực tế không có thói quen xem lại ghi chú cuối ngày dù vẫn ghi nhiều mẩu trong ngày. | Việc bị quên nằm ở nhóm chat/Zalo người khác/email chứ không nằm trong ghi chú cá nhân. |
| Mong muốn/thử nhiều cách xoay xở để tách việc ra khỏi ghi chú thường nhưng vẫn bất tiện. | Đã có cách xoay xở ổn (ghim, báo thức, lịch) hoặc thấy nhắc dồn vào buổi tối gây phiền/không cần thiết. |

### 5 hướng giải pháp brainstorm (Solution Parking Lot — để sang một bên khi phỏng vấn)
1. *(Không dùng AI)* Nút đánh dấu "việc cần làm" 1 chạm ngay lúc ghi hoặc chụp màn hình để tách sẵn sang 1 tab riêng.
2. *(Không dùng AI)* Quy ước ký hiệu/hashtag thủ công (vd: `#todo`, `@mai`) kèm bộ lọc nhanh.
3. *(Không dùng AI)* Màn hình "Inbox cuối ngày" lúc 20:00 gom mọi ghi chú/ảnh mới trong ngày để người dùng tự vuốt chọn giữ lại việc cần làm (1–2 phút).
4. *(Dùng AI — Directive gốc)* Mỗi tối AI tự động đọc ghi chú mới (chữ/ảnh/thoại), trích xuất việc cần làm, đoán hạn chót, gom thành danh sách và đặt nhắc việc.
5. *(Dùng AI)* Phát hiện đầu việc ngay tại thời điểm ghi/chụp (realtime) và hỏi xác nhận đặt nhắc ngay thay vì đợi đến cuối ngày.

---

## 3. Conversation Guide phiên bản cuối

*(Hỏi về hành vi quá khứ trong 7 ngày gần đây, không lộ solution, không hỏi ý kiến/dự đoán tương lai; xem thêm bản nháp v1 có checklist & phân công tại [chang2/conversation-guide-v1.md](chang2/conversation-guide-v1.md))*

### Tiêu chí tuyển & câu sàng lọc
- **Tiêu chí:** Trong 7 ngày gần đây đã ghi nhanh ít nhất 1 việc cần làm (bằng app ghi chú, ảnh chụp màn hình hoặc tin nhắn tự gửi) rồi sau đó phải quay lại tìm.
- **Câu kiểm tra:** *"Trong 7 ngày qua có lúc nào bạn ghi nhanh, chụp màn hình hay tự nhắn cho mình một việc cần làm rồi sau phải mở máy ra tìm lại không? Việc đó là gì vậy?"*

### Big 3 (3 điều quan trọng nhất cần học)
1. Trong lần gần nhất, người dùng đã **lưu đầu việc ở đâu, dưới dạng nào** và **điều gì diễn ra từ lúc lưu đến lúc cần làm**?
2. Khi cần tìm lại hoặc xử lý đầu việc đó, **đoạn nào khó/phiền nhất và hậu quả thực tế là gì**?
3. *(Câu đáng sợ — có thể khiến nhóm đổi hướng)*: Họ có thực sự **bị quên/sót vì ghi chú bị chìm** không, hay cách tự xoay xở hiện tại đã đủ dùng / phần lớn việc cần làm thực ra nằm ngoài app ghi chú?

### Lời mở đầu
> "Chào bạn, mình đang làm bài tập tìm hiểu thói quen hằng ngày khi mọi người ghi nhớ và xử lý các việc cần làm trong ngày. Không có câu trả lời đúng hay sai, bạn cứ kể lại đúng những gì gần đây bạn đã làm. Mình xin phép ghi âm lại để phục vụ việc học trong lớp và không chia sẻ công khai — bạn có đồng ý không?"

### Câu mở chuyện
> "Bạn kể mình nghe về lần gần nhất trong 7 ngày qua bạn ghi lại một việc gì đó (bằng note, ảnh chụp hay tự nhắn cho mình) rồi sau phải quay lại tìm nó nhé?"

### Các câu hỏi chính & nhánh đào sâu
1. *(Gắn Big 3 #1)* **"Lúc đó bạn đang trong tình huống nào, và bạn đã lưu việc đó ở đâu, ghi/chụp cụ thể ra sao?"**
   - Đào sâu: *"Tại sao lúc đó bạn chọn chỗ đó chứ không phải chỗ khác?"*, *"Bạn có ghi thêm ngày giờ hay chỉ ghi ngắn gọn?"*
2. *(Gắn Big 3 #2)* **"Từ lúc lưu xong đến lúc cần làm, bạn có mở ra xem lại không? Lúc cần tìm lại bạn làm từng bước thế nào, phần nào phiền hoặc mất công nhất?"**
   - Đào sâu: *"Rồi sao nữa?"*, *"Bạn mất khoảng bao lâu để tìm?"*, *"Lúc đó bạn đã xoay xở ra sao?"*
3. *(Gắn Big 3 #3)* **"Cuối cùng việc đó kết thúc thế nào — có bị trễ hay sót gì không? Bình thường ngoài lần đó ra bạn hay dùng cách gì để tránh quên các việc tương tự?"**
   - Đào sâu: *"Hậu quả hôm đó là gì?"*, *"Ngoài chỗ bạn vừa kể, những việc cần làm khác trong tuần bạn còn để ở đâu nữa?"*

### 3 phản xạ khi câu chuyện bị lệch
- **Họ khen / lịch sự:** Cảm ơn ngắn rồi kéo lại câu chuyện gần nhất họ đã làm.
- **Họ nói chung chung / hứa tương lai ("mình sẽ dùng..."):** Hỏi ngay *"Lần gần nhất bạn gặp chuyện đó là khi nào?"*
- **Họ đề xuất feature:** Hỏi *"Điều đó giúp bạn giải quyết cụ thể việc gì? Hiện tại không có nó bạn đang xử lý ra sao?"*

### Những điểm đã chỉnh sửa sau phỏng vấn
- *(Nhóm cập nhật sau Chặng 3: câu nào bị dài/dẫn dắt, câu đào sâu nào hiệu quả nhất...)*

---

## 4. Insight Summary

*(Kết quả Chặng 4 — tổng hợp từ bảng bằng chứng của cả nhóm sau khi hoàn thành các cuộc phỏng vấn thật)*

### Bảng tổng hợp bằng chứng

| Người được phỏng vấn | Điều đã nói / làm (nguyên văn) | Cách nhóm hiểu | Ủng hộ / Bác bỏ / Chưa rõ với giả thuyết |
| --- | --- | --- | --- |
| Minh *(phỏng vấn bởi Lê Tuấn Đạt `2A202603949`)* | *"Tối thứ Sáu tầm 8 giờ 40, mình mở laptop ra làm việc khác, thấy file bài trên màn hình mới nhớ là chưa nộp... Tầm 7–8 phút. Lâu nhất là đoạn lướt ảnh. Mấy tấm nhìn giống nhau nên mình phải bấm vào từng tấm để đọc... Lúc gửi xong là 9 giờ 06. Hệ thống báo nộp muộn."* | Khi đang vội, Minh chỉ kịp chụp màn hình tin nhắn Zalo rồi quên bẵng không xem lại; ảnh bị chìm giữa ảnh slide làm mất 7–8 phút tìm và gây hậu quả thật (trễ deadline 6 phút). | **Ủng hộ Giả thuyết A** (đầu việc lưu vội bằng ảnh chụp bị chìm, không rà lại và gây trễ việc). |
| Minh *(phỏng vấn bởi Lê Tuấn Đạt `2A202603949`)* | *"Hôm Chủ nhật mình tự nhắn vào Zalo để nhớ đóng tiền điện. Sau đó mình đặt thêm báo thức lúc 7 giờ tối... mình đặt tên là 'đóng tiền điện'. Tin nhắn Zalo thì mình chỉ để mã khách hàng thôi."* | Khi không quá vội, Minh tự xoay xở hiệu quả bằng cách tách nơi lưu dữ liệu (Zalo) và công cụ nhắc giờ (báo thức điện thoại), không cần app ghi chú riêng. | **Ủng hộ 1 phần Giả thuyết B** (việc rải ở Zalo + báo thức; tự xoay xở được khi kịp đặt nhắc). |
| Nguyễn Huy Tấn *(phỏng vấn bởi Đỗ Thanh Mai `2A202603862`)* | *"Mình sẽ mở điện thoại và ghi chú vào điện thoại. Nếu mà lúc đó mình dùng laptop hoặc máy tính thì mình sẽ ghi vào ứng dụng Obsidian."* / *"Cũng nhanh thôi. Thường thì mình mở ứng dụng ghi chú ra thì nó sẽ hiện lên trang đầu của mình."* / *"Có lúc mình rảnh ra thì mình sẽ mở lại..."* | Ghi ý cần tìm hiểu trên lớp vào điện thoại hoặc Obsidian tuỳ thiết bị đang cầm; tìm lại rất nhanh vì ghi chú hiện ở trang đầu. Không có lịch/nhắc rà lại — chỉ mở lại khi rảnh hoặc khi điều chưa hiểu còn "lởn vởn" trong đầu. Chưa kể được lần nào bị quên/sót. | **Bác bỏ 1 phần A, ủng hộ 1 phần B** (không khó tìm, cách hiện tại có vẻ đủ dùng; nhưng xác nhận không có thói quen rà lại cố định — rủi ro sót chưa có bằng chứng). |
| Trịnh Gia Huy `2A202603924` *(phỏng vấn bởi Nguyễn Thành Tâm `2A202603933`)* | *"Thường thì mình không mất nhiều thời gian lắm bởi vì nó sẽ hiển thị theo từng ngày."* / *"Có, bởi vì khi công việc nó... task nó kéo dài từng ngày ấy. Mình không note kỹ là mình hay thường bị quên hoặc bị miss các task."* | Người tham gia tìm lại trong "Tin nhắn của tôi" (Zalo/Messenger) rất nhanh nhờ hiển thị theo ngày, nhưng vẫn bị miss task khi task kéo dài qua nhiều ngày do note sơ sài và lên Google Calendar *"theo cảm hứng"*. | **Bác bỏ 1 phần A, ủng hộ 1 phần B** (không khó tìm tin nhắn; việc phân tán sang Docs/Track doc/Calendar và bị miss vì task dài ngày + note thiếu chi tiết). |

### Các insight chính (1–3 insight)
1. **Insight 1 — "Tìm lại" không phải nút thắt khi chỗ lưu là chữ, hiển thị theo thời gian:** 2/3 người (Huy, Tấn) tìm lại rất nhanh — *"nó sẽ hiển thị theo từng ngày"* (Huy), *"mở ứng dụng ghi chú ra thì nó sẽ hiện lên trang đầu"* (Tấn). Chỉ Minh mất 7–8 phút, và đó là khi đầu việc nằm trong **ảnh chụp màn hình** lẫn giữa ảnh slide: *"Mấy tấm nhìn giống nhau nên mình phải bấm vào từng tấm để đọc"*. → Nỗi đau lục tìm tập trung ở dạng lưu khó đọc lướt (ảnh), không phải ghi chú chữ nói chung.
2. **Insight 2 — Không ai có thói quen rà lại cố định; việc được nhớ ra nhờ trí nhớ, tình cờ hoặc báo thức tự đặt:** Minh chỉ nhớ ra khi *"thấy file bài trên màn hình"* lúc 20:40 → trễ hạn; Tấn mở lại *"lúc rảnh"* khi điều chưa hiểu còn trong đầu; Huy lên Calendar *"theo cảm hứng"* và *"hay thường bị quên hoặc bị miss các task"*. Khi kịp đặt nhắc (Minh đặt báo thức "đóng tiền điện") thì không sót. → Pain thật nằm ở **thiếu điểm nhắc/rà lại đúng lúc**, nhất là với việc có hạn hoặc kéo dài nhiều ngày.
3. **Insight 3 — Đầu việc phân mảnh theo kênh/thiết bị, phần lớn nằm ngoài một app ghi chú duy nhất:** Zalo "Tin nhắn của tôi", ảnh chụp, báo thức (Minh); tin nhắn tự gửi, Docs, Google Calendar (Huy); app ghi chú điện thoại + Obsidian trên laptop (Tấn).

### Kết luận về giả thuyết & điều còn chưa biết (kiểm tiếp ở Ngày 19)
- **Đối chiếu Giả thuyết A vs B:** Tín hiệu **chia đôi**, chưa thể kết luận sau 3 cuộc phỏng vấn ngắn. Phần "khó lục tìm" của A **yếu** (chỉ 1/3 người, và gắn với ảnh chụp); phần "không rà lại đúng lúc → sót/trễ" của A **có tín hiệu** (Minh trễ hạn 6 phút; Huy tự nhận hay miss task). Đồng thời B được ủng hộ ở chỗ đầu việc rải nhiều kênh và người dùng đã có workaround (báo thức, Calendar, ghi chú hiện trang đầu). Còn thiếu: số lần sót/trễ cụ thể trong 7 ngày, hậu quả đo được, và bằng chứng từ người không thuộc nhóm sinh viên. Lưu ý 2/3 buổi chưa hỏi câu sàng lọc 7 ngày → độ tin cậy thấp.
- **Điều bất ngờ / cần kiểm chứng tiếp ở Ngày 19:**
  - Bất ngờ: tìm lại ghi chú chữ gần như không tốn công; nỗi đau nằm ở ảnh chụp và ở việc *nhớ ra đúng lúc*, không phải ở việc *tìm*.
  - Kiểm chứng tiếp: (1) Trong 7 ngày qua, có bao nhiêu đầu việc đã ghi mà không làm/trễ, và chúng nằm ở kênh nào? (2) Ảnh chụp màn hình có phải dạng lưu gây sót nhiều nhất không? (3) Với người đã dùng báo thức/Calendar, khi nào họ *không* kịp đặt nhắc?

---

## 5. Practice Reflection

*(Mỗi thành viên trả lời 3 ý ở Chặng 4: (1) Thấy được điều gì mới, (2) Chỗ nào đã dẫn dắt hoặc bỏ lỡ tín hiệu, (3) Lần sau sẽ đổi gì)*

### Đỗ Thanh Mai - 2A202603862
1. **Điều mới nhận ra:** Mình giả định người dùng sẽ vất vả lục tìm ghi chú, nhưng bạn Tấn tìm lại *"cũng nhanh thôi"* vì ghi chú luôn hiện ở trang đầu. Điều đáng chú ý hơn là việc xem lại **hoàn toàn dựa vào trí nhớ** — chỉ mở lại khi điều chưa hiểu còn trong đầu — và ghi chú bị chia theo thiết bị (điện thoại vs. Obsidian trên laptop).
2. **Chỗ đã dẫn dắt / bỏ lỡ tín hiệu:** Câu đầu tiên mình hỏi về *"một ngày bình thường"* thay vì neo vào lần gần nhất trong 7 ngày, và không hỏi câu sàng lọc lẫn xin phép ghi âm rõ ràng. Mình chưa hỏi lần nào bạn ấy **ghi mà quên không xem lại**, nên bỏ lỡ phần hậu quả/chi phí. Câu *"cậu đã từng thử công cụ gì khác... rồi không dùng nữa"* hơi dẫn dắt, và khi bạn ấy nói ghi 2 nơi (điện thoại + Obsidian) mình chưa đào sâu xem có bị lệch/phải chép qua lại không.
3. **Lần sau sẽ thay đổi:** Mở đầu bằng câu xin phép ghi âm + câu sàng lọc 7 ngày, rồi hỏi thẳng *"lần gần nhất bạn ghi một việc mà sau đó không làm/quên là khi nào?"*; khi nghe tín hiệu như "lúc rảnh mới mở lại" hay "ghi 2 nơi" thì hỏi tiếp *"rồi sao nữa / lần gần nhất chuyện đó gây ra gì?"*; và kéo buổi phỏng vấn dài hơn 3 phút để đủ khai thác hậu quả.

### Lê Tuấn Đạt - 2A202603949
1. **Điều mới nhận ra:** Trước khi hỏi mình nghĩ người dùng quên việc vì ghi chú chung chung trong app Notes, nhưng thực tế tình huống trễ hạn nặng nhất lại đến từ **ảnh chụp màn hình tin nhắn nhóm Zalo** bị chìm giữa ảnh slide; còn khi không quá vội thì họ tự xoay xở rất gọn bằng combo Zalo + báo thức điện thoại.
2. **Chỗ đã dẫn dắt / bỏ lỡ tín hiệu:** Khi bạn Minh kể không mở lại ảnh cho tới 20:40 tối thứ Sáu, mình chưa đào sâu thêm xem bình thường buổi tối bạn ấy có thói quen rà lại ảnh chụp hay tin nhắn Zalo không, và lúc gọi điện đã không chuẩn bị ghi âm ngay từ đầu.
3. **Lần sau sẽ thay đổi:** Luôn kiểm tra thiết bị ghi âm trước khi bắt đầu phỏng vấn, và hỏi thêm 1–2 câu đào sâu về thói quen cuối ngày cũng như tần suất chụp màn hình bị trôi trong tuần để kiểm chứng rõ hơn Giả thuyết A vs B.

### Nguyễn Thành Tâm - 2A202603933
1. **Điều mới nhận ra:** Người được phỏng vấn tìm lại tin nhắn tự gửi ("Tin nhắn của tôi" trên Zalo/Messenger) **không hề mất nhiều thời gian** vì nó hiển thị theo từng ngày — điều này trái với giả định ban đầu là user tốn công lục tìm. Tuy nhiên, họ vẫn bị quên/miss task khi **task kéo dài qua nhiều ngày**, do lúc ghi nhanh vào tin nhắn viết quá sơ sài và lên Google Calendar cuối tuần/tối *"theo cảm hứng"*.
2. **Chỗ đã dẫn dắt / bỏ lỡ tín hiệu:** Mình hỏi nhiều theo thói quen chung (*"bạn thường làm cách nào..."*) thay vì neo vào **1 sự kiện cụ thể trong 7 ngày gần nhất** (*"Lần gần nhất..."*), và chưa có câu sàng lọc 7 ngày ở đầu buổi. Khi họ nói *"hay thường bị quên hoặc bị miss các task"* (`04:19`), mình chưa đào sâu hậu quả cụ thể của lần miss đó mà chuyển ngay sang hỏi giải pháp (*"bạn đã có giải pháp nào để cải thiện chưa?"*).
3. **Lần sau sẽ thay đổi:** Bắt buộc hỏi câu sàng lọc 7 ngày và neo thẳng vào **"lần gần nhất bị miss task"** ngay sau câu mở đầu; khi nghe thấy tín hiệu *"quên/miss task"* sẽ hỏi tiếp *"lần gần nhất đó là khi nào, kéo theo hậu quả gì"* thay vì hỏi ý kiến về giải pháp.

---

## 6. AI Support Log

| Thành viên sử dụng | AI đã giúp gì | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
| --- | --- | --- | --- |
| Lê Tuấn Đạt (`2A202603949`) | Rà soát cấu trúc repo đối chiếu đề bài (phát hiện `README.md` thiếu mục `Insight Summary`); gợi ý khung Chặng 1 (chuỗi Solution → Evidence, 2 giả thuyết pain cạnh tranh, 5 hướng giải pháp có cả hướng không dùng AI) và khung Conversation Guide Chặng 2 không làm lộ solution. | Bản nháp ban đầu còn diễn đạt dài dòng kiểu sách giáo khoa, để lại nhiều dòng ghi chú mẫu thay vì nội dung gọn sát thực tế, và khoanh nhóm đối tượng còn hơi rộng. | Cắt bỏ các câu diễn giải thừa, rà lại để câu hỏi ngắn gọn tự nhiên hơn khi hỏi trực tiếp và tự đối chiếu lại với bối cảnh Case 5 của nhóm. |
| Nguyễn Thành Tâm (`2A202603933`) | Khởi tạo cấu trúc repo, soạn chi tiết Chặng 1 (`chang1/problem-hypothesis.md`) và Chặng 2 (`chang2/conversation-guide-v1.md`), hợp nhất bản thảo giữa các thành viên. | Một số chỗ diễn đạt ban đầu hơi nặng về "bỏ sót cam kết" và tách riêng 2 nhánh giả thuyết chưa nhấn mạnh yếu tố việc nằm ngoài app ghi chú (Zalo/ảnh chụp). | Sửa trực tiếp câu chốt thành *"dẫn đến tốn công sức tìm hoặc bỏ sót"* và hợp nhất với bản phân tích thực tế của nhóm vào `README.md`. |