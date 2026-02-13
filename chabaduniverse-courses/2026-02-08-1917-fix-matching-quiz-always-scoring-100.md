# Fix matching quiz always scoring 100%
**Started:** 2026-02-08 19:17 EST

## Session Overview
- **Start Time:** 2026-02-08 19:17 EST
- **Git Branch:** `fix/fix-matching-quiz-always-scoring-100`
- **Session Type:** fix

## Goals
- Fix bug where matching quiz questions always score 100% regardless of answer correctness
- Root cause: `MatchingQuestion` stores indices into a locally-shuffled array, but `QuizPlayer` grading logic can't access the shuffled order — it only checks if all items are matched (`v >= 0`), never verifying correctness
- Fix: change answer format from indices (`number[]`) to text values (`string[]`) so grading can compare against correct `matchingPairs`

## Plan

### File 1: `components/learner/quiz/MatchingQuestion.tsx`
- Change answer type from `number[]` to `string[]`
- Store actual text value of selected right item instead of index
- Default answers: `fill("")` instead of `fill(-1)`
- Matched styling: check `!== ""` instead of `>= 0`

### File 2: `components/learner/QuizPlayer.tsx` (~lines 101-115)
- Replace completion-based grading with correctness checking
- Compare each user answer text against correct `pair.right` (case-insensitive)
- Partial credit proportional to correct matches (consistent with ordering questions)

## Progress
- [x] Fix matching quiz scoring bug
- [x] Fix quiz question validation error on save

## Session End Summary

### Duration
- **Started:** 2026-02-08 19:17 EST
- **Ended:** 2026-02-08 ~19:40 EST

### Git Summary
- **Branch:** `fix/fix-matching-quiz-always-scoring-100`
- **Commits made:** 0 (uncommitted changes)
- **Files changed:** 4 (+ 1 session file)
  - `M` `components/learner/quiz/MatchingQuestion.tsx` — Answer format: indices → text values
  - `M` `components/learner/QuizPlayer.tsx` — Grading logic: completion check → correctness check; added `string[]` to `AnswerValue` type
  - `M` `app/admin/courses/[courseId]/lectures/[lectureId]/edit/page.tsx` — Frontend validation for empty quiz question text
  - `M` `components/admin/FileUpload.tsx` — (pre-existing uncommitted change, not from this session)

### Key Accomplishments

**Bug Fix 1: Matching quiz always scoring 100%**
- **Root cause:** `MatchingQuestion` stored answer indices into a locally-shuffled array, but `QuizPlayer`'s grading logic couldn't access the shuffled order. The grading code only checked if all items had been matched (`v >= 0`), never verifying correctness.
- **Fix:** Changed answer format from `number[]` (indices) to `string[]` (text values). Now `handleSelect` stores the actual text of the selected right item (`shuffledRightItems[rightIndex]`) instead of the index. Grading compares each user answer text against `pair.right` with case-insensitive matching, awarding partial credit proportional to correct matches.
- **Files:** `MatchingQuestion.tsx`, `QuizPlayer.tsx`

**Bug Fix 2: Quiz question save validation error (500)**
- **Root cause:** Mongoose `required: true` on the `question` String field rejects empty strings. When an admin adds a quiz question and saves before typing question text, the API returns a 500 error with no user-friendly message.
- **Fix:** Added frontend validation in `handleSave` that checks all quiz questions have non-empty question text before sending the PATCH request. Shows a toast like "Question 1 is missing question text".
- **File:** `edit/page.tsx`

### Problems Encountered
- TypeScript build errors after changing answer type from `number[]` to `string[]`:
  1. `answer as string[]` fails because `AnswerValue` union didn't include `string[]` — fixed by casting through `unknown` and adding `string[]` to the `AnswerValue` type
  2. The `selectedAnswer` prop was still cast as `number[] | null` — changed to `string[] | null`

### Breaking Changes
- **Answer format change:** Matching question answers stored in `UserProgress.quizAttempts[].answers` will now be `string[]` instead of `number[]`. Any previously stored matching quiz attempts used index-based answers and would not grade correctly if re-evaluated. This is acceptable since the old grading was always 100% anyway.

### Verification
- `npm test` — 149 tests pass (9 suites)
- `npm run build` — Compiles successfully
- `npm run lint` — 0 errors (10 pre-existing warnings)

### Dependencies Added/Removed
- None

### Configuration Changes
- None

### Tips for Future Developers
- The `AnswerValue` type in `QuizPlayer.tsx` is `number | number[] | string | string[] | null` — if adding new question types that use different answer formats, update this union type
- Matching question answers are stored as `string[]` where index = left item position, value = selected right item text. Grading is case-insensitive with partial credit.
- The `<select>` in `MatchingQuestion.tsx` maps text values back to shuffled indices for display via `indexOf` — this works because right-side values are unique per question
