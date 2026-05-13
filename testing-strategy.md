# Testing Strategy
# Employee Performance & Development Management Platform
# ACME Inc. | Version 1.0 | 2026-05-13

---

## 1. Testing Pyramid & Strategy

```
        ┌───────────────┐
        │  E2E Tests    │  ← 10% — Playwright (critical user journeys)
        └───────┬───────┘
     ┌──────────┴──────────┐
     │  Integration Tests   │  ← 20% — pytest (API + DB)
     └──────────┬──────────┘
  ┌─────────────┴─────────────┐
  │       Unit Tests           │  ← 70% — pytest (services, schemas, utils)
  └────────────────────────────┘
```

### Coverage Targets

| Layer | Target | Tool |
|---|---|---|
| Backend unit tests | ≥ 80% line coverage | pytest + pytest-cov |
| Backend integration | Critical API paths | pytest + httpx |
| Frontend unit | ≥ 70% | Vitest + React Testing Library |
| E2E | 15 critical flows | Playwright |
| API contract | All documented endpoints | Postman/Newman |
| Performance | P95 < 500ms | Locust |
| Security | OWASP Top 10 | OWASP ZAP + Bandit |

---

## 2. Unit Tests

### Backend (pytest)

**Setup:**
```bash
cd backend
pytest tests/unit/ -v --cov=app --cov-report=html --cov-fail-under=80
```

**Test File Structure:**
```
tests/
├── unit/
│   ├── test_auth_service.py
│   ├── test_employee_service.py
│   ├── test_performance_service.py
│   ├── test_competency_service.py
│   ├── test_analytics_service.py
│   ├── test_schemas.py
│   └── test_utils.py
├── integration/
│   ├── test_auth_api.py
│   ├── test_employees_api.py
│   ├── test_performance_api.py
│   └── test_analytics_api.py
├── conftest.py
└── factories.py
```

### Sample Unit Tests

```python
# tests/unit/test_auth_service.py
import pytest
from unittest.mock import MagicMock, patch
from app.services.auth_service import AuthService
from app.schemas.auth import LoginRequest

class TestAuthService:

    def setup_method(self):
        self.db = MagicMock()
        self.service = AuthService(self.db)

    def test_login_success(self):
        """Valid credentials return access token and user info."""
        mock_user = MagicMock()
        mock_user.email = "user@acme.com"
        mock_user.role = "employee"
        mock_user.is_active = True
        mock_user.failed_login_count = 0

        with patch('app.services.auth_service.verify_password', return_value=True), \
             patch('app.services.auth_service.create_access_token', return_value='token123'):
            result = self.service.login("user@acme.com", "ValidPass@1")

        assert result['access_token'] == 'token123'

    def test_login_invalid_password(self):
        """Invalid password returns None (triggers 401 upstream)."""
        with patch('app.services.auth_service.verify_password', return_value=False):
            result = self.service.login("user@acme.com", "WrongPass")
        assert result is None

    def test_login_increments_failed_count(self):
        """Failed login increments failed_login_count."""
        mock_user = MagicMock()
        mock_user.failed_login_count = 2
        mock_user.is_active = True

        with patch('app.services.auth_service.verify_password', return_value=False):
            self.service.login("user@acme.com", "WrongPass")

        self.db.commit.assert_called()

    def test_account_locked_after_5_failures(self):
        """Account locked after 5 failed attempts."""
        mock_user = MagicMock()
        mock_user.failed_login_count = 5
        mock_user.locked_until = None

        with pytest.raises(Exception) as exc_info:
            self.service.check_lockout(mock_user)
        assert "locked" in str(exc_info.value).lower()


# tests/unit/test_performance_service.py
class TestPerformanceService:

    def test_goal_weight_sum_validation_passes(self):
        """Goals summing to 100% pass validation."""
        goals = [
            {"weight": 40, "title": "Goal A"},
            {"weight": 35, "title": "Goal B"},
            {"weight": 25, "title": "Goal C"},
        ]
        result = validate_goal_weights(goals)
        assert result is True

    def test_goal_weight_sum_validation_fails(self):
        """Goals not summing to 100% raise ValueError."""
        goals = [
            {"weight": 40, "title": "Goal A"},
            {"weight": 30, "title": "Goal B"},
        ]
        with pytest.raises(ValueError, match="Goal weights must sum to 100"):
            validate_goal_weights(goals)

    def test_overall_rating_weighted_average(self):
        """Overall rating computed as weighted average of goal ratings."""
        goal_ratings = [
            {"weight": 40, "rating": 4},
            {"weight": 35, "rating": 3},
            {"weight": 25, "rating": 5},
        ]
        result = compute_overall_rating(goal_ratings)
        expected = (40*4 + 35*3 + 25*5) / 100  # = 3.90
        assert abs(result - expected) < 0.01

    def test_manager_cannot_submit_before_self_assessment(self):
        """Manager review blocked if self-assessment not submitted."""
        review = MagicMock()
        review.status = "self_assessment_in_progress"

        with pytest.raises(Exception) as exc_info:
            validate_manager_can_submit(review)
        assert "self-assessment" in str(exc_info.value).lower()


# tests/unit/test_competency_service.py
class TestCompetencyService:

    def test_skill_gap_calculation(self):
        """Gap = required - current; negative values clamped to 0."""
        assert compute_gap(required=3, current=2) == 1
        assert compute_gap(required=3, current=3) == 0
        assert compute_gap(required=3, current=4) == 0  # exceeded, no gap

    def test_critical_gap_detection(self):
        """Gap >= 2 is flagged as critical."""
        assert is_critical_gap(gap=2) is True
        assert is_critical_gap(gap=1) is False
        assert is_critical_gap(gap=0) is False

    def test_promotion_readiness_score(self):
        """Promotion score = weighted composite of 4 factors."""
        score = compute_promotion_readiness_score(
            performance_trend=4.0,   # max 5 → 80% → weighted 40% → 32
            gap_closure=0.8,         # 80% → weighted 30% → 24
            idp_completion=0.7,      # 70% → weighted 20% → 14
            time_in_role_months=18,  # 18 months → full 10% → 10
        )
        assert 79 <= score <= 81  # ~80
```

---

## 3. Integration Tests

```python
# tests/integration/test_auth_api.py
import pytest
from httpx import AsyncClient
from app.main import app

@pytest.fixture
async def async_client():
    async with AsyncClient(app=app, base_url="http://test") as client:
        yield client

class TestAuthAPI:

    async def test_login_returns_jwt(self, async_client, test_user):
        """POST /auth/login with valid credentials returns 200 and access_token."""
        response = await async_client.post("/api/v1/auth/login", json={
            "email": test_user.email,
            "password": "TestPass@123"
        })
        assert response.status_code == 200
        data = response.json()
        assert "access_token" in data
        assert data["token_type"] == "Bearer"
        assert data["user"]["role"] == test_user.role

    async def test_login_invalid_credentials(self, async_client):
        """POST /auth/login with wrong password returns 401."""
        response = await async_client.post("/api/v1/auth/login", json={
            "email": "nonexistent@acme.com",
            "password": "WrongPass"
        })
        assert response.status_code == 401
        assert response.json()["code"] == "INVALID_CREDENTIALS"

    async def test_protected_endpoint_without_token(self, async_client):
        """GET /employees without token returns 401."""
        response = await async_client.get("/api/v1/employees")
        assert response.status_code == 401

    async def test_employee_access_denied_for_wrong_role(self, async_client, employee_token):
        """Employee cannot access admin-only endpoints."""
        response = await async_client.get(
            "/api/v1/analytics/org",
            headers={"Authorization": f"Bearer {employee_token}"}
        )
        assert response.status_code == 403

# tests/integration/test_employees_api.py
class TestEmployeesAPI:

    async def test_create_employee_success(self, async_client, hr_manager_token, department):
        response = await async_client.post(
            "/api/v1/employees",
            headers={"Authorization": f"Bearer {hr_manager_token}"},
            json={
                "first_name": "John",
                "last_name": "Doe",
                "email": "john.doe@acme.com",
                "job_title": "Software Engineer",
                "department_id": str(department.id),
                "career_level": "mid",
                "hire_date": "2026-01-15"
            }
        )
        assert response.status_code == 201
        data = response.json()
        assert data["email"] == "john.doe@acme.com"
        assert data["id"].startswith("ACME-")

    async def test_create_employee_duplicate_email(self, async_client, hr_manager_token, existing_employee):
        response = await async_client.post(
            "/api/v1/employees",
            headers={"Authorization": f"Bearer {hr_manager_token}"},
            json={"email": existing_employee.email, ...}
        )
        assert response.status_code == 409

    async def test_employee_soft_delete(self, async_client, hr_manager_token, employee):
        response = await async_client.delete(
            f"/api/v1/employees/{employee.id}",
            headers={"Authorization": f"Bearer {hr_manager_token}"}
        )
        assert response.status_code == 204

        # Verify not in active list
        list_resp = await async_client.get(
            "/api/v1/employees",
            headers={"Authorization": f"Bearer {hr_manager_token}"}
        )
        ids = [e["id"] for e in list_resp.json()["data"]]
        assert employee.id not in ids
```

---

## 4. E2E Tests (Playwright)

### Critical User Journeys

```typescript
// tests/e2e/auth.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Authentication', () => {
  test('Employee can log in and see dashboard', async ({ page }) => {
    await page.goto('/auth/login');
    await page.fill('[data-testid="email-input"]', 'employee@acme.com');
    await page.fill('[data-testid="password-input"]', 'TestPass@123');
    await page.click('[data-testid="login-button"]');
    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('[data-testid="welcome-message"]')).toBeVisible();
  });

  test('Invalid credentials show error message', async ({ page }) => {
    await page.goto('/auth/login');
    await page.fill('[data-testid="email-input"]', 'bad@acme.com');
    await page.fill('[data-testid="password-input"]', 'wrongpass');
    await page.click('[data-testid="login-button"]');
    await expect(page.locator('[data-testid="error-alert"]'))
      .toContainText('Invalid email or password');
  });
});

// tests/e2e/performance-review.spec.ts
test.describe('Performance Review Flow', () => {
  test('Employee can complete self-assessment', async ({ page }) => {
    await loginAs(page, 'employee');
    await page.goto('/performance/reviews/current');
    await page.fill('[data-testid="self-rating"]', '4');
    await page.fill('[data-testid="self-assessment-text"]',
      'I delivered all Q2 goals ahead of schedule and mentored two junior team members...'
    );
    await page.click('[data-testid="submit-self-assessment"]');
    await page.click('[data-testid="confirm-submit"]');
    await expect(page.locator('[data-testid="review-status-badge"]'))
      .toContainText('Self Assessment Submitted');
  });

  test('Manager can submit rating after employee self-assessment', async ({ page }) => {
    await loginAs(page, 'manager');
    await page.goto('/performance/reviews');
    await page.click('[data-testid="review-sarah-johnson"]');
    await expect(page.locator('[data-testid="self-assessment-section"]')).toBeVisible();
    await page.fill('[data-testid="manager-rating"]', '4');
    await page.fill('[data-testid="manager-feedback"]',
      'Sarah delivered excellent results. Strong technical skills demonstrated throughout Q2...'
    );
    await page.click('[data-testid="submit-manager-review"]');
    await expect(page.locator('[data-testid="success-toast"]'))
      .toContainText('Review submitted');
  });
});

// tests/e2e/idp.spec.ts
test.describe('IDP Workflow', () => {
  test('Employee can create and submit IDP for approval', async ({ page }) => {
    await loginAs(page, 'employee');
    await page.goto('/development');
    await page.click('[data-testid="create-idp-button"]');
    await page.fill('[data-testid="idp-title"]', 'FY26 Development Plan');
    await page.fill('[data-testid="idp-start-date"]', '2026-01-01');
    await page.fill('[data-testid="idp-target-date"]', '2026-12-31');
    await page.click('[data-testid="save-idp"]');
    // Add item
    await page.click('[data-testid="add-idp-item"]');
    await page.fill('[data-testid="item-title"]', 'Complete System Design Course');
    await page.fill('[data-testid="item-target-date"]', '2026-06-30');
    await page.click('[data-testid="save-item"]');
    // Submit
    await page.click('[data-testid="submit-idp"]');
    await expect(page.locator('[data-testid="idp-status"]')).toContainText('Submitted');
  });
});
```

---

## 5. API Contract Tests (Postman/Newman)

```json
// postman/auth-collection.json (excerpt)
{
  "name": "POST /auth/login — valid credentials",
  "request": {
    "method": "POST",
    "url": "{{baseUrl}}/auth/login",
    "body": {"email": "{{testEmail}}", "password": "{{testPassword}}"}
  },
  "tests": [
    "pm.test('Status 200', () => pm.response.to.have.status(200))",
    "pm.test('Has access_token', () => pm.expect(pm.response.json()).to.have.property('access_token'))",
    "pm.test('Token is Bearer', () => pm.expect(pm.response.json().token_type).to.equal('Bearer'))",
    "pm.environment.set('accessToken', pm.response.json().access_token)"
  ]
}
```

Run collection:
```bash
newman run postman/acme-hrms-collection.json \
  --environment postman/dev-environment.json \
  --reporters cli,junit \
  --reporter-junit-export results/api-tests.xml
```

---

## 6. Performance Tests (Locust)

```python
# tests/performance/locustfile.py
from locust import HttpUser, task, between

class HRMSUser(HttpUser):
    wait_time = between(1, 3)
    token = None

    def on_start(self):
        resp = self.client.post("/api/v1/auth/login", json={
            "email": "load_test_user@acme.com",
            "password": "LoadTest@123"
        })
        self.token = resp.json().get("access_token")
        self.headers = {"Authorization": f"Bearer {self.token}"}

    @task(5)
    def get_dashboard(self):
        self.client.get("/api/v1/analytics/dashboard/summary", headers=self.headers)

    @task(4)
    def list_employees(self):
        self.client.get("/api/v1/employees?page=1&page_size=20", headers=self.headers)

    @task(3)
    def get_employee_detail(self):
        self.client.get("/api/v1/employees/ACME-20260115-0001", headers=self.headers)

    @task(2)
    def list_notifications(self):
        self.client.get("/api/v1/notifications?is_read=false", headers=self.headers)

    @task(1)
    def get_performance_history(self):
        self.client.get("/api/v1/performance/reviews/history/ACME-20260115-0001", headers=self.headers)
```

Run: `locust -f tests/performance/locustfile.py --headless -u 500 -r 10 --run-time 5m --host https://api-dev.acme-hrms.com`

**Pass Criteria:** P95 < 500ms at 500 concurrent users; error rate < 0.5%

---

## 7. Security Tests

| Test | Tool | Frequency | Pass Criteria |
|---|---|---|---|
| SAST | Bandit (Python) | Every PR | Zero HIGH severity findings |
| Dependency CVE | Dependabot | Daily | No critical/high unpatched CVEs |
| Secret Scan | Trufflehog | Every commit | No secrets in code |
| DAST | OWASP ZAP | Quarterly | No OWASP Top 10 findings |
| Auth bypass | Manual + automated Postman | Every release | No auth bypass possible |
| Pen test | Third-party firm | Annual | No critical/high findings unresolved |

---

## 8. UAT Test Cases

| ID | Scenario | Steps | Expected Result | Tester Role |
|---|---|---|---|---|
| UAT-01 | HR creates review cycle | Login as HR → Performance → Cycles → New Cycle → Fill form → Submit | Cycle created with status 'Draft' | HR Manager |
| UAT-02 | Employee self-assessment | Login as Employee → Review → Start Self-Assessment → Rate + comment → Submit | Status = 'Self Assessment Submitted', Manager notified | Employee |
| UAT-03 | Manager rates direct report | Login as Manager → Team Reviews → Select report → Rate + feedback → Submit | Rating saved, report notified | Manager |
| UAT-04 | Skill gap analysis | Login as HR → Competencies → Gap Analysis → Select dept | Gap heatmap shows color-coded gaps | HR Manager |
| UAT-05 | IDP approval flow | Employee creates IDP → Manager approves → Employee sees 'Active' | Status transitions correctly; emails sent | Employee + Manager |
| UAT-06 | CSV export | Login as HR → Analytics → Org Dashboard → Export CSV | CSV downloaded with correct data and headers | HR Manager |
| UAT-07 | Search employee | Login as HR → Employees → Search "Sarah" | Returns Sarah's profile within 2 seconds | HR Manager |
| UAT-08 | Mobile responsiveness | Open platform on iPhone 13 (375px) | All pages usable; nav accessible via hamburger | Any User |
| UAT-09 | Promotion readiness | Login as HR → Analytics → Promotion Readiness | Employees scored and tiered correctly | HR Manager |
| UAT-10 | Role access control | Login as Employee → Try to access /analytics/org | 403 Forbidden message displayed | Employee |

---

## 9. Regression Testing

After each release, run the following automated regression suite:

```bash
# scripts/regression.sh
#!/bin/bash
set -e
ENV=${1:-staging}

echo "Running regression suite against $ENV..."

# API contract tests
newman run postman/acme-hrms-collection.json \
  --environment "postman/$ENV-environment.json"

# E2E critical paths
npx playwright test tests/e2e/ \
  --project=chromium \
  --base-url="https://app-$ENV.acme-hrms.com"

# Performance baseline
locust -f tests/performance/locustfile.py \
  --headless -u 100 -r 5 --run-time 2m \
  --host "https://api-$ENV.acme-hrms.com"

echo "Regression suite complete."
```
