# Fix Merkos JWT CDSSO Retry and Expiration Handling (Issue #59)

**Started:** 2026-02-03 18:00
**Branch:** `feat/fix-merkos-jwt-cdsso-retry-and-expiration-handling-issue-59`
**Issue:** [#59](https://github.com/ReuvenEtzion/chabaduniverse-courses/issues/59)

---

## Session Overview

Fix the Merkos JWT (`merkos_auth_token`) reliability issue where the token is sometimes missing, causing the amber "Merkos login" banner to appear. The current CDSSO check runs only once during profile sync with no retry or expiration handling.

## Goals

1. **Token expiration checking** — On mount, check if `merkos_auth_token` exists and is still valid using `isTokenExpired()` from the auth SDK. If expired or about to expire, trigger CDSSO `checkRemoteSession()` for a fresh token.
2. **Periodic background retry (60s)** — If CDSSO fails initially, retry silently every ~60s. Show amber banner only after 3+ consecutive failures. Clear interval on success or unmount.
3. **Re-check on navigation** — Re-check token presence and expiration on SPA route changes. If missing or expired, trigger CDSSO again.
4. **Separate CDSSO from profile sync** — Extract CDSSO lifecycle into its own hook (`useMerkosToken`) independent of profile syncing. Profile sync consumes the token but doesn't own the CDSSO lifecycle.

## Problem Details (from Issue #59)

### Current flow in `ValuAuthContext.tsx`

The single CDSSO attempt (lines 68-91) is gated by:
- `profileSyncedRef.current` — prevents re-running after first attempt
- `sessionStorage.getItem(syncKey)` — prevents re-running within same browser session

If CDSSO fails on that one attempt (network issue, slow response, third-party cookie timing), `needsMerkosLogin` is set to `true` permanently for the session with no retry.

There is also **no token expiration check** — if the Merkos JWT expires mid-session, nothing detects or re-fetches it.

### SDK utilities already available (no SDK changes needed)

From `@chabaduniverse/auth-sdk/cdsso`:
- `isTokenExpired(token, bufferSeconds)` — checks JWT `exp` claim
- `getTokenExpiration(token)` — returns expiration timestamp
- `storeToken(token)` — saves to localStorage
- `getStoredToken()` — reads from localStorage
- `CdssoClient.checkRemoteSession()` — fetches fresh token from `id.merkos302.com`

### Affected files

- `contexts/ValuAuthContext.tsx` — Refactor: extract CDSSO lifecycle, consume token for profile sync
- New: `hooks/useMerkosToken.ts` — Encapsulate token lifecycle management
- `components/auth/MerkosLoginBanner.tsx` — May need adjustment for delayed banner display

## Progress

- [x] Explore current MerkosLoginBanner implementation
- [x] Create `hooks/useMerkosToken.ts` with expiration check + retry + navigation re-check
- [x] Refactor `ValuAuthContext.tsx` to use the new hook
- [x] Delayed banner display (after 3+ failures) — handled in useMerkosToken hook, no MerkosLoginBanner changes needed
- [x] Test the flow — manually tested by deleting token from localStorage, CDSSO auto-recovered
- [x] Run tests (146 passed), lint (0 errors), build (success)

---

## Session End Summary

**Ended:** 2026-02-03
**Duration:** ~1 session
**Branch:** `feat/fix-merkos-jwt-cdsso-retry-and-expiration-handling-issue-59`
**Commits:** 0 (uncommitted changes ready for review)

### Git Summary

**Files changed: 4** (2 modified, 2 new)

| File | Change | Description |
|------|--------|-------------|
| `hooks/useMerkosToken.ts` | **Added** | New hook encapsulating Merkos JWT lifecycle management |
| `contexts/ValuAuthContext.tsx` | **Modified** | Refactored to use useMerkosToken hook; removed inline CDSSO logic |
| `.claude/sessions/2026-02-03-1800-...` | **Added** | Session file |
| `.claude/sessions/.current-session` | **Modified** | Session tracker |

### Key Accomplishments

1. **Created `useMerkosToken` hook** — Standalone hook managing the full Merkos JWT lifecycle:
   - Checks localStorage for token on mount and route changes
   - Uses `isTokenExpired(token, 60)` from auth SDK to detect expiring tokens
   - Attempts CDSSO `checkRemoteSession()` when token is missing or expired
   - Retries every 60s on failure with cross-tab localStorage check
   - Only shows amber banner after 3 consecutive failures (no flash on first attempt)
   - Cleans up interval on unmount

2. **Refactored `ValuAuthContext.tsx`** — Separated concerns:
   - Removed inline CDSSO logic, manual JWT decoding, and `useState` for `needsMerkosLogin`
   - Added `usePathname()` for navigation detection
   - Profile sync now consumes `merkosUser` from hook (synchronous) instead of managing CDSSO
   - Net reduction: -72 lines removed, +37 lines added

3. **MerkosLoginBanner unchanged** — The delayed display logic (3+ failures threshold) is handled entirely in the hook via `failureCountRef`, so the banner component needed no modification.

### Testing

- **Manual test:** Deleted `merkos_auth_token` from localStorage → hook detected missing token → CDSSO silent check succeeded → token restored automatically
- **Automated tests:** 146 passing, 0 errors
- **Lint:** 0 errors (11 pre-existing warnings)
- **Build:** Successful

### Dependencies Added/Removed

None — used existing `@chabaduniverse/auth-sdk/cdsso` exports (`isTokenExpired`, `getStoredToken`, `decodeJwtPayload`).

### Breaking Changes

None. The `needsMerkosLogin` flag on the auth context behaves the same way (now with delayed onset). The MerkosLoginBanner component is unchanged.

### Related Issues Filed This Session

- [#57](https://github.com/ReuvenEtzion/chabaduniverse-courses/issues/57) — Channel-based lecture attachments with social features (blocked on Valu team)
- [#58](https://github.com/ReuvenEtzion/chabaduniverse-courses/issues/58) — Invite redemption legacy `roomId` bug
- [#59](https://github.com/ReuvenEtzion/chabaduniverse-courses/issues/59) — This issue (Merkos JWT CDSSO retry)
- [auth-sdk#13](https://github.com/merkos-302/chabaduniverse-auth-sdk/issues/13) — Built-in token lifecycle management for SDK

### Tips for Future Developers

- The `useMerkosToken` hook runs independently of Valu auth — it starts checking immediately on mount, not after Valu auth completes
- The `FAILURE_THRESHOLD` (3) and `RETRY_INTERVAL_MS` (60s) are constants at the top of the hook file if tuning is needed
- When the auth SDK adds built-in lifecycle management (auth-sdk#13), this hook can be replaced with the SDK's version
