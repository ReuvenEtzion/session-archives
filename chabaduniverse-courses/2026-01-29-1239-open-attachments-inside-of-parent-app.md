# Open Attachments Inside of Parent App
**Started:** 2026-01-29 12:39

## Session Overview
- **Start Time:** 2026-01-29 12:39
- **End Time:** 2026-01-29
- **Branch:** `feat/open-attachments-inside-of-parent-app`
- **Type:** feat (New feature)

## Goals
- Change attachment click behavior from "copy URL to clipboard" to opening files directly in the parent Valu Social portal
- Use Valu API Intents to open resources inside the parent app
- Determine the best Intent strategy

## Git Summary
- **Total files changed:** 3 (modified)
- **Commits on branch:** 0 (uncommitted changes)
- **Final status:** 3 modified files + 1 untracked session file

### Changed Files
| File | Change Type | Description |
|------|-------------|-------------|
| `hooks/useFileUpload.ts` | Modified | Added `openResourceInValu()` method using preview Intent |
| `app/courses/[courseId]/learn/page.tsx` | Modified | Updated `handleOpenAttachment` to try Valu preview first |
| `.claude/sessions/.current-session` | Modified | Session tracking |

## Key Accomplishments

### 1. Research Phase - Valu API Intent Exploration
- Explored all Valu API Intent patterns across 4 projects: chabaduniverse-courses, living-with-the-rebbe, universe-portal, valusampleapp
- Checked external docs: GitHub Roomful/valu-api README, sample.texpo.io/documentation
- Discovered `Intent.ACTION_VIEW` and `Intent.ACTION_OPEN` SDK constants
- Designed a multi-strategy experimental approach (before getting official answer)

### 2. Official Intent Confirmed
- Valu Social team confirmed the correct Intent:
  ```typescript
  const intent = new Intent("preview", "preview", { resourceId });
  await valuApi.sendIntent(intent);
  ```
- This Intent is **undocumented** - not in SDK source, sample app, or public docs
- It is a platform-level Intent handled by the parent Valu Social app

### 3. Implementation
- Added `openResourceInValu()` method to `useFileUpload` hook
- Uses `sendIntent` (UI-facing method) to open the preview in the parent app
- Updated learner lecture view to try Valu preview first, fall back to clipboard copy
- Kept existing `openResource()` as fallback for non-iframe environments

## Features Implemented
- **Open attachments in parent app** - Clicking an attachment in the learner lecture view now opens it directly in the Valu Social portal via the `preview` Intent
- **Graceful fallback** - If not in iframe or if the Intent fails, falls back to clipboard copy behavior

## Problems Encountered and Solutions
| Problem | Solution |
|---------|----------|
| No documented Intent for opening resources | Valu team provided undocumented `Intent("preview", "preview", { resourceId })` |
| `window.open()` blocked by iframe sandbox | Using `sendIntent` to delegate to parent app instead |
| `pushRoute()` only syncs internal routes | Using Intent system instead of route pushing |

## Important Findings
- The `preview` Intent is **not documented** in any of these sources:
  - `@arkeytyp/valu-api` SDK source code and types
  - `valusampleapp` reference app
  - GitHub Roomful/valu-api README
  - sample.texpo.io/documentation
- It exists as a platform-level Intent in Valu Social
- Must be tested in the actual Valu Social iframe environment to verify

## What Wasn't Completed
- **Testing in Valu iframe** - Cannot verify the preview Intent works without deploying to the Valu Social environment
- **Update CLAUDE.md** - Known limitations section should be updated to reflect that the preview Intent is now available

## Tips for Future Developers
- The `preview` Intent uses `sendIntent` (not `callService`) because it opens a UI in the parent app
- `sendIntent` = UI applications (textchat, videochat, preview); `callService` = background services (ApplicationStorage, Resources)
- If the preview Intent stops working, check with the Valu Social team - it's undocumented
- All attachments have a `resourceId` from Valu ApplicationStorage upload, which is what the preview Intent needs
