# uplnd/dashboard-sis/organization-report Specification

## Purpose
Organization Report trên UpLMS Ops: L&D và quản lý xem tình hình học theo cơ cấu nhóm của Group, từ tổng quan toàn phạm vi xuống từng nhóm, nhóm con, từng người và đúng danh sách người tạo nên một con số.

## Requirements

### Requirement: Tổng quan 13 chỉ số
Màn tổng quan của Organization Report SHALL hiện 13 con số trong phạm vi xem: Total employees in scope, Employees assigned training, Training coverage, Assigned enrollments, bốn số Not started, In progress, Completed, Overdue, Enrollment completion rate, Participation rate, Average progress, Employees with overdue courses, Behind schedule. Giá trị lấy nguyên từ hệ thống, theo bộ lọc đang áp. Nguồn: US4, BR4.1, BR4.2, AC4.1.

#### Scenario: Mở tổng quan
- **WHEN** L&D có phạm vi Entire company mở Organization Report và hệ thống trả Total employees 10, Employees assigned 8, coverage 80.0, Assigned enrollments 12, bốn trạng thái 3, 4, 3, 2
- **THEN** khối chỉ số hiện đủ 13 ô với các giá trị đó, coverage là "80.0%", nhãn bằng tiếng Anh

#### Scenario: Lọc theo khoảng ngày
- **WHEN** L&D chọn Date range từ 01/10/2026 tới 31/10/2026
- **THEN** khối chỉ số tải lại theo khoảng đó, và Total employees in scope hiện đúng giá trị hệ thống trả cho khoảng đó

### Requirement: Bảng so sánh nhóm
Dưới tổng quan, màn SHALL có bảng so sánh với các cột Group, Employees assigned training, Participation rate, Average progress, Enrollment completion rate. Mỗi dòng là một nhóm do hệ thống trả về: nhóm cấp ngay dưới gốc với phạm vi Entire company, hoặc các nhóm người xem được gán trực tiếp với phạm vi My branches. Bảng có phân trang. Nguồn: US4, BR3.1, BR4.4, BR4.6, AC3.2, AC4.5.

#### Scenario: Thứ tự mặc định và sắp theo cột
- **WHEN** L&D mở bảng so sánh rồi bấm tiêu đề cột Participation rate
- **THEN** mặc định bảng xếp theo tên nhóm tăng dần, và sau khi bấm thì hệ thống sắp lại theo Participation rate, bấm lần nữa thì đảo chiều

#### Scenario: Ghi chú dưới bảng
- **WHEN** bảng so sánh có ít nhất một dòng
- **THEN** dưới bảng hiện "Row totals may differ from the parent group's figures because a person can belong to several groups or to none."

#### Scenario: Tenant chưa có cây nhóm
- **WHEN** tenant chưa có nhóm nào trong cơ cấu
- **THEN** bảng so sánh hiện "There are no groups in the structure yet." và khối chỉ số vẫn hiện số cấp công ty

#### Scenario: Bấm tên nhóm
- **WHEN** L&D bấm tên một nhóm trong bảng so sánh
- **THEN** màn chuyển sang chi tiết của nhóm đó, giữ khoảng ngày đang lọc

### Requirement: Chi tiết một nhóm
Chi tiết một nhóm SHALL có đường dẫn nhóm từ gốc tới nhóm đang xem, mỗi cấp bấm được để mở nhóm đó, và 13 con số của nhóm gồm cả nhánh con, cùng tên và cách hiện như tổng quan. Mở chi tiết của một nhóm ngoài phạm vi xem thì hiện trạng thái ngoài phạm vi. Nguồn: US5, BR5.1, AC5.1, AC8.6.

#### Scenario: Mở một nhóm
- **WHEN** người xem bấm nhóm P ở bảng so sánh
- **THEN** màn hiện đường dẫn nhóm tới P và 13 con số của P

#### Scenario: Bấm một cấp của đường dẫn
- **WHEN** người xem đang ở chi tiết nhóm P1 và bấm P trên đường dẫn nhóm
- **THEN** màn mở chi tiết nhóm P

### Requirement: Bảng nhóm con
Chi tiết một nhóm SHALL có bảng nhóm con trực tiếp, cùng cột, cách sắp, phân trang và ghi chú như bảng so sánh, chỉ khi nhóm có nhóm con trong phạm vi xem. Bấm một nhóm con thì mở chi tiết nhóm con đó và đường dẫn nhóm thêm một cấp, lặp lại được tới nhóm thấp nhất. Nguồn: BR5.5, AC5.1.

#### Scenario: Nhóm có nhóm con
- **WHEN** người xem mở nhóm P có hai nhóm con P1, P2 trong phạm vi
- **THEN** bảng nhóm con có đúng hai dòng P1 và P2

#### Scenario: Nhóm không có nhóm con
- **WHEN** người xem mở một nhóm không có nhóm con trong phạm vi
- **THEN** màn không có bảng nhóm con

### Requirement: Danh sách người của nhóm
Chi tiết một nhóm SHALL có danh sách người với các cột Full name, Group, Required courses, Completed, In progress, Overdue, Not started, Behind schedule, Average progress. Mặc định xếp theo số khoá quá hạn giảm dần, sắp được theo từng cột, có phân trang và ô tìm theo họ tên với placeholder "Search by full name". Khi lọc khoảng ngày, danh sách vẫn gồm mọi thành viên trong phạm vi. Nguồn: BR5.2, AC5.2, AC5.3.

#### Scenario: Thứ tự mặc định
- **WHEN** người xem mở chi tiết nhóm P có An 2 khoá quá hạn, Bình 0, Chi 2
- **THEN** danh sách xếp An, Chi, Bình

#### Scenario: Tìm theo họ tên
- **WHEN** người xem gõ "An" vào ô tìm
- **THEN** danh sách chỉ gồm người có họ tên khớp, theo cách tìm của hệ thống, và về trang đầu

### Requirement: Danh sách khoá của nhóm
Chi tiết một nhóm SHALL có danh sách khoá được phân bổ cho người trong nhóm, với các cột Course, Learners, Learner completion rate, Average progress, Overdue, có phân trang. Nguồn: US5 bảng giao diện.

#### Scenario: Xem danh sách khoá
- **WHEN** người xem mở chi tiết nhóm P
- **THEN** danh sách khoá hiện các khoá của người trong P với năm cột trên

### Requirement: Đi sâu từ một chỉ số đếm
Mỗi chỉ số đếm của tổng quan và chi tiết nhóm SHALL bấm được để mở danh sách đi sâu trong cùng phạm vi và bộ lọc. Danh sách có tiêu đề ghi tên chỉ số và con số đã bấm, các cột Full name, Group, Course, Class, Status, Progress, Due date, có phân trang, và số dòng đúng bằng con số. Hạn học trống hiện "No due date". Nguồn: BR5.3, AC5.3.

#### Scenario: Bấm số lượt quá hạn
- **WHEN** người xem bấm số 4 của Overdue ở chi tiết nhóm P
- **THEN** danh sách đi sâu có tiêu đề "Overdue enrollments: 4" và đúng 4 dòng, mỗi dòng một người với một khoá

#### Scenario: Bấm chỉ số đếm người
- **WHEN** người xem bấm Total employees in scope là 6
- **THEN** danh sách có đúng 6 dòng, mỗi dòng một người, người không có lượt nào có các cột Course, Class, Status, Progress, Due date để trống

#### Scenario: Ô tỷ lệ không bấm được
- **WHEN** người xem bấm vào ô Training coverage
- **THEN** không có danh sách đi sâu nào mở ra

### Requirement: Mở hồ sơ học tập của một người
Bấm họ tên một người ở danh sách người hoặc danh sách đi sâu SHALL mở hồ sơ học tập của người đó thuộc LMS-F004. Hồ sơ chưa có thì báo "This person doesn't have a learning profile yet."; người xem không có quyền xem hồ sơ thì báo "You don't have permission to view this person's learning profile."; không mở trang lỗi và người xem vẫn ở danh sách. Nguồn: BR5.4, AC5.4, AC5.5.

#### Scenario: Mở được hồ sơ
- **WHEN** người xem có quyền xem hồ sơ của An theo LMS-F004 bấm tên An
- **THEN** hồ sơ học tập của An mở ra

#### Scenario: Hồ sơ không mở được
- **WHEN** người xem bấm tên An mà An chưa có hồ sơ học tập
- **THEN** màn báo "This person doesn't have a learning profile yet." và người xem vẫn ở danh sách

### Requirement: Hồ sơ không theo khoảng ngày
Khi đang lọc khoảng ngày, chỗ mở hồ sơ học tập SHALL có tooltip "The learning profile shows all enrollments, regardless of the date range.", vì hồ sơ hiện mọi lượt của người, không theo bộ lọc. Không lọc thì không có tooltip này. Nguồn: BR17.8, AC17.6.

#### Scenario: Đang lọc khoảng ngày
- **WHEN** người xem đang lọc Date range và trỏ vào tên một người
- **THEN** tooltip ghi hồ sơ hiện mọi lượt, không theo khoảng ngày
