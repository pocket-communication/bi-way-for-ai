---
name: order-ready
description: Tells a customer that their order, repair, vehicle or parcel is ready, by RCS, SMS or email through Bi-way, with buttons to say when they will come, ask for delivery or be called, plus the address and opening hours. Use when something is ready to be collected or delivered. Triggers include "commande prête", "le véhicule est prêt", "prévenir le client que c'est prêt", "à retirer en magasin", "order ready", "ready for pickup", "your repair is done".
license: MIT
---

# Order ready

## 1. Gather

- The **customer**, the **order** (reference or short description), where and when to collect it
  (address, opening hours), and any balance or document to bring — as the user states them.
- Find the customer: `search_contacts`, `find_or_create_contact`, or `search_pro_contacts`.

## 2. Write

- Text (French example):
  « Bonjour [surname], votre commande [commande] est prête. Vous pouvez la retirer au magasin du
  lundi au samedi, de 9 h à 19 h. Quand passerez-vous ? »
- Buttons, each reply button with a follow-up created first with `create_reply_followup`:
  - « Je passe aujourd'hui » → « Parfait, à tout à l'heure ! »
  - « Je passe demain » → « C'est noté, à demain ! »
  - « Être rappelé » → « Entendu, nous vous rappelons. »
  - `location` « Itinéraire » with the shop address; `dial` « Appeler » with the shop number.
- Values per contact for `[commande]` when several customers are told at once.

## 3. Send

- `purpose`: `transactional`.
- `prepare_send`, show the result, `send_prepared` after an explicit yes.

## Rules

Every message offers a way to answer; two steps to send; no STOP; ask the contact data question word
for word when a tool returns it; never list people; never Bi-way's financial records; answer in the
user's language without ids or tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
