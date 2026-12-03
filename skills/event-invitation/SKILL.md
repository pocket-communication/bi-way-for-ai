---
name: event-invitation
description: Invites customers to an event (open day, workshop, launch, show, webinar) by RCS, SMS or email through Bi-way, with buttons to accept, decline or ask a question, an add-to-calendar button and the address or link, then reports who accepted. Use when the user organises an event and wants answers. Triggers include "inviter à un évènement", "portes ouvertes", "invitation à l'atelier", "soirée de lancement", "webinaire", "invite customers to an event", "open day invitation", "RSVP".
license: MIT
---

# Event invitation

## 1. Gather

- The **event** (name, date, start and end, place or link), the **audience** (a group, or a few
  customers the user names), and whether seats are limited.
- `get_account_overview` once: RCS shows the calendar and location buttons.
- Remind the user once that an invitation that promotes the business is marketing: recipients must
  have agreed to receive it.

## 2. Write

- Text or card (French example):
  « Bonjour [surname], nous organisons nos portes ouvertes le samedi 13 décembre, de 10 h à 18 h.
  Serez-vous des nôtres ? »
- Buttons, each reply button with a follow-up created first with `create_reply_followup`:
  - « Je viens » → « Merci, nous avons hâte de vous accueillir ! »
  - « Je ne peux pas » → « Dommage ! Merci de nous avoir répondu. »
  - « Une question » → « Bien sûr : écrivez-nous votre question ici. »
  - `calendar` « Ajouter à l'agenda », `location` « Itinéraire » or `open_url` « S'inscrire ».

## 3. Save or send

- `purpose`: `marketing` for a commercial event (the connector adds STOP when required);
  `information` for a purely practical one (an AGM, a training for existing customers).
- A group: `save_as_draft`; a few customers: `prepare_send`, then `send_prepared` after an explicit
  yes.
- Later, `get_send_report` gives how many chose « Je viens »; `no-reply-follow-up` writes again only
  to those who did not answer.

## Rules

Every message offers a way to answer; STOP only for marketing; ask the contact data question word for
word when a tool returns it; never list people; answer in the user's language without ids or tool
names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
