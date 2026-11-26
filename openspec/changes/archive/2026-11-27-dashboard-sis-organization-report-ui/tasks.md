# Tasks

Repo duy nhất: `ops-fe`, nhánh `feat/ui-report-dashboard`. `ops-fe` không có bộ test tự động. Mỗi task được kiểm bằng `pnpm --dir ../ops-fe typecheck:ops-fe`, `pnpm --dir ../ops-fe lint:changed` (gồm luật design-system), và bằng cách mở màn với `VITE_REPORT_MOCK=true`. Hook design-system chạy khi sửa file. Mọi chữ trên màn lấy từ `labels.ts`.

## 1. [ops-fe] Kiểu dữ liệu, hằng quyền và nguồn dữ liệu giả

- [x] 1.1 Tạo `libs/core/src/types/dashboard/report.ts`, gồm: <!-- comet-task:e882c99f-812e-4e84-9012-577d0fdf8fc0 -->
  - enum chép theo Backend: `DashboardType`, `DashboardScopeType`, `DashboardReportState`, `DashboardEmptyReason`, `DashboardLineState`, `DashboardOrgDrilldownMetric`;
  - `IReportFilterQuery` với `date_from`, `date_to` và các `*_ids`;
  - `IReportMeta` với `as_of`, `state`, `empty_reason`, `date_range?`, `excluded_no_enrolled_date?`;
  - kiểu response tạm của Organization Report, đánh `TODO(be-contract)`.

  Thêm 4 hằng `gr_view_*_report_*` vào `libs/core/src/constants/permission.ts`. Kiểm: `typecheck:ops-fe` qua.
- [x] 1.2 Khai `IDashboardReportAPI` ở `libs/core/src/types/api-service.interface.ts`, gồm 9 method theo design mục 3, và thêm vào `FeatureContextProps`. Viết `apps/ops-fe/src/apis/dashboard-report/DashboardReportAPI.ts` gọi `fetcher` tới `/reports/*` với query đúng tên của Backend. Kiểm: `typecheck:ops-fe` qua. <!-- comet-task:1f34ad7b-440a-4547-b5c2-0f23de5137cd -->
- [x] 1.3 Viết seed và hàm tổng hợp ở `features/dashboard/src/report/mock/`: <!-- comet-task:e8299a3a-28b8-460d-b04e-f7e6ffb88c88 -->
  - seed theo design mục 4;
  - tính 13 chỉ số, bảng nhóm và nhóm con, người, khoá, đi sâu theo bộ lọc;
  - phân trang và sắp xếp server-side giả.

  Kiểm bằng một script `node`/`tsx` nhỏ chạy trên seed: bốn trạng thái cộng bằng `assigned_enrollments`; số dòng đi sâu bằng con số; tỷ lệ có mẫu số 0 là `null`.
- [x] 1.4 Viết `apps/ops-fe/src/apis/dashboard-report/DashboardReportMockAPI.ts`: <!-- comet-task:53d5cc84-b192-456f-9cbf-3616468baccd -->
  - dùng chung interface, có `delay()`;
  - nhận `__mock_state` (`no_branch`, `filtered_out`, `no_data`, `error`, `out_of_scope`, `not_found`) và `__mock_scope` (`all`, `branch`);
  - lỗi ném ra có dạng lỗi axios (`response.status`, `response.data.error.code`); `out_of_scope` dùng code `403|650001`, `not_found` dùng `404|650007`;
  - `getAccess` trả `ORGANIZATION` với phạm vi theo `__mock_scope`.

  Chọn class trong `apps/ops-fe/src/index.tsx` bằng `VITE_REPORT_MOCK`, và ghi cờ vào `.env.example` nếu repo có file này. Kiểm: `typecheck:ops-fe` qua; app chạy với cờ bật thì gọi mock, cờ tắt thì gọi `/reports/*` (xem ở tab Network).
- [x] 1.5 Thêm `403|650001`, `403|650002` và `404|650007` vào `toastExceptions` ở `libs/service/src/request.ts`, và thêm message của các mã `6500xx` dashboard vào `en.exceptions.json`. Kiểm bằng đọc diff: ba mã nằm trong `toastExceptions`. Mock không đi qua interceptor nên việc không bật toast sẽ kiểm khi nối API. <!-- comet-task:0b111d06-3f3d-4d40-a995-caa0186b4795 -->

## 2. [ops-fe] Khung dùng chung: shell, bộ lọc, ô chỉ số, trạng thái (UPLND-589, UPLND-591, UPLND-594)

- [x] 2.1 Tạo các tiện ích dùng chung: <!-- comet-task:27f8cda3-5e76-4f36-8787-3006d2e15a29 -->
  - `report/constants/labels.ts`: nhãn tiếng Anh theo bảng PRD, tooltip cách tính đánh `TODO(copy)`;
  - `report/constants/metrics.ts`: tên, cách tính, đơn vị của 13 chỉ số;
  - `report/utils/format.ts`: `formatNumber` `1,250`, `formatPercent` `33.3%` hoặc "No data", ngày giờ `HH:mm on dd/MM/yyyy`;
  - query key factory `reportKeys`.

  Kiểm: `typecheck:ops-fe` qua; xem trên màn ở 2.4 thấy đúng định dạng.
- [x] 2.2 Viết `useReportFilters` đọc và ghi `useSearchParams`: <!-- comet-task:90a0ed8f-3d08-4556-83db-9d6d2459f7dc -->
  - các tham số `date_from`, `date_to`, `group_ids`, `user_ids`, `course_ids`, `course_category_ids`, `class_ids`, `drill`;
  - mảng nối bằng `,`, ngày dạng `YYYY-MM-DD`;
  - có `clear()` giữ path.

  Kiểm: chọn bộ lọc, tải lại trang, bộ lọc còn nguyên; Clear filters xoá hết tham số lọc.
- [x] 2.3 Viết `ReportFilterBar`: <!-- comet-task:f8722fba-1f12-4d9f-9e89-4f03779a66e8 -->
  - `RangeDateTimePicker` với `disabledDate` chặn ngày sau hôm nay; chỉ một ngày thì nhắc, ngày đầu sau ngày cuối thì báo lỗi và giữ bộ lọc cũ;
  - 5 ô chọn nhiều có tìm, lấy giá trị từ `getFilterOptions`; ô Group hiện đường dẫn;
  - nút Clear filters.

  Kiểm: thử đủ ba scenario của "Kiểm khoảng ngày" và scenario "Bộ lọc nhiều giá trị" trong spec `report-shell`.
- [x] 2.4 Viết `ReportShell`: <!-- comet-task:e63874f2-40b9-48bf-9477-8ccc949d60d0 -->
  - `PageLayouts`, breadcrumb, "Updated at" từ `as_of`, nút Export Excel ở trạng thái chưa hoạt động;
  - ghi chú khoảng ngày và số lượt bị loại;
  - màn `NO_MANAGED_BRANCH` làm mờ Export.

  Kiểm: xem với `__mock_state=no_branch` và với Date range có lượt bị loại.
- [x] 2.5 Viết `ReportBlock` (Skeleton khi tải, lỗi kèm nút Reload chỉ tải lại khối đó, rỗng theo `empty_reason` và ngoài phạm vi), `MetricTile` (tên, giá trị, `InfoTooltip` hai dòng, bấm được khi là chỉ số đếm) và `StatusStackBar`. Chỉ dùng token và lớp `StatusBadge`, không viết hex. Kiểm: <!-- comet-task:6c93f5b8-b892-4d77-806a-5ad09b70e0c6 -->
  - xem lần lượt `__mock_state=error`, `filtered_out`, `no_data`, `out_of_scope`;
  - hook design-system không báo lỗi.
- [x] 2.6 Viết `DrillDrawer` dùng `BaseDrawer` (rộng 50%, không có footer), mở và đóng theo tham số `drill` trên URL. Bảng `Table` có `isSetSearchParams={false}` và phân trang server; tiêu đề "<Metric>: <số>"; "No due date" cho hạn học trống. Kiểm: mở drawer, tải lại trang, drawer mở lại đúng. <!-- comet-task:87ae590b-a97c-459f-a17d-9060ae7e0989 -->

## 3. [ops-fe] Lối vào, route và menu

- [x] 3.1 Tách danh sách thẻ của `ChartTypePicker` ra file riêng. Mở rộng `IChartTypeOption` cho thẻ báo cáo, thêm thẻ Organization Report hiện theo permission trong profile (`useHasPermission` với 2 khoá; `superadmin` luôn thấy); bấm thẻ thì `navigate` sang route báo cáo. Câu "chưa được cấp quyền" chỉ hiện khi không có thẻ nào. Kiểm: <!-- comet-task:badeb73e-e634-4989-85da-1e46c4bd6365 -->
  - `features/dashboard/src/pages/index.tsx` vẫn dưới 300 dòng;
  - các thẻ SIS chạy như cũ;
  - thẻ mới mở `/operation-dashboard/organization-report`.
- [x] 3.2 Thêm hai route vào `features/dashboard/src/routes.tsx` và hằng route mới, bọc `withAuthComponents` và `PermissionRoute` với 2 permission Organization Report. Sửa `active` của mục Dashboard trong `useMenuData` để route con vẫn sáng menu. Kiểm: tài khoản không có quyền mở URL thì thấy trang không có quyền; menu Dashboard sáng ở cả hai route. <!-- comet-task:04f422b8-d069-4c59-b555-22941f294b86 -->

## 4. [ops-fe] Organization Report: tổng quan (UPLND-590, UPLND-591)

- [x] 4.1 Viết màn tổng quan: <!-- comet-task:0add1701-ebb2-4a55-8518-5bdbc6723fae -->
  - khối 13 chỉ số dùng `MetricTile` và `StatusStackBar`, bố cục theo prototype;
  - ghi chú khi lọc Course, Course category hoặc Class;
  - bấm chỉ số đếm thì đặt `drill`.

  Kiểm: bốn trạng thái cộng bằng Assigned enrollments; lọc Course thì ghi chú hiện; scenario "Chỉ số đếm bấm được".
- [x] 4.2 Viết bảng so sánh nhóm: <!-- comet-task:24c9d052-0697-4bd4-af30-8d5c3270f5b6 -->
  - các cột theo spec, sort server qua `sort_by`/`sort_order` (mặc định theo tên tăng dần), giữ phân trang;
  - câu ghi chú dưới bảng;
  - rỗng "There are no groups in the structure yet.";
  - bấm tên nhóm thì sang chi tiết nhóm, giữ bộ lọc.

  Kiểm: các scenario của requirement "Bảng so sánh nhóm".
- [x] 4.3 Xử lý bộ lọc Group ở tổng quan: chọn đúng một nhóm thì `navigate` sang chi tiết nhóm đó; chọn nhiều thì ở lại tổng quan với `group_ids`. Kiểm: hai scenario của "Chọn nhóm ở bộ lọc Group". <!-- comet-task:01b43b79-a905-4f90-aaad-d73f863b877e -->

## 5. [ops-fe] Organization Report: chi tiết nhóm và đi sâu (UPLND-592, UPLND-593)

- [x] 5.1 Viết màn chi tiết nhóm: <!-- comet-task:df99026c-9a5c-4fe4-a0cb-654db9768f60 -->
  - đường dẫn nhóm, mỗi cấp bấm được;
  - 13 chỉ số của nhóm;
  - bộ lọc Group chỉ liệt kê nhóm con;
  - Clear filters không đóng nhóm;
  - mở nhóm thì bỏ `group_ids` cũ (design mục 5);
  - 403 ngoài phạm vi và 404 nhóm không tồn tại thì hiện câu trong màn.

  Kiểm: các scenario của "Chi tiết một nhóm"; `__mock_state=out_of_scope` và `not_found` hiện đúng câu; `__mock_scope=branch` thì bảng so sánh chỉ có nhóm người xem quản lý trực tiếp.
- [x] 5.2 Viết bảng nhóm con (dùng lại bảng của 4.2, ẩn khi nhóm lá) và danh sách khoá của nhóm (các cột theo spec, phân trang). Kiểm: nhóm lá không có bảng nhóm con; bấm nhóm con thì đường dẫn thêm một cấp. <!-- comet-task:800dc684-f9d1-4cb8-92fc-0e1c4c3c00ee -->
- [x] 5.3 Viết danh sách người: các cột theo spec, mặc định sắp Overdue giảm dần, sort theo cột, phân trang, ô "Search by full name" có debounce và về trang 1. Kiểm: hai scenario của "Danh sách người của nhóm". <!-- comet-task:782abb43-f886-452b-99d2-f5d2cbcc0a05 -->
- [x] 5.4 Nối đi sâu của Organization Report vào `DrillDrawer`: <!-- comet-task:eab6e420-9e75-47bf-8972-499debed99f4 -->
  - chỉ số lượt thì mỗi dòng một lượt;
  - chỉ số người thì mỗi dòng một người, cột Course gộp;
  - người không có lượt thì các cột để trống.

  Bấm họ tên ở drawer hoặc danh sách người: báo "This person doesn't have a learning profile yet." qua một hằng `PageLink` chờ LMS-F004, drawer giữ nguyên. Khi lọc ngày thì có tooltip hồ sơ. Kiểm: các scenario của "Đi sâu từ một chỉ số đếm" và "Mở hồ sơ học tập".

## 6. [ops-fe] Kiểm tra tích hợp

- [x] 6.1 Build và lint cả repo: <!-- comet-task:f4f3d379-7053-494d-afe2-970cf5a2bbed -->
  ```
  comet check run dashboard-sis-organization-report-ui build --local -- pnpm --dir ../ops-fe build:ops-fe
  ```
  rồi `pnpm --dir ../ops-fe typecheck:ops-fe` và `pnpm --dir ../ops-fe lint:changed`. Kiểm: cả ba exit 0; không file mới nào quá 300 dòng.
- [x] 6.2 Đi hết luồng trên trình duyệt với `VITE_REPORT_MOCK=true`: picker, tổng quan, lọc ngày, lọc nhóm, so sánh, chi tiết nhóm, nhóm con, người, khoá, drawer, các `__mock_state`. Đối chiếu với prototype `index-color.html`; ghi các chỗ khác prototype và 6 điểm GAP vào báo cáo verify. Kiểm: mọi scenario của hai delta spec quan sát được. <!-- comet-task:56e38602-447a-4a65-b738-306c9cf09aee -->

## Workflow follow-up

- Nhánh này chưa merge vào `staging` (người dùng chốt ở Design). Merge cùng change nối API.
- Khi Backend viết xong DTO response của Organization Report: mở change nối API, đối chiếu các kiểu `TODO(be-contract)` và định dạng `as_of`, tắt `VITE_REPORT_MOCK`, và kiểm thật rằng lỗi `6500xx` không bật toast.
- Sau archive: chạy `/comet-codekb refresh dashboard-sis-organization-report-ui` cho `ops-fe`.
- Báo PO điểm lệch có chủ ý với AC1.5 (bỏ cảnh báo số liệu cũ) để quyết định có cần CR cho PRD không.
