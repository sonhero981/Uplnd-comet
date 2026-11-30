# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh tiếp nối change #1 và #2 (dùng `ReportShell`, `ReportFilterBar`, `DrillDrawer`, `ExportButton`, `CrossLink`, `ProfileLink` của hai change đó). Kiểm như hai change trước: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 4.5 và 6.3.

Nhóm 3 đến 5 gọi API Training Report của Backend WP6, chưa có trên `lms-be` `origin/feature/report-dashboard`. Nút xuất cần WP8.

## 1. [ops-fe] Kiểu dữ liệu và API

- [ ] 1.1 Thêm kiểu tạm `libs/core/src/types/dashboard-report/training.ts` (overview, groups, courses, course detail, classes, groups của khoá, class detail với `tests[]` và `cells[]`, drilldown) và các enum `DashboardTrainingDrilldownMetric`, `DashboardCourseTab`, `DashboardTestStatus`, `DashboardTestOutcome` đúng giá trị `lms-be`; kiểm so từng enum với `lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts` và typecheck giới hạn trong `libs/core`
- [ ] 1.2 Đối chiếu `training.ts` với DTO của WP6 khi Backend đẩy, sửa tên trường cho khớp và bỏ ghi chú "tạm" (chờ WP6); kiểm so từng trường với `lms-be:libs/interface/src/lib/dto/dashboard/training/`
- [ ] 1.3 Thêm tám endpoint Training vào `DashboardReportAPI` và interface, bật cờ tắt toast, cùng các khoá trong `reportKeys`; kiểm typecheck giới hạn trong `apps/ops-fe/src/apis/dashboard-report` và `features/dashboard`

## 2. [ops-fe] Lối vào Training Report

- [ ] 2.1 Đăng ký ba route `/operation-dashboard/training`, `/training/courses/:courseId`, `/training/classes/:classId` bọc `withAuthComponents` và `PermissionRoute` (hai key Training); kiểm tài khoản chỉ có quyền Organization mở ba đường dẫn thì gặp `PageAccessDenied` và không có request `/reports/*`
- [ ] 2.2 Thêm mục con "Training Report" vào menu Dashboard khi có quyền Training; kiểm bằng tài khoản chỉ có Training, chỉ có Organization và `superadmin`; thẻ Training Report ở màn Dashboard mở màn gộp

## 3. [ops-fe] Màn gộp mọi khoá (chờ WP6)

- [ ] 3.1 Thêm chỉ số gộp vào `report/constants/metrics.ts` (11 chỉ số, đơn vị khoá, lớp, người, lượt, `TODO(copy)` cho câu cách tính) và `TrainingOverviewPage` dùng `ReportShell`, `ReportFilterBar`, `MetricGrid` (không ô nào bấm được); kiểm số trên màn bằng response, tooltip đúng đơn vị
- [ ] 3.2 Thêm `TrainingGroupsTable` (chín cột, mặc định theo tên nhóm, sắp và phân trang ở server, ghi chú dưới bảng); kiểm sắp theo cột và ghi chú hiện khi có dòng
- [ ] 3.3 Thêm `CourseListTable` (tám cột chưa có Pass rate, mặc định theo tên khoá, sắp và phân trang ở server, ô "Search by course name" ghi `course_search` trên URL chỉ cho query danh sách, ghi chú dưới danh sách, bấm tên khoá mở màn khoá); kiểm gõ tìm thì khối chỉ số và bảng theo nhóm không gửi lại request (DevTools), lọc Course category thì cả ba khối tải lại (AC22.4)
- [ ] 3.4 Cấu hình `DrillDrawer` cho Overdue (mở sẵn ở Overdue, có bộ lọc) và Behind schedule (không bộ lọc) của danh sách khoá; kiểm số dòng bằng con số và đổi bộ lọc sang All gọi lại API với `metric=ALL`

## 4. [ops-fe] Màn một khoá (chờ WP6)

- [ ] 4.1 Thêm chỉ số khoá vào `metrics.ts` (10 chỉ số) và `CoursePage` (khối chỉ số query riêng, breadcrumb Training Report › khoá, `BaseTabs` theo `?tab=` mặc định `classes`, mảng cấu hình `courseTabs`); kiểm đổi tab không gửi lại request của khối chỉ số và giữ bộ lọc (AC6.1 phần hai tab)
- [ ] 4.2 Thêm `CourseClassesTable` (chín cột, mặc định theo tên lớp, bấm tên lớp mở màn lớp giữ bộ lọc) và `CourseGroupsTable` (cột như trên trừ Class, mặc định theo tên nhóm, ghi chú dưới bảng); kiểm mở lớp rồi Back về đúng tab By class, mở từ tab By group rồi Back về By group
- [ ] 4.3 Cấu hình drawer cho bốn số trạng thái và Behind schedule ở khối chỉ số khoá (chỉ `course_id`), bảng theo lớp (thêm `class_id`), bảng theo nhóm (thêm `group_id`); kiểm drawer mở sẵn đúng loại đã bấm, tiêu đề ghi đối tượng và con số, số dòng bằng con số
- [ ] 4.4 Gắn `CrossLink` "View groups and people in Organization Report" (bộ lọc Course là khoá đang mở) và kiểm liên kết nhóm → Training Report của change #2 mở đúng màn gộp với bộ lọc Group (AC8.3, AC8.4)
- [ ] 4.5 Mốc: chạy `pnpm --dir ../ops-fe typecheck:ops-fe` và `build:ops-fe`, không có lỗi mới so với baseline

## 5. [ops-fe] Màn chi tiết lớp (chờ WP6)

- [ ] 5.1 Thêm `ClassPage` (breadcrumb Training Report › khoá › lớp, danh sách học viên mặc định theo họ tên, phân trang, bốn cột cố định và cột bài dựng từ `tests[]`, cuộn ngang với cột họ tên cố định, `ProfileLink`, `InfoTooltip` ngưỡng đạt cạnh tiêu đề các cột bài); kiểm lớp có hai bài ra hai cột theo thứ tự response, lọc Date range chỉ còn học viên có lượt khớp (AC7.1)
- [ ] 5.2 Thêm `AssessmentCell` theo bảng ở design D4 (Not attempted, Pending grading, điểm kèm Passed, Failed, N/A; màu từ lớp của `BaseBadge`); kiểm bằng dữ liệu thật hoặc response chặn trong DevTools đủ bốn tình huống, điểm 0 hiện "0" kèm kết quả (AC7.2, AC7.4, AC7.5)
- [ ] 5.3 Cấu hình drawer cho số trạng thái của lớp nếu màn lớp có khối chỉ số trạng thái theo response; nếu không có thì ghi lại trong task; kiểm theo response thật của WP6

## 6. [ops-fe] Xuất và kiểm tra tích hợp

- [ ] 6.1 Gắn `ExportButton` vào màn gộp (`TRAINING_OVERVIEW`, không gửi `course_search`), màn khoá (`TRAINING_COURSE_DETAIL` kèm `tab`), màn lớp (`TRAINING_CLASS_DETAIL`) và drawer (`TRAINING_DRILLDOWN`) (chờ WP8); kiểm file của màn lớp ghi "Chưa làm", "Chờ chấm", "0" như Backend trả (AC7.5) và file của drawer đúng số dòng của lựa chọn đang chọn
- [ ] 6.2 Đi hết luồng AC22.1 đến AC22.5, AC6.2 đến AC6.6, AC7.1 đến AC7.6 trên môi trường có WP6, với một tài khoản Entire company và một tài khoản My branches; chụp màn hình cho PO, Design PIC
- [ ] 6.3 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng; ghi vào báo cáo verify các AC chờ change khác (phần Pass rate của AC22.1, AC22.3 và hai tab của AC6.1 chờ change #4; hồ sơ học tập chờ LMS-F004)

## Workflow follow-up

- Sau archive: thêm capability `training-report` vào `openspec/products.yaml` dưới `dashboard-sis`.
- Change #4 `dashboard-sis-training-test-section` thêm Pass rate và hai tab By test, By section vào `courseTabs`.
