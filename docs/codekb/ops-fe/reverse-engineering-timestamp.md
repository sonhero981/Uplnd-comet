# Reverse Engineering Timestamp

## Run Record

- Date: 2026-11-26
- Commit: 7874dd341 (`origin/staging`, đầy đủ `7874dd341b17eae772dc0de078153e772a19f82e`, "fix: add error messages for 404|000406 and 404|630016", 2026-11-26 10:21 +0000)
- Base ref: `origin/staging` sau `git fetch origin`; working tree của `ops-fe` **không** được đọc hay ghi nhận.
- Cách đọc code: chỉ qua git (`git -C ../ops-fe show origin/staging:<path>`, `git grep -n <pat> origin/staging -- <paths>`, `ls-tree -r`, `diff --stat 40f66b247..origin/staging`, `merge-base --is-ancestor`), không checkout/pull/sửa repo. Không dùng CodeGraph.
- Chế độ: focused scan vùng **dashboard** (chuẩn bị LMS-F003: Dashboard, role form, menu/quyền, tầng dữ liệu, xử lý lỗi, wrapper `@ops/ui` cho báo cáo, theme/hook design system, mock), sâu; một agent, không dùng engine AI-DLC (fingerprint `unknown`). Kết quả: `areas/dashboard.md`.
- Store trước đó STALE: 11 commit chạm `analyzed.paths` cũ trong khoảng `40f66b247..7874dd341` (Group: My Group/My Team, Add Group ở lớp; CI runner; `libs/ui` Header, PageLayouts, GradeIcon, YourAnswer, checkbox scss). Đã sửa nhẹ 9 tệp chỗ các commit này làm sai (route My Group, `HomeRedirect`, dòng `useMenuData`, dòng `en.exceptions.json`, `test-result-package ^1.0.4`, runner CI, endpoint tracking/class group-assignments). `areas/group.md` chỉ được gắn cảnh báo "cũ", không quét lại.
- Theo luật focused scan cho store STALE: các path của `analyzed.paths` cũ **không** được kiểm lại lần này đã chuyển sang `shallow.paths`; path kiểm lại nằm ở `analyzed.paths` mới.
- Đối chiếu bắt buộc đã đọc: `.claude/CLAUDE.md`, `.claude/rules/01-code-placement.md`, `05-ui-and-styling.md`, `.claude/inventory/01-ui.md` (đầy đủ).
- Hạn chế: chưa chạy app, typecheck, lint; dòng của tệp chỉ grep (không đọc hết) ghi dạng `#Lx-Ly`. Ghi chú của `PrimarySegmented.tsx` về hai bản antd chưa được kiểm.

### Lần trước (2026-11-18)

- Date: 2026-11-18
- Commit: 40f66b247 (`origin/staging`, đầy đủ `40f66b247907f318fda9672656096781f13b1d54`, "Feature/uplnd sprint 3/group (#106)", 2026-11-17 15:33 +0700)
- Base ref: `origin/staging` sau `git fetch origin`; working tree của repo đang ở `main` và **không** được ghi nhận.
- Cách đọc code: chỉ qua git (`git -C E:/Upbase-comet/ops-fe show origin/staging:<path>`, `grep -n <pattern> origin/staging -- <paths>`, `ls-tree`), không checkout/pull/sửa repo. Không dùng CodeGraph để trích dẫn.
- Chế độ: focused scan vùng Group (LMS-F002), độ sâu Minimal ở phần còn lại; một agent (lead-only), không dùng engine AI-DLC (fingerprint `unknown`).
- Đối chiếu bắt buộc đã đọc: `.claude/CLAUDE.md`, `.claude/rules/01`, `03`, `07`, `08`, `features/group/CLAUDE.md` (đầy đủ). Các tệp `.claude/inventory/*`, `.claude/rules/02,04,05,06`, `.claude/commands|agents|docs` không quét, chỉ trỏ tới.
- Tệp đối chiếu ngoài repo: `fe-technical-design.md` v2.2 (một phần: §1, §2-§6, §8, §10, §13) và `prd.md` (front matter `version: 0.6`, vài AC/BR) của intent `261005-group`.
- Hạn chế: chưa chạy app, chưa chạy typecheck/lint; hành vi trên staging thật chưa kiểm.

## WIP branches

Nhánh remote chưa merge (`git branch -r --sort=-committerdate`, 2026-11-26). Chúng **không phải code hiện có**. Kiểm theo `git diff origin/staging...<nhánh>` lọc `features/dashboard|role`, `useMenuData`, `permission.ts`, `apis/dashboard|roles`, `report`, rồi so nội dung với staging (`git diff origin/staging <nhánh> -- <tệp>`).

| Nhánh | Commit cuối | Chạm dashboard/role/report? | Ghi chú |
|---|---|---|---|
| `origin/feature/uplnd-537` | 2026-11-25 `feat(uplnd-537): drop course search and Group column from member lists` | không có thay đổi mới (`permission.ts`, `useMenuData.tsx` giống hệt staging) | Group |
| `origin/feature/uplnd-sprint-4/group-terminology`, `.../my-group`, `origin/feature/uplnd-sprint-3/group` | 2026-11-17 … 11-20 | không có thay đổi mới (khác biệt ở `useMenuData`/`permission.ts` là bản cũ hơn staging, thiếu mục My Team) | đã squash vào staging |
| `origin/feature/uplnd-518-staging` | 2026-11-18 bump `test-result-package` 1.0.4 | `features/dashboard/package.json` giống staging | |
| `origin/chore/uplnd-513`, `origin/hotfix/uplnd-sprint-4/event-test(-fix-conflict)`, `origin/main`, `origin/feature/uplms-sprint-2/gamification-feature` | 2026-11-05 … 11-16 | khác staging ở `useMenuData`, `permission.ts`, `AddRole.tsx`, `dashboard/package.json` nhưng đều là **bản cũ hơn** (thiếu Group, `test-result-package ^1.0.2`) | không mang việc báo cáo |
| `origin/feature/manager-group` | 2026-10-26 | bản demo Group cũ | xem lần trước |

**Không có nhánh nào mang việc Report/Dashboard (LMS-F003).** `origin/feature/uplnd-sprint-3/uplnd-401-…` đã là tổ tiên của staging.

### WIP lần trước (2026-11-18)

Nhánh remote chưa merge, xếp theo `git branch -r --sort=-committerdate`. Chúng **không phải code hiện có**. Lưu ý: `origin/staging` có 13066 commit và merge-base với các nhánh dưới là `bb5df1b9a` (cũ), nên số "behind" vô nghĩa; so sánh dùng `git diff origin/staging...<nhánh>`.

| Nhánh | Commit cuối | Chạm vùng Group? | Ghi chú |
|---|---|---|---|
| `origin/chore/uplnd-513` | 2026-11-16 `chore(uplnd-514): upgrade vulnerable deps and clean up unused packages` | không (0 tệp `features/group`/`learner-group`) | nâng phụ thuộc, lint script; 3 commit trên merge-base |
| `origin/hotfix/uplnd-sprint-4/event-test` và `.../event-test-fix-conflict` | 2026-11-10 `fix: remove unused columns from event test and participants tables` | không | sửa bảng event test |
| `origin/feature/manager-group` | 2026-10-26 `feat: update ui group manager` (+ `feat: demo ui manager group`) | **có** (48 tệp thuộc `features/group`, kèm `useMenuData`, `package.json`) | bản demo UI chạy bằng mock mà `fe-technical-design.md` mô tả; nội dung đã được thay thế bằng feature Group trên staging (#106) nhưng nhánh chưa là tổ tiên của `origin/staging` |
| `origin/feature/uplnd-sprint-3/uplnd-401-gamification-points-based-levels`, `origin/feature/uplms-sprint-1|2/gamification-feature`, `origin/hotfix/uplms-sprint-2/edit-staff-profile-issues`, `origin/fix/uplms-sprint-1/grading-issues` | 2026-10-07 … 10-28 | không xét (không liên quan Group) | chưa kiểm chi tiết |

`origin/main` ở 2026-11-05 (`Merge Sprint 2: Gamification (#87)`) chưa có feature Group; `origin/staging` đã có.

Change OpenSpec đang mở trong repo ops-fe: `openspec/changes/uplnd-group-sprint-4` (chưa đọc).

## Scope of Analysis

```yaml
scope_version: 1
kind: partial
intent: codekb
fingerprint: unknown (không cài engine; độ mới = commit + analyzed.paths)
commit: 7874dd341
analyzed:
  paths:
    - .claude/CLAUDE.md
    - .claude/rules/01-code-placement.md
    - .claude/rules/05-ui-and-styling.md
    - .claude/inventory/01-ui.md
    - features/dashboard/package.json
    - features/dashboard/src/index.ts
    - features/dashboard/src/routes.tsx
    - features/dashboard/src/constants/
    - features/dashboard/src/pages/index.tsx
    - features/dashboard/src/components/chart-type-picker/index.tsx
    - features/dashboard/src/components/chart-filter/index.tsx#L1-L110
    - features/dashboard/src/components/charts/chart-grid/index.tsx#L1-L60
    - features/dashboard/src/components/charts/no-chart-content/index.tsx
    - features/dashboard/src/components/charts/bar-chart/ModalBarChartDetail.tsx#L1-L130
    - features/dashboard/src/components/charts/bar-chart/ModalBarChartDetail.tsx#L175-L260
    - features/dashboard/src/components/charts/bar-chart/PerformanceSummaryCard/PerformanceSummaryCard.tsx
    - features/role/package.json
    - features/role/src/index.ts
    - features/role/src/routes.tsx
    - features/role/src/constants/
    - features/role/src/components/roles/add-role/AddRole.tsx
    - features/role/src/pages/roles/index.tsx#L41-L41
    - features/group/src/routes.tsx
    - features/group/src/constant/index.ts#L1-L30
    - features/group/src/hooks/groupKeys.ts
    - features/group/src/hooks/useGroupPermissions.ts
    - features/group/src/hooks/useGroups.ts#L46-L56
    - features/group/src/hooks/useGroups.ts#L100-L194
    - features/group/src/components/groups/shared/PrimarySegmented.tsx
    - features/group/src/components/groups/shared/GroupEmptyState.tsx
    - features/group/src/components/groups/tabs/ReportTab.tsx
    - features/group/src/services/mock-state.ts#L17-L26
    - apps/ops-fe/src/apis/dashboard/index.ts
    - apps/ops-fe/src/apis/roles/index.ts
    - apps/ops-fe/src/apis/learner-group/index.ts#L215-L240
    - apps/ops-fe/src/apis/learner-group/index.ts#L315-L337
    - apps/ops-fe/src/index.tsx#L120-L175
    - apps/ops-fe/src/routes/HomeRedirect.tsx
    - apps/ops-fe/src/constants/sidebar.ts#L1-L30
    - apps/ops-fe/src/constants/sidebar.ts#L170-L187
    - apps/ops-fe/.env.example
    - libs/core/src/constants/permission.ts#L25-L31
    - libs/core/src/constants/permission.ts#L120-L180
    - libs/core/src/constants/permission.ts#L225-L236
    - libs/core/src/constants/permission.ts#L395-L406
    - libs/core/src/types/roles.ts#L1-L110
    - libs/core/src/types/dashboard/index.ts#L1-L30
    - libs/state/src/context/FeatureContext.tsx
    - libs/hooks/src/permission/useMenuData.tsx#L1-L78
    - libs/hooks/src/permission/useMenuData.tsx#L140-L230
    - libs/hooks/src/permission/useMenuData.tsx#L800-L925
    - libs/hooks/src/permission/useHasPermission.tsx
    - libs/hooks/src/permission/usePermissions.ts
    - libs/hooks/src/useTableQuery.tsx
    - libs/service/src/request.ts#L53-L66
    - libs/service/src/request.ts#L116-L125
    - libs/service/src/request.ts#L168-L279
    - libs/service/src/en.exceptions.json#L1-L40
    - libs/service/src/en.exceptions.json#L2250-L2380
    - libs/ui/src/common/permission-route/PermissionRoute.tsx
    - libs/ui/src/base/BaseDrawer.tsx#L1-L200
    - libs/ui/src/base/tabs/BaseTabs.tsx#L1-L40
    - libs/ui/src/base/BaseBadge/BaseBadge.tsx
    - libs/ui/src/base/statusBadge/StatusBadge.tsx
    - libs/ui/src/base/statusBadge/StatusBadge.scss#L1-L35
    - libs/ui/src/base/action/BaseActionCellV2.tsx#L1-L30
    - libs/ui/src/base/action/BaseActionPopover.tsx#L1-L30
    - libs/ui/src/base/modal/BaseModal.tsx#L1-L60
    - libs/ui/src/base/modal/ProcessingModal.tsx
    - libs/ui/src/common/NotData.tsx
    - libs/ui/src/common/graphic/EmptyStateGraphic.tsx#L1-L40
    - libs/ui/src/base/rangeDateTime/RangePicker.tsx#L1-L40
    - libs/ui/src/base/rangeDateTime/RangeDateTimePicker.tsx#L1-L30
    - libs/ui/src/base/select/HookFormSelectMultiple.tsx#L1-L50
    - libs/ui/src/base/select/BaseSelect.tsx#L1-L30
    - libs/ui/src/base/tooltip/Tooltip.tsx#L1-L25
    - libs/ui/src/common/InfoTooltip.tsx#L1-L20
    - libs/ui/src/base/Progress.tsx
    - libs/ui/src/base/progress-circle/ProgressCircle.tsx#L1-L60
    - libs/ui/src/common/progress-bar/Processbar.tsx#L1-L30
    - libs/ui/src/common/ChartHeader.tsx#L1-L25
    - libs/ui/src/base/card/Card.tsx#L1-L30
    - libs/ui/src/common/table/Table.tsx
    - libs/ui/src/common/LoadingTable.tsx
    - libs/ui/src/base/checkbox/HookFormCheckBoxGroup.tsx#L1-L60
    - libs/ui/src/layout/listFilter/ListFilterLayout.tsx#L1-L30
    - libs/ui/src/layout/page-layout/PageLayouts.tsx#L1-L25
    - libs/utils/src/helpers/export.ts#L265-L300
    - libs/utils/src/helpers/export.ts#L380-L443
    - libs/utils/src/helpers/export.ts#L575-L620
    - libs/styles/src/abstract/_tokens.scss#L1-L60
    - scripts/design-system-hook.mjs
    - configs/design-system.eslint.mjs
    - .github/workflows/deploy-staging.yml#L20-L26
  components:
    - dashboardModule
    - Dashboard
    - ChartTypePicker
    - ChartFilter
    - ChartGrid
    - NoChartContent
    - AddRole
    - BaseDrawer
    - Table
    - BaseTabs
    - BaseBadge
    - ProgressCircle
    - ProcessingModal
    - useTableFilters
    - exportDataToExcel
    - HomeRedirect
    - PermissionRoute
    - useHasPermission
    - useMenuData
shallow:
  paths:
    - features/dashboard/src/components/charts/
    - features/dashboard/src/pages/OperationDashboard.scss
    - features/role/src/components/roles/add-staff/
    - features/role/src/components/roles/detail/
    - features/role/src/components/roles/list-staff/
    - features/role/src/components/roles/list/
    - features/role/src/pages/
    - features/group/CLAUDE.md
    - features/group/package.json
    - features/group/src/index.ts
    - features/group/src/constant/index.ts
    - features/group/src/context/GroupDetailContext.tsx
    - features/group/src/pages/
    - features/group/src/hooks/useGroupDetail.ts
    - features/group/src/hooks/useGroupMutations.ts
    - features/group/src/hooks/useGroups.ts
    - features/group/src/hooks/useGroupMembers.ts
    - features/group/src/hooks/useGroupContent.ts
    - features/group/src/hooks/useSupervisors.ts
    - features/group/src/hooks/useMyTeam.ts
    - features/group/src/services/api-adapter.ts
    - features/group/src/services/api-adapter-members.ts
    - features/group/src/services/api-adapter-assign.ts
    - features/group/src/services/api-adapter-people.ts
    - features/group/src/services/api-adapter-relations.ts
    - features/group/src/services/group.service.ts
    - features/group/src/services/lifecycle.service.ts
    - features/group/src/services/mock-state.ts
    - features/group/src/services/mock-data.ts
    - features/group/src/types/index.ts
    - features/group/src/utils/group-list-url.ts
    - features/group/src/utils/server-error.ts
    - features/group/src/components/groups/GroupDetail/GroupDetail.tsx
    - features/group/src/components/groups/GroupList/GroupList.tsx
    - features/group/src/components/groups/GroupList/GroupListFilters.tsx
    - features/group/src/components/groups/GroupRowActions/GroupRowActions.tsx
    - features/group/src/components/groups/GroupTreeChart/useTreeDrag.ts
    - features/group/src/components/groups/GroupTreeChart/GroupTreeChart.tsx
    - features/group/src/components/groups/GroupLog/GroupLog.tsx
    - features/group/src/components/groups/ImportMembersModal/ImportMembersModal.tsx
    - features/group/src/components/groups/GroupForm/schema.ts
    - features/group/src/components/groups/AssignContentDialog/AssignContentDialog.tsx
    - features/group/src/components/groups/tabs/MembersTab.tsx
    - features/group/src/components/student/StudentGroupSection.tsx
    - apps/ops-fe/src/module-registry.ts
    - apps/ops-fe/src/index.tsx
    - apps/ops-fe/src/bootstrap.ts
    - apps/ops-fe/src/App.tsx
    - apps/ops-fe/src/routes/AppRouter.tsx
    - apps/ops-fe/src/services/auth.ts
    - apps/ops-fe/src/apis/learner-group/
    - apps/ops-fe/src/apis/user/index.ts
    - apps/ops-fe/src/components/access-denied/index.tsx
    - apps/ops-fe/src/constants/sidebar.ts
    - apps/ops-fe/package.json
    - apps/ops-fe/vite.config.ts
    - apps/ops-fe/tsconfig.json
    - apps/ops-fe/tsconfig.group-check.json
    - apps/ops-fe/public/IMPORT_GROUP_MEMBER_TEMPLATE.xlsx
    - libs/core/src/types/learner-group.ts
    - libs/core/src/types/learner-group-people.ts
    - libs/core/src/types/common.ts
    - libs/core/src/constants/permission.ts
    - libs/state/src/context/SidebarContext.tsx
    - libs/state/src/context/UserProvider.tsx
    - libs/service/src/request.ts
    - libs/service/src/en.exceptions.json
    - libs/hooks/src/permission/useTeamAccess.ts
    - libs/hooks/src/permission/useIsTeamManager.ts
    - libs/hooks/src/permission/useMenuData.tsx
    - libs/hooks/src/use-app-mutation.tsx
    - libs/hooks/src/index.ts
    - libs/HOC/src/with-auth-components.tsx
    - libs/ui/src/base/upload-file/ModalImport.tsx
    - features/notification/src/hooks/useRecipientGroups.ts
    - features/notification/src/components/notification/createNotiComponent/AddGroupToNoti.tsx
    - features/class-and-course/src/components/classes/profile/user/ListMentorClass.tsx
    - features/class-and-course/src/components/classes/profile/user/StudentList/ListStudent.tsx
    - features/class-and-course/src/components/classes/create/ListUser.tsx
    - features/user/src/components/student-profile/student-setting/index.tsx
    - features/schedule/src/routes.tsx
    - scripts/generate-customer.js
    - package.json
    - pnpm-workspace.yaml
    - tsconfig.base.json
    - .github/workflows/deploy-staging.yml
    - .husky/pre-commit
    - features/group/src/components/groups/GroupTreeChart/
    - features/group/src/components/groups/GroupQuickDrawer/
    - features/group/src/components/groups/GroupCreate/
    - features/group/src/components/groups/GroupForm/
    - features/group/src/components/groups/MoveGroupConfirm/
    - features/group/src/components/groups/AddMemberModal/
    - features/group/src/components/groups/AssignSupervisorModal/
    - features/group/src/components/groups/TransferResponsibilitiesModal/
    - features/group/src/components/groups/shared/
    - features/group/src/components/groups/tabs/
    - features/group/src/components/myTeam/
    - features/group/src/components/student/
    - features/group/src/services/
    - features/group/src/types/people.ts
    - features/group/src/hooks/useStudentSearch.ts
    - apps/ops-fe/src/apis/
    - apps/ops-fe/src/pages/
    - features/class-and-course/
    - features/user/
    - features/notification/
    - features/schedule/
    - features/gamification/
    - features/support/
    - features/grading/
    - features/department/
    - features/test/
    - features/certificate/
    - features/marketing/
    - features/working-schedule/
    - features/video-streaming/
    - features/cache/
    - features/course-version/
    - libs/ui/
    - libs/core/
    - libs/hooks/
    - libs/utils/
    - libs/state/
    - libs/_metronic/
    - libs/styles/
    - libs/assets/
    - openspec/
    - scripts/
```
