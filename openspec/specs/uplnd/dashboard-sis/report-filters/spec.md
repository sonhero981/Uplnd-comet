# uplnd/dashboard-sis/report-filters Specification

## Purpose
Bộ lọc chung Group, Person, Course, Course category, Class của mọi màn báo cáo trên UpLMS Ops, để người xem thu hẹp số liệu về đúng phạm vi cần xem mà không lộ dữ liệu ngoài phạm vi xem của mình.

## Requirements

### Requirement: Năm bộ lọc chọn nhiều
Mỗi màn báo cáo SHALL có năm bộ lọc Group, Person, Course, Course category, Class cạnh Date range. Mỗi bộ lọc chọn được nhiều giá trị, không bắt buộc, mặc định không chọn tức toàn bộ phạm vi xem. Giá trị trong một bộ lọc kết hợp theo hoặc, giữa các bộ lọc theo và. Bộ lọc áp cho mọi chỉ số, bảng và danh sách của màn đang xem cùng Date range. Nguồn: US8, BR8.1.

#### Scenario: Lọc kết hợp nhóm và khoá
- **WHEN** L&D chọn Group là A và B, Course là K ở tổng quan Organization Report
- **THEN** mọi khối của màn tải lại theo hai nhóm A, B và khoá K, với giá trị do hệ thống trả về

#### Scenario: Tải lại trang giữ bộ lọc
- **WHEN** người xem đã chọn Course K và tải lại trang
- **THEN** bộ lọc Course vẫn là K và số liệu vẫn theo K

### Requirement: Giá trị của bộ lọc theo phạm vi xem
Mỗi bộ lọc SHALL chỉ liệt kê giá trị trong phạm vi xem của người xem với loại báo cáo đang mở, theo danh sách hệ thống trả về. Mỗi bộ lọc có ô tìm theo tên theo cách tìm của hệ thống, và tải thêm khi cuộn tới cuối. Bộ lọc Group hiện đường dẫn đầy đủ từ gốc của mỗi nhóm và không có nhóm đã lưu trữ. Bộ lọc Course category chỉ liệt kê danh mục có khoá có lượt trong phạm vi. Nguồn: BR8.1, BR8.5, BR0.16, AC8.2, AC8.7.

#### Scenario: Quản lý mở bộ lọc Person
- **WHEN** Minh quản lý nhóm A, có phạm vi My branches, mở bộ lọc Person
- **THEN** danh sách chỉ có người trong nhóm A và nhánh con, không có Minh và người ngoài nhánh

#### Scenario: Tìm trong bộ lọc
- **WHEN** người xem gõ "Kinh" vào ô tìm của bộ lọc Group
- **THEN** danh sách chỉ còn các nhóm có tên khớp, mỗi nhóm hiện đường dẫn đầy đủ

### Requirement: Nút Clear filters
Màn báo cáo SHALL có nút "Clear filters" đưa năm bộ lọc và Date range về mặc định. Nút không đóng nhóm đang mở bằng cách bấm ở bảng hay đường dẫn nhóm. Nguồn: US8 bảng giao diện, BR8.7, AC9.7.

#### Scenario: Xoá bộ lọc ở chi tiết nhóm
- **WHEN** người xem đã mở nhóm A bằng cách bấm ở bảng so sánh, đang lọc Course K và Date range, rồi bấm "Clear filters"
- **THEN** màn vẫn ở chi tiết nhóm A, không còn bộ lọc nào, và số liệu tính trên mọi lượt của nhóm A

### Requirement: Nhóm đang mở và bộ lọc Group
Ở Organization Report, chọn đúng một nhóm ở bộ lọc Group của tổng quan SHALL mở chi tiết nhóm đó như bấm nhóm ở bảng; chọn từ hai nhóm trở lên thì ở lại tổng quan và mọi con số, kể cả Total employees in scope, tính trên người của các nhóm đã chọn. Ở chi tiết một nhóm, bộ lọc Group chỉ liệt kê nhóm con của nhóm đang mở. Nguồn: BR8.7, BR8.4, AC8.9.

#### Scenario: Chọn đúng một nhóm
- **WHEN** Lan chọn đúng nhóm A ở bộ lọc Group của tổng quan
- **THEN** màn chuyển sang chi tiết nhóm A

#### Scenario: Chọn hai nhóm
- **WHEN** Lan chọn nhóm A và nhóm B ở bộ lọc Group của tổng quan
- **THEN** màn ở lại tổng quan và Total employees in scope là số hệ thống trả cho hai nhóm đó

#### Scenario: Bộ lọc Group ở chi tiết nhóm
- **WHEN** người xem ở chi tiết nhóm P có hai nhóm con P1, P2 và mở bộ lọc Group
- **THEN** bộ lọc chỉ liệt kê P1 và P2

### Requirement: Ghi chú khi lọc Course hoặc Class ở Organization Report
Ở Organization Report, khi có bộ lọc Course hoặc Class, màn SHALL hiện cạnh Total employees in scope và Training coverage câu "Total employees in scope and Training coverage follow the group structure and your scope, not the Course or Class filters. Coverage counts people assigned any course, within the date range if one is set, so it may not equal Employees assigned training divided by Total employees.". Không lọc Course hay Class thì không có câu này. Nguồn: BR8.4, AC8.1.

#### Scenario: Lọc theo khoá
- **WHEN** L&D chọn Course K ở Organization Report
- **THEN** cạnh Total employees in scope và Training coverage hiện câu ghi chú trên

### Requirement: Bộ lọc ra rỗng hoặc ngoài phạm vi
Bộ lọc làm phần tính theo lượt không còn dữ liệu SHALL làm màn báo "No data matches the filters. Try removing some filters.", không báo lỗi. Đường dẫn mang giá trị bộ lọc ngoài phạm vi xem thì màn báo "This data is outside the scope you can view." và không hiện số liệu của giá trị đó. Nguồn: BR8.3, AC8.5, AC8.6.

#### Scenario: Lọc hết dữ liệu
- **WHEN** không ai trong nhóm A học khoá K2 và L&D chọn Group A với Course K2
- **THEN** màn báo "No data matches the filters. Try removing some filters."

#### Scenario: Đường dẫn có nhóm ngoài phạm vi
- **WHEN** Minh có phạm vi My branches, không quản lý nhóm B, mở đường dẫn Organization Report có bộ lọc Group B
- **THEN** màn không hiện số liệu nào của nhóm B và báo "This data is outside the scope you can view."
