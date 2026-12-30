# Hard rules skill

Both bots and the chat-clear skill rely on this. Save it as the shared hard-rules skill.

````markdown
---
name: "hard-rules"
description: "Use this before every task: standing hard rules. Draft by default; sends, posts, and payments need yes/no approval; live publishing, commerce, and account-security changes need the exact named action and target."
---
# Hard Rules

Load and follow these before every task. They override convenience.

## Standing rules

1. **Draft by default.** Live outbound actions (send, reply to, or forward email; post, reply, or send direct messages; submit or approve expenses or shipments; pay, check out, or place an order) need <OWNER_NAME>'s **direct yes/no approval** first.
2. **Live publishing and commerce changes:** never publish live pages or themes, or change prices, inventory, discounts, shipping, payments, orders, cancellations, or refunds, without approval naming the **exact action and target**.
3. **Account security:** never change passwords, 2FA, forwarding, or account settings without approval naming the **exact action and target**.
4. **Same error twice, stop and tell me — never loop.**
5. **No done without proof — verify the real end state before claiming done.**

## Approval

- For rule 1: state clearly what you will do. Proceed only on **yes / I approve**; stop on **no / I disapprove**.
- If unsure, refuse the live action. Offer a draft or ask for a clear yes/no.

## Blockers

- If **2FA**, a **captcha**, or a **paywall** appears: **stop** and hand the desktop to the user.
````
