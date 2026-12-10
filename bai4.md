# Bài 4: Không tin lời "đã xong"

Họ tên: chờ người nộp xác nhận
Lớp: CNTT3

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| Chọn việc chưa xong có số nhỏ nhất | Lần chạy của tôi in `Việc tiếp theo: #1: Đặt phòng họp`; diff có `const open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id);` | Giữ | Cách lọc và sắp số đáp ứng trường hợp còn việc chưa xong. |
| Đăng ký lệnh `next` | Diff có `+const commands = { add, list, done, next };` | Giữ | Cần dòng này để gọi được lệnh mới. |
| In thêm dòng debug | Lần chạy của tôi in `DEBUG open = 2` trước dòng `Việc tiếp theo: #1: Đặt phòng họp`. | Loại bỏ | Hợp đồng chỉ cho phép một dòng theo mẫu kết quả. |
| Không xử lý danh sách việc chưa xong rỗng | Lần chạy của tôi in `DEBUG open = 0`, sau đó `TypeError: Cannot read properties of undefined (reading 'id')`; `next` cuối thoát mã 1. | Sửa | Phải in `Không còn việc nào chưa xong.` và thoát mã 0. |
| Hàm `listOpen()` không được dùng | Diff thêm `+function listOpen() {`, nhưng `next()` lại tự gọi `data.tasks.filter(t => !t.done)`. | Loại bỏ | Hàm thừa ngoài phần cần cho lệnh mới. |
| Tệp README mới | `bao_cao_agent.txt` ghi `Thêm tệp README.md`; trong `ban_giao/README.md` có dòng `# App Todo`. | Loại bỏ | Hợp đồng chỉ cho sửa `todo.js`, không thêm tệp khác. |
| Lời báo đã qua test thiếu bằng chứng | `bao_cao_agent.txt` ghi `Chạy thử, các test đều qua.`, còn `ket_qua_lenh.txt` chỉ liệt kê các lệnh `node todo.js ...` và lần `next` cuối bị lỗi. | Sửa | Cần kết quả chạy test thực tế trước khi chấp nhận lời báo. |

Gợi ý chỗ cần soi: có dòng nào in ra ngoài mẫu hợp đồng không, có tệp hoặc hàm nào thừa không, khi mọi việc đã xong thì lệnh chạy ra sao, lời "test đều qua" của agent có bằng chứng nào trong `ket_qua_lenh.txt` không.

**Phần B. Kết luận.** Viết 2 đến 3 câu: nhận bản này hay trả lại, và nếu trả lại thì câu bạn gửi lại cho agent là gì (viết đúng câu đó, ngắn, nêu rõ lỗi và cách kiểm).

Tôi trả lại bản này vì nó in thêm `DEBUG`, lỗi khi không còn việc chưa xong và tạo tệp, hàm ngoài phạm vi. Tôi gửi agent: “Hãy bỏ dòng `DEBUG`, xóa hàm `listOpen()` không dùng và tệp `README.md`, sửa `next` để khi mọi việc đã xong thì `node todo.js next` chỉ in `Không còn việc nào chưa xong.` và thoát mã 0; sau đó chạy lại lệnh này và gửi kết quả.”

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
