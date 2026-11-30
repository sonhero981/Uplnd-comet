# uplnd/dashboard-sis/report-shell Specification

## Purpose
Phần chung của mọi màn báo cáo trên UpLMS Ops: thời điểm tính số liệu, ô chỉ số có định nghĩa, cách hiện số, các trạng thái tải, lỗi, rỗng, ngoài phạm vi, và bộ lọc Date range theo ngày ghi danh, để mọi màn của hai loại báo cáo hành xử giống nhau.

## Requirements

### Requirement: Thời điểm tính số liệu ở đầu màn
Mỗi màn báo cáo SHALL hiện ở đầu màn "Updated at HH:mm on dd/mm/yyyy" theo múi giờ của tenant, lấy từ thời điểm tính số liệu hệ thống trả về cùng dữ liệu của màn. Dòng này luôn hiện khi màn có số liệu và không bấm được. Nguồn: BR0.7, US1 bảng giao diện.

#### Scenario: Mở màn báo cáo
- **WHEN** hệ thống trả số liệu tính lúc 09:15 ngày 30/11/2026 theo giờ tenant
- **THEN** đầu màn hiện "Updated at 09:15 on 30/11/2026"

### Requirement: Ô chỉ số có cách tính và đơn vị
Mỗi chỉ số trên màn SHALL hiện tên tiếng Anh theo bảng nhãn giao diện của PRD, kèm biểu tượng thông tin. Trỏ vào biểu tượng thì hiện tooltip hai dòng: cách tính một câu bằng tiếng Anh và "Unit: unique people" hoặc "Unit: enrollments" đúng đơn vị của chỉ số. Màn không có thao tác nào để sửa cách tính. Nguồn: BR1.1, BR1.2, BR1.3, AC1.1.

#### Scenario: Trỏ vào biểu tượng thông tin
- **WHEN** người xem trỏ vào biểu tượng thông tin của Assigned enrollments
- **THEN** tooltip hiện cách tính một câu và "Unit: enrollments"

#### Scenario: Tên tỷ lệ theo lượt
- **WHEN** người xem đọc khối chỉ số
- **THEN** tỷ lệ theo lượt mang tên Enrollment completion rate, không mang tên tỷ lệ hoàn thành của Group

### Requirement: Cách hiện số và tỷ lệ
Số đếm SHALL hiện là số nguyên có dấu phẩy phân cách hàng nghìn. Tỷ lệ hiện đúng giá trị hệ thống trả về, một chữ số thập phân với dấu chấm và ký hiệu phần trăm, không làm tròn lại. Tỷ lệ không có giá trị, vì mẫu số bằng 0, hiện "No data" thay cho con số, không hiện 0%. Ngày viết dd/mm/yyyy. Nguồn: BR0.9, BR0.10, BR0.28, AC1.6.

#### Scenario: Tỷ lệ có giá trị
- **WHEN** hệ thống trả tỷ lệ 33.3 cho Enrollment completion rate
- **THEN** ô hiện "33.3%"

#### Scenario: Tỷ lệ mẫu số 0
- **WHEN** nhóm không có ai được phân bổ và hệ thống trả tỷ lệ không có giá trị
- **THEN** các ô tỷ lệ hiện "No data"

#### Scenario: Số lớn
- **WHEN** hệ thống trả Total employees in scope là 1250
- **THEN** ô hiện "1,250"

### Requirement: Trạng thái đang tải và lỗi tải
Mỗi khối số liệu SHALL có trạng thái đang tải riêng, không hiện số 0 tạm thời. Khối tải lỗi hiện "Couldn't load data. Please reload the page." kèm nút "Reload" tải lại khối đó, và không hiện số của lần tải trước như số đúng. Nguồn: US1 bảng giao diện.

#### Scenario: Khối đang tải
- **WHEN** khối chỉ số đang chờ dữ liệu
- **THEN** khối hiện trạng thái đang tải, không hiện con số nào

#### Scenario: Khối tải lỗi rồi tải lại
- **WHEN** lấy dữ liệu của khối lỗi và người xem bấm "Reload"
- **THEN** khối hiện câu lỗi trước khi bấm, và sau khi bấm thì tải lại dữ liệu của khối

### Requirement: Rỗng theo lý do
Khi hệ thống báo phần tính theo lượt không có dữ liệu, khối SHALL hiện câu theo lý do hệ thống trả về: chưa có lượt nào trong phạm vi thì "There are no enrollments in your scope yet."; bộ lọc đang áp loại hết thì "No data matches the filters. Try removing some filters.". Màn không suy lý do từ con số. Nguồn: BR8.3, BR17.2, AC17.3, US8 bảng giao diện.

#### Scenario: Bộ lọc loại hết
- **WHEN** người xem chọn một khoảng ngày mà phạm vi không có lượt nào ghi danh trong khoảng đó
- **THEN** phần tính theo lượt hiện "No data matches the filters. Try removing some filters."

#### Scenario: Phạm vi chưa có lượt nào
- **WHEN** phạm vi xem chưa có lượt ghi danh nào và người xem mở màn không lọc
- **THEN** phần tính theo lượt hiện "There are no enrollments in your scope yet."

### Requirement: Ngoài phạm vi xem
Mở đường dẫn tới một đối tượng hay một giá trị bộ lọc nằm ngoài phạm vi xem SHALL hiện trạng thái ngoài phạm vi xem với câu "This data is outside the scope you can view." thay cho số liệu, không hiện trang lỗi trắng. Nguồn: AC8.6, US8 bảng giao diện, bảng quyền theo vai.

#### Scenario: Mở đường dẫn tới nhóm ngoài phạm vi
- **WHEN** quản lý có phạm vi My branches mở đường dẫn chi tiết của một nhóm ngoài các nhánh mình quản lý
- **THEN** màn hiện câu ngoài phạm vi xem, không có số liệu của nhóm đó

### Requirement: Bộ lọc Date range theo ngày ghi danh
Mỗi màn báo cáo SHALL có bộ lọc nhãn "Date range" gồm hai ô ngày dd/mm/yyyy, mặc định trống tức không lọc. Bộ lọc nằm trên đường dẫn, nên tải lại trang hay đi sâu sang màn khác vẫn giữ. Điền cả hai ô cùng một ngày là lọc một ngày; khoảng gồm cả ngày đầu và ngày cuối. Ô ngày làm mờ các ngày sau hôm nay theo múi giờ tenant. Tooltip của bộ lọc theo PRD US17. Nguồn: BR0.15, BR17.2, AC17.1, AC17.2.

#### Scenario: Mở màn lần đầu
- **WHEN** người xem mở Organization Report không kèm khoảng ngày trên đường dẫn
- **THEN** ô Date range trống, số liệu tính trên mọi lượt và không có ghi chú khoảng ngày

#### Scenario: Chọn một khoảng
- **WHEN** người xem chọn từ 01/10/2026 tới 31/10/2026 và bấm Search
- **THEN** mọi khối của màn tải lại theo khoảng đó, và khoảng đó nằm trên đường dẫn

#### Scenario: Ngày tương lai bị làm mờ
- **WHEN** hôm nay là 12/11/2026 theo múi giờ tenant và người xem mở ô chọn ngày
- **THEN** ngày 13/11/2026 và các ngày sau đó mờ, không chọn được

### Requirement: Validate Date range
Bộ lọc Date range SHALL không áp và giữ bộ lọc trước đó khi: chỉ điền một ô, báo "Select both a start date and an end date."; ngày bắt đầu sau ngày kết thúc, báo "The start date must be on or before the end date."; khoảng đến từ đường dẫn có ngày sau hôm nay theo múi giờ tenant, báo "Dates after today can't be selected.". Nguồn: BR17.2, AC17.2, AC17.3.

#### Scenario: Chỉ điền ô bắt đầu
- **WHEN** người xem chỉ điền ngày bắt đầu
- **THEN** bộ lọc chưa áp và màn báo "Select both a start date and an end date."

#### Scenario: Ngày bắt đầu sau ngày kết thúc
- **WHEN** người xem đang lọc từ 01/10/2026 tới 31/10/2026 rồi chọn từ 10/11/2026 tới 05/11/2026
- **THEN** bộ lọc không áp, màn báo "The start date must be on or before the end date." và số liệu giữ theo khoảng 01/10 tới 31/10

#### Scenario: Đường dẫn có ngày tương lai
- **WHEN** hôm nay là 12/11/2026 và người xem mở đường dẫn có khoảng từ 01/11/2026 tới 20/11/2026
- **THEN** bộ lọc không áp và màn báo "Dates after today can't be selected."

### Requirement: Ghi chú khi đang lọc ngày
Khi đang lọc Date range, màn SHALL hiện câu "Counting enrollments with an enrollment date from <từ> to <đến>. Figures reflect the status at the update at <giờ> on <ngày>, not the figures on <đến>." với ngày, giờ lấy từ dữ liệu hệ thống trả về. Nếu số lượt bị loại vì không có ngày ghi danh lớn hơn 0 thì hiện thêm "<n> enrollments have no enrollment date and are excluded when filtering by date range.". Không lọc thì không có hai câu này. Nguồn: BR17.4, BR17.6, AC17.1, AC17.4.

#### Scenario: Có lượt không có ngày ghi danh
- **WHEN** người xem chọn một khoảng ngày và hệ thống báo 5 lượt bị loại vì không có ngày ghi danh
- **THEN** màn hiện ghi chú khoảng ngày và câu có số 5

#### Scenario: Xoá khoảng ngày
- **WHEN** người xem xoá khoảng ngày đang lọc
- **THEN** cả hai ghi chú không còn và số liệu tính trên mọi lượt
