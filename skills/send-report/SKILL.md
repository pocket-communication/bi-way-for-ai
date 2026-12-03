---
name: send-report
description: Reports on a Bi-way send without personal data — delivery, reading, answers per button, free replies, STOP, completion — and, for per-person sends about invoices or quotes, the answers per reference. Use when the user asks how a campaign or reminder went, who answered, or wants to update another tool from the answers. Triggers include "bilan de l'envoi", "résultats de la campagne", "qui a répondu", "combien ont confirmé", "où en sont les factures relancées", "campaign results", "send report", "who answered".
license: MIT
---

# Send report

## 1. Find the send

- `list_recent_sends` shows the latest sends (title, date, channels, recipients) to identify the one
  the user means; a send made in this conversation is known from `send_prepared`.

## 2. Report

- `get_send_report`: delivered and read, answers per button, free replies, STOP, completion of the
  follow-ups, delays. Present the figures in plain words, with rates.
- Per-person sends with a reference tag (invoice, quote, file): `list_send_references` with that tag
  gives, per reference, the status and the button chosen — no names, no addresses. If the tag is not
  in the send, the result lists the send's tags.
- One person the user names: `search_contacts`, then `get_contact_reply`.
- Free replies are counted, not read: their text stays in the Bi-way inbox and mobile app.

## 3. Next steps

- Offer to write again only to those who did not answer, or who chose a given button
  (`no-reply-follow-up`).
- Offer to update the user's other tool (invoicing, CRM) from the answers per reference, only with
  their agreement.
- For campaigns sent from Bi-way, the campaign report can go by email to a staff member the user
  names (`set_campaign_report_recipient`).

## Rules

Never list people and never export: lists and exports are done in Bi-way; ask the contact data
question word for word when a tool returns it; answer in the user's language without ids, keywords
or tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
