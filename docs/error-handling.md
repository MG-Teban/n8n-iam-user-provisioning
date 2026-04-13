# Error Handling Strategy

## Design Principles

1. **Fail fast on input errors** — invalid payloads are rejected immediately with a 400 before any API call is made
2. **Fail hard on user creation** — if the core provisioning step fails, stop the workflow and alert
3. **Retry on transient failures** — group assignments retry up to 3 times with backoff
4. **Continue with warnings on non-critical failures** — license and SaaS errors are logged but do not stop provisioning
5. **Never swallow errors silently** — every failure path produces a log entry and a notification

---

## Error Matrix

| Step | Error Type | Strategy | Action |
|------|-----------|----------|--------|
| Input Validation | Missing/invalid fields | **Stop + Reject** | Return HTTP 400 with field name |
| RBAC Mapping | Unknown roleTemplate | **Stop + Reject** | Return HTTP 400 |
| Get Graph Token | Network / auth failure | **Stop** | Return HTTP 500, log error |
| Create User | Graph API error (4xx/5xx) | **Stop + Alert** | Log full error, return 500 |
| Create User | Duplicate user (409) | **Stop + Alert** | Log "user already exists", return 409 |
| Assign Group | Graph API error | **Retry x3 → Flag** | After 3 failures, flag for manual review, continue |
| Assign License | Graph API error | **Warn + Continue** | Log warning, set `licenseAssigned: false`, continue |
| Assign Manager | Manager not found | **Warn + Continue** | Log warning, skip, continue |
| SaaS Provisioning | SCIM error | **Warn + Continue** | Log warning, note in audit log |
| Slack Notification | Webhook failure | **Ignore** | Non-critical, log only |
| SIEM Logging | API failure | **Alert** | Critical — alert ops team separately |

---

## Retry Configuration

### Group Assignment (Node: Assign Group)

```
maxTries: 3
waitBetweenTries: 2000ms (2 seconds)
onError: continueErrorOutput
```

Retry is applied per group item. If all 3 attempts fail for a group, the item flows to the error output of the HTTP node. The `Aggregate Group Results` code node counts failures and sets `requiresManualReview: true`.

### Token Acquisition (Node: Get Graph API Token)

No retry configured at the node level. If the token endpoint fails, the workflow stops and returns a 500. The calling system (HR) is responsible for retry-with-backoff.

---

## Error Response Formats

### Validation Error (400)
```json
{
  "status": "error",
  "message": "Validation failed: missing required field 'email'",
  "code": "PROVISIONING_ERROR",
  "timestamp": "2026-04-13T10:00:00.000Z"
}
```

### User Creation Error (500)
```json
{
  "status": "error",
  "message": "User creation failed: {Graph API error message}",
  "code": "PROVISIONING_ERROR",
  "timestamp": "2026-04-13T10:00:00.000Z"
}
```

### Partial Success (200 with flags)
```json
{
  "status": "success",
  "message": "User provisioned successfully",
  "data": {
    "userId": "abc-123",
    "email": "juan.perez@company.com",
    "groupsAssigned": 2,
    "licenseAssigned": false,
    "requiresManualReview": true,
    "provisionedAt": "2026-04-13T10:00:00.000Z"
  }
}
```

---

## Manual Review Process

When `requiresManualReview: true` is set, the following actions are triggered:

1. Slack notification includes a warning block with the reason
2. SIEM audit event records the flag
3. The IT admin receives instructions to:
   - Verify the role/department combination
   - Manually assign any failed groups
   - Confirm license assignment
   - Approve or revoke access within 24 hours

---

## Monitoring Recommendations

| Metric | Threshold | Alert |
|--------|-----------|-------|
| Workflow execution failures | > 0 in 1h | PagerDuty / Slack |
| User creation failures | > 0 | Immediate Slack alert |
| Group assignment partial failures | > 5% of executions | Slack warning |
| License assignment failures | > 0 in 24h | Daily digest |
| SIEM logging failures | > 0 | Critical — compliance risk |

---

## Testing Error Paths

See `docs/test-cases.md` for specific payloads that trigger each error branch.
