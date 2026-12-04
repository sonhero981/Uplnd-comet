# uplnd/dashboard-sis/training-pass-rate Specification

## Purpose

Tỷ lệ đạt bài kiểm tra trong Training Report, để L&D và quản lý so kết quả học giữa các khoá, lớp và nhóm và nhận diện chỗ cần hỗ trợ.

## Requirements

### Requirement: Nơi hiện Test pass rate
Training Report SHALL hiện Test pass rate ở khối chỉ số và mỗi dòng của danh sách khoá ở màn gộp mọi khoá, ở khối chỉ số của màn khoá, ở mỗi dòng của bảng theo lớp và bảng theo nhóm của khoá, và ở khối chỉ số của màn lớp. Giá trị lấy nguyên từ hệ thống, theo bộ lọc đang áp. Nguồn: BR11.2, AC11.1, AC11.2.

#### Scenario: So sánh giữa các lớp
- **WHEN** hệ thống trả Test pass rate 70.0 cho lớp L1 và 66.7 cho lớp L2 của khoá K, 69.2 cho khoá K
- **THEN** bảng theo lớp hiện "70.0%" và "66.7%", và khối chỉ số của khoá hiện "69.2%"

#### Scenario: Màn gộp
- **WHEN** người xem mở màn gộp mọi khoá
- **THEN** khối chỉ số gộp và mỗi dòng của danh sách khoá có Test pass rate

### Requirement: Sắp theo Test pass rate
Cột Test pass rate của danh sách khoá, bảng theo lớp và bảng theo nhóm SHALL sắp được bằng cách bấm tiêu đề cột. Nguồn: US11 bảng giao diện, BR22.4.

#### Scenario: Sắp bảng theo lớp
- **WHEN** người xem bấm tiêu đề cột Test pass rate của bảng theo lớp
- **THEN** hệ thống sắp lại bảng theo cột đó

### Requirement: Tooltip và giá trị rỗng của Test pass rate
Test pass rate SHALL có tooltip "Passed results divided by scored results, counting only tests with a pass mark and using the highest-scoring attempt. The pass mark doesn't affect course completion.". Khoá, lớp hay nhóm không có kết quả hợp lệ thì hiện "No data", không hiện 0%. Nguồn: BR11.1, BR0.9, AC11.3.

#### Scenario: Khoá không có bài có ngưỡng đạt
- **WHEN** khoá K3 chỉ có Quiz và Case Study, người xem mở khoá K3
- **THEN** Test pass rate hiện "No data"
