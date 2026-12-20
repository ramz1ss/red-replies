---
name: template-draft
description: "Draft reusable WhatsApp Business message templates for small businesses, such as order confirmations, appointment reminders, delivery updates, or follow-ups, in English, Arabic, or both. Includes the template name, category, language, body, variables with examples, and buttons, and keeps submission for approval. Use for 'write a template for order updates' or 'prepare an Arabic reminder template'."
---

# Template draft

Prepare message templates the owner can review before submitting them to WhatsApp for approval.

## Steps

1. **Ask what the template is for**, if not clear: order confirmation, appointment reminder, delivery update, payment reminder, follow-up, or something else.
2. **Choose the category** and explain the choice briefly:
   - **Utility:** updates about a transaction or request the customer made, such as an order or booking.
   - **Marketing:** promotions, offers, or announcements.
   - **Authentication:** one-time codes.
   Category rules and review are decided by WhatsApp, so present the category as a suggestion.
3. **Choose the language or languages.** Offer English, Arabic, or both as separate templates when the business serves both.
4. **Write the template:**
   - Suggest a template name in lowercase letters, numbers, and underscores, such as `order_ready_pickup`.
   - Write a clear body. Use numbered variables such as `{{1}}` and `{{2}}` for details that change, like a name, order number, or time.
   - Give an example value for each variable.
   - Add buttons only if useful, such as "Confirm", "Call us", or a link the owner provides.
   - Keep the tone consistent with the business.
5. **Check the draft:**
   - Variables are numbered in order and each has an example.
   - No invented business details; use placeholders such as `[business name]` if missing.
   - Marketing templates are meant only for customers who agreed to receive them, and the draft notes this.
   - Arabic text reads naturally and uses the same variables.
6. **Present for approval.** Submitting a template is a change to the business account, so it stays a draft until the owner approves the exact template.

## Output format

```
Template name: <name>
Category (suggested): <utility | marketing | authentication>
Language: <language>
Body:
<text with {{1}}, {{2}}>
Variable examples: {{1}} = <example>, {{2}} = <example>
Buttons: <list or "none">
Notes: <consent, window, or missing details>
Status: Draft. Not submitted. Waiting for your approval of this exact template.
```

## Rules

- Do not submit, edit, or delete templates in the WhatsApp Business account without the owner's approval of the exact change.
- Do not draft templates designed to contact people who never interacted with the business or did not agree to receive messages.
