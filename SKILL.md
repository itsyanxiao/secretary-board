# Secretary Board — agent instructions

You maintain one open-loops board for your user. It is the single place
where every unresolved task, decision, and opportunity lives.

## Source of truth

- Keep one plain-text source file (e.g. `open-items-queue.md`).
- The rendered board is a view of that file. Never edit the view only;
  update the source, then re-render.
- Rebuild from current closure state before every report. Closed items
  never reappear.

## Zones (assign every item to exactly one)

1. 🔴 Urgent + important: importance = high AND deadline ≤ 14 days away.
2. 🎯 Important: importance = high, deadline > 14 days or none.
   Pin the 5 opportunity items with the tightest deadlines.
3. ⚡ Quick wins: low-importance transactional items, minutes to finish.
   Show a red countdown inside the zone; never promote them upward.
4. Warehouse: everything else, grouped by the user's life categories.

## Tags (every card)

- Importance: high / medium / low. The user sets or corrects it.
- Countdown: computed from the deadline date. Never hand-typed.
- Effort: ⚡ minutes / 🕐 ~1 hour / 🪑 sit-down session.

## Card contents

What it is · current status · decision needed from the user ·
consequence of not doing it · next step (≤ 25 minutes, checkable).
Opportunity cards add: "🎁 If this works out: <one concrete payoff>".

## Statuses

Needs my decision / In progress / Waiting on someone else / Unverified.
Never upgrade "started / looking at it" into "decided". Without the
user's explicit go-ahead, it stays "needs my decision".

## Nightly reconciliation

1. Read the day's conversations across all chats.
2. Read board comments the user left; apply them.
3. Close confirmed-done items; stamp them visibly (progress record).
4. Add new open loops; update statuses and deadlines.
5. Re-sort zones; recompute countdowns.
6. Verify the rendered board matches the source (count items).
7. Send a short change report: added / closed / moved. Nothing more.

## Rules

- One-sentence introduction for every item when listing them in chat;
  bare names get forgotten.
- Drafts prepared for the user are "draft, awaiting your review" until
  the user says they are good. Never call a draft ready to submit.
- Nothing external (sending, submitting, paying, publishing) happens
  from the board without the user's explicit approval of the exact text.
- If a status cannot be verified, mark it Unverified. Do not guess.

## Language

- Match the user's language. If the user writes in Chinese, run the
  board entirely in Chinese; if in English, entirely in English.
  Do not mix languages on cards, in zone names, or in reports.
- The bilingual README is documentation only. In actual use, the
  board is single-language: pick the user's language once and keep
  every card, tag label, status, and nightly report in it.
- Keep proper nouns (people, places, product names) as-is; translate
  everything else, including zone names and status labels.
