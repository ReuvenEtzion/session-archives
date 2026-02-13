# Issue #50 - RBAC Security Fix: Admin UI gate and API GET authorization
**Started:** 2026-02-02 22:09

## Session Overview
- **Start Time:** 2026-02-02 22:09
- **Git Branch:** `fix/issue-50-rbac-security-admin-gate-api-auth`
- **Base Branch:** `main`
- **Session Type:** fix

## Goals
Fix two categories of missing access control:
1. Admin UI pages (`/admin/*`) accessible to any authenticated user — gate with `useRoomAccess()` admin check
2. API GET routes returning course content without checking role/enrollment — add `userCanAccessCourse()` helper

## Plan

### 1. `lib/access-control.ts` — New helper
Add `userCanAccessCourse(odUserId, courseId)` after `getUserMemberRoomIds()`.
- Returns `true` if user is admin of any room, OR instructor of course's room(s), OR enrolled in the course
- Respects `SKIP_ACCESS_CONTROL` env var
- Uses `Promise.all` for parallel instructor + enrollment checks

### 2. `app/admin/layout.tsx` — Admin role gate
Add `useRoomAccess()` hook to `AdminLayoutInner`. Show loading spinner while checking, show "Admin Access Required" screen with back button if `!isAdminOfAny`.

### 3. API GET authorization (6 routes)
Add `userCanAccessCourse` checks to GET handlers:
- `app/api/sections/route.ts`
- `app/api/sections/[sectionId]/route.ts`
- `app/api/lectures/route.ts`
- `app/api/lectures/[lectureId]/route.ts`
- `app/api/attachments/route.ts`
- `app/api/progress/route.ts`

### 4. New security audit agent + CLAUDE.md update
- Create `.claude/agents/security-audit-specialist.md`
- Update CLAUDE.md subagent count and listing

### Verification
```bash
npm test        # All tests pass
npm run build   # No build errors
npm run lint    # No lint errors
```

## Progress
- [x] `userCanAccessCourse` helper in `lib/access-control.ts`
- [x] Admin role gate in `app/admin/layout.tsx`
- [x] GET auth: `app/api/sections/route.ts`
- [x] GET auth: `app/api/sections/[sectionId]/route.ts`
- [x] GET auth: `app/api/lectures/route.ts`
- [x] GET auth: `app/api/lectures/[lectureId]/route.ts`
- [x] GET auth: `app/api/attachments/route.ts`
- [x] GET auth: `app/api/progress/route.ts`
- [x] Security audit agent + CLAUDE.md update
- [x] Verification (test, build, lint) - 119 tests pass, build clean, 0 lint errors
- [x] RBAC security tests - 27 new tests, 146 total passing

---

## Session End Summary
**Ended:** 2026-02-02
**Duration:** ~30 minutes
**Branch:** `fix/issue-50-rbac-security-admin-gate-api-auth` (from `main`)
**Commits:** 0 (all changes uncommitted)

### Git Summary

**12 files changed** (9 modified, 3 added):

| File | Change | Description |
|---|---|---|
| `lib/access-control.ts` | Modified | Added `userCanAccessCourse()` helper |
| `app/admin/layout.tsx` | Modified | Added admin role gate with `useRoomAccess()` |
| `app/api/sections/route.ts` | Modified | Added GET authorization check |
| `app/api/sections/[sectionId]/route.ts` | Modified | Added GET authorization check |
| `app/api/lectures/route.ts` | Modified | Added GET authorization check |
| `app/api/lectures/[lectureId]/route.ts` | Modified | Added GET authorization check |
| `app/api/attachments/route.ts` | Modified | Added GET authorization check |
| `app/api/progress/route.ts` | Modified | Added GET authorization check |
| `CLAUDE.md` | Modified | Added security-audit-specialist agent (7->8 agents) |
| `.claude/agents/security-audit-specialist.md` | Added | New security audit subagent |
| `.claude/sessions/...session-file...` | Added | This session file |
| `__tests__/api/rbac-security.test.ts` | Added | 27 RBAC security tests |

### Task Summary
**10/10 tasks completed, 0 remaining**

### Key Accomplishments

1. **`userCanAccessCourse()` helper** — Central authorization function that checks admin status (bypass), instructor role on course rooms, or enrollment. Uses `Promise.all` for parallel checks. Respects `SKIP_ACCESS_CONTROL` env var.

2. **Admin UI gate** — `AdminLayoutInner` now checks `useRoomAccess().isAdminOfAny` before rendering admin pages. Shows loading spinner during check, "Admin Access Required" screen with ShieldAlert icon and Go Back button for non-admins. Dark mode supported.

3. **6 API GET routes hardened** — Each route now calls `userCanAccessCourse()` before returning data:
   - Sections route: checks by courseId query param
   - Section by ID: looks up course from section, then checks
   - Lectures route: looks up section to get courseId, then checks
   - Lecture by ID: walks lecture -> section -> course, then checks
   - Attachments route: walks lecture -> section -> course, then checks
   - Progress route: checks by courseId query param

4. **27 security tests** — Comprehensive test coverage verifying:
   - 401 for unauthenticated requests (6 tests)
   - 403 when `userCanAccessCourse` returns false (6 tests)
   - 200 when access is granted (6 tests)
   - Correct arguments passed to `userCanAccessCourse` (6 tests)
   - 403 responses contain no data leaks (3 tests)

5. **Security audit agent** — New `.claude/agents/security-audit-specialist.md` with patterns for API authorization audits, admin page gating, IDOR detection, and security checklists.

### Problems Encountered
- Ralph loop plugin had a shell error (`unbound variable`), worked around by using parallel subagents directly

### Breaking Changes
- Non-admin users accessing `/admin/*` will now see "Admin Access Required" instead of the admin dashboard
- API GET routes for sections, lectures, attachments, and progress now return 403 for users without course access (previously returned data to any authenticated user)

### Dependencies Added/Removed
None

### Configuration Changes
None

### Verification Results
- **Tests:** 146/146 passing (119 existing + 27 new)
- **Build:** Compiled successfully
- **Lint:** 0 errors (11 pre-existing warnings)

### Tips for Future Developers
- `userCanAccessCourse()` is the single source of truth for course content access. Use it for any new routes that expose course data.
- The admin layout gate is client-side only. Admin API routes (POST/PATCH/DELETE) already had server-side role checks via `getUserMemberRoomIds` + `isRoomInstructor`/`isRoomAdmin`.
- When adding new nested resources under courses, always walk up the chain to find the courseId and call `userCanAccessCourse()`.
- The `SKIP_ACCESS_CONTROL=true` env var bypasses all access checks — ensure this is never set in production.
