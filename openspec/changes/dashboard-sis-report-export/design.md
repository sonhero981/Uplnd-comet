Tech design: /Users/hello/Documents/upbase-sources/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem `proposal.md` và spec `report-export`. Change này tách ra từ `dashboard-sis-report-filter-export` (change #2): các quyết định về xuất Excel (D7 cũ, FE D8) chuyển sang đây. Dựng trên `ReportShell`, `DrillDrawer`, `DashboardReportAPI` của change #2, màn Organization Report và Activity log của change #1.

Hợp đồng Backend (`lms-be`, `openspec/changes/upbase-221101-report-dashboard/` trên `origin/feature/report-dashboard`): `GET /reports/export-data` (WP8) **chưa làm, DTO còn trống**. Frontend dựa vào mô tả: query `screen` (`ORG_OVERVIEW`, `ORG_GROUP_DETAIL`, `ORG_DRILLDOWN` …), `id?`, `metric?`, `group_id?`, các bộ lọc; phản hồi `{header, sections[]}`; nhật ký `EXPORT` do Backend ghi. Hiện trạng `ops-fe`: `exceljs ^4.4.0` có ở `features/dashboard/package.json`; nhánh UI `origin/feat/ui-report-dashboard` đã có bản dùng dữ liệu giả của `report/export/*` (`useExport`, `ExportButton`, `ExportWaitModal`, `exportRequests`, `workbook.ts`), nên change này nối bản đó vào API thật.

Quy tắc dùng chung: kiểm bằng `lint:changed`, typecheck giới hạn, hook design-system; không màu cứng; mỗi tệp dưới 300 dòng; chữ trên màn bằng tiếng Anh từ `constants/labels.ts`, còn nội dung file giữ tiếng Việt Backend trả.

## Goals / Non-Goals

**Goals:** xuất Excel đúng dữ liệu đang xem, đủ dòng, huỷ được, dùng chung cho mọi màn; để các change Training Report chỉ gắn `ExportButton`.

**Non-Goals:** không đặt trần tổng số dòng; không đổi API Backend; không làm xuất của Training Report, Points và Activity, lịch gửi.

## Decisions

### D1. Lấy dữ liệu theo trang 1.000 dòng, ghép thành một file

`useExport.start(req)` gọi `DashboardReportAPI.exportData({...req.params, screen, page_index, page_size: 1000}, {signal})` lần lượt tới hết, ghép các dòng theo thứ tự trang, `header` lấy từ trang đầu, màn chờ cập nhật tiến độ theo số trang. Các trang phải cùng một `as_of`: nếu đổi giữa các trang thì dừng và báo lỗi xuất để thử lại. Không đặt trần tổng. Đã kiểm: PRD BR9.5 còn [đề xuất], câu hỏi mở 3 chưa trả lời; thiết kế BE hiện trả đủ dòng; các sprint trước không có giới hạn xuất ở FE (chỉ Gamification có `EXPORT_MAX_ROWS = 1_000_000` ở BE). Bỏ hằng 50.000 và mã giả `422|650099` của nhánh UI. Phụ thuộc BE: `export-data` có phân trang, trả `as_of` ở mọi trang, ghi nhật ký `EXPORT` một lần cho cả lượt xuất.

### D2. Huỷ, chặn bấm hai lần, màn chờ

`Cancel` hoặc rời trang gọi `abort()` và đặt cờ `cancelled`: bỏ mọi trang đã tải, không có file. `start` không làm gì khi đang chạy. `ExportWaitModal` là `BaseModal` không có nút đóng, chỉ nút "Cancel", `zIndex` cao hơn drawer để phủ cả drawer (BR9.6); không dùng `ProcessingModal` vì không có nút huỷ và có chữ tiếng Việt cứng. Phương án đã xét: overlay tự viết bằng `div` cố định, bị loại vì `BaseModal` đã có focus trap và lớp phủ.

### D3. Dựng file

`workbook.ts` dựng bằng `import('exceljs')` động (không đưa `exceljs` vào bundle trang khi chưa xuất): các dòng đầu từ `header`, mỗi `section` thành một bảng có tiêu đề. Tên cột và giá trị lấy nguyên từ Backend, không dùng `labels.ts`, không làm tròn lại. Tên file `<tên dashboard> <YYYY-MM-DD HHmm>.xlsx` từ hai trường Backend trả.

### D4. Màn xuất và nút

| Màn | `screen` |
|---|---|
| Tổng quan | `ORG_OVERVIEW` |
| Chi tiết nhóm | `ORG_GROUP_DETAIL` (`id`) |
| Drawer Organization | `ORG_DRILLDOWN` (`metric`, `group_id`) |

`exportRequests.ts` là một chỗ ánh xạ màn → `ExportRequest`, tên tham số theo `DashboardExportQueryDto` của Backend; tham số chưa có trong DTO đánh dấu `TODO(be-contract)`. Nút ở cụm phải của card lọc (cùng Schedule report) và ở chân drawer cạnh Close; mờ khi rỗng, đang tải, lỗi, `NO_MANAGED_BRANCH`. Lỗi mạng, lỗi Backend hay lỗi dựng file đều đóng màn chờ và báo toast "Couldn't export the file. Please try again."; request `export-data` bật cờ tắt toast chung.

### Thành phần dùng lại và mới (ops-fe)

| Dùng lại | Mới và lý do |
|---|---|
| `BaseModal`, `ButtonPrimary`/`ButtonSecondary`, `Tooltip`, `exceljs`, `react-hot-toast` | `ExportButton`, `ExportWaitModal`, `useExport`, `workbook.ts`: repo không có luồng xuất theo dữ liệu JSON kèm huỷ và phân trang |

### Prototype mà task bám theo

Prototype `docs/prototype/report-dashboard/index-color.html`: nút Export Excel màu chính ở cụm phải card lọc, tooltip "Exports the data shown with the current filters, including all pages. Clear the filters to export all data for what you're viewing."; chân drawer có Close và Export Excel; màn chờ có vòng quay, "Preparing data for export. Please wait." và Cancel. Nhánh UI đã khớp các điểm này (đọc mã, chưa so hình). Khác biệt có chủ ý: màn chờ có thêm tiến độ theo số trang.

## Risks / Trade-offs

- [WP8 `export-data` chưa có DTO; tên `page_index`, `page_size`, `as_of`, `header`, `sections` là suy đoán] → kiểu tạm ở `libs/core/src/types/dashboard/export.ts`, đối chiếu khi WP8 có DTO; mọi task xuất chờ WP8.
- [Nhật ký vẫn ghi khi trình duyệt dựng file lỗi sau khi nhận dữ liệu] → lệch BR9.6, báo PO ở báo cáo verify.
- [Xuất theo trang 1.000 dòng cần nhiều lần gọi, tốn bộ nhớ khi ghép] → màn chờ có tiến độ và Cancel; đo với tenant lớn nhất khi verify.

## Migration Plan

Không có dữ liệu cần chuyển. Phát hành sau change #2 và khi WP8 đã lên cùng môi trường; rollback là revert nhánh `ops-fe`.

## Open Questions

- Backend: `export-data` có nhận `page_index`, `page_size` (FE dùng 1.000) và trả `as_of` ở mọi trang không; nhật ký `EXPORT` chỉ ghi một lần cho cả lượt xuất?
- Backend: tên trường chính xác của `header` và `sections`, và trường cho tên dashboard và thời điểm cập nhật dùng đặt tên file.
