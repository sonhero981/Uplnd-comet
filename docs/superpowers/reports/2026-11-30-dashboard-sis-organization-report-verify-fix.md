# Verify fix: Organization Report (ops-fe)

Branch feature/report-dashboard, base 74fb7d2e8, commits 98d4693e0..b274011a3 (not pushed).

## Changes
- W1 (98d4693e0): new `features/dashboard/src/components/report/MetricInfo.tsx` (info icon + two-line tooltip: definition, then `UNIT_TEXT`), used by `MetricCard.tsx` (replaces the inline tooltip) and `StatusTile.tsx` (each of Completed, In progress, Not started, Overdue in the legend, and Behind schedule). The shared "Enrollments by status" tooltip on the tile title is unchanged. Drill-down click untouched.
- W2 (2b3ad62f7): `ReportFilterBar.tsx` shows `<label className='form-label ...'>` with `REPORT_LABELS.dateFilterTitle` (already "Date range") above the RangePicker, the `form-label` pattern used in StoryListFilter.
- W5 (b274011a3): `ReportMetrics.scss` `.report-card` box-shadow now `var(--up-shadow-card)` (libs/styles/src/abstract/_tokens.scss; closest existing card shadow token, slightly larger/softer than the old rgba(0,0,0,.03)).

## Checks
- `node scripts/lint-changed.mjs origin/staging`: 67 files linted, 0 warnings.
- `echo '{"hook_event_name":"Stop"}' | node scripts/design-system-hook.mjs`: exit 0.
- `pnpm --dir ../ops-fe build:ops-fe`: built in 27.29s (only the usual chunk-size notice).
- No typecheck (user decision).

## Browser steps
1. Open the Organization Report. Hover the info icon next to each of Completed, In progress, Not started, Overdue and Behind schedule: two lines, definition then "Unit: enrollments".
2. Click a non-zero count: the drill-down still opens.
3. The date filter shows the label "Date range" above the picker; check the filter row alignment (other filters have no label).
4. Cards show a soft shadow (token) in light theme.
