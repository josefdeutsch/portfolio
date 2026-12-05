# Operations and Verification

The storefront runs on AWS in `us-east-1` with an ARM64 web Lambda image. On December 5, 2026, both CloudFormation stacks reached `UPDATE_COMPLETE` for the checkout release.

| Check | Recorded result |
| --- | --- |
| Live ordering and events, December 4 | GPT OSS 120B on Bedrock Mantle prepared a draft in chat. Confirmation saved one demo order and updated stock. Replay returned the same order, and the shopper received the AppSync event. |
| Live checkout, December 5 | The owner opened and reloaded the unpaid checkout preview for an existing order. A second account could open neither the receipt nor the draft. The live check made no application writes. |
| Test fixtures, December 5 | The source repository recorded 128 passing unit tests. Browser fixtures and unit tests covered deletion and inventory restoration. |
| CloudWatch audits | Readback for the December 4 acceptance is pending CloudWatch Logs access. |

[Release and limitations](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/Progress.md) · [Evidence register](EVIDENCE.md)
