---
name: no-reply-follow-up
description: Writes again, through Bi-way, only to the recipients of a previous send who did not answer, who answered with free text, or who chose a given button — Bi-way selects them itself, no list of people is shown. Use for a second reminder (invoice, quote, document, invitation) or to continue with those who said yes. Triggers include "relancer ceux qui n'ont pas répondu", "deuxième relance", "relancer les sans-réponse", "écrire à ceux qui ont accepté", "follow up non-responders", "remind those who did not answer".
license: MIT
---

# No-reply follow-up

## 1. Find the send and the audience

- Identify the previous send: `list_recent_sends`, or the one made in this conversation.
- `get_send_report` tells how many did not answer and lists the buttons with their keyword (internal,
  never shown to the user).
- The audience is `from_send`: `{send_id, reply}` with `reply` = `none` (no answer at all), `free`
  (free text only), or a button's keyword (those who chose it).

## 2. Write

- A shorter, polite second message (French example):
  « Bonjour [surname], nous revenons vers vous au sujet de notre précédent message : pouvez-vous nous
  répondre ? »
- Reply buttons with follow-ups (`create_reply_followup`), as for the first message. The previous
  buttons can be reused if their follow-ups still fit.
- Per-person values cannot be used with `from_send`: keep the text generic, or use Bi-way tags of the
  contact (`[civility]`, `[surname]`, `[name]`).

## 3. Send

- Same `purpose` as the first send (no STOP unless it was marketing).
- `prepare_send` with `recipients.from_send`, show the count and the preview, `send_prepared` after
  an explicit yes; or `save_as_draft` with `from_send` for the user to send it from Bi-way.

## Rules

Every message offers a way to answer; two steps to send; STOP only for marketing; never list people
— Bi-way finds the recipients; answer in the user's language without ids, keywords or tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
