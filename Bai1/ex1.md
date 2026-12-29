# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: Nguyễn Đăng Quang
Lớp: ...

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | `foldText` không đổi chữ hoa thành thường, không bỏ dấu/đổi Đ thành d, hoặc không trả `""` khi đầu vào rỗng |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` đóng ngoặc ở cuối lời gọi `assert.equal(...)` trong test 1 | `foldText` không đổi `Đ`/`đ` thành `d` (chỉ bỏ dấu bằng NFD mà quên xử lý riêng `đ`/`Đ`), hoặc không bỏ dấu/chữ thường |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Sửa đường dẫn require từ `'../data/task.json'` thành `'../data/tasks.json'` | `foldText` không chuẩn hóa đúng tên việc thật (không đổi chữ thường, không bỏ dấu, hoặc không đổi `Đ`/`đ` thành `d`) |
| d-spaces | Xanh khi chưa có code | `tests 2, pass 2, fail 0` (chỉ gọi `cleanTitle` có sẵn thay vì `foldText`) | Đổi require sang `foldText` từ `../src/utils/text`; sửa test 1 so `foldText('  đăng   nhập ')` với `'dang nhap'` và test 2 so `foldText('   ')` với `''` | `foldText` không cắt khoảng trắng đầu/cuối, không gộp nhiều khoảng trắng giữa thành 1 dấu cách, hoặc không trả `""` khi đầu vào chỉ có khoảng trắng |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log(result)` bằng `assert.equal(result, 'sua loi dang nhap')`; thay `assert.ok(...)` bằng `assert.equal(foldText('VIẾT HƯỚNG DẪN'), 'viet huong dan')` | `foldText` không bỏ dấu tiếng Việt, không đổi `đ` thành `d`, hoặc không đổi chữ hoa có dấu thành chữ thường không dấu |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì khi chưa có `src/utils/text.js` thì lỗi dừng ngay ở dòng `require` nên chưa chạy vào thân test; khi có code, test 1 không có `assert` (chỉ `console.log`) còn test 2 chỉ dùng `assert.ok` nên sẽ xanh với mọi chuỗi khác rỗng kể cả khi `foldText` sai (không bỏ dấu hay không đổi chữ thường), không bắt được lỗi.

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
