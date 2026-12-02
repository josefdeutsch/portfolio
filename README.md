# Backend, Applied AI & Creative Technology Portfolio

Two case studies cover conversational commerce and email-to-AI workflows. Two art projects include a digital exhibition for Android and Android TV.

## Engineering projects

| Project | What it does | Case study |
| --- | --- | --- |
| **QDF AWS Workflows — Conversational Storefront** | Checks stock and store policy, prepares an order draft, and commits the order and inventory together after shopper confirmation. | [Case study](projects/qdf-aws-workflows/README.md) · [Public source](https://github.com/josefdeutsch/qdf-aws-workflows) |
| **QDF — AI Email Processing Framework** | Routes eligible Gmail requests to bounded AI tasks and returns replies with selected attachments. | [Case study](projects/qdf/README.md) |

The two QDF projects have separate codebases and verification records. The storefront is an AWS reference app with a public implementation. The email framework has a public case study and private source available for technical review on request.

## Digital art

### Digital Space is true

A digital exhibition for moving sculptures. Viewers select work in JosephMobile and display their selections on Android TV with JosephTV. The project documents 3D modelling in ZBrush and live scenes rendered using OpenGL and GLSL.

[JosephMobile](https://github.com/josefdeutsch/josefmobile) · [JosephTV](https://github.com/josefdeutsch/joseftv)

### A Big pattern

Completed an independent art project originally presented on its own website. [Website forthcoming](https://example.invalid/a-big-pattern)

## Verification

| Project | Recorded result | Scope |
| --- | --- | --- |
| QDF AWS Workflows | 34 web and 78 database unit tests passed | [2 December 2026 release record](projects/qdf-aws-workflows/EVIDENCE.md). Local fixture testing covered confirmation and the order receipt. The record documents a Bedrock quota block on live chat. |
| QDF Email Framework | 138 tests and three subtests passed | [14 November 2026 export](projects/qdf/EVIDENCE.md). Providers were mocked and website tests were excluded. |

See the [reviewer guide](REVIEW_GUIDE.md) or [portfolio index](portfolio.json) for evidence and navigation. Run `python3 scripts/check_portfolio.py` from the repository root to verify the documentation structure, references, and index.
