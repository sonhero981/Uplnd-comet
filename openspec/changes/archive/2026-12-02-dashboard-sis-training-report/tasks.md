# Tasks

Phần lớn giao diện Training Report đã có trong `ops-fe` nhánh `feature/report-dashboard`, dựng trên mock (kiểu theo màn hình). Change này **nối giao diện với API thật của `lms-be` WP6** và sửa các chỗ lệch so với spec và prototype; không dựng lại màn. Danh sách việc theo kết quả audit `ops-fe` @ `1c259251c` với `lms-be` `origin/feature/report-dashboard`.

Mọi nhóm làm ở `ops-fe`, trên nhánh `feature/report-dashboard`. Dùng lại `ReportShell`, `ReportFilterBar`, `DrillDrawer`, `ExportButton`, `CrossLink`, `ProfileLink`, `StatusBlock`. Kiểm: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, kiểm trên trình duyệt với `VITE_REPORT_MOCK=false`. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 2.4 và 6.3. `ops-fe` cần `pnpm install` trước khi kiểm.

Giao diện theo prototype `/Users/andrewngo/Documents/upbase-resource/Uplnd-comet/docs/prototype/report-dashboard/index-color.html` (`pageTraining`, `pageCourse`, `pageClass`); PRD thắng prototype. Pass rate, hai tab By test, By section, màn Test và Questions đã có trong code nhưng thuộc change #4, #5: không sửa, không xoá ở đây.

## 1. [ops-fe] Chuyển đổi dữ liệu BE sang kiểu FE

- [x] 1.1 Thêm enum `DashboardTestStatus` (`NOT_ATTEMPTED`, `AWAITING_GRADING`, `GRADED`) và `DashboardTestOutcome` (`PASSED`, `FAILED`, `NOT_APPLICABLE`) vào `libs/core/src/types/dashboard/training.ts`, đúng giá trị `lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts`; kiểm so từng enum và typecheck giới hạn trong `libs/core` <!-- comet-task:e64520c5-550c-40e6-b52e-e975c84765b1 -->
- [x] 1.2 Thêm `dashboardReportTrainingNormalize.ts` (cạnh `dashboardReportNormalize.ts`) đổi response của tám endpoint Training sang kiểu FE: `*_count` sang tên FE, `student_count` sang `learners`, `assigned_count` sang `enrollments`, `course_category_name` sang `category`, `metrics` null khi không có nhánh, `groups[{id,name}]`, `class.course_id`, `students` sang `page`, `is_behind`, `state`, `cells[]` theo hai enum mới; gọi trong `DashboardReportTrainingAPI`; kiểm bằng fixture lấy từ DTO `lms-be:libs/interface/src/lib/dto/dashboard/training/` (test đơn vị nếu repo có runner, không thì kiểm bằng mock trên trình duyệt) <!-- comet-task:d982da03-d58b-4f54-9e97-988cb92e9441 -->
- [x] 1.3 Đổi khoá sắp xếp FE sang khoá BE (`sort_by` whitelist trong `dashboard-training-query.dto.ts`: `assigned_count`, `not_started_count`, `student_count`, `course_category_name`, `overdue_count`, `pass_rate`, `code`...) theo kiểu `memberSort` của Org; dùng `reportParams` thay `compact` để bỏ `date_from` hoặc `date_to` đứng lẻ; kiểm sắp theo mỗi cột của bảng nhóm, danh sách khoá, bảng lớp, bảng nhóm của khoá không bị 422 <!-- comet-task:fa57d1a2-45c5-445e-8528-85b3bb415a14 -->
- [x] 1.4 Bỏ `TODO(be-contract)` và ghi chú "tạm" trong `training.ts` và `DashboardReportTrainingAPI.ts`; kiểm grep không còn <!-- comet-task:2f9e83e4-d97f-45d1-ba7f-78baa47e035b -->

## 2. [ops-fe] Lối vào Training Report

- [x] 2.1 Kiểm trên trình duyệt ba route `/operation-dashboard/training-report`, `.../courses/:courseId`, `.../courses/:courseId/classes/:classId`: tài khoản chỉ có quyền Organization gặp `PageAccessDenied` và không có request `/reports/*` <!-- comet-task:3a6468b5-de7e-4946-b796-4f600e9764d5 -->
- [x] 2.2 Kiểm mục con "Training Report" ở menu Dashboard với tài khoản chỉ có Training, chỉ có Organization và `superadmin`; thẻ Training Report ở màn Dashboard mở màn gộp (`reportOptions.ts`) <!-- comet-task:45081f8e-800e-4d26-a5a9-746a9f6ffec2 -->
- [x] 2.3 Pull `ops-fe`, `pnpm install`, chạy `lint:changed` và typecheck giới hạn cho `features/dashboard`, ghi lỗi có sẵn làm baseline <!-- comet-task:86ad9230-c184-402b-a563-db791381e16e -->
- [x] 2.4 Mốc: `pnpm --dir ../ops-fe typecheck:ops-fe` và `build:ops-fe` không có lỗi mới so với baseline <!-- comet-task:c7a95167-ceb1-4454-9063-6f07f41238ab -->

## 3. [ops-fe] Màn gộp mọi khoá

- [x] 3.1 Bỏ drill ở khối chỉ số gộp và bảng theo nhóm (BE bắt buộc `course_id` nên sẽ 422; số không bấm được theo spec), chỉ giữ Overdue và Behind schedule của danh sách khoá, mỗi lần gọi `training/drilldown` gửi `course_id` của dòng; kiểm bằng DevTools không có request `training/drilldown` thiếu `course_id` <!-- comet-task:6f9f0b5c-fad5-4b82-9c49-c7f597827a1c -->
- [x] 3.2 Đặt ô "Search by course name" thành tham số `course_search` trên URL (hiện là state cục bộ), chỉ đi vào query danh sách khoá (BE nhận `search`); kiểm gõ tìm thì khối chỉ số và bảng theo nhóm không gửi lại request, lọc Course category thì cả ba khối tải lại (AC22.4) <!-- comet-task:7b3bce3c-b79b-4588-af94-9b7f331ef669 -->
- [x] 3.3 Kiểm số trên màn gộp bằng response BE thật (11 chỉ số, đơn vị trong tooltip theo `units`), tooltip và ghi chú dưới hai bảng; ghi lại ô nào BE chưa trả <!-- comet-task:a1a769e0-71db-43fb-850c-40146dc56156 -->

## 4. [ops-fe] Màn một khoá

- [x] 4.1 Quay lại từ chi tiết lớp về đúng tab đã rời: breadcrumb và Back của `ClassDetailPage` hiện luôn về `classes`; giữ `tab` trên đường dẫn quay lại; kiểm mở lớp từ By group rồi Back và dùng breadcrumb đều về By group <!-- comet-task:15e331cd-bfcb-4935-9214-7657dde41245 -->
- [x] 4.2 Đổi liên kết "Groups and people assigned to this course →" từ `Link` thường sang `CrossLink` của change #2, vẫn chỉ hiện khi `can_view_organization_report`; thêm số lớp vào thẻ tiêu đề từ `class_count`; kiểm liên kết mở Organization Report với bộ lọc Course là khoá đó (AC8.3) <!-- comet-task:70a92ea1-6d0f-4822-8c1f-02e368a556f1 -->
- [x] 4.3 Kiểm khối chỉ số khoá và hai bảng (By class, By group) bằng response thật; drawer mở sẵn đúng loại, tiêu đề ghi đối tượng và con số, số dòng bằng con số, lọc sang All gọi lại với `metric=ALL`; ghi lại cột `code` của lớp nếu thêm <!-- comet-task:891d9823-eab9-44dc-998d-5dd62813dd56 -->

## 5. [ops-fe] Màn chi tiết lớp

- [x] 5.1 Lấy `courseId` cho màn lớp từ route (`:courseId`) thay vì `detail.course.id` (BE trả `class.course_id`, không có `course`), để màn không báo "not found" trên API thật <!-- comet-task:53416f84-bf81-4f24-aa90-a7660fbb774e -->
- [x] 5.2 Bảng học viên: thêm ô "Not graded" cho bài `is_graded = false` ở `AssessmentCell`; tooltip ngưỡng đạt riêng cho từng bài từ `required_percent_score` (và `has_threshold`) thay ghi chú chung; cuộn ngang với cột Full name cố định bên trái; kiểm đủ bốn tình huống và điểm 0 hiện "0" kèm kết quả bằng response thật hoặc chặn trong DevTools (AC7.1, AC7.2, AC7.4, AC7.5) <!-- comet-task:037c2f20-152b-41a8-bac3-0d2792aeb156 -->

## 6. [ops-fe] Xuất và kiểm tra tích hợp

- [x] 6.2 Đi hết luồng AC22.1 đến AC22.5, AC6.2 đến AC6.6, AC7.1 đến AC7.6 trên môi trường có WP6 với một tài khoản Entire company và một tài khoản My branches; chụp màn hình cho PO, Design PIC <!-- comet-task:00a7cd7e-592f-403d-be80-3a47887f1b3c -->
- [x] 6.3 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng; ghi vào báo cáo verify các AC chờ change khác (Pass rate và hai tab chờ change #4, hồ sơ học tập chờ LMS-F004, nội dung file xuất chờ WP8, khối chỉ số lớp chờ Backend) <!-- comet-task:47706e35-804a-4006-b75e-87bfc727aa48 -->

## 7. [ops-fe] Sửa theo review tích hợp cuối

- [x] 7.1 Tooltip cạnh tiêu đề các cột bài của màn lớp phải chứa đúng câu của spec "Passed and Failed are based on the pass mark currently set on the test, using the highest-scoring attempt. The pass mark doesn't affect course completion; a finished test counts toward progress." (`TRAINING_LABELS.notes.testPass`, AC7.3); giữ thêm một dòng ngưỡng đạt riêng của bài ("Pass mark N%" hoặc "No pass mark") phía trên câu đó; kiểm bằng cách trỏ vào biểu tượng thông tin của cột bài đầu tiên <!-- comet-task:285b6933-bcc8-451b-825c-162988410d9a -->
- [x] 7.2 Khôi phục kiểm lớp không thuộc khoá của route ở `ClassDetailPage` (chỉ khi `detail.course?.id` có và khác `courseId` thì hiện "not found"); khi `metrics` của khoá là null (người xem không có nhánh) thì tiêu đề trang khoá dùng nhãn mặc định thay vì chuỗi rỗng và thẻ tiêu đề không hiện "0 classes" <!-- comet-task:4e596548-21cb-4a3d-9906-378c7ec13c89 -->

## Chờ bên khác (đưa ra khỏi phạm vi build của change này, quyết định ngày 2026-12-02)

Hai việc dưới đây phụ thuộc Backend, không còn là task build của change này. Báo cáo verify ghi chúng là "chờ"; làm trong một change tiếp theo hoặc khi Backend sẵn sàng.

- 5.3 Khối chỉ số lớp: BE `classes/:id` chỉ trả `pass_rate`, `passed_count`, `graded_count`, không trả số trạng thái, tiến độ, hoàn thành. Hỏi Backend có bổ sung `metrics` cho lớp không; trong lúc chờ giữ khối hiện có (không vẽ ô trống hay số tự tính), ghi quyết định vào task; nếu BE bổ sung thì thêm ô trạng thái gộp và drawer của lớp (`course_id` và `class_id`)
- 6.1 Xuất: nút ở màn gộp không gửi `course_search` (`exportRequests.ts`), màn khoá kèm `tab`, màn lớp, drawer đúng số dòng của lựa chọn; chờ WP8 mới nghiệm thu được nội dung file (AC7.5)
- Trạng thái 5.3: màn lớp hiện chỉ có thẻ tiêu đề, ô Test pass rate và bảng học viên; chưa có Learners, completion, progress, ô trạng thái gộp và drawer của lớp. Việc cần: Backend bổ sung `metrics` cho `GET /reports/classes/:id`.
- Trạng thái 6.1: code đã đúng phần FE (màn gộp không gửi `course_search`, màn khoá kèm `tab`); nội dung file xuất chưa nghiệm thu được vì WP8 chưa có.

## Workflow follow-up

- Sau archive: thêm capability `training-report` vào `openspec/products.yaml` dưới `dashboard-sis`.
- Change #4 `dashboard-sis-training-test-section` và #5 `dashboard-sis-training-question` nhận phần code By test, By section, Test, Questions, Pass rate đã có; mapper của chúng cũng chưa có, làm ở các change đó.
