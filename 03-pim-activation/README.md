# 03: PIM role activation with approval

Making a role something you request when you need it, instead of something you hold all the time. I used **Security Reader** because it's low risk: read-only access to security data.

## Role settings

I set Security Reader so that activating it requires:

- Azure MFA
- a written justification
- approval from one named approver

Activation is capped at 8 hours.

![Role settings](evidence/PIM-STEP-01-role-settings.png)

The PIM audit log records this change as **Update role setting in PIM** at 11:05:02 AM on 3/24/2026.

## Eligible, not active

At 11:06:57 AM, JML Test User got an **eligible** Security Reader assignment. Holding it grants nothing until it's activated.

![Eligible assignment](evidence/PIM-STEP-03-eligible-assignment.png)

My own account was made eligible the same way, at 11:12 AM per the audit log. I then went through activation as the requesting user: the role sat under **Eligible assignments** in My roles, waiting for activation.

![Eligible role in My roles](evidence/PIM-STEP-04-eligible-role.png)

## Activation request

I asked for the full 8 hours and wrote a reason.

![Activation request](evidence/PIM-STEP-05-activation-request.png)

The request didn't grant the role. It went to **pending approval**, which is the approval requirement working.

![Pending approval](evidence/PIM-STEP-06-pending-approval.png)

The audit log shows the whole sequence: the settings change, both eligible assignments (requested and completed), then at 11:17:23 AM the activation request, and one second later the approval request.

![PIM audit log](evidence/PIM-STEP-07-audit-log.png)

## What this doesn't show

- **The approval and the active role.** The evidence ends at "pending approval." There's no screenshot of the approver acting on the request or of the role becoming active, so the full loop isn't proven here.
- **Assignments that never expire.** Both eligible assignments are **Permanent**, because the role settings allowed permanent eligible assignments. Eligibility should expire and be renewed through review, otherwise it piles up the same way standing access does.
