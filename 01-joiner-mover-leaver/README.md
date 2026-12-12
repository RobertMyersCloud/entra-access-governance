# 01: Joiner, mover, leaver

One test account taken through its whole life in Microsoft Entra ID: created, given access through a group, moved to a different department, then cut off.

## Joiner

I created **JML Test User** as a member account with no groups, roles or licenses (the portal shows a creation date of Mar 23, 2026), then gave it access the way new hires should get it: through a group, not directly.

![User created](evidence/JML-STEP-01-user-created.png)

The account went into **Finance-ReadOnly**, which then had exactly one member.

![Added to Finance-ReadOnly](evidence/JML-STEP-02-group-assignment.png)

I also put a Conditional Access policy on this account alone, **Require MFA - JML Test**, scoped to that one user, all resources, and switched **On**. Scoping it to one test user let me enforce MFA without risking anyone else. It was gone by the time I built the tenant-wide policies in [04](../04-conditional-access/).

![MFA policy for the test user](evidence/JML-STEP-03-mfa-policy.png)

## Mover

The user "transferred" from Finance to HR. The point of a mover step is that the old access goes away rather than piling up, so the user should end up in HR-ReadOnly and **not** Finance-ReadOnly.

![Groups after the move](evidence/JML-STEP-04-role-change.png)

After the move, the user's groups were **HR-ReadOnly** plus a Microsoft 365 group named after the tenant (name redacted). Finance-ReadOnly was no longer listed. The audit log in [02](../02-access-review/evidence/AR-STEP-06-audit-log.png) shows that morning's remove and add events; one add was made by Microsoft Teams Services rather than by me, which fits that Microsoft 365 group.

## Leaver

I disabled the account, then revoked its sign-in sessions. Disabling stops new sign-ins; revoking invalidates the refresh tokens the user already holds, so an open session can't keep working until its token expires.

![Account disabled](evidence/JML-STEP-05-account-disabled.png)

![Sessions revoked](evidence/JML-STEP-06-session-revoked.png)

## What this doesn't show

- **How the groups were cleared.** The disabled account's overview shows 0 group memberships, but no screenshot records the step that removed them, so I can't show when or how that happened. In a leaver process, group removal should be its own recorded step, because memberships left on a disabled account come back if the account is ever re-enabled.
- **Licenses.** The account never had any, so license reclaim wasn't exercised.
- **Automation.** Every step here was done by hand in the portal.
