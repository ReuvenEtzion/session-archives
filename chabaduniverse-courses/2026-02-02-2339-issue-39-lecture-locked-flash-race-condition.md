# Issue #39 - Bug: 'Lecture Locked' alert incorrectly shows when navigating to next lecture
**Started:** 2026-02-02 23:39

## Session Overview
- **Start Time:** 2026-02-02 23:39
- **Git Branch:** `fix/issue-39-lecture-locked-flash-race-condition`
- **Base Branch:** `main`
- **Session Type:** fix
- **Issue:** #39

## Goals
- Fix race condition where "Lecture Locked" alert flashes when navigating to the next lecture after completing the current one
- Ensure progress update is persisted/propagated before sequential access check runs

## Progress
- [x] Investigated root cause using codebase exploration subagent
- [x] Identified React state closure race condition
- [x] Implemented fix with optional progressMap override parameter
- [x] All tests passing (146/146)
- [x] Build succeeds
- [x] Lint clean (0 errors)

---

## Session End Summary
**Ended:** 2026-02-02 23:45
**Duration:** ~6 minutes
**Branch:** `fix/issue-39-lecture-locked-flash-race-condition` (from `main`)
**Commits:** 0 (all changes uncommitted)

### Git Summary

**1 code file changed** (1 modified):

| File | Change | Description |
|---|---|---|
| `app/courses/[courseId]/learn/page.tsx` | Modified | Added optional `overrideMap` param to `isLectureLocked()` and `handleLectureSelect()`, pass `newProgressMap` on auto-advance |
| `.claude/sessions/...session-file...` | Added | This session file |

**Final git status:**
- Modified: `app/courses/[courseId]/learn/page.tsx`
- Modified: `.claude/sessions/.current-session`
- Modified: `docs/dev-update-2026-02-02.md` (pre-existing change from before session)
- Untracked: this session file

### Task Summary
**6/6 tasks completed, 0 remaining**

### Key Accomplishments

1. **Root Cause Identified** — Classic React state closure race condition in `app/courses/[courseId]/learn/page.tsx`. When `handleMarkComplete()` calls `setProgressMap(newProgressMap)` (async) and then immediately calls `handleLectureSelect(nextLecture)` (sync), the `isLectureLocked()` function reads the **old** `progressMap` from the JavaScript closure. The previous lecture appears incomplete, so the "Lecture Locked" toast fires incorrectly before React re-renders with the correct state.

2. **Fix Applied** — Added an optional `overrideMap?: ProgressMap` parameter to both `isLectureLocked()` and `handleLectureSelect()`:
   - `isLectureLocked(lecture, overrideMap?)` — uses `overrideMap || progressMap` for the check
   - `handleLectureSelect(lecture, updatedProgressMap?)` — passes through to `isLectureLocked`
   - The auto-advance call in `handleMarkComplete` now passes `newProgressMap` directly, bypassing the stale closure
   - All other call sites (sidebar clicks, Next/Prev buttons) are unchanged — they use the default state-based map

### Problems Encountered
- Ralph loop plugin had a shell error (`unbound variable`), worked around by using subagents directly

### Breaking Changes
- None. The optional parameter is backwards-compatible; all existing call sites work without changes.

### Dependencies Added/Removed
None

### Configuration Changes
None

### Verification Results
- **Tests:** 146/146 passing
- **Build:** Compiled successfully
- **Lint:** 0 errors (11 pre-existing warnings)

### Tips for Future Developers
- When calling React state setters followed by functions that read that state in the same synchronous block, the state will still be stale. Always pass the new value explicitly or use `useEffect` to react to state changes.
- `isLectureLocked()` and `handleLectureSelect()` accept an optional second parameter for passing an up-to-date progress map. Use this pattern whenever auto-advancing after a state update.
- The bug only manifested during auto-advance (after "Mark Complete"), but the same race could affect manual "Next" button clicks if the user clicked fast enough before React re-rendered. The fix covers both paths.
