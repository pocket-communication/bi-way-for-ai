# Bi-way for AI assistants

Message your own customers from your AI assistant (Claude, ChatGPT, Codex, Mistral Vibe): invoice
and quote reminders, appointment and service confirmations, notices, campaigns and review requests,
by **RCS**, **SMS** or **email**, with reply buttons whose answers come back to you.

[Bi-way](https://www.bi-way.fr/) is the messaging platform of Pocket Communication. RCS is the
successor of SMS in the phone's messaging app: messages come from your brand's verified profile and
can show images, cards and buttons. This plugin bundles the **Bi-way connector** (a remote MCP
server) and **skills** that teach the assistant how to run each business task the Bi-way way.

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
| `incident-notice` | “I can't open tomorrow: warn tomorrow's appointments” |
| `campaign-preparation` | “Prepare the December promotion for the Clients group” |
| `event-invitation` | “Invite the VIP group to our open day on 13 December” |
| `review-request` | “Ask this week's customers for a Google review” |
| `send-report` | “Where are we with the answers to the invoice reminders?” |
| `no-reply-follow-up` | “Remind those who did not answer the quote” |
| `bi-way` | “What can Bi-way do?” — the rules every message follows |

Ask in English or in French: the assistant answers in your language, and writes the messages in
your customers' language.

Every message offers a way to answer: reply buttons whose follow-up is written in advance, or a clear
invitation to reply. Nothing is sent before you approve a simulation that shows the number of
recipients, the cost in credits and a preview. Group campaigns can be saved as drafts that you send
from Bi-way.

## Requirements

- A Bi-way account (Pocket Communication), with credits for the channels you use. For RCS buttons,
  a launched RCS agent; reply buttons need the account's chat service.
- One of these assistants: Claude (claude.ai, Claude Desktop, Cowork, Claude Code), ChatGPT
  (Business, Enterprise or Edu workspace), Codex, Mistral Vibe.

## Installation

The plugin is the same for every assistant: the connector `https://mcp.bi-way.fr/mcp` and the
skills of the `skills` folder. Each assistant installs them its own way. When you connect, you sign
in to your Bi-way account and authorise the assistant.

### Claude: claude.ai, Claude Desktop, Cowork

Customize › Plugins › Add › Add marketplace, enter `pocket-communication/bi-way-for-ai`, then
install **Bi-way**. Open the plugin's Connectors tab and connect Bi-way.

On a Team or Enterprise plan, each member adds the marketplace from their own Customize menu, when
the Owner allows it: organisation marketplaces accept private repositories only.

To add only the connector, without the skills, open
[this link](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Bi-way&connectorUrl=https%3A%2F%2Fmcp.bi-way.fr%2Fmcp)
while signed in to claude.ai: it opens the **Add custom connector** dialog with the name `Bi-way`
and the URL `https://mcp.bi-way.fr/mcp` filled in. Check them, confirm, then connect Bi-way. On a
Team or Enterprise plan, an Owner adds it for the whole organisation with
[the admin link](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=Bi-way&connectorUrl=https%3A%2F%2Fmcp.bi-way.fr%2Fmcp).
On the Free plan, Claude allows one custom connector.

### Claude Code

```
/plugin marketplace add pocket-communication/bi-way-for-ai
/plugin install bi-way@pocket-communication
```

Then run `/mcp`, select `bi-way` and sign in to your Bi-way account.

### ChatGPT

In a Business, Enterprise or Edu workspace (on Business, an admin or owner adds it):

1. On chatgpt.com/plugins, select **+**, then **Add custom MCP server**.
2. Enter the name `Bi-way` and, under **Connection**, the URL `https://mcp.bi-way.fr/mcp`.
3. Choose OAuth as authentication, confirm, then select **Create as a plugin**.
4. In a conversation, type `@` and select Bi-way.

A workspace admin can also import this repository as a plugin marketplace, to give everyone the
skills with the connector.

### Codex

```
codex mcp add bi-way --url https://mcp.bi-way.fr/mcp
codex mcp login bi-way
```

For the skills, copy the folders of `skills` into `~/.agents/skills` (or into the `.agents/skills`
folder of a project).

### Mistral Vibe, command line

Plugins are experimental in Vibe.

```
git clone https://github.com/pocket-communication/bi-way-for-ai ~/.vibe/plugins/bi-way
```

Then start a new session (or run `/reload-plugins`) and sign in with `/mcp login bi-way`.

### Mistral Vibe, web

An administrator of the workspace adds the connector: Connectors › **+ Add Connector** › **Custom
MCP Connector**, name `bi-way`, server URL `https://mcp.bi-way.fr/mcp`, then **Connect**.

Vibe does not install plugins on the web: create the skills you need in Context › Skills › **New
Skill**, with the content of `skills/<name>/SKILL.md`. Start with `bi-way`, which holds the rules
every message follows.

You can disconnect an assistant at any time in Bi-way, Settings › Security.

## Your data

The [connector page](https://www.bi-way.fr/ai-connector/) on www.bi-way.fr (in French) lists every
tool with its effect, what the connector refuses, and its privacy policy.

- The assistant reaches Bi-way through the connector at `https://mcp.bi-way.fr/mcp`, with the rights
  of the Bi-way account you authorised (OAuth). Only messaging tools are open: no API keys, no
  settings, no deletions, and none of the financial records Bi-way holds (invoices, payments,
  contracts, prices).
- What the tools return goes with the conversation to the provider of your assistant: Anthropic for
  Claude, OpenAI for ChatGPT and Codex, Mistral AI for Vibe. Before any contact data, the connector
  asks you, once per conversation, whether names may be shared; otherwise the assistant works in
  **masked mode** (“Contact n° 11”, masked phone numbers) and messages are personalised by Bi-way
  when sending. Accounts that see every company record of the platform always stay masked.
- The assistant never receives lists of people or exports: searches start from what you name and
  return 5 results at most; appointments are counted; answers come back per reference, without
  names.
- **No health data.** The connector and its skills do not handle information about the health of a
  person: such requests are declined. Bi-way chooses which kinds of accounts may connect an AI
  assistant, and accounts of health professionals are not among them.
- Marketing messages carry the STOP mention when your account requires it; you remain responsible for
  your recipients' consent.
- Privacy policy of the connector:
  [www.bi-way.fr/ai-connector/#confidentialite](https://www.bi-way.fr/ai-connector/#confidentialite)
  (in French) · Terms: [www.bi-way.fr/cgu](https://www.bi-way.fr/cgu/)

## Support

- Bi-way: [www.bi-way.fr](https://www.bi-way.fr/)
- Issues with this plugin: [GitHub issues](https://github.com/pocket-communication/bi-way-for-ai/issues)

## License

[MIT](LICENSE) © Pocket Communication
