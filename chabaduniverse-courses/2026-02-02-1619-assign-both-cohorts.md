# Assign both Cohorts — 2026-02-02 16:19

## Session Overview

- **Start Time:** 2026-02-02 16:19
- **End Time:** 2026-02-02 ~16:45
- **Branch:** `feat/assign-both-cohorts`
- **Type:** feat

## Goals

- Support "Both" cohort value so users can be assigned to both Men's and Women's rooms via a single invite code

## Git Summary

- **Commits this session:** 0 (changes uncommitted)
- **Files changed:** 5 (all modified)
- **Lines:** +113 / -37

### Changed Files

| File | Change | Description |
|------|--------|-------------|
| `models/UserProfile.ts` | Modified | Added `"both"` to Cohort type + Mongoose enum |
| `app/api/members/bulk-import/route.ts` | Modified | Zod schema accepts `"both"`; roomMap maps `"both"` to men's room as primary |
| `app/api/invites/redeem-personal/route.ts` | Modified | Step 10b: auto-creates second RoomMembership + Enrollment for "both" cohort users |
| `app/admin/members/page.tsx` | Modified | CSV parsing, preview summary, filter, Add Member dialog, teal "Both" badge |
| `app/admin/invites/page.tsx` | Modified | UserProfileData type, teal "Both" badge, filter dropdown |

## Tasks Completed

- [x] Update UserProfile model with "both" cohort
- [x] Update bulk import Zod schema and room selection for "both"
- [x] Add dual-membership logic to invite redemption API
- [x] Update admin members page (types, CSV parsing, preview, filter, Add Member, badge)
- [x] Update admin invites page (type, badge, filter)
- [x] Run verification: 119 tests pass, build succeeds, lint 0 errors

## Key Accomplishments

1. **Schema**: `Cohort` type now supports `"men" | "women" | "both"`
2. **Bulk Import**: "both" cohort participants get a single invite code targeting the men's room; dual membership happens at redemption
3. **Invite Redemption**: When `userProfile.cohort === "both"`, the API automatically creates a second RoomMembership and Enrollment in the other room using `MEN_ROOM_VALU_ID` / `WOMEN_ROOM_VALU_ID` env vars
4. **Admin UI**: Teal "Both" badge across members and invites pages; "Both Rooms" option in Add Member dialog sends two parallel API calls; cohort filter includes "Both" option; CSV parsing detects "both" before "men"/"women"

## Architecture Decisions

- **Single invite code** for "both" users (maps to men's room as primary). No second invite is created — the `cohort: "both"` on UserProfile drives dual membership at redemption time.
- **No model changes** to InviteCode, RoomMembership, Enrollment, or PrivateRoom — existing multi-room support via arrays and `$in` queries already handles it.
- **No database migration needed** — MongoDB is schemaless; Mongoose enum is application-level validation only.

## Problems Encountered

- None

## Breaking Changes

- None. Purely additive change.

## Dependencies Added/Removed

- None

## Configuration Changes

- No new env vars (uses existing `MEN_ROOM_VALU_ID` / `WOMEN_ROOM_VALU_ID`)

## Tips for Future Developers

- CSV cohort parsing order matters: check "both" before "men" since "women" contains "men"
- The "both" → men's room mapping in bulk-import is arbitrary; it could be women's room instead. The important thing is that redemption logic handles creating the second room.
- The dual-membership logic in redeem-personal uses upserts, so it's safe to re-run without duplicates
