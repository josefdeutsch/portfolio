# Operations and Verification

The documented AWS release was deployed with an ARM64 Lambda image and a versioned migration package. In the 2 December 2026 release record, CloudFront health, sign-in redirection and rejection of anonymous API calls passed. Two dedicated test accounts signed in and opened the storefront during verification.

The release record reports 34 passing web unit tests and 78 passing database unit tests, with local fixture checks for draft confirmation and order receipts. A zero quota for the configured Bedrock model blocked live chat before a draft could be returned. Full live order acceptance and notification delivery remain pending in that record.

[Release and limitations](https://github.com/josefdeutsch/qdf-aws-workflows/blob/main/Progress.md) · [Evidence register](EVIDENCE.md)
