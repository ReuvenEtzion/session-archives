# Add All Rooms cohort and role selector to Create Invite Code dialog (Issue #72)

## Session Overview
- **Started:** 2026-02-04 18:08
- **Ended:** 2026-02-04 ~19:15
- **Branch:** `feat/add-all-rooms-cohort-and-role-to-create-invite-dialog`
- **Issue:** [#72](https://github.com/ReuvenEtzion/chabaduniverse-courses/issues/72)
- **Type:** feat

## Goals
1. Add "All Rooms" cohort option to the Create Invite Code dialog
2. Add Role selector (admin/instructor/learner) to the Create Invite Code dialog
3. Single invite code for "All Rooms" that assigns both rooms on redemption

## Git Summary
- **Total files changed:** 7 (modified)
- **Commits:** 0 (uncommitted)
- **Files changed:**
  - `models/InviteCode.ts` — Added `cohort` field to schema
  - `app/admin/invites/page.tsx` — UI: "All Rooms" option, role selector, single-invite handler
  - `app/api/invites/route.ts` — POST accepts `role` and `cohort`
  - `lib/access-control.ts` — `redeemInviteCode()` handles dual-room membership for `cohort: "all"`
  - `app/api/invites/redeem-personal/route.ts` — Also checks `inviteCode.cohort === "all"` for dual-room
  - `app/api/members/bulk-import/route.ts` — Passes `cohort` to `InviteCode.create()`

## Key Accomplishments
- [x] Added `cohort?: "men" | "women" | "all"` field to InviteCode model
- [x] Added "All Rooms" option to Create Invite Code dialog cohort selector
- [x] Added Role selector (Learner/Instructor/Admin) to Create Invite Code dialog
- [x] Single invite code for "all" cohort (men's room as primary, redemption handles both)
- [x] Updated `redeemInviteCode()` in access-control.ts for dual-room membership on "all" cohort
- [x] Updated `redeem-personal` API to check `inviteCode.cohort === "all"` (not just userProfile)
- [x] Updated bulk-import API to pass `cohort` to InviteCode.create()
- [x] Cohort derivation in invites table uses `invite.cohort` as fallback
- [x] Dialog resets to defaults (Men/Learner) on cancel/close
- [x] All 146 tests passing, build succeeds

## Problems Encountered and Solutions

### Problem 1: Initial "All Rooms" created two separate invites
- **Initial approach:** `Promise.all` creating one invite per room (matching Add Member pattern)
- **User feedback:** Should be a single invite code that assigns both rooms on redemption
- **Solution:** Added `cohort` field to InviteCode model; single invite mapped to men's room as primary; redemption logic checks `inviteCode.cohort === "all"` to create dual-room memberships

### Problem 2: Invite showed "Men" instead of "All" in table
- **Cause:** Invite was created before server picked up new code (no `cohort` field in DB doc)
- **Solution:** Cleared stale invite; added `invite.cohort` as fallback in cohort derivation chain

### Problem 3: Invite redemption returned 404
- **Cause:** All courses had been deleted from test DB during cleanup
- **Solution:** Ran `seed-qa-course.mjs` to create test course with both room IDs

## Database Operations (courses-app-test only)
- Cleared all user data (userprofiles, enrollments, roommemberships, invitecodes, userprogresses, supporttickets)
- Cleared all course data (courses, sections, lectures, attachments) — kept privaterooms
- Re-seeded "Foundations of Jewish Learning" course via `seed-qa-course.mjs`
- Bulk-imported Reuven Etzion (cohort: all, role: admin) via API

## Architecture Decision
- "All Rooms" invite = single InviteCode document with `cohort: "all"`, `roomId` pointing to men's room as primary
- Dual-room logic lives in both `redeemInviteCode()` (general) and `redeem-personal` API
- Trigger: `inviteCode.cohort === "all" || userProfile?.cohort === "all"`
- Pattern matches existing "all" cohort handling throughout the app

## What Wasn't Completed
- Manual testing of: single-room invite regression, dialog reset behavior, role badge display in table
- No new tests written for the cohort/role invite features

## Tips for Future Developers
- InviteCode `cohort` field is optional — older invites won't have it and fall back to room-based derivation
- The `redeemInviteCode` function in `lib/access-control.ts` now uses `inviteCode.role` in the role fallback chain (was previously only using `userProfile.role`)
- Bulk import now stores `cohort` on InviteCode — important for "all" cohort imports to trigger dual-room on redemption
