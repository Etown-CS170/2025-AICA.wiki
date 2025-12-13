## Internal APIs (Express Backend)

All backend APIs are accessed through RESTful HTTP endpoints at `http://localhost:3000/api`. All protected endpoints require JWT authentication via Auth0.

### Email Management

#### `POST /api/email/generate` (Protected)
Generate AI-powered email based on user input.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/email/generate`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "prompt": "Write a thank you email",
  "tone": "professional",
  "audience": "professor"
}
```

**Example Response:**
```json
{
  "success": true,
  "email": "Subject: Thank You for Your Guidance\n\nDear Professor Smith,\n\nI wanted to express my sincere gratitude for your support during this semester...\n\nBest regards,\n[Your Name]",
  "metadata": {
    "tone": "professional",
    "audience": "professor",
    "timestamp": "2024-01-15T10:30:00.000Z"
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Missing required fields (prompt, tone, audience)
- `500` - Internal Server Error: OpenAI API failure or service unavailable

---

#### `GET /api/email/tones` (Public)
Get list of available email tones.

**Type:** GET (Read)  
**Access:** Public  
**Endpoint:** `/api/email/tones`

**Parameters:**
```
None
```

**Example Response:**
```json
{
  "success": true,
  "tones": [
    {
      "id": "professional",
      "label": "Professional",
      "description": "Clear, direct, business-appropriate"
    },
    {
      "id": "friendly",
      "label": "Friendly",
      "description": "Warm, approachable, conversational"
    },
    {
      "id": "formal",
      "label": "Formal",
      "description": "Respectful, structured, traditional"
    },
    {
      "id": "persuasive",
      "label": "Persuasive",
      "description": "Compelling, action-oriented"
    }
  ]
}
```

**Error Handling:**
- Returns default tones if database is unavailable

---

#### `GET /api/email/audiences` (Public)
Get list of available audience types.

**Type:** GET (Read)  
**Access:** Public  
**Endpoint:** `/api/email/audiences`

**Parameters:**
```
None
```

**Example Response:**
```json
{
  "success": true,
  "audiences": [
    {
      "id": "professor",
      "label": "Professor",
      "description": "Academic and respectful tone"
    },
    {
      "id": "student",
      "label": "Student",
      "description": "Casual but professional"
    },
    {
      "id": "coach",
      "label": "Coach/Trainer",
      "description": "Respectful and direct"
    },
    {
      "id": "professional",
      "label": "Professional",
      "description": "Business-appropriate"
    }
  ]
}
```

**Error Handling:**
- Returns default audiences if database is unavailable

---

#### `GET /api/email/templates` (Public)
Get list of available email templates.

**Type:** GET (Read)  
**Access:** Public  
**Endpoint:** `/api/email/templates`

**Parameters:**
```
None
```

**Example Response:**
```json
{
  "success": true,
  "templates": [
    {
      "id": "thank-you",
      "name": "Thank You Email",
      "prompt": "Write a thank you email"
    },
    {
      "id": "meeting-request",
      "name": "Meeting Request",
      "prompt": "Request a meeting to discuss"
    },
    {
      "id": "follow-up",
      "name": "Follow Up",
      "prompt": "Write a follow-up email"
    },
    {
      "id": "introduction",
      "name": "Introduction",
      "prompt": "Write an introduction email"
    },
    {
      "id": "apology",
      "name": "Apology",
      "prompt": "Write an apology email for"
    },
    {
      "id": "feedback-request",
      "name": "Feedback Request",
      "prompt": "Request feedback on"
    }
  ]
}
```

**Error Handling:**
- Returns default templates if database is unavailable

---

### User Preferences Management

#### `GET /api/preferences` (Protected)
Get all user preferences including custom tones, audiences, templates, saved emails, and signatures.

**Type:** GET (Read)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
None
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "userId": "auth0|123456789",
    "tones": [
      {
        "id": "professional",
        "label": "Professional",
        "color": "bg-blue-500",
        "description": "Clear and direct"
      }
    ],
    "audiences": [
      {
        "id": "professor",
        "label": "Professor",
        "icon": "graduation-cap",
        "description": "Academic audience"
      }
    ],
    "templates": [
      {
        "id": "thank-you",
        "name": "Thank You Email",
        "prompt": "Write a thank you email",
        "isCustom": false
      }
    ],
    "savedEmails": [
      {
        "id": "email_1234567890",
        "subject": "Project Update",
        "content": "Dear Team,\n\nI wanted to update you...",
        "tone": "professional",
        "audience": "professional",
        "timestamp": "2024-01-15T10:30:00.000Z",
        "source": "ai",
        "isFavorite": false
      }
    ],
    "signatures": [
      {
        "id": "signature_1234567890",
        "name": "Professional",
        "content": "Best regards,\nJohn Doe\nSenior Developer\nCompany Name",
        "isDefault": true
      }
    ],
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-15T10:30:00.000Z"
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `500` - Internal Server Error: Database connection failure

---

#### `PUT /api/preferences/tones` (Protected)
Update user's custom tones list.

**Type:** PUT (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/tones`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "tones": [
    {
      "id": "professional",
      "label": "Professional",
      "color": "bg-blue-500",
      "description": "Clear and direct"
    },
    {
      "id": "custom-urgent",
      "label": "Urgent",
      "color": "bg-orange-500",
      "description": "Time-sensitive"
    }
  ]
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "tones": [
      {
        "id": "professional",
        "label": "Professional",
        "color": "bg-blue-500",
        "description": "Clear and direct"
      },
      {
        "id": "custom-urgent",
        "label": "Urgent",
        "color": "bg-orange-500",
        "description": "Time-sensitive"
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Maximum 8 tones allowed
- `500` - Internal Server Error: Database update failure

---

#### `POST /api/preferences/tones` (Protected)
Add a new custom tone.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/tones`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "id": "custom-enthusiastic",
  "label": "Enthusiastic",
  "color": "bg-orange-500",
  "description": "Positive and energetic"
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "tones": [
      {
        "id": "professional",
        "label": "Professional",
        "color": "bg-blue-500"
      },
      {
        "id": "custom-enthusiastic",
        "label": "Enthusiastic",
        "color": "bg-orange-500",
        "description": "Positive and energetic"
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Maximum 8 tones allowed
- `500` - Internal Server Error: Database update failure

---

#### `DELETE /api/preferences/tones/:id` (Protected)
Delete a custom tone.

**Type:** DELETE (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/tones/:id`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
id: Tone ID to delete (URL parameter)
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "tones": [
      {
        "id": "professional",
        "label": "Professional",
        "color": "bg-blue-500"
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Minimum 1 tone required
- `500` - Internal Server Error: Database update failure

---

#### `PUT /api/preferences/audiences` (Protected)
Update user's custom audiences list.

**Type:** PUT (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/audiences`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "audiences": [
    {
      "id": "professor",
      "label": "Professor",
      "icon": "graduation-cap",
      "description": "Academic audience"
    },
    {
      "id": "custom-ceo",
      "label": "CEO",
      "icon": "briefcase",
      "description": "Executive leadership"
    }
  ]
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "audiences": [
      {
        "id": "professor",
        "label": "Professor",
        "icon": "graduation-cap",
        "description": "Academic audience"
      },
      {
        "id": "custom-ceo",
        "label": "CEO",
        "icon": "briefcase",
        "description": "Executive leadership"
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Maximum 8 audiences allowed
- `500` - Internal Server Error: Database update failure

---

#### `POST /api/preferences/audiences` (Protected)
Add a new custom audience.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/audiences`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "id": "custom-client",
  "label": "Client",
  "icon": "user",
  "description": "Business client or customer"
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "audiences": [
      {
        "id": "professor",
        "label": "Professor",
        "icon": "graduation-cap"
      },
      {
        "id": "custom-client",
        "label": "Client",
        "icon": "user",
        "description": "Business client or customer"
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Maximum 8 audiences allowed
- `500` - Internal Server Error: Database update failure

---

#### `DELETE /api/preferences/audiences/:id` (Protected)
Delete a custom audience.

**Type:** DELETE (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/audiences/:id`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
id: Audience ID to delete (URL parameter)
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "audiences": [
      {
        "id": "professor",
        "label": "Professor",
        "icon": "graduation-cap"
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Minimum 1 audience required
- `500` - Internal Server Error: Database update failure

---

#### `PUT /api/preferences/templates` (Protected)
Update user's custom templates list.

**Type:** PUT (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/templates`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "templates": [
    {
      "id": "thank-you",
      "name": "Thank You Email",
      "prompt": "Write a thank you email",
      "isCustom": false
    },
    {
      "id": "custom-status",
      "name": "Project Status Update",
      "prompt": "Write a project status update email",
      "isCustom": true
    }
  ]
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "templates": [
      {
        "id": "thank-you",
        "name": "Thank You Email",
        "prompt": "Write a thank you email",
        "isCustom": false
      },
      {
        "id": "custom-status",
        "name": "Project Status Update",
        "prompt": "Write a project status update email",
        "isCustom": true
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Maximum 8 templates allowed
- `500` - Internal Server Error: Database update failure

---

#### `POST /api/preferences/templates` (Protected)
Add a new custom template.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/templates`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "id": "custom-weekly-report",
  "name": "Weekly Report",
  "prompt": "Write a weekly progress report",
  "isCustom": true
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "templates": [
      {
        "id": "thank-you",
        "name": "Thank You Email",
        "prompt": "Write a thank you email"
      },
      {
        "id": "custom-weekly-report",
        "name": "Weekly Report",
        "prompt": "Write a weekly progress report",
        "isCustom": true
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Maximum 8 templates allowed
- `500` - Internal Server Error: Database update failure

---

#### `DELETE /api/preferences/templates/:id` (Protected)
Delete a custom template.

**Type:** DELETE (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/templates/:id`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
id: Template ID to delete (URL parameter)
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "templates": [
      {
        "id": "thank-you",
        "name": "Thank You Email",
        "prompt": "Write a thank you email"
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Minimum 1 template required
- `500` - Internal Server Error: Database update failure

---

#### `POST /api/preferences/emails` (Protected)
Save an email to the user's library.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/emails`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "subject": "Project Update",
  "content": "Dear Team,\n\nI wanted to update you on our progress...",
  "tone": "professional",
  "audience": "professional",
  "source": "ai"
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "savedEmails": [
      {
        "id": "email_1234567890",
        "subject": "Project Update",
        "content": "Dear Team,\n\nI wanted to update you on our progress...",
        "tone": "professional",
        "audience": "professional",
        "timestamp": "2024-01-15T10:30:00.000Z",
        "source": "ai",
        "isFavorite": false
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Maximum 8 saved emails allowed
- `500` - Internal Server Error: Database update failure

---

#### `PUT /api/preferences/emails/:id` (Protected)
Update a saved email in the library.

**Type:** PUT (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/emails/:id`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
id: Email ID to update (URL parameter)
```

**Request Body:**
```json
{
  "subject": "Updated Project Status",
  "content": "Dear Team,\n\nHere's the latest update...",
  "tone": "friendly",
  "audience": "professional"
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "savedEmails": [
      {
        "id": "email_1234567890",
        "subject": "Updated Project Status",
        "content": "Dear Team,\n\nHere's the latest update...",
        "tone": "friendly",
        "audience": "professional",
        "timestamp": "2024-01-15T10:30:00.000Z",
        "source": "manual",
        "isFavorite": false
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `404` - Not Found: Email ID doesn't exist
- `500` - Internal Server Error: Database update failure

---

#### `DELETE /api/preferences/emails/:id` (Protected)
Delete a saved email from the library.

**Type:** DELETE (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/emails/:id`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
id: Email ID to delete (URL parameter)
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "savedEmails": []
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `404` - Not Found: Email ID doesn't exist
- `500` - Internal Server Error: Database update failure

---

#### `PATCH /api/preferences/emails/:id/favorite` (Protected)
Toggle favorite status of a saved email.

**Type:** PATCH (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/emails/:id/favorite`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
id: Email ID to toggle (URL parameter)
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "savedEmails": [
      {
        "id": "email_1234567890",
        "subject": "Project Update",
        "content": "Dear Team...",
        "tone": "professional",
        "audience": "professional",
        "timestamp": "2024-01-15T10:30:00.000Z",
        "source": "ai",
        "isFavorite": true
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `404` - Not Found: Email ID doesn't exist
- `500` - Internal Server Error: Database update failure

---

#### `PUT /api/preferences/signatures` (Protected)
Update user's custom signatures list.

**Type:** PUT (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/signatures`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "signatures": [
    {
      "id": "signature_1234567890",
      "name": "Professional",
      "content": "Best regards,\nJohn Doe\nSenior Developer\nCompany Name",
      "isDefault": true
    },
    {
      "id": "signature_0987654321",
      "name": "Casual",
      "content": "Thanks,\nJohn",
      "isDefault": false
    }
  ]
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "signatures": [
      {
        "id": "signature_1234567890",
        "name": "Professional",
        "content": "Best regards,\nJohn Doe\nSenior Developer\nCompany Name",
        "isDefault": true
      },
      {
        "id": "signature_0987654321",
        "name": "Casual",
        "content": "Thanks,\nJohn",
        "isDefault": false
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Maximum 8 signatures allowed
- `500` - Internal Server Error: Database update failure

---

#### `POST /api/preferences/signatures` (Protected)
Add a new custom signature.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/signatures`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "id": "signature_1122334455",
  "name": "Work",
  "content": "Best regards,\nJohn Doe\nProject Manager\nTech Solutions Inc.\njohn@techsolutions.com\n(555) 123-4567",
  "isDefault": false
}
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "signatures": [
      {
        "id": "signature_1234567890",
        "name": "Professional",
        "content": "Best regards,\nJohn Doe",
        "isDefault": true
      },
      {
        "id": "signature_1122334455",
        "name": "Work",
        "content": "Best regards,\nJohn Doe\nProject Manager\nTech Solutions Inc.\njohn@techsolutions.com\n(555) 123-4567",
        "isDefault": false
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Maximum 8 signatures allowed
- `500` - Internal Server Error: Database update failure

---

#### `DELETE /api/preferences/signatures/:id` (Protected)
Delete a custom signature.

**Type:** DELETE (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/signatures/:id`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
id: Signature ID to delete (URL parameter)
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "signatures": [
      {
        "id": "signature_1234567890",
        "name": "Professional",
        "content": "Best regards,\nJohn Doe",
        "isDefault": true
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Minimum 1 signature required
- `500` - Internal Server Error: Database update failure

---

#### `PATCH /api/preferences/signatures/:id/default` (Protected)
Set a signature as the default.

**Type:** PATCH (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/signatures/:id/default`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
id: Signature ID to set as default (URL parameter)
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "signatures": [
      {
        "id": "signature_1234567890",
        "name": "Professional",
        "content": "Best regards,\nJohn Doe",
        "isDefault": false
      },
      {
        "id": "signature_0987654321",
        "name": "Work",
        "content": "Best regards,\nJohn Doe\nProject Manager",
        "isDefault": true
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `404` - Not Found: Signature ID doesn't exist
- `500` - Internal Server Error: Database update failure

---

#### `POST /api/preferences/reset` (Protected)
Reset all user preferences to default values.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/preferences/reset`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
None
```

**Example Response:**
```json
{
  "success": true,
  "data": {
    "userId": "auth0|123456789",
    "tones": [
      {
        "id": "professional",
        "label": "Professional",
        "color": "bg-blue-500",
        "description": "Clear and direct"
      },
      {
        "id": "friendly",
        "label": "Friendly",
        "color": "bg-green-500",
        "description": "Warm and approachable"
      },
      {
        "id": "formal",
        "label": "Formal",
        "color": "bg-purple-500",
        "description": "Respectful and structured"
      },
      {
        "id": "persuasive",
        "label": "Persuasive",
        "color": "bg-orange-500",
        "description": "Compelling"
      }
    ],
    "audiences": [],
    "templates": [],
    "savedEmails": [],
    "signatures": [
      {
        "id": "default-professional",
        "name": "Professional",
        "content": "Best regards,\n[Your Name]\n[Your Title]\n[Your Company]",
        "isDefault": true
      }
    ]
  }
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `500` - Internal Server Error: Database reset failure

---

### Microsoft Outlook Integration

#### `POST /api/outlook/auth/callback` (Protected)
Exchange Microsoft OAuth authorization code for access tokens.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/outlook/auth/callback`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "code": "M.R3_BAY.CdG7...authorization_code_here"
}
```

**Example Response:**
```json
{
  "success": true,
  "message": "Successfully connected to Outlook"
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `400` - Bad Request: Missing authorization code
- `500` - Internal Server Error: Token exchange failed

---

#### `GET /api/outlook/status` (Protected)
Check Outlook connection status for the current user.

**Type:** GET (Read)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/outlook/status`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
None
```

**Example Response (Connected):**
```json
{
  "success": true,
  "connected": true,
  "email": "user@outlook.com",
  "displayName": "John Doe"
}
```

**Example Response (Not Connected):**
```json
{
  "success": true,
  "connected": false
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `500` - Internal Server Error: Status check failed

---

#### `POST /api/outlook/send` (Protected)
Send an email via the user's connected Outlook account.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/outlook/send`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "subject": "Project Update",
  "body": "Dear Team,\n\nI wanted to update you on our progress...\n\nBest regards,\nJohn Doe",
  "toRecipients": ["recipient@example.com"],
  "ccRecipients": ["cc@example.com"],
  "bccRecipients": ["bcc@example.com"]
}
```

**Example Response:**
```json
{
  "success": true,
  "message": "Email sent successfully"
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `404` - Not Found: Outlook not connected
- `400` - Bad Request: Invalid email addresses or missing required fields
- `500` - Internal Server Error: Email sending failed

---

#### `POST /api/outlook/draft` (Protected)
Create a draft email in the user's Outlook account.

**Type:** POST (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/outlook/draft`

**Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Request Body:**
```json
{
  "subject": "Draft Email",
  "body": "Email content here...",
  "toRecipients": ["recipient@example.com"],
  "ccRecipients": ["cc@example.com"]
}
```

**Example Response:**
```json
{
  "success": true,
  "draftId": "AAMkAGI2TG93...draft_id_here",
  "message": "Draft created successfully"
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `404` - Not Found: Outlook not connected
- `400` - Bad Request: Invalid email addresses or missing required fields
- `500` - Internal Server Error: Draft creation failed

---

#### `GET /api/outlook/inbox` (Protected)
Retrieve inbox messages from the user's Outlook account.

**Type:** GET (Read)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/outlook/inbox`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Query Parameters:**
```
top: Number of messages to retrieve (default: 10, max: 50)
```

**Example Usage:**
```
GET /api/outlook/inbox?top=20
```

**Example Response:**
```json
{
  "success": true,
  "messages": [
    {
      "id": "AAMkAGI2TG93...",
      "subject": "Meeting Tomorrow",
      "bodyPreview": "Hi, just confirming our meeting tomorrow at 2 PM...",
      "from": {
        "emailAddress": {
          "address": "sender@example.com",
          "name": "Jane Smith"
        }
      },
      "receivedDateTime": "2024-01-15T10:30:00Z",
      "isRead": false,
      "hasAttachments": false
    }
  ]
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `404` - Not Found: Outlook not connected
- `500` - Internal Server Error: Inbox retrieval failed

---

#### `DELETE /api/outlook/disconnect` (Protected)
Disconnect Outlook account and delete stored tokens.

**Type:** DELETE (Write)  
**Access:** Protected (Requires Authentication)  
**Endpoint:** `/api/outlook/disconnect`

**Headers:**
```json
{
  "Authorization": "Bearer YOUR_JWT_TOKEN"
}
```

**Parameters:**
```
None
```

**Example Response:**
```json
{
  "success": true,
  "message": "Outlook disconnected successfully"
}
```

**Error Handling:**
- `401` - Unauthorized: Missing or invalid JWT token
- `500` - Internal Server Error: Disconnection failed

---

### Health Check

#### `GET /api/health` (Public)
Check API server health and status.

**Type:** GET (Read)  
**Access:** Public  
**Endpoint:** `/api/health`

**Parameters:**
```
None
```

**Example Response:**
```json
{
  "status": "ok",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "environment": "development",
  "database": "connected"
}
```

**Error Handling:**
- `500` - Internal Server Error: Server or database unhealthy

---

## External APIs

### Auth0 Authentication API

AICA uses Auth0 for secure user authentication with multiple OAuth providers.

**Base URL:** `https://YOUR_AUTH0_DOMAIN.auth0.com`  
**Authentication:** OAuth 2.0 Authorization Code Flow

#### User Authentication Flow

**Method:** OAuth 2.0 Authorization Code Flow  
**Providers Supported:**
- Email/Password
- Google OAuth
- Microsoft OAuth
- GitHub OAuth
- Apple OAuth

**Authorization Endpoint:**
```
GET https://YOUR_AUTH0_DOMAIN.auth0.com/authorize
```

**Query Parameters:**
```
client_id: Your Auth0 client ID
response_type: code
redirect_uri: http://localhost:4200
scope: openid profile email offline_access
audience: https://aica-backend-api
```

**Token Endpoint:**
```
POST https://YOUR_AUTH0_DOMAIN.auth0.com/oauth/token
```

**Request Body:**
```json
{
  "grant_type": "authorization_code",
  "client_id": "YOUR_CLIENT_ID",
  "client_secret": "YOUR_CLIENT_SECRET",
  "code": "AUTHORIZATION_CODE",
  "redirect_uri": "http://localhost:4200"
}
```

**Example Success Response:**
```json
{
  "access_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refresh_token": "v1.M0_reFReSH_T0keN...",
  "id_token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 86400
}
```

**JWT Access Token Claims:**
```json
{
  "iss": "https://YOUR_AUTH0_DOMAIN.auth0.com/",
  "sub": "auth0|123456789",
  "aud": "https://aica-backend-api",
  "iat": 1234567890,
  "exp": 1234654290,
  "azp": "YOUR_CLIENT_ID",
  "scope": "openid profile email",
  "email": "user@example.com",
  "name": "John Doe",
  "picture": "https://s.gravatar.com/avatar/..."
}
```

**Error Handling:**
- `401` - Invalid credentials or expired token
- `400` - Invalid request parameters
- `403` - Insufficient permissions
- Automatically refreshes tokens using refresh_token

---

### OpenAI API

AICA uses OpenAI's Chat Completions API for AI-powered email generation.

**Base URL:** `https://api.openai.com/v1`  
**Authentication:** Bearer token (API key)  
**Model Used:** `gpt-4o-mini`

#### Chat Completions Endpoint

**Method:** POST  
**Endpoint:** `/v1/chat/completions`  
**Full URL:** `https://api.openai.com/v1/chat/completions`

**Request Headers:**
```json
{
  "Content-Type": "application/json",
  "Authorization": "Bearer YOUR_OPENAI_API_KEY"
}
```

**Request Body:**
```json
{
  "model": "gpt-4o-mini",
  "messages": [
    {
      "role": "system",
      "content": "You are AICA, an AI Communication Assistant specializing in professional email composition."
    },
    {
      "role": "user",
      "content": "Generate a complete, professional email...\n\nUSER REQUEST: Write a thank you email\nTONE: professional\nRECIPIENT TYPE: professor"
    }
  ],
  "temperature": 0.7,
  "max_tokens": 1000
}
```

**Example Success Response:**
```json
{
  "id": "chatcmpl-123",
  "object": "chat.completion",
  "created": 1677652288,
  "model": "gpt-4o-mini-0301",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "Subject: Thank You for Your Guidance\n\nDear Professor Smith,\n\nI wanted to express my sincere gratitude for your invaluable support and guidance throughout this semester. Your insights have been instrumental in deepening my understanding of the subject matter.\n\nI particularly appreciated your detailed feedback on my recent project, which has helped me identify areas for improvement and growth. Your dedication to teaching has made a significant impact on my academic journey.\n\nThank you once again for your time and expertise.\n\nBest regards,\n[Your Name]"
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 150,
    "completion_tokens": 120,
    "total_tokens": 270
  }
}
```

**Example Error Response:**
```json
{
  "error": {
    "message": "Incorrect API key provided: sk-XXXX. You can find your API key at https://platform.openai.com/account/api-keys.",
    "type": "invalid_request_error",
    "param": null,
    "code": "invalid_api_key"
  }
}
```

**Error Codes:**
- `401` - Invalid or missing API key
- `429` - Rate limit exceeded or quota exhausted
- `500` - OpenAI server error
- `503` - Service temporarily unavailable

**AICA Error Handling:**
- Returns generic "Unable to generate email" message to user
- Logs detailed error to console for debugging
- Never exposes API key in error messages
- Validates request parameters before API call

---

### Microsoft Graph API

AICA uses Microsoft Graph API for Outlook email integration.

**Base URL:** `https://graph.microsoft.com/v1.0`  
**Authentication:** OAuth 2.0 Bearer token

#### Authorization Endpoint

**Method:** GET  
**Endpoint:** `https://login.microsoftonline.com/common/oauth2/v2.0/authorize`

**Query Parameters:**
```
client_id: YOUR_MICROSOFT_CLIENT_ID
response_type: code
redirect_uri: http://localhost:4200/outlook/callback
response_mode: query
scope: https://graph.microsoft.com/Mail.Send https://graph.microsoft.com/Mail.Read https://graph.microsoft.com/User.Read offline_access
state: RANDOM_STATE_STRING
```

---

#### Token Exchange Endpoint

**Method:** POST  
**Endpoint:** `https://login.microsoftonline.com/common/oauth2/v2.0/token`

**Request Headers:**
```json
{
  "Content-Type": "application/x-www-form-urlencoded"
}
```

**Request Body:**
```
client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
&code=AUTHORIZATION_CODE
&redirect_uri=http://localhost:4200/outlook/callback
&grant_type=authorization_code
&scope=https://graph.microsoft.com/Mail.Send https://graph.microsoft.com/Mail.Read https://graph.microsoft.com/User.Read offline_access
```

**Example Success Response:**
```json
{
  "token_type": "Bearer",
  "scope": "Mail.Send Mail.Read User.Read",
  "expires_in": 3600,
  "access_token": "eyJ0eXAiOiJKV1QiLCJub25jZSI6...",
  "refresh_token": "M.R3_BAY.CdG7..."
}
```

---

#### Send Mail Endpoint

**Method:** POST  
**Endpoint:** `https://graph.microsoft.com/v1.0/me/sendMail`

**Request Headers:**
```json
{
  "Authorization": "Bearer ACCESS_TOKEN",
  "Content-Type": "application/json"
}
```

**Request Body:**
```json
{
  "message": {
    "subject": "Project Update",
    "body": {
      "contentType": "HTML",
      "content": "Dear Team,<br><br>I wanted to update you on our progress..."
    },
    "toRecipients": [
      {
        "emailAddress": {
          "address": "recipient@example.com"
        }
      }
    ],
    "ccRecipients": [
      {
        "emailAddress": {
          "address": "cc@example.com"
        }
      }
    ],
    "bccRecipients": [
      {
        "emailAddress": {
          "address": "bcc@example.com"
        }
      }
    ]
  },
  "saveToSentItems": true
}
```

**Example Success Response:**
```
202 Accepted (No content)
```

**Error Codes:**
- `401` - Unauthorized: Invalid or expired access token
- `400` - Bad Request: Invalid email format or missing required fields
- `403` - Forbidden: Insufficient permissions
- `500` - Internal Server Error

---

#### Get Inbox Messages Endpoint

**Method:** GET  
**Endpoint:** `https://graph.microsoft.com/v1.0/me/mailfolders/inbox/messages`

**Request Headers:**
```json
{
  "Authorization": "Bearer ACCESS_TOKEN",
  "Content-Type": "application/json"
}
```

**Query Parameters:**
```
$top: Number of messages to retrieve (default: 10)
$select: Fields to include (id,subject,bodyPreview,from,receivedDateTime,isRead,hasAttachments)
$orderby: Sort order (receivedDateTime DESC)
```

**Example Success Response:**
```json
{
  "value": [
    {
      "id": "AAMkAGI2TG93AAA=",
      "subject": "Meeting Tomorrow",
      "bodyPreview": "Hi, just confirming our meeting tomorrow...",
      "from": {
        "emailAddress": {
          "address": "sender@example.com",
          "name": "Jane Smith"
        }
      },
      "receivedDateTime": "2024-01-15T10:30:00Z",
      "isRead": false,
      "hasAttachments": false
    }
  ]
}
```

---

#### Create Draft Email Endpoint

**Method:** POST  
**Endpoint:** `https://graph.microsoft.com/v1.0/me/messages`

**Request Headers:**
```json
{
  "Authorization": "Bearer ACCESS_TOKEN",
  "Content-Type": "application/json"
}
```

**Request Body:**
```json
{
  "subject": "Draft Email",
  "body": {
    "contentType": "HTML",
    "content": "Email content here..."
  },
  "toRecipients": [
    {
      "emailAddress": {
        "address": "recipient@example.com"
      }
    }
  ]
}
```

**Example Success Response:**
```json
{
  "id": "AAMkAGI2TG93AAA=",
  "subject": "Draft Email",
  "isDraft": true,
  "createdDateTime": "2024-01-15T10:30:00Z"
}
```

---

#### Get User Profile Endpoint

**Method:** GET  
**Endpoint:** `https://graph.microsoft.com/v1.0/me`

**Request Headers:**
```json
{
  "Authorization": "Bearer ACCESS_TOKEN"
}
```

**Example Success Response:**
```json
{
  "id": "12345678-1234-1234-1234-123456789012",
  "displayName": "John Doe",
  "mail": "john.doe@outlook.com",
  "userPrincipalName": "john.doe@outlook.com"
}
```

---

#### Refresh Token Endpoint

**Method:** POST  
**Endpoint:** `https://login.microsoftonline.com/common/oauth2/v2.0/token`

**Request Body:**
```
client_id=YOUR_CLIENT_ID
&client_secret=YOUR_CLIENT_SECRET
&refresh_token=REFRESH_TOKEN
&grant_type=refresh_token
&scope=https://graph.microsoft.com/Mail.Send https://graph.microsoft.com/Mail.Read https://graph.microsoft.com/User.Read offline_access
```

**Example Success Response:**
```json
{
  "token_type": "Bearer",
  "scope": "Mail.Send Mail.Read User.Read",
  "expires_in": 3600,
  "access_token": "eyJ0eXAiOiJKV1QiLCJub25jZSI6...",
  "refresh_token": "M.R3_BAY.CdG7..."
}
```

**AICA Token Management:**
- Tokens stored encrypted in MongoDB
- Automatic refresh 5 minutes before expiration
- Refresh token rotated on each refresh
- Tokens tied to Auth0 user ID
- All tokens deleted on disconnect

---

## API Configuration

### Environment Variables

Required environment variables for API access:

**Backend (.env):**
```bash
# Server Configuration
PORT=3000
NODE_ENV=development
CORS_ORIGIN=http://localhost:4200

# Auth0 Configuration
AUTH0_DOMAIN=your-auth0-domain.auth0.com
AUTH0_AUDIENCE=https://aica-backend-api

# OpenAI Configuration
OPENAI_API_KEY=sk-your-openai-api-key

# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017/aica

# Microsoft Outlook Configuration
MICROSOFT_CLIENT_ID=your-microsoft-client-id
MICROSOFT_CLIENT_SECRET=your-microsoft-client-secret
MICROSOFT_REDIRECT_URI=http://localhost:4200/outlook/callback
```

**Frontend (environment.ts):**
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

---

## Rate Limits

### AICA Backend API
- **No explicit rate limiting** - Relies on Auth0 and external API limits
- **Database Connection Pool:** 10 concurrent connections
- **Request Timeout:** 30 seconds per request
- **File Upload Limit:** Not applicable (no file uploads)

### Auth0 API
- **Rate Limit:** 600 requests per minute per IP
- **Token Endpoint:** 30 requests per minute per IP
- **Burst Limit:** 1,000 requests per 10 seconds

### OpenAI API
- **Rate Limit:** Depends on your OpenAI plan
- **Free Tier:** 3 requests per minute, 200 requests per day
- **Pay-as-you-go:** Higher limits based on usage
- **Token Limits:**
  - Request: 4,096 tokens max for gpt-4o-mini
  - Response: 1,000 tokens (configurable)
- **Retry Strategy:** No automatic retry on 429 errors

### Microsoft Graph API
- **Rate Limit:** 10,000 requests per 10 minutes per app
- **Throttling:** 429 status code with Retry-After header
- **Mail Send:** 30 messages per minute per user
- **Token Lifetime:**
  - Access Token: 1 hour
  - Refresh Token: 90 days (if not used)

---

## Best Practices

### API Usage
1. **Always handle errors** - Use try-catch blocks for all API calls
2. **Use TypeScript types** - Leverage defined interfaces for type safety
3. **Validate inputs** - Check all user inputs before sending to API
4. **Use proper HTTP methods** - GET for reads, POST for creates, PUT for updates, DELETE for deletes
5. **Include authentication** - Always include JWT token for protected endpoints
6. **Handle rate limits** - Implement exponential backoff for 429 errors

### Security
1. **Never expose API keys** - Use environment variables
2. **Validate JWT tokens** - Use Auth0 middleware on all protected endpoints
3. **Sanitize inputs** - Prevent injection attacks
4. **Use HTTPS** - All production API calls use secure connections
5. **Encrypt sensitive data** - Store Outlook tokens encrypted in database
6. **Implement CORS properly** - Restrict allowed origins
7. **Validate email addresses** - Check format before sending to Outlook

### Performance
1. **Cache responses** - Use MongoDB for storing user preferences
2. **Minimize API calls** - Batch operations when possible
3. **Use connection pooling** - MongoDB connection pool for database
4. **Implement pagination** - For large data sets (if needed)
5. **Optimize database queries** - Use indexes on frequently queried fields
6. **Handle concurrent requests** - Use async/await patterns

### Error Handling
1. **Return consistent error format** - Always use `{ success: false, error: string }`
2. **Log errors** - Console.error for debugging
3. **Don't expose internal errors** - Return generic messages to users
4. **Validate before external API calls** - Reduce unnecessary API usage
5. **Handle token expiration** - Automatically refresh Outlook tokens

---

## Support

For API issues and documentation:
- **Auth0:** https://auth0.com/docs
- **OpenAI:** https://platform.openai.com/docs
- **Microsoft Graph API:** https://learn.microsoft.com/en-us/graph/api/overview
- **Express.js:** https://expressjs.com/
- **MongoDB:** https://docs.mongodb.com/
- **Angular:** https://angular.dev/