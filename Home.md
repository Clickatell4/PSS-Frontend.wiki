Welcome to the PSS-Frontend wiki!
# PSS Frontend Documentation

Welcome to the **Personal Support System (PSS)** frontend documentation! This comprehensive guide will help you understand, navigate, and contribute to the PSS React application as you take over development.

---

## Project Status & Handover

**Current State:** The project is being handed over to new developers. All outstanding frontend tasks have been migrated from Jira to GitHub Issues (#8-#63).

**Production Deadline:** March 31, 2026

**What's Done:**
- Core authentication system with JWT
- Basic dashboard structure
- Intake form implementation
- API service layer
- Basic routing setup
- API versioning support (SCRUM-79)

**What Needs Work:**
- 56 open issues covering security, accessibility, testing, and features
- Full WCAG 2.1 AA compliance
- POPIA compliance features
- Comprehensive testing suite
- Production deployment pipeline

---

## Quick Navigation

| Section | Description |
|---------|-------------|
| [Getting Started](Getting-Started) | Setup your development environment and run the project |
| [Project Roadmap](Project-Roadmap) | Complete breakdown of all 56 issues and implementation plan |
| [Architecture](Architecture) | Technical architecture, patterns, and design decisions |
| [Development Guide](Development-Guide) | Contributing, coding standards, and PR process |
| [Issue Categories](Issue-Categories) | Issues organized by priority and category |

---

## About PSS Frontend

The PSS Frontend is a **React-based web application** designed to support CAPACITI students with disabilities. It provides:

- Secure authentication and authorization
- Comprehensive student intake forms
- Medical and personal information management
- Admin dashboards for support staff
- WCAG 2.1 AA accessibility compliance (in progress)
- POPIA (South African data protection) compliance (in progress)

---

## Tech Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| **React** | 19.1.1 | UI framework |
| **Vite** | 7.1.2 | Build tool & dev server |
| **React Router** | 7.9.1 | Client-side routing |
| **Tailwind CSS** | 4.1.13 | Styling framework |
| **Axios** | 1.12.2 | HTTP client |
| **React Hook Form** | 7.62.0 | Form management |
| **Yup** | 1.7.0 | Schema validation |
| **DOMPurify** | 3.3.1 | XSS protection |
| **React Hot Toast** | 2.6.0 | Notifications |

---

## Quick Start for New Developers

### 1. First Steps
Start with [Getting Started](Getting-Started) to get your local environment running in minutes.

### 2. Understand the Backlog
Review the [Project Roadmap](Project-Roadmap) to see all 56 issues and understand priorities.

### 3. Learn the Architecture
Read the [Architecture](Architecture) guide to understand how everything works together.

### 4. Start Contributing
Follow the [Development Guide](Development-Guide) to make your first contribution safely.

---

## Critical Priorities

Based on the issue backlog, focus on these areas first:

### Highest Priority
1. **Testing Framework** (#21) - Setup Jest + React Testing Library
2. **Security** (#14, #53, #54) - Fix token refresh race condition, implement secure JWT storage

### High Priority
3. **E2E Testing** (#19) - Setup Playwright/Cypress
4. **Error Handling** (#28, #29) - Centralized error handling and loading states
5. **Accessibility** (#43-#45) - Keyboard navigation and screen reader support

### Medium Priority
6. **API Integration** (#15-#17) - Caching, deduplication, timeout handling
7. **UX Enhancements** (#8-#13) - Mobile responsiveness, dark mode, form improvements
8. **POPIA Compliance** (#46-#49) - Consent management, data export, privacy features

---

## Project Goals

### Security First
- Secure JWT token management
- XSS and CSRF protection
- Input validation and sanitization
- HTTPS enforcement in production

### Accessibility
- WCAG 2.1 AA compliance
- Screen reader support
- Keyboard navigation
- High contrast modes

### Privacy & Compliance
- POPIA compliance
- User consent management
- Data export capabilities
- Secure handling of medical information

---

## Repository Structure

```
PSS-Frontend/
├── src/
│   ├── components/        # React components by feature
│   │   ├── auth/         # Authentication
│   │   ├── dashboard/    # Dashboard
│   │   ├── intake/       # Intake forms
│   │   ├── journal/      # Journal entries
│   │   ├── admin/        # Admin features
│   │   ├── common/       # Shared components
│   │   └── ui/           # Base UI components
│   ├── hooks/            # Custom React hooks
│   ├── services/         # API services
│   ├── context/          # React Context providers
│   ├── utils/            # Helper functions
│   └── styles/           # Additional CSS
├── public/               # Static assets
├── scripts/              # Build/validation scripts
└── wiki-docs/            # This documentation
```

---

## Important Links

| Resource | Link |
|----------|------|
| **GitHub Repository** | [PSS-Frontend](https://github.com/TofSas22/PSS-Frontend) |
| **GitHub Issues** | [All Issues](https://github.com/TofSas22/PSS-Frontend/issues) |
| **Backend Repository** | PSS-Backend (separate repo) |
| **Original Jira** | [SCRUM Board](https://capaciti-pss-team.atlassian.net/jira/software/projects/SCRUM/board) |
| **Production Backend** | https://pss-backend-production-adc4.up.railway.app |

---

## Getting Help

### Common Issues
- **Build Errors**: Check [Getting Started](Getting-Started) troubleshooting section
- **Authentication Issues**: Review [Architecture](Architecture) authentication flow
- **PR Rejections**: Ensure you've followed [Development Guide](Development-Guide) checklist

### Original Developer
- **Name**: Tofiek Sasman
- **GitHub**: [@TofSas22](https://github.com/TofSas22)
- **Contact**: Available for questions during transition period

---

## Next Steps

1. **Set up your environment**: [Getting Started](Getting-Started)
2. **Review the roadmap**: [Project Roadmap](Project-Roadmap)
3. **Pick your first issue**: Start with issues labeled "good first issue"
4. **Learn the architecture**: [Architecture](Architecture)
5. **Make your first PR**: [Development Guide](Development-Guide)

---

**Last Updated:** January 11, 2026
**Status:** Active Development - Handover in Progress
**Target Completion:** March 31, 2026
