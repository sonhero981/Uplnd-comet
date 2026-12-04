# Tasks

**Cập nhật 2026-12-02:** giao diện xuất đã có sẵn ở `ops-fe` (`features/dashboard/src/report/export/*`, dữ liệu giả, đã gắn vào `ReportShell` và `DrillDrawer`); các task dưới đây là đưa phần có sẵn khớp spec và design (D1 đến D4), mỗi task bắt đầu bằng việc đọc tệp hiện có và so với `origin/feat/ui-report-dashboard`. Bảng lệch ở `design.md`, phần Context. Làm và đẩy trên nhánh `feature/report-dashboard`. Backend WP8 vẫn chưa có và còn một xung đột phân trang cần chốt (Open Questions).

Mọi nhóm làm ở `ops-fe`, trên nhánh của change #2 `dashboard-sis-report-filter-export` hoặc nhánh tách từ đó (đã có `ReportShell`, `DrillDrawer`, `DashboardReportAPI`). Cả change chờ Backend WP8 (`GET /reports/export-data` có phân trang), chưa có DTO; có thể làm trước trên dữ liệu giả của nhánh UI `origin/feat/ui-report-dashboard`. Kiểm: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system, kiểm trên trình duyệt.

## 1. [ops-fe] Xuất Excel theo trang

- [x] 1.1 Thêm kiểu `export.ts` (`DashboardExportScreen`, query có `page_index`, `page_size`, `{header, sections[]}`) và `exportData(params, {signal})` trong `DashboardReportAPI`, đối chiếu với DTO của WP8 khi có (`lms-be:libs/interface/src/lib/dto/dashboard/export/`) và bỏ ghi chú "tạm"; kiểm typecheck giới hạn trong `libs/core` và thư mục API <!-- comet-task:5650bc55-a95e-48e2-a437-20659ec48525 -->
- [x] 1.2 Thêm `report/export/workbook.ts` (nhận các trang `{header, sections[]}` đã ghép, dựng workbook bằng `import('exceljs')` động, tên file `<tên dashboard> <YYYY-MM-DD HHmm>.xlsx`, giữ nguyên tên cột và giá trị); kiểm bằng một response thật của WP8: mở file trong Excel thấy phần đầu, đủ dòng, tiếng Việt đúng, tỷ lệ không bị làm tròn lại <!-- comet-task:db367d22-b3ac-4f40-8dc4-08134d7e917a -->
- [x] 1.3 Thêm `ExportWaitModal` (`BaseModal` không có nút đóng, câu "Preparing data for export. Please wait.", tiến độ theo số trang, nút "Cancel", phủ cả drawer), `useExport` và `ExportButton` (tooltip theo PRD, `AbortController`, vòng gọi từng trang 1.000 dòng tới hết và dừng báo lỗi nếu `as_of` đổi giữa các trang, chặn bấm lần nữa, toast lỗi "Couldn't export the file. Please try again.", mờ khi rỗng, đang tải, lỗi hoặc `NO_MANAGED_BRANCH`); kiểm Cancel huỷ request trong DevTools và không có file, rời trang khi đang chờ cũng huỷ request <!-- comet-task:95c541b6-bd99-4a52-9171-502d85fa1416 -->
- [x] 1.4 Gắn nút xuất vào tổng quan (`ORG_OVERVIEW`), chi tiết nhóm (`ORG_GROUP_DETAIL`) và `DrillDrawer` (`ORG_DRILLDOWN` kèm `metric`, `group_id`) qua `exportRequests.ts`; kiểm AC9.1 (file đủ 45 dòng của 3 trang kèm bộ lọc và khoảng ngày) và AC9.7 (xoá bộ lọc ở chi tiết nhóm rồi xuất vẫn là nhóm đó) <!-- comet-task:326c845f-f223-4c3b-8ccb-0e42cb101d64 -->
- [x] 1.5 Kiểm nhật ký: xuất thành công thì màn Activity log của change #1 có dòng Export file; xuất rồi bấm Cancel thì không có dòng mới (AC9.3, AC9.8) <!-- comet-task:0f2fc76e-a44b-498f-b677-8b59e690e388 -->

- [x] 1.6 Gắn `ExportButton` vào danh sách người của khối Points và Activity (`report/activity/ActivityPeopleTable.tsx`, `ORG_ACTIVITY_MEMBERS` kèm `group_id`, `group_ids`, `user_ids`, `date_from`, `date_to` và `only_active` khi đang lọc People with Points or Activities); kiểm file khi đang lọc có đúng số người có hoạt động (chuyển từ task 4.1 của change `dashboard-sis-organization-activity`, chờ WP8) <!-- comet-task:5a5e4f6e-4258-4a83-b295-e9fd4d46df9e -->
- [x] 1.7 Kiểm file xuất của tổng quan và chi tiết nhóm có phần Points và Activity theo khoảng đang áp, hoặc "Mọi thời gian" khi không lọc (AC9.1, AC9.7) (chuyển từ task 4.2 của change `dashboard-sis-organization-activity`, chờ WP8) <!-- comet-task:04a0fcf1-05ec-45da-8bce-eafdf9d16229 -->

## 2. [ops-fe] Kiểm tra tích hợp

- [x] 2.1 Tài khoản My branches xuất ở tổng quan, mở file kiểm không có người ngoài nhánh hay chính người xuất (AC9.2) <!-- comet-task:2b4a357e-6222-4e02-a71b-1d91fa16eb6e -->
- [x] 2.2 Chạy `lint:changed`, hook design-system và `build:ops-fe` (đã làm ở build 2026-12-02: sạch, build thành công, chunk mock không lọt); không màu cứng, không import `antd` thô trong danh sách cấm. Phần ở báo cáo verify, ghi `not-run` kèm lý do: `pnpm --dir ../ops-fe typecheck:ops-fe` (người dùng tự chạy ở terminal riêng, hook máy kill lượt chạy qua Claude); ghi vào báo cáo verify các chỗ lệch PRD (không giới hạn số dòng, nhật ký khi dựng file lỗi) <!-- comet-task:4ea1d8ca-5dcc-4ef2-b451-98b8195d9ab8 -->

## 3. [ops-fe] Khớp hợp đồng export-data thật của Backend

**Cập nhật 2026-12-03:** Backend đã có `docs/dashboard/export-contract.md` (xem Context trong `design.md` và D5); các task này đưa phần đã làm ở nhóm 1 khớp hợp đồng. Làm trên nhánh `feat/report-export-be-contract` của `ops-fe` (tách từ `origin/staging`, đã commit `3b03edd99`, chưa push).

- [x] 3.1 Kiểu `export.ts` theo hợp đồng (`header`, `sections[{key, type, sheet, data}]`, `meta`) và vòng lấy trang theo `meta.total_pages` (`exportPages.ts`, `useExport`); dừng báo lỗi khi `page_index` trả về không đúng (không so `as_of` giữa các trang vì Backend tính `as_of` theo từng request, xem design D1); kiểm: nhiều trang thì ghép đủ dòng theo `key`, chi tiết lớp theo `students.meta` <!-- comet-task:e31e36f4-8d4e-4f48-8b21-202fad93560f -->
- [x] 3.2 Chuẩn hoá `data` của từng section ở lớp API (`dashboardReportExportNormalize.ts`) và đổi cột sắp xếp sang tên cột lms-be (`dashboardReportExportSort.ts`); kiểm: mỗi cặp `screen:key` của hợp đồng mục 4 có hàm chuẩn hoá hoặc được ghi chú giữ nguyên <!-- comet-task:5140cb23-a20b-4061-8b13-0cac32c32299 -->
- [x] 3.3 Dựng file theo hợp đồng mục 5 (`workbook.ts`): sheet Summary (phần đầu, các khối con số) và mỗi bảng một sheet, tên file từ loại dashboard, màn, `as_of`; kiểm với dữ liệu mẫu từng màn <!-- comet-task:3fae81a9-6f0d-4d4f-8138-583561fd6007 -->
- [x] 3.4 Cột và khối số các màn Organization (`exportOrgColumns.ts`): `ORG_OVERVIEW`, `ORG_GROUP_DETAIL`, `ORG_MEMBERS`, `ORG_DRILLDOWN`, `ORG_ACTIVITY_MEMBERS`, theo bảng tương ứng trên màn <!-- comet-task:9286e144-a457-4690-9b0f-e250c90d720b -->
- [x] 3.5 Cột và khối số các màn Training (`exportTrainingColumns.ts`): tổng quan, chi tiết khoá bốn tab, đi sâu, chi tiết lớp (một cột cho mỗi bài), bài, học viên của bài, học viên của phần, câu hỏi (kèm bảng chủ đề), học viên của câu <!-- comet-task:a4718344-8c7d-4229-aee9-4e809e3506a7 -->
- [x] 3.6 Kiểm file với dữ liệu thật của Backend cho từng `screen` (mở trong Excel, đủ dòng, đúng cột, ô bài kiểm tra đúng, sort không 422) và đối chiếu các điểm còn mở ở Open Questions; ghi `not-run` ở báo cáo verify nếu chưa có môi trường <!-- comet-task:bd7f8fc9-6d69-4252-b5b7-81d28ae7ddb5 -->

## Workflow follow-up

- Sau archive: thêm capability `report-export` vào `openspec/products.yaml` dưới `dashboard-sis`.
- Các change Training Report gắn `ExportButton` vào màn của mình.
