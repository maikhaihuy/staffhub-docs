# 10. Chuyển dữ liệu & chạy song song

**Mục đích:** đưa dữ liệu từ sheet vào StaffHub, chạy song song một tháng, rồi bỏ sheet (D1).

## Quy tắc đã chốt
- Thay sheet hoàn toàn sau **một tháng chạy song song** không có chênh lệch lương không giải thích được (D1).
- Script nhập từ sheet: nhân viên, đơn giá, khung, lịch đã chốt, giờ làm; chạy lại được nhiều lần; có chế độ
  chạy thử báo khác biệt (P6).
- Dữ liệu tháng 10/2026 là bộ đối chiếu: lương StaffHub phải khớp tab `Lương tháng` (QĐ-23).
- App phải chạy trên môi trường thật (staging → production) — Dom (Cloud Run + Neon, D-ops-1).

## Hiện trạng
- ⛔ Script nhập (P6). ⛔ Môi trường staging/production (Dom: đã chốt nền tảng, chưa triển khai).

## Câu hỏi mở (để làm rõ khi tới giai đoạn này)
- Chạy song song bắt đầu từ tuần nào; ai so sánh, bao lâu một lần?
