---
name: conversation-summary
description: "Summarize one or more WhatsApp Business customer conversations: what the customer wants, what was already said or promised, open questions, and the next step. Uses only the messages that exist and marks gaps as unknown. Use for 'summarize this chat', 'what does this customer want', or catching up on customer conversations."
---

# Conversation summary

Turn customer conversations into short, accurate summaries the owner can act on.

## Steps

1. **Get the conversations** from the WhatsApp Business connection available to the agent, or from text the owner pasted or exported. Say which source you used.
2. **For each conversation, read every message in order.** Note who wrote each message and when, if times are shown.
3. **Write the summary** with these parts:
   - **Customer:** the name shown in the chat, or a short label. Do not add details that are not in the chat.
   - **Language:** the language the customer writes in, such as Arabic, English, or a mix.
   - **What they want:** the request, question, or problem, in one or two sentences.
   - **Key details:** products, quantities, dates, addresses, or order numbers, only if the customer or business stated them.
   - **What the business said or promised:** quotes or close paraphrases of the business side.
   - **Open questions:** anything the customer asked that has not been answered.
   - **Status:** waiting for the business, waiting for the customer, resolved, or unclear.
   - **Suggested next step:** a suggestion only, such as "draft a reply with delivery times".
4. **Mark gaps.** If a detail is missing or unclear, write "unknown" or "unclear" instead of filling it in.
5. **Flag cautions:** complaints, refund requests, angry tone, requests to stop messages, or anything that needs the owner personally.

## Several conversations

When summarizing many conversations, add a short overview first:

| Conversation | Language | What they want | Status | Needs owner |
| --- | --- | --- | --- | --- |

Then give the individual summaries.

## Rules

- Quote or paraphrase only what was written. Do not infer orders, payments, or agreements that are not stated.
- Shorten long phone numbers to the last digits unless the owner needs the full number.
- Summarizing never sends, edits, or labels anything in WhatsApp. Any reply based on the summary goes through `reply-draft` and `approval-check`.
