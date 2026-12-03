---
comet_change: dashboard-sis-training-question
role: technical-design
canonical_spec: openspec
archived-with: 2026-12-03-dashboard-sis-training-question
status: final
---
Tech design: /Users/andrewngo/Documents/upbase-resource/uplnd_po_workflow/intents/261112-report-dashboard/inception/tech-design/fe-technical-design.md (bản 0.4) và be-technical-design.md cùng thư mục @ 6edf8ed

# Design

## Context

Xem proposal.md (Why) và delta spec `training-question-report`. Bản design đầu của change này viết khi tưởng màn chưa có; **đã sửa lại ngày 2026-12-03** sau khi đối chiếu `ops-fe` `origin/staging` (`704520542`) và `lms-be` `origin/feature/report-dashboard` (`17b7ca4`). Hiện trạng:

- **Backend WP7.4 và WP7.5 đã xong.** Hai route có thật: `lms-be:apps/ops/src/dashboard/training-analytics/dashboard-training-analytics.controller.ts:145` (`GET /reports/courses/:id/tests/:quiz_id/questions`) và `:170` (`.../questions/:question_id/students`). Logic ở `lms-be:libs/modules/src/lib/dashboard/training-analytics/dashboard-question-analytics.service.ts`, kiểu ở `dashboard-training-analytics.types.ts:73-155`, query ở `libs/interface/.../dashboard-training-analytics-query.dto.ts:107-139`. WP8 (`export-data`) chưa có route (chỉ có hằng `TRAINING_QUESTIONS`, `TRAINING_QUESTION_STUDENTS` ở `libs/constants/.../dashboard.constants.ts:194-195`).
- **FE đã dựng sẵn toàn bộ giao diện của change này** (PR #119 và #123 trên `staging`), gọi API thật qua `ops-fe:apps/ops-fe/src/apis/dashboard-report/DashboardReportTrainingAPI.ts:221-243`: route `TRAINING_REPORT_ROUTES.QUESTIONS` (`report/constants/routes.ts:20`, đã đăng ký ở `features/dashboard/src/routes.tsx:88`), `TestQuestionsPage`, `QuestionReportBlock`, `QuestionTable`, `AnswerDistribution`, `TopicTable`, `questionCells.tsx`, `QuestionDrillDrawer`, `exportRequests.questions` / `questionStudents`, hook `useTrainingQuestionQueries.ts`. Lối "View by question" đã bật ở `CourseTestTable.tsx:48` và `testBlocks.tsx:65`.
- **Nhưng FE chưa khớp hợp đồng BE thật.** Hai hàm API trả thẳng response BE vào type tạm (`libs/core/src/types/dashboard/training-analytics.ts:105-175`, còn `TODO(be-contract)`), không có lớp normalize như WP6 và WP7.1–7.3 (`dashboardReportTrainingAnalyticsNormalize.ts`). Chạy với BE thật thì bảng trống hoặc lỗi.

Vì vậy change này là **nối FE có sẵn vào BE thật**: viết lớp normalize, sửa type và vài chỗ UI lệch; không dựng màn mới. Hành vi trong delta spec không đổi. Mẫu làm theo: change đã archive `2026-12-02-dashboard-sis-training-test-section` (cùng cách, cho WP7.1–7.3).

Tên thành phần thật (khác bản design đầu):

| Bản đầu ghi | Thực tế ở `ops-fe` |
|---|---|
| `QuestionsPage`, `QuestionsTable`, `TopicsTable` | `TestQuestionsPage`, `QuestionTable`, `TopicTable` (cùng `QuestionReportBlock`) |
| `SelectedAnswerCell` | `renderSelectedAnswer` và `renderQuestionResult` trong `questions/questionCells.tsx` |
| Route `/operation-dashboard/training/courses/:courseId/tests/:quizId/questions` | `/operation-dashboard/training-report/courses/:courseId/tests/:quizId/questions` (`TRAINING_REPORT_ROUTES.QUESTIONS`) |
| Phân bố đáp án qua popover (FE D11) | Ban đầu là dòng mở rộng của `Table`; sau review giao diện (2026-12-03) đổi thành **popup** `AnswerDistributionModal` mở từ icon biểu đồ ở cột đầu bảng (xem D9) |
| `libs/core/src/types/dashboard-report/` | `libs/core/src/types/dashboard/` |

Cơ chế chung đã có và dùng nguyên: `ReportShell`, `ReportFilterBar`, `DrillDrawer`, `ExportButton`, `useTablePaging`, `ProfileLink`, `TrainingDrillHost`.

## Hợp đồng Backend (đã đọc ở `lms-be`)

`GET .../tests/:quiz_id/questions` (`dashboard-training-analytics.service.ts:147-178`):
- Nhận bộ lọc báo cáo, `page_index`, `page_size`, `sort_by?` (`position`, `student_count`, `correct_count`, `wrong_count`, `blank_count`, `correct_rate`; sai tên là 422), `sort_order?`. Không gửi `sort_by` thì giữ thứ tự câu trong bài; `correct_rate` xếp câu tự luận cuối.
- `data` là mảng dòng `DashboardQuestionRow`: `question_id`, `position` (từ 1), `content` (có thể là HTML của trình soạn, có thể `null`), `question_type` (`QUESTION_TYPES` của BE: `TRUE_FALSE`, `ONE_CHOICE`, `MULTIPLE_CHOICE`, `MATCHING`, `SELECT_WORD`, `FILL_WORD`, `DRAG_DROP`, `ESSAY`), `topic` (`{id, name|null}` hoặc `null`, **một chủ đề**), `student_count`, `correct_count`, `wrong_count` (hai số này `null` với tự luận), `blank_count`, `correct_rate` (0–100, một chữ số thập phân; `null` với tự luận hoặc khi `student_count` = 0), `average_score`, `max_score`, `awaiting_grading_count` (chỉ tự luận), `is_not_graded`, `answer_distribution` (`null` hoặc mảng), `is_edited`.
- `answer_distribution[]`: `{answer_id, answer, is_correct, is_blank, count}`; đáp án thật theo thứ tự đáp án, **dòng Blank luôn ở cuối** với `answer_id: null`, `is_blank: true`, `count = blank_count`. Chỉ câu `TRUE_FALSE`, `ONE_CHOICE`, `MULTIPLE_CHOICE` có.
- `meta`: phân trang, phần chung của báo cáo (`as_of`, `state`, `empty_reason`, `date_range`, `excluded_no_enrolled_date`) và **`meta.topics`**: mảng `{topic: {id, name|null} | null, question_count, correct_rate}`, tính trên mọi câu của bài (không theo trang), tăng dần theo `correct_rate`, `topic: null` là "No topic" ở cuối. Khi `scope` là NONE thì `items: []` và `topics: []`.
- Khi lọc ngày: bảng giữ mọi câu (`questionRows` map trên toàn bộ câu của bài).

`GET .../questions/:question_id/students` (`:180-205`, `dashboard-question-analytics.service.ts:220-272`):
- Nhận bộ lọc, phân trang, và **tối đa một** trong `result`, `answer_id`, `blank_only` (gửi hai trở lên là 422 `422|000405`). `result` phải hợp loại câu: trắc nghiệm `CORRECT`, `WRONG`, `BLANK`; tự luận `GRADED`, `AWAITING_GRADING`, `NOT_GRADED`, `BLANK`; sai loại là 422. `answer_id` không thuộc câu hoặc câu không có phân bố là 404; câu không thuộc bài là 404. **Không có `sort_by`** (luôn sắp theo họ tên).
- Dòng: `user_id`, `full_name`, `groups[{id,name}]`, `class{id,name,code}|null`, `result`, `score` (điểm cuối của tự luận đã chấm, còn lại `null`), `selected`.
- `selected`: `choices[{answer_id, answer}]` (Đúng/Sai, Một lựa chọn, Nhiều lựa chọn), `answer` (kiểu `unknown`: JSON của câu Ghép, Chọn từ, Điền từ, Kéo thả; còn lại `null`), `essay_answers[{requirement_id, short_answer, answer_file}]` (tự luận; còn lại `[]`).
- **Response không có thông tin của câu** (mã, loại, nhãn đáp án, câu có chấm tay không).

BE không có trường "mã câu". Spec dùng nhãn `C1`, `C2`… theo thứ tự trong bài.

## Goals / Non-Goals

**Goals:**
- Hai API câu hỏi chạy đúng với BE thật: type khớp DTO, lớp normalize có kiểm đơn vị, UI đọc đúng.
- Giữ nguyên hành vi trong delta spec; sửa UI ở chỗ BE thật khác với giả định cũ (một chủ đề, dòng Blank, thông tin câu cho drawer, loại câu `ONE_CHOICE`).
- Lối vào, bảng, phân bố, bảng chủ đề, drawer chạy được với tài khoản Entire company và My branches.

**Non-Goals:**
- Không dựng màn mới, không đổi route. Component mới duy nhất là `AnswerDistributionModal` (D9); `DrillDrawer` chỉ đổi vị trí nút Export (D9).
- Không cho một câu nhiều chủ đề (theo Backend; lệch BR20.5 đã ghi ở proposal).
- Không làm phần xuất file (xem D7), không đổi API Backend, không có thao tác sửa câu.

## Decisions

### D1. Lớp normalize cho hai endpoint U14, giữ tên của màn hình

- Thêm vào `apis/dashboard-report/dashboardReportTrainingAnalyticsNormalize.ts` (file đã có, chỉ `import type` để chạy được bằng `node --test`): `normalizeQuestionRows(body)` và `normalizeQuestionStudents(body)`, cùng các kiểu `IBeQuestionRow`, `IBeTopicRow`, `IBeQuestionStudentRow` theo đúng DTO ở trên. `getTestQuestions`, `getQuestionStudents` ở `DashboardReportTrainingAPI.ts` đổi sang `fetcher(...).then(normalize…)`, dùng `reportParams` (hai ngày đi cùng nhau hoặc không) thay `compact`, như năm hàm WP7.1–7.3.
- **Giữ tên trường của màn hình** (`learners`, `correct`, `incorrect`, `blank`, `pending_grading`, `graded`, `kind`) và chuyển ở normalizer, để không sửa hàng loạt UI đang chạy. Khác với change #4 (đổi sang tên BE) vì ở đây UI đã chạy ổn với các tên này; chỉ đổi cấu trúc ở những chỗ cần (D2 đến D5). Bảng đối chiếu tên viết ở đầu file normalizer.

| lms-be | Màn hình |
|---|---|
| `student_count` | `learners` |
| `correct_count`, `wrong_count`, `blank_count` | `correct`, `incorrect`, `blank` (`correct`, `incorrect` giữ `null` với tự luận) |
| `awaiting_grading_count` | `pending_grading` |
| `is_not_graded` | `graded` = `!is_not_graded` (chỉ có nghĩa với tự luận) |
| `question_type` | `kind`; `ONE_CHOICE` → `SINGLE_CHOICE`, các loại khác giữ nguyên |
| `position` | `position` (mới) và `code` = `C<position>` (FE tự đặt nhãn, BE không có mã câu) |
| `content` | `content`: gỡ thẻ HTML và `&nbsp;`, rỗng hoặc `null` thì chuỗi rỗng |
| `topic` | `topic: IQuestionTopic \| null` (thay `topics[]`), tên `null` coi như không có chủ đề |
| `meta.topics[]` | `topics: ITopicRow[]` ở ngang hàng `page`: `topic_id = topic?.id ?? null`, `name = topic?.name ?? ''`, `questions = question_count`, `correct_rate` |
| `answer_distribution[]` | giữ `answer_distribution`: `answer_id`, `label = answer ?? ''`, `is_correct`, `is_blank`, `count`; `null` thành bỏ trường |
| `selected` | `selected_answer` (D5) |
| `class{name}` | `class_name`; `groups[].name` → `groups[]`; `key = user_id` |

- **Hình dạng trả về:** `{ ...envelope, page: { items, meta }, topics }` cho danh sách câu, `{ ...envelope, page }` cho học viên của câu (`envelope` là phần chung của báo cáo như `toPage` đã làm). `IQuestionStudentsPage` bỏ trường `question`.
- Kiểm đơn vị bằng `node --test` ở file `dashboardReportTrainingAnalyticsNormalize.test.ts` (đã có): dữ liệu mẫu theo đúng DTO cho câu trắc nghiệm có dòng Blank, câu tự luận chấm tay, câu tự luận không chấm tay, câu không có chủ đề, câu `ONE_CHOICE`, nội dung có HTML, danh sách rỗng.

### D2. Một câu một chủ đề

- Type `IQuestionReportRow.topics: IQuestionTopic[]` đổi thành `topic: IQuestionTopic | null`; bỏ `TODO(be-contract)`.
- `QuestionTable` cột Topic hiện `topic.name` hoặc "No topic". Bảng chủ đề đọc `topics` do normalizer dựng.
- `QuestionReportBlock` hiện giữ bản `topics` của lần tải đầu theo bộ lọc (`kept`) vì từng nghĩ BE tính theo trang. BE tính trên cả bài, nên có thể đọc thẳng `data.topics`; **bỏ `kept`** và dùng `data.topics`, giữ trạng thái tải của khối (hiện "chờ bản mới" khi đổi bộ lọc vẫn do `query.isLoading`).

### D3. Phân bố đáp án và dòng Blank

- `IAnswerShare` thêm `is_blank: boolean`, `answer_id: string | null` (dòng Blank là `null`). `AnswerDistribution` bỏ hằng `BLANK_ID = 'BLANK'`: nhận ra dòng Blank theo `is_blank`, `key` theo `answer_id ?? 'blank'`, màu xám theo `is_blank`.
- Bấm dòng Blank gọi `onDrillAnswer('blank', n)` (giữ quy ước `drill_answer=blank` của URL và `QuestionDrillDrawer`, gửi `blank_only=true`); bấm đáp án gọi với `answer_id`. Không đổi `QuestionDrillDrawer`/`DrillParams`.
- Tỷ lệ của thanh = `count / learners` như đang làm. Câu Nhiều lựa chọn có thể có tổng vượt 100% (đã có ghi chú `multiNote`).
- Số 0 vẫn bấm được: drawer ra bảng rỗng ("No data" theo `empty_reason`); BE trả `[]`, không 404, cho đáp án hợp lệ mà không ai chọn.

### D4. Thông tin của câu cho drawer lấy từ danh sách câu

BE không trả thông tin câu trong response học viên, mà drawer cần mã, loại, `graded` và nhãn đáp án (để dựng bộ lọc Result đúng loại, tiêu đề, và tên đáp án) kể cả khi mở thẳng từ URL.

- `useQuestionMeta(courseId, quizId, questionId)` đổi nguồn: gọi `getTestQuestions(courseId, quizId, { page_index: 1, page_size: 1000 })` **không kèm bộ lọc báo cáo** (chỉ cần cấu trúc câu, không phụ thuộc bộ lọc), khoá cache `questionMeta(courseId, quizId)` (bỏ `questionId` khỏi khoá, mọi câu của bài dùng chung một lần tải), rồi `select` câu theo `question_id` thành `IQuestionMeta` (`code`, `kind`, `graded`, `answers[{answer_id, label}]` từ `answer_distribution` bỏ dòng Blank). Khoá cache này đã có ở `reportKeys.ts:56`, đổi chữ ký.
- Bài thường có dưới 1.000 câu; BE không đặt trần `page_size`. Nếu `question_id` không có trong kết quả thì drawer dùng `Q.fallbackCode` và bộ lọc trắc nghiệm mặc định (như đang làm khi chưa có `meta`).
- *Phương án đã xét:* xin BE trả `question` trong response học viên (cách FE từng giả định). Loại vì BE đã xong và hợp đồng đã chốt; tăng việc cho BE chỉ để tránh một request nhỏ, cache chung theo bài.

### D5. Đáp án đã chọn

`normalizeQuestionStudents` dựng `selected_answer: { kind, values: string[] } | null` từ `selected`, để `renderSelectedAnswer` giữ nguyên. `kind` lấy theo loại câu của drawer; vì normalizer không biết loại câu, ghép theo dữ liệu có mặt:
- `selected.choices` không rỗng → `values = choices[].answer` (gỡ HTML); đây là câu Đúng/Sai, Một lựa chọn, Nhiều lựa chọn.
- `selected.essay_answers` không rỗng → `values = short_answer` (gỡ HTML), thêm tên tệp khi `answer_file` có và `short_answer` rỗng.
- `selected.answer` khác `null` → các chuỗi lấy từ JSON, theo một hàm `answerTexts(value: unknown): string[]` đi đệ quy: chuỗi và số lấy nguyên, mảng thì từng phần tử, đối tượng thì các giá trị chuỗi và số của nó (theo thứ tự khoá). Dạng JSON cụ thể của Ghép, Chọn từ, Điền từ, Kéo thả **chưa được BE ghi lại** (kiểu `unknown`); hàm này là cách đọc tạm, task 3.1 kiểm với response thật và chỉnh.
- Cả ba rỗng → `null` (UI hiện "—", là câu Blank).
- `kind` trong `selected_answer` chỉ để `renderSelectedAnswer` chọn dấu nối (", " cho trắc nghiệm, "; " cho loại khác); đặt `kind` từ nhóm dữ liệu nào có mặt (`choices` → trắc nghiệm, còn lại → loại khác) để khỏi phụ thuộc loại câu.
- `score` giữ nguyên (`null` thì bỏ trường). `result` giữ giá trị BE (enum `DashboardQuestionResult` của FE trùng).

### D6. Bộ lọc và sắp xếp

- **Bảng câu:** chỉ cột Correct rate sắp được, đã gửi `sort_by=correct_rate` + `sort_order`, trùng danh sách của BE; không cần bảng ánh xạ. Mặc định không gửi `sort_by`.
- **Drawer:** gửi đúng một trong `result`, `answer_id`, `blank_only` (đã làm ở `QuestionDrillDrawer.tsx`, `ALL` bỏ cả ba). Bộ lọc `resultOptions(meta)` theo loại câu. Trắc nghiệm: All, Correct, Incorrect, Blank. **Tự luận: luôn đủ năm lựa chọn All, Graded, Pending grading, Not graded, Blank** (spec "Bộ lọc Kết quả của drawer theo loại câu"). Code đang có rút gọn theo `graded` (có chấm tay thì bỏ Not graded, không chấm tay thì chỉ còn All, Not graded, Blank), lệch spec; sửa theo spec, vì PRD thắng. BE nhận cả bốn kết quả tự luận cho mọi câu tự luận (`ESSAY_RESULTS`), nên không 422; lọc ra rỗng (ví dụ Graded ở bài không chấm tay) thì drawer báo theo `empty_reason`/"No data", không lỗi.
- Drawer không có cột sắp xếp (BE luôn theo họ tên).

### D7. Xuất (chờ WP8)

`exportRequests.questions` và `questionStudents` đã có và dùng `ExportButton`, `screen` trùng hằng của BE (`TRAINING_QUESTIONS`, `TRAINING_QUESTION_STUDENTS`). Change này **không** viết lại cơ chế xuất (thuộc `dashboard-sis-report-export`) và chỉ: bỏ `TODO(be-contract)` sai chỗ nếu hợp đồng không còn mở, giữ nguyên tham số, và ghi vào báo cáo verify rằng nội dung file chỉ nghiệm thu được khi `export-data` (WP8) có. Task đối chiếu tham số với DTO xuất khi WP8 lên; việc đó ghi ở phần follow-up, không chặn archive.

### D8. Chuỗi hiển thị và HTML

Nội dung câu, nhãn đáp án, câu trả lời có thể chứa HTML của trình soạn. Normalizer gỡ thẻ và `&nbsp;` (hàm nội bộ nhỏ trong file normalizer vì file chỉ `import type`; không kéo `@ops/utils` lúc chạy `node --test`), nên mọi nơi hiện chữ (`ClampText`, tooltip, thanh phân bố) nhận chữ thuần, không `dangerouslySetInnerHTML`.

### Thành phần dùng lại và thành phần mới (ops-fe)

| Nhóm task | Dùng lại | Mới |
|---|---|---|
| 1 Kiểu, API, normalize | `dashboardReportTrainingAnalyticsNormalize.ts` (`envelope`, `toPage`, `wrap`), `reportParams`, `REQ` | Hàm `normalizeQuestionRows`, `normalizeQuestionStudents` trong file có sẵn; không thêm file |
| 2 Bảng, chủ đề, phân bố | `QuestionTable`, `TopicTable`, `AnswerDistribution`, `QuestionReportBlock`, `Table`, `Tooltip`, `InfoTooltip` | Sửa cột Topic, dòng Blank, nguồn `topics`; thêm `AnswerDistributionModal` (bọc `BaseModal`, xem D9) |
| 5 Chỉnh giao diện sau review | `BaseModal`, `ClampText`, `ActionCell`, `DrillDrawer`, `CourseTestTable` | Chỉ thêm `AnswerDistributionModal` (vỏ mỏng quanh `BaseModal`, không có sẵn popup phân bố) |
| 3 Drawer | `DrillDrawer`, `QuestionDrillDrawer`, `ProfileLink`, `renderSelectedAnswer` | Không có component mới; sửa `useQuestionMeta` |

Không màu cứng; `AnswerDistribution` đã dùng `TONE_COLOR`.

## Risks / Trade-offs

- [`selected.answer` của Ghép, Chọn từ, Điền từ, Kéo thả là `unknown`, dạng JSON chưa được BE ghi lại] → `answerTexts` đọc chung theo D5, hiện chữ ghép; kiểm với dữ liệu thật ở task 3.1 và 5.2; nếu hiện sai thì hỏi BE dạng JSON (Open Questions).
- [Mã câu `C<position>` do FE đặt] → khớp ví dụ trong spec; chốt với PO nếu muốn mã khác (Open Questions).
- [`page_size: 1000` cho `useQuestionMeta`] → bài vượt 1.000 câu hiếm; drawer rơi về nhãn mặc định, không lỗi.
- [Một câu một chủ đề, lệch BR20.5] → đã ghi ở proposal; báo PO trong verify.
- [Khối lượng tổng hợp tới từng câu trả lời lớn nhất của tính năng (PRD NFR)] → BE tính một lần cho cả bảng và phân bố; FE không gọi thêm request cho dòng mở rộng.
- [Codekb `ops-fe` STALE] → dẫn chiếu trên đã đọc lại ở `origin/staging`.

## Migration Plan

Không có dữ liệu cần chuyển. Làm trên nhánh `feat/uplnd-sprint-5/training-question` tách từ `origin/staging` (`704520542`), không dùng `feature/report-dashboard` (đang sau `staging` 8 commit). Phát hành khi WP7 đã lên cùng môi trường (đã có trên nhánh BE). Rollback là revert nhánh `ops-fe` của change.

## Open Questions

- Backend: dạng JSON của `selected.answer` cho từng loại câu Ghép, Chọn từ, Điền từ, Kéo thả (hiện kiểu `unknown`).
- PO hoặc Design PIC: nhãn câu `C<position>` có chấp nhận không, hay hiện chữ khác (BE không có mã câu).
- Design PIC: vị trí bảng chủ đề (đang ở dưới bảng câu, theo prototype). Dạng phân bố đáp án đã chốt là popup (D9), nhờ Design PIC xác nhận.
- Đã chốt với người dùng (2026-12-03), không còn mở: cột Selected answer của Ghép, Kéo thả và tự luận nộp file/spreadsheet hiện "Answered" vì BE (WP7.5) chỉ trả id hoặc JSON; PRD (BR20.6) chưa nói cách hiện loại này. Ghi vào báo cáo verify như lệch chấp nhận, không gửi yêu cầu BE.

## D9. Chỉnh giao diện sau review (2026-12-03)

Người dùng xem bản chạy thật rồi yêu cầu, không đổi hợp đồng BE hay hành vi trong spec:

- **Phân bố đáp án thành popup.** Dòng mở rộng quá rộng khi bảng cuộn ngang, nên bấm icon biểu đồ ở cột đầu (chỉ câu Đúng/Sai, Một lựa chọn, Nhiều lựa chọn) mở `AnswerDistributionModal` (bọc `BaseModal`, rộng khoảng 900px). Tiêu đề là `<mã câu> · <nội dung câu>` (tối đa 2 dòng, tooltip đủ chữ). Mỗi đáp án một dòng trên một lưới chung: nhãn (một dòng, cắt kèm tooltip) cùng badge "Correct answer" ngay sau chữ, thanh tỷ lệ, "N (P%)" bỏ ".0" (`formatShare`). Bấm số đáp án hoặc Blank đóng popup rồi mở drawer học viên như trước. Bỏ cơ chế `expandable` của bảng. Vẫn khớp PRD (bảng giao diện: "Mở ở từng câu có phân bố").
- **Nút Export trong `DrillDrawer`** nằm cùng dòng với bộ lọc và "<ngữ cảnh> · N rows", sát phải (áp dụng cho mọi drawer dùng chung).
- **Tab By test (Course Detail):** hai link "View details", "View by question" gộp vào menu 3 chấm (`ActionCell`), cột Action gim bên phải (`fixed: 'right'`).
- Lề header và thân popup được đặt riêng (không sửa `BaseModal` dùng chung): header căn giữa, thân có lề ngang bằng header.
