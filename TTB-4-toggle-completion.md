# TTB-4: Toggle task completion

| Field        | Value                  |
| ------------ | ---------------------- |
| Type         | Story                  |
| Status       | Done                   |
| Priority     | High                   |
| Fix Version  | 1.0.0                  |
| Epic Link    | TTB-0                  |
| Reporter     | Priya Mehta (Product)  |
| Assignee     | Sam Rivera             |
| Labels       | mvp, persistence       |

## User story

> As a teammate, I want to mark a task complete (and uncomplete it if I changed my mind) so that I can see what's actually done.

## Description

Each task row has a checkbox. Toggling it flips the task's `completed` state. The change must persist across refreshes — completion is the single most important state in the app, since it's what drives the Active / Completed filters (TTB-5).

## Acceptance Criteria

- [x] Clicking the checkbox on a task flips its completion state.
- [x] Completed tasks are visually distinguished (e.g. strikethrough title).
- [x] Toggling a task complete or incomplete is **persisted**. After a full page refresh, the task is still in the same completion state the user left it in.
- [x] Toggling one task does not change the completion state of any other task.
- [x] Toggling completion bumps the task's `updatedAt` timestamp.

## Technical notes

- The toggle handler should ultimately call `updateTask(id, { completed })` so the change reaches `localStorage` via the fake API.
- Be careful not to leave the new state living only in component state.

## Linked issues

- **Related:** TTB-5 (Active/Completed filters depend on this), TTB-8 (persistence)
