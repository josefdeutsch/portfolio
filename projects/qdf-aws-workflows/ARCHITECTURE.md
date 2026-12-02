# Architecture

| Layer | Responsibility |
| --- | --- |
| CloudFront and Cognito | Serve the application and establish the customer session. |
| Next.js on Lambda | Run the storefront chat, confirmation endpoint and task-list actions. |
| Amazon Bedrock | Interpret chat and request structured catalog, policy and order tools. |
| Aurora DSQL | Store tasks, inventory, customer-scoped drafts and orders. |
| Lambda worker and Amazon Translate | Translate a saved task title in the background. |
| AppSync Events | Notify the browser after the translation or a newly committed order. |
| AWS CDK | Define the application and edge deployment. |

Chat and confirmation are separate paths. The agent prepares a draft through a server tool. The customer's explicit confirmation triggers the transaction that creates the order and changes stock.

[Upstream architecture](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/Architecture.md)
