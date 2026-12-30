# Bài 06: Gom đoạn đọc dữ liệu bị chép ba lần

## 1. Ba chỗ đọc dữ liệu trước khi đổi

Cả ba đường đều chép lại đoạn gom dữ liệu gửi lên rồi `JSON.parse`, nhưng xử lý dữ liệu trống khác nhau:

| Đường gọi | Dữ liệu trống | `{bad` | `null` |
|---|---|---|---|
| Đặt lịch | 400 "Dữ liệu không hợp lệ" | 400 "Dữ liệu không hợp lệ" | 400 "Thông tin chưa hợp lệ" |
| Hủy lịch | 200, hủy một buổi | 400 "Dữ liệu không hợp lệ" | 200, hủy một buổi |
| Đổi giờ | 400 "Giờ kết thúc phải sau giờ bắt đầu" | 400 "Dữ liệu không hợp lệ" | 400 "Giờ kết thúc phải sau giờ bắt đầu" |

Sau khi đổi, bảng này vẫn đúng từng ô.

## 2. Đã đổi gì

Chỉ sửa `server/index.js`, trong một commit riêng (`evidence/06-refactor-commit.txt`). Hàm dùng chung là `readJsonBody(request, {allowBlank})`:

- Trả `null` khi dữ liệu không phải JSON hợp lệ; nơi gọi trả 400.
- Mặc định coi dữ liệu trống là không hợp lệ. Đường đặt lịch dùng cách này.
- `allowBlank: true` coi dữ liệu trống như `{}`. Đường hủy và đổi giờ dùng cách này.

Đường mới tuần sau chỉ cần gọi hàm này và chọn có cho phép dữ liệu trống hay không.

## 3. Chứng minh web trả lời y như trước

| Bước kiểm | Trước khi đổi | Sau khi đổi | Bằng chứng |
|---|---|---|---|
| `npm test` | 27/27 qua | 27/27 qua | `evidence/01-tests-before.txt`, `evidence/03-tests-after.txt` |
| `capture-responses.js` | 15 câu trả lời | 15 câu trả lời | `before.txt`, `after.txt` |
| `git diff --no-index before.txt after.txt` | | Không khác dòng nào, exit code 0 | `evidence/05-diff.txt` |

Kiểm thêm: gửi 19 kiểu dữ liệu (trống, khoảng trắng, `null`, `false`, `0`, chuỗi, mảng, `scope` lạ...) vào cả ba đường, một lần trên mã cũ và một lần trên mã mới. Hai kết quả giống hệt nhau (mã ngẫu nhiên của chuỗi lịch được thay bằng `<uuid>` để so được). Kết quả: `evidence/07-wider-comparison.txt`.

Không sửa file test, không thêm tính năng.

## 4. Thấy nhưng không sửa

Hủy lịch với dữ liệu trống hoặc `null` vẫn hủy lịch thật. Đây là hành vi có sẵn, và đề yêu cầu giữ nguyên.
