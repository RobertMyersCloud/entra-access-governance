# 04: Conditional Access baseline

Two tenant-wide policies, both in **report-only** mode, so their effect could be checked before anyone was blocked.

## CA-POL-001: Require MFA for all users

All users, with specific users excluded, across all resources, granting access only with MFA. Created at 12:32 PM on 3/24/2026 in report-only mode.

![Policy list with CA-POL-001](evidence/CA-STEP-01-mfa-policy-config.png)

![CA-POL-001 settings](evidence/CA-STEP-02-mfa-policy-detail.png)

The exclusion matters. A policy that requires MFA for literally everyone includes the break-glass accounts, and if MFA breaks, those are the accounts you need.

## A named location for the United States

Before writing a location policy, I defined **Trusted — United States** as a countries (IP) location. At that point no policy used it yet.

![Named location](evidence/CA-STEP-03-named-location.png)

## CA-POL-002: Block sign-ins from outside the US

All users and all resources, any network **except** the United States location, with Block access as the grant. Also report-only.

![CA-POL-002 settings](evidence/CA-STEP-04-block-policy.png)

That gave a baseline of two user-created policies, both report-only.

![Both policies](evidence/CA-STEP-05-policies-complete.png)

## Checking with What If

I ran the What If tool for a Windows browser sign-in to M365 Admin Services. **CA-POL-001** came back as applying, with **Require multifactor authentication**, in report-only state.

![What If result](evidence/CA-STEP-06-what-if-results.png)

## What this doesn't show

- **Enforcement.** Both policies stayed in report-only mode, so nothing was blocked and no one was prompted because of them. The next step would be reviewing the report-only results in the sign-in logs and then turning each policy on. I did that kind of review in another tenant: [entra-identity-lab](https://github.com/RobertMyersCloud/entra-identity-lab/blob/main/14-security-operations-iam-support/investigations/INV-02-would-enforcing-mfa-lock-anyone-out.md).
- **The block policy in action.** No sign-in from outside the US was tested, so CA-POL-002 never had a real event to evaluate.
- **Who the excluded users are.** The screenshots show that CA-POL-001 has exclusions, not which accounts they are.
