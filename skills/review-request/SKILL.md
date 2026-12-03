---
name: review-request
description: Asks customers for a public review (Google, Facebook or any review page) by RCS, SMS or email through Bi-way, with a review link for everyone and a way to send a private remark. Use after a purchase, service or stay. Triggers include "demander un avis", "avis Google", "faire noter le magasin", "obtenir des avis clients", "ask for a review", "Google review request", "get more reviews".
license: MIT
---

# Review request

## 1. Gather

- The **review link** (Google Business Profile, Facebook…), given by the user.
- The **customers**: a few named ones (`search_contacts`), or a group (`list_contact_groups`).

## 2. Write

- Every recipient gets the same review link: never send it only to customers who said they were
  satisfied, and never offer anything in exchange for a review (review platforms forbid both).
- Text (French example): « Bonjour [surname], merci pour votre visite ! Votre avis compte beaucoup
  pour nous : »
- Buttons:
  - `open_url` « Laisser un avis » with the review link;
  - « Une remarque ? » → follow-up created first with `create_reply_followup`: « Merci ! Dites-nous
    ici ce que nous pourrions améliorer, nous lisons chaque message. »
- By SMS (no buttons): put the review link in the text and invite a reply for any remark.

## 3. Send

- `purpose`: `marketing` when sent to a group (the connector adds STOP when the account requires it);
  `transactional` for a one-to-one follow-up right after a service.
- `prepare_send`, show the result, `send_prepared` after an explicit yes; or `save_as_draft` for a
  group.

## Rules

Every message offers a way to answer; STOP only for marketing; ask the contact data question word for
word when a tool returns it; never list people; answer in the user's language without ids or tool
names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
