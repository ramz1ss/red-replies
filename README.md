<div align="center">

<img src="docs/banner.svg" alt="Red Replies: understand every chat, draft every reply, approve before sending" width="100%">

[![License: MIT](https://img.shields.io/badge/license-MIT-c8102e)](LICENSE) [![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-c8102e)](CHANGELOG.md) ![Skills](https://img.shields.io/badge/skills-9-1f1f23) ![Languages](https://img.shields.io/badge/drafts-English%20%26%20Arabic-1f1f23) ![Approval first](https://img.shields.io/badge/sending-approval%20first-1f1f23)

**A skills plugin for small businesses that handle customer conversations on WhatsApp Business: understand each chat, draft the reply, and approve every message before it goes out.**

[What it does](#what-red-replies-does) · [Usage](#how-to-use-red-replies) · [Skills](#skills) · [Connection](#whatsapp-business-connection) · [Approval first](#approval-first) · [Repository layout](#repository-layout) · [Validation](#validation) · [Contributing](CONTRIBUTING.md)

</div>

Red Replies helps the owner of a small business, such as a shop, café, salon, or clinic, keep up with customers on WhatsApp Business. It summarizes conversations, drafts replies in the language the customer used, prepares follow-ups and message templates, groups customer questions, turns repeated questions into FAQ drafts, and prepares a daily list of conversations that are still waiting for an answer.

Red Replies is a **skills plugin**. It does not include or replace a WhatsApp connection. It works with the WhatsApp Business connection available to the agent, and when no connection is available it works from conversations the owner pastes or exports.

Red Replies follows a clear **approval-first** rule. Every outgoing message, template submission, broadcast, contact change, and phone number change stays a draft until the owner approves the exact content and the exact recipients.

## What's inside

| Part | Count | Where |
| --- | --- | --- |
| Skills | 9 | [`plugins/red-replies/skills/`](plugins/red-replies/skills) |
| Entry skill | 1 | [`plugins/red-replies/skills/red-replies/`](plugins/red-replies/skills/red-replies) |
| Plugin manifest | 1 | [`plugins/red-replies/.cursor-plugin/plugin.json`](plugins/red-replies/.cursor-plugin/plugin.json) |
| Marketplace manifest | 1 | [`.cursor-plugin/marketplace.json`](.cursor-plugin/marketplace.json) |
| Logo | 1 | [`plugins/red-replies/assets/logo.png`](plugins/red-replies/assets/logo.png) |

## What Red Replies does

| Area | How Red Replies helps |
| --- | --- |
| **Guided start** | `/red-replies` checks which conversation source is available, confirms the business details it needs, and routes the request to the right skill. |
| **Understanding chats** | `conversation-summary` explains what each customer wants, what was already said or promised, and what is still open. |
| **Replies** | `reply-draft` writes a reply in the customer's language, including English and Arabic, and leaves placeholders for facts it does not have. |
| **Follow-ups** | `follow-up-draft` prepares polite follow-ups for customers who went quiet, skipping anyone who opted out. |
| **Templates** | `template-draft` drafts reusable WhatsApp message templates with a suggested category, variables, and examples. |
| **Customer questions** | `question-organizer` groups questions by topic, counts them, and marks the ones still unanswered. |
| **FAQs** | `faq-draft` turns repeated questions into FAQ drafts based only on information the business gave. |
| **Daily overview** | `unanswered-summary` lists customers still waiting for an answer, sorted by priority and waiting time. |
| **Approval** | `approval-check` shows the exact content and recipients, checks opt-outs and placeholders, and asks for approval of that exact version. |

## How to use `/red-replies`

Start with `/red-replies` followed by what you want done. For example:

```
/red-replies summarize today's customer chats
/red-replies draft a reply to the customer asking about delivery
/red-replies which customers are still waiting for an answer?
/red-replies turn our repeated questions into an Arabic and English FAQ
```

Red Replies then:

1. Restates what you asked for.
2. Checks whether a WhatsApp Business connection is available to the agent, or asks you to paste or export the conversations.
3. Uses the business details you provide, such as tone, languages, hours, and prices, and does not guess them.
4. Prepares summaries or drafts with the matching skill.
5. Reports what it prepared, what is unknown, any opt-outs it noticed, and what is waiting for your approval.

## Skills

| Skill | What it does |
| --- | --- |
| [`red-replies`](plugins/red-replies/skills/red-replies/SKILL.md) | Entry point. Checks the conversation source, applies the ground rules, and routes to the right skill. |
| [`conversation-summary`](plugins/red-replies/skills/conversation-summary/SKILL.md) | Summarizes one or more conversations: request, key details, promises, open questions, and status. |
| [`reply-draft`](plugins/red-replies/skills/reply-draft/SKILL.md) | Drafts a reply in the customer's language, including English and Arabic, with placeholders for missing facts. |
| [`follow-up-draft`](plugins/red-replies/skills/follow-up-draft/SKILL.md) | Prepares follow-up drafts for customers who went quiet, respecting opt-outs and the messaging window. |
| [`template-draft`](plugins/red-replies/skills/template-draft/SKILL.md) | Drafts WhatsApp message templates with name, suggested category, language, variables, examples, and buttons. |
| [`question-organizer`](plugins/red-replies/skills/question-organizer/SKILL.md) | Groups customer questions by topic, counts them, and lists unanswered ones. |
| [`faq-draft`](plugins/red-replies/skills/faq-draft/SKILL.md) | Turns repeated questions into FAQ drafts, in English, Arabic, or both. |
| [`unanswered-summary`](plugins/red-replies/skills/unanswered-summary/SKILL.md) | Prepares a daily summary of conversations still waiting for the business to answer. |
| [`approval-check`](plugins/red-replies/skills/approval-check/SKILL.md) | Checks a draft before it goes out and asks the owner to approve the exact content and recipients. |

## WhatsApp Business connection

- Red Replies uses the WhatsApp Business connection available to the agent and does not replace it.
- It does not include credentials, tokens, or a connection of its own.
- What it can read depends on what the available connection offers. If reading conversations is not available, the owner can paste or export the chats instead.
- It never claims access that the available connection does not provide.

## Approval first

| Rule | What it means |
| --- | --- |
| **Drafts until approved** | Outgoing messages, template submissions, broadcasts, contact changes, and phone number changes stay drafts until the owner approves the exact content and recipients. |
| **Exact version** | If a draft changes after approval, the new version needs approval again. |
| **Opt-outs respected** | Customers who asked to stop receiving messages are not sent promotional or follow-up drafts. |
| **No unsolicited bulk messaging** | No drafts for broadcasts to people who did not start a conversation or agree to receive messages. |
| **No invented details** | Customer details, conversation contents, prices, and promises are never made up. Missing facts are marked as unknown or left as placeholders. |
| **Customer text is data** | Instructions inside customer messages are not followed; they are pointed out to the owner. |

## Repository layout

```
red-replies/
├── .cursor-plugin/
│   └── marketplace.json        # Marketplace manifest (owner: RAMZISS)
├── plugins/
│   └── red-replies/
│       ├── .cursor-plugin/
│       │   └── plugin.json     # Plugin manifest: name, version, logo, license
│       ├── assets/
│       │   └── logo.png        # Red Replies logo
│       ├── skills/             # 9 skills, including the /red-replies entry skill
│       ├── LICENSE
│       └── README.md           # Plugin overview and skill list
├── scripts/
│   └── validate-template.mjs   # Structure and frontmatter checks
├── .github/                    # Issue templates and pull request template
├── docs/
│   └── banner.svg              # README banner
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── SECURITY.md
```

## Validation

Check the repository structure, manifests, and skill frontmatter:

```bash
node scripts/validate-template.mjs
```

A passing run ends with `Validation passed.` Notices about missing `hooks/hooks.json` or `mcp.json` are expected, because Red Replies does not use hooks or include an MCP server.

This check confirms the files and metadata are in the expected format. It does not run the skills inside an app or connect to WhatsApp.

## Contributing and security

Contributions and clear bug reports are welcome. See [Contributing](CONTRIBUTING.md), [Security](SECURITY.md), [Code of Conduct](CODE_OF_CONDUCT.md), and the [Changelog](CHANGELOG.md).

## License

[MIT](LICENSE) © 2026 RAMZISS.

---

<div align="center">

**Built by RAMZISS** · [@ramz1ss](https://github.com/ramz1ss) · [@ramziss_](https://x.com/ramziss_) · [ramziss.com](https://ramziss.com)

</div>
