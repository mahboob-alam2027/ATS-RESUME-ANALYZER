# 🎯 ATS Resume Analyzer

> **Understand your resume. Measure its strengths. Make every application more intentional.**

An AI-assisted resume analysis platform that evaluates a resume's structure, content, skills, and compatibility with a target job description. It combines a **Streamlit** interface, **FastAPI** backend, NLP/semantic analysis, Groq-powered structured extraction, and Supabase authentication and history.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Streamlit-Frontend-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/NLP-spaCy%20%7C%20Sentence%20Transformers-8A2BE2" alt="NLP">
  <img src="https://img.shields.io/badge/Database-Supabase-3ECF8E?logo=supabase&logoColor=white" alt="Supabase">
</p>

---

## ✨ What can it do?

Upload a resume and receive a structured review designed to help you improve it before applying.

| Capability | What you get |
|---|---|
| 📄 Resume parsing | Extracts text from PDF and DOCX files, including detected hyperlinks |
| 🎯 Overall ATS-style score | A score from 0–100 with a plain-language interpretation |
| 📊 Score breakdown | Separate scores for formatting, keywords, content, skill evidence, and ATS compatibility |
| 🧠 Skill validation | Checks whether listed skills are supported by project or experience descriptions using semantic similarity |
| 🔎 Job-description comparison | Compares a resume with a supplied job description and reports match percentage, matched terms, missing keywords, and skill gaps |
| 💡 Actionable feedback | Flags resume issues with severity, explanation, suggested fixes, action items, and examples |
| 💪 Strengths and priorities | Highlights detected strengths and issues that deserve attention |
| 📥 Exportable reports | Generates a combined PDF report and a plain-text summary |
| 🔐 Accounts and history | Supabase sign-in/sign-up, Google OAuth, and per-user analysis history |

## 🧭 How the analysis works

The application has two analysis modes:

- **General ATS Score** — reviews the resume on its own.
- **Job Description Comparison** — performs the same review and additionally compares the resume with a job description. You can paste the job description or provide a `.txt` file.

### Analysis flow

```mermaid
flowchart TD
    A[📄 Upload PDF or DOCX] --> B[Validate file and extract text]
    B --> C[Groq LLM: structured resume extraction]
    C --> D[spaCy + Sentence Transformers]
    D --> E[Score resume dimensions]
    E --> F{Job description supplied?}
    F -- Yes --> G[Parse JD and compare keywords + semantic similarity]
    F -- No --> H[Resume-only results]
    G --> I[Feedback, strengths and action items]
    H --> I
    I --> J[Streamlit results dashboard]
    J --> K[PDF / text export]
    J --> L[Save and revisit analysis history]
```

### Scoring dimensions

The backend calculates five component scores. The maximum points for each component add up to 100.

| Dimension | Maximum points | What is evaluated |
|---|---:|---|
| 📝 Formatting | 20 | Presence and structure of key resume sections and readable bullet points |
| 🔑 Keywords | 25 | Resume keywords and skills, with job-description keyword coverage when a JD is supplied |
| ✍️ Content quality | 25 | Action verbs, measurable achievements, and grammar-related signals |
| ✅ Skill validation | 15 | Whether listed skills have supporting evidence in projects or experience |
| 🤖 ATS compatibility | 15 | Structural signals and potential parsing/privacy concerns |

When a job description is supplied, the JD match percentage combines keyword overlap (**60%**) and semantic similarity (**40%**). The overall ATS-style score also applies configured bonuses and penalties. These are project-defined heuristics—not scores issued by a real ATS vendor—and should be treated as guidance rather than a hiring prediction.

## 🖥️ Interface walkthrough

The Streamlit app is organized into four main areas:

1. **🏠 Home** — project introduction and entry point.
2. **🎯 ATS Scorer** — choose an analysis mode, upload a resume, optionally provide a job description, and inspect the results dashboard.
3. **📊 History** — revisit or delete saved analyses for the signed-in account.
4. **📚 Resources** — practical ATS resume tips and keyword examples.

The results dashboard presents the overall score, component breakdown, strengths, flagged issues, skill validation, optional JD comparison, detailed feedback, and prioritized action items.

## 🧰 Technology stack

| Layer | Tools |
|---|---|
| Frontend | Streamlit, custom CSS |
| Backend API | FastAPI, Uvicorn, Pydantic |
| Resume extraction | pdfplumber, PyPDF2, python-docx, python-magic |
| Structured extraction | Groq API — `llama-3.3-70b-versatile` |
| NLP | spaCy — `en_core_web_md` |
| Semantic similarity | Sentence Transformers — `all-MiniLM-L6-v2`, NumPy |
| Keyword matching | RapidFuzz |
| Authentication | Supabase Auth, Google OAuth, PyJWT |
| Analysis history | Supabase REST API / PostgreSQL |
| PDF reports | Jinja2, WeasyPrint |

## 🗂️ Project structure

```text
ATS-RESUME-ANALYZER/
├── backend/
│   ├── api/
│   │   ├── auth.py                 # Supabase JWT verification
│   │   └── routes.py               # Analysis, history, health and PDF endpoints
│   ├── core/
│   │   └── config.py               # Environment variables and scoring settings
│   ├── database.py/
│   │   └── supabase_db.py          # Persist, retrieve and delete analysis history
│   ├── models/
│   │   └── schemas.py              # Pydantic request/response models
│   ├── services/
│   │   ├── ats_scorer.py           # Component and overall scoring
│   │   ├── feedback_engine.py      # Resume issue detection
│   │   ├── groq_parser.py          # Resume and JD structured extraction
│   │   ├── jd_matcher.py           # Keyword and semantic JD matching
│   │   ├── pdf_export.py           # HTML-to-PDF conversion
│   │   ├── recommendation_engine.py# Prioritized improvement recommendations
│   │   ├── report_generator.py     # HTML report rendering
│   │   └── resume_parser.py        # File validation and text extraction
│   ├── templates/                  # HTML report templates
│   ├── utils/                      # File, logging and matching helpers
│   └── main.py                     # FastAPI application entry point
├── frontend/
│   ├── assets/styles.css           # Custom interface styling
│   ├── components/                 # Dashboard and reusable result sections
│   ├── services/                   # Backend API and Supabase clients
│   ├── views/                      # Home, scorer, history and resources pages
│   └── streamlit_app.py            # Streamlit application entry point
├── jupyter notebook/
│   ├── 01_EDA_and_DATA_prep.ipynb
│   ├── 02_BERT_EMBEDDINGS.ipynb
│   └── 03_BERT_FINETUNE.ipynb
├── ml model/
│   └── finetuned-bert/             # Exported Sentence Transformers model files
└── requirements.txt                # Backend + frontend dependencies
```

The notebooks document exploratory data preparation, embedding experiments, and BERT fine-tuning. The runtime configuration currently loads the Sentence Transformers model named by `SENTENCE_TRANSFORMER_MODEL` (default: `all-MiniLM-L6-v2`); the presence of the fine-tuned model directory does not mean it is selected automatically.

## ⚙️ Run locally

### 1. Prerequisites

- Python 3.10 or newer
- Git
- A Supabase project (Auth and database)
- A Groq API key
- System libraries required by WeasyPrint if you want PDF export on Linux

### 2. Clone the repository

```bash
git clone https://github.com/mahboob-alam2027/ATS-RESUME-ANALYZER.git
cd ATS-RESUME-ANALYZER
```

### 3. Create and activate a virtual environment

**Windows PowerShell**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies and the spaCy model

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m spacy download en_core_web_md
```

The API loads spaCy and Sentence Transformers models during startup. The first Sentence Transformers model load may download model files if they are not already cached.

**Linux PDF-export libraries (WeasyPrint)**

On Debian/Ubuntu, install the system packages required by WeasyPrint:

```bash
sudo apt-get update
sudo apt-get install -y libcairo2 libpango-1.0-0 libpangoft2-1.0-0 libffi-dev
```

On Fedora:

```bash
sudo dnf install -y cairo pango gdk-pixbuf2 libffi
```

### 5. Configure environment variables

Create a `.env` file in the repository root. Keep this file private and never commit real credentials.

```dotenv
# Groq — required for structured resume/JD extraction
GROQ_API_KEY=your_groq_api_key

# Supabase project
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_supabase_anon_key

# Backend database access (service-role key; backend only)
SUPABASE_KEY=your_supabase_service_role_key

# Token verification:
# Configure SUPABASE_URL for Supabase JWKS verification.
# SUPABASE_JWT_SECRET is needed only when verifying HS256 JWTs.
SUPABASE_JWT_SECRET=your_supabase_jwt_secret

# Optional — defaults to all-MiniLM-L6-v2
SENTENCE_TRANSFORMER_MODEL=all-MiniLM-L6-v2

# Optional — OAuth callback URL (must match Supabase provider settings)
AUTH_REDIRECT_URL=http://localhost:8501
```

For the Streamlit frontend, you can alternatively provide Supabase settings through Streamlit secrets. Create `frontend/.streamlit/secrets.toml` (do not commit it):

```toml
[supabase]
url = "https://your-project.supabase.co"
anon_key = "your_supabase_anon_key"

[backend]
url = "http://localhost:8000"

[google_oauth]
redirect_uri = "http://localhost:8501"
```

The frontend reads `backend.url` from Streamlit secrets and otherwise uses `http://localhost:8000`. Configure the Supabase Google provider and its redirect URLs in the Supabase dashboard if you want Google sign-in.

**Important:** `SUPABASE_KEY` is the service-role key used by the backend to write/read analysis records. It bypasses Row Level Security. Keep it exclusively on the server; never place it in frontend code, Streamlit public secrets, or a public repository. The frontend should use only the anon key.

### 6. Prepare the Supabase database

The backend stores analysis history in a table named `analyses`. Create a table with columns compatible with the following schema (the `id` can be generated by the database):

```sql
create table if not exists public.analyses (
    id uuid primary key default gen_random_uuid(),
    user_id uuid not null,
    filename text not null,
    ats_score double precision default 0,
    keyword_match double precision default 0,
    missing_keywords jsonb default '[]'::jsonb,
    created_at timestamptz not null default now(),
    analysis_result jsonb not null
);

create index if not exists analyses_user_created_at_idx
    on public.analyses (user_id, created_at desc);
```

The backend scopes history reads and deletes by the authenticated user's ID. Because it uses the service-role key, database access is privileged; configure and protect the backend carefully.

### 7. Start the backend

From the repository root:

```bash
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

Useful backend URLs:

- API root: http://localhost:8000/
- Health check: http://localhost:8000/api/v1/health
- Interactive Swagger docs: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

### 8. Start the frontend

Open a second terminal, activate the same virtual environment, and run:

```bash
streamlit run frontend/streamlit_app.py
```

Then open http://localhost:8501, sign in, and navigate to **ATS Scorer**.

## 🔌 API overview

All application endpoints are under `/api/v1`. Protected endpoints require a Supabase access token in the header:

```http
Authorization: Bearer <supabase_access_token>
```

| Method | Endpoint | Authentication | Purpose |
|---|---|---|---|
| `GET` | `/api/v1/health` | No | Check whether NLP models are loaded |
| `POST` | `/api/v1/analyze-resume` | Yes | Analyze an uploaded resume; optional `job_description` form field |
| `GET` | `/api/v1/history` | Yes | Retrieve the signed-in user's analysis history |
| `DELETE` | `/api/v1/history/{analysis_id}` | Yes | Delete a history entry belonging to the signed-in user |
| `POST` | `/api/v1/generate-pdf` | Yes | Generate a PDF from an analysis response |
| `GET` | `/api/v1/history/{analysis_id}/pdf` | Yes | Generate a PDF for a saved analysis |

### Resume upload constraints

- The backend enforces a **5 MB** maximum file size.
- PDF and DOCX are the supported extraction formats.
- Legacy `.doc` is detected by the upload validation layer but its parser currently returns an unsupported-format error. Convert it to PDF or DOCX first.
- Scanned/image-only PDFs are not OCR-processed; the PDF must contain selectable text.
- For job descriptions, paste the text or upload a `.txt` file through the current frontend.

## 🔐 Data, privacy and security notes

- Resume files are sent from the Streamlit frontend to the configured FastAPI backend for processing.
- Structured resume and job-description extraction uses the Groq API. Do not assume that uploaded content stays entirely on your local machine.
- When Supabase database configuration is present, analysis results are saved to the `analyses` table for the authenticated user.
- Authentication is handled by Supabase; the backend verifies access tokens before protected operations.
- Keep all API keys and service-role credentials out of source control. Use environment variables or private deployment secrets.
- Review the privacy and data-retention terms of the services you configure before uploading personal documents.

## ⚠️ Current limitations

- This is an ATS-style guidance tool, not an official ATS integration or a guarantee of interview selection.
- Scanned PDFs and OCR are not supported by the current extraction pipeline.
- The frontend currently accepts pasted job-description text or a `.txt` job-description file; PDF/DOCX job descriptions are not parsed by the frontend.
- Grammar and location-related score signals currently use default result objects in the main analysis flow; do not interpret them as a comprehensive grammar checker or a complete privacy scan.
- Model downloads and inference can make the first backend startup slower.
- A working local setup requires external Groq and Supabase configuration.

## 🛠️ Troubleshooting

| Problem | Things to check |
|---|---|
| Frontend cannot connect to API | Confirm Uvicorn is running on port 8000 and `[backend].url` points to the correct API origin |
| Authentication is unavailable | Check `SUPABASE_URL`, `SUPABASE_ANON_KEY`, Supabase Auth settings, and redirect URLs |
| API reports auth configuration errors | Configure `SUPABASE_URL` for JWKS verification, or configure the JWT secret when using HS256 tokens |
| Groq parsing fails | Check `GROQ_API_KEY`, network connectivity, API quota, and the backend logs |
| spaCy model cannot be loaded | Run `python -m spacy download en_core_web_md` in the active environment |
| PDF export fails on Linux | Install the WeasyPrint system libraries listed above |
| Resume upload is rejected | Use a text-based PDF or DOCX smaller than 5 MB |

## 🤝 Contributing

Contributions, bug reports, and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-change`.
3. Make your changes and test the affected workflow.
4. Commit your work: `git commit -m "Add: your change"`.
5. Push the branch and open a Pull Request.

Please avoid committing `.env`, `secrets.toml`, uploaded resumes, private model credentials, or other sensitive data.

## 📄 License

No root-level license file was present in the repository when this README was prepared. Add a `LICENSE` file if you intend to publish the project under an open-source license.

---

<p align="center">
  Built with 🧠 NLP, 🤖 AI, and ☕ Python.
</p>
