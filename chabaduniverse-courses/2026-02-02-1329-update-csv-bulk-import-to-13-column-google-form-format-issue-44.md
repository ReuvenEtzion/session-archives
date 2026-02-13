# Update CSV Bulk Import to 13-Column Google Form Format (Issue #44)

**Started:** 2026-02-02 13:29

## Session Overview

- **Branch:** `feat/csv-13col-google-form-import-issue-44`
- **Issue:** [#44 - Update CSV Bulk Import to Support Google Form Export Format](https://github.com/ReuvenEtzion/chabaduniverse-courses/issues/44)
- **Type:** feat (New Feature)

## Goals

Update the CSV bulk import to support the actual 13-column Google Form export format instead of the current 9-column positional format. Breaking change — old 9-column layout will no longer be supported.

### Key Changes
1. **UserProfile model** — Add 4 new fields: `formSubmittedAt`, `skillsToGain`, `questionsComments`, `teachingExpertise`
2. **Bulk import API** — Update parsing from 9-col to 13-col, add header row auto-detection, update schoolType parsing
3. **Admin members page** — Update frontend CSV parsing, preview table, and instructions
4. **Tests** — Update all test CSV data to 13-column format, add new test cases

### New 13-Column CSV Schema

| Col | CSV Header | DB Field | Required | Processing |
|-----|-----------|----------|----------|------------|
| 0 | Timestamp | `formSubmittedAt` | no | Parse date string |
| 1 | Name | `displayName` | yes | Title case |
| 2 | School | `school` | no | Title case |
| 3 | Boy/Girl School | `schoolType` | no | "Boy School"->"boy", "Girl School"->"girl" |
| 4 | Position | `position` | no | Title case |
| 5 | Grade | `grade` | no | Normalize (strip ordinals) |
| 6 | Email | `email` | yes | Lowercase |
| 7 | Phone Number | `phoneNumber` | no | Digits only + "+" |
| 8 | Skills to gain | `skillsToGain` | no | Trim |
| 9 | Questions/Comments | `questionsComments` | no | Trim |
| 10 | Teaching expertise | `teachingExpertise` | no | Trim |
| 11 | Cohort | `cohort` | yes | men/women |
| 12 | Role | `role` | no | admin/instructor/learner, default: learner |

### Acceptance Criteria
- [x] UserProfile model includes `formSubmittedAt`, `skillsToGain`, `questionsComments`, `teachingExpertise`
- [x] Bulk import API parses 13-column CSV correctly
- [x] Header row auto-detected and stripped when present
- [x] "Boy School"/"Girl School" parsed to "boy"/"girl" for schoolType
- [x] New survey fields saved to UserProfile on import
- [x] Frontend preview and instructions updated for 13-column format
- [x] All existing tests updated, new tests added for new behavior
- [x] `npm test` passes, `npm run build` succeeds, `npm run lint` clean

## Progress

- [x] Session started, branch created
- [x] UserProfile model updated with 4 new fields
- [x] Bulk import API updated (Zod schema + conditional $set spreading)
- [x] Frontend parseCSV() rewritten for 13-column mapping + header auto-detection
- [x] 3 new tests added (119 total, all passing)
- [x] Admin members page search/filter UI fixed (icon alignment, dropdown styling)
- [x] Sample CSV/TSV files updated with Cohort + Role columns and sanitized emails
- [x] Cleared 72 invite codes from test database

## Session Summary

**Duration:** 2026-02-02 13:29 — 2026-02-02 13:43 (~14 minutes)

### Git Summary

- **Branch:** `feat/csv-13col-google-form-import-issue-44`
- **Commits:** 0 (uncommitted changes)
- **Files changed:** 5 modified, 2 untracked

| File | Change | Description |
|------|--------|-------------|
| `models/UserProfile.ts` | Modified | Added 4 new fields to interface + schema |
| `app/api/members/bulk-import/route.ts` | Modified | New Zod fields + conditional $set in upsert |
| `app/admin/members/page.tsx` | Modified | 13-col parseCSV, header detection, UI fixes |
| `__tests__/api/bulk-import.test.ts` | Modified | 3 new test cases added |
| `.claude/sessions/.current-session` | Modified | Session tracker |
| `.claude/planning/import_sample.csv` | Untracked | Sample CSV with Cohort/Role columns, sanitized emails |
| `.claude/planning/import_sample.tsv` | Untracked | Sample TSV with Cohort/Role columns, sanitized emails |
| `.claude/sessions/...issue-44.md` | Untracked | This session file |

### Verification Results

- **Tests:** 119 passed (8 suites) — up from 116 (3 new tests)
- **Build:** Compiled successfully
- **Lint:** 0 errors (11 pre-existing warnings)

### Tasks Completed (4/4)

1. **Add 4 new fields to UserProfile model** — `formSubmittedAt` (Date), `skillsToGain`, `questionsComments`, `teachingExpertise` (all string, trimmed)
2. **Update bulk import API** — Zod schema accepts new optional fields; conditionally spread into `$set` to avoid overwriting with undefined
3. **Update frontend CSV parsing** — Remapped from 9-col to 13-col layout; added header row auto-detection; updated format guide text
4. **Update tests** — 3 new tests: survey fields saved, survey fields excluded when absent, formSubmittedAt parsed as Date

### Additional Work

- **UI fix on admin/members page:** Fixed search icon alignment (added `items-center` to flex container), fixed cohort dropdown background color (`bg-background` → `bg-white`), matched dropdown height to Input (`h-10`)
- **Sample data files:** Added Cohort (alternating Men/Women) and Role (blank) columns to both `.claude/planning/import_sample.csv` and `.tsv`; replaced all email domains with `merkos302.com` for testing safety
- **Database cleanup:** Deleted 72 invite codes from `courses-app-test` database to prepare for fresh import testing

### Breaking Changes

- **CSV format is now 13 columns** — Old 9-column format no longer supported. This is acceptable since bulk import is admin-only and the source format is now standardized from Google Forms.

### Key Architecture Decisions

- New survey fields use **conditional spreading** (`...(value ? { field: value } : {})`) in the MongoDB `$set` to avoid overwriting existing data with undefined/null
- `formSubmittedAt` stored as `Date` in MongoDB — the API parses the string with `new Date()`
- Header row detection checks for "timestamp" or ("name" AND "email") in the first line (case-insensitive)

### What Was NOT Completed

- End-to-end manual testing with the sample CSV/TSV data through the running app (invite codes were cleared from test DB, ready for import testing)
- CLAUDE.md was not updated with the new fields/column schema (should be updated on commit)

### Tips for Future Developers

- The sample data in `.claude/planning/` uses `merkos302.com` emails — safe to import into any environment
- When testing, the TSV format is cleaner for pasting since it avoids CSV quoting issues with embedded commas in survey responses
- The preview table intentionally does NOT show the 3 new survey columns — they're informational and not worth the screen real estate
