# Project Assessment

[← All services](../README.md)

One project and its primary token. Public records support six area ratings. A reviewer assigns each rating and the system calculates the weighted total. Individual function review is outside this scope.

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

[Security standards →](https://github.com/Meynord/security-standards) · [Scoring methodology →](../scoring-methodology.md) · [Evidence framework →](../evidence-framework.md) · [Network coverage →](../network-coverage.md)
