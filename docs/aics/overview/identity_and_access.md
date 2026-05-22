# Identity & Access Governance

This description is part of the Global Ready requirement [SEC-IAM-#10](https://new-adeo.gitbook.io/global-ready/gr2026/core-requirements/security/identity-access-management/identity-and-access/sec-iam-10-identity-and-access-governance).

> I keep every human and non-human identity governed in a continuous path: each identity has a defined purpose, and I revoke access immediately when unused or no longer required

## Authentication

Access to the application is restricted to users with an **active LDAP account**.

The user portal requires authentication against the **PingID** service to retrieve user information.
A user who cannot authenticate against this service will not be able to access the interface.

Protection is ensured end-to-end, as the API used by the portal is also protected by an authentication system provided by the **PingID** service (JWT security tokens validated on each REST endpoint call).

:sparkles: **Access for anyone leaving the company is therefore blocked, as their LDAP account is deactivated upon departure**.

We use these Group tools to manage access to our application:

- **Ping**: Central Identity Provider (IdP) for SSO, based on Ping Federate product from Ping Identity provider.
    - **PingID**: The SaaS module Ping uses when authentications policies need to launch MFA workflow.
- **IdentityHub**: Self-service platform for application management, MFA management, and Helpdesk empowerment.

## Authorization

### Identify Data and roles

Role management is handled in the Group application [Hylia](https://hylia.adeo.com/).

There are 5 roles defined for the AI Content Studio application in Hylia:

| Role name | Description |
| - | - |
| AICS_ACCESS_ALL | Complete user access to AICS |
| AICS_ACCESS_CRITERIZE | Access to the criterization feature |
| AICS_ACCESS_IMAGE_GEN | Access the image generation and edition feature |
| AICS_ACCESS_VIDEO_SUB | Access to the video subtitle and transcript feature |
| AICS_GLOBAL_ACCESS | Complete access to the AICS. This is needed to be able to use the app. |

:sparkles: **Access requests are submitted through the Hylia interface and are approved or rejected by the application managers in Hylia.**

By default, **the product leaders and POs of the team are part of this manager group**, along with other people chosen by direct assignment (developers and tech lead).

The roles listed above are assigned per BU.
Application managers add users they wish to grant access to in the appropriate BU and role.

## Process of review
Application managers can manage user access by adding or removing them from the rights groups.

The review process is manual and carried out through the Hylia interface.
For each access granted, it must be verified whether it is still legitimate, whether it should be modified, or removed.

## Act and Trace
- Unnecessary access rights must be removed (access changes are retained in the tool).

## Access Review Planning
- This review must be conducted at least once a year.
