# QuizGen 🎓

**AI-powered quiz generation** — upload a course document (PDF) and QuizGen turns it into ready-to-use quizzes and exams. Teachers review and edit the generated questions, publish sessions, assign students, and export to SCORM or Moodle.

**Stack:** Spring Boot 3.3 · Java 21 · React 18 + TypeScript · FastAPI (Python 3.11) · Keycloak 25 · PostgreSQL 16 · Redis · MinIO · Docker Compose · GitHub Actions + SonarQube

![Java](https://img.shields.io/badge/Java-21-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3-brightgreen) ![React](https://img.shields.io/badge/React-18-blue) ![FastAPI](https://img.shields.io/badge/FastAPI-0.115-009688) ![Keycloak](https://img.shields.io/badge/Keycloak-25-blue)

---

## Screenshots

**Review and edit the generated questions, then publish**
![Quiz review screen with generated questions and highlighted answers](Docs/screenshots/review.png)

| Create a quiz from a PDF | Results per question |
|---|---|
| ![New quiz form](Docs/screenshots/new-quiz.png) | ![Quiz analytics](Docs/screenshots/analytics.png) |

**Teacher dashboard**
![Teacher dashboard with recent quizzes and sessions](Docs/screenshots/dashboard.png)

_The interface is in French. Screenshots show the real frontend with sample data._

---

## Highlights

- **Governed LLM integration** — works **offline** (Ollama, local, no data leaves the machine) or **online** (Anthropic / OpenAI / Mistral / NVIDIA / any OpenAI-compatible API). Provider is switchable from config; the API key is never committed, never logged.
- **Secured, role-based** — Keycloak OIDC with three roles: `ADMIN`, `ENSEIGNANT` (teacher) and `ETUDIANT` (student), JWT-protected Spring Boot API.
- **Async generation pipeline** — document chunking, keyword extraction and question generation run asynchronously; the teacher can leave the page while a quiz is built.
- **Real exports** — publish to **SCORM 2004** and **Moodle XML**.
- **Professional delivery** — CI/CD (GitHub Actions + SonarQube quality gate), unit tests (JUnit 5 + Mockito, pytest), and a full Postman/Newman collection.

---

## Architecture

| Layer | Technology | Port |
|-------|------------|------|
| Frontend | React 18 + TypeScript + TailwindCSS | 3000 |
| Backend API | Spring Boot 3.3 + Java 21 | 8080 |
| NLP microservice | FastAPI + Python 3.11 | 8000 |
| Identity (IAM) | Keycloak 25 | 8180 |
| Database | PostgreSQL 16 | 5432 |
| Cache / broker | Redis 7 | 6379 |
| File storage | MinIO (S3) | 9000 / 9001 |
| LLM (offline) | Ollama (Mistral, Qwen…) | 11434 |
| LLM (online) | Anthropic / OpenAI / Mistral / NVIDIA… | — |

---

## Choosing the LLM: offline or online

Everything is set in `.env` (see `.env.example`), then `docker compose up -d`:

| Variable | Role |
|----------|------|
| `LLM_MODE` | `offline` (Ollama) or `online` (remote API) |
| `LLM_MODEL` | Online model, e.g. `gpt-4o-mini`, a Claude model, etc. |
| `LLM_API_KEY` | API key (git-ignored, never committed) |
| `LLM_API_BASE_URL` | Endpoint — selects the protocol used |
| `COMPOSE_PROFILES` | `offline` starts Ollama containers; any other value keeps them off and saves RAM |

| Provider | `LLM_API_BASE_URL` | Protocol |
|----------|--------------------|----------|
| Anthropic | `https://api.anthropic.com` | Anthropic Messages |
| OpenAI | `https://api.openai.com/v1` | `/chat/completions` |
| Mistral | `https://api.mistral.ai/v1` | `/chat/completions` |
| NVIDIA NIM | `https://integrate.api.nvidia.com/v1` | `/chat/completions` |
| Others (Groq, OpenRouter…) | OpenAI-compatible endpoint | `/chat/completions` |

`GET /health` on the NLP service reports the active provider (`llm_mode`, `llm_protocol`, `llm_model`) — never the key.

---

## Quiz lifecycle

| Status | Meaning |
|--------|---------|
| `DRAFT` | Generation in progress (async — the teacher can leave the page) |
| `REVIEWING` | Questions generated, ready to review/edit before publishing |
| `PUBLISHED` | Live — usable in sessions, exportable to SCORM / Moodle |
| `FAILED` | Generation failed or produced no usable questions |

If the model returns fewer questions than requested (quality filter, duplicates), the pipeline runs up to two extra passes over other parts of the document. A `FAILED` quiz can be regenerated or completed by hand in the editor. Max PDF size: 20 MB.

---

## Run it locally

```bash
git clone https://github.com/Abdelhak-elgo/QuizGen.git
cd QuizGen
cp .env.example .env            # set strong passwords and your LLM settings
docker compose up -d --build
docker compose ps               # all services should be "healthy" / "running"
```

| Service | URL |
|---------|-----|
| Frontend | http://localhost:3000 |
| Spring Boot API | http://localhost:8080/api/v1 |
| Swagger UI | http://localhost:8080/api/v1/swagger-ui.html |
| Keycloak | http://localhost:8180 |
| MinIO console | http://localhost:9001 |
| FastAPI NLP docs | http://localhost:8000/docs |

**Prerequisites:** Docker Desktop ≥ 24, Docker Compose ≥ 2.20, 8 GB RAM (online mode is recommended on a modest machine; offline Mistral needs ~4 GB more). In offline mode the model is pulled automatically on first start.

**Test accounts** (Keycloak realm `quizgen`): `admin@quizgen.ma` / `teacher@quizgen.ma` / `student@quizgen.ma`.

---

## API (selected)

```
# Documents
POST   /api/v1/documents/upload            # Upload PDF (≤20 MB, ENSEIGNANT/ADMIN)
GET    /api/v1/documents                   # My documents (paged)
GET    /api/v1/documents/{id}/download-url # Pre-signed MinIO URL (1h)

# Quiz
POST   /api/v1/quizzes                     # Create → async NLP generation (DRAFT)
POST   /api/v1/quizzes/{id}/regenerate     # Regenerate a FAILED quiz
PUT    /api/v1/quizzes/{id}/questions      # Edit/add questions, publish
GET    /api/v1/quizzes/{id}/export/scorm   # Export SCORM 2004
GET    /api/v1/quizzes/{id}/export/moodle  # Export Moodle XML

# Sessions
POST   /api/v1/sessions                    # Create a session (optional studentIds)
GET    /api/v1/sessions/assigned           # Sessions assigned to the student
POST   /api/v1/sessions/{id}/join          # Join (student) → attempt
```

Full contract in Swagger UI and `lib/api-spec/openapi.yaml`.

---

## Tests & CI/CD

```bash
cd backend && mvn test                     # JUnit 5 + Mockito
cd nlp-service && pytest tests/ -v --cov=app
newman run postman/quizgen.postman_collection.json \
  -e postman/quizgen.postman_environment.json
```

CI runs on every push to `main` / `develop`: Maven build + unit tests, SonarQube quality gate, and Docker image build/push for the backend and NLP service.

---

## Project structure

```
QuizGen/
├── backend/        # Spring Boot API (Java 21) — security, entities, services, controllers, tests
├── nlp-service/    # FastAPI + Celery — chunking, keyword extraction, generation, scoring
│   └── app/llm_providers.py   # Ollama (offline) / Anthropic / OpenAI-compatible (online)
├── artifacts/frontend/        # React + Vite multi-role web app
├── lib/            # OpenAPI contract + generated React Query client
├── keycloak/       # Pre-configured realm export
├── postman/        # Postman collection + environment
├── .github/workflows/         # CI pipelines
└── docker-compose.yml
```

---

> Note: in online mode, document text is sent to the chosen provider. In offline mode, nothing leaves the machine.

**Author:** Abdelhak El Gourmat · [LinkedIn](https://www.linkedin.com/in/abdelhak-el-gourmat-2675881a5)
