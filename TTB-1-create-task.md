# TTB-1: Create a new task

| Field        | Value                       |
| ------------ | --------------------------- |
| Type         | Story                       |
| Status       | Done                        |
| Priority     | High                        |
| Fix Version  | 1.0.0                       |
| Epic Link    | TTB-0                       |
| Reporter     | Priya Mehta (Product)       |
| Assignee     | Alex Chen                   |
| Labels       | mvp, forms, validation      |

## User story

> As a teammate, I want to add a new task with a title, priority, and optional due date so that I can capture work I need to do.

## Description

The user fills in a small form at the top of the board. On submit, the task appears in the list immediately and is persisted so it survives a refresh.

The form should not let the user create obviously broken tasks (empty title, gibberish dates, etc.). Validation should happen client-side before we attempt to save.

## Acceptance Criteria

- [x] User can enter a title, pick a priority, and optionally pick a due date, then click **Add task**.
- [x] On success, the new task appears in the list.
- [x] After clicking Add, the form clears so the user can add another task quickly.
- [x] **Title is required.** A title made up entirely of whitespace is treated the same as an empty title and is rejected with a visible error message.
- [x] Priority must be one of `low`, `medium`, `high`. Default is `medium`.
- [x] Due date is optional. If provided, it must be **today or later** — past dates must be rejected with a visible error message.
- [x] Validation errors are shown inline near the form, not as a global toast.

## Technical notes

- Validation lives in `src/logic/taskValidation.ts` so it can be reused on edit (TTB-2) and unit-tested without React.
- Persistence flows through `src/api/fakeTaskApi.ts::createTask`.

## Linked issues

- **Blocks:** TTB-9 (success/error feedback)
- **Related:** TTB-2 (edit reuses the same validation)
