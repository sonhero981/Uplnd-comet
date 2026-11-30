# Spec Delta

## Purpose

Phần dùng chung của mọi màn báo cáo trong Dashboard của UpLMS Ops: lối vào theo quyền, đầu màn và thời điểm tính, bộ lọc chung giữ trên URL, ô chỉ số có định nghĩa, cách hiện số và tỷ lệ, và các trạng thái tải, lỗi, rỗng, ngoài phạm vi. Nguồn: PRD LMS-F003 v1.4, US1, US2, US3, US8, US9, US17.

## ADDED Requirements

### Requirement: Lối vào Organization Report theo quyền
Lưới chọn loại dashboard ở `/operation-dashboard` SHALL hiện thẻ Organization Report chỉ khi người xem có permission `gr_view_organization_report_all` hoặc `gr_view_organization_report_branch`, hoặc là `superadmin`. Bấm thẻ SHALL mở màn tổng quan của Organization Report trên route riêng. Menu Dashboard SHALL hiện với người chỉ có quyền Organization Report và sáng ở mọi route báo cáo. Các thẻ SIS giữ nguyên hành vi hiện có.

#### Scenario: Người có quyền thấy thẻ
- **WHEN** người xem có `gr_view_organization_report_branch` và không có quyền SIS nào mở `/operation-dashboard`
- **THEN** lưới chỉ có thẻ Organization Report và menu Dashboard hiện ở thanh bên
- **AND** không hiện câu "chưa được cấp quyền xem loại biểu đồ nào"

#### Scenario: Người không có quyền mở đường dẫn trực tiếp
- **WHEN** người xem không có permission Organization Report nào mở thẳng route của Organization Report
- **THEN** màn hiện trang không có quyền truy cập, không gọi dữ liệu báo cáo

#### Scenario: Thẻ SIS không đổi
- **WHEN** người xem có quyền SIS và quyền Organization Report
- **THEN** các thẻ SIS vẫn hiện và chạy như trước, cạnh thẻ Organization Report

### Requirement: Lối vào Training Report theo quyền
Lưới chọn loại dashboard SHALL hiện thẻ Training Report chỉ khi người xem có `gr_view_training_report_all` hoặc `gr_view_training_report_branch`, hoặc là `superadmin`; mỗi thẻ báo cáo hiện theo quyền của chính loại đó. Bấm thẻ SHALL mở màn gộp mọi khoá trên route riêng có chặn quyền. Menu Dashboard SHALL hiện với người chỉ có quyền Training Report.

#### Scenario: Chỉ có quyền Training Report
- **WHEN** người xem chỉ có `gr_view_training_report_branch` mở `/operation-dashboard`
- **THEN** lưới chỉ có thẻ Training Report, không có thẻ Organization Report, và menu Dashboard hiện ở thanh bên

#### Scenario: Mở thẳng đường dẫn khi không có quyền
- **WHEN** người xem không có permission Training Report nào mở thẳng route của Training Report hoặc chi tiết khoá, chi tiết lớp
- **THEN** màn hiện trang không có quyền truy cập, không gọi dữ liệu báo cáo

#### Scenario: Có cả hai quyền
- **WHEN** người xem có quyền Organization Report và Training Report
- **THEN** lưới có cả hai thẻ, mỗi thẻ mở đúng báo cáo của nó, các thẻ SIS giữ nguyên


### Requirement: Đầu màn hiện thời điểm tính
Mỗi màn báo cáo SHALL hiện "Updated at HH:mm on dd/mm/yyyy" lấy từ `as_of` của phản hồi, giờ 24 giờ. Màn SHALL NOT hiện cảnh báo số liệu cũ, vì số liệu được tính tại thời điểm request.

#### Scenario: Hiện thời điểm tính
- **WHEN** phản hồi có `as_of` là 14:05 ngày 26/11/2026 theo giờ tenant
- **THEN** đầu màn hiện "Updated at 14:05 on 26/11/2026"

### Requirement: Bộ lọc chung giữ trên URL
Màn báo cáo SHALL có thanh bộ lọc Date range, Group, Person, Course, Course category, Class và nút "Clear filters". Giá trị bộ lọc SHALL nằm trên query string với tên tham số của Backend (`date_from`, `date_to`, `group_ids`, `user_ids`, `course_ids`, `course_category_ids`, `class_ids`), để tải lại trang hoặc dán đường dẫn vẫn giữ bộ lọc.

#### Scenario: Tải lại trang giữ bộ lọc
- **WHEN** người xem chọn khoảng 01/10/2026 đến 31/10/2026 và hai khoá rồi tải lại trang
- **THEN** màn mở lại với đúng khoảng ngày và hai khoá đó đã chọn và số liệu tính theo chúng

#### Scenario: Xoá bộ lọc
- **WHEN** người xem bấm "Clear filters"
- **THEN** mọi bộ lọc trở về trống, URL không còn tham số lọc và số liệu tính trên toàn bộ phạm vi xem

#### Scenario: Bộ lọc nhiều giá trị
- **WHEN** người xem mở ô Group, Person, Course, Course category hoặc Class
- **THEN** ô cho chọn nhiều giá trị, có ô tìm theo tên, và ô Group hiện đường dẫn đầy đủ từ gốc của mỗi nhóm

### Requirement: Ẩn ô lọc của đối tượng cố định
Màn có đối tượng cố định bởi đường dẫn SHALL ẩn ô lọc của đối tượng đó và SHALL NOT gửi tham số của ô bị ẩn: chi tiết khoá, chi tiết bài và theo câu hỏi ẩn Course và Course category; chi tiết lớp ẩn thêm Class. Ô Class ở các màn của một khoá SHALL chỉ liệt kê lớp của khoá.

#### Scenario: Mở một khoá từ màn gộp đang lọc khoá
- **WHEN** người xem đang lọc Course K1, K2 và ngày ghi danh ở màn gộp rồi bấm khoá K1
- **THEN** chi tiết khoá K1 mở không có ô Course và Course category, URL không còn `course_ids`, `course_category_ids`, còn bộ lọc ngày giữ nguyên

#### Scenario: Ô Class ở chi tiết khoá
- **WHEN** người xem mở ô Class ở chi tiết khoá K1
- **THEN** ô chỉ liệt kê lớp của khoá K1 trong phạm vi xem

### Requirement: Kiểm khoảng ngày
Ô Date range SHALL dùng định dạng dd/mm/yyyy, không cho chọn ngày sau hôm nay, và chỉ áp khi đủ cả hai ngày với ngày bắt đầu không sau ngày kết thúc. Khi chưa hợp lệ, màn SHALL giữ bộ lọc đang áp và báo bằng câu của PRD.

#### Scenario: Chỉ điền một ngày
- **WHEN** người xem chỉ điền ngày bắt đầu
- **THEN** bộ lọc ngày chưa áp và màn nhắc "Select both a start date and an end date."

#### Scenario: Ngày bắt đầu sau ngày kết thúc
- **WHEN** người xem chọn ngày bắt đầu 20/10/2026 và ngày kết thúc 10/10/2026
- **THEN** bộ lọc không áp, giữ bộ lọc trước đó và báo "The start date must be on or before the end date."

#### Scenario: Ngày sau hôm nay
- **WHEN** người xem mở lịch của ô Date range
- **THEN** các ngày sau hôm nay bị làm mờ và không chọn được

### Requirement: Ghi chú khi lọc theo ngày ghi danh
Khi đang lọc Date range, màn SHALL hiện câu khoảng ngày đang lọc theo `date_range` của phản hồi. Khi `excluded_no_enrolled_date` lớn hơn 0, màn SHALL hiện thêm câu về số lượt bị loại vì không có ngày ghi danh.

#### Scenario: Có lượt bị loại
- **WHEN** đang lọc 01/10/2026 đến 31/10/2026 và phản hồi có `excluded_no_enrolled_date` bằng 5
- **THEN** màn hiện câu khoảng ngày "Counting enrollments with an enrollment date from 01/10/2026 to 31/10/2026." và câu "5 enrollments have no enrollment date and are excluded when filtering by date range."

#### Scenario: Không lọc ngày
- **WHEN** không có Date range
- **THEN** không hiện hai câu ghi chú trên

### Requirement: Ô chỉ số có định nghĩa
Mỗi chỉ số trên màn SHALL hiện tên tiếng Anh theo bảng nhãn của PRD kèm biểu tượng thông tin. Trỏ vào biểu tượng SHALL hiện cách tính một câu và đơn vị đếm ("Unit: unique people", "Unit: enrollments", "Unit: courses", "Unit: classes", "Unit: groups", "Unit: test results", "Unit: points", "Unit: activities", "Unit: points per person" hoặc "Unit: activities per person"). Màn SHALL NOT có thao tác sửa cách tính.

#### Scenario: Tooltip chỉ số
- **WHEN** người xem trỏ vào biểu tượng thông tin của Enrollment completion rate
- **THEN** tooltip hiện cách tính một câu và dòng "Unit: enrollments"

#### Scenario: Tooltip chỉ số đếm khoá
- **WHEN** người xem trỏ vào biểu tượng thông tin của Courses ở màn gộp Training Report
- **THEN** tooltip hiện cách tính một câu và dòng "Unit: courses"

### Requirement: Cách hiện số và tỷ lệ
Số đếm SHALL hiện là số nguyên có dấu phẩy hàng nghìn. Tỷ lệ SHALL hiện đúng giá trị Backend trả kèm "%", một chữ số thập phân, dấu chấm thập phân, không làm tròn lại. Giá trị `null` SHALL hiện "No data".

#### Scenario: Tỷ lệ có mẫu số 0
- **WHEN** phản hồi trả Enrollment completion rate là `null`
- **THEN** ô hiện "No data", không hiện "0%"

#### Scenario: Định dạng số
- **WHEN** phản hồi trả số lượt 1250 và tỷ lệ 33.3
- **THEN** màn hiện "1,250" và "33.3%"

### Requirement: Trạng thái tải và lỗi theo khối
Mỗi khối số liệu SHALL có trạng thái đang tải riêng và SHALL NOT hiện số 0 tạm khi đang tải. Khi tải lỗi, khối SHALL hiện "Couldn't load data. Please reload the page." kèm nút "Reload" và SHALL NOT hiện số của lần tải trước như số đúng.

#### Scenario: Đang tải
- **WHEN** khối chỉ số đang chờ dữ liệu
- **THEN** khối hiện trạng thái đang tải, không có con số nào

#### Scenario: Lỗi tải và tải lại
- **WHEN** lần tải khối bảng so sánh thất bại
- **THEN** khối đó hiện câu lỗi và nút "Reload", các khối khác vẫn hiện số của chúng
- **AND** bấm "Reload" thì chỉ khối đó tải lại

### Requirement: Trạng thái rỗng có lý do
Khi phản hồi có `empty_reason`, phần số liệu tính theo lượt SHALL thay bằng câu theo lý do: `NO_DATA` là "There are no enrollments in your scope yet.", `FILTERED_OUT` là "No data matches the filters. Try removing some filters.".

#### Scenario: Bị lọc hết
- **WHEN** phản hồi có `empty_reason` là `FILTERED_OUT`
- **THEN** khối số liệu hiện "No data matches the filters. Try removing some filters."

### Requirement: Ngoài phạm vi xem
Khi Backend từ chối vì dữ liệu nằm ngoài phạm vi xem, màn SHALL hiện "This data is outside the scope you can view." thay cho khối số liệu, và SHALL NOT hiện thêm thông báo lỗi chung chồng lên câu này.

#### Scenario: Mở nhóm ngoài phạm vi bằng đường dẫn
- **WHEN** người có phạm vi My branches mở đường dẫn chi tiết của một nhóm ngoài nhánh mình
- **THEN** màn hiện "This data is outside the scope you can view." và không có thông báo lỗi bật lên

### Requirement: Chưa phụ trách nhánh nào
Khi phản hồi có `state` là `NO_MANAGED_BRANCH`, màn SHALL thay mọi số liệu bằng "You don't manage any branch in the group structure yet, so there is no data to show." và làm mờ nút Export Excel.

#### Scenario: Quản lý chưa có nhánh
- **WHEN** người có phạm vi My branches chưa phụ trách nhánh nào mở Organization Report
- **THEN** màn hiện câu trên, không có khối số liệu nào, nút Export Excel mờ

### Requirement: Nguồn dữ liệu đổi được mà không sửa màn
Trong đợt này, màn báo cáo SHALL lấy dữ liệu từ nguồn giả có cùng hình dạng phản hồi và cùng tham số với hợp đồng của Backend, bật bằng cấu hình môi trường. Đổi sang nguồn thật SHALL NOT đòi sửa component màn. Dữ liệu giả SHALL giữ các ràng buộc của PRD: bốn trạng thái cộng lại bằng Số lượt được phân bổ, tỷ lệ có mẫu số 0 là `null`, số dòng đi sâu bằng con số.

#### Scenario: Dữ liệu giả nhất quán
- **WHEN** màn tổng quan hiện từ nguồn giả
- **THEN** Not started, In progress, Completed và Overdue cộng lại bằng Assigned enrollments

#### Scenario: Thử các trạng thái
- **WHEN** người kiểm thử chọn tình huống `NO_MANAGED_BRANCH`, `FILTERED_OUT`, lỗi tải hoặc ngoài phạm vi trong nguồn giả
- **THEN** màn hiện đúng trạng thái tương ứng của spec này
