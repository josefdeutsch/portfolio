# QDF AWS Workflows — Conversational Storefront

Quick & Dirty Fix is an AWS reference application for shopping through natural language. A shopper can ask about stock or store policies, request an order draft, review the details and explicitly confirm. The project also demonstrates asynchronous task translation in the same web application.

## What the case study shows

- Separate conversational tools from the endpoint that commits an order.
- Scope drafts and order lookup to the authenticated shopper.
- Save the order and update inventory in one transaction. Repeating the same confirmation returns the existing order.
- Publish a notification after a successful commit. The order receipt is returned independently of notification delivery.

The reference app uses Next.js, TypeScript, Amazon Bedrock, Cognito, Lambda, Aurora DSQL and AppSync Events. Python AWS CDK defines the deployment. The live storefront currently reaches sign-in, but the project's release record documents a Bedrock quota block on chat. The complete confirmation path was exercised locally with fixtures. The demo uses one product, with payment, fulfillment and voice outside the current scope.

[Source repository](https://github.com/josefdeutsch/qdf-aws-workflows) · [Release record](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/Progress.md)

[Architecture](ARCHITECTURE.md) · [Decisions](DECISIONS.md) · [Worked examples](EXAMPLES.md) · [Engineering](ENGINEERING.md) · [Operations](OPERATIONS.md) · [Evidence](EVIDENCE.md)
