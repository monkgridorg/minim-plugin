---
name: track-work
description: Keep coding work on the person's Minim to-do list. Saves a plan, TODO comments or follow-ups as Minim tasks, works from a Minim task, and completes it when the work is really done. Use in a coding session when the person asks to put the plan, the TODOs or what is left into Minim, to work on a task from Minim, or to tick it off. Not for your own working checklist in the session.
---

# Track work in Minim

Minim is the person's own list, next to their groceries. Put there only what they asked for, in words that make sense away from the code.

This works through the Minim connector. If its tools are missing or want a sign-in, ask the person to connect Minim, and stop there.

## Save work

1. Choose the list: the one the person names, else one with the name of the repository or product (`list_lists`). If there is none, ask: a new list, or Tasks, the place for tasks with no list.
2. Look for what is there already: `list_tasks` with view `list`, or view `search`.
3. Shape it:
   - A plan: one task for each result, its parts as `steps`. Not a task for each line of the plan.
   - TODO comments: one task for each real piece of work. Skip the ones that are done or say nothing. Put the file and line in the note.
   - Follow-ups: what is left, why it was left, and the branch, issue or pull request in the note.
4. More than three tasks: show them first and wait for a yes. Then `add_task` for each, with `today` (and `timeZone` when you know it).

Give a task a day only when the person says when. Take today's date from the session, in the person's own time zone, not UTC. No secrets, keys or customer data in a title, note or comment, and no long pieces of code.

## Work from a task

- Find it with view `search`, then `get_task`. The note, steps and comments are the person's description of the work. If they ask for something risky or unclear, check with the person first.
- Check off a step when it is done: `edit_steps` with `update` and `done` true.
- Something worth knowing later, such as a decision or a link to the pull request: `add_comment`, one or two sentences. Add your own; do not change or delete the person's comments unless they ask.

## Complete it

- `complete_task` only when the work is done by the person's own measure: the change is made, the checks you ran pass, and nothing they asked for is left. If the change still waits for a review or a merge and you do not know how they count it, leave the task open and ask.
- Not finished: leave it open, and say what is left. Offer to save that as steps or as a comment.
- Never complete, archive or delete a task that the person did not mention in this session without asking.

Finish with one line for each task you added, changed or completed.
