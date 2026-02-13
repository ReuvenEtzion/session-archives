# Video Player Fullscreen via Valu Preview Intent (Issue #114)

**Started:** 2026-02-11 14:21

## Session Overview

- **Start Time:** 2026-02-11 14:21
- **Git Branch:** `feat/video-player-fullscreen-via-valu-preview-intent-issue-114`
- **Base Branch:** `origin/dev`
- **Session Type:** feat
- **Issue:** #114 - Video player fullscreen via Valu Preview Intent

## Context

The courses app runs inside a Valu Social iframe, so the browser's native Fullscreen API is blocked by the parent frame. Video lectures (mostly ChabadUniverse-hosted) have no working fullscreen capability.

The Valu API has an undocumented `preview` Intent that opens resources in the parent app's viewer — which supports fullscreen natively. We can use this to give users a fullscreen video experience.

**Problem:** When admins paste a ChabadUniverse preview URL (`chabaduniverse.com/preview/{resourceId}`), the lecture edit page extracts the resource ID, converts it to an embeddable direct URL via `generateDirectPublicUrl()`, and **discards the resource ID**. We need to preserve it.

**Lucky break:** The fallback/stored URL format is `https://api.roomful.net/api/v0/resource/{resourceId}`, so we can extract resource IDs from existing stored URLs at runtime — no data migration needed for existing lectures.

## Goals

1. Add `extractResourceId()` utility to extract Valu resource IDs from known URL patterns
2. Add `videoResourceId` / `recordingResourceId` fields to Lecture model
3. Store resource ID on lecture save when ChabadUniverse preview URL is detected
4. Create `VideoPlayer` component with "Open in App" button for fullscreen via Valu Preview Intent
5. Replace inline video rendering blocks in course player with `<VideoPlayer />`
6. Add Video Chat button alongside existing Text Chat button in the course player top bar

## Implementation Requirements

### 1. Add `extractResourceId()` to `lib/video-utils.ts`

Add a utility function that extracts a Valu resource ID from known URL patterns:
- `chabaduniverse.com/preview/{resourceId}` (preview URLs)
- `api.roomful.net/api/v0/resource/{resourceId}` (stored direct URLs)

Returns `null` for YouTube, Vimeo, and other non-Valu URLs.

### 2. Add `videoResourceId` / `recordingResourceId` to Lecture model

Add optional fields to `models/Lecture.ts`:
- `videoResourceId?: string` on `ILecture`
- `recordingResourceId?: string` on `ILiveSessions`

This preserves resource IDs at save time going forward (belt-and-suspenders alongside runtime extraction).

### 3. Store resource ID on lecture save

In `app/admin/courses/[courseId]/lectures/[lectureId]/edit/page.tsx`, when a ChabadUniverse preview URL is detected and converted:
- Also save `videoResourceId` (or `recordingResourceId` for live sessions) alongside the converted URL

### 4. Create `VideoPlayer` component with "Open in App" button

Create `components/learner/VideoPlayer.tsx`:
- Accepts `videoUrl: string` and optional `resourceId?: string`
- Renders the video (iframe or HTML5 video, same logic as current)
- If a resource ID is available (passed as prop, or extracted from URL at runtime via `extractResourceId()`), show an "Open in App" button
- Button calls `openResourceInValu(resourceId)` from `useFileUpload` hook to open the video in the parent Valu app's preview viewer
- Button styling: small icon button (Maximize2 or ExternalLink from lucide-react) in the top-right corner of the video container, visible on hover

### 5. Replace inline video blocks in course player

In `app/courses/[courseId]/learn/page.tsx`, replace the two duplicated video rendering blocks (lines 685-710 and 732-748) with `<VideoPlayer />`.

## Files to Modify

| File | Change |
|------|--------|
| `lib/video-utils.ts` | Add `extractResourceId()` function |
| `models/Lecture.ts` | Add `videoResourceId` to ILecture, `recordingResourceId` to ILiveSessions |
| `app/admin/courses/[courseId]/lectures/[lectureId]/edit/page.tsx` | Store resource ID alongside converted URL on save |
| `components/learner/VideoPlayer.tsx` | **New** — video player with "Open in App" button |
| `app/courses/[courseId]/learn/page.tsx` | Replace 2 inline video blocks with `<VideoPlayer />` |

## Key Files to Read

| File | Why |
|------|-----|
| `CLAUDE.md` | Full project context |
| `lib/video-utils.ts` | Existing video URL detection utilities |
| `models/Lecture.ts` | Lecture model schema and interfaces |
| `app/admin/courses/[courseId]/lectures/[lectureId]/edit/page.tsx` | Lecture edit page with video URL handling |
| `app/courses/[courseId]/learn/page.tsx` | Course player with inline video rendering |
| `hooks/useFileUpload.ts` | `openResourceInValu` function for preview Intent |

## Acceptance Criteria

- [ ] `extractResourceId()` correctly extracts resource IDs from `chabaduniverse.com/preview/{id}` and `api.roomful.net/api/v0/resource/{id}` URLs
- [ ] `extractResourceId()` returns `null` for YouTube, Vimeo, and other non-Valu URLs
- [ ] `videoResourceId` and `recordingResourceId` fields added to Lecture model
- [ ] Resource IDs stored on lecture save when ChabadUniverse preview URL is detected
- [ ] `VideoPlayer` component renders video (iframe or HTML5) with existing logic
- [ ] "Open in App" button appears when resource ID is available (from prop or extracted from URL)
- [ ] "Open in App" button calls `openResourceInValu(resourceId)` to open in parent Valu preview
- [ ] Button styling: icon button in top-right corner, visible on hover
- [ ] Inline video blocks in course player replaced with `<VideoPlayer />`
- [ ] YouTube/Vimeo lectures do NOT show "Open in App" button
- [ ] Existing lectures with `api.roomful.net` URLs show "Open in App" (runtime extraction)
- [ ] All existing tests pass (`npm test`)
- [ ] Build succeeds (`npm run build`)
- [ ] Lint passes (`npm run lint`)

## Workflow Instructions

**Ralph-Loop with Subagents:** This session uses the `/ralph-loop` workflow to drive implementation via specialized subagents:

- **nextjs-api-builder** — Modify Lecture model schema
- **ui-component-designer** — Create VideoPlayer component, update course player UI
- **test-writer** — Write tests after implementation (extractResourceId, VideoPlayer)
- **Explore** — Read existing video utils, lecture model, course player, lecture edit page

**Important:** When all acceptance criteria are met, do NOT commit or `/save`. The user will test manually, then end the session and push when ready.

## Progress

### Iteration 1 - Complete Implementation

**All changes implemented and verified:**

1. **`lib/video-utils.ts`** - Added `extractResourceId()` function that extracts Valu resource IDs from `chabaduniverse.com/preview/{id}` and `api.roomful.net/api/v0/resource/{id}` URLs, returns `null` for YouTube/Vimeo/other.

2. **`models/Lecture.ts`** - Added `videoResourceId?: string` to `ILecture` interface and schema, `recordingResourceId?: string` to `ILiveSessions` interface and schema.

3. **`types/course.ts`** - Added `videoResourceId` to `LectureData`, `recordingResourceId` to `LiveSessionData` client types.

4. **`app/admin/courses/[courseId]/lectures/[lectureId]/edit/page.tsx`** - Updated `LectureFormData` and `LiveSession` interfaces with resource ID fields. Save logic now stores `videoResourceId`/`recordingResourceId` alongside converted URLs. Resource ID stored even if direct URL generation fails.

5. **`components/learner/VideoPlayer.tsx`** - New component accepting `videoUrl` and optional `resourceId`. Renders video (iframe or HTML5 via `parseVideoUrl`). Shows "Open in App" button (Maximize2 icon) in top-right corner on hover when resource ID is available (from prop or runtime extraction). Button calls `openResourceInValu()`.

6. **`app/courses/[courseId]/learn/page.tsx`** - Replaced two inline video blocks with `<VideoPlayer />`: video lecture block (was ~lines 685-710) and live session recording block (was ~lines 732-748).

7. **`__tests__/lib/video-utils.test.ts`** - 9 unit tests for `extractResourceId()` covering ChabadUniverse preview URLs, Roomful API URLs, YouTube, Vimeo, empty string, arbitrary URLs, case-insensitivity.

**Verification:**
- npm test: 176 tests passed (11 suites)
- npm run build: Compiled successfully
- npm run lint: 0 errors (10 pre-existing warnings)

### Update - 2026-02-11 8:25 PM

**Summary**: UI refinements after user testing — adjusted VideoPlayer button placement, removed chat buttons from all navigation surfaces

**Git Changes**:
- Modified: `components/Header.tsx` — commented out Video Chat and Text Chat nav items
- Modified: `components/admin/AdminHeader.tsx` — removed chat buttons from mobile dropdown, cleaned up unused handlers/imports
- Modified: `app/admin/page.tsx` — removed Rooms section (chat cards) from admin dashboard, cleaned up unused imports/handlers
- Modified: `app/courses/[courseId]/learn/page.tsx` — added Video Chat button, then commented out both chat buttons in course player header; removed "Join Text Chat" from live session area; VideoPlayer label alignment refinements
- Modified: `components/learner/VideoPlayer.tsx` — added `label` prop for top-bar layout (label left, fullscreen right); removed bottom "View Fullscreen" button
- Current branch: `feat/video-player-fullscreen-via-valu-preview-intent-issue-114` (uncommitted, base: d239ac7)

**Changes Made**:
1. **VideoPlayer refinements** — Added top-bar with label (left) + "View Fullscreen" button (right); hover overlay button retained; bottom button removed per user feedback
2. **Course player chat cleanup** — Commented out text chat + video chat buttons in course player top bar; removed "Join Text Chat" from live session area
3. **Header chat removal** — Commented out Video Chat and Text Chat from main navigation menu
4. **Admin header chat removal** — Removed Video Chat and Text Chat from admin mobile dropdown; cleaned up `handleOpenVideoChat`, `handleOpenTextChat`, constants, and unused imports
5. **Admin dashboard rooms removal** — Removed entire Rooms section (Men's/Women's room cards with chat buttons) from admin dashboard

**Verification**:
- npm test: 176 tests passed (11 suites)
- npm run build: Compiled successfully

---

## Session End - 2026-02-11 8:30 PM

**Duration:** ~6 hours (14:21 - 20:30)

### Git Summary

- **Branch:** `feat/video-player-fullscreen-via-valu-preview-intent-issue-114`
- **Base:** `origin/dev` (d239ac7)
- **Commits:** 0 (all changes uncommitted, pending user `/save`)
- **Files changed:** 9 modified + 3 new = 12 total

| File | Change |
|------|--------|
| `lib/video-utils.ts` | Modified — added `extractResourceId()` |
| `models/Lecture.ts` | Modified — added `videoResourceId`, `recordingResourceId` fields |
| `types/course.ts` | Modified — added resource ID fields to client types |
| `app/admin/courses/[courseId]/lectures/[lectureId]/edit/page.tsx` | Modified — stores resource IDs on save |
| `app/courses/[courseId]/learn/page.tsx` | Modified — replaced inline video blocks with `<VideoPlayer />`, commented out chat buttons, removed "Join Text Chat" from live sessions |
| `components/learner/VideoPlayer.tsx` | **New** — video player with "View Fullscreen" / "Open in App" buttons |
| `__tests__/lib/video-utils.test.ts` | **New** — 9 tests for `extractResourceId()` |
| `components/Header.tsx` | Modified — commented out Video Chat and Text Chat nav items |
| `components/admin/AdminHeader.tsx` | Modified — removed chat buttons from mobile dropdown |
| `app/admin/page.tsx` | Modified — removed Rooms section from admin dashboard |
| `.claude/sessions/.current-session` | Modified — session tracker |
| `.claude/sessions/2026-02-11-1421-...issue-114.md` | **New** — this session file |

### Key Accomplishments

1. **Video fullscreen via Valu Preview Intent** — ChabadUniverse-hosted videos now have "View Fullscreen" and "Open in App" buttons that open the video in the parent Valu app's native viewer with fullscreen support, solving the iframe fullscreen restriction
2. **Resource ID extraction** — Belt-and-suspenders approach: IDs stored at save time AND extracted at runtime from existing `api.roomful.net` URLs (no data migration needed)
3. **VideoPlayer component** — Reusable component replacing two duplicated inline video blocks in the course player
4. **Chat button cleanup** — Removed chat buttons from Header, AdminHeader mobile dropdown, admin dashboard Rooms section, course player header, and live session area per user direction

### Features Implemented

- `extractResourceId()` utility function
- `videoResourceId` / `recordingResourceId` Lecture model fields
- Resource ID persistence on lecture save
- `VideoPlayer` component with top-bar label, hover overlay, and "View Fullscreen" button
- Video Chat button added to course player (then commented out with Text Chat per user feedback)

### Problems Encountered & Solutions

- **Iframe fullscreen blocked**: Solved by using Valu Preview Intent to open video in parent app
- **Existing lectures lack resource IDs**: Solved with runtime extraction from stored `api.roomful.net` URLs
- **Button placement iterations**: User tested and refined placement through 3 iterations (overlay only → overlay + above + below → overlay + above only)

### What Wasn't Completed

- Chat buttons are commented out rather than fully removed — user may want to re-enable them in a different location later
- No migration script for backfilling `videoResourceId` on existing lectures (runtime extraction handles this)

### Verification

- **Tests:** 176 passed (11 suites, including 9 new tests)
- **Build:** Compiled successfully
- **Lint:** 0 errors
