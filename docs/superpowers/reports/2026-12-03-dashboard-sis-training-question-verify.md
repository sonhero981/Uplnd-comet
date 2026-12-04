# Báo cáo verify: dashboard-sis-training-question

PRD: LMS-F003 (US20, U14 "Training Report theo câu hỏi"). Change #5 trong 7 change của batch `lms-f003-report-dashboard`.
Repo sửa: `ops-fe`, nhánh `feat/uplnd-sprint-5/training-question` (tách từ `origin/staging` `704520542`, 18 commit, 21 file, chưa push).

## Kết quả

**Đạt**, có các lệch đã được chấp nhận và các phát hiện nhỏ chưa sửa (liệt kê bên dưới). Không có phát hiện Critical hoặc Important.

## Kiểm đã chạy (kết quả thật)

| Kiểm | Kết quả |
|---|---|
| `pnpm build:ops-fe` (chạy ở controller, 2026-12-03) | Đạt, `built in 34.71s`, exit 0; chỉ có cảnh báo chunk lớn có sẵn |
| `node scripts/lint-changed.mjs origin/staging` | Đạt, 19 file, không lỗi |
| `node --test` lớp normalize và `answerShare` | Đạt, 37/37 |
| Kiểm trình duyệt với BE thật (tài khoản Entire company và My branches) | Đạt: bảng 8 cột, đổi trang/sắp Correct rate, phân bố đáp án, drawer mọi loại kết quả, tự luận 5 bộ lọc, câu không ai chọn "No data", xem từ tab By test và từ màn chi tiết bài. Ảnh ở `.superpowers/sdd/2026-12-03-dashboard-sis-training-question/` |
| Giao diện sau review (popup phân bố, nút Export cùng dòng bộ lọc, menu 3 chấm, cột Action gim phải) | Người dùng đã xem trên bản chạy local và chấp nhận (design D9) |
| Review tích hợp toàn nhánh (reviewer độc lập, đọc diff `704520542..HEAD` và đối chiếu DTO `lms-be`) | Không có Critical/Important; 6 phát hiện nhỏ ở dưới |
| `typecheck:ops-fe` đầy đủ | **Không chạy**: hơn 30 phút và khoảng 1100 lỗi có sẵn trên staging; chỉ typecheck giới hạn trong thư mục đã sửa ở từng task |

## Lệch đã chấp nhận (không phải lỗi)

1. **Cột "Đáp án đã chọn" cho Ghép, Kéo thả, tự luận nộp file/spreadsheet hiện "Answered"** (PRD BR20.6 yêu cầu hiện cặp ghép, nội dung từng chỗ trống, câu đã viết). Nguyên nhân: BE (WP7.5, UPBASE-221101) chỉ trả id (`MATCHING` `[{question_id, answer_id}]`, `DRAG_DROP` `[{answer_id, answer_position}]`) hoặc chuỗi JSON bảng tính cho tự luận; PRD không nêu cách hiện tự luận nộp file. Người dùng đã chốt giữ nguyên (2026-12-03), không gửi yêu cầu BE. Điền từ, Một/Nhiều lựa chọn, Đúng/Sai hiện đúng.
2. **Một câu một chủ đề** (BR20.5 nói câu thuộc nhiều chủ đề tính vào mỗi chủ đề); BE trả một chủ đề cho mỗi câu, nên bảng chủ đề lệch với câu nhiều chủ đề.
3. **Nhãn câu `C<position>` do FE đặt**, BE không có mã câu; cần PO xác nhận (câu hỏi mở trong design).
4. **Xuất file:** nút Export và tham số đã nối, nhưng nội dung file chưa nghiệm thu vì `export-data` (WP8) chưa có trên BE; ghi ở Workflow follow-up. `TODO(be-contract)` câu 11 ở `exportRequests.ts` giữ lại vì DTO WP8 chưa có.
5. **Giao diện khác design đầu:** phân bố đáp án là popup (không phải dòng mở rộng), nút Export của `DrillDrawer` dùng chung đổi vị trí cho mọi drawer; đã ghi ở design D9, nhờ Design PIC xác nhận.

## Phát hiện nhỏ của reviewer, chưa sửa

1. `dashboardReportTrainingAnalyticsNormalize.ts:640-654`: nếu mọi lựa chọn đã chọn đều rỗng chữ sau khi gỡ HTML (đáp án chỉ là ảnh, hoặc `answer: null`), `selected` thành null và drawer hiện "—" cho học viên đã trả lời (kết quả Đúng/Sai). Nên trả `{kind:'MULTIPLE_CHOICE', values: []}` khi `choices.length > 0` để hiện "Answered".
2. `toTopicRow` giữ tên chủ đề rỗng, bảng theo chủ đề hiện ô tên trống trong khi bảng câu hiện "No topic".
3. `QuestionReportBlock.tsx:69-72`: dùng `keepPreviousData`, bảng chủ đề giữ số cũ tới khi có dữ liệu mới khi đổi bộ lọc (bảng câu cũng vậy).
4. Mã chết, chú thích cũ: `.report-drill-search__export` ở `report.scss`; điều kiện `searchName &&` thừa ở `DrillDrawer.tsx:113`; chú thích `exportRequest` ở `DrillDrawer.tsx` còn nói nút nằm ở footer.
5. `courseTestColumns.tsx:82-84`: phím Space trên mục menu chạy hành động mà không `preventDefault`, trang cuộn trước.
6. `QuestionTable.tsx:46-53`: cột icon phân bố không có `title`, trình đọc màn hình đọc tiêu đề cột rỗng (nút bên trong đã có `aria-label`).

## Tiêu chí chấp nhận

AC20.1 đến AC20.6 của delta spec `training-question-report` được kiểm trên BE thật như bảng trên; các chỗ lệch ghi ở mục "Lệch đã chấp nhận". Xuất file (một phần AC20.5) chờ WP8.
