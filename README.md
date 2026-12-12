# Entra Access Governance

Four identity governance flows I carried out by hand in a Microsoft Entra ID tenant in March 2026: an account's life from hire to exit, an access review through to a decision, a privileged role activation that required approval, and a report-only Conditional Access baseline. Each step is backed by a screenshot.

This is the companion to [entra-identity-lab](https://github.com/RobertMyersCloud/entra-identity-lab), which was built in a separate tenant from exported Graph data. That lab created an access review and PIM eligibility but never got as far as a review decision or an activation request. This repo shows both.

| Flow | What happened | Where the evidence stops |
|---|---|---|
| [01 Joiner, mover, leaver](01-joiner-mover-leaver/) | Test user created, given access through a group, moved from Finance to HR, then disabled with sessions revoked | No record of the step that cleared the leaver's groups |
| [02 Access review](02-access-review/) | Quarterly review on Finance-ReadOnly; I denied the inactive user with a written reason | The decision was recorded; applying it was not captured |
| [03 PIM activation](03-pim-activation/) | Security Reader set to require MFA, justification and approval; an activation request went to pending approval | No screenshot of the approval or the active role |
| [04 Conditional Access](04-conditional-access/) | Require-MFA and block-outside-US policies, both report-only, checked with What If | Never enforced |

Each folder's README walks through the screenshots in order and ends with **What this doesn't show**, so it's clear where the proof stops.

## Sanitizing

Tenant name, domain, account names and email addresses, object IDs, and the reviewer's identity are blacked out with solid boxes. Test usernames such as `jml.test` are left readable.
