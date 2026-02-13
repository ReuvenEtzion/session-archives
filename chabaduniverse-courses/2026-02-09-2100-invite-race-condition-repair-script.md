# fix/invite-race-condition-repair-script
**Started:** 2026-02-09 21:00

## Session Overview

- **Branch:** `fix/invite-race-condition-repair-script`
- **PR Target:** `dev`
- **Type:** fix (bug fix - data repair)

## Context

A race condition between `sync-profile` and `redeem-personal` caused permanent data loss for 5 out of 8 redeemed invites in production. The **code fix is complete** (done in a prior session - changes to `lib/access-control.ts`, `app/api/invites/redeem-personal/route.ts`, `app/api/invites/redeem-with-info/route.ts`, `app/api/auth/sync-profile/route.ts`). This session focuses on updating the repair script to clean up production data.

### What the race condition did:
1. User redeems invite -> `redeem-personal` creates/links UserProfile
2. Concurrently, `sync-profile` fires -> creates a NEW sparse profile (overwriting the rich CSV-imported one)
3. Result: imported profile (with email, school, cohort, role from CSV) gets deleted, replaced by sparse sync-created profile

### Code changes already completed (prior session):
1. `lib/access-control.ts` - Added `resolveProfileConflict` helper + fixed `redeemInviteCode`
2. `app/api/invites/redeem-personal/route.ts` - Reversed merge direction using helper
3. `app/api/invites/redeem-with-info/route.ts` - Added imported-profile lookup + reverse merge
4. `app/api/auth/sync-profile/route.ts` - Removed profile creation, returns `{ synced: false, reason: "no-profile" }`

## Goals

1. Update `scripts/repair-dangling-invite-profiles.ts` to add 4 phases:
   - **Phase 1: Test User Cleanup** - Delete ALL data for test users (retzion@gmail.com, moogmar@gmail.com, odUserId 4k8chzckcgzbq1, InviteCode 6A222F67D506C754)
   - **Phase 2: Admin Cleanup** - Remove spurious Women's room learner membership on admin account (zq6pcrrg3mv607)
   - **Phase 3: Profile Repairs** - Restore lost CSV data to 4 surviving profiles
   - **Phase 4: Verification** - Verify all repairs succeeded
2. Backup production DB
3. Restore to local DB
4. Run and verify repair script on local DB
5. Run against production after local verification

### Data to repair:
| User | CSV Email | Invite Code | Role | Surviving odUserId |
|------|-----------|-------------|------|--------------------|
| Duvie Feldman | dfeldman@merkos302.com | 8D431C4828DDE810 | learner | qn1bk4xpvkg762 |
| Chaim Feigelstock | cfeigelstock@merkos302.com | 738E69A479DD31AB | admin | mn5bz7r9k3fb62 |
| Jonothan Banff | anyotheremail@gmail.com | C7E0DC0B56A79351 | learner | 7gn49qkp2kkc75 |
| mendel chaiton | mushy25@gmail.com | 4606CD718635C438 | learner | phpghnbb82n83d |

### Test user to delete:
- Emails: retzion@gmail.com, moogmar@gmail.com
- odUserId: 4k8chzckcgzbq1
- InviteCode: 6A222F67D506C754
- Collections: UserProfile, InviteCode, RoomMembership, Enrollment, UserProgress, SupportTicket

### Admin collateral damage:
- Admin account: zq6pcrrg3mv607 (retzion@merkos302.com)
- Spurious Women's room learner membership created when retzion@gmail.com invite was incorrectly redeemed by admin account

## Progress

- [x] Read existing repair script
- [x] Gathered context from plan transcript
- [x] Updated repair script with 4-phase structure
- [x] Backup production DB (`backups/prod_2026-02-09_144610/`)
- [x] Restore to local DB (courses-app-local)
- [x] Run repair script on local DB (3 successful runs with full verification)
- [x] Verify results locally - all phases pass
- [x] Fix E11000 duplicate key error in redeem-personal and redeem-with-info
- [x] Re-test locally after E11000 fix - CSV import + invite redemption works
- [x] Second production backup (`backups/prod_2026-02-09_151427/`)
- [ ] Run repair script against production (pending deployment)

---

## Session End Summary

**Ended:** 2026-02-09 ~15:15 EST
**Duration:** ~6 hours 15 minutes (across two context windows - session started ~21:00 prior context, continued at ~15:00 EST)

### Git Summary

**Branch:** `fix/invite-race-condition-repair-script`
**Commits on branch:** 0 (all changes unstaged)
**Total files changed:** 5 modified + 2 new = 7 files

| Status | File |
|--------|------|
| Modified | `app/api/auth/sync-profile/route.ts` |
| Modified | `app/api/invites/redeem-personal/route.ts` |
| Modified | `app/api/invites/redeem-with-info/route.ts` |
| Modified | `lib/access-control.ts` |
| Modified | `.claude/sessions/.current-session` |
| New | `scripts/repair-dangling-invite-profiles.ts` |
| New | `.claude/sessions/2026-02-09-2100-invite-race-condition-repair-script.md` |

**Stat:** 151 insertions, 108 deletions across the 5 modified files

### Key Accomplishments

1. **Repair script fully written and tested** - `scripts/repair-dangling-invite-profiles.ts` with 4 phases:
   - Phase 1: Test user cleanup (retzion@gmail.com, moogmar@gmail.com, odUserId 4k8chzckcgzbq1)
   - Phase 2: Admin cleanup (spurious Women's room learner membership on admin)
   - Phase 3: Profile repairs (4 users: Feldman, Feigelstock, Banff, chaiton)
   - Phase 4: Verification of all repairs

2. **E11000 duplicate key fix** - Added email conflict handling to both `redeem-personal` and `redeem-with-info` APIs, matching the pattern already in `sync-profile`. When a Merkos JWT email conflicts with another UserProfile's email, the save now gracefully skips the email update and proceeds with the rest of the redemption.

3. **Production DB backed up twice** - Before and after local testing:
   - `backups/prod_2026-02-09_144610/` (pre-repair)
   - `backups/prod_2026-02-09_151427/` (post-local-testing)

4. **Local DB tested 3 times** - Each restore from production dump, script run, full verification pass.

5. **CSV import + invite redemption flow tested** - User successfully imported test users via CSV, then redeemed invite, confirming the E11000 fix works.

### Features Implemented

- **E11000 duplicate key handling in `redeem-personal/route.ts`** - Try-catch around `userProfile.save()` at line 221. On duplicate email error, re-fetches profile, applies non-email fields (firstName, lastName, displayName, odUserId), saves without the conflicting email.
- **E11000 duplicate key handling in `redeem-with-info/route.ts`** - Same pattern for the form-based redemption path.
- **Removed vestigial `needsSave` variable** from `redeem-personal` - Was declared but never read (TypeScript warning).

### Problems Encountered and Solutions

1. **E11000 duplicate key error on invite redemption** - When Valu account `4k8chzckcgzbq1` (retzion@gmail.com) had a Merkos JWT with `email: moogmar@gmail.com`, redeeming retzion's invite tried to set that email on the profile, colliding with the existing moogmar CSV profile. **Solution:** Added try-catch with E11000 handling that skips the email update and retries the save.

2. **Feigelstock role update showing 0 changes** - His RoomMemberships were already `role: "admin"` in production. Not a bug - no script change needed.

3. **Generic invite creates membership but no UserProfile** - Discovered that `redeemInviteCode()` creates RoomMembership/Enrollment before the UserProfile in some paths, and profile creation may silently fail. User decided to only use CSV imports for now, deferring generic invite investigation.

### Breaking Changes or Important Findings

- **No breaking changes** - E11000 handling is purely additive error resilience.
- **Production repair still pending** - Script verified locally but NOT yet run against production. Must be run manually after deployment.
- **Feigelstock already admin** - His memberships already had `role: "admin"` in production (script shows "Updated 0 membership role(s)"). This is correct behavior.

### Dependencies Added/Removed
None.

### Configuration Changes
None.

### Lessons Learned

1. **Email uniqueness conflicts across profiles** - When users have multiple accounts (test scenario), Merkos JWT email can reference a different person's profile. The E11000 handling is essential for production resilience.
2. **Always test with fresh DB restore** - Each test run was preceded by a full `mongorestore --drop` from the production dump to ensure clean state.
3. **`sync-profile` already had E11000 handling** - The pattern for email conflict resolution was already established there (lines 162-188). The `redeem-personal` and `redeem-with-info` routes just needed the same treatment.

### What Wasn't Completed

- **Production script execution** - Repair script needs to be run against production after code is deployed and verified.
- **Generic invite flow investigation** - The `redeemInviteCode()` function may have a code path where UserProfile creation fails silently. Deferred since user is only using CSV imports for now.

### Tips for Future Developers

1. **To run the repair script against production:** Set `MONGODB_URI` to the production connection string in `.env.production.local`, then run `npx tsx scripts/repair-dangling-invite-profiles.ts`. The script has a confirmation prompt before making changes.
2. **The script is idempotent** - Safe to run multiple times. Phase 1 deletions use `deleteMany` (0 if already deleted), Phase 2-3 use targeted updates, Phase 4 verifies everything.
3. **Backups are in `backups/` directory** - Not tracked by git (in .gitignore). Keep the pre-repair backup (`prod_2026-02-09_144610/`) until production repair is confirmed.
4. **All 3 redeem/sync routes now handle E11000** - `sync-profile`, `redeem-personal`, and `redeem-with-info` all catch MongoDB duplicate key errors on email and gracefully skip the conflicting email update.
