# Software Requirements Specification (SRS)
# Employee Performance & Development Management Platform
# ACME Inc. | IEEE Std 830-1998 Compliant | Version 1.0 | 2026-05-13

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Overall Description](#2-overall-description)
3. [Specific Functional Requirements](#3-specific-functional-requirements)
4. [Non-Functional Requirements](#4-non-functional-requirements)
5. [System Constraints](#5-system-constraints)
6. [Acceptance Criteria](#6-acceptance-criteria)
7. [Appendix — Definitions & Acronyms](#7-appendix--definitions--acronyms)

---

## 1. Introduction

### 1.1 Purpose

This Software Requirements Specification (SRS) document describes the functional and non-functional requirements for the **Employee Performance & Development Management Platform** (hereafter "the System") for ACME Inc. This document is intended for use by software architects, developers, QA engineers, project managers, and business stakeholders.

### 1.2 Scope

The System is a web-based, cloud-hosted SaaS platform that enables:
- Centralized employee performance tracking and review management
- Competency and skill gap analysis
- Individual development plan (IDP) management
- Training record and certification management
- Analytics and reporting for HR and leadership stakeholders

The System is accessible via modern web browsers on desktop, tablet, and mobile devices.

### 1.3 System Context

```
External Actors:
  ┌───────────────┐   ┌────────────────┐   ┌─────────────────┐
  │  Employees    │   │   Managers     │   │   HR Managers   │
  └───────┬───────┘   └───────┬────────┘   └────────┬────────┘
          │                   │                      │
          └───────────────────▼──────────────────────┘
                    ┌─────────────────────────┐
                    │  ACME HRMS Platform     │
                    │  (Web Browser / SPA)    │
                    └───────────┬─────────────┘
                                │
                    ┌───────────▼─────────────┐
                    │     REST API / Lambda   │
                    └───────────┬─────────────┘
                                │
                    ┌───────────▼─────────────┐
                    │   Aurora PostgreSQL      │
                    └─────────────────────────┘
```

### 1.4 Definitions

See [Section 7](#7-appendix--definitions--acronyms) for full glossary.

---

## 2. Overall Description

### 2.1 Product Perspective

The System operates as a standalone SaaS platform. In Phase 2, it will integrate with:
- AWS Cognito / SAML for SSO
- Email service (SendGrid) for notifications
- Potential Workday integration (Phase 3)

### 2.2 User Classes and Characteristics

| User Class | Description | Technical Proficiency |
|---|---|---|
| **System Admin** | Manages platform configuration, user provisioning, role assignments | High |
| **HR Manager** | Manages performance cycles, views org-level reports, manages competency frameworks | Medium |
| **Manager** | Conducts reviews for direct reports, approves development plans, views team analytics | Medium |
| **Employee** | Completes self-assessments, sets goals, manages development plan, views own data | Low-Medium |

### 2.3 Operating Environment

- **Client**: Modern web browsers (Chrome 120+, Firefox 120+, Safari 17+, Edge 120+)
- **Devices**: Desktop (primary), Tablet, Mobile (responsive)
- **Server**: AWS Lambda (Python 3.11 / FastAPI)
- **Database**: AWS Aurora PostgreSQL 15 (Serverless v2)
- **CDN**: AWS CloudFront
- **Authentication**: JWT Bearer tokens

### 2.4 Design and Implementation Constraints

| ID | Constraint |
|---|---|
| CON-01 | All APIs must follow REST architectural style |
| CON-02 | All API communication must use HTTPS (TLS 1.2 minimum) |
| CON-03 | All passwords must be hashed using bcrypt (work factor ≥ 12) |
| CON-04 | JWT tokens must expire within 60 minutes |
| CON-05 | Database must support ACID transactions |
| CON-06 | System must be deployable on AWS using Terraform |
| CON-07 | Frontend must be a Single Page Application (SPA) |
| CON-08 | All data at rest must be encrypted (AES-256) |
| CON-09 | Audit logs must be immutable and retained for 90 days |
| CON-10 | PII data must not appear in application logs |

---

## 3. Specific Functional Requirements

### 3.1 Authentication & Authorization Module

**FR-AUTH-001**: The System shall allow users to authenticate using email and password.  
**FR-AUTH-002**: The System shall issue a signed JWT access token (60-minute expiry) upon successful authentication.  
**FR-AUTH-003**: The System shall issue a refresh token (7-day expiry) stored as an HttpOnly cookie.  
**FR-AUTH-004**: The System shall support password reset via email OTP (one-time password), valid for 15 minutes.  
**FR-AUTH-005**: The System shall lock an account after 5 consecutive failed login attempts for 15 minutes.  
**FR-AUTH-006**: The System shall enforce RBAC with four roles: Admin, HR Manager, Manager, Employee.  
**FR-AUTH-007**: The System shall validate role permissions on every API request at the middleware level.  
**FR-AUTH-008**: The System shall log all authentication events (login, logout, failed attempts, password reset) to the audit log.  
**FR-AUTH-009**: The System shall invalidate all active sessions on password change.  
**FR-AUTH-010**: The System shall support first-time login forced password change.

### 3.2 Employee Management Module

**FR-EMP-001**: The System shall maintain a profile for each employee containing: ID, first name, last name, email, job title, department, career level, hire date, manager, and employment status.  
**FR-EMP-002**: The System shall support departmental hierarchy up to 6 levels deep.  
**FR-EMP-003**: The System shall maintain manager-employee reporting relationships (one manager per employee, one employee may manage multiple).  
**FR-EMP-004**: The System shall support career level classification: Junior, Mid, Senior, Staff, Principal, Director, VP, C-Level.  
**FR-EMP-005**: The System shall allow Admins and HR Managers to create, update, and deactivate employee profiles.  
**FR-EMP-006**: The System shall soft-delete employee records (set status = 'inactive') upon departure.  
**FR-EMP-007**: The System shall support search and filtering of employees by name, department, career level, and manager.  
**FR-EMP-008**: The System shall maintain a full change history for employee profile updates (audit trail).

### 3.3 Performance Management Module

**FR-PERF-001**: The System shall support creation of performance review cycles (type: quarterly | annual) with defined open/close dates.  
**FR-PERF-002**: The System shall allow employees to complete self-assessments within an active review cycle.  
**FR-PERF-003**: The System shall allow managers to submit manager assessments for each direct report within an active cycle.  
**FR-PERF-004**: The System shall enforce sequential submission: self-assessment → manager assessment (manager cannot submit before employee self-assessment is locked).  
**FR-PERF-005**: The System shall support a performance rating scale: 1 (Needs Improvement), 2 (Meets Some Expectations), 3 (Meets Expectations), 4 (Exceeds Expectations), 5 (Outstanding).  
**FR-PERF-006**: The System shall support goal setting per employee with: title, description, category, target date, weight (%), and status (Not Started, In Progress, Completed, Cancelled).  
**FR-PERF-007**: The System shall enforce goal weights sum to 100% per employee per review cycle.  
**FR-PERF-008**: The System shall maintain a performance history log for each employee across all completed review cycles.  
**FR-PERF-009**: The System shall send automated email notifications at review cycle open, 7 days before close, and on manager submission.  
**FR-PERF-010**: The System shall allow HR Managers to view review completion status across all employees and departments.

### 3.4 Competency & Skill Management Module

**FR-COMP-001**: The System shall maintain a competency framework with: competency name, category (Technical, Leadership, Behavioral), description, and proficiency levels (1-5 with descriptors).  
**FR-COMP-002**: The System shall allow HR Managers to define required competency levels per career level.  
**FR-COMP-003**: The System shall allow managers and employees to record current competency levels for each employee.  
**FR-COMP-004**: The System shall compute skill gap = required level - current level for each competency per employee.  
**FR-COMP-005**: The System shall display a skill matrix view showing all employees vs. competencies with color-coded gap status.  
**FR-COMP-006**: The System shall identify employees with critical gaps (gap ≥ 2 levels on any required competency).  
**FR-COMP-007**: The System shall generate a department-level skill gap summary report.  
**FR-COMP-008**: The System shall track competency assessment history per employee per competency.

### 3.5 Development Planning Module

**FR-DEV-001**: The System shall allow each employee to have one active Individual Development Plan (IDP) at a time.  
**FR-DEV-002**: The System shall allow IDPs to contain multiple development goals, each with: title, description, target competency, target date, resources, and status.  
**FR-DEV-003**: The System shall require manager approval for IDP activation.  
**FR-DEV-004**: The System shall track IDP milestone completion with timestamps.  
**FR-DEV-005**: The System shall allow employees and managers to add progress notes to IDP items.  
**FR-DEV-006**: The System shall send automated reminders when IDP milestones are approaching (7 days before target date).  
**FR-DEV-007**: The System shall maintain IDP history (archived completed IDPs) per employee.  
**FR-DEV-008**: The System shall compute overall IDP progress percentage based on completed vs. total items.

### 3.6 Training Management Module

**FR-TRAIN-001**: The System shall maintain a catalog of training programs with: name, type (Internal, External, Online, Conference), provider, duration, and description.  
**FR-TRAIN-002**: The System shall allow managers and HR Managers to record training completions for employees.  
**FR-TRAIN-003**: The System shall track certifications with: name, issuing organization, issue date, expiry date, and renewal flag.  
**FR-TRAIN-004**: The System shall send renewal reminders 30 and 7 days before certification expiry.  
**FR-TRAIN-005**: The System shall generate a learning history report per employee showing all completed training and certifications.  
**FR-TRAIN-006**: The System shall support training record filtering by type, date range, provider, and employee.  
**FR-TRAIN-007**: The System shall allow employees to view their own training and certification records.

### 3.7 Analytics & Reporting Module

**FR-ANLYT-001**: The System shall provide a dashboard showing: active employees count, review completion rate, average performance rating, IDP completion rate, and training completions this quarter.  
**FR-ANLYT-002**: The System shall display a performance distribution chart (bell curve / bar chart) by department and org-wide.  
**FR-ANLYT-003**: The System shall provide a skill gap analysis dashboard: top critical gaps by competency and department.  
**FR-ANLYT-004**: The System shall compute and display a Promotion Readiness Score for each employee based on: performance rating trend, IDP progress, competency gap, and time in role.  
**FR-ANLYT-005**: The System shall identify employees with declining performance trends (2+ consecutive review periods declining) and flag as attrition risk.  
**FR-ANLYT-006**: The System shall support data export to CSV for all report types.  
**FR-ANLYT-007**: The System shall provide org-level capability heat maps showing competency coverage by department.  
**FR-ANLYT-008**: The System shall restrict analytics access by role: Employees see own data; Managers see team data; HR Managers see org data; Admins see all.

### 3.8 Notification Module

**FR-NOTIF-001**: The System shall send email notifications for: review cycle open, review deadline approaching (7 days), manager review submitted, IDP milestone due, certification expiry.  
**FR-NOTIF-002**: The System shall maintain a notification log per user.  
**FR-NOTIF-003**: The System shall support in-app notification badge with unread count.  
**FR-NOTIF-004**: The System shall allow users to mark notifications as read.  
**FR-NOTIF-005**: The System shall not send notifications to deactivated employee accounts.

### 3.9 Search & Filtering

**FR-SEARCH-001**: The System shall provide a global employee search by name, email, job title, and employee ID.  
**FR-SEARCH-002**: The System shall support filtering employees by: department, career level, performance rating, promotion readiness tier (High/Medium/Low), and manager.  
**FR-SEARCH-003**: The System shall return search results paginated (default 20 per page, max 100).  
**FR-SEARCH-004**: The System shall highlight matching search terms in results.

---

## 4. Non-Functional Requirements

### 4.1 Performance

| ID | Requirement | Target |
|---|---|---|
| NFR-PERF-01 | API response time (P50) | < 200ms |
| NFR-PERF-02 | API response time (P95) | < 500ms |
| NFR-PERF-03 | API response time (P99) | < 1,500ms |
| NFR-PERF-04 | Page load time (initial) | < 2 seconds on 4G |
| NFR-PERF-05 | Report generation (org-wide) | < 30 seconds |
| NFR-PERF-06 | Concurrent users supported | 500 simultaneous users |
| NFR-PERF-07 | Database query P95 | < 100ms |

### 4.2 Scalability

| ID | Requirement |
|---|---|
| NFR-SCALE-01 | System must scale horizontally via AWS Lambda auto-scaling |
| NFR-SCALE-02 | Database must support Aurora Serverless v2 auto-scaling (0.5–16 ACU) |
| NFR-SCALE-03 | Static assets served via CloudFront CDN (global edge caching) |
| NFR-SCALE-04 | System must support up to 10,000 employees without architectural changes |

### 4.3 Availability & Reliability

| ID | Requirement | Target |
|---|---|---|
| NFR-AVAIL-01 | System uptime SLA | 99.9% (≤ 8.7 hrs downtime/year) |
| NFR-AVAIL-02 | RTO (Recovery Time Objective) | < 1 hour |
| NFR-AVAIL-03 | RPO (Recovery Point Objective) | < 15 minutes |
| NFR-AVAIL-04 | Automated daily database backups | 35-day retention |

### 4.4 Security

| ID | Requirement |
|---|---|
| NFR-SEC-01 | All data in transit encrypted via TLS 1.2+ |
| NFR-SEC-02 | All data at rest encrypted via AES-256 (Aurora, S3) |
| NFR-SEC-03 | Passwords hashed using bcrypt (work factor ≥ 12) |
| NFR-SEC-04 | JWT tokens signed using HS256; rotated every 60 minutes |
| NFR-SEC-05 | Rate limiting: 100 requests/minute per IP; 10 login attempts/minute |
| NFR-SEC-06 | OWASP Top 10 mitigations implemented |
| NFR-SEC-07 | All API endpoints require authentication (except /health, /auth/login) |
| NFR-SEC-08 | RBAC enforced at middleware level on every request |
| NFR-SEC-09 | PII not logged in application or CloudWatch logs |
| NFR-SEC-10 | Annual penetration testing required |

### 4.5 Usability

| ID | Requirement |
|---|---|
| NFR-UX-01 | WCAG 2.1 Level AA accessibility compliance |
| NFR-UX-02 | Responsive design: 320px to 2560px viewport support |
| NFR-UX-03 | All forms must provide inline validation feedback |
| NFR-UX-04 | All tables must support sorting and pagination |
| NFR-UX-05 | System must support keyboard-only navigation |

### 4.6 Maintainability

| ID | Requirement |
|---|---|
| NFR-MAINT-01 | Code coverage ≥ 80% for backend services |
| NFR-MAINT-02 | All APIs documented via OpenAPI 3.0 spec |
| NFR-MAINT-03 | Database schema managed via Alembic migrations |
| NFR-MAINT-04 | Application configuration externalized (no hardcoded secrets) |
| NFR-MAINT-05 | Structured JSON logging for all backend services |

### 4.7 Observability

| ID | Requirement |
|---|---|
| NFR-OBS-01 | All Lambda functions emit structured logs to CloudWatch |
| NFR-OBS-02 | API Gateway access logs enabled with latency, status code, caller IP |
| NFR-OBS-03 | CloudWatch alarms for: error rate > 1%, P95 latency > 1s, Lambda throttles |
| NFR-OBS-04 | Audit trail for all create/update/delete operations |
| NFR-OBS-05 | Application health endpoint: `GET /health` (public, no auth) |

---

## 5. System Constraints

| ID | Constraint | Justification |
|---|---|---|
| CON-01 | AWS as sole cloud provider | Corporate IT policy |
| CON-02 | Serverless Lambda architecture | Cost optimization for variable load |
| CON-03 | PostgreSQL as primary database | Data integrity, relational data model |
| CON-04 | English-only UI in Phase 1 | Deferred i18n to Phase 2 |
| CON-05 | Email-based notifications only | SMS/push deferred to Phase 2 |
| CON-06 | No real-time collaboration features | Deferred to Phase 3 |
| CON-07 | Terraform required for all infra changes | GitOps compliance |

---

## 6. Acceptance Criteria

| ID | Feature | Acceptance Criteria |
|---|---|---|
| AC-01 | Login | User can log in with valid credentials and receives JWT token; invalid credentials return 401 |
| AC-02 | RBAC | Employee cannot access /admin or /hr routes; Manager cannot access /admin routes |
| AC-03 | Performance Review | Self-assessment submits successfully; manager cannot submit until employee locks assessment |
| AC-04 | Goal Weight Validation | System rejects goal submission if total weight ≠ 100% |
| AC-05 | Skill Gap Computation | Gap = required - current; negative values clamped to 0; displayed in skill matrix |
| AC-06 | IDP Approval | IDP status changes to 'active' only after manager approval; email sent to employee |
| AC-07 | Search | Employee search returns paginated results within 500ms for org of 2,000 employees |
| AC-08 | Analytics | Performance distribution chart renders in < 3 seconds for org-wide dataset |
| AC-09 | Notifications | Review deadline reminder email sent exactly 7 days before cycle close date |
| AC-10 | Audit Log | Every create/update/delete operation creates an immutable audit record with: user ID, timestamp, entity, before/after values |
| AC-11 | Password Reset | Reset OTP expires after 15 minutes; account locked after 5 failed login attempts for 15 minutes |
| AC-12 | Responsive UI | All pages render correctly and are functionally usable on 375px (mobile), 768px (tablet), 1440px (desktop) viewports |
| AC-13 | Data Export | CSV export of org performance report completes within 30 seconds for 2,000 employees |
| AC-14 | Soft Delete | Deactivated employee does not appear in active employee lists but historical data is preserved |
| AC-15 | Promotion Readiness | Promotion readiness score recalculated on each performance review submission; reflects updated data within 5 minutes |

---

## 7. Appendix — Definitions & Acronyms

| Term | Definition |
|---|---|
| IDP | Individual Development Plan — a structured plan for employee skill and career development |
| RBAC | Role-Based Access Control — access control model based on user roles |
| JWT | JSON Web Token — compact, URL-safe token for authentication |
| SPA | Single Page Application — a web app that loads a single HTML page |
| ACU | Aurora Capacity Units — compute capacity unit for Aurora Serverless |
| HRMS | Human Resource Management System |
| OKR | Objectives and Key Results — goal-setting framework |
| NPS | Net Promoter Score — customer satisfaction metric |
| RTO | Recovery Time Objective — max time to restore service after failure |
| RPO | Recovery Point Objective — max data loss tolerable after failure |
| PII | Personally Identifiable Information |
| OWASP | Open Web Application Security Project |
| CDN | Content Delivery Network |
| TLS | Transport Layer Security |
| IaC | Infrastructure as Code |
| CI/CD | Continuous Integration / Continuous Deployment |
| OTP | One-Time Password |
| P95/P99 | 95th/99th percentile latency measurements |
| AES | Advanced Encryption Standard |

---

*Document Owner: Engineering Lead*  
*Review Board: Engineering, HR, Security, Legal*  
*Next Review: Q3 FY26*
