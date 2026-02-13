# merkos-login-banner-logout-link
**Started:** February 5, 2026 at 2:30 PM

## Session Overview
- **Start Time:** 2026-02-05 14:30
- **Git Branch:** `content/merkos-login-banner-logout-link`
- **GitHub Issue:** #79

## Goals
Update the MerkosLoginBanner component to include a direct link to the user's profile page where they can log out.

## Plan (from GitHub Issue #79)

### Summary
Update the MerkosLoginBanner component to include a direct link to the user's profile page where they can log out.

### Current Behavior
The banner displays:
> "Your user profile failed to load. You will need to log out of Chabad Universe and log back in using Merkos SSO."

No actionable link is provided, leaving users unsure how to log out.

### Desired Behavior
Update the banner message to:
> "Your profile couldn't load. Open **your profile**, click **Log Out** in the top-right corner, then sign back in with Merkos SSO."

Where "your profile" is a clickable link pointing to:
```
https://chabaduniverse.com/profile/user/{userId}
```

### Implementation Details

**File:** `components/auth/MerkosLoginBanner.tsx`

**Changes:**
1. Extract `user` from `useAuth()` to get `odUserId`
2. Construct profile URL: `${CHABAD_UNIVERSE_URL}/profile/user/${user.odUserId}`
3. Fallback URL (if no userId): `${CHABAD_UNIVERSE_URL}/profile`
4. Update message text with inline link (text: "your profile")
5. Link opens in new tab (`target="_blank"`)
6. Style link with underline and hover state matching amber theme

### Acceptance Criteria
- [x] Banner shows updated message with "your profile" as clickable link
- [x] Link opens user's profile page in a new tab
- [x] Link uses `odUserId` from auth context
- [x] Graceful fallback if userId is unavailable
- [x] Link styling matches amber banner theme

## Progress

### 2026-02-05 14:35 - Implementation Complete

**Updated `components/auth/MerkosLoginBanner.tsx`:**
1. Added `CHABAD_UNIVERSE_URL` constant with env var and fallback
2. Extracted `user` from `useAuth()` to access `odUserId`
3. Constructed profile URL with fallback for missing userId
4. Updated message text with clickable "your profile" link
5. Link opens in new tab with proper security attributes
6. Styled link with underline and amber hover states
7. Made "Log Out" bold with `font-medium` class

**Verification:**
- ✅ Lint: 0 errors (11 pre-existing warnings)
- ✅ Tests: 148 passed
- ✅ Build: successful

### 2026-02-05 14:50 - Bug Fix: Valu Iframe Link Compatibility

**Issue:** Links with `target="_blank"` and `rel="noopener noreferrer"` caused Valu iframe errors:
```
TypeError: Failed to construct 'URL': Invalid URL
```

**Solution:** Removed `rel="noopener noreferrer"` attribute to match working link patterns in the app (see test link in `app/home/page.tsx:76`).

---

## Session Summary

**Session Ended:** February 5, 2026 at ~2:55 PM
**Duration:** ~25 minutes

### Git Summary
- **Branch:** `content/merkos-login-banner-logout-link`
- **Commits:** 0 (uncommitted changes ready)
- **Files Changed:** 2 modified, 1 added

| File | Status | Changes |
|------|--------|---------|
| `components/auth/MerkosLoginBanner.tsx` | Modified | +15 lines, -2 lines |
| `.claude/sessions/.current-session` | Modified | Session tracking |
| `.claude/sessions/2026-02-05-1430-merkos-login-banner-logout-link.md` | Added | Session documentation |

### Tasks Summary
- **Completed:** 5/5
- ✅ Banner shows updated message with "your profile" as clickable link
- ✅ Link opens user's profile page (same tab - Valu iframe compatible)
- ✅ Link uses `odUserId` from auth context
- ✅ Graceful fallback if userId is unavailable
- ✅ Link styling matches amber banner theme

### Key Accomplishments
1. Updated MerkosLoginBanner with actionable logout instructions
2. Added dynamic profile URL construction with user ID
3. Discovered and resolved Valu iframe link compatibility issue

### Features Implemented
- **Profile link in MerkosLoginBanner** - Users can now click "your profile" to navigate to their ChabadUniverse profile page where they can log out
- **Dynamic URL construction** - Link includes user's `odUserId` for direct profile access
- **Fallback URL** - Falls back to `/profile` if user ID unavailable

### Problems Encountered & Solutions

| Problem | Solution |
|---------|----------|
| Links with `target="_blank"` caused Valu errors | Removed `target="_blank"` attribute |
| Links with `rel="noopener noreferrer"` caused "Invalid URL" errors | Removed `rel` attribute entirely |

**Root Cause:** The Valu Social iframe intercepts link clicks and has specific requirements. Attributes like `rel="noopener noreferrer"` interfere with Valu's URL parsing logic.

### Breaking Changes
None.

### Dependencies Added/Removed
None.

### Configuration Changes
None.

### Lessons Learned
1. **Valu Iframe Link Handling:** When adding external links in a Valu iframe app, use simple `<a href="url">` without `target="_blank"` or `rel` attributes. The Valu framework intercepts clicks and handles navigation.
2. **Test links in context:** Always test links in the actual Valu iframe environment, not just in dev mode.

### What Wasn't Completed
- Original plan called for `target="_blank"` to open in new tab - this was removed due to Valu compatibility

### Tips for Future Developers
1. When adding external links in this app, reference the working test link pattern in `app/home/page.tsx:76`
2. Avoid `target="_blank"` and `rel` attributes on anchor tags - they cause Valu iframe errors
3. The `CHABAD_UNIVERSE_URL` env var can be used for constructing ChabadUniverse URLs with fallback to production URL
