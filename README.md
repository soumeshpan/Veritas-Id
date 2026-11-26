# 🛡️ VeritasID — Digital Content Provenance & AI Authenticity Platform

[![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-6.3-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Express.js](https://img.shields.io/badge/Express.js-5.2-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![SQLite3](https://img.shields.io/badge/SQLite-3.0-003B57?logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![License](https://img.shields.io/badge/License-ISC-green)](LICENSE)

> **VeritasID** is a full-stack digital content provenance and authenticity verification engine. It establishes a tamper-evident chain of trust for digital text assets through **cryptographic fingerprinting (SHA-256)**, **hybrid AI-generated text detection (LLMs + statistical heuristics)**, and **dynamic trust scoring algorithms**.

---

## 📌 Table of Contents
- [Executive Overview](#-executive-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Core Engineering Modules](#-core-engineering-modules)
- [Algorithmic & Mathematical Deep Dive](#-algorithmic--mathematical-deep-dive)
- [Database Schema & Ledger Design](#-database-schema--ledger-design)
- [API Reference](#-api-reference)
- [Tech Stack & Engineering Justifications](#-tech-stack--engineering-justifications)
- [Getting Started & Local Development](#-getting-started--local-development)
- [Interview Preparation Guide (Technical Q&A)](#-interview-preparation-guide-technical-qa)
- [Future Roadmap & Production Scaling](#-future-roadmap--production-scaling)

---

## 🚀 Executive Overview

In the age of generative AI, large language models (LLMs) can generate high-volume synthetic text indistinguishable from human writing. This creates severe challenges in **academic integrity**, **journalistic provenance**, **legal documentation**, and **technical recruiting**.

VeritasID tackles this by functioning as a **Content Passport System**:
1. **Intake & Minting:** A creator submits original content, generating a cryptographically secure digital passport stamped with origin, timestamp, and metadata.
2. **AI Probability Evaluation:** Analyzes linguistic burstiness, vocabulary entropy, and deep semantics via an LLM judge pipeline backed by local statistical fallbacks.
3. **Trust Scoring:** Formulates a normalized $0-100$ trust score using a non-linear decay curve.
4. **Instant Verification:** Anyone can query the ledger with candidate text to prove bit-level integrity or instantly detect alterations.

---

## ✨ Key Features

- **🔐 Cryptographic Content Fingerprinting:** Generates SHA-256 deterministic hashes for bit-for-bit tamper detection.
- **🤖 Dual-Layer AI Detection Engine:**
  - *Primary layer:* Real-time inference via OpenRouter API (Meta LLaMA 3 8B Instruct / GPT-3.5) with prompt-engineered classification.
  - *Secondary layer (Resilience fallback):* Multi-variable statistical heuristic assessing burstiness (sentence length variance) and stylistic LLM vocabulary markers.
- **📊 Non-Linear Trust Scoring Engine:** Exponential decay model penalizing high AI probability while rewarding structural consistency and origin integrity.
- **📜 Tamper-Proof Digital Certificates:** Issues a unique `contentId` (e.g. `VID-1711910283921-A4F8B2`) with verification badges, timestamp records, and sharable credentials.
- **🔍 Zero-False-Match Public Verification:** Identifies unchanged authentic documents vs modified or uncertified texts with sub-millisecond hash indexing.
- **🎨 Modern Glassmorphic Dark UI:** Built with Tailwind CSS v4, Motion (Framer Motion), Radix UI primitives, dynamic SVG radial meters, and animated shader backgrounds.
- **🔑 Session & Route Authentication:** Context-driven state management with private route protection for generation workflows.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Client["Frontend Client (React 18 + Vite :5173)"]
        UI[User Interface & Glassmorphism UI]
        Router[React Router 7 + PrivateRoute]
        Context[AuthContext - LocalStorage State]
        GenPage[Generate Passport Page]
        VerPage[Verify Content Page]
        ScoreMeter[Animated TrustScoreMeter SVG]
    end

    subgraph Backend["Backend Gateway (Express.js 5 :3001)"]
        APIRouter["API Router (/api)"]
        AuthModule["Auth Controller (/auth/signup, /auth/login)"]
        IntakeEngine["Module A: Intake Engine (/generate)"]
        VerifierEngine["Module D: Passport Verifier (/verify)"]
        
        subgraph Detection["Module B: AI Detection Subsystem"]
            AIEval["LLM Evaluator (OpenRouter / OpenAI)"]
            Heuristic["Statistical Heuristic Fallback\n- Burstiness Variance\n- LLM Lexical Markers"]
        end

        TrustCalc["Module C: Trust Score Algorithm"]
        Crypto["Crypto Subsystem (SHA-256)"]
    end

    subgraph Storage["Persistence Layer (SQLite3 Engine)"]
        DB[(veritas.db)]
        TUsers["users (id, email, password, createdAt)"]
        TPassports["passports (contentId, hash, content, trustScore, aiProbability...)"]
    end

    UI --> Router
    Router --> GenPage & VerPage
    Context -.-> Router

    GenPage -->|POST /api/generate| IntakeEngine
    VerPage -->|POST /api/verify| VerifierEngine

    IntakeEngine --> Crypto
    IntakeEngine --> Detection
    AIEval -.->|Failover on Timeout/429| Heuristic
    Detection --> TrustCalc
    IntakeEngine --> DB

    VerifierEngine --> Crypto
    VerifierEngine --> DB
```

---

## 🧩 Core Engineering Modules

### Module A: The Intake Engine (`/api/generate`)
- Accepts raw payload text.
- Executes `crypto.createHash('sha256').update(content).digest('hex')`.
- Performs an idempotent lookup in SQLite: if identical text was previously certified, returns the existing record immediately without re-billing AI tokens.
- Invokes Module B and Module C to compute the provenance score.
- Generates a collision-resistant identifier: `VID-${Date.now()}-${crypto.randomBytes(4).toString('hex').toUpperCase()}`.
- Persists record into `passports` table.

### Module B: The AI Detection Subsystem
- **API Mode:** Sends structured prompt to OpenRouter/OpenAI with `temperature: 0.1` asking for a normalized probability float between `0.0` and `1.0`.
- **Heuristic Resilient Fallback:** Automatically activated if the external API fails, encounters rate-limiting (429), or if no API key is supplied.
  1. *Lexical Pattern Matching:* Analyzes 20+ signature LLM transitional tokens (`delve`, `tapestry`, `multifaceted`, `testament to`, `intricate`, etc.).
  2. *Sentence Length Variance (Burstiness):* Calculates statistical variance ($\sigma^2$) across sentence lengths. Human writers exhibit high burstiness (varying short and complex sentences); LLMs produce uniform sentence lengths with low variance ($\sigma^2 < 20$).

### Module C: Trust Scoring Algorithm
Computes an explainable score between $0$ and $100$ reflecting overall document credibility. (See [Algorithmic Deep Dive](#-algorithmic--mathematical-deep-dive) below).

### Module D: The Public Passport & Integrity Verifier (`/api/verify`)
- Generates the SHA-256 hash of the submitted content.
- Queries the ledger for an exact hash match.
- If found: returns status `authentic` with metadata, original issuance date, and certification badge.
- If not found: flags as `modified`, indicating that either a single character was altered or the content was never certified.

---

## 📐 Algorithmic & Mathematical Deep Dive

### 1. Trust Score Formulation
The Trust Score $S \in [0, 100]$ is computed as:

$$S = \text{clamp}\left(0, 100, \left\lfloor (1 - P_{\text{AI}})^{1.5} \times 100 + \Delta_{\text{structural}} + \Delta_{\text{origin}} \right\rfloor\right)$$

Where:
- $P_{\text{AI}} \in [0.0, 1.0]$: Probability of AI generation.
- **Exponential Penalty ($(1 - P_{\text{AI}})^{1.5}$):** A linear drop is insufficient for authenticity verification. If a document has an 80% chance of being AI-generated ($P_{\text{AI}} = 0.8$), a linear score yields $20$, but our $1.5$ power curve drops the base score to $(0.2)^{1.5} \times 100 \approx 8.94$, rapidly degrading trust for suspected synthetic media.
- $\Delta_{\text{structural}} = (C_{\text{struct}} - 0.9) \times 10$: Minor score adjustment based on structural grammar consistency ($C_{\text{struct}} \in [0.8, 1.0]$).
- $\Delta_{\text{origin}}$: 0 for newly minted documents, $-5$ for re-submitted or non-origin variations.

```
AI Probability vs Trust Score (Base Curve):
P_AI = 0.00  -->  Base Score = 100.0  (Authentic Human)
P_AI = 0.20  -->  Base Score =  71.5  (Mostly Human)
P_AI = 0.50  -->  Base Score =  35.3  (Borderline / Hybrid)
P_AI = 0.80  -->  Base Score =   8.9  (High AI Probability)
P_AI = 0.95  -->  Base Score =   1.1  (Synthetic / Generated)
```

### 2. Burstiness Proxy (Statistical Variance of Sentence Lengths)
For sentence word counts $L = \{l_1, l_2, \dots, l_n\}$:

$$\mu = \frac{1}{n} \sum_{i=1}^n l_i, \quad \sigma^2 = \frac{1}{n} \sum_{i=1}^n (l_i - \mu)^2$$

- If $\sigma^2 < 20$: Penalize credibility (indicative of monotonous machine generation).
- If $\sigma^2 > 40$: Reward human credibility (indicative of natural rhythm and sentence length fluctuation).

### 3. Cryptographic Avalanche Effect (SHA-256)
A single changed punctuation mark or space produces an entirely distinct 256-bit hash:
$$\text{SHA256}(\text{"Hello world."}) \neq \text{SHA256}(\text{"Hello world!"})$$
This guarantees that **no modified or partially plagiarized text can pass as the original certified asset**.

---

## 🗄️ Database Schema & Ledger Design

The storage layer uses SQLite configured with **Write-Ahead Logging (WAL)** mode for concurrent read operations.

```sql
-- Certified Documents Ledger
CREATE TABLE IF NOT EXISTS passports (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  contentId TEXT UNIQUE NOT NULL,            -- e.g. VID-171191028-A4F8
  hash TEXT UNIQUE NOT NULL,                 -- SHA-256 hex string (indexed)
  content TEXT NOT NULL,                     -- Original document text
  trustScore INTEGER NOT NULL,               -- Clamped score 0-100
  timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
  aiProbability REAL NOT NULL,               -- Float 0.0 to 1.0
  structuralConsistency REAL NOT NULL,       -- Consistency metric
  originVerification REAL NOT NULL           -- Verification coefficient
);

-- User Credentials & Accounts
CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  email TEXT UNIQUE NOT NULL,                -- User email
  password TEXT NOT NULL,                    -- SHA-256 hashed secret
  createdAt DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

---

## 📡 API Reference

### 1. Authenticate User (`POST /api/auth/login`)
```json
// Request Body
{
  "email": "user@example.com",
  "password": "yourpassword"
}

// Success Response (200 OK)
{
  "success": true,
  "user": {
    "id": 1,
    "email": "user@example.com",
    "createdAt": "2026-03-31T17:42:25"
  }
}
```

### 2. Register User (`POST /api/auth/signup`)
```json
// Request Body
{
  "email": "newuser@example.com",
  "password": "yourpassword"
}
```

### 3. Mint Content Passport (`POST /api/generate`)
```json
// Request Body
{
  "content": "Original research or editorial content text here..."
}

// Success Response (200 OK)
{
  "success": true,
  "certificate": {
    "id": 1,
    "contentId": "VID-1711910283921-9B3E2F1A",
    "hash": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
    "content": "Original research or editorial content text here...",
    "trustScore": 88,
    "aiProbability": 0.08,
    "structuralConsistency": 0.9,
    "originVerification": 1.0,
    "timestamp": "2026-03-31 17:45:00"
  }
}
```

### 4. Verify Content Authenticity (`POST /api/verify`)
```json
// Request Body
{
  "content": "Candidate text to inspect against certified ledgers..."
}

// Response: Authentic Match (200 OK)
{
  "status": "authentic",
  "certificate": {
    "contentId": "VID-1711910283921-9B3E2F1A",
    "trustScore": 88,
    "timestamp": "2026-03-31 17:45:00"
  }
}

// Response: Mismatch / Tampered (200 OK)
{
  "status": "modified",
  "modifications": [
    "Cryptographic hash mismatch. Content has been altered or never certified."
  ],
  "certificate": null
}
```

---

## 🛠️ Tech Stack & Engineering Justifications

| Layer | Technology | Engineering Justification |
|---|---|---|
| **Frontend Framework** | **React 18 + Vite 6** | Ultra-fast HMR, component tree reusability, modular bundle splitting. |
| **Type Safety** | **TypeScript 5** | Strict compile-time checks, typed API responses, resilient props contracts. |
| **Styling & Design** | **Tailwind CSS v4 + Radix UI** | Zero-runtime CSS styling, accessible headless primitives, responsive glassmorphism. |
| **Micro-Animations** | **Motion (`motion/react`)** | Fluid page transitions, radial SVG progress meters, interactive card expansions. |
| **Backend Runtime** | **Node.js + Express 5** | Non-blocking asynchronous I/O, lightweight middleware architecture, robust HTTP handling. |
| **Cryptography** | **Node.js `crypto`** | High-performance OpenSSL C++ bindings for deterministic SHA-256 hashing. |
| **Database** | **SQLite3 (with WAL mode)** | Zero-config, serverless ACID persistence, file-portable for rapid staging and demos. |
| **AI LLM Gateway** | **OpenRouter API** | Model-agnostic abstraction layer (Meta LLaMA 3, GPT-3.5) with cost and rate fallback. |

---

## ⚡ Getting Started & Local Development

### Prerequisites
- Node.js `>= 18.x`
- npm or pnpm

### 1. Clone the Repository
```bash
git clone https://github.com/soumeshpan/Veritas-Id.git
cd Veritas-Id
```

### 2. Install Dependencies
```bash
# Install frontend dependencies
npm install

# Install backend dependencies
cd server
npm install
cd ..
```

### 3. Configure Environment Variables
Inside the `server/` directory, create or edit `.env`:
```env
PORT=3001
OPENROUTER_API_KEY="your-openrouter-api-key-here"
AI_MODEL="meta-llama/llama-3-8b-instruct:free"
```
*(Note: If no API key is set, the system automatically runs the statistical heuristic fallback).*

### 4. Run Development Servers
You can start both servers together or individually:

```bash
# Terminal 1: Backend Server (:3001)
cd server
node index.js

# Terminal 2: Frontend Client (:5173)
npm run dev
```

Visit **`http://localhost:5173`** in your browser.

---

## 🎯 Interview Preparation Guide (Technical Q&A)

### Q1: "Walk me through what VeritasID is and the problem it solves."
> **Answer:** "VeritasID is a digital content provenance platform that certifies and verifies the authenticity of written content. With the exponential rise of generative AI, institutions face significant fraud in academia, journalism, and recruitment. VeritasID provides a two-sided solution: creators mint a verifiable digital passport with cryptographic fingerprinting (SHA-256) and AI probability scoring, while verifiers can validate whether an asset is genuine or tampered with in under 5 milliseconds."

### Q2: "Why did you use SHA-256 instead of fuzzy hashing or perceptual hashing?"
> **Answer:** "In VeritasID, our strict verification guarantee is bit-level cryptographic integrity. Algorithms like ssdeep or SimHash are designed to compute similarity metrics (e.g. 85% similar), which is useful for near-duplicate clustering. However, for legal citations, academic submissions, or official contracts, changing even a single word or negation alters the factual meaning. SHA-256 guarantees zero tolerance for unauthorized modifications through the cryptographic avalanche effect. For future iterations, a dual-layer approach could use SHA-256 for integrity and SimHash for delta-diffing."

### Q3: "How does the AI detection mechanism work when third-party APIs fail?"
> **Answer:** "We built a resilient, multi-tiered fallback architecture. The primary layer calls OpenRouter with low temperature (0.1) asking an LLM to evaluate the text. If that call encounters an outage, timeout, or rate-limit (HTTP 429), the server intercepts the exception and executes a local statistical heuristic pipeline. This fallback analyzes two primary markers:
> 1. **Burstiness:** Calculating the variance of sentence lengths ($\sigma^2$), since humans vary sentence lengths much more than LLMs.
> 2. **Lexical Density:** Counting over-represented machine transitional keywords (e.g., 'delve', 'tapestry', 'furthermore').
> This guarantees 100% uptime regardless of external API status."

### Q4: "Explain the reasoning behind your Trust Score mathematical formula."
> **Answer:** "A linear formula ($100 - P_{\text{AI}} \times 100$) is inadequate for authenticity assurance because a piece of text that has an 80% likelihood of being AI-generated should not receive a 'passing' grade of 20 out of 100. We designed an exponential decay function:
> $$\text{Base Score} = (1 - P_{\text{AI}})^{1.5} \times 100$$
> Under this model, an AI probability of 0.8 drives the base score down to ~8.9, reflecting severe risk. We then add or subtract minor adjustments for structural consistency and origin status, clamping the final output securely between 0 and 100."

### Q5: "How would you scale VeritasID to handle 100,000 requests per minute?"
> **Answer:**
> 1. **Caching Layer:** Place Redis in front of SQLite/PostgreSQL to cache SHA-256 lookups. Because SHA-256 is deterministic, cached lookups take $O(1)$ time with sub-millisecond response.
> 2. **Asynchronous Ingestion Workers:** Move LLM detection off the HTTP request-response cycle into a distributed task queue (e.g., BullMQ with Redis or Apache Kafka). Return an instant `202 Accepted` job ID to the client and notify via WebSockets or Server-Sent Events (SSE) upon scoring completion.
> 3. **Distributed Database:** Migrate SQLite to PostgreSQL with read replicas, sharded on `hash`.
> 4. **Decentralized Storage:** Export certificate hashes to a public blockchain or decentralized timestamping ledger (e.g., Ethereum smart contract or IPFS) for trustless public validation without relying on our central database."

### Q6: "What security improvements would you prioritize for a production deployment?"
> **Answer:**
> 1. **Password Hashing:** Currently, passwords use single-round SHA-256; for production, I would upgrade to **Argon2id** or **bcrypt** with a work factor of 12 and unique salts to protect against precomputed rainbow table attacks.
> 2. **JWT / HttpOnly Cookies:** Transition from local storage session tokens to signed, short-lived JWTs stored in `HttpOnly`, `SameSite=Strict` secure cookies to eliminate XSS token theft.
> 3. **API Rate Limiting:** Introduce `express-rate-limit` and DDoS mitigation with Cloudflare on intake routes."

---

## 🗺️ Future Roadmap & Production Scaling

- [ ] **Fuzzy Hash Diffing:** Implement `ssdeep` or Levenshtein distance diffing to highlight exact words added, removed, or paraphrased.
- [ ] **Multimodal Verification:** Extend fingerprinting to images and PDF documents via perceptual hashing (pHash) and visual EXIF metadata extraction.
- [ ] **On-Chain Attestation:** Provide optional Ethereum/Polygon smart contract timestamping using EIP-712 typed data signatures.
- [ ] **QR Code Passports:** Generate instant scannable QR verification badges embeddable in printed articles, resumes, and PDFs.
- [ ] **Browser Extension:** One-click right-click verification of web articles directly on publishers' websites.

---

## 👨‍💻 Author & Repository

- **Author:** Soumesh Pan
- **GitHub Repository:** [https://github.com/soumeshpan/Veritas-Id](https://github.com/soumeshpan/Veritas-Id)
- **License:** ISC
