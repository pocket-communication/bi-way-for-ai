---
name: service-confirmation
description: Asks a customer to confirm a service, visit, delivery, video call or appointment by RCS, SMS or email through Bi-way, with buttons to confirm, reschedule or cancel, an add-to-calendar button and the address or link. Use when the user wants a customer to confirm a date, or to send a reminder for one specific appointment. Triggers include "confirmer une intervention", "confirmer le rendez-vous", "rappel de rendez-vous", "rappelle-lui notre visio de demain", "confirm the appointment", "confirm the delivery", "appointment reminder".
license: MIT
---

# Service confirmation

## 1. Gather

- The **customer**, the **date and time** (start and end), the **place** (address) or the **link**
  (video call), and what the service is.
- Find the customer: `search_contacts`, `find_or_create_contact`, or `search_pro_contacts`.
- Check `find_contact_booking` for this customer: if the appointment is already in a Bi-way calendar,
  its automatic reminders may already cover it — say so instead of sending a duplicate.
- `get_account_overview` once: RCS shows the calendar and location buttons.

## 2. Write

- Text (French example):
  « Bonjour [surname], nous confirmons notre rendez-vous du [date] à [heure] : [objet]. Merci de nous
  confirmer votre présence. »
- Buttons, each reply button with a follow-up created first with `create_reply_followup`:
  - « Je confirme » → « Merci, à très bientôt ! »
  - « Je souhaite décaler » → « Entendu : proposez-nous un autre moment ici, nous revenons vers vous. »
  - « Annuler » → « C'est noté, le rendez-vous est annulé. N'hésitez pas à nous recontacter. »
  - `calendar` « Ajouter à l'agenda » (title, `start` and `end` as `YYYY-MM-DD HH:mm`, Paris time).
  - `location` « Itinéraire » with the address, or `open_url` « Rejoindre la visio » with the link.
- For several customers with an appointment in a period, use the `bookings` criterion of
  `prepare_send`: Bi-way finds them and fills `[rdv_date]` and `[rdv_heure]`; you only see the count.

## 3. Send

- `purpose`: `transactional`.
- `prepare_send`, show the result, `send_prepared` after an explicit yes. A `send_at`
  (`YYYY-MM-DD HH:mm`, Paris time) schedules it, for instance the day before.

## Rules

Every message offers a way to answer; two steps to send; no STOP; ask the contact data question word
for word when a tool returns it; never list people; answer in the user's language without ids or
tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
