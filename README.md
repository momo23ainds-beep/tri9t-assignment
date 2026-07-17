# Tri9T AI – Intelligent Document Test Case Generator

Tri9T AI is a backend application built to simplify document management and automate QA test case creation for medical device manuals. The system organizes PDF documents into structured sections, maintains version history, detects document updates, and uses Large Language Models (LLMs) to generate high-quality test cases from selected content.

---

## Key Capabilities

- Import PDF manuals and organize them into a hierarchical structure.
- Maintain multiple versions of the same document.
- Compare document versions to identify modifications.
- Search document content efficiently.
- Create version-specific section selections.
- Generate QA test cases using Groq or Gemini.
- Detect outdated test cases whenever the source document changes.

---

## Technology Stack

| Component | Technology |
|-----------|------------|
| Backend | FastAPI |
| Database | SQLite + SQLAlchemy |
| PDF Processing | PyMuPDF |
| AI Models | Groq, Gemini |
| Language | Python 3.13 |

---

## Project Workflow

1. Upload a PDF document.
2. Extract headings and content into structured sections.
3. Store the document as Version 1.
4. Select required sections for testing.
5. Generate AI-based test cases.
6. Upload a revised document version.
7. Compare both versions.
8. Identify stale test cases requiring review.

---

## Installation

### Create a Virtual Environment

```bash
python3.13 -m venv .venv
```

### Activate Environment

**Windows**

```powershell
.\.venv\Scripts\Activate.ps1
```

**Linux/macOS**

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

```bash
DATABASE_URL=sqlite:///./tri9t.db
GROQ_API_KEY=your_api_key
GEMINI_API_KEY=your_api_key
```

---

## Run the Application

```bash
python -m uvicorn main:app --reload --port 8000
```

API Documentation:

```
http://localhost:8000/docs
```

Health Check:

```bash
curl http://localhost:8000/health
```

---

## Main API Features

### Document Management

- Upload new manuals
- Browse document hierarchy
- Retrieve section details
- Search document content
- Compare document versions

### Test Case Generation

- Create section selections
- Generate AI-powered test cases
- View generated test cases
- Perform staleness analysis

---

## Database Design

The system stores information using the following primary tables:

- Documents
- Document Versions
- Nodes
- Node Mappings
- Selections
- Selection Nodes
- Generations
- Test Cases
- Staleness Reports

---

## Project Structure

```
tri9t_ai_assignment/
│── main.py
│── models.py
│── parser.py
│── versioning.py
│── requirements.txt
│── README.md
│── .env.example
│── test_e2e_flow.py
│── tri9t_api.postman_collection.json
```

---

## Testing

Run parser validation:

```bash
python parser.py
```

Run version comparison tests:

```bash
python versioning.py
```

Run complete workflow:

```bash
python test_e2e_flow.py
```

---

## Current Limitations

- OCR accuracy depends on PDF quality.
- Major document restructuring may reduce version-matching accuracy.
- LLM output quality depends on the selected model.
- Semantic similarity detection can be improved further.

---

## Future Enhancements

- PostgreSQL support
- JWT authentication
- Redis caching
- Batch document processing
- Semantic change detection
- Web-based dashboard
- Monitoring and analytics
- Automatic test case regeneration

---

## License

This project was developed for assignment and evaluation purposes.

---
**Version:** 1.0
**Status:** Functional Prototype