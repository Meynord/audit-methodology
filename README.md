# Audit methodology

> **Code review scope**  
> Published source support means source may be retrieved. Function-level source review is a Solidity pilot on Ethereum, BNB Chain and Base. Cairo, Rust and Move are outside this pilot. Functions may be read by an AI model. Owner approval alone does not establish a human technical review. See the reading records for the actual scope.

Choose a service to inspect the scope and evidence requirements.

[Project Assessment](project-assessment/README.md)

[Project Full Security Audit](project-full-security-audit/README.md)

[Launchpad Assessment](launchpad-assessment/README.md)

[Trading Platform Assessment](trading-platform-assessment/README.md)

## Reference guides

[Scoring](scoring-methodology.md) · [Findings](findings-classification.md) · [Evidence](evidence-framework.md) · [Networks](network-coverage.md) · [Outside standards](outside-standards.md) · [Research notes](research-notes.md)

## How reviews proceed

1.  Identify the product, network, contracts and scope.
2.  Collect dated evidence and record missing information.
3.  Review findings and distinguish coverage from severity.
4.  Review the exact report version before publication.
5.  Record fixes and retests for every finding.

Vigil is an optional service with an order of its own. It is in no package, price, section or score, it is no condition for publishing, and publishing never starts it. Orders made under FS-1.0 keep the Vigil that was part of them. A report shows its real status and the time of the last completed reading. Vigil is not yet supported on Solana.

Meynord Core supports research and draft preparation. The owner reviews the evidence and decides separately whether to approve and publish. The scope does not imply a manual security audit or live penetration testing.

## Standards and revision history

| Reference | Scope |
| --- | --- |
| MSE-1.0 | Scoring engine |
| PR-1.0 | Project rubric |
| LA-1.0 | Launchpad standard |
| TP-1.1 | Trading platform standard |
| FS-1.1 | Twelve Full Service sections |
| MSR-1.2 | When a score is final, evidence coverage and confidence |

Read earlier reports against their recorded version. TP-1.1 adds the independent evidence rule to TP-1.0. Applying it retroactively would change the meaning of older results.

[Findings classification →](findings-classification.md) · [Evidence framework →](evidence-framework.md) · [Network coverage →](network-coverage.md) · [Responsible disclosure →](https://github.com/Meynord/.github/blob/main/SECURITY.md)
