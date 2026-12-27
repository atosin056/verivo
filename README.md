# Verivo

<p align="center">
  <strong>Verify skills. Build trust. Get hired.</strong>
</p>

<p align="center">
  An AI-assisted skill verification and worker-reputation platform for Nigeria's informal skilled-trades market.
</p>

<p align="center">
  <a href="https://verivo-tau.vercel.app">Live application</a>
  ·
  <a href="https://github.com/atosin056/verivo">Source code</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/API-Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/AI-Gemini-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/Vector%20Database-Pinecone-000000?style=for-the-badge" alt="Pinecone" />
</p>

---

## The problem

In Nigeria's informal skilled-trades market, hiring often depends on referrals, word-of-mouth and claims that are difficult to verify.

Employers need a better way to assess the people they hire. Skilled workers, meanwhile, need a way to demonstrate what they know and build a reputation that can travel with them.

Verivo is an attempt to close that trust gap.

## What is Verivo?

Verivo connects skilled workers with employers through a verification and hiring workflow.

Workers create profiles describing their trade, experience, tools and specialities. They can then complete an AI-assisted diagnostic interview designed to assess practical, trade-specific knowledge. Their results contribute to an **Iṣẹ́ Score**, a reputation signal that combines demonstrated knowledge with feedback from completed work.

Employers can browse workers, inspect candidate profiles, post jobs, review matches and assign workers.

The product is built around one idea:

> Trust should be supported by evidence, not just assumed.

## How it works

### 1. Worker onboarding

Workers create a profile with information such as:

- Trade and specialities
- Work history and experience
- Tools used in their trade
- References and background information
- Languages and personal work stories

### 2. AI-assisted skill verification

A worker receives a diagnostic question based on their trade and a selected category. The question-generation pipeline retrieves relevant material from Verivo's knowledge base before asking Gemini to generate a question and reference answer.

Workers can respond by recording an audio answer. The audio is transcribed and submitted for evaluation.

### 3. Iṣẹ́ Score

The interview is graded against reference key points. The resulting knowledge score is combined with the worker's record of completed-job ratings to calculate an Iṣẹ́ Score.

### 4. Employer discovery and job workflow

Employers can create accounts, browse worker candidates and profiles, prepare job descriptions, post jobs, review offers and assign workers. The application also contains wallet, billing and dispute-centre experiences.

---

## The verification engine

Verivo uses retrieval-augmented generation (RAG) to ground diagnostic questions in trade-specific material.

At a high level, the pipeline works like this:

```text
Trade + diagnostic category
          |
          v
   Retrieval query builder
          |
          v
  Gemini text embedding
          |
          v
       Pinecone
   /       |        \
Synthetic  NBTE      O*NET
   \       |        /
          |
          v
  Retrieved knowledge
          |
          v
     Google Gemini
          |
          v
 Diagnostic question
 + reference answer
```

The current retrieval service queries three knowledge sources in parallel:

- Synthetic trade-specific material
- NBTE material
- O*NET material

The retrieved chunks are passed into the question-generation prompt. This gives the model relevant context for producing a diagnostic question instead of relying only on its general training.

### Voice response and grading

The worker's recorded answer is transcribed with Gemini. The grading service compares the response with the reference key points and returns:

- Points covered
- Points missed
- A score from 0 to 100
- A short explanation of the result

The grading prompt is designed to recognise technically valid explanations even when a worker uses informal wording or Nigerian Pidgin.

## Understanding the Iṣẹ́ Score

The Iṣẹ́ Score combines two signals:

- **Knowledge (K):** the worker's score from the diagnostic interview.
- **Trust (T):** the average rating from completed jobs, scaled from the 1–5 rating range to 0–100.

The knowledge weight changes as the worker completes more jobs:

```text
alpha = max(0.30, 1 - jobsCompleted / 20)

Iṣẹ́ Score = alpha * K + (1 - alpha) * T
```

This gives knowledge more influence when a worker is new, while allowing real-world job history to contribute more as the worker builds a track record. The knowledge weight has a 30% floor.

When a worker has no completed-job ratings yet, the current implementation uses a neutral trust value of 50 rather than treating the absence of ratings as a zero.

---

## Employer workflow

The employer-facing application includes:

- Employer registration and login
- Employer dashboard
- Candidate discovery and worker profiles
- AI-assisted job-description rewriting
- Job posting and job listing
- Worker assignment
- Offer status updates
- Employer billing and wallet interfaces
- Job-state updates and worker ratings

The job-description assistant rewrites a client's raw request into a concise, technician-facing description. Its prompt instructs the model to preserve the details supplied by the client and avoid inventing a price, root cause or timeline.

## Architecture

Verivo is organised as a React frontend communicating with a Node.js and Express API.

```text
                 React + Vite
                      |
                   Axios
                      |
                   REST API
                      |
               Node.js + Express
                      |
        +-------------+--------------+
        |             |              |
       MySQL        Gemini        Pinecone
        |             |              |
        |       Embeddings,          |
        |       transcription,       |
        |       question generation, |
        |       grading              |
        |                            |
        +--------- Iṣẹ́ Score -------+
```

### Backend organisation

- `controllers/` — HTTP request handlers
- `services/` — business logic, AI workflows, retrieval, scoring and job operations
- `middleware/` — request authentication
- `db/` — MySQL connection pool
- `knowledge/` — source material and prepared knowledge chunks for retrieval

### Frontend organisation

- `pages/` — worker and employer application screens
- `components/` — reusable interface components
- `hooks/` — shared React hooks
- `UserDataContext.js` — user and employer application context
- `api.js` — Axios client and API configuration

---

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | React 19, Vite |
| Routing | React Router |
| HTTP client | Axios |
| Backend | Node.js, Express 5 |
| Database | MySQL with mysql2 |
| Authentication | JSON Web Tokens |
| AI integration | Google Gemini API |
| Embeddings | Gemini Embedding |
| Vector search | Pinecone |
| Styling | CSS, Bootstrap |
| Deployment | Vercel (frontend), Render (backend) |

---

## Getting started

### Prerequisites

- Node.js and npm
- A MySQL database
- A Google Gemini API key
- A Pinecone API key and an index configured for Verivo's embedding dimensions

### 1. Clone the repository

```bash
git clone https://github.com/atosin056/verivo.git
cd verivo
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create a `.env` file in the `backend/` directory:

```env
PORT=5000

DB_HOST=localhost
DB_USER=your_mysql_user
DB_PASSWORD=your_mysql_password
DB_NAME=verivo

JWT_SECRET=replace_with_a_long_random_secret

GEMINI_API_KEY=your_gemini_api_key
PINECONE_API_KEY=your_pinecone_api_key
```

The Pinecone index name is currently configured as `verivo` in the backend source.

Start the API:

```bash
npm start
```

### 3. Configure the frontend

In a separate terminal:

```bash
cd frontend
npm install
```

Create a `.env` file in the `frontend/` directory:

```env
VITE_BASE_URL=http://localhost:5000
```

Start the Vite development server:

```bash
npm run dev
```

The frontend will print its local development URL in the terminal.

---

## API routes

The following routes are registered by the current Express application.

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/otp/generate` | Generate an OTP |
| POST | `/otp/verify` | Verify an OTP and complete login verification |
| POST | `/api/verifyuser` | Verify a worker's phone number |
| POST | `/api/createuser` | Create a worker profile |
| POST | `/api/createemployer` | Create an employer account |
| GET | `/api/me` | Fetch the authenticated account |
| GET | `/api/employer/me` | Fetch the authenticated employer |
| POST | `/api/uploadchunks` | Embed and upload knowledge chunks |
| POST | `/api/generateqa` | Generate a trade diagnostic question |
| POST | `/api/transcribe` | Transcribe a recorded answer |
| POST | `/api/calculatescore` | Grade an interview and update the Iṣẹ́ Score |
| POST | `/api/employer/topup` | Update an employer balance |
| POST | `/api/employer/jobs/parse` | Rewrite a raw job request |
| POST | `/api/employer/jobs/post` | Create a job |
| GET | `/api/employer/jobs/fetch` | Fetch an employer's jobs |
| GET | `/api/employer/candidates/fetch` | Fetch worker candidates |
| GET | `/api/employer/candidates/data` | Fetch a candidate profile |
| POST | `/api/employer/jobs/assign` | Assign a worker to a job |
| POST | `/api/fetchoffers` | Fetch a worker's offers |
| PATCH | `/api/offers/:id` | Update an offer status |
| PATCH | `/api/employer/jobs/:id/state` | Update a job state |

---

## Current implementation notes

Verivo is an evolving product prototype. The worker verification, AI question-generation, transcription, grading, scoring and employer job-management flows are represented in the backend source.

Some wallet, billing, ledger, payment and dispute-centre experiences in the frontend are currently prototype or simulated experiences. They should not be interpreted as confirmation that a live payment processor, automated escrow settlement or AI dispute-arbitration service is fully integrated.

The knowledge files currently include a phone-repair corpus. The retrieval pipeline is structured around trade and category metadata, but broader trade coverage depends on adding and indexing the corresponding knowledge material.

---

## Vision

Verivo aims to become trust infrastructure for informal skilled work: a way for workers to demonstrate what they know, build a portable record of completed work and access better opportunities, while giving employers stronger evidence when deciding who to hire.

<p align="center">
  <strong>Verivo — Trust, verified.</strong>
</p>
