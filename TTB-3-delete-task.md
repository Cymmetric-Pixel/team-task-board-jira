# TTB-3: Delete a task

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

> As a teammate, I want to delete a task I no longer care about so that my list stays focused on what's actually relevant.

## Description

Each task has a **Delete** button. Clicking it removes the task from the visible list and from persistence so it does not come back on refresh.

For 1.0.0 this is a hard delete — there is no trash, no undo. We keep the door open for soft-delete / archive in a later release (see TTB-5 acceptance criteria for how filters interact with hidden states).

## Acceptance Criteria

- [x] Clicking **Delete** on a task removes it from the visible list immediately.
- [x] **The deletion is persisted.** After a full page refresh, the task is still gone.
- [x] Deleting one task does not affect any other task's title, priority, due date, or completion state.
- [x] Deleting the last task in the list shows the empty-state message.

## Technical notes

- Goes through `src/api/fakeTaskApi.ts::deleteTask`, which is responsible for both updating the in-memory list returned to the UI **and** writing the new list back to `localStorage`.

## Linked issues

- **Related:** TTB-8 (persistence), TTB-9 (success/error feedback)
