# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh tách từ `staging` (đã có sẵn giao diện của change này, xem design Context). Việc là nối vào hợp đồng BE thật của WP6 và WP7 (đã xong trên `lms-be` `origin/feature/report-dashboard`), không dựng màn mới. Kiểm như các change trước: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa (tsconfig tạm, không chạy `typecheck:ops-fe` đầy đủ trừ mốc 5.3), hook design-system không báo lỗi, và kiểm trên trình duyệt với BE thật. Nút xuất cần WP8, chưa có.

## 1. [ops-fe] Kiểu dữ liệu, API và lớp chuyển đổi WP7

- [ ] 1.1 Đổi `libs/core/src/types/dashboard/training-analytics.ts` sang kiểu theo DTO thật của WP7 (dòng bài, chi tiết bài không `course_id`, học viên của bài, dòng phần với `row_type`, học viên của phần), bỏ ghi chú "tạm"; kiểm so từng trường với `lms-be:libs/modules/src/lib/dashboard/training-analytics/dashboard-training-analytics.types.ts` và enum với `lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts`, typecheck giới hạn trong `libs/core` <!-- comet-task:1c52854f-dc35-4341-9aa4-440a654e95a5 -->
- [ ] 1.2 Thêm `normalizeTestRows`, `normalizeTestDetail`, `normalizeTestStudents`, `normalizeSections`, `normalizeSectionStudents` vào `apis/dashboard-report/dashboardReportTrainingNormalize.ts` (design D1) và gọi trong năm hàm của `DashboardReportTrainingAPI.ts`; kiểm bằng kiểm đơn vị với dữ liệu mẫu đúng DTO (bài không chấm điểm, bài không ngưỡng, phân bố toàn số 0, phần rỗng, hai dòng cuối của phần) <!-- comet-task:94be0a32-7ae5-4795-9570-48c7f6bd5ddd -->
- [ ] 1.3 Thêm bảng ánh xạ sort key của bảng By test sang `sort_by` của BE (design D3) và sửa `courseTestColumns.tsx` dùng nó; kiểm trong DevTools rằng sắp mỗi cột gửi đúng giá trị và BE không trả 422 <!-- comet-task:98a9c4ee-d465-4ca7-848a-1ed76a453cd2 -->

## 2. [ops-fe] Tab By test và màn chi tiết bài

- [ ] 2.1 Sửa `CourseTestTable` và `courseTestColumns.tsx` theo type mới: "N/A" theo `is_graded`/`has_threshold`, "No data" theo `null`, cột Type từ `quiz_type`, đọc `{items, meta}` không qua `page`; kiểm với một khoá có bài chấm điểm, bài không chấm điểm và bài không ngưỡng, lọc Date range vẫn giữ mọi bài (AC18.1, AC18.2, AC18.6) <!-- comet-task:3d95b1fe-bb87-4611-8475-229b899e0ff5 -->
- [ ] 2.2 Sửa `TestDetailPage`: bỏ so `course_id`, lấy trạng thái "không tìm thấy" từ 404 và `test: null`, khối con số của bài theo type mới, breadcrumb và Back về `?tab=tests` giữ bộ lọc; kiểm màn mở được với BE thật (AC6.1, AC18.4) <!-- comet-task:053b4778-870e-4b33-8146-cbd4e67ed296 -->
- [ ] 2.3 Sửa `TestStudentTable` và `testStudentColumns.tsx`: `rowKey = user_id`, cột Group từ `groups[].name`, Class từ `class.name`, Score và Result qua `AssessmentCell` (design D4), bộ lọc chọn một gửi `group` hoặc bỏ (All) và không gửi `ALL`; kiểm đổi bộ lọc tải lại và số dòng bằng con số của bài (AC18.4, AC8.8) <!-- comet-task:5432ea6d-52d2-4b36-b6dc-1514d40bbba0 -->
- [ ] 2.4 Sửa `ScoreDistribution` và drawer khoảng điểm theo `score_distribution[10]|null` (N/A khi null, No data khi tổng 0) và `score_bucket` 0 đến 9 không kèm `group`; kiểm bấm cột và hàng số mở đúng drawer, tổng các khoảng bằng số học viên có điểm cuối (AC18.3) <!-- comet-task:428a839b-3549-4546-a939-d4fa79cfd925 -->
- [ ] 2.5 Sửa `TestDrillDrawer` cho ba nhóm Not attempted, Done, Pending grading với bộ lọc All, Not attempted, Done, Pending grading; kiểm số dòng bằng con số trong bảng <!-- comet-task:c863f051-2dfa-41cf-8237-5d06ed78494f -->

## 3. [ops-fe] Tab By section

- [ ] 3.1 Sửa `CourseSectionTable` theo `items` với `row_type`: sáu cột, không sắp, hai dòng cuối chỉ có Stopped here, ghi chú dưới bảng; kiểm thứ tự phần đúng thứ tự trong khoá (AC19.1, AC19.2) <!-- comet-task:919f07c6-2fda-497d-817c-43258981ece7 -->
- [ ] 3.2 Ẩn tab `sections` khi `items` rỗng, query `sections` chạy ngay khi vào màn khoá, không để tab hiện rồi biến mất (design D5); kiểm khoá có phần và khoá không có phần (AC19.4) <!-- comet-task:dbdd1386-c8d3-414e-af4a-590021384e09 -->
- [ ] 3.3 Sửa `SectionDrillDrawer`: `metric` bắt buộc, `section_id` chỉ cho metric của một phần, hai dòng cuối gửi `NOT_STARTED_COURSE`/`ALL_SECTIONS_DONE` không `section_id`; bộ lọc chọn một chỉ cho ba trạng thái; cột theo type mới; kiểm số dòng bằng con số và đổi sang All (AC19.3) <!-- comet-task:f09b0adb-1d94-424c-80d3-efd14cd6e8e9 -->

## 4. [ops-fe] Tỷ lệ đạt (đối chiếu)

- [ ] 4.1 Kiểm `test_pass_rate` ở khối chỉ số của màn gộp, màn khoá, màn lớp và `pass_rate` ở bảng khoá, lớp, nhóm với BE thật: giá trị bằng response, `null` hiện "No data", sắp gửi `pass_rate`; bảng nhóm của màn gộp không có cột này (BE không trả); thêm tooltip theo PRD US11 nếu còn `TODO(copy)` (AC11.1 đến AC11.5) <!-- comet-task:a5cea3ff-0e9e-41ba-914e-c74e8c3979ec -->

## 5. [ops-fe] Kiểm tra tích hợp

- [ ] 5.1 Đi hết luồng AC11.1 đến AC11.5, AC18.1 đến AC18.6, AC19.1 đến AC19.6 với BE thật, một tài khoản Entire company và một tài khoản My branches; ghi từng lỗi lệch tìm thấy và đã sửa; chụp màn hình cho PO, Design PIC <!-- comet-task:7758d8a2-67e4-4df5-aea2-9a7318295ab3 -->
- [ ] 5.2 Đối chiếu `EXPORT_REQUEST` (`TODO(be-contract)`) với DTO xuất; ghi vào báo cáo verify việc nút xuất chờ WP8 <!-- comet-task:b95a9f72-ae25-4548-9cdc-1e07fc591818 -->
- [ ] 5.3 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng; ghi vào báo cáo verify các câu hỏi mở của PRD còn ảnh hưởng số (10, 11, 13) <!-- comet-task:865ffb48-1fb3-4c4a-8015-a6583e44a765 -->

## Workflow follow-up

- Sau archive: thêm capability `training-test-report`, `training-pass-rate` vào `openspec/products.yaml` dưới `dashboard-sis`.
- Change #5 `dashboard-sis-training-question`: giao diện câu hỏi cũng đã có sẵn trên `staging` và chắc chắn lệch BE theo cách tương tự; thiết kế lại theo hướng nối vào BE thật khi làm change đó.
