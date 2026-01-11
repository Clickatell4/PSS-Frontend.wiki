# Issue Categories

All 56 GitHub issues organized by category, priority, and complexity to help you find the right issue to work on.

---

## Quick Filters

**By Priority:**
- [Highest Priority](#highest-priority-1-issue) (1 issue)
- [High Priority](#high-priority-4-issues) (4 issues)
- [Medium Priority](#medium-priority-48-issues) (48 issues)
- [Low Priority](#low-priority-3-issues) (3 issues)

**By Category:**
- [Testing & QA](#testing--quality-assurance-6-issues) (6 issues)
- [Security](#security--compliance-10-issues) (10 issues)
- [Accessibility](#accessibility-6-issues) (6 issues)
- [API & Performance](#api-integration--performance-7-issues) (7 issues)
- [Error Handling](#error-handling--ux-7-issues) (7 issues)
- [User Experience](#user-experience-enhancements-7-issues) (7 issues)

**By Complexity:**
- [Good First Issues](#good-first-issues) (For newcomers)
- [Quick Wins](#quick-wins) (1-2 days)
- [Medium Tasks](#medium-tasks) (3-5 days)
- [Large Projects](#large-projects) (1-2 weeks)

---

## Highest Priority (1 issue)

### #21 - Setup testing framework (Jest + React Testing Library)
**Type:** Task | **Priority:** Highest | **Complexity:** Medium (3-5 days)

**Why it's critical:**
- MUST be done before any other development
- Establishes testing infrastructure for all future work
- Prevents technical debt

**What to do:**
1. Install Jest and React Testing Library
2. Configure Jest with Vite
3. Create test utilities (render helpers, mock providers)
4. Write example tests
5. Add npm test scripts
6. Document testing guidelines

**Related:** #20, #40, #19

---

## High Priority (4 issues)

### #19 - Setup E2E testing with Playwright or Cypress
**Type:** Task | **Priority:** High | **Complexity:** Large (1 week)

**Why it's important:**
- Critical user flows need E2E coverage
- Catches integration issues unit tests miss
- Required for production confidence

**What to do:**
1. Choose and install Playwright or Cypress
2. Setup test infrastructure
3. Write tests for: login, registration, intake form, journal
4. Integrate with CI/CD pipeline (after #33)
5. Document E2E testing process

**Depends on:** #21 (Testing framework)

---

### #20 - Write unit tests for critical components
**Type:** Task | **Priority:** High | **Complexity:** Large (1 week)

**Components to test:**
- Authentication (Login, Register)
- Intake Form (all steps)
- Journal Entry (create, edit, list)
- Dashboard components
- API service layer (api.js, auth.js)
- Utilities (validation, formatters)

**Target:** >80% code coverage

**Depends on:** #21 (Testing framework)

---

### #22 - Fix memory leak in file upload
**Type:** Bug | **Priority:** High | **Complexity:** Medium (2-3 days)

**Problem:**
- File upload component causes memory leaks
- Affects performance over time

**Investigation needed:**
- Check if file previews are properly cleaned up
- Verify FileReader cleanup
- Check for unsubscribed event listeners
- Test with large files

**Location:** Likely in intake form file upload section

---

### #14 - Fix race condition in token refresh
**Type:** Bug | **Priority:** High | **Complexity:** Medium (3-4 days)

**Problem:**
- Multiple simultaneous API calls trigger multiple token refresh attempts
- Can cause authentication errors

**Solution:**
- Implement token refresh queue
- Ensure only one refresh happens at a time
- Queue pending requests during refresh
- Retry queued requests with new token

**File:** `src/services/api.js:48-76`

---

## Medium Priority (48 issues)

### Testing & Quality Assurance (6 issues)

#### #21 - Setup testing framework
See [Highest Priority](#21---setup-testing-framework-jest--react-testing-library) above

#### #17 - Add performance testing and monitoring
**Complexity:** Medium (3-5 days)

Setup Lighthouse CI, performance budgets, and Web Vitals tracking.

**Tasks:**
- Configure Lighthouse CI
- Set performance budgets
- Add Web Vitals monitoring
- Fail builds if budgets exceeded
- Target: Lighthouse score >90

---

#### #40 - Implement accessibility testing automation
**Complexity:** Medium (2-3 days)

**Tools to integrate:**
- axe-core for automated a11y testing
- eslint-plugin-jsx-a11y
- jest-axe for component tests

**Depends on:** #21, #44

---

### Security & Compliance (10 issues)

#### #54 - Implement secure JWT token storage
**Complexity:** Large (1 week)

**Current problem:**
- Tokens stored in localStorage (vulnerable to XSS)

**Solutions to evaluate:**
- httpOnly cookies (recommended)
- Secure session storage
- Memory-only storage with auto-refresh

**File:** `src/services/api.js`, `src/context/AuthContext.jsx`

---

#### #53 - Implement CSRF token handling
**Complexity:** Medium (3-4 days)

Add CSRF protection for all POST/PUT/DELETE requests.

**Tasks:**
- Get CSRF token from backend
- Add to request headers
- Handle token refresh
- Test with backend CSRF middleware

---

#### #52 - Implement secure file upload with validation
**Complexity:** Large (1 week)

**Requirements:**
- File type validation (whitelist only)
- File size limits
- Malware scanning (backend integration)
- Secure file naming
- Progress indicators
- Error handling

---

#### #51 - Add input validation and sanitization
**Complexity:** Medium (5 days)

**Tasks:**
- DOMPurify integration (already installed)
- Sanitize all user inputs before display
- Enhanced Yup validation schemas
- SQL injection prevention
- XSS prevention

---

#### #50 - Implement security headers in production
**Complexity:** Quick (1 day)

Add security headers to production build:
- Content-Security-Policy
- X-Frame-Options
- X-Content-Type-Options
- Strict-Transport-Security
- Referrer-Policy

**File:** `vite.config.js` or web server config

---

#### #39 - Implement 2FA setup and verification UI
**Complexity:** Large (1 week)

**Features:**
- QR code display for authenticator app
- TOTP code verification
- Backup codes generation and display
- 2FA toggle in settings
- "Trust this device" option

**Backend integration required**

---

#### #38 - Implement complete password reset flow
**Complexity:** Medium (4-5 days)

**Pages needed:**
1. "Forgot password" - email input
2. Email sent confirmation
3. Reset password page (from email link)
4. Success confirmation

**Backend integration required**

---

#### #37 - Implement session management UI
**Complexity:** Medium (3-4 days)

**Features:**
- View active sessions
- Session details (device, location, last active)
- Logout from specific session
- Logout from all sessions
- Mark current session

---

#### #23 - Add session timeout warning
**Complexity:** Quick (1-2 days)

**Features:**
- Detect idle time
- Show warning modal before timeout (e.g., "You'll be logged out in 2 minutes")
- "Stay logged in" button
- Auto-logout after timeout
- Configurable timeout duration

---

### POPIA Compliance & Privacy (4 issues)

#### #49 - Implement consent management UI
**Complexity:** Large (1 week)

**Features:**
- Cookie consent banner
- Granular consent options
- Consent withdrawal
- Consent audit trail
- Privacy policy link

---

#### #48 - Implement data export UI
**Complexity:** Medium (5 days)

**Features:**
- "Download my data" button in settings
- Export to JSON/CSV
- Include all user data
- Progress indicator
- Email delivery option

---

#### #47 - Add data retention notices
**Complexity:** Quick (1-2 days)

**Tasks:**
- Display retention policy
- Show data deletion schedule
- "Request data deletion" option
- Confirmation workflow

---

#### #46 - Implement privacy-by-design features
**Complexity:** Medium (4-5 days)

**Features:**
- Minimal data collection
- Purpose limitation notices
- Data anonymization options
- Privacy-friendly defaults

---

### Accessibility (6 issues)

#### #45 - Implement WCAG 2.1 AA color contrast compliance
**Complexity:** Medium (4-5 days)

**Tasks:**
- Audit all colors
- Fix contrast ratios (<4.5:1 for normal text, <3:1 for large text)
- Update Tailwind theme
- Add color contrast testing

---

#### #44 - Implement comprehensive keyboard navigation
**Complexity:** Large (1 week)

**Requirements:**
- Tab order logical
- Skip to content link
- Focus visible on all interactive elements
- No keyboard traps
- Escape key closes modals
- Arrow keys for custom components

---

#### #43 - Implement screen reader support
**Complexity:** Large (1 week)

**Tasks:**
- Add ARIA labels
- ARIA live regions for dynamic content
- Semantic HTML
- Alt text for images
- Form field descriptions
- Test with NVDA, JAWS, VoiceOver

---

#### #42 - Add text resize and zoom support
**Complexity:** Medium (2-3 days)

**Requirements:**
- Support 200% zoom without horizontal scroll
- Relative units (rem, em) not pixels
- No fixed heights that break on zoom
- Test at 200%, 300%, 400% zoom

---

#### #41 - Add form accessibility improvements
**Complexity:** Medium (3-4 days)

**Tasks:**
- All inputs have labels
- Required fields marked
- Error messages associated with fields
- Fieldset and legend for related inputs
- Autocomplete attributes
- Input type="tel", "email", etc.

---

### API Integration & Performance (7 issues)

#### #15 - Add API response caching strategy
**Complexity:** Large (1 week)

**Options:**
- React Query (TanStack Query) - recommended
- SWR
- Custom caching layer

**Features:**
- Stale-while-revalidate
- Cache invalidation on mutations
- Optimistic updates (#13)

---

#### #16 - Implement request deduplication
**Complexity:** Medium (3-4 days)

**Tasks:**
- Cache GET requests
- Cancel duplicate pending requests
- Debounce search inputs
- Cache invalidation strategy

**File:** `src/services/api.js`

---

#### #26 - Implement request timeout and retry logic
**Complexity:** Medium (2-3 days)

**Features:**
- Configurable timeout (default 30s)
- Exponential backoff retry
- Max retry count (default 3)
- Only retry safe methods (GET)
- Toast notification on timeout

---

#### #25 - Add rate limiting and 429 handling
**Complexity:** Quick (1-2 days)

**Tasks:**
- Detect 429 responses
- Respect Retry-After header
- Show user-friendly message
- Queue requests if rate limited

---

#### #31 - Implement code splitting and lazy loading
**Complexity:** Medium (3-4 days)

**Tasks:**
- Lazy load routes
- Lazy load heavy components
- Suspense boundaries
- Loading states
- Error boundaries
- Prefetching strategies

---

#### #13 - Implement optimistic UI updates
**Complexity:** Medium (4-5 days)

**Where to apply:**
- Journal entry creation
- Profile updates
- Like/favorite actions

**Pattern:**
1. Update UI immediately
2. Make API call
3. Rollback on error
4. Show error message

**Works well with #15 (caching)**

---

### Error Handling & UX (7 issues)

#### #28 - Implement centralized error handling
**Complexity:** Large (1 week)

**Features:**
- Global error handler
- Error categorization (network, auth, validation, server)
- User-friendly error messages
- Error logging (Sentry integration)
- Retry mechanisms

**File:** `src/services/api.js`

---

#### #32 - Implement global error boundary
**Complexity:** Medium (2-3 days)

**Tasks:**
- ErrorBoundary component
- Fallback UI
- Error logging
- Reset functionality
- Granular boundaries for sections

---

#### #27 - Add loading states to all async operations
**Complexity:** Large (1 week)

**Requirements:**
- Loading spinners
- Skeleton screens
- Progress bars for uploads
- Disable buttons during operations
- Consistent loading patterns

---

#### #24 - Implement toast notifications system
**Complexity:** Quick (1-2 days)

**Already installed:** react-hot-toast

**Tasks:**
- Configure toast settings
- Create toast utilities
- Success/error/info/warning styles
- Position, duration settings
- Document usage

---

#### #63 - Create API integration documentation
**Complexity:** Medium (3-4 days)

**Documentation needed:**
- All endpoints
- Request/response formats
- Error codes and handling
- Authentication flow
- Rate limiting
- Examples for each endpoint

---

### User Experience Enhancements (7 issues)

#### #11 - Implement mobile responsive design improvements
**Complexity:** Large (1-2 weeks)

**Requirements:**
- All pages work on 320px width
- Touch-friendly buttons (44px min)
- Mobile navigation menu
- Forms optimized for mobile
- Test on real devices (iOS, Android)

---

#### #12 - Add form auto-save for intake form
**Complexity:** Medium (4-5 days)

**Features:**
- Save to localStorage every 30s
- Resume from saved data
- Clear on successful submit
- "Saved" indicator
- Warn before leaving with unsaved changes

---

#### #10 - Add password strength meter
**Complexity:** Quick (1-2 days)

**Features:**
- Visual strength meter (weak/medium/strong)
- Color-coded (red/yellow/green)
- Requirements checklist
- Accessible for screen readers

---

#### #9 - Implement dark mode support
**Complexity:** Large (1 week)

**Tasks:**
- Dark mode toggle in settings
- Respect system preference
- All pages styled for dark mode
- Maintain WCAG contrast in dark mode
- Persist preference

**Tailwind:** Use `dark:` classes

---

#### #8 - Add breadcrumb navigation
**Complexity:** Quick (1-2 days)

**Features:**
- Breadcrumbs on nested pages
- Clickable navigation links
- Accessible markup
- Mobile-friendly

---

#### #30 - Update HTML meta tags and branding
**Complexity:** Quick (1 day)

**Tasks:**
- Update page titles
- Meta descriptions
- Open Graph tags
- Favicon
- App icons
- Theme colors

**Files:** `index.html`, `vite.config.js`

---

#### #29 - Implement offline fallback and service worker
**Complexity:** Large (1 week)

**Features:**
- Service worker for offline support
- Cache static assets
- Offline page
- Queue failed requests
- Sync when online
- "You are offline" indicator

**Tool:** Workbox

---

### Admin & Features (2 issues)

#### #35 - Implement audit log viewer
**Complexity:** Large (1 week)

**Features:**
- List all audit events
- Filters (user, action, date range)
- Pagination
- Export to CSV
- Event details modal

**Backend integration required**

---

#### #36 - Add email notification preferences UI
**Complexity:** Medium (3-4 days)

**Features:**
- Email preferences page
- Toggle notification types
- Frequency settings (instant, daily, weekly)
- Save preferences
- Test email button

---

### DevOps & Production (3 issues)

#### #33 - Setup frontend CI/CD pipeline
**Complexity:** Large (1 week)

**Tasks:**
- GitHub Actions workflow
- Run tests on PR
- Lint check
- Build verification
- Deploy to staging
- Deploy to production
- Environment secrets

---

## Low Priority (3 issues)

### #18 - Add visual regression testing
**Complexity:** Large (1 week)

Tools: Percy or Chromatic

**Tasks:**
- Setup visual regression tool
- Screenshot key pages
- Mobile and desktop views
- Different themes
- CI integration

---

## Good First Issues

Great for newcomers to the project:

1. **#8** - Add breadcrumb navigation (Quick, 1-2 days)
2. **#24** - Implement toast notifications (Quick, 1-2 days)
3. **#30** - Update HTML meta tags (Quick, 1 day)
4. **#47** - Add data retention notices (Quick, 1-2 days)
5. **#50** - Implement security headers (Quick, 1 day)

---

## Quick Wins

Issues that provide high value with low effort:

1. **#24** - Toast notifications (1-2 days)
2. **#23** - Session timeout warning (1-2 days)
3. **#50** - Security headers (1 day)
4. **#30** - Meta tags and branding (1 day)
5. **#8** - Breadcrumb navigation (1-2 days)
6. **#10** - Password strength meter (1-2 days)

---

## Medium Tasks

Standard issues requiring moderate effort:

- Most issues marked 3-5 days
- Security issues (#51, #52, #53)
- Accessibility issues (#40-#42, #45)
- API integration (#16, #26)

---

## Large Projects

Complex features requiring significant effort:

1. **#21** - Testing framework (MUST DO FIRST)
2. **#19** - E2E testing
3. **#20** - Unit tests
4. **#54** - Secure token storage
5. **#44** - Comprehensive keyboard navigation
6. **#15** - API caching strategy
7. **#11** - Mobile responsive design
8. **#33** - CI/CD pipeline

---

## Dependencies

Some issues should be done in order:

```
#21 → #20, #40, #19 (Testing framework first)
#14 → #54 (Fix race condition before token storage)
#28 → #32 (Centralized errors before error boundary)
#15 → #16 (Caching before deduplication)
#44 → #40 (Keyboard nav before a11y testing)
```

---

## Next Steps

1. **Start with #21** - Setup testing framework (CRITICAL)
2. **Pick by interest** - Choose issues that match your skills
3. **Consider dependencies** - Check if other issues should be done first
4. **Check complexity** - Match your available time

---

**Last Updated:** January 11, 2026
**Total Issues:** 56
**Open Issues:** 56
