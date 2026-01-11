# Development Guide

Contributing guidelines, coding standards, and PR process for PSS Frontend.

---

## Table of Contents

1. [Git Workflow](#git-workflow)
2. [Coding Standards](#coding-standards)
3. [Component Guidelines](#component-guidelines)
4. [Testing Requirements](#testing-requirements)
5. [Pull Request Process](#pull-request-process)
6. [Code Review Checklist](#code-review-checklist)
7. [Common Mistakes](#common-mistakes)

---

## Git Workflow

### Branch Naming Convention

```bash
feature/SCRUM-XX-short-description   # New features
bugfix/SCRUM-XX-short-description    # Bug fixes
hotfix/SCRUM-XX-short-description    # Urgent production fixes
refactor/SCRUM-XX-short-description  # Code refactoring
docs/SCRUM-XX-short-description      # Documentation
```

**Examples:**
```bash
feature/SCRUM-21-setup-jest
bugfix/SCRUM-14-token-refresh-race-condition
docs/SCRUM-63-api-integration-guide
```

### Branch Workflow

```bash
# 1. Always start from main
git checkout main
git pull origin main

# 2. Create your feature branch
git checkout -b feature/SCRUM-21-setup-jest

# 3. Make your changes and commit regularly
git add .
git commit -m "feat: Add Jest and React Testing Library setup"

# 4. Keep your branch up to date
git fetch origin main
git rebase origin/main

# 5. Push your branch
git push origin feature/SCRUM-21-setup-jest

# 6. Create Pull Request on GitHub
```

### Commit Message Convention

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting, missing semicolons, etc.
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```bash
feat(auth): Add 2FA setup UI

Implements the 2FA setup flow with QR code generation
and verification. Closes #39.

fix(api): Resolve token refresh race condition

Implements request queue to prevent multiple simultaneous
token refresh attempts. Fixes #14.

test(intake): Add unit tests for intake form validation

Adds comprehensive tests for all validation rules.
Part of #20.
```

---

## Coding Standards

### JavaScript/JSX Style Guide

#### Naming Conventions

```javascript
// Components - PascalCase
function UserProfile() {}
const DashboardCard = () => {}

// Functions - camelCase
function fetchUserData() {}
const handleSubmit = () => {}

// Constants - UPPER_SNAKE_CASE
const API_BASE_URL = 'https://api.example.com'
const MAX_RETRY_COUNT = 3

// Private/Internal - prefix with underscore
function _internalHelper() {}

// Boolean variables - use is/has prefix
const isLoading = true
const hasPermission = false
```

#### File Naming

```
Components:     PascalCase.jsx      (UserProfile.jsx)
Utilities:      camelCase.js        (formatDate.js)
Constants:      camelCase.js        (apiConstants.js)
Hooks:          use*.js             (useAuth.js)
Contexts:       *Context.jsx        (AuthContext.jsx)
Services:       camelCase.js        (authService.js)
```

### Code Formatting

**Use Prettier** for consistent formatting:

```bash
# Format all files
npm run format

# Check formatting
npm run format:check
```

**ESLint** for code quality:

```bash
# Check linting
npm run lint

# Auto-fix issues
npm run lint:fix
```

### Import Order

```javascript
// 1. External dependencies
import React, { useState, useEffect } from 'react'
import { useNavigate } from 'react-router-dom'

// 2. Internal modules
import api from '../services/api'
import { useAuth } from '../context/AuthContext'

// 3. Components
import Button from '../components/ui/Button'
import Input from '../components/ui/Input'

// 4. Utilities
import { formatDate } from '../utils/formatters'
import { validateEmail } from '../utils/validation'

// 5. Styles
import '../styles/custom.css'
```

---

## Component Guidelines

### Functional Components

Always use functional components with hooks:

```javascript
// ✅ Good
function UserProfile({ userId }) {
  const [user, setUser] = useState(null)
  const { isAuthenticated } = useAuth()

  useEffect(() => {
    if (isAuthenticated) {
      fetchUser(userId)
    }
  }, [userId, isAuthenticated])

  return <div>{user?.name}</div>
}

// ❌ Avoid - No class components
class UserProfile extends React.Component {
  // Not used in this project
}
```

### Component Structure

```javascript
// Standard component structure
import React, { useState, useEffect } from 'react'
import PropTypes from 'prop-types'

function ComponentName({ prop1, prop2 }) {
  // 1. Hooks
  const [state, setState] = useState(null)
  const context = useContext(SomeContext)

  // 2. Derived state
  const derivedValue = useMemo(() => compute(state), [state])

  // 3. Event handlers
  const handleClick = useCallback(() => {
    doSomething(prop1)
  }, [prop1])

  // 4. Effects
  useEffect(() => {
    fetchData()
  }, [])

  // 5. Early returns
  if (!state) return <Spinner />

  // 6. Main render
  return (
    <div>
      <h1>{prop1}</h1>
      <button onClick={handleClick}>Click</button>
    </div>
  )
}

// 7. PropTypes
ComponentName.propTypes = {
  prop1: PropTypes.string.isRequired,
  prop2: PropTypes.number,
}

// 8. Default props
ComponentName.defaultProps = {
  prop2: 0,
}

export default ComponentName
```

### Accessibility Requirements

All components MUST be accessible:

```javascript
// ✅ Good - Accessible button
<button
  onClick={handleClick}
  aria-label="Close dialog"
  type="button"
>
  <XIcon />
</button>

// ❌ Bad - Not accessible
<div onClick={handleClick}>
  <XIcon />
</div>

// ✅ Good - Form labels
<label htmlFor="email">Email</label>
<input id="email" type="email" />

// ❌ Bad - No label association
<label>Email</label>
<input type="email" />
```

**Accessibility Checklist:**
- [ ] All interactive elements are keyboard accessible
- [ ] All images have alt text
- [ ] Form inputs have associated labels
- [ ] Focus states are visible
- [ ] ARIA labels where needed
- [ ] Color contrast meets WCAG 2.1 AA
- [ ] Screen reader tested

See [Project Roadmap - Phase 4](Project-Roadmap#phase-4-accessibility-wcag-21-aa-weeks-7-8) for full accessibility requirements.

---

## Testing Requirements

### Test Coverage Requirements

- **Unit Tests**: All new functions and utilities (>80% coverage)
- **Component Tests**: All new components
- **Integration Tests**: Critical user flows
- **E2E Tests**: Main user journeys

### Writing Tests

Once #21 (Setup testing framework) is complete:

```javascript
// ComponentName.test.jsx
import { render, screen, fireEvent } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import ComponentName from './ComponentName'

describe('ComponentName', () => {
  it('renders correctly', () => {
    render(<ComponentName prop1="test" />)
    expect(screen.getByText('test')).toBeInTheDocument()
  })

  it('handles click events', async () => {
    const handleClick = jest.fn()
    render(<ComponentName onClick={handleClick} />)

    await userEvent.click(screen.getByRole('button'))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })

  it('shows loading state', () => {
    render(<ComponentName loading={true} />)
    expect(screen.getByRole('status')).toBeInTheDocument()
  })
})
```

### Test Utilities

```javascript
// test/utils/renderWithProviders.js
import { render } from '@testing-library/react'
import { AuthProvider } from '../../src/context/AuthContext'
import { BrowserRouter } from 'react-router-dom'

export function renderWithProviders(ui, options = {}) {
  const Wrapper = ({ children }) => (
    <BrowserRouter>
      <AuthProvider>
        {children}
      </AuthProvider>
    </BrowserRouter>
  )

  return render(ui, { wrapper: Wrapper, ...options })
}
```

### Running Tests

```bash
# Run all tests
npm test

# Run with coverage
npm test -- --coverage

# Run specific test file
npm test ComponentName.test.jsx

# Watch mode
npm test -- --watch
```

---

## Pull Request Process

### Before Creating a PR

**Checklist:**
- [ ] Code is tested locally
- [ ] All tests pass (`npm test`)
- [ ] Linting passes (`npm run lint`)
- [ ] Code is formatted (`npm run format`)
- [ ] Environment validation passes (`npm run validate:env`)
- [ ] CSP validation passes (`npm run validate:csp`)
- [ ] Build succeeds (`npm run build`)
- [ ] No console errors or warnings
- [ ] Accessibility tested (keyboard navigation, screen reader)
- [ ] Tested in multiple browsers (Chrome, Firefox, Safari)
- [ ] Responsive design tested (mobile, tablet, desktop)

### Creating the PR

1. **Push your branch:**
   ```bash
   git push origin feature/SCRUM-21-setup-jest
   ```

2. **Create PR on GitHub** with this template:

```markdown
## Description
Brief description of what this PR does

## Related Issue
Closes #21

## Type of Change
- [ ] Bug fix
- [x] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Added Jest and React Testing Library
- Created test utilities
- Added example component tests
- Updated package.json with test scripts

## Testing
- [ ] Unit tests added/updated
- [ ] All tests passing
- [ ] Manually tested in browser
- [ ] Accessibility tested

## Screenshots (if UI changes)
[Add screenshots here]

## Checklist
- [x] Code follows style guidelines
- [x] Self-reviewed code
- [x] Commented complex code
- [x] Updated documentation
- [x] No new warnings
- [x] Tests added
- [x] All tests passing
```

### PR Title Format

```
[SCRUM-XX] Type: Brief description

Examples:
[SCRUM-21] feat: Setup Jest and React Testing Library
[SCRUM-14] fix: Resolve token refresh race condition
[SCRUM-63] docs: Add API integration guide
```

### After Creating PR

1. **Request review** from team members
2. **Monitor CI/CD** pipeline (once #33 is complete)
3. **Respond to feedback** promptly
4. **Make requested changes** in new commits
5. **Don't force push** after review starts
6. **Squash commits** before merge (if requested)

---

## Code Review Checklist

### As a Reviewer

**Functionality:**
- [ ] Code solves the stated problem
- [ ] Edge cases are handled
- [ ] Error handling is appropriate
- [ ] No obvious bugs

**Code Quality:**
- [ ] Code is readable and maintainable
- [ ] No unnecessary complexity
- [ ] DRY principle followed
- [ ] Appropriate abstractions
- [ ] Good variable/function names

**Testing:**
- [ ] Tests are comprehensive
- [ ] Tests actually test the functionality
- [ ] Edge cases are tested
- [ ] All tests pass

**Security:**
- [ ] No sensitive data in code
- [ ] Input validation present
- [ ] XSS protection applied
- [ ] No SQL injection risks
- [ ] Authentication/authorization correct

**Performance:**
- [ ] No obvious performance issues
- [ ] API calls are optimized
- [ ] Large lists are virtualized
- [ ] Images are optimized
- [ ] Code splitting where appropriate

**Accessibility:**
- [ ] Keyboard navigation works
- [ ] ARIA labels present
- [ ] Color contrast sufficient
- [ ] Screen reader friendly

**Documentation:**
- [ ] Code is well-commented
- [ ] Complex logic explained
- [ ] Props documented
- [ ] README updated if needed

### Review Comments

Be constructive and specific:

```markdown
✅ Good:
"Consider memoizing this calculation with useMemo() since it runs on every render. Example: `const total = useMemo(() => items.reduce(...), [items])`"

❌ Bad:
"This is slow"
```

### Approval Criteria

PR can be merged when:
- [ ] At least 1 approval from team member
- [ ] All comments addressed
- [ ] All checks passing
- [ ] No conflicts with main branch
- [ ] Passes all automated tests

---

## Common Mistakes

### 1. State Management

```javascript
// ❌ Bad - Direct state mutation
const addItem = (item) => {
  items.push(item)
  setItems(items)
}

// ✅ Good - Create new array
const addItem = (item) => {
  setItems([...items, item])
}
```

### 2. Effect Dependencies

```javascript
// ❌ Bad - Missing dependencies
useEffect(() => {
  fetchData(userId)
}, []) // userId is missing!

// ✅ Good - All dependencies listed
useEffect(() => {
  fetchData(userId)
}, [userId])
```

### 3. Async in useEffect

```javascript
// ❌ Bad - Async useEffect
useEffect(async () => {
  const data = await fetchData()
  setData(data)
}, [])

// ✅ Good - Async function inside
useEffect(() => {
  const loadData = async () => {
    const data = await fetchData()
    setData(data)
  }
  loadData()
}, [])
```

### 4. Key Prop in Lists

```javascript
// ❌ Bad - Index as key
{items.map((item, index) => (
  <div key={index}>{item.name}</div>
))}

// ✅ Good - Unique ID as key
{items.map((item) => (
  <div key={item.id}>{item.name}</div>
))}
```

### 5. Inline Functions in JSX

```javascript
// ❌ Bad - Creates new function on every render
<button onClick={() => handleClick(id)}>Click</button>

// ✅ Good - Memoized callback
const handleButtonClick = useCallback(() => {
  handleClick(id)
}, [id])

<button onClick={handleButtonClick}>Click</button>
```

### 6. Environment Variables

```javascript
// ❌ Bad - Direct access
const apiUrl = process.env.API_URL

// ✅ Good - VITE_ prefix and import.meta.env
const apiUrl = import.meta.env.VITE_API_BASE_URL
```

---

## Style Guide Quick Reference

### Component Structure
```javascript
// imports
// component function
// hooks
// derived state
// handlers
// effects
// early returns
// render
// propTypes
// export
```

### Naming
```javascript
Components:     PascalCase
Functions:      camelCase
Constants:      UPPER_SNAKE_CASE
Boolean vars:   isX, hasX
Files:          PascalCase.jsx, camelCase.js
```

### Testing
```javascript
Test files:     ComponentName.test.jsx
Coverage:       >80%
Test structure: describe > it > expect
```

---

## Resources

### Documentation
- [React Docs](https://react.dev)
- [Vite Docs](https://vitejs.dev)
- [Tailwind CSS](https://tailwindcss.com)
- [React Router](https://reactrouter.com)

### Internal Docs
- [Architecture](Architecture)
- [Project Roadmap](Project-Roadmap)
- [Getting Started](Getting-Started)

### Tools
- [ESLint](https://eslint.org)
- [Prettier](https://prettier.io)
- [React DevTools](https://react.dev/learn/react-developer-tools)

---

## Getting Help

### Before Asking
1. Check existing documentation
2. Search GitHub issues
3. Review similar code in the codebase
4. Test your solution thoroughly

### When Asking
Include:
- What you're trying to achieve
- What you've tried
- Error messages (full stack trace)
- Code snippet (minimal reproducible example)
- Environment details

### Where to Ask
- **GitHub Issues**: For bugs and feature requests
- **PR Comments**: For code-specific questions
- **Team Chat**: For quick questions during handover

---

**Last Updated:** January 11, 2026
