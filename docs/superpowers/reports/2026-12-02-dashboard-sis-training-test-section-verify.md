# Báo cáo verify: dashboard-sis-training-test-section

Change #4 của LMS-F003 (Training Report theo bài kiểm tra, theo phần và tỷ lệ đạt, US11, US18, US19). Mã `ops-fe`, nhánh `feature/report-dashboard` (tách lại từ `staging` `aba907ab3`), 6 commit của change, commit cuối `f1b0357bc` (**chưa push**). BE `lms-be` `origin/feature/report-dashboard` (WP6, WP7 đã xong; WP8 chưa). Ngày 2026-12-02.

Phạm vi thực tế khác bản mở change: giao diện đã dựng sẵn trên `staging` nhưng chưa khớp hợp đồng BE, nên change là **nối giao diện có sẵn vào API WP6/WP7 thật** (design đã duyệt lại cho đúng).

## Tóm tắt

| Chiều | Kết quả |
|---|---|
| Hoàn thành | 15/15 task (5 nhóm của plan: kiểu và normalize, tab By test và chi tiết bài, tab By section, đối chiếu tỷ lệ đạt, kiểm tích hợp) |
| Đúng spec | Mọi Requirement và Scenario của `training-test-report` và `training-pass-rate` có code; 2 điểm lệch nhẹ (WARNING 1, 2) |
| Nhất quán design | D1 đến D6 đúng; D7 (xuất) chờ BE WP8 |
| Review độc lập | Mỗi task 1 vòng (Sonnet), toàn nhánh 1 vòng (Opus): 0 CRITICAL, 3 IMPORTANT (1 sửa, 2 là WARNING), 6 MINOR (đã dọn) |

## Bằng chứng

| Kiểm | Kết quả |
|---|---|
| `node --test` (normalize WP7, `testLogic`, `sectionLogic`) | 39 pass, 0 fail, sau `f1b0357bc` |
| ESLint `--max-warnings=0` trên file đã sửa, hook husky | Sạch, 6 commit đều qua hook, không bỏ qua |
| `pnpm lint:design-system` | 0 lỗi, 535 cảnh báo bằng mức nền; không cảnh báo mới ở file của change |
| `pnpm build:ops-fe` | exit 0 (cũng là lệnh của guard verify, kết quả ở dưới) |
| `pnpm typecheck:ops-fe` đầy đủ, sau `a5633ddf4` | exit 2, 1127 lỗi có sẵn ở feature khác; không lỗi nào ở file thuộc `report/` hay `apis/dashboard-report` ngoài `OrgOverview` có sẵn. Lần chạy đầu (1129 lỗi) bắt được 2 hồi quy do change gây ra, đã sửa ở `a5633ddf4`; chưa chạy lại typecheck đầy đủ sau `f1b0357bc` (chỉ tsc giới hạn, không lỗi ở code đã sửa) |
| API với `lms-be` local, 5 tài khoản | `rpt_all`, `rpt_branch`, `rpt_super` đọc được `tests`, `sections`, chi tiết bài; `rpt_mixed` nhận `NO_MANAGED_BRANCH`; `rpt_none` 403 |
| Trình duyệt, `localhost:3000`, BE local, `rpt_all` | Xem bảng dưới |

Kết quả trình duyệt (khoá *Brand Communication Strategy*, *course test catalog feature 1*, *Course Test_Grading*):
- By test: bài có điểm hiện 80.0 và Pass rate 100.0%; bài chưa ai làm hiện "No data"; bài không chấm điểm (Quiz in Activity) hiện "N/A" cho điểm và Pass rate, "No data" cho Average attempts.
- Sắp cột: `sort_by=average_score_percentage` và `pass_rate` đều 200 (trước đó FE gửi tên của FE nên sẽ 422).
- Chi tiết bài mở được dù BE không trả `course_id`; bốn con số khớp danh sách (3 chưa làm, 1 xong); người xong hiện 80.0% và Passed.
- Phân bố điểm: bấm cột 80–90% mở drawer 1 dòng, request chỉ gửi `score_bucket=8`, không kèm `group`.
- By section: 7 phần đúng thứ tự, hai dòng *Course not started* và *All sections done*, ghi chú dưới bảng; bấm *Course not started* gửi `metric=NOT_STARTED_COURSE` không có `section_id`.
- Khoá không có phần: không có tab By section; vào bằng `?tab=sections` vẫn rơi về tab mặc định, không trắng.
- Ảnh: `docs/superpowers/reports/dashboard-sis-training-test-section-evidence/01` đến `05`.

## Độ phủ spec

| Capability | Requirement | Kết quả |
|---|---|---|
| training-test-report | Tab By test (10 cột, sắp server, N/A và No data, View details) | Đạt; tooltip thiếu ở 7 cột (WARNING 1) |
| | Bảng theo bài giữ mọi bài khi lọc ngày | Đạt (BE giữ mọi dòng) |
| | Đi sâu từ bảng theo bài (ba nhóm, bộ lọc chọn một) | Đạt; bộ lọc trong drawer chưa bấm thử trên UI |
| | Màn chi tiết một bài (con số, phân bố, danh sách có bộ lọc, View by question, Back về tab) | Đạt (trình duyệt) |
| | Phân bố điểm (mười khoảng, bấm mở drawer không bộ lọc, N/A khi không chấm điểm) | Đạt (trình duyệt) |
| | Tab By section (ẩn khi không có phần, thứ tự, không sắp) | Đạt (trình duyệt) |
| | Hai dòng điểm dừng cuối bảng và ghi chú | Đạt (trình duyệt) |
| | Đi sâu từ bảng theo phần | Đạt; drawer của dòng cuối kiểm bằng trình duyệt |
| training-pass-rate | Nơi hiện Test pass rate, sắp theo cột, tooltip và giá trị rỗng | Đạt (đối chiếu mã và trình duyệt; WP6) |

## Review độc lập và xử lý

IMPORTANT (toàn nhánh):
1. Drawer bài ở màn khoá có thể hiện "No data" thay vì "Not graded" lúc tải lại trang với drill trong URL: đã sửa ở `f1b0357bc` (dùng lại cache chi tiết bài, chỉ gọi khi chưa biết `is_graded`).
2. Cột By test thiếu tooltip: WARNING 1.
3. Đơn vị điểm lẫn: WARNING 2.

Hai hồi quy do chính change gây ra (tìm bằng typecheck đầy đủ, sửa ở `a5633ddf4`): `ClassDetailPage` import `resolveCourseTab` đã bị bỏ, và `TestQuestionsPage` đọc `course_id`.

MINOR đã dọn ở `f1b0357bc`: TODO cũ, tên file sai trong comment, hằng sort trùng, ba nhãn không dùng, một khẳng định test vô nghĩa.
MINOR còn lại, chấp nhận: nhãn `noSections` gần như không còn hiện; nhánh `no-test` ở `TestDetailPage` gần như không với tới được; breadcrumb khác nhau giữa `TestDetailPage` và `TestQuestionsPage` khi `test` null.

## WARNING (cần PO hoặc Design PIC)

1. **Tooltip cột By test.** Spec (theo PRD BR18.1) yêu cầu mọi cột có tooltip cách tính và đơn vị, nhưng PRD không viết nguyên văn cho Test, Type, Not attempted, Done, Pending grading, Highest score, Lowest score. Mới có tooltip cho Average score, Pass rate, Average attempts. Cần PO cung cấp câu chữ.
2. **Đơn vị điểm.** BE trả điểm là phần trăm điểm tối đa. PRD AC18.2 hiện "61,7, 80, 45" không có "%" nên bảng và khối chi tiết hiện số trần, còn danh sách học viên hiện "80.0%". Hai cách ghi cho cùng một đại lượng. Cần PO và Design PIC chốt.
3. **Loại `QUIZ` ở By test có lẫn quiz trong video không.** PRD (BR0.27, dòng 1840) tính Quiz trong Activity và loại Quiz trong Video và Case Study. Dòng loại "Quiz in Activity" hiện ở bảng là đúng PRD. Nghi vấn còn lại: các dòng tên "Quiz of Video - …" (khoá *course test catalog feature 1*) do BE gán `QUIZ`; nếu `QUIZ` gồm cả quiz trong video thì BE đưa dư. Cần Backend xác nhận BE có phân biệt hai loại này không.
4. **Lỗi truy vấn `sections` không phải 404** làm tab By section ẩn đi mà không báo lỗi (chấp nhận tạm).

## Chưa chạy và ngoài phạm vi

Chưa chạy: giao diện của `rpt_mixed` và `rpt_none` (chỉ kiểm qua API); bộ lọc chọn một bên trong drawer; nút Export Excel của các màn mới (chờ BE WP8, `EXPORT_REQUEST` còn `TODO(be-contract)`); tooltip cuối cùng; chạy lại `typecheck:ops-fe` đầy đủ sau `f1b0357bc`; tài khoản My branches trên giao diện.

Phát hiện ngoài phạm vi, thuộc change #5 `dashboard-sis-training-question`:
- Giao diện câu hỏi cũng đã có sẵn trên `staging` nhưng còn kiểu tạm lệch BE (`kind`, `learners`, `correct`… so với `question_type`, `student_count`, `correct_count`, `awaiting_grading_count`), nên sẽ không khớp BE thật.
- `getTestQuestions` còn dùng `compact` thay vì `reportParams`, nên chỉ một đầu của khoảng ngày sẽ bị 422.

Ngoài ra: 6 commit `ops-fe` của change chưa push; dev server dùng `.env.local` đã hoàn về staging.

## Sai lệch được chấp nhận

Không có sai lệch nào được chấp nhận ngầm. WARNING 1 đến 3 chờ quyết định của PO hoặc Design PIC; WARNING 4 chấp nhận tạm như ghi ở trên.
