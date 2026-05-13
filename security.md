# Security Architecture Document
# Employee Performance & Development Management Platform
# ACME Inc. | Version 1.0 | 2026-05-13

---

## 1. Authentication Strategy

### Mechanism: JWT-based Stateless Authentication

| Component | Details |
|---|---|
| Algorithm | HS256 (HMAC-SHA256) |
| Access Token TTL | 60 minutes |
| Refresh Token TTL | 7 days |
| Refresh Token Storage | HttpOnly, Secure, SameSite=Strict cookie |
| Access Token Storage | JavaScript memory only (not localStorage) |
| Secret Storage | AWS Secrets Manager |
| Rotation | JWT secret rotated annually; refresh tokens rotate on each use |

### Token Payload (Access Token Claims)

```json
{
  "sub": "user-uuid",
  "email": "user@acme.com",
  "role": "manager",
  "employee_id": "ACME-20260115-0001",
  "iat": 1715000000,
  "exp": 1715003600,
  "jti": "unique-token-id"
}
```

### Password Security

| Requirement | Implementation |
|---|---|
| Hashing algorithm | bcrypt |
| Work factor | 12 (recalibrated if < 250ms) |
| Minimum password | 8 chars, uppercase + lowercase + digit + special char |
| Max password | 128 chars |
| Password history | Last 5 passwords stored (hashed); cannot reuse |
| Breach detection | Reserved for Phase 2 (HaveIBeenPwned integration) |

### Account Lockout Policy

| Event | Threshold | Action |
|---|---|---|
| Failed login attempts | 5 consecutive | Lock for 15 minutes |
| Locked account access attempt | Any | Return 429, `retry_after: 900s` |
| Unlock mechanism | Automatic after 15 min OR admin unlock |
| Lockout log | All lockout events written to audit_logs |

---

## 2. Authorization Model — RBAC

### Role Definitions

| Role | Description | Scope |
|---|---|---|
| `admin` | Full system access; manages users, roles, departments | Organization-wide |
| `hr_manager` | HR operations; performance cycles, org-wide reports | Organization-wide |
| `manager` | Team management; reviews, IDPs, training for direct reports | Team (reporting hierarchy) |
| `employee` | Self-service; own profile, goals, reviews, IDP | Self only |

### RBAC Permission Matrix

| Resource | admin | hr_manager | manager | employee |
|---|---|---|---|---|
| **Users** | CRUD | R | — | Self-R |
| **Employees** | CRUD | CRUD | R (team) | Self-R |
| **Departments** | CRUD | R | R | R |
| **Performance Cycles** | CRUD | CRUD | R | R |
| **Goals** | CRUD | CRUD | CRU (team) | Self-CRU |
| **Reviews** | CRUD | CRUD | CRU (team) | Self-CRU |
| **Competency Framework** | CRUD | CRUD | R | R |
| **Competency Assessments** | CRUD | CRUD | CRU (team) | Self-R |
| **IDPs** | CRUD | R | CRUD (team) | Self-CRU |
| **Training Records** | CRUD | CRUD | CR (team) | Self-R |
| **Certifications** | CRUD | CRUD | CR (team) | Self-R |
| **Analytics: Org** | R | R | — | — |
| **Analytics: Team** | R | R | R (own team) | — |
| **Analytics: Self** | R | R | R | R |
| **Audit Logs** | R | — | — | — |
| **Notifications** | CRUD | CRUD | R | R |

### Backend RBAC Enforcement

```python
# app/api/deps.py
from fastapi import Depends, HTTPException, status
from app.core.security import verify_token

def require_roles(*roles: str):
    def dependency(current_user=Depends(get_current_user)):
        if current_user.role not in roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permissions"
            )
        return current_user
    return dependency

# Usage in route:
@router.get("/employees")
async def list_employees(
    user=Depends(require_roles("admin", "hr_manager", "manager"))
):
    ...
```

### Scope Enforcement (Team Boundary)

Managers must only access data within their reporting hierarchy:

```python
# services/employee_service.py
def get_accessible_employee_ids(db, requesting_user) -> list[str]:
    if requesting_user.role in ['admin', 'hr_manager']:
        return None  # all
    if requesting_user.role == 'manager':
        return get_all_subordinate_ids(db, requesting_user.employee_id)
    return [requesting_user.employee_id]  # employee: self only
```

---

## 3. OWASP Top 10 Protections

| OWASP Risk | Mitigation |
|---|---|
| A01 Broken Access Control | RBAC enforced on every endpoint; scope filtering; no IDOR via UUID primary keys |
| A02 Cryptographic Failures | TLS 1.2+ in transit; AES-256 at rest; bcrypt for passwords; JWT HS256 |
| A03 Injection | Parameterized queries via SQLAlchemy ORM; Pydantic input validation; no raw SQL string concat |
| A04 Insecure Design | Threat modeled in design phase; least privilege roles; secure defaults |
| A05 Security Misconfiguration | No default credentials; all secrets in Secrets Manager; security headers via CloudFront |
| A06 Vulnerable Components | Automated dependency scanning (Dependabot); monthly patch cadence |
| A07 Auth Failures | Account lockout; JWT expiry; refresh token rotation; secure cookie flags |
| A08 Software & Data Integrity | Signed Lambda deployments; SHA-256 zip verification; GitHub branch protection |
| A09 Logging & Monitoring | Audit logs for all writes; CloudWatch alarms; 90-day log retention |
| A10 SSRF | No outbound URL fetching from user input; email/notification uses allowlisted SMTP only |

---

## 4. API Security

### Security Headers (via CloudFront Response Headers Policy)

```
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Content-Security-Policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```

### CORS Configuration

```python
# app/main.py
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,  # From env var; never '*'
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type"],
)
```

### Rate Limiting

| Endpoint | Limit | Window |
|---|---|---|
| `POST /auth/login` | 10 requests | per minute per IP |
| `POST /auth/forgot-password` | 3 requests | per 15 minutes per IP |
| All other endpoints | 100 requests | per minute per authenticated user |
| Analytics export | 5 requests | per minute per user |

Implemented via API Gateway Usage Plans + Lambda-level token bucket per user.

### Input Validation

- All request bodies validated via **Pydantic v2** schemas before business logic
- String fields sanitized: strip whitespace, limit length, reject control characters
- UUID fields validated as valid UUID v4
- Date fields validated as valid ISO 8601 dates
- Enum fields validated against defined enumeration values
- SQL injection impossible via SQLAlchemy ORM (parameterized queries)
- XSS in stored text fields: output encoding applied in frontend (React escapes by default)

---

## 5. Encryption Strategy

| Data Type | At Rest | In Transit |
|---|---|---|
| Database (Aurora) | AES-256 via AWS KMS | TLS 1.2+ via RDS Proxy |
| S3 (frontend assets) | AES-256 (SSE-S3) | TLS via CloudFront |
| JWT Secret | Stored in Secrets Manager (encrypted via KMS) | Never transmitted in response |
| Passwords | bcrypt hash stored; plaintext never persisted | TLS in transit |
| Audit Logs | Aurora encryption (AES-256) | TLS |
| Lambda environment vars | AWS-managed encryption | N/A |

---

## 6. Audit Logging

### What Is Logged

All `create`, `update`, `delete`, `login`, `logout`, `failed_login` events.

### Audit Log Record

```json
{
  "id": 1001,
  "user_id": "uuid",
  "action": "update",
  "entity_type": "employee",
  "entity_id": "ACME-20260115-0001",
  "old_values": {"career_level": "mid"},
  "new_values": {"career_level": "senior"},
  "ip_address": "203.0.113.42",
  "correlation_id": "uuid",
  "created_at": "2026-05-13T10:00:00Z"
}
```

### Audit Log Rules

- Append-only table (`INSERT` only; `UPDATE`/`DELETE` blocked via PostgreSQL rules)
- PII fields (email, name) are included but logs are access-controlled (Admin only in UI)
- Logs retained for 90 days in Aurora; archived to S3 for 7 years (compliance)
- Written asynchronously (FastAPI `BackgroundTask`) to avoid latency impact

---

## 7. Secret Management

| Secret | Storage | Rotation |
|---|---|---|
| JWT signing secret | AWS Secrets Manager | Annual (manual trigger) |
| DB credentials (Aurora) | AWS Secrets Manager | Quarterly (automated) |
| SendGrid API key | AWS Secrets Manager | On revocation |
| Lambda accesses secrets via | IAM role + `boto3 get_secret_value` | At cold start only; cached in memory |

```python
# app/core/config.py
import boto3, json

def get_secret(secret_name: str) -> dict:
    client = boto3.client('secretsmanager', region_name=settings.AWS_REGION)
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])
```

---

## 8. Threat Model

| Threat | Vector | Likelihood | Impact | Control |
|---|---|---|---|---|
| Credential stuffing | Login brute force | High | High | Lockout after 5 fails; CAPTCHA (Phase 2) |
| JWT token theft | XSS / network | Medium | Critical | Memory-only storage; HttpOnly refresh cookie; TLS |
| Privilege escalation | API role bypass | Low | Critical | Server-side RBAC; token claims not trusted without re-validation |
| SQL injection | Malformed API input | Low | Critical | ORM + Pydantic validation |
| IDOR | Guessing entity IDs | Medium | High | UUID primary keys; scope enforcement per user |
| Insider threat | HR Manager data abuse | Medium | High | Audit logging; role separation; legal controls |
| Data exfiltration via export | CSV mass download | Medium | High | Rate limited; scoped to role; audit logged |
| Lambda cold start injection | Malicious env vars | Low | Critical | IAM policies restrict env mutation; Secrets Manager |
| DB connection leak | Unhandled exception | Low | Medium | RDS Proxy; connection pooling; timeout settings |

---

## 9. Infrastructure Security

### VPC & Network

- Lambda functions deployed inside VPC (private subnets)
- Aurora accessible only from Lambda security group (no public endpoint)
- RDS Proxy handles connection pooling; not publicly accessible
- NAT Gateway for Lambda outbound (email delivery, Secrets Manager)
- CloudFront WAF (optional Phase 2): rate limiting, geo-blocking, bot mitigation

### IAM Least Privilege

```
Lambda Execution Role Policy:
  - secretsmanager:GetSecretValue (specific ARN only)
  - rds-db:connect (RDS Proxy endpoint)
  - logs:CreateLogGroup, logs:CreateLogStream, logs:PutLogEvents
  - NO: s3:*, ec2:*, iam:*
```

### S3 Bucket Policy

- Frontend S3 bucket: private; accessible only via CloudFront OAC (Origin Access Control)
- No public access allowed at bucket level
- Versioning enabled for rollback capability

---

## 10. Security Testing Requirements

| Test Type | Frequency | Tool / Method |
|---|---|---|
| SAST (Static Analysis) | Every PR | Bandit (Python), ESLint security rules |
| Dependency Scan | Daily | GitHub Dependabot |
| DAST (Dynamic) | Quarterly | OWASP ZAP |
| Penetration Test | Annual | Third-party security firm |
| Secret Scan | Every commit | Trufflehog / GitHub secret scanning |
| Auth Flow Testing | Every release | Automated Postman collection |
