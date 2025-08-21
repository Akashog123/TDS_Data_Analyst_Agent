# TDS Data Analyst Agent

Minimal FastAPI-based data analyst agent for scraping and extracting structured data.

Key files: [`app.py`](app.py:1), [`templates/index.html`](templates/index.html:1), [`requirements.txt`](requirements.txt:1), [`data_scrape.py`](data_scrape.py:1)

Prerequisites

- Python 3.9+
- Java (required by tabula-py for PDF table extraction)
- Google Chrome (for Playwright / Selenium)

Setup

1. Create and activate a virtual environment

    ```bash
    python -m venv .venv
    # Windows
    .venv\Scripts\activate
    # macOS / Linux
    source .venv/bin/activate
    ```

2. Install Python dependencies

    ```bash
    python -m pip install --upgrade pip
    python -m pip install -r requirements.txt
    ```

3. Install Playwright browsers (optional)

    ```bash
    playwright install
    ```

Environment variables

- The app uses python-dotenv to load a `.env` file. Create a file named [`.env`](.env:1) with values like:

```env
API_KEY=
OCR_API_KEY=
GEMINI_API=
GEMINI_API_2=
HORIZON_API=
GROK_API=
GROK_FIX_API=
OPENAI_GPT5_API_KEY=
CLAUDE_API_KEY=
```

Run the app

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

API usage

- POST `/aianalyst/` accepts multipart/form-data (it accepts uploaded files under any form field names). The server will:
  - Use the first uploaded `.txt` file as the questions file (one question per line).
  - Accept an optional dataset file (e.g. `.csv`, `.xlsx`, `.json`, `.pdf`, archives, images) under any field name.

Example curl:

```bash
curl -X POST "http://localhost:8000/aianalyst/" \
  -F "questions_file=@/path/to/questions.txt" \
  -F "data_file=@/path/to/data.csv"
```

Frontend and UI

- The lightweight frontend is served at GET `/`. The server will attempt to use Jinja2Templates to render [`templates/index.html`](templates/index.html:1) if jinja2 is installed. If jinja2 is not available a direct static file fallback is used so the UI still works.

- The bundled UI posts directly to `/aianalyst/` (not `/api`). If you use the included [`templates/index.html`](templates/index.html:1) it will submit multipart/form-data to `/aianalyst/`.

- To use the static file directly, keep [`templates/index.html`](templates/index.html:1) in the `templates/` directory and ensure jinja2 is installed (pip install jinja2).

Backend behavior notes

- The backend accepts multipart files under any form field names and automatically categorizes files by extension (first `.txt` as questions, first `.csv`, first `.pdf`, etc.). See implementation in [`app.py`](app.py:1).

- If the executed AI-generated code returns a JSON list (["ans1","ans2",...]) or a dict with numeric-string keys ({"0": "...","1":"..."}), the backend now normalizes the response to a mapping of question_text -> answer using the uploaded questions (one line per question). If no questions file is present the server will fall back to "Question N" keys.

- Diagnostic artifacts: the server saves `data_summary.json` and `broken_down_tasks.txt` in the working directory for debugging; these are produced during processing.

Troubleshooting & notes

- Playwright fallback: in some environments running Playwright or subprocesses may raise NotImplementedError. If you encounter that, either run on a platform that supports Playwright subprocesses, or disable Playwright-dependent code paths in [`app.py`](app.py:1).

- Jinja2 fallback: if you see template errors, install jinja2 or use the static template in `templates/`.

- tabula-py requires Java on PATH.

- On Windows, set env vars with `set VAR=value` in cmd, or use the `.env` file (python-dotenv will load it).

Expected JSON response shape

- The API now returns a JSON object mapping question_text -> answer. Example:

```json
{
  "What is the total revenue?": "Total revenue is $123,456",
  "Show top products by sales": {
    "table": [...],
    "chart": "<base64-encoded-png>"
  }
}
```

Key files

- [`app.py`](app.py:1) — main FastAPI application and logic.
- [`templates/index.html`](templates/index.html:1) — frontend UI (served at GET / when present).
- [`requirements.txt`](requirements.txt:1) — Python dependencies.
- [`data_scrape.py`](data_scrape.py:1) — scraping and extraction helpers.

License

- See [`LICENSE`](LICENSE:1)
