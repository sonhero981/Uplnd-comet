# Tasks

Mọi nhóm làm ở `ops-fe`, trên nhánh tiếp nối change #4 (dùng tab By test, màn chi tiết bài và hằng "View by question" của change #4, cùng cơ chế chung của change #1, #2). Kiểm như các change trước: `pnpm --dir ../ops-fe lint:changed`, typecheck giới hạn trong thư mục đã sửa, hook design-system không báo lỗi, và kiểm trên trình duyệt. `typecheck:ops-fe` đầy đủ chỉ chạy ở mốc 4.3.

Nhóm 2 đến 4 cần WP7.4, WP7.5 của Backend, chưa có trên `lms-be` `origin/feature/report-dashboard`. Nút xuất cần WP8.

## 1. [ops-fe] Kiểu dữ liệu và API

- [ ] 1.1 Thêm kiểu tạm câu hỏi, chủ đề, phân bố đáp án, học viên của câu (gồm đáp án đã chọn theo từng loại câu) vào `training-analytics.ts`, và enum `DashboardQuestionResult` đúng giá trị `lms-be`; kiểm so enum với `lms-be:libs/constants/src/lib/dashboard/dashboard.constants.ts` và typecheck giới hạn trong `libs/core`
- [ ] 1.2 Đối chiếu kiểu với DTO của WP7.4, WP7.5 khi Backend đẩy, sửa tên trường và bỏ ghi chú "tạm" (chờ WP7); kiểm so từng trường với `lms-be:libs/interface/src/lib/dto/dashboard/training-analytics/`
- [ ] 1.3 Thêm hai endpoint vào `DashboardReportAPI` và interface, bật cờ tắt toast, cùng khoá `reportKeys`; kiểm typecheck giới hạn trong `apps/ops-fe/src/apis/dashboard-report` và `features/dashboard`

## 2. [ops-fe] Màn bảng theo câu hỏi (chờ WP7)

- [ ] 2.1 Đăng ký route `/operation-dashboard/training/courses/:courseId/tests/:quizId/questions`, thêm `QuestionsPage` (breadcrumb, `ReportShell`, `ReportFilterBar`), bật lối "View by question" ở màn chi tiết bài và thêm lối đó vào mỗi dòng `CourseTestsTable`; kiểm vào từ hai nơi đều giữ bộ lọc và Back về đúng màn đã rời
- [ ] 2.2 Thêm `QuestionsTable` (tám cột, mặc định thứ tự trong bài, chỉ Correct rate sắp ở server, nội dung câu rút gọn kèm tooltip chữ thuần, câu tự luận hiện "N/A" ở Correct, Incorrect và "<điểm> / <tối đa>" kèm Pending grading hoặc "Not graded", ghi chú câu đã sửa, phân trang); kiểm AC20.1, AC20.3 (phần bảng), AC20.6 bằng response thật
- [ ] 2.3 Thêm `AnswerDistribution` là dòng mở rộng của `QuestionsTable` cho câu có `answer_distribution` (thanh ngang màu token, số học viên, dấu đáp án đúng, dòng Blank); kiểm câu Ghép và câu tự luận không có nút mở rộng (AC20.4 phần phân bố)
- [ ] 2.4 Thêm `TopicsTable` từ `topics[]` của trang đầu (ba cột, thứ tự như Backend trả, "No topic" ở cuối); kiểm đổi trang câu không làm bảng chủ đề đổi (AC20.4 phần chủ đề)

## 3. [ops-fe] Drawer học viên (chờ WP7)

- [ ] 3.1 Thêm `SelectedAnswerCell` (nhiều lựa chọn, ghép, chọn từ, điền từ, kéo thả, tự luận; rút gọn kèm tooltip chữ thuần) và cấu hình `DrillDrawer` theo bảng ở design D5 cho câu trắc nghiệm và câu tự luận; kiểm bấm C1 mở All với số dòng bằng Learners with this question, chọn Incorrect còn đúng dòng sai, bấm Blank mở sẵn ở Blank (AC20.5)
- [ ] 3.2 Cấu hình drawer cho một đáp án (`answer_id`) và dòng Blank (`blank_only`) không có bộ lọc; kiểm đáp án không ai chọn ra câu rỗng (AC20.4)
- [ ] 3.3 Kiểm câu tự luận: drawer có bộ lọc All, Graded, Pending grading, Not graded, Blank; bấm Pending grading mở sẵn đúng (AC20.3)

## 4. [ops-fe] Xuất và kiểm tra tích hợp

- [ ] 4.1 Gắn `ExportButton` vào màn bảng theo câu hỏi (`TRAINING_QUESTIONS`) và drawer (`TRAINING_QUESTION_STUDENTS` kèm `result`, `answer_id` hoặc `blank_only` đang chọn) (chờ WP8); kiểm file của drawer đang lọc Incorrect có đúng dòng đó kèm đáp án đã chọn, chọn All rồi xuất thì đủ dòng (AC20.5)
- [ ] 4.2 Đi hết luồng AC20.1 đến AC20.6 trên môi trường có WP7, với một tài khoản Entire company và một tài khoản My branches; chụp màn hình cho PO, Design PIC
- [ ] 4.3 Chạy `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không có lỗi mới, không màu cứng; ghi vào báo cáo verify chỗ lệch một câu một chủ đề và các câu hỏi mở 9, 12 của PRD

## Workflow follow-up

- Sau archive: thêm capability `training-question-report` vào `openspec/products.yaml` dưới `dashboard-sis`.
