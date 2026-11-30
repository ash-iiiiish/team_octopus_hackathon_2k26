# Prepwise

Prepwise is an AI-powered study workspace that turns a student's notes into
answers, mind maps, revision topics, and a personalized study roadmap.

The active application in the project root uses **FastAPI**, **PostgreSQL**, and
a static JavaScript frontend. The `_legacy` directory contains an older
Streamlit prototype; use the root `app.py` to run the current application.

## Features

- Ask questions about uploaded or pasted study notes.
- Upload PDF, Markdown, and text files to a searchable study library.
- Generate interactive mind maps and extract topics from notes.
- Create and organize notes, including notes generated from mind maps.
- Track topic mastery, quizzes, and study progress.
- Build a study roadmap with spaced revision, or generate a short-notice crisis
  plan.
- Use the app without an AI key; add a Groq API key for live AI-generated
  responses.
- Load optional sample Operating Systems notes and demo activity during setup.

## Screenshots

The screenshots below are shown in the same order as the numbered files in the
[`images/`](images/) folder.

### 1. Study workspace

![Prepwise study workspace](images/1.png)

### 2. Notes

![Prepwise notes workspace](images/2.png)

### 3. Mind map

![Prepwise generated mind map](images/3.png)

### 4. Weekly planner

![Prepwise weekly planner](images/4.png)

### 5. Study roadmap

![Prepwise roadmap overview](images/5.png)

### 6. Crisis plan setup

![Prepwise crisis plan setup](images/6.png)

### 7. Generated crisis plan

![Prepwise generated crisis plan](images/7.png)

## Requirements

- Python 3.10 or newer
- PostgreSQL 14 or newer
- Docker Desktop (optional, for running PostgreSQL in a container)
- A Groq API key (optional)

## Run on Windows

Open PowerShell in the project directory:

```powershell
cd C:\path\to\team_octopus_hackathon_2k26
```

### 1. Start PostgreSQL

To run a local development database with Docker:

```powershell
docker run --name prepwise-postgres `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=dev-password `
  -e POSTGRES_DB=prepwise `
  -p 5432:5432 `
  -d postgres:16
```

If the container already exists, start it with:

```powershell
docker start prepwise-postgres
```

You can use an existing PostgreSQL server instead; make sure its connection
details match the `DATABASE_URL` setting below.

### 2. Create a virtual environment and install dependencies

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

If PowerShell prevents virtual-environment activation, run the interpreter
directly instead:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root. Add your own PostgreSQL connection
string and, if desired, your Groq API key:

```env
DATABASE_URL=postgresql://postgres:dev-password@localhost:5432/prepwise
GROQ_API_KEY=
GROQ_MODEL=openai/gpt-oss-120b
```

`GROQ_API_KEY` is optional. Leave it empty to use the app's non-LLM fallback
responses. To enable live AI responses, add a key from
[Groq Console](https://console.groq.com/keys).

Keep `.env` private; it is excluded from Git. Do not commit API keys or database
passwords.

### 4. Run the application

```powershell
python -m uvicorn app:app --reload
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser. The database
schema is initialized automatically when the app starts. Interactive API
documentation is available at [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).

Press **Ctrl+C** in the terminal to stop the server. To stop the Docker database:

```powershell
docker stop prepwise-postgres
```

## Project structure

```text
team_octopus_hackathon_2k26/
├── app.py                    # FastAPI application and API routes
├── requirements.txt          # Python dependencies
├── backend/
│   ├── ai.py                 # Chat, quiz, mind map, and fallback generation
│   ├── config.py             # Environment-based configuration
│   ├── db.py                 # PostgreSQL connection and query helpers
│   ├── planner.py            # Study roadmap planning
│   ├── progress.py           # Mastery and progress reporting
│   ├── rag.py                # Note ingestion and full-text retrieval
│   ├── schema.sql            # Database schema
│   └── sample_notes.md       # Sample Operating Systems study notes
├── static/
│   ├── index.html
│   ├── css/
│   └── js/
├── images/                   # Numbered application screenshots
└── _legacy/                  # Previous Streamlit prototype
```

## Troubleshooting

- **Database connection refused:** Check that PostgreSQL is running and that
  `DATABASE_URL` uses the correct host, port, database name, username, and
  password.
- **AI indicator shows demo mode:** This is expected when `GROQ_API_KEY` is
  empty. Add a valid key to `.env` and restart the server to enable live AI.
- **Blank page:** Open the browser developer tools and check the Console and
  Network tabs for failed JavaScript or stylesheet requests. Confirm the
  frontend files under `static/` are present and are being served by the app.
