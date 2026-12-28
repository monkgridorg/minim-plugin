# Minim: To Do List

A to-do list for you and your AI app. [Minim](https://minimtodo.com) is a calm to-do app for iPhone, iPad, Mac, Apple Watch and the web. This plugin connects your AI app to your own list through Minim's official MCP server, and adds five skills that use it well. One package serves Claude, ChatGPT and Codex, Cursor, Antigravity and Gemini CLI.

## What you can ask

| Skill | What it does | Try |
| - | - | - |
| Plan my day | Looks at today, earlier days and flagged tasks, and proposes a short order that fits. Moves the rest after your yes. | "Plan my day. I have about four hours." |
| Capture | Turns notes, an email or a conversation into tasks with days, lists and steps. Shows them before it adds more than a few. | "Add the action items from these meeting notes to Minim." |
| Weekly review | Shows what you finished, what is stuck, what has no day, and the next seven days. Helps you decide on each. | "Let's do my weekly review." |
| Break down | Turns a big task into steps, or into tasks of their own. | "Break down the task about the garden shed." |
| Track work | For coding: puts a plan, TODO comments or follow-ups on your list, and completes a task when the work is done. | "Put what is left of this plan in Minim." |

You can also just ask: "What is on my list today?", "Add milk to Groceries for tomorrow", "Move the dentist to Friday at 3 pm".

## Install and sign in

You need a free Minim account. If Minim is on one of your devices already, sign in there first (Minim, Settings, Account), so that your AI app finds your tasks. If not, signing in on the way makes the account.

**Claude on the web, desktop and phone**

1. Open [Minim in Claude's directory](https://claude.ai/directory/connectors/minim) and add it.
2. Under Connectors, connect Minim.
3. Sign in to Minim with Apple or Google, read what Claude will be able to do, and choose Allow.

**Claude Code**

1. Run `/plugin install minim --marketplace monkgridorg/minim-plugin`. If you already added the plugin in Claude with the same account, it loads in Claude Code by itself.
2. Run `/mcp`, choose minim, and sign in to Minim in the browser that opens.
3. Read what Claude will be able to do, and choose Allow.

**Antigravity**

1. Run `agy plugin install https://github.com/monkgridorg/minim-plugin`.
2. Type `/mcp`, choose minim, then Authenticate.
3. Sign in to Minim, choose Allow and paste the code you get into Antigravity.

**Gemini CLI**

1. Run `gemini extensions install https://github.com/monkgridorg/minim-plugin`.
2. Type `/mcp auth minim`, sign in to Minim and choose Allow.

**ChatGPT, Codex, Cursor and other apps**

Add Minim's address, `https://minimtodo.com/mcp`. The steps for each app are on [minimtodo.com/connect](https://minimtodo.com/connect).

## What it can change

With your permission your AI app can read, add, change, complete, archive and delete your tasks, steps, comments, lists and projects, and change the settings that sync. The skills propose first: they ask before they move or change many tasks, before they delete anything, and before they touch a comment that you wrote. Your AI app may also ask you to approve tool calls, as you have set it up.

It cannot see or change your Minim account, sign you out or delete your account.

## What it sends, and where

The plugin is text only: instructions for your AI app and the address of Minim's server. It runs no code, has no hooks and keeps nothing. Your AI app sends what it needs for a request, such as a search word or a new task, to one place: `https://minimtodo.com/mcp`. Minim answers with your own tasks. What your AI app does with them is covered by your agreement with its maker.

[Minim's privacy policy](https://minimtodo.com/privacy) says what Minim stores, for how long, and how to delete it. No ads, no tracking, no analytics.

## Disconnect

- In Minim: Settings, Connected AI Apps, Disconnect. The app loses access at once.
- In your AI app: disconnect Minim, or remove the plugin. In Claude Code, run `/mcp`, choose minim and clear its sign-in.

## If something does not work

- **Your AI app does not see your tasks.** Check that Minim is connected (steps above), and that you signed in with the account that your devices use: Minim, Settings, Account shows it. If you never signed in on your device, your tasks are only there until you do.
- **A task is missing in Minim.** Open Minim while you are online. Changes from your AI app arrive like changes from another device.
- **A day is off by one.** Tell your AI app your time zone. Minim's days are your own calendar days.
- **"More than 60 tool calls a minute".** Wait a minute, then let it go on.

More: [connect your AI](https://minimtodo.com/connect), [support](https://minimtodo.com/support). Write to hello@monkgrid.com. For a security problem, use the same address with "Security" in the subject.

## License

MIT, see [LICENSE](LICENSE). The name Minim and its icon belong to MonkGrid (OPC) Private Limited. The names of other products belong to their owners. [Terms of use](https://minimtodo.com/terms).
