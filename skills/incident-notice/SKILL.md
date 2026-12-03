---
name: incident-notice
description: Warns customers quickly about an unforeseen event (lateness, unforeseen absence, breakdown, weather, cancellation) by RCS or SMS through Bi-way, with buttons to accept a new time, be called back or cancel. Use when today's or tomorrow's appointments, deliveries or visits are affected. Triggers include "prévenir d'un imprévu", "je suis en retard", "absence imprévue", "annuler les rendez-vous de demain", "panne", "warn customers", "running late", "cancel today's appointments".
license: MIT
---

# Incident notice

## 1. Gather

- **What happened**, which period is affected, and what is offered (wait, new time, callback,
  cancellation).
- **Who is concerned**: one customer (`search_contacts`, `find_contact_booking`), or everyone with an
  appointment in the period — `count_bookings` to tell the user how many, then the `bookings`
  criterion of `prepare_send` (Bi-way finds them and fills `[rdv_date]` and `[rdv_heure]`).

## 2. Write

- Text (French example):
  « Bonjour [surname], en raison d'un imprévu, nous ne pourrons pas assurer votre rendez-vous du
  [rdv_date] à [rdv_heure]. Toutes nos excuses. Que préférez-vous ? »
- Buttons, each with a follow-up created first with `create_reply_followup`:
  - « Nouveau rendez-vous » → « Merci ! Nous vous rappelons pour fixer un nouveau créneau. »
  - « Être rappelé » → « Entendu, nous vous rappelons rapidement. »
  - « Annuler » → « C'est noté, votre rendez-vous est annulé. »
- Never give a health reason, not even the user's own: « un imprévu » is enough.
- Keep it short: SMS is often the fastest for today; RCS falls back to SMS where it cannot be shown.

## 3. Send

- `purpose`: `transactional`.
- `prepare_send`, show the count and the preview, `send_prepared` after an explicit yes. If the
  bookings changed in the meantime, the preparation becomes stale: prepare again.
- Remind the user that Bi-way's automatic reminders for these appointments may still go out unless
  the appointments are cancelled or moved in Bi-way.

## Rules

Every message offers a way to answer; two steps to send; no STOP; ask the contact data question word
for word when a tool returns it; never list people; answer in the user's language without ids or
tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
