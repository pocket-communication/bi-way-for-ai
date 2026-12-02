<p align="center">
  <img src="docs/images/biway.png" alt="Bi-way" width="96" height="96">
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/images/pocket-communication.png" alt="Pocket Communication" width="96" height="96">
</p>

# Bi-way for Claude

Message your own customers from Claude: invoice and quote reminders, appointment and service
confirmations, notices, campaigns and review requests, by **RCS**, **SMS** or **email**, with reply
buttons whose answers come back to you.

[Bi-way](https://www.bi-way.fr/) is the messaging platform of Pocket Communication. RCS is the
successor of SMS in the phone's messaging app: messages come from your brand's verified profile and
can show images, cards and buttons. This plugin bundles the **Bi-way connector** (a remote MCP
server) and **skills** that teach Claude how to run each business task the Bi-way way.

> **RCS is currently available on French mobile operators only.** Where a phone cannot receive RCS,
> Bi-way sends an SMS instead, with a link to a web page that shows the same buttons.

## What you can ask

| Skill | For example |
|---|---|
| `invoice-reminder` | “Remind Mr Dupont about invoice F-118, 240 €, due on 15 November” |
| `quote-approval` | “Send quote D-042 to Garage Martin and ask them to accept it” |
| `service-confirmation` | “Remind Mrs Leroy of our video call tomorrow at 10, with an add-to-calendar button” |
| `service-completion` | “Thank today's customers and ask if everything went well” |
| `order-ready` | “Tell Mr Petit that his motorbike is ready” |
| `document-request` | “Ask for the insurance certificate missing from file 2026-118” |
| `change-notice` | “Tell my customers about our new opening hours” |
| `incident-notice` | “I'm ill: warn tomorrow's appointments” |
| `campaign-preparation` | “Prepare the December promotion for the Clients group” |
| `event-invitation` | “Invite the VIP group to our open day on 13 December” |
| `review-request` | “Ask this week's customers for a Google review” |
| `send-report` | “Where are we with the answers to the invoice reminders?” |
| `no-reply-follow-up` | “Remind those who did not answer the quote” |
| `bi-way` | “What can Bi-way do?” — the rules every message follows |

Ask in English or in French: Claude answers in your language, and writes the messages in your
customers' language.

Every message offers a way to answer: reply buttons whose follow-up is written in advance, or a clear
invitation to reply. Nothing is sent before you approve a simulation that shows the number of
recipients, the cost in credits and a preview. Group campaigns can be saved as drafts that you send
from Bi-way.

## Requirements

- A Bi-way account (Pocket Communication), with credits for the channels you use. For RCS buttons,
  a launched RCS agent; reply buttons need the account's chat service.
- Claude (claude.ai, Claude Desktop, Cowork or Claude Code).

## Installation

**claude.ai, Claude Desktop, Cowork** — Customize › Plugins › Add › Add marketplace, enter
`pocket-communication/bi-way-for-claude`, then install **Bi-way**. Open the plugin's Connectors tab
and connect Bi-way: you sign in to your Bi-way account and authorise Claude.

**Claude Code**

```
/plugin marketplace add pocket-communication/bi-way-for-claude
/plugin install bi-way@pocket-communication
```

Then run `/mcp`, select `bi-way` and sign in to your Bi-way account.

You can disconnect Claude at any time in Bi-way, Settings › Security.

## Your data

- Claude reaches Bi-way through the connector at `https://mcp.bi-way.fr/mcp`, with the rights of the
  Bi-way account you authorised (OAuth). Only messaging tools are open: no API keys, no settings, no
  deletions, and none of the financial records Bi-way holds (invoices, payments, contracts, prices).
- What the tools return goes to Anthropic with the conversation. Before any contact data, the
  connector asks you, once per conversation, whether names may be shared; otherwise Claude works in
  **masked mode** (“Contact n° 11”, masked phone numbers) and messages are personalised by Bi-way
  when sending. Accounts that see every company record of the platform always stay masked.
- Claude never receives lists of people or exports: searches start from what you name and return 5
  results at most; appointments are counted; answers come back per reference, without names.
- Marketing messages carry the STOP mention when your account requires it; you remain responsible for
  your recipients' consent.
- Privacy policy: [www.bi-way.fr/politique-de-confidentialite](https://www.bi-way.fr/politique-de-confidentialite/) ·
  Terms: [www.bi-way.fr/cgu](https://www.bi-way.fr/cgu/)

## Support

- Bi-way: [www.bi-way.fr](https://www.bi-way.fr/)
- Issues with this plugin: [GitHub issues](https://github.com/pocket-communication/bi-way-for-claude/issues)

## License

[MIT](LICENSE) © Pocket Communication
