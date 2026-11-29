# Ember (Claude plugin, thin version)

> Every Friday, an honest letter tells you what your effort is adding up to, with the evidence, and you never fill anything in.

Ember runs inside your own Claude. It reads your Gmail (required) and Google Calendar (optional), **read-only**, keeps only job-search facts as rows with links, and writes a plain letter page every Friday. Nothing comes to us, because there is no us.

**Needs:** a paid Claude plan (scheduled tasks and plugins) and the Gmail connector turned on.

## Install

1. In Claude: **Customize → Plugins → Add → Add marketplace**.
2. Paste this address: `acdesign09/ember-plugin`
3. Find **Ember** and click **Add**.
4. Start a new chat with Gmail (and Google Calendar) turned on, and say **"Hi Ember."**

In Claude Code instead:

```
/plugin marketplace add acdesign09/ember-plugin
/plugin install ember@ember-plugin
```

## What's inside

| Part | What it does |
|---|---|
| `skills/facts` | The six nets, sender list, pairing, gap rule, tricky mail, and what Ember's memory holds |
| `skills/voice` | Principles, the never-list, the names rule, kinds of weeks, picking the one idea, the letter |
| `skills/questions` | Thursday question rules |
| `/ember:start` | Setup: Gmail check → the promise → quick scan → "Did your search start around <date>?" → saves setup → creates the scheduled tasks → writes the setup letter. Also `test` and `real` |
| `/ember:letter` | Write the letter now. Scheduled tasks call it with `thursday` or `friday` |
| `/ember:pause` | `until <date>` or `resume`. Letters stop; noticing continues |
| `/ember:end` | Stops the letters; keeps your history unless you ask to delete it |
| `/ember:replay` | Letters for every Friday in a past range, each using only what was known that Friday |
| `/ember:check` | Plain-words self-check: tasks, Gmail, approval, last runs, memory, letter owed |

There is no `/ember:list` (the list was dropped on Nov 16).

## Testing

- `/ember:start test` turns on test mode: Ember pretends today is Fri Oct 23, 2026 (or the Friday you give) and uses only mail up to then. Two tasks, **"Ember TEST · Thursday"** and **"Ember TEST · Friday,"** alternate every hour, so a full week happens every two hours. You can also run either by hand.
- `/ember:replay Aug 7 Nov 27` writes a **"Replay · week of …"** page for each Friday, plus an index page. Long ranges run in batches; `/ember:replay continue` resumes.
- `/ember:start real` deletes the TEST tasks and creates the real ones. The existing "Ember Friday letter" task is never touched.

## Safety

Ember never sends, replies, drafts, labels, moves, archives, marks or deletes email, and never writes to Calendar or Drive. The plugin contains no code: only instructions that use read-only Gmail and Calendar tools.

Product decisions live in `claude/Ember-Foundations.md` in the Ember project; the build and test plan is `claude/Ember-Build-and-Test-Plan.md`.
