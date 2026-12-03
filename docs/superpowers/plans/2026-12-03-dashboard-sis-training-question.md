---
change: dashboard-sis-training-question
design-doc: openspec/changes/dashboard-sis-training-question/design.md
base-ref: bc3a5d9a2f79ad5ba3561378ae067b6b62d274e6
archived-with: 2026-12-03-dashboard-sis-training-question
---

# Training Report theo câu hỏi: nối giao diện với API WP7.4/WP7.5 thật Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development to implement this plan task-by-task. Task completion is tracked in `tasks.md`, not here.

<!-- comet-task-authority: openspec/changes/dashboard-sis-training-question/tasks.md -->

**Goal:** Màn "View by question" của `ops-fe` (đã dựng sẵn) chạy đúng với hai API câu hỏi thật của `lms-be` (WP7.4, WP7.5), đúng delta spec `training-question-report`.

**Architecture:** Giữ nguyên các màn. Sửa kiểu FE theo DTO BE, thêm hai hàm normalize vào file normalize WP7 đã có, sửa component đọc trường theo kiểu mới (một chủ đề, dòng Blank, nguồn `topics`), lấy thông tin câu của drawer từ danh sách câu.

**Tech Stack:** `ops-fe` (Vite, React Router, antd qua `@ops/ui`, react-query). Repo: `/Users/andrewngo/Documents/upbase-resource/ops-fe`, nhánh `feat/uplnd-sprint-5/training-question` (tách từ `origin/staging` `704520542`, đang checkout; **không** làm trên `feature/report-dashboard`).

**Spec:** `openspec/changes/dashboard-sis-training-question/design.md` (D1–D8, bảng đối chiếu tên ở D1), delta spec `specs/uplnd/dashboard-sis/training-question-report/spec.md`, `tasks.md`.

## Global Constraints

- Đọc trước, theo thứ tự: `ops-fe/.claude/CLAUDE.md`, `.claude/rules/05-ui-and-styling.md`, `.claude/inventory/01-ui.md`, rồi `docs/codekb/ops-fe/{architecture,code-structure}.md` và `areas/*.md` khớp (tuyệt đối dưới `/Users/andrewngo/Documents/upbase-resource/Uplnd-comet/docs/codekb/ops-fe/`; codekb STALE, chỉ là gợi ý, kiểm lại dòng dùng trong code).
- Tìm code bằng CodeGraph: `codegraph explore "<symbol>" -p /Users/andrewngo/Documents/upbase-resource/ops-fe`. Tìm component có sẵn trước khi viết UI; dùng wrapper `@ops/ui` trước `antd` thô; **không tạo component mới** (design: Thành phần mới = không có); không màu cứng; hook design-system chặn vi phạm, không tắt nó.
- BE là nguồn sự thật cho tên trường, đọc bằng `git -C /Users/andrewngo/Documents/upbase-resource/lms-be show "origin/feature/report-dashboard:<path>"` (viết `${R}:` khi dùng biến trong zsh): `libs/modules/src/lib/dashboard/training-analytics/{dashboard-training-analytics.types.ts,dashboard-question-analytics.service.ts}`, `apps/ops/src/dashboard/training-analytics/dashboard-training-analytics.{controller,service}.ts`, `libs/interface/src/lib/dto/dashboard/training-analytics/dashboard-training-analytics-query.dto.ts`.
- Loại câu BE: `TRUE_FALSE`, `ONE_CHOICE`, `MULTIPLE_CHOICE`, `MATCHING`, `SELECT_WORD`, `FILL_WORD`, `DRAG_DROP`, `ESSAY`; FE dùng `SINGLE_CHOICE` thay `ONE_CHOICE`. `correct_rate` BE là 0–100 một chữ số thập phân; `correct_count`, `wrong_count` là `null` với tự luận.
- `students` của câu: gửi **tối đa một** trong `result`, `answer_id`, `blank_only` (hai trở lên là 422); `result` phải hợp loại câu; không có `sort_by`. Danh sách câu: `sort_by` chỉ `position|student_count|correct_count|wrong_count|blank_count|correct_rate`.
- File normalize chỉ `import type` để `node --test` chạy được; không import giá trị từ `@ops/core` hay `@ops/utils` trong file đó.
- Nội dung câu, nhãn đáp án, câu trả lời có thể là HTML: gỡ thẻ và `&nbsp;` ở normalizer, không dùng `dangerouslySetInnerHTML`.
- Kiểm mỗi task: `eslint --max-warnings=0` trên file đã sửa, typecheck giới hạn (tsconfig tạm kế thừa `apps/ops-fe/tsconfig.checker.json` với `"include": []` và `"files"`; không chạy `typecheck:ops-fe` đầy đủ trước mốc 4.3, mất hơn 30 phút), `node --test apps/ops-fe/src/apis/dashboard-report/dashboardReportTrainingAnalyticsNormalize.test.ts` khi sửa normalizer.
- Kiểm với BE thật: dùng ghi chú trình duyệt local của người dùng (stack `http://localhost:3051/api/v1`, Keycloak `:8080`, ops-fe `:3000`, `VITE_REPORT_MOCK=false` trong `.env.local`; trình duyệt tự động cần tạm đặt `skipWhenHeadless: false` ở `apps/ops-fe/src/services/auth.ts` và **hoàn lại, không commit**). Mật khẩu tài khoản `rpt_all`, `rpt_branch`... hỏi người dùng, không tự đoán. Nếu stack không chạy được, ghi rõ task kiểm bằng trình duyệt chưa làm, không đánh dấu xong.
- Mỗi commit ở `ops-fe` có tiền tố `feat(report):`/`fix(report):` và hậu tố `(LMS-F003)` như các commit trước; không push, không force push.

## Review Focus

- Câu chưa ai làm (`student_count` = 0): số 0 và "No data", không "NaN" hay "0%".
- Câu tự luận trong bài không chấm tay: "Not graded" ở Correct rate; Correct, Incorrect "N/A".
- Câu không có chủ đề: "No topic" ở cột Topic và dòng cuối bảng chủ đề.
- Nội dung câu hoặc đáp án chứa HTML: hiện chữ thuần, không thẻ.
- Drawer mở thẳng từ URL (không qua bảng) hoặc câu ở trang 2: vẫn đúng mã, loại và bộ lọc.
- Bấm đáp án không ai chọn: drawer rỗng, không lỗi 404 hay 422.

## Task 1: Kiểu, normalize và API

<!-- comet-task-ref:0e4e93eb-0430-4abe-8f8f-cc0abda5923c -->
<!-- comet-task-ref:5d8915ce-f53f-4ff8-b6ff-45d830dedebb -->
<!-- comet-task-ref:61ad65a1-7f79-4537-8aa3-232bb499ca11 -->

**Files:** `libs/core/src/types/dashboard/{training-analytics.ts,api.ts}`; `apps/ops-fe/src/apis/dashboard-report/{dashboardReportTrainingAnalyticsNormalize.ts,dashboardReportTrainingAnalyticsNormalize.test.ts,DashboardReportTrainingAPI.ts}`.

**Interfaces:**
- Produces: `IQuestionReportRow` (thêm `position: number`, `topic: IQuestionTopic | null` thay `topics`), `IAnswerShare` (`answer_id: string | null`, thêm `is_blank: boolean`), `IQuestionStudentsPage = IReportPaged<IQuestionStudentRow>` (bỏ `question`); `normalizeQuestionRows(body: AnalyticsList<IBeQuestionRow> & { meta: { topics: IBeTopicRow[] } }): IResponse<IQuestionReportPage>`; `normalizeQuestionStudents(body: AnalyticsList<IBeQuestionStudentRow>): IResponse<IQuestionStudentsPage>`.
- Task 2 và 3 dùng đúng các kiểu này.

- [ ] Sửa kiểu U14 theo design D1–D5, bỏ mọi `TODO(be-contract)` và chữ "bản tạm" của U14; đối chiếu enum `DashboardQuestionResult` với BE.
- [ ] Viết hai hàm normalize theo bảng ở design D1 (`ONE_CHOICE` thành `SINGLE_CHOICE`, `code = C<position>`, `content` gỡ HTML, `meta.topics` thành `topics` ngang hàng `page`, `selected` thành `selected_answer` theo D5 với hàm `answerTexts(value: unknown): string[]` đệ quy) và bảng đối chiếu tên ở đầu file.
- [ ] Viết kiểm đơn vị (dữ liệu mẫu đúng DTO): trắc nghiệm có dòng Blank, tự luận chấm tay, tự luận không chấm tay, câu không chủ đề, `ONE_CHOICE`, nội dung có HTML, `selected.answer` dạng mảng và đối tượng, `selected` rỗng thành `null`, danh sách rỗng với `topics: []`.
- [ ] Đổi `getTestQuestions`, `getQuestionStudents` sang `fetcher(...).then(normalize…)` với `reportParams`, cập nhật chữ ký ở `api.ts`.
- [ ] Chạy kiểm đơn vị, eslint, typecheck giới hạn trong `libs/core` và `apps/ops-fe/src/apis/dashboard-report`; commit.

## Task 2: Bảng câu, phân bố đáp án, bảng chủ đề

<!-- comet-task-ref:bd727b0d-ff06-443b-9f28-653f7c589ffc -->
<!-- comet-task-ref:a46f471a-d7b3-40a0-92b2-3402030532a4 -->
<!-- comet-task-ref:8cf22614-c224-44c1-8af4-8e6852d24f41 -->

**Files:** `features/dashboard/src/report/training/questions/{QuestionTable.tsx,QuestionReportBlock.tsx,AnswerDistribution.tsx,TopicTable.tsx,questionCells.tsx}`.

**Interfaces:**
- Consumes: kiểu và `normalizeQuestionRows` của Task 1.
- Produces: bảng đọc `row.topic`, bảng chủ đề đọc `data.topics`, phân bố nhận dòng Blank theo `is_blank`.

- [ ] `QuestionTable`: cột Topic đọc `row.topic?.name` (thiếu thì "No topic"); cột Question dùng `row.code`; giữ mọi cột còn lại.
- [ ] `QuestionReportBlock`: bỏ state `kept`, đọc `data.topics`; trạng thái tải của khối chủ đề theo `query.isLoading`.
- [ ] `AnswerDistribution`: bỏ `BLANK_ID`; dòng Blank theo `is_blank`; `key = answer_id ?? 'blank'`; bấm Blank gọi `onDrillAnswer('blank', n)`, bấm đáp án gọi với `answer_id`.
- [ ] Task kiểm 2.3 (cần BE thật): bảng với câu tự luận chấm tay, bài không chấm tay, câu đã sửa, lọc ngày vẫn giữ mọi câu, nội dung dài rút gọn, phân trang, sắp Correct rate (tự luận xếp cuối); chụp màn hình.
- [ ] Chạy eslint, typecheck giới hạn trong `features/dashboard`, hook design-system; commit.

## Task 3: Drawer học viên

<!-- comet-task-ref:c816bee7-06bc-4061-9c10-4e951eac69b9 -->
<!-- comet-task-ref:7353867b-e40f-4504-b8cb-b7d700e35f07 -->
<!-- comet-task-ref:1c6872af-d23f-44a2-b592-4be5ce7f4287 -->

**Files:** `features/dashboard/src/report/hooks/{useTrainingQuestionQueries.ts,reportKeys.ts}`; `features/dashboard/src/report/training/QuestionDrillDrawer.tsx`; `apps/ops-fe/src/apis/dashboard-report/dashboardReportTrainingAnalyticsNormalize.ts` (chỉnh `answerTexts` nếu cần).

**Interfaces:**
- Consumes: Task 1 (`IQuestionStudentsPage`, `selected_answer`) và Task 2 (`answer_distribution` có `is_blank`).
- Produces: `useQuestionMeta(courseId: string, quizId: string, questionId: string): UseQueryResult<IQuestionMeta | undefined>` lấy thông tin câu từ `getTestQuestions(courseId, quizId, { page_index: 1, page_size: 1000 })` không kèm bộ lọc, khoá cache `reportKeys.questionMeta(courseId, quizId)`; `IQuestionMeta` dựng ở hook (`code`, `kind`, `graded`, `answers` từ `answer_distribution` bỏ dòng Blank) và chuyển sang `IQuestionMeta` trong `training-analytics.ts` nếu còn dùng.

- [ ] `useQuestionMeta` đổi nguồn như trên; đổi chữ ký `reportKeys.questionMeta`; câu không có trong kết quả thì trả `undefined` (drawer dùng `Q.fallbackCode`).
- [ ] `resultOptions` cho tự luận luôn đủ năm lựa chọn All, Graded, Pending grading, Not graded, Blank (design D6); trắc nghiệm giữ bốn.
- [ ] Task kiểm 3.2 (cần BE thật): cột Selected answer cho từng loại câu; chỉnh `answerTexts` theo dạng JSON thật của Ghép, Chọn từ, Điền từ, Kéo thả, cập nhật ca kiểm đơn vị, ghi dạng JSON thật cho báo cáo verify.
- [ ] Task kiểm 3.3 (cần BE thật): bấm câu, Correct/Incorrect/Blank/Pending grading mở đúng bộ lọc và số dòng; bấm đáp án và dòng Blank (không bộ lọc); đáp án không ai chọn ra "No data"; Graded ở bài không chấm tay ra bảng rỗng; mở drawer thẳng từ URL và câu ở trang 2 vẫn đúng.
- [ ] Chạy eslint, typecheck giới hạn trong `features/dashboard`, hook design-system, kiểm đơn vị; commit.

## Task 4: Xuất và kiểm tra tích hợp

<!-- comet-task-ref:a86f1f54-befa-45d1-8da0-a00af65d9d4d -->
<!-- comet-task-ref:6d7d5046-5f4a-4ba8-982b-19f972e86cd1 -->
<!-- comet-task-ref:0b68b610-17a7-498b-8006-d65fd4bbc87f -->

**Files:** `features/dashboard/src/report/export/exportRequests.ts` (chỉ rà, sửa nếu hợp đồng khác); không file khác trừ khi kiểm phát hiện lỗi.

**Interfaces:**
- Consumes: toàn bộ Task 1–3.

- [ ] Rà `exportRequests.questions` và `questionStudents` với hằng `TRAINING_QUESTIONS`, `TRAINING_QUESTION_STUDENTS` của BE; gỡ `TODO(be-contract)` nếu rõ; kiểm nút Export hiện ở màn bảng và ở các drawer, mờ khi rỗng hoặc đang tải; ghi rằng nội dung file chờ WP8 (BE chưa có `export-data`).
- [ ] Task kiểm 4.2 (cần BE thật): đi hết AC20.1–AC20.6 với tài khoản Entire company và My branches; vào "View by question" từ tab By test và màn chi tiết bài đều giữ bộ lọc và Back đúng màn; chụp màn hình.
- [ ] Chạy `node --test` file normalize, `pnpm --dir ../ops-fe typecheck:ops-fe`, `lint:design-system`, `build:ops-fe`; không lỗi mới; ghi các chỗ lệch cho báo cáo verify (một câu một chủ đề, nhãn `C<position>`, dạng JSON của `selected.answer`, xuất chờ WP8, câu hỏi mở 9 và 12 của PRD).

## Task 5: Chỉnh giao diện sau review

<!-- comet-task-ref:d602176e-4580-4b96-9f26-3b682321823f -->

**Files:** `features/dashboard/src/report/training/questions/{QuestionTable,QuestionReportBlock,AnswerDistribution,AnswerDistributionModal,answerShare,questions.scss}`, `features/dashboard/src/report/drill/DrillDrawer.tsx`, `features/dashboard/src/report/training/course/{CourseTestTable,courseTestColumns}.tsx`, `constants/labels.training.ts`.

**Interfaces:**
- Consumes: Task 2 (`answer_distribution`, `onDrillAnswer`) và `DrillDrawer` của Task 3.
- Produces: `AnswerDistributionModal({ row, onClose, onDrillAnswer })`; `formatShare(percent: number): string` (`0 -> '0%'`, `33.333 -> '33.3%'`).

- [x] Làm theo design D9 (đã commit trên `ops-fe`: `5be935c1a`, `91b6e95e1`, `c961a4de4`, `60735311f`, `ca3f11d72`, `6e47256b7`, `4fad7c992`, `f77828534`, `1e383904e`, `617d348c8`, `83716b0ac`, `63cbb9cff`, `486d696a9`); kiểm lint và test `formatShare`; người dùng duyệt trên trình duyệt.
