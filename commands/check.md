---
description: Ember's self-check. Reports in plain words which tasks exist, whether they can run on their own with Gmail, when they last ran, whether memory works, whether a letter is owed, and how many Thursday questions were answered.
---

# /ember:check

Report in plain words, one short line each, with ✓ / – / ✗. Change nothing except when the user asks you to fix something.

1. **Which tasks exist:** list scheduled tasks whose names start with "Ember · " or "Ember TEST · ", with their schedule and whether they're switched on. Mention "Ember Friday letter" if it exists, and that Ember leaves it alone.
2. **Gmail attached and automatic approval:** you can't see a task's connectors or approval setting directly. Use each task's last runs in **runs** (each run records whether Gmail was available) and its run history (did it finish without stopping to ask?). If there's no run yet, say you can't tell yet and how to look: open the task's settings and check that Gmail is attached and "Automatically approve" is on. If Gmail is missing from a task: editing a task can't add a connector, so offer to replace it (create a new one from a chat with only Gmail and Calendar on, then switch the old one off), and do it only on a yes.
3. **Last run and whether it worked:** for each task, when it last ran and what happened.
4. **Memory:** read Ember's memory (the saved data of the page titled "Ember") and write a small test value, then remove it. Say whether both worked, and whether the last runs read and wrote it.
5. **Right account:** the Gmail connected in this chat vs. the one saved at setup.
6. **A letter owed:** has a Friday passed since the last letter's "covers to"? If so, offer `/ember:letter`.
7. **Thursday questions:** how many were sent and how many were answered (for example "3 questions since Nov 5, 2 answered"). Just the numbers, no judgement.
8. **Settings:** test mode and pretend date, pause until, search status.

Read-only for email: never send, label, move or delete any email.
