# Architecture — IAM User Provisioning Workflow

## Overview

This workflow automates the full lifecycle of user provisioning in Microsoft Entra ID (formerly Azure AD) when a new employee is onboarded via an HR system. It follows **Zero Trust** principles: every request is validated, every action is scoped to least privilege, and every step is logged for audit purposes.

---

## Architecture Diagram

```mermaid
flowchart TD
    A([HR System\nPOST /hr/new-user]) --> B[1. Webhook Trigger\nn8n-nodes-base.webhook]

    B --> C[2. Input Validation\nRequired fields · Email format · Role allowlist]
    C -->|❌ Invalid payload| ERR1([Error Response 400])

    C -->|✅ Validated| D[3. RBAC Mapping\nroleTemplate → groups + license]
    D -->|❌ Unknown role| ERR1
    D -->|⚠️ Suspicious combo\nflagged for review| D

    D -->|✅ Mapped| E[4. Get Graph API Token\nOAuth2 Client Credentials Flow\nlogin.microsoftonline.com]

    E --> F[5. Merge Token + Payload]

    F --> G[6. Create User\nGraph API POST /v1.0/users\nMicrosoft Entra ID]
    G -->|❌ API Error| ERR2([Log Error + Error Response 500])
    G -->|✅ User created| H[7. Extract User ID]

    H --> I[8. Prepare Group Items\nExplode groups array → one item per group]

    I --> J[9. Assign Group\nPOST /groups/id/members ref\n🔁 Retry x3 on failure]
    J -->|All groups| K[10. Aggregate Group Results]
    K -->|⚠️ Partial failure| MANUAL([Flag for Manual Review])

    K --> L[11. Assign License\nPOST /users/id/assignLicense\nM365 E1 · E3 · E5 · F1]
    L -->|❌ Fail| LWARN([Log Warning · Continue])
    L -->|✅| M[12. Process License Result]
    LWARN --> M

    M --> N{Has Manager\nEmail?}
    N -->|Yes| O[13. Get Manager ID\nGET /users/managerEmail]
    O --> P[14. Assign Manager\nPUT /users/id/manager ref]
    P --> Q[15. Continue After Manager]
    N -->|No| Q

    Q --> R[16. SaaS Provisioning\nSCIM POST /scim/v2/Users\nGeneric SaaS App]

    R --> S1[17. Slack Notification\nAlert IT + Manager]
    R --> S2[18. Audit Log SIEM\nNIST AC-2 · ISO A.9.2.1]

    S1 --> T([Success Response 200\nuserId · email · status])
    S2 --> T

    style A fill:#4CAF50,color:#fff
    style T fill:#4CAF50,color:#fff
    style ERR1 fill:#f44336,color:#fff
    style ERR2 fill:#f44336,color:#fff
    style MANUAL fill:#FF9800,color:#fff
    style LWARN fill:#FF9800,color:#fff
```

---

## Node Reference

| # | Node Name | Type | Purpose |
|---|-----------|------|---------|
| 1 | Webhook - HR New User | `n8n-nodes-base.webhook` | Entry point, accepts POST from HR system |
| 2 | Validate Input | `n8n-nodes-base.code` | Field validation, email normalization, role allowlist |
| 3 | RBAC Mapping | `n8n-nodes-base.code` | Maps role → Entra groups + M365 license + AI anomaly flag |
| 4 | Get Graph API Token | `n8n-nodes-base.httpRequest` | OAuth2 client credentials flow against Azure AD |
| 5 | Merge Token + Payload | `n8n-nodes-base.code` | Combines token with provisioning data |
| 6 | Create User in Entra ID | `n8n-nodes-base.httpRequest` | Creates user object via Graph API |
| 7 | Extract User ID | `n8n-nodes-base.code` | Extracts `id` from Graph response, error detection |
| 8 | Prepare Group Items | `n8n-nodes-base.code` | Explodes groups array into individual items |
| 9 | Assign Group | `n8n-nodes-base.httpRequest` | Adds user to each Entra group (retry x3) |
| 10 | Aggregate Group Results | `n8n-nodes-base.code` | Collects group assignment results, flags partial failures |
| 11 | Assign License | `n8n-nodes-base.httpRequest` | Assigns M365 license (non-blocking on failure) |
| 12 | Process License Result | `n8n-nodes-base.code` | Handles license success/failure, continues workflow |
| 13 | Has Manager? | `n8n-nodes-base.if` | Conditional branch: manager email present? |
| 14 | Get Manager ID | `n8n-nodes-base.httpRequest` | Resolves manager email → Entra user ID |
| 15 | Assign Manager | `n8n-nodes-base.httpRequest` | Sets manager relationship via Graph API |
| 16 | Continue After Manager | `n8n-nodes-base.code` | Merges both manager paths back into main flow |
| 17 | SaaS Provisioning (SCIM) | `n8n-nodes-base.httpRequest` | Provisions user in connected SaaS apps via SCIM 2.0 |
| 18 | Slack Notification | `n8n-nodes-base.httpRequest` | Notifies IT team and manager via Slack webhook |
| 19 | Audit Log (SIEM) | `n8n-nodes-base.httpRequest` | Posts structured audit event to SIEM |
| 20 | Success Response | `n8n-nodes-base.respondToWebhook` | Returns 200 with provisioning summary |
| 21 | Error Response | `n8n-nodes-base.respondToWebhook` | Returns 400/500 with error detail |

---

## Data Flow

```
HR Payload (JSON)
    └── Validation & Normalization
        └── RBAC Access Profile (groups[], licenseSkuId, mfaRequired)
            └── Graph API Token (OAuth2)
                └── Entra User Object (userId)
                    └── Group Memberships (per group)
                        └── M365 License
                            └── Manager Relationship (optional)
                                └── SaaS Account (SCIM)
                                    └── Notifications + Audit Log
                                        └── HTTP 200 Response
```

---

## Environment Variables Required

| Variable | Description | Source |
|----------|-------------|--------|
| `TENANT_ID` | Azure AD Tenant ID | Azure Portal |
| `GRAPH_CLIENT_ID` | App Registration Client ID | Azure App Registration |
| `GRAPH_CLIENT_SECRET` | App Registration Secret | Azure Key Vault |
| `SCIM_BASE_URL` | SaaS app SCIM endpoint | SaaS Admin Console |
| `SCIM_TOKEN` | SCIM Bearer token | SaaS Admin Console |
| `SLACK_WEBHOOK_URL` | Slack Incoming Webhook URL | Slack App Settings |
| `SIEM_WEBHOOK_URL` | SIEM ingestion endpoint | SIEM Platform |
| `SIEM_API_KEY` | SIEM API key | SIEM Platform |

---

## Compliance Mapping

| Control | Framework | Implementation |
|---------|-----------|----------------|
| AC-2 (Account Management) | NIST SP 800-53 | Automated provisioning with role-based access |
| AC-6 (Least Privilege) | NIST SP 800-53 | RBAC mapping restricts access to role minimum |
| AU-2 (Audit Events) | NIST SP 800-53 | All provisioning actions logged to SIEM |
| A.9.2.1 (User Registration) | ISO/IEC 27001 | Formal provisioning process with validation |
| A.9.2.2 (Access Provisioning) | ISO/IEC 27001 | Role-based access assignment with approval trail |
