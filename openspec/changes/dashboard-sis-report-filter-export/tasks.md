# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh của change #1 `dashboard-sis-organization-report` hoặc nhánh tách từ nhánh đó, vì change này dựng tiếp trên khung, `useReportFilters`, `DashboardReportAPI` và `OrgDrillDrawer` của change #1. Kiểm như change #1: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 4.4 và 6.3.

Xuất Excel (US9) đã tách sang change `dashboard-sis-report-export` vì chờ Backend WP8 (`GET /reports/export-data`). Nhóm 1 đến 4 cần màn Organization Report của change #1 đã chạy.

## 1. [ops-fe] Kiểu dữ liệu và API

- [x] 1.1 Thêm kiểu `filter-options` (query `dashboard_type`, `field`, `parent_group_id`, `search`, phân trang; item `{id, name, path?}`; meta `state`, `empty_reason`) vào `libs/core/src/types/dashboard-report/`; kiểm so từng trường với `lms-be:libs/interface/src/lib/dto/dashboard/access/dashboard-filter-option.dto.ts` <!-- comet-task:57a8dc74-6d66-4fa1-88a4-9286b3d22f11 -->
- [x] 1.2 Thêm `filterOptions` vào `DashboardReportAPI` và interface, bật cờ tắt toast; kiểm `GET /reports/filter-options?dashboard_type=ORGANIZATION&field=group` trả dữ liệu thật từ trình duyệt <!-- comet-task:a5652de6-6226-445a-a415-d223abd4ec14 -->
- [x] 1.3 Thêm kiểu tạm `export.ts` (`DashboardExportScreen`, query, `{header, sections[]}`) và `exportData(params, {signal})` trong `DashboardReportAPI` (params có `page_index`, `page_size`); khi Backend đẩy WP8 thì đối chiếu tên trường với `lms-be:libs/interface/src/lib/dto/dashboard/export/` và bỏ ghi chú "tạm" (phần đối chiếu chờ WP8); kiểm typecheck giới hạn trong `libs/core`, `apps/ops-fe/src/apis/dashboard-report` <!-- comet-task:674e8f64-1bf8-49e8-85e0-d06eee4ba593 -->

## 2. [ops-fe] Thanh bộ lọc chung

- [ ] 2.1 Mở rộng `useReportFilters` của change #1 với `group_ids`, `user_ids`, `course_ids`, `course_category_ids`, `class_ids` (đọc URL; ghi URL khi bấm Search; đổi bộ lọc thì về trang 1; Clear filters xoá năm mảng và Date range, giữ `:groupId`); kiểm trên trình duyệt: chọn rồi bấm Search, F5 vẫn giữ, Back trả về bộ lọc trước, Clear filters ở chi tiết nhóm không rời nhóm <!-- comet-task:9c862316-7b6e-43e1-b992-51db23ff4ff9 -->
- [ ] 2.2 Thêm `OptionFilter` (bọc `BaseSelect`, `onSearch`, tải trang khi cuộn qua `useInfiniteQuery`, nhãn Group là `path`, bộ nhớ id → nhãn cho chip theo design D2); kiểm tìm có dấu tiếng Việt, cuộn tải thêm, mở URL có sẵn id thì chip có tên khi id nằm trong trang đã tải <!-- comet-task:9d3ed9d0-1017-4e8f-901f-fb15975da79e -->
- [ ] 2.3 Thêm `ReportFilterBar` và `usePendingFilters` (năm bộ lọc, giá trị chờ áp, nút "Search" ghi URL một lần và kiểm khoảng ngày, nút "Clear filters", nút "Filter" dưới 768px; Date range của change #1 đi qua cùng giá trị chờ) vào khu bộ lọc của `ReportShell` cạnh Date range; kiểm chọn ô chưa gọi API, bấm Search mới tải lại mọi khối của tổng quan và chi tiết nhóm theo bộ lọc, request mang đúng năm mảng id trong DevTools <!-- comet-task:655a5cd1-ac7d-4786-84ea-da6c2109d10f -->
- [ ] 2.4 Áp BR8.7: ở tổng quan, chọn đúng một nhóm thì sang chi tiết nhóm, hai nhóm trở lên thì ở lại với `group_ids`; ở chi tiết nhóm, bộ lọc Group gửi `parent_group_id`; kiểm đủ ba scenario của requirement "Nhóm đang mở và bộ lọc Group" <!-- comet-task:34638666-7ab6-4fe2-bffa-dbc7e40fa1dc -->
- [ ] 2.5 Thêm ghi chú BR8.4 cạnh Total employees in scope và Training coverage khi có `course_ids` hoặc `class_ids`; kiểm câu hiện khi lọc Course, ẩn khi bỏ lọc <!-- comet-task:04ea40bb-93f8-4ee3-aedb-c208748c74ed -->
- [ ] 2.6 Kiểm phạm vi và rỗng: tài khoản My branches mở bộ lọc Person chỉ thấy người trong nhánh, không có chính mình (AC8.2); lọc Group A và một khoá không ai trong A học ra câu bị lọc hết (AC8.5); mở URL có `group_ids` ngoài phạm vi ra câu ngoài phạm vi (AC8.6) <!-- comet-task:73782c54-fe57-4912-9614-c90a191ef869 -->

## 3. [ops-fe] Liên kết chéo

- [ ] 3.1 Thêm `report/constants/routes.ts` (route Organization và route Training dự kiến cho change #3), `buildCrossLink` và `CrossLink` (ẩn khi thiếu quyền loại đích); kiểm URL dựng ra giữ mọi bộ lọc hiện tại và thêm `group_ids` của nhóm nguồn <!-- comet-task:09a6f9fe-6ea9-4d06-a5c8-2d4423d8eec7 -->
- [ ] 3.2 Gắn liên kết "View courses and classes in Training Report" ở chi tiết nhóm; kiểm tài khoản chỉ có quyền Organization không thấy liên kết (AC8.4), tài khoản có cả hai quyền thấy liên kết với URL đúng (màn đích nghiệm thu ở change #3) <!-- comet-task:f9fb24b0-d9ec-4244-949d-ba2888db1a79 -->

## 4. [ops-fe] Drawer đi sâu dùng chung

- [ ] 4.1 Tổng quát hoá `OrgDrillDrawer` thành `report/drill/DrillDrawer` theo cấu hình ở design D6 (`title`, `columns`, `filterOptions?`, `query`, `exportRequest`), trạng thái `drill`, `drill_filter` và trang trên URL; kiểm drawer của Organization Report hoạt động như trước (số dòng bằng con số, F5 giữ drawer, Back đóng drawer) <!-- comet-task:324f7721-e57e-44b5-9ce8-3a82cfd3f70f -->
- [ ] 4.2 Thêm bộ lọc chọn một có All khi có `filterOptions`, mở sẵn ở loại đã bấm, đổi lựa chọn thì gọi lại API; kiểm bằng một cấu hình thử trên Organization Report chỉ trong môi trường dev (không phát hành), rồi gỡ cấu hình thử <!-- comet-task:e08b8cfb-e44c-47e9-9e45-f803d06df31d -->
- [ ] 4.3 Chuyển drawer của Organization Report sang `DrillDrawer` không có `filterOptions` và xoá `OrgDrillDrawer` cũ; kiểm không còn import nào tới file cũ <!-- comet-task:d7606f40-c88c-4523-b561-79c30258acf3 -->
- [ ] 4.4 Mốc: chạy `pnpm --dir ../ops-fe typecheck:ops-fe` và `build:ops-fe`, không có lỗi mới so với baseline <!-- comet-task:69f23718-4000-49ec-b1f6-070f6811309c -->

## 5. [ops-fe] Kiểm tra cuối

- [ ] 5.1 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng, không import `antd` thô trong danh sách cấm; ghi vào báo cáo verify các AC chờ change khác (AC8.3, AC8.7, AC8.8 chờ màn Training ở change #3 đến #5), các chỗ lệch PRD, và rằng AC8.1, AC8.9 (lọc Group A, B và Course K ở tổng quan kèm Date range, so số với response, chọn đúng nhóm A sang chi tiết) kiểm ở bước Verify trên môi trường có WP4 <!-- comet-task:173392df-a9bc-4d0d-87c0-612b5dae2f22 -->

## Workflow follow-up

- Sau archive: thêm ba capability `report-filters`, `report-cross-link`, `report-drill-drawer` vào `openspec/products.yaml` dưới `dashboard-sis`.
- Change #3 `dashboard-sis-training-report` gắn `ReportFilterBar`, `DrillDrawer`, `CrossLink` vào màn Training Report.
