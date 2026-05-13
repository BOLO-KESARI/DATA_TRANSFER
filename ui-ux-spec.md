# UI/UX Specification
# Employee Performance & Development Management Platform
# ACME Inc. | Version 1.0 | 2026-05-13

---

## 1. Design System

### Color Palette

| Token | Hex | Usage |
|---|---|---|
| `primary.main` | `#1A56DB` | Primary actions, links, active nav |
| `primary.light` | `#3F7EE8` | Hover states |
| `primary.dark` | `#1145A8` | Pressed states |
| `secondary.main` | `#7B3FE4` | Accent elements, charts |
| `success.main` | `#0E9F6E` | Success states, completed badges |
| `warning.main` | `#FF8800` | Warnings, medium risk |
| `error.main` | `#E02424` | Errors, critical gaps, high risk |
| `info.main` | `#0284C7` | Informational badges |
| `background.default` | `#F4F6FB` | Page background |
| `background.paper` | `#FFFFFF` | Card / surface background |
| `text.primary` | `#111827` | Body text |
| `text.secondary` | `#6B7280` | Labels, metadata |
| `divider` | `#E5E7EB` | Borders, separators |

### Typography

| Style | Font | Size | Weight | Usage |
|---|---|---|---|---|
| `h1` | Inter | 32px | 700 | Page titles |
| `h2` | Inter | 24px | 700 | Section headings |
| `h3` | Inter | 20px | 600 | Card titles |
| `h4` | Inter | 18px | 600 | Sub-section headings |
| `body1` | Inter | 15px | 400 | Main body content |
| `body2` | Inter | 13px | 400 | Secondary text, labels |
| `caption` | Inter | 12px | 400 | Metadata, timestamps |
| `button` | Inter | 14px | 600 | Button labels |
| `code` | JetBrains Mono | 13px | 400 | Code snippets |

### Spacing Scale (8px base grid)

| Token | Value | Usage |
|---|---|---|
| `xs` | 4px | Icon padding, tight elements |
| `sm` | 8px | Inner element spacing |
| `md` | 16px | Standard component padding |
| `lg` | 24px | Section spacing |
| `xl` | 32px | Page section gaps |
| `2xl` | 48px | Major layout sections |

### Border Radius

| Element | Radius |
|---|---|
| Cards | 12px |
| Buttons | 8px |
| Input fields | 8px |
| Chips / Badges | 999px (pill) |
| Dialogs | 16px |
| Avatar | 50% (circle) |

### Shadows

| Level | Value | Usage |
|---|---|---|
| `shadow-sm` | `0 1px 3px rgba(0,0,0,0.06)` | Inputs on hover |
| `shadow-md` | `0 2px 12px rgba(0,0,0,0.08)` | Cards |
| `shadow-lg` | `0 8px 32px rgba(0,0,0,0.12)` | Dialogs, dropdowns |

---

## 2. Screen Inventory

| Screen | Route | Roles | Description |
|---|---|---|---|
| Login | `/auth/login` | All | Email/password authentication |
| Forgot Password | `/auth/forgot-password` | All | Request OTP via email |
| Reset Password | `/auth/reset-password` | All | OTP + new password |
| Dashboard | `/dashboard` | All | Role-scoped KPI overview |
| Employee List | `/employees` | Admin, HR, Manager | Searchable, filterable table |
| Employee Detail | `/employees/:id` | Scoped | Profile, reviews, competencies |
| Employee Form | `/employees/new`, `/employees/:id/edit` | Admin, HR | Create/edit employee |
| Review Cycles | `/performance/cycles` | All | Active and past cycles |
| Review Form | `/performance/reviews/:id` | Employee, Manager | Self-assessment / manager review |
| Goals Page | `/performance/goals` | All | Goal CRUD for current cycle |
| Performance History | `/performance/history/:id` | Scoped | Multi-cycle rating trend |
| Competency Framework | `/competencies/framework` | HR, Admin | Define competencies + levels |
| Skill Matrix | `/competencies/matrix` | HR, Manager, Admin | Employees × competencies grid |
| Gap Analysis | `/competencies/gap-analysis/:id` | Scoped | Employee competency gap detail |
| IDP List | `/development` | All | IDPs by status |
| IDP Detail | `/development/:id` | Scoped | IDP items, progress, notes |
| Training Records | `/training` | All | Training history log |
| Certifications | `/training/certifications` | All | Cert list with expiry status |
| Org Dashboard | `/analytics/org` | HR, Admin | Org-wide performance analytics |
| Team Dashboard | `/analytics/team` | Manager, HR | Team-level metrics |
| Attrition Risk | `/analytics/attrition` | HR, Admin | Risk flagged employees |

---

## 3. Page Layouts

### 3.1 Authentication Layout

```
┌──────────────────────────────────────────────────────────┐
│  [Subtle gradient background — primary.main → secondary] │
│                                                          │
│          ┌────────────────────────────────┐              │
│          │  [ACME Logo]                   │              │
│          │  [Page Title — h2]             │              │
│          │  [Subtitle — body2]            │              │
│          │                                │              │
│          │  [Form fields]                 │              │
│          │  [CTA Button — full width]     │              │
│          │  [Secondary link]              │              │
│          └────────────────────────────────┘              │
└──────────────────────────────────────────────────────────┘
Card: max-width 440px, centered, shadow-lg, rounded-2xl
```

### 3.2 Main Application Layout

```
┌──────────────────────────────────────────────────────────┐
│  TopBar (height: 64px, sticky, shadow-sm)                │
│  [Logo] [GlobalSearch]           [Notif] [Avatar]        │
├──────────────┬───────────────────────────────────────────┤
│              │                                           │
│  Sidebar     │  Page Content (scrollable)                │
│  (240px)     │                                           │
│  [Nav Items] │  PageHeader (breadcrumbs + actions)       │
│              │  ─────────────────────────────────────   │
│  Collapsible │  [Content Cards / Tables / Charts]        │
│  to 64px     │                                           │
│  icon-only   │                                           │
│              │                                           │
└──────────────┴───────────────────────────────────────────┘
```

---

## 4. Component Specifications

### 4.1 DataTable

```
┌─────────────────────────────────────────────────────────┐
│ [Search Input]              [Filter Chips] [Export CSV] │
├──────────────────────────────────────────────────────────┤
│ Column A ↑↓  │ Column B ↑↓  │ Column C  │ Actions       │
├──────────────────────────────────────────────────────────┤
│ Row 1 data   │ Row 1 data   │ [Badge]   │ [Edit][Delete] │
│ Row 2 data   │ Row 2 data   │ [Badge]   │ [Edit][Delete] │
│ ...                                                      │
├──────────────────────────────────────────────────────────┤
│ Showing 1-20 of 350         [< 1  2  3 ... 18 >]        │
└──────────────────────────────────────────────────────────┘
```

**Properties:**
- Column headers are clickable to sort (asc/desc toggle)
- Row hover highlights with `background: #F9FAFB`
- Action icons visible on row hover
- Export button triggers CSV download
- Pagination: 20/50/100 rows per page selector

### 4.2 StatusBadge

| Status | Color | Background |
|---|---|---|
| Active | `success.main` | `#DCFCE7` |
| Inactive | `text.secondary` | `#F3F4F6` |
| Pending | `warning.main` | `#FEF3C7` |
| Completed | `success.dark` | `#D1FAE5` |
| Critical Gap | `error.main` | `#FEE2E2` |
| Approved | `info.main` | `#DBEAFE` |
| Draft | `text.secondary` | `#F3F4F6` |

### 4.3 KPI Card

```
┌──────────────────────────────┐
│ [Icon]     [+12% vs last Q]  │
│                              │
│  3.6                         │  ← Large metric value (h1)
│  Avg Performance Rating      │  ← Label (body2, text.secondary)
└──────────────────────────────┘
Card: padding 24px, shadow-md, border-left 4px solid primary.main
```

### 4.4 Rating Stars Component

- 5 filled/unfilled stars using MUI `Rating`
- Read-only on history view; interactive on review form
- Shows numeric value as tooltip
- Colors: filled = `#FACC15`; empty = `#D1D5DB`

---

## 5. Form Design Rules

- All forms use `React Hook Form` + `Zod` validation
- Labels always visible above field (not placeholder-only)
- Required fields marked with `*` in label
- Inline error messages below field in `error.main` color
- Character counters shown on text areas
- Multi-step forms show progress stepper at top
- Submit button disabled until form is valid
- Submit button shows spinner during API call

### Standard Form Field Heights
- Text input: 40px
- Multi-line textarea: 120px minimum
- Select dropdown: 40px
- Date picker: 40px
- Checkbox row: 36px

---

## 6. Dashboard Screens

### 6.1 HR Manager Dashboard

```
┌──────────────────────────────────────────────────────────┐
│ Welcome back, Priya                    [Q2 2026 Review]  │
├────────────┬────────────┬────────────┬────────────────────┤
│ Total      │ Review     │ Avg Rating │ High Promo Ready   │
│ Employees  │ Completion │            │                    │
│ 350        │ 78%        │ 3.6 ★     │ 28 Employees       │
├────────────┴────────────┴────────────┴────────────────────┤
│                                                          │
│  Performance Distribution        Skill Gap by Dept       │
│  [Bar Chart]                     [Heatmap]               │
│                                                          │
├──────────────────────────────────────────────────────────┤
│  Attrition Risk Flags            IDP Completion          │
│  [12 High Risk] [View All →]     [Progress Ring: 62%]    │
└──────────────────────────────────────────────────────────┘
```

### 6.2 Manager Dashboard

```
┌──────────────────────────────────────────────────────────┐
│ My Team — Engineering (7 members)                        │
├──────────┬───────────┬───────────┬──────────────────────┤
│ Reviews  │ Avg Rating│ Open IDPs │ Certif. Expiring Soon │
│ 5/7 done │ 3.8 ★    │ 6         │ 2                     │
├──────────┴───────────┴───────────┴──────────────────────┤
│  Team Performance Trend (6 months)                       │
│  [Line Chart — each team member]                         │
├──────────────────────────────────────────────────────────┤
│  Team Members Status                                     │
│  [Table: Name | Rating | IDP | Review Status | Action]  │
└──────────────────────────────────────────────────────────┘
```

### 6.3 Employee Dashboard

```
┌──────────────────────────────────────────────────────────┐
│ Welcome back, Sarah                                      │
├─────────────┬──────────────┬───────────────────────────┤
│ My Rating   │ Open Goals   │ IDP Progress              │
│ 4.0 ★      │ 3 Active     │ 68% Complete              │
├─────────────┴──────────────┴───────────────────────────┤
│  My Performance Trend        Competency Gap Summary     │
│  [Line Chart — own history]  [Bar: gap by competency]  │
├─────────────────────────────────────────────────────────┤
│  Upcoming: Q2 Review Due Apr 30           [Start Now →] │
│  IDP Milestone: System Design Course — Due Jun 30       │
└─────────────────────────────────────────────────────────┘
```

---

## 7. Skill Matrix Page

```
┌─────────────────────────────────────────────────────────────┐
│ Skill Matrix — Engineering Dept          [Export CSV]       │
│ Filter: [Department ▼] [Competency Category ▼]              │
├──────────────┬──────────┬──────────┬──────────┬────────────┤
│ Employee     │ Python   │ System   │ AWS      │ Leadership │
│              │ Eng      │ Design   │          │            │
├──────────────┼──────────┼──────────┼──────────┼────────────┤
│ Sarah J.     │ 2/3 🟡  │ 2/4 🔴  │ 3/3 🟢  │ 2/2 🟢    │
│ Alex C.      │ 4/3 🟢  │ 3/4 🟡  │ 2/3 🟡  │ 3/3 🟢    │
│ ...          │          │          │          │            │
└──────────────┴──────────┴──────────┴──────────┴────────────┘
Legend: 🟢 Met or exceeded | 🟡 Gap < 2 | 🔴 Critical Gap (≥ 2)
```

---

## 8. Loading States

| Component | Loading Pattern |
|---|---|
| Page initial load | Full-page skeleton (mimics layout) |
| Table | `Skeleton` rows (3 rows) with column widths |
| KPI cards | Rectangular `Skeleton` blocks |
| Charts | Circular spinner centered in chart area |
| Button submit | Replace label with `CircularProgress` (size 20px) |
| Avatar | Circular `Skeleton` |

---

## 9. Empty States

| Page | Icon | Title | Subtitle | CTA |
|---|---|---|---|---|
| Employee List (no results) | PeopleOutline | No employees found | Try adjusting your filters | Clear Filters |
| My Goals (no goals) | FlagOutline | No goals set yet | Set goals to track your progress this cycle | Set Goals |
| IDP (no plan) | AssignmentOutline | No development plan | Start your Individual Development Plan | Create IDP |
| Training (no records) | SchoolOutline | No training records | Your completed training will appear here | — |
| Notifications (none) | NotificationsNone | All caught up! | No new notifications | — |

---

## 10. Error States

| Scenario | UI Treatment |
|---|---|
| API error on page load | Error card with retry button; log error silently |
| Form submission error | Toast notification (bottom-right); field-level errors shown inline |
| 403 Forbidden page | Centered message: "You don't have permission to view this page" |
| 404 Not Found page | Illustration + "Page not found" + Back to Dashboard link |
| Session expired | Toast: "Your session expired. Please log in again." → redirect |

---

## 11. Accessibility Rules (WCAG 2.1 AA)

| Requirement | Implementation |
|---|---|
| Color contrast | Minimum 4.5:1 for body text, 3:1 for large text |
| Focus indicators | 2px solid primary.main outline on all interactive elements |
| Keyboard navigation | All modals, dropdowns, tables keyboard-accessible |
| Screen reader labels | `aria-label` on icon-only buttons; `aria-live` on dynamic updates |
| Form labels | Explicit `<label>` for all inputs (no placeholder-only) |
| Skip to content | "Skip to main content" hidden link, visible on focus |
| Alt text | All meaningful images have descriptive alt text |
| Touch targets | Minimum 44×44px on mobile |
| Reduced motion | `prefers-reduced-motion` disables animations |

---

## 12. Responsive Design Rules

| Breakpoint | Width | Layout Changes |
|---|---|---|
| `xs` | < 480px | Single column, full-width cards, hamburger menu |
| `sm` | 480–768px | Single column, collapsed sidebar icon-only |
| `md` | 768–1024px | Two columns, sidebar expanded on request |
| `lg` | 1024–1440px | Full layout, 3-column analytics |
| `xl` | > 1440px | Max-width 1440px content, centered |

### Mobile Specific
- Navigation: Drawer (slide-over, full height)
- Tables: Horizontal scroll with sticky first column
- Charts: Simplified single-metric view; tap to expand
- Forms: Single column, full-width inputs
- KPI cards: 1 per row (stacked)

---

## 13. Micro-animations

| Interaction | Animation |
|---|---|
| Page transition | Fade-in (200ms ease) |
| Sidebar collapse | Slide + width transition (250ms ease) |
| Card hover | Lift: `transform: translateY(-2px)` (150ms) |
| Button click | Scale: `transform: scale(0.98)` (100ms) |
| Toast appear | Slide-up from bottom (300ms) |
| Modal open | Scale from 0.95 + fade (200ms) |
| Badge count update | Bounce (300ms) |
| Progress bar | Width transition (800ms ease-out) on mount |
