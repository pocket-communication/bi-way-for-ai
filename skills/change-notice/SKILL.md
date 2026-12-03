---
name: change-notice
description: Informs customers of a change (new opening hours, new address, closing days, new phone number, a rescheduled date) by RCS, SMS or email through Bi-way, with a way to answer. Use for one customer, a group, or everyone with an appointment in a period. Triggers include "prévenir d'un changement", "nouveaux horaires", "fermeture exceptionnelle", "on déménage", "le rendez-vous change de date", "notify customers of a change", "new opening hours", "we are moving".
license: MIT
---

# Change notice

## 1. Gather

- **What changes**, from when, and what the customer should do (nothing, confirm, choose another
  time).
- **Who is concerned**: one customer (`search_contacts`), a group (`list_contact_groups`), or
  everyone with an appointment in a period (`count_bookings` to see how many, then the `bookings`
  criterion of `prepare_send`).

## 2. Write

- Text (French example):
  « Bonjour [surname], à partir du [date], notre magasin ouvre du mardi au samedi, de 9 h à 19 h.
  Une question ? Répondez à ce message. »
- For appointments that move: « Bonjour [surname], votre rendez-vous du [rdv_date] à [rdv_heure]
  doit être déplacé. Quel créneau vous convient ? » with reply buttons, each with a follow-up created
  first with `create_reply_followup` (for instance « Me rappeler » → « Entendu, nous vous rappelons
  pour fixer un nouveau créneau. »).
- `location` button for a new address, `dial` for a new number.
- A pure information message still invites a reply (`invites_reply`).

## 3. Send

- `purpose`: `information` (not marketing: no STOP), unless the message also promotes an offer.
- One-to-one or per-appointment: `prepare_send`, show the result, `send_prepared` after an explicit
  yes. A whole group: `save_as_draft` lets the user review and send it from Bi-way.

## Rules

Every message offers a way to answer; two steps to send; STOP only for marketing; ask the contact
data question word for word when a tool returns it; never list people; answer in the user's language
without ids or tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
