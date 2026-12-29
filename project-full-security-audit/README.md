# Project Full Security Audit

> **Code review scope**  
> Published source support means source may be retrieved. Function-level source review is a Solidity pilot on Ethereum, BNB Chain and Base. Cairo, Rust and Move are outside this pilot. Functions may be read by an AI model. Owner approval alone does not establish a human technical review. See the reading records for the actual scope.

[← All services](../README.md)

The six project areas remain the basis for scoring. The twelve Full Service sections record additional work and its limitations.

Where matching source is available, the automated review describes each function, caller permissions, state changes and restrictions. This does not establish manual code review or a comprehensive vulnerability assessment.

An applicable area without a score prevents a final score. Closed or unavailable code is not grounds to mark Code Security inapplicable, and does not by itself establish a failure. Without the main code the report is Not Rated under [MSR-1.2](https://github.com/Meynord/security-standards/blob/main/MSR-1.2.md).

## Area weights and evidence

| Area | Weight | Evidence to look for |
| --- | --- | --- |
| Code Security | 30% | Public repository or verified source · Match of the source with the deployed contract · Admin powers read from the code or the chain · Audit reports the team names, with their scope |
| Ownership & Control | 20% | Owner, treasury and linked wallets · Largest holders · Multisig, timelock and single-wallet powers · Liquidity positions and who can withdraw them |
| Product & Team | 15% | A working product · Site claims compared with evidence · Domain, token and repository dates |
| Website Security | 15% | Headers and HTTPS · Certificate and domain records · Security contact and public incidents |
| Liquidity & Trading | 10% | Market numbers · Pool depth and locks · A simulated buy and sell where supported |
| Community | 10% | Official channels · Public usage numbers · What the channels say about findings |

Score only the areas that apply. If an applicable area lacks a score, no project total is issued. Both project packages use the same weights.

## Project evidence guide

**Code security**

Check source availability, repository history, licensing, deployment match and privileged operations such as minting or pausing. Confirm the exact version covered by any third-party review.

**Ownership & control**

Identify deployer, treasury and privileged addresses. Compare ownership concentration, signing rules and liquidity withdrawal permissions. Shared activity alone cannot establish common ownership.

**Product & team**

Compare advertised functionality to accessible releases, dated product activity and public team disclosures. Distinguish claims from independently observable use.

**Website security**

Record HTTPS behavior, domain history and publicly visible safeguards. Explain inaccessible pages and avoid inferring backend security from the certificate.

**Liquidity & trading**

Identify the pool and quote asset, lock terms and expiry. Compare liquidity, volume and trading limitations at the same observation time.

**Community**

Check that official channels link to the project, compare recent public activity with stated audience figures and record inaccessible channels. Audience size alone does not establish legitimacy.

## Full Service · 12 sections

Read each section for the required records and scope. An ordered package alone does not establish completion.

### 1. Full Source Code Review

All code in the agreed scope, with a list of the repositories, versions and files and a record of the reading.<br><br>**Required records**<br>The agreed list of repositories, versions and files<br>The source files, with permission to read them<br>A reading record for every function, made by a person or an AI model<br>A match between the deployed code and the files read<br><br>**Project** · The contracts of the product and of the main token.

### 2. System Architecture

A diagram of the components, the contracts and the flow of money and data.<br><br>**Required records**<br>The components and contracts, with their addresses<br>Who calls, pays or controls whom, with a source<br><br>**Project** · The product, its contracts, its token and the accounts that hold money.

### 3. Ownership & Governance

Who can change, pause, replace or move something, and what limits them.<br><br>**Required records**<br>The owner and admin roles as the chain shows them<br>What each key is: a wallet, several signers or a time lock<br>The company or people responsible, as they publish it<br><br>**Project** · The admin rights over the product, its contracts and the token.

### 4. Financial Transparency

The treasury, income, fees and payments, compared with what is recorded.<br><br>**Required records**<br>The treasury and fee addresses, named by the project<br>Income, fees and payments over a stated period<br>The published figures beside the recorded ones<br><br>**Project** · The project's treasury, income, fees and payments to users.

### 5. Token & Market Integrity

How the token was distributed, who holds it and how deep its market is.<br><br>**Required records**<br>The first distribution and the wallets behind it<br>The largest holders, with known accounts named<br>The pools, their size and who can take the liquidity out<br><br>**Project** · The main token: supply, first distribution, holders and liquidity.

### 6. Website & Infrastructure Security

What the available security evidence shows about the website and its infrastructure.<br><br>**Required records**<br>The public security settings of the website<br>A security contact and a published way to report problems<br>Security reports the team shares, with who made them and when<br><br>**Project** · The official website, the app and its public interfaces.

### 7. Product & Team Research

Proof that the product exists and is used, who is behind it and which claims hold.<br><br>**Required records**<br>The product in use, with dates<br>Who runs it, as they publish it<br>The main claims, each with its evidence<br><br>**Project** · The product, its team and its main claims.

### 8. Evidence & Verification

The source, date, limits and basis of every conclusion.<br><br>**Required records**<br>A source and a date for every conclusion<br>What was not checked, and why<br><br>**Project** · Every finding, figure and claim in the report.

### 9. Remediation Guidance

What should be changed for every finding, and why it has its severity.<br><br>**Required records**<br>A recommendation for every finding<br>The reason for its severity<br>What was not checked about it<br><br>**Project** · Every finding of the report.

### 10. Report Updates & Version History

Whether the whole report was read again in a later version, and what changed between the versions.<br><br>**Required records**<br>An earlier version to compare with<br>The changes between the versions<br><br>**Project** · The report as a whole. The retest of a single finding is part 12.

### 11. Premium PDF

The complete report as a PDF, with diagrams and technical appendices, in the same version as the web page. It shows the results of the other parts and adds none.<br><br>**Required records**<br>A diagram of the money or data flow<br>Technical appendices<br>The same version, score and logo as the web page<br><br>**Project** · The whole report.

### 12. Remediation & Retesting

For every finding: the team's answer, the reported fix with its version, the evidence before and after, the retest and the risk that remains.<br><br>**Required records**<br>The team's answer and the fix it reports, with a version, commit or transaction<br>The evidence before and after the fix<br>A retest with its date, who did it and the result<br>The risk that remains<br><br>**Project** · Every finding of the report.

Vigil is an optional service with an order of its own. It is in no package, price, section or score, it is no condition for publishing, and publishing never starts it. Orders made under FS-1.0 keep the Vigil that was part of them. A report shows its real status and the time of the last completed reading. Vigil is not yet supported on Solana.

[Security standards →](https://github.com/Meynord/security-standards) · [Scoring methodology →](../scoring-methodology.md) · [Evidence framework →](../evidence-framework.md) · [Network coverage →](../network-coverage.md)
