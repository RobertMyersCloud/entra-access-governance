# 02: Access review

A quarterly access review on the Finance-ReadOnly group, carried through to a recorded decision.

## Setting it up

I created **AR-Finance-ReadOnly-Q1-2026**: scoped to the Finance-ReadOnly group, recurring quarterly with no end date, with a selected reviewer (me). It started on 3/24/2026 with one user to review.

![Review created](evidence/AR-STEP-01-review-created.png)

## Doing the review

As the reviewer, the review showed up in **My Access**, due 3/31/2026.

![Review waiting in My Access](evidence/AR-STEP-02-review-active.png)

Entra recommended **Deny** for JML Test User and flagged the account as an **inactive user**. The account had never signed in (see [01](../01-joiner-mover-leaver/evidence/JML-STEP-01-user-created.png)). I agreed and denied it, with a reason written for whoever reads the review later.

![Denying with a reason](evidence/AR-STEP-03-justification.png)

The decision was recorded, along with who reviewed it.

![Decision recorded](evidence/AR-STEP-04-decision-recorded.png)

![Review results](evidence/AR-STEP-05-review-results.png)

The audit log for the user shows the **Deny decision** at 10:23:42 AM, along with that morning's group changes from the [mover step](../01-joiner-mover-leaver/).

![Audit log](evidence/AR-STEP-06-audit-log.png)

## What this doesn't show

**The removal itself.** In the results, the **Apply result** column is empty. Denied access is removed when the review is applied: either automatically at the end of the review, if auto-apply is on, or by applying results by hand. The screenshots stop before that happened, so the evidence shows a decision, not an actual removal. Confirming the user was gone from the group after the review was applied would close this out.
