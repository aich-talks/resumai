# 🎯 resumai (Full-Stack AI Resume Checker App)

An enterprise-grade, data-dense Full-Stack MERN application engineered to parse complex resume PDFs, analyze them against dynamic ATS (Applicant Tracking System) rubrics, provide precise AI-powered bullet rewrites, maintain a comprehensive Git-like version history, and export optimized, ATS-friendly PDF documents.

---

## 📖 Overview

**AI Resume Roster** is a production-ready SaaS platform built to solve modern resume compliance bottlenecks. Instead of using static regex parsers, this platform utilizes **Google Gemini 2.5 Flash** combined with structural validation engines to read resumes like high-level human recruiters. It calculates scoring metrics across key dimensions (Keywords, Impact, Formatting, Readability), generates deep-dive analytics across multiple resumes, and manages an immutable, historical document hierarchy.

---

## 🔥 Key Features

### 👤 Advanced Authentication & Security
* **Secure Session Layer:** Implements high-entropy password hashing (`bcrypt` with 12 salt rounds) and session state storage inside server-signed, **`HttpOnly` cookies** to eliminate XSS-based token extraction vectors.
* **Dynamic Route Guarding:** Strict private routing mechanisms built on React Router v7, backed by cross-origin resource isolation policies (CORS).

### 🤖 Intelligent Structured AI Parsing & Analysis
* **Zero-Loss RAM Buffering:** Uploaded PDFs are loaded straight into memory arrays (`Multer memoryStorage`), parsed with an efficient string-extraction engine, and converted into domain-specific data blocks using the official Google Gemini SDK.
* **Schema Enforcement Contract:** Uses runtime **Zod schemas** inside Gemini calls to enforce structured JSON outputs, eliminating malformed text payloads or unpredictable model drift.
* **Multi-Tier ATS Assessment:** Generates an overall rating out of 100 alongside structured analysis panels tracking 5 critical structural issues, 5 key strengths, present/missing keyword badges, and an operational AI summary verdict.

### 🔄 Immutable Iteration History & Real-Time Diff Views
* **Git-Style Versioning:** Resumes are designed as parent tracking records mapped to a series of strictly **immutable child version records**.
* **One-Click Target Revisions:** Users can selectively accept AI-suggested bullet upgrades to spin up a completely new standalone version (`V2`, `V3`) in seconds.
* **Side-by-Side Unified Diff Panel:** Computes real-time differences down to word and line breaks using professional diffing algorithms, rendering colored additions (Sage Green) and deletions (Crimson Red).

### 📊 Cross-Resume Global Analytics & Productivity UI
* **Deep Aggregations:** Computes cross-document trend scores, recurring formatting bugs, and global missing keyword tag clouds via highly optimized, parallelized database lookups (`Promise.all`).
* **Interactive Controls:** Fluid command-line style search options (`Command + K`), reactive performance sparklines via Recharts, custom notifications with local storage tracking, and persistent light/dark themes.
* **Flawless ATS Export Engine:** Features real-time client-side PDF layout generation using React PDF, rendering a single-column, cleanly-spaced layout that ATS readers can parse without issues.

---

## 🛠️ Tech Stack

### Frontend Architecture
* **Framework:** React 19 (Functional Hooks, Clean Component Separation)
* **Routing System:** React Router v7 (Single-Page Application paradigms)
* **Styling Engine:** Tailwind CSS v4 (Custom color tokens, fluid component design scales)
* **Server State & Sync:** TanStack Query v5 (Optimized caching, automatic mutation invalidation)
* **Data Visualization:** Recharts (Dynamic charts, trend indicators, and custom dashboard gauges)
* **Document Generation:** React PDF (Vector rendering engine mapping ATS templates)
* **Animations:** Framer Motion (Expanding hover sidebars, interactive dashboard triggers)

### Backend Architecture
* **Runtime Environment:** Node.js + Express.js (Modular architectural layer)
* **Database Engine:** MongoDB Atlas via Mongoose ODM (Document modeling with strong indexing)
* **AI Orchestration:** Official `@google/genai` (Configured using the `gemini-2.5-flash` model)
* **Validation Core:** Zod (Runtime typing assertions across API boundaries and AI outputs)
* **File Streaming:** Multer + PDF-Parse (Secure in-memory binary tracking)

---

## 🏗️ System Architecture

The application uses an decoupled model-view-controller paradigm, ensuring clear isolation of business processes from network presentation interfaces.

```
   +--------------------------------------------------------+
   |                  React 19 Frontend                     |
   |  (Tailwind v4 | TanStack Query v5 | Framer Motion v4)  |
   +---------------------------+----------------------------+
                               |
                      HTTPS Secured Requests
                    (With HttpOnly JWT Cookie)
                               v
   +--------------------------------------------------------+
   |               Express REST API Gateway                 |
   |  (Global Error Interceptors | Cors | Zod Validation)   |
   +---------------------------+----------------------------+
                               |
        +----------------------+----------------------+
        |                                             |
        v                                             v

+------------------------+                     +------------------------+
|      Mongoose ODM      |                     |   Google Gemini SDK    |
|   (MongoDB Atlas)      |                     |  (Structured Outputs)  |
+------------------------+                     +------------------------+
```

### Data Pipeline Sequence
1. **File Ingestion:** The client uploads a resume PDF via a secure multipart header.
2. **Buffer Extraction:** The backend intercepts the file as a short-lived RAM buffer using Multer, passing it immediately to `pdf-parse`.
3. **Structured Transformation:** Raw data strings are pushed to Google Gemini along with strict Zod operational requirements, outputting structured JSON data.
4. **Immutable Entry:** The platform creates an independent data log matching structural schemas, maps it to the parent profile, and drops cached data locks across relevant TanStack hooks.

---

## 📂 Project Structure

```text
ai-resume-roster/
├── backend/
│   ├── config/             # Database & Environment variable bootstrap configs
│   │   ├── db.js
│   │   └── env.js
│   ├── middleware/         # Security, rate limiters, and validation layers
│   │   ├── auth.js
│   │   ├── errorHandler.js
│   │   ├── rateLimit.js
│   │   ├── upload.js
│   │   └── validate.js
│   ├── models/             # Mongoose schemas (strict index definitions)
│   │   ├── analysis.js
│   │   ├── resume.js
│   │   └── resumeVersion.js
│   ├── routes/             # Isolated REST routing domains
│   │   ├── analytics.js
│   │   ├── auth.js
│   │   ├── dashboard.js
│   │   └── resumes.js
│   ├── services/           # Heavy multi-step core business logic services
│   │   ├── diffService.js
│   │   ├── gemini.js
│   │   ├── pdfService.js
│   │   └── structuredParser.js
│   ├── utils/              # Global helpers (Async wrappers, API error entities)
│   │   ├── APIError.js
│   │   └── asyncHandler.js
│   ├── .env.example
│   ├── package.json
│   └── src/server.js       # Production application bootstrapper
│
├── frontend/
│   ├── src/
│   │   ├── api/            # Normalized Axios communication layers
│   │   │   ├── client.js
│   │   │   ├── resumes.js
│   │   │   └── auth.js
│   │   ├── components/     # Atomic reusable UI components categorized by domain
│   │   │   ├── analysis/   # Score metrics, issues list, and rewrite items
│   │   │   ├── dashboard/  # Trend lines, gauges, and historical summaries
│   │   │   └── ui/         # Shadcn design structures (Borders, Buttons, Badges)
│   │   ├── context/        # Core state engines (Auth initialization, Theme tracking)
│   │   ├── hooks/          # TanStack Query wrappers for clean lifecycle mutations
│   │   ├── pages/          # Complete transactional router viewport layouts
│   │   ├── index.css       # Tailwind v4 theme definitions and custom design tokens
│   │   ├── routes.jsx      # System navigation tree mapping rules
│   │   └── main.jsx        # Document bootstrap node setup
│   ├── package.json
│   └── vite.config.js

```

---

## 🔒 Security Features

* **XSS Mitigation Protocol:** Access tokens are stored inside signed, `HttpOnly` cookie layers, making it impossible for client-side JavaScript execution scripts to access them.
* **CSRF Safeguards:** Enforces strict Cross-Origin Resource Sharing (CORS) constraints linked to verified origin targets.
* **Intelligent AI Rate Limiting:** Includes tracking systems (`express-rate-limit`) that restrict automated tasks to a maximum of 5 analysis requests per minute per authenticated user, preventing API credential abuse.
* **Sanitized Data Payloads:** Uses database projection exclusions (`select("-rawText")`) across large fetch requests, hiding large text structures to protect user data and speed up response times.
* **Secure Content Processing:** File validation layers intercept uploads at the middleware level, blocking malformed file types and files larger than 5MB before they can consume system resources.

---

## 🛠️ Installation & Setup

### Prerequisites

* Node.js v18.x or greater installed locally
* A running MongoDB Atlas Cluster
* A Google AI Studio Key (Gemini API access)

### 1. Backend Configuration

Navigate to the server directory and initialize environment variables:

```bash
cd backend
npm install

```

Create a `.env` file within your `/backend` root directory using the following template:

```env
NODE_ENV=development
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
JWT_SECRET=your_hex_generated_64_byte_string
JWT_EXPIRES_IN=7d
COOKIE_NAME=resume_roster_token
CLIENT_ORIGIN=http://localhost:5173
GEMINI_API_KEY=your_google_ai_studio_api_key
GEMINI_MODEL=gemini-2.5-flash

```

Start the local API development environment:

```bash
npm run dev

```

### 2. Frontend Configuration

Open a secondary terminal workspace, configure client modules, and run the interface builder:

```bash
cd frontend
npm install
npm run dev

```

Open your browser and navigate to `http://localhost:5173` to verify the deployment.

---

## 💡 Challenges Solved

### Malformed LLM Outputs and JSON Drift

* *The Problem:* LLM outputs can be unpredictable. Slight changes in inputs can cause models to return broken JSON formatting, trailing commas, or markdown wrappers, causing backend parsers to crash.
* *The Solution:* We built a multi-tier protection layer. First, we configured the Gemini SDK with a strict **Structured Output Schema**. Then, we passed the response through an independent **Zod validation engine**. If the model ever misses key schema parameters, the system intercepts the error and fills in sensible defaults instead of crashing.

### Preserving Resume Structure During Local Revisions

* *The Problem:* Asking an AI to reconstruct an entire resume document after updating a few experience bullets often alters independent dates, names, or formatting layouts, corrupting the profile data.
* *The Solution:* We decoupled the text revision workflows. The platform maps isolated ID tokens to individual experience elements. When updates are accepted, a **bullet patching algorithm** deep-clones the previous structure and weaves the new text directly into the exact target index, keeping the rest of the resume structure intact.

---

## 🎯 Learning Outcomes

* **Advanced Data Structure Design:** Gained experience managing complex, nested sub-schemas in Mongoose while enforcing indexing patterns to optimize cross-document aggregations.
* **Deterministic AI Engineering:** Mastered LLM structural outputs, prompt framing, and low-temperature adjustments to treat LLM endpoints like reliable database APIs.
* **Modern State Syncing:** Implemented TanStack Query to manage server state caching, background invalidations, and optimistic rendering states.

---

## 🔮 Future Improvements

* **Automated OCR Parsing System:** Add cloud-based OCR scanning modules to accurately extract text from flattened, scanned, or image-only resume PDFs.
* **Tailored Job Ad Scraper:** Build browser extension endpoints to scrape active job postings, allowing users to match resumes against specific live openings with one click.
* **Multi-User Shared Analytics Panels:** Build multi-tenant collaboration dashboards for university career centers or recruitment teams to track group placement metrics.

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps to contribute to the project:

1. Fork the repository layout.
2. Spin up an independent feature tracking branch (`git checkout -b feature/AmazingFeature`).
3. Commit your updates (`git commit -m 'Add some AmazingFeature'`).
4. Push the branch tracking rules to your upstream workspace (`git push origin feature/AmazingFeature`).
5. Open a formal Pull Request for review.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.

---
