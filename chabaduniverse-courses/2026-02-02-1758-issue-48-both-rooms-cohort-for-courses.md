# Issue #48: Both Rooms cohort for courses — roomId to roomIds migration, creation form, API routes, admin UI badges, access control, sub-resource routes

**Started:** 2026-02-02 17:58

## Session Overview

- **Start Time:** 2026-02-02 17:58
- **Git Branch:** `feat/issue-48-both-rooms-cohort-courses`
- **Session Type:** feat
- **GitHub Issue:** #48

## Goals

Implement "Both Rooms" cohort assignment for courses so admins can create a single course visible to both Men's and Women's rooms. This involves:

1. **Model migration** — Change `Course.roomId` (string) to `Course.roomIds` (string array) with backwards-compatible migration
2. **Course creation form** — Add "Both Rooms" option to cohort dropdown in admin new course page
3. **API route updates** — Update all course-related API routes (courses CRUD, my-course smart router, enrollments) to use `roomIds`
4. **Sub-resource access control** — Update sections, lectures, attachments, and progress API routes that check `course.roomId`
5. **Admin UI** — Add teal "Both" badge to course listings, catalog, and my-courses pages
6. **Access control** — Ensure cohort filtering uses array intersection with `course.roomIds`
7. **Tests** — Update all existing tests and ensure `npm test`, `npm run build`, `npm run lint` pass

## Affected Files

### Model
- `models/Course.ts`

### Admin UI
- `app/admin/courses/new/page.tsx`
- `app/admin/courses/page.tsx`

### Learner UI
- `app/courses/page.tsx`
- `app/my-courses/page.tsx`

### API Routes
- `app/api/courses/route.ts`
- `app/api/courses/[courseId]/route.ts`
- `app/api/courses/my-course/route.ts`
- `app/api/enrollments/route.ts`
- `app/api/sections/route.ts`
- `app/api/sections/[sectionId]/route.ts`
- `app/api/sections/reorder/route.ts`
- `app/api/lectures/route.ts`
- `app/api/lectures/[lectureId]/route.ts`
- `app/api/lectures/reorder/route.ts`
- `app/api/attachments/route.ts`
- `app/api/attachments/[attachmentId]/route.ts`
- `app/api/progress/[lectureId]/route.ts`

### Tests
- All test files referencing `roomId` on Course documents

## Progress

- [x] Model: `roomId` → `roomIds` migration
- [x] Course creation form: "Both Rooms" option
- [x] Courses API (GET/POST): `roomIds` support
- [x] Course detail API (GET/PATCH/DELETE): `roomIds` access checks
- [x] Smart router (`my-course`): `roomIds` filtering
- [x] Enrollments API: `roomIds` access checks
- [x] Sub-resource routes (sections, lectures, attachments, progress)
- [x] Admin course listing: teal "Both" badge
- [x] Learner catalog + my-courses: `roomIds` badge
- [x] MongoDB migration script created and run on test DB
- [ ] Tests updated and passing
- [ ] Build succeeds
- [ ] Lint passes

## Session End Summary

**Ended:** 2026-02-02
**Duration:** ~2 hours
**Commits:** 0 (uncommitted changes ready for review)

### Git Summary

**23 files modified, 1 file added, 0 deleted** (+359 lines, -164 lines)

**Modified files:**
- `models/Course.ts` — Schema: `roomId: String` → `roomIds: [String]` (array)
- `types/course.ts` — Interface: `roomId: string` → `roomIds: string[]`
- `app/admin/courses/new/page.tsx` — Creation form: added "Both Rooms" cohort option, sends `roomIds` array
- `app/admin/courses/[courseId]/page.tsx` — Edit page: added cohort dropdown, derives cohort from `roomIds`, converts back on save
- `app/admin/courses/page.tsx` — Course list: updated `getCohortLabel()` for `roomIds` array, teal "Both" badge
- `app/courses/page.tsx` — Catalog: `roomId` → `roomIds` in interface and badge rendering
- `app/my-courses/page.tsx` — My courses: `roomId` → `roomIds` in interface and badge rendering
- `app/api/courses/route.ts` — GET: `$or` query for legacy `roomId` + new `roomIds`, response normalization. POST: accepts `roomIds` array
- `app/api/courses/[courseId]/route.ts` — GET: legacy normalization. PATCH: accepts `roomIds`, `markModified()`, legacy `$unset`, detailed error messages. DELETE: `isAdminOfAny` bypass
- `app/api/courses/my-course/route.ts` — Smart router: `$or` query for legacy compat
- `app/api/enrollments/route.ts` — Access check: `course.roomIds?.some()`, response returns `roomIds`
- `app/api/sections/route.ts` — Permission: `roomIds` + `isAdminOfAny` bypass
- `app/api/sections/[sectionId]/route.ts` — Permission: `roomIds` + `isAdminOfAny` bypass
- `app/api/sections/reorder/route.ts` — Permission: `roomIds` + `isAdminOfAny` bypass
- `app/api/lectures/route.ts` — Permission: `roomIds` + `isAdminOfAny` bypass
- `app/api/lectures/[lectureId]/route.ts` — Permission: `roomIds` + `isAdminOfAny` bypass
- `app/api/lectures/reorder/route.ts` — Permission: `roomIds` + `isAdminOfAny` bypass
- `app/api/attachments/route.ts` — Permission: `roomIds` + `isAdminOfAny` bypass
- `app/api/attachments/[attachmentId]/route.ts` — Permission: `roomIds` + `isAdminOfAny` bypass
- `app/api/progress/[lectureId]/route.ts` — Permission: `roomIds` + `isAdminOfAny` bypass
- `lib/access-control.ts` — `redeemInviteCode`: course lookup uses `roomIds`
- `docs/dev-update-2026-02-02.md` — Dev update notes

**New files:**
- `scripts/migrate-roomId-to-roomIds.ts` — One-time MongoDB migration script (converts `roomId` string → `roomIds` array, removes old field)

### Key Accomplishments

1. **Schema migration**: `Course.roomId` (string) → `Course.roomIds` (string array) across model, types, and all API routes
2. **"Both Rooms" cohort**: Admin can now create and edit courses for both Men's and Women's rooms
3. **Legacy compatibility**: `$or` queries and response normalization handle old `roomId` documents
4. **Migration script**: Created and successfully ran on test DB, converting 2 existing courses
5. **Admin bypass**: `isAdminOfAny` added to PATCH, DELETE, and all 9 sub-resource route permission checks
6. **Cohort badges**: Teal "Both" badge on admin course list, catalog, and my-courses pages
7. **Cohort editing**: Added cohort dropdown to course edit page

### Problems Encountered and Solutions

1. **Cached Mongoose model in dev hot reload** — `mongoose.models.Course || ...` reused the old schema with `roomId: required`. Solution: dev server restart required after schema change.
2. **Legacy documents missing `roomIds` field** — Existing MongoDB docs had `roomId` (string). Mongoose defaulted `roomIds` to `[]`, causing silent save failures. Solution: migration script + `markModified('roomIds')`.
3. **Permission errors for single-cohort admins** — Admins not in "both" cohort couldn't edit courses because permission loops iterated empty `roomIds`. Solution: `isAdminOfAny` bypass in all permission checks.
4. **Cohort badges not appearing** — Already coded but not working on legacy data. Solution: `$or` queries + response normalization.
5. **PATCH save returning success but not persisting** — `course.save()` didn't detect array change on legacy docs. Solution: `course.markModified('roomIds')` + post-save `$unset` of legacy `roomId`.
6. **Mongoose validation error on save** — `Course validation failed: roomId: Path 'roomId' is required` from cached old model. Solution: dev server restart to clear model cache.

### What Wasn't Completed

- **Tests**: Need to run `npm test` and update any tests referencing `roomId` on Course documents
- **Build verification**: Need to run `npm run build` to confirm no TypeScript errors
- **Lint**: Need to run `npm run lint`
- **Manual QA**: Testing checklist provided but not yet executed

### Tips for Future Developers

- After changing a Mongoose schema, **always restart the dev server** — hot reload caches the old model via `mongoose.models.Course || ...`
- Legacy MongoDB documents may have `roomId` (string) — all queries should use `$or` to match both `roomId` and `roomIds` until a full migration is confirmed
- The migration script at `scripts/migrate-roomId-to-roomIds.ts` needs to be run on production DB before deploying
- When setting array fields on Mongoose documents loaded from legacy data, use `markModified()` to ensure the change is detected
- `isAdminOfAny` from `getUserMemberRoomIds()` should bypass all room-level permission checks
