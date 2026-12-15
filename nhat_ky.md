# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Họ tên: Phạm Ngọc Duy
Lớp: CNTT3

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở Thẻ Elements.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Câu hỏi thường gặp"  | Giữ | Cùng cấp với mục "Đăng ký" , đặt đúng vị trí sau mục "Đăng ký" và trước đường kẻ ngang  cuối trang | Script : mục "Dàn ý của trang khớp với đề" đạt |
| Các cặp  và  bọc từng câu hỏi và câu trả lời | Loại bỏ | Nằm ngoài phạm vi kiến thức Session 01 (đề yêu cầu mỗi câu hỏi là một mục con kèm một đoạn trả lời bằng các thẻ cơ bản đã học) | DevTools thẻ Elements: hiển thị thẻ  và  thay vì cặp tiêu đề mục con  |
| Thẻ  bọc quanh mỗi câu hỏi và thuộc tính  | Loại bỏ | Nằm ngoài phạm vi Session 01 (chưa học thẻ ,  và CSS inline ) | Trình kiểm tra W3C: mã đạt chuẩn cú pháp nhưng không tuân thủ giới hạn thẻ HTML cơ bản của buổi học; thẻ Elements hiển thị thuộc tính  |
| 3 tiêu đề mục con cho từng câu hỏi và 3 thẻ  chứa nội dung trả lời | Giữ | Đúng cấu trúc mục con và đoạn văn theo yêu cầu đề bài, chỉ dùng thẻ HTML cơ bản của Session 01 | Trình kiểm tra W3C: "Document checking completed. No errors or warnings to show." và Script : đạt toàn bộ kiểm tra dàn ý |

## Câu lệnh đã gửi cho AI

Hãy viết đoạn mã HTML cho mục lớn "Câu hỏi thường gặp" (gồm 3 câu hỏi phổ biến về sự kiện giải chạy và đoạn trả lời tương ứng) để đặt sau mục "Đăng ký" và trước đường kẻ ngang cuối trang. Lưu ý: Chỉ sử dụng các thẻ HTML cơ bản của Session 01 như tiêu đề mục lớn, tiêu đề mục con và đoạn văn, tuyệt đối không dùng CSS, thẻ div hay các thẻ nâng cao khác.