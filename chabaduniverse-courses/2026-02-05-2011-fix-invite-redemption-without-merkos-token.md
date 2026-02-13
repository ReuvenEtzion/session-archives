# Fix Invite Redemption Without Merkos Token
**Started:** 2026-02-05 20:11

## Session Overview
- **Start Time:** 2026-02-05 20:11
- **Git Branch:** `refactor/fix-invite-redemption-without-merkos-token`
- **Type:** ♻️ refactor

## Goals
- Fix invite redemption flow for users without Merkos token
- Remove email verification requirement (invite code is sufficient auth)
- Add fallback form for generic invites when no UserProfile exists

## Plan

### Problem Statement
Many users are failing to redeem invites because:
1. CDSSO (Merkos silent sign-on) fails frequently
2. Current flow relies on Merkos token to get user's email for verification
3. When no Merkos token, the redemption may fail or create incomplete profiles

### Decisions Made
- ✅ **Invite code is sufficient verification** - no email matching needed
- ✅ **Show form for generic invites** when no UserProfile exists and no Merkos token

### Solution Overview

#### Data Priority (highest to lowest)
1. **Existing UserProfile** → Use as-is, just link `odUserId`
2. **Merkos Token** → Create profile from JWT data
3. **Valu Auth** → Basic fallback (odUserId, displayName)
4. **User Form** → Collect info when nothing else available

#### User Flow

```
User clicks invite link
  ↓
Valu auth loads (provides odUserId)
  ↓
API: Look up UserProfile by invite code
  ├─ Found? → Link odUserId, create membership, redirect to course ✅
  └─ Not found?
      ├─ Has Merkos data? → Create profile from Merkos, proceed ✅
      └─ No Merkos? → Return "needs-info" status
          ↓
      UI shows form: firstName, lastName, email
          ↓
      User submits → API creates profile, proceeds ✅
```

### Implementation Details

#### 1. Update Redeem API Response
**File:** `app/api/invites/redeem-personal/route.ts`

Add new response status for "needs user info":
```typescript
// Current responses: success, error, already-used
// New response:
{
  success: false,
  needsUserInfo: true,
  inviteCode: code,  // Pass back for form submission
  cohort: derivedCohort  // Pre-derived cohort
}
```

Remove email verification requirement - invite code is the auth.

#### 2. Add Form Submission Endpoint
**File:** `app/api/invites/redeem-with-info/route.ts` (new)

```typescript
POST /api/invites/redeem-with-info
Body: {
  code: string;
  firstName: string;
  lastName: string;
  email: string;
}

Flow:
1. Validate Valu JWT (get odUserId)
2. Validate invite code (active, not expired, not maxed)
3. Create UserProfile with form data
4. Create RoomMembership + Enrollment
5. Return success with courseId
```

#### 3. Update Redeem Page UI
**File:** `app/redeem-invite/[code]/page.tsx`

Add new state and form:
```typescript
type RedeemState =
  | { status: "loading" }
  | { status: "auth-required" }
  | { status: "needs-info"; code: string; cohort?: string }  // NEW
  | { status: "success"; courseName: string; courseId: string }
  | { status: "already-used" }
  | { status: "error"; message: string }

// When status === "needs-info", show form with:
// - firstName (required)
// - lastName (required)
// - email (required)
// - Submit button → POST /api/invites/redeem-with-info
```

#### 4. Update General Redeem (InviteRequiredDialog)
**File:** `components/access/InviteRequiredDialog.tsx`

Similar pattern - if API returns `needsUserInfo: true`, show inline form.

#### 5. Simplify redeemInviteCode Helper
**File:** `lib/access-control.ts`

- Remove email verification logic
- Accept optional `userData` for form submissions
- Three-tier UserProfile lookup stays the same

### Files to Modify

| File | Action | Changes |
|------|--------|---------|
| `app/api/invites/redeem-personal/route.ts` | Modify | Remove email verification, add `needsUserInfo` response |
| `app/api/invites/redeem/route.ts` | Modify | Same: remove email verification, add `needsUserInfo` |
| `app/api/invites/redeem-with-info/route.ts` | Create | New endpoint for form submission |
| `app/redeem-invite/[code]/page.tsx` | Modify | Add "needs-info" state with form UI |
| `components/access/InviteRequiredDialog.tsx` | Modify | Add inline form when `needsUserInfo` |
| `lib/access-control.ts` | Modify | Remove email verification from `redeemInviteCode()` |

### Verification Plan

1. **Personal invite (CSV import)**
   - Import user via CSV → creates UserProfile + InviteCode
   - User clicks invite link (without Merkos session)
   - Should auto-redeem using existing profile ✅

2. **Generic invite (no profile, no Merkos)**
   - Admin creates generic invite code
   - User clicks link (no Merkos session)
   - Should see form, fill out, submit
   - Profile created, membership created ✅

3. **With Merkos token (existing flow)**
   - Should still work as before
   - Merkos data used if no existing UserProfile

4. **Edge cases**
   - Expired invite → error message
   - Already used (maxUses) → "already-used" state
   - Invalid code → error message

## Progress
- Implemented `needsUserInfo` response pattern across redeem APIs
- Created new `redeem-with-info` endpoint for form submissions
- Added simplified form UI (greeting + email + phone) to both redeem page and dialog
- Implemented `emailVerified` field tracking (true from Merkos, false from form)
- Fixed field priority in sync-profile (displayName from Valu, firstName/lastName from Merkos)
- Fixed Mongoose document tracking issue with `findByIdAndUpdate` + `$set`
- Completed all 9 QA test scenarios

---

## Session End Summary
**Ended:** 2026-02-06 ~06:30
**Duration:** ~10 hours (with breaks)

### Git Summary
**Total files changed:** 16 modified + 6 new = 22 files
**Lines changed:** +891 / -175

**Modified files:**
- `app/api/auth/sync-profile/route.ts` - Field priority fix, force param, Mongoose $set fix
- `app/api/invites/redeem-personal/route.ts` - needsUserInfo response, profileNeedsEmail check
- `app/api/invites/redeem/route.ts` - needsUserInfo response handling
- `app/redeem-invite/[code]/page.tsx` - Simplified form UI (greeting + email + phone)
- `components/access/InviteRequiredDialog.tsx` - Simplified form UI
- `contexts/ValuAuthContext.tsx` - Two sessionStorage keys, force sync when Merkos email
- `models/UserProfile.ts` - Added emailVerified field
- `lib/access-control.ts` - profileNeedsEmail check, userData param for redeemInviteCode
- `hooks/useMerkosToken.ts` - Removed verbose logging
- `components/auth/MerkosLoginBanner.tsx` - Temporarily hidden (returns null)
- `__tests__/api/redeem-personal.test.ts` - Updated tests
- `app/admin/analytics/page.tsx` - Minor fixes
- `app/admin/members/page.tsx` - Minor fixes
- `app/api/analytics/route.ts` - Minor fixes
- `app/api/members/route.ts` - Minor fixes

**New files:**
- `app/api/invites/redeem-with-info/route.ts` - Form submission endpoint
- `docs/QA_CHECKLIST_INVITE_REDEMPTION.md` - Testing checklist
- `scripts/delete-user.ts` - Utility to delete test users

**Commits made this session:** 0 (uncommitted changes)

### QA Testing Summary
**All 9 scenarios passed:**
1. ✅ Imported Member with Merkos Token (Different Email)
2. ✅ Imported Member without Merkos Token
3. ✅ Generic Invite with Complete Merkos Data
4. ✅ Generic Invite without Merkos Token (Main Fix)
5. ✅ Abandoned Form Submission (Retry)
6. ✅ Profile Re-Sync with Merkos Token
7. ✅ InviteRequiredDialog Flow
8. ✅ Form Validation
9. ✅ Error Cases (expired, already-used, invalid)

### Key Accomplishments
1. **Invite code is now sufficient verification** - removed email matching requirement
2. **Simplified form** collects only email (required) + phone (optional) - name from Valu JWT
3. **emailVerified tracking** - true when email from Merkos SSO, false when from form
4. **Force sync bypass** - 24-hour throttle bypassed when Merkos email present
5. **Race condition fix** - profileNeedsEmail check handles sync-profile/redeem timing

### Problems Encountered and Solutions

1. **displayName required error on profile creation**
   - Cause: redeem-with-info wasn't constructing displayName
   - Solution: Construct from Valu JWT's firstName/lastName or fallback to email

2. **24-hour throttle blocking re-sync**
   - Cause: lastSyncedAt within 24 hours prevented Merkos email sync
   - Solution: Added `force: true` parameter when Merkos email present

3. **emailVerified not persisting**
   - Cause: Mongoose document tracking didn't detect new field on existing docs
   - Solution: Used `findByIdAndUpdate` with `$set` in sync-profile, `markModified()` in redeem-with-info

4. **Field priority confusion**
   - Cause: Valu provides displayName but not firstName/lastName
   - Solution: displayName always from Valu, firstName/lastName from Merkos

### Field Priority (Final)
| Field | Source | Rationale |
|-------|--------|-----------|
| displayName | Valu only | Valu is source of truth |
| firstName/lastName | Merkos → JWT | Valu only has displayName |
| email | Valu → Merkos → JWT | Valu first if available |
| emailVerified | true only if from Merkos | Merkos email is SSO-verified |
| profileImage | Valu only | Valu is source of truth |

### What Wasn't Completed
- N/A - All planned features implemented and tested

### Tips for Future Developers
1. **Mongoose field tracking** - When adding new fields to existing documents, use `findByIdAndUpdate` with `$set` or `markModified()` to ensure persistence
2. **sessionStorage sync flags** - Use separate keys for basic sync vs Merkos-enhanced sync to allow re-sync when better data becomes available
3. **Test user cleanup** - Use `npx tsx scripts/delete-user.ts <odUserId>` to clean test data
4. **emailVerified field** - Always check this when displaying email verification status in UI

