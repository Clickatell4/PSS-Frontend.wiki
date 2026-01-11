# Architecture

Technical architecture, design patterns, and implementation details for the PSS Frontend.

---

## Table of Contents

1. [Overview](#overview)
2. [Tech Stack](#tech-stack)
3. [Application Structure](#application-structure)
4. [Authentication Flow](#authentication-flow)
5. [API Integration](#api-integration)
6. [State Management](#state-management)
7. [Routing](#routing)
8. [Component Patterns](#component-patterns)
9. [Security Considerations](#security-considerations)
10. [Performance Optimization](#performance-optimization)

---

## Overview

PSS Frontend is a **Single Page Application (SPA)** built with React 19 and Vite. It follows modern React patterns with hooks and functional components.

### Key Architectural Decisions

- **No Redux**: Using React Context for global state (lightweight app)
- **Functional Components**: All components use hooks (no class components)
- **Feature-Based Structure**: Components organized by feature, not type
- **API Client Pattern**: Centralized API service with interceptors
- **Route-Based Code Splitting**: Lazy loading for optimal performance (planned - #31)

---

## Tech Stack

### Core Framework
```
React 19.1.1              # UI framework
Vite 7.1.2                # Build tool & dev server
React Router 7.9.1        # Client-side routing
```

### State & Data Management
```
React Context API         # Global state
React Hook Form 7.62.0    # Form state management
Yup 1.7.0                 # Schema validation
```

### Styling
```
Tailwind CSS 4.1.13       # Utility-first CSS
Lucide React 0.544.0      # Icon library
```

### HTTP & API
```
Axios 1.12.2              # HTTP client (being replaced by fetch)
Fetch API                 # Native fetch with custom client
```

### Security
```
DOMPurify 3.3.1           # XSS protection
Custom secureStorage      # Token management utilities
```

### Developer Tools
```
ESLint 9.33.0             # Linting
Prettier (recommended)    # Code formatting
```

---

## Application Structure

### Directory Organization

```
src/
├── components/              # React components (feature-based)
│   ├── auth/               # Authentication
│   │   ├── Login.jsx
│   │   ├── Register.jsx
│   │   └── PasswordReset.jsx (planned #38)
│   ├── dashboard/          # Dashboard
│   │   ├── Dashboard.jsx
│   │   └── DashboardStats.jsx
│   ├── intake/             # Intake forms
│   │   ├── IntakeForm.jsx
│   │   └── IntakeSteps/
│   ├── journal/            # Journal entries
│   │   ├── JournalList.jsx
│   │   └── JournalEntry.jsx
│   ├── admin/              # Admin features
│   │   ├── AdminDashboard.jsx
│   │   └── AuditLog.jsx (planned #35)
│   ├── common/             # Shared components
│   │   ├── Header.jsx
│   │   ├── Sidebar.jsx
│   │   ├── Footer.jsx
│   │   └── ErrorBoundary.jsx (planned #32)
│   └── ui/                 # Base UI components
│       ├── Button.jsx
│       ├── Input.jsx
│       ├── Select.jsx
│       └── Toast.jsx
├── hooks/                   # Custom React hooks
│   ├── useAuth.js          # Authentication hook
│   ├── useForm.js          # Form utilities
│   └── useApi.js           # API call hook
├── services/                # API services
│   ├── api.js              # API client (fetch-based)
│   ├── auth.js             # Authentication API
│   ├── intake.js           # Intake API
│   └── journal.js          # Journal API
├── context/                 # React Context providers
│   ├── AuthContext.jsx     # Authentication state
│   └── ThemeContext.jsx    # Theme state (planned #9)
├── utils/                   # Helper functions
│   ├── constants.js        # App constants
│   ├── validation.js       # Validation helpers
│   ├── secureStorage.js    # Secure storage utilities
│   └── formatters.js       # Data formatters
├── config/                  # Configuration
│   └── env.js              # Environment config
├── styles/                  # Global styles
│   └── index.css           # Tailwind imports
├── App.jsx                  # Main app component
└── main.jsx                 # Entry point
```

### Component Hierarchy

```
App.jsx
├── AuthProvider (Context)
│   ├── Router
│   │   ├── PublicRoute
│   │   │   ├── Login
│   │   │   └── Register
│   │   └── ProtectedRoute
│   │       ├── Dashboard
│   │       ├── IntakeForm
│   │       ├── Journal
│   │       └── AdminDashboard (role-based)
```

---

## Authentication Flow

### JWT Token-Based Authentication

```
┌─────────────┐
│   Browser   │
└──────┬──────┘
       │ 1. POST /api/auth/login/
       │    { email, password }
       ▼
┌─────────────┐
│   Backend   │
│   (Django)  │
└──────┬──────┘
       │ 2. Returns JWT tokens
       │    { access, refresh }
       ▼
┌─────────────┐
│ localStorage│  ⚠️ Issue #54: Move to httpOnly cookies
│  - access   │
│  - refresh  │
└──────┬──────┘
       │ 3. Add to requests
       │    Authorization: Bearer <token>
       ▼
┌─────────────┐
│  API Calls  │
└──────┬──────┘
       │ 4. Token expired? (401)
       ▼
┌─────────────┐
│   Refresh   │  ⚠️ Issue #14: Race condition
│    Token    │
└─────────────┘
```

### Current Implementation (src/services/api.js:33-94)

```javascript
// Simplified flow
async request(endpoint, options) {
  // 1. Add JWT token to headers
  const token = this.getToken()
  config.headers.Authorization = `Bearer ${token}`

  // 2. Make request
  const response = await fetch(url, config)

  // 3. Handle 401 (token expired)
  if (response.status === 401 && !options.skipRefresh) {
    const refreshed = await this.refreshToken()
    if (refreshed) {
      // Retry with new token
      return this.request(endpoint, { ...options, skipRefresh: true })
    }
  }

  return response.json()
}
```

### Known Issues

1. **Token Refresh Race Condition** (Issue #14)
   - Multiple simultaneous requests can trigger multiple refresh attempts
   - Solution: Implement token refresh queue

2. **localStorage Security** (Issue #54)
   - Tokens stored in localStorage are vulnerable to XSS
   - Solution: Move to httpOnly cookies or secure session storage

---

## API Integration

### API Client Pattern (src/services/api.js)

Custom fetch-based API client with:
- Automatic JWT token injection
- Token refresh handling
- API versioning support (SCRUM-79)
- Version mismatch detection
- Error handling

### Example Usage

```javascript
// In a component
import api from '../services/api'

const fetchProfile = async () => {
  try {
    const data = await api.get('/api/users/profile/')
    setProfile(data)
  } catch (error) {
    console.error('Failed to fetch profile:', error)
  }
}
```

### API Endpoints

```javascript
// Authentication
POST   /api/auth/login/          # Login
POST   /api/auth/register/       # Register
POST   /api/auth/token/refresh/  # Refresh token
POST   /api/auth/logout/         # Logout

// User Profile
GET    /api/users/profile/       # Get profile
PUT    /api/users/profile/       # Update profile
PATCH  /api/users/profile/       # Partial update

// Intake Form
POST   /api/intake/              # Submit intake
GET    /api/intake/{id}/         # Get intake data

// Journal Entries
GET    /api/journal/             # List entries
POST   /api/journal/             # Create entry
GET    /api/journal/{id}/        # Get entry
PUT    /api/journal/{id}/        # Update entry
DELETE /api/journal/{id}/        # Delete entry

// Admin (requires admin role)
GET    /api/admin/users/         # List all users
GET    /api/admin/audit/         # Audit logs (planned #35)
```

### API Versioning (SCRUM-79)

The app supports API versioning via environment variable:

```env
VITE_API_VERSION=v1  # Results in /api/v1/endpoint
VITE_API_VERSION=    # Empty = /api/endpoint (backward compatible)
```

---

## State Management

### React Context API

Global state is managed with React Context. Currently implemented:

#### AuthContext (src/context/AuthContext.jsx)

```javascript
const AuthContext = createContext()

// Provides:
{
  user: null | { id, email, first_name, last_name, role },
  isAuthenticated: boolean,
  isLoading: boolean,
  login: (email, password) => Promise,
  logout: () => void,
  register: (userData) => Promise,
}
```

Usage:
```javascript
import { useAuth } from '../context/AuthContext'

function MyComponent() {
  const { user, isAuthenticated, login } = useAuth()

  if (!isAuthenticated) {
    return <Login />
  }

  return <div>Welcome, {user.first_name}!</div>
}
```

### Local Component State

For component-specific state, use React hooks:

```javascript
// Simple state
const [count, setCount] = useState(0)

// Form state
const { register, handleSubmit } = useForm()

// API call state
const [data, setData] = useState(null)
const [loading, setLoading] = useState(false)
const [error, setError] = useState(null)
```

### Future Considerations

For complex state requirements, consider:
- **TanStack Query** (React Query) - For API caching (#15)
- **Zustand** - Lightweight state management if Context becomes unwieldy

---

## Routing

### React Router v7 Configuration

Routes defined in `src/App.jsx`:

```javascript
import { BrowserRouter, Routes, Route } from 'react-router-dom'

<BrowserRouter>
  <Routes>
    {/* Public routes */}
    <Route path="/login" element={<Login />} />
    <Route path="/register" element={<Register />} />

    {/* Protected routes */}
    <Route element={<ProtectedRoute />}>
      <Route path="/dashboard" element={<Dashboard />} />
      <Route path="/intake" element={<IntakeForm />} />
      <Route path="/journal" element={<Journal />} />
    </Route>

    {/* Admin routes */}
    <Route element={<AdminRoute />}>
      <Route path="/admin" element={<AdminDashboard />} />
    </Route>
  </Routes>
</BrowserRouter>
```

### Route Protection

```javascript
// ProtectedRoute.jsx
function ProtectedRoute() {
  const { isAuthenticated, isLoading } = useAuth()

  if (isLoading) return <Spinner />
  if (!isAuthenticated) return <Navigate to="/login" />

  return <Outlet />
}

// AdminRoute.jsx
function AdminRoute() {
  const { user } = useAuth()

  if (user?.role !== 'admin') return <Navigate to="/dashboard" />

  return <Outlet />
}
```

### Code Splitting (Planned #31)

```javascript
// Lazy load routes
const Dashboard = lazy(() => import('./components/dashboard/Dashboard'))

<Suspense fallback={<Spinner />}>
  <Route path="/dashboard" element={<Dashboard />} />
</Suspense>
```

---

## Component Patterns

### Functional Components with Hooks

All components are functional components using hooks:

```javascript
// Good ✅
function UserProfile() {
  const [user, setUser] = useState(null)
  const { isAuthenticated } = useAuth()

  useEffect(() => {
    fetchUser()
  }, [])

  return <div>{user?.name}</div>
}

// Avoid ❌
class UserProfile extends React.Component {
  // Class components not used in this project
}
```

### Component Composition

```javascript
// Compound component pattern
<Card>
  <Card.Header>
    <Card.Title>Profile</Card.Title>
  </Card.Header>
  <Card.Body>
    <UserInfo />
  </Card.Body>
</Card>
```

### Custom Hooks

Extract reusable logic into custom hooks:

```javascript
// hooks/useApi.js
function useApi(endpoint) {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  useEffect(() => {
    api.get(endpoint)
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false))
  }, [endpoint])

  return { data, loading, error }
}

// Usage
function UserList() {
  const { data: users, loading } = useApi('/api/users/')
  if (loading) return <Spinner />
  return <List items={users} />
}
```

---

## Security Considerations

### Current Implementation

1. **JWT Tokens** - Stored in localStorage (⚠️ Issue #54)
2. **XSS Protection** - DOMPurify for sanitization
3. **CSRF** - Not yet implemented (Issue #53)
4. **Input Validation** - Client-side with Yup

### Security Roadmap

See [Project Roadmap - Phase 3](Project-Roadmap#phase-3-security--compliance-weeks-5-6) for complete security plan.

#### High Priority Security Issues

1. **#54** - Implement secure JWT token storage
2. **#53** - Implement CSRF token handling
3. **#52** - Implement secure file upload with validation
4. **#51** - Add input validation and sanitization
5. **#50** - Implement security headers in production

---

## Performance Optimization

### Current Optimizations

1. **Vite Fast Refresh** - Instant HMR during development
2. **Tree Shaking** - Vite automatically removes unused code
3. **Asset Optimization** - Images and assets optimized by Vite

### Planned Optimizations

See issues:
- **#31** - Code splitting and lazy loading
- **#15** - API response caching strategy
- **#16** - Request deduplication
- **#17** - Performance testing and monitoring

### Best Practices

```javascript
// 1. Memoize expensive computations
const expensiveValue = useMemo(() => computeExpensive(data), [data])

// 2. Memoize callbacks
const handleClick = useCallback(() => {
  doSomething(id)
}, [id])

// 3. Lazy load components
const HeavyComponent = lazy(() => import('./HeavyComponent'))

// 4. Virtualize long lists
import { FixedSizeList } from 'react-window'
```

---

## Development Workflow

### Adding a New Feature

1. **Create feature branch**
   ```bash
   git checkout -b feature/SCRUM-XX-feature-name
   ```

2. **Create components**
   ```
   src/components/feature-name/
   ├── FeatureName.jsx
   ├── FeaturePart.jsx
   └── index.js
   ```

3. **Add service functions**
   ```javascript
   // src/services/feature.js
   export const fetchFeatureData = () => api.get('/api/feature/')
   ```

4. **Add routes**
   ```javascript
   // src/App.jsx
   <Route path="/feature" element={<Feature />} />
   ```

5. **Test locally**
   ```bash
   npm run dev
   ```

6. **Submit PR**
   See [Development Guide](Development-Guide) for PR process

---

## Common Patterns

### API Call Pattern

```javascript
function DataComponent() {
  const [data, setData] = useState(null)
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true)
        const result = await api.get('/api/endpoint/')
        setData(result)
      } catch (err) {
        setError(err.message)
      } finally {
        setLoading(false)
      }
    }

    fetchData()
  }, [])

  if (loading) return <Spinner />
  if (error) return <Error message={error} />
  if (!data) return null

  return <div>{/* render data */}</div>
}
```

### Form Pattern

```javascript
function MyForm() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: yupResolver(schema)
  })

  const onSubmit = async (data) => {
    try {
      await api.post('/api/endpoint/', data)
      toast.success('Success!')
    } catch (error) {
      toast.error(error.message)
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <Input {...register('field')} error={errors.field} />
      <Button type="submit">Submit</Button>
    </form>
  )
}
```

---

## Next Steps

- Review [Development Guide](Development-Guide) for coding standards
- Check [Project Roadmap](Project-Roadmap) for priorities
- Read [Getting Started](Getting-Started) to set up your environment

---

**Last Updated:** January 11, 2026
