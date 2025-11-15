## Required Features & Planned Tech Solutions

| Feature | Description | Planned Tech Solution | Alternative Options | Notes |
|---------|-------------|--------------------|-------------------|-------|
| **Context-aware email composition** | Generates email content based on type and recipient | LangChain + OpenAI API (Node.js backend) | GPT-4 API directly; Hugging Face Transformers | LangChain allows chaining prompts for context management and structured outputs |
| **Tone adjustment** | Adjusts tone: professional, friendly, persuasive, formal | OpenAI API + custom prompt templates (Node.js) | Cohere API; AI21 Studio | Prompt engineering critical to achieve nuanced tone |
| **Templates for recurring emails** | Pre-built templates for common scenarios (thank you, event invites, outreach) | Database (PostgreSQL) + Angular frontend dropdown | SQLite; Firebase Realtime DB; Airtable API | Users can save custom templates for reuse |
| **Clarity and concision improvements** | Suggests edits for readability and brevity | OpenAI API + text summarization module (Node.js) | Grammarly API; GPT-4 API with custom instructions | Could provide inline edits or full rewrite options |
| **Chat-like UI** | User interacts with AI like a messaging app | Angular (TypeScript) + Node.js backend + Tailwind UI | React; Express; Next.js; Vue.js | Enables seamless integration with tone and audience controls |
| **Tone quick buttons** | Buttons for fast tone selection | Angular + Tailwind CSS | React; Svelte; Bootstrap | Could allow multi-selection or custom tones |
| **Audience type dropdown** | Select recipient type (Professor, Student, Coach, External) | Angular dropdown + Node.js backend mapping | React; Vanilla JS | Backend stores recipient-specific context rules |
| **User authentication (optional)** | Users can save drafts/templates | Firebase Auth; Auth0 | Supabase Auth; AWS Cognito | Required if storing personalized templates or usage history |
| **Export / Send Email (optional)** | Copy draft or integrate with email client | SMTP integration; Gmail API (Node.js) | Microsoft Graph API | Could be a Phase 2 feature; important for real-world usage |

---

## Tech Stack Overview

| Layer / Component          | Technology           | Purpose / Role                                                                 |
|----------------------------|--------------------|-------------------------------------------------------------------------------|
| **Frontend Framework**     | Angular 20         | Build dynamic single-page applications with a component-based architecture    |
| **Frontend Language**      | TypeScript         | Strongly typed superset of JavaScript for safer, maintainable frontend code   |
| **Styling / UI**           | Tailwind CSS       | Utility-first framework for fast and consistent styling                       |
| **Backend / Server**       | Node.js            | Runtime for server-side APIs and handling HTTP requests                       |
| **AI / API Layer**         | OpenAI + LangChain | Orchestrates AI model calls, manages prompts, and handles responses           |
| **Database / Storage (optional)**     | PostgreSQL         | Stores templates, drafts, and user-specific data                               |
| **Authentication (optional)** | Firebase Auth / Auth0 | Secure user login and personalized template management                     |

---

## Flow / Interaction

1. **Angular (TypeScript)** → Handles user interactions, UI components, and sends API requests.  
2. **Tailwind CSS** → Styles Angular components efficiently and consistently.  
3. **Node.js backend** → Exposes API endpoints for frontend requests, manages routing and business logic.  
4. **OpenAI via LangChain** → Node.js calls AI APIs, manages prompts, context, and responses.  
5. **Database / Storage** → Optional user data, templates, and drafts are stored for retrieval.  
6. **Response Flow** → AI-generated content is returned from Node.js backend to Angular frontend for display and further edits.

---

## Design Notes
- Chat-like interface: User types → AI generates suggestions → User reviews → Optionally refine  
- Tone buttons allow instant adjustment  
- Audience type dropdown guides context-aware suggestions  
- Templates simplify repetitive tasks  
- Modular design allows easy swapping of AI models or UI components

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