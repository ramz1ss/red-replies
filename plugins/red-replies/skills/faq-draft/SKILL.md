---
name: faq-draft
description: "Turn repeated customer questions from WhatsApp Business conversations into FAQ drafts, with answers based only on information the business provided or already gave customers. Leaves placeholders where an answer is unknown and can prepare English and Arabic versions. Use for 'make an FAQ from common questions' or 'write answers for repeated questions'."
---

# FAQ draft

Create an FAQ the owner can review and reuse in replies, on a website, or in saved replies.

## Steps

1. **Start from real questions.** Use the grouped questions from `question-organizer`, or collect them from the conversations available through the WhatsApp Business connection or from text the owner provided.
2. **Choose the repeated questions.** Prefer topics asked by several customers or asked often. Say how many times each was asked, based on the conversations.
3. **Write each question clearly**, in neutral wording, without customer names or private details.
4. **Write each answer** using only:
   - Answers the business already gave customers in the conversations.
   - Information the owner provided, such as hours, prices, delivery areas, or policies.
   If the answers in past conversations disagree, show both and ask the owner which is correct.
5. **Use placeholders** such as `[opening hours]` where the answer is not known. List all placeholders at the end.
6. **Prepare languages.** Write the FAQ in the language the owner prefers, and add an English or Arabic version if asked. Keep the meaning the same in both.
7. **Present the draft** for the owner to review. Publishing an FAQ, saving it as a quick reply, or sending it to customers waits for approval.

## Output format

```
FAQ draft (<language>)

1. <Question>  (asked <n> times)
   <Answer or [placeholder]>

2. ...

Placeholders to fill: <list or "none">
Answers that differ between conversations: <list or "none">
Status: Draft for your review. Not published or sent.
```

## Rules

- Do not invent policies, prices, guarantees, or opening hours.
- Do not include personal details from any customer conversation.
