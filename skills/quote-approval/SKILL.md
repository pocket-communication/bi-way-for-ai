---
name: quote-approval
description: Sends a quote to a customer, or reminds them of a pending quote, by RCS, SMS or email through Bi-way, with buttons to accept, ask a question or decline, and reports the answers per quote reference. The reference, amount and validity come from the user or from their own quoting tool, never from Bi-way. Use when the user wants a quote accepted, signed or followed up. Triggers include "faire valider un devis", "relancer un devis", "le client a-t-il accepté le devis", "devis en attente", "quote approval", "follow up a quote", "get the quote accepted".
license: MIT
---

# Quote approval

## 1. Gather

- For each quote: **reference**, **amount**, **validity date**, the **customer**, and if possible a
  **link** to view or sign the quote. They come from the user or their quoting tool, never from Bi-way.
- Find each customer: `search_contacts`, `find_or_create_contact`, or `search_pro_contacts` for a
  person of a company record.
- `get_account_overview` once to choose the channel (RCS for buttons, email to attach the PDF from
  the Bi-way gallery with `attachment_ids`, or to link it).

## 2. Write

- Text (French example):
  « Bonjour [civility] [name], voici notre devis [devis] de [montant], valable jusqu'au [validite].
  Pouvez-vous nous donner votre accord ? »
- Values per contact: `{"devis": "D-2026-042", "montant": "1 250 €", "validite": "31/12/2026"}`.
- Buttons, each with a follow-up created first with `create_reply_followup`:
  - « J'accepte » → « Merci pour votre confiance ! Nous vous recontactons pour la suite. »
  - « J'ai une question » → « Bien sûr : écrivez-nous votre question ici, nous vous répondons vite. »
  - « Je refuse » → « C'est noté. Merci de nous avoir consultés. »
  - `open_url` « Voir le devis » when the user gives a link.

## 3. Send

- `purpose`: `transactional`.
- `prepare_send`, show the result, `send_prepared` after an explicit yes.

## 4. Follow up

- `list_send_references` with `reference_tag` `devis`: accepted, question, refused, no answer, per
  quote. `get_contact_reply` for one customer.
- For quotes without an answer after a few days, the `no-reply-follow-up` skill writes again only to
  them.
- Offer to update the quoting tool from the answers, only with the user's agreement.

## Rules

Every message offers a way to answer; two steps to send; no STOP; ask the contact data question word
for word when a tool returns it; never list people; never Bi-way's financial records; answer in the
user's language without ids or tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
