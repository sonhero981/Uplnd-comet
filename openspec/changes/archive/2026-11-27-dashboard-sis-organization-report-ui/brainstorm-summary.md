# Brainstorm summary: dashboard-sis-organization-report-ui

## Đã chốt (người dùng)
- Phạm vi: khung chung và Organization Report. Chỉ dùng dữ liệu giả, chỉ sửa `ops-fe`. Chưa hiện thẻ Training Report.
- Hợp đồng theo Backend nhánh `feature/report-dashboard`: bộ lọc ngày là `date_from`/`date_to`; không làm stale; không làm `NOT_READY`.
- Bố cục theo prototype `index-color.html`.
- Workspace: thư mục hiện tại, nhánh `feat/ui-report-dashboard`.
- Jira: story `UPLND-552`, `UPLND-553`. Sub-task FE 589 đến 594 ghép vào các nhóm 2, 4, 5.

## Phương án nguồn dữ liệu giả (ứng viên, chờ duyệt)
1. **Chọn implementation qua DI** (đề xuất). Interface `IDashboardReportAPI` có hai class: thật và mock. Class nào được dùng do `VITE_REPORT_MOCK` quyết, và được inject qua `FeatureContext`. Màn và hook không biết nguồn nào đang chạy. Khi nối Backend chỉ đổi cờ và kiểu. Dữ liệu mock được tính từ seed theo luật PRD, có `__mock_state` để xem từng trạng thái.
2. **`msw`.** Chặn request ở tầng mạng nên giống thật nhất. Đổi lại phải thêm phụ thuộc và service worker, mà repo chưa có tiền lệ.
3. **Mock thẳng trong hook như Group.** Nhanh nhất, nhưng khi nối Backend phải sửa từng hook.

## Thiết kế ứng viên
Xem `design.md` mục Decisions 1 đến 9: DI, kiểu ở `libs/core`, route riêng có `PermissionRoute`, `useReportFilters` trên URL, `Table` đặt `isSetSearchParams={false}`, query key `reportKeys`, mã `403|650001` thêm vào `toastExceptions`, danh sách component `@ops/ui` dùng lại, component mới đặt trong feature.

## Spec Patch
Không có.

## Rủi ro
- Tên trường response là bản tạm, đánh dấu `TODO(be-contract)`.
- Các chỗ GAP của prototype chờ Design PIC.
- Lệch AC1.5 của PRD (bỏ cảnh báo số liệu cũ).
- LMS-F004 chưa có route hồ sơ học tập.

## Cập nhật sau khi chọn phương án và builder check
- Người dùng chọn phương án 1 (DI kèm cờ env).
- Người dùng chốt: nhánh chưa merge vào `staging`; xem trên local hoặc preview với mock.
- Mình tự quyết, đã ghi trong design.md:
  - nhóm cấp so sánh theo Backend;
  - thẻ và route cùng đọc permission trong profile;
  - có `__mock_scope`;
  - quy tắc `group_ids` khi đi giữa tổng quan và chi tiết nhóm;
  - rỗng theo từng khối;
  - mã 650002 và 650007 không toast;
  - `as_of` hiện nguyên giờ tenant;
  - lỗi do mock ném ra có dạng lỗi axios.
