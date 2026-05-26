Design Analysis
Created Monday 25 May 2026


## Follow up with an Engineer:

#### failure simulation:
In TTB-9: The fake API in src/api/fakeTaskApi.ts exposes a SIMULATE_FAILURE constant
Will the v1.1 API have similar means to simulate failures?

#### task prioritization edge case:
In TTB-7 : "Within the same priority, tasks keep their insertion order (stable sort)."
Is this desired behavior (something to test and enforce) or simply how things happen to be sorted in this edge case? The user story focuses on priority, and  TTB-0 mentions Drag-and-drop reordering as a potential future feature.


## TTB-0 EPIC
From TTB-0 - the epic that broadly describes the project, it looks to be a simple todo app. Tasks only, no tags or recurrance, no API (browser persistence only), no accounts.

TTB-0 clearly establishes that many things are out of the scope of version 1.0.0, but that the goal is to establish a clean enough codebase to build on (then going on to generally suggest that v1.1 will include a real backend and authentication).


## TTB-1 - Create Task
User can fill in a small form, submit it, task appears in the list and persists through refresh.
Client side validation for "obviously broken tasks"

### Full acceptance criteria:
* User can enter a title, pick a priority, and optionally pick a due date, then click Add task.
* On success, the new task appears in the list.
* After clicking Add, the form clears so the user can add another task quickly.
* Title is required. A title made up entirely of whitespace is treated the same as an empty title and is rejected with a visible error message.
* Priority must be one of low, medium, high. Default is medium.
* Due date is optional. If provided, it must be today or later — past dates must be rejected with a visible error message.
* Validation errors are shown inline near the form, not as a global toast.

### Smoke Test Requirements:
- User Can create a task
- Task persists through refresh


## TTB-2 - Edit Task
Each task has an edit button that allows inline editing with SAVE and CANCEL options
Same validation as ttb-1

Acceptance Criteria:
* Clicking Edit on a task reveals an inline editor with the current title, priority, and due date pre-filled.
* Clicking Save updates the task in the list and persists the change.
* Clicking Cancel closes the editor and discards changes.
* Edit reuses the same validation rules as create (see TTB-1) — whitespace-only titles, invalid priorities, and past due dates are all rejected with an inline error.
* The task's updatedAt timestamp is bumped on save.

### Smoke Test Requirements
- Can edit and save, changes appear and persist through refresh
- Can edit and cancel, changes discarded

## TTB-3 - Delete Task
Each task has a delete button, clicking it removes the task from the visible list, and from persistence.
(In v1.0.0 we're deleting with no recovery, in the future we may soft-delete or archive, leaving the door open for that)

Acceptance Criteria:
* Clicking Delete on a task removes it from the visible list immediately.
* The deletion is persisted. After a full page refresh, the task is still gone.
* Deleting one task does not affect any other task's title, priority, due date, or completion state.
* Deleting the last task in the list shows the empty-state message.

### Smoke Test Requirements:
- Can delete a task, task disappears from list and does not reappear when refreshing the page.

## TTB-4 - Toggle Completion
Each task has a completion checkbox. The completion status for each task can be toggled, and its completion state persists through refresh

Acceptance Criteria:
* Clicking the checkbox on a task flips its completion state.
* Completed tasks are visually distinguished (e.g. strikethrough title).
* Toggling a task complete or incomplete is persisted. After a full page refresh, the task is still in the same completion state the user left it in.
* Toggling one task does not change the completion state of any other task.
* Toggling completion bumps the task's updatedAt timestamp.

### Smoke Test Requirements:
- User can set a task to completed, this state persists through refresh
- User can set a task to incomplete, this state persists through refresh

## TTB-5 - Filter Tasks
A three-tab filter sits above the task list - the options are all, active, completed. The selected tab is highlighted. Filtering composes cleanly with the search feature from ttb-6

Acceptance Criteria:
* Three filter buttons are visible: All, Active, Completed. The currently selected one is visually highlighted.
* All shows every non-archived task.
* Active shows non-archived tasks where completed === false.
* Completed shows non-archived tasks where completed === true. Archived tasks must not appear here either.
* Filter selection persists while the user is on the page (does not need to survive a refresh in 1.0.0).
* Filter composes correctly with search (TTB-6) and priority sort (TTB-7) — the visible list is filter -> search -> sort applied in order.

### Smoke Test Requirements:
- User can select the all, active, and complete tabs to filter tasks by status


## TTB-6 - Search Tasks
A search box sits above the task list - any text the user types into the search box is used to filter the task list by title. If the search box is empty, all tasks are in scope.

Acceptance Criteria:
* Typing in the search box narrows the list as the user types (no submit button needed).
* Search matches if the typed text appears anywhere inside the task title (substring match).
* Search is case-insensitive. Typing report finds a task titled Submit Report. Typing REPORT finds the same task.
* Clearing the search box restores the full list (subject to the active filter).
* Search composes with the active filter (TTB-5) and sort (TTB-7).

### Smoke Test Requirements:
User can enter text into the search box to find tasks with matching text in the title
Tasks are excluded if they don't contain the text in the search box


## TTB-7 - Priority Sort
Tasks are sorted by high to low. Within the same priority, tasks keep their insertion order.

Acceptance Criteria:
* Visible tasks are sorted High > Medium > Low regardless of the order they were created in.
* Sort is stable: two tasks with the same priority keep the order they were added.
* Sort is applied after filter (TTB-5) and search (TTB-6).
* Sorting does not mutate the persisted task order — refreshing the page produces the same visible order.

### Smoke Test Requirements:
- Tasks are sorted from high priority (top of list) to low priority (bottom of list)


## TTB-8 - Persistence
This is a stopgap feature - we use localstorage behind a small async api to persist tasks through refresh - this will essentially hack persistence into place in a way that the user can see before building a robust and full-featured API.
Every mutation - create, update, deleted - must be persisted through refresh.

Acceptance Criteria:
* On first load with no saved data, the list is empty.
* After creating, editing, completing, or deleting a task, refreshing the page shows the same final state.
    * Created tasks are still there.
    * Edited tasks still have their edits.
    * Completed tasks are still completed; uncompleted tasks are still uncompleted.
    * Deleted tasks are still gone.
* The API surface is getTasks() / createTask(input) / updateTask(id, updates) / deleteTask(id), all async.
* The API returns after a small artificial delay so the UI's busy / disabled states get real exercise.
* There is a single, easy-to-flip way to simulate a save failure for QA / development purposes (see TTB-9 for what the UI must do when that happens).

### Smoke Test Requirements:
- Create and edit task actions are immediately reflected in the task list and persist through refresh

## TTB-9 - Save Feedback
When saving anything (create, edit, delete, toggle completion, etc), the user should be given feedback on whether the action succeeded or failed.
This should be presented through red or green banners that appear after the action is completed, and then disappear shortly thereafter.

Acceptance Criteria:
* After a successful save (create / edit / delete / toggle), a green banner appears with a short confirmation message.
* After a failed save (the API rejects), a red banner appears with a short error message describing what went wrong.
* A success banner is never shown for a failed save, even if the error is caught and logged.
* Banners auto-dismiss after roughly 3 seconds.
* Only one banner is visible at a time — a new banner replaces the previous one.

### Smoke Test Requirements
- A successful action results in a green banner stating the action succeeded, which disappears after about 3 seconds
- A failed action results in a red banner stating the action failed, which disappears after about 3 seconds


## Feature Tests:

### Task Creation
confirm inline messages (no success or failure toast element) appears for the following cases:
- attempt to create a task without a title
- confirm priority is medium by default (attempt to create without a priority if the ui allows)
- attempt to create with due date in the past

### Task Editing
- confirm inline error messages (no success or failure toast elements) appear for the following cases:
- attempt to remove the title
- attempt to set a due date in the past


### Search Composition:
- Testing across a matrix of: task in/out of filter scope, test in/out of search scope
- Tasks are sorted high to low (high at the top of the list); this remains consistent when sorting, filtering, both, or neither.

### Persistence and Feedback:
- Confirm green success banners on all saveable actions - create, edit, delete, toggle
- Confirm green success banners do not "stack", if a successful actions should spawn a new green banner within the 3 second persistence period of another existing one, the new one replaces the old one
- Confirm presence of red failure banners on all failure cases
  - the mock API exposes a SIMULATE_FAILURE constant that can be used to test failure cases
  - follow up with devs to ensure v1.1 (real API) will also provide means to simulate failures
  - if this is not possible, consider using charles proxy or mitmproxy or similar - prefer simulated failure to avoid qa-engineering timesink
  - establish historical metrics on the reliability of failure simulation - how frequently (if at all) do we see bugs with actual failures that cannot be reproduced with simulated failures? - effort here should start light and scale if/when we see such inconsistencies


