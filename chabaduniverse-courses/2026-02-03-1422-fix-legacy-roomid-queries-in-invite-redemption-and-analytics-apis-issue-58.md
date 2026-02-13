# Fix legacy roomId queries in invite redemption and analytics APIs (Issue #58)

**Started:** 2026-02-03 14:22

## Session Overview

- **Start Time:** 2026-02-03 14:22
- **Git Branch:** `fix/invite-redemption-legacy-roomid-both-rooms-issue-58`
- **Session Type:** fix

## GitHub Issue #58

**Title:** Fix: Invite redemption uses legacy roomId field, misses 'both rooms' courses
**State:** Open
**Labels:** bug

**Bug:** The personal invite redemption endpoint (`app/api/invites/redeem-personal/route.ts`) uses the legacy `roomId` field when looking up courses for auto-enrollment. This means it won't find courses that only have the new `roomIds` array field — specifically "both rooms" courses.

**Location:** `app/api/invites/redeem-personal/route.ts` — course lookup query uses `roomId` instead of `$or: [{ roomIds }, { roomId }]` with legacy fallback.

**Expected:** Should use `roomIds` array query (with legacy fallback) consistent with the rest of the codebase.

**Impact:** Users redeeming invite codes won't get auto-enrolled in "both rooms" courses that were created after the `roomId` → `roomIds` migration (Issue #48), since those courses only have the `roomIds` array field populated.

**Related:** Issue #48 — Both Rooms course assignment (`roomId` → `roomIds` migration)

## Goals

- Fix all course queries that use the legacy `roomId` field instead of `roomIds` array with legacy fallback
- Update 4 occurrences across 2 files (`redeem-personal/route.ts` and `analytics/route.ts`)
- Ensure invite redemption and analytics find courses created after the `roomId` → `roomIds` migration (Issue #48)
- Fix duplicate member rows for "Both" cohort users on admin members page
- Add "Back to Portal" navigation using Valu API Intent to open the portal app

## Progress

### Part 1: Legacy roomId Query Fix (Issue #58)

Updated 4 MongoDB queries to use `$or: [{ roomIds: ... }, { roomId: ... }]` instead of just `{ roomId: ... }`:

- [x] Fixed `redeem-personal/route.ts` line 105 — primary course lookup
- [x] Fixed `redeem-personal/route.ts` line 180 — "both" cohort other-room course lookup
- [x] Fixed `analytics/route.ts` line 90 — admin fallback check
- [x] Fixed `analytics/route.ts` line 105 — main courses query

### Part 2: Duplicate "Both" Cohort Members in Admin UI

**Problem:** "Both" cohort users have 2 RoomMembership documents (one per room). The admin members page fetches from both rooms and shows each membership as a separate row, resulting in duplicate entries (e.g., Alex Avraham Shtaygrud appearing twice).

**Root cause:** The members API (`GET /api/members`) returns raw RoomMembership documents without deduplication. The admin members page renders one row per document.

**Fix — server-side dedup in `app/api/members/route.ts`:**
- After building `taggedMembers`, deduplicate by `odUserId` using a Map
- Keep the first occurrence (most recent by `joinedAt` since results are sorted desc)
- Merge `valuRoomId` values into a `valuRoomIds: string[]` array so the UI knows all rooms the user belongs to

**Fix — client-side updates in `app/admin/members/page.tsx`:**
- Added `valuRoomIds?: string[]` to `Member` interface
- Updated cohort filter to check `valuRoomIds` array (with fallback to `valuRoomId` for backwards compat)
- Updated cohort badge display to use `valuRoomIds` array

### Part 3: "Back to Portal" Navigation via Valu Intent

**Problem:** No way to navigate back to the ChabadUniverse portal from within the courses app. Previous attempts using `pushRoute` only work within the current app, not across apps.

**Solution:** Use the existing `sendIntent` from `ValuApiContext` with `{ applicationId, action: "open" }` to tell the parent Valu frame to switch to the portal app. The app ID is configurable via `NEXT_PUBLIC_CHABAD_UNIVERSE_DEFAULT_APP` (defaults to `"home"`).

**Files changed:**
- `components/Header.tsx` — Added "Portal" button in learner nav (uses `sendIntent`)
- `components/admin/AdminSidebar.tsx` — Added "Portal" button below existing "Back to App" link (uses `sendIntent`, Globe icon, blue hover)
- `components/admin/AdminHeader.tsx` — Added "Portal" button in mobile dropdown below existing "Back to App" link (uses `sendIntent`)
- `components/admin/AdminMobileNav.tsx` — Added "Portal" button in mobile bottom nav (uses `sendIntent`)
- `.env.example` — Added `NEXT_PUBLIC_CHABAD_UNIVERSE_DEFAULT_APP=home`

**Note:** The Portal button is always rendered (not conditionally on `isInIframe`) to avoid SSR hydration mismatch. The click handler guards against non-iframe usage.

### Verification

- [x] All 146 tests passing
- [x] Lint: 0 errors
- [x] Build: succeeds

---

## Session End Summary

**Duration:** 2026-02-03 14:22 – 2026-02-03 ~15:15
**Branch:** `fix/invite-redemption-legacy-roomid-both-rooms-issue-58`
**Commits:** 0 (uncommitted changes ready for review)

### Git Summary

**10 files changed** (+137 lines, -14 lines):

| File | Change | Description |
|------|--------|-------------|
| `app/api/invites/redeem-personal/route.ts` | Modified | 2 course queries fixed to use `$or` with legacy fallback |
| `app/api/analytics/route.ts` | Modified | 2 course queries fixed to use `$or` with legacy fallback |
| `app/api/members/route.ts` | Modified | Server-side dedup of "Both" cohort users by `odUserId` |
| `app/admin/members/page.tsx` | Modified | Updated to use `valuRoomIds` array for filtering/display |
| `components/Header.tsx` | Modified | Added "Portal" nav button using `sendIntent` |
| `components/admin/AdminSidebar.tsx` | Modified | Added "Portal" button (kept original "Back to App") |
| `components/admin/AdminHeader.tsx` | Modified | Added "Portal" button in mobile dropdown (kept "Back to App") |
| `components/admin/AdminMobileNav.tsx` | Modified | Added "Portal" button in mobile bottom nav |
| `.env.example` | Modified | Added `NEXT_PUBLIC_CHABAD_UNIVERSE_DEFAULT_APP` |
| `.claude/sessions/` | New | Session file created |

### Key Accomplishments

1. **Issue #58 fix:** All 4 legacy `roomId` queries updated to `$or: [{ roomIds }, { roomId }]` — courses created after Issue #48 migration are now found by invite redemption and analytics
2. **"Both" cohort dedup:** Admin members page no longer shows duplicate rows for dual-room users — server-side dedup in members API with `valuRoomIds` array
3. **Portal navigation:** "Portal" button added to all navigation surfaces (learner header, admin sidebar, admin mobile dropdown, admin mobile bottom nav) using Valu `sendIntent` with configurable app ID

### Problems Encountered & Solutions

- **Hydration mismatch:** Portal button conditionally rendered on `isInIframe` caused SSR/client mismatch. Fixed by always rendering the button (click handler already guards against non-iframe).
- **No new context function needed:** Initially added `openApp()` to ValuApiContext but reverted — existing `sendIntent` was sufficient.
- **"Back to App" preserved:** Initially replaced "Back to App" with "Back to Portal" in admin sidebar/header; corrected to keep both as separate links.

### Configuration Changes

- New env variable: `NEXT_PUBLIC_CHABAD_UNIVERSE_DEFAULT_APP` (defaults to `"home"`) — controls which Valu app the Portal button opens

### Breaking Changes

None. All changes are backwards compatible:
- Legacy `roomId` queries still work via `$or` fallback
- `valuRoomId` field still returned alongside new `valuRoomIds` array
- Existing "Back to App" links unchanged

### Tips for Future Developers

- When querying `Course` by room, always use `$or: [{ roomIds: ... }, { roomId: ... }]` for legacy compatibility until all documents are migrated
- The members API now returns `valuRoomIds: string[]` instead of just `valuRoomId` — consuming components should prefer the array
- Portal navigation uses `sendIntent({ applicationId, action: "open" })` — this is the standard Valu pattern for switching between mini-apps
- Avoid conditional rendering based on `isInIframe` in components that are SSR'd — use handler guards instead
