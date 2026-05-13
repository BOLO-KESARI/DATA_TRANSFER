# Frontend Design Document
# Employee Performance & Development Management Platform
# ACME Inc. | React.js + Material UI | Version 1.0

---

## 1. Technology Stack

| Library | Version | Purpose |
|---|---|---|
| React | 18.x | Core UI framework |
| Vite | 5.x | Build tool / dev server |
| React Router | 6.x | Client-side routing |
| Material UI (MUI) | 5.x | Component library |
| TanStack React Query | 5.x | Server state + caching |
| Zustand | 4.x | Global client state |
| Axios | 1.x | HTTP client |
| React Hook Form | 7.x | Form management |
| Zod | 3.x | Schema validation |
| Recharts | 2.x | Data visualization |
| date-fns | 3.x | Date utilities |

---

## 2. Folder Structure

```
frontend/src/
├── api/                        # Axios API layer
│   ├── client.js               # Configured Axios instance
│   ├── auth.api.js
│   ├── employees.api.js
│   ├── performance.api.js
│   ├── competencies.api.js
│   ├── development.api.js
│   ├── training.api.js
│   └── analytics.api.js
├── components/
│   ├── common/
│   │   ├── DataTable.jsx       # Sortable + paginated table
│   │   ├── StatusBadge.jsx     # Color-coded status chips
│   │   ├── ConfirmDialog.jsx   # Reusable confirm modal
│   │   ├── LoadingSkeleton.jsx # MUI skeleton loaders
│   │   ├── EmptyState.jsx      # Empty placeholder with icon
│   │   ├── ErrorBoundary.jsx   # React error boundary
│   │   ├── PageHeader.jsx      # Title + breadcrumbs + actions
│   │   ├── RatingStars.jsx     # 1-5 star rating display
│   │   └── ProgressBar.jsx     # Labelled progress indicator
│   ├── layout/
│   │   ├── AppLayout.jsx       # Shell: sidebar + topbar + outlet
│   │   ├── Sidebar.jsx         # Collapsible, role-aware nav
│   │   ├── TopBar.jsx          # App bar: logo, search, notifs, avatar
│   │   └── AuthLayout.jsx      # Centered auth card layout
│   ├── charts/
│   │   ├── PerformanceDistBar.jsx   # Bar chart: rating distribution
│   │   ├── TrendLineChart.jsx        # Line: perf trend over cycles
│   │   ├── SkillGapHeatmap.jsx       # Heatmap: employee x competency
│   │   ├── PromotionPieChart.jsx     # Pie: readiness tier breakdown
│   │   └── AttritionRiskChart.jsx    # Bar: risk by department
│   └── forms/
│       ├── EmployeeForm.jsx
│       ├── GoalForm.jsx
│       ├── ReviewForm.jsx
│       ├── CompetencyAssessmentForm.jsx
│       ├── IDPForm.jsx
│       ├── IDPItemForm.jsx
│       └── TrainingRecordForm.jsx
├── contexts/
│   ├── AuthContext.jsx          # Auth state provider
│   └── NotificationContext.jsx  # In-app notification state
├── hooks/
│   ├── useAuth.js
│   ├── useEmployees.js          # React Query hooks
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
│   ├── authStore.js             # Zustand: user, token, role
│   └── uiStore.js              # Zustand: sidebar, theme
├── theme/
│   ├── theme.js                 # MUI theme tokens
│   └── globalStyles.js
├── utils/
│   ├── formatters.js            # Date, number, rating formatters
│   ├── permissions.js           # Role check helpers
│   └── validators.js            # Zod schemas
├── App.jsx
└── main.jsx
```

---

## 3. Routing Architecture

```jsx
// App.jsx — Route structure
<RouterProvider router={createBrowserRouter([
  {
    path: '/',
    element: <AuthGuard><AppLayout /></AuthGuard>,
    children: [
      { index: true, element: <Navigate to="/dashboard" /> },
      { path: 'dashboard', element: <DashboardPage /> },
      {
        path: 'employees',
        children: [
          { index: true, element: <RoleGuard roles={['admin','hr_manager','manager']}><EmployeeListPage /></RoleGuard> },
          { path: ':id', element: <EmployeeDetailPage /> },
          { path: 'new', element: <RoleGuard roles={['admin','hr_manager']}><EmployeeFormPage /></RoleGuard> },
          { path: ':id/edit', element: <RoleGuard roles={['admin','hr_manager']}><EmployeeFormPage /></RoleGuard> },
        ]
      },
      {
        path: 'performance',
        children: [
          { path: 'cycles', element: <ReviewCyclesPage /> },
          { path: 'goals', element: <GoalsPage /> },
          { path: 'reviews/:id', element: <ReviewFormPage /> },
          { path: 'history/:employeeId', element: <PerformanceHistoryPage /> },
        ]
      },
      {
        path: 'competencies',
        children: [
          { path: 'framework', element: <CompetencyFrameworkPage /> },
          { path: 'matrix', element: <SkillMatrixPage /> },
          { path: 'gap-analysis/:employeeId', element: <GapAnalysisPage /> },
        ]
      },
      {
        path: 'development',
        children: [
          { index: true, element: <IDPListPage /> },
          { path: ':id', element: <IDPDetailPage /> },
        ]
      },
      {
        path: 'training',
        children: [
          { index: true, element: <TrainingListPage /> },
          { path: 'certifications', element: <CertificationsPage /> },
        ]
      },
      {
        path: 'analytics',
        children: [
          { path: 'org', element: <RoleGuard roles={['admin','hr_manager']}><OrgDashboardPage /></RoleGuard> },
          { path: 'team', element: <RoleGuard roles={['admin','hr_manager','manager']}><TeamDashboardPage /></RoleGuard> },
          { path: 'attrition', element: <RoleGuard roles={['admin','hr_manager']}><AttritionRiskPage /></RoleGuard> },
        ]
      },
    ]
  },
  {
    path: '/auth',
    element: <AuthLayout />,
    children: [
      { path: 'login', element: <LoginPage /> },
      { path: 'forgot-password', element: <ForgotPasswordPage /> },
      { path: 'reset-password', element: <ResetPasswordPage /> },
    ]
  },
  { path: '*', element: <NotFoundPage /> }
])} />
```

---

## 4. API Service Layer

### Axios Client (`api/client.js`)
```javascript
import axios from 'axios';
import { useAuthStore } from '../store/authStore';

const apiClient = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL,
  timeout: parseInt(import.meta.env.VITE_API_TIMEOUT),
  withCredentials: true,  // sends HttpOnly refresh cookie
});

// Request interceptor: attach access token
apiClient.interceptors.request.use((config) => {
  const token = useAuthStore.getState().accessToken;
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

// Response interceptor: handle 401, refresh token
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    const original = error.config;
    if (error.response?.status === 401 && !original._retry) {
      original._retry = true;
      try {
        const { data } = await apiClient.post('/auth/refresh');
        useAuthStore.getState().setAccessToken(data.access_token);
        original.headers.Authorization = `Bearer ${data.access_token}`;
        return apiClient(original);
      } catch {
        useAuthStore.getState().logout();
        window.location.href = '/auth/login';
      }
    }
    return Promise.reject(error);
  }
);

export default apiClient;
```

### Example API Module (`api/employees.api.js`)
```javascript
import client from './client';

export const employeesApi = {
  list: (params) => client.get('/employees', { params }),
  getById: (id) => client.get(`/employees/${id}`),
  create: (data) => client.post('/employees', data),
  update: (id, data) => client.put(`/employees/${id}`, data),
  deactivate: (id) => client.delete(`/employees/${id}`),
  getDirectReports: (id) => client.get(`/employees/${id}/direct-reports`),
};
```

---

## 5. Custom Hooks (React Query)

```javascript
// hooks/useEmployees.js
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { employeesApi } from '../api/employees.api';

export const EMPLOYEE_KEYS = {
  all: ['employees'],
  list: (params) => ['employees', 'list', params],
  detail: (id) => ['employees', 'detail', id],
};

export function useEmployees(params) {
  return useQuery({
    queryKey: EMPLOYEE_KEYS.list(params),
    queryFn: () => employeesApi.list(params).then(r => r.data),
    staleTime: 5 * 60 * 1000,  // 5 minutes
  });
}

export function useEmployee(id) {
  return useQuery({
    queryKey: EMPLOYEE_KEYS.detail(id),
    queryFn: () => employeesApi.getById(id).then(r => r.data),
    enabled: !!id,
  });
}

export function useCreateEmployee() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: employeesApi.create,
    onSuccess: () => qc.invalidateQueries({ queryKey: EMPLOYEE_KEYS.all }),
  });
}

export function useUpdateEmployee(id) {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (data) => employeesApi.update(id, data),
    onSuccess: () => {
      qc.invalidateQueries({ queryKey: EMPLOYEE_KEYS.detail(id) });
      qc.invalidateQueries({ queryKey: EMPLOYEE_KEYS.all });
    },
  });
}
```

---

## 6. Global State (Zustand)

```javascript
// store/authStore.js
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

export const useAuthStore = create(
  persist(
    (set) => ({
      user: null,
      accessToken: null,
      isAuthenticated: false,
      setUser: (user) => set({ user, isAuthenticated: true }),
      setAccessToken: (token) => set({ accessToken: token }),
      logout: () => set({ user: null, accessToken: null, isAuthenticated: false }),
    }),
    {
      name: 'acme-hrms-auth',
      partialize: (state) => ({ user: state.user }),  // don't persist token
    }
  )
);

// store/uiStore.js
export const useUIStore = create((set) => ({
  sidebarOpen: true,
  darkMode: false,
  toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
  toggleDarkMode: () => set((s) => ({ darkMode: !s.darkMode })),
}));
```

---

## 7. Permission Utilities

```javascript
// utils/permissions.js
export const ROLE_PERMISSIONS = {
  admin: ['*'],
  hr_manager: [
    'employees:read', 'employees:write',
    'performance:read', 'performance:write',
    'competencies:read', 'competencies:write',
    'development:read', 'training:read', 'training:write',
    'analytics:org', 'analytics:team',
  ],
  manager: [
    'employees:read:team', 'performance:read:team', 'performance:write:team',
    'competencies:read', 'competencies:write:team',
    'development:read:team', 'development:write:team',
    'training:read:team', 'training:write:team',
    'analytics:team',
  ],
  employee: [
    'employees:read:self', 'performance:read:self', 'performance:write:self',
    'competencies:read:self', 'development:read:self', 'development:write:self',
    'training:read:self',
  ],
};

export function hasPermission(role, permission) {
  const perms = ROLE_PERMISSIONS[role] || [];
  return perms.includes('*') || perms.includes(permission);
}
```

---

## 8. MUI Theme Configuration

```javascript
// theme/theme.js
import { createTheme } from '@mui/material/styles';

export const theme = createTheme({
  palette: {
    mode: 'light',
    primary:   { main: '#1A56DB', light: '#3F7EE8', dark: '#1145A8' },
    secondary: { main: '#7B3FE4', light: '#9B67EE', dark: '#5A2DB0' },
    success:   { main: '#0E9F6E' },
    warning:   { main: '#FF8800' },
    error:     { main: '#E02424' },
    background: { default: '#F4F6FB', paper: '#FFFFFF' },
  },
  typography: {
    fontFamily: '"Inter", "Roboto", "Helvetica", sans-serif',
    h1: { fontWeight: 700, fontSize: '2rem' },
    h2: { fontWeight: 700, fontSize: '1.5rem' },
    h3: { fontWeight: 600, fontSize: '1.25rem' },
    body1: { fontSize: '0.95rem', lineHeight: 1.6 },
  },
  shape: { borderRadius: 10 },
  components: {
    MuiButton: {
      styleOverrides: {
        root: { textTransform: 'none', fontWeight: 600, borderRadius: 8 },
      },
    },
    MuiCard: {
      styleOverrides: {
        root: { boxShadow: '0 2px 12px rgba(0,0,0,0.08)', borderRadius: 12 },
      },
    },
    MuiDataGrid: {
      styleOverrides: {
        root: { border: 'none' },
      },
    },
  },
});
```

---

## 9. Component Hierarchy Summary

```
AppLayout
├── TopBar
│   ├── Logo
│   ├── GlobalSearch
│   ├── NotificationBell (badge count from useNotifications)
│   └── UserAvatarMenu (role badge, logout)
├── Sidebar
│   ├── NavItem: Dashboard
│   ├── NavItem: Employees [admin, hr_manager, manager]
│   ├── NavSection: Performance
│   │   ├── NavItem: Review Cycles
│   │   ├── NavItem: My Goals
│   │   └── NavItem: Performance History
│   ├── NavSection: Competencies
│   │   ├── NavItem: Skill Matrix [admin, hr_manager, manager]
│   │   └── NavItem: Gap Analysis
│   ├── NavSection: Development
│   │   └── NavItem: My IDP / Team IDPs
│   ├── NavSection: Training
│   │   ├── NavItem: Training Records
│   │   └── NavItem: Certifications
│   └── NavSection: Analytics [admin, hr_manager, manager]
│       ├── NavItem: Org Dashboard [admin, hr_manager]
│       ├── NavItem: Team Dashboard [manager]
│       └── NavItem: Attrition Risk [admin, hr_manager]
└── <Outlet /> (active page component)
```

---

## 10. Error Handling Strategy

| Scenario | Handling |
|---|---|
| Network error | Axios interceptor shows toast: "Connection error. Please try again." |
| 401 Unauthorized | Auto-refresh token; if refresh fails → redirect to `/auth/login` |
| 403 Forbidden | Show inline `403` error page with "Insufficient Permissions" message |
| 404 Not Found | Show `NotFoundPage` component |
| 422 Validation Error | Map `details[]` to React Hook Form `setError()` per field |
| 500 Server Error | Global error toast: "Server error. Our team has been notified." |
| React render error | `ErrorBoundary` catches and shows fallback UI with retry option |

---

## 11. Loading & Empty States

- **Loading**: `LoadingSkeleton` component mimics page layout using MUI `Skeleton`
- **Empty Lists**: `EmptyState` with contextual icon, title, description, and optional CTA button
- **Form Submission**: Buttons show `CircularProgress` spinner; disabled during mutation
- **Optimistic Updates**: React Query `useMutation` with `onMutate`/`onError` for instant UI feedback on toggle operations
