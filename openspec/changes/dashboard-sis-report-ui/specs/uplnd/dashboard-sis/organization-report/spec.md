# Spec Delta

## Purpose

Organization Report cho L&D và quản lý xem tình hình học theo cơ cấu nhóm: tổng quan 13 chỉ số, so sánh nhóm, chi tiết một nhóm với nhóm con, người và khoá, đi sâu từ một chỉ số đếm tới đúng lượt hoặc người tạo nên con số, và liên kết sang Training Report. Nguồn: PRD LMS-F003 v1.4, US4, US5, US8 (BR8.2, BR8.3, BR8.4, BR8.7), US17.

## ADDED Requirements

### Requirement: Tổng quan 13 chỉ số
Màn tổng quan SHALL hiện 13 con số trong phạm vi xem theo bộ lọc đang áp: Total employees in scope, Employees assigned training, Training coverage, Assigned enrollments, Not started, In progress, Completed, Overdue, Enrollment completion rate, Participation rate, Average progress, Employees with overdue courses, Behind schedule. Behind schedule hiện như cờ thêm, không phải trạng thái thứ năm.

#### Scenario: Bốn trạng thái cộng bằng tổng
- **WHEN** màn tổng quan hiện số liệu
- **THEN** Not started, In progress, Completed và Overdue cộng lại bằng Assigned enrollments

#### Scenario: Chỉ số đếm bấm được
- **WHEN** người xem bấm một chỉ số đếm của tổng quan
- **THEN** màn mở danh sách đi sâu của chỉ số đó

### Requirement: Ghi chú khi lọc theo khoá hoặc lớp
Khi đang lọc Course, Course category hoặc Class, màn SHALL hiện cạnh Total employees in scope và Training coverage câu ghi chú của PRD rằng hai số này theo cơ cấu nhóm và phạm vi, không theo bộ lọc khoá, lớp.

#### Scenario: Lọc theo khoá
- **WHEN** người xem chọn một khoá ở bộ lọc Course
- **THEN** ghi chú "Total employees in scope and Training coverage follow the group structure and your scope, not the Course or Class filters." hiện cạnh hai chỉ số đó

### Requirement: Bảng so sánh nhóm
Dưới tổng quan SHALL có bảng so sánh với các cột Group, Employees assigned training, Participation rate, Average progress, Enrollment completion rate, mỗi dòng một nhóm cấp so sánh do Backend trả. Mặc định sắp theo tên nhóm tăng dần; bấm tiêu đề cột thì sắp tăng hoặc giảm theo cột đó ở phía server. Dưới bảng SHALL có câu "Row totals may differ from the parent group's figures because a person can belong to several groups or to none.".

#### Scenario: Sắp theo cột
- **WHEN** người xem bấm tiêu đề cột Participation rate
- **THEN** bảng tải lại theo cột đó, đổi chiều ở lần bấm tiếp theo, và vẫn giữ bộ lọc đang áp

#### Scenario: Chưa có cây nhóm
- **WHEN** tenant chưa có nhóm nào
- **THEN** bảng hiện "There are no groups in the structure yet." và khối chỉ số vẫn hiện số cấp công ty

#### Scenario: Mở nhóm từ bảng
- **WHEN** người xem bấm tên một nhóm trong bảng
- **THEN** màn chuyển sang chi tiết nhóm đó, giữ nguyên bộ lọc

### Requirement: Chọn nhóm ở bộ lọc Group
Ở màn tổng quan, chọn đúng một nhóm ở bộ lọc Group khi ô đang trống SHALL mở chi tiết nhóm đó. Chọn nhiều nhóm SHALL ở lại tổng quan và tính mọi con số, kể cả Total employees in scope, trên người của các nhóm đã chọn. Bỏ bớt nhóm cho tới khi còn một SHALL ở lại tổng quan.

#### Scenario: Một nhóm
- **WHEN** người xem chọn đúng nhóm Sales ở bộ lọc Group
- **THEN** màn mở chi tiết nhóm Sales

#### Scenario: Nhiều nhóm
- **WHEN** người xem chọn Sales và Finance
- **THEN** màn ở lại tổng quan với số tính trên hai nhóm đó

#### Scenario: Bỏ một trong hai nhóm
- **WHEN** người xem đang lọc Sales và Finance ở tổng quan rồi bỏ Finance
- **THEN** màn ở lại tổng quan với số tính trên nhóm Sales

### Requirement: Chi tiết một nhóm
Chi tiết nhóm SHALL hiện đường dẫn nhóm từ gốc (mỗi cấp bấm được để mở nhóm đó) và 13 con số của nhóm gồm cả nhánh con. Bộ lọc Group ở màn này SHALL chỉ liệt kê nhóm con của nhóm đang mở, và xoá bộ lọc SHALL NOT đóng nhóm đang mở. Breadcrumb về tổng quan Organization Report SHALL giữ bộ lọc đang áp.

#### Scenario: Đường dẫn nhóm
- **WHEN** người xem mở nhóm Hà Nội nằm dưới Sales
- **THEN** đầu màn hiện đường dẫn Sales / Hà Nội, bấm Sales thì mở chi tiết Sales

#### Scenario: Xoá bộ lọc ở chi tiết nhóm
- **WHEN** người xem đang ở chi tiết nhóm Sales có lọc khoảng ngày và bấm "Clear filters"
- **THEN** bộ lọc trở về trống và màn vẫn là chi tiết nhóm Sales

#### Scenario: Breadcrumb giữ bộ lọc
- **WHEN** người xem đang ở chi tiết nhóm Sales có lọc khoảng ngày 01/10/2026 đến 31/10/2026 và bấm "Organization Report" trên breadcrumb
- **THEN** tổng quan mở với cùng khoảng ngày

### Requirement: Bảng nhóm con
Chi tiết nhóm SHALL có bảng nhóm con trực tiếp cùng cột, cách sắp và ghi chú như bảng so sánh. Bảng SHALL ẩn khi nhóm không có nhóm con trong phạm vi xem. Bấm tên nhóm con SHALL mở chi tiết nhóm con và đường dẫn thêm một cấp.

#### Scenario: Nhóm lá
- **WHEN** nhóm đang mở không có nhóm con
- **THEN** không hiện bảng nhóm con

### Requirement: Danh sách người của nhóm
Chi tiết nhóm SHALL có danh sách người với các cột Full name, Group, Required courses, Completed, In progress, Overdue, Not started, Behind schedule, Average progress; mặc định sắp theo Overdue giảm dần, sắp được theo cột, có phân trang và ô tìm "Search by full name". Khi lọc ngày, danh sách vẫn gồm mọi thành viên, số của từng người chỉ tính lượt khớp.

#### Scenario: Tìm theo họ tên
- **WHEN** người xem gõ "Lan" vào ô tìm
- **THEN** danh sách chỉ còn người có họ tên chứa "Lan" và về trang đầu

#### Scenario: Mặc định sắp theo quá hạn
- **WHEN** danh sách mở lần đầu
- **THEN** người có nhiều khoá quá hạn nhất đứng đầu

### Requirement: Danh sách khoá của nhóm
Chi tiết nhóm SHALL có danh sách khoá được phân bổ cho người của nhóm với các cột Course, Learners, Learner completion rate, Average progress, Overdue, có phân trang. Tên khoá liên kết sang Training Report theo yêu cầu "Liên kết sang Training Report".

#### Scenario: Danh sách khoá
- **WHEN** nhóm có người được giao ba khoá
- **THEN** danh sách hiện ba dòng, mỗi dòng tính trên người của nhóm

### Requirement: Liên kết sang Training Report
Khi người xem có quyền xem Training Report, chi tiết nhóm SHALL có liên kết "Courses and classes in Training Report" mở màn gộp Training Report lọc theo nhóm đang mở, và tên khoá ở danh sách khoá của nhóm SHALL mở chi tiết khoá đó ở Training Report lọc theo nhóm. Màn đích giữ bộ lọc của màn nguồn theo PRD BR8.2, gồm bộ lọc ngày ghi danh, trừ ô lọc không áp ở màn đích. Không có quyền thì SHALL NOT hiện liên kết.

#### Scenario: Từ nhóm sang Training Report
- **WHEN** người có quyền cả hai loại đang xem nhóm A, lọc ngày ghi danh 01/10/2026 đến 31/10/2026, và bấm liên kết sang Training Report
- **THEN** Training Report mở với bộ lọc Group là A và cùng khoảng ngày, danh sách khoá chỉ gồm khoá có lượt của người nhóm A trong khoảng đó

#### Scenario: Từ khoá của nhóm sang chi tiết khoá
- **WHEN** người có quyền cả hai loại bấm tên khoá K trong danh sách khoá của nhóm A
- **THEN** chi tiết khoá K của Training Report mở với bộ lọc Group là A

#### Scenario: Chỉ có quyền Organization Report
- **WHEN** người chỉ có quyền Organization Report xem chi tiết nhóm A
- **THEN** không có liên kết nào sang Training Report và tên khoá là chữ thường


### Requirement: Đi sâu từ một chỉ số đếm
Bấm một chỉ số đếm SHALL mở drawer bên phải trên màn đang xem, không chuyển trang. Tiêu đề SHALL ghi tên chỉ số và con số, ví dụ "Overdue enrollments: 4". Bảng có các cột Full name, Group, Course, Class, Status, Progress, Due date, có phân trang, số dòng bằng con số đã bấm; chỉ số đếm người thì mỗi dòng một người, cột Course liệt kê các khoá liên quan. Hạn học trống hiện "No due date". Trạng thái drawer SHALL nằm trên URL.

#### Scenario: Đi sâu lượt quá hạn
- **WHEN** người xem bấm Overdue có giá trị 4
- **THEN** drawer mở với tiêu đề ghi Overdue và 4, bảng có đúng 4 dòng

#### Scenario: Tải lại khi đang mở drawer
- **WHEN** người xem tải lại trang khi drawer đang mở
- **THEN** màn mở lại cùng drawer đó với cùng bộ lọc

#### Scenario: Người không có lượt nào
- **WHEN** người xem đi sâu từ Total employees in scope và có người chưa được giao khoá nào
- **THEN** người đó có một dòng với các cột Course, Class, Status, Progress, Due date để trống

### Requirement: Mở hồ sơ học tập
Bấm họ tên một người ở danh sách người hoặc drawer SHALL mở hồ sơ học tập của LMS-F004 khi route có sẵn. Khi route chưa có, màn SHALL báo "This person doesn't have a learning profile yet." và giữ nguyên màn đang xem, kể cả drawer. Khi đang lọc ngày, chỗ mở hồ sơ SHALL có tooltip "The learning profile shows all enrollments, regardless of the date range.".

#### Scenario: Chưa có hồ sơ
- **WHEN** người xem bấm họ tên trong drawer khi LMS-F004 chưa có route
- **THEN** màn hiện thông báo chưa có hồ sơ và drawer vẫn mở
