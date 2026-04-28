# TTB-7: Sort tasks by priority

| Field        | Value                  |
| ------------ | ---------------------- |
| Type         | Story                  |
| Status       | Done                   |
| Priority     | Medium                 |
| Fix Version  | 1.0.0                  |
| Epic Link    | TTB-0                  |
| Reporter     | Priya Mehta (Product)  |
| Assignee     | Morgan Lee             |
| Labels       | mvp, sorting           |

## User story

> As a teammate, I want my list ordered by priority so the most important work is at the top and I don't have to think about what to do next.

## Description

The visible list is always sorted so that **High** priority tasks come first, then **Medium**, then **Low**. This is the default and only sort in 1.0.0 — no UI control to change it. Within the same priority, tasks keep their insertion order (stable sort).

## Acceptance Criteria

- [x] Visible tasks are sorted **High > Medium > Low** regardless of the order they were created in.
- [x] Sort is **stable**: two tasks with the same priority keep the order they were added.
- [x] Sort is applied after filter (TTB-5) and search (TTB-6).
- [x] Sorting does not mutate the persisted task order — refreshing the page produces the same visible order.

## Examples

| Created in this order                          | Should display as                              |
| ---------------------------------------------- | ---------------------------------------------- |
| Low "A", Medium "B", High "C"                  | High "C", Medium "B", Low "A"                  |
| High "A", High "B", Medium "C", Low "D"        | High "A", High "B", Medium "C", Low "D"        |
| Low "A", High "B", Low "C", Medium "D", High "E" | High "B", High "E", Medium "D", Low "A", Low "C" |

## Technical notes

- Sorting lives in `src/logic/taskSorting.ts` as a pure function so it can be unit-tested directly.
- A simple priority-rank lookup (`{ high: 0, medium: 1, low: 2 }`) keeps this readable.

## Linked issues

- **Related:** TTB-5 (filter), TTB-6 (search)
