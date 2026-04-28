# TTB-2: Edit an existing task

| Field        | Value                  |
| ------------ | ---------------------- |
| Type         | Story                  |
| Status       | Done                   |
| Priority     | Medium                 |
| Fix Version  | 1.0.0                  |
| Epic Link    | TTB-0                  |
| Reporter     | Priya Mehta (Product)  |
| Assignee     | Alex Chen              |
| Labels       | mvp, forms             |

## User story

> As a teammate, I want to edit a task's title, priority, or due date so that I can correct mistakes or update plans without re-creating it.

## Description

Each task in the list has an **Edit** button that opens an inline edit row with the same fields as the create form. **Save** commits the change. **Cancel** discards it. The same validation rules from TTB-1 apply.

## Acceptance Criteria

- [x] Clicking **Edit** on a task reveals an inline editor with the current title, priority, and due date pre-filled.
- [x] Clicking **Save** updates the task in the list and persists the change.
- [x] Clicking **Cancel** closes the editor and discards changes.
- [x] Edit reuses the same validation rules as create (see TTB-1) — whitespace-only titles, invalid priorities, and past due dates are all rejected with an inline error.
- [x] The task's `updatedAt` timestamp is bumped on save.

## Technical notes

- Editor state is local to `TaskItem.tsx` until the user saves.
- On save the parent calls `updateTask(id, updates)` from `src/api/fakeTaskApi.ts`.

## Linked issues

- **Depends on:** TTB-1 (validation)
- **Related:** TTB-9 (success/error feedback)
