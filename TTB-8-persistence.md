# TTB-8: Persist tasks across page refreshes

| Field        | Value                       |
| ------------ | --------------------------- |
| Type         | Story                       |
| Status       | Done                        |
| Priority     | High                        |
| Fix Version  | 1.0.0                       |
| Epic Link    | TTB-0                       |
| Reporter     | Priya Mehta (Product)       |
| Assignee     | Sam Rivera                  |
| Labels       | mvp, persistence, fake-api  |

## User story

> As a teammate, I want my tasks to still be there when I refresh the page or come back tomorrow so I don't have to re-enter them every time.

## Description

v1.0.0 has no real backend. We persist tasks in `localStorage` behind a small async API (`src/api/fakeTaskApi.ts`) so that v1.1 can swap in a real HTTP client without touching the components. The fake API simulates a small network delay so the UI's loading / disabled states are exercised honestly.

Every mutation — create, update (including completion toggle), delete — must be persisted, not just reflected in component state.

## Acceptance Criteria

- [x] On first load with no saved data, the list is empty.
- [x] After creating, editing, completing, or deleting a task, refreshing the page shows the same final state.
  - Created tasks are still there.
  - Edited tasks still have their edits.
  - Completed tasks are still completed; uncompleted tasks are still uncompleted.
  - Deleted tasks are still gone.
- [x] The API surface is `getTasks() / createTask(input) / updateTask(id, updates) / deleteTask(id)`, all async.
- [x] The API returns after a small artificial delay so the UI's busy / disabled states get real exercise.
- [x] There is a single, easy-to-flip way to simulate a save failure for QA / development purposes (see TTB-9 for what the UI must do when that happens).

## Technical notes

- All four functions live in `src/api/fakeTaskApi.ts`.
- The UI must never assume that "I called the function" is the same as "the data was saved." Every mutating call needs to actually write through to `localStorage` before the Promise resolves.

## Linked issues

- **Related:** TTB-3 (delete), TTB-4 (completion), TTB-9 (failure feedback)
