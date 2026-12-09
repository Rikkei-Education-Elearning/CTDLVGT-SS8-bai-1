# Phân tích lỗi: thống kê thời lượng danh sách phát

## 1. 8:48 là bao nhiêu giây? Thiếu bài nào?

`8:48 = 8 × 60 + 48 = 528` giây. Tổng đúng là 743 giây, chênh `743 - 528 = 215` giây, đúng bằng thời lượng bài `ZM001 - 215`. Do đó vòng lặp đã bỏ qua node đầu tiên: `current` khởi tạo từ `playlist.head.next` thay vì `playlist.head`.

## 2. Khởi tạo `current` và danh sách rỗng

Khởi tạo bằng `current = playlist.head`. Với danh sách rỗng, `head` là `None`, vòng lặp không chạy và `total_seconds` trả về `0`; không có lỗi truy cập `.next`.

## 3. Kiểu so sánh trong `longest_song`

`split(" - ")[1]` trả về chuỗi, nên mã cũ so sánh chuỗi theo thứ tự từ điển (từng ký tự từ trái sang), không so sánh giá trị số. Vì ký tự `'9'` đứng sau `'2'`, chuỗi `"95"` lớn hơn `"248"` dù 95 nhỏ hơn 248. Cần chuyển hai thời lượng sang `int` trước khi so sánh.

## 4. Trường hợp 95 và 1000 giây

Với phép so sánh chuỗi cũ, `"1000"` được xem là nhỏ hơn `"95"`, nên mã chọn `ZM001 - 95`. Phép so sánh đúng là `int(current.value.split(" - ")[1]) > int(best.value.split(" - ")[1])`, kết quả chọn `ZM002 - 1000`.

## 5. Hai bài bằng thời lượng

Sau khi so sánh bằng số, điều kiện vẫn dùng dấu `>`. Khi bằng nhau điều kiện sai, `best` không đổi nên giữ bài đứng trước.

## 6. Danh sách rỗng trong `longest_song`

Kiểm tra `if playlist.head is None: return None` trước khi đọc `head.value` hoặc `head.next`. Điều này tránh truy cập thuộc tính trên `None`.

## 7. Định dạng phút:giây

`str(5)` tạo chuỗi `"5"`, vì thế phép nối cũ cho `3:5`. Định dạng `f"{minutes}:{rest:02d}"` thêm số 0 bên trái và luôn dành hai chữ số cho phần giây, ví dụ `3:05` và `1:00`.

## 8. Tác động lên danh sách và Big-O

Ba hàm chỉ đọc các node, không thay đổi liên kết, dữ liệu hay kích thước danh sách. `total_seconds` và `longest_song` duyệt tối đa n node nên đều có thời gian `O(n)`; `format_duration` thực hiện một số phép toán số học và có thời gian `O(1)`.
