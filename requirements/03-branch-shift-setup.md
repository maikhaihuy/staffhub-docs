# 3. Chi nhánh & cấu hình ca

**Mục đích:** mỗi chi nhánh có khung ca cố định mỗi ngày và định mức người; đây là khuôn để mở tuần.

## Chi nhánh hiện có
- **NVL:** Sáng 8–12, Trưa 12–16, Tối 16–21:30 (QĐ-13).
- **Tân Tạo:** Sáng 8–13, Giữa 10–15, Chiều 12–17, Tối 16–21 (TT-01); T7/CN khác giờ (TT-04) — Quản lý
  chỉnh tay trên tuần nháp, **không** có mẫu theo thứ (D2).

## Ai làm gì
- **Quản lý/Admin:** sửa mẫu ca và khung (giờ, định mức, tối đa); khung giờ đông khách; cấu hình lịch của chi nhánh.

## Quy tắc
- Một mẫu ca "Ngày" cho mỗi chi nhánh, dùng cho mọi ngày (D2).
- **Định mức** = số người tối thiểu của khung; **tối đa** = trần (P1).
- **Khung giờ đông khách** (`CoverageRequirement`): số người tối thiểu trong một khoảng giờ, theo thứ.
- Định mức NVL theo QĐ-39 (thay QĐ-18 "2–2–2"; QĐ-38 thành ưu tiên mềm):

| Khoảng giờ | Tối thiểu |
|---|---|
| Sáng 8–12 (mọi ngày) | 1 |
| 10–12 (mọi ngày) | 2 |
| CN 8–10 | 2 |
| Trưa 12–16 | 2 |
| CN 12–16 | 3 |
| Tối 16–21:30 | 1 |
| 18–21:30 (mọi ngày) | 2 |

- Tân Tạo: định mức 1–1–1–2 (TT-01).
- **Số khung tối đa mỗi người mỗi ngày**: NVL và Tân Tạo đều 2 (QĐ-20, TT-07).
- Giới hạn các trường số (D10): số khung/ngày 1–10; số người 1–20; giờ khoá/mở đăng ký 0–168; thứ tự 0–999.

## Hiện trạng
- ✅ Màn cấu hình chi nhánh (P1-FE): khung, định mức, khung giờ đông khách, số khung tối đa/ngày.
- ✅ Bỏ cấu hình "cho phép giờ tùy chỉnh" — luôn cho đăng ký một phần (D6, B20).
- 🟡 Giới hạn số (D10): backend + form chưa làm (B34, B33).
- ⛔ Đơn giá riêng / phụ cấp của Tân Tạo (30k/h, PC 20k — TT-06): thuộc giai đoạn Lương.

## Câu hỏi mở
- (chưa có)
