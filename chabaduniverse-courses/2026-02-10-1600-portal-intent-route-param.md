# feat/portal-intent-route-param — February 10, 2026

## Session Overview

- **Started:** February 10, 2026 @ 4:00 PM
- **Ended:** February 10, 2026
- **Branch:** `feat/portal-intent-route-param`
- **Type:** feat

## Goals

- Add `params: { route: "/home" }` to all portal navigation intents so the Portal app can deep-link to a specific route
- Research Valu Social SDK intent system to confirm route param support

## Git Summary

- **Total files changed:** 5 (+ 1 session file)
- **Commits:** 0 (not yet committed)
- **Files modified:**
  - `components/Header.tsx` — Added `params: { route: "/home" }` to portal intent, removed debug logs
  - `components/admin/AdminHeader.tsx` — Added `params: { route: "/home" }` to portal intent
  - `components/admin/AdminSidebar.tsx` — Added `params: { route: "/home" }` to portal intent
  - `components/admin/AdminMobileNav.tsx` — Added `params: { route: "/home" }` to portal intent
  - `CLAUDE.md` — Updated with resume-last-course feature docs (from prior session on same branch checkout)

## Completed Tasks

- [x] Research Valu SDK intent routing capabilities
- [x] Update Header.tsx portal intent with route param
- [x] Update AdminHeader.tsx portal intent with route param
- [x] Update AdminSidebar.tsx portal intent with route param
- [x] Update AdminMobileNav.tsx portal intent with route param
- [x] Test intent delivery with debug logging
- [x] Remove debug logging after confirmation

## Incomplete Tasks

- [ ] Update CLAUDE.md with portal intent route param docs
- [ ] Verify build and tests pass

## Key Accomplishments

### Portal Intent Route Parameter

**Problem:** Portal navigation intents used `{ applicationId, action: "open" }` without specifying a target route. The Portal app couldn't deep-link to a specific page.

**Solution:** Added `params: { route: "/home" }` to all 4 portal intent calls:

**Before:**
```typescript
const appId = process.env.NEXT_PUBLIC_CHABAD_UNIVERSE_DEFAULT_APP || "home";
await sendIntent({ applicationId: appId, action: "open" });
```

**After:**
```typescript
const appId = process.env.NEXT_PUBLIC_CHABAD_UNIVERSE_DEFAULT_APP || "home";
await sendIntent({ applicationId: appId, action: "open", params: { route: "/home" } });
```

### Valu SDK Intent Research

- Read official docs at https://docs.texpo.io/valu-api
- Explored SDK source — confirmed `params` is freeform and passed through via `postMessage`
- `onCreate(intent)` and `onNewIntent(intent)` lifecycle methods receive full params
- Local `lib/valu-application.ts` already handles `params.route` for `open` and `navigate` actions
- Tested with debug alert — confirmed params arrive correctly at the Portal app

## Problems Encountered

- **Initially hardcoded `"universe-portal"` as applicationId** — User corrected this; the `appId` should come from `NEXT_PUBLIC_CHABAD_UNIVERSE_DEFAULT_APP` env variable as before. Fixed immediately.

## Breaking Changes

None. The `params` field is additive — existing behavior preserved if the receiving app doesn't handle `params.route`.

## Dependencies Added/Removed

None.

## Configuration Changes

None. `NEXT_PUBLIC_CHABAD_UNIVERSE_DEFAULT_APP` env variable remains in use.

## Tips for Future Developers

- The `params` object in Valu intents is freeform — any key/value pair gets passed through to the target app's `onCreate`/`onNewIntent`
- The receiving app must handle `params.route` in its `ValuApplication` subclass (both Portal and Courses apps already do this in `lib/valu-application.ts`)
- Always use the env variable for `applicationId` — don't hardcode app names
