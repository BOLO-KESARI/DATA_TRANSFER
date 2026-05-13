# API Specification
# Employee Performance & Development Management Platform
# ACME Inc. | OpenAPI 3.0 Style | Version 1.0

Base URL: `https://api.acme-hrms.com/api/v1`  
Auth Header: `Authorization: Bearer <JWT_access_token>`  
Content-Type: `application/json`

---

## Global Response Schemas

### Success (List)
```json
{
  "data": [...],
  "total": 150,
  "page": 1,
  "page_size": 20,
  "total_pages": 8
}
```

### Error
```json
{
  "error": "Human-readable error message",
  "code": "ERROR_CODE",
  "details": [{"field": "email", "msg": "Invalid email format"}]
}
```

### Status Codes

| Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 204 | No Content (DELETE) |
| 400 | Validation Error |
| 401 | Unauthorized |
| 403 | Forbidden (RBAC) |
| 404 | Not Found |
| 409 | Conflict (duplicate) |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

---

## 1. Authentication

### POST /auth/login
**Description**: Authenticate user, receive JWT tokens.  
**Auth Required**: No  

**Request Body:**
```json
{
  "email": "user@acme.com",
  "password": "SecurePass@123"
}
```

**Validation:**
- `email`: required, valid email format
- `password`: required, min 1 char

**Response 200:**
```json
{
  "access_token": "eyJhbGci...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "user": {
    "id": "uuid",
    "email": "user@acme.com",
    "role": "manager",
    "employee_id": "ACME-20260101-0001"
  }
}
```
*Refresh token set as HttpOnly cookie: `refresh_token`*

**Error Responses:**
- `401`: `{"error": "Invalid email or password", "code": "INVALID_CREDENTIALS"}`
- `429`: `{"error": "Account locked. Try again in 15 minutes.", "code": "ACCOUNT_LOCKED"}`

---

### POST /auth/refresh
**Description**: Exchange refresh token for new access token.  
**Auth Required**: No (refresh token in HttpOnly cookie)

**Response 200:** Same as login `access_token` object  
**Error 401:** `{"error": "Refresh token expired", "code": "REFRESH_TOKEN_EXPIRED"}`

---

### POST /auth/logout
**Description**: Invalidate refresh token.  
**Auth Required**: Yes

**Response 204:** No content  

---

### POST /auth/forgot-password
**Description**: Send OTP to registered email.  
**Auth Required**: No

**Request:**
```json
{"email": "user@acme.com"}
```

**Response 200:** `{"message": "OTP sent to registered email if account exists"}`  
*(Always returns 200 to prevent email enumeration)*

---

### POST /auth/reset-password
**Description**: Reset password using OTP.  
**Auth Required**: No

**Request:**
```json
{
  "email": "user@acme.com",
  "otp": "482910",
  "new_password": "NewSecure@123"
}
```

**Validation:**
- `otp`: required, 6-digit numeric, not expired (15 min TTL)
- `new_password`: min 8 chars, uppercase, lowercase, digit, special char

**Response 200:** `{"message": "Password reset successful"}`  
**Error 400:** `{"error": "Invalid or expired OTP", "code": "INVALID_OTP"}`

---

### GET /auth/me
**Description**: Get current authenticated user info.  
**Auth Required**: Yes

**Response 200:**
```json
{
  "id": "uuid",
  "email": "user@acme.com",
  "role": "manager",
  "employee_id": "ACME-20260101-0001",
  "last_login_at": "2026-05-13T10:00:00Z"
}
```

---

## 2. Employees

### POST /employees
**Roles**: Admin, HR Manager  
**Description**: Create new employee profile.

**Request:**
```json
{
  "first_name": "Sarah",
  "last_name": "Johnson",
  "email": "sarah.johnson@acme.com",
  "job_title": "Senior Software Engineer",
  "department_id": "uuid",
  "career_level": "senior",
  "hire_date": "2026-01-15",
  "manager_id": "ACME-20250101-0010"
}
```

**Validation:**
- `first_name`, `last_name`: required, 2-50 chars
- `email`: required, valid, unique
- `department_id`: must be valid active department UUID
- `career_level`: enum: junior|mid|senior|staff|principal|director|vp|c_level
- `hire_date`: required, not future
- `manager_id`: optional, must be active employee, cannot self-reference

**Response 201:**
```json
{
  "id": "ACME-20260115-0001",
  "first_name": "Sarah",
  "last_name": "Johnson",
  "email": "sarah.johnson@acme.com",
  "job_title": "Senior Software Engineer",
  "department": {"id": "uuid", "name": "Engineering"},
  "career_level": "senior",
  "hire_date": "2026-01-15",
  "employment_status": "active",
  "created_at": "2026-05-13T10:00:00Z"
}
```

---

### GET /employees
**Roles**: Admin, HR Manager (all); Manager (team only); Employee (self only)  
**Description**: List employees with filtering and pagination.

**Query Parameters:**
| Param | Type | Description |
|---|---|---|
| `q` | string | Search by name or email (fuzzy) |
| `department_id` | UUID | Filter by department |
| `career_level` | string | Filter by career level |
| `employment_status` | string | active\|inactive (default: active) |
| `manager_id` | string | Filter by manager's employee ID |
| `promotion_tier` | string | High\|Medium\|Low |
| `page` | int | Default: 1 |
| `page_size` | int | Default: 20, max: 100 |
| `sort_by` | string | first_name\|hire_date\|created_at |
| `sort_order` | string | asc\|desc |

**Response 200:** Paginated list of employee objects.

---

### GET /employees/{id}
**Roles**: Admin, HR Manager (any); Manager (team); Employee (self)  
**Description**: Get employee profile by ID.

**Response 200:**
```json
{
  "id": "ACME-20260115-0001",
  "first_name": "Sarah",
  "last_name": "Johnson",
  "email": "sarah.johnson@acme.com",
  "job_title": "Senior Software Engineer",
  "department": {"id": "uuid", "name": "Engineering", "code": "ENG"},
  "career_level": "senior",
  "manager": {"id": "ACME-20250101-0010", "full_name": "Rahul Sharma"},
  "hire_date": "2026-01-15",
  "employment_status": "active",
  "direct_reports_count": 0,
  "created_at": "2026-05-13T10:00:00Z",
  "updated_at": "2026-05-13T10:00:00Z"
}
```
**Error 404:** `{"error": "Employee not found", "code": "EMPLOYEE_NOT_FOUND"}`

---

### PUT /employees/{id}
**Roles**: Admin, HR Manager  
**Description**: Update employee profile.

**Request:** Same fields as POST (all optional).  
**Response 200:** Updated employee object.  
**Error 409:** On duplicate email.

---

### DELETE /employees/{id}
**Roles**: Admin, HR Manager  
**Description**: Soft-delete (deactivate) employee. Sets `employment_status = inactive`.

**Response 204:** No content.  
**Error 400:** If employee has active direct reports.

---

### GET /employees/{id}/direct-reports
**Roles**: Admin, HR Manager, Manager (own reports only)

**Response 200:** List of direct report employee objects.

---

## 3. Departments

### POST /departments
**Roles**: Admin  
**Request:** `{"name": "Engineering", "code": "ENG", "parent_id": null}`  
**Response 201:** Department object.

### GET /departments
**Roles**: All authenticated  
**Query**: `?include_inactive=false`  
**Response 200:** Tree-structured list of departments.

### PUT /departments/{id}
**Roles**: Admin  
**Response 200:** Updated department.

---

## 4. Performance Cycles

### POST /performance/cycles
**Roles**: HR Manager, Admin  
**Request:**
```json
{
  "name": "Q2 2026 Review",
  "cycle_type": "quarterly",
  "open_date": "2026-04-01",
  "close_date": "2026-04-30",
  "description": "Q2 FY26 quarterly performance review"
}
```
**Validation:** `close_date > open_date`; no overlapping open cycle of same type.  
**Response 201:** Cycle object.

### GET /performance/cycles
**Roles**: All authenticated  
**Query**: `?status=open&cycle_type=quarterly`  
**Response 200:** Paginated list of cycles.

### PUT /performance/cycles/{id}
**Roles**: HR Manager, Admin  
**Note**: Cannot edit a closed cycle.

### POST /performance/cycles/{id}/open
**Roles**: HR Manager  
**Description**: Transition cycle status from draft → open. Sends email notifications.

### POST /performance/cycles/{id}/close
**Roles**: HR Manager  
**Description**: Close cycle. No more submissions accepted.

---

## 5. Goals

### POST /performance/goals
**Roles**: Employee (own), Manager (team), HR Manager (any)  
**Request:**
```json
{
  "employee_id": "ACME-20260115-0001",
  "cycle_id": "uuid",
  "title": "Deliver Q2 API redesign",
  "description": "Complete and ship the API v2 redesign by June 30",
  "category": "Technical Delivery",
  "weight": 40,
  "target_date": "2026-06-30"
}
```
**Validation:** Sum of all weights for employee in cycle must equal 100.  
**Response 201:** Goal object.

### GET /performance/goals
**Roles**: Scoped by role  
**Query**: `?employee_id=&cycle_id=&status=`  
**Response 200:** Paginated goals list.

### PUT /performance/goals/{id}
**Description**: Update goal. Cannot edit after cycle closes.

### DELETE /performance/goals/{id}
**Description**: Soft-delete goal. Revalidates remaining weight sum.

---

## 6. Reviews

### POST /performance/reviews
**Description**: Create or initialize a review record for an employee in a cycle.  
**Roles**: HR Manager, Admin  
**Note**: Review records are typically auto-created when cycle opens.

### GET /performance/reviews
**Query**: `?cycle_id=&employee_id=&status=`  
**Roles**: Scoped (HR sees all; Manager sees team; Employee sees self).

### PUT /performance/reviews/{id}/self-assessment
**Roles**: Employee (own only)  
**Description**: Submit or update self-assessment.
```json
{
  "self_rating": 4,
  "self_assessment_text": "I delivered all Q2 goals ahead of schedule..."
}
```
**Validation:** Cycle must be open; rating 1-5; text min 50 chars.  
**Note**: Once submitted (`status = self_assessment_submitted`), employee cannot edit.

### PUT /performance/reviews/{id}/manager-assessment
**Roles**: Manager (direct reports only), HR Manager  
**Description**: Submit manager rating and feedback.
```json
{
  "manager_rating": 4,
  "manager_feedback_text": "Sarah delivered excellent results this quarter..."
}
```
**Validation:** Self-assessment must be in `submitted` status; feedback min 50 chars.

### POST /performance/reviews/{id}/share
**Roles**: Manager, HR Manager  
**Description**: Share review with employee (visibility flag). Sends notification.

### POST /performance/reviews/{id}/acknowledge
**Roles**: Employee  
**Description**: Employee acknowledges reading shared review.

### GET /performance/reviews/history/{employee_id}
**Description**: Full review history sorted by cycle date desc.  
**Roles**: Scoped by role.

---

## 7. Competencies

### POST /competencies
**Roles**: HR Manager, Admin  
**Request:**
```json
{
  "name": "Python Engineering",
  "category": "technical",
  "description": "Proficiency in Python development...",
  "level_descriptors": {
    "1": "Awareness of Python syntax",
    "2": "Can write basic scripts",
    "3": "Develops production-grade services",
    "4": "Architects complex systems in Python",
    "5": "Expert; mentors teams; OSS contributor"
  }
}
```

### GET /competencies
**Query**: `?category=technical&is_active=true`  
**Response 200:** List of competencies with level descriptors.

### PUT /competencies/{id}
**Roles**: HR Manager, Admin

### POST /competencies/requirements
**Roles**: HR Manager, Admin  
**Description**: Set required competency level for a career level.
```json
{
  "competency_id": "uuid",
  "career_level": "senior",
  "required_level": 3
}
```

### GET /competencies/requirements
**Query**: `?career_level=senior`

### POST /competencies/assessments
**Roles**: Manager, HR Manager  
**Description**: Record employee current competency level.
```json
{
  "employee_id": "ACME-20260115-0001",
  "competency_id": "uuid",
  "current_level": 2,
  "notes": "Shows solid working knowledge but needs more production experience"
}
```
**Response 200:** Assessment with computed `gap` field.

### GET /competencies/gap-analysis/{employee_id}
**Description**: Full gap analysis for one employee.  
**Response:**
```json
{
  "employee_id": "ACME-20260115-0001",
  "career_level": "senior",
  "gaps": [
    {
      "competency": "Python Engineering",
      "required_level": 3,
      "current_level": 2,
      "gap": 1,
      "is_critical": false
    },
    {
      "competency": "System Design",
      "required_level": 4,
      "current_level": 2,
      "gap": 2,
      "is_critical": true
    }
  ],
  "critical_gap_count": 1
}
```

### GET /competencies/skill-matrix
**Roles**: HR Manager, Admin  
**Query**: `?department_id=`  
**Description**: Org/dept skill matrix (all employees × competencies).

---

## 8. Individual Development Plans (IDPs)

### POST /development/idps
**Roles**: Employee (own), Manager (team)  
**Request:**
```json
{
  "employee_id": "ACME-20260115-0001",
  "title": "Sarah's FY26 Development Plan",
  "description": "Focus on system design and leadership skills",
  "start_date": "2026-01-01",
  "target_date": "2026-12-31"
}
```

### GET /development/idps
**Query**: `?employee_id=&status=active`

### GET /development/idps/{id}
**Response 200:** IDP with all items and progress percentage.

### PUT /development/idps/{id}
**Description**: Update IDP (title, dates, description). Status-conditional.

### POST /development/idps/{id}/submit
**Roles**: Employee  
**Description**: Submit IDP to manager for approval.

### POST /development/idps/{id}/approve
**Roles**: Manager (direct report's IDP)  
**Description**: Approve IDP → sets status to `active`. Notifies employee.

### POST /development/idp-items
**Roles**: Employee, Manager  
**Request:**
```json
{
  "idp_id": "uuid",
  "title": "Complete System Design course",
  "description": "Finish Grokking the System Design Interview",
  "target_competency_id": "uuid",
  "target_date": "2026-06-30",
  "resources": "https://educative.io/course/grokking-the-system-design-interview"
}
```

### PUT /development/idp-items/{id}
**Description**: Update item or mark as complete.

### PUT /development/idp-items/{id}/complete
**Roles**: Employee  
**Description**: Mark item as completed. Updates IDP progress %.

---

## 9. Training Records

### POST /training/records
**Roles**: HR Manager, Manager  
**Request:**
```json
{
  "employee_id": "ACME-20260115-0001",
  "training_name": "AWS Solutions Architect - Associate",
  "training_type": "online",
  "provider": "AWS Training",
  "completion_date": "2026-04-15",
  "duration_hours": 40.0,
  "description": "AWS SAA-C03 certification preparation"
}
```
**Response 201:** Training record object.

### GET /training/records
**Query**: `?employee_id=&training_type=&from_date=&to_date=&page=1&page_size=20`

### PUT /training/records/{id}
**Roles**: HR Manager

### DELETE /training/records/{id}
**Roles**: HR Manager

### POST /training/certifications
**Roles**: HR Manager, Manager  
**Request:**
```json
{
  "employee_id": "ACME-20260115-0001",
  "name": "AWS Solutions Architect – Associate",
  "issuing_organization": "Amazon Web Services",
  "credential_id": "AWS-SAA-12345",
  "issue_date": "2026-04-15",
  "expiry_date": "2029-04-15",
  "is_renewable": true
}
```

### GET /training/certifications
**Query**: `?employee_id=&expiring_within_days=30`

---

## 10. Analytics

### GET /analytics/dashboard/summary
**Roles**: Admin, HR Manager (org); Manager (team)  
**Query**: `?scope=org|department|team&scope_id=<uuid>`  
**Response:**
```json
{
  "total_employees": 350,
  "review_completion_rate": 78.5,
  "avg_performance_rating": 3.6,
  "idp_active_count": 280,
  "idp_completion_rate": 62.0,
  "training_completions_this_quarter": 120,
  "employees_at_risk": 12,
  "high_promotion_readiness": 28,
  "computed_at": "2026-05-13T10:00:00Z"
}
```

### GET /analytics/performance-distribution
**Query**: `?cycle_id=&department_id=`  
**Response:**
```json
{
  "distribution": [
    {"rating": 1, "count": 5, "percentage": 1.4},
    {"rating": 2, "count": 20, "percentage": 5.7},
    {"rating": 3, "count": 150, "percentage": 42.9},
    {"rating": 4, "count": 140, "percentage": 40.0},
    {"rating": 5, "count": 35, "percentage": 10.0}
  ],
  "avg_rating": 3.53,
  "total_reviewed": 350
}
```

### GET /analytics/skill-gaps
**Query**: `?department_id=&competency_category=technical`  
**Response:** Array of competency gap summaries with employee counts.

### GET /analytics/attrition-risk
**Roles**: HR Manager, Admin  
**Query**: `?department_id=&risk_level=High|Medium|Low`  
**Response:**
```json
{
  "data": [
    {
      "employee_id": "ACME-20260115-0001",
      "full_name": "Sarah Johnson",
      "risk_level": "High",
      "risk_factors": ["2 consecutive rating declines", "No active IDP", "0 training this year"],
      "last_rating": 2.8,
      "trend": "declining"
    }
  ],
  "total": 12
}
```

### GET /analytics/promotion-readiness
**Roles**: HR Manager, Admin, Manager (own team)  
**Query**: `?department_id=&tier=High|Medium|Low`  
**Response:**
```json
{
  "data": [
    {
      "employee_id": "ACME-20250601-0023",
      "full_name": "Alex Chen",
      "current_level": "mid",
      "next_level": "senior",
      "promotion_readiness_score": 82.5,
      "tier": "High",
      "breakdown": {
        "performance_trend": 38.0,
        "competency_gap_closure": 24.0,
        "idp_completion": 14.0,
        "time_in_role": 6.5
      }
    }
  ],
  "total": 28
}
```

### GET /analytics/reports/export
**Roles**: HR Manager, Admin  
**Query**: `?report_type=performance|skill_gap|attrition|promotion&format=csv&department_id=`  
**Response**: `Content-Type: text/csv` with `Content-Disposition: attachment`

---

## 11. Notifications

### GET /notifications
**Auth**: Any authenticated user  
**Query**: `?is_read=false&page=1&page_size=20`  
**Response:** Paginated notification list.

### PUT /notifications/{id}/read
**Description**: Mark notification as read.  
**Response 200:** `{"is_read": true, "read_at": "2026-05-13T10:00:00Z"}`

### PUT /notifications/read-all
**Description**: Mark all user notifications as read.  
**Response 200:** `{"updated_count": 5}`

### GET /notifications/unread-count
**Response:** `{"count": 3}`

---

## Rate Limiting

| Endpoint | Limit |
|---|---|
| `POST /auth/login` | 10 requests/minute per IP |
| `POST /auth/forgot-password` | 3 requests/15 min per IP |
| All other endpoints | 100 requests/minute per user |
| Analytics export | 5 requests/minute per user |
