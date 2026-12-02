# Evidence Register

| ID | Claim | Evidence and scope |
| --- | --- | --- |
| E01 | Chat can look up stock and policy, create a draft and retrieve a customer order. | [Chat tools](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/application/apps/webapp/src/lib/storefront/chat.ts) and [unit tests](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/application/apps/webapp/src/lib/storefront/chat.test.ts). |
| E02 | Confirmation keeps orders and inventory consistent and returns the prior order when a confirmed draft is replayed. | [Order service](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/application/apps/webapp/src/lib/storefront/orders.ts) and [tests](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/application/apps/webapp/src/lib/storefront/orders.test.ts). Tests use controlled database behavior. |
| E03 | Confirmation attempts to publish a notification after a newly committed order. | [Confirmation endpoint](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/application/apps/webapp/src/app/api/storefront/confirm/route.ts). Delivery for a live order remained pending in the release record. |
| E04 | The release record reports 34 web and 78 database unit tests passing on 2 December 2026. | [Release record](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/Progress.md). These counts describe the source project's local runs. |
| E05 | Deployment checks passed for health and sign-in while live agent chat was blocked. | [Release record](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/Progress.md). The configured Bedrock model had zero applied runtime quota. |
