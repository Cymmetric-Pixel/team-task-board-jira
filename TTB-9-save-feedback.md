# TTB-9: Show success / error feedback for save operations

| Field        | Value                       |
| ------------ | --------------------------- |
| Type         | Story                       |
| Status       | Done                        |
| Priority     | High                        |
| Fix Version  | 1.0.0                       |
| Epic Link    | TTB-0                       |
| Reporter     | Priya Mehta (Product)       |
| Assignee     | Alex Chen                   |
| Labels       | mvp, ux, error-handling     |

## User story

> As a teammate, I want clear feedback when an action saves (or doesn't) so that I can trust the app and know whether I need to retry.

## Description

Saving anything (create, edit, delete, toggle complete) goes through the fake API, which can fail. The UI must tell the truth about what happened — a green confirmation banner on success, a red error banner on failure. Banners should auto-dismiss after a few seconds so they don't pile up.

A green banner should **only** appear after a save actually succeeded. Showing a success banner for a failed save would make users believe data was saved that wasn't, which is worse than showing no banner at all.

## Acceptance Criteria

- [x] After a successful save (create / edit / delete / toggle), a green banner appears with a short confirmation message.
- [x] After a failed save (the API rejects), a red banner appears with a short error message describing what went wrong.
- [x] A success banner is **never** shown for a failed save, even if the error is caught and logged.
- [x] Banners auto-dismiss after roughly 3 seconds.
- [x] Only one banner is visible at a time — a new banner replaces the previous one.

## How to exercise the failure path

The fake API in `src/api/fakeTaskApi.ts` exposes a `SIMULATE_FAILURE` constant. Flip it to `true`, reload, and try to save — every save call should now reject. Verify both branches of this story.

## Technical notes

- The banner state and lifecycle live in `App.tsx`.
- `try / catch` around every mutating call. The `catch` branch must set an error banner, not a success banner.

## Linked issues

- **Related:** TTB-1, TTB-2, TTB-3, TTB-4, TTB-8
