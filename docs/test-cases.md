# Test Cases

All test cases use the webhook endpoint:

```
POST http://your-n8n-instance:5678/webhook/hr/new-user
Content-Type: application/json
```

---

## TC-01: Valid Engineer — Full Provisioning

**Expected result:** HTTP 200, user created, all groups assigned, E3 license assigned

```json
{
  "employeeId": "12345",
  "firstName": "Juan",
  "lastName": "Perez",
  "email": "juan.perez@company.com",
  "jobTitle": "Cloud Engineer",
  "department": "IT",
  "managerEmail": "manager@company.com",
  "location": "Perth",
  "roleTemplate": "ENGINEER"
}
```

**Expected response:**
```json
{
  "status": "success",
  "data": {
    "email": "juan.perez@company.com",
    "groupsAssigned": 3,
    "licenseAssigned": true,
    "requiresManualReview": false
  }
}
```

**Assertions:**
- [ ] HTTP 200
- [ ] `userId` is a valid Entra GUID
- [ ] User appears in `devops-group-id`, `vpn-group-id`, `dev-tools-group-id`
- [ ] E3 license assigned
- [ ] Manager assigned
- [ ] Slack notification received
- [ ] SIEM event logged with `event_type: USER_PROVISIONED`

---

## TC-02: Missing Required Field — Rejected

**Expected result:** HTTP 400, workflow stops at validation

```json
{
  "firstName": "Maria",
  "lastName": "Garcia",
  "department": "HR",
  "roleTemplate": "HR"
}
```

**Expected response:**
```json
{
  "status": "error",
  "message": "Validation failed: missing required field 'email'",
  "code": "PROVISIONING_ERROR"
}
```

**Assertions:**
- [ ] HTTP 400
- [ ] No Graph API call made
- [ ] Error message names the missing field

---

## TC-03: Invalid Email Format — Rejected

**Expected result:** HTTP 400

```json
{
  "employeeId": "99999",
  "firstName": "Carlos",
  "lastName": "Lopez",
  "email": "not-an-email",
  "jobTitle": "HR Analyst",
  "department": "HR",
  "roleTemplate": "HR"
}
```

**Expected response:**
```json
{
  "status": "error",
  "message": "Validation failed: invalid email format 'not-an-email'"
}
```

**Assertions:**
- [ ] HTTP 400
- [ ] No Graph API call made

---

## TC-04: Invalid Role Template — Rejected

**Expected result:** HTTP 400 at RBAC mapping step

```json
{
  "employeeId": "11111",
  "firstName": "Ana",
  "lastName": "Torres",
  "email": "ana.torres@company.com",
  "jobTitle": "Unknown Role",
  "department": "IT",
  "roleTemplate": "SUPERADMIN"
}
```

**Expected response:**
```json
{
  "status": "error",
  "message": "Validation failed: unknown roleTemplate 'SUPERADMIN'. Allowed: ENGINEER, HR, FINANCE, MANAGER, CONTRACTOR"
}
```

**Assertions:**
- [ ] HTTP 400
- [ ] No Graph API call made

---

## TC-05: Suspicious Role/Department Combo — Flagged

**Expected result:** HTTP 200, user provisioned, but `requiresManualReview: true`

```json
{
  "employeeId": "22222",
  "firstName": "Pedro",
  "lastName": "Sanchez",
  "email": "pedro.sanchez@company.com",
  "jobTitle": "Cloud Engineer",
  "department": "HR",
  "roleTemplate": "ENGINEER"
}
```

**Expected response:**
```json
{
  "status": "success",
  "data": {
    "requiresManualReview": true
  }
}
```

**Assertions:**
- [ ] HTTP 200
- [ ] User provisioned successfully
- [ ] `requiresManualReview: true`
- [ ] Slack notification includes warning about anomaly

---

## TC-06: No Manager Email — Skip Manager Assignment

**Expected result:** HTTP 200, user provisioned without manager assignment

```json
{
  "employeeId": "33333",
  "firstName": "Sofia",
  "lastName": "Diaz",
  "email": "sofia.diaz@company.com",
  "jobTitle": "Finance Analyst",
  "department": "Finance",
  "location": "Madrid",
  "roleTemplate": "FINANCE"
}
```

**Assertions:**
- [ ] HTTP 200
- [ ] User provisioned
- [ ] No PUT `/manager/$ref` call made
- [ ] Workflow continues without error

---

## TC-07: Graph API Token Failure (Simulated)

**How to simulate:** Temporarily set an invalid `GRAPH_CLIENT_SECRET` in n8n variables.

**Expected result:** HTTP 500, workflow stops

**Assertions:**
- [ ] HTTP 500
- [ ] Error logged
- [ ] No user created in Entra ID

---

## TC-08: Partial Group Assignment Failure (Simulated)

**How to simulate:** Replace one group ID with a non-existent group ID in `config/role_map.json`.

**Expected result:** HTTP 200, `requiresManualReview: true`, `groupsFailed: 1`

**Assertions:**
- [ ] HTTP 200
- [ ] `groupsAssigned` = total groups - failed groups
- [ ] `groupsFailed` > 0
- [ ] `requiresManualReview: true`
- [ ] Slack notification includes failure count

---

## TC-09: License Assignment Failure (Non-blocking)

**How to simulate:** Set an invalid `licenseSkuId` in the RBAC mapping for one role.

**Expected result:** HTTP 200, `licenseAssigned: false`, workflow continues

**Assertions:**
- [ ] HTTP 200
- [ ] `licenseAssigned: false`
- [ ] User still created and groups assigned
- [ ] Warning in SIEM log

---

## TC-10: Email Normalization

**Purpose:** Verify email is lowercased and trimmed.

```json
{
  "employeeId": "44444",
  "firstName": "ROBERTO",
  "lastName": "MARTINEZ",
  "email": "  ROBERTO.MARTINEZ@COMPANY.COM  ",
  "jobTitle": "Manager",
  "department": "Sales",
  "roleTemplate": "MANAGER"
}
```

**Assertions:**
- [ ] Email stored as `roberto.martinez@company.com`
- [ ] `displayName` = `ROBERTO MARTINEZ`
- [ ] `mailNickname` = `roberto.martinez`

---

## TC-11: Contractor — Minimal License (F1)

```json
{
  "employeeId": "55555",
  "firstName": "Laura",
  "lastName": "Vega",
  "email": "laura.vega@contractor.com",
  "jobTitle": "External Consultant",
  "department": "IT",
  "roleTemplate": "CONTRACTOR"
}
```

**Assertions:**
- [ ] HTTP 200
- [ ] Only `contractors-group-id` assigned (1 group)
- [ ] F1 license (SKU `50f60901-...`) assigned
- [ ] No manager assignment attempted

---

## Running Tests with curl

```bash
# TC-01: Valid Engineer
curl -X POST http://localhost:5678/webhook/hr/new-user \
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

# TC-02: Missing email
curl -X POST http://localhost:5678/webhook/hr/new-user \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Maria",
    "lastName": "Garcia",
    "department": "HR",
    "roleTemplate": "HR"
  }'

# TC-04: Invalid role
curl -X POST http://localhost:5678/webhook/hr/new-user \
  -H "Content-Type: application/json" \
  -d '{
    "employeeId": "11111",
    "firstName": "Ana",
    "lastName": "Torres",
    "email": "ana.torres@company.com",
    "jobTitle": "Unknown Role",
    "department": "IT",
    "roleTemplate": "SUPERADMIN"
  }'
```
