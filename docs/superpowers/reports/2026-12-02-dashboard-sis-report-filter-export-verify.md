# Báo cáo verify: dashboard-sis-report-filter-export

Ngày: 2026-12-02. Change: bộ lọc chung, liên kết chéo, `DrillDrawer` dùng chung (US8; xuất Excel US9 đã tách sang `dashboard-sis-report-export`). Mã ở `ops-fe`, nhánh `feature/report-dashboard`, đã đẩy tới commit `2248e8d9f`.

## Kết luận

Không còn lỗi CRITICAL hay IMPORTANT. Có các mục **chưa kiểm được** (`not-run`) ghi ở dưới, trong đó quan trọng nhất là kiểm kiểu TypeScript đầy đủ. Change đủ điều kiện sang archive về mặt phát hiện của review, với điều kiện người giao việc chấp nhận các mục `not-run`.

## Hoàn thành

- 16/16 task trong `tasks.md` đã tick.
- Spec phủ: `report-filters` (nhóm 2), `report-cross-link` (nhóm 3), `report-drill-drawer` (nhóm 4).

## Review độc lập

1. Lần 1 (trước gộp nhánh): hai phát hiện đã sửa: F1 (IMPORTANT) chọn đúng một nhóm con ở chi tiết nhóm không còn điều hướng, commit `8715ce69d`; F7 (WARNING) mục đã chọn không khớp tìm kiếm đi xuống cuối danh sách, commit `ff9f5cee2`.
2. Lần 2 (sau khi gộp nhánh của Dũng và gộp một lớp API, `24db2fb27..1c259251c`, các commit `3143e4966`, `b8b681a05`, `1c259251c`): reviewer đọc mã và đối chiếu hợp đồng `lms-be` `origin/feature/report-dashboard` cho 10 endpoint dùng chung. Kết quả: không có CRITICAL hay IMPORTANT. Hai cảnh báo:
   - Chế độ mock của nhật ký làm mất tên vai: đã sửa ở `7a2368f22`.
   - Nghi ngờ chunk dữ liệu giả lọt vào bản build production: đã kiểm bằng `VITE_REPORT_MOCK=false pnpm build:ops-fe` rồi tìm các chuỗi seed của mock trong thư mục build `apps/ops-fe/build`, không thấy; không cần sửa.
3. Đã đối chiếu: `ReportAPI` của đồng nghiệp là adapter `@deprecated` trả đúng hình dạng cũ, không có tệp nào của đồng nghiệp bị sửa.

## Bằng chứng đã chạy

| Kiểm | Kết quả |
|---|---|
| `lint:changed` (`node scripts/lint-changed.mjs`) | sạch ở từng commit gộp API và Activity |
| Hook design-system (`node scripts/design-system-hook.mjs`) | thoát 0, không báo |
| `pnpm build:ops-fe` (cả `VITE_REPORT_MOCK=false`) | thành công (2m32s) |
| Trình duyệt, `VITE_REPORT_MOCK=true`, trang Organization Report | tải được, bộ lọc và khối hiển thị, không lỗi nghiêm trọng mới trong console (chỉ cảnh báo cũ của antd) |
| Đẩy lên nhánh | `git push` thường, không force; remote `feature/report-dashboard` ở `2248e8d9f` |

## Chưa kiểm được (`not-run`)

- **Kiểm kiểu TypeScript đầy đủ (`pnpm typecheck:ops-fe`)**: không có lần chạy hợp lệ. Lượt chạy qua Claude bị hook `typecheck-guard` của máy kill nhiều lần (thoát mã 1, log trống); lần chạy dài nhất 36 phút chưa xong thì bị dừng theo yêu cầu của người dùng. Trước đó (xác nhận ở nhánh `feat/report-filter-export` trước khi gộp) có 0 lỗi trong thư mục report, nhưng không phải bằng chứng cho mã hiện tại. Cần người dùng tự chạy `pnpm typecheck:ops-fe` ở terminal riêng; khoảng 1120 lỗi cũ ở chỗ khác của repo là sẵn có.
- **AC8.1, AC8.2, AC8.5, AC8.6, AC8.9**: cần môi trường có WP4 và tài khoản thật (Entire company, My branches, Team); chưa có.
- **Đối chiếu response thật của Backend** cho `filter-options`, `audit-logs` và các endpoint chung: mới đối chiếu bằng đọc mã `lms-be`, chưa gọi API thật.

## Lệch có chủ ý, chấp nhận

- Task 2.1: nút Back của trình duyệt quay lại trạng thái trước khi Search (lịch sử đẩy), khác chữ "replace" của D1; đã chọn vì người dùng kiểm UI chấp nhận hành vi Back.
- Task 4.3: `OrgDrillDrawer` còn lại là lớp mỏng bọc `DrillDrawer` thay vì xoá hẳn.
- Khoảng ngày trong tương lai đưa lên từ URL bị bỏ qua im lặng trong phạm vi change này.
- Ba điểm lệch giữa mô hình màn hình và hợp đồng Backend, được ánh xạ ở lớp API (hàng drill-down không có due date; đường dẫn nhóm không có id từng cấp; nhật ký hiện mã vai và id nhóm thay vì tên) đã ghi cho Backend (Cường, Việt).

## Việc để lại

- Xuất Excel: change `dashboard-sis-report-export` (chờ Backend WP8).
- Báo Dũng kéo `origin/feature/report-dashboard` trước khi đẩy tiếp.
