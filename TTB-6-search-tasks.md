# TTB-6: Search tasks by title

| Field        | Value                  |
| ------------ | ---------------------- |
| Type         | Story                  |
| Status       | Done                   |
| Priority     | Medium                 |
| Fix Version  | 1.0.0                  |
| Epic Link    | TTB-0                  |
| Reporter     | Priya Mehta (Product)  |
| Assignee     | Morgan Lee             |
| Labels       | mvp, search            |

## User story

> As a teammate with a long list, I want to type part of a task title to narrow the list so I can find a task without scrolling.

## Description

A search box sits next to the filter buttons. As the user types, the visible list narrows to tasks whose title contains the typed text. Empty search shows everything (subject to the active filter and sort).

## Acceptance Criteria

- [x] Typing in the search box narrows the list as the user types (no submit button needed).
- [x] Search matches if the typed text appears anywhere inside the task title (substring match).
- [x] **Search is case-insensitive.** Typing `report` finds a task titled `Submit Report`. Typing `REPORT` finds the same task.
- [x] Clearing the search box restores the full list (subject to the active filter).
- [x] Search composes with the active filter (TTB-5) and sort (TTB-7).

## Technical notes

- Search logic lives in `src/logic/taskFiltering.ts` alongside filter so they can both be unit-tested as pure functions.

## Linked issues

- **Related:** TTB-5 (filter), TTB-7 (sort)
