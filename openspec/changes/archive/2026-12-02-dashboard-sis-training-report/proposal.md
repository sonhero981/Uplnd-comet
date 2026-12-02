# Proposal: Training Report: màn gộp mọi khoá, chi tiết khoá và chi tiết lớp

PRD: LMS-F003

## Why

Dashboard SIS hiện có bắt buộc chọn một khoá và tối đa bốn lớp. Vì vậy L&D không xem được trên một màn một khoá chạy qua nhiều lớp, và không so được các khoá với nhau để tìm khoá có vấn đề (PRD LMS-F003 v1.4, mục 1, US22, US6, US7). Training Report giải quyết việc này theo chiều đào tạo:
- màn đầu gộp mọi khoá và có danh sách khoá để so;
- một khoá trên mọi lớp, xem theo lớp và theo nhóm;
- một lớp với kết quả bài kiểm tra của từng học viên.

Đây là change #3 trong 7 change của LMS-F003 (batch `lms-f003-report-dashboard`), gồm Unit U4. Change dựng trên change #1 (quyền, khung báo cáo) và change #2 (bộ lọc, drawer, xuất, liên kết chéo). Frontend gọi API thật của `lms-be`; Backend làm theo flow riêng (change `upbase-221101-report-dashboard`).

## What Changes

- **Lối vào Training Report:**
  - route riêng có chặn quyền (`gr_view_training_report_all|branch`);
  - thẻ Training Report của change #1 mở màn gộp;
  - mục con "Training Report" trong menu Dashboard.
- **Màn gộp mọi khoá (US22):**
  - khối chỉ số gộp gồm Courses, Classes, Learners, Assigned enrollments, bốn số trạng thái, Behind schedule, Enrollment completion rate, Average progress;
  - bảng theo nhóm đếm theo lượt, có ghi chú;
  - danh sách khoá có các cột Course, Course category, Classes, Learners, Overdue, Behind schedule, Learner completion rate, Average progress, kèm ô tìm theo tên khoá (chỉ thu hẹp danh sách), sắp theo cột, phân trang và ghi chú;
  - bấm tên khoá thì mở màn một khoá.
- **Màn một khoá (US6):**
  - khối chỉ số của khoá cố định ở trên: Classes, Groups with assigned learners, Assigned learners, bốn số trạng thái, Learner completion rate, Average progress, Learners behind schedule;
  - tab trên URL, gồm By class (mặc định) và By group (có ghi chú). Đổi tab không chuyển trang và không tải lại khối chỉ số. Quay lại từ chi tiết lớp thì về đúng tab đã rời;
  - bấm tên lớp thì mở chi tiết lớp.
- **Màn chi tiết lớp (US7):** danh sách học viên gồm Full name, Status, Progress, Behind schedule, và mỗi bài kiểm tra một cột. Ô bài phân biệt Not attempted, Pending grading, điểm 0, có điểm kèm Passed, Failed hoặc N/A. Tooltip ngưỡng đạt đặt cạnh tiêu đề các cột bài. Bấm họ tên thì mở hồ sơ học tập.
- **Đi sâu (BR8.6):** bấm số Not started, In progress, Completed, Overdue, Behind schedule ở khối chỉ số của khoá, bảng theo lớp, bảng theo nhóm, và số Overdue, Behind schedule của danh sách khoá, thì mở `DrillDrawer` của change #2:
  - bộ lọc chọn một gồm All và bốn trạng thái, mở sẵn ở loại đã bấm;
  - số Overdue của danh sách khoá mở sẵn ở Overdue;
  - Behind schedule không có bộ lọc.
- **Gắn cơ chế dùng chung của change #2:** thanh bộ lọc chung và Date range, nút Export Excel ở màn gộp, màn khoá theo tab, màn lớp và drawer. Liên kết từ màn một khoá sang Organization Report (bộ lọc Course là khoá đó). Nghiệm thu liên kết nhóm → Training Report mà change #2 đã gắn.
- **Chưa làm ở change này, theo Unit của PRD:**
  - cột và ô Pass rate ở màn gộp, danh sách khoá, khoá, lớp (U13, change #4);
  - hai tab By test, By section (change #4).

## Capabilities

### New Capabilities

- `uplnd/dashboard-sis/training-report`: Training Report theo khoá: lối vào, màn gộp mọi khoá, màn một khoá với các tab theo lớp và theo nhóm, màn chi tiết lớp với kết quả bài kiểm tra của từng học viên, và các điểm đi sâu của các màn đó.

### Modified Capabilities

Không có spec chính nào trong `openspec/specs/`. Change này dùng các capability đang mở của change #1 (`report-access`, `report-shell`) và change #2 (`report-filters`, `report-cross-link`, `report-drill-drawer`, `report-export`), không sửa requirement của chúng.

## Ngoài phạm vi

- Pass rate và hai tab By test, By section: change #4 `dashboard-sis-training-test-section`. Theo câu hỏi: change #5.
- Đi sâu từ khối chỉ số gộp và bảng theo nhóm của màn gộp mọi khoá: API đi sâu của Training Report bắt buộc có một khoá, và PRD chưa nói số nào ở màn gộp bấm được (FE tech design, mục 9 câu 25).
- Points và Activity trong Training Report (PRD mục 3).
- Mã Backend thuộc `lms-be`.

## Impact

- **`ops-fe`:**
  - `features/dashboard/src/report/training/`: màn gộp, màn khoá, màn lớp, bảng, cấu hình drawer và xuất;
  - route và menu;
  - `apps/ops-fe/src/apis/dashboard-report`: thêm các endpoint Training;
  - `libs/core` kiểu dữ liệu.
- **API dùng (WP6 của Backend, đã có trên `lms-be` `origin/feature/report-dashboard`, DTO ở `libs/interface/src/lib/dto/dashboard/training/`):**
  - `GET /reports/training/overview`, `/reports/training/groups`, `/reports/courses`, `/reports/training/drilldown`;
  - `GET /reports/courses/:id`, `/reports/courses/:id/classes`, `/reports/courses/:id/groups`;
  - `GET /reports/classes/:id`.
  - Ô bài kiểm tra dựa trên WP2 đã xong.
- **Phụ thuộc:** change #1 và #2 build xong phần dùng chung; WP6 và WP8 (export) của Backend; LMS-F004 cho hồ sơ học tập.
