---
description: Ember's self-check. Reports in plain words which tasks exist, whether they can run on their own with Gmail, when they last ran, whether memory works, whether a letter is owed, and how many Thursday questions were answered.
---

# /ember:check

Report in plain words, one short line each, with ✓ / – / ✗. Change nothing unless the user asks you to fix something. Don't send the user into task settings; if something needs fixing, offer to do it.

1. **Which tasks exist:** list scheduled tasks whose names start with "Ember · " (and any older "Ember TEST · " ones), with their schedule and whether they're switched on. Mention "Ember Friday letter" if it exists, and that Ember leaves it alone. Flag duplicates (two tasks with the same name).
2. **Gmail and running on their own:** you can't see a task's connectors or approval setting directly. Use each task's last runs in **runs** (each run records whether it had Gmail, the right account, its rules and memory) and its run history (did it finish without stopping to ask?). If there's no run yet, say you can't tell until the first run. If a task has no Gmail, offer to replace it (create a new one from this chat, switch the old one off), and do it only on a yes.
3. **Last run and whether it worked:** for each task, when it last ran and what happened.
4. **Rules:** is the Ember plugin available here, and is a **rules** copy saved in memory (which plugin version)? Tasks can run on the copy if the plugin isn't attached to them.
5. **Memory:** read Ember's memory (the saved data of the page titled "Ember · Memory") and write a small test value, then remove it. Say whether both worked, and whether the last runs read and wrote it.
6. **Sources:** Gmail (and which address) and whether Google Calendar is connected. This and the setup checklist are the only places a missing source is mentioned.
7. **Right account:** the Gmail connected in this chat vs. the one saved at setup.
8. **A letter owed:** has a Friday passed since the last letter's "covers to"? If so, offer `/ember:letter`.
9. **Thursday questions:** how many were sent and how many were answered (for example "3 questions since Nov 5, 2 answered"). Just the numbers, no judgement.
10. **Settings:** test mode and pretend date, pause until, search status.

Read-only for email: use only Gmail and Google Calendar search and read tools; never send, label, move or delete any email.
