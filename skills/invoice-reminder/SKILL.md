---
name: invoice-reminder
description: Reminds one or several customers about an unpaid or upcoming invoice by RCS, SMS or email through Bi-way, with reply buttons whose answers come back per invoice reference. The reference, amount and due date come from the user or from their own invoicing tool, never from Bi-way. Use when the user wants to chase or remind an invoice. Triggers include "relance la facture", "relancer les impayés", "rappel de paiement", "facture en retard", "échéance", "invoice reminder", "chase unpaid invoices", "payment reminder".
license: MIT
---

# Invoice reminder

## 1. Gather

- For each invoice: **reference**, **amount**, **due date**, and the **customer** (name, mobile or
  email). They come from the user, or from the user's own invoicing tool if it is connected to the assistant.
  Never look for invoices in Bi-way: its financial records are not reachable.
- Find each customer with `search_contacts` (a name, phone or email the user gave), or create one
  that comes from the invoicing tool with `find_or_create_contact` (never modifies an existing contact).
  For a person working for a company record, use `search_pro_contacts`.
- `get_account_overview` once: prefer RCS when it is launched (buttons), email for long details.

## 2. Write

- Text (French example), personalised per recipient with `values`:
  « Bonjour [civility] [name], sauf erreur de notre part, la facture [facture] de [montant], échue le
  [echeance], reste à régler. Pouvez-vous nous indiquer où en est le règlement ? »
- Values per contact: `{"facture": "F-118", "montant": "240.50 €", "echeance": "15/11/2026"}` — no
  comma in a value (write `240.50 €`).
- Buttons (RCS), each with its follow-up created first with `create_reply_followup`:
  - « Déjà réglée » → « Merci ! Nous vérifions le règlement et revenons vers vous si besoin. »
  - « Je règle cette semaine » → « C'est noté, merci. »
  - « Être rappelé » → « Entendu, nous vous rappelons rapidement. »
  - Optionally an `open_url` button « Payer en ligne » if the user gives a payment link.
- By SMS (no buttons): end with a clear invitation to reply and set `invites_reply`.

## 3. Send

- `purpose`: `transactional` (no STOP).
- `prepare_send`, show the count, cost and preview, then `send_prepared` after an explicit yes.
- Tell the user that answers arrive in the Bi-way inbox and the mobile app.

## 4. Follow up

- Later, `list_send_references` with `reference_tag` `facture` tells, per invoice, who confirmed,
  chose another button, replied freely or did not answer — no personal data.
- Offer to update the invoicing tool from these answers, only with the user's agreement.

## Rules

Every message offers a way to answer; two steps to send; no STOP (not marketing); ask the contact
data question word for word when a tool returns it; never list people; never Bi-way's financial
records; answer in the user's language without ids or tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
