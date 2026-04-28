# TTB-5: Filter tasks by All / Active / Completed

| Field        | Value                  |
| ------------ | ---------------------- |
| Type         | Story                  |
| Status       | Done                   |
| Priority     | Medium                 |
| Fix Version  | 1.0.0                  |
| Epic Link    | TTB-0                  |
| Reporter     | Priya Mehta (Product)  |
| Assignee     | Morgan Lee             |
| Labels       | mvp, filtering         |

## User story

> As a teammate, I want to filter the list to only Active or only Completed tasks so I can focus on what's left or review what I finished.

## Description

A simple three-tab filter — **All**, **Active**, **Completed** — sits above the list. The selected filter is visually highlighted. Filtering should compose cleanly with search (TTB-6) and priority sort (TTB-7).

The data model already has a notion of "hidden" tasks via the optional `archived` flag on `Task`. Even though we don't expose archive in the UI yet (it's planned for v1.1), every filter view must hide archived tasks today so we don't accidentally leak them once that feature ships.

## Acceptance Criteria

- [x] Three filter buttons are visible: **All**, **Active**, **Completed**. The currently selected one is visually highlighted.
- [x] **All** shows every non-archived task.
- [x] **Active** shows non-archived tasks where `completed === false`.
- [x] **Completed** shows non-archived tasks where `completed === true`. Archived tasks must **not** appear here either.
- [x] Filter selection persists while the user is on the page (does not need to survive a refresh in 1.0.0).
- [x] Filter composes correctly with search (TTB-6) and priority sort (TTB-7) — the visible list is `filter -> search -> sort` applied in order.

## Technical notes

- Filtering logic lives in `src/logic/taskFiltering.ts` so it can be unit-tested in isolation.
- Use a single `isVisible(task)` helper consistently across all three branches so adding new "hidden" states (deleted, archived, snoozed, ...) is a one-line change.

## Linked issues

- **Related:** TTB-4 (completion drives this filter), TTB-6 (search), TTB-7 (sort)
