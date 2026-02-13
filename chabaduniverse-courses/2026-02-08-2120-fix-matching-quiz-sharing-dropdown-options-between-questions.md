# Session: Fix Matching Quiz Shared Dropdown Options Between Questions

**Started:** 2026-02-08 ~21:20
**Ended:** 2026-02-08 ~21:25
**Duration:** ~5 minutes
**Branch:** main (not yet on feature branch)

---

## Git Summary

- **Total files changed:** 1 (modified)
- **Changed files:**
  - `components/learner/QuizPlayer.tsx` (modified) — added `key` prop to `<MatchingQuestion>`
- **Commits made:** 0 (pending save)
- **Final git status:** 1 file modified, uncommitted

## Task Summary

- **Total tasks:** 1
- **Completed:** 1
- **Remaining:** 0

### Completed Tasks
1. Added `key={currentQuestion.id || currentQuestionIndex}` to `<MatchingQuestion>` in QuizPlayer.tsx (line 306)

## Key Accomplishments

- Fixed a bug where quizzes with 2+ matching questions shared dropdown options between questions
- All verification checks passed: 149 tests, build success, 0 lint errors

## Problem & Solution

**Bug:** When a quiz has two or more matching questions, navigating from question 1 to question 2 shows question 1's right-side options in the dropdown instead of question 2's own options.

**Root Cause:** `MatchingQuestion` uses `useState(() => shuffle(...))` to shuffle right-side items. The `useState` initializer only runs on mount. When `QuizPlayer` switches between questions, React reuses the same `MatchingQuestion` component instance (same position in the render tree), so the shuffle initializer never re-runs — `shuffledRightItems` stays stale from question 1.

**Fix:** Added `key={currentQuestion.id || currentQuestionIndex}` to the `<MatchingQuestion>` JSX element. This forces React to fully unmount and remount the component when switching between questions, causing `useState` to reinitialize with the correct `matchingPairs`.

## Breaking Changes

None.

## Dependencies Added/Removed

None.

## Configuration Changes

None.

## Lessons Learned

- When React components use `useState` with initializer functions that depend on props, switching props without changing component identity (key) will NOT re-run the initializer. Adding a `key` prop tied to the changing data forces remount.

## What Wasn't Completed

Everything was completed.

## Tips for Future Developers

- If other quiz question types exhibit similar stale-state issues when navigating between questions of the same type, apply the same `key` prop pattern.
- The `OrderingQuestion` component may have a similar issue if it uses `useState` initializers dependent on props — worth checking if reported.
