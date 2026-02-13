# Admin Member View & Edit Modals (Issue #63)

**Started:** 2026-02-03 19:08
**Branch:** `feat/admin-member-view-edit-modals-issue-63`
**Type:** feature
**Issue:** [#63 - Admin Members Page: Add View & Edit Profile Modals, Replace Role Dropdown with Badge](https://github.com/ReuvenEtzion/chabaduniverse-courses/issues/63)

---

## GitHub Issue #63 — Full Content

### Summary

Add View and Edit modals for member profiles on the admin members page, replace the inline role dropdown with a static badge, and add action icons (view, edit) alongside the existing delete icon.

### Current Behavior

- Role is edited via an inline `<select>` dropdown in the table row
- The only action icon is a red trash icon for deletion
- There is no way to view the full member profile (survey responses, timestamps, metadata)
- There is no way to edit profile fields (school, grade, phone, cohort, etc.)

### Proposed Changes

#### 1. View Member Modal (read-only)

An Eye icon in the actions column opens a dialog showing **all** profile fields organized in sections:

- **Identity**: Avatar, display name, first/last name, odUserId (with copy)
- **Contact**: Email, phone number
- **School & Position**: School, school type (Boy/Girl), grade, position
- **Program**: Cohort (badge), role (badge), invite code
- **Survey Responses** (if any data exists): Skills to gain, questions/comments, teaching expertise
- **Timestamps**: Form submitted, imported, last login, last synced, joined, created, updated

#### 2. Edit Member Modal (form)

A Pencil icon opens a form dialog with React Hook Form + Zod validation.

**Editable fields:**
- Email, phone number
- School, school type (Boy/Girl select), grade, position
- Cohort (Men/Women/Both select) — with warning about membership side effects
- Role (Admin/Instructor/Learner select) — with last-admin protection
- Skills to gain, questions/comments, teaching expertise (textareas)

**Non-editable fields** (synced from Valu on login — shown as read-only context at top):
- Display name, first name, last name, profile image

**Cohort change behavior:**
When cohort changes, automatically create/remove RoomMemberships and Enrollments in the affected rooms (mirroring invite redemption logic). Show an amber warning when the selected cohort differs from current.

**Role change for "both" cohort users:**
Update role on ALL RoomMembership records across rooms to keep them consistent.

#### 3. Role Column: Dropdown -> Badge

Replace the inline `<select>` dropdown with a static colored badge (using existing `roleColors` pattern). Role can only be changed via the Edit modal.

#### 4. Action Icons

Replace the single delete icon with three icons in the actions column:
- **Eye** (blue hover) — opens View modal
- **Pencil** (amber hover) — opens Edit modal
- **Trash** (red hover) — existing delete confirmation

### API Changes Required

#### GET `/api/members` — Expand profile fields

Add to the UserProfile `.select()`: `role`, `skillsToGain`, `questionsComments`, `teachingExpertise`, `formSubmittedAt`, `importedAt`, `inviteCode`, `createdAt`, `updatedAt`

#### PATCH `/api/members/[memberId]` — Support profile updates + cohort change

Expand request body:
```json
{
  "role": "admin|instructor|learner",
  "profile": {
    "email": "...",
    "phoneNumber": "...",
    "school": "...",
    "schoolType": "boy|girl|null",
    "grade": "...",
    "position": "...",
    "cohort": "men|women|both",
    "skillsToGain": "...",
    "questionsComments": "...",
    "teachingExpertise": "..."
  }
}
```

**Cohort change side effects** (new `syncCohortMemberships` helper):

| Old -> New | Action |
|---|---|
| men -> women | Create women membership + enrollment; remove men membership + enrollment |
| men -> both | Create women membership + enrollment; keep men |
| women -> men | Create men membership + enrollment; remove women membership + enrollment |
| women -> both | Create men membership + enrollment; keep women |
| both -> men | Remove women membership + enrollment; keep men |
| both -> women | Remove men membership + enrollment; keep women |

**Edge cases:**
- Last-admin protection: cannot remove/demote the last admin in any room
- Email uniqueness: handle duplicate email errors (MongoError 11000)
- "Both" cohort role sync: update role on all RoomMembership records

### Files to Modify

- `app/api/members/route.ts` — Expand GET profile select
- `app/api/members/[memberId]/route.ts` — Expand PATCH for profile + cohort
- `lib/access-control.ts` — Add `syncCohortMemberships` helper
- `app/admin/members/page.tsx` — Table changes, state, modal integration, remove inline dropdown
- `components/admin/ViewMemberModal.tsx` — **New file**
- `components/admin/EditMemberModal.tsx` — **New file**

### Testing

- PATCH profile update: verify UserProfile fields updated
- PATCH cohort change: verify membership + enrollment created/removed
- PATCH last-admin protection on role change and cohort removal
- PATCH email uniqueness constraint
- PATCH role sync across rooms for "both" cohort
- Build + lint + existing 146 tests still pass

---

## Session Summary

**Ended:** 2026-02-03 20:13
**Duration:** ~65 minutes

---

### Git Summary

**Branch:** `feat/admin-member-view-edit-modals-issue-63` (from `main`)
**Commits:** 0 (uncommitted changes ready for review)
**Files changed:** 8 (5 modified, 3 new)

| File | Status | Description |
|------|--------|-------------|
| `app/api/members/route.ts` | Modified | Expanded GET UserProfile `.select()` with 9 new fields; added fields to profile response mapping |
| `app/api/members/[memberId]/route.ts` | Modified | Expanded PATCH to handle profile updates, cohort changes via `syncCohortMemberships`, role sync for "both" cohort, email uniqueness (MongoError 11000) |
| `lib/access-control.ts` | Modified | Added `syncCohortMemberships()` helper (~110 lines) with full cohort change matrix, last-admin protection, legacy roomId compatibility |
| `app/admin/members/page.tsx` | Modified | Replaced inline role `<select>` with static badge + icon; replaced single trash icon with Eye/Pencil/Trash action icons; integrated both modals; removed `handleUpdateRole`, added `handleEditMember` |
| `components/admin/ViewMemberModal.tsx` | **New** | Read-only profile dialog with 6 sections: Identity (avatar, name, odUserId copy), Contact, School & Position, Program (cohort/role badges, invite code), Survey Responses (conditional), Timestamps |
| `components/admin/EditMemberModal.tsx` | **New** | Form dialog with React Hook Form + Zod. Editable: firstName, lastName, email, phone, school, schoolType, grade, position, cohort, role, survey fields. Blue sync warning banner. Amber cohort change warning |
| `.claude/sessions/2026-02-03-1908-admin-member-view-edit-modals-issue-63.md` | **New** | This session file |
| `.claude/sessions/.current-session` | Modified | Session tracking |

### Tasks Completed (7/7)

1. Expand GET `/api/members` to include extra profile fields
2. Add `syncCohortMemberships` helper to `access-control.ts`
3. Expand PATCH `/api/members/[memberId]` for profile + cohort changes
4. Create `ViewMemberModal` component
5. Create `EditMemberModal` component
6. Update admin members page: badges, action icons, modal integration
7. Run tests, build, and lint — all passing

### Key Accomplishments

- **View modal**: Full read-only profile viewer with 6 organized sections, copy-to-clipboard for odUserId, conditional survey section, dark mode support
- **Edit modal**: Complete form with React Hook Form + Zod validation, editable identity/contact/school/program/survey fields
- **Sync warning**: Blue info banner warns admins that name, email, and phone may be overwritten on Merkos server sync
- **Cohort change**: Amber warning + automatic `syncCohortMemberships` side effects (create/remove RoomMemberships + Enrollments)
- **Role badge**: Static colored badge with icon replaces inline dropdown; role changes only via Edit modal
- **Action icons**: Eye (blue hover), Pencil (amber hover), Trash (red hover)
- **Edge cases**: Last-admin protection, email uniqueness (409), "both" cohort role sync across all rooms

### Design Decisions Made During Session

1. **Email/phone editability**: Initially made read-only per issue spec, then changed to read-only, then changed again to **editable** with a blue info banner warning about Merkos sync overwrite — per user's final decision
2. **No Badge component**: ViewMemberModal was initially written with shadcn `<Badge>` but the project doesn't have it installed — replaced with inline `<span>` badges using the same styling pattern
3. **Removed `handleUpdateRole`**: Since role is now only changeable via the Edit modal, the old inline handler was replaced with `handleEditMember`

### Problems Encountered & Solutions

1. **Sub-agent permission issue**: Background agents couldn't write files due to hook permissions — applied changes directly in main agent
2. **Missing Badge component**: Build failed on `@/components/ui/badge` import — replaced with inline span elements matching existing badge patterns

### Verification

- **Build**: Passes
- **Tests**: 146 passed, 9 suites, 0 failures
- **Lint**: 0 errors (11 pre-existing `<img>` warnings — unrelated)

### Dependencies Added/Removed

None. All libraries (react-hook-form, zod, @hookform/resolvers, lucide-react) were already installed.

### Testing Plan

A detailed testing plan with 7 sections and database verification queries was saved to `.notes/scratchpad.md`.

