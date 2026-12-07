# Ember plugin: build log

*Decisions and findings from building and installing the thin version. Started Nov 29, 2026. Product decisions still live in `claude/Ember-Foundations.md`; the build and test plan is `claude/Ember-Build-and-Test-Plan.md`. Copy anything that changes the product into Foundations (see "For the Foundations doc" at the end).*

---

## Nov 29, 2026: first build

### What was built
- New public repo **`acdesign09/ember-plugin`**, separate from the landing-page repo `acdesign09/Ember` (as the plan decided). Branch `main`.
- **Plugin name `ember`** (so commands read `/ember:start` etc.). **Marketplace name `ember-plugin`.**
- **Skills:** facts, voice, questions. **Commands:** start, letter, pause, end, replay, check. **No `/ember:list`.**
- A README with install and testing steps.

### Decisions made while building

| # | Decision | Why |
|---|---|---|
| B1 | **The plugin has no code at all,** only instructions (Markdown) plus two small JSON files | Nothing in it can send, label, move or delete email. Every mention of those actions is a "never" rule (checked with a search of every file). |
| B2 | **Read-only, written into the facts skill and every command:** only Gmail/Calendar tools that search or read; never send, reply, forward, draft, label, archive, move, mark, star, trash or delete | Foundations §21.2 never-list; plan §3 |
| B3 | **Google Drive is not read in the thin version** | Plan §2 lists Gmail (required) and Calendar (optional) only. A missing Drive goes in "things I'm not sure about." |
| B4 | **The Thursday question run lives inside `/ember:letter`** (`thursday` / `friday` arguments) | One command for every scheduled run; keeps the task prompts short |
| B5 | **No separate facts ("notebook") run.** Facts are updated at the start of every Thursday and Friday run | Thin version; the inbox is the source of truth, so nothing is lost (Foundations §6.2) |
| B6 | **Real schedule:** "Ember · Thursday question" Thu **5:30 pm**; "Ember · Friday letter" Fri **8:40 pm** (local) | Friday time from Foundations §13.4. **Thursday time was picked during the build; not decided by Alex.** |
| B7 | **Test mode:** "Ember TEST · Thursday" every even hour, "Ember TEST · Friday" every odd hour. Pretend date defaults to Fri Oct 23, 2026 and moves forward a week after each test Friday | Plan §4 (a full week every two hours) |
| B8 | **Ember's memory = the saved data of a page titled "Ember"**, created by `/ember:start`. If a run can't read or write it, the run **stops and says so**; it never quietly saves somewhere else | Plan §2: the fallback (project doc or Sheet) is decided after test M2, not guessed now |
| B9 | **Leaving setup halfway:** setup creates a one-time "Ember · setup cleanup" task that fires after 24 hours (1 hour in test mode) and deletes the scan if setup isn't finished | Foundations §23.6; test M8 |
| B10 | **Each task gets exactly Gmail (+ Calendar):** setup asks the user to turn off every other connector in the chat before it creates the tasks | Tasks inherit the creating chat's connectors and can't be changed later (Foundations §13.4, §23.4) |
| B11 | **Automatic approval:** setup asks the user to switch it on in each task's settings. `/ember:check` can't see the setting directly, so it judges from each run's own log | The scheduled-task tools don't expose approval or connectors |
| B12 | **Every run logs itself** (Gmail available, right account, memory read/written, what happened). The self-check reads these | Makes M6, M7 and M9 visible instead of silent |
| B13 | **`/ember:end` has no final letter** in the thin version; it switches off Ember's tasks, keeps history, and offers to delete it | Plan §2 puts the final letter out of scope |
| B14 | **Replay keeps its own facts and letters,** separate from real ones; runs four Fridays per batch; `/ember:replay continue` resumes; one index page | Plan §5 |
| B15 | **Only tasks named "Ember · …" or "Ember TEST · …" are ever touched.** The old "Ember Friday letter" task is never changed | Plan §3 |
| B16 | **Examples in the skills are generic** (no real people or companies from Alex's search) | The repo is public. The sender domains and phrase lists are kept as written. |

### Findings

| # | Finding | What it means |
|---|---|---|
| F1 | `claude/Ember-Build-and-Test-Plan.md` and `claude/Ember-Foundations.md` **aren't in the Ember repo** (no `claude/` folder on any branch). Alex supplied them from Downloads | The plan's "one source for shared content" isn't in git yet. Decide where the docs live. |
| F2 | The **`gh` command isn't installed** and Terminal has **no saved GitHub login** | The repo was created on github.com (in the browser pane); pushes go through **GitHub Desktop** |
| F3 | **A plugin added inside Claude Code stays in Claude Code.** The first install landed only there (`~/.claude/plugins`, user scope) | Plugins added in the Claude app's **Customize → Plugins** are saved to the account and also show up in Claude Code (v2.1.273+), **not the other way round** |
| F4 | "Hi Ember" **in Claude Code:** the voice skill triggered and offered setup | The skill wording works. But Claude Code has no Gmail connector there, so **Ember must not be set up from Claude Code** |
| F5 | "Hi Ember" **in normal Claude chat:** "I'm Claude, not Ember" | Ember wasn't on the account yet (F3). Not a skill problem. |
| F6 | **No "Code execution and file creation" setting is needed** for plugins. That was a wrong guess during the session | Anthropic's plugin pages list no such requirement |
| F7 | **In Chat, commands load as skills** ("Claude applies it when it fits"). The `/` menu lists skills with the plugin's name; typing `ember` narrows it. Chat ignores plugin agents, hooks and local MCP servers | `/ember:start test` may not take its argument the same way in Chat. If test mode doesn't start, say "start Ember in test mode." |
| F8 | Anthropic's plugin pages **don't say whether a plugin running in Chat can create scheduled tasks** | **Test M2 is the real check.** If Chat can't, setup may need to run in Cowork |
| F9 | Marketplaces have **"Check for updates"** and **"Sync automatically"**; private repos would need the Claude GitHub App | Answers Foundations §23.3 "to verify": the marketplace can update itself. The repo is public, so no GitHub App is needed |

### How to install (correct path)
1. Claude app, **Chat** side → **Customize → Plugins → Add → Add marketplace → Add from a repository** → `acdesign09/ember-plugin`.
2. **Discover** → **Ember** → **Install / Add**.
3. A **new chat outside any project**, with only **Gmail** (and Google Calendar) turned on.
4. Say **"Hi Ember"**, or type `/` and pick Ember's `start`.

### Still to verify (from the test checklist)
- **M1** in Chat after installing on the account (F3, F5)
- **M2:** can setup create scheduled tasks from Chat, with Gmail attached and automatic approval? (F8)
- **M3:** can scheduled runs read and write the "Ember" page's saved data? (B8) Decides the memory fallback.
- Whether command arguments (`test`, `real`, dates) work in Chat (F7)
- Thursday question time (B6)

---

## For the Foundations doc
Proposed updates for Alex to copy over (not made here, since the doc isn't in a repo):
- **§23.3:** install path confirmed as Customize → Plugins → Add → Add marketplace → Add from a repository → `acdesign09/ember-plugin` → Discover → Ember → Install. The marketplace can update itself ("Sync automatically"). Adding from Claude Code alone isn't enough (F3).
- **§23.1:** in Chat, commands behave like skills (F7). Setup should work from "Hi Ember" without the user knowing a command.
- **§24.3 / §12 platform:** whether Chat can create scheduled tasks is open until test M2 (F8).
- **§26 / §28:** no changes.

---

## Dec 7, 2026: version 1.1.0 (first pushed as 0.2.0) (Alex's Nov 29 decisions)

| # | Decision | Where it lives |
|---|---|---|
| D1 | **Ember never needs a reply.** No "things I'm not sure about" section in any letter (setup, Friday, catch-up, replay); letters ask the reader nothing. Unsure claims are left out, not hedged or asked. Floors say "at least." The P.S. stays as an open door. Missing sources appear only in the setup checklist and `/ember:check`. Quiet weeks say what's visible and stop. Ember notices what leaves a trace and never claims to see work that doesn't | voice and facts skills, replay, start |
| D2 | **The Thursday question is rare and optional.** Only when the answer would change the letter's main point; one question, answerable with a tap or a few words; most weeks nothing is sent. Memory records `answered` / `not answered`; `/ember:check` shows the answer rate | questions skill, letter, check |
| D3 | **Interviews by pattern, not by the word.** Scheduling → confirmation → calendar event with the company → thank-you. Example: gaiia "meet and greet," Oct 27, counts | facts skill |
| D4 | **Consistency check before any letter:** named items sit inside the group a claim counts, or are marked as different; counts and lists agree | facts skill, letter, replay |
| D5 | **Setup never asks for settings changes.** The connector-off and automatic-approval steps are gone. Task prompts say to use only Gmail and Google Calendar; setup states this in one line | start, check |
| D6 | **Tasks work without the plugin.** Task prompts are self-contained, and setup saves a **rules** copy of the three skills in memory. Every run checks Gmail, rules and memory first, and stops plainly if one is missing; never a generic letter. Friday task gets notifications if task creation allows it | start, letter, facts |
| D7 | **Names.** Setup opens with "Ember setup." Everything starts with "Ember ·": memory page **"Ember · Memory"** (was "Ember"), "Ember · Thursday question," "Ember · Friday letter," "Ember · Your search so far," test items **"Ember · TEST · …"** (was "Ember TEST · …"), replay pages "Ember · Replay · …". The scan result and start-date question name the Gmail address read | all commands |
| D8 | **Existing memory.** Setup offers "start fresh or pick up" in one line, and checks for existing "Ember ·" tasks so it never duplicates them | start |

### Side effects to know about
- **Offers:** "Are you taking it?" moved out of the letter (letters ask nothing) and can be a Thursday question instead.
- **Older setups:** start, check and end still recognise the old "Ember" memory page and "Ember TEST · …" tasks.
- **Automatic approval** is no longer requested. If a task stops to ask with nobody there, `/ember:check` shows it from the run history and offers to fix what it can.
- **Not tested yet:** whether a task without the plugin attached reads the rules copy correctly (fits test M2/M3).

- **Version jumped to 1.1.0** (Dec 7): the Claude app showed the installed plugin as "1.0" and wouldn't offer 0.2.0 as an update, so the version was set clearly higher. Same content as 0.2.0.
