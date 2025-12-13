# AICA Local Development Setup

This guide will help you get AICA (AI Communication Assistant) running on your local machine.

---

## Prerequisites

Make sure you have the following installed:
- [Node.js](https://nodejs.org/) (v18 or higher recommended)  
- [npm](https://www.npmjs.com/) (comes with Node.js)  
- [MongoDB](https://www.mongodb.com/try/download/community) (local installation) or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) (cloud database)

You will also need accounts for:
- [Auth0](https://auth0.com/) (for authentication)
- [OpenAI](https://platform.openai.com/) (for AI-powered email generation)
- [Microsoft Azure](https://portal.azure.com/) (for Outlook integration - optional)

Optional but recommended:
- A code editor such as [VS Code](https://code.visualstudio.com/)  
- [MongoDB Compass](https://www.mongodb.com/products/compass) (GUI for MongoDB)

---

## Step 1: Clone the Repository

Open your terminal and clone the project:
```bash
git clone https://github.com/Etown-CS170/2025-AICA.git
```

Navigate into the project folder:
```bash
cd 2025-AICA
```

---

## Step 2: Install Dependencies

### Option 1: Install All Dependencies at Once (Recommended)
From the root directory:
```bash
npm run install:all
```

### Option 2: Install Manually

**Backend Dependencies:**
```bash
cd backend
npm install
```

**Frontend Dependencies:**
```bash
cd ../frontend
npm install
```

**Root Dependencies:**
```bash
cd ..
npm install
```

---

## Step 3: Set Up MongoDB

### Option A: Local MongoDB Installation

1. Install [MongoDB Community Server](https://www.mongodb.com/try/download/community)
2. Start MongoDB:
```bash
   # macOS/Linux
   sudo systemctl start mongod
   
   # Or use MongoDB Compass to start the server
```
3. Your MongoDB URI will be: `mongodb://localhost:27017/aica`

### Option B: MongoDB Atlas (Cloud)

1. Create a free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a new cluster
3. Click "Connect" and choose "Connect your application"
4. Copy your connection string (it will look like):
```
   mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/aica?retryWrites=true&w=majority
```
5. Replace `<username>` and `<password>` with your database credentials

---

## Step 4: Configure Auth0

1. Create an account at [Auth0](https://auth0.com/)
2. Create a new **Single Page Application** in your Auth0 Dashboard
3. Configure the following settings:
   - **Allowed Callback URLs**: `http://localhost:4200`
   - **Allowed Logout URLs**: `http://localhost:4200`
   - **Allowed Web Origins**: `http://localhost:4200`
4. Create a new **API** in your Auth0 Dashboard:
   - **Identifier**: `https://aica-backend-api`
   - **Signing Algorithm**: RS256
5. Note your **Domain** and **Client ID** from the application settings

---

## Step 5: Configure Microsoft Outlook Integration (Optional)

If you want to enable Outlook email sending capabilities:

1. Go to the [Azure Portal](https://portal.azure.com/)
2. Navigate to **Azure Active Directory** → **App registrations** → **New registration**
3. Configure your app:
   - **Name**: AICA Outlook Integration
   - **Supported account types**: Accounts in any organizational directory and personal Microsoft accounts
   - **Redirect URI**: 
     - Platform: **Single-page application (SPA)**
     - URI: `http://localhost:4200/outlook/callback`
4. After registration, note your **Application (client) ID**
5. Go to **Certificates & secrets** → **New client secret**:
   - Description: AICA Backend Secret
   - Expiration: Choose appropriate duration
   - **Copy the secret value immediately** (it won't be shown again)
6. Go to **API permissions** → **Add a permission** → **Microsoft Graph**:
   - Add **Delegated permissions**:
     - `Mail.Send`
     - `Mail.Read`
     - `User.Read`
     - `offline_access`
   - Click **Grant admin consent** (if you have admin rights)
7. Note your **Directory (tenant) ID** from the Overview page

---

## Step 6: Configure Environment Variables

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

# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017/aica
# Or for MongoDB Atlas:
# MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/aica?retryWrites=true&w=majority

# Microsoft Outlook Configuration (Optional)
MICROSOFT_CLIENT_ID=your-microsoft-client-id
MICROSOFT_CLIENT_SECRET=your-microsoft-client-secret
MICROSOFT_REDIRECT_URI=http://localhost:4200/outlook/callback
```

**Important**: 
- Replace `your-auth0-domain` with your actual Auth0 domain
- Replace `sk-your-openai-api-key-here` with your OpenAI API key from the [OpenAI Dashboard](https://platform.openai.com/api-keys)
- Update `MONGODB_URI` with your MongoDB connection string
- Replace `your-microsoft-client-id` with your Azure Application (client) ID
- Replace `your-microsoft-client-secret` with your Azure client secret value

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
  },
  microsoft: {
    clientId: 'your-microsoft-client-id',
    redirectUri: 'http://localhost:4200/outlook/callback',
    tenantId: 'common'
  }
};
```

**Important**: 
- Replace `your-auth0-domain` and `your-auth0-client-id` with your actual Auth0 credentials
- Replace `your-microsoft-client-id` with your Azure Application (client) ID

---

## Step 7: Start the Application

### Option 1: Start Both Servers Simultaneously (Recommended)
From the root directory:
```bash
npm run dev
```

This will start both the backend and frontend servers concurrently.

### Option 2: Start Servers Individually

**Terminal 1 - Backend Server:**
```bash
cd backend
npm run dev
```

You should see:
```
✅ MongoDB connected successfully
🚀 AICA Backend Server running on port 3000
📧 Environment: development
```

**Terminal 2 - Frontend Application:**
```bash
cd frontend
npm start
```

The app will be accessible at **http://localhost:4200** in your browser.

---

## Step 8: Test the Application

1. Open your browser and navigate to **http://localhost:4200**
2. Click **Sign In** to authenticate with Auth0
3. Choose your authentication method (Google, Microsoft, GitHub, Apple, or email/password)
4. Once authenticated, you can:
   - Select a tone (Professional, Friendly, Formal, Persuasive) or create a custom tone
   - Select an audience (Professor, Student, Coach, Professional) or specify a custom audience
   - Choose from quick templates or describe your email needs
   - Add custom email signatures
   - Generate professional emails powered by OpenAI GPT-4o-mini
   - Save generated emails to your library
   - **Connect Outlook** (if configured) to send emails directly through your Outlook account
   - Manage all preferences in the Settings modal

---

## Troubleshooting & Support

### Common Issues

| Issue | Solution |
|-------|----------|
| **Backend not starting** | • Ensure all environment variables in `.env` are set correctly<br>• Check MongoDB is running and connection string is correct<br>• Verify OpenAI API key is valid |
| **MongoDB connection errors** | • **Local**: Ensure MongoDB service is running (`sudo systemctl status mongod`)<br>• **Atlas**: Check your IP is whitelisted and credentials are correct<br>• Test connection using MongoDB Compass |
| **Authentication issues** | • Verify Auth0 domain, client ID, and audience are correct<br>• Check callback URLs are configured in Auth0 dashboard<br>• Clear browser cache and localStorage |
| **CORS errors** | • Ensure `CORS_ORIGIN` in backend `.env` matches frontend URL (`http://localhost:4200`)<br>• Restart backend after changing `.env` file |
| **OpenAI API errors** | • Check API key is valid and has sufficient credits<br>• Visit [OpenAI Usage Dashboard](https://platform.openai.com/usage) |
| **Outlook connection fails** | • Verify Microsoft credentials are correct in both backend `.env` and frontend `environment.ts`<br>• Ensure redirect URI matches exactly in Azure app registration<br>• Check that required API permissions are granted in Azure<br>• Clear browser cache and try reconnecting |
| **Outlook callback errors** | • Verify redirect URI is `http://localhost:4200/outlook/callback` in both Azure and frontend config<br>• Check browser console for specific error messages<br>• Ensure Angular routing is configured correctly |
| **Port conflicts** | • **Backend (3000)**: Change `PORT` in backend `.env`<br>• **Frontend (4200)**: Angular will prompt for different port |
| **TypeScript errors** | • Run `npm run build` in backend to check for type errors<br>• Ensure TypeScript version matches `package.json` |
| **Module not found** | • Delete `node_modules` folders<br>• Run `npm run install:all` from root directory |
| **Preferences not saving** | • Check MongoDB connection is established (look for "✅ MongoDB connected successfully")<br>• Verify user is authenticated (JWT token is valid)<br>• Check browser console for error messages |

### Debugging Checklist

If you encounter issues:

1. **Check Console Logs** - Review backend terminal and browser console for error messages
2. **Verify Configuration** - Ensure all environment variables match the required format
3. **Check Versions** - Verify Node.js v18+ is installed (`node --version`)
4. **Database Connection** - Confirm MongoDB is running and accessible
5. **Clean Install** - Clear and reinstall dependencies:
```bash
   npm run install:all
```
6. **Port Check** - Ensure servers run on correct ports (backend: 3000, frontend: 4200)
7. **Auth0 Setup** - Double-check Auth0 configuration including callback URLs and API audience
8. **Microsoft Setup** - Verify Azure app registration, client ID, client secret, and redirect URI

---

## Available Scripts

### Backend
```bash
npm run dev     # Start backend with hot reload (nodemon)
npm run build   # Compile TypeScript to JavaScript
npm start       # Start production server (requires build first)
```

### Frontend
```bash
npm start       # Start development server with hot reload
ng serve        # Alternative to npm start
ng build        # Build for production
ng test         # Run unit tests with Karma
```

### Root (Monorepo)
```bash
npm run dev              # Start both servers concurrently ✨ Recommended
npm run dev:backend      # Start only backend server
npm run dev:frontend     # Start only frontend server
npm run install:all      # Install all dependencies (root, backend, frontend)
```

---

## Database Management

### View Your Data

**Using MongoDB Compass:**
1. Open MongoDB Compass
2. Connect to `mongodb://localhost:27017` (or your Atlas URI)
3. Select the `aica` database
4. Browse the `userpreferences` and `outlooktokens` collections

**Using MongoDB Shell:**
```bash
mongosh
use aica
db.userpreferences.find().pretty()
db.outlooktokens.find().pretty()
```

### Reset User Preferences

**Via MongoDB Shell:**
```javascript
use aica
db.userpreferences.deleteMany({})  // Clear all user preferences
db.outlooktokens.deleteMany({})    // Clear all Outlook connections
```

**Via Application:**
- Use the "Reset to Defaults" button in Settings modal (preserves authentication)
- Use the "Disconnect" button in Outlook Integration section to remove Outlook connection