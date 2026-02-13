# Fix MerkosLoginBanner cut off by admin sidebar — February 4, 2026

## Session Overview
- **Started:** 2026-02-04
- **Branch:** `fix/fix-merkosloginbanner-cut-off-by-admin-sidebar`
- **Type:** fix

## Goals
- Fix the MerkosLoginBanner being overlapped/cut off by the fixed admin sidebar on admin pages
- Ensure the banner is fully visible on all page types (admin, learner, course player)

## Plan

### Problem
MerkosLoginBanner renders at root layout level (`app/layout.tsx:35`) at full viewport width. On admin pages, the admin sidebar is `lg:fixed lg:z-50`, which overlaps the banner on the left side — cutting off the beginning of the text.

### Root Cause
- `app/layout.tsx` renders `<MerkosLoginBanner />` at full viewport width
- `app/admin/layout.tsx` has a fixed sidebar with `lg:z-50` that floats above everything
- The admin content area has `lg:pl-20` / `lg:pl-72` to offset from the sidebar, but the banner sits outside this structure

### Fix: Move banner from root layout into page-specific layouts

1. **`app/layout.tsx`** — Remove `<MerkosLoginBanner />` and its import
2. **`app/admin/layout.tsx`** — Add `<MerkosLoginBanner />` after `<AdminHeader />` inside the sidebar-padded content div
3. **`components/Header.tsx`** — Add `<MerkosLoginBanner />` after the header for learner pages (Header returns null on admin + /learn routes, so no duplication)

### Verification
1. `npm run build` — no errors
2. `npm test` — all 146 tests pass
3. `npm run lint` — 0 errors

## Progress

- [x] Plan the fix approach (identify 3 files to modify)
- [x] Remove MerkosLoginBanner from root layout (`app/layout.tsx`)
- [x] Add MerkosLoginBanner inside admin layout content area (`app/admin/layout.tsx`)
- [x] Add MerkosLoginBanner after header for learner pages (`components/Header.tsx`)
- [x] Verify: `npm run build` — passed
- [x] Verify: `npm test` — 146/146 tests passed
- [x] Verify: `npm run lint` — 0 errors (11 pre-existing warnings)

## Session Summary

### Duration
Short session — single focused fix.

### Git Summary
- **Total files changed:** 3 (+ 1 session file)
- **Commits made:** 0 (pending user review)
- **Changed files:**
  - `app/layout.tsx` — Modified (removed MerkosLoginBanner and its import)
  - `app/admin/layout.tsx` — Modified (added MerkosLoginBanner import and render after AdminHeader)
  - `components/Header.tsx` — Modified (added MerkosLoginBanner import, wrapped return in fragment, added banner after header)

### Key Accomplishments
- Fixed MerkosLoginBanner being cut off / overlapped by the fixed admin sidebar on admin pages
- Banner now renders inside the sidebar-padded content area on admin pages
- Banner renders below the header on learner pages
- No duplication: Header returns `null` on admin and `/learn` routes, so each page type gets exactly one banner instance

### Approach
Moved the banner from the root layout (where it spanned full viewport width and was overlapped by the fixed sidebar) into two page-specific locations:
1. **Admin pages:** Inside `AdminLayoutInner`, after `AdminHeader`, within the `lg:pl-20`/`lg:pl-72` padded div
2. **Learner pages:** Inside `Header.tsx`, rendered after the `</header>` tag via a React fragment

### Problems Encountered
None — straightforward fix.

### Breaking Changes
None.

### Dependencies Added/Removed
None.

### Configuration Changes
None.

### What Wasn't Completed
- Manual QA in the Valu iframe (requires running dev server in iframe context)

### Tips for Future Developers
- The Header component returns `null` on `/admin/*` and `*/learn` routes — any component placed alongside `<Header>` in root layout will NOT appear on those routes
- Admin layout has a fixed sidebar with `lg:z-50` — any full-width elements rendered outside the padded content div will be overlapped on desktop
- The `isCollapsed` state in admin layout controls padding (`lg:pl-20` collapsed, `lg:pl-72` expanded) — banner inherits this automatically by being inside that div

## Session Ended
- **Status:** Completed
