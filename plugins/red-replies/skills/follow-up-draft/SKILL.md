---
name: follow-up-draft
description: "Prepare polite follow-up drafts for WhatsApp Business customers who went quiet, such as after a quote, a booking question, or an order. Checks the conversation history and opt-outs, keeps follow-ups relevant to the earlier conversation, and returns drafts for approval. Use for 'follow up with customers who did not reply' or 'remind this customer about the quote'."
---

# Follow-up draft

Help the owner follow up with customers without being pushy and without messaging anyone who should not be contacted.

## Steps

1. **Find the conversations** from the WhatsApp Business connection available to the agent, or from text the owner provided.
2. **Decide who is a candidate.** A follow-up fits when:
   - The business sent the last message, such as a quote, price, availability, or booking details.
   - The customer has not replied since.
   - The customer started the conversation or clearly agreed to hear from the business.
3. **Exclude or flag:**
   - Customers who asked to stop messages or opted out.
   - Customers who said they are not interested.
   - Conversations where the customer is waiting for the business to answer. These need a reply, so use `reply-draft`.
   - Customers the business already followed up with recently, unless the owner asks again.
4. **Check the messaging window.** WhatsApp Business rules generally allow free-form replies only within a limited time after the customer's last message, and require an approved template outside that window. If the time since the customer's last message is known and may be outside the window, note that an approved template may be needed and suggest `template-draft`. If the time is unknown, say so.
5. **Write each follow-up** in the customer's language:
   - Refer to the earlier conversation specifically, such as the item or booking discussed.
   - Ask one simple question or offer one clear next step.
   - Keep it short and polite, with no pressure and no invented discounts or deadlines.
6. **Present all drafts together** for approval.

## Output format

| # | Customer | Language | Last business message | Why a follow-up fits | Draft | Notes |
| --- | --- | --- | --- | --- | --- | --- |

Then list excluded customers with the reason, and:

```
Status: Drafts. Not sent. Each follow-up needs your approval of its exact text and recipient.
```

## Rules

- One follow-up draft per customer. Do not prepare repeated reminders unless the owner asks.
- Never turn follow-ups into a broadcast to a contact list.
- Approval of the list is approval only for the drafts and recipients shown. If the owner removes or edits any row, confirm the final list before anything is sent.
