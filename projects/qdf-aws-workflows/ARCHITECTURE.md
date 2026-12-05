# Architecture

| Layer | Responsibility |
| --- | --- |
| CloudFront and Cognito | Serve the application and establish the customer session. |
| Next.js on Lambda | Run storefront chat, the cart, order confirmation, saved orders, and checkout review. |
| Amazon Bedrock Mantle | Run GPT OSS 120B through the Responses API to interpret chat and request catalog, policy, and order tools. |
| Aurora DSQL | Store tasks, inventory, customer-scoped drafts and orders. |
| Lambda worker and Amazon Translate | Run the retained background task-translation example. |
| AppSync Events | Notify the browser after the translation or a newly committed order. |
| AWS CDK | Define the application and edge deployment. |

The agent prepares a draft through a server tool. The customer's explicit confirmation triggers the transaction that creates the order and changes stock. Checkout shows a read-only preview of the saved order. A confirmed deletion removes the order and restores stock in the same transaction.

[Upstream architecture](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/Architecture.md)
