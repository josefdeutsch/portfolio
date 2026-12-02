# Design Decisions

| Decision | Reason and trade-off |
| --- | --- |
| Offer a reviewable draft before confirmation | The agent can help assemble a purchase without committing an inventory change. The customer must take a separate action. |
| Read current catalog data through server tools | Product availability, price and order status come from application data. The assistant generates explanations around the values returned by those tools. |
| Commit the order and inventory update together | The database can enforce the stock condition at confirmation time and roll back both changes if the insert fails. |
| Publish after commit | A notification failure is handled independently of the saved order and its returned receipt. |
| Keep the first interface text-based | Authentication, drafts and purchase confirmation can be assessed before adding a speech interface. |

[Architecture and stack boundaries](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/Architecture.md)
