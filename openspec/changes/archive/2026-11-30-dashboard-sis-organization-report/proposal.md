# Proposal: Quyền xem báo cáo, khung báo cáo chung và Organization Report

PRD: LMS-F003

## Why

L&D và quản lý hiện phải gom số từ từng lớp để biết tình hình học của một phòng ban hay toàn công ty, nên phát hiện muộn người chưa học, chậm tiến độ, quá hạn (PRD LMS-F003 v1.4, mục 1, mục tiêu O1, O2). Change này mở phần nền của tính năng trên UpLMS Ops: admin gán quyền xem báo cáo kèm phạm vi dữ liệu, và L&D, quản lý xem Organization Report theo cơ cấu nhóm. Mọi change sau của LMS-F003 dựng trên phần này.

Đây là change #1 trong 7 change của LMS-F003, chia theo Unit của PRD (batch `lms-f003-report-dashboard`): change này gồm U2 (US2, US3) và U3 (US1, US4, US5, US17). Frontend gọi thẳng API thật của `lms-be`. Backend làm trong `lms-be` theo flow riêng của repo đó (change `upbase-221101-report-dashboard`, nhánh `origin/feature/report-dashboard`) và không có nhóm task ở đây.

## What Changes

- **Quyền xem báo cáo trong form vai (US2):** form thêm, sửa vai của `features/role` có hai hàng View Organization Report và View Training Report. Bật một hàng thì bắt buộc chọn Data scope là Entire company hoặc My branches, không có giá trị mặc định, và nút lưu mờ khi còn chọn thiếu. Form ghi ra đúng một trong bốn permission `gr_view_*_report_all|branch`, không hiện bốn permission đó thành ô chọn thô. Vai `superadmin` bị khoá vì đã có sẵn cả hai loại với phạm vi Entire company. Lỗi 422, 400 của Backend hiện thành câu theo PRD.
- **Lối vào theo quyền (US2, US3):** hai thẻ Organization Report và Training Report trong lưới chọn loại dashboard của màn Dashboard, cạnh các thẻ SIS. Thẻ hiện theo `GET /reports/access`; logic SIS giữ nguyên. Menu Dashboard hiện cho người chỉ có quyền báo cáo, kể cả tài khoản quản lý của Group. Route của báo cáo chặn người không có quyền bằng trang không có quyền. Trong change này thẻ Training Report chỉ hiện theo quyền; màn của nó thuộc change #3.
- **Màn nhật ký thao tác (US2):** màn chỉ đọc, chỉ `superadmin` mở được, gồm các cột Time, User, Action, Target, mới nhất ở trên, có phân trang và câu rỗng, nhãn Action bằng tiếng Anh theo PRD. Dữ liệu lấy từ `GET /reports/audit-logs`.
- **Khung báo cáo chung (US1, US3, US17):** đầu màn có "Updated at". Mỗi ô chỉ số có tooltip cách tính và đơn vị. Số và tỷ lệ định dạng theo BR0.28, "No data" khi giá trị `null`. Có các trạng thái đang tải, lỗi kèm Reload, rỗng theo lý do (`NO_DATA`, `FILTERED_OUT`), ngoài phạm vi xem (403) và chưa phụ trách nhánh nào (`NO_MANAGED_BRANCH`). Bộ lọc Date range nằm trên URL, không chọn được ngày sau hôm nay, có validate theo PRD, kèm ghi chú khoảng ngày đang lọc và số lượt bị loại vì không có ngày ghi danh.
- **Organization Report (US4, US5):**
  - tổng quan 13 chỉ số và bảng so sánh nhóm, sắp ở server, có ghi chú dưới bảng;
  - chi tiết một nhóm có đường dẫn nhóm, 13 chỉ số, bảng nhóm con, danh sách người tìm theo họ tên, danh sách khoá;
  - bấm một chỉ số đếm thì mở danh sách đi sâu, số dòng bằng con số đã bấm;
  - bấm họ tên thì mở hồ sơ học tập của LMS-F004, hoặc báo lý do khi không mở được.
- **Lệch có chủ ý so với PRD, theo thiết kế Backend mới hơn (quyết định của người dùng ngày 26/11/2026):** số liệu tính tại thời điểm request (`as_of`), nên không có cảnh báo số liệu cũ (AC1.5) và không có màn "đang tính lần đầu". Hai trạng thái này còn chờ PO chốt ở thiết kế Backend.

## Capabilities

### New Capabilities

- `uplnd/dashboard-sis/report-access`: quyền xem từng loại báo cáo kèm phạm vi dữ liệu gán cho vai, lối vào hai loại báo cáo theo quyền (thẻ, menu, chặn route), và cách phạm vi của người xem hiện trên màn.
- `uplnd/dashboard-sis/report-audit-log`: màn nhật ký thao tác của các báo cáo, chỉ vai quản trị hệ thống xem được.
- `uplnd/dashboard-sis/report-shell`: phần dùng chung của mọi màn báo cáo: thời điểm cập nhật, ô chỉ số có định nghĩa, cách hiện số, các trạng thái tải, lỗi, rỗng, ngoài phạm vi, chưa phụ trách nhánh nào, bộ lọc Date range và các ghi chú của nó.
- `uplnd/dashboard-sis/organization-report`: báo cáo theo cơ cấu nhóm: tổng quan, bảng so sánh nhóm, chi tiết nhóm với nhóm con, danh sách người và khoá, đi sâu, mở hồ sơ học tập.

### Modified Capabilities

Không có. Chưa có spec chính nào trong `openspec/specs/`.

## Ngoài phạm vi

- Bộ lọc Group, Person, Course, Course category, Class, nút Clear filters, liên kết chéo sang Training Report và xuất Excel (US8, US9): change #2 `dashboard-sis-report-filter-export`. Change này chỉ đặt chỗ cho thanh bộ lọc và nút xuất.
- Màn của Training Report (US22, US6, US7, US11, US18 đến US20): các change #3 đến #5. Trong danh sách khoá của chi tiết nhóm, tên khoá chưa mở chi tiết khoá cho tới change #3.
- Khối Points và Activity (US21): change #6. Lịch gửi báo cáo (US10): change #7.
- Mã Backend: thuộc `lms-be`.
- Change cũ `dashboard-sis-report-ui` (UI trên dữ liệu giả, nhánh `feat/ui-report-dashboard`) giữ nguyên, không phải nền của change này.

## Impact

- **`ops-fe`:**
  - `features/dashboard`: thẻ báo cáo, route và trang mới của Organization Report và nhật ký thao tác, khung báo cáo dùng chung;
  - `features/role`: form vai;
  - `libs/hooks`: menu Dashboard (`useMenuData`);
  - `libs/core`: hằng permission và kiểu dữ liệu;
  - `apps/ops-fe`: API class của báo cáo, route.
- **API dùng (đều của `lms-be`, app `ops`):** `GET /reports/access`, `GET /reports/audit-logs`, `GET /reports/organization/{overview, groups, groups/:id, groups/:id/children, members, courses, drilldown}`, cùng `POST /roles` và `PATCH /roles` hiện có.
- **Phụ thuộc Backend:**
  - WP0 đến WP3 đã xong: permission, `access`, `filter-options`, `audit-logs`, chặn khi gán quyền cho vai.
  - WP4 (API Organization Report) chưa có và DTO response của nó còn trống, nên các task gọi API Organization Report chờ WP4.
- **Phụ thuộc khác:** cây nhóm và quan hệ quản lý của Group (LMS-F002); hồ sơ học tập của LMS-F004.
