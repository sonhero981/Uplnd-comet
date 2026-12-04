# Proposal: Xuất Excel của báo cáo

PRD: LMS-F003

Nguồn: PRD `261112-report-dashboard` v1.4, Unit U5 (US9). Tách ra từ change `dashboard-sis-report-filter-export` (change #2) vì phần xuất Excel phụ thuộc Backend WP8 (`GET /reports/export-data`, DTO còn trống), trong khi bộ lọc, liên kết chéo và `DrillDrawer` của change #2 làm được ngay và là nền cho các change Training Report. Change này dựng tiếp trên `ReportShell`, `DrillDrawer` và `DashboardReportAPI` của change #2.

## Why

L&D và quản lý cần lấy ra Excel đúng dữ liệu đang xem để lập báo cáo cấp quản lý hoặc lấy danh sách nhắc học (mục tiêu O1, O2). Phần này tách riêng để không chặn việc đóng change #2, và để làm khi Backend đã có `export-data` có phân trang.

## What Changes

- **Nút Export Excel (US9):** ở tổng quan, chi tiết nhóm và drawer của Organization Report. Bấm là xuất ngay theo bộ lọc đang áp và đối tượng đang mở, không có lựa chọn. Nút mờ khi màn rỗng, đang tải, lỗi hoặc chưa phụ trách nhánh nào.
- **Màn chờ xuất:** phủ màn đang xem kể cả drawer, câu "Preparing data for export. Please wait.", vòng quay, tiến độ theo số trang, nút "Cancel"; huỷ hoặc rời trang thì không có file và request bị huỷ.
- **Lấy dữ liệu theo trang:** Frontend gọi `export-data` từng trang 1.000 dòng, nhiều lần, tới hết rồi ghép thành một file đủ dòng (quyết định của người giao việc); không so `as_of` giữa các trang vì Backend tính `as_of` theo từng request (cập nhật 2026-12-03, chờ Backend ghim cùng `as_of`). Không đặt trần tổng số dòng.
- **Dựng file `.xlsx` bằng `exceljs`** nạp động, phần đầu file và tên file theo PRD; tên cột và giá trị tiếng Việt lấy nguyên từ Backend.
- **Lệch có chủ ý so với PRD:** không báo trước vượt giới hạn dòng (BR9.5, AC9.5) vì chưa có giới hạn (PRD câu hỏi mở 3); nhật ký xuất do Backend ghi nên có thể ghi dù trình duyệt dựng file lỗi sau đó (lệch BR9.6).

## Capabilities

### New Capabilities
- `uplnd/dashboard-sis/report-export`: xuất Excel ở mọi màn, tab và drawer theo bộ lọc đang áp, màn chờ huỷ được, nội dung, phần đầu và tên file.

### Modified Capabilities

Không có spec chính nào. Capability này chuyển từ change #2 (`dashboard-sis-report-filter-export`), nơi nó đã bị gỡ.

## Ngoài phạm vi

- Nút xuất trên từng màn Training Report: các change Training Report gắn `ExportButton` của change này.
- Xuất của khối Points và Activity (change #6), gửi theo lịch (change #7).
- Mã Backend `export-data` thuộc `lms-be`.

## Impact

- **`ops-fe`:** `features/dashboard/src/report/export/` (`useExport`, `ExportButton`, `ExportWaitModal`, `exportRequests`, `workbook.ts`), gắn vào tổng quan, chi tiết nhóm và `DrillDrawer`; kiểu `export.ts` ở `libs/core/src/types/dashboard`.
- **API dùng:** `GET /reports/export-data` (WP8, chưa có DTO; cần `page_index`, `page_size`, `as_of` ở mọi trang, nhật ký xuất ghi một lần).
- **Thư viện:** `exceljs ^4.4.0` đã có.
- **Phụ thuộc:** change #2 `dashboard-sis-report-filter-export` (`DrillDrawer`, `ReportShell`), change #1 (màn Organization Report, Activity log); Backend WP8.
