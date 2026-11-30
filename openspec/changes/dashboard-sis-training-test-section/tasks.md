# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh tiếp nối change #3 (dùng `courseTabs`, các bảng, `AssessmentCell`, cấu hình drawer của change #3 và cơ chế chung của change #1, #2). Kiểm như các change trước: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 4.4 và 6.3.

Nhóm 2 cần trường tỷ lệ đạt trong API WP6. Nhóm 3 đến 5 cần WP7.1 đến WP7.3, chưa có trên `lms-be` `origin/feature/report-dashboard`. Nút xuất cần WP8.

## 1. [ops-fe] Kiểu dữ liệu và API

- [ ] 1.1 Thêm kiểu tạm `libs/core/src/types/dashboard-report/training-analytics.ts` (dòng bài, chi tiết bài với `score_distribution[10]`, học viên của bài, dòng phần và hai dòng cuối, học viên của phần) cùng enum `DashboardTestStudentGroup`, `DashboardSectionMetric` đúng giá trị `lms-be`; kiểm so enum với `lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts` và typecheck giới hạn trong `libs/core`
- [ ] 1.2 Đối chiếu `training-analytics.ts` với DTO của WP7 khi Backend đẩy, sửa tên trường (gồm trường "không áp dụng" ở design D2) và bỏ ghi chú "tạm" (chờ WP7); kiểm so từng trường với `lms-be:libs/interface/src/lib/dto/dashboard/training-analytics/`
- [ ] 1.3 Thêm năm endpoint vào `DashboardReportAPI` và interface, bật cờ tắt toast, cùng khoá `reportKeys`; kiểm typecheck giới hạn trong `apps/ops-fe/src/apis/dashboard-report` và `features/dashboard`

## 2. [ops-fe] Tỷ lệ đạt (chờ WP6)

- [ ] 2.1 Thêm `test_pass_rate` vào `metrics.ts` (phần trăm, không bấm, tooltip PRD US11) và vào khối chỉ số của màn gộp, màn khoá, màn lớp; kiểm giá trị bằng response, `null` hiện "No data" (AC11.3)
- [ ] 2.2 Thêm cột Test pass rate, sắp ở server, vào `CourseListTable`, `CourseClassesTable`, `CourseGroupsTable`; kiểm sắp theo cột gửi đúng `sort_by` trong DevTools (AC11.2)

## 3. [ops-fe] Tab By test (chờ WP7)

- [ ] 3.1 Thêm `CourseTestsTable` (mười cột, tooltip từng cột, "N/A" và "No data" theo design D2, sắp và phân trang ở server, mặc định thứ tự trong khoá, tên bài và "View details" mở màn chi tiết bài giữ bộ lọc) và đưa `tests` vào `courseTabs` với `exportTab: TESTS`; kiểm đổi tab không tải lại khối chỉ số, lọc Date range vẫn giữ mọi bài (AC18.6)
- [ ] 3.2 Cấu hình drawer cho Not attempted, Done, Pending grading (bộ lọc All, Not attempted, Done, Pending grading; cột Score, Result dùng `AssessmentCell`); kiểm số dòng bằng con số, đổi sang All tải lại (AC18.4, AC8.8)

## 4. [ops-fe] Màn chi tiết một bài (chờ WP7)

- [ ] 4.1 Đăng ký route `/operation-dashboard/training/courses/:courseId/tests/:quizId` và thêm `TestDetailPage` (breadcrumb, khối con số của bài, `TestStudentsTable` có bộ lọc chọn một `students_group` trên URL mặc định All, phân trang, `ProfileLink`, nút "View by question" ẩn bằng hằng tới khi change #5 xong); kiểm Back về màn khoá ở tab By test với bộ lọc như trước (AC6.1, AC18.4)
- [ ] 4.2 Kiểm trước `onClick` của cột `BarChart` trong `recharts` v3 trên một trang thử ở môi trường dev; rồi thêm `ScoreDistributionChart` (mười cột, màu token, bấm cột có số mở drawer với `score_bucket`, không bộ lọc; bài không chấm điểm hiện "N/A"), hoặc dùng hàng mười nút nếu `onClick` không ổn (design D4); kiểm tổng các khoảng bằng số học viên có điểm cuối theo response (AC18.3)
- [ ] 4.3 Cấu hình drawer cho khoảng điểm; kiểm số dòng bằng số của khoảng
- [ ] 4.4 Mốc: chạy `pnpm --dir ../ops-fe typecheck:ops-fe` và `build:ops-fe`, không có lỗi mới so với baseline

## 5. [ops-fe] Tab By section (chờ WP7)

- [ ] 5.1 Thêm `CourseSectionsTable` (sáu cột, không sắp, hai dòng cuối chỉ có Stopped here, ghi chú dưới bảng, tooltip từng cột) và đưa `sections` vào `courseTabs` với `exportTab: SECTIONS`, ẩn tab khi khoá không có phần theo design D5 (query `sections` chạy ngay khi vào màn khoá); kiểm khoá có phần ra đúng thứ tự, khoá không có phần không có tab và không nháy (AC19.1, AC19.2, AC19.4)
- [ ] 5.2 Cấu hình drawer: Completed, In progress, Not started có bộ lọc chọn một; Stopped here và hai dòng cuối không có bộ lọc; kiểm số dòng bằng con số và đổi sang All (AC19.3)

## 6. [ops-fe] Xuất và kiểm tra tích hợp

- [ ] 6.1 Gắn `ExportButton` vào tab By test, tab By section, màn chi tiết bài và các drawer mới với `screen` theo design D7 (chờ WP8); kiểm file của tab By test có dòng bài không chấm điểm ghi "Không áp dụng" như Backend trả, file của drawer Stopped here có đúng số dòng (AC9.6)
- [ ] 6.2 Đi hết luồng AC11.1 đến AC11.5, AC18.1 đến AC18.6, AC19.1 đến AC19.6 trên môi trường có WP6, WP7, với một tài khoản Entire company và một tài khoản My branches; chụp màn hình cho PO, Design PIC
- [ ] 6.3 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng; ghi vào báo cáo verify các câu hỏi mở của PRD còn ảnh hưởng số (10, 11, 13)

## Workflow follow-up

- Sau archive: thêm capability `training-test-report`, `training-pass-rate` vào `openspec/products.yaml` dưới `dashboard-sis`.
- Change #5 `dashboard-sis-training-question` bật lối "View by question" của màn chi tiết bài.
