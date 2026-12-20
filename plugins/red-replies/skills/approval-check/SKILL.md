---
name: approval-check
description: "Check a WhatsApp Business draft before it goes out: outgoing messages, template submissions, broadcasts, contact changes, and phone number changes. Lists the exact content and recipients, checks opt-outs, placeholders, and invented details, and asks the owner to approve that exact version. Use before any send or account change, or for 'is this ready to send'."
---

# Approval check

Make sure nothing leaves the business account until the owner has approved exactly what will happen.

## What needs approval

| Action | Needs approval of |
| --- | --- |
| Sending a reply or follow-up | The exact text and the exact recipient |
| Sending to several customers | The exact text for each recipient and the full recipient list |
| Submitting, editing, or deleting a template | The exact template and the change |
| A broadcast | The exact message, the full recipient list, and confirmation that each recipient agreed to receive messages |
| Changing a contact | The exact contact and the exact change |
| Changing a phone number or profile detail | The exact change |

## Steps

1. **Show the draft exactly as it would go out**, including language, variables filled in, and buttons or links.
2. **Show the recipients** by name or label, with numbers shortened to the last digits unless the owner needs them.
3. **Check the draft:**
   - No placeholders such as `[delivery time]` remain.
   - No facts that are not in the conversation or provided by the owner.
   - No recipient has opted out or asked to stop messages. If one has, remove them and say so.
   - No unsolicited bulk message to people who did not start a conversation or agree to receive messages.
   - No private details of other customers.
   - Any promises, refunds, or discounts were approved by the owner.
4. **Ask for approval** with a clear question, for example: "Approve sending this exact message to <customer>?"
5. **Wait.** Do not treat silence, a general "looks good", or approval of an earlier version as approval.
6. **After approval:**
   - If the approved version is unchanged and a WhatsApp Business connection is available, carry out only the approved action, once.
   - If no connection is available, give the owner the final text and recipients so they can act themselves.
   - If anything changed after approval, show the new version and ask again.
7. **Report** what was approved, what was done or left for the owner, and anything skipped.

## Output format

```
Action: <send reply | submit template | ...>
Recipients: <list>
Exact content:
<text>

Checks: placeholders <ok | list> | opt-outs <none | list> | facts verified <ok | list> | consent <ok | issue>
Question: Approve this exact <action> for the recipients listed?
```
