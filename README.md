# Resume AI Parser

Upload a PDF resume and get back clean, structured JSON.

## How it works

1. `pdfplumber` extracts the text from the PDF.
2. An open-weight LLM (Kimi K2.5, through Hugging Face) reads the text and fills a fixed JSON schema: name, contact details, summary, skills, education, experience, projects, certifications and languages.
3. The model's reply is cleaned up (code fences removed, trimmed to the JSON object) and parsed.
4. Email and phone fields are checked, and values that don't look valid are set to `null`.

## API

- `GET /` serves a simple upload page.
- `POST /api/parse-cv` takes a PDF as `file` and returns the parsed JSON. It returns `422` when no text can be read from the PDF, for example a scanned image.

## Run locally

```bash
pip install -r requirements.txt
echo "HF_TOKEN=your_hugging_face_token" > .env
uvicorn app:app --reload
```

Then open http://localhost:8000.

## Stack

Python, FastAPI, LangChain (Hugging Face), pdfplumber
