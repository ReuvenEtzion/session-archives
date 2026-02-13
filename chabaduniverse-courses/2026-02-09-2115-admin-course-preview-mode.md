# Admin Course Preview Mode
**Started:** 2026-02-09 21:15

## Session Overview

- **Branch:** `feat/admin-course-preview-mode`
- **PR Target:** `dev`
- **Type:** feat (new feature)

## Context

Admins currently cannot preview how a course looks to learners without publishing it first. The only way to see the learner course player is to publish the course, enroll, view it, then unpublish - which is disruptive and could expose unfinished content to real learners.

This adds a "Preview" button on the admin course edit page that opens the learner course player in a read-only preview mode, showing all content (including unpublished sections/lectures) without requiring enrollment.

## Goals

1. Add a "Preview" button to the admin course edit page (`app/admin/courses/[courseId]/page.tsx`)
2. Update the course player (`app/courses/[courseId]/learn/page.tsx`) to support preview mode:
   - Show ALL lectures (published + unpublished) when admin + `?preview=true`
   - Draft indicators on unpublished lectures
   - Preview banner below top bar
   - Disable progress tracking (hide "Mark Complete")
   - No sequential locking (free navigation)
   - Hide progress bar
3. No API changes needed - existing APIs already return all data to admins

## Plan

### Step 1: Add Preview button to admin course page

**File:** `app/admin/courses/[courseId]/page.tsx`

- Add `Play` icon import from lucide-react
- Add "Preview" button next to the Publish/Draft toggle (~line 320)
- Links to `/courses/${courseId}/learn?preview=true`
- Style: outline variant, blue text, Play icon

### Step 2: Update course player for preview mode

**File:** `app/courses/[courseId]/learn/page.tsx`

- Read `preview` query param from `useSearchParams()`
- Add `useRoomAccess` hook to check `isAdminOfAny`
- Set `isPreviewMode = preview === "true" && isAdminOfAny`
- When `isPreviewMode`:
  1. `getAllLectures()` skips `isPublished` filter
  2. Sidebar skips `isPublished` filter, draft lectures get "Draft" badge
  3. Amber preview banner below top bar
  4. Hide "Mark Complete" button
  5. `isLectureLocked()` returns false
  6. Hide progress bar

### No API Changes Required

- `GET /api/courses/[courseId]` - Returns unpublished courses to admins
- `GET /api/sections` - Returns all sections via `userCanAccessCourse()`
- `GET /api/lectures` - Returns all lectures via `userCanAccessCourse()`
- `GET /api/progress` - Returns empty `{}` for non-enrolled (handled gracefully)

## Files to Modify

1. `app/admin/courses/[courseId]/page.tsx` - Add Preview button
2. `app/courses/[courseId]/learn/page.tsx` - Preview mode logic

## Progress

- [x] Add Preview button to admin course page
- [x] Update course player with preview mode
- [ ] Test locally
- [ ] Run tests, build, lint

## Session End Summary

**Ended:** 2026-02-09 18:35
**Duration:** ~80 minutes (session started 21:15 UTC, but actual work included planning + implementation + DB operations)

### Git Summary

- **Branch:** `feat/admin-course-preview-mode`
- **Commits this session:** 0 (all changes uncommitted)
- **Files changed:** 4 modified, 1 new

| File | Change | Details |
|------|--------|---------|
| `app/admin/courses/[courseId]/page.tsx` | Modified | Added "Preview" button (Play icon, outline style, links to `?preview=true`) |
| `app/courses/[courseId]/learn/page.tsx` | Modified | Full preview mode: admin detection, draft badges, preview banner, disabled progress tracking, unlocked navigation, hidden progress bar |
| `tsconfig.json` | Modified | Minor config adjustment |
| `.claude/sessions/.current-session` | Modified | Session tracking |
| `.claude/sessions/2026-02-09-2115-admin-course-preview-mode.md` | New | Session documentation |

### Features Implemented

1. **Preview Button on Admin Course Page** — Blue outline button with Play icon next to Publish/Draft toggle, links to `/courses/${courseId}/learn?preview=true`
2. **Course Player Preview Mode** — When `?preview=true` and user is admin:
   - Shows ALL lectures (published + unpublished)
   - "Draft" badges on unpublished lectures in sidebar
   - Amber preview banner below top bar ("Preview Mode — Viewing as learner. Draft content is visible.")
   - "Mark Complete" button hidden
   - Sequential locking disabled (free navigation)
   - Progress bar hidden
3. **Security** — Preview mode requires `isAdminOfAny` from `useRoomAccess()` hook; non-admins with `?preview=true` get normal learner experience

### Operational Tasks Completed

1. **Cloned production DB to test DB** — Used `mongodump` + `mongorestore` with `--nsFrom`/`--nsTo` namespace remapping to copy `courses-app` → `courses-app-test` on Atlas (80 documents, 11 collections, all indexes restored)
2. **Seeded test data** — Ran `scripts/seed-monster-truck-course.mjs` to add "Monster Truck Suspension Lift 101" course to test DB (2 sections, 5 lectures: 3 text + 2 quizzes, Women's cohort)

### Key Accomplishments

- Admin course preview mode fully implemented (client-side only, no API changes needed)
- Production DB successfully cloned to test environment for safe development
- Test course seeded for QA

### Problems Encountered & Solutions

- **mongorestore path issue** — Initial `mongorestore` pointed at the parent backup dir; needed to target the `courses-app/` subdirectory for namespace remapping to work correctly

### What Wasn't Completed

- Local testing of preview mode (needs dev server running against test DB)
- Running `npm test`, `npm run build`, `npm run lint` pre-commit checks

### No Breaking Changes

- Preview mode is purely additive; no API changes, no model changes
- DB clone and seed only affected test DB

### Tips for Future Developers

- The `clone-db` skill can be used to repeat the prod→test DB clone
- Preview mode relies on existing admin access checks via `userCanAccessCourse()` — no new API authorization was needed because admin endpoints already return unpublished content
- The `?preview=true` query param is only respected for admins; regular users see normal behavior
