# Repository Guide for Automated Readers and Contributors

- Start at [README.md](README.md) and [REVIEW_GUIDE.md](REVIEW_GUIDE.md).
- [portfolio.json](portfolio.json) indexes the two engineering case studies. Each project has its own overview, decisions, examples, architecture, engineering, operations and evidence documents. The digital art project links to its public repositories from the README.
- QDF AWS Workflows is a public AWS storefront. QDF Email Framework is a separate project with private implementation available on request. Keep their capabilities and verification records separate.
- Keep claims tied to reviewed source, dated records or clearly labelled illustrations. Scope reported tests to the project and run that produced them. Keep confidential details out of documentation and fixtures.
- Update the JSON index when indexed claims or files change. Run `python3 scripts/check_portfolio.py` to validate the documentation package.
