---
description: Set up Ember (or switch test mode on or off). Checks Gmail, shares the promise, scans, confirms when your search started, creates Ember's scheduled tasks and writes your setup letter.
argument-hint: "[test [<pretend Friday>] | real]"
---

# /ember:start

Arguments: `$ARGUMENTS`

- No argument: normal setup.
- `test` (optionally followed by a Friday, e.g. `test Oct 23`): setup in **test mode** (see "Test mode" below). Default pretend date: **Fri Oct 23, 2026**.
- `real`: switch test mode off (see "Switching to real" below).

Use the **facts**, **voice** and **questions** skills throughout. Everything is read-only: never send, reply, draft, label, move, archive, mark or delete any email, and never write to Calendar or Drive.

**Never touch any scheduled task whose name doesn't start with "Ember · " or "Ember TEST · ".** In particular, the existing **"Ember Friday letter"** task stays exactly as it is.

## Steps

### 1. Check Gmail
See whether a Gmail tool is available in this chat. If not, stop and say plainly: "I need Gmail to see your search. Turn on the Gmail connector for this chat (Customize → Connectors), then say Hi Ember again." Note whether Google Calendar is available too (optional).

If Ember's memory shows a finished setup, say so and offer `/ember:check` instead. If it shows an unfinished setup older than 24 hours (1 hour in test mode), delete its scan data first and start fresh.

### 2. The promise (before the scan)
Show this before reading anything:

> Every Friday, an honest letter tells you what your effort is adding up to, with the evidence, and you never fill anything in.
>
> **I look at everything, I keep only your job search, and I never keep what's inside.**
>
> I never:
> - send, reply, draft, archive or delete anything in your accounts
> - write to your Calendar or Drive
> - open your files. I see names and dates only.
> - keep what's inside an email. I keep a row and a link to the receipt.
> - keep anything that isn't part of your search. Everything else is dropped as soon as it's read.
>
> Sorting your mail is done by plain rules. AI only writes your letter. Your letters are written by your Claude, from your facts, not your inbox. Ember runs in your Claude. Nothing comes to us, because there is no us.

Then say which sources are connected: "✓ Gmail" and either "✓ Google Calendar" or "– Google Calendar not connected (I won't see interviews that only live in your calendar)." Ask "Ready for a quick look?" and wait for a yes.

### 3. Create Ember's home page and save the start of setup
Create the page titled **"Ember"** (a plain page with saved data; it's Ember's memory, and later it lists the letters and settings). Save in settings: setup started at (now), time zone (the user's), Gmail account address, test mode on or off and the pretend date.

If the page's saved data can't be written, stop and say so plainly ("I can't save my memory here yet, so I'd forget everything by Friday."). Don't continue without memory.

Then create a one-time cleanup task, **"Ember · setup cleanup"** (test mode: **"Ember TEST · setup cleanup"**), set to fire 24 hours from now (test mode: 1 hour). Its prompt: "Ember setup cleanup. Read Ember's memory (the saved data of the page titled 'Ember'). If setup finished, do nothing. If not, delete the scan data and every fact saved so far, mark setup as not started, and tell the user in one line: 'Setup wasn't finished, so I deleted what I'd scanned. Say Hi Ember to start fresh.' Read-only for email: never send, label, move or delete any email."

### 4. Quick scan (rules only, headers only)
Search Gmail by the six nets in the facts skill, about 12 months back (up to the pretend date in test mode). Only headers matter here: sender, subject, date. Note how long it took. Save the matches in **scan**.

- **If nothing is found:** ask "Is this the account you apply from?" If the user says they've been searching for months, run a one-time AI pass over a sample of recent mail to find what the rules missed, add those senders to **learned**, and scan again.
- Use the gap rule to suggest a start date.

### 5. The one question
Ask: **"Did your search start around <date>?"** The user confirms or gives the right date. Save it as the search start date. This is the only question setup asks.

### 6. Full read
From the start date to today (or the pretend date), read Gmail (and Calendar if connected) with the facts skill and save **facts**. Remember: rows and links only, never message text. Note how long it took.

### 7. Create Ember's scheduled tasks
First, tell the user: "Your tasks get the connectors that are on in this chat. Please turn off every connector here except Gmail (and Google Calendar), then say done." Wait for "done." (Each Ember task should have exactly the connectors it needs.)

**Real mode:**
- **"Ember · Thursday question"**: cron `30 17 * * 4` (Thursday 5:30 pm, local)
- **"Ember · Friday letter"**: cron `40 20 * * 5` (Friday 8:40 pm, local: quiet time)

**Test mode** (every two hours, alternating, so a full week happens every two hours):
- **"Ember TEST · Thursday"**: cron `0 */2 * * *`
- **"Ember TEST · Friday"**: cron `0 1-23/2 * * *`

Each task's prompt (fill in the name):

> This is Ember's <Thursday question | Friday letter> run<, in test mode>. Use the Ember plugin: follow its `letter` command with the argument `<thursday | friday>`, and its facts, voice and questions skills. Ember's memory is the saved data of the page titled "Ember". Read-only for email and calendar: never send, reply, draft, label, move, archive, mark or delete any email, and never write to Calendar or Drive. If the Ember plugin, Gmail or Ember's memory isn't available in this run, say plainly what's missing and stop.

Then ask the user to open each task's settings and turn on **"Automatically approve"**, so runs don't stop to ask with nobody there. Wait for them to confirm. Say why in one line: a run that stops to ask permission at 8:40 pm on a Friday never writes the letter.

### 8. The setup letter
Say: "Writing your first letter, about 5 minutes. You can leave; I'll be here when it's done." Pick the tier:

| | When | Letter |
|---|---|---|
| **No history** | No job-search activity found | **"The starting line":** it's working, what I'll watch, first letter Friday; today goes on record as the start. No direction claims. |
| **Little history** | Under ~4 weeks, or too little for a pattern | **"Here's what I'll be watching":** the little I can already see, and what I'll look for. No direction claims. |
| **A lot of history** | 4+ weeks with enough activity for a pattern | **"Your search so far":** the story so far, with an evidenced pattern. |

Write it with the voice skill as a **plain letter page**, covering since the search started. Run the fact check. Title it with the tier name (test mode: prefix "Ember TEST · "). Save it in **letters** and link it from the Ember page.

Just before the letter, one line on what to expect: "Some Thursdays I'll ask one quick question. Your letter comes Friday evening."

### 9. Finish
Mark setup finished in settings, delete the **scan** data, and switch off the setup cleanup task. Then show the checklist, for example:

> ✓ Gmail connected · – Google Calendar not connected · ✓ Memory saved · ✓ Thursday question · Friday letter · ✓ Your tasks will run on their own (automatic approval on)

Mention once that Ember uses a small share of your Claude each week. Record this run in **runs**, with how long the quick scan and the full read took.

## Test mode

- **Pretend date:** Ember behaves as if today is the pretend Friday and uses only emails dated up to then. The Thursday run treats today as the day before the pretend Friday.
- After each test Friday run, the pretend date moves forward one week.
- Any test task can also be run by hand ("run the Ember TEST Friday task now").
- Everything made in test mode is named or marked **"Ember TEST"** so it's easy to find and delete.

## Switching to real (`/ember:start real`)

1. Confirm with the user first, naming what will happen.
2. Delete every scheduled task whose name starts with **"Ember TEST · "**, and nothing else. Leave "Ember Friday letter" alone.
3. Switch test mode off in settings and clear the pretend date. Test-marked facts and letters stay marked `test` and are never used in real letters.
4. If setup was never finished for real, run steps 4–9 for real (today as today). Otherwise create the real tasks from step 7.
5. Show the checklist.
