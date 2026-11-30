# Proposal: Toàn bộ UI của Report & Dashboard trên dữ liệu giả

PRD: LMS-F003

## Why

LMS-F003 Report & Dashboard (PRD v1.4, đã duyệt 26/11/2026) thêm Organization Report và Training Report vào Dashboard của UpLMS Ops. Backend đang làm trên `lms-be` `origin/feature/report-dashboard` và mới có khung module rỗng (mọi DTO response là `export {}`), nên Frontend dựng trước toàn bộ giao diện của PRD trên dữ liệu giả đúng hình dạng hợp đồng trong design Backend. PO, Design PIC và QA duyệt sớm trên màn thật, và khi Backend xong chỉ phải đổi implementation của API.

Change này là **một change duy nhất cho toàn bộ UI của PRD**, chỉ `ops-fe` (`features/dashboard`, `features/role`), chỉ dữ liệu giả, không merge vào `staging`:
- **Phần đã làm:** khung dùng chung và Organization Report (U2, U3 UI, một phần U5). Trước đây là change riêng `dashboard-sis-organization-report-ui`; change đó đã được bỏ archive (revert `630fb07`) và gộp vào đây. Mã đã có trên `ops-fe` `feat/ui-report-dashboard` @ `c3ca17fe7`, đã kiểm build, typecheck, lint, trình duyệt và qua review cuối (sửa I1 đến I5, M1 đến M4). Nhóm task của phần này đã đánh dấu xong.
- **Phần còn lại:** Training Report (U4, U13, U14, gộp ba bản nháp đã duyệt nội dung), xuất Excel và phần còn lại của U5, lịch gửi (U6), khối Points và Activity (U15), hai màn US2 của U2 (form vai có quyền xem báo cáo và phạm vi, màn nhật ký thao tác; người dùng chốt thêm vào change này), và dọn các Minor M5 đến M11 của review cuối.

## What Changes

- **Khung dùng chung (đã làm):** thẻ Organization Report trong lưới chọn loại dashboard theo quyền; `ReportShell` với "Updated at", thanh bộ lọc Date range, Group, Person, Course, Course category, Class giữ trên URL; ô chỉ số có tooltip cách tính và đơn vị; trạng thái tải, lỗi, rỗng theo lý do, ngoài phạm vi, `NO_MANAGED_BRANCH`; drawer đi sâu; nguồn dữ liệu giả chọn bằng `VITE_REPORT_MOCK`.
- **Organization Report (đã làm):** tổng quan 13 chỉ số, bảng so sánh nhóm, chi tiết nhóm với nhóm con, danh sách người, danh sách khoá, đi sâu bằng drawer, bấm họ tên báo chưa có hồ sơ LMS-F004.
- **Training Report, lối vào (U4):** thẻ Training Report và menu Dashboard theo quyền `gr_view_training_report_all|branch`; route riêng có chặn quyền.
- **Training Report, ba màn của U4 (US22, US6, US7):** màn gộp mọi khoá, chi tiết khoá với tab By class, By group, chi tiết lớp với mỗi bài kiểm tra một cột.
- **Tỷ lệ đạt bài kiểm tra (US11):** ở màn gộp, khoá, bảng lớp và nhóm, lớp; chỉ tính kết quả hợp lệ.
- **Theo bài kiểm tra và theo phần (U13, US18, US19):** tab By test, By section; màn chi tiết bài với phân bố điểm và danh sách học viên.
- **Theo câu hỏi (U14, US20):** bảng câu, phân bố đáp án, bảng theo chủ đề, drawer học viên của câu và của đáp án.
- **Đi sâu và liên kết chéo (U5, BR8.6, BR8.2):** drawer có bộ lọc chọn một ở mọi màn Training, kể cả màn gộp; liên kết Organization Report ↔ Training Report hai chiều, chỉ hiện khi có quyền loại đích.
- **Xuất Excel (U5, US9):** nút Export Excel (trước đây luôn mờ) hoạt động ở mọi màn, tab và drawer; xuất ngay theo bộ lọc đang áp, màn chờ có nút Cancel; Frontend dựng file `.xlsx` từ dữ liệu `export-data` (giả), tên cột và giá trị tiếng Việt lấy nguyên từ nguồn.
- **Lịch gửi báo cáo (U6, US10, Should):** nút Schedule report ở màn đầu của hai loại báo cáo, form đặt và sửa, danh sách lịch gửi có công tắc On/Off, sửa, xoá; chỉ phạm vi Entire company; lưu vào dữ liệu giả trong phiên. Tạo file, chọn người nhận, gửi email là việc của Backend.
- **Form vai: quyền xem báo cáo (U2, US2):** trong form thêm, sửa vai có sẵn của `features/role`, khối Dashboard với hai hàng View Organization Report, View Training Report; bật thì bắt buộc chọn Data scope Entire company hoặc My branches; form ghi ra đúng một trong `gr_view_*_report_all|branch`; vai `superadmin` khoá; bốn key không còn hiện thành ô chọn thô. Tách `AddRole.tsx` (317 dòng) trước. Trên dữ liệu giả, quyền báo cáo của vai lưu ở nguồn giả, không gửi lên API vai.
- **Nhật ký thao tác (U2, US2):** màn chỉ đọc `/operation-dashboard/audit-log`, chỉ `superadmin`, mục con Activity log dưới Dashboard; cột Time, User, Action, Target, mười việc làm theo bảng nhãn PRD, mới nhất trước, phân trang, câu rỗng; dữ liệu giả có dòng mẫu và nhận dòng mới từ form vai, xuất Excel, lịch gửi trong phiên.
- **Khối Points và Activity (U15, US21):** ở tổng quan và chi tiết nhóm: năm con số kèm khoảng liền trước, bảng theo nhóm, danh sách người, ghi chú Gamification; theo Date range nhưng áp vào thời điểm phát sinh, không theo bộ lọc khoá, danh mục, lớp.
- **Dọn M5 đến M11:** comment cũ, mã không dùng, breadcrumb giữ bộ lọc, bỏ một trong hai nhóm không chuyển trang, chữ về file nhãn, đưa dữ liệu giả ra khỏi bundle production (nạp động khi bật cờ); nhãn sidebar "SIS Operational" (M10) chỉ chuyển câu hỏi cho PO.
- **Lệch có chủ ý so với PRD v1.4, tech design và hợp đồng Backend:**
  - không có cảnh báo số liệu cũ (AC1.5) và màn "đang tính lần đầu", vì Backend trả `as_of` là thời điểm request và không có `is_stale`, `NOT_READY`;
  - đi sâu ở màn gộp không có `course_id` (theo PRD, Backend đang bắt buộc);
  - một câu hỏi thuộc nhiều chủ đề (theo PRD BR20.5, Backend ghi tối đa một);
  - tab By section luôn hiện (D14 của tech design ẩn tab);
  - phân bố đáp án là dòng mở rộng của bảng, không phải popover (FE D11), vì `@ops/ui` không có wrapper Popover;
  - Backend ghi nhật ký `EXPORT` cả khi người dùng huỷ xuất (Frontend chỉ huỷ phía mình);
  - menu Dashboard hiện cho người chỉ có quyền báo cáo (design ban đầu không thêm case quyền; spec cần menu hiện);
  - quyền bật chưa có phạm vi chỉ Frontend chặn (AC2.1 đòi cả hệ thống kiểm; Backend không có dạng dữ liệu đó, FE D18).

## Capabilities

### New Capabilities

- `uplnd/dashboard-sis/report-shell`: phần dùng chung của mọi màn báo cáo: lối vào Organization Report và Training Report theo quyền, đầu màn và thời điểm tính, bộ lọc chung trên URL và ô lọc theo đối tượng cố định, ô chỉ số có định nghĩa, cách hiện số, các trạng thái tải, lỗi, rỗng, ngoài phạm vi, nguồn dữ liệu đổi được.
- `uplnd/dashboard-sis/organization-report`: báo cáo theo cơ cấu nhóm: tổng quan 13 chỉ số, so sánh nhóm, chi tiết nhóm với nhóm con, người và khoá, đi sâu, hồ sơ học tập, liên kết sang Training Report.
- `uplnd/dashboard-sis/organization-activity`: khối Points và Activity theo thời gian của Organization Report.
- `uplnd/dashboard-sis/training-report`: Training Report theo khoá: màn gộp, chi tiết khoá với các tab, chi tiết lớp, tỷ lệ đạt, đi sâu, liên kết sang Organization Report.
- `uplnd/dashboard-sis/training-test-report`: kết quả theo bài kiểm tra và theo phần của một khoá.
- `uplnd/dashboard-sis/training-question-report`: báo cáo theo câu hỏi của một bài.
- `uplnd/dashboard-sis/report-export`: xuất Excel ở mọi màn, tab và drawer.
- `uplnd/dashboard-sis/report-schedule`: lịch gửi báo cáo theo nhóm và danh sách lịch gửi.
- `uplnd/dashboard-sis/report-access`: quyền xem từng loại báo cáo kèm phạm vi dữ liệu trên form vai.
- `uplnd/dashboard-sis/report-audit-log`: màn nhật ký thao tác của báo cáo, chỉ `superadmin`.

### Modified Capabilities

Không có. `openspec/specs/` chưa có spec chính nào của Dashboard (spec của change Org cũ đã gỡ cùng lần bỏ archive).

## Impact

- **Repo:** chỉ `ops-fe`, nhánh `feat/ui-report-dashboard`. Mã ở `features/dashboard/src/report/{shell,filters,metrics,drill,block,organization,training,export,schedule,activity,hooks,mock,constants,utils}`; sửa nhỏ ở `features/dashboard/src/{pages/index.tsx,routes.tsx,index.ts}`, `components/chart-type-picker/reportOptions.ts`, `libs/core` (kiểu, interface, hằng quyền), `libs/service/src/request.ts` (`toastExceptions`), `libs/state` (`FeatureContext`), `libs/hooks` (`useMenuData`), `apps/ops-fe/src/{index.tsx,apis/dashboard-report/,constants/sidebar.ts}`; form vai ở `features/role/src/components/roles/add-role/` (tách `AddRole.tsx`, thêm khối Dashboard) và `features/role/src/{utils,constants}`; màn nhật ký ở `features/dashboard/src/report/audit-log/`.
- **Không đổi:** `lms-be`, `lms-fe`, `lms-package`, Backend API, `RolesAPI`, thẻ chi tiết vai, các nhóm quyền có sẵn của form vai; gán vai cho tài khoản học viên (câu hỏi mở 2 của PRD).
- **Phụ thuộc:**
  - phần đã làm nằm trên `ops-fe` `feat/ui-report-dashboard` @ `c3ca17fe7`, **chưa merge vào `staging`**; phần còn lại xây tiếp trên nhánh đó;
  - design Backend `lms-be` `origin/feature/report-dashboard` @ `1b9e5f6` và các enum ở `libs/constants/src/lib/dashboard/dashboard.constants.ts`;
  - `fe-technical-design.md` 0.4 trong repo PO @ `6edf8ed`; prototype `index-color.html` (chưa duyệt chính thức);
  - khối Points cần dữ liệu điểm của Gamification (LMS-F001), chưa chạy trên tenant nào; dữ liệu giả thay thế, có cả trường hợp tenant chưa bật;
  - hồ sơ học tập LMS-F004 chưa có route.
- **Jira:** không đổi trong change này. Story đã biết: UPLND-552, UPLND-553 (Org, sub-task UPLND-589 đến UPLND-594), UPLND-554 (U4), UPLND-555 (U13), UPLND-556 (U14); U2 (US2), U5, U6, U15 chưa tra.
- **Rủi ro:**
  - nhánh chưa merge; rebase lên `staging` lớn hơn khi nối API;
  - Backend chưa có controller hay DTO nào, tên trường có thể đổi; danh sách "Cần BE bổ sung" ở `design.md` chưa được Backend nhận;
  - câu hỏi mở của PRD (3, 9 đến 14) chưa có trả lời, số của dữ liệu giả có thể khác số thật;
  - tách `AddRole.tsx` chạm form vai dùng cho mọi quyền; DTO nhật ký thao tác chưa có trên Backend;
  - change lớn; mỗi nhóm task còn lại phải đi lại màn Organization Report để chắc không hồi quy.
