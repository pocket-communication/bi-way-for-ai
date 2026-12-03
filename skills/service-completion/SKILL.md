---
name: service-completion
description: Closes a service with a customer by RCS, SMS or email through Bi-way, a thank-you message that asks whether everything went well, with buttons for satisfied, a problem to report, or a callback. Use after a repair, delivery, installation, visit or consultation, when the user wants to thank a customer or check satisfaction. Triggers include "clore l'intervention", "remercier le client", "tout s'est bien passé ?", "suivi après intervention", "close the job", "thank the customer", "satisfaction check after service".
license: MIT
---

# Service completion

## 1. Gather

- The **customer**, the **service** done (and its reference if the user has one), and whether a
  public review should be requested too (then see `review-request`).
- Find the customer: `search_contacts`, `find_or_create_contact`, or `search_pro_contacts`.

## 2. Write

- Text (French example):
  « Bonjour [surname], merci pour votre confiance. Notre intervention [reference] est terminée :
  tout s'est-il bien passé ? »
- Buttons, each with a follow-up created first with `create_reply_followup`:
  - « Tout va bien » → « Merci beaucoup ! Nous restons à votre disposition. »
  - « Un problème » → « Désolés ! Décrivez-nous le problème ici, nous revenons vers vous rapidement. »
  - « Être rappelé » → « Entendu, nous vous rappelons rapidement. »
- With a reference tag (`[reference]` and per-contact `values`), `list_send_references` later gives
  the answers per job.

## 3. Send

- `purpose`: `transactional` (a satisfaction question is not marketing).
- `prepare_send`, show the result, `send_prepared` after an explicit yes.
- Answers « Un problème » arrive in the Bi-way inbox and mobile app: suggest the user follows them
  there.

## Rules

Every message offers a way to answer; two steps to send; no STOP; ask the contact data question word
for word when a tool returns it; never list people; answer in the user's language without ids or
tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
