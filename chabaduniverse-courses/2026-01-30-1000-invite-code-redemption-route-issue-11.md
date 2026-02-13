# Invite Code Redemption Route (Issue #11)

**Started:** 2026-01-30 10:00

## Session Overview

- **Start Time:** 2026-01-30 10:00
- **Git Branch:** `feat/invite-code-redemption-route-issue-11`
- **Base Branch:** `origin/dev`
- **Session Type:** feat
- **Issue:** #11 - P0: Invite Code Redemption Route (/redeem-invite/[code])
- **Priority:** P0 (Must have before Tuesday Feb 4 launch)
- **Depends on:** Issue #9 (CSV Import - completed), Issue #10 (Smart Routing - completed)

## Context

Build a dedicated `/redeem-invite/[code]` page route that handles email-verified invite code redemption. When a user clicks their personalized invite URL, this route verifies their identity, redeems the code, creates RoomMembership + Enrollment, and redirects them to their course.

The app runs inside a Valu Social iframe. The parent app does NOT pass query strings to the iframe, so `?invite=XXXX` won't work. Instead, we use a dedicated route: `/redeem-invite/[code]`.

**Full invite URL pattern:**
```
{NEXT_PUBLIC_CHABAD_UNIVERSE_URL}/{NEXT_PUBLIC_VALU_SOCIAL_APP_ID}/redeem-invite/{CODE}
```
Example: `https://chabaduniverse.com/chinuch-ai-fellowship/redeem-invite/A1B2C3D4E5F6G7H8`

**Invite codes are email-bound:** Each code is tied to a specific email in the InviteCode model. The authenticated user's email (from JWT) must match the code's email for redemption to succeed.

**End-to-end flow:**
1. Admin imports CSV (Issue #9) -> generates one-time invite codes per user
2. Admin emails each user their personalized invite URL
3. User clicks URL -> ChabadUniverse parent opens -> loads iframe at `/redeem-invite/[code]`
4. **This route:** Verifies auth -> verifies email match -> redeems -> creates membership + enrollment -> redirects to course

## Goals

1. Create `app/redeem-invite/[code]/page.tsx` client page with all UI states
2. Create `POST /api/invites/redeem-personal` API route (separate from existing `/api/invites/redeem`)
3. Add `MEN_ROOM_VALU_ID` and `WOMEN_ROOM_VALU_ID` to `.env.example`
4. Write unit tests for the redeem-personal API
5. All tests pass, build succeeds, lint clean

## Implementation Requirements

### 1. Create Redemption Page (`app/redeem-invite/[code]/page.tsx`)

Client-side page that:
- Uses `use(params)` for Next.js 16 async params
- Checks auth status via `useAuth()`
- Calls redemption API via `useApi()`
- Shows appropriate UI for each state:
  - **Loading:** Spinner + "Verifying your invitation..."
  - **Auth required:** "Please sign in to continue"
  - **Success:** "Welcome! Redirecting to your course..." with auto-redirect after 2s
  - **Email mismatch:** "This invite link was sent to a different email address..."
  - **Already redeemed:** "This invite has already been used." + link to /courses
  - **Invalid/expired:** "This invite link is invalid or has expired."
  - **Error:** Generic error + "Contact support"

### 2. Create Personal Redemption API (`app/api/invites/redeem-personal/route.ts`)

**`POST /api/invites/redeem-personal`** — separate from existing `/api/invites/redeem`

Steps:
1. Validate JWT -> get user's odUserId and email
2. Find invite code (`InviteCode.findOne({ code, isActive: true })`)
3. Check if already used (maxUses: 1, usedCount >= maxUses)
4. Check expiry
5. Verify email match (case-insensitive `.toLowerCase()`)
6. Find UserProfile linked to invite
7. Link odUserId to UserProfile if not already linked
8. Determine room/course from UserProfile.cohort ("men"/"women" -> env var room ID)
9. Create RoomMembership (upsert - idempotent)
10. Create Enrollment (upsert - idempotent)
11. Increment InviteCode.usedCount
12. Return `{ success: true, courseId, courseName }`

### 3. Environment Variables

Add to `.env.example`:
```
MEN_ROOM_VALU_ID=<valu-room-id-for-men>
WOMEN_ROOM_VALU_ID=<valu-room-id-for-women>
```

### 4. Tests

Write unit tests for the redeem-personal API covering:
- Success case (email match, valid code)
- Email mismatch (403)
- Already used code (400)
- Invalid/expired code (400)
- Unauthenticated request (401)

## Critical Constraints

- **Iframe environment:** Query params DON'T work. This MUST be a page route.
- **Email comparison:** MUST be case-insensitive (`.toLowerCase()`)
- **RoomMembership.roomId:** Is ObjectId (PrivateRoom._id), NOT the string valuRoomId
- **Idempotent:** Use `findOneAndUpdate` with `upsert: true` for membership + enrollment
- **Don't break existing** `/api/invites/redeem` endpoint
- **Next.js 16 params:** Use `use(params)` for async params pattern
- **Use existing hooks:** `useAuth()` and `useApi()` from existing contexts

## Key Files to Read

| File | Why |
|------|-----|
| `CLAUDE.md` | Full project context |
| `models/InviteCode.ts` | Invite code model (has `email` + `userProfileId` from Issue #9) |
| `models/UserProfile.ts` | User profile model (from Issue #9) |
| `models/RoomMembership.ts` | Membership model — `roomId` is ObjectId ref PrivateRoom |
| `models/Enrollment.ts` | Enrollment model — `courseId` is ObjectId |
| `models/Course.ts` | Course model — `roomId` is a STRING (Valu room ID), has `isOngoing` |
| `models/PrivateRoom.ts` | Room model — `valuRoomId` string, `_id` ObjectId |
| `app/api/invites/redeem/route.ts` | Existing redemption API (DON'T modify — create new route) |
| `lib/auth-utils.ts` | `validateRequest()`, `AuthUser` with `odUserId`, `email` |
| `contexts/ValuAuthContext.tsx` | Auth context — `useAuth()` hook |
| `hooks/useApi.ts` | Authenticated API client |
| `.env.example` | Environment variable patterns |

## Acceptance Criteria

- [ ] `/redeem-invite/[code]` page route created and renders correctly
- [ ] Page shows appropriate UI for each state: loading, auth-required, success, email-mismatch, error, already-used
- [ ] `POST /api/invites/redeem-personal` verifies JWT email matches invite code email
- [ ] Email comparison is case-insensitive
- [ ] On success: RoomMembership created for correct room
- [ ] On success: Enrollment created for correct course
- [ ] On success: InviteCode.usedCount incremented
- [ ] On success: UserProfile.odUserId linked if not already set
- [ ] Duplicate redemption prevented (usedCount >= maxUses)
- [ ] Auto-redirect to `/courses/{courseId}/learn` after success (2s delay)
- [ ] Email mismatch shows clear error with guidance to use correct account
- [ ] Already-used code shows clear message
- [ ] Environment variables added to `.env.example` for room mapping
- [ ] All existing tests pass (`npm test`)
- [ ] Build succeeds (`npm run build`)
- [ ] Lint passes (`npm run lint`)
- [ ] New unit tests for: redeem-personal API (success, email mismatch, already used, invalid code)

## Workflow Instructions

**Ralph-Loop with Subagents:** This session uses the `/ralph-loop` workflow to drive implementation via specialized subagents:

- **nextjs-api-builder** - For creating `app/api/invites/redeem-personal/route.ts`
- **ui-component-designer** - For the redemption page UI and state management
- **test-writer** - For writing tests after implementation
- **Explore** - For reading and understanding existing code before changes

**Important:** When all acceptance criteria are met, do NOT commit or `/save`. The user will test manually, then end the session and push when ready.

## Progress

### Completed
- [x] Created `app/redeem-invite/[code]/page.tsx` - Client page with 6 UI states (loading, auth-required, success, email-mismatch, already-used, error)
- [x] Created `app/api/invites/redeem-personal/route.ts` - 12-step redemption API (validate JWT, find invite, verify email, link UserProfile, create RoomMembership + Enrollment, increment usedCount)
- [x] Updated `.env.example` with `MEN_ROOM_VALU_ID` and `WOMEN_ROOM_VALU_ID`
- [x] Updated `.env.local` with actual room Valu IDs
- [x] Created `__tests__/api/redeem-personal.test.ts` - 28 unit tests
- [x] Fixed TypeScript errors in tests (added missing `roles` property to mock AuthUser objects)
- [x] All 102 tests passing, build succeeds, lint clean (0 errors)
- [x] Provided manual testing checklist

### Update - 2026-01-30 12:00 PM

**Summary**: Completed UserProfile invite code linking, removed email guard, unified redemption logic, overhauled admin invites page, updated admin members results table. Now planning dual-cohort support across all admin pages.

**Git Changes** (uncommitted):
- Modified: `models/UserProfile.ts` - Added `inviteCode` field (sparse unique, uppercase)
- Modified: `app/api/members/bulk-import/route.ts` - Store inviteCode on UserProfile after import + backfill
- Modified: `lib/access-control.ts` - Added UserProfile linking + Enrollment to `redeemInviteCode()`
- Modified: `app/api/invites/redeem/route.ts` - Pass `user.email` to redeemInviteCode
- Modified: `app/api/invites/route.ts` - Populate UserProfile data on invite GET
- Modified: `app/admin/invites/page.tsx` - Full rewrite: table layout, search, status/cohort filters, sortable columns, pagination, copy code/link buttons
- Modified: `app/admin/members/page.tsx` - Replace Invite URL column with invite code + copy code/link buttons
- Modified: `CLAUDE.md` - Updated UserProfile data model reference
- Modified: `__tests__/api/bulk-import.test.ts` - Added inviteCode storage tests
- Added: `__tests__/api/redeem-personal.test.ts` - 26 tests for redemption API
- Added: `app/api/invites/redeem-personal/` - Personal redemption API route
- Added: `app/redeem-invite/` - Client redemption page
- Added: `docs/sample-import-data.csv` - 20-row sample CSV for testing
- Branch: `feat/invite-code-redemption-route-issue-11` (base commit: c145e2b)

**Test Status**: 104 tests passing, build succeeds, lint clean (0 errors)

**Key Decisions**:
- Removed email verification guard — invite code itself is proof of identity; email is last-resort fallback
- Three-tier UserProfile lookup: inviteCode field → userProfileId → email
- Unified both redemption paths (URL-based and manual entry) with same UserProfile linking + Enrollment logic

**Completed Since Last Update**:
- [x] Added `inviteCode` field to UserProfile model
- [x] Store invite code on UserProfile during bulk import + backfill on skip
- [x] Three-tier UserProfile lookup in redeem-personal route
- [x] Removed email guard from redemption (user feedback: email is fallback only)
- [x] Added UserProfile linking + Enrollment to existing `/api/invites/redeem` route
- [x] Overhauled `/admin/invites` page (search, filters, sort, pagination, user data)
- [x] Updated `/admin/members` results table (invite code + copy buttons)
- [x] Created sample CSV file for import testing

### Update - 2026-01-30 1:30 PM

**Summary**: Implemented dual-cohort support across all admin pages. Added UserProfile data to members API and table. Fixed role validation bug.

**Git Changes** (uncommitted, on top of previous):
- Modified: `app/api/members/route.ts` - Support `roomIds` param, populate UserProfile data per member
- Modified: `app/api/invites/route.ts` - Support `roomIds` param for multi-room invite listing
- Modified: `app/api/analytics/route.ts` - Support `roomIds` param, aggregate stats across rooms
- Modified: `app/api/members/[memberId]/route.ts` - Fixed role validation: `"member"` -> `"learner"`
- Modified: `app/admin/page.tsx` - Dashboard fetches analytics from both rooms
- Modified: `app/admin/members/page.tsx` - Table layout with profile data (name, email, school, grade), cohort filter, cohort selector in add-member dialog
- Modified: `app/admin/invites/page.tsx` - Fetches both rooms, cohort selector in create-invite dialog
- Modified: `app/admin/analytics/page.tsx` - Fetches analytics from both rooms
- Modified: `app/admin/courses/new/page.tsx` - Cohort selector for new course creation
- Branch: `feat/invite-code-redemption-route-issue-11` (base commit: c145e2b)

**Test Status**: 104 tests passing, build succeeds, lint clean (0 errors)

**Bugs Fixed**:
- `app/api/members/[memberId]/route.ts` line 44: Role validation accepted `"member"` but the enum is `"learner"`. Changing an Instructor to Learner returned "Invalid role" error.

**Completed Since Last Update**:
- [x] API: Members GET supports `roomIds` (comma-separated), populates UserProfile per member
- [x] API: Invites GET supports `roomIds` (comma-separated)
- [x] API: Analytics GET supports `roomIds`, aggregates across rooms
- [x] Admin Dashboard: Fetches stats from both cohort rooms
- [x] Members page: Rich table with name, email, school, grade, cohort badge, role selector, joined date
- [x] Members page: Search matches name, email, school, phone, user ID
- [x] Members page: Cohort filter (All/Men/Women)
- [x] Members page: Cohort selector in Add Member dialog
- [x] Invites page: Fetches from both rooms, cohort selector in Create Invite dialog
- [x] Analytics page: Fetches from both rooms
- [x] New Course page: Cohort selector for room assignment
- [x] Fixed role validation bug (member -> learner)

---

## Session End - 2026-01-30 ~2:00 PM

**Duration:** ~4 hours (10:00 AM - 2:00 PM)

### Final Git Status

**Branch:** `feat/invite-code-redemption-route-issue-11` (no commits yet, all changes uncommitted)
**Base commit:** `c145e2b` (Merge PR #15 - Smart Routing Issue #10)

**18 modified files, 5 new files/directories** (+996 lines, -305 lines):

| Change | File | Description |
|--------|------|-------------|
| Modified | `.env.example` | Added `MEN_ROOM_VALU_ID`, `WOMEN_ROOM_VALU_ID` |
| Modified | `.gitignore` | Updated ignore patterns |
| Modified | `CLAUDE.md` | Updated UserProfile data model reference |
| Modified | `models/UserProfile.ts` | Added `inviteCode` field (sparse unique, uppercase) |
| Modified | `lib/access-control.ts` | Added UserProfile linking + Enrollment to `redeemInviteCode()`, three-tier lookup |
| Modified | `app/api/members/route.ts` | Multi-room `roomIds` support, UserProfile population per member |
| Modified | `app/api/members/[memberId]/route.ts` | Fixed role validation bug (`"member"` -> `"learner"`) |
| Modified | `app/api/members/bulk-import/route.ts` | Store inviteCode on UserProfile during import |
| Modified | `app/api/invites/route.ts` | Multi-room `roomIds` support, UserProfile population on invites |
| Modified | `app/api/invites/redeem/route.ts` | Pass `user.email` to redeemInviteCode |
| Modified | `app/api/analytics/route.ts` | Multi-room `roomIds` support, aggregate across rooms |
| Modified | `app/admin/page.tsx` | Dashboard fetches from both cohort rooms |
| Modified | `app/admin/members/page.tsx` | Rich table (name, email, school, grade, cohort, role), filters, cohort selector |
| Modified | `app/admin/invites/page.tsx` | Overhauled: table, search, filters, sort, pagination, cohort selector |
| Modified | `app/admin/analytics/page.tsx` | Fetches from both rooms |
| Modified | `app/admin/courses/new/page.tsx` | Cohort selector for room assignment |
| Modified | `__tests__/api/bulk-import.test.ts` | Added inviteCode storage tests |
| Added | `app/redeem-invite/[code]/page.tsx` | Invite redemption page with 6 UI states |
| Added | `app/api/invites/redeem-personal/route.ts` | Personal redemption API (12-step flow) |
| Added | `__tests__/api/redeem-personal.test.ts` | 28 unit tests for redemption API |
| Added | `docs/sample-import-data.csv` | 20-row sample CSV for import testing |
| Added | `.claude/sessions/2026-01-30-1000-...` | Session log |

### Final Test Status

- **104 tests passing** (7 test suites)
- **Build succeeds**
- **Lint clean** (0 errors, 11 pre-existing warnings)

### Key Accomplishments

1. **Invite Code Redemption Route (Issue #11)**
   - `/redeem-invite/[code]` page with loading, auth-required, success, email-mismatch, already-used, and error states
   - `POST /api/invites/redeem-personal` API with full validation pipeline
   - Three-tier UserProfile lookup: inviteCode -> userProfileId -> email
   - Auto-redirect to course after successful redemption

2. **UserProfile Invite Code Linking**
   - Added `inviteCode` field to UserProfile model
   - Bulk import stores invite code on UserProfile for direct lookup
   - Removed email verification guard (invite code is proof of identity)
   - Unified both redemption paths with same UserProfile linking logic

3. **Admin Invites Page Overhaul**
   - Table layout with search, status/cohort filters, sortable columns
   - Pagination, copy code/link buttons, UserProfile data display

4. **Dual-Cohort Support Across All Admin Pages**
   - API routes (members, invites, analytics) support `roomIds` (comma-separated)
   - Admin Dashboard, Members, Invites, Analytics, New Course all fetch from both rooms
   - Members page: rich table with profile data, cohort badges and filter
   - Add Member / Create Invite / New Course dialogs have cohort selectors

5. **Members Page Profile Data**
   - Members API populates UserProfile (name, email, school, grade, phone) per member
   - Table shows full profile info with search across all fields

### Bugs Fixed

- **Role validation bug**: `app/api/members/[memberId]/route.ts` validated against `"member"` but the enum is `"learner"`. Changing Instructor to Learner role failed with "Invalid role" error.

### Key Architectural Decisions

- **No email guard on redemption** - invite code itself is sufficient proof of identity; email is fallback only
- **Three-tier UserProfile lookup** - inviteCode field -> userProfileId -> email (most specific to least)
- **`roomIds` pattern** - API routes accept comma-separated room IDs for multi-room queries while remaining backward-compatible with single `roomId`
- **Profile population server-side** - Members API joins UserProfile data rather than requiring separate client requests

### Configuration Changes

- Added `MEN_ROOM_VALU_ID` and `WOMEN_ROOM_VALU_ID` to `.env.example`

### Tips for Future Developers

- The `roomId` field on Course model is a **string** (Valu room ID), while `roomId` on RoomMembership is an **ObjectId** (PrivateRoom._id). Easy to mix up.
- The `isRoomAdmin()` check in access-control.ts takes a `valuRoomId` string, not an ObjectId.
- For multi-room queries, admin access is verified for at least one room (not all).
- UserProfile.inviteCode is sparse unique - only set during bulk import, not for manually created invite codes.

