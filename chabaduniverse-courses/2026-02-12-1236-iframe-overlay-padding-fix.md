# iframe-overlay-padding-fix — Feb 12, 2026 12:36 PM

## Session Overview
- **Started:** 2026-02-12 12:36 PM
- **Ended:** 2026-02-12
- **Branch:** `design/iframe-overlay-padding-fix`
- **Type:** design (UX/UI design changes)
- **Base Branch:** `dev`

## Goals
- Reserve space for parent Valu Social app's floating controls (three-dots menu + chevron arrows) that overlay the top-right corner of the iframe
- Add right-padding to 3 header containers so rightmost elements (notification bell, user avatar, progress bar) aren't hidden behind the overlay

## Git Summary
- **Total files changed:** 3 (+ session file)
- **Commits made:** 0 (uncommitted changes)

### Changed Files
| File | Change | Description |
|------|--------|-------------|
| `components/Header.tsx` | Modified | Changed `px-4 sm:px-6 lg:px-8` to `pl-4 sm:pl-6 lg:pl-8 pr-28` on inner nav container |
| `components/admin/AdminHeader.tsx` | Modified | Changed `px-4 ... sm:px-6 lg:px-8` to `pl-4 ... sm:pl-6 lg:pl-8 pr-28` on header element |
| `app/courses/[courseId]/learn/page.tsx` | Modified | Changed `p-4` to `py-4 pl-4 pr-28` on course player top bar |

## Key Accomplishments
- Added `pr-28` (112px) right-padding to all 3 full-width header bars to clear Valu Social's floating iframe overlay controls

## Features Implemented
- Learner header: notification bell + user avatar now clear the floating controls
- Admin header: notification bell + user avatar now clear the floating controls
- Course player top bar: progress bar + percentage now clear the floating controls

## Problems Encountered and Solutions
1. **Initial `pr-20` too small** — First attempt used `pr-20` (80px) but screenshots showed the overlay was wider. Bumped to `pr-28` (112px).
2. **Tailwind responsive `px-*` overriding `pr-*`** — Adding `pr-28` alongside `px-4 sm:px-6 lg:px-8` didn't work because responsive `sm:px-6` and `lg:px-8` set both left AND right padding, overriding the base `pr-28` at those breakpoints. **Solution:** Replaced `px-*` with `pl-*` (left-only) so responsive variants only affect the left side, leaving `pr-28` uncontested. For the course player, replaced `p-4` (all sides) with `py-4 pl-4` for the same reason.

## Lessons Learned
- Tailwind's `px-*` sets both `padding-left` and `padding-right`. Responsive variants like `sm:px-6` will override a non-responsive `pr-*` because media query utilities come later in the CSS. To set different left/right padding, use explicit `pl-*` and `pr-*` instead of `px-*`.

## What Wasn't Completed
- Visual verification in the live iframe (user tested but session ended before final confirmation of the `pl-*` fix)

## Tips for Future Developers
- The parent Valu Social app overlays floating controls (~112px wide) in the top-right corner of the iframe. Any new full-width header bars at the top of the viewport need `pr-28` to avoid overlap.
- Page content uses centered `max-w-*` containers and doesn't need this fix.
- If the overlay size changes, adjust the `pr-28` value in all 3 files.

## Build Status
- `npm run build` — passed
- `npm run lint` — 0 errors (10 pre-existing warnings)
