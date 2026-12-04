# uplnd/dashboard-sis/report-export Specification

## Purpose
Cho người xem lấy ra file Excel đúng dữ liệu đang thấy ở mọi màn, tab và drawer của báo cáo, theo bộ lọc đang áp và đủ mọi trang, để báo cáo cấp quản lý hoặc lấy danh sách nhắc.

## Requirements

### Requirement: Một nút xuất theo bộ lọc đang áp
Mỗi màn, tab và drawer của báo cáo SHALL có một nút "Export Excel". Bấm là xuất ngay, không có lựa chọn: file theo đối tượng đang mở, phạm vi xem và mọi bộ lọc đang áp, kể cả bộ lọc trong drawer. Muốn xuất toàn bộ thì người xem xoá bộ lọc trước. Tooltip: "Exports the data shown with the current filters, including all pages. Clear the filters to export all data for what you're viewing.". Nguồn: US9, BR9.1, AC9.7.

#### Scenario: Xoá bộ lọc rồi xuất ở chi tiết nhóm
- **WHEN** L&D đã mở nhóm A bằng cách bấm ở bảng so sánh, bấm "Clear filters" rồi bấm "Export Excel"
- **THEN** màn vẫn ở chi tiết nhóm A, không hiện lựa chọn nào, và file là dữ liệu của nhóm A không có bộ lọc

#### Scenario: Nút mờ khi không có dữ liệu
- **WHEN** màn đang ở trạng thái rỗng hoặc chưa phụ trách nhánh nào
- **THEN** nút "Export Excel" mờ

### Requirement: Nội dung file
File SHALL chứa đúng chỉ số, bảng và danh sách đang xem với mọi dòng, không chỉ trang đang hiển thị: màn và tab xuất khối chỉ số kèm bảng của tab đang xem, drawer xuất danh sách của nó. Tên cột và giá trị giữ tiếng Việt đúng như hệ thống trả về, không làm tròn lại. Nguồn: BR9.1, BR9.2, BR0.28, AC9.1, AC9.4.

#### Scenario: Danh sách nhiều trang
- **WHEN** L&D xem nhóm A với Course K, danh sách người có 45 dòng trên 3 trang, rồi bấm "Export Excel"
- **THEN** file có các chỉ số bằng trên màn và danh sách đủ 45 dòng

### Requirement: Phần đầu file
Các dòng đầu của file, trước bảng số liệu, SHALL ghi thời điểm cập nhật, đối tượng đang mở, bộ lọc đã áp và người xuất. Khi lọc Date range thì thêm khoảng ngày, câu ghi chú bằng tiếng Việt và số lượt bị loại vì không có ngày ghi danh; không lọc thì không có ba mục này. Nguồn: BR9.1, BR17.4, BR17.6, AC9.1, AC9.7.

#### Scenario: Có lọc Date range
- **WHEN** L&D xuất từ nhóm A với Course K và Date range từ 01/10/2026 tới 31/10/2026, có 2 lượt bị loại vì không có ngày ghi danh
- **THEN** phần đầu file ghi nhóm A, Course K, khoảng ngày kèm câu ghi chú và số 2

#### Scenario: Không có bộ lọc
- **WHEN** người xem xuất khi không có bộ lọc nào
- **THEN** phần đầu file ghi không có bộ lọc và không có khoảng ngày

### Requirement: Tên file
Tên file SHALL gồm tên loại báo cáo và thời điểm cập nhật, ví dụ "Organization Report 2026-11-12 0200.xlsx". Nguồn: BR9.4.

#### Scenario: Xuất từ Organization Report
- **WHEN** người xem xuất từ Organization Report có thời điểm cập nhật 02:00 ngày 12/11/2026
- **THEN** file tải về có tên "Organization Report 2026-11-12 0200.xlsx"

### Requirement: Màn chờ và huỷ
Bấm "Export Excel" SHALL hiện màn chờ phủ màn đang xem, kể cả drawer, với câu "Preparing data for export. Please wait." và chỉ có nút "Cancel"; nút xuất bị chặn tới khi xong. Xong thì file tự tải về và màn chờ đóng. Bấm "Cancel" hoặc rời trang khi đang chờ thì không có file và yêu cầu lấy dữ liệu bị huỷ. Nguồn: BR9.6, AC9.8.

#### Scenario: Huỷ khi đang chờ
- **WHEN** người xem bấm "Export Excel" rồi bấm "Cancel" khi màn chờ đang hiện
- **THEN** màn chờ đóng, không có file tải về, và yêu cầu lấy dữ liệu xuất bị huỷ

#### Scenario: Bấm xuất hai lần
- **WHEN** màn chờ đang hiện
- **THEN** người xem không bấm được nút xuất lần nữa

### Requirement: Xuất lỗi
Lấy dữ liệu hoặc dựng file lỗi SHALL đóng màn chờ, không tải file, và báo "Couldn't export the file. Please try again.". Nguồn: BR9.6, US9 bảng giao diện.

#### Scenario: Hệ thống trả lỗi
- **WHEN** yêu cầu lấy dữ liệu xuất bị lỗi
- **THEN** màn chờ đóng, không có file, và màn báo "Couldn't export the file. Please try again."

### Requirement: Xuất danh sách người của khối Points và Activity
Danh sách người của khối Points và Activity của Organization Report SHALL có nút Export Excel theo cách xuất chung, theo khoảng, nhóm đang mở, bộ lọc Group, Person và trạng thái lọc People with Points or Activities đang áp. Nguồn: BR9.1, BR21.7 (chuyển từ change `dashboard-sis-organization-activity`).

#### Scenario: Xuất khi đang lọc người có hoạt động
- **WHEN** danh sách đang lọc còn 3 người và người xem bấm "Export Excel" của danh sách
- **THEN** file có đúng 3 dòng đó
