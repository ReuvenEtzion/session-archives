# fix-invite-redemption-default-cohort
**Started:** 2026-02-05 13:41

## Session Overview
- **Start Time:** 2026-02-05 13:41
- **Git Branch:** `fix/fix-invite-redemption-default-cohort`
- **Session Type:** fix (Bug fix)
- **GitHub Issue:** #82

---

## GitHub Issue #82: Fix: Set Default Cohort on Invite Redemption

### Problem
Users who join via admin-created invites (not bulk CSV import) end up with `cohort: null` in their UserProfile. This causes the cohort badge to not display in the admin members table.

**Root Cause:** The `/api/invites/redeem-personal` endpoint:
1. Does NOT create a UserProfile if one doesn't exist
2. Does NOT set/update the `cohort` field on the UserProfile

### Solution
Update the invite redemption flow to ensure every user gets a cohort value set on their UserProfile.

### Cohort Resolution Order
1. `inviteCode.cohort` - If the invite has a cohort specified, use it
2. Derive from room - If invite is for men's room → "men", women's room → "women"
3. Default to "men" - Fallback

### Files to Modify

#### `/app/api/invites/redeem-personal/route.ts`

**After line 103** (after PrivateRoom lookup), add logic to:

1. **Determine the cohort value:**
```typescript
// Derive cohort: inviteCode.cohort → room-based → default "men"
const menRoomValuId = process.env.MEN_ROOM_VALU_ID;
const womenRoomValuId = process.env.WOMEN_ROOM_VALU_ID;

let derivedCohort: "men" | "women" | "all" = "men"; // default
if (inviteCode.cohort) {
  derivedCohort = inviteCode.cohort;
} else if (privateRoom.valuRoomId === womenRoomValuId) {
  derivedCohort = "women";
} else if (privateRoom.valuRoomId === menRoomValuId) {
  derivedCohort = "men";
}
```

2. **Create UserProfile if doesn't exist:**
```typescript
if (!userProfile) {
  userProfile = await UserProfile.create({
    odUserId,
    email: userEmail?.toLowerCase(),
    displayName: user.displayName || userEmail || "User",
    cohort: derivedCohort,
    role: inviteCode.role || "learner",
    lastLoginAt: new Date(),
  });
}
```

3. **Set cohort if UserProfile exists but cohort is null:**
```typescript
if (userProfile && !userProfile.cohort) {
  userProfile.cohort = derivedCohort;
  await userProfile.save();
}
```

### Implementation Location
Insert this logic between:
- **After:** Line 115 (course not found check)
- **Before:** Line 117 (RoomMembership creation)

### Verification

1. **Manual Test:**
   - Create a new invite code via admin panel (without specifying cohort)
   - Log in as a new user who has never been in the system
   - Redeem the invite code
   - Check admin members table - user should show "Men" cohort badge

2. **Run Tests:**
   ```bash
   npm test
   npm run build
   npm run lint
   ```

### Environment Variables Used
- `MEN_ROOM_VALU_ID` - Valu room ID for men's cohort
- `WOMEN_ROOM_VALU_ID` - Valu room ID for women's cohort

---

## Goals
- [x] Implement cohort derivation logic in `/api/invites/redeem-personal`
- [x] Create UserProfile if it doesn't exist during invite redemption
- [x] Set cohort on existing UserProfile if cohort is null
- [x] Ensure all tests pass
- [x] Verify build succeeds

---

## Progress

### Session Started
- Created branch `fix/fix-invite-redemption-default-cohort`
- Reviewed GitHub Issue #82 requirements

### Implementation Complete
**Files Modified:**
1. `app/api/invites/redeem-personal/route.ts`
   - Added cohort derivation logic (lines 117-128)
   - Create UserProfile if doesn't exist (lines 130-143)
   - Set cohort if UserProfile exists but cohort is null (lines 145-149)
   - Removed duplicate variable declarations in dual-membership section

2. `__tests__/api/redeem-personal.test.ts`
   - Added `create` mock to UserProfile mock
   - Updated tests expecting 1 `save()` call to expect 2 (odUserId linking + cohort setting)
   - Fixed tests where no UserProfile exists to mock `UserProfile.create`

### Verification
- **Tests:** 148 passed
- **Build:** Success
- **Lint:** 0 errors (11 pre-existing warnings)

---

## Session End Summary

**Session Duration:** ~45 minutes (13:41 - 14:26)
**Status:** Complete - Awaiting Manual Testing

### Git Summary

**Branch:** `fix/fix-invite-redemption-default-cohort`
**Commits:** 0 (uncommitted changes)
**Total Files Changed:** 6 (5 modified, 1 new)

| File | Change Type | Lines |
|------|-------------|-------|
| `app/api/invites/redeem-personal/route.ts` | Modified | +38 |
| `app/api/invites/redeem/route.ts` | Modified | +28 |
| `lib/access-control.ts` | Modified | +62 |
| `components/access/InviteRequiredDialog.tsx` | Modified | +14 |
| `__tests__/api/redeem-personal.test.ts` | Modified | +45 |
| `.claude/sessions/2026-02-05-1341-fix-invite-redemption-default-cohort.md` | New | Session file |

### Key Accomplishments

1. **Fixed Issue #82** - Users joining via admin-created invites now get proper cohort values
2. **Extended fix to generic invites** - Same fix applied to `/api/invites/redeem` endpoint
3. **Added Merkos JWT profile data support** - Profile data (firstName, lastName, email) from client-side Merkos token now passed to API

### Features Implemented

1. **Cohort derivation logic** - Resolution order: `inviteCode.cohort` → room-based → "men" default
2. **UserProfile auto-creation** - Both redeem endpoints now create UserProfile if none exists
3. **Cohort backfill** - Existing profiles with null cohort get populated on redeem
4. **Merkos user data passthrough** - `InviteRequiredDialog` passes Merkos JWT data to API

### Problems Encountered & Solutions

| Problem | Solution |
|---------|----------|
| `AuthUser` type lacks `displayName` | Construct from `firstName + lastName` or fallback to email |
| Duplicate `PrivateRoom.findById` calls | Reuse `inviteRoom` variable instead of separate `privateRoom` |
| Tests expecting 1 `save()` call | Updated to expect 2 (odUserId linking + cohort setting) |
| `UserProfile.create` not mocked | Added `create` mock to UserProfile in tests |
| Valu JWT lacks profile data | Pass Merkos JWT data from client via request body |

### Files Modified (Details)

1. **`app/api/invites/redeem-personal/route.ts`**
   - Added cohort derivation after course lookup
   - Create UserProfile with firstName/lastName if none exists
   - Set cohort on existing profile if null

2. **`lib/access-control.ts`**
   - Added `RedeemUserData` interface
   - Changed `redeemInviteCode()` signature: `userEmail` → `userData` object
   - Added cohort derivation and UserProfile creation
   - Removed duplicate PrivateRoom lookup

3. **`app/api/invites/redeem/route.ts`**
   - Added `MerkosUser` interface
   - Accept `merkosUser` in request body
   - Merge Merkos data with Valu JWT data

4. **`components/access/InviteRequiredDialog.tsx`**
   - Import `useMerkosToken` hook
   - Pass `merkosUser` data to redeem API

5. **`__tests__/api/redeem-personal.test.ts`**
   - Added `UserProfile.create` mock
   - Updated `save()` call count expectations
   - Added `UserProfile.create` assertions for no-profile tests

### Breaking Changes
None - backward compatible

### Dependencies Added/Removed
None

### Configuration Changes
None

### Verification Results
- **Tests:** 148 passed
- **Build:** Success
- **Lint:** 0 errors (11 pre-existing warnings)

### What Wasn't Completed
- Manual testing by user (in progress)

### Tips for Future Developers

1. **Two authentication tokens in play:**
   - Valu JWT: provides `odUserId` (server-side via headers)
   - Merkos JWT: provides profile data (client-side in localStorage)

2. **UserProfile is now required for admin members list** - Issue #64 made the members page UserProfile-first, so all users need a UserProfile to appear

3. **Cohort derivation uses env vars:** `MEN_ROOM_VALU_ID` and `WOMEN_ROOM_VALU_ID` must be set

4. **Test patterns:** When testing redeem APIs, mock both `UserProfile.findOne`, `UserProfile.findById`, AND `UserProfile.create`

