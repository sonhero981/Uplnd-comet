Tech design: /Users/hello/Documents/upbase-sources/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem proposal.md (Why) và delta spec `training-question-report`. Change này dựng trên change #4 `dashboard-sis-training-test-section`: tab By test, màn chi tiết bài, hằng route "View by question" đang ẩn. Change cũng dùng cơ chế chung của change #1, #2 (`DrillDrawer`, `ExportButton`, `ReportShell`, `useReportFilters`, `ProfileLink`). Mọi quyết định của các change đó vẫn áp dụng.

FE tech design 0.4 dùng cho change này: D11 (phân bố đáp án), D15 (drawer). Hợp đồng theo BE design trong `lms-be` (`openspec/changes/upbase-221101-report-dashboard/`, `design.md` và `specs/report/training-analytics/spec.md` trên `origin/feature/report-dashboard`):

- `GET /reports/courses/:id/tests/:quiz_id/questions`:
  - nhận bộ lọc, sắp, phân trang;
  - trả trang câu, mỗi câu có mã, nội dung, loại, chủ đề, số có câu, đúng, sai, bỏ trống, tỷ lệ đúng hoặc điểm trung bình, chờ chấm, `answer_distribution`, `is_edited`;
  - kèm `topics[]`.
- `GET /reports/courses/:id/tests/:quiz_id/questions/:question_id/students`:
  - nhận bộ lọc, `result?` (`CORRECT`, `WRONG`, `BLANK`, `GRADED`, `AWAITING_GRADING`, `NOT_GRADED`) hoặc `answer_id?` hoặc `blank_only?`, và phân trang;
  - trả trang học viên sắp theo họ tên.
- Mỗi câu có tối đa một chủ đề: chương của khoá mà câu được gắn trong bộ lọc câu hỏi (BE spec, requirement "Tỷ lệ đúng theo chủ đề kiến thức"). PRD BR20.5 cho nhiều chủ đề, nên đây là chỗ lệch, đã ghi ở proposal.
- `export-data`: `TRAINING_QUESTIONS` (bảng câu kèm theo chủ đề) và `TRAINING_QUESTION_STUDENTS`.
- Enum `DashboardQuestionResult` đã có trên nhánh Backend. WP7.4, WP7.5 chưa làm.

`@ops/ui` không có wrapper Popover. `Table` của `@ops/ui` kế thừa `TableProps` của antd (`ops-fe:libs/ui/src/common/table/Table.tsx`, `ReusableTableProps`), nên có `expandable`.

## Goals / Non-Goals

**Goals:**
- Màn bảng theo câu hỏi gọi API thật, dùng `DrillDrawer` và `ExportButton` của change #2.
- Hiện đáp án đã chọn đúng theo từng loại câu.

**Non-Goals:**
- Không cho một câu nhiều chủ đề (theo Backend).
- Không có thao tác sửa câu.

## Decisions

### D1. Route và lối vào

- Route mới: `/operation-dashboard/training/courses/:courseId/tests/:quizId/questions`, bọc như các route Training của change #3.
- Bật hằng "View by question" của change #4 ở màn chi tiết bài, và thêm cùng lối đó vào mỗi dòng của `CourseTestsTable` (US20 bảng giao diện).
- Bấm bằng `navigate`, mang theo query bộ lọc. Back về màn đã rời.
- Breadcrumb: Training Report › khoá › bài › Questions.

### D2. Bảng theo câu hỏi

`QuestionsTable` dựng trên `Table`:
- **Thứ tự và sắp:** mặc định theo thứ tự câu trong bài (không gửi `sort_by`); chỉ cột Correct rate sắp được, ở server. Backend đặt câu tự luận cuối khi sắp (BE spec), nên Frontend không sắp lại.
- **Nội dung câu:** rút gọn một dòng bằng CSS `text-overflow`, rê chuột thì `Tooltip` hiện đủ. Nội dung có thể chứa HTML của trình soạn câu hỏi. Frontend chỉ hiện chữ thuần, gỡ thẻ trước khi hiện, để không chèn HTML vào tooltip.
- **Câu tự luận:** nhận ra theo loại câu Backend trả. Correct, Incorrect hiện "N/A". Ô Correct rate hiện "<điểm trung bình> / <điểm tối đa>" kèm "Pending grading: n", hoặc "Not graded" khi bài không bật chấm tay.
- **Ghi chú câu đã sửa:** `is_edited` thì hiện biểu tượng thông tin kèm câu ghi chú theo PRD.

### D3. Phân bố đáp án là dòng mở rộng của bảng

- Câu có `answer_distribution` (Đúng/Sai, Một lựa chọn, Nhiều lựa chọn) có nút mở rộng. Dòng mở rộng (`expandable.expandedRowRender`) là danh sách đáp án, mỗi đáp án một thanh ngang theo tỷ lệ số người chọn, kèm số và dấu đáp án đúng, cuối danh sách là dòng Blank.
- Thanh ngang là `div` có `width` theo phần trăm, màu từ token; không dùng thư viện biểu đồ.
- Bấm một đáp án hay dòng Blank thì mở drawer (D5).
- *Phương án đã xét:* popover như FE D11 đề xuất. Bị loại vì `@ops/ui` không có wrapper Popover, và quy tắc của repo không cho tự viết khi có thể dùng thành phần có sẵn. Dòng mở rộng của `Table` có sẵn qua props antd.

### D4. Bảng theo chủ đề

`TopicsTable` là bảng nhỏ không phân trang, lấy từ `topics[]` của response câu hỏi, nên không có request riêng. Thứ tự giữ như Backend trả (tăng dần theo Correct rate, "No topic" ở cuối). Bảng đặt cạnh hoặc dưới bảng câu, theo Design PIC.

Vì `topics[]` đi kèm từng trang câu, đổi trang câu có thể trả lại cùng `topics[]`. Frontend lấy `topics[]` của trang đầu và giữ nguyên khi đổi trang. Nếu Backend tính `topics[]` theo trang thì cần xác nhận (Open Questions).

### D5. Cấu hình drawer

| Chỗ bấm | Tham số | Bộ lọc chọn một |
|---|---|---|
| Câu trắc nghiệm hoặc Learners with this question | không `result` | All, Correct (`CORRECT`), Incorrect (`WRONG`), Blank (`BLANK`); mở ở All |
| Correct, Incorrect, Blank của câu trắc nghiệm | `result` tương ứng | Như trên, mở sẵn ở kết quả đã bấm |
| Câu tự luận hoặc Learners with this question | không `result` | All, Graded (`GRADED`), Pending grading (`AWAITING_GRADING`), Not graded (`NOT_GRADED`), Blank (`BLANK`) |
| Blank, Pending grading của câu tự luận | `result` tương ứng | Như trên, mở sẵn |
| Một đáp án của phân bố | `answer_id` | Không |
| Dòng Blank của phân bố | `blank_only=true` | Không |

- **Cột của drawer:** Full name (`ProfileLink`), Group, Class, Selected answer, Result.
- **`SelectedAnswerCell`** hiện đáp án đã chọn theo loại câu, từ dữ liệu Backend trả:
  - nhiều lựa chọn thì liệt kê các đáp án;
  - ghép thì hiện các cặp;
  - chọn từ, điền từ, kéo thả thì hiện nội dung từng chỗ trống;
  - tự luận thì hiện câu trả lời đã viết.

  Ô rút gọn một dòng, rê chuột hiện đủ; nội dung có HTML thì gỡ thẻ như D2.
- **Result:** câu trắc nghiệm hiện Correct, Incorrect, Blank; câu tự luận hiện điểm, Pending grading, Not graded hoặc Blank.
- **Rỗng:** đáp án không ai chọn thì drawer hiện câu rỗng theo `empty_reason` của Backend. Không có `empty_reason` thì dùng câu "No data" của change #1.

### D6. Xuất

| Màn | `screen` |
|---|---|
| Màn bảng theo câu hỏi | `TRAINING_QUESTIONS` (`quiz_id`), gồm bảng câu và bảng theo chủ đề |
| Drawer | `TRAINING_QUESTION_STUDENTS` (`question_id` cùng `result`, `answer_id` hoặc `blank_only` đang chọn) |

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới, và lý do |
|---|---|---|
| 2 Màn và bảng câu | `ReportShell`, `Table` (`expandable`), `Tooltip`, `InfoTooltip`, `BaseBreadCrumbs` | `QuestionsPage`, `QuestionsTable`, `AnswerDistribution`, `TopicsTable`: cấu hình cột và dòng mở rộng riêng của báo cáo, dựng trên `Table` |
| 3 Drawer | `DrillDrawer`, `ProfileLink`, `Tooltip` | `SelectedAnswerCell`: repo không có ô hiện câu trả lời theo nhiều loại câu |

Không màu cứng; thanh của phân bố đáp án và dấu đáp án đúng lấy màu từ token và lớp của `BaseBadge` (FE D17).

## Risks / Trade-offs

- [WP7.4, WP7.5 chưa có, DTO trống; hình dạng "đáp án đã chọn" theo từng loại câu chưa rõ] → Kiểu tạm. `SelectedAnswerCell` tách theo loại câu để đổi dễ. Task 1.2 đối chiếu khi có DTO.
- [Một câu chỉ một chủ đề, lệch BR20.5] → Ghi ở proposal; báo PO trong verify.
- [Nội dung câu và câu trả lời có HTML] → Chỉ hiện chữ thuần (D2, D5), không chèn HTML.
- [`topics[]` đi kèm từng trang câu] → Giữ `topics[]` của trang đầu (D4); hỏi Backend.
- [Khối lượng tổng hợp tới từng câu trả lời lớn nhất của tính năng (PRD NFR)] → Phân trang ở server; dòng mở rộng không gọi thêm request vì phân bố đã có trong dòng.
- [Codekb `ops-fe` STALE] → Dẫn chiếu đã đọc lại trên `origin/staging`.

## Migration Plan

Không có dữ liệu cần chuyển. Phát hành cùng hoặc sau change #4, khi WP7 và WP8 đã lên cùng môi trường. Rollback là revert nhánh `ops-fe` của change.

## Open Questions

- Backend: `topics[]` tính trên cả bài hay theo trang câu đang trả (D4)?
- Backend: hình dạng trường đáp án đã chọn của từng loại câu (ghép, chọn từ, điền từ, kéo thả, tự luận) trong `questions/:question_id/students`.
- Design PIC: vị trí bảng theo chủ đề và dạng phân bố đáp án.
