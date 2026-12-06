# 4. Đăng ký ca

**Mục đích:** nhân viên đăng ký những khung mình rảnh trong tuần tới; Quản lý dựa vào đó để xếp lịch.

## Ai làm gì
- **Nhân viên:** đăng ký **cả khung** hoặc **một phần** (vd 10:00–12:00), sửa hoặc huỷ trước hạn chót.
- **Quản lý/Admin:** xem đăng ký của cả chi nhánh (tab Đăng ký trên màn tuần). Không đăng ký thay nhân viên (B16, để sau).

## Quy tắc
- Đăng ký chỉ mở khi Quản lý đã **mở tuần** (QĐ-37).
- **Hạn chót: hết thứ Bảy** trước tuần làm = 00:00 Chủ nhật giờ quán (QĐ-19, D5). Sau hạn nhân viên không
  đăng ký / sửa / huỷ được (`REGISTRATION_CLOSED`).
- Một phần khung: chọn Vào / Ra bằng 2 ô chọn, bước 30 phút, nằm trong khung (QĐ-15, D6).
- Không đăng ký được vào khung **Nghỉ** hay ngày **Đóng cửa** (`SHIFT_CLOSED`), hay khung của chi nhánh mình
  không làm (`BRANCH_NOT_MEMBER`).
- Đã được xếp ca (dù lịch còn nháp) thì không tự sửa / huỷ được nữa (`ALREADY_ASSIGNED`, D8).
- Nhân viên thấy một dòng cố định "Hạn đăng ký: hết Thứ 7 trước tuần làm" (D6).

## Hiện trạng
- ✅ Trang "Đăng ký ca": lưới tuần, mỗi khung một hàng (#46), đăng ký cả khung / một phần, sửa, huỷ (P2b-FE).
- ✅ Backend: hạn chót, khung đóng, sai chi nhánh, khoá khi đã xếp, đổi về cả khung bằng `null` (P2b, B22).
- 🟡 Hiện "Đã được xếp ca" + nhãn "Nháp" và ẩn nút sửa/huỷ khi đã xếp (B23, đang chờ).
- 🟡 Đổi "một phần → cả khung" còn dùng xoá rồi tạo lại; chuyển sang `PATCH null` trong B23.
- ⛔ Quản lý đăng ký thay nhân viên (B16 — để sau).

## Câu hỏi mở
- (chưa có)
