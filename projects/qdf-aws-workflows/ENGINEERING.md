# Engineering

The chat route supplies a limited tool set for availability, policy, draft creation and customer-scoped order lookup. The storefront validates tool arguments on the server. Draft pricing and current stock come from application data.

The confirmation route validates the draft ID and binds the request to the signed-in user. Within a database transaction, order creation checks for a prior confirmation, loads the matching draft, applies a conditional stock decrement and writes the order. The transaction handles conflicts with bounded retry. Confirmation publishes an event after the commit and still returns the order if notification fails.

Read the [chat implementation](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/application/apps/webapp/src/lib/storefront/chat.ts), [order service](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/application/apps/webapp/src/lib/storefront/orders.ts) and [confirmation route](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/application/apps/webapp/src/app/api/storefront/confirm/route.ts).
