# Team Task Board v1.0.0 - Bug Report

**Tested by:** Sam Pearson  
**Date:** 2026-05-24  
**Build:** v1.0.0  
**Test Approach:** Manual smoke testing → Full acceptance testing → Code review

---

## Summary

**Total Bugs Found:** 8  
**Blockers:** 7 bugs prevent spec compliance (task delection/completion are impossible, as well as other spec violations)
**Recommendation:** **Do not ship v1.0.0** - Core functionality broken

---

## Recommendations

1. **Do not ship v1.0.0** - 7 spec violations, core features broken
2. **Run unit tests in CI/CD pipeline** - Prevents regressions and provides a foothold to expand automated test coverage

---

## Test Coverage Added

- `taskValidation.test.ts` - 6 tests - catches BUG-2, BUG-3
- `taskSorting.test.ts` - 1 test | 1 failed - catches BUG-6
- `taskFiltering.test.ts` - 2 tests | 0 failed

**Test Results:**

```
 ❯ src/logic/taskValidation.test.ts (6 tests | 2 failed) 17ms
       ✓ Accepts Valid Title 3ms
       ✓ Rejects Empty Title 0ms
       × Rejects Whitespace-Only Title 8ms
       ✓ Accepts Valid Date 1ms
       ✓ Rejects Invalid Date Format 0ms
       × Rejects Past Due Date 2ms
 ❯ src/logic/taskSorting.test.ts (1 test | 1 failed) 24ms
     × sorts tasks by priority 22ms
 ✓ src/logic/taskFiltering.test.ts (2 tests) 8ms
```

---



## Bugs

### **BUG-1: Task completion does not persist**
**Ticket:** TTB-4, TTB-8

**Steps to Reproduce:**
1. Create a task
2. Check the completion checkbox
3. Refresh the page

**Expected:** Task remains checked  
**Actual:** Task is unchecked; completion toggle banner also not shown

**Root Cause:** `TaskItem.tsx` line ~17 - `handleToggle()` only updates local state, doesn't call `onEdit()` to persist via API

**Fix:**
```
function handleToggle() {
  const newCompleted = !completed;
  setCompleted(newCompleted);
  onEdit(task.id, { completed: newCompleted });
}
```

---

### **BUG-2: Whitespace-only titles accepted**
**Ticket:** TTB-1, TTB-2

**Steps to Reproduce:**
1. Enter only spaces in title field: `"     "`
2. Click "Add task" (or edit existing and click "Save")

**Expected:** Inline error "Title is required"  
**Actual:** Task created/updated with whitespace title

**Root Cause:** `taskValidation.ts` line ~11 - Checks `title.length === 0` but doesn't trim whitespace first

**Unit Test:** `taskValidation.test.ts` catches this bug ✓

---

### **BUG-3: Past due dates accepted**
**Ticket:** TTB-1

**Steps to Reproduce:**
1. Create task with due date of yesterday (or any past date)
2. Click "Add task"

**Expected:** Inline error about past dates  
**Actual:** Task created successfully

**Root Cause:** `taskValidation.ts` - Missing date comparison logic (only checks if date is parseable)

**Unit Test:** `taskValidation.test.ts` catches this bug ✓

---

### **BUG-4: Success banner shown on create failure**
**Ticket:** TTB-9

**Steps to Reproduce:**
1. Enable failure simulation in `fakeTaskApi.ts`
2. Try to create a task

**Expected:** Red error banner  
**Actual:** Green success banner saying "Task added"

**Root Cause:** `App.tsx` line ~55 - `handleCreate()` catch block shows success instead of error

---

### **BUG-5: Delete doesn't persist**
**Ticket:** TTB-3, TTB-8

**Steps to Reproduce:**
1. Create task
2. Click Delete
3. Refresh page

**Expected:** Task remains deleted  
**Actual:** Task reappears

**Root Cause:** Needs investigation - likely component not calling API correctly

---

### **BUG-6: Priority sort broken (alphabetical instead of priority order)**
**Ticket:** TTB-7

**Steps to Reproduce:**
1. Create tasks with different priorities (High, Medium, Low)
2. Observe order in list

**Expected:** High → Medium → Low  
**Actual:** High → Low → Medium (alphabetical by priority name)

**Root Cause:** `taskSorting.ts` line ~4 - Uses `localeCompare()` on priority strings instead of priority ranking

**Unit Test:** `taskSorting.test.ts` catches this bug ✓

---

### **BUG-7: Completed filter doesn't check isVisible() - Spec violation**
**Ticket:** TTB-5

**Root Cause:** `taskFiltering.ts` line ~14 - Completed filter missing `isVisible()` check:
```
case "completed":
  return tasks.filter((t) => t.completed);  // Missing isVisible check
```

Should be:
```
case "completed":
  return tasks.filter((t) => isVisible(t) && t.completed);
```

**Impact:** TTB-5 acceptance criteria explicitly states: *"Completed shows non-archived tasks where completed === true. **Archived tasks must not appear here either.**"* and *"**every filter view must hide archived tasks today**"*

Current implementation would show archived completed tasks, violating spec.

---

### **BUG-8: Missing updatedAt timestamp in UI**
**Ticket:** TTB-2, TTB-4

**Expected:** Tasks show when they were last updated (per spec)  
**Actual:** No timestamp displayed anywhere in UI

**Note:** Data model includes `updatedAt`, but UI doesn't render it. Lower priority - doesn't break functionality.



