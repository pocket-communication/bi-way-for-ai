---
name: document-request
description: Asks a customer for a missing document (ID, certificate, signed form, photo, insurance, proof of address) by RCS, SMS or email through Bi-way, with buttons to say it is sent, ask for more time or ask a question, and an optional upload link. Use when a file, signature or document is missing from a customer. Triggers include "réclamer un document", "il manque un justificatif", "demander une pièce", "relancer pour le document", "request a document", "missing paperwork", "ask the customer to send".
license: MIT
---

# Document request

## 1. Gather

- The **customer**, the **document** needed and why, the **deadline**, and how to send it (reply by
  email, upload link, drop-off address) — as the user states them.
- Find the customer: `search_contacts`, `find_or_create_contact`, or `search_pro_contacts`.

## 2. Write

- Text (French example):
  « Bonjour [civility] [name], pour finaliser votre dossier [dossier], il nous manque : [document].
  Pouvez-vous nous le transmettre avant le [date] ? »
- Buttons, each reply button with a follow-up created first with `create_reply_followup`:
  - « C'est envoyé » → « Merci ! Nous vérifions sa réception et revenons vers vous si besoin. »
  - « Il me faut du temps » → « Pas de souci : indiquez-nous ici quand vous pourrez l'envoyer. »
  - « J'ai une question » → « Bien sûr, écrivez-nous votre question ici. »
  - `open_url` « Déposer le document » when the user gives an upload link.
- By email, the request can be detailed in the body; never attach the customer's own data.
- With `[dossier]` as a reference tag, `list_send_references` later tells which files answered.

## 3. Send

- `purpose`: `transactional`.
- `prepare_send`, show the result, `send_prepared` after an explicit yes.

## Rules

Every message offers a way to answer; two steps to send; no STOP; ask the contact data question word
for word when a tool returns it; never list people; answer in the user's language without ids or
tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
