# Sync User Auth Data to UserProfile (#24)
**Started:** 2026-01-31 22:30

## Session Overview
- **Start Time:** 2026-01-31 22:30
- **Branch:** `feat/sync-user-auth-data-to-userprofile-24`
- **Type:** feat
- **Issue:** #24

## Goals
- Sync authenticated user data (Valu API, Merkos JWT, other auth sources) to UserProfile on login and periodically
- Auto-create UserProfile for users who don't have one
- Selective overwrite: identity fields (name, email, profileImage) always update; admin-set fields (school, grade, cohort) only fill if empty
- Add `lastSyncedAt` and `profileImage` fields to UserProfile model
- Throttle sync (once per session/daily) via `lastSyncedAt`

## Progress

### Completed
1. **UserProfile model updates** — Added `lastSyncedAt` (Date) and `profileImage` (String) fields
2. **POST /api/auth/sync-profile** — New API route that:
   - Accepts `valuUser` and optional `merkosUser` payloads
   - Finds or creates UserProfile by `odUserId` (then email fallback)
   - Selective overwrite: identity fields (name, email, profileImage) always update; admin-set fields (school, grade, cohort) only fill if empty
   - Throttles via `lastSyncedAt` (24h window, skips if recently synced)
3. **ValuAuthContext profile sync** — Fire-and-forget sync on Valu auth success:
   - Collects data from `merkos_auth_token` JWT and `valuUserData` localStorage
   - Calls `/api/auth/sync-profile` with collected data
   - Session-based dedup via sessionStorage key
4. **CDSSO silent check** — When `merkos_auth_token` is missing:
   - Uses `CdssoClient.checkRemoteSession()` from `@chabaduniverse/auth-sdk/cdsso`
   - If token returned: stores via `storeToken()`, decodes JWT, proceeds with sync
   - If null/error: sets `needsMerkosLogin = true` state
5. **MerkosLoginBanner component** — Amber warning banner shown when CDSSO fails:
   - Message: "Your user profile failed to load. You will need to log out of Chabad Universe and log back in using Merkos SSO."
   - Dismissible via X button (sessionStorage persistence)
   - Placed in `app/layout.tsx` between Header and main content
6. **Admin members page** — Updated to display UserProfile data (name, email, school, grade)
7. **Members API** — Updated to support multi-room queries via `roomIds` param

### Key Findings
- **No Valu API logout intent exists** — The Valu API has no logout, sign-out, or "open external URL" intent. Mini-apps cannot open new tabs or navigate the parent app. The banner was changed from a "Continue to log in" button to an informational warning message.
- **`merkos_auth_token` may not exist** for users who logged into Chabad Universe without going through Merkos SSO. The CDSSO silent check bridges this gap when the user has an active Merkos session.
- **CDSSO `checkRemoteSession()`** calls `https://id.merkos302.com/apiv4/users/sso/remote/status` with `credentials: 'include'` — requires the browser to have a Merkos session cookie.

## Session End Summary
- **End Time:** 2026-02-01
- **Branch:** `feat/sync-user-auth-data-to-userprofile-24`
- **Commits this session:** 0 (all changes uncommitted)

### Git Summary
**6 files modified, 3 new files/directories:**

| File | Change |
|------|--------|
| `models/UserProfile.ts` | Modified — added `lastSyncedAt`, `profileImage` fields |
| `app/api/auth/sync-profile/route.ts` | **New** — sync-profile API endpoint |
| `contexts/ValuAuthContext.tsx` | Modified — CDSSO silent check, `needsMerkosLogin` state, async merkosUser collection |
| `components/auth/MerkosLoginBanner.tsx` | **New** — amber warning banner component |
| `app/layout.tsx` | Modified — added MerkosLoginBanner import + render |
| `app/admin/members/page.tsx` | Modified — UserProfile data display in members table |
| `app/api/members/route.ts` | Modified — multi-room `roomIds` support |
| `docs/dev-update-2026-01-30.md` | **New** — dev update doc |

### Verification
- `npm run build` — passes
- `npm test` — 104 tests pass (7 suites)
- `npm run lint` — 0 errors (11 pre-existing warnings)

### Dependencies Added/Removed
- None (uses existing `@chabaduniverse/auth-sdk/cdsso` already in package.json)

### What Wasn't Completed
- No automated tests for the new sync-profile API or CDSSO flow
- JWT signature verification still pending (existing tech debt)

### Tips for Future Developers
- The CDSSO silent check runs on every fresh session (controlled by `profile_synced_v2_{userId}` sessionStorage key)
- The banner dismiss state is per-session (sessionStorage) — it reappears on new sessions
- The sync-profile API uses a 24h throttle via `lastSyncedAt` to avoid redundant DB writes
- If the Valu team adds a logout/navigate intent in the future, the banner could be upgraded with an action button

