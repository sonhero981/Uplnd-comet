# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh tách từ `origin/uplnd-org-report-overview-groups` của anh Sơn, rebase lên `origin/staging` (design D1). Mọi sửa là commit mới đặt sau 6 commit của anh Sơn. `ops-fe` không có bộ unit test, nên mỗi task kiểm bằng: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt với API thật của `lms-be` `origin/feature/report-dashboard` (WP0 đến WP4 đã có). `typecheck:ops-fe` đầy đủ chỉ chạy ở các mốc 4.3, 6.2 và 9.2. Build: `pnpm --dir ../ops-fe build:ops-fe`.

## 1. [ops-fe] Nhánh làm việc

- [x] 1.1 Tạo nhánh của change từ `origin/uplnd-org-report-overview-groups`, rebase lên `origin/staging` mới nhất, giải conflict nếu có, `pnpm install`; kiểm `pnpm --dir ../ops-fe build:ops-fe` chạy qua trước khi sửa gì, và `git log` vẫn giữ đủ 6 commit của anh Sơn <!-- comet-task:329b36fc-8d53-4d19-a99d-fec20f9bcad4 -->

## 2. [ops-fe] Nền: bỏ dữ liệu giả, khớp hợp đồng Backend

- [x] 2.1 Bỏ phiên giả lập dev và dữ liệu giả theo design D2 (`services/mock/*`, `dev/*`, `libs/core/src/dev/devSession.ts`, `IS_REPORT_MOCK`, phần sửa ở `auth.ts`, `UserProvider.tsx`, `apps/ops-fe/src/index.tsx`, `routes.tsx`, `reportService.ts`, `useLearnerProfile.ts`); kiểm `git grep -n "IS_REPORT_MOCK\|services/mock\|devSession"` không còn kết quả, đăng nhập Keycloak và `GET /me` chạy như `origin/staging` <!-- comet-task:08fbe161-ae1c-4c9c-8a5d-3402fad96087 -->
- [x] 2.2 Kiểm interceptor toàn cục có toast trùng với trạng thái trên màn khi API báo cáo trả 403, 404 không; nếu có thì thêm cờ tắt toast theo request vào `libs/service/src/request.ts` (mặc định giữ hành vi cũ) và bật cho mọi request báo cáo (design D6); kiểm một request cũ vẫn toast như trước <!-- comet-task:ef562ad4-3c3c-4fa8-b188-f01caef101d2 -->
- [x] 2.3 Sửa `libs/core/src/types/report.ts` theo Backend (design D4 #6, #7): tên trường chỉ số, meta chung (`as_of`, `state` `READY`/`NO_MANAGED_BRANCH`, `empty_reason`, `date_range`, `excluded_no_enrolled_date`), danh sách `items` và `meta.total_records`, `DashboardOrgDrilldownMetric`, `field` của bộ lọc là `user`; kiểm so từng trường với `lms-be:libs/interface/src/lib/dto/dashboard/` và `docs/dashboard/organization-overview-metrics.md` <!-- comet-task:440962a7-a5c8-4a41-9670-b692c79d805b -->
- [x] 2.4 Sửa `ReportAPI` (`apps/ops-fe/src/apis/report/index.ts`) theo design D4 #1 đến #5: `date_from`, `date_to`; mảng id gửi thành nhiều tham số; `sort_order` `ASC`/`DESC`; `field=user`; `search` của `members` ẩn sau hằng; kiểm trong DevTools một request tổng quan với 2 nhóm và Date range trả 200, một bảng sắp theo cột trả 200 <!-- comet-task:6425529e-1b0e-4798-af6f-6683f8b8c709 -->
- [x] 2.5 Sửa `toReportError` trong `reportService.ts` theo mã lỗi Backend (design D4 #8: `403|650001`, `403|650002`, `404|650007`, `422|650008`); kiểm mở đường dẫn nhóm ngoài phạm vi ra trạng thái ngoài phạm vi, nhóm không tồn tại ra không tìm thấy <!-- comet-task:ab6ac7e3-ec87-48e9-9396-75599541b422 -->

## 3. [ops-fe] Khung báo cáo dùng chung

- [x] 3.1 Đổi key trong `metricDefinitions.ts` theo tên trường Backend, giữ nhãn, đơn vị, `metric` đi sâu, câu cách tính kèm `TODO(copy)` chỗ chưa có; kiểm từng nhãn và đơn vị khớp bảng chỉ số US4 của PRD <!-- comet-task:e89912a0-9258-40c9-bb0f-a01a883f3340 -->
- [x] 3.2 Kiểm `reportFormat.ts` trên trình duyệt với giá trị thật: 33.3, `null`, 1250, `as_of` ra đúng "33.3%", "No data", "1,250", "Updated at HH:mm on dd/mm/yyyy" <!-- comet-task:9dc23da5-d68b-42cd-b831-aa551fdcad89 -->
- [x] 3.3 Đổi `useReportFilters` và `ReportFilterBar` sang `date_from`, `date_to` (URL và query), giữ Search/Reset (design D5); kiểm đủ scenario của requirement "Validate Date range" và "Bộ lọc Date range theo ngày ghi danh" (đã cập nhật theo Spec Patch) <!-- comet-task:0689f9af-18e6-46a6-9ac0-fc763b6d4b16 -->
- [x] 3.4 Bỏ phần số liệu cũ của `FreshnessBar`, giữ "Updated at"; đổi `RangeNotes` sang `date_range`; kiểm `StateGate` đủ các trạng thái ở design D6 bằng response thật, hoặc chặn request trong DevTools để ra 403, 404 và lỗi mạng <!-- comet-task:89a3497e-e5a3-4760-a29c-1da41dc0bdea -->
- [x] 3.5 Kiểm `MetricCard`, `StatusTile` với dữ liệu thật: tooltip của một chỉ số đếm người và một chỉ số đếm lượt hiện đúng "Unit: unique people" và "Unit: enrollments"; ô tỷ lệ không bấm được <!-- comet-task:fc295daa-7666-46d0-842c-80c153a52f4b -->

## 4. [ops-fe] Lối vào: thẻ, route, menu

- [x] 4.1 Kiểm thẻ trong lưới chọn (`chartOptions.ts`): tài khoản chỉ có quyền Organization chỉ thấy thẻ Organization Report; trang SIS vẫn chọn loại biểu đồ qua `?chart=` như `origin/staging`; thẻ Training Report mở khung trống `TrainingReportPage` <!-- comet-task:0a079e9f-dc6d-4ba8-acf2-5f10e60f44bf -->
- [x] 4.2 Kiểm route `REPORT_ORG`, `REPORT_ORG_GROUP` với tài khoản không có quyền thì gặp `PageAccessDenied` và không có request `/reports/*`; menu "Organization Report", "Training Report" hiện đúng theo quyền, quản lý có vai mang quyền Organization thấy My Group và Dashboard (AC2.4) <!-- comet-task:7f394a3f-9b8c-4771-930d-1cfa7a3373aa -->
- [x] 4.3 Mốc: chạy `pnpm --dir ../ops-fe typecheck:ops-fe` và `build:ops-fe`, không có lỗi mới so với baseline <!-- comet-task:557fe140-4437-435f-a8d5-f88df3772c47 -->

## 5. [ops-fe] Form vai: quyền xem báo cáo và phạm vi

- [x] 5.1 Kiểm `AddRole.tsx` sau khi tách: thêm, sửa một vai có sẵn gửi đúng danh sách key như `origin/staging` (so payload `POST /roles`, `PATCH /roles` trong DevTools) <!-- comet-task:c5dab796-b0d2-468c-8618-99f709cde3f6 -->
- [x] 5.2 Kiểm `DashboardPermissionRows`: bật Organization với Entire company gửi `gr_view_organization_report_all`, bật Training với My branches gửi `gr_view_training_report_branch`, tắt thì không gửi key nào của loại đó <!-- comet-task:30a57db3-d4ca-4fd1-a88f-a5c4ca648c06 -->
- [x] 5.3 Kiểm validate và lỗi: hàng bật chưa chọn phạm vi thì nút lưu mờ kèm tooltip; `422|650003` hiện "Select a data scope for every enabled dashboard permission." và giữ form; sửa ánh xạ mã lỗi nếu lệch <!-- comet-task:ef2b19c1-36f9-487d-a9c5-c9438ecfc713 -->
- [x] 5.4 Kiểm vai `superadmin`: hai hàng khoá ở Entire company, lưu không bị `400|650004` <!-- comet-task:ac8bf831-7182-4c88-8faf-3c29c9a28db0 -->
- [x] 5.5 Thêm phần quyền báo cáo kèm phạm vi vào `PermissionDetail.tsx`, không hiện bốn key thô; kiểm trên một vai có Organization `_branch` <!-- comet-task:fff47ed4-fbb4-44b6-a730-23e7e0ca4ead -->
- [x] 5.6 Kiểm đầu cuối US2 trên môi trường có Backend: gán Organization Entire company cho vai L&D, người thuộc vai thấy thẻ Organization Report, không thấy Training Report; gỡ quyền rồi tải lại thì thẻ mất và đường dẫn bị chặn (AC2.1, AC2.3) <!-- comet-task:52b8ca30-3f8b-48ac-a3ba-66c4f4e2c803 -->

## 6. [ops-fe] Màn nhật ký thao tác

- [x] 6.1 Thêm `getAuditLogs` vào `ReportAPI`, kiểu vào `report.ts`, `SuperAdminRoute`, route và mục menu "Activity log" chỉ cho `superadmin`, và `pages/AuditLogPage.tsx` theo design D10 (`Table` phân trang ở server, Time, User hoặc "System", Action theo nhãn PRD, Target cho GRANT/REVOKE/CHANGE_SCOPE, câu rỗng, lỗi kèm Reload); kiểm sau task 5.6 có dòng Grant access và Change scope mới nhất ở trên, người không phải `superadmin` gặp trang không có quyền <!-- comet-task:0bd1eb68-3843-4bb8-964d-dbcc090ecfd0 -->
- [x] 6.2 Mốc: chạy `pnpm --dir ../ops-fe typecheck:ops-fe` và `build:ops-fe`, không có lỗi mới so với baseline <!-- comet-task:5a178c43-4698-416f-99ff-77e771881d26 -->

## 7. [ops-fe] Organization Report: tổng quan

- [x] 7.1 Nối `useOrgOverview`, `useOrgGroups` với kiểu đã sửa ở nhóm 2; kiểm request mang đúng `date_from`, `date_to`, `page_index`, `page_size`, `sort_by`, `sort_order` trong DevTools <!-- comet-task:5f76da10-7e02-46d9-9e86-1c3c740af6e9 -->
- [x] 7.2 Kiểm `OrganizationReportPage` trên dữ liệu thật: 13 chỉ số bằng response, bảng so sánh mặc định theo tên nhóm và sắp theo từng cột, ghi chú dưới bảng, câu "There are no groups in the structure yet." khi tenant chưa có cây nhóm, bấm tên nhóm mang bộ lọc sang chi tiết, F5 giữ bộ lọc <!-- comet-task:a68a419a-fbd3-44e7-b66f-1cf88d64989d -->
- [x] 7.3 Kiểm phạm vi với tài khoản My branches: bảng so sánh chỉ có các nhóm được gán trực tiếp; tài khoản không còn nhánh nào thì hiện câu chưa phụ trách nhánh nào (AC3.1, AC3.2, AC3.6) <!-- comet-task:c986eaaf-61f2-4839-9ba5-86cad1ac4609 -->

## 8. [ops-fe] Organization Report: chi tiết nhóm, đi sâu, hồ sơ

- [x] 8.1 Kiểm `OrganizationGroupPage` trên dữ liệu thật: `GroupPath` từ `path`, 13 chỉ số của nhóm, bảng nhóm con ẩn khi không có nhóm con, đi xuống nhóm con rồi bấm một cấp trên đường dẫn để quay lên <!-- comet-task:835bc486-8786-4175-9de4-14db6dc4fc21 -->
- [x] 8.2 Kiểm `OrgMemberTable` (chín cột, mặc định theo số khoá quá hạn giảm dần, sắp theo cột, ô tìm ẩn tới khi Backend có `search`) và `OrgCourseTable` (năm cột, tên khoá chưa bấm được) <!-- comet-task:cc121111-363c-48a2-8824-db78d21d57ef -->
- [x] 8.3 Kiểm `DrilldownDrawer` với `DashboardOrgDrilldownMetric`: số dòng bằng con số đã bấm với một chỉ số đếm lượt và một chỉ số đếm người, tiêu đề "<nhãn>: <con số>", "No due date" khi hạn trống <!-- comet-task:f6361246-f0f8-43eb-938f-644915aa4eaf -->
- [x] 8.4 Kiểm `LearnerNameLink`: mở trang học viên có sẵn khi có quyền, 404 báo "This person doesn't have a learning profile yet.", 403 báo "You don't have permission to view this person's learning profile.", vẫn ở danh sách; tooltip BR17.8 khi đang lọc ngày <!-- comet-task:5cdc9446-f9c0-426d-8cea-5981218f5372 -->

## 9. [ops-fe] Kiểm tra tích hợp

- [x] 9.1 Đi hết luồng US2, US3, US4, US5, US17 trên môi trường có Backend theo các scenario của spec; số trên tổng quan bằng số dòng của drawer cho cùng chỉ số (BR0.14); chụp màn hình từng màn cho PO, Design PIC <!-- comet-task:0d660c26-cc95-4109-b093-8e5200cb9423 -->
- [x] 9.2 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system` và `build:ops-fe`; không có lỗi mới, không màu cứng ngoài token đã khai, không import `antd` thô trong danh sách cấm <!-- comet-task:6b61f869-4dc9-4f4a-8d25-36a3f63f367e -->
- [x] 9.3 Ghi vào báo cáo verify: AC chờ ngoài change (hồ sơ LMS-F004 đang tạm dùng trang học viên; AC1.5 và trạng thái chưa có lần cập nhật không có ở Backend; ô tìm họ tên chờ Backend; AC2.4 với tài khoản học viên không có vai Ops), và bảng màu `--up-report-*` trong `libs/styles` <!-- comet-task:899caeec-0cc4-4803-b5f8-510dcc64482e -->

## Workflow follow-up

- Sau archive: thêm bốn capability `report-access`, `report-audit-log`, `report-shell`, `organization-report` vào `openspec/products.yaml` dưới `dashboard-sis`.
- Chạy `/comet-codekb refresh dashboard-sis-organization-report` cho `ops-fe`.
- Change #2 `dashboard-sis-report-filter-export` cập nhật design theo thanh bộ lọc Search/Reset đã có, và làm tiếp BR8.7, BR8.4, drawer trên URL, xuất, liên kết chéo.
