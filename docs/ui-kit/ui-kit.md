---
version: alpha
name: UpLMS learner portal (lms-fe)
description: >-
  Light, airy learner portal for course-taking: grey canvas (#F9F9F9) with white cards that carry soft shadows
  instead of borders, an 80px floating icon rail, Be Vietnam Pro, an orange brand (#EF5941, per tenant) used only
  for active state, links, focus and progress, and dark charcoal primary buttons. Users are learners of UpLnD.
  Values measured in lms-fe code and in the rendered staging portal (1440 / 768 / 390 px).
colors:
  primary: "#EF5941"          # tenant brand, CSS var --up-color-brand-rgb; default when no tenant theme
  primary-hover: "#D94A33"
  primary-soft: "#FEF3F1"     # active rail pill, row hover tint (primary-50)
  primary-100: "#FBD6D0"
  primary-200: "#F7ADA1"
  primary-300: "#F38372"
  primary-400: "#F1735F"
  primary-600: "#E12F14"
  primary-700: "#A9230F"
  primary-800: "#71180A"
  canvas: "#F9F9F9"           # page background
  surface: "#FFFFFF"          # card, rail, hero, table (no grey table header band)
  sidebar-bg: "#FFFFFF"
  sidebar-icon-inactive: "#1F2937"
  sidebar-active-fg: "#EF5941"
  sidebar-active-bg: "#FEF3F1"
  border-input-antd: "#D9D9D9"   # measured on antd Select (antd default)
  border-input-custom: "#DCDDDD" # custom <input> and bare Tailwind `border`
  border-focus: "#EF5941"
  divider: "#D1D5DB"
  table-row-divider: "#F0F0F0"   # measured on antd table cells
  text-heading: "#1F2937"
  text-body: "#1F2937"
  text-secondary: "#404041"
  text-muted: "#9CA3AF"          # breadcrumb links, labels, table header (quiz table), "N questions"
  text-muted-strong: "#6B7280"   # meta ("37 days left"), subtitle
  text-placeholder: "#9CA3AF"    # antd and search; custom input uses #A1A1A1
  button-primary: "#29353C"      # ButtonPrimary (standard), hover #404041
  button-primary-hover: "#404041"
  status-success: "#10B367"
  status-success-bg: "#E7FCF2"
  status-warning: "#E68200"
  status-warning-bg: "#FCF3E5"
  status-danger: "#F80903"
  status-danger-bg: "#FEEDED"
  status-info: "#22AAFF"
  status-info-bg: "#E9F6FF"
  category-tag: "#09719D"
  category-tag-bg: "rgba(180, 206, 224, 0.5)"
  skeleton-low: "rgba(0, 0, 0, 0.06)"
  skeleton-high: "rgba(0, 0, 0, 0.15)"
typography:
  font-family: "Be Vietnam Pro (300-700, latin + vietnamese), fallback sans-serif; Inter only on error and 404 pages"
  page-title:      { fontSize: 32px, fontWeight: 600, lineHeight: 46px }   # md+ ; 24/32 below md; My learning and Certificates use 500
  in-course-title: { fontSize: 32px, fontWeight: 600, lineHeight: 48px }   # lg ; 24/32 md, 20/28 below
  section-title:   { fontSize: 24px, fontWeight: 600, lineHeight: 32px }   # lg ; 20/28 md, 18/26 below
  course-title:    { fontSize: 20px, fontWeight: 600, lineHeight: 28px }   # course detail card
  card-title:      { fontSize: 18px, fontWeight: 600, lineHeight: 27px }
  list-card-title: { fontSize: 18px, fontWeight: 600, lineHeight: 26px }   # Test & Quiz cards
  block-heading:   { fontSize: 16px, fontWeight: 600, lineHeight: 24px }   # "Learning Activity", chapter title
  table-header:    { fontSize: 16px, fontWeight: 500, lineHeight: 24px }   # quiz table, #9CA3AF; Certificates 18/600/26 #404041
  table-cell:      { fontSize: 16px, fontWeight: 400, lineHeight: 24px }
  breadcrumb:      { fontSize: 16px, fontWeight: 400, lineHeight: 24px }   # current crumb 500
  body:            { fontSize: 14px, fontWeight: 400, lineHeight: 22px }
  card-description: { fontSize: 14px, fontWeight: 400, lineHeight: 22px }
  meta:            { fontSize: 12px, fontWeight: 400, lineHeight: 20px }
  button:          { fontSize: 14px, fontWeight: 500, lineHeight: 20px }
  tag:             { fontSize: 12px, fontWeight: 500, lineHeight: 16px }   # status tag; category tag 14/500/20
  helper:          { fontSize: 12px, fontWeight: 400, lineHeight: 18px }
  error:           { fontSize: 14px, fontWeight: 400, lineHeight: 17px }
rounded:
  button-secondary: 8px
  button-primary: 6px      # antd default, no class
  input-antd: 6px
  input-custom: 0px        # custom <input> with @tailwindcss/forms
  search-bar: 8px
  card-large: 16px         # course card, course-detail card, table card, dashboard cards
  card-medium: 12px        # hero, result/list cards, accordion card, rail, bell and avatar boxes, activity rows
  modal: 16px              # UpBaseModalV3; other modals 8px
  tag: 4px
  category-pill: 6px
  avatar: 9999px
  progress: 100px
spacing:
  page-padding-mobile: 16px
  page-padding-tablet: 24px
  content-left-desktop: 144px   # 16 margin + 80 rail + 16 gap + 32 container padding, at lg and up
  card-gap-desktop: 24px
  card-gap-mobile: 16px
  hero-padding: 24px 32px
  list-card-padding: 24px
  course-card-cover-padding: 8px
  course-card-body-padding: 8px 16px 16px
  course-card-body-gap: 32px
  course-detail-left-column: 424px
  course-detail-column-gap: 40px
  table-cell-padding: 16px
components:
  rail:
    width: 80px
    margin: 16px
    background: "#FFFFFF"
    radius: 12px
    shadow: "0 0 8px rgba(0,0,0,0.08)"
    item: { size: 56x40, padding: 8px 12px, radius: 4px, gap: 16px, icon: 24px }
    expanded: 220px (hover) ; below lg it is a 220px drawer, off-canvas at translateX(-240px)
  search-bar:
    height: 64px
    padding: 16px 16px 16px 32px
    radius: 8px
    shadow: "0 4px 20px rgba(41,41,41,0.05)"
    focus-border: "1px #EF5941"
    shortcut-key: { size: 32x32, radius: 8px, background: "#E5E7EB" }
  header-box:
    size: 64x64
    radius: 12px
    avatar: 40px circle
  hero:
    radius: 12px
    padding: 24px 32px
    shadow: "0 4px 12px rgba(44,48,0,0.04) (My learning, Certificates); 0 4px 16px rgba(44,48,0,0.08) (Catalog)"
    height: 118-124px
  button-primary: { color: "#29353C", hover: "#404041", text: "#FFFFFF", radius: 6px }
  button-secondary: { height: 36px, padding: 7px 15px, border: "1px #404041", radius: 8px, text: "#404041", weight: 500 }
  button-text: { underline: true, use: "dismiss in dialogs (Cancel)" }
  select-antd: { height: 40px, radius: 6px, border: "1px #D9D9D9", padding: 1px 8px, placeholder: "#9CA3AF" }
  select-full-width: { height: 48px, radius: 6px, border: "1px #D9D9D9", padding: 0 11px }
  course-card:
    radius: 16px
    background: "#FFFFFF"
    shadow: "0 4px 16px rgba(44,48,0,0.08)"
    hover: "2px ring #EF5941 + shadow 0 4px 24px rgba(0,0,0,0.12)"
    cover: { aspect: "16:9", radius: 12px, padding: 8px }
    title: 18/27 600, one line
    description: 14/22, two lines
    footer: "meta left (12/20 #6B7280, clock icon), outline button right"
  table-quiz:
    header-row-height: 56.67px
    body-row-height: 56px
    cell-padding: 16px
    alignment: center
    header: "16/24 500 #9CA3AF on #FFFFFF, bottom 1px #F0F0F0"
    container: "inside a collapse card, radius 12px"
  table-certificates:
    header: "18/26 600 #404041"
    body-row-height: 110.67px
    cell-padding: 24px 0 32px 24px
    thumbnail: { size: 77x54, shadow: "0 2px 4px rgba(0,0,0,0.08)" }
    actions: { icons: 22px, color: "#404041", download-left-of-view: true }
    below-tablet: "becomes a card list (cards 720x232 at 768, radius 12, gap 24)"
  collapse-card:
    radius: 12px
    shadow: "0 4px 20px rgba(41,41,41,0.05)"
    header-padding: 12px 16px
    title: 18/26 600
    chevron: 24px
  list-card-row: { height: 74px, padding: 24px, radius: 12px, gap-between: 16px, arrow: 25x24 right }
  activity-row: { height: 54px, padding: 16px, radius: 12px, check-icon: 24px, time: "#9CA3AF" }
  status-tag: { padding: 4px 8px, radius: 4px, font: 12/16 500, color: "#22AAFF", background: "#E9F6FF" }
  category-badge: { position: "absolute top 16 right 16 of the cover", padding: 2px 6px, radius: 6px, font: 14/20 500 }
  progress-bar: { height: 6px, radius: 100px, track: "#E5E7EB", fill: "#EF5941" }
  skeleton: { library: antd Skeleton, gradient: "90deg rgba(0,0,0,0.06) 25% / rgba(0,0,0,0.15) 37% / rgba(0,0,0,0.06) 63%", duration: 1.4s, bar-radius: "8px / 12px / 9999px", card: "same shell as the real card, 111px tall, gap 16px" }
  empty-state: { illustration: "about 107x92 SVG, centred", text: "16/24 #9CA3AF one sentence, underlined link inside", button: none }
  search-no-result: { panel: "white, radius 8px, shadow 0 4px 20px rgba(41,41,41,0.05), padding 8px 0", text: "14/20 #4B5563, padding 12px 16px" }
---

# UI kit — UpLnD

What the product's screens are built from, for prototypes (AWS 2.5) and Comet. Written by the "onboard UI kit" flow (UpLnD trial procedure: `ui-kit-onboarding.md` beside this file), confirmed by the person named below. Source priority (decided by the framework): the product's code first; its own Figma UI kit where the code has nothing yet; the UpBase Design System (`aidlc/design-system/`, version pinned in `product.yaml` → `design.upbase_ds`, here 1.2.1) only for what both lack.

- Confirmed by: sonhero981, 2026-11-25 (learner portal `lms-fe`); DUNG1604, 2026-11-26 (ops admin `ops-fe` and `lms-package`, rescanned). Previous version: buidhui, 2026-11-25
- Code read at: **lms-fe@c88540fa1** (`main`, code scan 2026-11-25); **ops-fe@c5f91cd55** and **lms-package@11623d5** (`main`, code scan 2026-11-26; both unchanged since 2026-11-25).
- Rendered check: the learner portal on staging (`https://uplms.staging.upbase.asia`, default tenant), measured with Playwright on 2026-11-25 at 1440 / 768 / 390 px: My Courses `/courses`, Course Catalog `/catalog`, Course Content `/courses/my-course/{id}`, Test & Quiz results `/courses/my-course/{id}/results`, Certificates `/certificates`. The ops admin on staging (`https://uplms-ops.staging.upbase.asia`, superadmin, default tenant), measured in Chrome on 2026-11-26 at 1440 / 768 / 390 px: Class List, Class Detail, Create Class, Student Profile, Gamification Settings, Course Content (course wizard step 2) and the answer review of a test result; second pass the same day (1440 only): row ⋮ menu, Import modal, drawer, toast, Roles List and Role Detail, Case Study Detail, Add Student picker, Grading List, SIS dashboard, certificate designer, and the Keycloak login page (in a separate, logged-out browser context). Screenshots are kept local only (they hold a real account), not committed.
- Figma UI kit: none

**How to read the numbers.** The front matter above is the machine-readable summary. Where the code and the rendered portal disagree, this file gives the rendered value and names the source. Values marked "code" were computed from classes and were not measured in a browser. Measured borders render as 0.667 px in the measuring browser (device pixel snapping); read them as 1 px.

Sections 1–6, Page layouts and the front matter describe the **learner portal (`lms-fe`)**. The ops admin (`ops-fe`) has a different visual base (Metronic 8 on Bootstrap 5): it has its own section "Ops admin (ops-fe)" after "Figma UI kit", with its own token block, re-measured on 2026-11-26. The `lms-package` packages follow in "Learner portal packages (lms-package)". Pick the app the screen belongs to first.

## 1. Overview and visual style

- A grey canvas (`#F9F9F9`) with white cards. Depth comes from soft shadows; cards have **no border** (`CardCourse.tsx:167`, `CardResultTest.tsx:180`). Borders appear only on inputs and table rows.
- Large radius on containers (12–16 px), small on chips (4–6 px), full on avatars.
- Orange `#EF5941` is the brand and is used sparingly: active rail item, link hover, focus border, progress fill, selected pager item, hover ring on course cards. **Primary actions are dark charcoal `#29353C`, not orange.**
- Mostly sentence or Title case; no uppercase headers.
- Motion is light: list items slide up 12–60 px and fade in (`.stagger-in`), card hover raises the shadow and draws a 2 px brand ring, 120 / 200 / 320 ms tokens (`libs/styles/components/_motion.scss:60-80`). Reduced motion turns it off.
- No dark mode. No top app bar. UI strings are English; some toasts are Vietnamese.

## 2. Colours and status

| Role | Value | Where it shows |
|---|---|---|
| Primary | `#EF5941` (tenant brand) | active rail icon, focus border, progress fill, link hover |
| Primary hover / soft | `#D94A33` / `#FEF3F1` | button hover; active rail pill, row hover tint |
| Canvas / surface | `#F9F9F9` / `#FFFFFF` | page / card, rail, hero, table (header has no grey band) |
| Rail | bg `#FFFFFF`; icon `#1F2937`; active icon `#EF5941` on `#FEF3F1` | measured |
| Input border | `#D9D9D9` (antd Select, measured); `#DCDDDD` (custom input); focus `#EF5941` | |
| Divider | `#D1D5DB`; table rows `#F0F0F0` (measured) | |
| Text | heading and body `#1F2937`; secondary `#404041`; muted `#9CA3AF` and `#6B7280`; placeholder `#9CA3AF` | |
| Primary button | `#29353C`, hover `#404041` | `ButtonPrimary` |
| Success | text `#10B367` on `#E7FCF2` | |
| Warning | text `#E68200` on `#FCF3E5` | |
| Danger | text `#F80903` on `#FEEDED` | |
| Info | text `#22AAFF` on `#E9F6FF`; links in banners `#3370FE` | "Not Started" / "Graded Activity" tags |
| Category tag | text `#09719D` on `rgba(180,206,224,0.5)` | course-card badge |

Tenant branding: the brand comes from CSS variables `--up-color-brand*` that Tailwind `primary-*` reads. Nothing in `lms-fe` loads a tenant theme (`PREVIEW_BRANDING = null`, `apps/lms-pro/src/app/tenant-branding.ts:3`), so the portal shows `#EF5941` today; a tenant can set `primary` (and optionally hover, active, subtle, onPrimary) and `fontFamily`. Things that do **not** follow the tenant colour: the radio-button SVGs (`#EF5941` hard-coded), status colours, the charcoal buttons, the chart colours `#3370FE` / `#10B367`.

**Status colours are partly broken in code.** `statusMap` (`libs/core/constants/index.ts:471-488`) and the `UN_FINISHED` quiz tag (`libs/core/types/quiz/StatusActionCell.tsx:29-33`) use class names that do not exist in Tailwind (`text-green-1`, `bg-blue-4`, `bg-primary-5`, `text-[#d35563]-3`), so those tags render without colour. This is a defect, not a design: a new screen uses the working colours above (decided by sonhero981, 2026-11-25).

**Contrast (WCAG AA, 4.5:1 for small text).** The colours in the table are what the app uses today. Computed for this file (2026-11-25), as text on its tint: success `#10B367` on `#E7FCF2` 2.56:1, warning `#E68200` on `#FCF3E5` 2.53:1, danger `#F80903` on `#FEEDED` 3.69:1, info `#22AAFF` on `#E9F6FF` 2.31:1; muted text `#9CA3AF` on white 2.54:1; `#6B7280` on white 4.83:1. So most status tags and the muted text do not reach AA today. The kit records them as they are, because the code has no other values. An intent may use a darker shade of the same ramp when it decides to reach AA (4.5:1), and writes its own values in its interaction spec (decided by sonhero981, 2026-11-25: "4C"). In progress: the kit shows `#22AAFF` on `#E9F6FF`; the quiz tag in the code uses `#025eff` (5.19:1 on white), and an intent's spec may follow the code.

## 3. Typography

Font: **Be Vietnam Pro** (300–700, latin + vietnamese, `next/font`, `apps/lms-pro/src/app/layout.tsx:91-109`); the antd `fontFamily` is set to the same (`AntConfigProvider.tsx:23-28`). Base text is `#1F2937`.

| Use | Size / line / weight | Notes |
|---|---|---|
| Page title (hero H1) | 32/46 600 from md; 24/32 below | My Learning and Certificates heroes use 500 |
| In-course page title | 32/48 600 at lg; 24/32 at md; 20/28 below | Test & Quiz; back arrow + title on tablet and mobile |
| Section title ("My Courses", "Course List") | 24/32 600 at lg; 20/28 at md; 18/26 below | |
| Course title (detail card) | 20/28 600 | |
| Card title | 18/27 600 (media card, one line); 18/26 600 (list cards) | |
| Block heading ("Learning Activity") | 16/24 600 | |
| Table header | 16/24 500 `#9CA3AF` (quiz table); Certificates 18/26 600 `#404041` | |
| Table cell | 16/24 400, centred | |
| Breadcrumb | 16/24; links `#9CA3AF`, current `#1F2937` 500 | desktop only (`lg:block`) |
| Body / card description | 14/22 (two lines, clamped) | |
| Meta | 12/20 `#6B7280` | "37 days left" |
| Tag | 12/16 500 (status), 14/20 500 (category) | |
| Helper / error | 12/18 `#99A1B7` / 14/17 | |

## 4. Layout and navigation (app shell)

**Shell** (`libs/ui/layout/layout.tsx`): white floating rail on the left, no top bar, content on the grey canvas.

- **Rail**: 80 px wide, 16 px from the viewport edges, radius 12, shadow `0 0 8px rgba(0,0,0,0.08)`, full height; Upbase logo 40 px at the top, a 1 px divider, then items (56×40 pills, radius 4, gap 16, 24 px line icons). Expanded (on hover) 220 px with labels. Active = brand icon on `#FEF3F1`. Two sets: **global** (My Learning, Course Catalog, Certificate, Gamification) and **course** inside a course (Dashboard, Course Content, Notes, Resources, Class Resource, Test / Quiz List). The code also has New Note and Calculator in the course set; the results page on staging (2026-11-25) shows only the six items.
- **Content offset**: from `lg` (1024 px) the content starts at x = 144 at 1440 px (`lg:ml-[calc(5rem+32px)]` plus container padding); width 1264 at 1440.
- **Below lg** the rail is a 220 px drawer hidden off-canvas (`translateX(-240px)`), opened by a hamburger; content padding is 24 px at 768 and 16 px at 390.
- **No top bar.** Top-level pages put their own row of separate white blocks: search bar (64 px high, radius 8, `/` shortcut chip), a 64×64 bell box (red count badge) and a 64×64 avatar box (40 px circle). Pages inside a course drop this row and use **breadcrumb + title on the grey canvas** (desktop) or **back arrow + title** (tablet and mobile).
- **Hero** below the search row: white, radius 12, padding 24/32, title 32/46 and one subtitle line; stats on the right (ring charts or icon stats) on My Learning; a soft pink gradient on the right of the Certificates hero.

**List page layout** (My Courses, Catalog): search row → hero → section row (title left; "N Results" and two 160×40 Selects, gap 16, right; 40 px high, margin 44/0/24) → card grid with gap 24 (16 on mobile). Filters become a "Filter" drawer on mobile. Lists load by infinite scroll, no pager.

**Breakpoints** (Tailwind preset `tools/config-tailwind/tailwind.config.js:8-19`): sm 640, md 768, lg 1024, xl 1280, 2xl 1536, plus `xl-max` (max 1199), `2xl-max` (max 1279), 3xl 1728, 4xl 1920.

| Screen | 1440 | 768 | 390 |
|---|---|---|---|
| My Courses | 4-column grid, rail visible | 2 columns, hamburger, header stat row | 1 column, hamburger, filter drawer, stats under the title |
| Catalog | grid, rail visible | grid, hero x=24 w=720, title 32/46 | hero x=16, title 24/32, section 18/26 |
| Course Content | breadcrumb + left column 424 + right column | single column (left column hidden), title 20/28 600, breadcrumb hidden | single column, title 18px 500 |
| Test & Quiz | breadcrumb + title 32/48, Section select 48 px, accordion cards | back arrow + title, table scrolls sideways | same, status tag can overflow the card, "Start →" underlined link replaces the arrow |
| Certificates | table in a white card | cards 720×232, radius 12, gap 24 | cards, label/value rows, download and view icons at the bottom right |

Not measured: where exactly Certificates switches from table to cards (between 768 and 1440).

**Wider than the content (measured at 1920 on My Courses, 2026-11-26, by DUNG1604):** the container is `max-w-[calc(1318px+4rem)]` = 1382 px with 32 px padding, so the content is **1318 px wide and centred** (about 210 px free on each side of the container at 1920, after the rail offset); the search row, hero, section row and card grid move with it; the grid stays **4 columns** (cards 312 px); the floating rail stays at the left edge. **Prototypes: content wrapper `max-width: 1318px` (plus 32 px padding each side), `margin: 0 auto`**, never left-aligned. Other `Layout` sizes (sm 1179, md 1230, xl 1524, 2xl 1644, each + 4rem) centre the same way (code: `libs/ui/layout/layout.tsx:220-235`).

**Sidebar open and closed (measured at 1440 on Catalog, 2026-11-26; code from `lms-fe`).**

| | Closed (default) | Open | Below lg |
|---|---|---|---|
| Width | **80 px**, white, radius 12, shadow `0 0 8px rgba(0,0,0,.08)`, 16 px from the edges (x 16, y 16, height 100vh − 32) | **220 px** | 220 px drawer, hidden at `translateX(-240px)` |
| Shows | `LogoDefault` mark **40 × 40 at (36, 46)**, 24 px icons, avatar 40 px | `LogoFull` wordmark **154 × 40** fades in (the mark fades out), labels 14 px (active 500 in brand) | as open |
| Opens by | **hover** on the rail (`group-hover`, `peer-hover`; `layout.tsx:174`, `Sidebar/index.tsx:66-148`); no toggle button; forced open during guide steps 2–3 | moving the pointer away closes it | hamburger (32 px icon in a 44 / 56 px button, `lg:hidden`); tapping the backdrop closes it; a floating `BottomMenu` pill at the bottom |
| Around it | content at x 176 (fixed `lg:ml-[calc(5rem+32px)]`) | **overlays** the content (content stays at x 176, measured); the code adds a `#00000080` backdrop on rail hover (`Sidebar/index.tsx:142-148`; not seen in the measured render) | backdrop |
| Motion | `transition-all .3s cubic-bezier(0,0,.2,1)` (measured); the scss also sets `width .2s linear, transform .3s ease-out` (`sidebar.scss:32`); labels `.2s ease-in-out`; logo `.3s ease-out` | | |
| Item colours | normal `#1F2937` (gray-800); hover `#F6F6F6` and the static icon swaps to a Lottie animation (code); **active = brand** (measured: active icon and label `#EF5941`; code `bg-primary text-white`) | hovered label `#D94A33` (measured) | |
| Memory | **not remembered** (`useState(false)`, `CommonContext.tsx:122`) | | |

**Prototype sentence:** start closed (80 px floating white rail); open to 220 px on hover, over the content without pushing it, logo mark to wordmark, labels fading in over .2–.3 s; below lg use the 220 px drawer with a backdrop.

## 5. Component specs

All values measured on staging unless marked "code".

**Buttons.** Three primary variants exist. The standard is `ButtonPrimary` (`bg #29353C`, hover `#404041`, white text; 63 uses): `libs/ui/components/base/button/ButtonPrimary.tsx:43`. Variants kept in code but not for new screens: `UpBaseButton` default black (`UpBaseButton.tsx:14`, 17 uses) and `UpBaseButtonCustom` orange `bg-primary` (`UpBaseButtonCustom.tsx:38`, 21 uses). `ButtonSecondary` is an outline button: 1 px `#404041` border, text `#404041` 500, radius 8, padding 7/15, height 36 ("Begin", "Enroll Now"); use it as the card-footer action. Dismissals in dialogs ("Cancel") are underlined text buttons (`ButtonText`), not bordered buttons (`ButtonCancelSubmit.tsx:30-33`, `ModalActionTest.tsx:310-318`). Order in pairs: dismissal on the left, confirm on the right (code; the four modal styles differ, see Do's and Don'ts).

**Search bar and inputs.** The search bar is a white 64 px block (see section 4) with a `/` shortcut chip; on focus the border turns `#EF5941`; typing shows an Enter chip and a clear (✕) chip; a result panel opens under it ("No matching courses found" when empty). antd Select: 40 px high (160 px wide in the filter row), radius 6, border `#D9D9D9`, padding 1/8, placeholder `#9CA3AF` 14; the full-width Section select is 48 px high, padding 0/11. A custom input system also exists (50 px high square `<input>`, border `#DCDDDD`, focus `#EF5941` or `#141414`, label 16 500, placeholder `#A1A1A1`): `UpBaseTextFiled.tsx:89`. The focus ring is turned off (`controlOutlineWidth: 0`); focus shows as a border colour only. Floating-label and notched-label inputs are **not** used in `lms-fe`: labels sit above the field.

**Tables.** There is no shared table component; each screen has its own skin (`style-table`, `style-table-quiz`, `profile-certificate-table`, …). Quiz table (Test & Quiz, inside the accordion): header row 56.7 px, body rows 56 px, cell padding 16, all cells centred, header 16/24 500 `#9CA3AF` on white, no grey band, 1 px `#F0F0F0` lines, no avatar, no kebab column. Dates in lists render on one line ("22/10/2026 08:42"). Certificates table: header 18/26 600 `#404041`, rows 110.7 px (padding 24/0/32/24), 77×54 certificate thumbnail with a soft shadow, name 16/24 500 `#404041` (turns brand on hover), grade and date centred, two 22 px icon actions (download, view) with a thin divider between them. Pagination: only inside antd tables; lists use infinite scroll.

**Cards.** Course card (My Courses, Catalog): width 296.5 at 1440 (4 columns), height about 344, radius 16, no border, shadow `0 4px 16px rgba(44,48,0,0.08)`; the cover (16:9, radius 12) sits in 8 px padding with the category badge top-right (16 px inset, padding 2/6, radius 6, 14/20 500, `#09719D` on `rgba(180,206,224,0.5)`); body padding 8/16/16 with a 32 px gap: title 18/27 600 (one line), description 14/22 (two lines), footer with meta left and an outline button right. Hover adds a 2 px brand ring and `shadow-large`. Hero card: radius 12, padding 24/32. Course-detail card: left column 424 wide, padding 24, radius 16, shadow `0 4px 16px rgba(0,0,0,0.08)`, 6 px progress bar (`#E5E7EB`, radius 100), "5m left · 0%" row; the active section card has an orange border (width not measured), inactive section titles are `#6B7280`. Activity row: height 54, padding 16, radius 12, status check 24, type icon, title 14/22, time right `#9CA3AF`; "Graded Activity" tag: padding 2/8, radius 4, `#22AAFF` on `#E9F6FF`.

**Accordion / list cards (Test & Quiz).** One white card per section (radius 12, shadow `0 4px 20px rgba(41,41,41,0.05)`): header padding 12/16, title 18/26 600, 24 px chevron; the quiz table sits inside, below the header. Tests (mid-term, final) are flat rows: height 74, padding 24, title 18/26 600 with a status tag, a 25×24 arrow at the right; gap between cards 16.

**Tags and badges.** Status tag: padding 4/8, radius 4, 12/16 500, `#22AAFF` on `#E9F6FF` ("Not Started"). Category badge: see cards. `UpBaseBadge` is a fixed `w-20` box; other tags are `w-fit`. There is no shared Tag or Avatar component: tags are per-screen markup, avatars are `h-10 w-10 rounded-full object-cover`.

**Modals and drawers.** Four styles (see Do's and Don'ts). The common look: centred modal ≈30% wide (280–480 px), radius 16 (`UpBaseModalV3`), bold title 24/32, grey body, full-width dark primary button, secondary as an underlined text link below; right drawer floating, inset ≈12 px, radius ≈12, 350–505 px wide (`UpBaseDrawerV3`). Modal slides up 300 ms with a fading mask; z-index 1050. Marketing modals (such as the gamification announcement) can appear on first load; they are a full-screen overlay, `.upbase-custom-modal`.

**Loading, empty and error states.**
- *Loading*: antd `Skeleton` that copies the real card shell, then the content fades in. Gradient `rgba(0,0,0,0.06) 25%, 0.15 37%, 0.06 63%`, 1.4 s; bars have radius 8, 12 or 9999. The Test & Quiz skeleton is five cards 111 px high with 16 px gaps; its tag placeholder is a pill but the real tag has radius 4 (a mismatch).
- *Empty*: one centred illustration (about 107×92) and one grey sentence (16/24 `#9CA3AF`, with an underlined link), no button (`NoData`, `NoCoursesAvailable`). Table empty state = the same `NoData` with `py-6`. Observed text: "Select courses to start learning!".
- *Error*: an invalid course id leaves the results page on its skeleton for good (no error message appears). **Course detail with an id that does not exist** (`/courses/{bad id}`, measured 2026-11-26) shows a full-page 404 without the shell: white page, a grey "404" document illustration, "PAGE NOT FOUND" bold and centred, a grey two-line apology ("We are very sorry for the inconvenience. It looks like you're trying to access a page that has been deleted or never even existed."), and a black full-width "Back to Home" button (≈ 300 × 50, radius 8). The 404 page and `error.tsx` use Inter. Form errors: red text 14/17 with a `#D35563` field icon; the error reds differ (see Do's and Don'ts). Toasts use react-hot-toast defaults (not styled in `lms-fe`). **Not captured on staging**: form validation errors, toasts, confirm dialog.

**Interaction states (measured on My Courses and Catalog at 1440, 2026-11-26, by DUNG1604).**

| Component | Default | Hover | Focus / open | Selected / active |
|---|---|---|---|---|
| Card outline button (Begin, Review, Resume, Enroll Now) | transparent, 1 px `#404041` border and text, radius 8, 36 px, padding 7 / 15, 14 / 500 | background **`#F6F6F6`**, border and text unchanged; transition .2s ease | — | — |
| Primary button (`ButtonPrimary`) | `#29353C`, white | `#404041` | — | — |
| Search bar | white 64 px block, inner form border `#DCDDDD` | — | wrapper border **`#EF5941`** 1 px, no glow | Enter and ✕ chips while typing |
| Select (single: Status) | 40 px, radius 6, border `#D9D9D9`, placeholder `#9CA3AF` | — | border `#EF5941`, no visible glow | options All, Ready To Learn, In Progress, Completed, Expired |
| **Multi-select (Category)** | same field, `allowClear`; selected values as **tags**: `rgba(0,0,0,.06)` background, radius 4, 24 px, 14 px, ✕ to remove; a clear icon on hover | — | border `#EF5941` | — |
| Select menu (both) | white, radius 8, **padding 4**, antd shadow, 144–160 px wide (field width); items **32 px, padding 5 / 12, radius 4**, 14 / 400 `rgba(0,0,0,.88)` | item background **`rgba(239,89,65,.07)`** (brand tint) | keyboard-active: same tint | **selected: brand tint background, brand text 600, brand check mark at the right**; the menu stays open in multi mode |
| Filter behaviour | — | — | — | **applies at once**, no Search button; the URL gets the filter (`?types=AWS`) and the result count updates ("5 Results") |
| Rail item | 24 px line icon on white (inactive colour not measured) | the rail **expands to 220 px** with labels; hovered item text **`#D94A33`**, no background | — | active: brand icon and text on `#FEF3F1` |

**Test-taking inputs (app `lms-test` on `mock-test.staging.upbase.asia`, measured on a Section Test with unlimited attempts, 2026-11-26).** Question card `#F6F6F6`, radius 12, padding 32, 950 px; question 16 / 24 `#1F2937`.

| Element | Default | Hover | Selected / active | Disabled |
|---|---|---|---|---|
| Single-choice option | 20 px ring, 1 px `#404041`, label 14 px `rgba(0,0,0,.88)`, gap 12; the whole row is clickable | cursor pointer (no colour change measured) | ring **`#EF5941`** + 8 px **`#EF5941`** dot | — |
| Clear Selection | — | — | enabled once an option is chosen: outline, transparent, 1 px `#404041` border and text, radius 8, 36 px, 14 / 500 | **`#F6F6F6` fill, `#9CA3AF` text, 1 px `#E5E7EB` border, not-allowed** |
| Confirm & Next / Confirm (last question) | `#29353C`, white, radius 6, 36 px, padding 8 / 16, 14 / 500 | — | — | — |
| Finish (top bar) | white, 1 px `#404041`, radius 8, 38 px | — | — | — |
| Question chips (footer) | 38 × 40, radius 4, 14 px; **not answered `#F6F6F6` / `#1F2937`** | — | **current `#EF5941` / white**; **answered `#9CA3AF` / white**; **flagged = small red flag at the chip's top-right corner** | — |
| Flag to Review | red flag icon + "Flag to Review" 16 / 600 `#1F2937` | — | after flagging the label becomes **"Unflag to Review"** | — |
| Leave (✕) | opens "Are You Sure?" (560 px, radius 16): "Oops look like you've got a few unfinished questions: 2, 3, 4 After you submit, you can't edit this assignment." + **Submit Anyway** (dark, 480 px) and **Keep Doing** (underlined text) | | | |
| Test intro modal (before Start) | 520 px, radius 16: Name, Pass Point, Time Allowed, Grading Method, No of Attempts, Result, Status; **Start** dark 440 × 48 radius 6, 16 / 500; **Cancel** underlined text 16 / 500 `#1F2937` | | | |

Other question types, from code (not on the test measured; `libs/ui/components/questionType/`): fill-in-the-blank = inline input with a **1 px `#A1A1A1` bottom border** and a small grey number label (`NewFillText.tsx:146-199`); essay (Constructed) = rich-text editor 500 px high, radius 8 (`ConstructedQuestion.tsx:714-748`); matching / drag-and-drop = drop zone with a border and notched / arrowed answer pills bordered `#D8D8E5` (`MatchingQuestion.tsx:392-436`); tutor mode "view explanation" links `#3964EA`, underline on hover; correct answers `text-success-600`, wrong `#D35563` / `text-error`. The radio SVG in the Tailwind preset is yellow `#FFB700` (`tailwind.config.js:243`) but the test app renders brand, so prototypes use brand.

**Marketing modal (measured):** on My Courses a "Gamification is live" promo (648 × 488 image card with an "Explore now" button) opens over the page on load; **it has no close button and does not close on Escape or a click outside**. Recorded as a defect, not a pattern.

**Icons (detail, 2026-11-26).**
- **Set**: own hand-written SVG components with no shared base (`libs/assets/icons/icons.tsx`, 197 exports, plus `ExpandIcon/` for the rail and the switch components `Icon({type})` (79 uses) and `ExpandIcon({type})`). The glyphs look **outline (Solar-like) but are mostly drawn as filled paths**; a few true stroke icons use stroke 1.5 with round caps and joins. ViewBox mostly 24 (86), then 20 and 16. Colours: `currentColor` in 162 places, but **218 hard-coded fills** (`#1C274C`, `#404041`, `#FFB700`...). `@ant-design/icons` only in one examination screen and in lms-enrollment. **A new screen takes an existing component from the list below and colours it with `currentColor`.**
- **Sizes**: rail 24 (measured); search bar 20; view and edit 24, delete and download 20; kebab `MenuDotsIcon` 24; calculator and scratch pad 32 (test app footer); calendar outline 18; hamburger 32; empty-state illustrations 88.
- **Colour per state**: normal `#1F2937`; hover `#F6F6F6` background on rail items; active brand (render; the Tailwind token is yellow `#FFB700`, replaced by the tenant brand); flag `#F80903`; error `#B90E0A` token; disabled: no rule found.
- **Usage**: icon + text with `gap-2` (8 px) most often; icon-only actions rarely have an `aria-label` (21 in the repo): a new screen adds one.

| Action | Component | Size |
|---|---|---|
| View | `ViewIcon` (also `EyeIcon`, `Icon type="eye-view"`) | 24 |
| Download | `DownloadIcon` (13 uses) | 20 |
| Edit | `EditIcon`, `Icon type="edit"`, `PencilIcon` | 24 |
| Delete | `DeleteIcon`, `Icon type="delete"` | 20 |
| Kebab / more | `MenuDotsIcon`, `EllipsisIcon` | 24 |
| Add | `PlusIcon`, `Plus` | 24 |
| Search | `CourseSearchIcon` (search bar), `SearchIcon` | 20 |
| Filter | `FilterCourseIcon` | — |
| Close | `CloseIcon` (46 uses), `CloseModalIcon` (13) | 24 |
| Expand / chevron | `CollapseArrowIcon` (25), `ArrowDownIcon` (22) | 24 |
| Back | `BackIcon`, `ArrowLeftIcon` | 24 |
| Calendar | `CalendarIcon`, `CalendarIconOutline` | 18–24 |
| Time left | `ClockIconV1`, `HourglassIcon`, `RemainingTimeIcon` | 24 |
| Notification | `NotificationIcon`, `BellIcon` | 24 |
| Logout | `LogOutMenuIcon`, `Icon type="logout"` | 24 |
| Flag | `FlagIcon` (`#F80903`) | — |
| Calculator / scratch pad | `CalculatorIcon`, `NewScratchPadIcon` | 32 |
| Certificate | `Icon type="certificates"` | 24 |

**Logo and global loading.**
- **The logo**: rail closed = `LogoDefault` (`ExpandIcon/LogoDefault.tsx`, the orange "U" mark, 40 × 40 rendered at (36, 46)); rail open = the `LogoFull` wordmark (154 × 40 rendered, opacity 0 until the rail opens; `LogoFull.tsx`, `sidebar.scss:5-7`); both link to **`/courses`** and fire the GA event "Click Logo SAPP Menu" (`Sidebar/index.tsx:91-108`). Variants: `sapp_logo.svg` (`SappLogoImage`) on certificates; the teacher rail `LogoSappIcon`; favicon `favicon.ico` in `lms-pro` and `lms-test`; the test app shows no logo. No tenant logo logic was found in this checkout (the earlier kit cited `tenant-branding.ts`; not found again). **Prototypes use these two marks, never a stand-in.**
- **Global loading**: `SappLoading` (`libs/ui/components/common/SappLoading.tsx:11-24`): fixed, z 9999, **opaque white** full screen with a **Lottie animation** (`libs/assets/images/animation.json`, max 90 × 90, loop, speed 3); rendered on a slow reload as **the logo mark (about 55 px) with three brand dots pulsing below** (measured; the same look as ops-fe). Shown at app start until auth is ready (`providers.tsx:126-130,305-306`) and by `SappLoadingGlobal` (24 uses, e.g. test result pages). Blocks use skeletons (52 files); there is no rule for which one. **A prototype's "Page loading" state uses this screen; block loading uses the skeletons of section 5.**

**Icons (kept from the previous version).** Own SVG React components in `libs/assets/icons` (about 286); line icons 24 px in the rail, 20 px in the search bar, 22 px for table actions; `@ant-design/icons` in one file only.

### Theme tokens and libraries (kept from the previous version, with the UpBase Design System column)

Global `ConfigProvider`: `lms-fe/libs/ui/components/base/Provider/AntConfigProvider.tsx:24-66`, mounted in `apps/lms-pro/src/app/providers.tsx:341` and `apps/lms-test/src/app/providers.tsx:145`. Read at `lms-fe@c88540fa1` by buidhui, 2026-11-25; carried over and checked against this run's scan where noted.

| Token | Value | Source | UpBase Design System |
|---|---|---|---|
| primary color | `#EF5941` (tenant brand) | design-tokens `defaults.ts:2`; `AntConfigProvider.tsx:26` | `#f95838`: differs (GAP-DS-003) |
| font family | `Be Vietnam Pro` 300–700 (latin + vietnamese, next/font); Inter also loaded | `AntConfigProvider.tsx:28`; `apps/lms-pro/src/app/layout.tsx:91-108` | Roboto: differs (GAP-DS-003) |
| base font size / line height | 14px / antd default 1.5714 (antd token not set); Tailwind scale xs 12, sm 14, base 16, lg 18, xl 20, 2xl 24, 3xl 32 | `tools/config-tailwind/tailwind.config.js:21-34` | 14 / 1.5714: same |
| border radius | antd default 6; screens mostly Tailwind `rounded-lg` 8, `rounded-xl` 12, `rounded-2xl` 16 (cards, tables) | `libs/styles/components/_table.scss:128` (the previous version cited `libs/styles/_table.scss`, which does not exist) | 6 / 8 / 4 / 2: cards larger |
| control height | antd default 32; Select heights vary. Measured on staging this run: 40 (filter-row Select) and 48 (full-width Section Select, `h-12`); the code also has a custom 50 px input. The previous version said 40 / 45 / 50: the 45 was not found in this run | `libs/ui/components/base/select/Select.tsx:34`; `UpBaseSelectTooltip.tsx:59`; `UpBaseTextFiled.tsx:89` | 32 / 24 / 44: differs |
| component overrides | Input / Select / DatePicker: focus outline 0, placeholder `#9CA3AF`, disabled text `#99A1B7` on white; Select option hover/selected = brand at ~7% alpha; Button: outline 0, border transparent; Modal z-index 1050 | `AntConfigProvider.tsx:31-64` | DS has a 2px focus ring: differs (GAP-DS-003) |
| status colors (Tailwind) | success `#10B367`, error `#F80903`, warning `#E68200`, info `#22AAFF` (50–800 ramps) | `tools/config-tailwind/tailwind.config.js:106-150` | `#52c41a` / `#ff4d4f` / `#faad14` / `#1677ff`: differs (GAP-DS-005) |
| neutrals (Tailwind) | secondary `#404041` (600 `#29353C`), gray = Tailwind grays (`#6B7280` default, `#1F2937` 800), border `#DCDDDD`, icon `#1C274C`, page bg `#F9F9F9` | `tailwind.config.js:73-101,151-175`; `libs/ui/layout/layout.tsx:234` | antd neutrals, page bg `#f5f5f5` |

UI library: antd 5.29.3 (`package.json:126`), Tailwind 3.4.17, sass, echarts 5.6 (charts), framer-motion, react-hot-toast (toasts), react-select (some form selects). Icons: own SVG React components in `libs/assets/icons` (about 286 exports); `@ant-design/icons` in one file only. Breakpoints are Tailwind's (sm 640 … 2xl 1536, plus 3xl 1728, 4xl 1920; `tailwind.config.js:8-20`). Below `lg` the rail becomes a drawer and a floating bottom menu appears (`libs/ui/layout/BottomMenu/BottomMenu.tsx:11`; not seen on the five screens measured on staging this run).

### Component inventory (kept from the previous version, file paths and wrappers)

Paths below are relative to `lms-fe/libs/ui/components/`.

| Component | Path | Wraps / based on | Notes (variants, overrides) |
|---|---|---|---|
| ButtonPrimary | `base/button/ButtonPrimary.tsx` | antd Button (via BaseButton) | **dark fill `#29353C` (secondary-600), white text — not the brand color** (`:43`); most used button (63) |
| ButtonSecondary | `base/button/ButtonSecondary.tsx` | antd Button | outline, dark border/text (Resume / Review / Activate in `My Learning.png`) |
| ButtonText, UpBaseButtonCustom | `base/button/` | antd Button | text button; `UpBaseButtonCustom` primary = brand fill (`:38`) |
| UpBaseButton | `base/button/` | native `<button>` / Link | primary = black; some variants use Tailwind classes that do not exist and render unstyled (`:16-23`) |
| UpBaseModalV3 | `base/modal/UpBaseModalV3.tsx` | antd Modal | no footer, no close icon; most used modal (42) |
| UpBaseModal | `base/modal/` | custom (not antd) | overlay `#000000cc`; base of `UpBaseConfirmDialog` |
| UpBaseDrawerV3 | `base/drawer/UpBaseDrawerV3.tsx` | antd Drawer | default width 33% |
| Select, UpBaseSelect(Multiple) | `base/select/` | antd Select | brand hover/active border, height 48px (`h-12`) |
| UpBaseHookFormSelect, HookFormSelect | `base/select/` | react-select | used in some forms |
| HookFormTextField, UpBaseTextFiled | `base/textfield/HookFormTextField.tsx` | native input | border `#DCDDDD`, error `#B90E0A` |
| UpBaseInput, UpBaseTextFieldCustom | `base/Input/UpBaseInput.tsx` | antd Input | `StyleProvider hashPriority="high"` |
| UpBaseCheckbox, UpBaseRadio | `base/checkbox/UpBaseCheckbox.tsx`, `base/radiobutton/UpBaseRadio.tsx` | native input + Tailwind forms | radio dot is an SVG in brand color |
| HookFormDateRange, UpBaseRangePicker, HookformTimePicker | `base/date-range/`, `base/RangePicker/`, `base/datetime/` | antd pickers | |
| UpBaseTable | `table/UpBaseTable.tsx`, `lms-fe/libs/styles/_table.scss` | antd Table | table in a `rounded-2xl` card; empty state = own `NoData` |
| PaginationUpBase | `base/pagination/PaginationUpBase.tsx` | antd Pagination + Select | |
| UpBaseTabs | `tab/UpBaseTabs.tsx` | custom `<ul>` | not antd Tabs |
| UpBaseBadge, StatusTag | `base/Badge/UpBaseBadge.tsx`, `tag/StatusTag.tsx` | custom | `bg-*/5` tinted badges |
| Tooltip | `common/Tooltip.tsx` | antd Tooltip | two wrappers disagree (white vs black text) |
| Skeletons (~18), NoData / EmptyState, UpBaseLoading | `base/skeleton/` | custom / antd Skeleton | loading = logo + brand dots |
| Chart | `base/chart/` | echarts | |
| UpBaseVideo, Player, PdfViewer, FileViewer | `base/video/`, `base/pdf/`, `base/fileViewer/` | custom | media viewers |

Test-taking screens (`lms-fe/apps/lms-test`, `features/test`, `features/examination`): question navigator of square number chips (current = brand fill, others light gray, flag marker) and "Flag to Review" link (`Test Navigation.png`).


## 6. Do's and Don'ts

Drawn from the code (file:line) and checked in the rendered portal.

**Do**
1. Use shadows, not borders, on cards: `shadow-small` is the standard card shadow, `shadow-medium` on hero banners (`CardCourse.tsx:167`, `CardResultTest.tsx:180`, `MyLearningHeader.tsx:127`, `CatalogHeader.tsx:6`).
2. Use large radius on containers (12–16 px), small on chips (4–6 px), full on avatars.
3. Keep orange for active state, link hover, focus border, progress fill and the selected pager item; make primary actions dark (`ButtonPrimary`) (`MenuItem/index.tsx:395`, `UpBaseTabs.tsx:43`, `ButtonText.tsx:40`).
4. Put the secondary action of a card footer as the small outline `ButtonSecondary` (`Course.tsx:589-604`, `CatalogCourseCard.tsx:42-52`).
5. Make dialog dismissal an underlined text button (`ButtonCancelSubmit.tsx:30-33`, `ModalActionTest.tsx:310-318`, `UpBaseDrawerV3.tsx:126-133`).
6. Load lists with skeletons that copy the real card shell, then fade the content in (`CoursesList.tsx:43-71`, `CatalogList.tsx:12-37`, `ResultCardListSkeleton.tsx:9`, `Certificate.tsx:44-103`).
7. Show empty states as one centred illustration and one grey sentence, no button (`NoData.tsx`, `NoCoursesAvailable.tsx`, `Certificate.tsx:317-326`).
8. Use `gray-800` for content, `gray-400` for labels and meta, and tint rows with `primary-50` on hover (`CardResultTest.tsx:201-215`, `UpBaseBreadCrumbs.tsx:77-78`).
9. On mobile keep the same components with `md:` upgrades (padding 16 → 24, type 14 → 16, stacked → row), and replace the breadcrumb with a back chevron and title (`CardResultTest.tsx:180-201`, `HeaderMobile.tsx:43`, `UpBaseBreadCrumbs.tsx:44`).
10. For a new screen with several variants of the same element, take the first variant listed under "Known inconsistencies" (decided by buidhui, 2026-11-25) and the standard named in this file.

**Don't**
1. No large drop shadows and no border on cards.
2. No uppercase or `text-transform` on labels and headers (the only uppercase header is the legacy `UpBaseBaseTable.tsx:44`).
3. No orange for primary actions; do not use `UpBaseButtonCustom` (orange) or `UpBaseButton` (black) on new screens.
4. No Tailwind classes that are not in the config: `text-green-1`, `bg-green-2`, `text-blue-3`, `bg-blue-4`, `bg-primary-5`, `text-[#d35563]-3` render without colour (`libs/core/constants/index.ts:471-488`, `StatusActionCell.tsx:29-33`).
5. No notched or floating labels, no zebra rows, no grey table header band, no avatar or kebab column in lists (not in `lms-fe`).
6. Do not copy the inconsistencies the code has: two input systems (custom 50 px square vs antd 40 px; Select heights 40 / 48 / 50: `UpBaseSelectTooltip.tsx:59`, `UpBaseInput.tsx:59`, `UpBaseTextFiled.tsx:89`); four modal styles (`UpBaseModalV3` radius 16 padding 24/40; `UpBaseModal` radius 8; confirm dialog `!p-8` radius 8; raw antd `Modal` in 13 files); two pager skins (grey `.custom-ant-pagination` vs orange `.upbase-table`); a table skin per screen (cell padding `pb-6 pt-8`, `py-[30px]`, `pt-6 pb-8`, `pb-3 pt-4`); six error reds (`#F80903` text, `#D35563` icon, `#B90E0A` input border, `#F80903` select border, `#F01919` destructive, `#B90E0A` state); five info blues (`#22AAFF`, `#3370FE`, `#025eff`, `#176CDD`, `#3964EA`); page titles at 600 vs Certificates 500; hero subtitle colour `#1F2937` (My Learning) vs `#6B7280` (Catalog); hero shadow `shadow-search` (My Learning, Certificates) vs `shadow-medium` (Catalog).
7. A tag placeholder in a skeleton must match the real tag shape (radius 4, not a pill).
8. Do not let an invalid id leave a page on its skeleton: show an error state.
9. Do not rely on the tenant colour for status, charts or the charcoal buttons.

Standards chosen where the code varies (rule decided by sonhero981, 2026-11-25: the most used variant is the standard and the others are listed as variants): primary button `ButtonPrimary` `#29353C`; page title 600; table header 16/24 500 `#9CA3AF` on white (Test & Quiz skin) for list-like tables, and the Certificates skin only for a certificate-style table.

## Page layouts

Re-verified in this run (learner portal, staging 1440 / 768 / 390 and code): **L1** (My Courses and Catalog: 4 / 2 / 1 columns at 1440 / 768 / 390, card 296.5 px wide at 1440, gap 24), **L2** (left column 424 px, active section card with an orange border, right column of activity rows; below lg only the right column remains), **L4** (Certificates: table in a card on desktop, card list on tablet and mobile; Test & Quiz list: accordion cards with a table inside, flat rows for tests; both use the normal `Layout` with the rail from lg up, not the full-screen task bar). Not rescanned: L3, L5–L10 and the overlays below. Mobile, empty and loading states are now covered in section 5 for the five screens above; the sentence "Not in the screenshots: mobile views, …" at the end of this section predates this run.

The page types inside each app's shell, read from the code and from all 320 screenshots in `assets/uplms/` and `assets/uplms ops/` (local only, not committed; file names cited as examples). Sizes from code are exact; sizes marked ≈ are estimated from screenshots (±10%). Before designing a screen, pick the pattern it belongs to and follow it; a new pattern is a design decision `mockups.md` must state.

### Learner portal (lms-fe)

Shell: `Layout` (`lms-fe/libs/ui/layout/layout.tsx:220-235`): `container` with max width by `size`: sm 1179px, md 1230px, lg 1318px (default), xl 1524px, 2xl 1644px (each + 4rem), `fullWidth` for edge-to-edge; content offset `lg:ml-[calc(5rem+32px)]` from the rail (`:186`); page background `#F9F9F9`. Cards are `rounded-2xl bg-white` with `shadow-small` (0 4px 20px 5% black) or `shadow-card`; media and inner panels `rounded-xl`. The left rail has two sets: **global** (My learning, Certificates, Gamification, Profile) and **course context** inside a course (Dashboard, Course Content, Notes, Resources, Class Resource, Test/Quiz, divider, New Note, Calculator); expanded it is a white panel ≈240px with labels, active item on a pale-orange pill.

Three page headers, depending on where the page sits:

- **Top bar + hero** (top-level pages): a row of separate white blocks: full-width search pill `h-16 rounded-lg` with a `/` shortcut hint, 64px bell and avatar squares (`SearchWithMenuToggle.tsx`, `HeaderAccountActions.tsx:42-66`); below it a white hero card with H1, a subtitle line ("Last login: 2 days ago · …") and stats on the right (ring charts or icon stats).
- **Breadcrumb + H1** (pages inside a course): no top bar; grey breadcrumb "My Course / Course / Page", last crumb bold; H1 ≈24px semibold.
- **Full-screen task bar** (test taking, results, certificate): no rail; white top bar with ✕ on one side, centred title, one outline action on the other.

| # | Pattern | Structure | Code | Example screenshots |
|---|---|---|---|---|
| L1 | Course card grid (My learning, catalog; search results are this grid filtered by `?name=`) | top bar + hero; section title "Course List" left, "N Results" + Category / Status selects right; grid 1 / 2 / 3 / 4 columns (sm / lg / xl), `gap-4 md:gap-6`; card: 16:9 cover in `p-2 rounded-xl` with category tag top-right, 2-line title, 2-line description, footer "N days left" + outline button (Resume / Begin / Activate / Review); infinite scroll (9 per page), no pagination; back-to-top button bottom-right | `apps/lms-pro/src/app/courses/page.tsx:261-318`; `features/courses/src/components/mycourses/CoursesList.tsx:100`; `card-course/CardCourse.tsx:166`; filters become a drawer on mobile (`FilterCourse.tsx:172`) | `My Learning.png`, `Search Results.png`, `image (53).png` |
| L2 | Course detail / syllabus | breadcrumb + H1; two columns, gap 40px from 1024px: **left ≈424px** course card (cover, title, progress bar, "14h5m left · %") then stacked section cards (active = orange border; Midterm / Final at the bottom); **right, sticky** description, "Learning Outcome", "Learning Activity", "Test Activity" groups of white `rounded-xl` rows (status check, type icon, title, duration or "Graded Activity · 5 questions" tag) | `apps/lms-pro/src/app/courses/my-course/[courseId]/page.tsx:553-731`; `libs/ui/components/preview-part/index.tsx:118-160` | `image (46).png`, `image (52).png`, `image (75).png` |
| L3 | Learning player (lesson / activity) | breadcrumb (3 levels) + H1; **content 65%**: Learning Outcome collapsible card, tabbed content card (orange underline), rich text / tables / video, slide pager (round arrows + dots), Previous / Next Activity card, Discussion card (comments with Reply / Edit / Delete, composer with send and camera); **sidebar 35%, sticky**: "Table of Content" accordion (active section orange tint, nested activities with durations and green checks), "Activity Resources" card | `apps/lms-pro/src/app/courses/[id]/activity/layout.tsx:88,150-165`; `[activityId]/page.tsx:643-669`; `components/courses/section/SectionContent.tsx:26` | `image (64).png`, `image (72).png`, `gamification-thong-bao-thanh-tich.png` |
| L4 | List in a card (Certificates, Class Resource, Test & Quiz list) | header (top bar + hero, or breadcrumb + H1); toolbar either inside the card (Certificates) or above it (Class Resource: search left; "N Results", Type select, List / Grid segmented toggle right); one white `rounded-2xl lg:px-10 lg:py-8` card with a borderless table (row actions as icons or ⋮). Test & Quiz list: one accordion card per section, table inside | `features/certificate/src/components/Certificate.tsx:112,330`; `…/[courseId]/class-resource` | `Certificates.png`, `image (54).png`, `image (180).png` |
| L5 | Course dashboard (the only learner dashboard; there is no portal home page) | breadcrumb + H1 "Course Dashboard", `Layout size="xl"`; row 1: 2 cards (overall progress donut, "This Week"); row 2: 4 stat cards (icon, label, value, thin progress bar), `md:2 xl:4` columns; row 3: section progress bar chart (60%) + learning results radar (40%); cards `rounded-2xl p-5 md:p-6`, gaps `gap-4 md:gap-6`; sticky "Continue learning" bar at the bottom; first visit runs a spotlight tour | `apps/lms-pro/src/app/courses/my-course/[courseId]/dashboard/page.tsx:176`; `features/dashboard/src/components/CourseDashboard.tsx:142-222` | `Course Dashboard.png`, `Course Dashboard 2.png` |
| L6 | Profile with tabs | top bar + breadcrumb, `Layout size="sm"`; one large card `rounded-2xl lg:px-10 lg:py-8`: 64px avatar, name + "Active" tag, meta line; icon tabs (My profile / Security / Badges) with red "Log out" right; body = two-column label / value list (grey label ≈160px, bold value), login history, or badge grid (2 / 3 / 5 columns) | `apps/lms-pro/src/app/[page]/page.tsx:371-406`; `BadgeGallery.tsx:68` | `User Profile - Overview.png`, `User Profile - Security.png`, `gamification-my-profile-badges.png` |
| L7 | Test taking (app `lms-test`) | full screen, no rail; sticky top bar `px-8 py-3`: ✕ left, centred title + countdown (or "1 of 25" with arrows on case studies), outline Finish / Quit right; body: passage, then centred question card `max-w-[950px] rounded-xl bg-gray-100 p-8`, "Clear Selection" (outline) + "Confirm & Next" (dark) bottom-right; split mode = resizable 50/50 panes with a round drag handle; footer 80px: scratch pad and calculator icons left, question navigator centre (square number chips, current = brand, flag marker, expandable 2-row grid with legend), "Flag to Review" right; scratch pad and calculator are floating draggable panels | `apps/lms-test/src/app/test/[id]/page.tsx:2530-2964`; `libs/ui/layout/TestLayout/TestWrapper.tsx:80-138`; `features/test/…/QuestionRenderer.tsx:57-89`; `libs/ui/components/questionType/` | `Multiple Choice.png`, `Matching.png`, `Test Navigation 2.png`, `image (124).png` |
| L8 | Test result | full-screen task bar (✕, centred title + "Passed" tag, outline "Retake"); container `max-w-[1542px]`, grid 7fr / 3fr, `gap-6 py-6`; left: score-by-chapter bar chart, "Score Details (attempt n/m)" accordion with a table per chapter (Q#, name, type, result pill, time); right: big score card, question grid (green / red outlined squares + legend). Quiz score detail: full page `bg-gray-100`, centred table card ≈1100px | `apps/lms-pro/src/app/courses/test/test-result/[id]/page.tsx:76,113`; `features/courses/src/components/quiz/quiz-result/index.tsx:74-103` | `Test Dashboard.png`, `image (13).png` |
| L9 | Gamification | top bar + hero (stats: streaks, points, badges, level); leaderboard card: tabs Points / Badges / Levels / Courses + date-range picker right; rows: rank or medal, avatar, name, score; top 3 gradient tints; "Show All" divider before the "You" row | `features/gamification/…/GamificationPage.tsx:23`; `LeaderboardCard.tsx:176` | `gamification-man-chinh.png` |
| L10 | Certificate detail, login | full screen, no shell. Certificate: soft grey background `#F1F1F1`, certificate image ≈60% left, right: logo, "Congratulation!", Download (dark) / Share with LinkedIn / copy. Login: two columns, illustration card left (radius ≈24px), logo + card with full-width outline buttons right | `features/certificate/…/pages/detail/index.tsx:42` | `Certificate Detail.png`, `image (61).png` |

Overlays (learner portal):

| Overlay | Used for | Look | Code |
|---|---|---|---|
| Centred modal | confirmations (submit, delete comment, activate course, resume test), test intro | ≈30% wide (≈280–480px), `rounded-2xl`, large brand line icon, bold title, grey body, full-width dark primary button, secondary as underlined text link below | `UpBaseModalV3`; `TestPopup.tsx:47` |
| Right drawer | notifications, notes, course resources, learning outcomes, gamification "how to" / history | floating, inset ≈12px from the edges, rounded ≈12px, full height, ≈350–505px (505px gamification; ≈39% notes); title + ✕; body `p-4 md:p-6 lg:p-8`; notifications: text tabs All / Unread, sticky "Mark all as Read" bar | `UpBaseDrawerV3`; `HowToDrawer.tsx:62`; `NotificationDrawer.tsx:72` |
| Floating window | New / Edit note, file viewer | draggable, ≈450×370px, no scrim | `ModalResizeable` (`[activityId]/page.tsx:760,802`) |
| Toasts, celebration | badge unlocked, level up, points | toast stack bottom-right; full-screen celebration overlay | `AchievementCelebration.tsx:184` |

Known inconsistencies (do not copy them into new screens; a new screen uses the first variant listed: decided by buidhui, 2026-11-25): the avatar button is an outlined square with caret on My learning, a circle elsewhere; the course rail shows 5, 6 or 8 icons; top-bar width differs (full width on My learning, content width on Profile); end-of-test button is "Finish", "Quit" in review mode; status pill wording differs ("Not Started" / "Not started"); UI typos "Sercurity", "Grade Archive".

Not in the screenshots: mobile views, empty / loading / error states. Code has them: `NoData` / `EmptyState*`, `UpBaseLoading` (logo + brand dots), skeletons (`DashboardSkeleton`, `ActivitySkeleton`), mobile `HeaderMobile`, drawer rail and floating `BottomMenu` (`libs/ui/layout/BottomMenu/BottomMenu.tsx:11`).


## Differences from the UpBase Design System

| Difference | Where | Gap |
|---|---|---|
| Primary `#EF5941` (changes per tenant) instead of `#f95838` | all repos | GAP-DS-003 (accepted) |
| Learner portal font Be Vietnam Pro instead of Roboto | lms-fe, lms-package | GAP-DS-003 (accepted) |
| antd 5 (5.29.3) while Design System token names follow antd 6.6.0 | all repos | GAP-DS-003 (accepted) |
| Own wrappers with own overrides (placeholder `#9CA3AF`, focus outline 0, dark ButtonPrimary `#29353C`, outline ButtonSecondary) | lms-fe `libs/ui/components/base/` | GAP-DS-003 (accepted) |
| Ops admin built on Metronic 8 / Bootstrap 5: buttons, checkbox, radio, switch, tabs, card, badge are not antd; font Inter (native inputs render in the system font); root font 13px; Bootstrap radius (buttons 8.45, cards 9.75, not 16 as the gap entry says) and heights (controls 40 / 45 px, not 32); dark rail `#111424` instead of `#001529` | ops-fe | GAP-DS-004 |
| Icons: own SVG sets (lms-fe, lms-package) and Keenicons (ops-fe) instead of Solar | all repos | GAP-DS-005 |
| Status colors differ from the Design System and between repos (success `#10B367` / `#50cd89` / `#07af17` / Metronic blue `#2c9aff`; error `#F80903` / `#f14c41` / `#f01919`); quiz result package uses yellow `#FFB800` as its primary | all repos | GAP-DS-005 |
| Design System components the product has no wrapper for (use antd with the product theme): Segmented, Steps (ops-fe has a custom `Step`), Timeline, Result, Statistic, Transfer, Tour, and the Design System additions (Chat, BottomSheet, TabBar…) | — | not a gap until a screen needs one |

No new difference was found in this run beyond these rows; they stay covered by GAP-DS-003, GAP-DS-004 and GAP-DS-005 (nothing added to the gap log). The 2026-11-26 rescan of `ops-fe` and `lms-package` found no new kind of difference either; it corrected details inside GAP-DS-004 (card radius 9.75 not 16; control heights 40 / 45) and GAP-DS-005 (a fourth status set in `StatusBadge`: `#07AF17` / `#F89707` / `#F01919` / `#176CDD`; a third danger red `#F1416C`). The gap entries were not edited: their text belongs to the Design System owner.

## Figma UI kit

None (`design.figma_uikit` is empty: the product has no Figma UI kit of its own, per the person running this flow, 2026-11-25). The product's code is the only design source; the UpBase Design System fills only what the code lacks, styled with the theme above.

## Brand and tenant branding (both apps)

Rescanned 2026-11-26 (lms-package and ops-fe code, ops-fe rendered on staging).

`buildAntdTheme()` sets only `colorPrimary`, `colorLink`, `colorLinkHover`, `colorLinkActive`, `fontFamily` (`lms-package/packages/design-tokens/src/core/antd.ts:9-20`); every other antd global token stays at the antd 5 default. Default brand `#EF5941` (`lms-package/packages/design-tokens/src/core/defaults.ts:2`). Base tokens tenants cannot change: text `#141414`, secondary text `#595959`, border `#DCDDDD`, surface `#FFFFFF`, radius 4 / 8 / 12px (`defaults.ts:10-18`).

- **Hover / active.** The package itself derives hover = brand mixed 12% toward black, active = 24% (`lms-package/packages/design-tokens/src/core/scale.ts:16-45`): for `#EF5941` that is hover `#D24E39`, active `#B64431`. The hosts pin `#D94A33` for both (`ops-fe/libs/utils/src/tenant-theme.ts:9-10`, `lms-fe/libs/utils/tenant-theme.ts:13-14`). **Rendered on ops-fe staging (2026-11-26): `--up-color-brand-hover` = `#D24E39`**, so the derived value wins at runtime. Correction: the previous version cited `defaults.ts:2` for `#D94A33`; that value is not in the package.
- **Text on brand.** The package's contrast rule would pick `#141414` on `#EF5941` (white is 3.40:1); every host overrides `onPrimary: '#FFFFFF'` (`lms-fe/libs/utils/tenant-theme.ts:16-19`). Buttons render white text on brand.
- **ops-fe**: the brand changes per tenant at runtime: `GET /me` → `applyTenantFromMe` (`ops-fe/libs/utils/src/tenant-theme.ts:50-64`, called from `libs/state/src/context/UserProvider.tsx:171`) writes `--up-color-brand*` and the 50–800 ramp on `<html>`; antd re-renders through `useAntdBrandTheme` (`libs/hooks/src/use-tenant-theme.ts:35-38`). Cached in localStorage `up.tenant.v2` (`tenant-theme.ts:20`). `APPLY_BRAND_FROM_API = false` (`:17`) only turns off the tenant favicon. Tenant font is ignored by antd (hard-coded `Inter`, `apps/ops-fe/src/App.tsx:30-33`).
- **lms-fe**: the plumbing exists (`useTenantBranding`, `libs/hooks/useTenantTheme.ts:23-24`, falls back to `UPBASE_BRANDING`) but the only source wired is `PREVIEW_BRANDING = null` (`apps/lms-pro/src/app/tenant-branding.ts:3`, used at `layout.tsx:117-118`). The learner portal shows the default `#EF5941` today. Some screens hard-code `ANT_THEME_CONFIG = { colorPrimary: '#EF5941' }` (`libs/core/constants/index.ts:280-286`).
- **Packages do not follow the tenant**: most hard-code `#EF5941`; `test-result-package` reads `--up-color-primary` (fallback `#ef5941`), which ops-fe defines itself, not design-tokens (it writes `--up-color-brand`).
- **Prototype rule**: use `#EF5941` as primary and say in `mockups.md` that it is the tenant brand (it can change per tenant in ops-fe).

## Ops admin (ops-fe)

Rescanned 2026-11-26: code at `ops-fe@c5f91cd55` (`origin/main`, unchanged since 2026-11-25) and the rendered app on staging (`https://uplms-ops.staging.upbase.asia`, superadmin, default tenant) at 1440 / 768 / 390 px. Screens measured: Class List `/classes`, Class Detail `/classes/detail/{id}/setting` and `/students`, Create Class `/classes/create`, Student List `/students` and Student Profile `/student/profile/{id}/overview`, Gamification Settings `/gamification/settings`, Course Content (step 2 of `/course-full/{id}`), and the answer review of a test result (O12b, added at the person's request). Where code and render disagree, the rendered value is given and both are named. Screenshots and raw measurements are local only, not committed. Third pass the same day (DUNG1604): the layout at 1920 px (container centred) and the interaction, loading, empty and error states (buttons, inputs, selects and their menus, date picker, table, checkbox, pagination, tabs, switch), on the Class List, Class Detail (Students tab and an invalid id) and Gamification Settings.

```yaml
# ops-fe tokens (measured on staging 2026-11-26 unless marked "code")
name: UpLMS Ops admin (ops-fe)
description: >-
  Dense Metronic 8 admin on Bootstrap 5 with antd 5 controls: grey canvas (#F9F9F9), white bordered cards
  with almost no shadow, a dark 82px icon rail (#111424), Inter at a 13px root, orange tenant brand (#EF5941)
  on filled primary buttons. Users are staff, teachers and graders.
colors:
  primary: "#EF5941"            # tenant brand; --up-color-brand / --bs-primary
  primary-hover: "#D94A33"      # rendered button hover (Search, 2026-11-26 third pass); the CSS variable --up-color-brand-hover reads #D24E39 but buttons render #D94A33
  primary-subtle: "#FFF5F3"     # code: _variables.custom.scss:17-19
  canvas: "#F9F9F9"
  surface: "#FFFFFF"
  card-border: "#F1F1F4"
  rail-bg: "#111424"
  rail-separator: "#1C2039"     # code
  rail-icon-inactive: "#99A1B7" # code
  rail-icon-active: "#EF5941"
  text-body: "#181C32"          # gray-900
  text-heading: "#252F4A"       # gray-800, page title
  text-muted: "#99A1B7"         # breadcrumb, notched label in view mode, placeholder of native inputs
  text-muted-2: "#A1A5B7"       # inactive tab, select placeholder, settings description
  text-meta: "#B5B5C3"          # date range, contact meta on header cards
  text-secondary-button: "#78829D"
  input-border: "#DBDFE9"       # native inputs
  select-border: "#E1E3EA"      # antd selects
  label-on-border-edit: "#374151"
  table-header-bg: "#FAFAFA"
  table-divider: "#F0F0F0"
  status-solid-success: "#50CD89"   # class status chip "Public" (solid, white text)
  status-tint-success-bg: "#E8FFF3" # "Active" badge
  status-tint-success-fg: "#50CD89"
  error-text: "#F14C41"
  error-border: "#FF4D4F"
  bs-success: "#2C9AFF"         # Metronic $success is BLUE: never use it for success
  bs-info: "#176CDD"
  bs-warning: "#FFA800"
  bs-danger: "#F14C41"
typography:
  font: Inter (antd and Bootstrap); native inputs render in the system stack (-apple-system, Segoe UI, Roboto)
  root: 13px desktop, 12px below 992px
  page-title: 26/31.2 600 #252F4A
  breadcrumb: 14 500 #99A1B7
  entity-title: 19.5 600 #181C32     # name on detail / profile header cards
  card-title: 17.55 600 #181C32      # card header "Class Overview", "General Information"
  settings-title: 16 600 #252F4A
  section-count-title: 13.975 600 #181C32   # "Danh sách học viên (8)"
  body / table: 14/22 400
  table-header: 14/22 600 rgba(0,0,0,.88)
  tab: 14 600
  notched-label: 12 400
  error: 12.25 400 #F14C41
rounded:
  button: 8.45px      # 0.65rem
  select: 8.45px
  native-input: 6px
  card: 9.75px        # 0.75rem (not 16px)
  settings-card: 12px
  tree-row: 9px
  badge-solid: 4px
  badge-tint: 5.5px
  pagination-item: 6px
  avatar-list: 50%
  profile-photo: 8.45px
spacing:
  container-padding: 30px desktop, 20px below 992px
  content-left: 112px at 1440 (82 rail + 30)
  card-gap: 24px
  filter-gutter: 16px
  card-header: 70px tall, padding 0 29.25px, border-bottom 1px #F1F1F4
components:
  button: { height: 40px, padding: "11px 20.5px", font: 14 500, primary: "#EF5941 / white", secondary: "#F9F9F9 / #78829D, no border" }
  input-filter: { height: 40px, border: "1px #DBDFE9", radius: 6px, padding: 12px, placeholder-only }
  input-form: { height: 45px, label: "notched, 12px, on the border", required: "red *" }
  table: { header-height: 55px, row-height: "76.6px (83px with avatar)", cell-padding: 16px, header-dividers: "1px #F0F0F0, 22px tall", kebab: "67px column, sticky right" }
  pagination: { item: 32x32, active: "brand fill, white 13/500", size-changer: "10 / page" }
  tabs: { gap: 32px, padding: "12px 0", inactive: "#A1A5B7", active: "#141414 + 1px #EF5941 underline" }
  badge-tint: { padding: "4.2px 6.5px", font: 13 600, radius: 5.5px }
  badge-solid: { height: 24px, padding: 6px, font: 12 600, radius: 4px }
  switch: { size: 45x30, on: "#EF5941" }
  confirm: { width: 391px, radius: 8.45px, padding: "26px 22.75px", icon: "orange outline !", text: 15.75 400, buttons: "Yes brand 600 + No outlined", backdrop: "rgba(0,0,0,.45)" }
  fullscreen-topbar: { height: 56px, shadow: "0 1.3px 9.75px 3.25px rgba(0,0,0,.05)", padding: "8px 20px" }
```

### 1. Overview and visual style

- Grey canvas `#F9F9F9`; white cards with a **1 px `#F1F1F4` border, radius 9.75 px and no visible shadow** (measured; code shadow `0 3px 4px rgba(0,0,0,.03)` on settings cards only). Correction: the previous version said cards use `--up-radius-card` 16 px with shadow `0 0 40px …`; that token is used only by the grading screen (`libs/styles/src/component/Grade.scss:15-16`).
- Dark 82 px icon rail on the left; breadcrumb and a large title sit **on the canvas**, above the cards (no white top bar on desktop).
- Brand orange is used for filled primary buttons (Search, Create, Import, Save, Edit), the active tab underline, the active rail item, switches, the active pagination item and stepper progress. Unlike the learner portal, **primary buttons are orange, not charcoal**.
- Dense: 13 px root, 40 px controls on list screens, 45 px in forms.
- Light only. Metronic follows the OS dark preference through `data-bs-theme` (`apps/ops-fe/index.html:21-33`) while antd stays light; prototypes stay light.
- Labels are English; some titles and fields are Vietnamese on the same screen ("Danh sách học viên", "Số học viên tối đa", "Nguồn").

### 2. Colours and status

Front matter above for exact values. Notes:

- **Status has three systems in the code** (GAP-DS-005): Metronic `$success` is blue `#2C9AFF` and `$info` `#176CDD` (`_variables.custom.scss:34-84`); tokens `--up-color-success` `#50CD89`, `-warning` `#FB923C`, `-danger` `#F14C41` (`libs/styles/src/abstract/_tokens.scss:42-44`); `StatusBadge` text colours success `#07AF17`, warning `#F89707`, danger `#F01919`, info `#176CDD`, neutral `#99A1B7` on a 5% tint (`libs/ui/src/base/statusBadge/StatusBadge.scss:1-17`). Rendered: "Active" = `#50CD89` on `#E8FFF3`; class chip "Public" = solid `#50CD89`.
- **Standard for new screens (decided by DUNG1604, 2026-11-26): the light tint badge** (coloured text on a pale tint). The solid chip is kept only for the class status at the top of a class detail (`features/class-and-course/src/pages/class/detail/ClassDetail.scss:19-33`: Public `#50CD89`, Draft = brand, Blocked `#D35563`, Ended `#7239EA`).
- Error: field border `#FF4D4F`, message `#F14C41` 12.25 px with a warning triangle.
- Danger buttons use a third red `#F1416C` (`common/button-danger/ButtonDanger.module.scss:1-15`).
- `--bs-secondary` is brand at 14% alpha (`libs/styles/src/abstract/_tokens-metronic.scss:56-59`), so Metronic `btn-secondary` is brand-tinted; the grey secondary button is `ButtonSecondary`.
- Result-tag contrast: an intent may use a darker shade of the same ramp to reach WCAG AA (4.5:1) when it decides so (rule from sonhero981, 2026-11-25); the kit records only the colours the app uses.

### 3. Typography

Inter everywhere antd and Bootstrap render text (`App.tsx:28-34`, `apps/ops-fe/index.html:12`). **Native text inputs (`HookFormTextField`) render in the system font stack** (`-apple-system, Segoe UI, Roboto…`), measured on every form; antd selects render in Inter. **Decision (DUNG1604, 2026-11-26): prototypes keep the rendered behaviour** (system font in native inputs, Inter in selects). Be Vietnam Pro only inside the rich-text editor content.

Scale (measured, px at 1440): page title 26 / 600, entity title 19.5 / 600, card title 17.55 / 600, settings title 16 / 600, full-screen title 17.55 / 600, tab 14 / 600, table header 14 / 600, body and cells 14 / 400 (line height 22), breadcrumb 14 / 500, count title 13.975 / 600, meta 13.975 / 500, notched label 12, error 12.25. Below 992 px the root drops to 12 px and rem-based sizes shrink (page title 22.8 px).

### 4. Layout and navigation (app shell)

| Part | 1440 | 768 | 390 | Source |
|---|---|---|---|---|
| Rail | 82 px `#111424`, full height, logo top, icons, avatar + logout at the bottom, white square toggle (brand arrow) at the bottom edge | hidden; opens as a 295 px drawer from the burger | same as 768 | `libs/ui/src/layout/page-layout/PageLayouts.tsx:89-148`; drawer 320 in code, 295 measured |
| Submenu pane | 258 px when opened (code: 340 − 82); collapsed by default; rail hover opens a 250 px flyout | — | — | `layout/_variables.custom.scss:35,41`; `MenuLeftLms.tsx:41`. Correction: previous version said 250 px pane |
| Header | breadcrumb y 22 and title y 49 on the canvas inside a fixed 100 px header; no toolbar (the toolbar div is empty) | 70 px white bar: burger + logo; **breadcrumb and title hidden** | same as 768 | `Header.tsx:26-65`. Correction: previous version said a sticky 70 px toolbar |
| Content | `container-xxl` max 1440, **centred** (`margin: auto`), padding 30 → content from x 112, cards 1287 wide | cards from x 20, 722 wide | cards from x 20, 344 wide | `layout/base/_container.scss:6-24` |
| Footer | 60 px, "2026© UpBase" left, "About" right | — | — | `libs/ui/src/layout/footer/Footer.tsx:17-40` |

**Wider than 1440 (measured at 1920 on the Class List, 2026-11-26):** the content container stays 1440 wide and is **centred** in the space right of the rail (about 193 px free on each side at 1920); breadcrumb, title, cards and footer move with it; the rail stays fixed at the left edge. Code: `.app-container.container-xxl { max-width: 1440px }` (`libs/styles/src/layout/_grid.scss:22-26`) with Bootstrap's `margin: auto`. **Prototypes: give the content wrapper `max-width: 1440px; margin: 0 auto`**, never a left-aligned max width.

**Sidebar open and closed (measured at 1440 on the Class List, 2026-11-26; code from `ops-fe@c5f91cd55`).**

| | Closed (rail only) | Open (rail + submenu pane) | Mobile (< 992) |
|---|---|---|---|
| Width | rail **82 px** `#111424`, full height | rail 82 + pane **258 px** (total 340), pane on the same dark background | hidden; burger top-left opens an antd `Drawer` from the left, **320 px**, default mask (code `Header.tsx:41-45`); 295 px measured earlier |
| Shows | logo, 5 rail icons, avatar (40 px) and logout at the bottom | pane: group title "Academic Management" 14.95 / 700 `#78829D`, items 38 px (icon 16–20 px + label 13.975 / 500 `#5E6278`, radius 8.45), sub-items with a bullet | logo `LogosSappLogoDefaultMedia` 30 × 60 in the 70 px header |
| Opens / closes by | the toggle: a white 35 × 35 button (radius 5.5, `shadow-sm`, `ki-outline ki-arrow-left` in primary, rotated) at the bottom edge of the sidebar, lg and up only; rail items also open a **hover flyout** (antd Popover, 250 px, `rightTop`) without opening the pane | the same toggle, now at the pane's right edge | burger / drawer mask |
| Around it | content from x 112 | **content is pushed**, not overlaid: card from x 112 to x 370, width 1287 → 1029 | overlay `rgba(0,0,0,.2)` (code) |
| Motion | — | pane width and wrapper margin **.3s ease** (`_variables.scss:12-13,38,392`) | .3s |
| Item colours | rail icon `#7F8892`, white on hover (code), **active = primary icon on `#191C2F`** (rail item 81 × 54) | pane item normal `#5E6278`; **active = primary fill, white text**, radius 8.45; hover white text (code) | as open |
| Memory | remembered in **localStorage `sidebar`** (the code's naming is reversed: `handleOpenSideBar` writes `sidebar=true` and collapses the pane, `PageLayouts.tsx:52-84`); pages may force it closed (`showSideBar=false`) | | |

**Prototype sentence:** start with the sidebar closed (rail 82 px, as staging shows on a first visit); the toggle opens a 258 px pane that pushes the content with a .3 s ease; the active item is a primary pill with white text in the pane and a primary icon on `#191C2F` in the rail.

Breakpoints: sm 576, md 768, lg 992, xl 1200, xxl 1400 (`components/_variables.scss:394-401`). Spacer classes are px (`-5` = 20, `-8` = 32, `-10` = 40).

### 5. Component specs

- **Buttons** (`ButtonPrimary` 100 uses, `ButtonSecondary` 51, `ButtonIconPrimary` 70): height 40 (45 in large forms), padding 11 × 20.5, radius 8.45, 14 / 500. Primary brand fill, white; secondary `#F9F9F9` fill, `#78829D` text, no border; icon buttons put a Keenicon before the label. Split button (Next ▾, Add Student ▾): brand, divider, caret. Loading: spinner inside the button, lighter fill.
- **Filter inputs** (list pages): 40 px, placeholder only, native input border `#DBDFE9` r6, antd select border `#E1E3EA` r8.45, date pickers with a calendar icon right.
- **Form inputs**: 45 px with a **notched label** on the top border (12 px; `#374151` when editable, `#99A1B7` in view mode), red `*` for required; view mode is the same form disabled (text `rgba(0,0,0,.25)`), not a label / value list. Error: red border, message below with a triangle icon; rows move down.
- **Table** (antd, `common/table/Table.tsx`): header `#FAFAFA` 55 px, 14 / 600, 1 px `#F0F0F0` vertical dividers 22 px tall between header cells; body rows 76.6 px (83 px with a 50 px round avatar), cells padding 16, bottom border `#F0F0F0`, no outer border; `#` or checkbox first; horizontal scroll with the ⋮ column sticky right (67 px). Status can be an inline 40 px Select. Dates `DD/MM/YYYY`; ranges on one line ("24/11/2026 - 31/12/2026"); audit dates on two lines ("Created: dd/MM/yyyy HH:mm" / "Updated: …") in the Student List. **Rendered: the class name in the Class List is plain `#252F4A` text, not a brand link** (code `tableClasses.tsx:137-290` styles it as a link).
- **Pagination**: bottom right, 32 × 32 items r6, active brand fill, "10 / page" size changer, hidden on one page; optional "Import Log" link bottom left.
- **Tabs** (Metronic `nav-line-tabs`): 14 / 600, gap 32, padding 12 0, inactive `#A1A5B7`, active `#141414` with a 1 px brand underline; sit on the bottom edge of the header card; scroll horizontally on mobile (visible scrollbar) or wrap (profile).
- **Badges**: tint (standard) 26 px, 13 / 600, r 5.5, padding 4.2 × 6.5 ("Active", `BaseBadge`, 23 uses); tint table variant 27 px, 12 / 500, r 3, padding 4.2 × 8, 5% tint of the text colour (`StatusBadge`, 6 uses: Grading List "Awaiting Grading" `#F89707` on `rgba(248,151,7,.05)`, "Finish Grading" `#07AF17` on `rgba(7,175,23,.05)`); solid class chip 24 px, 12 / 600, r 4.
- **Header card** (detail, profile): padding ≈ 25–29 px; profile photo 160 × 160 r 8.45 (100 px below 992); name 19.5 / 600 with a brand verified icon; meta row with icons in `#B5B5C3`; "Completion" bar 300 × 5, track `#F1F1F2`, brand fill.
- **Card header**: 70 px, padding 0 29.25, bottom border; title left; action (Edit) right. Edit mode: rendered on the Account page (`/profile/setting`), Discard (grey) + "Save Changes" (brand), 45 px, sit **at the bottom right of the card** (code `base/EditModeActions.tsx:33-58` was read as "in the header"; the render wins). After saving the page returns to the view tab and shows the success toast.
- **Switch**: 45 × 30, brand when on.
- **Confirm dialog** (`useConfirm`, 150 uses): front matter values; buttons centred.
- **Modal** (measured on Import class): white, radius 8.45, shadow `0 6.5px 13px rgba(0,0,0,.1)`, width 611 at 1440; header 81 px (padding 22.75, title 18 / 600 `#252F4A`, ✕ right, bottom border `#F1F1F4`); body with the content; footer 80 px, padding 19.5, buttons **centred** (Cancel grey + brand, both 100 × 40); mask `rgba(0,0,0,.7)`. Code widths 300 / 500 / 800 / 1140, footer right-aligned with `footerEnd` (`libs/ui/src/base/modal/BaseModal.tsx:172-262`; `vendors/_antd.scss:140-172`).
- **Drawer** (measured on Course Category "Add Category"): from the right, full height, **720 px = 50% at 1440**, no radius, no shadow; header 70 px (padding 0 29.25, title 18 / 600 `#252F4A`, ✕ right, border `#F1F1F4`); body padding ≈29 with notched inputs full width; footer 67 px (padding 13 / 29.25, top border), Cancel (grey) + Save (brand) 100 × 40 **right-aligned**; mask `rgba(0,0,0,.45)`. Code default 550 / 350, most calls pass `50%` (35 of 53) (`base/BaseDrawer.tsx:104-113,194-278`).
- **Row ⋮ menu** (measured on the Class List): ⋮ cell 35 × 44; dropdown 200 px, white, radius 8.45, padding 6 0, shadow `1px 2px 11px #DFDFDF`, opens to the left of the ⋮; items 188 × 36, padding 8.45 6, radius 8.45, 12.35 / 500 `#78829D` ("Edit", "Edit Course Content"); hover brand text on brand-light (code `base/action/ActionCell.tsx:26-41`, not reproduced by synthetic hover).
- **Toast** (measured after "Save Changes"): react-hot-toast, **top centre** (y ≈ 16), white, radius 8, padding 8 10, shadow `0 3px 10px rgba(0,0,0,.1), 0 3px 3px rgba(0,0,0,.05)`, max width 350, a 20 px green circle check icon + text 13 px `#363636` ("Update Successfully!"); disappears after a few seconds (`apps/ops-fe/src/index.tsx:117`).
- **States**: see "Interaction states" and "Loading, empty and error states" below.

#### Interaction states (measured on the Class List, Class Detail and Gamification Settings at 1440 on 2026-11-26 unless marked "code")

The code's default primary is yellow `#FFB800` (antd `colorPrimary` and `--bs-primary`, `apps/ops-fe/src/App.tsx:23-29`, `components/_variables.custom.scss:17`); the tenant brand replaces it at runtime, so on staging every "primary" below renders `#EF5941`. A few tints stay yellow because they are hard-coded (marked).

| Component | Default | Hover | Focus / open | Selected / active | Disabled | Loading |
|---|---|---|---|---|---|---|
| Primary button | `#EF5941`, white 14 / 500 | `#D94A33`; transition background-color and color .15s | no focus ring (`$btn-focus-box-shadow: null`, code) | — | Bootstrap opacity .65 (code) | **spinner only, label hidden**, lighter fill, button disabled; width stays (Search 88 px) |
| Secondary button (Reset) | `#F9F9F9`, `#78829D`, no border | background `#F1F1F2` | none | — | opacity .65 (code) | same spinner (code) |
| Danger button | `#F1416C` (code) | `#D9214E` (code) | — | — | — | none (code) |
| Text input (native) | border `#DBDFE9` r6, placeholder `#99A1B7` 14 / 500 | border primary (code) | border **primary**, no shadow, no outline, transition .2s | — | white, border `#DBDFE9`, text and label `#99A1B7` (code) | — |
| Select (antd, single) | border `#E1E3EA` r8.45, placeholder `#A1A5B7` | **no change** | border primary, no shadow; with an error: shadow `0 0 0 .25rem rgba(241,76,65,.25)` (code) | value 14 / 500 `rgba(0,0,0,.88)`; greys to `rgba(0,0,0,.25)` while the menu is open | white, border `#E1E3EA`, value `rgba(0,0,0,.25)` | — |
| Select menu | white, radius 8, padding 0, antd shadow `0 6px 16px rgba(0,0,0,.08), 0 3px 6px -4px rgba(0,0,0,.12), 0 9px 28px 8px rgba(0,0,0,.05)`, field width, 4 px below; items 36 px, padding 6.5 / 12, 14 / 400, no radius, no check mark | item background **`rgba(255,187,0,.07)` (yellow, hard-coded)**, text primary 500 | keyboard-active item: primary text 500 | selected item: primary text 500, no background | — | — |
| Searchable select (Code) | typing filters in the field itself; list max 256 px, virtual scroll | as above | — | — | — | no results: one 32 px row "No data" `rgba(0,0,0,.25)`, no illustration |
| Multi-select (Question Bank "Question Type", measured) | same 40 px field; chosen values as **tags**: `#F9F9F9` background, text `#374151` 12 px, radius 4, 24 px, padding 0 4 0 8, ✕ `rgba(0,0,0,.45)`; tags that do not fit collapse into a "+ N ..." tag; **no clear icon**; the filter **waits for Search** (URL unchanged until then) | menu item `rgba(255,187,0,.07)`, primary text 500 (as single); the option name shows as a small tooltip | border primary, no shadow; the menu stays open while choosing; menu 293 × 256, items 36 px as single | **selected item: white background, primary text 500, primary check mark at the right** | — | — |
| Dependent selects | Section and Activity are **disabled until a Course is chosen** (Question Bank) | | | | | |
| Date picker | 40 px, calendar icon right | — | antd panel 288 × 348, radius 8, menu shadow; header "Nov2026" 600; Mo…Su; cells 24 px r4; today = 1 px primary ring; footer "Today" | selected cell primary (code); range band `#FFFAF0` (code) | — | — |
| Table row | white; link (class name) `#252F4A` 14 / 400, no underline | row `#FAFAFA` (sticky ⋮ cell too); link turns **primary** | — | **selected row `rgba(239,89,65,.1)`** (measured; code reads `#FFFAF0`); a "Delete Selected" button appears beside Reset / Search | — | see below |
| Checkbox (table) | 16 px, radius 4, border `#D9D9D9`, white | border primary (code) | — | checked: primary fill and border, white tick | header checkbox disabled while the table is empty | — |
| Pagination | 32 × 32 r6, 500 | `rgba(0,0,0,.06)` | — | active: primary fill, white | prev / next `rgba(0,0,0,.25)`, not-allowed | — |
| Line tabs | `#A1A5B7` 14 / 600 | **1 px primary underline appears, text stays `#A1A5B7`** | — | `#141414` + 1 px primary underline | — | — |
| Switch | 45 × 30, `form-check-input`; **on** = primary fill and border, white knob right; **off** = `#F1F1F4` fill, white knob left (measured by turning Leaderboard off and on again) | — | — | saving on toggle: a toast "Leaderboard saved" (the setting's name + "saved") | **disabled** (children of a switched-off parent keep their value): fill and border **`#99A1B7`**, cursor not-allowed, no opacity change; e.g. Leaderboard off disables Show levels / points / activities / badges / courses | — |
| Tooltip | **white background, black text**, top, Inter (code: `base/tooltip/Tooltip.tsx:5-42`, `_antd.scss:87-98`); not antd's dark tooltip | | | | | |

#### Loading, empty and error states

- *Loading (measured with a slow network)*: the Search button shows only a spinner; the table keeps its header and rows, the rows fade (antd `Spin` blur, ≈ .5) and four brand dots (32 px) spin in the middle. Detail headers show two antd `Skeleton.Button active block` bars (`common/DetailHeader.tsx:17-25`, code); `LoadingTable` renders one row of `Skeleton.Input size="large" active` per column (code); antd default skeleton colours. A full-screen `Spin size="large"` covers the app during global loading (`App.tsx:32`, code).
- *Empty*: antd simple Empty 64 × 40 above "No data" 14 px `rgba(0,0,0,.45)`, area 167 px, **pagination hidden** (Class List search with no match; Class Students with no learners). Some tables pass "No matching records found." (`NotData.tsx:3-8`, code).
- *Error (measured: Class Detail with an id that does not exist)*: the page keeps the breadcrumb and title and shows **nothing else**; a react-hot-toast error toast "Class not found" (white pill, red circle ✕, 13 px `#363636`) appears top centre, **twice** (the request is retried). All API errors go through one global `toast.error(...)` (`libs/service/src/request.ts:180-209`, code); no inline error state or error boundary. The 404 route: "Oops!", "We can't find that page.", image, small primary "Return Home" (`apps/ops-fe/src/pages/404/NotFound.tsx:23-32`, code).
- **Rule for new screens**: follow the intent's requirements for loading, empty and error messages; where they are silent use the patterns above, but **never leave a page blank on an error**: keep the shell, show the message in the card where the content would be, with a retry when it makes sense.

### Icons (ops-fe)

- **Sets** (`ops-fe@c5f91cd55`): **Keenicons** font through `KTIcon` (`libs/_metronic/src/helpers/components/KTIcon.tsx:7-27`; 168 uses in 108 files; renders `<i class="ki-{type} ki-{name} fs-4">`); the type defaults to **duotone** from the layout config (`_LayoutConfig.ts:9`) but screens pass **outline** most often (22 explicit outline, 4 solid, 1 duotone). **Own SVG components** for the rail and empty states (`libs/ui/src/common/icons/common.tsx`, 106 exports, e.g. `DashboardHomeIcon` 22 × 22 `currentColor`). `@ant-design/icons`: a type import only; Bootstrap Icons: 11 leftovers. **A new screen takes Keenicons outline for actions and the rail SVGs as they are.**
- **Sizes per context** (code; render where noted): rail 22–24 px SVG in an 81 × 54 item (measured); logout `ki-outline ki-exit-right fs-1` 23 px `#A1A5B7` (measured); buttons `fs-4`; icon-only button 30 px box; kebab `ki-dots-vertical fs-2x` or `dots-horizontal fs-2`; table delete `ki-trash fs-3` gray-500; search `ki-outline ki-magnifier fs-2` gray-500; close `ki-outline ki-cross fs-1`; burger `ki-burger-menu-6 fs-2x`; select caret `DownIcon` 9 × 6; empty state `NoDataIcon`.
- **Colour per state**: normal gray (`#7F8892` in the rail, gray-500 `#99A1B7` in fields and tables); active primary; white on primary buttons; disabled = the button's opacity .65; an error colour for icons: not in ops-fe.
- **Usage rules**: icon + text in primary buttons (Import `file-up`, Create `plus`, gap about 6 px; `me-1` in `ButtonIconSecondary`); icon-only buttons have **no tooltip and no `aria-label`** (only 4 in the repo): a new screen adds an `aria-label`.

| Action | Name in code | Notes |
|---|---|---|
| Add | `KTIcon iconName="plus"` (109 uses) | also `plus-square`, `plus-circle` |
| Edit | `notepad-edit` (20) | |
| Delete | `trash` (25) | `fs-3 text-gray-500` in tables |
| Kebab / more | `dots-vertical` (11), `dots-horizontal` (2) | row menu O2 |
| Import / upload | `file-up` (11), `folder-up` (4) | |
| Download / export | `file-down` (4) | |
| View | `eye` (2) | password field `ki-duotone ki-eye` |
| Search | `ki-outline ki-magnifier` (7) | |
| Filter | `filter` | |
| Close | `ki-outline ki-cross` (20) | drawers, detail headers |
| Expand / collapse | `down`, `right`, `arrow-up` | |
| Back | `black-left`, `arrow-left` | dialog back `fs-3 pe-1` |
| Calendar | `calendar-8` outline, `ki-duotone ki-calendar` | date pickers use their own calendar SVG |
| Info | `ki-duotone ki-information-5` | |
| Logout | `ki-outline ki-exit-right` | rail bottom |
| Sidebar toggle | `ki-outline ki-arrow-left`, rotated 180° | |

Copy: not found. 67 more uses pass `iconName={expression}`.

### Logo and global loading (ops-fe)

- **The logo**: `SappMenu` (`libs/assets/src/icons/sapp_menu.svg`), the orange rounded-square "U" mark, **44 × 45 px at (19, 24)** in the rail (measured; class `sapp-h-45px`), links to **`/operation-dashboard`** (`MenuLeftLms.tsx:188-191`). Variants: `LogosSappLogoDefaultMedia` (`media/logos/sapp-logo-default.svg`) in the mobile header (30 × 60, links to `/`) and on the login and password pages (125 px wide; the login people see is the Keycloak page O15); favicon `/sapp.svg`; the `sapp.png` copies are not for new screens. No tenant logo logic: the mark is hard-coded. **Prototypes use this mark, never a letter in a box.**
- **Global loading (rendered)**: on a full reload with a slow network, a **white full page with the logo mark (about 54 px) centred and three brand dots (about 12 px) below that pulse in turn** (measured; the same screen as the learner portal). Its source is **not found in `ops-fe`** (no splash element; `index.html` links a missing `/splash-screen.css`); it may come from a shared layer. Inside the app the only global loader in code is antd `<Spin size="large" fullscreen>` (`App.tsx:32`, antd default dots and a dimmed backdrop), used by one screen (question preview). **A prototype's "Page loading" state uses the rendered screen (white, logo, three dots); block loading uses the skeleton and table spin of section 5.**

### 6. Do's and Don'ts

Do:
- Use `PageLayouts` for shell pages (80 uses) and `CreateEditLayout` for full-screen create / edit (26).
- Put filters, actions and the table in **one** card: filters first, Reset + Search left, other actions right.
- Use notched-label inputs (`HookFormTextField` 392, `HookFormSelectAntd` 397) and show view mode as the disabled form.
- Use `BaseModal` (96) over antd `Modal` (5), `BaseDrawer` (53) at `50%`, `useConfirm` for confirmations, `toast` for feedback (480).
- Label create buttons **"+ Add X"** (most used, 29; "New" 18, "Create" 16). Decided by DUNG1604, 2026-11-26, replacing the earlier "+ Create X" rule (buidhui, 2026-11-25). Existing screens such as "Create Class" stay as they are.
- Use Keenicons (`KTIcon`, 118 uses); not `@ant-design/icons`.
- Centre the content container above 1440 px (`max-width: 1440px; margin: 0 auto`), rail fixed at the left.
- Make links and clickable names dark (`#252F4A`) that turn primary on hover, as the class name in the Class List; there is no blue or underlined link style.

Don't:
- Don't put buttons in the page header (breadcrumb / title row); actions live in cards.
- Don't use Metronic `$success` (blue) or `--bs-secondary` (brand tint) for meaning "success" or "neutral".
- Don't copy these known defects: the course stepper bar breaks below 992 px (labels wrap, circles squash into the Next button); on the class Students tab at 390 px the "+ Add Student" split button overlaps Search; the blue link `#3699FF` (`_misc.scss:59-65`); two badge specs (`BaseBadge/Badge.scss:1-5` vs `StatusBadge.scss:19-23`); drawer widths (11 values).
- Don't copy the "+ 0 ..." overflow tag that the Question Bank multi-select shows when all chosen tags fit (a responsive `maxTagCount` defect).
- Don't copy the blank error page (Class Detail with a bad id shows only the title and a doubled error toast). The yellow menu-hover tint `rgba(255,187,0,.07)` is what renders today, so prototypes keep it (the rendered page wins).

### Page layouts (ops-fe)

Shell: `PageLayouts(pageTitle, breadcrumbs)` wraps every page except full-screen forms, wizards and the grading workspace. **The page header never holds buttons: every action sits inside a card.** All rows were measured on staging on 2026-11-26 (O2, O5, O7, O10, O11, O13–O16 in a second pass the same day) except O12, which superadmin could not open (see its row).

| # | Pattern | Structure | Code | Example |
|---|---|---|---|---|
| O1 | List page (measured) | one white card: filter grid 4 per row ≥1200 (2 at 768, behind a "Filter" button and drawer below 768), 40 px controls, gutter 16; below the filters Reset (grey) + Search (brand) left, `Import X` (brand, icon) + `+ Add X` / `+ Create X` (brand) right; table as in section 5; pagination bottom right, "Import Log" bottom left. At 390: `+ Create Class` + square icon button (import) + "Filter" | `libs/ui/src/common/LayoutTable.tsx:32-51`; `layout/grid/GridLayout.tsx:16-30`; `common/BaseFilterBtn.tsx:28-46`; `features/class-and-course/src/pages/class/class-list/index.tsx:100-189` | Class List `/classes`, Student List `/students` |
| O2 | Row action menu (measured) | ⋮ in the sticky last column → dropdown 200 px opening to the left, white, radius 8.45, shadow `1px 2px 11px #DFDFDF`, items 36 px, 12.35 / 500 `#78829D`, plain text labels (Class List: Edit, Edit Course Content; Grading List: View Result, Grading History) | `base/action/ActionCell.tsx:26-41` | Class List, Grading List |
| O3 | Detail: header card + tabs (measured) | header card (y 100, h 144): entity title 19.5 / 600, meta row (solid class chip, calendar + date range `#B5B5C3`), line tabs on the card's bottom edge (Overview, Students, Groups, Mentors, Grading, Test/Quiz, Resources); h1 stays generic ("Class Detail"); gap 24; content card per tab: Overview = card header "Class Overview" + Edit, body = disabled notched form, two columns gap 24; list tabs = filters, Reset / Search, actions right, count title "Danh sách … (N)", table | `components/classes/profile/ClassCard.tsx:14-45`; `pages/class/detail/ClassDetail.tsx:42-143`; `ListStudent.tsx:617-714` | `/classes/detail/{id}/setting`, `/students` |
| O4 | Profile detail (measured) | header card: photo 160 (100 below 992), name + verified icon, tint "Active" badge, phone and email with icons, Completion bar, tabs **Overview / Class & Course / Security** (correction: not five tabs); Overview = card "General Information" + Edit → nested bordered sub-cards ("Personal Information", …) with full-width disabled notched inputs; dashed warning callout `1px dashed #FFA800` (correction: not blue). Own account `/profile/overview` instead shows label / value rows (label 14 `#99A1B7`, value 14 / 500) and tabs Overview / Setting / My Role | `features/user/src/pages/student-profile/index.tsx:30-44`; `libs/ui/src/base/card/Card.tsx:33-89`; `StudentGeneralInfoSetting.tsx:166-186` | `/student/profile/{id}/overview` |
| O5 | Master–detail, two columns (re-measured 2026-11-26 on Role Detail of "Demo Group - Quản lý") | left card 418 px: role name 19.5 / 600, "Total users with this role: N" 14 / 500 `#99A1B7`, then a collapsible permission tree (rows ≈ 47 px with a › caret, group name + count "Group (1)" in `#78829D`, 1 px dashed dividers), then **"Edit Role" (light button: `#F1F1F4`, text `#252F4A` 14 / 500, 90 × 40, radius 8.45) and "Delete" (text link, `#F14C41` 13 / 600)** at the bottom of the card (**correction:** the second pass said there were no Edit / Delete buttons; it measured a role where they did not show); right card 853 px (gap 16): grey filled search pill "Search member" (no border, search icon) left, `+ Add User` (brand) right, table (checkbox, Name, Email, Phone (bold), Joined Date, ⋮). "Edit Role" opens O17; "+ Add User" opens an O10 picker ("Add User" title left, Add (brand) + Cancel right, filters Search / Role / Active / Sort by / From / To date, table Code, Name, Email, Phone, Role, Date) | `features/role/src/pages/roles/detail/RoleDetail.tsx:69-77` | `/roles/detail/{id}` |
| O16 | Card grid list (measured, new) | Roles List: toolbar card (search 400 px with brand focus border, `+ New Role` brand, `Export` with download icon on `#F1F1F4` / `#252F4A`), then a 3-column grid of cards 423 × 388, gap ≈10; card: name 19.5 / 600, "Total users with this role: N" 14 / 500 muted, up to 5 permission rows with a short brand dash bullet in `#A1A5B7`, "and N more..." italic; bottom row of grey secondary buttons View Role, Edit Role, `+ Add User` | `features/role/src/pages/roles/` | `/roles` |
| O17 | Edit / New Role: full-screen permission form (measured 2026-11-26, nothing saved) | antd `Modal` full screen (`modal-fullscreen`) with the O8 top bar: 56 px white, shadow `0 1.3px 9.75px 3.25px rgba(0,0,0,.05)`, Cancel (grey) left, "Edit Role" 17.55 / 600 centred, Save (brand) right; body padding 28: row of two notched inputs 669 px wide, 45 px ("Role name *"; "Code *" disabled when editing); then **25 permission groups as separate antd Collapse cards in two columns** (x 29 and 722, 669 px each, ≈ 32 px between cards): card background `rgba(0,0,0,.02)`, 1 px `#D9D9D9`, radius 8; header 48 px, padding 12 / 16: a **group checkbox** (selects all), the group name 13.975 / 500 `rgba(0,0,0,.88)`, chevron › right (⌄ when open); open body white with a 1 px `#D9D9D9` top border, padding 16, **permissions as checkboxes in two columns** (row ≈ 41 px). Checkbox: Metronic `form-check-input` 23 × 23, radius 6.3; off `#F1F1F4`, no border; on = brand fill with a white tick. Label 14 / 500: **checked `#252F4A`, unchecked `#A1A5B7`**. Groups are in reverse alphabetical order (Teacher Schedule … Attempt Grading), including **"Group"** (View group membership logs, Assign group responsibles, Manage learner groups, View learner groups, Assign classes to groups) and **"Dashboard Sis"**. **No data-scope control exists on any permission** (a scope per permission is new: GAP for the Report & Dashboard intent) | `features/role/src/pages/roles/` | Roles List → Edit Role / New Role |
| O6 | Settings page, auto-save (measured) | stack of cards, gap 24, padding 32 (20 / 16 below 768), radius 12, border, faint shadow; first card has two plain rows; others: caret ▸ + title 16 / 600 + description 14 `#A1A5B7`, switch right; no Save button; turning off asks with a Popconfirm | `features/gamification/src/pages/settings/SettingsPage.tsx:56-117`; `components/settings/SettingCard.tsx:35-58` | `/gamification/settings` |
| O7 | Form page inside the shell (measured) | Case Study Detail (breadcrumb `LMS / Case Studies / Case Study Detail`): card 1 = notched "Case Study Name *" input full width + "Description *" TipTap editor in a notched box (toolbar row on a grey `#F9F9F9`-like strip, radius 8; font picker Be Vietnam Pro, size 16); no Save visible in view state; card 2 (gap 24) = grey filled search pill left, `Reorder` and `+ Add Question` both **brand** right, count title, table (Order, Question, Type, ⋮) inside a nested bordered box (radius 9.75) | `features/class-and-course` (Case Study) | `/case-study/{id}` (list `/question-bank/case-study`) |
| O8 | Full-screen form, no shell (measured) | fixed white top bar 56 px with a faint shadow: Cancel (grey) left, centred title 17.55 / 600, Save (brand) right; centred column 766 px (code: 886 max minus paddings), notched 45 px inputs, two per row with gap 24, row pitch 77; one column at 390 | `libs/ui/src/layout/fullscreen/CreateEditLayout.tsx:47,87-174`; `pages/class/create/CreateClass.tsx:543-860` | `/classes/create` |
| O9 | Full-screen wizard (measured) | top bar (white, shadow `0 4px 8px #0000000f`): ← "Course List" (grey) left, stepper centre (40 px circles; done / active brand fill + brand 16 / 500 label; pending white with `#99A1B7` outline and label; short connector lines), split "Next ▾" (brand) right. Leaving step 1 asks "Are you sure you want to save?". Step 1: left column of 276 px cards (Thumbnail, Status) + right "General" card with the TipTap editor. Step 2 Course Content: rows as white cards 60 px, border `#F1F1F2`, radius 9, padding 14 / 24, gap 22; section rows have a ▸ caret, test rows show the duration right (`#7E8299`), ⋮ on each. Row hover = pale brand + brand border (code); the selected row is white with a shadow (correction). Breaks below 992 px (defect) | `pages/courses/course-detail/index.tsx:25-93`; `tree-course/react-sortable-tree.tsx:43-44`; `node-renderer-default.css:84-116,443-463` | `/course-full/{id}` |
| O10 | Full-screen picker / sub-list (measured) | "Add Student" from the class Students tab: full-viewport white sheet (no shell, no radius), content column x 165–1261 (1096 px); title "Add Student" 17.55 / 600 left, `Add` (brand) + `Cancel` (grey) right at the top (note: Add before Cancel here); filter row of 4 (Search, Sort by, From date, To date), Reset / Search below; table with checkbox, ID, Student name, Email, Phone, Date ("Created: … / Updated: …" two lines), rows 77 px | `libs/ui/src/common/BaseHeaderDetail.tsx:13-33`; `ModalTestQuizDetail.tsx:142-189` | class Students tab → Add Student |
| O11 | Import flow (measured: upload modal) | "Import Class" → modal 611 px: title "Import class", dashed dropzone 547 × 378 (border `1px dashed #D9D9D9`, radius 8, bg `rgba(0,0,0,.02)`) with an XLS file icon, "Drag & Drop your file here", "or", `Browse` (brand), "File supported: CSV or XLSX"; below: "Tải file mẫu: filemau.xlsx" (antd blue link); footer centred Cancel / Import. Result modal 550 and Import Report page not captured (would need a real import) | `libs/ui/src/base/upload-file/ModalImport.tsx:317-381`; `ModalImportComplete.tsx:26-36` | Class List → Import Class |
| O12 | Grading workspace (not reached) | superadmin's Grading List menu offers only View Result and Grading History, so the grading screen itself was not opened on staging. DUNG1604 (2026-11-26): "Màn grading UI giống màn result 90%", so build it from O12b and add the grading controls. It shares the layout and `Grade.scss` with O12b (dark header, question chip strip, dark question bars); the previous version also described a resizable comment panel (406 px default; not found again in code). Grading List itself (measured): O1 list with filters Search / Status / Class / Test/Quiz, test name in `#99A1B7`, `StatusBadge` tints, times "11:12 \| 16/11/2026" | `features/grading/src/pages/grade/index.tsx:164-206` | `/grading-list` |
| O12b | Answer review / result, grading layout (measured 2026-11-26, added at the request of DUNG1604) | full screen, no shell, canvas `#F9F9F9`. **Dark header** 64 px `#111424`, padding 12 / 24: test name 18 / 600 white left; centred score pill ("Total: 18.18 (18%) = Multiple Choice: … + Essay: …" with an info icon) bg `rgba(255,255,255,.08)`, border `1px rgba(255,255,255,.2)`, radius 8, padding 6 / 12, text 14 `rgba(255,255,255,.7)` with bold white numbers; right: grid and ✕ icon buttons 36 × 36, radius 8, same translucent border. **Question strip** white, 60 px, padding 12 / 24: number chips 36 × 36, radius 8, gap 8, 14 px; correct = green `#50CD89` outline and text, incorrect = red `#F14C41` outline and text, not answered / pending = grey `#78829D` text with `#E1E3EA` border; the current question is filled (green or red) with white text. **Question card** (24 px from the edges, width 1392 at 1440): white, radius 16, border `#F1F1F4`, shadow `0 0 40px rgba(94,107,141,.08)`; dark top bar 50 px `#111424`, padding 14 / 24: "Question n:" 14 / 600 white, status ("Correct" `rgba(255,255,255,.7)`, "Incorrect" `#F14C41`), thin separators, a globe icon with the class-wide correct rate ("66.66%"), "Time Spent: 00:03"; body padding 32: question 16 / 24 `#404041`, options 16 px with radio (single choice) or checkbox (multiple), correct options in green `#397839`, the student's wrong option in red with a red checked box, a grey "Student's Answer" chip (12 px `#7E8299` on `#F1F1F2`, radius 3, padding 0 8) after each option the student picked; divider `1px #E1E3EA`, then "Explanation" 16 / 600 `#181C32` and its text 16 `#404041`. Clicking a chip navigates to `/answer/{answerId}`. 390: header stacks (title, pill wraps, icon buttons below), chips scroll horizontally, the card keeps 24 px margins | `features/grading/src/pages/grade/index.tsx`; `components/grade/QuestionDetails.tsx`; `libs/styles/src/component/Grade.scss` (uses `--up-radius-card` 16 and the `0 0 40px` shadow); entry from the result dashboard (`@upbase-tech/test-result-package` `ResultDashBoard`, `features/class-and-course/src/components/result-dashboard/ResultDashboard.tsx`) | `/result-dashboard/{attemptId}/class/{classId}/answer/{answerId}` |
| O13 | Dashboard (measured) | "SIS Operational Dashboard", no footer. No chart chosen: one white card (no border) with "Chọn loại biểu đồ" 28 / 700 `#252F4A` centred and 3 tiles 371 × 346 (border 2 px `#F1F1F4`, radius 12) with grey chart illustrations and a label 16 / 600 `#8F95B2`. Chart chosen (`?chart=…`): chart-type select right-aligned above the card (≈320 px), card with 7 filters (4 per row) + Reset / Search, then a bordered chart area; without Course and Class Code it shows the empty hint (section 5). No KPI row | `features/dashboard/src/pages/index.tsx:218-284` | `/operation-dashboard` |
| O14 | Certificate designer (measured: empty) | `/create-template`, no shell: white top bar ≈62 px with inline notched inputs "Template Name" (295 px) and "Course Category" select left, Cancel (grey) + Save (brand) 100 × 40 right; canvas `#EBEBEB` full width; empty state = centred `Upload File` brand button (45 px, upload icon). Editing toolbar not captured (needs an uploaded image). Entry: Certificates list (O1, inline status Select "Published", two-line dates, `+ Create Template`) | `features/certificate/` | `/certificates` → Create Template |
| O15 | Auth pages (measured; correction) | served by **Keycloak** (`accounts.staging.upbase.asia`, repo `keycloak`), not ops-fe: white page, **Be Vietnam Pro**; left ≈656 × 744 illustration carousel card (radius ≈32, pale brand gradient, dot pager); right: "upbase" logo, card 574 px (radius 16, padding 40, shadow `0 4px 16px rgba(0,0,0,.08)`): "Login to continue learning" 24 / 600 `#1F2937`, italic subtitle "Be a better you everyday" `#6B7280`, two 56 px outline buttons (border `#D1D5DB`, radius 8, 16 px): "Continue with Lark", "Continue with Credential". Credential step: "‹ Back to login options", notched inputs 48 px (border `#D1D5DB`, radius 6, label 12 `#404041`), password with eye icon, full-width `Login` 48 px (disabled `#F6F6F6` / `#9CA3AF`), "Keep me logged in" checkbox. Previous version described a `#F9F9F9` page with a centred 600 px card and a brand button: not what staging shows | `keycloak` theme (not scanned) | staging login |

Overlays (ops admin), all measured except the Popconfirm: right drawer (50% = 720 px at 1440, footer right), modal (611 px Import, footer centred, mask `rgba(0,0,0,.7)`), confirm (front matter, mask `rgba(0,0,0,.45)`), toast (top centre, white pill, green check), Popconfirm on switches (code), row ⋮ menu (O2). Specs in section 5.

Known inconsistencies (do not copy into new screens): create forms live in three containers; rule for new screens (buidhui, 2026-11-25, kept): a drawer for a small entity (≤ 6 fields), a full-screen form otherwise. Modal footers centred or right-aligned; bulk delete is pink, not brand; "Action" header present on some tables, blank on others; mixed Vietnamese / English labels; the sign-in "Forgot Password?" link is antd blue.

### Theme against the UpBase Design System (ops-fe)

Kept from the previous version (commit `a2b01c3`) and re-checked on 2026-11-26.

| Token | Value (rendered or code) | Source | UpBase Design System |
|---|---|---|---|
| primary color | `#EF5941` (tenant brand); hover rendered `#D24E39` (code `#D94A33`); subtle `#FFF5F3` | `_variables.custom.scss:17-19`; `libs/styles/src/abstract/_tokens.scss:16-49` | `#f95838`: differs (GAP-DS-003, GAP-DS-004) |
| font family | `Inter` 300–700 (Google Fonts); native inputs render in the system stack; Be Vietnam Pro only for editor content and certificates | `App.tsx:32`; `apps/ops-fe/index.html:12`; `libs/styles/src/base/_typography.scss:10` | Roboto: differs (GAP-DS-004) |
| base font size | root 13px desktop, 12px below 992px; antd components keep 14px | `libs/assets/src/sass/layout/_variables.custom.scss:16-18`; `layout/base/_reboot.scss:17-28` | 14: differs (GAP-DS-004) |
| border radius | buttons and selects 8.45 (0.65rem), cards 9.75 (0.75rem), settings cards 12, native inputs 6 (antd default) | `_variables.custom.scss:62-64`; `SettingCard.module.scss:9` | 6 / 8 / 4 / 2: differs (GAP-DS-004). Correction: cards are not 16px |
| control height | buttons 40 (45 large); filter inputs 40; form inputs and selects 45 | `libs/ui/src/base/button/Button.scss:13-36`; `BaseTextField.tsx:106`; `BaseSelect.tsx:26-27` | 32 / 24 / 44: differs (GAP-DS-004). Correction: not 32 for antd inputs |
| status colors | four sets, see section 2 | `_tokens.scss:42-44`; `_variables.custom.scss:34-84`; `StatusBadge.scss:1-17` | antd semantic colors: differs (GAP-DS-005) |
| neutrals | Metronic greys: muted `#99A1B7` (most used hex, 205 hits; correction: 94 before), borders `#DBDFE9` (50), `#E1E3EA`, `#F1F1F4`, `#D6DCE8` | hard-coded across `features/` | antd neutrals |

### Component inventory (ops-fe)

Kept from the previous version and re-checked against the code on 2026-11-26 (corrections marked). Paths relative to `ops-fe/libs/ui/src/`.

| Component | Path | Wraps / based on | Notes |
|---|---|---|---|
| ButtonPrimary | `common/button-primary/` | Bootstrap `btn` | brand fill, 14 / 500, hover brand active; 100 uses |
| ButtonSecondary | `common/button-secondary/` | Bootstrap `btn` | `#F9F9F9` fill, `#78829D` text, hover `#F1F1F2`, no border; 51 uses. A brand-tint `.base-btn--secondary` also exists (`ButtonPrimary.module.scss:39-64`): don't use it for new screens |
| ButtonIconPrimary, ButtonDanger, ButtonIcon*, ButtonLoading | `common/button-*`, `base/button/` | Bootstrap `btn` | danger `#F1416C`; heights 40 / 45 in use (30 / 50 / 70 classes exist) |
| ButtonDropdown, ButtonToggleDropDown | `base/` | antd Dropdown | split buttons (Next ▾, Add Student ▾) |
| BaseTextField | `base/textfield/BaseTextField.tsx` | antd Input | 40 px on lists, 45 px in forms (`:106`) |
| HookFormTextField / TextArea / NumberField | `base/textfield/HookFormTextField.tsx` | native input | notched label always floated (`Hookformtextfield.scss:145-153`); system font when rendered |
| BaseSelect, BaseSelectLoadmore, HookFormSelectAntd, HookFormSelectMultiple (+ ~23 domain selects) | `base/select/` | antd Select | 45 px default (`BaseSelect.tsx:26-27`), border `#E1E3EA` |
| DateTimePicker, RangePicker, HookformTimePicker, HookFormColorPicker | `base/` | antd pickers / ColorPicker | calendar icon right |
| BaseCheckbox, BaseRadio, HookFormSwitch | `base/checkbox/`, `base/radiobutton/`, `base/switch/` | Metronic `form-check` | unchecked light grey fill, checked brand; switch 45 × 30 |
| BaseModal, ConfirmModal, PopupConfirm, ProcessingModal, NewPopupConfirm | `base/modal/BaseModal.tsx`, `common/` | antd Modal re-skinned / SweetAlert style | widths 300 / 500 / 800 / 1140, mask `#000000B2`; confirm measured (front matter) |
| BaseDrawer | `base/BaseDrawer.tsx` | antd Drawer | default 550 / 350, usually `50%`; footer Cancel + Save right; asks to confirm when closing a dirty form |
| Table, DragSortTable, ActionCell | `common/table/Table.tsx`, `base/action/ActionCell.tsx` | antd Table | see section 5; 129 uses |
| BasePagination | `base/pagination/BasePagination.tsx` | antd Pagination | active page brand |
| BaseTabs, Tabs | `base/tabs/` | Metronic `nav-line-tabs` | rendered gap 32 (code `me-10`), 14 / 600, active underline 1 px brand |
| Card, BaseBadge, StatusBadge, RoleBadge | `base/card/Card.tsx`, `base/BaseBadge/`, `base/statusBadge/StatusBadge.tsx` | Bootstrap / custom | **correction: StatusBadge is a light tint, not a solid fill**; solid chips are the class-status `.base-class-icon-*` only; RoleBadge = light tint per role (seen on `/profile/overview`) |
| BaseHeaderBreadcrumbs, BaseHeaderDetail, DetailHeader, HeaderTab | `common/`, `base/` | custom | breadcrumb + title; detail header with skeleton while loading |
| Tooltip | `base/tooltip/Tooltip.tsx` | antd Tooltip | white background, black text (`:5-6,32-38`) |
| Collapse, ProgressCircle, LoadingTable, NotData, UpBaseLoading | `base/`, `common/` | antd Collapse / Progress / Skeleton, custom | Collapse with Bootstrap accordion look (`_antd.scss:253-306`) |
| UpbaseEditorField, MarkdownEditor, upload set | `base/` | UpbaseEditorV2 (TipTap), @uiw/react-md-editor, antd Upload / Image | |

Overlays: measured on 2026-11-26, see section 5 (drawer, modal, confirm, toast, row menu). Code notes kept: drawer body `d-grid gap-6` and it asks to confirm when closing a dirty form; modal footer right-aligned with `footerEnd` in 11 places. Empty and loading (kept): antd Table "No data"; `NotData` "No matching records found"; gamification `EmptyState` / `BlockState`; a disabled feature shows one card with its switch off.

### Libraries and versions (ops-fe)

antd `^5.24.3` declared (`apps/ops-fe/package.json:53`; no lockfile on main; correction: the previous version cited 5.29.3, an installed version), Bootstrap `^5.3.3` (:55) + Metronic 8, React 18.2.0 (:66-67), sass / less, recharts 3.10 (dashboard), Syncfusion spreadsheet, fortune-sheet, TipTap via `@upbase-tech/upbase-common-package` (editor only; ops-fe stubs the rest, `libs/core/src/types/upbase-common-stub.ts:1-14`), `test-result-package` and `student-dashboard-package`. Icons: Keenicons (`KTIcon` 118, `ki-outline` 48) and 37 own SVGs in `libs/ui/src/common/icons/`; one `@ant-design/icons` import (`FolderEmpty.tsx:1`). Overrides: 306 lines of `!important` antd rules (`libs/styles/src/vendors/_antd.scss`).

## Learner portal packages (lms-package)

Rescanned 2026-11-26 at `lms-package@11623d5` (code only; their rendering inside lms-fe was measured with the lms-fe screens on 2026-11-25). Rendered inside the host app, which supplies antd and its theme (antd is external in every package that uses it). No package takes a theme or branding prop (only `Echart.tsx:11` has `theme: light | dark`).

| Package | Version | Host | UI base and theme | Notes |
|---|---|---|---|---|
| design-tokens | 1.0.0 | lms-fe, ops-fe | CSS vars `--up-color-brand*` + 50–800 ramp, `--up-font-sans`; Tailwind preset (`brand.*`, `rounded-ub-sm/md/lg`, `font-brand`) | default font is the Roboto stack (matches the Design System), but hosts use Be Vietnam Pro (lms-fe) or Inter (ops-fe) |
| common-package (`upbase-common-package`) | 1.0.6 | lms-fe (editor, calendar), ops-fe (editor only) | Tailwind 3.4.17, preflight off; ramp 50 `#FEF3F1` … 600 `#E12F14`, 700 `#A9230F`, 800 `#71180A` (`tailwind.config.js:47-56`); status `#07AF17` / `#F01919` / `#EC940E` / `#176CDD`; font Be Vietnam Pro | TipTap 2 editor (37 own toolbar icons: 17 + 20; correction: not 45); calendar ≈68 `.ant-*` overrides (172 is the whole package; correction) |
| quiz-result-package | 1.0.4 | lms-fe | Tailwind scoped `.upbase-quiz`; **primary yellow `#FFB800`** (`tailwind.config.js:52-54`, used 3×); success `#10B367`, error `#B90E0A`, info `#22AAFF`; Be Vietnam Pro, Inter | antd Collapse re-skinned |
| explanation-package | 1.1.0 (host asks `^1.0.10`) | lms-fe (correction: previous version said not imported) | Shadow DOM + styled-components 5.3.11; `--primary: #EF5941` with a yellow ramp; **uses antd** Modal / Divider / Tooltip / Grid in 7 files (correction: previous version said "not antd") | |
| notification-package | 1.0.6 | lms-fe (correction: imported by `libs/ui/layout/Notification/NotificationDrawer.tsx:9`) | antd Drawer 30% desktop / 100% mobile, **custom tabs** (not antd Tabs), Tailwind prefix `upbase-notification-` | |
| student-dashboard-package | 1.0.3 | ops-fe only | echarts 6 + recharts 3; palette `#6FD3B0`, `#374151`, `#D1D5DB`, `#EF5941`, `#FFAE4C`, `#FF524E`, `#37C78C`; tooltip `#404041`; shadow `0 4px 20px rgba(41,41,41,.05)` | lms-fe has its own course dashboard (L5) |
| test-result-package | 1.0.4 | ops-fe only | `--trp-primary: var(--up-color-primary, #ef5941)`, success `#50CD89`, danger `#F14C41`, text `#071437`, muted `#99A1B7`, border `#DBDFE9`; radius 8, card 16, shadow `0 0 40px rgba(94,107,141,.08)` | lms-fe has its own test result page (L8) |
| tenant-context | 1.0.0 | ops-fe | tenant from host or `/me`; default `onPrimary: #FFFFFF` | no UI |
| auth-package | 1.0.1 | lms-fe, ops-fe | Keycloak SSO | no UI |
| ui (`upbase-ui`) | 1.0.0 | via common-package | `UiVersionBadge` only | no UI used by screens |

A prototype follows the host page (lms-fe or ops-fe), not these packages, except where the package is the page (notification drawer, quiz result, explanation).
