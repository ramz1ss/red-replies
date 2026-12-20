---
name: unanswered-summary
description: "Prepare a daily summary of WhatsApp Business customer conversations that are still waiting for the business to answer: who is waiting, what they asked, how long they have waited when times are known, language, and priority. Can add a reply draft for each, kept for approval. Use for 'who is waiting for a reply', 'daily unanswered chats', or an end-of-day customer summary."
---

# Unanswered summary

Give the owner one clear list of customers who are still waiting for an answer.

## Steps

1. **Collect conversations** from the WhatsApp Business connection available to the agent, or from text the owner provided. Use the day or period the owner asked about, and say which source and period you used.
2. **Find unanswered conversations.** A conversation is unanswered when the customer's latest message has no reply from the business after it. Also include conversations where the business replied but did not answer the customer's question, marked as "partly answered".
3. **For each one, record:**
   - Customer name or label, with the phone number shortened to the last digits.
   - What they are waiting for, in their words or a close paraphrase.
   - When they last wrote, and how long they have waited, only if message times are available.
   - Language.
   - Priority: urgent (complaint, time-sensitive booking, problem with an order), normal, or low.
   - Notes: opt-out, repeated follow-up from the customer, or anything that needs the owner personally.
4. **Sort** by priority, then by longest wait.
5. **Optionally draft replies** with `reply-draft` when the owner asks. Keep each draft linked to its customer.
6. **Say what is missing**, such as conversations that could not be read or times that were not available.

## Output format

```
Unanswered conversations for <date or period>
Source: <source>
Waiting: <count>  |  Partly answered: <count>  |  Urgent: <count>
```

| # | Customer | Waiting for | Last message | Waited | Language | Priority | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |

Then, if requested, the reply drafts, each marked:

```
Status: Draft. Not sent. Waiting for your approval of this exact text and recipient.
```

## Rules

- Do not mark a conversation as answered unless a business reply is visible.
- Do not estimate waiting times when message times are not available; write "unknown".
- The summary is for the owner. Do not send reminders or replies to customers from it without approval.
