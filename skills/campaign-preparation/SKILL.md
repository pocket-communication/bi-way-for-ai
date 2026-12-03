---
name: campaign-preparation
description: Prepares a marketing campaign (promotion, offer, newsletter, new product) by RCS, SMS or email through Bi-way, with reply buttons and their follow-ups, the STOP mention handled automatically, and saves it as a Bi-way draft for the user to review and send. Use when the user wants to promote something to a group of customers. Triggers include "préparer une campagne", "promo", "offre du mois", "newsletter", "campagne SMS", "campagne RCS", "marketing campaign", "promote to my customers", "send a newsletter".
license: MIT
---

# Campaign preparation

## 1. Gather

- **Goal and offer**, the **audience** (a group: `list_contact_groups`), the **channel**
  (`get_account_overview`: RCS card with an image, SMS, or email newsletter), the **date**.
- Remind the user once that recipients must have agreed to receive marketing messages.
- Images: `list_gallery_images` (RCS card image, email images).

## 2. Write

- RCS: a card (title, text, image) and up to 4 buttons; SMS: short text inviting a reply; email:
  subject and HTML body inviting a reply.
- Every reply button gets its follow-up first with `create_reply_followup`, for instance:
  - « Je réserve » → « Merci ! Nous vous recontactons pour confirmer votre réservation. »
  - « Plus d'infos » → « Bien sûr : posez votre question ici, nous vous répondons. »
  - an `open_url` button to the offer page if the user has one.
- Reusable content: `save_message_template` keeps the message as a Bi-way template.

## 3. Save or send

- `purpose`: `marketing` — the connector adds the STOP mention when the account requires it. Never
  add it yourself.
- Groups: prefer `save_as_draft` (title, groups, date): the user reviews and sends it from Bi-way's
  campaign page. Give the simulated count and estimated cost.
- For large campaigns, suggest the campaign report by email (`set_campaign_report_recipient`, a staff
  member the user names); for small ones, the Bi-way mobile app.
- Sending directly is possible (`prepare_send`, then `send_prepared` after an explicit yes).

## Rules

Every message offers a way to answer; STOP only for marketing, handled by the connector; remind the
consent once; never list people; answer in the user's language without ids or tool names.

No health data: decline any part of a request about the health of a person, as the `bi-way` skill
explains.
