---
name: checkpoint-and-fresh-handoff
description: Use on multi-step tasks or before significant edits. Forces a short mid-conversation checkpoint, a numbered todo checklist, and a clean PROGRESS.md handoff for a fresh conversation thread.
---

# Checkpoint and Fresh Handoff

Long sessions cause attention drift, missed rules, and repeated mistakes. Checking out loud before acting and handing off cleanly to a new thread keeps work accurate and recoverable.

## Mid-Conversation Checkpoint

Before any significant edit or action, output this 3-line check:

```text
[ ] Read relevant code/files?   Yes / No
[ ] Clarified scope with user?  Yes / No
[ ] Change limited to ask only? Yes / No
```

If any answer is `No`, stop immediately. Fix or clarify with the user, then proceed.

## Plan, Execute, Reset

1. Break every multi-step task into a numbered todo checklist.
2. Complete one step at a time, verify it, and update the checklist before moving on.
3. Trigger a fresh-thread handoff when a step **fails twice**, **4+ files** are edited, or **scope expands**: save state to `PROGRESS.md` and ask the user to open a new conversation thread.
4. Keep `PROGRESS.md` as short as possible while staying clear to a fresh thread: use 3–4 lines total, exact file paths, line numbers, and symbol names—no paragraphs or storytelling.

## PROGRESS.md Handoff Format

```text
Goal:        <1-line goal>
Files:       <exact file paths and line ranges changed>
What failed: <1-line error or blocker, if any>
Next step:   <exact first action in the new thread>
```

## Example

Bad:
Editing 6 files in one long run without checking callers, hitting cascading errors, and piling up guesses in a bloated 120k-token chat.

Good:
1. Output the 3-line checkpoint.
2. Confirm scope with the user.
3. Finish step 1 and verify it.
4. Write `PROGRESS.md`.
5. Start step 2 in a clean new thread.
