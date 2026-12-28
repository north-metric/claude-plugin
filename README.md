# North Metric for Claude

[North Metric](https://northmetric.io) predicts which paying customers will churn, drafts a move for each one in the Queue, and proves what each move kept in the Ledger. This plugin connects Claude to North Metric, so you can ask about churn and act on it in your own words.

## Getting started

You need a North Metric account with Stripe connected. The [setup guide](https://northmetric.io/integrations/mcp) has the steps for each Claude app. When you connect, you sign in to North Metric and choose:

- **Workspace:** the one Claude works in.
- **Access:** **Read only**, which is the default, or **Read and act**. Read and act needs the Approver role or above.
- **Hide customer names and emails:** customers then show by ID only.

You can change these or disconnect any time in North Metric under **Your profile › AI tools**.

## What Claude can see

With either kind of access, Claude can read the workspace you chose: churn risk and the reasons for it, customer profiles, the Queue, the Ledger, monthly metrics, revenue leaks, failed payments and cancel reasons.

## What Claude can change

With **Read only**, nothing. With **Read and act**, Claude can also:

- **Draft a move** for a customer. It waits in the Queue, and nothing reaches the customer.
- **Approve a move.** If email sending is set up in North Metric, this can email the customer. If Stripe changes are turned on, it can change their subscription: pause billing, add or end a discount, move them to another plan or price, or keep or end the subscription. Otherwise, North Metric leaves the steps for you to do yourself.
- **Edit, skip or snooze a move** in the Queue.
- **Pause or resume the Queue.** Pausing stops every move and rule in the workspace until someone resumes it.

Claude asks you before each of these unless you've chosen to always allow it. Every action follows your role and the limit on how often a customer is contacted. Locked moves can only be approved in North Metric, and each connection can take up to 60 actions an hour.

## Your data

The plugin holds only the connection to North Metric's own server. It has no code of its own. When you ask a question, Claude sends the request to North Metric and gets back data from the workspace you chose, including customer names and emails unless you hide them.

## What you can ask

- Who is most likely to churn this month, and why?
- What's waiting in the Queue, and what does each move say?
- How much MRR did approved moves keep, and how does that compare with customers we held back?
- Which customers are on old prices or discounts that never end?

## Troubleshooting

- **The sign-in request has expired:** start connecting again from Claude.
- **Claude says it isn't connected to a workspace:** in North Metric, open **Your profile › AI tools**, disconnect Claude, then connect it again.
- **Claude can read but not act:** check that the connection has Read and act, and that your role is Approver or above.
- **A move is locked:** approve or edit it in North Metric.
- **You've reached the hourly limit:** wait, or act in North Metric.

## Privacy and support

- [Privacy policy](https://northmetric.io/privacy)
- [Terms of service](https://northmetric.io/terms)
- [Contact us](https://northmetric.io/contact), or email hello@northmetric.io
