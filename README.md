# SheetDocs — Excel → Word (mỗi dòng một file)

**Tiếng Việt** · [English](README.en.md)

Web app một-file, chạy **hoàn toàn trong trình duyệt**. Đọc danh sách từ Excel, điền vào một
template Word theo tên cột, xuất ra mỗi dòng một file `.docx` rồi tải về dưới dạng `.zip`.
Dữ liệu không gửi lên server nào cả, dùng offline được, các thư viện đã nhúng sẵn trong file.

## Dùng thử ngay
1. Mở `index.html` bằng trình duyệt (nháy đúp là được).
2. Kéo `sample_data.xlsx` vào ô số 1.
3. Kéo `sample_template.docx` vào ô số 2.
4. Xem trước, chỉnh quy tắc đặt tên nếu muốn, bấm **Tạo … & tải .zip**.

## Giao diện
Hai cột: bên trái là hai ô nạp file, bên phải là khung xem trước dính theo màn hình — sửa quy tắc đặt
tên hay đổi dòng là thấy kết quả ngay, không phải cuộn. Thanh tiêu đề dính trên, thanh chân trang cố
định dưới đáy màn hình. Màn hình dưới 1080px tự gộp về một cột.
- Số bước chuyển thành dấu ✓ khi xong, thành **!** đỏ nếu còn placeholder chưa có cột tương ứng.
- Thanh đo `x/y khớp` cho biết mức khớp giữa placeholder trong Word và cột trong Excel.
- Phím tắt: `←` `→` đổi dòng xem trước, `⌘/Ctrl + Enter` xuất tất cả.

## Song ngữ Việt / English
Công tắc **VI / EN** ở góc phải thanh tiêu đề dịch toàn bộ chữ trên trang, kể cả chữ do JS sinh ra
(thống kê dòng/cột, thanh đo khớp, nhãn nút, mọi thông báo lỗi). Lần đầu mở, app chọn ngôn ngữ theo
cài đặt trình duyệt (`vi*` → tiếng Việt, còn lại → English); sau đó nó nhớ lựa chọn của bạn trong
`localStorage`. Đổi ngôn ngữ giữa lúc đang làm **không mất trạng thái**: file đã nạp, sheet, dòng đang
xem, quy tắc đặt tên đều giữ nguyên.

Token số thứ tự nhận cả `{STT}`, `{NO}`, `{INDEX}`, `{ROW}` — nên quy tắc đặt tên viết ở ngôn ngữ nào
cũng chạy, đổi qua lại không hỏng.

## Sửa file rồi tải lại
Sau khi đã nạp, mỗi ô có nút **Tải lại**: sửa Excel/Word trong Office, lưu lại, bấm Tải lại là
đọc bản mới ngay — không phải chọn file lại. Sheet đang chọn và dòng đang xem trước được giữ nguyên.
Nút này chỉ chắc chắn đọc được bản mới khi trình duyệt hỗ trợ File System Access API (Chrome, Edge);
ở trình duyệt khác, nếu file đã bị ghi đè thì sẽ có thông báo mời chọn lại file.

## Quy tắc cốt lõi
- **Dòng đầu tiên của Excel là tiêu đề cột.** Tên cột chính là tên biến.
- Trong file Word, chỗ cần điền viết dạng `{TênCột}`, ví dụ: `Kính gửi {HoTen}, mã số {MaSo}`.
- Tên cột trùng khớp với tên trong `{ }` (phân biệt hoa/thường, nên tránh dấu cách).
- Placeholder không có cột tương ứng sẽ được để trống (không in ra chữ "undefined").

## Đặt tên file đầu ra
Ô "Quy tắc đặt tên file" dùng token `{TênCột}`, phần còn lại giữ nguyên. Ví dụ:
`{MaSo}_{HoTen}` → `001_Nguyễn Văn An.docx`. Có token đặc biệt `{STT}` = số thứ tự dòng.
Ký tự không hợp lệ cho tên file sẽ tự bị loại; tên trùng sẽ được thêm hậu tố `_2`, `_3`…

## Deploy (tùy chọn)
Chỉ có một file tĩnh nên host ở đâu cũng được: kéo `index.html` lên GitHub Pages, Netlify,
Vercel, hay bất kỳ web server nào. Không cần build, không cần backend.

## Ghi chú kỹ thuật
- Đọc Excel: SheetJS. Điền Word: docxtemplater + PizZip. Đóng gói: JSZip. Tất cả nhúng inline.
- Chỉ điền text đơn giản. Nếu sau này cần bảng lặp theo danh sách hoặc chèn ảnh động, docxtemplater
  hỗ trợ được — nói mình một tiếng để mở rộng.
