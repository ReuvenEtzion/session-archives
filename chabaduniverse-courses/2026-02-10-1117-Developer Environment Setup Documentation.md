# Developer Environment Setup Documentation
**Started:** 2026-02-10 11:17

## Session Overview
- **Start Time:** 2026-02-10 11:17
- **Git Branch:** `docs/developer-environment-setup-documentation`
- **Type:** 📝 docs

## Goals
- Add documentation for setting up local host and testing environments in Chabad Universe
- Document the process of adding an application at chabaduniverse.com/dev with JSON configuration
- Include two JSON configuration objects (localhost + testing)
- Link the new documentation from README.md

## Progress

- [x] Created `docs/DEVELOPER_SETUP.md` with full setup guide
- [x] Inserted localhost JSON config (`local-ai-fellowship`)
- [x] Inserted testing JSON config (`test-ai-fellowship`)
- [x] Added prerequisite bullet + "Register Your App" subsection in `README.md`
- [x] Added Developer Setup row to `docs/README.md` Quick Links table
- [x] Added Developer Setup link to `CLAUDE.md` Quick Navigation
- [x] Updated Key Fields table and Differences table to match actual JSON field names
- [x] Verified production build passes

## Session Summary

- **End Time:** 2026-02-10
- **Duration:** ~1 session
- **Commits:** 0 (uncommitted changes)

### Git Summary

**5 files changed** (3 modified, 2 added):

| File | Change |
|------|--------|
| `docs/DEVELOPER_SETUP.md` | **Added** - Main developer setup guide (205 lines) |
| `README.md` | **Modified** - Added prerequisite bullet + "Register Your App" subsection (+7 lines) |
| `docs/README.md` | **Modified** - Added Developer Setup row to Quick Links table (+1 line) |
| `CLAUDE.md` | **Modified** - Added Developer Setup link to Quick Navigation (+1 line) |
| `.claude/sessions/...` | **Added** - Session tracking file |

### Key Accomplishments

1. **Created comprehensive `docs/DEVELOPER_SETUP.md`** with:
   - Overview of why ChabadUniverse app registration is needed (iframe mini-app architecture)
   - Step-by-step localhost setup with actual JSON config for `local-ai-fellowship`
   - Step-by-step testing setup with actual JSON config for `test-ai-fellowship`
   - Key Fields table explaining each JSON property (`id`, `title`, `slug`, `iframe.url`, `icon`, `storage`, `sandbox`, `allow`, `dockComposition`)
   - Differences table comparing localhost vs testing configs
   - Environment variable mapping table (`slug` -> `NEXT_PUBLIC_VALU_APP_SLUG`, etc.)
   - Troubleshooting section (iframe redirect, dev mode, auth failures, app visibility)
   - Related Documentation links back to README and other docs

2. **Cross-linked from 3 existing docs** (README.md, docs/README.md, CLAUDE.md)

### Problems Encountered

- None. Straightforward documentation task.

### Dependencies Added/Removed

- None

### Configuration Changes

- None (documentation only)

### Tips for Future Developers

- The JSON configs use JavaScript-style constants (e.g., `APPLICATION_GROUP.DEFAULT`, `APPLICATION_LAYOUTS.TRIPLE_WIDE`) that are resolved by the ChabadUniverse platform, not raw JSON
- The `slug` field is the critical link between the platform registration and the app's `NEXT_PUBLIC_VALU_APP_SLUG` env var
- For local dev without the iframe, set `NEXT_PUBLIC_VALU_DEV_MODE=true`

