# uplnd/dashboard-sis/report-cross-link Specification

## Purpose
Cho người xem chuyển từ một nhóm của Organization Report sang các khoá, lớp có người của nhóm đó ở Training Report, và ngược lại từ một khoá sang các nhóm, người được giao, mà vẫn giữ bộ lọc đang xem.

## Requirements

### Requirement: Liên kết từ một nhóm sang Training Report
Chi tiết một nhóm của Organization Report SHALL có liên kết mở Training Report với bộ lọc Group là nhóm đó, cộng mọi bộ lọc khác đang áp ở màn nguồn, kể cả Date range. Màn đích chỉ liệt kê khoá, lớp có người của nhóm, theo dữ liệu hệ thống trả về. Nguồn: US8, BR8.2, AC8.3.

#### Scenario: Mở liên kết khi đang lọc ngày
- **WHEN** Lan có quyền cả hai loại báo cáo, đang xem nhóm A với Date range từ 01/10/2026 tới 31/10/2026, và bấm liên kết sang Training Report
- **THEN** Training Report mở với bộ lọc Group A và Date range từ 01/10/2026 tới 31/10/2026

### Requirement: Liên kết từ một khoá sang Organization Report
Chi tiết một khoá của Training Report SHALL có liên kết mở Organization Report với bộ lọc Course là khoá đó, cộng mọi bộ lọc khác đang áp ở màn nguồn. Nguồn: US8, BR8.2.

#### Scenario: Mở liên kết từ khoá
- **WHEN** người xem có quyền cả hai loại báo cáo, đang xem khoá K của Training Report, và bấm liên kết sang Organization Report
- **THEN** Organization Report mở với bộ lọc Course K và các bộ lọc khác của màn nguồn

### Requirement: Liên kết chỉ hiện khi có quyền loại đích
Liên kết chéo SHALL chỉ hiện khi người xem có quyền xem loại báo cáo đích. Nguồn: BR8.2, AC8.4.

#### Scenario: Chỉ có quyền Organization Report
- **WHEN** Minh chỉ có quyền Organization Report và xem chi tiết nhóm A
- **THEN** màn không có liên kết nào sang Training Report
