# MultiRAG

Ask questions about a PDF, including its tables, images and charts. Answers cite the page they came from, and any figure used in the answer is shown with it.

Try it: https://multimodal-rag-pi.vercel.app (there are two sample PDFs if you don't have one handy). The first request after a while can be slow since the backend has to wake up.

![Answer with Figure 1](docs/screenshots/03-answer-with-figure.png)

| | |
|---|---|
| ![Figure viewer](docs/screenshots/04-figure-viewer.png) | ![Table answer](docs/screenshots/06-table-answer.png) |

## How it works

- PDFs are parsed page by page with PyMuPDF. Text keeps its section headings, and tables stay whole.
- Images and vector diagrams are cropped out and described by Gemini, so they can be searched like text.
- Chunks are embedded locally with fastembed and stored in an in-memory Qdrant collection per session.
- Search is hybrid (dense + BM25). Gemini then reads the top pages and answers with page citations.

Stack: FastAPI backend, Next.js frontend, Gemini for vision and answers.

## Run locally

You need Python 3.12, Node, and a Gemini API key.

```bash
# backend
cd backend
python -m venv venv
venv/bin/pip install -r requirements.txt
cp .env.example .env   # add your GEMINI_API_KEY, and set FASTEMBED_CACHE_PATH=/tmp/fastembed_cache
venv/bin/python -m uvicorn main:app --port 8000
```

```bash
# frontend, in another terminal
cd frontend
npm install
NEXT_PUBLIC_API_URL=http://localhost:8000 npm run dev
```

Open http://localhost:3000. `test0.pdf` and `test1.pdf` in the repo root are good to test with.

## Tests

```bash
cd backend && venv/bin/pip install -r requirements-dev.txt && venv/bin/python -m pytest -q
cd frontend && npm test
```

## Limits

- One PDF at a time, up to 4 MB.
- Nothing is saved. If the server restarts you have to upload again.
