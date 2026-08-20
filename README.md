<div align="center">

<img src="assets/logo.svg" alt="SheetDocs" width="88" height="88">

# SheetDocs

**Một danh sách Excel → mỗi dòng một file Word.**

Web app một-file, chạy hoàn toàn trong trình duyệt. Đọc bảng tính, điền vào template Word
theo tên cột, xuất mỗi dòng một `.docx` rồi tải về dưới dạng `.zip`.

[![License: MIT](https://img.shields.io/badge/License-MIT-2436C6.svg)](LICENSE)
[![Một file HTML](https://img.shields.io/badge/build-kh%C3%B4ng%20c%E1%BA%A7n-177C43.svg)](#triển-khai)
[![Chạy offline](https://img.shields.io/badge/offline-100%25-177C43.svg)](#quyền-riêng-tư)
[![Không CDN](https://img.shields.io/badge/CDN-kh%C3%B4ng%20g%E1%BB%8Di-E8431F.svg)](#quyền-riêng-tư)

**Tiếng Việt** · [English](README.en.md)

</div>

---

Dữ liệu không gửi lên bất kỳ server nào. Toàn bộ thư viện — kể cả phông chữ — đã nhúng sẵn
trong file, nên mở bằng cách nháy đúp cũng chạy, không cần mạng, không cần cài đặt.

## Mục lục

- [Bắt đầu nhanh](#bắt-đầu-nhanh)
- [Tính năng](#tính-năng)
- [Cách hoạt động](#cách-hoạt-động)
- [Cú pháp template](#cú-pháp-template)
- [Đặt tên file đầu ra](#đặt-tên-file-đầu-ra)
- [Phím tắt](#phím-tắt)
- [Song ngữ Việt / English](#song-ngữ-việt--english)
- [Sửa file rồi tải lại](#sửa-file-rồi-tải-lại)
- [Quyền riêng tư](#quyền-riêng-tư)
- [Triển khai](#triển-khai)
- [Cấu trúc dự án](#cấu-trúc-dự-án)
- [Bên dưới chạy bằng gì](#bên-dưới-chạy-bằng-gì)
- [Giới hạn hiện tại](#giới-hạn-hiện-tại)
- [Xử lý sự cố](#xử-lý-sự-cố)
- [Trình duyệt hỗ trợ](#trình-duyệt-hỗ-trợ)
- [Đóng góp](#đóng-góp)
- [Giấy phép](#giấy-phép)

## Bắt đầu nhanh

```bash
git clone https://github.com/trungdq260993/sheet-docs.git
cd sheet-docs
open app.html          # macOS · Linux dùng xdg-open · Windows dùng start
```

Không muốn clone thì tải riêng `app.html` về rồi nháy đúp — chỉ mình nó là đủ chạy.

Thử ngay với dữ liệu mẫu có sẵn trong repo:

1. Kéo `sample_data.xlsx` vào ô số **1**.
2. Kéo `sample_template.docx` vào ô số **2**.
3. Xem trước, chỉnh quy tắc đặt tên nếu muốn.
4. Bấm **Tạo … & tải .zip**.

File mẫu có hai bộ, dùng theo cặp: bộ không hậu tố đặt tên cột tiếng Việt
(`MaSo`, `HoTen`…), bộ `*.en.*` đặt tên cột tiếng Anh (`StudentID`, `FullName`…).
Cùng một mẫu giấy, cùng bố cục, chỉ khác phần chữ.

> [!TIP]
> `index.html` là trang giới thiệu kèm hướng dẫn đầy đủ, song ngữ — mở bằng trình duyệt.

## Tính năng

- **Trộn hàng loạt** — mỗi dòng Excel thành một file Word riêng, tải về trong một `.zip`.
- **Giữ nguyên trình bày** — font, cỡ chữ, bảng, header/footer của template không suy suyển.
- **Xem trước trực tiếp** — thấy văn bản đã điền của từng dòng trước khi xuất, chỗ điền được tô sáng.
- **Kiểm tra mức khớp** — thanh đo `x/y khớp` và chip màu cho biết placeholder nào chưa có cột tương ứng.
- **Đặt tên file theo mẫu** — dùng token `{TênCột}`, tự lọc ký tự cấm, tự xử lý tên trùng.
- **Nhiều sheet** — chọn sheet ngay trên giao diện, đổi sheet là tính lại tức thì.
- **Nhảy tới dòng bất kỳ** — gõ số dòng vào ô giữa hai nút ‹ ›, khỏi bấm từng dòng.
- **Kéo thả vào đâu cũng được** — thả file ở bất kỳ chỗ nào trên trang, app tự phân về đúng ô
  theo phần mở rộng; thả cả hai file một lượt cũng được.
- **Tự bỏ dòng trống** — dòng rỗng hoặc chỉ có khoảng trắng bị loại, không sinh ra file `.docx` rỗng.
- **Nhớ quy tắc đặt tên** — lần sau mở lại vẫn còn, miễn là quy tắc còn khớp cột của bảng tính mới.
- **Huỷ giữa chừng** — đang xuất danh sách dài mà đổi ý thì bấm **Huỷ**; rời trang lúc đang chạy
  cũng được hỏi lại.
- **Tải lại tại chỗ** — sửa file trong Office rồi bấm **Tải lại**, không phải chọn lại file.
- **Song ngữ VI / EN** — đổi ngôn ngữ giữa chừng không mất trạng thái đang làm.
- **Xuất thử một dòng** — kiểm tra một file trước khi chạy cả danh sách.
- **Offline tuyệt đối** — không backend, không CDN, không telemetry.

## Cách hoạt động

```mermaid
flowchart LR
    A["📊 Danh sách Excel<br/>.xlsx · .xls · .csv"] --> C
    B["📄 Template Word<br/>.docx có placeholder"] --> C
    C{{"SheetDocs<br/>chạy trong trình duyệt"}} --> D["📁 file_1.docx<br/>file_2.docx<br/>file_N.docx"]
    D --> E["🗜️ ket_qua.zip"]
```

Dòng đầu tiên của bảng tính là tiêu đề cột. Mỗi tên cột trở thành một biến; trong Word,
chỗ nào viết `{TênCột}` thì chỗ đó được thay bằng giá trị ô của dòng đang xử lý.

## Cú pháp template

**Excel** — dòng đầu là tiêu đề cột:

| MaSo | HoTen         | DonVi          | NgayCap    |
| ---- | ------------- | -------------- | ---------- |
| 001  | Nguyễn Văn An | Phòng Kỹ thuật | 14/08/2026 |
| 002  | Trần Thị Bình | Phòng Kế toán  | 14/08/2026 |

**Word** — viết placeholder vào chỗ cần điền:

```text
Kính gửi ông/bà {HoTen},
Đơn vị: {DonVi} — mã số {MaSo}.
Cấp ngày {NgayCap}.
```

**Kết quả** — `001_Nguyễn Văn An.docx`:

```text
Kính gửi ông/bà Nguyễn Văn An,
Đơn vị: Phòng Kỹ thuật — mã số 001.
Cấp ngày 14/08/2026.
```

### Quy tắc

| Quy tắc | Chi tiết |
| --- | --- |
| Phân biệt hoa/thường | `{HoTen}` ≠ `{hoten}`. Chắc nhất là copy tên cột từ Excel dán sang Word. |
| Tránh dấu cách | Đặt `HoTen` thay vì `Ho Ten`; app cảnh báo riêng khi tên cột có dấu cách. |
| Thiếu cột → để trống | Placeholder không có cột tương ứng cho ra khoảng trắng, không in `undefined`. |
| Dùng lại thoải mái | Một tên cột xuất hiện bao nhiêu chỗ trong template cũng được. |
| Quét toàn bộ tài liệu | Placeholder trong bảng, header/footer, text box đều nhận. |
| Giá trị lấy như Excel hiển thị | Muốn ngày ra `14/08/2026`, định dạng cột đó trong Excel là xong. |

## Đặt tên file đầu ra

Ô **Quy tắc đặt tên file** nhận token `{TênCột}`; phần chữ ngoài ngoặc giữ nguyên.

| Token | Cho ra | Ví dụ |
| --- | --- | --- |
| `{TênCột}` | Giá trị ô của dòng đó | `{HoTen}` → `Nguyễn Văn An` |
| `{STT}` | Số thứ tự dòng, bắt đầu từ 1 | `{STT}` → `1`, `2`, `3`… |
| `{NO}` `{INDEX}` `{ROW}` | Y hệt `{STT}`, dùng khi viết tiếng Anh | `file_{NO}` → `file_1` |

Ví dụ: `QĐ-{MaSo}-2026` → `QĐ-001-2026.docx`

- Ký tự `\ / : * ? " < > |` không hợp lệ trong tên file sẽ tự bị loại.
- Tên trùng được thêm hậu tố `_2`, `_3`…
- Quy tắc cho ra chuỗi rỗng thì file lấy tên dự phòng `file_1.docx`.
- Nạp Excel xong, app tự dò cột kiểu mã số và họ tên rồi gợi ý sẵn một quy tắc.

## Phím tắt

| Phím | Tác dụng |
| --- | --- |
| <kbd>←</kbd> <kbd>→</kbd> | Đổi dòng đang xem trước |
| <kbd>⌘</kbd> / <kbd>Ctrl</kbd> + <kbd>Enter</kbd> | Tạo tất cả & tải `.zip` |

Danh sách dài thì gõ thẳng số dòng vào ô giữa hai nút ‹ › rồi <kbd>Enter</kbd>.

## Song ngữ Việt / English

Công tắc **VI / EN** ở góc phải thanh tiêu đề dịch toàn bộ chữ trên trang, kể cả chữ do JS
sinh ra: thống kê dòng/cột, thanh đo khớp, nhãn nút, mọi thông báo lỗi.

- Lần đầu mở, app chọn theo cài đặt trình duyệt (`vi*` → tiếng Việt, còn lại → English),
  sau đó nhớ lựa chọn trong `localStorage`.
- Đổi ngôn ngữ giữa lúc đang làm **không mất trạng thái**: file đã nạp, sheet, dòng đang xem,
  quy tắc đặt tên đều giữ nguyên.
- Token số thứ tự nhận cả `{STT}`, `{NO}`, `{INDEX}`, `{ROW}`, nên quy tắc đặt tên viết ở
  ngôn ngữ nào cũng chạy, đổi qua lại không hỏng.

## Sửa file rồi tải lại

Sau khi đã nạp, mỗi ô có nút **Tải lại**: sửa Excel/Word trong Office, lưu lại, bấm Tải lại là
đọc bản mới ngay — không phải chọn file lại. Sheet đang chọn và dòng đang xem trước được giữ nguyên.

> [!NOTE]
> Nút này chắc chắn đọc được bản mới trên trình duyệt hỗ trợ File System Access API
> (Chrome, Edge). Ở trình duyệt khác, nếu file đã bị ghi đè thì app sẽ mời bạn chọn lại file.

## Quyền riêng tư

Bảng tính, template và kết quả đều nằm trong bộ nhớ trình duyệt. Không có backend, không có
lệnh gọi mạng nào lúc chạy — kể cả phông chữ cũng đã nhúng base64 vào file, nên trang không
gọi tới Google Fonts và không để lộ IP người dùng.

Thứ duy nhất còn lại giữa các lần mở là hai giá trị nhỏ trong `localStorage`: ngôn ngữ đang
chọn (`sheetdocs.lang`) và quy tắc đặt tên file dùng gần nhất (`sheetdocs.pattern`). Không có
nội dung bảng tính hay template nào được lưu — đóng tab là chúng rời khỏi bộ nhớ.

Muốn kiểm chứng: ngắt mạng rồi mở `app.html`, mọi thứ vẫn chạy đủ.

## Triển khai

Chỉ là file tĩnh, không có bước build, không có backend. Đưa cả thư mục lên là xong;
`index.html` ở gốc thành trang chủ, ứng dụng nằm ở `/app`.

`app.html` tự chứa nên chép riêng một mình vẫn chạy. Còn `index.html` cần đi kèm thư mục
`assets/` (ảnh minh hoạ) và các file `sample_*` (link tải dữ liệu mẫu).

| Đường dẫn | Nội dung |
| --- | --- |
| `/` | Trang giới thiệu + hướng dẫn |
| `/app` | Ứng dụng trộn Excel → Word |

**Cloudflare Pages** — kết nối repo trong **Workers & Pages → Create → Pages**, để trống
*Build command*, đặt *Build output directory* là `/`. Mỗi lần push lên nhánh `main` là Pages
tự deploy lại.

**GitHub Pages** — vào **Settings → Pages**, chọn nhánh `main` và thư mục `/ (root)`.
Trang sẽ chạy tại `https://<tên-tài-khoản>.github.io/sheet-docs/`.

**Nơi khác** — Netlify, Vercel, S3, hay bất kỳ web server nào: chép nguyên thư mục lên.

**Dùng trên máy, không cần host** — chỉ cần `app.html`, tải về nháy đúp là chạy. Chép riêng
một mình nó thì chỉ link *Giới thiệu & hướng dẫn* ở chân trang là gãy, chức năng không mất gì. Để trong thư
mục dùng chung của phòng thì ai cũng mở được.

## Cấu trúc dự án

```
sheet-docs/
├── index.html                  # Trang chủ — giới thiệu + hướng dẫn, song ngữ
├── app.html                    # Ứng dụng — một file, đã nhúng mọi thư viện và phông chữ
├── sample_data.xlsx            # Dữ liệu mẫu — tên cột tiếng Việt
├── sample_template.docx        # Template mẫu — tiếng Việt
├── sample_data.en.xlsx         # Dữ liệu mẫu — tên cột tiếng Anh
├── sample_template.en.docx     # Template mẫu — tiếng Anh
├── assets/logo.svg
├── assets/guide-vi.webp        # Ảnh chụp app có đánh số, dùng ở trang chủ (bản tiếng Việt)
├── assets/guide-en.webp        # Ảnh chụp app có đánh số, dùng ở trang chủ (bản tiếng Anh)
├── licenses/                   # Nguyên văn giấy phép của bên thứ ba
├── LICENSE                     # MIT
└── THIRD-PARTY-NOTICES.md      # Ghi công thư viện và phông chữ nhúng sẵn
```

## Bên dưới chạy bằng gì

| Thư viện | Vai trò | Giấy phép |
| --- | --- | --- |
| [SheetJS](https://github.com/SheetJS/sheetjs) | Đọc `.xlsx` / `.xls` / `.csv` | Apache-2.0 |
| [docxtemplater](https://github.com/open-xml-templating/docxtemplater) | Điền giá trị vào file Word | MIT |
| [PizZip](https://github.com/open-xml-templating/pizzip) | Mở và ghi lại cấu trúc `.docx` | MIT |
| [JSZip](https://github.com/Stuk/jszip) | Đóng gói kết quả thành `.zip` | MIT |
| [Space Grotesk](https://github.com/floriankarsten/space-grotesk) | Phông chữ tiêu đề (nhúng base64) | OFL-1.1 |

Tất cả nhúng inline trong `app.html`. Không `npm install`, không bundler, không lockfile.

## Giới hạn hiện tại

- Chỉ thay text đơn giản — chưa hỗ trợ bảng lặp theo danh sách hay chèn ảnh động
  (docxtemplater làm được, cần mở rộng thêm).
- Đầu ra là `.docx`, chưa xuất thẳng `.pdf`.
- Template phải là `.docx`; file `.doc` đời cũ cần Save As trước.
- Mọi thứ chạy bằng RAM của máy: vài trăm dòng thoải mái, hàng nghìn dòng thì ngốn bộ nhớ —
  nên chia thành nhiều đợt. Nếu khâu nén không đủ bộ nhớ, app báo lỗi và mở lại nút thay vì
  treo im. (Zip ngoài đóng gói kiểu `STORE` vì mỗi `.docx` bên trong vốn đã nén sẵn.)

## Xử lý sự cố

| Hiện tượng | Nguyên nhân thường gặp |
| --- | --- |
| Chip đỏ, số bước thành **!** | Placeholder không khớp tên cột: sai hoa/thường, thừa khoảng trắng, hoặc chọn nhầm sheet. |
| "Chưa tìm thấy placeholder nào" | Template không có `{ }` nào, hoặc file là `.doc` chứ không phải `.docx`. |
| "Template có lỗi cú pháp" | Thẻ `{ }` thiếu một bên ngoặc, hoặc lồng nhau kiểu `{a{b}}`. |
| Ngày tháng / số sai định dạng | Định dạng lại cột đó trong Excel rồi bấm **Tải lại**; app lấy đúng giá trị Excel hiển thị. |
| Nút **Tải lại** không thấy bản mới | Trình duyệt không hỗ trợ File System Access API — bấm **Đổi file** chọn lại. |
| Số file ít hơn số dòng trong Excel | Dòng rỗng hoặc chỉ chứa khoảng trắng bị bỏ qua — app báo đã bỏ bao nhiêu dòng ngay dưới ô số 1. |
| CSV mở ra chữ tiếng Việt bị hỏng dấu | File CSV không phải UTF-8. App tự giải mã UTF-8 (kể cả không BOM); bảng mã khác thì mở bằng Excel rồi Save As sang `.xlsx`. |
| Nén `.zip` báo lỗi giữa chừng | Danh sách quá lớn so với bộ nhớ còn trống — chia thành vài đợt nhỏ hơn rồi xuất lại. |

## Trình duyệt hỗ trợ

| Trình duyệt | Trộn & xuất | Nút Tải lại |
| --- | :---: | :---: |
| Chrome / Edge | ✅ | ✅ |
| Firefox | ✅ | ⚠️ mời chọn lại file |
| Safari | ✅ | ⚠️ mời chọn lại file |

Dưới 1080px giao diện tự gộp về một cột, dùng trên máy tính bảng và điện thoại vẫn được.

## Đóng góp

Rất hoan nghênh issue và pull request. Vì dự án cố tình giữ dạng một-file, xin lưu ý:

- Đừng thêm bước build hay dependency tải lúc chạy — `app.html` phải luôn **tự chứa**: mở
  thẳng bằng `file://` và không có mạng vẫn chạy đủ.
- `index.html` thì không tự chứa: nó dùng ảnh trong `assets/` và trỏ tới các file `sample_*`.
  Ràng buộc còn lại vẫn giữ — không gọi ra mạng ngoài, không CDN.
- Sửa giao diện app xong nhớ chụp lại `assets/guide-vi.webp` và `guide-en.webp` cho khớp:
  nạp cặp file mẫu, ẩn thanh header của app, gắn số 1–4 vào bốn ô, xuất WebP rộng 2144px
  (đúng gấp đôi khung hiển thị 1072px) và giữ hai bản cùng kích thước.
- Chuỗi hiển thị phải thêm cho **cả hai** ngôn ngữ trong từ điển `I18N`.
- Thư viện mới phải kèm ghi công trong `THIRD-PARTY-NOTICES.md`.

## Giấy phép

Mã nguồn SheetDocs phát hành theo giấy phép [MIT](LICENSE) — © 2026 Đặng Quang Trung.
Ảnh trong `assets/` và các file mẫu `sample_*` cũng do dự án tự tạo nên cùng nằm trong giấy phép này.

Các thư viện và phông chữ nhúng sẵn trong `app.html` giữ giấy phép riêng của chúng; các
dòng bản quyền bắt buộc kèm theo nằm ở [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
Phát tán `app.html` thì mang theo file đó cùng thư mục `licenses/`.
