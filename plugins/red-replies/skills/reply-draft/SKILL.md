---
name: reply-draft
description: "Draft a reply to a WhatsApp Business customer in the language the customer used, including English and Arabic, in the business's tone. Uses only facts from the conversation and the business information the owner provided, leaves placeholders for missing facts, and returns the reply as a draft for approval. Use for 'reply to this customer', 'answer this chat', or 'write a response in Arabic'."
---

# Reply draft

Prepare a reply the owner can review, edit, and approve. The draft is never sent by this skill.

## Steps

1. **Read the conversation** from the WhatsApp Business connection available to the agent, or from text the owner provided. Identify the customer's latest unanswered message and anything earlier that changes its meaning.
2. **Choose the language.**
   - Reply in the language the customer wrote in.
   - For Arabic, match the customer's style: Modern Standard Arabic for formal messages, or the customer's dialect if they write in dialect and the owner is comfortable with it. Keep Arabic right-to-left text clean and do not mix directions in a confusing way.
   - If the customer mixes languages, follow the language they used most, or offer both versions.
   - If the owner asks for a specific language, use that one.
3. **Gather the facts the reply needs**, such as price, availability, opening hours, or delivery time. Use only what the conversation or the owner provided. If a fact is missing, put a clear placeholder such as `[delivery time]` and list it under "Needs your input".
4. **Write the reply:**
   - Greet the customer as the business normally does.
   - Answer the question directly first.
   - Add only the details needed.
   - End with one clear next step or question, if useful.
   - Keep it short enough for a phone screen.
5. **Offer a shorter or more formal alternative** when the tone could go either way.
6. **Check before showing it:**
   - No invented prices, dates, discounts, or promises.
   - No private details of other customers.
   - The reply does not agree to refunds, cancellations, or exceptions unless the owner said so.
   - If the customer asked to stop receiving messages, do not draft a reply; tell the owner.
7. **Present the draft for approval** using `approval-check`.

## Output format

```
To: <customer name or label>
Language: <language>
Draft reply:
<text>

Needs your input: <placeholders or "none">
Alternative: <optional>
Status: Draft. Not sent. Waiting for your approval of this exact text and recipient.
```

## Rules

- Never send the reply, even if the owner earlier approved a similar reply to another customer.
- If the owner edits the draft, show the edited version again and ask for approval of that version.
- If a WhatsApp Business connection is available and the owner approves the exact text and recipient, the approved message can be sent through that connection, once, exactly as approved. If no connection is available, give the owner the final text to send themselves.
