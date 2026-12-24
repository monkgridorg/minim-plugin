---
name: break-down
description: Break a big or vague task in the person's Minim to-do list into clear steps they can check off, or into separate tasks when the parts need their own days. Use when the person asks to break down or split a task, asks for steps or a checklist for one, or says that a task on their list is too big or that they do not know where to start with it.
---

# Break a task down

Make the first move obvious, without making a second to-do list out of one task.

This works through the Minim connector. If its tools are missing or want a sign-in, ask the person to connect Minim, and stop there.

## Look

1. Find the task: `list_tasks` with view `search` and a word of its title. If more than one fits, ask which.
2. `get_task`: read the note, the steps it already has and the comments. Someone may have started.
3. If you do not know what finished looks like, ask that one question.

## Choose the shape

- **Steps**: the parts belong to one job. A step has a title and a check mark, no day and no reminder. This is the usual answer.
- **Separate tasks**: the parts happen on different days, or need their own reminder or note.
- **A list with tasks**: more than about ten parts. A project is for several lists that belong together. Suggest one only when the work is really that big.

## Write the steps

- Three to eight, in the order they happen. Each starts with a verb and has a visible end.
- The first one is small enough to do today, in ten minutes or so.
- Use what the note says. Do not invent names, dates or prices; make finding them a step.

## Show, then save

Show the steps. If the person already asked you to add them, go on; if not, wait for a yes.

- Add with `edit_steps` and `add`. New steps go at the end; use `order` if they belong before the old ones.
- Keep the steps that are there, checked ones too. Rename or remove one only when the person agrees: removing deletes it.
- Separate tasks: `add_task` for each, in the same list (`listId`), with `today`, `timeZone` when you know it, and the days they gave. Ask what to do with the first task: keep it, or archive it (`update_task` with `archived` true).
- Work out days from today's date in the person's own time zone, not UTC.

Finish by naming the first step.
