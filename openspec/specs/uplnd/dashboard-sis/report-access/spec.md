# uplnd/dashboard-sis/report-access Specification

## Purpose
Quyết định ai thấy và mở được từng loại báo cáo của màn Dashboard trên UpLMS Ops: admin tenant gán quyền xem kèm phạm vi dữ liệu cho vai, người xem chỉ thấy lối vào của loại mình được gán, và màn báo đúng khi phạm vi không có dữ liệu.

## Requirements

### Requirement: Gán quyền xem từng loại báo cáo cho vai
Form thêm và sửa vai SHALL có hai quyền View Organization Report và View Training Report, bật tắt riêng từng quyền. Hai quyền chỉ gán theo vai, không gán trực tiếp cho một người, và không đổi quyền hiện có nào của vai. Chỉ người có quyền quản lý phân quyền như hiện nay mới mở được form. Nguồn: US2, BR2.2, AC2.1, AC2.6.

#### Scenario: Bật quyền một loại cho vai
- **WHEN** admin bật View Organization Report cho vai L&D, chọn phạm vi Entire company và lưu
- **THEN** vai L&D có quyền xem Organization Report với phạm vi Entire company, không có quyền Training Report
- **AND** các quyền khác của vai không đổi

#### Scenario: Người không có quyền quản lý phân quyền
- **WHEN** người không có quyền quản lý phân quyền mở màn phân quyền
- **THEN** người đó gặp trang không có quyền như màn này đang chặn hiện nay và không bật được hai quyền mới

### Requirement: Phạm vi dữ liệu bắt buộc khi bật quyền
Mỗi quyền báo cáo đang bật SHALL có đúng một phạm vi dữ liệu là Entire company hoặc My branches, không có giá trị mặc định. Ô chọn phạm vi chỉ hiện khi quyền bật. Còn quyền bật mà chưa chọn phạm vi thì nút lưu mờ kèm tooltip "Select a data scope for this permission.". Nhãn phần mới bằng tiếng Anh: Data scope, Entire company, My branches; phần có sẵn của form giữ nguyên. Nguồn: BR2.7, AC2.1.

#### Scenario: Bật quyền mà chưa chọn phạm vi
- **WHEN** admin bật View Training Report và chưa chọn Data scope
- **THEN** nút lưu mờ và tooltip của nút là "Select a data scope for this permission."

#### Scenario: Tắt quyền
- **WHEN** admin tắt một quyền báo cáo đang bật
- **THEN** ô chọn phạm vi của quyền đó ẩn và vai không còn quyền đó sau khi lưu

#### Scenario: Hệ thống từ chối khi lưu
- **WHEN** yêu cầu lưu vai bị hệ thống từ chối vì có cả hai phạm vi của cùng một loại báo cáo
- **THEN** form không đóng, giữ nguyên lựa chọn và báo "Select a data scope for every enabled dashboard permission."

### Requirement: Vai quản trị hệ thống có sẵn cả hai loại
Vai quản trị hệ thống (`superadmin`) SHALL luôn có cả hai loại báo cáo với phạm vi Entire company. Form vai của vai này hiện hai quyền ở trạng thái bật, phạm vi Entire company, không sửa được. Nguồn: BR2.7, AC2.2.

#### Scenario: Mở form của vai quản trị hệ thống
- **WHEN** admin mở form sửa vai quản trị hệ thống
- **THEN** hai quyền báo cáo hiện bật với phạm vi Entire company và không đổi được

### Requirement: Lối vào theo quyền ở màn Dashboard
Màn Dashboard SHALL hiện thẻ Organization Report và thẻ Training Report cạnh các thẻ dashboard SIS, mỗi thẻ chỉ khi người xem có quyền loại đó. Người có quyền một loại báo cáo mà không có quyền SIS chỉ thấy loại đó. Menu Dashboard hiện cho người có ít nhất một quyền báo cáo, kể cả tài khoản quản lý của Group. Thẻ và dashboard SIS hiện có giữ nguyên. Nguồn: BR2.1, BR2.3, BR2.5, AC2.1, AC2.4.

#### Scenario: Người chỉ có quyền Organization Report
- **WHEN** người chỉ có quyền Organization Report mở màn Dashboard
- **THEN** màn chỉ có thẻ Organization Report, không có thẻ Training Report và không có thẻ SIS

#### Scenario: Quản lý là tài khoản học viên
- **WHEN** quản lý của Group đăng nhập UpLMS Ops bằng tài khoản học viên, thuộc vai có View Organization Report phạm vi My branches
- **THEN** menu có My Group và Dashboard, màn Dashboard chỉ có Organization Report, và quản lý không thấy dashboard SIS hay màn quản trị khác

#### Scenario: Vai quản trị hệ thống
- **WHEN** người giữ vai quản trị hệ thống mở màn Dashboard
- **THEN** màn có cả thẻ Organization Report và thẻ Training Report cùng các thẻ SIS

### Requirement: Chặn mở báo cáo bằng đường dẫn khi không có quyền
Mở đường dẫn của một loại báo cáo mà người xem không có quyền loại đó SHALL hiện trang không có quyền và không gọi lấy số liệu. Nguồn: BR2.3, AC2.2.

#### Scenario: Mở đường dẫn của loại chưa được gán
- **WHEN** người chưa thuộc vai nào có quyền Organization Report mở đường dẫn của Organization Report
- **THEN** người đó gặp trang không có quyền và không thấy số liệu nào

### Requirement: Thay đổi quyền có hiệu lực ở lần tải màn kế tiếp
Quyền và phạm vi của người xem SHALL được đọc lại mỗi lần người đó mở hoặc tải lại màn Dashboard hay màn báo cáo, nên gỡ quyền, đổi phạm vi, thêm hay bớt vai có hiệu lực ngay lần tải kế tiếp. Nguồn: BR2.4, AC2.3.

#### Scenario: Gỡ quyền khi đang mở báo cáo
- **WHEN** admin tắt Training Report của vai mà người xem đang thuộc, rồi người xem tải lại màn Dashboard
- **THEN** người xem không còn thấy thẻ Training Report, và mở đường dẫn của Training Report thì gặp trang không có quyền

#### Scenario: Đổi phạm vi khi đang mở báo cáo
- **WHEN** admin đổi phạm vi Organization Report của vai từ Entire company sang My branches, rồi người xem tải lại Organization Report
- **THEN** màn chỉ hiện người trong các nhánh người xem quản lý

### Requirement: Màn báo khi phạm vi nhánh không còn nhánh nào
Người xem có phạm vi My branches mà không là quản lý của nhánh nào SHALL thấy câu "You don't manage any branch in the group structure yet, so there is no data to show." thay cho mọi số liệu, danh sách và bảng của màn báo cáo, không thấy số liệu toàn công ty. Nút xuất và đặt lịch gửi, khi có trên màn, mờ. Nguồn: BR3.3, AC3.6.

#### Scenario: Quản lý không còn phụ trách nhánh nào
- **WHEN** quản lý có phạm vi My branches bị Group gỡ hết quan hệ quản lý rồi mở Organization Report
- **THEN** màn hiện câu chưa phụ trách nhánh nào, không có con số, bảng hay danh sách nào

### Requirement: Số liệu trên màn theo phạm vi của người xem
Mọi con số, bảng và danh sách của màn báo cáo SHALL chỉ gồm người trong phạm vi xem của người đó với loại báo cáo đang mở, theo dữ liệu hệ thống trả về: phạm vi My branches không gồm người ngoài các nhánh người xem quản lý và không gồm chính người xem; phạm vi Entire company gồm mọi người của tenant. Người có nhiều vai được áp phạm vi rộng nhất. Màn không tự lọc hay tính lại phạm vi. Nguồn: BR0.11, BR0.12, BR3.1, BR3.2, BR3.4, AC3.1 đến AC3.3.

#### Scenario: Phạm vi nhánh không thấy chính mình
- **WHEN** Minh quản lý nhóm A gồm 20 người trong đó có Minh, có phạm vi My branches, mở Organization Report
- **THEN** Total employees in scope là 19 và không bảng hay danh sách nào có Minh hoặc người ngoài nhóm A

#### Scenario: Nhiều vai áp phạm vi rộng nhất
- **WHEN** Hà thuộc một vai có Organization Report phạm vi My branches và một vai có Organization Report phạm vi Entire company, mở Organization Report
- **THEN** màn tính mọi người của tenant, gồm cả chính Hà
