# Badge for "enrolled" or "completed" on course cards on /courses view

**Started:** 2026-02-03 21:15
**Branch:** `feat/enrollment-status-badges-on-course-cards`
**Type:** feat

---

## Goals

- Add enrollment status badges ("Enrolled" / "Completed") to course cards on the `/courses` catalog page
- Visually indicate to learners which courses they are enrolled in and which they have completed
- **Completed badge:** Course is finalized (`isOngoing === false`) AND user completed all lectures
- **Enrolled badge:** User is enrolled but either has uncompleted lectures OR course is not yet finalized
- **Design fix:** Course cards on `/courses` and `/my-courses` use flex `justify-between` so content fills full vertical height and buttons/stats align at the bottom

---

## Plan

### Current State
- `/courses` page (`app/courses/page.tsx`) fetches courses from `GET /api/courses?published=true`
- Course cards are rendered inline (no shared CourseCard component)
- **No enrollment data is fetched on the catalog page** — enrollment info only exists on detail and my-courses pages
- `GET /api/enrollments` returns all user enrollments with progress (`completed`, `total`, `percent`) and course data

### Changes

#### 1. Fetch enrollment data on `/courses` page
**File:** `app/courses/page.tsx`
- Add a second fetch to `GET /api/enrollments` after courses load
- Build a `Map<courseId, { percent: number, isCompleted: boolean }>` from enrollment data
- Need `course.isOngoing` from the courses API to determine badge type

#### 2. Add `isOngoing` to courses API response (if not already present)
**File:** `app/api/courses/route.ts`
- Check if `isOngoing` is already returned — if not, add it to the select/response

#### 3. Add badge rendering to course cards
**File:** `app/courses/page.tsx`
- For each course card, look up enrollment status from the map
- **Not enrolled:** No badge
- **Enrolled (active):** Blue "Enrolled" badge — user has uncompleted lectures OR course `isOngoing === true`
- **Completed:** Green "Completed" badge — all lectures done AND `isOngoing === false`
- Position badge in top-right corner of the card thumbnail area (absolute positioned)

### Badge Design
- **Enrolled:** Blue badge (`bg-blue-100 text-blue-700` / dark mode variants), BookOpen icon
- **Completed:** Green badge (`bg-green-100 text-green-700` / dark mode variants), CheckCircle icon
- Small pill-shaped badges matching existing cohort badge styling

### Verification
- `npm run build` passes
- `npm run lint` — 0 errors
- `npm test` — all tests pass
- Visual check: enrolled course shows blue badge, completed+finalized shows green badge, unenrolled shows nothing

---

## Progress

All goals completed.

---

## Session Summary

**Ended:** 2026-02-03
**Duration:** ~30 min
**Commits:** 0 (uncommitted)

### Git Summary

**Files changed: 3** (2 modified, 1 new)

| File | Change |
|------|--------|
| `app/courses/page.tsx` | Modified — enrollment badges + flex card layout |
| `app/my-courses/page.tsx` | Modified — flex card layout, removed redundant "Complete" badge |
| `.claude/sessions/...session-file.md` | **New** — session documentation |

**+90 lines / -50 lines**

### Tasks Completed

1. **Add enrollment status badges to `/courses` catalog** — Fetch enrollments in parallel with courses, render blue "Enrolled" or green "Completed" badges on course card thumbnails (top-right)
2. **Badge logic implementation** — Completed = `percent >= 100 && isOngoing === false`; Enrolled = enrolled but incomplete or course still ongoing
3. **Flex card layout on `/courses`** — Card uses `flex flex-col`, CardContent uses `flex-1 flex flex-col justify-between` so stats always pin to bottom
4. **Flex card layout on `/my-courses`** — Same pattern: title at top, progress bar + button pinned to bottom as a group
5. **Remove redundant "Complete" badge on `/my-courses`** — Cards are already in a "Completed" section, so the badge was unnecessary; also removed unused `CheckCircle` import

### Key Accomplishments

- Enrollment status is now visible at a glance on the course catalog
- Card heights are consistent across grid rows on both pages
- No new API endpoints needed — reused existing `GET /api/enrollments` and `isOngoing` already in courses response

### Features Implemented

- **Blue "Enrolled" badge** with BookOpen icon on `/courses` cards
- **Green "Completed" badge** with CheckCircle2 icon on `/courses` cards
- **Flex card layout** on `/courses` and `/my-courses` for consistent vertical alignment
- **Parallel data fetching** — enrollments fetched alongside courses with `Promise.all`

### Problems Encountered and Solutions

- **`isOngoing` availability** — Initially planned to modify courses API, but discovered it already returns all Course fields (no `.select()` filter), so no API change needed
- **Card vertical alignment** — Cards with different title lengths had misaligned buttons/stats; solved with `flex flex-col` + `justify-between` pattern

### Breaking Changes

None.

### Dependencies Added/Removed

None.

### Configuration Changes

None.

### Lessons Learned

- The existing `GET /api/courses` returns full Course documents (no `.select()`), so `isOngoing` was already available client-side without API changes

### What Wasn't Completed

All planned items completed.

### Tips for Future Developers

- The enrollment map on `/courses` is built from `GET /api/enrollments` which does N+1 queries per enrollment (fetches course, sections, lectures, progress individually). If the catalog page becomes slow with many enrolled users, consider using the batch-optimized pattern from `/api/enrollments/active`
- Badge positioning: cohort badge is `top-2 left-2`, enrollment badge is `top-2 right-2` — they don't overlap
- The `/my-courses` "Complete" badge was removed because cards are already grouped under "Completed" section header
