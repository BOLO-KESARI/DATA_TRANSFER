# ACME Inc. — Employee Performance & Development Management Platform

> **Enterprise HRMS / Employee Performance Management SaaS Platform**  
> Version: 1.0.0 | Status: Production-Ready | Last Updated: 2026-05-13

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture Summary](#2-architecture-summary)
3. [Repository Structure](#3-repository-structure)
4. [Prerequisites](#4-prerequisites)
5. [Environment Variables](#5-environment-variables)
6. [Local Development Guide](#6-local-development-guide)
7. [Build Instructions](#7-build-instructions)
8. [Deployment Guide](#8-deployment-guide)
9. [Scripts Reference](#9-scripts-reference)
10. [Testing](#10-testing)
11. [Contributing](#11-contributing)
12. [Troubleshooting](#12-troubleshooting)

---

## 1. Project Overview

The **Employee Performance & Development Management Platform** is a cloud-native, enterprise-grade SaaS solution for ACME Inc. to centralize and automate all aspects of employee performance tracking, competency management, development planning, training management, and workforce analytics.

### Business Problem Solved

| Problem | Solution |
|---|---|
| Scattered performance reviews across spreadsheets | Centralized digital performance review workflows |
| Manual development plan management | Structured IDPs with milestone tracking |
| Lack of manager visibility into competencies | Real-time skill matrix and gap analysis dashboards |
| Difficulty identifying high performers | Algorithmic promotion readiness scoring |
| Fragmented training completion tracking | Integrated training and certification management |
| Inefficient succession planning | Competency-based succession planning tools |
| Difficult attrition risk detection | Trend analysis and risk indicators |

### Key Capabilities

- **Performance Management** — Goal setting, quarterly/annual reviews, self-assessments, manager feedback
- **Competency & Skill Management** — Skill matrices, gap analysis, required vs. current competency mapping
- **Development Planning** — Individual Development Plans (IDPs), career goals, milestone tracking
- **Training Management** — Training records, certifications, course completion history
- **Analytics & Reporting** — Performance dashboards, skill gap reports, attrition analysis, promotion readiness
- **RBAC** — Admin, HR Manager, Manager, Employee roles with granular permissions
- **Cloud-Native** — Serverless AWS, Aurora PostgreSQL, CloudFront-distributed React SPA

---

## 2. Architecture Summary

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ACME HRMS Platform                           │
│                                                                     │
│  ┌──────────────┐   ┌────────────────┐   ┌───────────────────────┐  │
│  │  React SPA   │──▶│  API Gateway   │──▶│  Lambda (FastAPI/Py)  │  │
│  │ (CloudFront) │   │  (REST / JWT)  │   └──────────┬────────────┘  │
│  └──────────────┘   └────────────────┘              │               │
│                                          ┌───────────▼────────────┐ │
│                                          │   Aurora PostgreSQL    │ │
│                                          │  (Multi-AZ, Encrypted) │ │
│                                          └────────────────────────┘ │
│  S3 (Assets) | CloudWatch | Secrets Manager | IAM | CloudFront      │
└─────────────────────────────────────────────────────────────────────┘
```

### Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React.js 18, Material UI 5, React Router 6, React Query |
| **Backend** | Python 3.11, FastAPI, Pydantic v2, SQLAlchemy 2.0 |
| **Database** | PostgreSQL 15 (AWS Aurora Serverless v2) |
| **Auth** | JWT (HS256), bcrypt password hashing |
| **Infrastructure** | Terraform 1.6+, AWS Lambda, API Gateway, S3, CloudFront |
| **Observability** | AWS CloudWatch, Structured JSON logging |
| **CI/CD** | GitHub Actions |

---

## 3. Repository Structure

```
acme-hrms/
├── docs/                          # All documentation
├── frontend/                      # React SPA
│   ├── src/
│   │   ├── api/                   # Axios service layer
│   │   ├── components/            # Shared components
│   │   ├── contexts/              # React context providers
│   │   ├── hooks/                 # Custom hooks
│   │   ├── pages/                 # Page-level components
│   │   ├── store/                 # Zustand global state
│   │   └── theme/                 # MUI theme config
│   ├── .env.example
│   └── package.json
├── backend/                       # FastAPI application
│   ├── app/
│   │   ├── api/v1/                # Route handlers
│   │   ├── core/                  # Config, security, logging
│   │   ├── db/                    # Session, base, migrations
│   │   ├── models/                # SQLAlchemy ORM models
│   │   ├── schemas/               # Pydantic schemas
│   │   └── services/              # Business logic layer
│   ├── tests/
│   ├── requirements.txt
│   └── Dockerfile
├── infrastructure/                # Terraform IaC
│   ├── environments/dev|staging|prod/
│   └── modules/                   # api_gateway, aurora, lambda, etc.
├── scripts/                       # Shell deployment scripts
└── .github/workflows/             # CI/CD pipelines
```

---

## 4. Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Node.js | ≥ 18.x | Frontend build |
| Python | 3.11.x | Backend runtime |
| Docker + Compose | ≥ 24.x / 2.x | Containerization |
| PostgreSQL | 15.x | Local database |
| Terraform | ≥ 1.6.x | IaC provisioning |
| AWS CLI | ≥ 2.x | AWS management |
| Git | ≥ 2.40 | Version control |

---

## 5. Environment Variables

### Backend (`backend/.env`)

```env
# Application
APP_ENV=development
DEBUG=true
LOG_LEVEL=INFO

# Security
SECRET_KEY=your-256-bit-secret-key        # openssl rand -hex 32
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=60
REFRESH_TOKEN_EXPIRE_DAYS=7
ALLOWED_ORIGINS=http://localhost:5173

# Database
IS_LOCAL=true
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_NAME=acme_hrms
POSTGRES_USER=hrms_user
POSTGRES_PASS=hrms_password

# AWS (cloud deployment)
AWS_REGION=us-east-1
AWS_ACCOUNT_ID=123456789012
SECRETS_MANAGER_SECRET_NAME=acme-hrms/prod/db-credentials

# Email
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASSWORD=your-sendgrid-api-key
EMAIL_FROM=noreply@acme.com
```

### Frontend (`frontend/.env`)

```env
VITE_API_BASE_URL=http://localhost:8000/api/v1
VITE_API_TIMEOUT=30000
VITE_APP_NAME=ACME HRMS
VITE_APP_ENV=development
```

### Infrastructure (`infrastructure/environments/prod/terraform.tfvars`)

```hcl
aws_region             = "us-east-1"
environment            = "prod"
project_name           = "acme-hrms"
aurora_min_capacity    = 0.5
aurora_max_capacity    = 16
lambda_memory_size     = 512
lambda_timeout         = 30
cloudfront_price_class = "PriceClass_100"
```

---

## 6. Local Development Guide

### Step 1: Clone & Setup

```bash
git clone https://github.com/acme-inc/acme-hrms.git
cd acme-hrms
```

### Step 2: Start Database

```bash
docker-compose up -d postgres
```

### Step 3: Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env         # Edit with local values
alembic upgrade head
python -m app.scripts.seed_data
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

- API: `http://localhost:8000`
- Swagger: `http://localhost:8000/docs`

### Step 4: Frontend

```bash
cd frontend
npm install
cp .env.example .env         # Edit with local values
npm run dev
```

- App: `http://localhost:5173`

### Step 5: Full Docker Stack

```bash
docker-compose up --build
docker-compose exec backend alembic upgrade head
docker-compose exec backend python -m app.scripts.seed_data
```

---

## 7. Build Instructions

### Frontend Production Build

```bash
cd frontend
npm ci
npm run build               # Output: frontend/dist/
```

### Backend Lambda Package

```bash
cd backend
pip install -r requirements.txt -t ./package/
cp -r app ./package/
cd package && zip -r ../lambda-deployment.zip . && cd ..
```

---

## 8. Deployment Guide

### Provision Infrastructure

```bash
cd infrastructure/environments/prod
terraform init
terraform plan -var-file="terraform.tfvars"
terraform apply -var-file="terraform.tfvars" -auto-approve
```

### Deploy

```bash
./scripts/deploy-backend.sh --env prod
./scripts/deploy-frontend.sh --env prod
```

### CI/CD Git Branch Triggers

| Branch | Environment | Approval Required |
|---|---|---|
| `develop` | dev | No |
| `staging` | staging | No |
| `main` | prod | Yes (2 approvers) |

---

## 9. Scripts Reference

| Script | Description | Usage |
|---|---|---|
| `setup-local.sh` | Bootstrap local dev environment | `./scripts/setup-local.sh` |
| `deploy-backend.sh` | Deploy Lambda functions | `./scripts/deploy-backend.sh --env prod` |
| `deploy-frontend.sh` | Build and deploy React SPA to S3/CloudFront | `./scripts/deploy-frontend.sh --env prod` |
| `db-migrate.sh` | Run Alembic migrations | `./scripts/db-migrate.sh --env prod` |
| `db-seed.sh` | Seed dev/staging data | `./scripts/db-seed.sh --env dev` |
| `rollback.sh` | Rollback Lambda to prior version | `./scripts/rollback.sh --env prod --version 42` |

---

## 10. Testing

```bash
# Backend unit + integration tests
cd backend
pytest tests/ -v --cov=app --cov-report=html

# Frontend tests
cd frontend
npm run test
npm run test:coverage

# E2E tests
npm run test:e2e
```

See [`docs/testing-strategy.md`](./testing-strategy.md) for comprehensive plans.

---

## 11. Contributing

```
Branch naming: feature/HRMS-<ticket>-<description>
Commit format: type(scope): description
Types: feat | fix | docs | refactor | test | chore
Scopes: auth | employees | performance | competencies | development | training | analytics
```

---

## 12. Troubleshooting

| Issue | Solution |
|---|---|
| `Connection refused` on PostgreSQL | `docker-compose up -d postgres` |
| `ModuleNotFoundError` | Activate venv: `source venv/bin/activate` |
| `401 Unauthorized` on API | Token expired — refresh or re-login |
| `CORS error` in browser | Add frontend URL to `ALLOWED_ORIGINS` |
| Lambda timeout | Increase `lambda_timeout` in Terraform; optimize queries |
| Frontend build fails | `rm -rf node_modules && npm install` |

---

*© 2026 ACME Inc. All rights reserved. See [`docs/`](./docs/) for full documentation suite.*
