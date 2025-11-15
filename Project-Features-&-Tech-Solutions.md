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