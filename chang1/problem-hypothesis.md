# Chặng 1 — Đặt giả thuyết (Case 5: Gom việc từ ghi chú)

> Lưu ý: Mọi nội dung dưới đây là **hypothesis** (giả thuyết) để kiểm chứng qua phỏng vấn ở các chặng sau, chưa phải fact về user.

---

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

- **Case đã chọn:** Case 5 — Ghi chú: Gom việc từ ghi chú
- **Solution directive (nguyên văn):**
  > Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để: 1. Tìm những câu có dạng việc cần làm. 2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ. 3. Gom thành danh sách việc cần làm, xếp theo hạn. 4. Đặt nhắc việc cho từng mục. (Người dùng sửa, xoá hoặc bỏ nhắc từng mục).

- **Capability trung tính (không nhắc tên feature/công nghệ):**
  Giúp người hay ghi nhanh thông tin lộn xộn trong ngày có thể nhanh chóng nhận diện và quay lại đúng các đầu việc cần làm trước hạn mà không bị sót hoặc mất công lục tìm.

---

## 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

`Solution (Ghi nhanh thông tin lộn xộn trong ngày)`
→ `Hành vi 1: Người dùng vẫn ghi chú vội bằng nhiều dạng (chữ, ảnh chụp, tin nhắn tự gửi) trong lúc bận`
→ `Hành vi 2: Cuối ngày họ không cần tự đọc lại hay chép tay sang danh sách việc`
→ `Hành vi 3: Họ tin tưởng các đầu việc và hạn chót được gom lại đủ chính xác để xem nhanh và xử lý`
→ `Outcome: Giảm tình trạng sót việc/trễ hạn và tiết kiệm công lục tìm ghi chú cũ`

**Các thay đổi được kỳ vọng:**
1. Người dùng vẫn ghi chú vội bằng nhiều dạng (chữ, ảnh chụp, tin nhắn tự gửi) trong lúc bận.
2. Cuối ngày họ không cần tự đọc lại hay chép tay sang danh sách việc.
3. Họ tin tưởng các đầu việc và hạn chót được gom lại đủ chính xác để xem nhanh và xử lý.
4. Kết quả: giảm tình trạng sót việc/trễ hạn và tiết kiệm công lục tìm ghi chú cũ.

---

## 3. Actor — Xác định các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| --- | --- | --- | --- |
| **Người đi làm / sinh viên hay ghi nhanh việc lặt vặt bằng điện thoại trong ngày** | Trong lúc bận rộn, ghi vội việc bằng note chữ, ảnh chụp màn hình hoặc tin nhắn tự gửi | Đầu việc bị trôi lẫn trong ghi chú/ảnh chụp; khi cần làm phải lục tìm mất công hoặc sót/trễ hạn | Nhanh chóng nhận diện và quay lại đúng các đầu việc cần làm trước hạn mà không tốn công phân loại lúc đang vội |
| **Sếp / Quản lý nhóm** | Giao việc hoặc nhắc lịch cho nhân viên/thành viên qua chat, họp nhanh | Việc họ giao bị đối phương quên hoặc trễ hạn, làm chậm tiến độ chung | Công việc được phản hồi và hoàn thành đúng cam kết hơn |
| **Freelancer nhiều dự án** | Nhận nhiều đầu việc nhỏ lẻ từ nhiều khách hàng/kênh khác nhau | Dễ sót đầu việc hoặc nhầm hạn chót giữa các dự án | Có danh sách đầu việc rõ hạn, giảm rủi ro trễ hẹn với khách |

- **Actor nhóm chọn để điều tra trước:** **Người đi làm / sinh viên hay ghi nhanh việc lặt vặt bằng điện thoại trong ngày** (đã lưu và phải tìm lại ít nhất 1 đầu việc trong 7 ngày gần đây). *(Các actor khác có thể mở rộng sau: quản lý nhóm, freelancer nhiều dự án).*
- **Vì sao chọn nhánh này thay vì actor khác:** Đây là người trực tiếp trải qua chuỗi hành vi *ghi vội → bỏ đó → phải lục tìm lại* và chịu hậu quả trực tiếp khi sót việc. Sếp/quản lý nhóm chỉ chịu tác động gián tiếp.

---

## 4. Situation & Job — User đang cố làm gì trong tình huống nào?

- **Chuỗi tình huống:**
  - *Tình huống bắt đầu:* Đang bận/vội trong ngày (họp, di chuyển, làm việc khác) thì phát sinh một đầu việc cần làm.
  - *User muốn hoàn thành việc gì:* Lưu nhanh thông tin đó lại để không quên và quay lại xử lý kịp lúc.
  - *Hiện tại họ làm như thế nào:* Ghi nhanh bằng app ghi chú, chụp ảnh màn hình hoặc tự gửi tin nhắn cho chính mình.
  - *Điểm bắt đầu gặp vướng mắc:* Đầu việc bị trôi lẫn giữa nhiều ghi chú/ảnh/tin nhắn khác và không được rà lại đúng lúc.

- **Mô tả Situation & Job:**
  Khi đang bận/vội trong ngày, người đi làm / sinh viên đang cố **lưu nhanh một đầu việc để đến lúc cần xử lý không bị quên hoặc trễ hạn** bằng cách **ghi chú vội, chụp ảnh màn hình hoặc nhắn tin tự gửi**.

- **JTBD Hypothesis:**
  > Khi tôi đang bận/vội trong ngày và chỉ kịp lưu nhanh một đầu việc (bằng ghi chú, ảnh chụp màn hình hoặc tin nhắn tự gửi), tôi muốn đến lúc cần xử lý có thể nhìn thấy và nhớ ra việc đó đúng hạn, để không bị quên việc, trễ deadline hoặc mất công lục tìm giữa đống thông tin lộn xộn.

---

## 5. Pain — Viết các cách giải thích cạnh tranh

- **Giả thuyết A (Đầu việc bị chìm & không rà lại cuối ngày):**
  Người dùng ghi vội lẫn lộn nhiều thứ trong ngày nhưng tối không có thói quen/thời gian dọn lại, nên đầu việc bị trôi chìm và họ bị sót việc hoặc mất nhiều thời gian lục tìm khi sát giờ.

- **Giả thuyết B — cách giải thích cạnh tranh (Phân mảnh đa kênh & cách tự xoay xở hiện tại đã đủ dùng):**
  Thực tế đầu việc không nằm tập trung trong một app ghi chú cá nhân (chủ yếu nằm rải rác ở Zalo chat với người khác, ảnh chụp, email) hoặc họ đã có cách tự xoay xở đủ ổn (tìm theo từ khoá, ghim tin nhắn, đặt báo thức), nên gom ghi chú cuối ngày trong 1 app không đánh trúng nút thắt chính.

- **Giả thuyết nhóm chọn để điều tra trước:** **A** (kiểm tra chéo với **B** trong lúc phỏng vấn).
- **Lý do chọn:** Giả thuyết A gắn trực tiếp với tình huống ghi nhanh rồi phải lục tìm lại trong 7 ngày qua; nếu phỏng vấn cho thấy user tìm lại rất nhanh, việc nằm ở nhóm chat người khác, hoặc cách tự xoay xở (báo thức/ghim tin nhắn) đã đủ ổn, Giả thuyết B sẽ bác bỏ A.

---

## 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

| Bằng chứng làm nhóm TIN Giả thuyết A hơn | Bằng chứng làm nhóm NGHI NGỜ A / ủng hộ B |
| --- | --- |
| Kể được cụ thể lần gần nhất mất nhiều phút lục tìm hoặc bị sót/trễ việc vì ghi chú vội bị trôi. | Tìm lại rất nhanh (vài giây cuộn/search) và hiếm khi sót việc. |
| Thực tế không có thói quen xem lại ghi chú cuối ngày dù vẫn ghi nhiều mẩu trong ngày. | Việc bị quên nằm ở nhóm chat/Zalo người khác/email chứ không nằm trong ghi chú cá nhân. |
| Mong muốn/thử nhiều cách xoay xở để tách việc ra khỏi ghi chú thường nhưng vẫn bất tiện. | Đã có cách xoay xở ổn (ghim, báo thức, lịch) hoặc thấy nhắc dồn vào buổi tối gây phiền/không cần thiết. |

### Chốt Problem Hypothesis và park solution

- **Problem Hypothesis chốt để kiểm chứng (mang sang Chặng 2):**
  > Người dùng ghi nhanh việc bằng chữ/ảnh/tin nhắn tự gửi trong 7 ngày gần đây gặp tình trạng đầu việc bị trôi lẫn trong ghi chú và không được rà lại đúng lúc, dẫn đến phải lục tìm vất vả hoặc sót/trễ việc (Giả thuyết A) — thay vì tìm lại dễ dàng hoặc việc bị quên chủ yếu nằm ngoài app ghi chú (Giả thuyết B).

- **Điều gì phải đúng để giả thuyết đứng vững:**
  1. Hành vi ghi nhanh bằng chữ/ảnh/tin nhắn tự gửi diễn ra thực tế và lặp lại trong tuần.
  2. Đầu việc bị trôi lẫn trong ghi chú/ảnh chụp và người dùng không rà lại cuối ngày.
  3. Việc đó gây hậu quả thật (mất thời gian lục tìm, sót việc hoặc trễ deadline).

- **Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**
  1. User tìm lại rất nhanh (vài giây cuộn/search) và hiếm khi sót việc.
  2. Việc bị quên chủ yếu nằm ở nhóm chat/Zalo người khác hoặc email chứ không nằm trong ghi chú cá nhân.
  3. Cách tự xoay xở hiện tại (ghim tin nhắn, đặt báo thức, lịch) đã đủ ổn, hoặc nhắc dồn vào buổi tối gây phiền/không cần thiết.

### Solution Parking Lot (5 hướng giải pháp brainstorm — để sang một bên khi phỏng vấn)

| # | Hướng giải quyết có thể có | AI / Không sử dụng AI |
| --- | --- | --- |
| 1 | Nút đánh dấu "việc cần làm" 1 chạm ngay tại lúc ghi hoặc chụp màn hình để tách sẵn sang 1 tab riêng. | Không sử dụng AI |
| 2 | Quy ước ký hiệu/hashtag thủ công (vd: `#todo`) kèm bộ lọc nhanh. | Không sử dụng AI |
| 3 | Nhắc nhẹ cố định cuối ngày để người dùng tự lướt lại các ghi chú mới trong ngày (1–2 phút) và tự ghim việc quan trọng. | Không sử dụng AI |
| 4 | Tự động đọc ghi chú mỗi tối bằng AI, trích việc cần làm, đoán hạn chót và đặt nhắc việc (hướng directive gốc). | AI |
| 5 | Tự động phát hiện đầu việc ngay tại thời điểm ghi/chụp (realtime) và hỏi xác nhận đặt nhắc ngay thay vì đợi đến cuối ngày. | AI |
