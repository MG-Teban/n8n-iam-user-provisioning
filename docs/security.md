# Security Implementation

## Authentication Model

### OAuth2 Client Credentials Flow

This workflow authenticates against Microsoft Graph API using the **Client Credentials** grant type — designed for machine-to-machine communication with no user interaction.

```
n8n Workflow
    │
    ├─ POST https://login.microsoftonline.com/{tenant_id}/oauth2/v2.0/token
    │     Body: client_id + client_secret + grant_type=client_credentials
    │            scope=https://graph.microsoft.com/.default
    │
    └─ Returns: access_token (JWT, short-lived, ~60 min)
         │
         └─ Used as: Authorization: Bearer {token}
              on every subsequent Graph API call
```

**Why Client Credentials?**
- No interactive login required (automation context)
- Token is scoped to the app registration permissions only
- Token is short-lived and not stored persistently
- Supports Managed Identity as a drop-in replacement in Azure-hosted environments

---

## Secret Management

### Azure Key Vault (Recommended)

All secrets must be stored in Azure Key Vault and referenced via n8n environment variables — **never hardcoded in workflow nodes**.

```
Azure Key Vault
├── graph-client-id       → $vars.GRAPH_CLIENT_ID
├── graph-client-secret   → $vars.GRAPH_CLIENT_SECRET
├── tenant-id             → $vars.TENANT_ID
├── scim-token            → $vars.SCIM_TOKEN
├── slack-webhook-url     → $vars.SLACK_WEBHOOK_URL
├── siem-api-key          → $vars.SIEM_API_KEY
└── siem-webhook-url      → $vars.SIEM_WEBHOOK_URL
```

**n8n Variable Configuration:**
Set these in n8n under `Settings > Variables` or pass them as environment variables to the n8n Docker container:

```bash
N8N_EXTERNAL_SECRETS_BACKEND=azure_key_vault
AZURE_KEY_VAULT_VAULT_NAME=your-keyvault-name
AZURE_KEY_VAULT_TENANT_ID=your-tenant-id
AZURE_KEY_VAULT_CLIENT_ID=your-client-id
AZURE_KEY_VAULT_CLIENT_SECRET=your-client-secret
```

### Managed Identity (Azure-hosted n8n)

If n8n is deployed on an Azure resource (VM, Container App, AKS), use Managed Identity to eliminate the need for storing client secrets entirely:

```bash
# No client_secret needed — Azure handles authentication
AZURE_KEY_VAULT_USE_MANAGED_IDENTITY=true
```

---

## Microsoft Graph API Permissions

Apply the **principle of least privilege** to the App Registration:

| Permission | Type | Justification |
|------------|------|---------------|
| `User.ReadWrite.All` | Application | Create and update user objects |
| `Group.ReadWrite.All` | Application | Add users to security groups |
| `Directory.ReadWrite.All` | Application | Set manager relationship |
| `Organization.Read.All` | Application | Read tenant info for validation |

**Permissions to avoid:**
- `User.ManageIdentities.All` — not required for provisioning
- `RoleManagement.ReadWrite.Directory` — never grant unless doing role assignments
- `Application.ReadWrite.All` — completely out of scope

**App Registration hardening:**
- Enable token version 2.0
- Restrict to single tenant (no multi-tenant)
- Add IP restriction to Conditional Access if n8n has a static IP
- Rotate client secret every 90 days (automate with Key Vault rotation)

---

## Webhook Security

The n8n webhook endpoint (`POST /hr/new-user`) must be protected:

### Option 1: Shared Secret Header (Minimum)
```http
POST /hr/new-user
X-Webhook-Secret: <shared-secret-from-key-vault>
```

Validate in the Validate Input node:
```javascript
const webhookSecret = $vars.WEBHOOK_SECRET;
const incomingSecret = $input.first().json.headers['x-webhook-secret'];

if (incomingSecret !== webhookSecret) {
  throw new Error('Unauthorized: invalid webhook secret');
}
```

### Option 2: JWT Bearer Token (Recommended)
Issue a signed JWT from the HR system, verify signature in n8n using a public key stored in Key Vault.

### Option 3: Network-Level Control
- Place n8n behind an API Gateway (Azure APIM or AWS API Gateway)
- Restrict source IPs to HR system only
- Enable HTTPS/TLS termination at the gateway

---

## Logging and Audit

### What is logged
- User creation event (userId, email, displayName, department, role)
- Group assignments (group name, success/failure per group)
- License assignment result
- Manager assignment
- SaaS provisioning result
- Workflow outcome (success, partial, error)
- Timestamp and actor (`n8n-iam-automation`)

### What is NEVER logged
- `access_token` values
- `client_secret` values
- Temporary passwords
- Full webhook payloads (only normalized, validated fields)

### Log structure (SIEM event)
```json
{
  "event_type": "USER_PROVISIONED",
  "timestamp": "ISO-8601",
  "actor": "n8n-iam-automation",
  "target_user": {
    "id": "entra-user-id",
    "email": "user@company.com",
    "department": "IT"
  },
  "actions": ["user_created", "groups_assigned", "license_assigned"],
  "result": {
    "status": "success",
    "requiresManualReview": false
  },
  "compliance": {
    "nist_control": "AC-2",
    "iso_control": "A.9.2.1"
  }
}
```

---

## Temporary Password Policy

Temporary passwords are generated as `TempP@ss{employeeId}!` and flagged with `forceChangePasswordNextSignIn: true`.

**Improvements for production:**
- Generate a cryptographically random password per user
- Deliver via encrypted channel (not email)
- Expire temporary password after first use
- Consider passwordless onboarding via Temporary Access Pass (TAP)

```javascript
// Generate a secure random temp password
const crypto = require('crypto');
const tempPassword = 'Tmp!' + crypto.randomBytes(8).toString('hex') + '@';
```

---

## RBAC Anomaly Detection (AI Layer)

The RBAC Mapping node includes a simple rule-based anomaly check:

```javascript
const suspiciousCombos = [
  { role: 'ENGINEER', department: 'HR' },
  { role: 'FINANCE', department: 'IT' }
];
```

Flagged users receive `requiresManualReview: true` and the Slack notification highlights the anomaly. The workflow continues but the IT admin is alerted.

**Extension:** This can be replaced with a call to a Claude AI node for more sophisticated detection:
- Cross-reference with org chart
- Flag unusual location/role combos
- Detect duplicate accounts

---

## Zero Trust Checklist

- [x] All identities are verified (OAuth2 + webhook secret)
- [x] Least privilege permissions on Graph API app registration
- [x] Secrets stored in Azure Key Vault, never in workflow
- [x] All actions are logged with structured audit events
- [x] Temporary passwords force change on first sign-in
- [x] MFA required flag set per role profile
- [x] Anomaly detection flags suspicious role/department combos
- [x] Error paths do not leak sensitive data in responses
- [x] HTTPS enforced on all HTTP request nodes
- [ ] Webhook protected by IP allowlist or JWT (environment-specific)
- [ ] Managed Identity enabled (Azure-hosted deployments only)
- [ ] Client secret rotation automated via Key Vault
