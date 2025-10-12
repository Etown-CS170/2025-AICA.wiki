# Project Wiki: AICA – AI Communication Assistant

## Project Description
AICA is a generative AI chatbot designed to assist students, club leaders, and young professionals in writing, editing, and refining emails. It focuses on context-aware phrasing, tone adjustment, and structural suggestions to create clear, professional, and audience-appropriate emails.  

**Target Users:**  
- Students emailing professors, advisors, or classmates  
- Club leaders communicating with members, faculty, or external organizations  
- Students contacting coaches, athletic trainers, or healthcare professionals  
- Young professionals reaching out for internships, networking, or outreach  

**Motivation:**  
While tools like Grammarly focus on grammar, AICA focuses on context, audience, tone, and style. It helps users efficiently craft emails that are professional, clear, and appropriate for each situation.  

---

## Required Features & Planned Tech Solutions

| Feature | Description | Planned Tech Solution | Alternative Options | Notes |
|---------|-------------|--------------------|-------------------|-------|
| **Context-aware email composition** | Generates email content based on type and recipient | **LangChain + OpenAI API (via Node.js backend)** | GPT-4 API directly; Hugging Face Transformers | LangChain allows chaining prompts for context management |
| **Tone adjustment** | Adjusts tone: professional, friendly, persuasive, formal | **OpenAI API + custom prompt templates via Node.js** | Cohere API; AI21 Studio | Prompt engineering critical to achieve nuanced tone |
| **Templates for recurring emails** | Pre-built templates for common scenarios (thank you, event invites, outreach) | **Database (PostgreSQL) + Angular frontend dropdown** | SQLite; Firebase Realtime DB; Airtable API | Can allow users to save custom templates for reuse |
| **Clarity and concision improvements** | Suggests edits for readability and brevity | **OpenAI API + text summarization module via Node.js** | Grammarly API; GPT-4 API with custom instructions | Could provide inline edits vs full rewrite options |
| **Chat-like UI** | User interacts with AI like a messaging app | **Angular (TypeScript) + Node.js backend + Tailwind UI** | React; Express; Next.js; Vue.js | Enables easy integration with tone and audience controls |
| **Tone quick buttons** | Buttons for fast tone selection | **Angular + Tailwind CSS** | React; Svelte; Bootstrap | Could allow multi-selection or custom tones |
| **Audience type dropdown** | Allows selection of recipient type (Professor, Student, Coach, External) | **Angular + dropdown component + Node.js backend mapping** | React; Vanilla JS | Backend stores recipient-specific context rules |
| **User authentication (optional)** | Users can save drafts/templates | **Firebase Auth; Auth0** | Supabase Auth; AWS Cognito | Needed if storing personalized templates or usage history |
| **Export / Send Email (optional)** | Option to copy draft or integrate with email client | **SMTP integration; Gmail API via Node.js** | Microsoft Graph API | Could be phase 2 feature; important for real use |

---

## Tech Stack Overview

| **Layer / Component**          | **Technology**     | **Purpose / Role**                                                                 |
|--------------------------------|------------------|----------------------------------------------------------------------------------|
| **Frontend Framework**         | Angular           | Build dynamic, single-page web applications with component-based architecture.   |
| **Frontend Language**          | TypeScript        | Strongly typed superset of JavaScript used in Angular for safer, scalable code. |
| **Styling / UI**               | Tailwind CSS      | Utility-first CSS framework to quickly style UI components.                     |
| **Backend / Server**           | Node.js           | JavaScript runtime for building server-side APIs and handling HTTP requests.    |
| **API Integration Layer**      | OpenAI + LangChain| Manage AI model calls and orchestrate API workflows in your app.                |

## Flow / Interaction

1. **Angular (TypeScript)** → handles user interactions and frontend UI.  
2. **Tailwind CSS** → styles Angular components efficiently.  
3. **Node.js** → exposes API endpoints that Angular can call.  
4. **OpenAI via LangChain** → Node.js backend calls AI APIs, manages prompts and responses.  
5. **Data / Response** → Returned from LangChain/OpenAI back through Node.js to Angular frontend.

---

## Design Notes & Next Steps

### Design Notes
- Chat-like interface: User types → AI generates suggestions → User reviews → Optionally refine  
- Tone buttons allow instant adjustment  
- Audience type dropdown guides context-aware suggestions  
- Templates simplify repetitive tasks  
- Modular design allows easy swapping of AI models or UI components  

### Next Steps / To Do
- Finalize AI model selection and prompt templates  
- Build initial **Angular (TypeScript) + Tailwind** UI with chat interface  
- Implement **Node.js backend** for storing templates, saved drafts, and handling OpenAI API via LangChain  
- Integrate tone adjustment and audience type features  
- Test with sample users (students, club leaders, young professionals)  

### Ideas for Expansion
- Add analytics dashboard showing email improvement stats  
- Allow multi-recipient context management  
- Integrate with Outlook or Gmail for one-click sending  
- Gamify email improvement with scoring (clarity, tone, conciseness)  