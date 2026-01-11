# Getting Started

Get your PSS Frontend development environment up and running in minutes.

---

## Prerequisites

Before you begin, ensure you have:

- **Node.js** 18.0.0 or higher ([Download](https://nodejs.org/))
- **npm** 9.0.0 or higher (comes with Node.js)
- **Git** configured with your GitHub account
- **VS Code** or your preferred editor
- **Basic knowledge** of React, JavaScript, and Git

### Verify Installation

```bash
# Check Node.js version (should be 18+)
node --version

# Check npm version
npm --version

# Check Git
git --version
```

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/TofSas22/PSS-Frontend.git
cd PSS-Frontend
```

### 2. Install Dependencies

```bash
npm install
```

This will install all required packages including React, Vite, Tailwind CSS, and other dependencies.

### 3. Environment Setup

Create your environment configuration:

```bash
# Copy the example environment file
cp .env.example .env
```

Edit the `.env` file with your settings:

```env
# API Configuration
VITE_API_BASE_URL=http://localhost:8000
VITE_API_VERSION=

# Environment
VITE_ENV=development

# Feature Flags
VITE_ENABLE_DEBUG=true
```

**Important Environment Variables:**
- `VITE_API_BASE_URL`: Backend API URL (default: http://localhost:8000)
- `VITE_API_VERSION`: API version prefix (empty for backwards compatibility)
- `VITE_ENV`: Current environment (development/staging/production)

### 4. Start Development Server

```bash
npm run dev
```

The application will be available at: `http://localhost:5173`

---

## Available Scripts

### Development

```bash
# Start development server with hot reload
npm run dev

# Run linting
npm run lint

# Auto-fix linting issues
npm run lint:fix

# Format code with Prettier
npm run format

# Check code formatting
npm run format:check
```

### Build & Production

```bash
# Build for production (includes env and CSP validation)
npm run build

# Preview production build
npm run preview

# Test CSP configuration
npm run test:csp
```

### Validation Scripts

```bash
# Validate environment variables
npm run validate:env

# Validate Content Security Policy
npm run validate:csp
```

---

## Project Structure

```
PSS-Frontend/
├── src/
│   ├── components/          # React components
│   │   ├── auth/           # Login, Register
│   │   ├── dashboard/      # Dashboard components
│   │   ├── intake/         # Intake forms
│   │   ├── journal/        # Journal entries
│   │   ├── admin/          # Admin features
│   │   ├── common/         # Shared components (Header, Sidebar, etc.)
│   │   └── ui/             # Base UI components (Button, Input, etc.)
│   ├── hooks/              # Custom React hooks
│   │   └── useAuth.js      # Authentication hook
│   ├── services/           # API services
│   │   ├── api.js          # Axios instance with interceptors
│   │   └── auth.js         # Authentication API calls
│   ├── context/            # React Context providers
│   │   └── AuthContext.jsx # Authentication context
│   ├── utils/              # Helper functions
│   │   ├── constants.js    # App constants
│   │   └── validation.js   # Validation helpers
│   ├── styles/             # Global styles
│   ├── App.jsx             # Main app component
│   └── main.jsx            # Entry point
├── public/                  # Static assets
├── scripts/                 # Build scripts
├── .env.example            # Environment template
├── vite.config.js          # Vite configuration
├── tailwind.config.js      # Tailwind CSS config
├── package.json            # Dependencies
└── README.md               # Project readme
```

---

## Working with the Backend

### Backend Setup

The PSS Frontend requires the Django backend to be running. See the backend repository for setup instructions.

**Default Backend URL:** `http://localhost:8000`

### API Endpoints

The application connects to these main endpoints:

```
POST   /auth/login/          # User login
POST   /auth/register/       # User registration
POST   /auth/token/refresh/  # Refresh JWT token
GET    /users/profile/       # Get user profile
PUT    /users/profile/       # Update profile
POST   /intake/             # Submit intake form
GET    /intake/{id}/        # Get intake data
POST   /journal/            # Create journal entry
GET    /journal/            # List journal entries
```

### Authentication Flow

1. User logs in via `/auth/login/`
2. Backend returns access and refresh JWT tokens
3. Tokens stored in localStorage (see Issue #54 for planned improvements)
4. Access token sent in Authorization header: `Bearer <token>`
5. Token automatically refreshed when expired (see Issue #14 for race condition fix)

---

## First-Time Setup Checklist

- [ ] Node.js 18+ installed
- [ ] Repository cloned
- [ ] Dependencies installed (`npm install`)
- [ ] `.env` file created and configured
- [ ] Backend server running (optional for some features)
- [ ] Development server started (`npm run dev`)
- [ ] Application loads at http://localhost:5173
- [ ] Can navigate to login page
- [ ] Linting passes (`npm run lint`)

---

## Troubleshooting

### Port Already in Use

If port 5173 is busy:

```bash
npm run dev -- --port 3000
```

Or kill the process using the port:

```bash
# Find the process
lsof -i :5173

# Kill it
kill -9 <PID>
```

### Dependencies Issues

If you encounter dependency errors:

```bash
# Remove node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Clear npm cache
npm cache clean --force

# Reinstall
npm install
```

### Environment Variables Not Working

Ensure environment variables:
- Start with `VITE_` prefix
- Are in `.env` file (not `.env.example`)
- Don't have quotes around values
- Are referenced as `import.meta.env.VITE_VARIABLE_NAME`

### Build Fails

```bash
# Check for linting errors
npm run lint

# Fix auto-fixable issues
npm run lint:fix

# Validate environment
npm run validate:env

# Validate CSP
npm run validate:csp
```

### CORS Errors

If you see CORS errors in the browser console:

1. Ensure backend is running
2. Check `VITE_API_BASE_URL` in `.env`
3. Verify backend CORS settings allow your frontend origin
4. Check backend is running on the correct port

### Hot Module Reload Not Working

```bash
# Stop the dev server
# Clear Vite cache
rm -rf node_modules/.vite

# Restart
npm run dev
```

---

## Editor Setup

### VS Code Extensions (Recommended)

Install these extensions for the best development experience:

- **ES7+ React/Redux/React-Native snippets** - React code snippets
- **ESLint** - Linting integration
- **Prettier** - Code formatting
- **Tailwind CSS IntelliSense** - Tailwind class autocomplete
- **Auto Rename Tag** - Rename paired HTML tags
- **Path Intellisense** - Autocomplete file paths

### VS Code Settings

Add to your `.vscode/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "tailwindCSS.experimental.classRegex": [
    ["clsx\\(([^)]*)\\)", "(?:'|\"|`)([^']*)(?:'|\"|`)"]
  ]
}
```

---

## Browser DevTools

### React DevTools

Install the React Developer Tools browser extension:

- [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- [Firefox](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)

### Useful Browser DevTools Features

- **Components Tab**: Inspect React component tree
- **Network Tab**: Debug API calls
- **Console Tab**: View logs and errors
- **Application Tab**: Inspect localStorage (auth tokens)

---

## Testing Your Setup

### Quick Verification

1. **Home page loads**: Navigate to http://localhost:5173
2. **Routing works**: Click around the app
3. **API calls work**: Try logging in (requires backend)
4. **Hot reload works**: Edit a component and see changes
5. **Styles apply**: Check Tailwind classes are working

### Test API Connection

Create a test file to verify backend connection:

```javascript
// src/utils/testConnection.js
import api from '../services/api';

export const testConnection = async () => {
  try {
    const response = await api.get('/');
    console.log('Backend connected:', response.data);
    return true;
  } catch (error) {
    console.error('Backend connection failed:', error);
    return false;
  }
};
```

---

## Next Steps

Now that you're set up:

1. **Review the codebase**: Explore `src/` directory
2. **Check the roadmap**: See [Project Roadmap](Project-Roadmap) for priorities
3. **Read architecture docs**: Understand the patterns in [Architecture](Architecture)
4. **Pick an issue**: Start with a "good first issue" label
5. **Make your first PR**: Follow [Development Guide](Development-Guide)

---

## Getting Help

- **Check existing issues**: Someone may have encountered the same problem
- **Review the docs**: Read [Architecture](Architecture) and [Development Guide](Development-Guide)
- **Contact the team**: Reach out to Tofiek Sasman during transition period
- **Backend issues**: Check the PSS-Backend repository

---

**Last Updated:** January 11, 2026
