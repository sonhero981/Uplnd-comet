# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh của change #2 `dashboard-sis-report-filter-export` hoặc nhánh tách từ đó (đã có `ReportShell`, `DrillDrawer`, `DashboardReportAPI`). Cả change chờ Backend WP8 (`GET /reports/export-data` có phân trang), chưa có DTO; có thể làm trước trên dữ liệu giả của nhánh UI `origin/feat/ui-report-dashboard`. Kiểm: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system, kiểm trên trình duyệt.

## 1. [ops-fe] Xuất Excel theo trang

- [ ] 1.1 Thêm kiểu `export.ts` (`DashboardExportScreen`, query có `page_index`, `page_size`, `{header, sections[]}`) và `exportData(params, {signal})` trong `DashboardReportAPI`, đối chiếu với DTO của WP8 khi có (`lms-be:libs/interface/src/lib/dto/dashboard/export/`) và bỏ ghi chú "tạm"; kiểm typecheck giới hạn trong `libs/core` và thư mục API
- [ ] 1.2 Thêm `report/export/workbook.ts` (nhận các trang `{header, sections[]}` đã ghép, dựng workbook bằng `import('exceljs')` động, tên file `<tên dashboard> <YYYY-MM-DD HHmm>.xlsx`, giữ nguyên tên cột và giá trị); kiểm bằng một response thật của WP8: mở file trong Excel thấy phần đầu, đủ dòng, tiếng Việt đúng, tỷ lệ không bị làm tròn lại
- [ ] 1.3 Thêm `ExportWaitModal` (`BaseModal` không có nút đóng, câu "Preparing data for export. Please wait.", tiến độ theo số trang, nút "Cancel", phủ cả drawer), `useExport` và `ExportButton` (tooltip theo PRD, `AbortController`, vòng gọi từng trang 1.000 dòng tới hết và dừng báo lỗi nếu `as_of` đổi giữa các trang, chặn bấm lần nữa, toast lỗi "Couldn't export the file. Please try again.", mờ khi rỗng, đang tải, lỗi hoặc `NO_MANAGED_BRANCH`); kiểm Cancel huỷ request trong DevTools và không có file, rời trang khi đang chờ cũng huỷ request
- [ ] 1.4 Gắn nút xuất vào tổng quan (`ORG_OVERVIEW`), chi tiết nhóm (`ORG_GROUP_DETAIL`) và `DrillDrawer` (`ORG_DRILLDOWN` kèm `metric`, `group_id`) qua `exportRequests.ts`; kiểm AC9.1 (file đủ 45 dòng của 3 trang kèm bộ lọc và khoảng ngày) và AC9.7 (xoá bộ lọc ở chi tiết nhóm rồi xuất vẫn là nhóm đó)
- [ ] 1.5 Kiểm nhật ký: xuất thành công thì màn Activity log của change #1 có dòng Export file; xuất rồi bấm Cancel thì không có dòng mới (AC9.3, AC9.8)

- [ ] 1.6 Gắn `ExportButton` vào danh sách người của khối Points và Activity (`report/activity/ActivityPeopleTable.tsx`, `ORG_ACTIVITY_MEMBERS` kèm `group_id`, `group_ids`, `user_ids`, `date_from`, `date_to` và `only_active` khi đang lọc People with Points or Activities); kiểm file khi đang lọc có đúng số người có hoạt động (chuyển từ task 4.1 của change `dashboard-sis-organization-activity`, chờ WP8)
- [ ] 1.7 Kiểm file xuất của tổng quan và chi tiết nhóm có phần Points và Activity theo khoảng đang áp, hoặc "Mọi thời gian" khi không lọc (AC9.1, AC9.7) (chuyển từ task 4.2 của change `dashboard-sis-organization-activity`, chờ WP8)

## 2. [ops-fe] Kiểm tra tích hợp

- [ ] 2.1 Tài khoản My branches xuất ở tổng quan, mở file kiểm không có người ngoài nhánh hay chính người xuất (AC9.2)
- [ ] 2.2 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng, không import `antd` thô trong danh sách cấm; ghi vào báo cáo verify các chỗ lệch PRD (không giới hạn số dòng, nhật ký khi dựng file lỗi)

## Workflow follow-up

- Sau archive: thêm capability `report-export` vào `openspec/products.yaml` dưới `dashboard-sis`.
- Các change Training Report gắn `ExportButton` vào màn của mình.
