# W, E, P, PDF – bản cài cho Windows

Bốn app văn phòng cho Windows 10 hoặc 11 (64-bit):

- **W**: soạn văn bản, mở được tệp Word (.docx, .doc), .rtf, .odt
- **E**: bảng tính, mở được tệp Excel (.xlsx, .xlsm), .csv
- **P**: trình chiếu, mở được tệp PowerPoint (.pptx, .ppt)
- **PDF**: xem và sửa tệp PDF

## Tải và cài

1. Vào [bản phát hành mới nhất](https://github.com/sontungtn/WEP-releases/releases/latest), tải file zip của app cần dùng (`W-windows-x64.zip`, `E-…`, `P-…`, `PDF-…`).
2. Giải nén, bấm đúp `cai-dat.cmd`. App được cài cho tài khoản Windows đang dùng, không cần quyền quản trị.
3. Lần đầu mở, nếu Windows báo "Windows đã bảo vệ máy tính của bạn", bấm "Thông tin thêm" rồi "Vẫn chạy" (app chưa có chữ ký số).

## Cập nhật

Khi có bản mới, app tự báo lúc mở (hoặc Help › Check for Updates…). Bấm **Update and Restart**: app tải bản mới, kiểm tra mã SHA-256, đóng lại (nhắc lưu bài nếu chưa lưu), cài đè rồi tự mở lại.

Mỗi bản phát hành có `cap-nhat.json`, danh sách số bản build, tên và SHA-256 của từng file zip; app đọc file này để biết có bản mới hay không.

## Giấy phép

Các app dựa trên mã nguồn mở WordCraft, GridCraft, DeckCraft và PdfCraft của nhóm ArtCraft (giấy phép MIT hoặc Apache-2.0). Phông chữ đi kèm theo SIL Open Font License. Bản đầy đủ của giấy phép nằm trong thư mục `giay-phep` của từng app.

---

**English:** Windows installers for W (documents), E (spreadsheets), P (presentations) and PDF. Download a zip from the [latest release](https://github.com/sontungtn/WEP-releases/releases/latest), unpack it and run `cai-dat.cmd`. The apps check this repository's latest release (`cap-nhat.json`) for a newer build and update themselves. Based on ArtCraft's open-source apps (MIT or Apache-2.0); fonts under the SIL Open Font License.
