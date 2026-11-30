# Spec Delta

## Purpose

Khối Points và Activity theo thời gian của Organization Report: tổng điểm Gamification và số Learning Activity hoàn thành của người trong phạm vi theo khoảng thời gian đã lọc, so với khoảng liền trước, kèm bảng theo nhóm và danh sách người. Nguồn: PRD LMS-F003 v1.4, US21 (BR21.1 đến BR21.7); dữ liệu điểm của Gamification LMS-F001.

## ADDED Requirements

### Requirement: Khối Points và Activity
Tổng quan và chi tiết một nhóm của Organization Report SHALL có khối "Points and Activities" với năm con số: Total Points, Total Activities, People with Points or Activities kèm tỷ lệ trên Total employees in scope, Average Points per person, Average Activities per person. Points, Activity là số nguyên; hai số trung bình một chữ số thập phân; mỗi số có tooltip cách tính và đơn vị. Tiêu đề khối SHALL ghi khoảng đang áp, ví dụ "01/11/2026 to 30/11/2026", hoặc "All time" khi không có Date range.

#### Scenario: Năm con số của một khoảng
- **WHEN** tenant có 10 nhân sự được tính, trong 01/11/2026 đến 30/11/2026 An được 50 điểm và 4 Activity, Bình 30 điểm check-in, Chi 20 điểm và 2 Activity, và L&D chọn khoảng đó
- **THEN** khối hiện Total Points 100, Total Activities 6, People with Points or Activities 3 với 30.0%, Average Points per person 10.0, Average Activities per person 0.6

#### Scenario: Không có khoảng thời gian
- **WHEN** L&D xoá Date range và mọi điểm đã ghi nhận là 160 điểm và 11 Activity
- **THEN** tiêu đề khối ghi "All time", khối hiện Total Points 160, Total Activities 11 và không có số so sánh

### Requirement: So với khoảng liền trước
Khi có Date range, mỗi con số của khối SHALL hiện kèm số của khoảng liền trước có cùng số ngày và kết thúc ngay trước ngày đầu, dạng "Previous (<từ> to <đến>): <số> · Change: <±x.x%>". Phần trăm SHALL hiện đúng giá trị Backend trả, có dấu cộng hoặc trừ; số của khoảng liền trước bằng 0 thì Change hiện "No data". Phần trăm của People with Points or Activities tính trên số người.

#### Scenario: Khoảng tháng 11
- **WHEN** khoảng 01/11/2026 đến 30/11/2026 như trên và khoảng 02/10/2026 đến 31/10/2026 có 60 điểm, 5 Activity, 2 người
- **THEN** Total Points hiện "Previous (02/10/2026 to 31/10/2026): 60 · Change: +66.7%" và People with Points or Activities có Change +50.0%

#### Scenario: Khoảng trước bằng 0
- **WHEN** khoảng liền trước có Total Points 0
- **THEN** Change của Total Points hiện "No data"

### Requirement: Bộ lọc áp vào khối Points và Activity
Khối SHALL dùng Date range chung của màn nhưng áp vào thời điểm cộng điểm và hoàn thành Activity, không vào ngày ghi danh, và SHALL theo nhóm đang mở, bộ lọc Group, Person và phạm vi xem. Khối SHALL NOT theo bộ lọc Course, Course category, Class; đổi các bộ lọc này SHALL NOT tải lại khối. Khối SHALL luôn có ghi chú bộ lọc của PRD theo có hay không có Date range.

#### Scenario: Lọc khoá không đổi khối
- **WHEN** L&D chọn Course K2 và khoảng 01/11/2026 đến 30/11/2026, và K2 không có lượt nào trong phạm vi
- **THEN** phần tính theo lượt báo bị lọc hết, còn khối vẫn hiện Total Points 100 kèm ghi chú khối không theo bộ lọc khoá, danh mục, lớp

#### Scenario: Lọc nhóm
- **WHEN** L&D bỏ bộ lọc Course và chọn Group Kinh doanh gồm An và Bình
- **THEN** Total Points của khối là 80

#### Scenario: Quản lý phạm vi nhánh
- **WHEN** Minh có phạm vi My branches quản lý nhóm Kinh doanh gồm Minh, An, Bình và 2 người không có hoạt động, và Minh có 15 điểm trong khoảng
- **THEN** khối của Minh hiện Total Points 80, People with Points or Activities 2 với 50.0%, không tính điểm của Minh

### Requirement: Bảng theo nhóm của khối
Khối SHALL có bảng By group, mỗi dòng một nhóm con trực tiếp của nhóm đang xem (ở tổng quan là nhóm cấp so sánh), với các cột Group, Points, Activities, People with Points or Activities của khoảng đang lọc, cộng dồn nhánh con. Bảng sắp được theo từng cột, mặc định theo tên nhóm, có phân trang, ghi chú tổng các dòng có thể khác số của khối, và không có số của khoảng liền trước. Nhóm không có nhóm con thì SHALL hiện "This group has no sub-groups." thay bảng.

#### Scenario: Hai nhóm cấp đầu
- **WHEN** An và Bình thuộc Kinh doanh, Chi thuộc Kỹ thuật, khoảng như trên
- **THEN** bảng có dòng Kinh doanh 80, 4, 2 và dòng Kỹ thuật 20, 2, 1

### Requirement: Danh sách người của khối
Khối SHALL có danh sách People, mỗi dòng một người trong phạm vi với Full name, Group, Points, Activities của khoảng đang lọc, gồm cả người có 0. Danh sách sắp được theo từng cột, mặc định theo họ tên, có phân trang. Bấm họ tên SHALL theo hành vi mở hồ sơ học tập của Organization Report.

#### Scenario: Gồm cả người có 0
- **WHEN** tenant có 10 nhân sự và chỉ An, Bình, Chi có hoạt động trong khoảng
- **THEN** danh sách có 10 dòng, bảy người còn lại có Points 0 và Activities 0

### Requirement: Lọc người có Points hoặc Activity
Bấm số People with Points or Activities SHALL chuyển khối sang danh sách People chỉ còn người tạo nên con số đó, kèm ghi chú đang lọc và lối "Show everyone" để bỏ lọc; số dòng bằng con số. Trạng thái lọc SHALL nằm trên URL. Total Points, Total Activities và hai số trung bình SHALL NOT bấm được.

#### Scenario: Bấm số người có hoạt động
- **WHEN** L&D bấm People with Points or Activities có giá trị 3
- **THEN** danh sách People còn đúng 3 dòng An, Bình, Chi
- **AND** bấm "Show everyone" thì danh sách có lại 10 dòng

### Requirement: Ghi chú Gamification hoặc Points đang tắt
Khi tenant tắt Gamification, khối SHALL vẫn hiện số đã ghi nhận kèm "Gamification is off, so these figures no longer increase.". Khi Gamification bật mà Points tắt, khối SHALL hiện "Points are off, so Total Points no longer increases.". Ghi chú "Figures include blocked users, so they may differ from the Gamification leaderboard." SHALL luôn hiện.

#### Scenario: Points đang tắt
- **WHEN** tenant tắt Points nhưng vẫn bật Gamification
- **THEN** khối vẫn hiện số đã ghi nhận kèm "Points are off, so Total Points no longer increases."

### Requirement: Ghi chú theo khoảng thời gian
Khi khoảng đang lọc nằm trọn trước lần đầu tenant bật Gamification, khối SHALL hiện "Gamification wasn't enabled during this date range.". Khi khoảng cắt ngang ngày bật lần đầu, khối SHALL hiện câu ngày bật lần đầu của PRD. Khi khoảng chứa hôm nay, khối SHALL hiện "This date range includes today; figures are counted up to the last update.".

#### Scenario: Khoảng cắt ngang ngày bật
- **WHEN** tenant bật Gamification lần đầu ngày 01/09/2026 và L&D chọn 15/08/2026 đến 15/09/2026
- **THEN** khối hiện "Gamification was first enabled on 01/09/2026; earlier dates have no data."

#### Scenario: Khoảng trước khi bật
- **WHEN** tenant bật Gamification lần đầu ngày 01/09/2026 và L&D chọn 01/08/2026 đến 31/08/2026
- **THEN** cả năm con số là 0 kèm "Gamification wasn't enabled during this date range."

### Requirement: Tenant chưa có dữ liệu Gamification
Khi tenant chưa từng bật Gamification, khối SHALL vẫn hiện với năm con số bằng 0 (tỷ lệ và trung bình tính trên Total employees in scope, mẫu số 0 thì "No data"), danh sách People với mọi người ở 0, và ghi chú "Gamification wasn't enabled during this date range.". Khối SHALL NOT làm hỏng hay ẩn các khối khác của màn.

#### Scenario: Tenant chưa bật Gamification
- **WHEN** người kiểm thử mở tổng quan với tình huống tenant chưa từng bật Gamification
- **THEN** khối Points và Activity hiện năm số 0 kèm ghi chú chưa bật, còn 13 chỉ số và bảng so sánh nhóm vẫn hiện bình thường

### Requirement: Khối Points và Activity tải độc lập
Khối SHALL có trạng thái tải, lỗi và nút "Reload" riêng như mọi khối khác của shell. Bảng so sánh nhóm và danh sách người của nhóm SHALL NOT có cột Points hay Activities.

#### Scenario: Lỗi tải khối
- **WHEN** lần tải khối Points và Activity thất bại
- **THEN** khối hiện câu lỗi và nút "Reload", 13 chỉ số và bảng so sánh nhóm vẫn hiện số

### Requirement: Dữ liệu giả của khối Points và Activity nhất quán
Nguồn giả SHALL tính khối từ cùng người và nhóm của seed Organization Report, có sổ điểm theo thời điểm, và giữ: People with Points or Activities bằng số dòng khi lọc người có hoạt động; tổng Points của danh sách người bằng Total Points; tỷ lệ có mẫu số 0 là `null`. Nguồn giả SHALL cho thử được Gamification tắt, Points tắt và tenant chưa bật.

#### Scenario: Tổng danh sách bằng khối
- **WHEN** người kiểm thử cộng cột Points của mọi trang danh sách người từ nguồn giả
- **THEN** tổng bằng Total Points của khối
