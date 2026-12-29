# Trading Platform Assessment

> **Code review scope**  
> Published source support means source may be retrieved. Function-level source review is a Solidity pilot on Ethereum, BNB Chain and Base. Cairo, Rust and Move are outside this pilot. Functions may be read by an AI model. Owner approval alone does not establish a human technical review. See the reading records for the actual scope.

[← All services](../README.md)

29 checks cover the applicable features of the trading app. Core areas include wallet security, trade execution and infrastructure. Record custody, fees, settlement and withdrawal conditions.

Exclude a module only when its absence is established. For example, a confirmed spot-only product can exclude derivatives. Uncertain features stay in scope.

## Area weights and evidence

| Area | Weight | Evidence to look for |
| --- | --- | --- |
| Wallet & asset security · Core | 20% | Official statement of who holds keys · Independent evidence for withdrawals |
| Trading & execution integrity · Core | 20% | Execution venues and fees in writing · Independent evidence of execution |
| Infrastructure & application security · Core | 15% | Meynord readings of headers and domain · Independent reports |
| Cross-chain & settlement | 10% | Bridge and settlement documents |
| Token & market protection | 10% | Token warnings and market data |
| Social & performance integrity | 10% | Public accounts and performance claims |
| Ownership & transparency | 10% | Operator, terms and contact |
| Derivatives & risk management | 5% | Liquidation and risk documents |

## Independent evidence · TP-1.1

Within each applicable module, divide the weight of determined checks backed by measurement or independent evidence by the total determined weight. Combine the shares using applicable module weights. A disclosure alone can establish what the operator says.

| Independent share | Confidence | Effect on eligible score |
| --- | --- | --- |
| 0% | Low | Not rated |
| Above 0%, below 30% | Low | Maximum 79 |
| 30% to below 60% | Medium | No additional evidence cap |
| 60% or higher | High | No additional evidence cap |

For a combined launchpad and trading product, shared checks count once. Core areas from both assessments apply, and trading evidence determines confidence.

## Check directory · 29

Assess each applicable module. A disclosure check confirms what is documented. It cannot establish that a live transaction will settle. Key checks must be resolved before the area can receive a score.

### Wallets and custody

#### WA-1 · Who controls funds and keys is stated

The official documents say who holds the keys: the user, the product, a provider, or a mix.

Weight 3 · Key check · disclosure

#### WA-2 · Key export and recovery are documented

The documents say how a user exports the key or recovers the wallet.

Weight 2 · disclosure

#### WA-3 · A second factor or passkey is offered

Sign-in or signing can be protected with a passkey or a second factor.

Weight 2 · disclosure

#### WA-4 · Withdrawals need the user and cannot be blocked unfairly

Funds leave only with the user's approval, and no one can hold them back outside written rules.

Weight 3 · Key check · behaviour

### Trade execution

#### TE-1 · Where orders execute is disclosed

The documents name the venues, pools or aggregators that fill orders.

Weight 3 · Key check · disclosure

#### TE-2 · Fees are disclosed

Every fee the user pays is written before trading, with its rate.

Weight 3 · Key check · disclosure

#### TE-3 · Slippage can be controlled

The user can set a slippage limit, or the protection used is documented.

Weight 2 · Key check · disclosure

#### TE-4 · MEV protection or exposure is disclosed

The documents say how sandwiching and front-running are limited, or that they are not.

Weight 2 · disclosure

### Infrastructure access

#### IA-1 · Access to systems and keys is described

The product says who can reach systems, keys or user data, and how that is limited.

Weight 2 · Key check · disclosure

#### IA-2 · Important providers and dependencies are named

The wallet, bridge, venue and infrastructure providers it depends on are named.

Weight 1 · disclosure

#### IA-3 · An independent security report covers it

A report by another company names this product or its code. Only its existence and coverage are recorded.

Weight 2 · behaviour

#### IA-4 · Incidents and vulnerability reports are handled

There is a way to report a vulnerability, or incidents are written up.

Weight 2 · disclosure

#### IA-5 · HTTPS and basic security headers

The site uses HTTPS and sends basic security headers.

Weight 1 · measured

### Cross-chain settlement

#### XS-1 · The bridge or cross-chain provider is disclosed

The provider and how it secures a transfer are written.

Weight 3 · Key check · disclosure

#### XS-2 · Balances and settlement across chains are explained

The documents say where funds sit and when a transfer counts as done.

Weight 2 · disclosure

#### XS-3 · Failed transfers have a written outcome

The documents say what happens to funds when a cross-chain transfer fails.

Weight 2 · disclosure

### Token screening

#### TM-1 · Token listing or screening rules are stated

The product says which tokens it lists or hides, or that it screens none.

Weight 2 · disclosure

#### TM-2 · Liquidity and token risks are shown before trading

The documents describe what a user sees about liquidity, holders or token risk before buying.

Weight 2 · disclosure

#### TM-3 · Risk warnings are given

Users are warned that tokens can lose all value.

Weight 2 · disclosure

### Social and performance claims

#### SP-1 · How profit figures are calculated is stated

The documents say what a PnL or performance figure includes.

Weight 3 · disclosure

#### SP-2 · Leaderboard rules limit manipulation

Who can rank and how fake volume is handled is written.

Weight 2 · disclosure

#### SP-3 · Referral rewards and rules are stated

The rates and conditions of referrals are written.

Weight 2 · disclosure

### Operator transparency

#### OT-1 · The operating company is named

A legal entity that runs the product is named.

Weight 3 · Key check · disclosure

#### OT-2 · The team is disclosed by itself

Only what the team says about itself; no one is identified otherwise.

Weight 1 · disclosure

#### OT-3 · Terms of use and a privacy policy are published

Both can be read on the official site.

Weight 3 · Key check · measured

#### OT-4 · Claimed partners can be verified

A partner or provider claimed is also shown by that partner or an independent source.

Weight 1 · behaviour

### Derivatives

#### DR-1 · Leverage and margin rules are stated

Maximum leverage and margin requirements are written.

Weight 3 · Key check · disclosure

#### DR-2 · The price used for margin is disclosed

The oracle or mark price and its source are written.

Weight 3 · Key check · disclosure

#### DR-3 · Liquidation and loss handling are explained

When positions are liquidated and who covers a shortfall is written.

Weight 2 · Key check · disclosure

## Full Service · 12 sections

Read each section for the required records and scope. An ordered package alone does not establish completion.

### 1. Full Source Code Review

All code in the agreed scope, with a list of the repositories, versions and files and a record of the reading.<br><br>**Required records**<br>The agreed list of repositories, versions and files<br>The source files, with permission to read them<br>A reading record for every function, made by a person or an AI model<br>A match between the deployed code and the files read<br><br>**Trading** · The contracts and published code for custody, orders, fees and settlement.

### 2. System Architecture

A diagram of the components, the contracts and the flow of money and data.<br><br>**Required records**<br>The components and contracts, with their addresses<br>Who calls, pays or controls whom, with a source<br><br>**Trading** · From a user's wallet or deposit through an order and its execution to a withdrawal.

### 3. Ownership & Governance

Who can change, pause, replace or move something, and what limits them.<br><br>**Required records**<br>The owner and admin roles as the chain shows them<br>What each key is: a wallet, several signers or a time lock<br>The company or people responsible, as they publish it<br><br>**Trading** · The admin rights over user funds, listings, fees and pausing.

### 4. Financial Transparency

The treasury, income, fees and payments, compared with what is recorded.<br><br>**Required records**<br>The treasury and fee addresses, named by the project<br>Income, fees and payments over a stated period<br>The published figures beside the recorded ones<br><br>**Trading** · Trading fees, reserves for user balances and payments out.

### 5. Token & Market Integrity

How the token was distributed, who holds it and how deep its market is.<br><br>**Required records**<br>The first distribution and the wallets behind it<br>The largest holders, with known accounts named<br>The pools, their size and who can take the liquidity out<br><br>**Trading** · The platform's own token, when it has one, and how listed markets are screened.

### 6. Website & Infrastructure Security

What the available security evidence shows about the website and its infrastructure.<br><br>**Required records**<br>The public security settings of the website<br>A security contact and a published way to report problems<br>Security reports the team shares, with who made them and when<br><br>**Trading** · The app, sign-in, key handling and public interfaces.

### 7. Product & Team Research

Proof that the product exists and is used, who is behind it and which claims hold.<br><br>**Required records**<br>The product in use, with dates<br>Who runs it, as they publish it<br>The main claims, each with its evidence<br><br>**Trading** · The app, its operator, its terms and its claims about price and speed.

### 8. Evidence & Verification

The source, date, limits and basis of every conclusion.<br><br>**Required records**<br>A source and a date for every conclusion<br>What was not checked, and why<br><br>**Trading** · Every check, finding and product function in the report.

### 9. Remediation Guidance

What should be changed for every finding, and why it has its severity.<br><br>**Required records**<br>A recommendation for every finding<br>The reason for its severity<br>What was not checked about it<br><br>**Trading** · Every finding of the report.

### 10. Report Updates & Version History

Whether the whole report was read again in a later version, and what changed between the versions.<br><br>**Required records**<br>An earlier version to compare with<br>The changes between the versions<br><br>**Trading** · The report as a whole. The retest of a single finding is part 12.

### 11. Premium PDF

The complete report as a PDF, with diagrams and technical appendices, in the same version as the web page. It shows the results of the other parts and adds none.<br><br>**Required records**<br>A diagram of the money or data flow<br>Technical appendices<br>The same version, score and logo as the web page<br><br>**Trading** · The whole report, with the trading checks.

### 12. Remediation & Retesting

For every finding: the team's answer, the reported fix with its version, the evidence before and after, the retest and the risk that remains.<br><br>**Required records**<br>The team's answer and the fix it reports, with a version, commit or transaction<br>The evidence before and after the fix<br>A retest with its date, who did it and the result<br>The risk that remains<br><br>**Trading** · Every finding of the report.

Vigil is an optional service with an order of its own. It is in no package, price, section or score, it is no condition for publishing, and publishing never starts it. Orders made under FS-1.0 keep the Vigil that was part of them. A report shows its real status and the time of the last completed reading. Vigil is not yet supported on Solana.

[Security standards →](https://github.com/Meynord/security-standards) · [Scoring methodology →](../scoring-methodology.md) · [Evidence framework →](../evidence-framework.md) · [Network coverage →](../network-coverage.md)
