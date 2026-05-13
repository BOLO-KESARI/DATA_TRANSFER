# System Architecture Document
# Employee Performance & Development Management Platform
# ACME Inc. | Version 1.0 | 2026-05-13

---

## Table of Contents

1. [High-Level Architecture](#1-high-level-architecture)
2. [Frontend Architecture](#2-frontend-architecture)
3. [Backend Architecture](#3-backend-architecture)
4. [Database Architecture](#4-database-architecture)
5. [API Architecture](#5-api-architecture)
6. [Security Architecture](#6-security-architecture)
7. [Deployment Architecture](#7-deployment-architecture)
8. [Service Boundaries](#8-service-boundaries)
9. [Authentication Flow](#9-authentication-flow)
10. [Authorization Flow](#10-authorization-flow)
11. [Key Sequence Diagrams](#11-key-sequence-diagrams)
12. [Scalability Strategy](#12-scalability-strategy)
13. [Caching Strategy](#13-caching-strategy)

---

## 1. High-Level Architecture

### System Overview

```
┌────────────────────────────────────────────────────────────────────────────┐
│                         ACME HRMS — System Architecture                    │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  ┌─────────────┐        ┌─────────────────────────────────────────────┐    │
│  │  Developer  │──Push─▶│        GitHub (Source Control / CI-CD)      │    │
│  └─────────────┘        └──────────────────────┬──────────────────────┘    │
│                                                 │ GitHub Actions             │
│                         ┌───────────────────────▼──────────────────────┐    │
│                         │                  AWS Cloud                    │    │
│                         │                                               │    │
│  ┌──────────────┐  HTTPS│  ┌─────────────┐    ┌──────────────────────┐ │    │
│  │  End Users   │──────▶│  │ CloudFront  │    │   S3 (React Build)   │ │    │
│  │ (Browser)    │       │  │   (CDN)     │◀───│   Static Assets      │ │    │
│  └──────────────┘       │  └──────┬──────┘    └──────────────────────┘ │    │
│                         │         │ API Calls                           │    │
│                         │  ┌──────▼──────┐    ┌──────────────────────┐ │    │
│                         │  │ API Gateway  │───▶│  Lambda Functions    │ │    │
│                         │  │ (REST, JWT)  │    │  (FastAPI / Python)  │ │    │
│                         │  └─────────────┘    └──────────┬───────────┘ │    │
│                         │                                 │             │    │
│                         │  ┌──────────────────────────────▼──────────┐ │    │
│                         │  │         Aurora PostgreSQL (Serverless v2) │ │    │
│                         │  │      Primary + Read Replica, Multi-AZ   │ │    │
│                         │  └──────────────────────────────────────────┘ │    │
│                         │                                               │    │
│                         │  ┌──────────────┐  ┌─────────┐  ┌─────────┐  │    │
│                         │  │  CloudWatch  │  │   IAM   │  │ Secrets │  │    │
│                         │  │  (Logs/Alarms)│  │ (Roles) │  │ Manager │  │    │
│                         │  └──────────────┘  └─────────┘  └─────────┘  │    │
│                         └───────────────────────────────────────────────┘    │
└────────────────────────────────────────────────────────────────────────────┘
```

### Component Inventory

| Component | Technology | Responsibility |
|---|---|---|
| React SPA | React 18 + MUI 5 | User interface, client-side routing, state management |
| CloudFront | AWS CloudFront | CDN, HTTPS termination, SPA routing, edge caching |
| S3 (Frontend) | AWS S3 | Static hosting for built React assets |
| API Gateway | AWS API Gateway | API routing, JWT authorizer, throttling, CORS |
| Lambda | AWS Lambda (Python) | Business logic, API handlers, serverless compute |
| Aurora PostgreSQL | AWS Aurora v2 | Relational data persistence |
| Secrets Manager | AWS Secrets Manager | JWT secret, DB credentials, API keys |
| CloudWatch | AWS CloudWatch | Logs, metrics, alarms, dashboards |
| IAM | AWS IAM | Resource access policies, Lambda execution roles |

---

## 2. Frontend Architecture

### Technology Stack

| Library | Version | Purpose |
|---|---|---|
| React | 18.x | Core UI framework |
| Vite | 5.x | Build tool and dev server |
| React Router | 6.x | Client-side routing |
| MUI (Material UI) | 5.x | UI component library |
| React Query (TanStack) | 5.x | Server state management, caching, refetching |
| Zustand | 4.x | Global client state (auth, UI preferences) |
| Axios | 1.x | HTTP client with interceptors |
| React Hook Form | 7.x | Form state and validation |
| Zod | 3.x | Schema validation (client-side) |
| Recharts | 2.x | Data visualization (charts, dashboards) |
| date-fns | 3.x | Date formatting and manipulation |

### Folder Structure

```
frontend/src/
├── api/                        # API service layer
│   ├── client.js               # Axios instance + interceptors
│   ├── auth.api.js
│   ├── employees.api.js
│   ├── performance.api.js
│   ├── competencies.api.js
│   ├── development.api.js
│   ├── training.api.js
│   └── analytics.api.js
├── assets/                     # Static images, icons
├── components/                 # Reusable UI components
│   ├── common/
│   │   ├── DataTable.jsx       # Generic sortable/paginated table
│   │   ├── StatusBadge.jsx     # Color-coded status indicator
│   │   ├── ConfirmDialog.jsx   # Reusable confirm modal
│   │   ├── LoadingSkeleton.jsx # Skeleton loaders
│   │   ├── EmptyState.jsx      # Empty data placeholder
│   │   ├── ErrorBoundary.jsx   # Error boundary wrapper
│   │   └── PageHeader.jsx      # Page title + breadcrumbs
│   ├── layout/
│   │   ├── AppLayout.jsx       # Main shell (sidebar + topbar)
│   │   ├── Sidebar.jsx         # Role-aware navigation menu
│   │   ├── TopBar.jsx          # Header, notifications, user avatar
│   │   └── AuthLayout.jsx      # Login/forgot password layout
│   ├── charts/
│   │   ├── PerformanceDistribution.jsx
│   │   ├── SkillGapHeatmap.jsx
│   │   ├── TrendLineChart.jsx
│   │   └── PromotionReadinessPie.jsx
│   └── forms/
│       ├── EmployeeForm.jsx
│       ├── ReviewForm.jsx
│       ├── GoalForm.jsx
│       ├── CompetencyForm.jsx
│       └── IDPForm.jsx
├── contexts/
│   ├── AuthContext.jsx         # Auth state, login/logout
│   └── NotificationContext.jsx # In-app notification state
├── hooks/
│   ├── useAuth.js              # Auth state hook
│   ├── useEmployees.js         # React Query hooks for employees
│   ├── usePerformance.js
│   ├── useCompetencies.js
│   ├── useDevelopment.js
│   ├── useTraining.js
│   ├── useAnalytics.js
│   └── useNotifications.js
├── pages/
│   ├── auth/
│   │   ├── LoginPage.jsx
│   │   ├── ForgotPasswordPage.jsx
│   │   └── ResetPasswordPage.jsx
│   ├── dashboard/
│   │   └── DashboardPage.jsx
│   ├── employees/
│   │   ├── EmployeeListPage.jsx
│   │   ├── EmployeeDetailPage.jsx
│   │   └── EmployeeFormPage.jsx
│   ├── performance/
│   │   ├── ReviewCyclesPage.jsx
│   │   ├── ReviewFormPage.jsx
│   │   ├── GoalsPage.jsx
│   │   └── PerformanceHistoryPage.jsx
│   ├── competencies/
│   │   ├── SkillMatrixPage.jsx
│   │   ├── CompetencyFrameworkPage.jsx
│   │   └── GapAnalysisPage.jsx
│   ├── development/
│   │   ├── IDPListPage.jsx
│   │   └── IDPDetailPage.jsx
│   ├── training/
│   │   ├── TrainingListPage.jsx
│   │   └── CertificationsPage.jsx
│   └── analytics/
│       ├── OrgDashboardPage.jsx
│       ├── TeamDashboardPage.jsx
│       └── AttritionRiskPage.jsx
├── store/
│   ├── authStore.js            # Zustand auth store
│   └── uiStore.js              # Sidebar collapse, theme mode
├── theme/
│   ├── theme.js                # MUI theme (colors, typography)
│   └── globalStyles.js
├── utils/
│   ├── formatters.js           # Date, number, percentage formatters
│   ├── permissions.js          # Role permission helpers
│   └── validators.js           # Zod schemas
├── App.jsx                     # Router + context providers
└── main.jsx                    # Entry point
```

### Component Hierarchy

```
App.jsx
├── AuthContext.Provider
├── NotificationContext.Provider
└── RouterProvider
    ├── AuthLayout (unauthenticated routes)
    │   ├── LoginPage
    │   ├── ForgotPasswordPage
    │   └── ResetPasswordPage
    └── AppLayout (authenticated routes)
        ├── TopBar
        │   ├── NotificationBell
        │   └── UserAvatarMenu
        ├── Sidebar
        │   └── RoleAwareNavLinks
        └── Page Content (Outlet)
            ├── DashboardPage
            ├── EmployeeListPage / EmployeeDetailPage
            ├── ReviewCyclesPage / ReviewFormPage
            ├── SkillMatrixPage / GapAnalysisPage
            ├── IDPDetailPage
            ├── TrainingListPage
            └── OrgDashboardPage
```

### State Management Strategy

| State Type | Solution | Examples |
|---|---|---|
| Server state | React Query | API data, cache, background refetch |
| Auth state | Zustand (persisted) | User, roles, token |
| UI state | Zustand | Sidebar open/close, dark mode |
| Form state | React Hook Form | Form inputs, validation errors |
| URL state | React Router | Filters, pagination, search params |

---

## 3. Backend Architecture

### Application Structure

```
backend/app/
├── main.py                     # FastAPI app, middleware, router registration
├── api/
│   ├── deps.py                 # Dependency injection (DB session, current user)
│   └── v1/
│       ├── __init__.py
│       ├── auth.py             # /auth/* routes
│       ├── employees.py        # /employees/* routes
│       ├── departments.py      # /departments/* routes
│       ├── performance.py      # /performance/* routes
│       ├── competencies.py     # /competencies/* routes
│       ├── development.py      # /development/* routes
│       ├── training.py         # /training/* routes
│       └── analytics.py        # /analytics/* routes
├── core/
│   ├── config.py               # Pydantic Settings from env vars
│   ├── security.py             # JWT, password hashing, token validation
│   └── logging.py              # Structured JSON logger
├── db/
│   ├── base.py                 # SQLAlchemy Base + metadata
│   ├── session.py              # DB engine + session factory
│   └── migrations/             # Alembic migration files
├── models/                     # SQLAlchemy ORM models
│   ├── user.py
│   ├── employee.py
│   ├── department.py
│   ├── performance_cycle.py
│   ├── goal.py
│   ├── review.py
│   ├── competency.py
│   ├── employee_competency.py
│   ├── idp.py
│   ├── idp_item.py
│   ├── training_record.py
│   ├── certification.py
│   ├── notification.py
│   └── audit_log.py
├── schemas/                    # Pydantic v2 request/response schemas
│   ├── auth.py
│   ├── employee.py
│   ├── performance.py
│   ├── competency.py
│   ├── development.py
│   ├── training.py
│   └── analytics.py
├── services/                   # Business logic (domain services)
│   ├── auth_service.py
│   ├── employee_service.py
│   ├── performance_service.py
│   ├── competency_service.py
│   ├── development_service.py
│   ├── training_service.py
│   ├── analytics_service.py
│   └── notification_service.py
└── utils/
    ├── pagination.py           # Cursor/offset pagination helpers
    ├── audit.py                # Audit log writer
    └── email.py                # SendGrid email sender
```

### Layered Architecture

```
┌─────────────────────────────────────┐
│          API Layer (Routers)         │   ← HTTP handling, auth middleware
│  auth.py | employees.py | ...        │
├─────────────────────────────────────┤
│         Service Layer                │   ← Business logic, validations
│  auth_service | employee_service...  │
├─────────────────────────────────────┤
│         Repository Layer             │   ← SQLAlchemy ORM queries
│  (via service, no explicit repo cls) │
├─────────────────────────────────────┤
│         Database Layer               │   ← Aurora PostgreSQL via SQLAlchemy
└─────────────────────────────────────┘
```

### Key Backend Patterns

- **Dependency Injection**: FastAPI's `Depends()` for DB sessions, current user, role enforcement
- **Pydantic v2 Validation**: All request bodies validated before hitting service layer
- **Repository via ORM**: SQLAlchemy async sessions; no raw SQL except for complex analytics queries
- **Structured Logging**: JSON logs with `correlation_id`, `user_id`, `endpoint`, `status_code`
- **Error Handling**: Global exception handlers for `HTTPException`, `ValidationError`, unhandled exceptions

---

## 4. Database Architecture

### Technology: PostgreSQL 15 (Aurora Serverless v2)

- **Engine mode**: Serverless v2 (auto-scales 0.5–16 ACU)
- **Storage**: Aurora auto-scaling storage (up to 128 TiB)
- **Replication**: 1 primary writer + 1 read replica in separate AZ
- **Backup**: Continuous backup, 35-day point-in-time recovery
- **Encryption**: AES-256 at rest via AWS KMS
- **Connection Pooling**: RDS Proxy (shared connection pool for Lambda)

See [`database-design.md`](./database-design.md) for full schema.

---

## 5. API Architecture

### REST Conventions

- Base URL: `https://api.acme-hrms.com/api/v1`
- All requests/responses in JSON
- Authentication: `Authorization: Bearer <access_token>`
- Pagination: `?page=1&page_size=20`
- Sorting: `?sort_by=created_at&sort_order=desc`
- Filtering: `?department_id=<uuid>&rating=4`

### API Gateway Configuration

```
API Gateway (Regional)
  ├── Stage: prod
  ├── JWT Authorizer (validates HS256 tokens)
  ├── Usage Plan: 1,000 req/min per API key
  ├── Throttle: 500 req/sec burst
  └── Integration: Lambda Proxy (all routes → single Lambda)
```

---

## 6. Security Architecture

### Defense-in-Depth

```
User Request
    ↓
CloudFront (HTTPS termination, WAF rules)
    ↓
API Gateway (JWT authorizer, throttling)
    ↓
Lambda Middleware (RBAC check, audit log)
    ↓
Service Layer (business validation)
    ↓
Aurora (encrypted, VPC-private, IAM auth)
```

See [`security.md`](./security.md) for full security model.

---

## 7. Deployment Architecture

### AWS Region: us-east-1

```
VPC (10.0.0.0/16)
├── Public Subnets (10.0.1.0/24, 10.0.2.0/24)
│   └── NAT Gateway
├── Private Subnets (10.0.10.0/24, 10.0.11.0/24)
│   ├── Lambda Functions (VPC-attached)
│   └── RDS Proxy
└── Database Subnets (10.0.20.0/24, 10.0.21.0/24)
    └── Aurora PostgreSQL Cluster (Multi-AZ)
```

See [`deployment-devops.md`](./deployment-devops.md) for full CI/CD and deployment details.

---

## 8. Service Boundaries

| Service | Owns | Does NOT Own |
|---|---|---|
| Auth Service | User accounts, tokens, sessions | Employee profiles |
| Employee Service | Employee profiles, departments, hierarchy | Authentication |
| Performance Service | Cycles, goals, reviews, ratings | Competency frameworks |
| Competency Service | Competency definitions, assessments, gaps | IDP management |
| Development Service | IDPs, items, milestones, progress | Training records |
| Training Service | Training records, certifications | Performance ratings |
| Analytics Service | Report computation, dashboards | Raw data mutation |
| Notification Service | Email delivery, in-app notifications | Business logic triggers |

---

## 9. Authentication Flow

```
Sequence: User Login

User          React SPA        API Gateway       Lambda Auth        Aurora
 │                │                │                 │                │
 │──POST /login──▶│                │                 │                │
 │                │──POST /auth/login──▶             │                │
 │                │                │────────────────▶│                │
 │                │                │                 │──SELECT user──▶│
 │                │                │                 │◀──user record──│
 │                │                │                 │ verify bcrypt  │
 │                │                │                 │ generate JWT   │
 │                │                │◀──{access_token,refresh_token}──│
 │                │◀──200 {tokens}─│                 │                │
 │◀──Store tokens─│                │                 │                │
 │    (memory +   │                │                 │                │
 │  HttpOnly cookie│               │                 │                │
```

---

## 10. Authorization Flow

```
Sequence: Authenticated API Request

React SPA       API Gateway      JWT Authorizer     Lambda Handler    Service
    │                │                │                   │              │
    │──GET /employees─▶               │                   │              │
    │    Bearer token │               │                   │              │
    │                │──Invoke Auth──▶│                   │              │
    │                │                │ validate signature│              │
    │                │                │ check expiry      │              │
    │                │                │ extract claims    │              │
    │                │◀──{user_id,    │                   │              │
    │                │    role}       │                   │              │
    │                │──Invoke Lambda─────────────────────▶              │
    │                │                │                   │ check RBAC  │
    │                │                │                   │ (role vs    │
    │                │                │                   │  endpoint)  │
    │                │                │                   │────call────▶│
    │                │                │                   │◀──result────│
    │◀──200 {data}───│                │                   │              │
```

---

## 11. Key Sequence Diagrams

### Performance Review Submission Flow

```
Employee      React SPA      API             Lambda          Aurora
   │              │            │                │               │
   │─Submit Self──▶            │                │               │
   │  Assessment  │            │                │               │
   │              │─PUT /reviews/{id}──────────▶│               │
   │              │            │                │─validate cycle │
   │              │            │                │  is open      │
   │              │            │                │─UPDATE review─▶│
   │              │            │                │  status='submitted'
   │              │            │                │─write audit─  ▶│
   │              │            │                │─notify manager ─▶ Email
   │◀─200 success─│            │                │               │
```

### Skill Gap Computation Flow

```
Manager       React SPA      API             Lambda          Aurora
   │              │            │                │               │
   │─Update skill─▶            │                │               │
   │  assessment  │            │                │               │
   │              │─PUT /competencies/assessment─▶              │
   │              │            │                │─UPDATE emp_   │
   │              │            │                │  competency   ▶│
   │              │            │                │─compute gap = │
   │              │            │                │  required -   │
   │              │            │                │  current      │
   │              │            │                │─UPDATE gap    ▶│
   │              │            │                │─write audit   ▶│
   │◀─200 {gap_   │            │                │               │
   │   score}─────│            │                │               │
```

---

## 12. Scalability Strategy

### Horizontal Scaling

| Component | Scaling Mechanism | Trigger |
|---|---|---|
| Lambda | Auto-scaling (concurrency) | Request volume |
| Aurora | Serverless v2 ACU scaling | CPU/connection load |
| API Gateway | Managed, infinite scale | AWS-handled |
| CloudFront | Global edge caching | Automatic |

### Performance Optimizations

- **DB Connection Pooling**: RDS Proxy maintains persistent pool; Lambda reuses connections
- **Read Replicas**: Analytics queries routed to read replica via separate connection string
- **Pagination**: All list endpoints paginated; no unbounded queries
- **Async Analytics**: Heavy report computation runs asynchronously; results cached in DB
- **Index Strategy**: Compound indexes on frequently joined/filtered columns

---

## 13. Caching Strategy

| Data Type | Cache Layer | TTL | Invalidation |
|---|---|---|---|
| React SPA static assets | CloudFront | 30 days | Cache-busted on deploy (hash in filename) |
| API Gateway responses | API Gateway cache (disabled for auth endpoints) | 5 min | Per deployment |
| Analytics dashboards | DB materialized (results table) | 1 hour | On review/competency updates |
| Employee list | React Query client cache | 5 min | On employee mutation |
| Competency framework | React Query client cache | 30 min | On framework update |

---

*Document Owner: Engineering Lead*  
*Review: Architecture Review Board*  
*Next Review: Q3 FY26*
