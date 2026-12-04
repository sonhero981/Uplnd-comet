# Báo cáo verify: dashboard-sis-report-export

Ngày: 2026-12-03. Change: xuất Excel của Report & Dashboard (US9, UPLND-553) và nút xuất ở bảng người của khối Points và Activity. Mã ở `ops-fe`, nhánh `feat/report-export-be-contract` (chưa đẩy), các commit `3b03edd99`, `2351bcc20`, `1459210a4` (và `2cca62cfc` là việc form vai trò, không thuộc change này). Backend `export-data` đã có trên staging.

## Kết luận

Không còn lỗi CRITICAL hay IMPORTANT. Xuất file đã kiểm trên dữ liệu staging thật cho phần lớn màn. Có các mục chưa kiểm được (`not-run`) ghi dưới đây; quan trọng nhất là nhiều trang (AC9.1), màn Questions và type-check đầy đủ. Change đủ điều kiện sang archive nếu người giao việc chấp nhận các mục `not-run`.

## Hoàn thành

- 15/15 task trong `tasks.md` đã tick.

## Review độc lập

Review đã tìm 4 lỗi, sửa ở `2351bcc20`: so `as_of` giữa các trang làm hỏng xuất nhiều trang; By section bị crash; cột Questions đọc sai hình dạng dữ liệu; tên cột sort của Training gây 422.

## Bằng chứng đã chạy (staging, `https://uplms-api.staging.upbase.asia`, tài khoản Super Admin)

| Màn | Kết quả |
|---|---|
| Org overview, Org group detail | `export-data` 200, các sheet và cột đúng |
| Training overview | 200, đúng |
| Training course detail: By class, By group, By test, By section | 200, đúng |
| Training class detail | 200, sheet Students 4 người, cột bài test đúng ("80 (Passed)", "Not attempted") |
| Training test detail | 200, Summary đủ chỉ số (chưa làm, đã làm, điểm TB/cao/thấp, pass rate, số lần làm) |
| AC9.2 (My branches) | file chỉ gồm nhóm được quản lý (LMS-FE, 2 người), người xuất bị loại |
| Org drilldown (drawer In progress) | 200, 4 dòng khớp drawer, đủ 7 cột |
| Training test learners (Quiz Chapter 1, nhóm Done) | 200, 1 người, điểm 80, Passed |
| Training section learners (Not started) | 200, 3 người, tiến độ 0 |
| Training Questions (sau khi gộp `origin/staging` PR #126, màn hết crash) | 200, 5 câu hỏi và bảng By topic; đã sửa nội dung HTML và loại `ONE_CHOICE` ở `5d47d1f56` |
| Popup chờ | nút hiện loading, popup chỉ hiện nếu quá 1 giây |

## Chưa kiểm được (`not-run`)

- **Type-check đầy đủ**: chưa chạy lại cho mã hiện tại; người dùng tự chạy `pnpm typecheck:ops-fe` ở terminal riêng (hook máy kill lượt chạy qua Claude).
- **AC9.1 và phân trang nhiều trang (>1000 dòng)**: dữ liệu staging quá nhỏ.
- **Question students**: chưa mở drawer. Màn Questions hết crash sau khi gộp `origin/staging` (PR #126 của Dũng); xuất Questions đã kiểm.
- **Training drilldown**: Training overview trên staging không có ô nào bấm được.
- **BR0.28 (tiếng Anh) và các Open Questions khác trong design**: chưa kiểm.

## Lệch có chủ ý, chấp nhận

- Popup chờ chỉ hiện sau 1 giây, nút hiển thị loading trước; task 1.3 mô tả popup hiện ngay. Người dùng yêu cầu thay đổi này.
- Không so `as_of` giữa các trang: Backend tính `as_of` theo từng request (`dashboard-export.service.ts:95`); file lấy `as_of` của trang 1. Design D1 và task 3.1 đã sửa; chữ trong task 1.3 (đã hoàn thành) còn nhắc "dừng nếu as_of đổi", để nguyên.

## Câu hỏi để lại cho Backend

- `as_of` cần cố định giữa các trang (hợp đồng mục 3 hứa cùng giá trị).
- Activity by group ở My branches có thêm dòng `UpBase Manual` (0s), chưa rõ nguyên nhân.
- Tên cột sort của Training và BR0.28 bản tiếng Anh.

## Việc để lại

- Sheet Summary còn hiện giá trị enum thô (`Metric = IN_PROGRESS`, `Group = COMPLETED`).
- Dọn staging: vai "TEST export - My branches", quyền manager nhóm LMS-FE.
- Khi làm PR: tách `2cca62cfc` (form vai trò) khỏi các commit export.
