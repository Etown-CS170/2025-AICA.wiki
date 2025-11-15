# AICA Local Development Setup

This guide will help you get AICA (AI Communication Assistant) running on your local machine.

---

## Prerequisites

Make sure you have the following installed:
- [Node.js](https://nodejs.org/) (v18 or higher recommended)  
- [npm](https://www.npmjs.com/) (comes with Node.js)  

You will also need accounts for:
- [Auth0](https://auth0.com/) (for authentication)
- [OpenAI](https://platform.openai.com/) (for AI-powered email generation)

Optional but recommended:
- A code editor such as [VS Code](https://code.visualstudio.com/)  

---

## Step 1: Clone the Repository

Open your terminal and clone the project:
```bash
git clone https://github.com/<your-username>/aica.git
```

Navigate into the project folder:
```bash
cd aica
```

---

## Step 2: Install Dependencies

### Backend Dependencies
Navigate to the backend folder and install packages:
```bash
cd backend
npm install
```

### Frontend Dependencies
Navigate to the frontend folder and install packages:
```bash
cd ../frontend
npm install
```

---

## Step 3: Configure Auth0

1. Create an account at [Auth0](https://auth0.com/)
2. Create a new **Single Page Application** in your Auth0 Dashboard
3. Configure the following settings:
   - **Allowed Callback URLs**: `http://localhost:4200`
   - **Allowed Logout URLs**: `http://localhost:4200`
   - **Allowed Web Origins**: `http://localhost:4200`
4. Create a new **API** in your Auth0 Dashboard:
   - **Identifier**: `https://aica-backend-api`
   - Note your **Domain** and **Client ID**

---

## Step 4: Configure Environment Variables

### Backend Configuration

In the `backend` folder, create a `.env` file:
```bash
cd backend
touch .env
```

Add the following variables:
```env
# Server Configuration
PORT=3000
NODE_ENV=development
CORS_ORIGIN=http://localhost:4200

# Auth0 Configuration
AUTH0_DOMAIN=your-auth0-domain.auth0.com
AUTH0_AUDIENCE=https://aica-backend-api

# OpenAI Configuration
OPENAI_API_KEY=sk-your-openai-api-key-here
```

**Important**: Replace `your-auth0-domain` with your actual Auth0 domain and `sk-your-openai-api-key-here` with your OpenAI API key from the [OpenAI Dashboard](https://platform.openai.com/api-keys).

### Frontend Configuration

In the `frontend/src/environments` folder, update `environment.ts`:
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:3000/api',
  auth0: {
    domain: 'your-auth0-domain.auth0.com',
    clientId: 'your-auth0-client-id',
    authorizationParams: {
      redirect_uri: window.location.origin,
      audience: 'https://aica-backend-api'
    },
    cacheLocation: 'localstorage' as const,
    useRefreshTokens: true
  }
};
```

**Important**: Replace `your-auth0-domain` and `your-auth0-client-id` with your actual Auth0 credentials.

---

## Step 5: Start the Backend Server

In the `backend` folder, start the server:
```bash
cd backend
npm run dev
```

You should see:
```
🚀 AICA Backend Server running on port 3000
📧 Environment: development
```

**Keep this terminal running** - your backend API is now active at `http://localhost:3000`.

---

## Step 6: Start the Frontend Application

In a **new terminal window**, navigate to the `frontend` folder and start the Angular development server:
```bash
cd frontend
ng serve
```

Or alternatively:
```bash
npm start
```

By default, the app should be accessible at **http://localhost:4200** in your browser.

---

## Step 7: Test the Application

1. Open your browser and navigate to **http://localhost:4200**
2. Click **Sign In** to authenticate with Auth0
3. Choose your authentication method (Google, Microsoft, GitHub, Apple, or email/password)
4. Once authenticated, you can:
   - Select a tone (Professional, Friendly, Formal, Persuasive) or create a custom tone
   - Select an audience (Professor, Student, Coach, Professional) or specify a custom audience
   - Use quick templates or describe your email needs
   - Generate professional emails powered by OpenAI's GPT-4

---

## Project Structure
```
aica/
├── backend/
│   ├── src/
│   │   ├── config/          # LangChain and OpenAI configuration
│   │   ├── controllers/     # Request handlers
│   │   ├── middleware/      # Auth0 JWT validation
│   │   ├── routes/          # API routes
│   │   ├── services/        # Business logic
│   │   └── server.ts        # Express server setup
│   ├── package.json
│   └── .env                 # Backend environment variables
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── models/      # TypeScript interfaces
│   │   │   ├── services/    # HTTP services
│   │   │   └── app.component.* # Main component
│   │   ├── environments/    # Environment configuration
│   │   └── index.html
│   └── package.json
└── README.md
```

---

---

## Troubleshooting

### Common Issues

- **Backend not starting**: Ensure all environment variables in `.env` are set correctly
- **Authentication issues**: Verify your Auth0 domain, client ID, and audience are correct
- **CORS errors**: Make sure `CORS_ORIGIN` in backend `.env` matches your frontend URL (`http://localhost:4200`)
- **OpenAI API errors**: Check that your API key is valid and has sufficient credits
- **Port conflicts**: 
  - If port 3000 is in use, change `PORT` in backend `.env`
  - If port 4200 is in use, Angular will prompt you to use a different port
- **TypeScript compilation errors**: Run `npm run build` in the backend to check for type errors
- **Module not found errors**: Delete `node_modules` and run `npm install` again in the affected directory

---

## 📝 Development Guidelines

### Backend Development
- Add new routes in `/backend/src/routes`
- Create controllers in `/backend/src/controllers`
- Implement business logic in `/backend/src/services`
- Configure integrations in `/backend/src/config`

### Frontend Development
- Create components in `/frontend/src/app`
- Define models in `/frontend/src/app/models`
- Add services in `/frontend/src/app/services`
- Update environment configs in `/frontend/src/environments`

### Best Practices
- **Type Safety**: Always define TypeScript interfaces for data models
- **Environment Variables**: Never commit `.env` files - use `.env.example` for documentation
- **Code Style**: Follow `.editorconfig` rules for consistent formatting
- **Git Workflow**: Keep `.gitignore` updated to exclude sensitive files and build artifacts

---

## 🔒 Security Notes

**CRITICAL**: Protect sensitive credentials and API keys

- **Backend `.env` file** contains sensitive credentials (OpenAI API key, Auth0 secrets) - **NEVER commit to version control**
- **Frontend environment files** may contain API endpoints - ensure production values are secure
- **API Keys**: All service API keys (OpenAI, Auth0) must be stored in environment variables only
- **Input Validation**: Email processing should validate and sanitize all user inputs
- **JWT Tokens**: Handled securely via Auth0 - tokens are stored in browser localStorage
- **CORS Configuration**: Only allow trusted origins in production

---

## Available Scripts

### Backend
- `npm run dev` - Start backend in development mode with hot reload
- `npm run build` - Compile TypeScript to JavaScript
- `npm start` - Start production server

### Frontend
- `ng serve` or `npm start` - Start development server
- `ng build` - Build for production
- `ng test` - Run unit tests

### Root (Monorepo)
- `npm run dev` - Start both backend and frontend concurrently
- `npm run dev:backend` - Start only the backend server
- `npm run dev:frontend` - Start only the frontend server
- `npm run install:all` - Install dependencies for root, backend, and frontend

---

## Need Help?

If you encounter any issues not covered in this guide, please:

1. Check the console logs in both backend and frontend terminals for specific error messages
2. Verify all environment variables are correctly set and match the required format
3. Ensure you're using compatible Node.js version (v18+)
4. Try clearing `node_modules` and reinstalling: `npm run install:all`
5. Check that both servers are running on the correct ports (backend: 3000, frontend: 4200)
6. Open an issue on the [GitHub repository](https://github.com/Etown-CS170/2025-AICA/issues) with:
   - Detailed error messages
   - Steps to reproduce the issue
   - Your environment (OS, Node version, npm version)

---