# Proposal: Organization Report, đợt UI với dữ liệu giả

PRD: LMS-F003

## Why

LMS-F003 Report & Dashboard (PRD v1.4, đã duyệt 26/11/2026) thêm hai loại báo cáo vào Dashboard của UpLMS Ops. Backend đang làm trên nhánh `lms-be` `feature/report-dashboard` và chưa có API chạy được, nên Frontend dựng giao diện trước trên dữ liệu giả đúng hình dạng hợp đồng của Backend. Như vậy PO, Design PIC và QA xem và góp ý sớm trên màn thật, và khi Backend xong chỉ phải đổi nguồn dữ liệu, không sửa giao diện.

Change này là đợt 1: khung dùng chung cho mọi màn báo cáo và toàn bộ Organization Report. Training Report, khối Points và Activity, lịch gửi, form vai và nhật ký thao tác thuộc các change sau.

## What Changes

- **Lối vào:** lưới chọn loại dashboard ở `/operation-dashboard` có thêm thẻ Organization Report, chỉ hiện với người xem có quyền xem loại này. Bấm thẻ thì mở route riêng của báo cáo. Logic của các thẻ SIS giữ nguyên. Chưa thêm thẻ Training Report.
- **Khung dùng chung cho màn báo cáo:**
  - đầu màn có breadcrumb, tiêu đề, "Updated at" theo `as_of` và nút Export Excel ở trạng thái chưa hoạt động;
  - thanh bộ lọc chung gồm Date range, Group, Person, Course, Course category, Class, Clear filters, giữ trên URL;
  - ô chỉ số có tooltip cách tính và đơn vị đếm;
  - các trạng thái đang tải theo khối, lỗi tải kèm nút Reload, rỗng theo lý do (`NO_DATA`, `FILTERED_OUT`), ngoài phạm vi xem, chưa phụ trách nhánh nào (`NO_MANAGED_BRANCH`);
  - ghi chú khoảng ngày đang lọc, ghi chú số lượt bị loại vì không có ngày ghi danh, ghi chú khi lọc theo Course, Course category hoặc Class.
- **Organization Report, tổng quan:**
  - 13 con số;
  - bảng so sánh các nhóm, sắp theo cột;
  - bấm tên nhóm thì mở chi tiết nhóm.
- **Organization Report, chi tiết một nhóm:**
  - đường dẫn nhóm;
  - 13 con số;
  - bảng nhóm con;
  - danh sách người, có tìm theo họ tên;
  - danh sách khoá của nhóm.
- **Đi sâu:** bấm một chỉ số đếm thì mở drawer bên phải liệt kê lượt hoặc người tạo nên con số đó. Bấm một người thì báo hồ sơ học tập chưa có, vì LMS-F004 chưa có route.
- **Nguồn dữ liệu:** một API class báo cáo cùng interface với bản thật. Dữ liệu giả được tính theo luật của PRD và bật bằng một cờ env. Kiểu dữ liệu và enum theo hợp đồng của Backend.
- **Lệch có chủ ý so với PRD v1.4:** theo quyết định đi theo Backend, không làm cảnh báo số liệu cũ (AC1.5) và màn "đang tính lần đầu", vì `as_of` là thời điểm request và Backend không trả `is_stale` hay `NOT_READY`.

## Capabilities

### New Capabilities

- `uplnd/dashboard-sis/report-shell`: phần dùng chung của mọi màn báo cáo trong Dashboard. Gồm lối vào theo quyền, đầu màn và thời điểm tính, bộ lọc chung trên URL, ô chỉ số có định nghĩa, cách hiện số và tỷ lệ, các trạng thái tải, lỗi, rỗng và ngoài phạm vi.
- `uplnd/dashboard-sis/organization-report`: báo cáo theo cơ cấu nhóm. Gồm tổng quan 13 chỉ số, bảng so sánh nhóm, chi tiết một nhóm với nhóm con, danh sách người và danh sách khoá, và đi sâu từ một chỉ số đếm.

### Modified Capabilities

Không có. Chưa có spec chính nào của Dashboard trong `openspec/specs/`.

## Impact

- **Repo:** chỉ `ops-fe`. Mã mới nằm ở `features/dashboard` dưới các thư mục con mới. Sửa nhỏ ở trang chọn loại SIS (`features/dashboard/src/pages/index.tsx`), menu (`libs/hooks` `useMenuData`), hằng quyền và kiểu dữ liệu (`libs/core`), DI (`libs/state` `FeatureContext`, `apps/ops-fe`).
- **Không đổi:** `lms-be`, `lms-fe`, `lms-package`, Backend API, form vai.
- **Phụ thuộc:**
  - hợp đồng ở `lms-be` `origin/feature/report-dashboard` (`DashboardFilterQueryDto`, `DashboardReportMetaDto`, các enum dashboard). DTO response của Organization Report chưa có, nên kiểu response là bản tạm của Frontend và phải đối chiếu lại khi Backend viết xong;
  - prototype `index-color.html` (bố cục, chưa được duyệt chính thức);
  - `fe-technical-design.md` 0.4 trong repo PO.
- **Jira:** story `UPLND-552`, `UPLND-553`; sub-task FE `UPLND-589` đến `UPLND-594`.
- **Rủi ro:**
  - tên trường response có thể đổi khi Backend viết DTO;
  - các thành phần kit chưa có (ô chỉ số, chọn nhóm theo cây) cần Design PIC chốt;
  - route hồ sơ học tập của LMS-F004 chưa có.
