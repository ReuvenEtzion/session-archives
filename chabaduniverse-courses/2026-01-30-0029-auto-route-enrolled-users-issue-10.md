# Auto-Route Enrolled Users + Simplify Landing Page CTA (Issue #10)

**Started:** 2026-01-30 00:29

## Session Overview

- **Start Time:** 2026-01-30 00:29
- **Git Branch:** `feat/auto-route-enrolled-users-issue-10`
- **Base Branch:** `origin/dev`
- **Session Type:** feat
- **Issue:** #10 - P0: Auto-Route Enrolled Users + Simplify Landing Page CTA
- **Priority:** P0 (Must have before Tuesday Feb 4 launch)
- **Depends on:** Issue #9 (CSV Import - completed)

## Context

Currently the landing page (`app/page.tsx`) shows a generic "Start Learning" button linking to `/courses` catalog. For the Feb 4 launch, most users will have exactly one enrollment. They should be auto-routed directly to their course instead of browsing the catalog.

**Current flow:** User lands on `/` -> sees hero + "Start Learning" -> goes to `/courses` -> finds course -> enrolls -> starts learning

**Target flow:** User lands on `/` -> auto-redirects to `/courses/{courseId}/learn`

## Goals

1. Create `GET /api/courses/my-course` API route to determine enrollment-based redirect
2. Modify landing page (`app/page.tsx`) to auto-redirect enrolled users with loading state
3. Simplify CTA buttons on landing page (single "Start Course" button)
4. Add redirect safety net to course catalog page (`app/courses/page.tsx`)
5. All tests pass, build succeeds, lint clean

## Implementation Requirements

### 1. Create Auto-Route API (`app/api/courses/my-course/route.ts`)

**`GET /api/courses/my-course`**
- Validate JWT via `validateRequest()`
- Find user's enrollments: `Enrollment.find({ odUserId, isActive: true })`
- If exactly 1 enrollment: return `{ redirect: true, courseId: "..." }`
- If multiple enrollments: return `{ redirect: false, courseIds: [...] }`
- If no enrollments: return `{ redirect: false, enrolled: false }`

### 2. Modify Landing Page (`app/page.tsx`)

- Add auto-redirect logic via `useEffect` when authenticated
- Show loading state while checking enrollment (don't flash landing page)
- Timeout after 3s and show normal landing page as fallback
- Non-authenticated users always see the full landing page
- Admin users still see Admin Dashboard button (but also get redirected if enrolled)

### 3. Simplify CTA Section

**Current (lines 106-127 of `app/page.tsx`):**
- "Start Learning" button -> `/courses`
- "Admin Dashboard" button (admin only) -> `/admin`

**Target:**
- If authenticated but not yet redirected: show "Click here to start the course" single button
- Button triggers same auto-route check or links to `/courses` as fallback
- Keep "Admin Dashboard" button for admins
- If not authenticated: show "Sign in to access courses"

### 4. Course Catalog Redirect (`app/courses/page.tsx`)

- Safety net: if user has exactly 1 enrollment, redirect to that course's learn page
- Handles direct navigation to `/courses`

## Key Files to Read

| File | Why |
|------|-----|
| `CLAUDE.md` | Full project context |
| `app/page.tsx` | Landing page - main file to modify |
| `app/courses/page.tsx` | Course catalog - add redirect safety net |
| `models/Enrollment.ts` | Enrollment model with `{ odUserId, courseId }` |
| `hooks/useApi.ts` | Authenticated API client for API calls |
| `hooks/useRoomAccess.ts` | Room access hook (already used on landing page) |
| `contexts/ValuAuthContext.tsx` | Auth context providing `isAuthenticated`, `user` |
| `lib/auth-utils.ts` | `validateRequest()` for API route |

## Acceptance Criteria

- [ ] `GET /api/courses/my-course` returns correct redirect info based on enrollment count
- [ ] Landing page auto-redirects enrolled users to their course
- [ ] Loading state shown during redirect check (no flash of landing page)
- [ ] Fallback to normal landing page if redirect check fails or times out
- [ ] Non-authenticated users see the full landing page unchanged
- [ ] CTA simplified to single "Start Course" / "Click here to start the course" button
- [ ] Admin Dashboard button still visible for admins
- [ ] Course catalog page (`/courses`) also redirects single-enrollment users
- [ ] Multiple-enrollment users see the catalog (no redirect)
- [ ] All existing tests pass (`npm test`)
- [ ] Build succeeds (`npm run build`)
- [ ] Lint passes (`npm run lint`)

## Workflow Instructions

**Ralph-Loop with Subagents:** This session uses the `/ralph-loop` workflow to drive implementation via specialized subagents:

- **nextjs-api-builder** - For creating `app/api/courses/my-course/route.ts`
- **ui-component-designer** - For landing page and CTA modifications
- **test-writer** - For writing tests after implementation
- **Explore** - For reading and understanding existing code before changes

**Important:** When all acceptance criteria are met, do NOT commit or `/save`. The user will test manually, then end the session and push when ready.

## Progress

### Update - 2026-01-30 08:54 AM

**Summary**: Full implementation complete. Scope expanded beyond original issue to include smart routing architecture, course completion awareness, ongoing/finalized toggle, and certificate gating.

**Git Changes**:
- Modified: `app/page.tsx` (rewritten as smart router)
- Modified: `app/courses/page.tsx` (removed redirect safety net)
- Modified: `app/courses/[courseId]/learn/page.tsx` (certificate gating + View Certificate button)
- Modified: `app/admin/courses/[courseId]/page.tsx` (Ongoing/Finalized toggle)
- Modified: `components/Header.tsx` (link to /home, renamed to "Chinuch AI Fellowship")
- Modified: `models/Course.ts` (added `isOngoing` field)
- Modified: `types/course.ts` (added `isOngoing` to CourseData)
- Added: `app/home/page.tsx` (landing page moved here, no redirect logic)
- Added: `app/api/courses/my-course/route.ts` (smart routing API)
- Current branch: `feat/auto-route-enrolled-users-issue-10` (base commit: 9bbcc6e)

**Todo Progress**: 5 completed, 0 in progress, 0 pending
- ✓ Move landing page from `/` to `/home`
- ✓ Build smart router at `/` (root page)
- ✓ Update API to filter by published courses + completion + isOngoing
- ✓ Remove redirect logic from `/courses` catalog page
- ✓ All tests (74), build, and lint pass (0 errors)

**Architecture Decisions**:
1. `/` is now a thin smart router (spinner → redirect), not the landing page
2. `/home` is the always-accessible landing page with no redirect logic
3. API filters enrollments to published courses only (fixed bug where unpublished course enrollment blocked redirect)
4. Completion check: queries Section → Lecture → UserProgress to compute per-course completion
5. `isOngoing` (default: true) — ongoing courses remain routable even at 100% completion; finalized courses are excluded from routing when completed
6. Certificates only show for finalized + completed courses; "View Certificate" button persists for returning users

**Scope Additions (user-requested during implementation)**:
- Ongoing/Finalized toggle on admin course edit page
- Certificate gating by finalized status
- Header text rename to "Chinuch AI Fellowship"
- Header logo links to `/home` instead of `/`

**Verification**: npm test ✓ (74/74) | npm run build ✓ | npm run lint ✓ (0 errors, 11 pre-existing warnings)

### Update - 2026-01-30 09:15 AM

**Summary**: Added dynamic CTA buttons on `/home` landing page. The "Start Course" button now changes to "Resume Course" and links directly to the user's course (or `/my-courses` for multiple enrollments) based on enrollment status fetched from the `/api/courses/my-course` API.

**Git Changes**:
- Modified: `app/home/page.tsx` (dynamic CTA label + href via useEffect API call)
- Current branch: `feat/auto-route-enrolled-users-issue-10` (base commit: 9bbcc6e, uncommitted)

**Todo Progress**: 6 completed, 0 in progress, 0 pending
- ✓ (prev) Move landing page from `/` to `/home`
- ✓ (prev) Build smart router at `/` (root page)
- ✓ (prev) Update API to filter by published courses + completion + isOngoing
- ✓ (prev) Remove redirect logic from `/courses` catalog page
- ✓ (prev) All tests (74), build, and lint pass (0 errors)
- ✓ Dynamic CTA buttons on `/home` (Resume Course / Start Course based on enrollment)

**Details**:
- Added `useState`/`useEffect`/`useRef` + `useApi` to `/home` page
- `courseCtaLabel` defaults to "Start Course", `courseCtaHref` defaults to "/courses"
- On mount (authenticated users only), calls `/api/courses/my-course` and updates:
  - Single routable course → "Resume Course" + direct `/courses/{id}/learn` link
  - Multiple routable courses → "Resume Course" + `/my-courses` link
  - No enrollments / all completed → keeps defaults
- Both hero CTA and bottom "Join" section CTA use the dynamic state
- Fetch is guarded by `useRef` to prevent duplicate calls

**Verification**: npm test ✓ (74/74) | npm run build ✓ | npm run lint ✓ (0 errors, 11 pre-existing warnings)

### Update - 2026-01-30 09:20 AM

**Summary**: Increased hero logo size on `/home` landing page from 80x80 → 160x160 per user request.

**Git Changes**:
- Modified: `app/home/page.tsx` (logo Image width/height 80→160)
- Current branch: `feat/auto-route-enrolled-users-issue-10` (base commit: 9bbcc6e, uncommitted)

**Todo Progress**: 6 completed, 0 in progress, 0 pending (no change)

---

## Session End - 2026-01-30 09:25 AM

**Duration:** ~9 hours (00:29 AM - 09:25 AM)

### Git Summary

**Branch:** `feat/auto-route-enrolled-users-issue-10` (base: `9bbcc6e` on `origin/dev`)
**Commits:** 0 (all changes uncommitted, per session instructions)
**Total files changed:** 11 (8 modified, 3 added)

| Change | File |
|--------|------|
| Modified | `app/page.tsx` — Rewritten from landing page to thin smart router (spinner + redirect) |
| Modified | `app/courses/page.tsx` — Removed redirect safety net logic |
| Modified | `app/courses/[courseId]/learn/page.tsx` — Certificate gating by finalized status + View Certificate button |
| Modified | `app/admin/courses/[courseId]/page.tsx` — Ongoing/Finalized toggle button |
| Modified | `components/Header.tsx` — Logo links to `/home`, text renamed to "Chinuch AI Fellowship" |
| Modified | `models/Course.ts` — Added `isOngoing` boolean field (default: true) |
| Modified | `types/course.ts` — Added `isOngoing` to `CourseData` interface |
| Modified | `.claude/sessions/.current-session` — Session tracker |
| Added | `app/home/page.tsx` — Landing page moved here, dynamic CTA buttons, larger logo |
| Added | `app/api/courses/my-course/route.ts` — Smart routing API with completion + isOngoing logic |
| Added | `.claude/sessions/2026-01-30-0029-auto-route-enrolled-users-issue-10.md` — This session file |

### Todo Summary

**Total: 6 completed, 0 remaining**

- [x] Move landing page from `/` to `/home`
- [x] Build smart router at `/` (root page)
- [x] Create `/api/courses/my-course` API route with enrollment-based routing
- [x] Remove redirect logic from `/courses` catalog page
- [x] Dynamic CTA buttons on `/home` (Resume Course / Start Course based on enrollment)
- [x] All tests (74), build, and lint pass

### Key Accomplishments

1. **Smart Routing Architecture** — `/` is now a thin dispatcher that evaluates the user's enrollment status and redirects to the appropriate destination (course, my-courses, or /home)
2. **Enrollment-Aware API** — `GET /api/courses/my-course` checks enrollments, filters by published courses, computes completion status, and respects the `isOngoing` flag
3. **Course Completion Awareness** — Completed finalized courses are excluded from routing; ongoing courses remain routable even at 100%
4. **Ongoing/Finalized Toggle** — Admin can mark courses as ongoing or finalized, affecting routing and certificate eligibility
5. **Certificate Gating** — Certificates only display for finalized + completed courses; "View Certificate" button persists for returning users
6. **Dynamic CTA** — Landing page buttons change from "Start Course" to "Resume Course" with smart linking based on enrollment count
7. **Header Rebrand** — Logo links to `/home`, text changed to "Chinuch AI Fellowship"

### Scope Additions (Beyond Original Issue #10)

The session expanded significantly from the original "auto-route enrolled users" scope:
- Ongoing/Finalized toggle on admin course edit page
- Certificate gating by finalized status
- Header text rename and logo link change
- Dynamic CTA button text/link on landing page
- Logo size increase (80 → 160)

### Problems Encountered & Solutions

1. **Unpublished course blocking redirect** — User had enrollment in unpublished course, causing "multiple enrollments" path instead of single. Fixed by filtering enrollments to published courses only.
2. **Navigation loop** — Redirect on `/` prevented users from returning to the landing page. Fixed by restructuring: `/` = smart router, `/home` = landing page with no redirect logic.
3. **Completion detection** — `Enrollment.completedAt` was never server-side set. Built completion check from scratch: Section → Lecture → UserProgress chain.

### Architecture Decisions

1. `/` = thin smart router (no content, just evaluation + redirect)
2. `/home` = always-accessible landing page (no redirect logic)
3. API filters enrollments to published courses only
4. `isOngoing` (default: true) controls routing + certificate behavior
5. Completion computed at query time from UserProgress records

### Verification

- npm test: 74/74 passed
- npm run build: successful
- npm run lint: 0 errors, 11 pre-existing warnings

### Tips for Future Developers

- The smart router at `/` uses a 3-second timeout fallback to `/home` if the API call fails
- `isOngoing` defaults to `true` — new courses are ongoing by default
- Certificate display requires both `!isOngoing` (finalized) AND full completion
- The `/api/courses/my-course` API is used by both the smart router (`/`) and the landing page (`/home`) CTA buttons
- The `courseStatusFetched` ref on `/home` prevents duplicate API calls on re-render
