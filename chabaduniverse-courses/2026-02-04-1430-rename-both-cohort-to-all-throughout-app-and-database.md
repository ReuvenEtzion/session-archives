# Rename Both Cohort to All Throughout App and Database

**Started:** 2026-02-04 14:30
**Branch:** `refactor/rename-both-cohort-to-all-throughout-app-and-database`
**Type:** refactor
**GitHub Issue:** #64

---

## Overview

Rename the "Both" cohort value from `"both"` to `"all"` across the entire application — database schema, API logic, UI labels, badges, CSV import parsing, and invite redemption.

## Goals

- Replace `"both"` with `"all"` in all database enum values
- Update all API endpoints that reference `"both"` cohort logic
- Update all UI labels, badges, dropdowns, and filters
- Update CSV import parsing
- Create database migration script
- Update documentation (CLAUDE.md, COURSES_APP_PLAN.md)
- Ensure backward compatibility during transition (normalize `"both"` → `"all"` on read)

## Scope (from Issue #64)

### Models
- `UserProfile.cohort` enum: add `"all"`, remove `"both"`
- Any type definitions referencing `"both"` cohort

### APIs (all endpoints with cohort logic)
- `app/api/members/route.ts` — GET dedup logic, POST add member
- `app/api/members/bulk-import/route.ts` — CSV cohort parsing
- `app/api/invites/route.ts` — invite queries
- `app/api/invites/redeem-personal/route.ts` — dual-room redemption logic
- `app/api/courses/route.ts` — cohort filtering
- `app/api/enrollments/route.ts` — enrollment filtering
- `app/api/analytics/route.ts` — analytics aggregation
- `app/api/auth/sync-profile/route.ts` — profile sync
- `app/api/courses/my-course/route.ts` — smart router
- `lib/access-control.ts` — `getUserMemberRoomIds`, `syncCohortMemberships`

### UI
- Badge labels in: admin members page, admin invites page, course cards, catalog, my-courses
- Filter dropdowns: members page cohort filter
- Add Member dialog: cohort select option
- Edit Member modal: cohort select option
- CSV import: cohort column parsing
- Course edit page: cohort assignment select

### Documentation
- `CLAUDE.md` — all references to "both" cohort
- `COURSES_APP_PLAN.md` — build plan references

### Database Migration
- Migration script: `scripts/migrate-both-to-all.ts`
- `db.userprofiles.updateMany({ cohort: "both" }, { $set: { cohort: "all" } })`

## Progress

- [x] Session started
- [x] Updated `models/UserProfile.ts` — Cohort type and Mongoose enum: `"both"` → `"all"`
- [x] Updated `lib/access-control.ts` — `syncCohortMemberships` params, logic, and comments
- [x] Updated API routes:
  - `app/api/members/route.ts` — dedup comment
  - `app/api/members/[memberId]/route.ts` — cohort sync condition + comment
  - `app/api/members/bulk-import/route.ts` — Zod enum, cohort map key, comment
  - `app/api/invites/redeem-personal/route.ts` — dual-room condition + comment
- [x] Updated UI components (9 files):
  - `app/admin/members/page.tsx` — types, filter state (`"all"` → `"all-cohorts"`), CSV parsing (backward compat), badges, dropdowns
  - `app/admin/invites/page.tsx` — types, filter states, badges, dropdowns
  - `app/admin/courses/page.tsx` — badge label
  - `app/admin/courses/new/page.tsx` — type, conditional, dropdown
  - `app/admin/courses/[courseId]/page.tsx` — type, conditionals, dropdown
  - `app/courses/page.tsx` — badge label
  - `app/my-courses/page.tsx` — badge label
  - `components/admin/ViewMemberModal.tsx` — type, badge styling key, badge label
  - `components/admin/EditMemberModal.tsx` — Zod enum, type, dropdown
- [x] Created migration script: `scripts/migrate-both-to-all.ts`
- [x] Verified no test files needed changes (0 "both" references in `__tests__/`)
- [x] Updated documentation: `CLAUDE.md` and `COURSES_APP_PLAN.md`
- [x] All 146 tests passing
- [x] Build succeeds (0 errors)
- [x] Lint passes (0 errors, only pre-existing warnings)

## Bugfixes (discovered during testing)

- [x] **syncCohortMemberships missing membership bug** — Function only upserted memberships for `toAdd` (diff), not all `newRooms`. If a membership implied by the old cohort never existed in DB, changing cohort would leave the user with zero memberships. Fixed by iterating all `newRooms` instead of just the diff.
- [x] **Filter label ambiguity** — Cohort filter "All" was confused with "All Cohorts" (show everyone). Renamed to "All Rooms" on members and invites pages.
- [x] **Bulk import label** — Updated expected columns label: `Cohort (Men/Women)` → `Cohort (All/Men/Women)`
- [x] **Recovered orphaned member** — `h7nz3s4157bg3t` lost all RoomMemberships due to the sync bug. Manually restored via DB script.

## Notes

- CSV parsing in `app/admin/members/page.tsx` accepts both `"both"` and `"all"` for backward compatibility with legacy CSV files
- Filter state renamed from `"all"` (show all) to `"all-cohorts"` to avoid collision with the new cohort value `"all"`
- Teal badge color scheme preserved for "All" cohort badges

---

## Phase 2: Unified Members View (Full Lifecycle Management)

### Problem

The members table is sourced exclusively from `RoomMembership` records. Users without an active room membership are invisible to admins. Three populations are missing:
1. **Imported-only** — Have a `UserProfile` (from CSV) but haven't redeemed invite → no `RoomMembership`
2. **Invited-only** — Have an `InviteCode` but no profile and no membership
3. **Orphaned** — Had memberships deleted (e.g., the sync bug above)

The ViewMemberModal shows cohort from UserProfile but not actual room membership state.

### Plan

#### Step 1: Refactor Members API — UserProfile as primary data source
**File:** `app/api/members/route.ts`

Current: Query `RoomMembership` → left-join `UserProfile`
New: Query `UserProfile` → left-join `RoomMembership` + `InviteCode`

Each member response will include:
- `userProfile` — full profile data (always present since this is the primary source)
- `memberships[]` — array of `{ valuRoomId, roomName, role, joinedAt }` (may be empty)
- `inviteCode` — linked invite code info if any (code, isRedeemed, expiresAt)
- `enrollmentCount` — number of active enrollments
- `status` — computed lifecycle state: `"invited"` | `"imported"` | `"active"` | `"no-membership"`

Status logic:
- `active` = has at least one RoomMembership
- `imported` = has UserProfile with no odUserId (never logged in) and no RoomMembership
- `invited` = has InviteCode but no UserProfile
- `no-membership` = has UserProfile with odUserId (logged in before) but no RoomMembership

**Database note:** No schema changes needed. This is a query-level change only.

#### Step 2: Add "Room Memberships" section to ViewMemberModal
**File:** `components/admin/ViewMemberModal.tsx`

Add a new section between "Program" and "Course Enrollments" showing:
```
Room Memberships
  Men's Cohort    Admin     Joined 1/28/2026
  Women's Cohort  Admin     Joined 1/28/2026
```
Or if no memberships: warning icon with "No active room memberships"

Data comes from the new `memberships[]` array in the API response.

#### Step 3: Add status badge column to members table
**File:** `app/admin/members/page.tsx`

- New "Status" column with color-coded badges:
  - `Active` (green) — has RoomMembership
  - `Imported` (gray) — has UserProfile, no membership, no odUserId
  - `No Membership` (red) — has UserProfile + odUserId but no RoomMembership
  - `Invited` (yellow) — has InviteCode only
- New status filter dropdown alongside existing cohort filter

#### Step 4: Add "Repair Memberships" action for orphaned members
**File:** `app/admin/members/page.tsx` + `app/api/members/[memberId]/route.ts`

When a member has a UserProfile with cohort set but no matching RoomMembership:
- Show a warning icon / "Repair" button in the actions column
- Clicking triggers a new `POST /api/members/[memberId]/repair` endpoint that:
  - Reads UserProfile.cohort
  - Creates missing RoomMemberships based on cohort (men/women/all)
  - Creates missing Enrollments for published courses in those rooms
  - Returns the restored state

#### Step 5: Update members table to handle new data shape
**File:** `app/admin/members/page.tsx`

- Update `Member` type to match new API response shape
- Update table columns: add Status, update Cohort to use `memberships[]` for room info
- Update filters to work with new status field
- Update handleEditMember/handleDeleteMember for new ID scheme (UserProfile._id instead of RoomMembership._id)
- Ensure Add Member, Edit Member, CSV Import all still work

### Database / Migration Notes

- **No schema changes** — UserProfile, RoomMembership, InviteCode models unchanged
- **No migration scripts needed** — This is purely a query/API refactor
- **API contract change** — Members API response shape changes (new fields added, primary key shifts from RoomMembership._id to UserProfile._id)
- **Repair endpoint** — New `POST /api/members/[memberId]/repair` creates missing DB records (RoomMembership + Enrollment) based on UserProfile.cohort
- **Production migration:** `scripts/migrate-both-to-all.ts` still needed for the cohort rename (Phase 1)

### Implementation Order

- [x] Step 1: Refactor Members API (UserProfile as primary source)
- [x] Step 2: Add Room Memberships to ViewMemberModal
- [x] Step 3: Add status badge + filter to members table
- [x] Step 4: Add repair endpoint + UI action
- [x] Step 5: Update table data shape + all member operations
- [x] Run tests, build, lint

---

## Phase 3: UI Polish & Responsive Layout

- [x] Added info icon next to status filter dropdown → opens "Member Status Guide" modal
- [x] Expanded info modal to "Filter Guide" covering both Room and Status filters
- [x] Made modal wider (max-w-2xl) to reduce text wrapping
- [x] Responsive layout: separated search/filters from stats cards, stats cards hide icons on mobile
- [x] Reordered sections: Stats Cards → Bulk Import → Search/Filters → Members Table
- [x] Swapped dropdown order: Cohort first, then Status, then info icon
- [x] Fixed ViewMemberModal cohort badge: "Both" → "All Rooms"

---

## Phase 4: Enable Viewing & Editing Imported Members

### Problem

Imported members (added via CSV/invite, not yet logged in) cannot be edited by admins. The edit button is disabled, the EditMemberModal crashes without `odUserId`, and the API only looks up by `odUserId`. Additionally, the ViewMemberModal shows "No active room memberships" for imported members without indicating which rooms they'll join.

### Plan

#### Feature 1: Pending Room Assignments in ViewMemberModal
**File:** `components/admin/ViewMemberModal.tsx`

When an imported member has no room memberships but has a cohort set, show which rooms they'll be assigned to upon invite acceptance:
- Dashed blue border + "(pending invite acceptance)" label
- Cohort → room mapping: `"men"` → Men's Room, `"women"` → Women's Room, `"all"` → both
- If no cohort set either, show warning: "No active room memberships and no cohort assigned"

#### Feature 2a: API PATCH accepts either odUserId or _id
**File:** `app/api/members/[memberId]/route.ts`

- Try `UserProfile.findOne({ odUserId })` first, fall back to `UserProfile.findById()`
- Skip `syncCohortMemberships` for members without odUserId
- Skip RoomMembership role updates for members without odUserId
- `isAdminOfAny` sufficient for permission check on imported members

#### Feature 2b: EditMemberModal passes correct identifier
**File:** `components/admin/EditMemberModal.tsx`

- Change `onSave(member.odUserId!, ...)` → `onSave(member.odUserId || member._id, ...)`
- Update cohort change warning for imported members (no immediate side effects)

#### Feature 2c: Enable edit button for all members
**File:** `app/admin/members/page.tsx`

- Remove `disabled={!hasOdUserId}` from edit button

### Implementation Order

- [x] Step 1: ViewMemberModal — pending room assignments
- [x] Step 2: API PATCH — dual ID lookup + imported member handling
- [x] Step 3: EditMemberModal — identifier fix + cohort warning
- [x] Step 4: Members page — enable edit button
- [x] Run tests, build, lint

---

## Session End Summary

**Ended:** 2026-02-04
**Duration:** Full session (multi-context, ran across context compaction)
**Branch:** `refactor/rename-both-cohort-to-all-throughout-app-and-database`
**All 146 tests passing | Build succeeds | Lint passes**

### Git Summary

- **19 files modified, 3 files added** (0 commits yet — all uncommitted)
- **846 insertions, 480 deletions**

**Modified files:**
- `models/UserProfile.ts` — Cohort enum: `"both"` → `"all"`
- `lib/access-control.ts` — `syncCohortMemberships` bug fix + "all" rename
- `app/api/members/route.ts` — Major refactor: UserProfile-first query
- `app/api/members/[memberId]/route.ts` — Dual ID lookup (odUserId or _id), imported member support
- `app/api/members/[memberId]/enrollments/route.ts` — odUserId-based lookup
- `app/api/members/bulk-import/route.ts` — Zod enum + cohort map key
- `app/api/invites/redeem-personal/route.ts` — "all" condition
- `app/admin/members/page.tsx` — Status column, filters, responsive layout, info modal, repair button, edit enabled for imported
- `app/admin/invites/page.tsx` — Filter labels + badges
- `app/admin/courses/page.tsx` — Badge label
- `app/admin/courses/new/page.tsx` — Dropdown + conditional
- `app/admin/courses/[courseId]/page.tsx` — Dropdown + conditional
- `app/courses/page.tsx` — Badge label
- `app/my-courses/page.tsx` — Badge label
- `components/admin/ViewMemberModal.tsx` — Pending room assignments, "All Rooms" label, status badge
- `components/admin/EditMemberModal.tsx` — odUserId||_id fix, contextual warnings
- `CLAUDE.md` — Documentation updates
- `COURSES_APP_PLAN.md` — Documentation updates

**New files:**
- `app/api/members/[memberId]/repair/route.ts` — Repair endpoint for orphaned members
- `scripts/migrate-both-to-all.ts` — DB migration script
- `.claude/sessions/2026-02-04-1430-rename-both-cohort-to-all-throughout-app-and-database.md`

### Key Accomplishments

**Phase 1: Rename "both" → "all"**
- Renamed cohort value across 15+ files (models, APIs, UI, CSV parsing)
- Created DB migration script
- Backward-compatible CSV parsing (accepts both "both" and "all")

**Phase 2: Unified Members View**
- Refactored Members API from RoomMembership-first to UserProfile-first
- All users visible regardless of membership state (active, imported, no-membership)
- Status badges + status filter on members table
- Repair endpoint for orphaned members (POST /api/members/[memberId]/repair)
- Room Memberships section in ViewMemberModal

**Phase 3: UI Polish & Responsive Layout**
- Filter Guide info modal (covers both Room and Status filters)
- Responsive layout (search/filters separated from stats, mobile-friendly)
- Reordered: Stats → Import → Search/Filters → Table
- Dropdown order: Cohort → Status → Info icon

**Phase 4: Enable Editing Imported Members**
- API PATCH accepts odUserId OR UserProfile._id (dual lookup)
- Edit button enabled for all members (not just active)
- Pending room assignments in ViewMemberModal (dashed blue border)
- Contextual warnings: imported members see "rooms assigned on invite acceptance"
- Merkos sync warning hidden for imported members

### Critical Bugs Found & Fixed

1. **syncCohortMemberships orphaning bug** — Changing cohort could leave user with zero memberships
2. **Member h7nz3s4157bg3t data loss** — Recovered via manual DB script after sync bug
3. **Filter label collision** — "All" filter vs "All" cohort disambiguated

### Production Migration Required

Run `scripts/migrate-both-to-all.ts` on production DB:
```
db.userprofiles.updateMany({ cohort: "both" }, { $set: { cohort: "all" } })
```

### What Wasn't Completed

- Reuven Etzion's Women's Room membership still missing (cohort "all" but only Men's Room membership) — can be fixed with the repair button in the UI
