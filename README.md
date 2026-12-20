# ICYCREAM

Turn scattered PDFs, technical docs, live URLs, and GitHub repositories into source-grounded onboarding maps and adaptive quizzes.

[![Live Demo](https://img.shields.io/badge/Live_Demo-icycream.vercel.app-071B49?style=for-the-badge&logo=vercel&logoColor=white)](https://icycream.vercel.app)
[![Demo Video](https://img.shields.io/badge/Demo_Video-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/OxYaeeai3bQ)
[![GitHub Repo](https://img.shields.io/badge/GitHub-icecream-123477?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TejasRawool186/icecream)
[![AWS Backend](https://img.shields.io/badge/AWS_EC2-API_Live-FFB84D?style=for-the-badge&logo=amazonaws&logoColor=071B49)](https://13-236-188-186.sslip.io/health)

## The problem

It is 11 PM on a cold December night, and a student or new engineer has one night to understand an unfamiliar codebase and a 30-page research paper before a morning interview or first sprint. Reading every file and PDF page linearly takes hours, and generic AI chat tools blur documented facts with guesses. When you ask a normal chatbot whether a repository actually implements an algorithm from a paper, it often hallucinates an answer without pointing to a file or page number. People end up skimming READMEs, missing edge cases, and walking into standups or technical rounds unprepared.

## What it does

ICYCREAM ingests PDFs, DOCX files, Markdown/TXT notes, live website URLs, and GitHub repositories into one project workspace and builds a structured knowledge base from them. Instead of generating generic trivia, it separates what is explicitly documented, what is inferred across sources, and what is unavailable, attaching page numbers, sections, or file paths as evidence. Users can then test themselves across three assessment modes (Quick Quiz, Standard Assessment, and Deep Assessment) covering eight interactive question formats, with semantic grading for short answers and an Achievement Vault of 32 animated badges.

How a user uses it:

1. Sign in at `https://icycream.vercel.app` and create or select a project in the workspace top bar.
2. Open Knowledge Sources and upload PDF/DOCX/Markdown files, paste a documentation URL, or connect a GitHub repository.
3. Wait for the ingestion pipeline (`validating -> extracting -> preprocessing -> chunking -> embedding -> indexing -> completed`) to index the selected sources.
4. Open Learning Studio, pick one or multiple indexed sources from the dropdown, choose Quick Quiz, Standard Assessment, or Deep Assessment, and click Generate Quiz.
5. Answer questions across eight formats (Multiple Choice, True/False, Fill in the Blanks, Single Word, Short Answer, Yes/No, Odd One Out, Guess the Answer) and inspect source citations and explanations.
6. Open the Achievement Vault to track XP across 8 levels, daily streaks, 32 collectible badges, and export a 1200x630 PNG share card.

## Demo

- 3-minute walkthrough video: https://youtu.be/OxYaeeai3bQ
- Live application: https://icycream.vercel.app

## Why it matters

Winter Hacks runs right in the middle of December internship prep, final-year project handoffs, and winter study crunches. Students preparing for technical interviews and engineers joining new repositories need to verify what they actually understood instead of passively reading slides or docs. By grounding every question in an uploaded PDF page or repository file, ICYCREAM helps learners catch gaps early and build verifiable confidence in one sitting.

## Architecture

```
Next.js 16 Frontend (Vercel: icycream.vercel.app)
  |-- Auth: Clerk Production (/__clerk proxy)
  |-- Winter UI: Snowpile + 2.5D parallax + 32 animated badge GIFs
  |
  v  HTTPS REST API (/api/v1)
FastAPI Backend (AWS EC2 t3.micro, ap-southeast-2: https://13-236-188-186.sslip.io)
  |-- File Storage: AWS S3 presigned URLs (local fallback in dev)
  |-- Ingestion: PDF/DOCX/Markdown parsers, URL crawler, GitHub manifest builder
  |-- AI Engine: Gemini Flash (structured JSON + independent validation + deduplication)
  |-- Persistence: SQLAlchemy async (SQLite / PostgreSQL) + UserXP & 32-badge evaluator
```

Data flow: The Next.js frontend authenticates users via Clerk (`/__clerk` origin proxy) and sends authenticated requests to FastAPI. Uploaded documents request a presigned upload URL from `app/services/s3.py` (using AWS S3 in `ap-southeast-2` when configured, or local disk in dev), pass through the multi-stage extractor, and store structured knowledge in the database. When a user starts an assessment, the quiz engine sends cached structured knowledge to Gemini Flash, runs deterministic and AI validation checks on every generated question, and awards XP and achievement badges on completion.

## Built on AWS

| Service / Tool | Role in ICYCREAM | Why chosen over alternatives |
| :--- | :--- | :--- |
| Amazon EC2 (`t3.micro`, 2 vCPUs, 1 GiB RAM, `ap-southeast-2`) | Hosts the FastAPI backend, ingestion pipeline, quiz generation, achievement logic, and API processing behind Nginx + Let's Encrypt HTTPS. | Fits the AWS Free Tier while keeping heavy LLM inference offloaded to Gemini Flash. |
| Amazon EBS (`gp3`, 20 GiB) | Persistent disk storage for the EC2 operating system, backend application, SQLite database, swap, and temporary file processing. | Lower cost and better baseline IOPS than `gp2`, without needing a separate managed RDS database for an early-stage deployment. |
| Amazon S3 (`icycream-sources-ap-southeast-2`) | Stores uploaded PDF, DOCX, Markdown, and TXT source files via presigned URLs (`backend/app/services/s3.py`). | Offloads binary document storage from the `t3.micro` EBS volume and supports direct client uploads without routing large payloads through FastAPI workers. |
| Amazon VPC + Public IPv4 (`13.236.188.186`) | Network infrastructure, security group firewall rules (`icycream-network-settings`), and public connectivity for the EC2 backend. | Exposes HTTPS traffic cleanly behind Nginx while keeping internal backend ports locked down. |
| Amazon CloudWatch (Basic monitoring) | Tracks EC2 CPU utilization, network health, and basic instance metrics. | Gives baseline observability at zero extra cost without enabling paid detailed monitoring. |

The Next.js frontend is hosted on Vercel (`icycream.vercel.app`) instead of AWS Amplify to keep frontend builds, Edge middleware, and Clerk's `/__clerk` proxy in one place.

## The hard part

Rule-based quiz generators and naive LLM prompts produce broken questions from research papers: words get concatenated across two-column PDFs, tables flatten into unreadable strings, and explanations contradict the marked answer. Worse, when a user mixes a research paper with a GitHub repo, naive prompts claim the repo implements an algorithm just because the README mentions it.

I solved this with a two-stage pipeline in the backend:

1. Structure-preserving extraction normalizes sections, headings, and tables while flagging empty or poorly extracted pages before any AI call happens.
2. Adaptive quiz generation runs a separate validation pass (schema checks, option-answer matching, citation checks, and semantic deduplication) and rejects unsupported questions rather than silently falling back to fake rule-based questions.

The trade-off: Running an independent validation pass and keeping `t3.micro` memory low means generation takes a few extra seconds and rejects borderline questions when source text is thin, instead of padding quizzes to hit a fixed number.

## Run it yourself

### Prerequisites

- Node.js 20+
- Python 3.12
- A Clerk application (Test or Production keys)
- A Google Gemini API key

### 1. Backend setup

```bash
cd backend
python -m venv venv
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# macOS/Linux:
# source venv/bin/activate

pip install fastapi uvicorn sqlalchemy aiosqlite pydantic-settings httpx google-genai pymupdf pdfplumber python-docx python-multipart boto3
```

Create `backend/.env`:

```env
APP_ENV=development
FRONTEND_ORIGIN=http://localhost:3000
BACKEND_BASE_URL=http://localhost:8000
DATABASE_URL=sqlite+aiosqlite:///./data/icecream.db

CLERK_SECRET_KEY=sk_test_your_clerk_secret
CLERK_JWKS_URL=https://your-clerk-frontend-api/.well-known/jwks.json

GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.5-flash-lite

# Optional AWS S3 (defaults to local data/uploads/ when blank)
AWS_REGION=ap-southeast-2
AWS_S3_BUCKET=
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
```

Start the backend:

```bash
uvicorn app.main:app --reload --port 8000
```

Run backend tests (10 unit tests covering quiz modes, validation, and all 32 achievement badges):

```bash
python -m unittest tests/test_achievements.py tests/test_ai_quiz_engine.py -v
```

### 2. Frontend setup

```bash
cd frontend
npm install
```

Create `frontend/.env.local`:

```env
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_SITE_URL=http://localhost:3000
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_your_clerk_publishable_key
CLERK_SECRET_KEY=sk_test_your_clerk_secret
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/dashboard
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/dashboard
```

Start the frontend:

```bash
npm run dev
```

Verify TypeScript and production build:

```bash
npx tsc --noEmit
npm run build
```

## What works today vs what is next

Works today:

- Live frontend deployed on Vercel at `https://icycream.vercel.app` with Clerk Production auth (`/__clerk` proxy).
- Live FastAPI backend deployed on AWS EC2 (`t3.micro`, `ap-southeast-2`) over HTTPS (`https://13-236-188-186.sslip.io/health`), backed by Amazon EBS (`gp3`), Amazon S3 (`icycream-sources-ap-southeast-2`), Amazon VPC, and CloudWatch Basic monitoring.
- Multi-source ingestion for PDF, DOCX, Markdown, TXT, Website URLs, and GitHub repositories.
- Adaptive Gemini Flash quiz engine with 3 assessment modes, 8 question types, source citations, and semantic short-answer grading.
- Achievement Vault with 32 animated GIF badges, 8 XP levels, daily streaks, detail modal, social share intents, and 1200x630 PNG share card export.
- 3-minute Winter Hacks walkthrough video live at `https://youtu.be/OxYaeeai3bQ`.
- Backend test suite passing (10/10 tests in `tests/test_achievements.py` and `tests/test_ai_quiz_engine.py`).

What is next:

- Migrate from SQLite to managed Amazon RDS (PostgreSQL) when scaling beyond a single EC2 instance.
- Add a custom domain for branded email templates and organization-wide shared leaderboards.
