# AICA Project Structure
```
2025-AICA/
│
├── backend/
│   │
│   ├── node_modules/
│   │
│   ├── src/
│   │   │
│   │   ├── config/
│   │   │   └── database.config.ts
│   │   │   └── langchain.config.ts
│   │   │
│   │   ├── controllers/
│   │   │   └── email.controller.ts
│   │   │   └── preferences.controller.ts
│   │   │
│   │   ├── middleware/
│   │   │   └── auth.middleware.ts
│   │   │
│   │   ├── models/
│   │   │   └── user-preferences.model.ts
│   │   │
│   │   ├── routes/
│   │   │   └── email.routes.ts
│   │   │   └── preferences.routes.ts
│   │   │
│   │   ├── services/
│   │   │   └── email.service.ts
│   │   │   └── user-preferences.service.ts
│   │   │
│   │   └── server.ts
│   │
│   ├── .env
│   ├── package-lock.json
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/
│   │
│   ├── .angular/
│   │
│   ├── .vscode/
│   │   ├── extensions.json
│   │   ├── launch.json
│   │   └── tasks.json
│   │
│   ├── node_modules/
│   │
│   ├── public/
│   │   ├── aica_complex-nobg.png
│   │   ├── aica_login.png
│   │
│   ├── src/
│   │   │
│   │   ├── app/
│   │   │   │
│   │   │   ├── models/
│   │   │   │   └── email.model.ts
│   │   │   │
│   │   │   ├── services/
│   │   │   │   └── email.service.ts
│   │   │   │   └── preferences.service.ts
│   │   │   │   └── theme.service.ts
│   │   │   │
│   │   │   ├── app.component.css
│   │   │   ├── app.component.html
│   │   │   └── app.component.ts
│   │   │
│   │   ├── environments/
│   │   │   └── environment.ts
│   │   │
│   │   ├── index.html
│   │   ├── main.ts
│   │   └── styles.css
│   │
│   ├── .editorconfig
│   ├── .gitignore
│   ├── angular.json
│   ├── package-lock.json
│   ├── package.json
│   ├── README.md
│   ├── tailwind.config.js
│   ├── tsconfig.app.json
│   ├── tsconfig.json
│   └── tsconfig.spec.json
│
├── node_modules/
│
├── .gitignore
├── LICENSE
├── package-lock.json
├── package.json
└── README.md
```

---

## 📁 Directory Overview

### **`/backend`**

Node.js/Express backend API with TypeScript, LangChain, and OpenAI integration for AI-powered email generation.

- **`src/config/`** - Configuration files for LangChain and OpenAI model initialization
  - `langchain.config.ts` - Sets up ChatOpenAI model and email generation prompt template
- **`src/controllers/`** - Request handlers for API endpoints
  - `email.controller.ts` - Handles email generation, tones, audiences, and templates endpoints
- **`src/middleware/`** - Express middleware for authentication and authorization
  - `auth.middleware.ts` - Auth0 JWT validation and user extraction middleware
- **`src/routes/`** - API route definitions
  - `email.routes.ts` - Email-related routes (protected and public endpoints)
- **`src/services/`** - Business logic and service layer
  - `email.service.ts` - Core email generation logic using LangChain and OpenAI
- **`src/server.ts`** - Express server setup and configuration
- **`.env`** - Environment variables (API keys, Auth0 config, not in version control)
- **`package.json`** - Backend dependencies and scripts
- **`tsconfig.json`** - TypeScript configuration for backend

### **`/frontend`**

Angular 20 application built with TypeScript, featuring a modern UI with Tailwind CSS.

- **`.vscode/`** - VS Code workspace settings and configurations
  - `extensions.json` - Recommended VS Code extensions
  - `launch.json` - Debugger configuration
  - `tasks.json` - Build and test task definitions
- **`public/`** - Static assets (images, logos)
- **`src/app/`** - Main application source code
  - **`models/`** - TypeScript interfaces and type definitions
    - `email.model.ts` - Data models for emails, tones, audiences, templates
  - **`services/`** - HTTP services for API communication
    - `email.service.ts` - Frontend service for backend API calls
  - `app.component.css` - Component-specific styles and animations
  - `app.component.html` - Main application template and UI structure
  - `app.component.ts` - Core application logic and state management
- **`environments/`** - Environment-specific configuration
  - `environment.ts` - Development environment settings (API URL, Auth0 config)
- **`index.html`** - Root HTML file
- **`main.ts`** - Application entry point and bootstrap configuration
- **`styles.css`** - Global styles and Tailwind CSS imports
- **`.editorconfig`** - Editor configuration for consistent code formatting
- **`.gitignore`** - Git ignore patterns for frontend
- **`angular.json`** - Angular CLI configuration
- **`package.json`** - Frontend dependencies and npm scripts
- **`tailwind.config.js`** - Tailwind CSS configuration
- **`tsconfig.*.json`** - TypeScript configurations for app, specs, and base settings

### **Root Directory**

- **`.gitignore`** - Global git ignore patterns (environment files, dependencies, system files)
- **`package.json`** - Root-level scripts for running both backend and frontend concurrently
- **`README.md`** - Project documentation, setup instructions, and tech stack overview

---

## ⚙️ Configuration Files

| File | Purpose |
|------|---------|
| **Backend** | |
| `backend/.env` | Environment variables (OpenAI API key, Auth0 credentials, server config) |
| `backend/package.json` | Backend dependencies (Express, LangChain, Auth0) and scripts |
| `backend/tsconfig.json` | TypeScript compiler options for Node.js backend |
| **Frontend** | |
| `frontend/angular.json` | Angular CLI project configuration |
| `frontend/package.json` | Frontend dependencies (Angular, Auth0, Lucide icons) and scripts |
| `frontend/tsconfig.json` | Root TypeScript configuration |
| `frontend/tsconfig.app.json` | App-specific TypeScript settings |
| `frontend/tsconfig.spec.json` | Test-specific TypeScript settings |
| `frontend/tailwind.config.js` | Tailwind CSS customization |
| `frontend/.editorconfig` | Code editor formatting rules |
| **Root** | |
| `package.json` | Monorepo scripts for running both servers concurrently |
| `.gitignore` | Files and folders excluded from version control |

---

## 🔑 Key Features by Directory

### Backend Architecture
- **RESTful API** with Express.js
- **JWT Authentication** via Auth0
- **AI Integration** using LangChain and OpenAI GPT-4o-mini
- **Custom Prompt Engineering** for professional email generation
- **Request Validation** and error handling middleware
- **Health Check** endpoint for monitoring

### Frontend Architecture
- **Standalone Angular 20** components
- **Reactive State Management** with RxJS observables
- **Auth0 Integration** for secure authentication
- **Tailwind CSS** for responsive, modern UI design
- **Lucide Icons** for consistent iconography
- **Real-time Validation** and error feedback
- **Custom Tone & Audience** support with dynamic inputs

### Authentication Flow
1. Frontend initiates Auth0 login via redirect
2. User authenticates with Auth0 (Google, Microsoft, GitHub, Apple, email/password)
3. Auth0 returns JWT access token
4. Frontend stores token and includes it in API requests
5. Backend validates JWT via Auth0 middleware
6. Protected endpoints require valid authentication

### AI Email Generation Flow
1. User inputs email request with selected tone and audience
2. Frontend validates input and sends request to backend with JWT token
3. Backend authenticates request via Auth0 middleware
4. Backend formats prompt using LangChain template
5. OpenAI GPT-4o-mini generates professional email
6. Backend returns formatted email to frontend
7. Frontend displays email with copy-to-clipboard functionality

---