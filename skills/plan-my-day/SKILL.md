---
name: plan-my-day
description: Plan the person's day from their Minim to-do list. Looks at the tasks of today, the ones left from earlier days and the flagged ones, proposes a short realistic order, and moves the rest only after a yes. Use when the person asks to plan their day, asks what to do today or first, or says that today is too full or that they are behind. Not for looking up or adding a single task.
---

# Plan my day

Make a day the person can really finish. Propose first; change Minim only after they agree.

This works through Minim's tools. If they are missing or want a sign-in, ask the person to connect Minim, and stop there.

## Look

1. Take today's date from the conversation, in the person's own time zone, not UTC. If you cannot tell it, ask. Pass it as `today`, and their time zone as `timeZone` (such as Europe/Paris) when you know it, in every call that accepts them.
2. `list_tasks` with view `today`: the open tasks of today and of earlier days, flagged first. Follow `nextCursor` until it is null.
3. `list_tasks` with view `flagged`: flagged tasks with a later day or no day may belong in today too.
4. Use `get_task` only for the few tasks whose size you cannot judge from the title: it shows the note, steps and comments.

If a result has `emptyAccount`, this is not a clear day: the account has no tasks yet. Say so, with the reason it gives, and offer to put in what is on the person's mind.

A day in Minim is the day the person meant to do a task, not a deadline: a past day means it was not done yet, not that it is late.

Use what the person told you about their time. Do not open their calendar or mail for this unless they ask.

## Propose

- Choose what fits, usually three to seven tasks. If you do not know how much time they have, say what you assumed.
- Order: tasks with a time at that time, then what is flagged or has waited longest, then small things together.
- Give each task one line: the title and, only where it helps, why it is there.
- For everything that does not fit, suggest one thing each: a later day, no day, or archive. Name every task you want to move and its new day.
- End with one question: is this right, or what should change?

## Apply, after a yes

- Move a task: `update_task` with `day`. `day` null takes the day away, and the time with it.
- Keep the flags as they are unless the person agreed to change them. Flagged tasks always show first in Today, then tasks of earlier days, so give the earlier tasks you keep today's day.
- Put today in the agreed order: `reorder` with `what` `tasks`, `scope` `today` and the ids in order.
- Do not set a `time` only to block out hours: a time in Minim is a reminder that rings. Set one when the person wants it.
- A task that repeats counts its next days from its own day. Moving it can move the later ones too: say so before you do it.
- Never delete a task to make room.

Then say in two or three lines what is on today and what moved where.
