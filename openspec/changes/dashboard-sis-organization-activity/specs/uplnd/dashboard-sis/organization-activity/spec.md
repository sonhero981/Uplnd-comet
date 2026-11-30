# Spec Delta

## Purpose

Khối Points và Activity theo thời gian của Organization Report, để L&D và quản lý đánh giá mức độ tham gia học của toàn công ty, từng nhóm và từng người trong một khoảng thời gian và so với khoảng liền trước.

## ADDED Requirements

### Requirement: Khối Points và Activity
Tổng quan và chi tiết một nhóm của Organization Report SHALL có khối Points và Activity với năm con số theo dữ liệu hệ thống trả về: Total Points, Total Activities, People with Points or Activities kèm tỷ lệ, Average Points per person, Average Activities per person. Mỗi số có tooltip cách tính và đơn vị. Points và Activities là số nguyên, hai số trung bình có một chữ số thập phân. Khối không có bộ chọn kỳ riêng. Nguồn: BR21.1, BR21.2, AC21.1.

#### Scenario: Có khoảng thời gian
- **WHEN** L&D chọn Date range từ 01/11/2026 tới 30/11/2026 và hệ thống trả Total Points 100, Total Activities 6, People 3 với tỷ lệ 30.0, Average Points 10.0, Average Activities 0.6
- **THEN** khối hiện các số đó, tỷ lệ là "30.0%"

### Requirement: Tiêu đề khoảng của khối
Tiêu đề khối SHALL ghi khoảng đang áp, ví dụ "01/11/2026 to 30/11/2026"; khi Date range trống thì ghi "All time". Nguồn: US21 bảng giao diện, BR21.4.

#### Scenario: Bộ lọc trống
- **WHEN** người xem mở tổng quan không có Date range
- **THEN** tiêu đề khối ghi "All time"

### Requirement: Số của khoảng liền trước
Khi có Date range, mỗi con số của khối SHALL kèm số của khoảng liền trước và phần trăm tăng giảm theo dạng "Previous (<từ> to <đến>): <số> · Change: <±x.x%>", lấy từ hệ thống. Phần trăm không có giá trị thì hiện "No data". Khi Date range trống thì không có số so sánh. Nguồn: BR21.1, BR21.4, AC21.1, AC21.2.

#### Scenario: Có số so sánh
- **WHEN** khoảng liền trước từ 02/10/2026 tới 31/10/2026 có Total Points 60 và Change là +66.7
- **THEN** cạnh Total Points hiện "Previous (02/10/2026 to 31/10/2026): 60 · Change: +66.7%"

#### Scenario: Khoảng liền trước bằng 0
- **WHEN** số của khoảng liền trước là 0
- **THEN** phần trăm hiện "No data"

### Requirement: Phạm vi bộ lọc của khối
Khối, bảng theo nhóm và danh sách người của khối SHALL chỉ theo Date range, nhóm đang mở và bộ lọc Group, Person; không theo Course, Course category, Class. Đổi Course, Course category hay Class thì khối không tải lại. Khi phần tính theo lượt bị lọc hết, khối vẫn hiện số của nó. Nguồn: BR21.3, BR8.3, AC21.4.

#### Scenario: Lọc theo khoá
- **WHEN** L&D đang xem khối với Total Points 100 rồi chọn Course K2
- **THEN** khối không tải lại và vẫn hiện Total Points 100

#### Scenario: Lọc theo nhóm
- **WHEN** L&D chọn Group là Kinh doanh
- **THEN** khối tải lại theo nhóm Kinh doanh

### Requirement: Ghi chú cách tính của khối
Khối SHALL luôn có một câu ghi chú cách tính theo việc có Date range hay không, và luôn có câu ghi chú rằng số gồm người bị Block nên có thể khác bảng xếp hạng Gamification. Câu chữ lấy nguyên từ bảng giao diện của PRD US21. Nguồn: US21 bảng giao diện, BR21.3.

#### Scenario: Có khoảng
- **WHEN** người xem đang lọc Date range
- **THEN** khối hiện "Points and Activities are counted by when points were awarded and activities were completed in the selected date range, not by enrollment date. This block ignores the Course, Course category and Class filters."
- **AND** khối hiện "Figures include blocked users, so they may differ from the Gamification leaderboard."

#### Scenario: Không có khoảng
- **WHEN** Date range trống
- **THEN** khối hiện "Points and Activities are counted over all time. This block ignores the Course, Course category and Class filters."

### Requirement: Ghi chú ngoại lệ của Gamification
Khối SHALL hiện ghi chú theo cờ hệ thống trả về cho năm trường hợp: khoảng chứa hôm nay, Gamification tắt, Points tắt, khoảng nằm trọn trước lần bật đầu, khoảng cắt ngang ngày bật đầu. Câu chữ lấy nguyên từ bảng giao diện của PRD US21. Không có cờ nào thì không có ghi chú này. Nguồn: BR21.4, BR21.6, AC21.2, AC21.5.

#### Scenario: Khoảng chứa hôm nay
- **WHEN** hệ thống báo khoảng đang lọc chứa ngày hiện tại
- **THEN** khối hiện "This date range includes today; figures are counted up to the last update."

#### Scenario: Gamification tắt
- **WHEN** hệ thống báo Gamification đang tắt
- **THEN** khối hiện "Gamification is off, so these figures no longer increase."

#### Scenario: Khoảng trước lần bật đầu
- **WHEN** khoảng đang lọc nằm trọn trước lần đầu tenant bật Gamification
- **THEN** khối hiện "Gamification wasn't enabled during this date range."

#### Scenario: Points tắt
- **WHEN** hệ thống báo Points đang tắt
- **THEN** khối hiện "Points are off, so Total Points no longer increases."

#### Scenario: Cắt ngang ngày bật lần đầu
- **WHEN** khoảng đang lọc cắt ngang ngày bật lần đầu 01/09/2026
- **THEN** khối hiện "Gamification was first enabled on 01/09/2026; earlier dates have no data."

### Requirement: Bảng theo nhóm của khối
Khối SHALL có bảng theo nhóm với các cột Group, Points, Activities, People with Points or Activities, mỗi dòng một nhóm con trực tiếp của nhóm đang xem, cộng dồn nhánh con. Tiêu đề bảng ghi khoảng đang áp. Bảng mặc định theo tên nhóm, sắp được theo cột, có phân trang, có ghi chú tổng các dòng có thể khác số của khối. Nhóm không có nhóm con thì không có bảng. Bảng không có số của khoảng liền trước. Nguồn: BR21.5, AC21.3.

#### Scenario: Hai nhóm cấp dưới gốc
- **WHEN** hệ thống trả Kinh doanh 80, 4, 2 và Kỹ thuật 20, 2, 1
- **THEN** bảng theo nhóm của khối có hai dòng đó

### Requirement: Danh sách người của khối
Khối SHALL có danh sách người với các cột Full name, Group, Points, Activities, gồm cả người có 0, mặc định theo họ tên, sắp được theo cột, có phân trang. Bấm họ tên thì mở hồ sơ học tập như ở Organization Report. Bảng so sánh nhóm và danh sách người của Organization Report không có cột Points, Activities. Nguồn: BR21.5, AC21.3.

#### Scenario: Gồm người có 0
- **WHEN** phạm vi có 10 người, 3 người có hoạt động
- **THEN** danh sách người của khối có 10 dòng, bảy người có Points 0 và Activities 0

### Requirement: Lọc danh sách theo People with Points or Activities
Bấm People with Points or Activities SHALL lọc tại chỗ danh sách người của khối, chỉ còn người tạo nên con số đó, số dòng bằng con số. Bấm lại hoặc bỏ lọc thì danh sách về đầy đủ. Trạng thái lọc nằm trên đường dẫn. Total Points, Total Activities và hai số trung bình không bấm được. Nguồn: BR21.7, AC21.3.

#### Scenario: Bấm số người
- **WHEN** People with Points or Activities là 3 và người xem bấm vào số đó
- **THEN** danh sách người của khối còn 3 dòng

### Requirement: Xuất danh sách người của khối
Danh sách người của khối SHALL có nút Export Excel theo cách xuất chung, theo khoảng, nhóm đang mở, bộ lọc Group, Person và trạng thái lọc People with Points or Activities đang áp. Nguồn: BR9.1.

#### Scenario: Xuất khi đang lọc người có hoạt động
- **WHEN** danh sách đang lọc còn 3 người và người xem bấm "Export Excel" của danh sách
- **THEN** file có đúng 3 dòng đó
