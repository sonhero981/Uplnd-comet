# Tasks

Repo duy nhất: `ops-fe` (cả `features/dashboard` và `features/role`), nhánh `feat/ui-report-dashboard`. **Nhóm 1 đến 7 đã làm và đã kiểm** (đến commit `c3ca17fe7`: build, typecheck, lint, đi màn trên trình duyệt, review cuối với các sửa I1 đến I5, M1 đến M4); chúng thuộc change Organization Report cũ, đã bỏ archive và gộp vào đây. Các nhóm còn lại xây tiếp trên nhánh đó, theo thứ tự ở design mục 1. `ops-fe` không có bộ test tự động. Mỗi task được kiểm bằng `pnpm --dir ../ops-fe typecheck:ops-fe`, `pnpm --dir ../ops-fe lint:changed` (gồm luật design-system), và bằng cách mở màn với `VITE_REPORT_MOCK=true`. Hook design-system chạy khi sửa file. Mọi chữ trên màn lấy từ file nhãn. Component dùng lại theo bảng ở design mục 16. Không file nào vượt 300 dòng. Mỗi nhóm chạm phần dùng chung phải đi lại màn Organization Report.

## 1. [ops-fe] Kiểu dữ liệu, hằng quyền và nguồn dữ liệu giả

- [x] 1.1 Tạo `libs/core/src/types/dashboard/report.ts`, gồm: <!-- comet-task:1b6bac5b-fd4b-4948-b598-7c3007a7f3a1 -->
  - enum chép theo Backend: `DashboardType`, `DashboardScopeType`, `DashboardReportState`, `DashboardEmptyReason`, `DashboardLineState`, `DashboardOrgDrilldownMetric`;
  - `IReportFilterQuery` với `date_from`, `date_to` và các `*_ids`;
  - `IReportMeta` với `as_of`, `state`, `empty_reason`, `date_range?`, `excluded_no_enrolled_date?`;
  - kiểu response tạm của Organization Report, đánh `TODO(be-contract)`.

  Thêm 4 hằng `gr_view_*_report_*` vào `libs/core/src/constants/permission.ts`. Kiểm: `typecheck:ops-fe` qua.
- [x] 1.2 Khai `IDashboardReportAPI` ở `libs/core/src/types/api-service.interface.ts`, gồm 9 method theo design mục 0.3, và thêm vào `FeatureContextProps`. Viết `apps/ops-fe/src/apis/dashboard-report/DashboardReportAPI.ts` gọi `fetcher` tới `/reports/*` với query đúng tên của Backend. Kiểm: `typecheck:ops-fe` qua. <!-- comet-task:2344c30a-c7c2-4948-b504-d6319dacaa9a -->
- [x] 1.3 Viết seed và hàm tổng hợp ở `features/dashboard/src/report/mock/`: <!-- comet-task:58450f50-6240-4a54-be08-687f36520ac4 -->
  - seed theo design mục 0.4;
  - tính 13 chỉ số, bảng nhóm và nhóm con, người, khoá, đi sâu theo bộ lọc;
  - phân trang và sắp xếp server-side giả.

  Kiểm bằng một script `node`/`tsx` nhỏ chạy trên seed: bốn trạng thái cộng bằng `assigned_enrollments`; số dòng đi sâu bằng con số; tỷ lệ có mẫu số 0 là `null`.
- [x] 1.4 Viết `apps/ops-fe/src/apis/dashboard-report/DashboardReportMockAPI.ts`: <!-- comet-task:47a0b34d-50b6-4678-bdea-35dd27806751 -->
  - dùng chung interface, có `delay()`;
  - nhận `__mock_state` (`no_branch`, `filtered_out`, `no_data`, `error`, `out_of_scope`, `not_found`) và `__mock_scope` (`all`, `branch`);
  - lỗi ném ra có dạng lỗi axios (`response.status`, `response.data.error.code`); `out_of_scope` dùng code `403|650001`, `not_found` dùng `404|650007`;
  - `getAccess` trả `ORGANIZATION` với phạm vi theo `__mock_scope`.

  Chọn class trong `apps/ops-fe/src/index.tsx` bằng `VITE_REPORT_MOCK`, và ghi cờ vào `.env.example` nếu repo có file này. Kiểm: `typecheck:ops-fe` qua; app chạy với cờ bật thì gọi mock, cờ tắt thì gọi `/reports/*` (xem ở tab Network).
- [x] 1.5 Thêm `403|650001`, `403|650002` và `404|650007` vào `toastExceptions` ở `libs/service/src/request.ts`, và thêm message của các mã `6500xx` dashboard vào `en.exceptions.json`. Kiểm bằng đọc diff: ba mã nằm trong `toastExceptions`. Mock không đi qua interceptor nên việc không bật toast sẽ kiểm khi nối API. <!-- comet-task:304564a3-0342-4225-810e-595f3b83ea2c -->

## 2. [ops-fe] Khung dùng chung: shell, bộ lọc, ô chỉ số, trạng thái (UPLND-589, UPLND-591, UPLND-594)

- [x] 2.1 Tạo các tiện ích dùng chung: <!-- comet-task:ebcf0716-ae3e-4169-9578-84bdf4b92852 -->
  - `report/constants/labels.ts`: nhãn tiếng Anh theo bảng PRD, tooltip cách tính đánh `TODO(copy)`;
  - `report/constants/metrics.ts`: tên, cách tính, đơn vị của 13 chỉ số;
  - `report/utils/format.ts`: `formatNumber` `1,250`, `formatPercent` `33.3%` hoặc "No data", ngày giờ `HH:mm on dd/MM/yyyy`;
  - query key factory `reportKeys`.

  Kiểm: `typecheck:ops-fe` qua; xem trên màn ở 2.4 thấy đúng định dạng.
- [x] 2.2 Viết `useReportFilters` đọc và ghi `useSearchParams`: <!-- comet-task:48f7137b-f446-40a2-bc75-7d08c96d4cf1 -->
  - các tham số `date_from`, `date_to`, `group_ids`, `user_ids`, `course_ids`, `course_category_ids`, `class_ids`, `drill`;
  - mảng nối bằng `,`, ngày dạng `YYYY-MM-DD`;
  - có `clear()` giữ path.

  Kiểm: chọn bộ lọc, tải lại trang, bộ lọc còn nguyên; Clear filters xoá hết tham số lọc.
- [x] 2.3 Viết `ReportFilterBar`: <!-- comet-task:9ad70083-f6b2-4313-ad22-afe779165b29 -->
  - `RangeDateTimePicker` với `disabledDate` chặn ngày sau hôm nay; chỉ một ngày thì nhắc, ngày đầu sau ngày cuối thì báo lỗi và giữ bộ lọc cũ;
  - 5 ô chọn nhiều có tìm, lấy giá trị từ `getFilterOptions`; ô Group hiện đường dẫn;
  - nút Clear filters.

  Kiểm: thử đủ ba scenario của "Kiểm khoảng ngày" và scenario "Bộ lọc nhiều giá trị" trong spec `report-shell`.
- [x] 2.4 Viết `ReportShell`: <!-- comet-task:f9e8b4cb-a7d8-4c5e-b838-d8321ba70b6a -->
  - `PageLayouts`, breadcrumb, "Updated at" từ `as_of`, nút Export Excel ở trạng thái chưa hoạt động;
  - ghi chú khoảng ngày và số lượt bị loại;
  - màn `NO_MANAGED_BRANCH` làm mờ Export.

  Kiểm: xem với `__mock_state=no_branch` và với Date range có lượt bị loại.
- [x] 2.5 Viết `ReportBlock` (Skeleton khi tải, lỗi kèm nút Reload chỉ tải lại khối đó, rỗng theo `empty_reason` và ngoài phạm vi), `MetricTile` (tên, giá trị, `InfoTooltip` hai dòng, bấm được khi là chỉ số đếm) và `StatusStackBar`. Chỉ dùng token và lớp `StatusBadge`, không viết hex. Kiểm: <!-- comet-task:010a92a6-8338-41dc-947f-65cfa1c6c30c -->
  - xem lần lượt `__mock_state=error`, `filtered_out`, `no_data`, `out_of_scope`;
  - hook design-system không báo lỗi.
- [x] 2.6 Viết `DrillDrawer` dùng `BaseDrawer` (rộng 50%, không có footer), mở và đóng theo tham số `drill` trên URL. Bảng `Table` có `isSetSearchParams={false}` và phân trang server; tiêu đề "<Metric>: <số>"; "No due date" cho hạn học trống. Kiểm: mở drawer, tải lại trang, drawer mở lại đúng. <!-- comet-task:4336bf05-029a-458e-a6cd-c1efc83291d0 -->

## 3. [ops-fe] Lối vào, route và menu

- [x] 3.1 Tách danh sách thẻ của `ChartTypePicker` ra file riêng. Mở rộng `IChartTypeOption` cho thẻ báo cáo, thêm thẻ Organization Report hiện theo permission trong profile (`useHasPermission` với 2 khoá; `superadmin` luôn thấy); bấm thẻ thì `navigate` sang route báo cáo. Câu "chưa được cấp quyền" chỉ hiện khi không có thẻ nào. Kiểm: <!-- comet-task:c10bfcfd-b57c-4e48-bef6-df7fe13e666a -->
  - `features/dashboard/src/pages/index.tsx` vẫn dưới 300 dòng;
  - các thẻ SIS chạy như cũ;
  - thẻ mới mở `/operation-dashboard/organization-report`.
- [x] 3.2 Thêm hai route vào `features/dashboard/src/routes.tsx` và hằng route mới, bọc `withAuthComponents` và `PermissionRoute` với 2 permission Organization Report. Sửa `active` của mục Dashboard trong `useMenuData` để route con vẫn sáng menu, và (lúc build) thêm 2 khoá Org vào case quyền của menu (design mục 0.6). Kiểm: tài khoản không có quyền mở URL thì thấy trang không có quyền; menu Dashboard sáng ở cả hai route. <!-- comet-task:a62c0437-8af1-47a5-a94a-45ace11eb74e -->

## 4. [ops-fe] Organization Report: tổng quan (UPLND-590, UPLND-591)

- [x] 4.1 Viết màn tổng quan: <!-- comet-task:49d843d5-cd82-430f-bdf2-f8fb4ae2673b -->
  - khối 13 chỉ số dùng `MetricTile` và `StatusStackBar`, bố cục theo prototype;
  - ghi chú khi lọc Course, Course category hoặc Class;
  - bấm chỉ số đếm thì đặt `drill`.

  Kiểm: bốn trạng thái cộng bằng Assigned enrollments; lọc Course thì ghi chú hiện; scenario "Chỉ số đếm bấm được".
- [x] 4.2 Viết bảng so sánh nhóm: <!-- comet-task:2fe1ad34-b00f-49ce-976f-7398700e9aad -->
  - các cột theo spec, sort server qua `sort_by`/`sort_order` (mặc định theo tên tăng dần), giữ phân trang;
  - câu ghi chú dưới bảng;
  - rỗng "There are no groups in the structure yet.";
  - bấm tên nhóm thì sang chi tiết nhóm, giữ bộ lọc.

  Kiểm: các scenario của requirement "Bảng so sánh nhóm".
- [x] 4.3 Xử lý bộ lọc Group ở tổng quan: chọn đúng một nhóm thì `navigate` sang chi tiết nhóm đó; chọn nhiều thì ở lại tổng quan với `group_ids`. Kiểm: hai scenario của "Chọn nhóm ở bộ lọc Group". <!-- comet-task:22236f8b-43d8-4f07-9771-bee4e8b97973 -->

## 5. [ops-fe] Organization Report: chi tiết nhóm và đi sâu (UPLND-592, UPLND-593)

- [x] 5.1 Viết màn chi tiết nhóm: <!-- comet-task:82428d8a-0e48-4356-b3cd-da17966a266e -->
  - đường dẫn nhóm, mỗi cấp bấm được;
  - 13 chỉ số của nhóm;
  - bộ lọc Group chỉ liệt kê nhóm con;
  - Clear filters không đóng nhóm;
  - mở nhóm thì bỏ `group_ids` cũ (design mục 0.5);
  - 403 ngoài phạm vi và 404 nhóm không tồn tại thì hiện câu trong màn.

  Kiểm: các scenario của "Chi tiết một nhóm"; `__mock_state=out_of_scope` và `not_found` hiện đúng câu; `__mock_scope=branch` thì bảng so sánh chỉ có nhóm người xem quản lý trực tiếp.
- [x] 5.2 Viết bảng nhóm con (dùng lại bảng của 4.2, ẩn khi nhóm lá) và danh sách khoá của nhóm (các cột theo spec, phân trang). Kiểm: nhóm lá không có bảng nhóm con; bấm nhóm con thì đường dẫn thêm một cấp. <!-- comet-task:b852fbec-0eea-4bda-bfef-5c61deb3f12c -->
- [x] 5.3 Viết danh sách người: các cột theo spec, mặc định sắp Overdue giảm dần, sort theo cột, phân trang, ô "Search by full name" có debounce và về trang 1. Kiểm: hai scenario của "Danh sách người của nhóm". <!-- comet-task:70b0de34-7d9e-48f9-9644-151f4ae37087 -->
- [x] 5.4 Nối đi sâu của Organization Report vào `DrillDrawer`: <!-- comet-task:39b277bf-467a-4a8a-8add-f3e22f6f9ac9 -->
  - chỉ số lượt thì mỗi dòng một lượt;
  - chỉ số người thì mỗi dòng một người, cột Course gộp;
  - người không có lượt thì các cột để trống.

  Bấm họ tên ở drawer hoặc danh sách người: báo "This person doesn't have a learning profile yet." qua một hằng `PageLink` chờ LMS-F004, drawer giữ nguyên. Khi lọc ngày thì có tooltip hồ sơ. Kiểm: các scenario của "Đi sâu từ một chỉ số đếm" và "Mở hồ sơ học tập".

## 6. [ops-fe] Kiểm tra tích hợp phần Organization Report

- [x] 6.1 Build và lint cả repo: <!-- comet-task:52b82740-eb08-4db9-b95c-dc5575695e04 -->
  ```
  comet check run dashboard-sis-organization-report-ui build --local -- pnpm --dir ../ops-fe build:ops-fe
  ```
  rồi `pnpm --dir ../ops-fe typecheck:ops-fe` và `pnpm --dir ../ops-fe lint:changed`. Kiểm: cả ba exit 0; không file mới nào quá 300 dòng.
- [x] 6.2 Đi hết luồng trên trình duyệt với `VITE_REPORT_MOCK=true`: picker, tổng quan, lọc ngày, lọc nhóm, so sánh, chi tiết nhóm, nhóm con, người, khoá, drawer, các `__mock_state`. Đối chiếu với prototype `index-color.html`; ghi các chỗ khác prototype và 6 điểm GAP vào báo cáo verify. Kiểm: mọi scenario của hai delta spec quan sát được. <!-- comet-task:a6cf18af-01a5-41b3-833e-f4c66b680179 -->


## 7. [ops-fe] Sửa sau review cuối phần Organization Report

- [x] 7.1 Sửa I1 đến I5 và M1 đến M4 của review tích hợp cuối (`ops-fe/.superpowers/sdd/2026-11-26-dashboard-sis-organization-report-ui/final-review.md`) ở commit `c3ca17fe7`. Kiểm: review lại theo phạm vi đợt sửa cho kết quả Clean (`fix-wave-review.md`); build, typecheck, lint và đi màn lại như 6.1, 6.2 (`docs/superpowers/reports/2026-11-27-dashboard-sis-organization-report-ui-verify.md`). <!-- comet-task:6fc13466-09a8-40a8-a650-5ed5a90bfd02 -->

## 8. [ops-fe] Kiểu dữ liệu và hợp đồng Training

- [x] 8.1 Thêm enum chép theo Backend `DashboardTrainingDrilldownMetric`, `DashboardCourseTab`, `DashboardTestStudentGroup`, `DashboardSectionMetric`, `DashboardQuestionResult`, hằng `QuestionKind` và các kiểu response Training của U4, U13, U14 (design mục 6) vào `libs/core/src/types/dashboard/training.ts` (tách `training-analytics.ts` nếu vượt 300 dòng), mỗi kiểu đánh `TODO(be-contract)`; ô bài kiểm tra có đủ 4 tình huống của BR7.4 và `PASSED`/`FAILED`/`NA`; `topics` của dòng câu là mảng. Kiểm: `typecheck:ops-fe` qua. <!-- comet-task:1c533dcb-7466-46f0-8fc3-ac0bbc2babcf -->
- [x] 8.2 Thêm 15 method Training (8 U4, 5 U13, 2 U14) vào `IDashboardReportAPI` và `course_id?` cho `getFilterOptions`; viết đường dẫn thật trong `apps/ops-fe/src/apis/dashboard-report/DashboardReportAPI.ts` theo BEd:469-483; chỗ lệch hợp đồng (drilldown không `course_id`, `filter-options` có `course_id`, `All` của bài không gửi `group`, câu hỏi gửi đúng một trong `result`, `answer_id`, `blank_only`) đánh `TODO(be-contract)` trỏ design mục 19. Kiểm: `typecheck:ops-fe` qua; đọc diff thấy path và tên query khớp BEd. <!-- comet-task:40da192b-409a-43a4-99ec-f3d4951a3884 -->
- [x] 8.3 Thêm các nhánh `training*` vào `reportKeys` và viết `report/hooks/useTrainingQueries.ts`, `useTrainingAnalyticsQueries.ts`, `useTrainingQuestionQueries.ts` (mỗi khối một query, `retry: reportRetry`, `keepPreviousData` chỉ khi đổi trang hoặc sort). Kiểm: `typecheck:ops-fe` qua; `useReportQueries.ts` của Org không đổi. <!-- comet-task:a00a4178-9276-4acc-935d-2cf4f137cf12 -->

## 9. [ops-fe] Dữ liệu giả Training: khoá, lớp, bài, lần nộp

- [x] 9.1 Mở rộng seed theo design mục 8 (U4): gán lớp cho lượt chưa có lớp, danh mục cho mọi khoá, 2 đến 3 lớp mỗi khoá, bài theo BR0.27 (một khoá chỉ có Quiz, một bài chấm tay, một bài không có ngưỡng), danh sách lần nộp mỗi lượt × bài; sinh có hạt cố định. Kiểm: chạy lại script invariant của Org, 13 chỉ số tổng quan Org không đổi so với trước khi sửa seed. <!-- comet-task:0b41bd78-68e6-48e5-b42d-b8ddc32b3a03 -->
- [x] 9.2 Viết hàm tổng hợp ở `report/mock/training/`: khối màn gộp (có Test pass rate), bảng theo nhóm theo lượt, danh sách khoá (tìm, sort, trang), chi tiết khoá, bảng theo lớp, theo nhóm, chi tiết lớp với `cells[]` (lần cao nhất, cùng điểm lấy lần sau cùng, hàm `countedAttempt` dùng chung), Test pass rate theo BR11.1, BR11.2, đi sâu theo metric và `course_id`/`class_id`/`group_id` tuỳ chọn, `filter-options` cho `TRAINING` (danh mục chỉ khi có lượt, Class theo `course_id`). Dùng lại `filterLines`, `sortAndPage`, `isGroupInScope`. Kiểm bằng script `node`/`tsx`: bốn trạng thái cộng bằng tổng ở mọi màn; cột đếm bảng theo lớp cộng bằng số của khoá; số dòng đi sâu bằng con số; chờ chấm và chưa làm không vào mẫu số pass rate; mẫu 0 là `null`; tái hiện AC22.1 (75.0%) và AC11.x trên khoá mẫu. <!-- comet-task:0b055268-9097-410a-b56d-8373723b5374 -->
- [x] 9.3 Viết `apps/ops-fe/src/apis/dashboard-report/DashboardReportTrainingMock.ts` và uỷ quyền từ `DashboardReportMockAPI`: `delay()`, `__mock_state`, `__mock_scope`, thêm `__mock_cross=off` cho cờ `can_view_*`; `not_found` dùng `404|650007`; `getAccess` thêm phần tử `TRAINING`. Kiểm: `typecheck:ops-fe` qua; `DashboardReportMockAPI.ts` dưới 300 dòng; màn Org vẫn chạy với cờ mock bật. <!-- comet-task:a60a4e88-4ce4-4310-8162-ed3009bb1627 -->

## 10. [ops-fe] Dữ liệu giả theo bài, phần và câu hỏi

- [x] 10.1 Mở rộng seed theo design mục 8 (U13): `question_type`, `max_score`, trạng thái chấm của lần nộp, phần `PART` theo khoá (một khoá không có phần, một khoá có Final Test ngoài phần, một phần thêm sau khi đã có người hoàn thành khoá), trạng thái lượt × phần nhất quán; giả định Q10, Q11, Q13 đánh `TODO(Qn)`. Viết `report/mock/training/tests.ts` (bảng theo bài, ba nhóm, điểm, Pass rate, Average attempts, `score_distribution[10]`, học viên theo `group` hoặc `score_bucket`, bài không thuộc khoá `404|650007`, giữ mọi bài khi lọc) và `sections.ts` (bảng theo phần, Stopped here, hai dòng cuối, học viên theo `section_id`, `metric`). Kiểm bằng script: ba nhóm cộng bằng số học viên khớp; tổng phân bố bằng số người có điểm cuối; ba số mỗi phần cộng bằng số học viên khớp; tổng Stopped here và hai dòng cuối bằng số chưa hoàn thành khoá; số dòng học viên bằng con số; tái hiện AC18.1-AC18.3, AC19.1, AC19.2; invariant Org và U4 không đổi. <!-- comet-task:93c36f8c-14d8-4232-b545-60f04b731b9a -->
- [x] 10.2 Viết seed câu ở `report/mock/training/questions/` (U14): câu mỗi bài (đủ loại, chủ đề 0/1/2, một câu `is_edited`), câu trả lời cho mọi câu của mỗi lần nộp, bài dựng theo AC20 (An, Bình, Chi, Dũng, Em, Phương, Giang; C1 đến C7; Chi, Dũng thuộc nhóm A; An, Bình ghi danh tháng 10/2026; C2 hai chủ đề) trong khoá và nhóm riêng; hàm tổng hợp bảng câu, bảng chủ đề (chỉ câu trắc nghiệm, câu nhiều chủ đề tính vào mỗi chủ đề, "No topic" cuối, tăng dần), học viên theo `result`/`answer_id`/`blank_only`. Kiểm bằng script: bài AC20 cho đúng số AC20.1 đến AC20.6 (C1 5/3/1/1/60.0%; B3 A1 C0 D0 Blank1; Bán hàng 50.0%, Sản phẩm 40.0%; C5 Avg 8.0/10, Pending 1; nhóm A C1 2 người 0.0%; tháng 10 C1 2 người 100.0%) và invariant của spec "Dữ liệu giả của bảng theo câu hỏi nhất quán"; ghi số Org mới vào ghi chú task nếu đổi. <!-- comet-task:a6f32aad-5e5d-47cf-a909-579164f99e78 -->
- [x] 10.3 Viết `DashboardReportTrainingAnalyticsMock.ts`, `DashboardReportQuestionMock.ts` và uỷ quyền từ `DashboardReportMockAPI` (`delay()`, `__mock_state`, `__mock_scope`; `result` không hợp loại câu trả 422). Kiểm: `typecheck:ops-fe` qua; mọi file mock dưới 300 dòng. <!-- comet-task:1707de3e-6547-4990-8b03-4e76de91aaf9 -->

## 11. [ops-fe] Tổng quát hoá phần dùng chung

- [x] 11.1 Tổng quát `MetricDef` (generic key, `format`, đơn vị mới), `MetricTile` (bỏ `RATE_KEYS`), tách `MetricGrid` generic khỏi phần riêng Org; `StatusStackBar` prop `ariaLabel`; `ReportBlock` prop `notFoundText`; chuyển `ProfileLink` sang `report/shared/`; thêm `UNIT_LINE` cho các đơn vị mới (design mục 7). Kiểm: tổng quan và chi tiết nhóm Org hiện y như trước (13 ô, tooltip, drill); scenario "Tooltip chỉ số" của `report-shell`. <!-- comet-task:89a625a2-73ef-47b0-8f8e-c9abef85dac1 -->
- [x] 11.2 `ReportFilterBar` thêm prop `fields` (mặc định đủ 5) và `courseId` cho ô Class; `useReportFilters` nhận danh sách khoá lọc được phép và danh sách giá trị drill hợp lệ theo báo cáo và `drill_type`, thêm `tab`, `drill_type`, `drill_course`, `drill_class`, `drill_group`, `drill_quiz`, `drill_bucket`, `drill_section`, `drill_question`, `drill_answer`, `drill_n`, `test_status`, và helper bỏ tham số khi vào màn có đối tượng cố định (design mục 3, 4). Kiểm: Org vẫn đủ 5 ô, drill Org vẫn mở lại sau khi tải trang. <!-- comet-task:8eab29dc-399a-4565-a087-5f7571ff62ad -->
- [x] 11.3 `DrillDrawer` thêm prop tuỳ chọn `filter` (`BaseSelect`) và dòng "<ctx> · N rows"; Org không truyền. Kiểm: drawer Org không đổi; `typecheck:ops-fe` qua. <!-- comet-task:b974d68f-96a1-435f-8627-72369c6aebca -->
- [x] 11.4 Dựng giao diện theo prototype bản màu (design mục 22) và sửa lại các màn Org đã làm: `ReportFilterCard` (card lọc: lưới ô lọc, Clear filters, Search, nút Filter trên mobile, Export Excel `ButtonIconPrimary` `file-down` vẫn mờ kèm tooltip tới nhóm 23, dòng Updated at có biểu tượng, ghi chú dạng callout), `ReportCard` và `ReportBlock` có `title`/`subtitle`/`extra` bọc mọi khối trong card trắng, `MetricTile` có ô biểu tượng tô theo `KPI_ICON` và thanh `report-meter` cho ô %, `StatusBlock` theo thứ tự Completed, In progress, Not started (`cancel`), Overdue, `renderRateBar` thanh 72×6 theo màu cột, card đầu nhóm ở chi tiết nhóm, chân drawer có Close; bộ lọc chỉ áp khi bấm Search (giá trị chờ áp cục bộ, `applyFilters` ghi URL một lần), Clear filters đặt lại cả giá trị chờ và URL. Kiểm: tổng quan Org và chi tiết nhóm Sales đặt cạnh ảnh chụp prototype bản màu ở 1440px và 375px, khớp bố cục, card, nút, ô chỉ số, khối trạng thái, bảng (ảnh hai bên trong báo cáo task); chọn ô lọc không đổi URL và số liệu cho tới khi bấm Search; ngày thiếu một đầu hoặc from > to bấm Search thì báo câu PRD và giữ bộ lọc cũ; chọn đúng một nhóm rồi Search mở chi tiết nhóm; Clear filters xoá tham số lọc và `drill*`, giữ `__mock_*`, `chart`; dưới 768px lưới lọc ẩn tới khi bấm Filter và nút Export chỉ còn biểu tượng; RF1 (13 ô, tooltip, drill Org mở lại sau tải trang); `typecheck:ops-fe` không thêm lỗi, lint qua; `grep -rEn --include='*.tsx' --include='*.scss' "#[0-9a-fA-F]{3,8}\b|rgba?\(|hsla?\(" features/dashboard/src/report` 0 kết quả. <!-- comet-task:9b21af93-3380-47c9-8109-8c4eec7d4158 -->

## 12. [ops-fe] Lối vào, route và menu của Training Report

- [x] 12.1 `reportOptions.ts` thêm thẻ Training Report ngay sau thẻ Organization Report và hàm chọn thẻ theo quyền từng loại; `pages/index.tsx` dùng hàm đó và `navigate` theo thẻ. Kiểm: `pages/index.tsx` dưới 300 dòng; scenario của "Lối vào Training Report theo quyền"; scenario "Thẻ SIS không đổi". <!-- comet-task:689ac547-8d1f-4a7d-b0a6-318c6f1447f0 -->
- [x] 12.2 Thêm `TRAINING_REPORT_ROUTES`, `trainingCoursePath`, `trainingClassPath`, `trainingTestPath`, `trainingQuestionsPath` và năm route (gộp, khoá, lớp, bài, câu hỏi) trong `features/dashboard/src/routes.tsx` với `withAuthComponents` và `PermissionRoute` Training; thêm `pageLink`. Route bài và câu hỏi tạm hiện trang rỗng tới nhóm 19, 21. Kiểm: tài khoản không có quyền Training mở thẳng năm URL thấy trang không có quyền. <!-- comet-task:14b8852b-2fbb-4950-a957-60e078800d4b -->
- [x] 12.3 Thêm `allowRenderViewTrainingReportAll/Branch` vào `apps/ops-fe/src/constants/sidebar.ts` và điều kiện `ID_SIDE_BAR.DASHBOARD` trong `libs/hooks/src/permission/useMenuData.tsx`. Kiểm: tài khoản chỉ có `gr_view_training_report_branch` thấy menu Dashboard và mục đó sáng ở mọi route Training. <!-- comet-task:4342413c-70c2-4caa-bdc1-928a3f3f7111 -->

## 13. [ops-fe] Form vai: quyền xem báo cáo và phạm vi dữ liệu

- [x] 13.1 Tách `features/role/src/components/roles/add-role/AddRole.tsx` (317 dòng) trước khi thêm: chuyển `renderCollapseItems` sang `RolePermissionGroups.tsx`, phần nạp danh mục quyền và giá trị ban đầu sang `useRolePermissionCatalog.ts`; lọc bốn key báo cáo (`TITLE_DASHBOARD_REPORT_GR`) khỏi danh mục trước khi đánh index nhóm, bỏ nhóm rỗng sau khi lọc. Kiểm: `AddRole.tsx` dưới 300 dòng; form tạo, sửa vai hiện và lưu y như trước với vai không có quyền báo cáo; `typecheck:ops-fe` qua. <!-- comet-task:8718b014-b3c4-47f4-882d-f105b71adc83 -->
- [x] 13.2 Thêm `DASHBOARD_REPORT_PERMISSION_PAIRS` (loại → `{all, branch}`) cạnh `TITLE_DASHBOARD_REPORT_GR` ở `libs/core/src/constants/permission.ts`; viết hàm thuần `toReportRows(keys)`, `toReportKeys(rows)` ở `features/role/src/utils/dashboardReportPermissions.ts` và nhãn ở `features/role/src/constants/dashboardReportLabels.ts` (design mục 20). Kiểm bằng script `node`/`tsx`: có cả `_all` và `_branch` thì ra Entire company; hàng tắt không ra key; mỗi hàng bật ra đúng một key. <!-- comet-task:f123b4cf-de7f-418d-8bda-b433ae571a99 -->
- [x] 13.3 Thêm `getRoleReportPermissions`, `roleReportPayloadKeys`, `saveRoleReportPermissions` vào `IDashboardReportAPI`: `DashboardReportAPI` đọc từ `role.permissions`, trả nguyên key, không làm gì khi lưu; mock lưu theo mã vai trong biến module và ghi `GRANT`, `REVOKE`, `CHANGE_SCOPE` vào kho nhật ký giả `report/mock/audit/store.ts` (tạo ở đây, nhóm 25 dùng). Kiểm: `typecheck:ops-fe` qua; scenario "Lưu rồi mở lại form" sau 13.4. <!-- comet-task:e7398dfc-fd4e-4a03-bed9-9b1a398c3bc6 -->
- [x] 13.4 Viết `DashboardReportPermissionSection` (khối `Collapse` như các nhóm quyền, mỗi hàng `HookFormSwitch` + `HookFormRadioGroup` Data scope + `InfoTooltip`; vai `superadmin` khoá bật, Entire company) và nối vào `AddRole`: trường form `report`, zod `superRefine` báo "Select a data scope for every enabled dashboard permission.", nút Save mờ kèm tooltip "Select a data scope for this permission." (qua `disabled`, `customPrimaryButton` của `CreateEditLayout`), `onSubmit` thêm `roleReportPayloadKeys(...)` (bỏ với `superadmin`), lưu xong gọi `saveRoleReportPermissions`. Kiểm: các scenario hiển thị, khoá `superadmin`, nút Save mờ và "Lưu rồi mở lại form" của spec `report-access` với cờ mock bật; hai scenario xem payload ("Gán một loại kèm phạm vi", "Đổi phạm vi và gỡ quyền") kiểm với cờ tắt bằng payload ở tab Network có đúng key `_all`/`_branch`; scenario "Backend từ chối hai phạm vi" ghi là kiểm khi nối API. <!-- comet-task:01c569d8-8f46-482f-ba03-c31e29db32cd -->

## 14. [ops-fe] Drawer đi sâu của Training

- [x] 14.1 Viết `report/training/TrainingDrillDrawer.tsx` trên `DrillDrawer`: đọc `drill*`, bộ lọc chọn một All và bốn trạng thái (không có khi `BEHIND`), cột Full name, Group, Course (chỉ màn gộp), Class, Status + badge Behind schedule (`StatusBadge`), Progress (`RateBar`), Due date ("No due date"), `ProfileLink`; tiêu đề "<đối tượng> · <Metric>: <drill_n>". Kiểm: các scenario của "Bộ lọc chọn một trong drawer" và "Tải lại khi đang mở drawer" quan sát được sau nhóm 15, 16. <!-- comet-task:8295d289-7da7-4053-8ced-ebddf451f84d -->
- [x] 14.2 Viết `TestDrillDrawer`, `SectionDrillDrawer` (bộ lọc theo design mục 4; không có bộ lọc với khoảng điểm, `STOPPED` và hai dòng cuối; cột theo spec `training-test-report`) và `TrainingDrillHost` chọn drawer theo `drill_type`. Kiểm: `typecheck:ops-fe` qua; scenario của "Đi sâu theo bài kiểm tra" và "Đi sâu theo phần" quan sát được sau nhóm 19, 20. <!-- comet-task:15189c97-a4e2-46df-ab62-6cfd3516edc9 -->

## 15. [ops-fe] Màn gộp mọi khoá

- [x] 15.1 Viết trang màn gộp trong `ReportShell`: breadcrumb, `ReportFilterBar` đủ 5 ô, khối chỉ số theo spec "Khối chỉ số của màn gộp mọi khoá" (có Test pass rate), bấm số trạng thái và Behind schedule mở `TrainingDrillDrawer` không có `drill_course`. Kiểm: scenario của requirement đó, "Đi sâu từ màn gộp", "Gộp tỷ lệ của nhiều khoá"; `__mock_scope=branch`; `__mock_state=no_branch|filtered_out|no_data|error`. <!-- comet-task:b4a16f80-8881-4a32-a952-c02778fc40d5 -->
- [x] 15.2 Viết bảng theo nhóm của màn gộp (cột, sort server, trang, ghi chú, số đếm bấm được). Kiểm: scenario "Đếm theo lượt" và "Phạm vi nhánh chỉ có nhóm quản lý". <!-- comet-task:8f9fbc03-891e-4344-8886-f424eee49dfc -->
- [x] 15.3 Viết danh sách khoá 9 cột với mảng định nghĩa cột tách riêng (cột Test pass rate sắp được, "No data"), ô "Search by course name" có debounce về trang 1, Overdue và Behind schedule mở drawer với `drill_course`, bấm tên khoá sang chi tiết khoá và bỏ `course_ids`, `course_category_ids`. Kiểm: scenario của "Danh sách khoá của màn gộp", "Bộ lọc và ô tìm ở màn gộp", "Sắp theo tỷ lệ đạt", "Mở một khoá từ màn gộp đang lọc khoá". <!-- comet-task:29aa14c6-e760-442a-8ce1-44e25e4608fb -->

## 16. [ops-fe] Chi tiết một khoá

- [x] 16.1 Viết trang chi tiết khoá: đầu màn tên khoá và danh mục, `ReportFilterBar` với Date range, Group, Person, Class (theo khoá), khối chỉ số theo spec (có Test pass rate, tooltip BR11.1), số trạng thái mở drawer; 403/404 hiện câu trong màn (`notFoundText` của khoá). Kiểm: scenario của "Khối chỉ số của chi tiết một khoá"; `__mock_state=out_of_scope|not_found`; "Ô Class ở chi tiết khoá". <!-- comet-task:00f84717-2e9b-4a86-8a7f-cfe76376d09a -->
- [x] 16.2 Viết `COURSE_TABS` với `BaseTabs` (By class, By group), tab trên URL, mỗi tab chỉ tải khi mở, khối chỉ số không tải lại khi đổi tab. Kiểm: scenario "Đổi tab", "Giá trị tab không hợp lệ". <!-- comet-task:24f6154e-21d9-4e29-9f47-4a2ae16990d8 -->
- [x] 16.3 Viết bảng By class (cột theo spec, mặc định theo tên lớp, sort server, số đếm mở drawer với `drill_class`, bấm tên lớp sang chi tiết lớp giữ bộ lọc, bỏ `class_ids`) và By group (cột, ghi chú, số đếm mở drawer với `drill_group`). Kiểm: scenario của "Bảng theo lớp của khoá", "Bảng theo nhóm của khoá", "Đi sâu từ một lớp", "Đóng drawer giữ tab". <!-- comet-task:182247b5-63da-4e36-8ac2-0c05b220fd33 -->

## 17. [ops-fe] Chi tiết một lớp

- [x] 17.1 Viết `AssessmentCell` (điểm + Passed/Failed/N/A qua `StatusBadge`, "Not attempted", "Pending grading", không hiện 0 thay chưa làm). Kiểm: scenario của "Ô kết quả bài kiểm tra" trên dữ liệu mock có đủ tình huống. <!-- comet-task:6f85e926-60ac-4e10-a0ff-390eb4521f28 -->
- [x] 17.2 Viết trang chi tiết lớp: breadcrumb tới khoá (về đúng tab), `ReportFilterBar` với Date range, Group, Person, khối chỉ số chỉ có Test pass rate, danh sách học viên (mỗi bài một cột, tooltip ngưỡng ở tiêu đề cột bài, mặc định theo họ tên, phân trang, `ProfileLink`); lớp không thuộc `:courseId` hoặc không tồn tại thì hiện câu không tìm thấy lớp. Kiểm: scenario của "Chi tiết một lớp", "Tỷ lệ của lớp", "Lớp không tồn tại", và ba scenario của "Tỷ lệ đạt chỉ tính kết quả hợp lệ" (66.7%, 69.2%, 50.0%) trên màn. <!-- comet-task:dd92bf7b-81b9-457e-b727-98ee4462453f -->

## 18. [ops-fe] Liên kết chéo Organization Report ↔ Training Report

- [x] 18.1 Viết helper tạo đường dẫn chéo (chép query, bỏ `drill*`, `tab`, `act_*` và ô bị ẩn ở màn đích, đặt `group_ids` hoặc `course_ids`; sang chi tiết nhóm Org thì nhóm nằm trên path, không đặt `group_ids`) và điều kiện hiện (cờ phản hồi và quyền profile, design mục 9). Ở Training: liên kết "Groups and people assigned to this course" trên chi tiết khoá, tên nhóm ở hai bảng theo nhóm sang chi tiết nhóm Org. Kiểm: scenario của "Liên kết sang Organization Report"; `__mock_cross=off` thì không có liên kết. <!-- comet-task:87b9fd62-7da3-4517-8e9c-eef0b493d63d -->
- [x] 18.2 Ở Organization Report: liên kết "Courses and classes in Training Report" trên chi tiết nhóm và tên khoá ở `GroupCoursesTable` sang chi tiết khoá Training với `group_ids`; bỏ ghi chú "chưa có link sang Training Report". Kiểm: scenario của "Liên kết sang Training Report" trong spec `organization-report`; người chỉ có quyền Org không thấy liên kết. <!-- comet-task:fee95dad-1562-41f6-a0b8-fcd73d1a92d0 -->

## 19. [ops-fe] Tab By test và màn chi tiết bài

- [x] 19.1 Thêm phần tử `tests` vào `COURSE_TABS` và viết `CourseTestTable` (cột theo spec, "N/A"/"No data", cột Type có "Manual grading", "Not graded", ghi chú Quiz trong Video và Case Study, sort server, phân trang, ba số đếm mở drawer bài, tên bài và View details mở màn bài giữ bộ lọc). Kiểm: scenario của "Bảng theo bài kiểm tra", "Ba nhóm học viên của một bài", "Điểm, tỷ lệ đạt và số lần làm của một bài", "Lọc ngày ghi danh giữ mọi bài và mọi phần" (By test). <!-- comet-task:2a5c4e79-cbd8-4fc9-a18d-e2bd93f70bb5 -->
- [x] 19.2 Viết `ScoreDistribution` trên `recharts` (màu token, `onClick` cột và hàng 10 số bấm được bằng `drillProps`, "N/A" khi bài không chấm điểm, "No data" khi chưa ai có điểm cuối). Kiểm: scenario của "Phân bố điểm của một bài"; hook design-system không báo màu cứng; Enter trên hàng số mở drawer. <!-- comet-task:b7946d53-f369-4061-9e4f-41e3daa64903 -->
- [x] 19.3 Viết `TestDetailPage`: breadcrumb tới khoá về `?tab=tests`, `ReportFilterBar` như chi tiết khoá, đầu màn bài (component dùng chung để màn câu hỏi dùng lại), khối kết quả (`MetricGrid` + `TEST_RESULT_METRICS`), `ScoreDistribution`, `TestStudentTable` với bộ lọc `test_status`, `TEST_DETAIL_BLOCKS`, `notFoundText` của bài. Kiểm: scenario của "Màn chi tiết một bài", "Danh sách học viên của một bài", "Bài không mở được", "Quay lại từ chi tiết bài"; `__mock_state=not_found|out_of_scope|error`; `__mock_scope=branch`. <!-- comet-task:f12a8e31-b869-481d-a9ae-c11f2336d34f -->

## 20. [ops-fe] Tab By section

- [x] 20.1 Thêm phần tử `sections` vào `COURSE_TABS` và viết `CourseSectionTable` (cột theo spec, không sort, không trang, hai dòng cuối chỉ có Stopped here, ghi chú PRD, số đếm và Stopped here mở drawer phần, "This course has no sections." khi khoá không có phần). Kiểm: scenario của "Bảng theo phần của khoá", "Điểm dừng và hai dòng cuối của bảng theo phần", "Khoá không có phần", "Lọc ngày ở By section", "Đi sâu theo phần"; scenario "Thứ tự tab" của `training-report` (bốn tab). <!-- comet-task:e886436c-b68f-4c51-a874-c2bd820e82b9 -->

## 21. [ops-fe] Màn theo câu hỏi: lối vào, bảng câu, phân bố đáp án

- [x] 21.1 Viết `TestQuestionsPage` dưới route `questions`: đầu màn bài dùng chung của 19.3, breadcrumb `... / <Test> / View by question`, `ReportFilterBar` với Date range, Group, Person, Class (theo khoá), `ReportBlock` với câu không tìm thấy bài; đặt liên kết "View by question" ở cột hành động của tab By test và ở card kết quả của màn bài (giữ query, bỏ `drill*`, `tab`). Kiểm: scenario của "Lối vào bảng theo câu hỏi", "Quyền và bộ lọc của màn theo câu hỏi", "Bài không mở được ở bảng theo câu hỏi"; `__mock_state=out_of_scope|no_branch|error`. <!-- comet-task:9e5b7b3f-9f9b-4d61-81fe-b7ac61d4d952 -->
- [x] 21.2 Viết `QuestionTable` trên `Table` (`isSetSearchParams={false}`, `useTablePaging`): `QuestionCell` (rút gọn bằng `Tooltip`, ghi chú câu đã sửa), cột Topic nối tên hoặc "No topic", `CorrectRateCell` (`RateBar`; "Avg x / max" + "Pending grading n"; "Not graded"), Correct/Incorrect "N/A" cho tự luận, sort chỉ ở Correct rate, `InfoTooltip`. Kiểm: scenario của "Bảng theo câu hỏi", "Sắp xếp và cách hiện của bảng theo câu hỏi", "Lần được tính và tỷ lệ đúng", "Câu tự luận ở bảng theo câu hỏi", "Câu đã sửa và lọc ngày ở bảng theo câu hỏi" trên bài AC20. <!-- comet-task:70695aba-c926-4aaa-bcf6-49d3fb0c0821 -->
- [x] 21.3 Viết `AnswerDistribution` và nối qua `expandable` (`rowExpandable` chỉ Đúng/Sai, Một lựa chọn, Nhiều lựa chọn): `StatusBadge` đánh dấu đúng, thanh antd `Progress` không hex, số là nút đi sâu (kể cả 0), hàng Blank, chú thích câu Nhiều lựa chọn. Kiểm: scenario "Phân bố của C1", "Câu không có phân bố"; bấm được bằng phím. <!-- comet-task:b4726471-4aed-4df9-8a47-85d4603850ce -->

## 22. [ops-fe] Bảng theo chủ đề và drawer của câu hỏi

- [x] 22.1 Viết `TopicTable` từ `topics[]` của phản hồi (không phân trang, "No topic" cuối, ghi chú) và ghép `QuestionReportBlock`. Kiểm: scenario "Câu thuộc hai chủ đề", "Câu tự luận không vào bảng chủ đề", "Thứ tự chủ đề"; đổi trang bảng câu thì bảng chủ đề không đổi. <!-- comet-task:49ea57c0-91a5-4a29-b2fb-6e7a050cce4f -->
- [x] 22.2 Thêm cấu hình câu hỏi vào `TrainingDrillHost` (`drill_type=question`, `drill_question`, `drill`, `drill_answer`, `drill_n`): bộ lọc Result theo loại câu, không có bộ lọc khi `drill_answer`; tiêu đề theo câu và lựa chọn; cột Full name, Group, Class, `SelectedAnswerCell`, Result (`StatusBadge`); nối từ nội dung câu, Learners with this question, Correct, Incorrect, Blank, Pending grading (số 0 không bấm) và từ `AnswerDistribution`. Kiểm: scenario của "Đi sâu từ một câu", "Đi sâu từ một đáp án", "Drawer học viên của câu hỏi", "Đáp án đã chọn trong drawer", "Kết quả trong drawer", "Quản lý phạm vi nhánh". <!-- comet-task:4d1b2264-0f5f-4701-8214-06265684e070 -->

## 23. [ops-fe] Xuất Excel

- [x] 23.1 Thêm `DashboardExportScreen` và `IExportData` vào `libs/core/src/types/dashboard/export.ts`, `getExportData(query, signal)` vào `IDashboardReportAPI` và `DashboardReportAPI` (`GET /reports/export-data`, truyền `signal`), các tham số thiếu trong DTO Backend đánh `TODO(be-contract)` (design mục 19 câu 11). Kiểm: `typecheck:ops-fe` qua. <!-- comet-task:d85c1cc5-9ce8-471e-a9ba-f133e28978f2 -->
- [x] 23.2 Viết mock `export-data` ở `report/mock/export/` và `DashboardReportExportMock.ts`: với mỗi `screen` gọi lại hàm tổng hợp của màn với `page_size` không giới hạn, đổi sang tên cột và giá trị tiếng Việt bằng `labelsVi.ts`, phần đầu đủ mục của spec "Nội dung file xuất"; giới hạn giả 50.000 dòng; `__mock_export=error|too_large|slow`. Kiểm bằng script: số dòng mỗi `sections[]` bằng `total` của API màn tương ứng với cùng bộ lọc; ô chưa làm, chờ chấm, mẫu 0 ra "Chưa làm", "Chờ chấm", "Không có dữ liệu". <!-- comet-task:93e51f74-7752-4923-a505-12bd3f012a9a -->
- [x] 23.3 Viết `report/export/workbook.ts` (`buildWorkbook`, `exportFileName`, `exceljs` nạp bằng `import()` động), `ExportWaitModal` (`BaseModal`, câu chờ, `ButtonSecondary` Cancel) và `ExportButton` (tooltip, mờ theo trạng thái khối, `AbortController`, chặn bấm lại, toast lỗi và câu vượt giới hạn). Kiểm: scenario của "Màn chờ xuất huỷ được", "Tên file xuất", "Lỗi xuất và vượt giới hạn dòng" với `__mock_export`; mở file tải về bằng Excel hoặc LibreOffice thấy phần đầu rồi các bảng. <!-- comet-task:422a8a3e-2b2f-40bd-b583-6e8c676b37bf -->
- [x] 23.4 Gắn `exportRequest` cho mọi màn, tab và drawer theo bảng ánh xạ ở design mục 12: thay nút disabled trong `ReportShell`, thêm nút vào dòng "<ctx> · N rows" của `DrillDrawer` (drawer không có chân), truyền tab, ô tìm và bộ lọc chọn một. Kiểm: scenario của "Nút Export Excel ở mọi màn, tab và drawer", "Xuất ngay theo đúng phần đang xem", "Nội dung file xuất", "Dữ liệu xuất giả nhất quán với màn"; đi lần lượt mọi màn và drawer của Org và Training, mỗi chỗ xuất được một file. <!-- comet-task:4e624801-6e0a-4df3-ab30-eb41708d346e -->

## 24. [ops-fe] Lịch gửi báo cáo

- [x] 24.1 Thêm enum và kiểu lịch vào `libs/core/src/types/dashboard/schedule.ts`, 4 method vào `IDashboardReportAPI` và `DashboardReportAPI` (BEd:485-488), mock `DashboardReportScheduleMock.ts` với 4 lịch mẫu lưu trong biến module và `__mock_schedule=save_error`, hook `useScheduleQueries.ts` (mutation rồi `invalidateQueries`). Kiểm: `typecheck:ops-fe` qua; scenario "Lịch vừa lưu còn sau khi chuyển màn". <!-- comet-task:55cbd56f-6e78-4e3e-b041-98c361a4da16 -->
- [x] 24.2 Thêm `SCHEDULE_ROUTES` và route `/operation-dashboard/schedules` với `PermissionRoute [VIEW_ORG_ALL, VIEW_TRAINING_ALL]`; `ReportShell` nhận `scheduleType` và hiện nút "Schedule report", liên kết "Scheduled reports" khi `can_manage_schedules` của loại đó; truyền ở tổng quan Org và màn gộp Training. Kiểm: scenario của "Quyền đặt và quản lý lịch gửi" và "Nút đặt lịch trên màn báo cáo" với `__mock_scope=branch` và tài khoản chỉ có `_branch`. <!-- comet-task:9722c745-ebaf-4d63-a2eb-2a8304b9690c -->
- [x] 24.3 Viết `ScheduleFormModal` (react-hook-form + zod, các wrapper `HookForm*` của design mục 13, nhóm hiện đường dẫn và không có nhóm lưu trữ, đổi Frequency đặt lại Send day, ghi chú ngày 29-31, hộp Recipients, Status chỉ khi sửa, Save mờ khi chưa có nhóm, lưu lỗi giữ form, tạo xong chuyển sang `/operation-dashboard/schedules` theo design mục 13). Kiểm: scenario của "Form đặt và sửa lịch gửi", "Ngày gửi theo nhịp", "Lưu lịch gửi". <!-- comet-task:f35b1326-6f13-431d-af86-5309a9b186b2 -->
- [x] 24.4 Viết `ScheduleListPage` (`Table`, cột theo spec, nhóm lưu trữ, người đặt bị khoá, antd `Switch` gọi `updateSchedule` không lạc quan, `BaseActionCellV2` Edit/Delete, `ConfirmModal` xoá, câu rỗng `TODO(copy)`). Kiểm: scenario của "Danh sách lịch gửi", "Bật, tắt và xoá lịch gửi". <!-- comet-task:726d0838-ed0d-4c41-bdea-fdba7e1e7ba4 -->

## 25. [ops-fe] Nhật ký thao tác

- [x] 25.1 Thêm `DashboardLogAction` (chép theo Backend) và kiểu `IAuditLogRow` với `target` có cấu trúc theo việc vào `libs/core/src/types/dashboard/audit.ts` (`TODO(be-contract)`), `getAuditLogs({page, page_size})` vào `IDashboardReportAPI` và `DashboardReportAPI` (`GET /reports/audit-logs`); mock đọc kho của 13.3 với khoảng 40 dòng mẫu trong 12 tháng gần nhất đủ mười việc (có dòng System, dòng xuất có bộ lọc dài), `__mock_state=no_data|error`; mock lịch gửi (nhóm 24) và mock `export-data` (nhóm 23) ghi thêm dòng vào kho; hook `useAuditLogQueries.ts`. Kiểm: `typecheck:ops-fe` qua; script: dòng mới nhất trước, đủ mười giá trị Action. <!-- comet-task:87617d13-0172-4af4-8c9a-2094e504672e -->
- [x] 25.2 Thêm `AUDIT_LOG_ROUTES` và route `/operation-dashboard/audit-log` với guard `SuperAdminRoute` (`adminPermission` của `usePermissions`, fallback `PageAccessDenied`); mục con "Activity log" dưới menu Dashboard chỉ hiện khi `adminPermission`, mục "SIS Operational" không sáng ở route này. Kiểm: scenario của "Quyền xem nhật ký thao tác" với tài khoản `superadmin` và tài khoản chỉ có quyền báo cáo; tab Network không có request nhật ký khi bị chặn. <!-- comet-task:e719391d-3de2-496f-a491-e7811f749b5e -->
- [x] 25.3 Viết `AuditLogPage` trên `PageLayouts` (breadcrumb Dashboard / Activity log), `Table` `isSetSearchParams={false}` + `useTablePaging`, cột Time, User ("System" khi không có người làm), Action (nhãn theo bảng PRD), Target qua hàm thuần `formatAuditTarget` (rút gọn bằng `Tooltip`); `ReportBlock` cho lỗi kèm Reload và câu rỗng "No activity has been logged yet.". Kiểm: các scenario còn lại của spec `report-audit-log`; lưu quyền vai, xuất một file, xoá một lịch rồi mở nhật ký thấy ba dòng mới ở đầu. <!-- comet-task:59c033cd-8b44-4944-92b6-aaf5a63ce94a -->

## 26. [ops-fe] Khối Points và Activity

- [x] 26.1 Thêm kiểu activity vào `libs/core/src/types/dashboard/activity.ts`, 3 method vào `IDashboardReportAPI` và `DashboardReportAPI` (BEd:466-468); sổ điểm giả theo design mục 8 (dựng đúng AC21.1 đến AC21.6, ngày bật lần đầu 01/09/2026, `__mock_gami=off|points_off|never`), hàm tổng hợp ở `report/mock/activity/`, `DashboardReportActivityMock.ts`; hook `useActivityQueries.ts` với khoá không chứa bộ lọc khoá, danh mục, lớp. Kiểm bằng script: tái hiện số AC21.1, AC21.3, AC21.5, AC21.6; tổng Points danh sách người bằng Total Points; mẫu 0 là `null`. <!-- comet-task:c10f5bb0-d9d1-4fc0-8888-5ae0950130bf -->
- [x] 26.2 Viết `ActivityBlock` (tiêu đề với khoảng hoặc "All time", năm ô qua `MetricGrid` + `ActivityCompare`, các ghi chú theo cờ) và gắn vào cuối tổng quan và chi tiết nhóm Org. Kiểm: scenario của "Khối Points và Activity", "So với khoảng liền trước", "Bộ lọc áp vào khối Points và Activity", hai requirement ghi chú, "Tenant chưa có dữ liệu Gamification", "Khối Points và Activity tải độc lập"; đổi bộ lọc Course không gọi lại API khối (tab Network). <!-- comet-task:8bd4607b-fab6-4c5c-8330-720896734761 -->
- [x] 26.3 Viết hai danh sách dưới `BaseTabs` By group / People (sort, trang, "This group has no sub-groups.", `ProfileLink`), tham số `act_view`, `act_only` trên URL, bấm People with Points or Activities lọc danh sách kèm "Show everyone". Kiểm: scenario của "Bảng theo nhóm của khối", "Danh sách người của khối", "Lọc người có Points hoặc Activity". <!-- comet-task:b267aa3e-7950-452f-8929-008fae4aa977 -->
- [x] 26.4 Thêm các phần Points vào mock `export-data` của `ORG_OVERVIEW`, `ORG_GROUP_DETAIL` (khoảng hoặc "Mọi thời gian", số và phần trăm của khoảng liền trước khi có khoảng). Kiểm: xuất tổng quan có và không có Date range, file có khối Points đúng như AC9.1, AC9.7. <!-- comet-task:2adc36a9-c615-43c2-b717-a70a4b1db2cb -->

## 27. [ops-fe] Dọn các Minor M5 đến M11

- [x] 27.1 M5, M6: viết lại comment đầu `DashboardReportAPI.ts`; xoá `useOrgGroups`, `useOrgGroupChildren`, `useOrgDrill` và khoá `orgGroups`, `orgChildren`, `orgDrill`. Kiểm: `grep` không còn tên đó; `typecheck:ops-fe` qua. <!-- comet-task:13ab5ce1-ff94-4b33-ad63-1e3da6b76a50 -->
- [x] 27.2 M7, M8: breadcrumb "Organization Report" ở chi tiết nhóm dựng từ `carrySearch()`; ô Group ở tổng quan chỉ mở nhóm khi giá trị trước đó trống và chọn đúng một. Kiểm: scenario "Breadcrumb giữ bộ lọc" và "Bỏ một trong hai nhóm" của `organization-report`. <!-- comet-task:39d6c5c4-95f0-4d82-b67e-d76786911fec -->
- [x] 27.3 M9: chuyển "Group comparison", "Sub-groups", "People", "Courses", "Enrollments by status", "Organization Report", "Dashboard" và mọi chữ còn lại trong `report/` vào file nhãn. Kiểm: `grep` chuỗi tiếng Anh trong `.tsx` của `report/` chỉ còn khoá nhãn; màn Org hiện y như trước. <!-- comet-task:ff1d466b-52b8-4fb4-90c2-4d22813d8f6b -->
- [x] 27.4 M11: barrel `features/dashboard/src/index.ts` thôi export mock; mock có entry riêng; `apps/ops-fe/src/index.tsx` dùng `DashboardReportLazyMockAPI` nạp `DashboardReportMockAPI` bằng `import()` động (design mục 15). Kiểm: build không bật cờ rồi `grep -r` một tên người riêng của seed trong `apps/ops-fe/dist` cho 0 kết quả; build với `VITE_REPORT_MOCK=true` thì mọi màn chạy như trước. <!-- comet-task:485de107-ebb4-4268-b7e8-b12bc68d8ce2 -->
- [x] 27.6 Mock Org loại chính người xem khỏi số liệu khi phạm vi là nhánh (PRD BR0.11, FR8.3; lỗi sẵn của phần Org đã làm: `aggregate.ts` chưa loại `MOCK_VIEWER`). Phạm vi toàn công ty vẫn tính người xem. Kiểm: với `__mock_scope=branch`, Total employees in scope và mọi chỉ số không đếm người xem; scenario của `organization-activity` về người xem phạm vi nhánh ra đúng số; invariant Org cập nhật theo. <!-- comet-task:e046e990-dd28-4810-b8d1-0f2c47ad1984 -->
- [x] 27.5 M10: không sửa mã; ghi câu hỏi nhãn sidebar "SIS Operational" vào báo cáo verify cho PO/Design. Kiểm: báo cáo verify có mục này. <!-- comet-task:892c9330-7613-485e-b7f1-d45e5f8d08ac -->

## 28. [ops-fe] Kiểm tra tích hợp

- [x] 28.1 Build và lint cả repo: <!-- comet-task:60f34911-1535-46bd-8663-aa9ea76db57c -->
  ```
  comet check run dashboard-sis-report-ui build --local -- pnpm --dir ../ops-fe build:ops-fe
  ```
  rồi `pnpm --dir ../ops-fe typecheck:ops-fe` và `pnpm --dir ../ops-fe lint:changed`. Kiểm: cả ba exit 0 (typecheck không có lỗi mới so với nền của `staging`); không file mới hay file sửa nào quá 300 dòng; hook design-system không báo lỗi.
- [ ] 28.2 Đi hết luồng trên trình duyệt với `VITE_REPORT_MOCK=true`: picker với từng tổ hợp quyền, toàn bộ Organization Report kể cả khối Points, màn gộp, chi tiết khoá với bốn tab, lớp, bài, câu hỏi, mọi loại drawer, liên kết chéo hai chiều, xuất Excel ở mọi màn và drawer, lịch gửi, form vai với khối Dashboard, nhật ký thao tác với tài khoản `superadmin` và không phải `superadmin`, các `__mock_state`, `__mock_scope=branch`, `__mock_cross=off`, `__mock_export`, `__mock_gami`, `__mock_schedule`. Đối chiếu prototype `index-color.html`; ghi khác biệt, GAP và giả định Q3, Q9 đến Q14 vào báo cáo verify. Kiểm: mọi scenario của mười spec quan sát được. <!-- comet-task:18565b57-366e-4a14-b96e-311569d544bf -->

## Workflow follow-up

- Nhánh `feat/ui-report-dashboard` chưa merge vào `staging`. Merge cùng change nối API: đối chiếu các kiểu `TODO(be-contract)` và định dạng `as_of`, tắt `VITE_REPORT_MOCK`, kiểm thật rằng lỗi `6500xx` không bật toast.
- Gửi Tech PIC Backend danh sách "Cần BE bổ sung" ở design mục 19; hỏi Tech PIC, PO các câu hỏi mở 3, 9 đến 14 của PRD.
- Báo PO các điểm lệch có chủ ý ở design mục 18 (AC1.5, đi sâu màn gộp, chủ đề nhiều-nhiều, tab By section, menu, nhật ký xuất, kiểm phạm vi bắt buộc chỉ ở Frontend) và câu hỏi M10, vị trí mục Activity log.
- Chạy lại `/comet-jira` và `/comet-assign` cho change này (phần Org đã có sub-task UPLND-589 đến UPLND-594).
- Sau archive: thêm các capability mới vào `openspec/products.yaml` và chạy `/comet-codekb refresh dashboard-sis-report-ui` cho `ops-fe`.
