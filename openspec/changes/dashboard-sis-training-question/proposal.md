# Proposal: Training Report theo câu hỏi

PRD: LMS-F003

## Why

Change #4 cho L&D xem kết quả theo từng bài kiểm tra, nhưng chưa biết được câu nào khó, đáp án nào gây nhầm, chủ đề kiến thức nào yếu và ai trả lời sai. Thiếu những điều này thì L&D không cải tiến được câu hỏi và nội dung khoá (PRD LMS-F003 v1.4, US20).

Đây là change #5 trong 7 change của LMS-F003 (batch `lms-f003-report-dashboard`), gồm Unit U14. Change dựng trên change #4 (tab By test, màn chi tiết bài) và cơ chế chung của change #1, #2. Frontend gọi API thật của `lms-be`; Backend làm theo flow riêng (change `upbase-221101-report-dashboard`).

## What Changes

- **Lối vào:** "View by question" ở mỗi dòng của tab By test và ở màn chi tiết bài. Bật lối mà change #4 đã đặt sẵn và đang ẩn.
- **Bảng theo câu hỏi của một bài:**
  - mỗi câu một dòng theo thứ tự trong bài, với Question, Type, Topic, Learners with this question, Correct, Incorrect, Blank, Correct rate;
  - câu tự luận hiện "N/A" ở Correct và Incorrect, và hiện Average score trên điểm tối đa kèm Pending grading ở chỗ Correct rate;
  - câu tự luận trong bài không bật chấm tay hiện "Not graded";
  - sắp theo Correct rate, câu tự luận xếp cuối;
  - nội dung câu dài thì rút gọn, rê chuột để xem đủ;
  - câu đã sửa có ghi chú;
  - giữ mọi câu khi lọc ngày; có phân trang.
- **Phân bố đáp án:** ở câu Đúng/Sai, Một lựa chọn, Nhiều lựa chọn. Mỗi đáp án kèm số học viên đã chọn, đáp án đúng được đánh dấu, có dòng Blank.
- **Bảng theo chủ đề:** Topic, Questions, Correct rate, sắp theo Correct rate tăng dần, dòng "No topic" ở cuối.
- **Đi sâu (drawer của change #2):**
  - bấm câu hoặc Learners with this question thì mở ở All. Câu trắc nghiệm có bộ lọc Kết quả gồm All, Correct, Incorrect, Blank; câu tự luận có All, Graded, Pending grading, Not graded, Blank;
  - bấm Correct, Incorrect, Blank, Pending grading thì mở sẵn ở kết quả đó;
  - bấm một đáp án hoặc dòng Blank của phân bố thì mở drawer không có bộ lọc; đáp án không ai chọn thì báo không có dữ liệu;
  - cột của drawer: Full name, Group, Class, Selected answer (rút gọn, rê chuột xem đủ), Result.
- **Xuất:** nút Export Excel ở bảng theo câu hỏi (kèm bảng theo chủ đề) và ở các drawer.
- **Lệch có chủ ý so với PRD:** Backend tính mỗi câu thuộc tối đa một chủ đề (chương của khoá mà câu được gắn), trong khi BR20.5 cho phép một câu thuộc nhiều chủ đề. Frontend hiện đúng một chủ đề mỗi câu như Backend trả.

## Capabilities

### New Capabilities

- `uplnd/dashboard-sis/training-question-report`: báo cáo theo câu hỏi của một bài trong Training Report: bảng theo câu, phân bố đáp án, bảng theo chủ đề, các điểm đi sâu tới học viên và đáp án đã chọn.

### Modified Capabilities

Không có spec chính nào trong `openspec/specs/`. Change này bật lối vào mà change #4 (`training-test-report`, đang mở) đã đặt sẵn, không sửa requirement của change #4.

## Ngoài phạm vi

- Sửa câu hỏi hoặc đáp án từ dashboard; Quiz trong Video và Case Study (PRD US20, ngoài phạm vi).
- Câu thuộc nhiều chủ đề (xem lệch ở trên).
- Mã Backend thuộc `lms-be`.

## Impact

- **`ops-fe`:**
  - `features/dashboard/src/report/training/questions/`: màn, bảng câu, phân bố đáp án, bảng chủ đề, cấu hình drawer;
  - route mới;
  - bật lối vào ở tab By test và màn chi tiết bài của change #4;
  - `DashboardReportAPI` và `libs/core` kiểu dữ liệu.
- **API dùng:** `GET /reports/courses/:id/tests/:quiz_id/questions` và `GET /reports/courses/:id/tests/:quiz_id/questions/:question_id/students`. Cả hai thuộc WP7.4, WP7.5 của Backend, chưa có.
- **Phụ thuộc:** change #4 build xong tab By test và màn chi tiết bài; WP7 và WP8 của Backend.
