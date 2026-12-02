# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh tiếp nối change #1 và #2 (dùng `OrgOverviewPage`, `OrgGroupPage`, `MetricTile`, `ReportStateBoundary`, `useReportFilters`, `ExportButton`, `ProfileLink`). Kiểm như các change trước: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 4.1.

**Cập nhật 2026-12-01:** WP5 của Backend đã có trên `lms-be` `origin/feature/report-dashboard`, và giao diện khối đã có sẵn ở `ops-fe` (`features/dashboard/src/report/activity/`, dữ liệu giả, đã gắn vào hai màn). Các task dưới đây vì vậy là đưa phần có sẵn khớp spec và hợp đồng Backend thật, không dựng mới; mỗi task bắt đầu bằng việc đọc tệp hiện có. Xuất Excel đã chuyển sang change `dashboard-sis-report-export` (chờ WP8). Kiểm số thật cần tenant đã chạy Gamification. Làm và đẩy trên nhánh `feature/report-dashboard` của `ops-fe`.

## 1. [ops-fe] Kiểu dữ liệu và API

- [x] 1.1 Sửa kiểu `libs/core/src/types/dashboard/activity.ts` theo `lms-be:libs/modules/src/lib/dashboard/activity/dashboard-activity.types.ts`: `metrics` (có thể `null`), `active_users`, `active_user_rate`, `average_points`, `average_activities` (có thể `null`), `groups: {id,name}[]`, cờ tuỳ chọn; kiểm so từng trường với `lms-be:libs/interface/src/lib/dto/dashboard/activity/`; kiểm kiểu giới hạn trong `libs/core` <!-- comet-task:e5e0d008-0b87-4638-8300-5f5d2dcbe4b4 -->
- [x] 1.2 Đưa ba endpoint Points và Activity qua `DashboardReportBeAPI` (hiện `DashboardReportAPI` gọi `fetcher` thẳng) kèm chuẩn hoá về mô hình màn hình: envelope danh sách `{data: items[], meta}`, `metrics` thành mô hình của `ActivityBlock`, nhóm người thành tên; dịch tên cột sắp xếp (`active_people` thành `active_users`, chỉ gửi các cột Backend nhận); giữ cờ tắt toast; khoá `reportKeys` chỉ gồm `date_from`, `date_to`, `group_ids`, `user_ids`, `group_id` và tham số bảng, `only_active`; đối chiếu `range`, `previous_range` với một response thật <!-- comet-task:ab3d276f-5dc9-4a65-8412-ad70dcefb3e1 -->
- [x] 1.3 Cập nhật dữ liệu giả của khối (`report/mock`) để có đủ các cờ và trường tuỳ chọn giống Backend (`metrics: null`, không có `first_enabled_on`), để kiểm chế độ giả không khác thật; kiểm `VITE_REPORT_MOCK=true` hiện khối đúng <!-- comet-task:698a835e-566c-4b55-9bde-b3ddced34755 -->

## 2. [ops-fe] Khối và năm con số

- [x] 2.1 Thêm năm chỉ số vào `metrics.ts` (đơn vị, tooltip theo BR21.2, `TODO(copy)`), thêm tuỳ chọn hiện dấu cho `formatPercent` (mặc định giữ hành vi cũ), và `ActivityMetricTile` (dòng "Previous (…): … · Change: …" khi có `previous`); kiểm "+66.7%", "−50.0%", "No data" hiện đúng và các nơi khác dùng `formatPercent` không đổi <!-- comet-task:a040509b-cf7b-499d-8a09-d66095e0d3a2 -->
- [x] 2.2 Thêm `ActivityBlock` (tiêu đề có khoảng hoặc "All time", ba query, `ReportStateBoundary` riêng) và gắn vào `OrgOverviewPage`, `OrgGroupPage` (truyền `groupId`); kiểm đổi Course, Course category, Class không gửi lại request `activity*` (DevTools), đổi Group hoặc Date range thì có (AC21.4) <!-- comet-task:fdc4d245-4ad8-4ffb-bdc4-866fd36cfbbf -->
- [x] 2.3 Thêm `ActivityNotes` (câu cách tính có khoảng hoặc mọi thời gian, câu bảng xếp hạng, và các câu theo cờ: hôm nay, Gamification tắt, Points tắt, chưa bật, ngày bật đầu); kiểm từng câu bằng response thật hoặc response chặn trong DevTools (AC21.2, AC21.5) <!-- comet-task:53f3a93c-3183-459e-a517-718e951a2c71 -->

## 3. [ops-fe] Bảng theo nhóm và danh sách người của khối

- [x] 3.1 Thêm `ActivityGroupsTable` (bốn cột, mặc định theo tên nhóm, sắp và phân trang ở server với tiền tố `activity_`, ghi chú dưới bảng, ẩn khi nhóm không có nhóm con); kiểm hai bảng trên cùng màn không đụng tham số URL của nhau (AC21.3) <!-- comet-task:6e047e8d-bf81-41d2-b63b-778d82df5f83 -->
- [x] 3.2 Thêm `ActivityMembersTable` (bốn cột, gồm người có 0, mặc định theo họ tên, sắp và phân trang ở server, `ProfileLink`) và lọc `activity_active=1` khi bấm People with Points or Activities, kèm nhãn và nút bỏ lọc; kiểm số dòng sau khi lọc bằng con số (AC21.3) <!-- comet-task:c9da2bbd-ef2b-425a-ba6a-76432e4a3231 -->
- [x] 3.3 Kiểm bảng so sánh nhóm và danh sách người của change #1 không có cột Points, Activities (BR21.5) <!-- comet-task:6877544b-d2b9-4717-bd7a-1d61e4a9fffb -->

## 4. [ops-fe] Kiểm tra tích hợp

> Hai task xuất của bản đầu (gắn `ExportButton` vào danh sách người, và kiểm file xuất có phần Points và Activity) đã chuyển sang change `dashboard-sis-report-export` (tasks 1.6 và 1.7, cùng yêu cầu spec "Xuất danh sách người của khối"), vì cùng chờ Backend WP8 và dùng `ExportButton` của change đó (quyết định của người giao việc, 2026-12-02).

- [x] 4.1 Đi qua luồng AC21.1 đến AC21.6 ở chế độ giả (`VITE_REPORT_MOCK=true`) trên trình duyệt; chạy `lint:design-system` và `build:ops-fe`, không có lỗi mới. Đã làm ở build ngày 2026-12-02: bằng chứng ở thông điệp commit và báo cáo verify. Phần ở verify, ghi `not-run` kèm lý do nếu chưa có môi trường: AC21 trên tenant đã chạy Gamification với tài khoản Entire company và My branches, `pnpm --dir ../ops-fe typecheck:ops-fe` (người dùng tự chạy ở terminal riêng, hook máy kill lượt chạy qua Claude), và câu hỏi mở 14 của PRD nếu số lệch với Gamification <!-- comet-task:3524c73b-496b-49d6-aa85-cdbe12f6fe4a -->

## Workflow follow-up

- Sau archive: thêm capability `organization-activity` vào `openspec/products.yaml` dưới `dashboard-sis`.
