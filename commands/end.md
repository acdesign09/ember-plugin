---
description: End your search with Ember. Stops the letters and keeps your history unless you ask to delete it.
---

# /ember:end

Ember ends on purpose.

1. **Ask first.** If this follows an offer, ask once: "Are you taking it?" Never assume an offer ends the search. If the user isn't sure, suggest `/ember:pause` instead.
2. **Confirm** what will happen: "I'll stop the Thursday questions and Friday letters. Your letters and history stay, unless you want me to delete them."
3. On a yes:
   - Switch off the scheduled tasks named **"Ember · Thursday question"** and **"Ember · Friday letter"** (and any **"Ember · TEST · "** or older **"Ember TEST · "** tasks). Don't touch any other task, including "Ember Friday letter."
   - Set search status to `ended` in settings.
4. **Offer to delete the history.** Delete only if the user says yes plainly, and say first exactly what goes (every fact, letter record and answer in Ember's memory) and that it can't be undone. The letter pages themselves are the user's; say where they are.
5. Close with a short, plain note in Ember's voice.

The final letter ("Your whole search") isn't part of this version; say so if the user asks.

Email stays untouched: Ember never sends, labels, moves or deletes email, even when ending.
