# n8n IAM — User Provisioning (Microsoft Entra ID)

> Production-ready n8n workflow for automated user provisioning in Microsoft Entra ID using Microsoft Graph API. Follows Zero Trust, RBAC, and audit trail principles aligned with NIST SP 800-53 and ISO/IEC 27001.

---

## Architecture

```mermaid
flowchart TD
    A([HR System\nPOST /hr/new-user]) --> B[1. Webhook Trigger]
    B --> C[2. Input Validation]
    C -->|Invalid| ERR1([Error 400])
    C -->|Valid| D[3. RBAC Mapping\nroleTemplate → groups + license]
    D -->|Unknown role| ERR1
    D --> E[4. Get Graph API Token\nOAuth2 Client Credentials]
    E --> F[5. Merge Token + Payload]
    F --> G[6. Create User\nGraph API · Entra ID]
    G -->|Failed| ERR2([Error 500 + Alert])
    G -->|Created| H[7. Extract User ID]
    H --> I[8. Prepare Group Items]
    I --> J[9. Assign Groups\nRetry x3 per group]
    J --> K[10. Aggregate Results]
    K --> L[11. Assign License\nM365 E1/E3/E5/F1]
    L --> M[12. Process License]
    M --> N{Has Manager?}
    N -->|Yes| O[13-14. Get + Assign Manager]
    O --> P[15. Continue]
    N -->|No| P
    P --> Q[16. SaaS Provisioning\nSCIM 2.0]
    Q --> R1[17. Slack Notification]
    Q --> R2[18. Audit Log SIEM\nNIST AC-2 · ISO A.9.2.1]
    R1 --> S([Success 200])
    R2 --> S

    style A fill:#4CAF50,color:#fff
    style S fill:#4CAF50,color:#fff
    style ERR1 fill:#f44336,color:#fff
    style ERR2 fill:#f44336,color:#fff
```

---

## Features

- **Full Entra ID provisioning** — creates user, assigns groups, license, and manager via Microsoft Graph API
- **RBAC mapping** — `roleTemplate` maps to specific security groups and M365 license tier (E1/E3/E5/F1)
- **AI anomaly detection** — flags suspicious role/department combinations for manual review
- **SCIM 2.0 support** — provisions user in connected SaaS applications
- **Zero Trust design** — OAuth2 client credentials, secrets in Azure Key Vault, least privilege Graph permissions
- **Structured audit logging** — NIST AC-2 and ISO A.9.2.1 compliant events sent to SIEM
- **Resilient error handling** — retry logic on group assignments, non-blocking license failures, manual review flagging

---

## Supported Roles

| Role Template | Groups Assigned | License |
|---------------|----------------|---------|
| `ENGINEER` | DevOps, VPN, Developer Tools | M365 E3 |
| `HR` | Human Resources, HR Tools | M365 E1 |
| `FINANCE` | Finance Team, Finance Read-Only | M365 E3 |
| `MANAGER` | Managers, Reporting | M365 E3 |
| `CONTRACTOR` | External Contractors | M365 F1 |

---

## Prerequisites

- n8n v1.0+ (self-hosted or cloud)
- Microsoft Entra ID tenant with an App Registration
- Microsoft Graph API permissions: `User.ReadWrite.All`, `Group.ReadWrite.All`, `Directory.ReadWrite.All`
- Azure Key Vault (recommended for secret storage)

---

## Setup

### 1. App Registration (Microsoft Entra ID)

```bash
# Create App Registration via Azure CLI
az ad app create --display-name "n8n-iam-provisioning"

# Create a client secret
az ad app credential reset --id <app-id> --years 1

# Assign required Graph API permissions
az ad app permission add \
  --id <app-id> \
  --api 00000003-0000-0000-c000-000000000000 \
  --api-permissions 741f803b-c850-494e-b5df-cde7c675a1ca=Role  # User.ReadWrite.All

# Grant admin consent
az ad app permission admin-consent --id <app-id>
```

### 2. Configure n8n Variables

In your n8n instance, go to **Settings > Variables** and add:

| Variable | Value |
|----------|-------|
| `TENANT_ID` | Your Azure AD Tenant ID |
| `GRAPH_CLIENT_ID` | App Registration Client ID |
| `GRAPH_CLIENT_SECRET` | App Registration Secret |
| `SCIM_BASE_URL` | SaaS SCIM endpoint |
| `SCIM_TOKEN` | SaaS SCIM Bearer token |
| `SLACK_WEBHOOK_URL` | Slack Incoming Webhook URL |
| `SIEM_WEBHOOK_URL` | SIEM ingestion endpoint |
| `SIEM_API_KEY` | SIEM API key |

### 3. Update Group IDs

Edit `config/role_map.json` and replace placeholder group IDs with real Entra ID group object IDs:

```bash
# Get group object ID
az ad group show --group "DevOps Engineers" --query id -o tsv
```

### 4. Import Workflow

1. Open your n8n instance
2. Go to **Workflows > Import from file**
3. Select `workflow/user_provisioning.json`
4. Activate the workflow

### 5. Test

```bash
curl -X POST http://your-n8n:5678/webhook/hr/new-user \
  -H "Content-Type: application/json" \
  -d '{
    "employeeId": "12345",
    "firstName": "Juan",
    "lastName": "Perez",
    "email": "juan.perez@company.com",
    "jobTitle": "Cloud Engineer",
    "department": "IT",
    "managerEmail": "manager@company.com",
    "location": "Perth",
    "roleTemplate": "ENGINEER"
  }'
```

---

## Webhook Payload Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `employeeId` | string | No | HR system employee ID |
| `firstName` | string | **Yes** | User's first name |
| `lastName` | string | **Yes** | User's last name |
| `email` | string | **Yes** | User's work email (UPN in Entra ID) |
| `jobTitle` | string | **Yes** | Job title |
| `department` | string | **Yes** | Department name |
| `managerEmail` | string | No | Manager's email (optional) |
| `location` | string | No | Office location |
| `roleTemplate` | string | **Yes** | Role key: `ENGINEER`, `HR`, `FINANCE`, `MANAGER`, `CONTRACTOR` |

---

## Response Reference

### Success (200)
```json
{
  "status": "success",
  "message": "User provisioned successfully",
  "data": {
    "userId": "entra-user-guid",
    "email": "user@company.com",
    "displayName": "Juan Perez",
    "roleTemplate": "ENGINEER",
    "groupsAssigned": 3,
    "licenseAssigned": true,
    "requiresManualReview": false,
    "provisionedAt": "2026-04-13T10:00:00.000Z"
  }
}
```

### Validation Error (400)
```json
{
  "status": "error",
  "message": "Validation failed: missing required field 'email'",
  "code": "PROVISIONING_ERROR",
  "timestamp": "2026-04-13T10:00:00.000Z"
}
```

---

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/architecture.md) | Detailed architecture diagram, node reference, compliance mapping |
| [Security](docs/security.md) | Auth model, secret management, Graph permissions, Zero Trust checklist |
| [Error Handling](docs/error-handling.md) | Error matrix, retry strategy, manual review process |
| [Test Cases](docs/test-cases.md) | 11 test cases covering happy path, error paths, and edge cases |

---

## Security

See [SECURITY.md](SECURITY.md) for how to report vulnerabilities.

Key security controls:
- OAuth2 Client Credentials (no user-delegated permissions)
- Secrets stored in Azure Key Vault (never in n8n workflow)
- Least privilege Graph API scopes
- All actions logged with compliance metadata
- Temporary passwords force change on first sign-in
- Anomaly detection for suspicious role assignments

---

## Compliance

| Control | Framework | Implementation |
|---------|-----------|----------------|
| AC-2 Account Management | NIST SP 800-53 | Automated provisioning with role-based access |
| AC-6 Least Privilege | NIST SP 800-53 | RBAC maps to minimum required groups |
| AU-2 Audit Events | NIST SP 800-53 | All actions logged to SIEM |
| A.9.2.1 User Registration | ISO/IEC 27001 | Formal provisioning with input validation |
| A.9.2.2 Access Provisioning | ISO/IEC 27001 | Role-based access with approval trail |

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

## Author

Built by an IAM Engineer specializing in healthcare, banking, and automotive sectors.  
Stack: n8n · Microsoft Entra ID · Microsoft Graph API · Azure Key Vault · Zero Trust Architecture
