# 🎓 CampusMind – AI-Powered Smart Campus Assistant

CampusMind is an AI-powered campus management platform that I developed to simplify communication between students, administrators, and campus staff. The platform provides a centralized interface where students can access institutional information, ask questions, submit complaints, and receive important campus updates.

I built CampusMind by integrating Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), persistent student memory, and automated workflows to create a smarter and more efficient campus experience.

## 🚀 Features

### 1. AI-Powered Campus Assistant
- Provides answers to student queries using institutional documents and notices.
- Uses Retrieval-Augmented Generation (RAG) to retrieve relevant information.
- Supports contextual conversations.
- Streams AI-generated responses in real time.

### 2. Student Memory
- Maintains student information across conversations.
- Stores details such as department, academic year, hostel, room number, and career interests.
- Uses previous conversation context to provide personalized responses.

### 3. Intelligent Complaint Management
- Allows students to report problems using natural language.
- Automatically identifies and categorizes complaints using AI.
- Routes complaints to the appropriate campus staff.
- Supports complaint acknowledgement and resolution tracking.
- Detects similar complaints to avoid duplicate submissions.

### 4. Automated Notice Management
- Allows administrators to upload institutional PDFs and notices.
- Extracts relevant information from documents.
- Classifies notices into categories.
- Supports targeted student notifications.
- Makes uploaded documents searchable through the RAG system.

### 5. Knowledge Gap Detection
- Identifies questions that the AI cannot answer.
- Stores unanswered queries for administrator review.
- Groups similar questions together.
- Allows administrators to add official answers to the knowledge base.

### 6. Telegram Integration
- Provides separate Telegram bots for students and staff.
- Supports student account linking.
- Forwards complaint notifications to relevant staff.
- Allows staff to acknowledge and resolve complaints.
- Delivers campus notifications through Telegram.

### 7. Admin Dashboard
- Manage institutional documents.
- Publish and distribute notices.
- Monitor student complaints.
- Review unanswered questions.
- Improve the campus knowledge base.

## 🏗️ System Architecture

```text
              STUDENTS / ADMIN
                     |
                     v
              REACT FRONTEND
                     |
                     v
              FASTAPI BACKEND
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
    AI CHAT      COMPLAINTS      NOTICES
       |             |             |
       v             v             v
    RAG ENGINE   AI AGENT      NOTICE AGENT
       |             |             |
       +-------------+-------------+
                     |
          +----------+----------+
          |          |          |
          v          v          v
       STUDENT   KNOWLEDGE   TELEGRAM
       MEMORY      GAPS        BOTS
          |          |          |
          +----------+----------+
                     |
                     v
             SUPABASE DATABASE
           PostgreSQL + pgvector
                     |
                     v
             AI MODEL SERVICES
              GEMINI / GROQ
```

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, CSS |
| Backend | Python, FastAPI |
| Database | Supabase, PostgreSQL |
| Vector Search | pgvector |
| LLM Integration | Groq API |
| Embeddings | Google Gemini API |
| Authentication | Supabase Auth, JWT |
| PDF Processing | pdfplumber, Tesseract OCR, Camelot |
| Messaging | Telegram Bot API |
| Communication | REST APIs, SSE |
| Deployment | Render, Vercel |

## 🧠 Technical Implementation

### Retrieval-Augmented Generation (RAG)

I implemented a hybrid retrieval pipeline to improve the accuracy of AI-generated answers.

**Workflow:**

1. Student submits a question.
2. Gemini converts the query into a vector embedding.
3. PostgreSQL performs semantic and keyword-based searches.
4. Reciprocal Rank Fusion (RRF) combines the search results.
5. Relevant document chunks are retrieved and ranked.
6. Groq LLM generates a response grounded in the retrieved information.
7. The response is streamed to the frontend using SSE.

### Student Memory Management

I implemented a persistent memory mechanism to maintain student context across conversations.

- Extracts relevant student information from conversations.
- Stores profile preferences in PostgreSQL JSONB.
- Uses conversation summarization to maintain context.
- Reduces repeated questions and improves personalization.

### AI-Based Complaint Processing

I developed an AI-driven complaint workflow that:

- Detects complaint-related messages.
- Classifies complaints into appropriate categories.
- Extracts required information.
- Identifies relevant staff roles.
- Checks for duplicate complaints.
- Tracks complaint status and updates students.

### Knowledge Gap Management

I implemented a feedback-driven knowledge improvement workflow.

- Detects unanswered questions.
- Extracts keywords from queries.
- Groups similar questions using similarity scoring.
- Provides an administrator review interface.
- Embeds approved answers into the vector database.

## 🗄️ Database Structure

The application uses Supabase PostgreSQL with pgvector.

| Table | Description |
|---|---|
| profiles | Student profiles and preferences |
| documents | Institutional documents and embeddings |
| chats | Chat sessions |
| messages | Conversation messages |
| complaints | Student complaints |
| notices | Institutional notices |
| user_notifications | Student notifications |
| hostels | Hostel information |
| staff_members | Staff information |
| knowledge_gaps | Unanswered questions |
| bot_sessions | Telegram session management |

## 📂 Project Structure

```text
CampusMind/
│
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── app/
│       ├── core/
│       ├── db/
│       ├── repositories/
│       ├── routers/
│       ├── schemas/
│       └── services/
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── hooks/
│       ├── api/
│       └── styles/
│
├── .env.example
├── render.yaml
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.11+
- Node.js 18+
- npm
- Supabase account
- Google Gemini API key
- Groq API key

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd CampusMind
```

### 2. Backend Setup

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment.

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file and configure the required credentials.

```env
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key

SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_supabase_service_key

ADMIN_USERNAME=admin
ADMIN_SECRET=your_admin_secret

FRONTEND_URL=http://localhost:5173

TELEGRAM_BOT_TOKEN=your_student_bot_token
STAFF_BOT_TOKEN=your_staff_bot_token
```

Add any other environment variables required by your implementation.

### 4. Database Setup

Create a Supabase project and configure the database.

Enable pgvector:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

Run the project's database schema and migrations to create the required tables, indexes, functions, and security policies.

### 5. Start Backend

From the backend directory:

```bash
uvicorn main:app --reload
```

Backend:

```text
http://localhost:8000
```

### 6. Start Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend:

```text
http://localhost:5173
```

## 🔐 Security

CampusMind uses multiple security mechanisms:

- Supabase authentication for student accounts.
- JWT-based authentication for protected API requests.
- Separate administrative access controls.
- PostgreSQL Row-Level Security (RLS).
- Environment variables for sensitive credentials.
- Backend-side authorization checks.

## 🚀 Deployment

**Backend:** Render

**Frontend:** Vercel

Configure the required environment variables, database credentials, and frontend API URL before deployment.

## 🔮 Future Enhancements

- Mobile application for students.
- Multilingual AI assistant.
- Academic performance analytics.
- Attendance and timetable integration.
- Campus event management.
- Advanced student personalization.

## 👨‍💻 Developer

**CampusMind – AI-Powered Smart Campus Assistant**

Built to make campus communication, information access, and student support smarter through Artificial Intelligence.

---

⭐ If you find this project interesting, consider giving it a star!
