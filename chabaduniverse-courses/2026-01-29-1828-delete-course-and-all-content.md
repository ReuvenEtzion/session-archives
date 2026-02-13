# Add ability to delete a course and all of its content and data
**Started:** 2026-01-29 18:28

## Session Overview
- **Start Time:** 2026-01-29 18:28
- **Branch:** `feat/delete-course-and-all-content`
- **Type:** feat (New feature)

## Goals
- Add ability to delete a course and cascade delete all related data (sections, lectures, attachments, enrollments, progress)
- Ensure admin UI supports course deletion with confirmation

## Progress

### Update - 2026-01-29 18:49

**Summary**: Implemented full cascade delete for courses (API + admin UI) and created /clone-db command

**Git Changes**:
- Modified: `app/api/courses/[courseId]/route.ts` - Full cascade delete (Attachments, UserProgress, Enrollments, Lectures, Sections, Course)
- Modified: `app/admin/courses/page.tsx` - Delete button with AlertDialog on course list
- Modified: `app/admin/courses/[courseId]/page.tsx` - Delete Course button on edit page
- Added: `.claude/commands/clone-db.md` - Reusable slash command to clone prod DB to test
- Added: `.claude/sessions/2026-01-29-1828-delete-course-and-all-content.md`
- Current branch: `feat/delete-course-and-all-content` (base: a488aa1)

**Completed**:
- Fixed cascade DELETE API to clean up Attachments, UserProgress, Enrollments (was only deleting Sections + Lectures)
- Added delete button with confirmation dialog to admin courses list page
- Added delete button with confirmation dialog to admin course edit page
- Created `/clone-db` slash command for cloning production DB
- Cloned `courses-app` → `courses-app-test` for safe testing (50 documents)
- Installed `mongodb-database-tools` via Homebrew
- Switched `.env.local` to test database

**Ready for testing**: Dev server can be started to test course deletion against `courses-app-test`

---

## Session End Summary

### Session Duration
- **Start:** 2026-01-29 18:28
- **End:** 2026-01-29 18:52

### Git Summary
- **Branch:** `feat/delete-course-and-all-content`
- **Total files changed:** 6 (4 modified, 2 added)
- **Commits on branch:** 0 (uncommitted)

| File | Change | Description |
|------|--------|-------------|
| `app/api/courses/[courseId]/route.ts` | Modified | Full cascade delete: Attachments, UserProgress, Enrollments, Lectures, Sections, Course |
| `app/admin/courses/page.tsx` | Modified | Trash button + AlertDialog confirmation on course list cards |
| `app/admin/courses/[courseId]/page.tsx` | Modified | Red "Delete Course" button + AlertDialog on course edit page |
| `.claude/commands/clone-db.md` | Added | Reusable `/clone-db` slash command for DB cloning |
| `.claude/sessions/2026-01-29-1828-delete-course-and-all-content.md` | Added | Session file |
| `.claude/sessions/.current-session` | Modified | Session tracking |

### Key Accomplishments
1. **Full cascade DELETE API** - Course deletion now properly cleans up all 6 related collections (was missing 3)
2. **Admin UI delete buttons** - Both courses list and course edit pages have delete with confirmation
3. **`/clone-db` command** - Reusable slash command to clone production DB for safe testing
4. **Test database setup** - Cloned `courses-app` → `courses-app-test` (50 documents, all indexes)
5. **MongoDB tools installed** - `brew tap mongodb/brew && brew install mongodb-database-tools`

### Features Implemented
- **Cascade course deletion** - Deletes Attachments, UserProgress, Enrollments, Lectures, Sections, then Course
- **Delete confirmation dialogs** - AlertDialog warns about permanent deletion of all related data
- **Delete from course list** - Trash icon button on each course card
- **Delete from course editor** - Red "Delete Course" button in header actions
- **`/clone-db` slash command** - One-command database cloning for testing

### Problems Encountered and Solutions
| Problem | Solution |
|---------|----------|
| Existing DELETE API only deleted Sections + Lectures | Added Attachment, UserProgress, Enrollment cleanup with parallel deleteMany |
| `mongodump` not installed | `brew tap mongodb/brew && brew install mongodb-database-tools` |
| `brew install mongodb-database-tools` not found without tap | Added `mongodb/brew` tap first |
| MoreVertical button on course list had no functionality | Replaced with working Trash button + AlertDialog |

### Configuration Changes
- `.env.local` switched from `courses-app` to `courses-app-test` for testing
- **Remember to switch back** before deploying: change `courses-app-test` → `courses-app`

### Dependencies Added
- `mongodb-database-tools` (system-level, via Homebrew) - for `/clone-db` command

### What Wasn't Completed
- **Manual testing** - Course deletion not yet tested in browser against test DB
- **Switch back to production DB** - `.env.local` still points to `courses-app-test`

### Tips for Future Developers
- Use `/clone-db` before testing destructive operations
- The cascade delete order matters: children first, then parent
- Attachments and UserProgress are deleted in parallel (`Promise.all`) for efficiency
- AlertDialog from shadcn/ui is the standard confirmation pattern in this codebase
- Course edit page delete button uses `text-destructive` styling with `border-destructive/50`
