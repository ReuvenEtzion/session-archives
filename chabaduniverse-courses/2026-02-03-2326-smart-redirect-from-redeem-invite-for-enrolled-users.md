# Smart Redirect from Redeem-Invite for Enrolled Users

**Started:** 2026-02-03 23:26
**Branch:** `fix/smart-redirect-from-redeem-invite-for-enrolled-users`
**Type:** fix
**GitHub Issue:** #69

## Overview

When an already-enrolled user returns to `/redeem-invite/[code]` (e.g., via the Portal "Resume Course" link), they see a dead-end "Already Redeemed" screen. They should be redirected to their enrolled course instead.

## GitHub Issue #69 - Full Contents

### Problem

When an already-enrolled user returns to `/redeem-invite/[code]` (e.g., via the Portal "Resume Course" link), they see a dead-end "Already Redeemed" screen with only a "Browse Courses" button. They should be redirected to their enrolled course instead.

### Current Behavior

1. User redeems invite → gets enrolled → starts course
2. User navigates to Portal, clicks "Resume my course"
3. App opens at `/redeem-invite/[code]` again
4. API returns `already-used` error
5. User sees static "Already Redeemed" dialog with "Browse Courses" button — dead end

### Expected Behavior

When the redeem page gets `already-used`, it should check if the current user has active enrollments and auto-redirect them to their course (or `/my-courses` if multiple).

### Proposed Solution

Modify `app/redeem-invite/[code]/page.tsx`:

1. When `already-used` is received, call `GET /api/courses/my-course` (existing smart router API) to check for enrollments
2. If user has a routable course → redirect to `/courses/{courseId}/learn`
3. If user has multiple courses → redirect to `/my-courses`
4. If no enrollments → fall back to showing the current "Already Redeemed" UI

No API changes needed — purely a client-side routing improvement.

### Affected Files

- `app/redeem-invite/[code]/page.tsx`

### Testing

1. Redeem invite first time → works as before (success + redirect)
2. Revisit same `/redeem-invite/[code]` → auto-redirects to enrolled course
3. Visit invite used by someone else (no enrollment) → shows "Already Redeemed" fallback
4. `npm test` and `npm run build` pass

## Goals

- [x] Auto-redirect enrolled users from redeem-invite to their course
- [x] Fall back to current UI when no enrollments exist
- [x] All tests pass, build succeeds

## Session Summary

**Ended:** 2026-02-04
**Duration:** ~30 minutes
**Branch:** `fix/smart-redirect-from-redeem-invite-for-enrolled-users`

### Git Summary

- **Files changed:** 1 (code)
- **Modified:** `app/redeem-invite/[code]/page.tsx` (+19 lines)
- **Commits:** 0 (not yet committed)

### Key Accomplishments

1. **Smart redirect on already-used invite:** When `/redeem-invite/[code]` gets an `already-used` error, it now calls `GET /api/courses/my-course` to check for enrollments. If the user is enrolled, they're redirected to their course (or `/my-courses` for multiple) without ever seeing the "Already Redeemed" screen.

2. **Eliminated UI flash:** After initial implementation, user testing revealed the "Already Redeemed" dialog flashed briefly (~1 second) before redirect. Fixed by moving `setState({ status: "already-used" })` to *after* the enrollment check, so enrolled users only see the loading spinner during redirect. The "Already Redeemed" UI only appears when there's genuinely no enrollment to redirect to.

### Implementation Details

- Used existing `api.get()` hook (from `useApi`) instead of raw `fetch` — keeps auth handling consistent
- Reused the existing `/api/courses/my-course` smart router endpoint — no API changes needed
- Handles both response shapes: `{ redirect, courseId }` (single course) and `{ redirectTo }` (multiple courses / my-courses)
- Silent catch block falls through to fallback UI on any error

### Testing

- `npm run build` — passes
- `npm test` — 146 tests passing (9 suites)
- Manual testing: redeem flow, re-visit flow, and already-used fallback all verified by user

### Problems Encountered & Solutions

- **UI flash on redirect:** Initial implementation set the "already-used" state before checking enrollments, causing a brief flash of the "Already Redeemed" dialog. Solved by reordering — check enrollments first, only set state if no redirect is possible.

### Test DB Cleanup

- Cleaned user `4k8chzckcgzbq1` data from `courses-app-test` (1 enrollment, 1 membership, unlinked profile, decremented invite usedCount) to enable re-testing.

### Tips for Future Developers

- The `/api/courses/my-course` endpoint is the single source of truth for enrollment-based routing. Any page that needs "where should this user go?" should call it rather than reimplementing routing logic.
- The redeem-invite page intentionally keeps the loading spinner visible during the enrollment check + redirect — this provides a smoother UX than flashing intermediate states.
