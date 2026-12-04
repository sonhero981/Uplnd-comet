# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh tiếp nối change #1, #2, #3 (gắn nút vào `OrgOverviewPage`, `TrainingOverviewPage`; dùng `ReportOptionSelect`, `DashboardReportAPI`, `PermissionRoute`). Kiểm như các change trước: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 5.2.

Form, danh sách và route đã có trên `ops-fe` `origin/feature/report-dashboard`, chạy mock. Các nhóm dưới đây chuyển chúng sang BE thật (WP9 đã có trên `lms-be`); phần còn lại là đổi hình dạng dữ liệu, nối API và kiểm. Gửi email thật cần WP10.

## 1. [ops-fe] Kiểu dữ liệu và API

- [x] 1.1 Sửa `libs/core/src/types/dashboard/schedule.ts` theo DTO của BE: `weekday`/`month_day` thay `send_day`, bỏ `is_locked` và `path` của nhóm, `full_name` có thể `null`; kiểm so enum và DTO với `lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts` và `lms-be:libs/interface/src/lib/dto/dashboard/schedule/dashboard-schedule.dto.ts`, typecheck giới hạn trong `libs/core` <!-- comet-task:c212e4a9-a900-4040-9bcd-d6b031c86150 -->
- [x] 1.2 Chuẩn hoá response lịch gửi ở lớp API và đổi `DashboardReportScheduleMock` theo cùng hình dạng; `toScheduleBody` tách `send_day` của form thành `weekday` hoặc `month_day`, PATCH gửi kèm `frequency` khi đổi ngày; kiểm bằng typecheck giới hạn và gọi thử mock <!-- comet-task:e78fa528-2ad4-4cbc-add9-da32463e5b47 -->
- [x] 1.3 Nối bốn endpoint lịch của `DashboardReportAPI` với BE thật (đang chỉ có mock), giữ cờ tắt toast và khoá `reportKeys`; phân biệt lỗi theo `error.code`; kiểm typecheck giới hạn trong `apps/ops-fe/src/apis/dashboard-report` và `features/dashboard` <!-- comet-task:bf53be2b-6b9e-41f0-adca-18ba6cf3df94 -->

## 2. [ops-fe] Quyền và lối vào

- [x] 2.1 Rà `useReportAccess` (query `GET /reports/access`, `staleTime: 0`) và `ScheduleReportButton` (nút "Schedule report" và lối "Scheduled reports", chỉ hiện khi `can_manage_schedules` của loại đang xem); gắn vào `OrgOverviewPage` và `TrainingOverviewPage`; kiểm tài khoản Entire company thấy nút, tài khoản chỉ My branches không thấy (AC10.2), dữ liệu `access` lấy từ API thật (WP3 đã có) <!-- comet-task:46f895f9-bd79-44f4-863f-05266e50b816 -->
- [x] 2.2 Đăng ký route `/operation-dashboard/schedules` bọc `PermissionRoute` với hai key `_all`; kiểm tài khoản chỉ My branches mở đường dẫn thì gặp `PageAccessDenied` và không có request `/reports/schedules` <!-- comet-task:d095762d-6975-42ed-9f72-edb7723f906c -->

## 3. [ops-fe] Form lịch gửi (đã có trên mock, nối BE thật)

- [x] 3.1 Rà và chỉnh `ScheduleFormModal` theo bảng ở design D3 (Dashboard type theo `can_manage_schedules`, Groups bằng `ReportOptionSelect` hiện `path` kèm tooltip, Frequency bằng `HookFormRadioGroup`, Send day bằng `HookFormWeekday` hoặc chọn ngày 1 đến 31 kèm tooltip với 29 đến 31, Recipients chỉ đọc, Status chỉ ở form sửa; zod chặn thiếu nhóm); kiểm đổi Frequency đặt lại Send day mặc định, nút lưu mờ khi chưa chọn nhóm <!-- comet-task:8c295507-8df5-4bdb-8870-40f2feb82487 -->
- [x] 3.2 Nối tạo và sửa với `POST` và `PATCH`: lưu được thì đóng và làm mới danh sách; lỗi thiếu nhóm báo "Select at least one group.", lỗi khác báo "Couldn't save the schedule. Please try again." và giữ form; kiểm AC10.1 (lịch mới ở On) và AC10.6 (sửa, bật lại qua form) trên môi trường có WP9 <!-- comet-task:d9e4b2f6-136a-4d6a-b2d7-1b589cce0bc1 -->

## 4. [ops-fe] Danh sách lịch gửi (đã có trên mock, nối BE thật)

- [x] 4.1 Rà và chỉnh `ScheduleListPage` (`Table` sáu cột, phân trang ở server, nhóm lưu trữ kèm ghi chú, Created by hiện `full_name`, `null` thì hiện "—", không còn `path` của nhóm); kiểm danh sách có lịch do người khác đặt <!-- comet-task:7a0d5bbf-6910-4770-8e67-ac9a67575d30 -->
- [x] 4.2 Rà công tắc Status trên dòng (khoá trong lúc chờ, lưu được mới đổi, lỗi thì trả về và báo lỗi) và hành động Edit, Delete bằng `BaseActionCellV2`, Delete có `ConfirmModal` với câu của PRD; kiểm tắt lịch của người khác (AC10.4), xoá lịch của người đã bị khoá (AC10.5), và chặn request trong DevTools để thấy công tắc trả về khi lỗi <!-- comet-task:eca90343-59a5-4fb8-8cbf-bd3dc7baf3ed -->
- [x] 4.3 Kiểm màn Activity log của change #1 có dòng Create schedule, Edit schedule, Turn off schedule, Turn on schedule, Delete schedule sau các thao tác trên <!-- comet-task:eca4ce0a-f54a-4232-8340-eb6546996869 -->

## 5. [ops-fe] Kiểm tra tích hợp

- [x] 5.1 Đi hết AC10.1, AC10.2, AC10.4, AC10.5, AC10.6 (phần màn) trên môi trường có WP9, với một tài khoản Entire company, một tài khoản chỉ My branches và một tài khoản có cả hai vai; chụp màn hình cho PO, Design PIC; ghi vào báo cáo verify rằng AC10.3 và phần email, file của AC10.6 thuộc Backend WP10 <!-- comet-task:9bfcf63d-3512-4207-9776-f2bae593cf95 -->
- [x] 5.2 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng, không import `antd` thô trong danh sách cấm <!-- comet-task:c013f5d0-b705-48dd-b222-4a749a7753b6 -->

## 6. [ops-fe] Sửa theo review cuối (verify-fail)

- [x] 6.1 Danh sách và form: lỗi xoá báo bằng `L.saveError` (design D4), sửa comment và thông điệp quanh `400|650006` (BE dùng mã này cho nhóm đã lưu trữ, không tồn tại hoặc thuộc tổ chức khác, không phải "chưa chọn nhóm"); kiểm eslint và typecheck giới hạn `features/dashboard` <!-- comet-task:c3f2a4f2-cc02-4ca2-9a10-c3940c18d653 -->
- [x] 6.2 Dọn: xoá export chết `scheduleSchema` ở `scheduleSchema.ts`, mock trả 422 cho danh sách nhóm rỗng thay vì `400|650006` và từ chối `frequency` kèm ngày gửi còn thiếu như BE; kiểm eslint và typecheck giới hạn <!-- comet-task:db3034ee-5ac1-41c7-9030-c3685e9fb7c8 -->

## Workflow follow-up

- Sau archive: thêm capability `report-schedule` vào `openspec/products.yaml` dưới `dashboard-sis`.
