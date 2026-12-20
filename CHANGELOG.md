# Changelog

All notable changes to Red Replies are recorded here. Versions follow the version in [`plugins/red-replies/.cursor-plugin/plugin.json`](plugins/red-replies/.cursor-plugin/plugin.json).

## 0.1.0 — Initial version

- First version of the Red Replies plugin in the Cursor plugin template layout.
- 9 skills for customer conversations on WhatsApp Business:
  - `red-replies`: entry skill that checks the conversation source and routes the request.
  - `conversation-summary`: summaries of customer conversations.
  - `reply-draft`: reply drafts in the customer's language, including English and Arabic.
  - `follow-up-draft`: follow-up drafts for customers who went quiet.
  - `template-draft`: drafts of reusable WhatsApp message templates.
  - `question-organizer`: customer questions grouped by topic.
  - `faq-draft`: FAQ drafts from repeated questions.
  - `unanswered-summary`: daily summary of conversations waiting for an answer.
  - `approval-check`: checks drafts and asks for approval before anything goes out.
- Approval-first rule: outgoing messages, template submissions, broadcasts, contact changes, and phone number changes stay drafts until the owner approves the exact content and recipients.
- Works with the WhatsApp Business connection available to the agent and does not replace it.
- Structure validation with `node scripts/validate-template.mjs`.
- MIT license.
- Fixed the logo so both R letters are the same size, and updated the banner to use it. Reduced the banner subtitle size so the full line fits.

The validation check confirms the repository structure and metadata. It does not test the skills inside an app or connect to WhatsApp.
