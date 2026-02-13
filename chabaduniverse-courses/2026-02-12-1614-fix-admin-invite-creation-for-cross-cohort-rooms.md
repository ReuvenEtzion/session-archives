# Fix admin invite creation for cross-cohort rooms
**Started:** 2026-02-12 4:14 PM

## Session Overview
- **Start Time:** 2026-02-12 4:14 PM
- **Git Branch:** `fix/fix-admin-invite-creation-for-cross-cohort-rooms`
- **Session Type:** fix

## Goals
- Fix bug where admins of one cohort room (e.g., men's) cannot create invites for another cohort room (e.g., women's)
- Replace room-specific `isRoomAdmin()` checks with org-wide `isAdminOfAny` via `getUserMemberRoomIds()` in invite API routes
- Affected files: `app/api/invites/route.ts` (GET + POST) and `app/api/invites/[code]/route.ts` (DELETE)

## Plan

### Root Cause
Invite API handlers use `isRoomAdmin(odUserId, roomId)` which checks admin membership on the **specific target room**. An admin of the men's room has no `RoomMembership` for the women's room, so the check fails with "Only admins can create invite codes".

### Fix
Replace `isRoomAdmin` with `getUserMemberRoomIds(odUserId).isAdminOfAny` in all three invite API handlers, matching the pattern used across all other admin APIs (courses, members, analytics, etc.).

### Files to Modify
1. **`app/api/invites/route.ts`** - GET handler (lines 50-56) and POST handler (line 145)
2. **`app/api/invites/[code]/route.ts`** - DELETE handler (lines 70-83)

## Progress
- [x] Fix POST handler in `app/api/invites/route.ts`
- [x] Fix GET handler in `app/api/invites/route.ts`
- [x] Fix DELETE handler in `app/api/invites/[code]/route.ts`
- [x] Run tests
- [x] Run build
- [x] Backup production database
- [x] Restore production backup to local database

## Session End Summary
**Ended:** 2026-02-12 ~4:20 PM
**Duration:** ~6 minutes

### Git Summary
- **Branch:** `fix/fix-admin-invite-creation-for-cross-cohort-rooms`
- **Commits made:** 0 (changes uncommitted)
- **Files changed:** 2 code files modified
  - `app/api/invites/route.ts` (modified) - GET + POST handlers
  - `app/api/invites/[code]/route.ts` (modified) - DELETE handler
- **Net change:** -15 lines removed, +12 lines added (simpler code)

### Key Accomplishments
1. **Fixed cross-cohort invite bug** - Admins of one cohort room (e.g., men's) can now create/view/delete invites for any room (e.g., women's)
2. **Replaced `isRoomAdmin()` with `getUserMemberRoomIds().isAdminOfAny`** in all 3 invite API handlers (GET, POST, DELETE), matching the pattern used across all other admin APIs
3. **Removed unnecessary PrivateRoom lookup** in DELETE handler - no longer needs to resolve MongoDB ObjectId to valuRoomId
4. **Removed unused `isRoomAdmin` import** from both files; removed unused `PrivateRoom` import from DELETE route
5. **Backed up production database** to `backups/prod_2026-02-12_161838/`
6. **Restored production backup to local** - 300 documents across 11 collections

### Root Cause
The invite API routes used `isRoomAdmin(odUserId, roomId)` which checks admin membership on the **specific target room**. An admin of men's room had no `RoomMembership` for women's room, so the check failed. The fix uses `getUserMemberRoomIds()` which returns `isAdminOfAny: true` if the user is admin of ANY room, consistent with all other admin APIs.

### Testing
- All 167 unit tests passing
- Build completes successfully
- No lint errors

### Breaking Changes
None. This is a permission fix - previously blocked actions now work correctly.

### What Wasn't Completed
All planned tasks were completed.

### Tips for Future Developers
- Always use `getUserMemberRoomIds(odUserId).isAdminOfAny` for admin permission checks, never `isRoomAdmin()` (which is room-specific)
- The `isRoomAdmin()` function still exists in `access-control.ts` but should be considered deprecated for admin API authorization
- All admin APIs should follow the "admin of any room = admin of all rooms" pattern
