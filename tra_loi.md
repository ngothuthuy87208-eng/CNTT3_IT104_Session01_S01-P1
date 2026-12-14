# Phân tích địa chỉ trang "Đăng ký phòng tự học"

## 1. Dự đoán kết quả khi mở từng địa chỉ

| Ký hiệu | Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao |
| ----- | ----- | ----- | ----- | ----- |
| A | `file:///D:/phong-tu-hoc/index.html` | Chỉ máy có tệp ở đúng đường dẫn đó | Nếu có tệp đúng đường dẫn thì hiện nội dung trang HTML; nếu không có tệp thì báo lỗi không tìm thấy tệp/đường dẫn | Giao thức `file:///` trỏ trực tiếp tới tệp cục bộ trên ổ đĩa `D:` của máy người dùng, không đi qua máy chủ mạng nên người khác hoặc máy không có tệp ở đường dẫn đó không mở được |
| B | `https://kytucxa.example/phong-tu-hoc/index.html` | Những ai có kết nối mạng và truy cập được vào máy chủ lưu trang khi tên miền này hoạt động thật | Nội dung trang "Đăng ký phòng tự học" (nếu máy chủ phản hồi hợp lệ và tệp `index.html` tồn tại đúng đường dẫn) | Địa chỉ dùng giao thức `https://`, tên miền máy chủ `kytucxa.example` và đường dẫn đầy đủ tới tệp `/phong-tu-hoc/index.html` trên máy chủ |
| C | `https://kytucxa.example/phong-tu-hoc/indx.html` | Không ai mở được đúng trang mong muốn (dù có kết nối tới máy chủ nếu tên miền hoạt động) | Trang báo lỗi không tìm thấy tài nguyên (thường là lỗi 404 Not Found từ máy chủ) | Tên tệp bị gõ sai chính tả thành `indx.html` (thiếu chữ `e`) so với tệp `index.html` trên máy chủ |

## 2. Tách địa chỉ B thành ba phần và công dụng của từng phần

Địa chỉ B: `https://kytucxa.example/phong-tu-hoc/index.html`

1. **Giao thức (`https://`)**: Cho biết trình duyệt sử dụng giao thức HTTP được mã hóa bảo mật (HTTPS) để trao đổi dữ liệu với máy chủ.

2. **Tên miền / Máy chủ (`kytucxa.example`)**: Cho biết máy chủ web đích trên mạng mà trình duyệt cần tìm tới (thông qua phân giải tên miền) để gửi yêu cầu lấy tài nguyên.

3. **Đường dẫn tài nguyên (`/phong-tu-hoc/index.html`)**: Cho biết vị trí và tên tệp cụ thể (`index.html` trong thư mục `/phong-tu-hoc/`) mà trình duyệt yêu cầu máy chủ gửi về.

## 3. Tự kiểm dự đoán về địa chỉ A

Khi mở thử một địa chỉ `file:///` trỏ tới tệp không có thật trên máy (ví dụ: `file:///D:/phong-tu-hoc/khong-co-that-12345.html`), trình duyệt hiển thị thông báo lỗi / mã lỗi như sau:

* Mã / thông báo lỗi trên trình duyệt: `ERR_FILE_NOT_FOUND` (trên trình duyệt nhân Chromium như Chrome/Edge, hiển thị trang lỗi *"Không tìm thấy tệp"* với mã lỗi `ERR_FILE_NOT_FOUND`).

*(Lưu ý: Vì bạn đang tự kiểm trên máy của mình nên hãy thay dòng mã lỗi trên bằng mã lỗi thực tế bạn thấy trên trình duyệt của mình khi mở đường dẫn `file:///` không tồn tại).*

## 4. Địa chỉ dán lên bảng tin

Chọn địa chỉ **B** (`https://kytucxa.example/phong-tu-hoc/index.html`), vì đây là địa chỉ dùng giao thức mạng `https://` trỏ tới máy chủ chung và viết đúng tên tệp `index.html` để mọi người trong ký túc xá đều có thể truy cập cùng một trang đăng ký.