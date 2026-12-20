---
name: question-organizer
description: "Organize customer questions from WhatsApp Business conversations into topics, count how often each topic appears, and show which questions are still unanswered. Uses only the messages provided and does not invent questions. Use for 'what are customers asking about', 'group these questions', or finding repeated questions."
---

# Question organizer

Show the owner what customers ask about, grouped clearly, so replies, templates, and FAQs can be based on real questions.

## Steps

1. **Collect the conversations** for the period the owner asked about, from the WhatsApp Business connection available to the agent, or from text the owner provided. Say which source and period you used.
2. **Pick out each customer question or request.** Include questions written as statements, such as "I want to know if you deliver". Keep the customer's wording.
3. **Group questions into topics**, for example:
   - Prices and quotes
   - Products, menu, or services
   - Availability and stock
   - Opening hours and location
   - Delivery, pickup, or shipping
   - Bookings and appointments
   - Orders, changes, and cancellations
   - Payments and refunds
   - Complaints
   - Other
   Rename or add topics to fit the business.
4. **Count** how many times each topic appears and how many different customers asked it. Count only what is in the conversations.
5. **Mark status** for each question: answered, partly answered, or unanswered.
6. **Note the language** of each question when it matters, such as Arabic or English.

## Output format

| Topic | Questions | Customers | Unanswered | Example question (customer's words) |
| --- | --- | --- | --- | --- |

Then list unanswered questions:

| Customer | Question | Language | Asked |
| --- | --- | --- | --- |

## Rules

- Do not merge questions in a way that changes their meaning.
- Do not add questions that customers did not ask.
- If the period or the set of conversations is incomplete, say so, so the counts are not read as complete.
- Suggest next steps, such as `faq-draft` for repeated topics or `reply-draft` for unanswered questions. Do not send anything.
