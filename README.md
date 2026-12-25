# Conditional Access Rollout in Microsoft Entra ID

**IAM-103 Lab** | Break-glass accounts, report-only testing, a pilot group, and enforced MFA

This lab rolls out four Conditional Access policies in stages. It sets up emergency access first, tests every policy in report-only mode, pilots MFA with three users, and then enforces the policies across the tenant.

## About This Series

IAM-103 is part of a series of 11 labs covering identity and access management in Microsoft Entra ID. It builds on the users and groups created in [IAM-101: Automated Joiner Onboarding](https://github.com/Only1MJ/Automated-Joiner-Onboarding-in-Microsoft-Entra-ID), which also has the full lab roadmap.

| | |
|---|---|
| **Author** | Markil Johnson |
| **Environment** | Dedicated Microsoft Entra ID P2 lab tenant |

## Walkthrough Video

https://github.com/user-attachments/assets/a17402e8-55ee-4e33-8256-dff15fb8dd60

## Results

| Outcome | Detail |
|---|---|
| 2 break-glass accounts | Permanent Global Administrators, both sign-ins tested |
| 4 Conditional Access policies | Created in report-only, then enforced |
| 3-user pilot | MFA enforced for a pilot group before all users |
| MFA verified | The same user signed in with only a password in report-only, and needed number matching once the policy was on |

## Why This Matters

A Conditional Access policy applied to everyone at once can lock out users, or every administrator. A staged rollout shows the impact before anything is enforced, and break-glass accounts keep a way back in if a policy is wrong.

## Policies

All four started from Microsoft's Conditional Access templates.

| Policy | Intended scope | Control |
|---|---|---|
| Require multifactor authentication for all users | All users | Require MFA |
| Block legacy authentication | All users, legacy clients | Block access |
| Require multifactor authentication for risky sign-ins | All users, medium or high sign-in risk | Require MFA, sign-in frequency every time |
| Require phishing-resistant multifactor authentication for admins | 19 administrator roles | Phishing-resistant MFA |

## How It Works

```mermaid
flowchart LR
  A[Break-glass accounts] --> B[Report-only] --> C[Impact testing] --> D[Pilot group] --> E[Enforce for all]
```

### 1. Break-glass access

I created `BreakGlass01` and `BreakGlass02`, added both to `SG-Emergency-Access`, and gave each a permanent, active Global Administrator assignment. A one-hour Temporary Access Pass covered the first sign-in, security defaults required MFA registration, and I confirmed that both accounts could sign in.

### 2. Report-only policies

I turned off security defaults so that Conditional Access could take over, then created all four policies in report-only mode. Nothing was enforced at this stage.

### 3. Impact testing

Ana, Ben, and Dev could all still sign in. I then used the What If tool to simulate a legacy authentication sign-in by Ana. Two policies would apply: require MFA and block legacy authentication.

### 4. Pilot group

I created `SG-CA-Pilot` with Ana, Ben, and Dev, narrowed the MFA policy from all users to that group, and switched it on. Ben signed in with a Temporary Access Pass, and Dev signed in as well.

### 5. Enforcement

I widened the MFA policy to all users and enforced the other three. I then excluded `SG-Emergency-Access` from the admin policy.

### 6. Before-and-after test

| MFA policy state | Ana's sign-in |
|---|---|
| Report-only | Password only |
| On | Password, then Microsoft Authenticator approval with number matching |

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| The admin policy could lock out the break-glass accounts | They hold Global Administrator, and the policy requires phishing-resistant MFA | Excluded `SG-Emergency-Access` from the policy |
| The first exclusion was too broad | It exempted the whole Global Administrator role, which removed the policy's most important targets | Replaced the role exclusion with the emergency access group |

## What I'd Change in Production

| Lab setup | Production change |
|---|---|
| Break-glass accounts are excluded from the admin policy only, after enforcement | Exclude them from every policy that could block them, before anything is enforced |
| Break-glass account names state their purpose | Use names that do not reveal what the accounts are for |
| No alert on break-glass sign-ins | Send sign-in logs to Log Analytics and alert on every use |
| Report-only, pilot, and enforcement all happened in one day | Review report-only sign-in data over a longer period before each stage |
| My admin account is excluded by the policy templates | Remove personal exclusions once a phishing-resistant method is registered |

## IAM Concepts Demonstrated

- Staged Conditional Access rollout: report-only, pilot, enforcement
- Emergency access accounts and lockout prevention
- Risk-based and phishing-resistant authentication requirements
- Policy validation with the What If tool and live sign-in tests

## Author

Markil Johnson, IAM/PAM Engineer

[LinkedIn](https://www.linkedin.com/in/markiljohnson) | [GitHub](https://github.com/Only1MJ)
