# TDS Data Analyst Agent

Minimal FastAPI-based data analyst agent for scraping and extracting structured data.

Key files: [`app.py`](app.py:1), [`requirements.txt`](requirements.txt:1), [`data_scrape.py`](data_scrape.py:1)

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

3. Install Playwright browsers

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

- POST /aianalyst/ accepts multipart/form-data (fields such as `question` and file uploads). Example:

```bash
curl -X POST "http://localhost:8000/aianalyst/" \
 -F "question=Analyze this data" \
 -F "file=@/path/to/file.zip"
```

Troubleshooting

- tabula-py requires Java on PATH.
- If using Selenium, ensure a compatible Chrome is installed (chromedriver-autoinstaller can auto-install).
- On Windows, set env vars with `set VAR=value` in cmd, or use the `.env` file (python-dotenv will load it).

License

- See [`LICENSE`](LICENSE:1)
