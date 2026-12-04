# Tem QR – của ctHiep

Biến mã QR khô khan thành **con tem có hình**. Bạn chọn một bức ảnh, trang sẽ tạo một mã QR có hình đó nằm bên trong, rồi đóng khung như con tem cổ, có răng cưa, chữ và dấu bưu điện.

- Miễn phí hoàn toàn, không cần tài khoản, không có hình mờ.
- Ảnh được xử lý ngay trong trình duyệt và **không tải lên đâu cả**.
- Mã QR là mã tĩnh: đường link được ghi thẳng vào mã, nên dùng được mãi mãi.
- Giao diện tiếng Việt, dùng được trên điện thoại (iPhone, Android) và máy tính.

## Cách đưa lên GitHub Pages (không cần cài gì)

1. Đăng nhập [github.com](https://github.com), bấm **New repository**, đặt tên, ví dụ `tem-qr`. Chọn **Public** rồi bấm **Create repository**.
2. Trong trang repository vừa tạo, bấm **uploading an existing file**. Kéo 2 tệp `index.html` và `README.md` vào, rồi bấm **Commit changes**.
3. Vào **Settings → Pages**. Ở mục *Build and deployment*, phần *Source* chọn **Deploy from a branch**, phần *Branch* chọn **main** và thư mục **/ (root)**, rồi bấm **Save**.
4. Đợi khoảng 1–2 phút. Trang của bạn sẽ có địa chỉ dạng:
   `https://<tên-tài-khoản>.github.io/tem-qr/`

Gửi địa chỉ đó cho bất kỳ ai là họ dùng được ngay.

## Cách dùng

1. **Nội dung**: chọn một trong 3 loại:
   - **Đường link**: dán link. Link càng ngắn thì mã càng thưa, và ảnh càng hiện rõ.
   - **Wi‑Fi**: nhập tên Wi‑Fi và mật khẩu. Khách mở Camera trên iPhone hoặc Android, quét mã là vào được mạng, không cần gõ mật khẩu. Mật khẩu không được lưu lại trên trang.
   - **Chuyển khoản**: chọn ngân hàng, nhập số tài khoản, số tiền (không bắt buộc) và nội dung (không bắt buộc). Mã theo chuẩn **VietQR** của NAPAS, nên quét được bằng mọi ứng dụng ngân hàng ở Việt Nam. Mã chỉ chứa thông tin tài khoản: tiền chỉ chuyển khi người quét tự xác nhận trong app của họ. **Trước khi in, hãy tự quét bằng app ngân hàng và kiểm tra tên chủ tài khoản hiện ra.**
2. **Hình ảnh**: chọn ảnh, rồi chỉnh phóng to, độ sáng, tương phản, độ ngả màu cũ…
3. **Vùng chủ thể**: khoanh phần quan trọng của ảnh (có thể kéo trực tiếp trên ảnh xem trước). Chấm QR ở vùng đó sẽ nhạt hơn để hình hiện rõ.
4. **Chấm QR**: chỉnh cỡ chấm, độ đậm, mức *Bảo vệ quét* và màu sắc.
5. **Khung tem**: chọn Không khung, Thẻ bo góc, Tem hoặc Tem cổ. Kiểu Tem cổ cho phép sửa chữ dưới tem, mệnh giá và chữ trên con dấu.
6. **Tải về**: chọn cỡ ảnh rồi bấm *Tải ảnh PNG*. Trên iPhone, nếu ảnh không tự lưu, hãy nhấn giữ ảnh hiện ra bên dưới rồi chọn *Lưu vào Ảnh*.

Dưới ảnh xem trước luôn có dòng báo khả năng quét: xanh là tốt, vàng là tạm được, đỏ là khó quét. **Trước khi in, hãy luôn thử quét bằng hai điện thoại khác nhau.**

## Nguyên lý

Một mã QR gồm nhiều ô vuông đen trắng, nhưng máy quét chủ yếu chỉ đọc **điểm giữa** của mỗi ô. Vì vậy ứng dụng đặt bức ảnh làm nền, rồi thay mỗi ô bằng một **chấm nhỏ** ở tâm ô (chấm đen cho ô đen, chấm trắng cho ô trắng). Phần còn lại của ô để lộ ảnh ra. Ba ô vuông định vị lớn ở góc, ô căn chỉnh và vạch nhịp vẫn được giữ đặc để điện thoại nhận ra mã. Mã dùng mức chống lỗi cao nhất (H), nên vẫn đọc đúng khi khoảng 30% số ô bị ảnh làm nhiễu.

Toàn bộ chương trình nằm trong một tệp `index.html`, kể cả bộ tạo mã QR, và không cần máy chủ. Bộ đọc thử *jsQR* được tải từ cdn.jsdelivr.net để kiểm tra mã. Nếu không tải được, trang vẫn tự đo độ rõ của mã bằng cách đọc màu ở tâm từng ô.

## Bản quyền ảnh

Mã bạn tạo ra là của bạn, kể cả khi dùng cho kinh doanh. Chỉ cần bạn có quyền sử dụng bức ảnh mình đưa vào.

## Tác giả

© ctHiep – [facebook.com/cthiep](https://facebook.com/cthiep). Bản quyền ứng dụng Tem QR thuộc về ctHiep.
