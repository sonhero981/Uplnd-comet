# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh tiếp nối change #1, #2, #3 (gắn nút vào `OrgOverviewPage`, `TrainingOverviewPage`; dùng `ReportOptionSelect`, `DashboardReportAPI`, `PermissionRoute`). Kiểm như các change trước: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 5.2.

Nhóm 3 và 4 cần WP9 của Backend, chưa có trên `lms-be` `origin/feature/report-dashboard`. Gửi email thật cần WP10.

## 1. [ops-fe] Kiểu dữ liệu và API

- [ ] 1.1 Thêm kiểu tạm `libs/core/src/types/dashboard-report/schedule.ts` (lịch, nhóm kèm cờ lưu trữ, người đặt, body tạo và sửa) cùng enum `DashboardScheduleFrequency`, `DashboardScheduleStatus` đúng giá trị `lms-be`; kiểm so enum với `lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts` và typecheck giới hạn trong `libs/core`
- [ ] 1.2 Đối chiếu `schedule.ts` với DTO của WP9 khi Backend đẩy, sửa tên trường ngày gửi và bỏ ghi chú "tạm" (chờ WP9); kiểm so từng trường với `lms-be:libs/interface/src/lib/dto/dashboard/schedule/`
- [ ] 1.3 Thêm bốn endpoint lịch vào `DashboardReportAPI` và interface, bật cờ tắt toast, cùng khoá `reportKeys`; kiểm typecheck giới hạn trong `apps/ops-fe/src/apis/dashboard-report` và `features/dashboard`

## 2. [ops-fe] Quyền và lối vào

- [ ] 2.1 Thêm `useReportAccess` (query `GET /reports/access`, `staleTime: 0`) và `ScheduleReportButton` (nút "Schedule report" và lối "Scheduled reports", chỉ hiện khi `can_manage_schedules` của loại đang xem); gắn vào `OrgOverviewPage` và `TrainingOverviewPage`; kiểm tài khoản Entire company thấy nút, tài khoản chỉ My branches không thấy (AC10.2), dữ liệu `access` lấy từ API thật (WP3 đã có)
- [ ] 2.2 Đăng ký route `/operation-dashboard/schedules` bọc `PermissionRoute` với hai key `_all`; kiểm tài khoản chỉ My branches mở đường dẫn thì gặp `PageAccessDenied` và không có request `/reports/schedules`

## 3. [ops-fe] Form lịch gửi (chờ WP9)

- [ ] 3.1 Thêm `ScheduleFormModal` theo bảng ở design D3 (Dashboard type theo `can_manage_schedules`, Groups bằng `ReportOptionSelect` hiện `path` kèm tooltip, Frequency bằng `HookFormRadioGroup`, Send day bằng `HookFormWeekday` hoặc chọn ngày 1 đến 31 kèm tooltip với 29 đến 31, Recipients chỉ đọc, Status chỉ ở form sửa; zod chặn thiếu nhóm); kiểm đổi Frequency đặt lại Send day mặc định, nút lưu mờ khi chưa chọn nhóm
- [ ] 3.2 Nối tạo và sửa với `POST` và `PATCH`: lưu được thì đóng và làm mới danh sách; lỗi thiếu nhóm báo "Select at least one group.", lỗi khác báo "Couldn't save the schedule. Please try again." và giữ form; kiểm AC10.1 (lịch mới ở On) và AC10.6 (sửa, bật lại qua form) trên môi trường có WP9

## 4. [ops-fe] Danh sách lịch gửi (chờ WP9)

- [ ] 4.1 Thêm `ScheduleListPage` (`Table` sáu cột, phân trang ở server, nhóm lưu trữ kèm ghi chú, người đặt bị khoá vẫn hiện tên); kiểm danh sách có lịch do người khác đặt
- [ ] 4.2 Thêm công tắc Status trên dòng (khoá trong lúc chờ, lưu được mới đổi, lỗi thì trả về và báo lỗi) và hành động Edit, Delete bằng `BaseActionCellV2`, Delete có `ConfirmModal` với câu của PRD; kiểm tắt lịch của người khác (AC10.4), xoá lịch của người đã bị khoá (AC10.5), và chặn request trong DevTools để thấy công tắc trả về khi lỗi
- [ ] 4.3 Kiểm màn Activity log của change #1 có dòng Create schedule, Edit schedule, Turn off schedule, Turn on schedule, Delete schedule sau các thao tác trên

## 5. [ops-fe] Kiểm tra tích hợp

- [ ] 5.1 Đi hết AC10.1, AC10.2, AC10.4, AC10.5, AC10.6 (phần màn) trên môi trường có WP9, với một tài khoản Entire company, một tài khoản chỉ My branches và một tài khoản có cả hai vai; chụp màn hình cho PO, Design PIC; ghi vào báo cáo verify rằng AC10.3 và phần email, file của AC10.6 thuộc Backend WP10
- [ ] 5.2 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng, không import `antd` thô trong danh sách cấm

## Workflow follow-up

- Sau archive: thêm capability `report-schedule` vào `openspec/products.yaml` dưới `dashboard-sis`.
