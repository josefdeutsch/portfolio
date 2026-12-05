# QDF AWS Workflows · Natural-language storefront

Quick & Dirty Fix (QDF) is an AWS starter kit for an online store customers can use in natural language. This early prototype shows a potential client how their own catalog, stock, and store policies could work with a chat interface.

**Ask in chat → Review the cart → Confirm the order → Open an unpaid checkout draft**

A shopper can ask about stock or policies and request an order in the same conversation. They can change the quantity before confirming. Confirmation saves a demo order and updates inventory. The shopper can open the saved order for checkout review or delete it to return the items to stock.

The prototype uses one sample product. The same catalog, policy, and order workflow can support a voice interface later.

[Open the live storefront](https://dlvuix2knnkqk.cloudfront.net/storefront) · [View the source](https://github.com/josefdeutsch/qdf-aws-workflows)

## Tech stack

| Layer | Technology | What it does |
| --- | --- | --- |
| Web app | Next.js, React, TypeScript | Runs the chat, cart, saved orders, and checkout preview. |
| Hosting | AWS Lambda, Amazon CloudFront | Runs the app and serves it to shoppers. |
| Sign-in | Amazon Cognito | Identifies the shopper and scopes order access to their account. |
| AI | Amazon Bedrock Mantle with GPT OSS 120B | Interprets requests and calls catalog, policy, and draft tools. |
| Data | Amazon Aurora DSQL | Stores the catalog, inventory, drafts, and orders. |
| Events | AWS AppSync Events | Publishes confirmation events after an order is saved. |
| Deployment | AWS CDK (Python), AWS CloudFormation | Defines and deploys the AWS stacks. |

The source project verified a live demo order, an AppSync confirmation event, and checkout access scoped to the shopper who owns the order. The latest release recorded 128 passing unit tests. [Release record](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/Progress.md#checkout-draft-and-saved-order-deletion-december-5-2026)

[Architecture](ARCHITECTURE.md) · [Decisions](DECISIONS.md) · [Worked examples](EXAMPLES.md) · [Engineering](ENGINEERING.md) · [Operations](OPERATIONS.md) · [Evidence](EVIDENCE.md)
