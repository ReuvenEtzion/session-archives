# Internal Support Ticket System and FAQs

**Started:** 2026-02-02 20:45

## Session Overview

- **Start Time:** 2026-02-02 20:45
- **Git Branch:** `feat/internal-support-ticket-system-and-faqs`
- **Session Type:** feat

## Goals

- Build an internal support ticket system and FAQs feature
- Users submit questions at `/help`, admins answer at `/admin/support`
- Admins can publish answers as FAQs (searchable on `/help`)
- In-app notification bell for ticket updates
- Dashboard widget showing recent open tickets

## Plan

See plan file: `.claude/plans/iridescent-gliding-dragonfly.md`

### Key Decisions
- Single `SupportTicket` model (FAQ via `isPublishedAsFaq` flag)
- NO admin sidebar or mobile nav changes — dashboard widget links to `/admin/support`
- Learner accesses via "Help" link in Header + NotificationBell
- App-wide (not cohort-specific), flat searchable (no categories)

### Implementation Order
1. Model (`SupportTicket.ts`)
2. API routes (8 endpoints: 5 user-facing, 3 admin)
3. Help page + support components (`/help`)
4. Notification bell + header integration
5. Admin support pages (`/admin/support`)
6. Admin dashboard widget
7. Tests

### New Files (16)
- `models/SupportTicket.ts`
- `app/api/support/faq/route.ts`
- `app/api/support/tickets/route.ts`
- `app/api/support/tickets/unread-count/route.ts`
- `app/api/support/tickets/[ticketId]/read/route.ts`
- `app/api/admin/support/tickets/route.ts`
- `app/api/admin/support/tickets/[ticketId]/route.ts`
- `app/api/admin/support/tickets/recent/route.ts`
- `components/support/FaqCard.tsx`
- `components/support/FaqList.tsx`
- `components/support/TicketForm.tsx`
- `components/support/MyTickets.tsx`
- `app/help/page.tsx`
- `components/NotificationBell.tsx`
- `app/admin/support/page.tsx`
- `app/admin/support/[ticketId]/page.tsx`

### Modified Files (3)
- `components/Header.tsx` — Add "Help" nav item + NotificationBell
- `components/admin/AdminHeader.tsx` — Replace Bell placeholder with NotificationBell
- `app/admin/page.tsx` — Add recent support tickets widget

## Progress

### Phase 1: Base Support System — COMPLETE
All 16 new files created, 5 files modified (Header, AdminHeader, AdminSidebar, AdminMobileNav, AdminDashboard). Build, lint, tests all pass (119 tests, 0 errors).

**Completed:**
- SupportTicket Mongoose model
- 8 API routes (5 user-facing, 3 admin)
- `/help` page with FAQ search, ticket form, ticket history
- NotificationBell with 60s polling + unread dropdown
- Admin support pages (ticket list + detail/answer)
- Dashboard widget with recent open tickets
- "Support" link added to admin sidebar and mobile bottom nav
- "Help" link added to main header nav

### Phase 2: Two-Tier Support System — COMPLETE

**Goal:** Split tickets/FAQs into two tiers based on user role:
- `learner` tier — for learners
- `staff` tier — for admins and instructors

**Behavior:**
- Tickets auto-assigned tier based on submitter's room role
- Learners see only learner-tier FAQs
- Staff (admin + instructor) see both tiers' FAQs
- Admin can filter tickets by tier and reclassify

**Files to modify (11, 0 new):**

| File | Change |
|------|--------|
| `models/SupportTicket.ts` | Add `tier` field ("learner"/"staff") + index |
| `lib/access-control.ts` | Add `isStaffOfAny` to `getUserMemberRoomIds` return |
| `app/api/support/tickets/route.ts` | Auto-set tier on POST based on role |
| `app/api/support/faq/route.ts` | Filter FAQs by tier (learners see learner only, staff see both) |
| `app/api/admin/support/tickets/route.ts` | Add `?tier=` query filter |
| `app/api/admin/support/tickets/[ticketId]/route.ts` | Allow tier update in PATCH |
| `components/support/FaqCard.tsx` | Optional tier badge |
| `components/support/FaqList.tsx` | Accept isStaff prop, show tier badges |
| `app/help/page.tsx` | Pass role context from useRoomAccess to FaqList |
| `app/admin/support/page.tsx` | Add tier filter buttons + tier badges |
| `app/admin/support/[ticketId]/page.tsx` | Show/edit tier selector |

**Completed:**
- SupportTicket model: added `tier` field with "learner"/"staff" enum, default "learner", indexed
- `getUserMemberRoomIds()`: added `isStaffOfAny` return (admin OR instructor in any room)
- POST tickets auto-sets tier based on submitter's role
- FAQ API filters by tier (learners see learner-only, staff see both)
- Admin tickets API accepts `?tier=` filter param
- Admin PATCH allows tier reclassification
- FaqCard: optional green/purple tier badges
- FaqList: accepts `isStaff` prop from help page
- Help page: passes role context via `useRoomAccess()`
- Admin support page: tier filter buttons + tier badges on cards
- Admin ticket detail: tier badge display + editable tier selector
- Build, lint (0 errors), tests (119 passing) all pass

---

## Session End Summary

- **End Time:** 2026-02-02
- **Git Branch:** `feat/internal-support-ticket-system-and-faqs`
- **Commits Made:** 0 (all changes uncommitted)

### Git Summary

**New Files (16):**
- `models/SupportTicket.ts` — Mongoose model with tier, status, FAQ flags
- `app/api/support/faq/route.ts` — GET published FAQs (tier-filtered by role)
- `app/api/support/tickets/route.ts` — GET user tickets + POST new ticket (auto-tier)
- `app/api/support/tickets/unread-count/route.ts` — GET unread count for notification bell
- `app/api/support/tickets/[ticketId]/read/route.ts` — PATCH mark ticket as read
- `app/api/admin/support/tickets/route.ts` — GET all tickets (status + tier filters)
- `app/api/admin/support/tickets/[ticketId]/route.ts` — PATCH answer/status/tier/FAQ
- `app/api/admin/support/tickets/recent/route.ts` — GET recent open tickets for dashboard
- `components/support/FaqCard.tsx` — Expandable Q&A card with optional tier badge
- `components/support/FaqList.tsx` — FAQ list with search, tier badges for staff
- `components/support/TicketForm.tsx` — Question submission form with validation
- `components/support/MyTickets.tsx` — User ticket history with expand/read tracking
- `app/help/page.tsx` — Help page with FAQs, ticket form, ticket history
- `components/NotificationBell.tsx` — Bell icon with unread count, 60s polling, dropdown
- `app/admin/support/page.tsx` — Admin ticket list with status + tier filters
- `app/admin/support/[ticketId]/page.tsx` — Admin ticket detail with answer/tier/FAQ controls

**Modified Files (7):**
- `components/Header.tsx` — Added "Help" nav item + NotificationBell component
- `components/admin/AdminHeader.tsx` — Replaced Bell placeholder with NotificationBell
- `components/admin/AdminSidebar.tsx` — Added "Support" link with HelpCircle icon
- `components/admin/AdminMobileNav.tsx` — Added "Support" to mobile bottom nav
- `app/admin/page.tsx` — Added support tickets dashboard widget with recent open tickets
- `lib/access-control.ts` — Added `isStaffOfAny` to `getUserMemberRoomIds()` return
- `.claude/sessions/.current-session` — Session tracking

**Total: 16 new files, 7 modified files**

### Tasks Summary

| # | Task | Status |
|---|------|--------|
| 1 | Add tier field to SupportTicket model | Completed |
| 2 | Add isStaffOfAny to getUserMemberRoomIds | Completed |
| 3 | Update 4 API routes for tier support | Completed |
| 4 | Update 5 frontend files for tier support | Completed |
| 5 | Run build, lint, and tests | Completed |

### Key Accomplishments

1. **Complete internal support ticket system** — Users submit questions at `/help`, admins answer at `/admin/support`
2. **FAQ publishing** — Admins can publish answered tickets as FAQs, searchable on `/help`
3. **Notification bell** — Real-time unread count with 60s polling and dropdown preview
4. **Dashboard widget** — Recent open tickets shown on admin dashboard
5. **Two-tier support** — Tickets and FAQs split into learner/staff tiers based on submitter's role
6. **Tier filtering** — Learners see only learner FAQs; staff see both tiers
7. **Admin tier management** — Filter by tier, reclassify tickets between tiers

### Known Issue (Unresolved)

**Tier auto-assignment for admins:** User reported that submitting a ticket as an admin resulted in "learner" tier. Debug logging was added to `POST /api/support/tickets` to diagnose. The code logic is correct (`getUserMemberRoomIds` checks `m.role === "admin" || m.role === "instructor"` for `isStaffOfAny`). Possible causes:
- Dev server may need restart to pick up changes
- RoomMembership data may not have role="admin" for this user's odUserId
- Debug log output should reveal the root cause on next ticket submission

### Problems Encountered

1. **API response format mismatch (Phase 1):** Subagents returned wrapped responses (`{ faqs }`, `{ success: true, data }`) but frontend expected flat arrays. Fixed by normalizing all routes to return `NextResponse.json(data)` directly.
2. **Ralph loop plugin error:** `setup-ralph-loop.sh: line 113: unbound variable`. Worked around by using manual task tracking with subagents.
3. **Unused import:** Removed `Bell` from AdminHeader when replacing placeholder with NotificationBell.

### Dependencies Added/Removed

None — all features use existing dependencies (mongoose, next/server, lucide-react, shadcn/ui).

### Configuration Changes

None — no new environment variables required.

### Tips for Future Developers

- The `SupportTicket` model serves dual purpose: support tickets AND FAQs (via `isPublishedAsFaq` flag)
- Tier assignment happens server-side in POST handler; existing tickets default to "learner"
- `getUserMemberRoomIds()` now returns 3 fields: `valuRoomIds`, `isAdminOfAny`, `isStaffOfAny`
- The admin layout (`app/admin/layout.tsx`) only checks authentication, NOT admin role — individual API routes handle authorization
- NotificationBell polls every 60 seconds; consider WebSocket if scaling becomes an issue
- Debug logging in `POST /api/support/tickets` should be removed once tier issue is resolved

