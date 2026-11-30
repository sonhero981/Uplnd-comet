# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh tiếp nối change #1 và #2 (dùng `OrgOverviewPage`, `OrgGroupPage`, `MetricTile`, `ReportStateBoundary`, `useReportFilters`, `ExportButton`, `ProfileLink`). Kiểm như các change trước: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 4.3.

Nhóm 2 đến 4 cần WP5 của Backend, chưa có trên `lms-be` `origin/feature/report-dashboard`. Nút xuất cần WP8. Kiểm số thật cần tenant đã chạy Gamification.

## 1. [ops-fe] Kiểu dữ liệu và API

- [ ] 1.1 Thêm kiểu tạm `libs/core/src/types/dashboard-report/activity.ts` (năm con số, `previous`, `change_percent`, khoảng tính, khoảng liền trước, các cờ ghi chú, dòng nhóm, dòng người); kiểm typecheck giới hạn trong `libs/core`
- [ ] 1.2 Đối chiếu `activity.ts` với DTO của WP5 khi Backend đẩy, sửa tên trường và bỏ ghi chú "tạm" (chờ WP5); kiểm so từng trường với `lms-be:libs/interface/src/lib/dto/dashboard/activity/`
- [ ] 1.3 Thêm ba endpoint vào `DashboardReportAPI` và interface, bật cờ tắt toast, cùng khoá `reportKeys` chỉ gồm `date_from`, `date_to`, `group_ids`, `user_ids`, `group_id` (và tham số bảng, `only_active`); kiểm typecheck giới hạn trong `apps/ops-fe/src/apis/dashboard-report` và `features/dashboard`

## 2. [ops-fe] Khối và năm con số (chờ WP5)

- [ ] 2.1 Thêm năm chỉ số vào `metrics.ts` (đơn vị, tooltip theo BR21.2, `TODO(copy)`), thêm tuỳ chọn hiện dấu cho `formatPercent` (mặc định giữ hành vi cũ), và `ActivityMetricTile` (dòng "Previous (…): … · Change: …" khi có `previous`); kiểm "+66.7%", "−50.0%", "No data" hiện đúng và các nơi khác dùng `formatPercent` không đổi
- [ ] 2.2 Thêm `ActivityBlock` (tiêu đề có khoảng hoặc "All time", ba query, `ReportStateBoundary` riêng) và gắn vào `OrgOverviewPage`, `OrgGroupPage` (truyền `groupId`); kiểm đổi Course, Course category, Class không gửi lại request `activity*` (DevTools), đổi Group hoặc Date range thì có (AC21.4)
- [ ] 2.3 Thêm `ActivityNotes` (câu cách tính có khoảng hoặc mọi thời gian, câu bảng xếp hạng, và các câu theo cờ: hôm nay, Gamification tắt, Points tắt, chưa bật, ngày bật đầu); kiểm từng câu bằng response thật hoặc response chặn trong DevTools (AC21.2, AC21.5)

## 3. [ops-fe] Bảng theo nhóm và danh sách người của khối (chờ WP5)

- [ ] 3.1 Thêm `ActivityGroupsTable` (bốn cột, mặc định theo tên nhóm, sắp và phân trang ở server với tiền tố `activity_`, ghi chú dưới bảng, ẩn khi nhóm không có nhóm con); kiểm hai bảng trên cùng màn không đụng tham số URL của nhau (AC21.3)
- [ ] 3.2 Thêm `ActivityMembersTable` (bốn cột, gồm người có 0, mặc định theo họ tên, sắp và phân trang ở server, `ProfileLink`) và lọc `activity_active=1` khi bấm People with Points or Activities, kèm nhãn và nút bỏ lọc; kiểm số dòng sau khi lọc bằng con số (AC21.3)
- [ ] 3.3 Kiểm bảng so sánh nhóm và danh sách người của change #1 không có cột Points, Activities (BR21.5)

## 4. [ops-fe] Xuất và kiểm tra tích hợp

- [ ] 4.1 Gắn `ExportButton` vào `ActivityMembersTable` (`ORG_ACTIVITY_MEMBERS` kèm `only_active` khi đang lọc) (chờ WP8); kiểm file khi đang lọc có đúng số người có hoạt động
- [ ] 4.2 Kiểm file xuất của tổng quan và chi tiết nhóm (nút của change #2) có phần Points và Activity theo khoảng đang áp, hoặc "Mọi thời gian" khi không lọc (AC9.1, AC9.7)
- [ ] 4.3 Đi hết luồng AC21.1 đến AC21.6 trên tenant đã chạy Gamification, với một tài khoản Entire company và một tài khoản My branches; chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`, không có lỗi mới; ghi vào báo cáo verify câu hỏi mở 14 của PRD nếu số lệch với Gamification

## Workflow follow-up

- Sau archive: thêm capability `organization-activity` vào `openspec/products.yaml` dưới `dashboard-sis`.
