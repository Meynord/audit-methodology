# Findings classification

Severity describes the potential harm. Evidence describes how well the conclusion is supported. Follow-up records what changed after review.

A detector alone cannot set Critical. Someone must read the code. A response or fix changes follow-up status while preserving the original severity.

## Severity guide

**Critical**

Anyone, or a single key with no delay, can take or freeze users' money or create tokens without limit, and users cannot get out first.<br><br>**Illustration** · One unrestricted account can immediately freeze all user funds.

**Major**

Users can lose a lot, or lose control, once something realistic happens: a privileged key is used, even behind a delay or a multisig, an insider acts, or an attacker meets a condition within reach. Also: insiders have already acted against buyers, a claim about money that buyers rely on is shown to be wrong, or code that holds funds has had no independent audit.<br><br>**Illustration** · A promised liquidity allocation was withdrawn to the detriment of buyers.

**Medium**

A limited loss, or a weakness that needs several conditions at once. Also: a fact a buyer needs that is missing or cannot be verified.<br><br>**Illustration** · A material fee disclosure cannot be substantiated under a check that requires it.

**Minor**

A small or unlikely effect: hardening and housekeeping.<br><br>**Illustration** · A low-impact packaging check is missing.

**Info**

Context a reader should know. No harm is shown.<br><br>**Illustration** · A documented maintenance window explains a temporary reporting delay.

## Follow-up status

| Status | What it means |
| --- | --- |
| Open | No fix has been shown and no answer from the team is recorded. |
| Acknowledged | The team accepts the finding. It is not fixed. |
| Fix claimed | The team says it is fixed. Meynord has not rechecked it. |
| Partly resolved | A recheck found it partly fixed. |
| Resolved | A recheck found it fixed. |
| Disputed | The team disagrees, and its reason is recorded. |

A claim of repair does not restore score credit. Under platform scoring a resolved finding counts as verified only with a valid recheck. Keep the original finding visible.

## What a reader should receive

1.  A concise title and reason for the severity.
2.  Affected users, likely impact and known safeguards.
3.  Evidence, limitations and recommended action.
4.  Response, recheck date and result when available.

[Evidence framework →](evidence-framework.md) · [Scoring methodology →](scoring-methodology.md) · [Responsible disclosure →](https://github.com/Meynord/.github/blob/main/SECURITY.md)
