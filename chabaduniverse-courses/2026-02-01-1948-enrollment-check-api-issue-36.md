# feat/enrollment-check-api-issue-36
**Started:** 2026-02-01 19:48
**Ended:** 2026-02-01

## Session Overview
- **Start Time:** 2026-02-01 19:48
- **Git Branch:** `feat/enrollment-check-api-issue-36`
- **Session Type:** feat
- **GitHub Issue:** #36 — feat: Add enrollment-check API endpoint for cross-app integration

## Goals
- Add `GET /api/enrollments/by-user` endpoint for cross-app enrollment checking
- Universe Portal needs lightweight way to check if user has active course enrollments
- Returns `hasActiveEnrollments`, `enrollmentCount`, and enrollment list with course titles
- Same Bearer token auth as all other endpoints
- No progress calculation — keep it fast
- No room membership check required

## GitHub Issue #36 — Acceptance Criteria
- [x] Endpoint returns active enrollments for authenticated user
- [x] Returns `{ hasActiveEnrollments: false, enrollmentCount: 0, enrollments: [] }` for users with no enrollments
- [x] Returns 401 for unauthenticated requests
- [x] Course title included in each enrollment record
- [x] No progress calculation (keep it fast)

## Additional Work: Iframe-Only Enforcement + Smart Routing Race Condition Fix

Beyond the enrollment API (which was completed earlier in the session), two critical bugs were identified and fixed:

### Problem 1: App accessible outside iframe
The app is meant to ALWAYS run inside the Valu Social iframe. Previously, loading it directly in a browser would silently degrade.

### Problem 2: Smart routing race condition
`isInIframe` was initialized as `false` and updated in a `useEffect`, causing `useValuAuth` to prematurely mark auth as done before the Valu API connected — redirecting users to `/home` instead of their enrolled course.

### Problem 3: `postRunResult is not a function` runtime TypeError
The Valu SDK (`@arkeytyp/valu-api`) uses a single `#requests` map for both deferred promises (from `sendIntent`) and `APIPointer` instances (from `getApi().run()`). A request-ID collision causes `api:run-completed` handler to retrieve a deferred promise instead of an APIPointer and call `.postRunResult()` which doesn't exist. The `sendIntent()` path already caught this — `callService()` was unprotected.

## Git Summary

**Branch:** `feat/enrollment-check-api-issue-36`
**Commits this session:** 0 (all changes uncommitted)
**Total files changed:** 7 (5 modified, 2 new directories with new files)

### Changed Files
| File | Change Type | Description |
|------|------------|-------------|
| `.env.example` | Modified | Added `NEXT_PUBLIC_VALU_APP_SLUG` env variable |
| `contexts/ValuApiContext.tsx` | Modified | Added iframe redirect guard; added try-catch with retry for `postRunResult` error in `callService()` |
| `hooks/useValuAuth.ts` | Modified | "Not in iframe" early exits no longer set isLoading=false/isInitialized=true (safety nets only) |
| `app/page.tsx` | Modified | Removed all `[SmartRouter]` debug console.log statements |
| `app/api/courses/my-course/route.ts` | Modified | Removed all `[SmartRouter API]` debug console.log statements; simplified response patterns |
| `app/api/enrollments/by-user/route.ts` | New | `GET /api/enrollments/by-user` endpoint |
| `__tests__/api/enrollments/by-user.test.ts` | New | 12 unit tests for the enrollment-check API |

### Final Git Status
```
M .env.example
 M app/api/courses/my-course/route.ts
 M app/page.tsx
 M contexts/ValuApiContext.tsx
 M hooks/useValuAuth.ts
?? .claude/sessions/2026-02-01-1948-enrollment-check-api-issue-36.md
?? __tests__/api/enrollments/
?? app/api/enrollments/by-user/
```

## Tasks Completed
1. **Enrollment-check API** (`GET /api/enrollments/by-user`) — new endpoint with 12 passing tests
2. **Iframe redirect guard** — Non-iframe visitors redirected to `${CHABAD_UNIVERSE_URL}/${VALU_APP_SLUG}`
3. **Auth race condition fix** — Removed premature `isLoading=false` / `isInitialized=true` in non-iframe branches of `useValuAuth`
4. **`isInIframe` synchronous init** — State initializer uses `() => window !== window.parent` instead of useEffect
5. **`postRunResult` crash fix** — Added try-catch + single retry to `callService()` in ValuApiContext
6. **Debug log cleanup** — Removed all `[SmartRouter]` debug logs from `app/page.tsx` and `app/api/courses/my-course/route.ts`

## Key Accomplishments
- Eliminated the root cause of users being redirected to `/home` instead of their enrolled course
- App now enforces iframe-only execution (redirects to Valu Social if accessed directly)
- Fixed runtime TypeError crash from Valu SDK request-ID collision in `callService()`
- New cross-app API endpoint for Universe Portal to check enrollment status
- Cleaned up all debug logging added during investigation

## Problems Encountered and Solutions
- **Race condition:** `isInIframe` defaulting to `false` caused `useValuAuth` to prematurely mark auth as initialized. Fix: synchronous init + redirect guard + safety-net branches that don't mark auth done.
- **`postRunResult` TypeError:** Valu SDK's shared `#requests` map stores both deferred promises and APIPointer instances. Collision causes `.postRunResult()` call on wrong object type. Fix: try-catch in `callService()` with one retry (collision is transient).

## Configuration Changes
- New env variable: `NEXT_PUBLIC_VALU_APP_SLUG` (required for iframe redirect)
  - Dev example: `local-ai-fellowship`
  - Prod example: `ai-fellowship`

## Verification
- 116 tests passing (8 test suites)
- Build succeeds
- Lint: 0 errors (11 pre-existing warnings)

## Tips for Future Developers
- If `NEXT_PUBLIC_VALU_APP_SLUG` is not set, the app will not redirect when loaded outside iframe (silent no-op)
- The "not in iframe" branches in `useValuAuth.ts` should never fire — if they do, the redirect guard in ValuApiContext failed
- The `postRunResult` error is a known Valu SDK issue — the retry in `callService()` handles it, but if it becomes frequent, consider reporting to the Valu team about request-ID collision in their `#requests` map
- All `[SmartRouter]` debug logs have been removed — if you need to debug routing again, re-add them temporarily
