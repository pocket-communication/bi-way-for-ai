# Changelog

## 0.2.1 — 2026-12-18

- Privacy policy of the plugin: the connector page,
  [www.bi-way.fr/ai-connector/](https://www.bi-way.fr/ai-connector/), which holds the connector's
  own policy, instead of the website's policy, which covers the website only.
- README: link to the connector page (every tool with its effect, what the connector refuses), a
  direct link to add the connector alone in claude.ai, and a note for Team and Enterprise plans.
- `document-request`: “proof of address” replaces “prescription” among the example documents, in
  line with the no-health-data rule.

## 0.2.0 — 2026-12-03

- One plugin for several AI assistants: the repository becomes `bi-way-for-ai`, with the portable
  Agent Plugins 1.0 manifest (`plugin.json` and `mcp.json` at the root) next to the Claude one.
- Skills no longer name Claude: they speak of the assistant in use.
- No health data: every skill declines the part of a request about the health of a person.
- README: installation for Claude, ChatGPT, Codex and Mistral Vibe; logos removed (their HTML showed
  as text in plugin viewers).

## 0.1.0 — 2026-12-02

- First version: the Bi-way connector (`https://mcp.bi-way.fr/mcp`) and 14 skills — `bi-way`,
  `invoice-reminder`, `quote-approval`, `service-confirmation`, `service-completion`, `order-ready`,
  `document-request`, `change-notice`, `incident-notice`, `campaign-preparation`, `event-invitation`,
  `review-request`, `send-report`, `no-reply-follow-up`.
