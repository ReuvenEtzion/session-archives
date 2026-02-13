# User status check endpoint - cross-app API for Universe Portal
**Started:** 2026-02-09 00:20

## Session Overview
- **Start Time:** 2026-02-09 00:20
- **Branch:** `feat/user-status-check-endpoint-cross-app-api-for-universe-portal`
- **Type:** feat

## Goals
- Create `GET /api/users/status` endpoint for cross-app user existence check
- Universe Portal needs to distinguish "known user, no enrollments" from "completely unknown user"
- 3 parallel checks: RoomMembership, UserProfile, InviteCode (pending invite)
- Return `exists`, `isMember`, `hasProfile`, `hasPendingInvite`, and basic `profile` info
- Follow existing cross-app endpoint pattern from `/api/enrollments/by-user`

## Implementation Plan

### Context

The Universe Portal needs to determine whether a user is known to the Courses app **before** they enroll in anything. Currently, the cross-app endpoints (`/api/enrollments/by-user` and `/api/enrollments/active`) only check enrollments — a user with zero enrollments looks identical to a completely unknown user. There's no way for a cross-app caller to distinguish between "known user, no enrollments" and "never heard of this person."

### Endpoint: `GET /api/users/status`

A lightweight cross-app endpoint that checks if the authenticated user exists in the Courses database in any capacity.

### File to Create

`app/api/users/status/route.ts`

### Pattern to Follow

Follows the existing cross-app endpoint pattern from `app/api/enrollments/by-user/route.ts`:
- `validateRequest(req)` for auth (from `lib/auth-utils.ts`)
- `dbConnect()` for DB connection (from `lib/mongodb.ts`)
- Query models: `RoomMembership`, `UserProfile`, `InviteCode`
- Return JSON response
- Try/catch with 500 error handling and console.error logging

### Query Strategy (using `user.odUserId` from JWT)

3 checks, parallelized as much as possible:

1. **RoomMembership** — `RoomMembership.findOne({ odUserId })` → user is an active member
2. **UserProfile** — `UserProfile.findOne({ odUserId })` → user has a profile (registered or imported+linked)
3. **InviteCode** — If a UserProfile is found, check `InviteCode.findOne({ $or: [{ userProfileId: profile._id }, { email: profile.email }], isActive: true })` → user has a pending invite targeted to them

Steps 1 and 2 run in parallel via `Promise.all`. Step 3 depends on the UserProfile result (needs `_id` and `email`), so it runs after.

### Response Shape

**Known user:**
```json
{
  "exists": true,
  "isMember": true,
  "hasProfile": true,
  "hasPendingInvite": false,
  "profile": {
    "displayName": "John Doe",
    "email": "john@example.com",
    "cohort": "men",
    "role": "learner"
  }
}
```

**Unknown user:**
```json
{
  "exists": false,
  "isMember": false,
  "hasProfile": false,
  "hasPendingInvite": false,
  "profile": null
}
```

Field definitions:
- `exists` — `true` if any of the 3 checks found a match
- `isMember` — has at least one RoomMembership
- `hasProfile` — has a UserProfile record
- `hasPendingInvite` — has an active InviteCode targeted to them (by userProfileId or email)
- `profile` — basic profile info if UserProfile exists (displayName, email, cohort, role); `null` if no profile

### Verification

1. `npm run build` — confirm new route compiles
2. `npm test` — confirm existing tests still pass

## Progress

- Created initial endpoint with odUserId-only lookups
- Tested locally — discovered InviteCode check was inaccurate for imported (CSV) users
- Fixed: UserProfile lookup now uses `$or: [{ odUserId }, { email }]` to find imported profiles
- Fixed: InviteCode lookup now checks JWT email directly, not just through profile
- Build and tests passing after fix

## Session Summary

### Session Duration
- **Start:** 2026-02-09 00:20
- **End:** 2026-02-09 01:05
- **Duration:** ~45 minutes

### Git Summary
- **Branch:** `feat/user-status-check-endpoint-cross-app-api-for-universe-portal`
- **Commits:** 0 (uncommitted changes)
- **Total files changed:** 7 (3 added, 4 modified)

| File | Change Type |
|------|------------|
| `app/api/users/status/route.ts` | Added |
| `__tests__/api/users/status.test.ts` | Added |
| `.claude/sessions/2026-02-09-0020-...md` | Added |
| `.claude/sessions/.current-session` | Modified |
| `CLAUDE.md` | Modified |
| `COURSES_APP_PLAN.md` | Modified |
| `README.md` | Modified |

### Final git status
- Branch: `feat/user-status-check-endpoint-cross-app-api-for-universe-portal`
- 4 modified files, 3 untracked files
- 0 commits (all changes uncommitted)

### Todo Summary
- **3/3 tasks completed**
1. Update CLAUDE.md with new endpoint and test info
2. Update COURSES_APP_PLAN.md with new endpoint
3. Update README.md with new endpoint

### Key Accomplishments
1. Created `GET /api/users/status` cross-app endpoint for Universe Portal integration
2. Identified and fixed a bug where imported (CSV) users without `odUserId` on their UserProfile were not being detected
3. Wrote 18 comprehensive unit tests covering all status combinations, email fallback lookup, and query construction
4. Updated all 3 documentation files (CLAUDE.md, COURSES_APP_PLAN.md, README.md)
5. Ran `reset-users.ts` and restored local DB from production backup during testing

### Features Implemented
- **`GET /api/users/status`** — Lightweight cross-app endpoint that checks if the authenticated user exists in the Courses database via 3 checks:
  1. `RoomMembership` by `odUserId`
  2. `UserProfile` by `odUserId` OR `email` (from JWT)
  3. `InviteCode` by `userProfileId`, `profile.email`, or JWT `email`
- Returns `exists`, `isMember`, `hasProfile`, `hasPendingInvite`, and `profile` (displayName, email, cohort, role)
- **18 unit tests** covering: auth (401), all status flag combinations, imported user email fallback, query construction verification, differing emails edge case, skipped InviteCode query, 3 DB error scenarios, profile field filtering

### Problems Encountered and Solutions
- **Problem:** Initial implementation only looked up UserProfile by `odUserId`. Imported users (from CSV bulk import) have a UserProfile with email but no `odUserId` until they log in and link-profile runs. This caused `hasProfile` and `hasPendingInvite` to both return `false` for users who were clearly invited.
- **Solution:** Extended UserProfile lookup to `$or: [{ odUserId }, { email }]` using email from JWT. Extended InviteCode lookup to also check JWT email directly, so invites are found even without a linked profile.

### Breaking Changes
- None

### Dependencies Added/Removed
- None

### Configuration Changes
- None

### Lessons Learned
- Cross-app endpoints must account for the pre-linked state of imported users (UserProfile exists with email but no `odUserId`). Always consider the JWT email as a fallback identifier.
- The InviteCode check should not be gated on profile existence — JWT email alone is sufficient to find targeted invites.

### What Wasn't Completed
- Everything planned was completed.

### Tips for Future Developers
- The `AuthUser` object from `validateRequest()` includes an optional `email` field from the JWT. Use it as a secondary lookup key when querying user-related collections.
- Imported users (via CSV) exist in a "pre-linked" state: they have a UserProfile with email but no `odUserId`. The `link-profile` API links them on first login. Any user lookup logic must handle this gap.
- Follow the same `$or` pattern used here if adding new cross-app endpoints that need to find users by identity.
- Test count is now 167 tests across 10 files (21 suites).
