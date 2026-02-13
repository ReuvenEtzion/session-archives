# Invite Code Not Saving Cohort (Issue #28)
**Started:** 2026-02-01 07:30

## Session Overview
- **Start Time:** 2026-02-01 07:30
- **Branch:** `fix/invite-code-not-saving-cohort-issue-28`
- **Type:** fix
- **Issue:** #28

## Goals
- Fix invite code creation so that the selected cohort is persisted and displayed correctly in the admin Invites table
- Approach: derive cohort from roomId on the client side (Option A from issue) — no schema change needed

## Progress

### Completed
1. **Added valuRoomId to invite API response** — `app/api/invites/route.ts` now builds a `roomIdToValuRoomId` map from loaded PrivateRooms and includes `valuRoomId` in each invite object
2. **Added cohort derivation on client side** — `app/admin/invites/page.tsx` now has a `getCohortFromRoom()` helper that compares `valuRoomId` against `NEXT_PUBLIC_MENS_ROOM_ID` / `NEXT_PUBLIC_WOMENS_ROOM_ID` env vars to return "Men's" or "Women's"
3. **Updated cohort filter and display** — Cohort column and filter now use `profile?.cohort || getCohortFromRoom(invite.valuRoomId)` as fallback chain

## Session End Summary
- **End Time:** 2026-02-01
- **Branch:** `fix/invite-code-not-saving-cohort-issue-28`
- **Commits this session:** 0 (uncommitted)

### Git Summary
**3 files modified:**

| File | Change |
|------|--------|
| `app/api/invites/route.ts` | Modified — added valuRoomId to invite response via roomIdToValuRoomId map |
| `app/admin/invites/page.tsx` | Modified — added getCohortFromRoom() helper, updated filter and display logic |
| `.claude/sessions/.current-session` | Modified — session tracking |

### Verification
- `npm run build` — passes
- `npm test` — 104 tests pass (7 suites)
- `npm run lint` — 0 errors

### Dependencies Added/Removed
- None

### What Wasn't Completed
- All goals completed

### Tips for Future Developers
- InviteCode model has no `cohort` field — cohort is derived from roomId. The admin UI maps roomId → valuRoomId → cohort name by comparing against env room IDs.

