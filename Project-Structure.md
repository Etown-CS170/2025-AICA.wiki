<html><head></head><body><h1>AICA Project Structure</h1>
<pre><code>2025-AICA/
│
├── backend/
│   │
│   ├── node_modules/
│   │
│   ├── src/
│   │   │
│   │   ├── config/
│   │   │   └── langchain.config.ts
│   │   │
│   │   ├── controllers/
│   │   │   └── email.controller.ts
│   │   │
│   │   ├── routes/
│   │   │   └── email.routes.ts
│   │   │
│   │   ├── services/
│   │   │   └── email.service.ts
│   │   │
│   │   └── server.ts
│   │
│   ├── .env
│   ├── package-lock.json
│   ├── package.json
│   └── tsconfig.json
│
└── frontend/
    │
    ├── .angular/
    │   └── cache/
    │
    ├── .vscode/
    │
    ├── node_modules/
    │
    ├── public/
    │   └── aica_complex-nobg.png
    │
    ├── src/
    │   │
    │   ├── app/
    │   │   │
    │   │   ├── environments/
    │   │   │   └── environment.ts
    │   │   │
    │   │   ├── models/
    │   │   │   └── email.model.ts
    │   │   │
    │   │   ├── services/
    │   │   │   └── email.service.ts
    │   │   │
    │   │   ├── app.component.css
    │   │   ├── app.component.html
    │   │   └── app.component.ts
    │   │
    │   ├── index.html
    │   ├── main.ts
    │   └── styles.css
    │
    ├── .editorconfig
    ├── .gitignore
    ├── angular.json
    ├── package-lock.json
    ├── package.json
    ├── tailwind.config.js
    ├── tsconfig.app.json
    ├── tsconfig.json
    └── tsconfig.spec.json
</code></pre>
<hr>
<h2>📁 Directory Overview</h2>
<h3><strong><code>/backend</code></strong></h3>
<p>Backend API server built with Node.js and TypeScript, featuring email processing and LangChain AI integration.</p>
<h4><strong><code>/backend/src</code></strong></h4>
<ul>
<li><strong><code>config/</code></strong> - Configuration files for services and integrations
<ul>
<li><strong><code>langchain.config.ts</code></strong> - LangChain AI/LLM configuration and setup</li>
</ul>
</li>
<li><strong><code>controllers/</code></strong> - Request handlers that process HTTP requests and responses
<ul>
<li><strong><code>email.controller.ts</code></strong> - Email endpoint logic and request handling</li>
</ul>
</li>
<li><strong><code>routes/</code></strong> - API route definitions and middleware
<ul>
<li><strong><code>email.routes.ts</code></strong> - Email-related API endpoint definitions</li>
</ul>
</li>
<li><strong><code>services/</code></strong> - Business logic and external service integrations
<ul>
<li><strong><code>email.service.ts</code></strong> - Email processing, validation, and AI integration logic</li>
</ul>
</li>
<li><strong><code>server.ts</code></strong> - Main application entry point, Express server configuration</li>
</ul>
<h4>Backend Root Files</h4>
<ul>
<li><strong><code>.env</code></strong> - Environment variables (API keys, database URLs, not in version control)</li>
<li><strong><code>package.json</code></strong> - Backend dependencies and scripts</li>
<li><strong><code>package-lock.json</code></strong> - Locked dependency versions</li>
<li><strong><code>tsconfig.json</code></strong> - TypeScript compiler configuration for backend</li>
</ul>
<hr>
<h3><strong><code>/frontend</code></strong></h3>
<p>Frontend application built with Angular framework and TypeScript.</p>
<h4><strong><code>/frontend/src/app</code></strong></h4>
<ul>
<li><strong><code>environments/</code></strong> - Environment-specific configurations
<ul>
<li><strong><code>environment.ts</code></strong> - Development/production environment variables and API endpoints</li>
</ul>
</li>
<li><strong><code>models/</code></strong> - TypeScript interfaces and data models
<ul>
<li><strong><code>email.model.ts</code></strong> - Email data structure and type definitions</li>
</ul>
</li>
<li><strong><code>services/</code></strong> - Angular services for API communication and state management
<ul>
<li><strong><code>email.service.ts</code></strong> - HTTP client service for email API calls</li>
</ul>
</li>
<li><strong><code>app.component.ts</code></strong> - Root component logic</li>
<li><strong><code>app.component.html</code></strong> - Root component template</li>
<li><strong><code>app.component.css</code></strong> - Root component styles</li>
</ul>
<h4><strong><code>/frontend/src</code></strong></h4>
<ul>
<li><strong><code>index.html</code></strong> - Main HTML file, application entry point</li>
<li><strong><code>main.ts</code></strong> - Angular application bootstrap file</li>
<li><strong><code>styles.css</code></strong> - Global styles and Tailwind CSS imports</li>
</ul>
<h4><strong><code>/frontend/public</code></strong></h4>
<p>Static assets served directly (images, logos, etc.)</p>
<ul>
<li><strong><code>aica_complex-nobg.png</code></strong> - AICA logo/branding asset</li>
</ul>
<h4><strong><code>/frontend/.angular</code></strong></h4>
<p>Angular CLI cache and build artifacts (auto-generated)</p>
<h4><strong><code>/frontend/.vscode</code></strong></h4>
<p>Visual Studio Code workspace settings and configurations</p>
<hr>
<h2>⚙️ Configuration Files</h2>
<h3>Backend Configuration</h3>

File | Purpose
-- | --
tsconfig.json | TypeScript compiler options for backend
package.json | Backend dependencies, scripts, and project metadata
.env | Environment variables (API keys, secrets, database URLs)


<hr>
<h2>🏗️ Architecture Pattern</h2>
<p>This project follows a <strong>full-stack monorepo structure</strong> with clear separation between backend and frontend:</p>
<h3>Backend Architecture</h3>
<ul>
<li><strong>MVC Pattern</strong>: Model-View-Controller separation with routes, controllers, and services</li>
<li><strong>RESTful API</strong>: HTTP endpoints for email processing</li>
<li><strong>AI Integration</strong>: LangChain configuration for LLM-powered features</li>
<li><strong>TypeScript</strong>: Type-safe backend development</li>
</ul>
<h3>Frontend Architecture</h3>
<ul>
<li><strong>Angular Framework</strong>: Component-based architecture with TypeScript</li>
<li><strong>Service Layer</strong>: Angular services for API communication</li>
<li><strong>Model Layer</strong>: TypeScript interfaces for type safety</li>
<li><strong>Styling</strong>: Tailwind CSS utility-first approach</li>
</ul>
<h3>Key Features</h3>
<ul>
<li><strong>Email Processing</strong>: Full-stack email handling with AI capabilities</li>
<li><strong>Type Safety</strong>: End-to-end TypeScript for both frontend and backend</li>
<li><strong>Modular Design</strong>: Clear separation of concerns with dedicated folders for routes, controllers, services, and models</li>
<li><strong>Environment Management</strong>: Separate configurations for different deployment environments</li>
</ul>
<hr>
<h2>🚀 Getting Started</h2>
<h3>Backend Setup</h3>
<pre><code class="language-bash">cd backend
npm install
# Configure .env file with required environment variables
npm run dev
</code></pre>
<h3>Frontend Setup</h3>
<pre><code class="language-bash">cd frontend
npm install
npm start
</code></pre>
<hr>
<h2>📦 Technology Stack</h2>
<h3>Backend</h3>
<ul>
<li><strong>Runtime</strong>: Node.js</li>
<li><strong>Language</strong>: TypeScript</li>
<li><strong>AI/ML</strong>: LangChain</li>
<li><strong>API</strong>: RESTful architecture</li>
</ul>
<h3>Frontend</h3>
<ul>
<li><strong>Framework</strong>: Angular</li>
<li><strong>Language</strong>: TypeScript</li>
<li><strong>Styling</strong>: Tailwind CSS</li>
<li><strong>Build Tool</strong>: Angular CLI</li>
</ul>
<hr>
<h2>📝 Development Guidelines</h2>
<ol>
<li><strong>Backend Development</strong>: Add new routes in <code>/routes</code>, controllers in <code>/controllers</code>, and business logic in <code>/services</code></li>
<li><strong>Frontend Development</strong>: Create components in <code>/app</code>, define models in <code>/models</code>, and services in <code>/services</code></li>
<li><strong>Type Safety</strong>: Always define TypeScript interfaces for data models</li>
<li><strong>Environment Variables</strong>: Never commit <code>.env</code> files - use <code>.env.example</code> for documentation</li>
<li><strong>Code Style</strong>: Follow <code>.editorconfig</code> rules for consistent formatting</li>
</ol>
<hr>
<h2>🔒 Security Notes</h2>
<ul>
<li>Backend <code>.env</code> file contains sensitive credentials - never commit to version control</li>
<li>Frontend environment files may contain API endpoints - ensure production values are secure</li>
<li>Email processing should validate and sanitize all inputs</li>
<li>API keys for LangChain and other services should be stored in environment variables</li>
</ul>
<hr>
<p><em>Last Updated: November 2025</em></p></body></html>