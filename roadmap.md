# Lộ trình — các giai đoạn

Mục tiêu chung (D1): StaffHub thay hẳn hai Google Sheet của quán (NVL, Tân Tạo), chạy song song một tháng rồi bỏ sheet.
Mỗi giai đoạn có **điều kiện hoàn thành do Huy nghiệm thu (UAT)**. Ticket của từng giai đoạn: [`board.md`](board.md).
Yêu cầu chi tiết: [`requirements/`](requirements). Kế hoạch gốc (28/11): [`plans/2026-11-28-manager-sheet-parity.md`](plans/2026-11-28-manager-sheet-parity.md).

| GĐ | Tên | Module | Trạng thái |
|---|---|---|---|
| 1 | Quản lý xếp lịch tuần thay sheet | 3, 4, 5, (1) | 🟡 gần xong — còn P3-FE, B23 (chờ review), B33/B34, QA + UAT |
| 2 | Giờ làm thực tế & lương | 8, 9, (2) | ⛔ chưa làm rõ yêu cầu |
| 3 | Triển khai, chuyển dữ liệu, chạy song song 1 tháng | 10 | ⛔ Dom đã chốt nền tảng, chưa triển khai |
| 4 | App nhân viên hoàn chỉnh | 6, 7, (1) | 🟡 B29 sẵn sàng; lịch nhóm, nghỉ phép chưa làm rõ |

GĐ4 có thể chạy song song với GĐ2 (Pippo làm frontend nhân viên khi Ben làm giờ làm/lương).

## GĐ1 — Quản lý xếp lịch tuần thay sheet
**Mục tiêu:** Quản lý làm trọn một tuần trong StaffHub thay `Lịch kế hoạch` / `Lưu đăng ký`.
**Hoàn thành khi (UAT của Huy, trên DEV hoặc staging, cả NVL và Tân Tạo):**
1. Mở đăng ký tuần → nhân viên đăng ký cả khung / một phần trên điện thoại → hết hạn thứ Bảy bị khoá.
2. Quản lý xếp lịch, đặt giờ dự kiến, Đóng cửa / Nghỉ, thấy cảnh báo đúng theo QĐ-39 / TT-07, chốt lịch.
3. Nhân viên thấy ca của mình (nháp xám → đã chốt), không tự sửa đăng ký đã được xếp.
4. Không còn chữ tiếng Anh trên các màn đã dùng; nhân viên không đọc được thông tin cá nhân người khác.

## GĐ2 — Giờ làm thực tế & lương
**Mục tiêu:** thay tab `Giờ làm` và `Lương tháng`.
**Hoàn thành khi:** chốt lịch sinh giờ làm; Quản lý sửa giờ / vắng / làm ngoài lịch; nhập đơn giá; lương tháng
mỗi chi nhánh (có ngoại lệ Tân Tạo); dữ liệu tháng 10/2026 cho ra đúng số giờ của sheet (QĐ-23).
**Trước khi bắt đầu:** Huy và Blaise làm rõ module 8, 9 (chưa viết ticket chi tiết).

## GĐ3 — Triển khai, chuyển dữ liệu, chạy song song
**Mục tiêu:** app chạy trên staging/production, dữ liệu từ sheet được nhập, một tháng chạy song song.
**Hoàn thành khi:** một tháng không có chênh lệch lương không giải thích được → sheet chỉ còn để tra cứu (D1).

## GĐ4 — App nhân viên hoàn chỉnh
**Mục tiêu:** nhân viên dùng app trên điện thoại hằng ngày.
**Hoàn thành khi:** thanh tab 4 mục (B29); xem lịch cả nhóm (B24); xin nghỉ, Quản lý duyệt (D9).
