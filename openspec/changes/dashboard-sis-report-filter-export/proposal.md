# Proposal: Bộ lọc chung, liên kết chéo và drawer đi sâu của báo cáo

PRD: LMS-F003

## Why

Change #1 (`dashboard-sis-organization-report`) dựng khung báo cáo, lọc được theo ngày ghi danh. Nhưng L&D và quản lý còn cần xem cùng số liệu ở phạm vi khác: theo nhóm, người, khoá, danh mục khoá, lớp. Họ cũng cần chuyển giữa hai loại báo cáo, và lấy ra Excel đúng dữ liệu đang thấy để báo cáo cấp quản lý hoặc lấy danh sách nhắc (PRD LMS-F003 v1.4, US8, US9, mục tiêu O1, O2).

Đây là change #2 trong 7 change của LMS-F003 (batch `lms-f003-report-dashboard`), gồm Unit U5. Theo PRD, U5 là cơ chế dùng chung: bộ lọc và nút xuất nghiệm thu trên màn Organization Report của change #1, còn drawer, liên kết chéo và nút xuất của từng màn Training Report nghiệm thu khi màn đó xong ở các change #3 đến #5. Frontend gọi API thật của `lms-be`; Backend làm theo flow riêng (change `upbase-221101-report-dashboard`).

## What Changes

- **Thanh bộ lọc chung (US8):**
  - Năm bộ lọc chọn nhiều là Group, Person, Course, Course category, Class, gắn vào khu bộ lọc của khung báo cáo cạnh Date range, nằm trên URL. Mỗi bộ lọc có ô tìm theo tên, chỉ liệt kê giá trị trong phạm vi xem (`GET /reports/filter-options`). Bộ lọc Group hiện đường dẫn đầy đủ của nhóm.
  - Nút "Clear filters" đưa mọi bộ lọc, kể cả Date range, về mặc định.
  - Ở Organization Report, khi lọc Course hoặc Class thì hiện ghi chú cạnh Total employees in scope và Training coverage.
- **Nhóm đang mở và bộ lọc Group (BR8.7):** chọn đúng một nhóm ở bộ lọc Group thì mở chi tiết nhóm đó; chọn nhiều nhóm thì ở lại tổng quan. Ở chi tiết một nhóm, bộ lọc Group chỉ liệt kê nhóm con. Clear filters không đóng nhóm đã mở.
- **Liên kết chéo (US8, BR8.2):** cơ chế dựng URL sang loại báo cáo kia, giữ bộ lọc của màn nguồn; liên kết chỉ hiện khi người xem có quyền loại đích. Trong change này gắn liên kết "khoá và lớp của nhóm" ở chi tiết một nhóm của Organization Report. Màn đích của Training Report và liên kết theo chiều ngược lại thuộc change #3.
- **Drawer đi sâu dùng chung (BR8.6):** tổng quát hoá drawer đi sâu của change #1 thành một component chung, gồm:
  - tiêu đề ghi đối tượng và con số;
  - bộ lọc chọn một có All, tuỳ chọn theo cấu hình;
  - phân trang và chỗ cho nút Export Excel ở chân drawer (nút do change `dashboard-sis-report-export` làm);
  - trạng thái trên URL.

  Organization Report chuyển sang dùng component này; drawer của Organization Report không có bộ lọc chọn một (bố cục chờ Design PIC chốt, giả định A24). Các màn Training Report dùng nó ở change #3 đến #5.
- **Xuất Excel (US9) đã tách** sang change `dashboard-sis-report-export` vì chờ Backend WP8 (`GET /reports/export-data`, DTO còn trống). Change này vẫn chừa chỗ cho nút xuất ở chân `DrillDrawer`; nút và luồng xuất do change kia làm.

## Capabilities

### New Capabilities

- `uplnd/dashboard-sis/report-filters`: bộ lọc chung Group, Person, Course, Course category, Class của mọi màn báo cáo: giá trị theo phạm vi xem, cách kết hợp, URL, Clear filters, và quan hệ giữa nhóm đang mở với bộ lọc Group.
- `uplnd/dashboard-sis/report-cross-link`: liên kết giữa Organization Report và Training Report, giữ bộ lọc và chỉ hiện khi có quyền loại đích.
- `uplnd/dashboard-sis/report-drill-drawer`: drawer đi sâu dùng chung: tiêu đề, bộ lọc chọn một, phân trang, chỗ cho nút xuất, trạng thái trên URL.

### Modified Capabilities

Không có spec chính nào trong `openspec/specs/`. Change #1 đang mở với các capability `report-shell` và `organization-report`. Change này nối vào chỗ change #1 đã chừa sẵn (khu bộ lọc, drawer), không sửa requirement của change #1. Riêng ghi chú Course/Class (BR8.4) và hành vi Clear filters được đặt trong `report-filters`.

## Ngoài phạm vi

- Drawer, nút xuất và liên kết chéo trên từng màn Training Report: change #3 đến #5 gắn vào bằng các component của change này.
- Bộ lọc và xuất của khối Points và Activity: change #6. Lịch gửi: change #7.
- Xuất Excel: change `dashboard-sis-report-export`.
- Mã Backend thuộc `lms-be`.

## Impact

- **`ops-fe`:**
  - `features/dashboard/src/report/`: thêm `filters/`, `drill/`, `cross-link`; sửa khung báo cáo, `useReportFilters` và các màn Organization Report của change #1;
  - `apps/ops-fe/src/apis/dashboard-report`: thêm `filter-options`;
  - `libs/core` kiểu dữ liệu.
- **API dùng:** `GET /reports/filter-options` (đã có, WP3.5).
- **Thư viện:** `exceljs` `^4.4.0` đã có trong `features/dashboard/package.json`, không thêm thư viện mới.
- **Phụ thuộc:** change #1 phải build xong phần khung, bộ lọc trên URL và drawer trước; WP4 của Backend.
