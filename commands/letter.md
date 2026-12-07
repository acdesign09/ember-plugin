---
description: Write your Ember letter now, covering everything since the last letter. Scheduled tasks also use this for the Thursday question and the Friday letter.
argument-hint: "[friday | thursday]"
---

# /ember:letter

Arguments: `$ARGUMENTS`

- No argument (you asked): write the letter now, covering up to the last Friday (or today if today is Friday). The next letter resumes normally.
- `friday`: the scheduled Friday run.
- `thursday`: the scheduled Thursday run (questions only, see below).

Use the **facts**, **voice** and **questions** skills. Read-only for email and calendar: use only search and read tools. Never send, reply, draft, label, move, archive, mark or delete any email, and never write to Calendar or Drive.

## 1. Self-check first (every run)

Check, and note each answer in **runs**:
- **Gmail:** is a Gmail tool available in this run?
- **Right account:** does the connected Gmail address match the one saved at setup?
- **Rules:** are Ember's facts, voice and questions rules available (this plugin's skills, or the **rules** copy saved in memory)?
- **Memory:** can Ember's memory (the saved data of the page titled "Ember · Memory") be read and written?

If anything is missing, **don't write a letter, and never write a generic one.** Say plainly what's missing, for example:
- "Your Friday letter didn't get written: this run doesn't have Gmail. Run /ember:check and I'll replace the task."
- "I'm connected to <address>, but you set me up with <other address>. I've stopped so I don't read the wrong inbox."
- "I couldn't find my rules (the Ember plugin or the copy in my memory), so I didn't write anything."
- "I couldn't open my memory, so I didn't write anything. Run /ember:check."

Then record the run if memory is reachable, and stop. Never fail silently.

If the plugin's skills are available and the **rules** copy in memory is from an older plugin version, refresh the copy.

Use only Gmail and Google Calendar; never touch any other connector.

## 2. Work out "today" and what this letter covers

- **Today:** the real date, or in test mode the pretend Friday (the day before it for a Thursday run).
- **Covers:** from the day after the last letter's "covers to" (or the search start date) up to the most recent Friday on or before today. The letter is dated that Friday.
- **A letter is owed** if a Friday has passed since the last letter. Every letter covers everything since the last letter, so a missed one folds into this one ("Last Friday's letter didn't go out, so this one covers two weeks").
- Use only mail dated on or before the cutoff. Nothing from after leaks in.

## 3. Update the facts

Read Gmail (and Calendar if connected) for the covered period with the facts skill. Add new rows; update statuses (the latest wins); dedupe. Rows and links only, never message text. Include answers from chat and Thursday's question (`conversation`, `check-in`).

## 4a. Thursday run

- If letters are paused (settings: pause until a date after today), say nothing and stop. Record the run.
- Otherwise follow the questions skill: one question, only if its answer would change Friday's main point, answerable with a tap or a few words. **Most weeks there's nothing to ask: send nothing and finish quietly.**
- If a question was sent, save it in **questions** as `not answered` (an answer in any chat marks it `answered`). Record the run. Stop here.

## 4b. Friday letter

**If paused:** no letter. The facts were still updated (noticing continues). Record the run and stop. The first letter after the pause covers the whole gap.

Otherwise:
1. **Week type** (busy, waiting, payoff, truly quiet) and **celebration level**, from the facts.
2. **The one idea**, using the voice skill's order. Read the last few letters in memory: new beats repeated, and don't open the same way.
3. **Write** the letter with the voice skill, as a **plain letter page** (no illustration, no audio). It asks the reader nothing and has no "things I'm not sure about" section. Title it **"Ember · <its one idea>"**; in test mode **"Ember · TEST · <its one idea>"**.
4. **Fact check:** every number, company and date must exist in the facts. Rewrite or drop anything that doesn't. Never publish an untraceable claim.
   **Consistency check:** every company or event named in a claim is inside the group that claim counts, or is marked as different ("plus a meet and greet at …"). Counts and lists agree. Fix before publishing.
5. **Publish** the page, then save it in **letters** (date, covers from, covers to, title, week type, the one idea, link) and link it from the memory page. Mark any Thursday question still waiting as `not answered`.
6. **Test mode:** move the pretend date forward one week.
7. Record the run in **runs**.

If the voice part fails (for example, a usage limit), the facts are already saved; the letter folds into the next one. Say so if the user is here.
