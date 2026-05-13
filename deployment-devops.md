# Deployment & DevOps Guide
# Employee Performance & Development Management Platform
# ACME Inc. | Version 1.0 | 2026-05-13

---

## 1. Git Workflow

### Branching Strategy: GitHub Flow + Environment Branches

```
main ──────────────────────────────────────────── [PROD]
  │
staging ───────────────────────────────────────── [STAGING]
  │
develop ───────────────────────────────────────── [DEV]
  │
  ├── feature/HRMS-101-employee-search
  ├── feature/HRMS-102-skill-gap-analysis
  ├── fix/HRMS-115-review-weight-validation
  └── hotfix/HRMS-201-auth-token-expiry
```

### Branch Rules

| Branch | Protected | Requires PR | Requires Approvals | Auto-Deploy |
|---|---|---|---|---|
| `main` | Yes | Yes | 2 (eng lead + 1 peer) | prod (manual gate) |
| `staging` | Yes | Yes | 1 | staging |
| `develop` | Yes | Yes | 1 | dev |
| `feature/*` | No | — | — | No |
| `hotfix/*` | No | — | — | No |

### Commit Convention (Conventional Commits)

```
<type>(<scope>): <description>

Types:  feat | fix | docs | style | refactor | test | chore | perf | ci
Scopes: auth | employees | performance | competencies | development | training | analytics | infra | ci

Examples:
feat(performance): add goal weight validation
fix(auth): handle refresh token expiry edge case
chore(deps): upgrade FastAPI to 0.111.0
ci(deploy): add staging approval gate to workflow
```

---

## 2. CI/CD Pipeline

### Pipeline Overview

```
Developer Push
    │
    ▼
GitHub Actions Trigger
    │
    ├─► [ci.yml] — All branches
    │     ├── Lint (Python: flake8, black; JS: ESLint)
    │     ├── Type Check (mypy; TypeScript strict)
    │     ├── Unit Tests (pytest; vitest)
    │     ├── Integration Tests (pytest + DB)
    │     ├── Security Scan (Bandit, Trufflehog)
    │     └── Build Check (docker build; vite build)
    │
    ├─► [deploy-dev.yml] — Push to develop
    │     ├── Run CI
    │     ├── Deploy Backend → Lambda (dev)
    │     ├── Deploy Frontend → S3/CloudFront (dev)
    │     └── Run Smoke Tests
    │
    ├─► [deploy-staging.yml] — Push to staging
    │     ├── Run CI
    │     ├── DB Migration (staging Aurora)
    │     ├── Deploy Backend → Lambda (staging)
    │     ├── Deploy Frontend → S3/CloudFront (staging)
    │     └── Run E2E Tests (Playwright)
    │
    └─► [deploy-prod.yml] — Push to main
          ├── Run CI
          ├── Manual Approval Gate (eng lead)
          ├── DB Migration (prod Aurora)
          ├── Deploy Backend → Lambda (prod)
          ├── Deploy Frontend → S3/CloudFront (prod)
          ├── Smoke Tests
          └── CloudWatch Alarm Check
```

### CI Workflow (`/.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: ['**']
  pull_request:
    branches: [develop, staging, main]

jobs:
  backend-lint-test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: acme_hrms_test
          POSTGRES_USER: test_user
          POSTGRES_PASSWORD: test_pass
        ports: ['5432:5432']
        options: --health-cmd pg_isready

    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - run: pip install -r backend/requirements.txt
      - run: cd backend && black --check .
      - run: cd backend && flake8 .
      - run: cd backend && mypy app/
      - run: cd backend && bandit -r app/ -ll
      - run: cd backend && pytest tests/ -v --cov=app --cov-report=xml
        env:
          IS_LOCAL: 'true'
          POSTGRES_HOST: localhost
          POSTGRES_PORT: 5432
          POSTGRES_NAME: acme_hrms_test
          POSTGRES_USER: test_user
          POSTGRES_PASS: test_pass
          SECRET_KEY: test-secret-key-for-ci
      - uses: codecov/codecov-action@v4

  frontend-lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: cd frontend && npm ci
      - run: cd frontend && npm run lint
      - run: cd frontend && npm run type-check
      - run: cd frontend && npm run test:coverage
      - run: cd frontend && npm run build
```

### Deploy Prod Workflow (`/.github/workflows/deploy-prod.yml`)

```yaml
name: Deploy Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production    # GitHub Environment with manual approval
    steps:
      - uses: actions/checkout@v4
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::${{ secrets.AWS_ACCOUNT_ID }}:role/github-actions-deploy
          aws-region: us-east-1

      - name: Run DB Migrations
        run: ./scripts/db-migrate.sh --env prod

      - name: Deploy Backend
        run: ./scripts/deploy-backend.sh --env prod

      - name: Deploy Frontend
        run: ./scripts/deploy-frontend.sh --env prod

      - name: Run Smoke Tests
        run: ./scripts/smoke-test.sh --env prod

      - name: Check CloudWatch Alarms
        run: |
          aws cloudwatch describe-alarms \
            --alarm-names "acme-hrms-prod-error-rate" "acme-hrms-prod-latency" \
            --state-value ALARM \
            --query 'MetricAlarms[*].AlarmName' \
            --output text
```

---

## 3. AWS Architecture

### Resource Map

```
Region: us-east-1

CloudFront Distribution
  └── Origin 1: S3 bucket (frontend assets) via OAC
  └── Origin 2: API Gateway (api.acme-hrms.com)

API Gateway (REST)
  └── Stage: prod
  └── JWT Authorizer (Lambda)
  └── Routes → Lambda (acme-hrms-api-prod)

Lambda: acme-hrms-api-prod
  ├── Runtime: python3.11
  ├── Memory: 512 MB
  ├── Timeout: 30s
  ├── VPC: private subnet, security group sg-api
  └── Layer: (common dependencies)

RDS Proxy
  └── Target: Aurora PostgreSQL cluster
  └── Security group: sg-rds-proxy

Aurora PostgreSQL Cluster (Serverless v2)
  ├── Writer instance: 0.5–16 ACU
  ├── Reader instance: 0.5–8 ACU (read replica)
  └── Multi-AZ: Yes (us-east-1a, us-east-1b)

S3 Buckets:
  ├── acme-hrms-frontend-prod (static site)
  ├── acme-hrms-deployments-prod (Lambda zips)
  └── acme-hrms-audit-archive-prod (audit log S3 export)

AWS Secrets Manager:
  ├── acme-hrms/prod/db-credentials
  ├── acme-hrms/prod/jwt-secret
  └── acme-hrms/prod/sendgrid-api-key
```

---

## 4. Terraform Setup

### Module Structure

```
infrastructure/
├── main.tf                      # Root module
├── variables.tf
├── outputs.tf
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   └── terraform.tfvars
│   ├── staging/
│   │   ├── main.tf
│   │   └── terraform.tfvars
│   └── prod/
│       ├── main.tf
│       └── terraform.tfvars
└── modules/
    ├── api_gateway/             # API GW, JWT authorizer
    ├── aurora/                  # Aurora Serverless v2 + RDS Proxy
    ├── cloudfront/              # Distribution + OAC
    ├── cognito/                 # Optional SSO (Phase 2)
    ├── iam/                     # Roles, policies
    ├── lambda/                  # Function + VPC config
    ├── s3/                      # Buckets + policies
    └── secrets/                 # Secrets Manager resources
```

### Core Terraform Variables (`terraform.tfvars`)

```hcl
aws_region              = "us-east-1"
environment             = "prod"
project_name            = "acme-hrms"
vpc_cidr                = "10.0.0.0/16"
aurora_min_capacity     = 0.5
aurora_max_capacity     = 16
lambda_memory_size      = 512
lambda_timeout          = 30
lambda_zip_path         = "../../backend/lambda-deployment.zip"
cloudfront_price_class  = "PriceClass_100"
alert_email             = "eng-alerts@acme.com"
```

### Lambda Module (`modules/lambda/main.tf`)

```hcl
resource "aws_lambda_function" "api" {
  function_name = "${var.project_name}-api-${var.environment}"
  filename      = var.lambda_zip_path
  runtime       = "python3.11"
  handler       = "app.main.handler"
  role          = aws_iam_role.lambda_exec.arn
  memory_size   = var.lambda_memory_size
  timeout       = var.lambda_timeout

  source_code_hash = filebase64sha256(var.lambda_zip_path)

  vpc_config {
    subnet_ids         = var.private_subnet_ids
    security_group_ids = [aws_security_group.lambda.id]
  }

  environment {
    variables = {
      APP_ENV                   = var.environment
      IS_LOCAL                  = "false"
      SECRETS_MANAGER_SECRET_NAME = "acme-hrms/${var.environment}/db-credentials"
      AWS_REGION                = var.aws_region
    }
  }
}

resource "aws_lambda_alias" "live" {
  name             = "live"
  function_name    = aws_lambda_function.api.function_name
  function_version = aws_lambda_function.api.version
}
```

---

## 5. Shell Deployment Scripts

### `scripts/deploy-backend.sh`

```bash
#!/bin/bash
set -euo pipefail

ENV=${1#--env=}
ENV=${ENV:-dev}

echo "Deploying backend to environment: $ENV"

PROJECT_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
BACKEND_DIR="$PROJECT_ROOT/backend"
FUNCTION_NAME="acme-hrms-api-$ENV"

# Package Lambda
cd "$BACKEND_DIR"
rm -rf package/ lambda-deployment.zip
pip install -r requirements.txt -t ./package/ --quiet
cp -r app ./package/
cd package && zip -r ../lambda-deployment.zip . -q && cd ..
echo "Package created: $(du -sh lambda-deployment.zip | cut -f1)"

# Upload to S3
S3_BUCKET="acme-hrms-deployments-$ENV"
S3_KEY="deployments/$(git rev-parse --short HEAD)-$(date +%s).zip"
aws s3 cp lambda-deployment.zip "s3://$S3_BUCKET/$S3_KEY"

# Update Lambda
aws lambda update-function-code \
  --function-name "$FUNCTION_NAME" \
  --s3-bucket "$S3_BUCKET" \
  --s3-key "$S3_KEY" \
  --publish \
  --output text --query 'Version' > /tmp/new_version.txt

NEW_VERSION=$(cat /tmp/new_version.txt)
echo "Deployed version: $NEW_VERSION"

# Update alias
aws lambda update-alias \
  --function-name "$FUNCTION_NAME" \
  --name live \
  --function-version "$NEW_VERSION"

echo "Backend deployment complete."
```

### `scripts/deploy-frontend.sh`

```bash
#!/bin/bash
set -euo pipefail

ENV=${1#--env=}
ENV=${ENV:-dev}

echo "Deploying frontend to environment: $ENV"

PROJECT_ROOT="$(cd "$(dirname "$0")/.." && pwd)"
FRONTEND_DIR="$PROJECT_ROOT/frontend"
S3_BUCKET="acme-hrms-frontend-$ENV"

# Load environment-specific variables
cp "$FRONTEND_DIR/.env.$ENV" "$FRONTEND_DIR/.env.production"

# Build
cd "$FRONTEND_DIR"
npm ci --silent
npm run build

# Sync to S3
aws s3 sync dist/ "s3://$S3_BUCKET/" \
  --delete \
  --cache-control "public,max-age=31536000,immutable" \
  --exclude "index.html"

# Upload index.html with no-cache
aws s3 cp dist/index.html "s3://$S3_BUCKET/index.html" \
  --cache-control "no-cache,no-store,must-revalidate"

# Invalidate CloudFront
DISTRIBUTION_ID=$(aws cloudfront list-distributions \
  --query "DistributionList.Items[?Comment=='acme-hrms-$ENV'].Id" \
  --output text)

aws cloudfront create-invalidation \
  --distribution-id "$DISTRIBUTION_ID" \
  --paths "/*"

echo "Frontend deployment complete."
```

### `scripts/db-migrate.sh`

```bash
#!/bin/bash
set -euo pipefail

ENV=${1#--env=}
ENV=${ENV:-dev}

echo "Running DB migrations for environment: $ENV"

# Fetch credentials from Secrets Manager
CREDS=$(aws secretsmanager get-secret-value \
  --secret-id "acme-hrms/$ENV/db-credentials" \
  --query 'SecretString' --output text)

export POSTGRES_HOST=$(echo $CREDS | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['host'])")
export POSTGRES_USER=$(echo $CREDS | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['username'])")
export POSTGRES_PASS=$(echo $CREDS | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['password'])")
export POSTGRES_NAME=$(echo $CREDS | python3 -c "import sys,json;d=json.load(sys.stdin);print(d['dbname'])")
export POSTGRES_PORT=5432
export IS_LOCAL=false

cd "$(dirname "$0")/../backend"
alembic upgrade head

echo "Migrations complete."
```

---

## 6. Rollback Strategy

### Lambda Rollback

```bash
#!/bin/bash
# scripts/rollback.sh
ENV=${2#--env=}
VERSION=${4#--version=}

FUNCTION_NAME="acme-hrms-api-$ENV"

aws lambda update-alias \
  --function-name "$FUNCTION_NAME" \
  --name live \
  --function-version "$VERSION"

echo "Rolled back $FUNCTION_NAME to version $VERSION"
```

### Frontend Rollback

```bash
# List S3 object versions and restore previous build
aws s3api list-object-versions --bucket "acme-hrms-frontend-$ENV" \
  --prefix index.html --query 'Versions[?IsLatest==`false`]' | head -1
# Restore previous version then invalidate CloudFront
```

### Database Rollback

```bash
# Run Alembic downgrade
cd backend
alembic downgrade -1   # downgrade one revision
# or
alembic downgrade <revision_id>
```

---

## 7. Monitoring & Observability

### CloudWatch Alarms

| Alarm | Metric | Threshold | Action |
|---|---|---|---|
| High Error Rate | Lambda errors/invocations | > 1% over 5 min | SNS → Email alert |
| High Latency | API GW P95 latency | > 1000ms over 5 min | SNS → Email alert |
| Lambda Throttles | Lambda throttles | > 10 over 5 min | SNS → Eng alert |
| DB CPU | Aurora CPU | > 80% over 10 min | SNS → DB alert |
| DB Connections | Aurora connection count | > 80% of max | SNS → DB alert |
| 4xx Rate | API GW 4xx count | > 5% over 5 min | SNS → Warning |

### Structured Logging

```python
# app/core/logging.py
import logging, json
from datetime import datetime

class JSONFormatter(logging.Formatter):
    def format(self, record):
        return json.dumps({
            "timestamp": datetime.utcnow().isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
            "correlation_id": getattr(record, 'correlation_id', None),
            "user_id": getattr(record, 'user_id', None),
            "endpoint": getattr(record, 'endpoint', None),
            "status_code": getattr(record, 'status_code', None),
            "duration_ms": getattr(record, 'duration_ms', None),
        })
```

### CloudWatch Dashboard Widgets

- API Gateway: Request count, 4xx/5xx rates, latency P50/P95/P99
- Lambda: Invocations, errors, duration, concurrent executions
- Aurora: CPU, connections, read/write latency, ACU utilization

---

## 8. Backup & Disaster Recovery

### RTO / RPO

| Metric | Target |
|---|---|
| RTO (Recovery Time Objective) | < 1 hour |
| RPO (Recovery Point Objective) | < 15 minutes |

### Backup Strategy

| Resource | Method | Frequency | Retention |
|---|---|---|---|
| Aurora | Automated backups | Continuous (PITR) | 35 days |
| Aurora | Manual snapshot | Weekly | 90 days |
| S3 (Frontend) | Versioning enabled | On every deploy | 30 versions |
| Audit Logs | S3 export via Lambda | Daily | 7 years |
| Terraform State | S3 + DynamoDB lock | On every apply | Versioned |

### Disaster Recovery Steps

1. **Aurora failure**: Failover to read replica (< 30s automatic); promote to writer
2. **Lambda failure**: API Gateway retries (2 attempts); switch alias to previous version
3. **Region failure**: Reserved — manual failover to us-west-2 (Phase 3 DR plan)
4. **Data corruption**: PITR restore Aurora to point before corruption event
5. **Frontend outage**: S3 + CloudFront HA; failover automatic
