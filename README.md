# 🧠 Multi-Modal Exam Prep Assistant (RAG-based)

An upgraded, multi-modal version of ExamPrepAgent focused on Retrieval-Augmented Generation (RAG) for education: ingest PDFs, lecture recordings, handwritten notes, and slides; convert them into embeddings; store vectors in a Chroma-backed knowledge base; and use a high-quality LLM (e.g., Gemini) + MCP tooling to deliver interactive study sessions, practice drills, and learning analytics.

This repository demonstrates a unified pipeline that combines OCR, Whisper ASR, embeddings, Chroma vector store, and an LLM-driven assistant to create a searchable, explainable, and trackable study companion.

Key capabilities

- Multi-modal ingestion: PDF & slides OCR, lecture audio ASR (Whisper-compatible), and plain-text notes.
- RAG search: dense retrieval over embeddings + optional keyword fallback (SQL / TiDB) for robust recall.
- Vector store: Chroma or compatible embeddings-backed index for fast similarity search.
- LLM orchestration: MCP server tools (get_random_question, get_question_and_answer) plus LLM agent prompts (Gemini or OpenAI-compatible) for interactive tutoring.
- Learning analytics: track question attempts, correctness, weak topics, and time-on-task for personalized practice.
- Audio I/O: speech-to-text (Whisper) and text-to-speech hooks for voice-based practice.
- Practice & exam modes: random drills, targeted topic practice, and step-by-step guided explanations.

---

## Quick start

1. Clone the repository

```powershell
git clone https://github.com/cardea-mcp/ExamPrepAgent.git
cd ExamPrepAgent
```

2. Create and activate a Python virtual environment (recommended)

```powershell
python -m venv .venv; .\.venv\Scripts\Activate.ps1
```

3. Install Python dependencies

```powershell
pip install -r requirements.txt
```

4. Create a `.env` from `.env.example` and provide your API endpoints and DB credentials

- LLM endpoint (Gemini-compatible or OpenAI) or local LLM server
- Whisper/ASR endpoint (if using remote ASR) or local Whisper runtime
- TTS endpoint (optional)
- Database/Chroma connection details

5. Prepare datasets (QA csv) and optionally ingest documents

- QA CSV (questions, answers, explanation) — place as `dataset/qa.csv` or use provided CSVs.
- To ingest PDFs / slides / notes and build embeddings, use the included scripts or your own ingestion pipeline (OCR -> chunk -> embed -> upsert to Chroma).

Example dataset download (Kubernetes Q&A):

```powershell
cd dataset; curl -L -o qa.csv https://huggingface.co/datasets/ItshMoh/k8_qa_pairs/resolve/main/kubernetes_qa_output.csv; cd ..
python dataset/csv_loader.py
```

6. Run the MCP server and the chatbot app

```powershell
python main.py   # starts the MCP server (tools for retrieval + practice)
python app.py    # starts the web/chat application
```

Notes

- If you want to enable Whisper ASR and TTS in the UI, provide the corresponding API endpoints in `.env` and ensure `audio_processing/whisper_handler.py` and `audio_processing/tts_handler.py` are configured.
- For local large-model setups, see LlamaEdge or other local hosting instructions and wire the endpoints into `.env`.

---

## Multi-Modal Ingestion & RAG pipeline (overview)

1. Document ingestion

- PDF and image files -> OCR (Tesseract, Google Vision, AWS Textract — pluggable)
- Lecture audio -> Whisper ASR -> transcriptions
- Handwritten notes scanned -> OCR -> text

2. Text processing

- Clean & segment text into chunks (configurable chunk size & overlap)
- Attach metadata (source, page, timestamp, topic tags)

3. Embeddings & vector storage

- Generate embeddings (OpenAI, Gemma, or local embedding model)
- Upsert embeddings and metadata into Chroma (or other vector DB)

4. Retrieval & augmentation

- At query time, perform dense similarity search (Chroma) to fetch top-k contexts
- Optionally fall back to keyword/SQL search in TiDB for exact-match retrieval
- The MCP server assembles retrieved contexts, and the LLM (Gemini/OpenAI) reasons over them to produce grounded responses

5. Learning analytics

- Store interactions: question id, user answer, correctness, timestamps
- Compute metrics: accuracy by topic, streaks, average response time, spaced-repetition suggestions
- Expose analytics endpoints or simple dashboards for instructors / learners

---

## Architecture & key files

High-level components and where they live in the repo:

- `main.py` - MCP server: exposes tools for querying the knowledge base and returning QA pairs or random practice items.
- `app.py` / `llm_api.py` - Chat application UI and LLM integration layers. Manages sessions, user prompts, and audio processing.
- `database/` - DB helpers and TiDB adapters (vector search fallback / full-text search).
- `dataset/` - CSV loaders and data prep scripts for QA datasets.
- `audio_processing/` - ASR and TTS handlers (Whisper-compatible code paths and utilities).
- `static/`, `public/` - frontend assets for the web UI.

The repository already contains working examples for QA ingestion and MCP tooling; you can extend the ingestion path to include OCR and ASR steps.

---

## Features (detailed)

- RAG-driven answers: LLM answers are grounded in retrieved contexts from your documents and the QA knowledge base.
- Multi-modal document support: ingest and search across PDFs, slides, lecture transcripts, and plain notes.
- Practice modes: randomized drills, prioritized weak-topic drills, and step-by-step feedback.
- Voice-enabled practice: speak answers and receive spoken feedback (Whisper ASR + TTS).
- Analytics: per-user and aggregate metrics for progress tracking and curriculum diagnostics.
- Extensible toolset: MCP tools like `get_random_question()` and `get_question_and_answer()` are provided and can be invoked by any MCP-compatible client.

---

## Datasets included / examples

- Kubernetes Q&A (default example) — an exported CSV of Q&A pairs focused on Kubernetes topics. Download link and script referenced above.
- You can add any domain dataset (metal-mining, LF certs, course notes) by following `dataset/csv_loader.py` format.

---

## Development tips & extensions

- Use a dedicated embedding model for your domain content for better retrieval (open-source or managed).
- Tune chunking size and overlap to balance context window coverage vs. noise.
- Add semantic tags during ingestion (topic, difficulty, learning objective) to enable targeted practice.
- Consider including a small dashboard (Streamlit or simple FastAPI endpoints + D3/Chart.js) to visualize learning analytics.

---

## Contributing

Contributions are welcome — please open issues or PRs. Typical contributions:

- Add ingestion adapters (OCR connector, PDF chunker)
- Add more datasets and example ingestion pipelines
- Improve analytics and reporting
- Add support for other vector stores (Pinecone, Milvus) or LLMs

Steps

1. Fork the repo
2. Create a feature branch

```powershell
git checkout -b feature/awesome-improvement
```

3. Run tests / lint / validate
4. Open a PR describing your changes

---

## License & Credits

This project reuses and references third-party datasets and tools. Check dataset licenses (e.g., CC BY 4.0 for Kubernetes Q&A). See source files and headers for additional credits.
