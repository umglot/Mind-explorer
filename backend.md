# Backend Architecture — Dimaag Ki Baatein

## Database Schema

### Table: notes
```sql
id              serial      PRIMARY KEY
title           varchar(500)  NOT NULL -- AI-generated title
rawContent      text          NOT NULL -- Original raw material from user
category        varchar(50)   DEFAULT 'General' -- Note category
createdAt       datetime      DEFAULT now()
updatedAt       datetime      DEFAULT now() on update now()
```

### Table: keyPoints
```sql
id              serial      PRIMARY KEY
noteId          bigint      NOT NULL REFERENCES notes(id)
content         text        NOT NULL -- AI-generated key point in Hinglish
sectionName     varchar(100) DEFAULT NULL -- Sub-section name (e.g., "Leverage", "Trading")
sortOrder       int         DEFAULT 0 -- Display order
createdAt       datetime    DEFAULT now()
```

### Table: categories
```sql
id              serial      PRIMARY KEY
name            varchar(50) NOT NULL UNIQUE
color           varchar(20) DEFAULT '#6B7280' -- Hex color for UI
noteCount       int         DEFAULT 0
createdAt       datetime    DEFAULT now()
```

## API Design (tRPC Routers)

### Router: notes

**notes.list** — publicQuery
- Input: `{ search?: string, category?: string }`
- Returns: `Note[]` with id, title, category, createdAt, and keyPoints count
- Description: List all notes, optionally filtered by search text or category

**notes.getById** — publicQuery
- Input: `{ id: number }`
- Returns: Full note object with all key points grouped by section
- Description: Get complete note detail including raw content and AI key points

**notes.create** — publicMutation
- Input: `{ rawContent: string, category?: string }`
- Returns: Created note with AI-generated title and key points
- Description: Sends raw content to Gemini API, gets structured Hinglish response, saves note + key points

**notes.delete** — publicMutation
- Input: `{ id: number }`
- Returns: `{ success: true }`
- Description: Delete a note and its key points

**notes.updateTitle** — publicMutation
- Input: `{ id: number, title: string }`
- Returns: Updated note
- Description: Update note title

### Router: ai

**ai.process** — publicMutation
- Input: `{ rawContent: string }`
- Returns: `{ title: string, keyPoints: string[], sections?: { name: string, points: string[] }[] }`
- Description: Sends raw content to Gemini API with Hinglish prompt, returns structured analysis

**ai.reprocess** — publicMutation
- Input: `{ noteId: number }`
- Returns: Same as process but updates existing note
- Description: Re-processes existing note's raw content with AI

### Router: search

**search.query** — publicQuery
- Input: `{ query: string }`
- Returns: `{ results: Array<{ noteId, noteTitle, keyPointId, keyPointContent, matchedText }> }`
- Description: Full-text search across all note titles and key point content, returns highlighted matches

## Data Flow

### Creating a New Note (AI Flow)
1. User enters raw text in Add Note page
2. Frontend calls `notes.create` mutation with rawContent
3. Backend calls Gemini API with structured Hinglish prompt:
   ```
   System: Tu ek Hinglish note organizer hai. User ne kuch raw data diya hai.
   Task:
   1. Is data se ek meaningful title banao (Hinglish mein)
   2. Sabhi important points ko nikaalo aur unhe samajhne layak Hinglish lines mein likho
   3. Agar alag-alag topics hain toh unhe sections mein divide karo
   4. Sirf Hinglish mein jawab do, koi English mat use karo
   
   Format:
   Title: <title>
   Points:
   - <point 1>
   - <point 2>
   Sections:
   [Section Name]
   - <point>
   - <point>
   ```
4. Gemini returns structured response
5. Backend parses response, extracts title, key points, sections
6. Saves to `notes` table (title, rawContent, category)
7. Saves key points to `keyPoints` table
8. Returns complete note to frontend

### Search Flow
1. User types in search bar
2. Frontend calls `search.query` with search text
3. Backend performs SQL LIKE search across notes.title and keyPoints.content
4. Returns matching key points with note context
5. Frontend displays grouped results with highlighted matched text

### View Note Detail
1. User clicks note card
2. Frontend calls `notes.getById` with note ID
3. Backend joins notes + keyPoints tables
4. Groups key points by sectionName
5. Returns structured data: note metadata + sections[] with points[]
6. Frontend renders accordion sections

## Implementation Order
1. Initialize project (webapp-building + backend-building)
2. Add notes table and keyPoints table to schema
3. Add categories seed data
4. Implement ai.process router (Gemini API integration)
5. Implement notes CRUD routers
6. Implement search router
7. Build frontend pages
8. Connect frontend to tRPC APIs

## Gemini API Integration
- Use Google Gemini 2.0 Flash model via API
- Endpoint: `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent`
- API key stored in environment variable
- Request body includes system instruction for Hinglish-only output
- Parse response to extract title, points, and sections
- Handle API errors gracefully with fallback message

## Authentication
- Using auth feature (OAuth 2.0)
- Users must log in to save and manage notes
- Notes are user-scoped (each user sees only their notes)
- Add `userId` field to notes table for ownership
