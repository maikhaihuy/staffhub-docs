# 2. Nhân viên

**Mục đích:** danh sách nhân viên của quán, trạng thái thử việc/chính thức, đơn giá, ngày nghỉ việc.

## Ai làm gì
- **Quản lý/Admin:** thêm, sửa nhân viên; gán chi nhánh; đặt ngày thử việc, ngày chính thức, ngày nghỉ việc;
  quản lý đơn giá theo ngày hiệu lực.
- **Nhân viên:** xem và sửa hồ sơ của chính mình (Cá nhân).

## Quy tắc
- Một nhân viên có thể thuộc nhiều chi nhánh (`EmployeeBranch`).
- Thử việc: `ngày bắt đầu thử việc ≤ ngày < ngày chính thức`. Người không ở giai đoạn thử việc = "nhân viên
  chính thức" (dùng cho luật đi kèm, D7).
- Nghỉ việc: không xoá, ghi **ngày nghỉ việc**; từ ngày đó không xếp lịch (QĐ-24).
- Đơn giá riêng cho từng người, có ngày hiệu lực (QĐ-05, QĐ-06); lương tính theo đơn giá hiệu lực tại ngày làm.
- Tên phải phân biệt được (trùng tên thì "Linh A", "Linh B") — QĐ-24.
- Thông tin cá nhân (SĐT, email, ngày sinh, địa chỉ) chỉ Quản lý/Admin và chính người đó thấy (B30).
  Màn nhân viên cần tên đồng nghiệp thì dùng một API chỉ trả tên (B35).

## Hiện trạng
- ✅ Màn nhân viên cho Quản lý/Admin (thêm, sửa, ngày thử việc/chính thức/nghỉ việc, chi nhánh).
- ✅ Bảng đơn giá theo ngày hiệu lực ở backend (`EmployeeHourlyRate`).
- ⛔ **Giao diện nhập đơn giá** — chưa thấy trong frontend; cần trước khi tính lương (QĐ-22: phần lớn chưa có đơn giá).
- ⛔ API danh sách đồng nghiệp chỉ có tên (B35).

## Câu hỏi mở
- Ai nhập đơn giá, ở màn nào (khi làm giai đoạn Giờ làm & lương)?
