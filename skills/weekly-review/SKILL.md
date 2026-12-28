---
name: weekly-review
description: Review the week in the person's Minim to-do list. Shows what got done, what is stuck, what has no day or has gone stale, and what is coming, then helps decide on each. Use when the person asks for a weekly review, asks what they finished or got done this week, or wants to clean up or tidy an old or overgrown to-do list. Changes nothing without a yes.
---

# Weekly review

Look back, clear what is stuck, and leave the person with a list they trust. Read everything first; change nothing until they decide.

This works through Minim's tools. If they are missing or want a sign-in, ask the person to connect Minim, and stop there.

## Look

Take today's date from the conversation, in the person's own time zone, not UTC; if you cannot tell it, ask. Pass it as `today`, and their time zone as `timeZone` (such as Europe/Paris) when you know it, in every call that accepts them. Follow `nextCursor` where a view has more.

- `list_tasks` view `done_this_week`: done in the last seven days, today included.
- View `earlier`: open, with a day that has passed.
- View `no_day`: open without a day, flagged first, then the oldest first.
- View `upcoming`: what is coming. Read up to seven days ahead.
- `list_lists`: lists and projects with their open tasks.

A day in Minim is the day the person meant to do a task, not a deadline: a past day means it was not done yet, not that it is overdue.

If a result has `emptyAccount`, there is nothing to review: the account has no tasks yet. Say so, with the reason it gives, and offer to put in what is on the person's mind.

Tasks do not show their age. When it matters, `list_activity` on a few of the oldest shows when each was created and how often its day moved. Do this for five or so, not for all.

## Report

Keep it to one screen:

1. **Done**: how many, and the few that matter. No praise by the yard.
2. **Stuck**: tasks of earlier days, and those moved again and again.
3. **No day**: how many, and the oldest five to ten.
4. **Next seven days**: anything with a time, and days that look too full.

If there is nothing in a part, say so in a few words.

## Decide together

Go through the stuck and stale tasks in groups of about five. For each, suggest one thing: a day, a smaller first step, no day, archive, or leave it. Wait for the answer before you change anything.

- A day, or none: `update_task` with `day`, or `day` null.
- Archive: `update_task` with `archived` true. It leaves every list but is kept for the record, and can come back. Suggest this rather than deleting.
- Delete: `delete_task`, only when the person says delete for that task. It goes from every device, with its steps and comments, and cannot be undone here.
- A task that repeats counts its next days from its own day. Moving it can move the later ones too: say so first.
- Leave the person's own comments as they are.

End with what changed, in a few lines, and the one or two things that matter most next week.
