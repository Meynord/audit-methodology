# Outside standards

Reports made from this version on also map the contracts in scope to two outside standards.

> This is Meynord's own mapping of the evidence in this report. It is not a certificate or an approval by OWASP or the Enterprise Ethereum Alliance, and no level is claimed. A program or an AI that reads code is not a manual review.

These standards are separate from the package that was ordered and from Vigil. They do not change the score.

| Standard | Edition | Covers |
| --- | --- | --- |
| [OWASP SCSVS](https://github.com/Meynord/security-standards/blob/main/OWASP-SCSVS.md) | Official pages at commit fefd476 (SCSVS pages last changed on 9 February 2026) | Smart contracts for EVM networks. Websites, servers and other parts outside the chain are not covered. |
| [EEA EthTrust](https://github.com/Meynord/security-standards/blob/main/EEA-ETHTRUST.md) | Version 3, March 2025 | Smart contracts written in Solidity. Other languages, websites and servers are not covered. |

## Results

| Result | Meaning |
| --- | --- |
| Passed | The requirement is met by the named code version. A reason and evidence are recorded. |
| Failed | The requirement is not met by the named code version. A reason and evidence are recorded. |
| Not Assessed | There is not enough evidence. This never counts as passed. |
| Not Applicable | The standard or the requirement does not cover what is in scope. The reason is recorded. |

A result names its code version, its scope, its date and who checked it. When the code changes, the result no longer counts and the requirement is Not Assessed again.

## By package

| Package | What is mapped |
| --- | --- |
| Project Assessment | The main token and the contracts in scope. A program checks the published source. Reading the code is not part of this package. |
| Project Full Security Audit | All contracts in the agreed scope. |
| Launchpad Assessment | The platform contracts in scope. A website is outside both standards. |
| Trading Platform Assessment | The smart contracts in scope. Servers, order matching and custody systems outside the chain are outside both standards. |

## Depth by package

### OWASP Smart Contract Security Verification Standard

| What is done | Project Assessment | Project Full Security Audit | Launchpad Assessment | Trading Platform Assessment |
| --- | --- | --- | --- | --- |
| Checked by program | 3 | 0 | 0 | 0 |
| Only what the program can show; the reading is outside this package | 119 | 0 | 0 | 0 |
| Outside this package | 97 | 0 | 0 | 0 |
| Not used | 1 | 1 | 1 | 1 |
| Checked by program, then read by an AI and decided by a person | 0 | 122 | 122 | 122 |
| Read by an AI and decided by a person | 0 | 57 | 57 | 57 |
| Needs documents or tests of the team | 0 | 34 | 34 | 34 |
| Cannot be tested yet: it needs evidence from the live system | 0 | 6 | 6 | 6 |
| **All requirements** | **220** | **220** | **220** | **220** |

### EEA EthTrust Security Levels

| What is done | Project Assessment | Project Full Security Audit | Launchpad Assessment | Trading Platform Assessment |
| --- | --- | --- | --- | --- |
| Checked by program | 29 | 0 | 0 | 0 |
| Only what the program can show; the reading is outside this package | 20 | 0 | 0 | 0 |
| Follows from the other results | 2 | 2 | 2 | 2 |
| Outside this package | 30 | 0 | 0 | 0 |
| Checked by program, then read by an AI and decided by a person | 0 | 49 | 49 | 49 |
| Read by an AI and decided by a person | 0 | 16 | 16 | 16 |
| Needs documents or tests of the team | 0 | 14 | 14 | 14 |
| **All requirements** | **81** | **81** | **81** | **81** |

## How a result is made

1. A program reads the published source of each contract in scope. It proposes a result only where the source settles the requirement: what is forbidden is absent, or what the requirement is about is not used. Finding nothing is not a pass anywhere else.
2. In a Full Service package an AI reads the project's own code against the other code requirements, twice and independently. It has to name the lines. This is not a manual review.
3. Where the program, the AI or a finding of the report disagree, or where evidence is missing, a person decides.
4. The report owner approves each result. Where two answers differ, the owner chooses one or leaves it open, always with a reason; these are never approved together with others. Before that the requirement is Not Assessed. Saving a draft, approving results and publishing are separate steps.
5. A result is tied to the edition of the standard, the code version, the scope and the date. When one of them changes, it no longer counts.

## What Failed means

Failed against an outside standard means that the code does not do what that requirement asks. It is not by itself a vulnerability: a vulnerability is reported only as a finding, with its own evidence and severity.

## What a requirement without a result can mean

| Shown as | Meaning |
| --- | --- |
| Not tested yet | It belongs to the package and nothing was recorded for it yet. |
| Result prepared, not approved yet | A result is prepared. The report owner has not approved it. |
| Needs review: sources disagree | Two sources come to different results. The report cannot be published before a person has decided. |
| Needs review: one reading could not tell | One of two AI readings gave a result, the other could not tell. A person decides. |
| Reviewed, left open by the report's owner | A person read both answers and left the requirement open, with a reason. |
| Places found, still to be judged | The program found where the code uses this. Whether the requirement is met has to be read. |
| No code version to test | The source of a contract in scope is not published, or not tied to the deployed code. |
| Outside this package | The ordered package does not include this work. |
| Needs documents or tests of the team | Only documents, tests or a statement of the team can settle it. |
| Needs evidence from the live system | Only evidence from the live system can settle it. |

## What is kept apart in a report

| What | What it says |
| --- | --- |
| Outside standards | How deep the contracts in scope are held against OWASP SCSVS and EEA EthTrust. |
| The 12 parts of Full Service | Meynord's own list of the work in a Full Service package. A covered part passes no requirement of an outside standard. |
| What a category needs | The checks and evidence for a project, a launchpad or a trading platform. They decide the score. |
| Vigil | An optional service with an order of its own. It is in no package and counts for none of the above. |

## By network

| Network | OWASP SCSVS | EEA EthTrust |
| --- | --- | --- |
| EVM networks | Applies to contracts | Applies to contracts written in Solidity |
| Solana, Starknet and other networks | Not Applicable | Not Applicable |

## Earlier reports

Earlier reports were not tested against these standards. The [mapping of earlier reports](https://github.com/Meynord/audit-reports/blob/main/standards-mapping/README.md) shows only which standard would cover their contracts.

[Audit methodology](README.md)
