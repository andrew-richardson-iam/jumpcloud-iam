# JumpCloud Project

## Users and dynamic groups

Created users and configured dynamic user groups based off the users' department to enforce RBAC.

![User group members](images/01-user-group.png)

![Dynamic membership rule on Department](images/02-dynamic-group-rule.png)

## Device management

Enrolled an endpoint device using the JumpCloud agent and linked it to a user. Applied MDM policies (screen lock) to enforce device security.

![Enrolled Windows device](images/03-enrolled-device.png)

## Joiner, mover, leaver lifecycle

Simulated joiner/mover/leaver lifecycle, including contractor suspension since the contractor's work is finished, and he will be away for a month.

![Suspending the contractor account](images/04-suspend-user.png)

## Multifactor authentication

Enforced MFA for user portal access using conditional access policy and JumpCloud Protect.

![Contractor suspended, MFA not yet enrolled](images/05-suspended-and-mfa-status.png)

![MFA setup prompt](images/06-mfa-setup-prompt.png)

![MFA enrolled](images/07-mfa-enrolled.png)
