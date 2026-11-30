# Proposal: Training Report theo bài kiểm tra, theo phần và tỷ lệ đạt

PRD: LMS-F003

## Why

Change #3 cho L&D xem một khoá theo lớp và theo nhóm, nhưng chưa trả lời được hai câu hỏi đánh giá kết quả học (PRD LMS-F003 v1.4, US11, US18, US19):
- từng bài kiểm tra có bao nhiêu người đã làm, điểm ra sao, đạt bao nhiêu;
- người học bỏ dở ở phần nào của khoá.

Tỷ lệ đạt bài kiểm tra cũng là chỉ số để nhận diện lớp và nhóm cần hỗ trợ.

Đây là change #4 trong 7 change của LMS-F003 (batch `lms-f003-report-dashboard`), gồm Unit U13. Change dựng trên change #3 (màn khoá với các tab theo cấu hình, màn lớp) và cơ chế chung của change #1, #2. Frontend gọi API thật của `lms-be`; Backend làm theo flow riêng (change `upbase-221101-report-dashboard`).

## What Changes

- **Tỷ lệ đạt bài kiểm tra (US11):** thêm Test pass rate vào các chỗ change #3 đã chừa:
  - khối chỉ số và cột của danh sách khoá ở màn gộp;
  - khối chỉ số của màn khoá;
  - cột của bảng theo lớp và bảng theo nhóm, sắp được;
  - khối chỉ số của màn lớp.

  Kèm tooltip cách tính theo PRD. Không có kết quả hợp lệ thì hiện "No data".
- **Tab By test (US18):**
  - mỗi bài kiểm tra một dòng theo thứ tự trong khoá, với Test, Type, Not attempted, Done, Pending grading, Average score, Highest score, Lowest score, Pass rate, Average attempts;
  - mỗi cột có tooltip; ô không áp dụng hiện "N/A"; sắp theo cột; nút View details;
  - bấm Not attempted, Done, Pending grading thì mở drawer có bộ lọc chọn một (All, Not attempted, Done, Pending grading);
  - giữ mọi bài khi lọc ngày.
- **Màn chi tiết một bài (US18, BR18.8):**
  - các con số của bài;
  - phân bố điểm mười khoảng, bấm một khoảng thì mở drawer không có bộ lọc;
  - danh sách mọi học viên có lượt khớp ở khoá, với Full name, Group, Class, Test status, Score, Result, Attempts, bộ lọc chọn một mặc định All, phân trang;
  - lối "View by question" sang bảng theo câu hỏi của change #5;
  - quay lại thì về tab By test.
- **Tab By section (US19):**
  - mỗi phần một dòng theo thứ tự trong khoá, không sắp lại được, với Section, Completed, In progress, Not started, Completion rate, Stopped here;
  - hai dòng cuối là Course not started và All sections done, chỉ có số ở cột Stopped here;
  - có ghi chú dưới bảng;
  - bấm một số thì mở drawer: Completed, In progress, Not started có bộ lọc chọn một; Stopped here và hai dòng cuối không có bộ lọc;
  - khoá không có phần thì không có tab này.
- **Xuất:** nút Export Excel ở hai tab mới (theo tab), ở màn chi tiết bài và ở các drawer mới.

## Capabilities

### New Capabilities

- `uplnd/dashboard-sis/training-test-report`: kết quả theo bài kiểm tra và theo phần của một khoá trong Training Report: tab By test, màn chi tiết một bài với phân bố điểm, tab By section với điểm dừng, các điểm đi sâu của chúng.
- `uplnd/dashboard-sis/training-pass-rate`: tỷ lệ đạt bài kiểm tra ở màn gộp, danh sách khoá, khoá, lớp và nhóm của Training Report.

### Modified Capabilities

Không có spec chính nào trong `openspec/specs/`. Change này thêm vào các màn của capability `training-report` (change #3, đang mở) bằng hai capability mới, không sửa requirement của change #3.

## Ngoài phạm vi

- Bảng theo câu hỏi (US20): change #5 `dashboard-sis-training-question`. Change này chỉ đặt lối "View by question".
- Sửa điểm, chấm lại; Quiz trong Video và Case Study (PRD US18, ngoài phạm vi).
- Mã Backend thuộc `lms-be`.

## Impact

- **`ops-fe`:**
  - `features/dashboard/src/report/training/`: thêm `tests/`, `sections/`, `pass-rate`; sửa cấu hình `courseTabs`, `metrics.ts`, các bảng của change #3;
  - route chi tiết bài;
  - `DashboardReportAPI` và `libs/core` kiểu dữ liệu.
- **API dùng:**
  - WP7.1 đến WP7.3 của Backend, chưa có: `GET /reports/courses/:id/tests`, `/tests/:quiz_id`, `/tests/:quiz_id/students`, `/sections`, `/sections/students`;
  - trường tỷ lệ đạt trong các API WP6 của change #3.
- **Thư viện:** `recharts` `^3.1.0` đã có trong `features/dashboard/package.json`, không thêm thư viện mới.
- **Phụ thuộc:** change #3 build xong màn khoá và màn lớp; WP6, WP7, WP8 của Backend.
