# TTB-0: [EPIC] Team Task Board v1.0.0

| Field        | Value                       |
| ------------ | --------------------------- |
| Type         | Epic                        |
| Status       | Done                        |
| Priority     | High                        |
| Fix Version  | 1.0.0                       |
| Reporter     | Priya Mehta (Product)       |
| Assignee     | Jordan Kim (Tech Lead)      |
| Labels       | mvp, productivity, internal |

## Summary

Ship the first internal release of **Team Task Board**, a lightweight personal task list teams can use to track day-to-day work without standing up a heavier tool. v1.0.0 is the MVP: single user, browser-only persistence, no sharing, no accounts.

## Goals

- Give every teammate a simple place to capture, prioritize, and check off work in their browser.
- Validate the core interaction model (add / edit / complete / delete + filter + search) before investing in a backend.
- Establish a clean enough codebase that v1.1 (real backend, multi-user) is a small lift.

## Non-goals (explicitly out of scope for 1.0.0)

- Real backend / API.
- Authentication, sharing, or multi-user collaboration.
- Recurring tasks, subtasks, tags, attachments.
- Mobile-native apps.
- Notifications / reminders.
- Drag-and-drop reordering.

## Stories in this epic

| Key    | Title                                              |
| ------ | -------------------------------------------------- |
| TTB-1  | Create a new task                                  |
| TTB-2  | Edit an existing task                              |
| TTB-3  | Delete a task                                      |
| TTB-4  | Toggle task completion                             |
| TTB-5  | Filter tasks by All / Active / Completed           |
| TTB-6  | Search tasks by title                              |
| TTB-7  | Sort tasks by priority                             |
| TTB-8  | Persist tasks across page refreshes                |
| TTB-9  | Show success / error feedback for save operations  |
