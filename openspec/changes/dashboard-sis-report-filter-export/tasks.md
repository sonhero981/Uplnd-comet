# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh của change #1 `dashboard-sis-organization-report` hoặc nhánh tách từ nhánh đó, vì change này dựng tiếp trên khung, `useReportFilters`, `DashboardReportAPI` và `OrgDrillDrawer` của change #1. Kiểm như change #1: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 4.4 và 6.3.

Nhóm 5 cần `GET /reports/export-data` của Backend WP8, chưa có trên `lms-be` `origin/feature/report-dashboard`, nên nhóm 5 chờ WP8. Nhóm 1 đến 4 cần màn Organization Report của change #1 đã chạy.

## 1. [ops-fe] Kiểu dữ liệu và API

- [ ] 1.1 Thêm kiểu `filter-options` (query `dashboard_type`, `field`, `parent_group_id`, `search`, phân trang; item `{id, name, path?}`; meta `state`, `empty_reason`) vào `libs/core/src/types/dashboard-report/`; kiểm so từng trường với `lms-be:libs/interface/src/lib/dto/dashboard/access/dashboard-filter-option.dto.ts`
- [ ] 1.2 Thêm `filterOptions` vào `DashboardReportAPI` và interface, bật cờ tắt toast; kiểm `GET /reports/filter-options?dashboard_type=ORGANIZATION&field=group` trả dữ liệu thật từ trình duyệt
- [ ] 1.3 Thêm kiểu tạm `export.ts` (`DashboardExportScreen`, query, `{header, sections[]}`) và `exportData(params, {signal})` trong `DashboardReportAPI`; khi Backend đẩy WP8 thì đối chiếu tên trường với `lms-be:libs/interface/src/lib/dto/dashboard/export/` và bỏ ghi chú "tạm" (phần đối chiếu chờ WP8); kiểm typecheck giới hạn trong `libs/core`, `apps/ops-fe/src/apis/dashboard-report`

## 2. [ops-fe] Thanh bộ lọc chung

- [ ] 2.1 Mở rộng `useReportFilters` của change #1 với `group_ids`, `user_ids`, `course_ids`, `course_category_ids`, `class_ids` (đọc, ghi URL; đổi bộ lọc thì về trang 1; Clear filters xoá năm mảng và Date range, giữ `:groupId`); kiểm trên trình duyệt: chọn rồi F5 vẫn giữ, Back trả về bộ lọc trước, Clear filters ở chi tiết nhóm không rời nhóm
- [ ] 2.2 Thêm `ReportOptionSelect` (bọc `HookFormSelectMultiple`, `onSearch`, `handleNextPage` qua `useInfiniteQuery`, nhãn Group là `path`, bộ nhớ id → nhãn cho chip theo design D2); kiểm tìm có dấu tiếng Việt, cuộn tải thêm, mở URL có sẵn id thì chip có tên khi id nằm trong trang đã tải
- [ ] 2.3 Thêm `ReportFilterBar` (năm bộ lọc và nút "Clear filters") vào khu bộ lọc của `ReportShell` cạnh Date range; kiểm mọi khối của tổng quan và chi tiết nhóm tải lại theo bộ lọc, request mang đúng năm mảng id trong DevTools
- [ ] 2.4 Áp BR8.7: ở tổng quan, chọn đúng một nhóm thì sang chi tiết nhóm, hai nhóm trở lên thì ở lại với `group_ids`; ở chi tiết nhóm, bộ lọc Group gửi `parent_group_id`; kiểm đủ ba scenario của requirement "Nhóm đang mở và bộ lọc Group"
- [ ] 2.5 Thêm ghi chú BR8.4 cạnh Total employees in scope và Training coverage khi có `course_ids` hoặc `class_ids`; kiểm câu hiện khi lọc Course, ẩn khi bỏ lọc
- [ ] 2.6 Kiểm phạm vi và rỗng: tài khoản My branches mở bộ lọc Person chỉ thấy người trong nhánh, không có chính mình (AC8.2); lọc Group A và một khoá không ai trong A học ra câu bị lọc hết (AC8.5); mở URL có `group_ids` ngoài phạm vi ra câu ngoài phạm vi (AC8.6)

## 3. [ops-fe] Liên kết chéo

- [ ] 3.1 Thêm `report/constants/routes.ts` (route Organization và route Training dự kiến cho change #3), `buildCrossLink` và `CrossLink` (ẩn khi thiếu quyền loại đích); kiểm URL dựng ra giữ mọi bộ lọc hiện tại và thêm `group_ids` của nhóm nguồn
- [ ] 3.2 Gắn liên kết "View courses and classes in Training Report" ở chi tiết nhóm; kiểm tài khoản chỉ có quyền Organization không thấy liên kết (AC8.4), tài khoản có cả hai quyền thấy liên kết với URL đúng (màn đích nghiệm thu ở change #3)

## 4. [ops-fe] Drawer đi sâu dùng chung

- [ ] 4.1 Tổng quát hoá `OrgDrillDrawer` thành `report/drill/DrillDrawer` theo cấu hình ở design D6 (`title`, `columns`, `filterOptions?`, `query`, `exportRequest`), trạng thái `drill`, `drill_filter` và trang trên URL; kiểm drawer của Organization Report hoạt động như trước (số dòng bằng con số, F5 giữ drawer, Back đóng drawer)
- [ ] 4.2 Thêm bộ lọc chọn một có All khi có `filterOptions`, mở sẵn ở loại đã bấm, đổi lựa chọn thì gọi lại API; kiểm bằng một cấu hình thử trên Organization Report chỉ trong môi trường dev (không phát hành), rồi gỡ cấu hình thử
- [ ] 4.3 Chuyển drawer của Organization Report sang `DrillDrawer` không có `filterOptions` và xoá `OrgDrillDrawer` cũ; kiểm không còn import nào tới file cũ
- [ ] 4.4 Mốc: chạy `pnpm --dir ../ops-fe typecheck:ops-fe` và `build:ops-fe`, không có lỗi mới so với baseline

## 5. [ops-fe] Xuất Excel (chờ WP8)

- [ ] 5.1 Thêm `report/export/buildWorkbook.ts` (nhận `{header, sections[]}`, dựng workbook bằng `import('exceljs')` động, tên file `<tên dashboard> <YYYY-MM-DD HHmm>.xlsx`, giữ nguyên tên cột và giá trị); kiểm bằng một response thật của WP8: mở file trong Excel thấy phần đầu, đủ dòng, tiếng Việt đúng, tỷ lệ không bị làm tròn lại
- [ ] 5.2 Thêm `ExportWaitingOverlay` (`BaseModal` không có nút đóng, câu "Preparing data for export. Please wait.", nút "Cancel", phủ cả drawer) và `ExportButton` (tooltip theo PRD, `AbortController`, chặn bấm lần nữa, toast lỗi "Couldn't export the file. Please try again.", mờ khi rỗng, đang tải, lỗi hoặc `NO_MANAGED_BRANCH`); kiểm Cancel huỷ request trong DevTools và không có file, rời trang khi đang chờ cũng huỷ request
- [ ] 5.3 Gắn nút xuất vào tổng quan (`ORG_OVERVIEW`), chi tiết nhóm (`ORG_GROUP_DETAIL`) và `DrillDrawer` (`ORG_DRILLDOWN` kèm `metric`, `group_id`); kiểm AC9.1 (file đủ 45 dòng của 3 trang kèm bộ lọc và khoảng ngày) và AC9.7 (xoá bộ lọc ở chi tiết nhóm rồi xuất vẫn là nhóm đó)
- [ ] 5.4 Kiểm nhật ký: xuất thành công thì màn Activity log của change #1 có dòng Export file; xuất rồi bấm Cancel thì không có dòng mới (AC9.3, AC9.8)

## 6. [ops-fe] Kiểm tra tích hợp

- [ ] 6.1 Đi hết luồng AC8.1, AC8.9 trên môi trường có WP4: lọc Group A, B và Course K ở tổng quan, thêm Date range, so số với response; chọn đúng nhóm A thì sang chi tiết, quay lại chọn A và B thì ở lại tổng quan; chụp màn hình cho PO, Design PIC
- [ ] 6.2 Tài khoản My branches xuất ở tổng quan, mở file kiểm không có người ngoài nhánh hay chính người xuất (AC9.2)
- [ ] 6.3 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng, không import `antd` thô trong danh sách cấm; ghi vào báo cáo verify các AC chờ change khác (AC8.3, AC8.7, AC8.8 chờ màn Training ở change #3 đến #5) và các chỗ lệch PRD (không giới hạn số dòng, nhật ký khi dựng file lỗi)

## Workflow follow-up

- Sau archive: thêm bốn capability `report-filters`, `report-cross-link`, `report-drill-drawer`, `report-export` vào `openspec/products.yaml` dưới `dashboard-sis`.
- Change #3 `dashboard-sis-training-report` gắn `ReportFilterBar`, `DrillDrawer`, `ExportButton`, `CrossLink` vào màn Training Report.
