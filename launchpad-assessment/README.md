# Launchpad Assessment

> **Code review scope**  
> Published source support means source may be retrieved. Function-level source review is a Solidity pilot on Ethereum, BNB Chain and Base. Cairo, Rust and Move are outside this pilot. Functions may be read by an AI model. Owner approval alone does not establish a human technical review. See the reading records for the actual scope.

[← All services](../README.md)

33 platform checks plus four token-specific checks for a sample of two or three launches. Identify the sample and explain its limitations.

**Scope limits.** Standard launchpad intake covers up to eight contracts and up to three sample launches. For a new SC-2 verification the reviewer must record who read which value-moving functions and when. The record format alone cannot authenticate the reader. Bulk approval cannot substitute for the required human review.

## Three separate results

1.  Platform controls, including contracts, funds and administrator privileges.
2.  Observations about the sampled launches only.
3.  Token coverage with a dated denominator and verified audit count.

## Area weights and evidence

| Area | Weight | Evidence to look for |
| --- | --- | --- |
| Smart contract & deployment · Core | 20% | Address, code hash and verification link · Compiler settings · Reviewer notes per value function (SC-2 needs a person) |
| Funds, settlement & refund · Core | 20% | Balances and amounts owed at one block · Fund-moving functions and who can call them |
| Admin, governance & upgrade · Core | 15% | Proxy, owner and role settings on chain · Signer thresholds |
| Sale rules & allocation | 15% | Sale settings and setters · Sale page compared with the code |
| Distribution & vesting | 10% | Vesting and lock contracts · Claim events |
| Liquidity & launch mechanics | 10% | Migration code and graduation transaction · The contract that holds the liquidity |
| Frontend & operations | 5% | Public app code · Headers, security contact |
| Transparency & track record | 5% | Documents compared with the contracts · Incidents with a public source |

SC-2 · To verify the functions that move funds, a named person must read the relevant code. A link, automated description or bulk approval cannot meet this requirement.

## Launch Security

| Component | Weight |
| --- | --- |
| Sale rules & allocation | 40% |
| Distribution & vesting | 30% |
| Liquidity & launch mechanics | 30% |

Use a dated launch and a supported sale model. Every applicable component must qualify. Take the mean of eligible launch scores only when at least two and at least two thirds of the sample qualify. Launch Security has no letter grade. A shortfall leaves it Not rated.

Example · Two eligible launches at 80 and 90 out of three sampled give 85 before limits. One eligible launch out of three gives no score.

An open Critical caps this result at 49. An open Major in a measured component or a core platform area caps it at 79. Findings in a sampled launch can limit the result even if that launch cannot be scored.

**Token audit coverage** counts verified audits against the documented launch population. Include the time window, source, denominator and any incomplete records. This count changes neither score.

## Check directory · 37

33 platform checks and 4 sample-only checks. Some platform checks also apply to sampled launches. Key checks must be resolved before the area can receive a score.

### Contracts and deployment

#### SC-1 · Source matches deployed code

Every contract in scope has published source that matches its bytecode.

**Evidence** · Address, code hash, verification link, compiler settings.<br>Weight 3 · Key check · Platform and sample

#### SC-2 · Value functions reviewed

Buy, sell, claim, refund, withdraw, finalize and migrate have no open flaw above Minor, and a person has read them.

**Evidence** · Meynord detector results and reviewer notes per function.<br>Weight 3 · Key check · Platform

#### SC-3 · Independent review covers this version

Code that holds funds has an independent review of the deployed version. Only its coverage is recorded, not its conclusion. No review is a Major finding.

**Evidence** · Report link, commit or code hash.<br>Weight 2 · Platform

#### SC-4 · Instances match the reviewed template

The factory creates instances from the reviewed template, with initializers locked.

**Evidence** · Instance code hash and initializer state.<br>Weight 2 · Platform and sample

#### SC-5 · Token on sale has no harmful powers

No extra minting, blacklist, transfer pause, changeable tax or changing other people's balances.

**Evidence** · Meynord token checks.<br>Weight 2 · Sample only

### Funds and settlement

#### FD-1 · Funds held cover what is owed

The balance covers refunds still due, unpaid payouts and fees. On a curve, the reserve covers buying back every token sold.

**Evidence** · Balance and state at one block, with the sum of what is owed.<br>Weight 3 · Key check · Platform and sample

#### FD-2 · No one can take users' funds outside the rules

No admin path moves user funds other than back to buyers or as the sale rules say.

**Evidence** · The fund-moving functions, their modifiers and who holds each role.<br>Weight 3 · Key check · Platform

#### FD-3 · Refund works when a sale fails or is cancelled

Every buyer gets back what they paid, less any written fee, without an admin, and no one else can block it.

**Evidence** · Refund code and refund events.<br>Weight 3 · Key check · Platform and sample

#### FD-4 · Holders can sell back to the curve

Selling always works before graduation.

**Evidence** · Sell code and its modifiers.<br>Weight 3 · Key check · Platform and sample

#### FD-5 · Raised funds go only where the terms say

Payouts happen only after success, to a recipient recorded before the sale that cannot change once someone bought.

**Evidence** · Recipient state, events and setters.<br>Weight 2 · Platform and sample

#### FD-6 · Fees are capped and fixed for running sales

The rate is shown before buying, has an upper limit and cannot rise for a running sale.

**Evidence** · Fee state and setters.<br>Weight 1 · Platform

### Administration and governance

#### AG-1 · Contracts holding funds can't be replaced

Not upgradeable, or an upgrade applies only to new sales.

**Evidence** · Proxy slot, proxy admin, delay and multisig threshold.<br>Weight 3 · Key check · Platform

#### AG-2 · No key can change a running sale or block claims, refunds or sells

No role can change a running sale or stop claims, refunds or sells directly. Upgrades are covered by AG-1.

**Evidence** · Roles and the functions they gate.<br>Weight 3 · Key check · Platform

#### AG-3 · Admin roles are held by a multisig

Every admin role needs at least two signers.

**Evidence** · Code at the admin address and its threshold.<br>Weight 2 · Platform

#### AG-4 · Pause stops new buys only

A pause never blocks claims, refunds or sells.

**Evidence** · Pause modifiers.<br>Weight 1 · Platform

#### AG-5 · Admin changes emit events and are documented

Every admin setter emits an event and the documents describe it.

**Evidence** · Setter events and documents.<br>Weight 1 · Platform

### Sale rules

#### SR-1 · Terms are locked once the sale opens

Price or curve, caps, wallet limits and schedule cannot change after the first buy.

**Evidence** · Setters and their guards, state at two blocks.<br>Weight 3 · Key check · Platform and sample

#### SR-2 · Advertised limits are enforced on-chain

Hard cap, wallet minimum and maximum, time window, anti-snipe if advertised, and excess money returned.

**Evidence** · Code and parameters compared with the sale page.<br>Weight 2 · Platform and sample

#### SR-3 · Access rules are clear and fixed

It is clear who controls a whitelist or tiers, and whether they can change after the start.

**Evidence** · Whitelist functions.<br>Weight 1 · Platform and sample

#### SR-4 · Price and allocation math is correct

Tokens never exceed what was paid for. On a curve, buying then selling never profits.

**Evidence** · Formula review and fixture.<br>Weight 2 · Platform

#### SR-5 · Insider buys and allocations are visible

Buyers can see what the creator and insiders bought or were given.

**Evidence** · Events since the creation block.<br>Weight 1 · Sample only

### Distribution and vesting

#### DV-1 · Tokens for buyers are in the contract

The contract holds what was sold.

**Evidence** · Token balance against the sold allocation.<br>Weight 3 · Key check · Sample only

#### DV-2 · Claim pays each buyer exactly once

According to the allocation, never twice, and no one can block it.

**Evidence** · Claim code and fixture.<br>Weight 3 · Key check · Platform

#### DV-3 · Buyer vesting follows the published schedule

The schedule cannot be changed or revoked.

**Evidence** · Vesting state and published schedule.<br>Weight 2 · Platform and sample

#### DV-4 · Insider tokens are locked as promised

Promised locks exist and last as long as stated.

**Evidence** · Lock contract and unlock time.<br>Weight 2 · Sample only

### Liquidity

#### LQ-1 · Promised liquidity is added by the contract

At finalize or graduation, at a consistent price.

**Evidence** · Finalize or migrate code and transaction.<br>Weight 2 · Platform and sample

#### LQ-2 · Liquidity can't be pulled

The LP position is locked or burned for as long as promised.

**Evidence** · Meynord LP lock check.<br>Weight 3 · Platform and sample

#### LQ-3 · Graduation can't be blocked or mispriced

Fixed threshold, anyone can trigger it, and a pool made by others cannot break it.

**Evidence** · Migration code and fixture.<br>Weight 2 · Platform

#### LQ-4 · Opening trades are protected against manipulation

Anti-snipe or a starting price that resists manipulation.

**Evidence** · Anti-snipe code and how the first price is set.<br>Weight 1 · Platform

### Application and website

#### FE-1 · The app uses the addresses in this report

The official app calls the contracts listed here.

**Evidence** · Public app code and the official address list.<br>Weight 2 · Platform

#### FE-2 · Token approvals are limited to what is needed

The app never asks for more allowance than the purchase.

**Evidence** · Public frontend code.<br>Weight 2 · Platform

#### FE-3 · HTTPS and basic security headers

The site uses HTTPS and sends basic security headers.

**Evidence** · Response headers.<br>Weight 1 · Platform

#### FE-4 · Security contact and incident process

A public way to report problems, and what happens then.

**Evidence** · Official pages.<br>Weight 1 · Platform

### Transparency

#### TR-1 · Who runs it is disclosed

Only what they disclose themselves; anonymous people are not identified.

**Evidence** · Website and documents.<br>Weight 1 · Platform

#### TR-2 · Docs match the contracts

Fees, refunds and admin powers as documented match the code.

**Evidence** · Documents compared with the code.<br>Weight 2 · Platform

#### TR-3 · Past incidents and how they were handled

Only sourced events that can be checked.

**Evidence** · Source links and transactions.<br>Weight 1 · Platform

#### TR-4 · Launch outcomes on-chain

In a stated period: liquidity pulled by creators, refunds left unpaid.

**Evidence** · On-chain data.<br>Weight 1 · Platform

## Full Service · 12 sections

Read each section for the required records and scope. An ordered package alone does not establish completion.

### 1. Full Source Code Review

All code in the agreed scope, with a list of the repositories, versions and files and a record of the reading.<br><br>**Required records**<br>The agreed list of repositories, versions and files<br>The source files, with permission to read them<br>A reading record for every function, made by a person or an AI model<br>A match between the deployed code and the files read<br><br>**Launchpad** · The contracts that create tokens, hold buyers' money, settle sales and move tokens to a market.

### 2. System Architecture

A diagram of the components, the contracts and the flow of money and data.<br><br>**Required records**<br>The components and contracts, with their addresses<br>Who calls, pays or controls whom, with a source<br><br>**Launchpad** · From a buyer's payment through allocation and settlement to graduation.

### 3. Ownership & Governance

Who can change, pause, replace or move something, and what limits them.<br><br>**Required records**<br>The owner and admin roles as the chain shows them<br>What each key is: a wallet, several signers or a time lock<br>The company or people responsible, as they publish it<br><br>**Launchpad** · The admin rights over the platform and over every launch made on it.

### 4. Financial Transparency

The treasury, income, fees and payments, compared with what is recorded.<br><br>**Required records**<br>The treasury and fee addresses, named by the project<br>Income, fees and payments over a stated period<br>The published figures beside the recorded ones<br><br>**Launchpad** · Money raised, platform fees, refunds and payments to projects.

### 5. Token & Market Integrity

How the token was distributed, who holds it and how deep its market is.<br><br>**Required records**<br>The first distribution and the wallets behind it<br>The largest holders, with known accounts named<br>The pools, their size and who can take the liquidity out<br><br>**Launchpad** · The sample tokens: allocation, holders after the sale and liquidity after graduation.

### 6. Website & Infrastructure Security

What the available security evidence shows about the website and its infrastructure.<br><br>**Required records**<br>The public security settings of the website<br>A security contact and a published way to report problems<br>Security reports the team shares, with who made them and when<br><br>**Launchpad** · The official website and the app that sends buyers to the sale contracts.

### 7. Product & Team Research

Proof that the product exists and is used, who is behind it and which claims hold.<br><br>**Required records**<br>The product in use, with dates<br>Who runs it, as they publish it<br>The main claims, each with its evidence<br><br>**Launchpad** · The platform, its operator and its record of past launches.

### 8. Evidence & Verification

The source, date, limits and basis of every conclusion.<br><br>**Required records**<br>A source and a date for every conclusion<br>What was not checked, and why<br><br>**Launchpad** · Every check, finding and sample launch in the report.

### 9. Remediation Guidance

What should be changed for every finding, and why it has its severity.<br><br>**Required records**<br>A recommendation for every finding<br>The reason for its severity<br>What was not checked about it<br><br>**Launchpad** · Every finding on the platform and on the sample launches.

### 10. Report Updates & Version History

Whether the whole report was read again in a later version, and what changed between the versions.<br><br>**Required records**<br>An earlier version to compare with<br>The changes between the versions<br><br>**Launchpad** · The report as a whole. The retest of a single finding is part 12.

### 11. Premium PDF

The complete report as a PDF, with diagrams and technical appendices, in the same version as the web page. It shows the results of the other parts and adds none.<br><br>**Required records**<br>A diagram of the money or data flow<br>Technical appendices<br>The same version, score and logo as the web page<br><br>**Launchpad** · The whole report, with the sample launches.

### 12. Remediation & Retesting

For every finding: the team's answer, the reported fix with its version, the evidence before and after, the retest and the risk that remains.<br><br>**Required records**<br>The team's answer and the fix it reports, with a version, commit or transaction<br>The evidence before and after the fix<br>A retest with its date, who did it and the result<br>The risk that remains<br><br>**Launchpad** · Every finding on the platform and on the sample launches.

Vigil is an optional service with an order of its own. It is in no package, price, section or score, it is no condition for publishing, and publishing never starts it. Orders made under FS-1.0 keep the Vigil that was part of them. A report shows its real status and the time of the last completed reading. Vigil is not yet supported on Solana.

[Security standards →](https://github.com/Meynord/security-standards) · [Scoring methodology →](../scoring-methodology.md) · [Evidence framework →](../evidence-framework.md) · [Network coverage →](../network-coverage.md)
