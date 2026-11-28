# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

A monorepo of HR automation for Centegy Technologies. Each top-level folder is an independent module with its own build, env file and README:

- `on-boarding-agent/` — voice + chat onboarding assistant (Python LiveKit glue, Java brain, React UI).
- `job-posting-agent/` — drafts job postings, scores resumes, runs an approve/reject review queue (Java backend, React UI).
- `hr-employee-assistant/` — **planned only**; contains `PLAN.md`, no code. Read the plan before starting it: it records the decisions already made (React Native Android first, Claude in production, on-prem, portal crawler and HR integration in later phases) and the ones still open.

There is no automated test suite anywhere (no `src/test`, no test files) and no Java linter. The only lint is `npm run lint` (oxlint) in the two UIs. Verify changes by building and exercising the running services (curl, or driving the UI).

The `README.md` files under `on-boarding-agent/brain/` and `on-boarding-agent/glue/` are stale (they say "not wired up yet"). Trust the code, the module-level READMEs and this file instead.

## Commands

All Java is Java 21 (`maven.compiler.release`) with LangChain4j 1.11.0 and Javalin 6.7.0. Builds produce a shaded fat jar.

**on-boarding-agent** — four things must be running, started from the `on-boarding-agent/` directory:

```bash
docker run -d --name qdrant-voiceagent -p 6333:6333 -p 6334:6334 qdrant/qdrant
# Ollama with the embedding model pulled: ollama pull nomic-embed-text
mvn -f brain/pom.xml package
java -jar brain/target/brain.jar          # port 8080; needs GROQ_API_KEY, LIVEKIT_URL, LIVEKIT_API_KEY, LIVEKIT_API_SECRET
cd glue && python -m venv .venv && .venv\Scripts\activate && pip install -r requirements.txt
python agent.py dev                       # needs glue/.env (see glue/.env.example)
cd ui && npm install && npm run dev       # VITE_BRAIN_URL; npm run lint, npm run build
```

Run `brain` from `on-boarding-agent/`, not `brain/`: `KNOWLEDGE_BASE_DIR` defaults to the relative path `brain/knowledge-base`. If you launch with `mvn exec:java` instead of the jar (main class `dev.voiceagent.brain.App`), do not pass `-q`; it silently hides all INFO logging, including the `TurnEvents` log the eval harness reads.

Tool-selection eval (stdlib Python, brain must be running with its stdout redirected to a file):

```bash
python brain/eval/run_tool_eval.py --brain-url http://localhost:8080 --log-file <brain-log-file> --pace-seconds 8
```

**job-posting-agent** — run from `job-posting-agent/`:

```bash
mvn package
GROQ_API_KEY=... java -jar target/job-posting-agent.jar     # port 8081
cd ui && npm install && npm run dev                          # port 5174; VITE_JOBS_URL; npm run lint
```

`DATA_DIR` (default `data`) and `RESUME_INBOX_DIR` (default `inbox`) are relative to the working directory and gitignored. SMTP is optional (see Email below).

**Windows gotcha:** in Git Bash, `kill` does not terminate the Java services, so a "restarted" service can quietly keep serving old code. Find the PID with `netstat -ano | grep LISTENING | grep :8080` and stop it with `taskkill //F //PID <pid>`. A leftover process also causes `Port already in use` on restart.

## on-boarding-agent architecture

Three processes, split because LiveKit's Agents framework only exists for Python/Node, while the conversation logic is Java:

```
ui (React) ──token──► brain (Java)
   │                    ▲  OpenAI-compatible SSE  /v1/chat/completions
   ▼                    │
LiveKit room ◄──► glue (Python: STT · VAD · turn detection · TTS)
```

- **glue** holds no conversation logic. Its LLM is `openai.LLM(base_url=<brain>)`; the `Agent` instructions are a placeholder. STT/TTS providers are chosen by `STT_PROVIDER` / `TTS_PROVIDER` env vars (Deepgram and Cartesia are the default, Speechmatics is the swap-in). It looks up `/api/employee-info?room=` to personalise the greeting.
- **brain** is the actual agent. The persona and system prompt are in `HrOnboardingAgent`. It is stateless: the caller resends the full message history each request and `HrOnboardingAgent.chat` rebuilds a `MessageWindowChatMemory` from it (capped at 12 messages). It also mints LiveKit tokens (`TokenHandler`) and holds admin-created employee sessions in memory (`SessionStore`, lost on restart; `EmployeeSession` maps to a deterministic room).
- `ChatCompletionsHandler` streams only `onPartialResponse` text to the client and strips markdown. Tool calls, tool results and thinking never reach TTS; that filtering is the point of using `TokenStream` callbacks. Keep it that way.
- **RAG**: `KnowledgeBase` **deletes and recreates** the Qdrant collection `company-policies` on every startup, then re-ingests `brain/knowledge-base/*.txt` (recursive 500/50 character chunks, `nomic-embed-text` embeddings via Ollama, 768 dims). Edit the `.txt` files and restart to change content. Search bypasses `QdrantEmbeddingStore.search` (broken in this LangChain4j beta) and queries the raw Qdrant client. Tools are `PolicySearchTool` and `EscalationTool`.
- **Token budget**: Groq's free tier is 8000 tokens/minute, shared across the whole account (all models share the cap). The 12-message window and top-2 RAG results exist to stay under it. Raising either will bring back the "Sorry, I'm having trouble connecting" fallback.
- **Observability**: `ChatCompletionsHandler` fills a `TurnLog` and emits one JSON line per turn on the logger `dev.voiceagent.brain.TurnEvents`. `brain/eval/run_tool_eval.py` matches each request's `chatcmpl-` id to its log line and scores tool calls against `tool-selection-eval.json`. Expect some failures; the seed dataset scored 9/11 and exposed real behaviour (repeated searches, missing escalation).

## job-posting-agent architecture

Java only, no LiveKit or Qdrant. Package root `dev.hrai.jobposting`. Same Groq model, non-streaming, using LangChain4j `AiServices` that return Java records.

- **Drafting** (`JobPostingDrafter`, `POST /v1/draft-posting`): the client resends the whole message history. Assistant turns carry the previous draft serialised as JSON so the model can refine its own output. The model emits `JobPostingDraft`; the API returns `JobPosting`, which adds `applicationEmail`. That email is HR-supplied and must never be model-generated, which is why the two records are separate.
- **Structured-output gotcha**: LangChain4j parses the model's JSON strictly. If the model emits a field that is missing from the record, the call fails (this happened with `missingPreferred`). Record fields must cover what the prompt invites the model to produce.
- **Scoring** (`ResumeScorer`): advisory only. The prompt tells the model to score on evidenced job-relevant skills, ignore name/age/gender and similar, copy the candidate's email only if present in the resume, and never phrase output as a verdict. This reflects a deliberate compliance stance (NYC Local Law 144, EEOC, EU AI Act): HR approves or rejects every candidate and nothing is automatic. Keep it that way.
- **Intake pipeline**: `POST /v1/postings` persists a `Posting` and creates `RESUME_INBOX_DIR/<title-slug>[-n]/` with `processed/` and `failed/` subfolders. `ResumeInboxWatcher` (one `WatchService`, re-registered for open postings on startup, catches up on existing files) waits for file size to stabilise, extracts text (`ResumeTextExtractor`: PDFBox for PDF, otherwise UTF-8), scores, saves a `Candidate`, and moves the file. This folder is the intended handoff for a future Gmail-monitoring agent that has not been built.
- **Persistence**: JSON files, one per record (`JsonFileStore`): `DATA_DIR/postings/<id>.json` and `DATA_DIR/candidates/<postingId>/<id>.json`. Deliberately no database. The folder name is a slug but the posting `id` stays a UUID.
- **Email**: `EmailSender` is an interface so the provider stays swappable. `LoggingEmailSender` is the default (logs what would be sent). `SmtpEmailSender` activates only when `SMTP_HOST`, `SMTP_USERNAME` and `SMTP_PASSWORD` are all set. Approving a candidate sends the screening invite first and marks them approved only if that succeeds; with no extracted email, approval is refused (HTTP 422).
- **UI**: React/Vite, deliberately reuses `on-boarding-agent/ui`'s colour tokens, topbar/card CSS and Centegy logo so the products look like one family. `/` is the chat-style drafting page (posting cards, resume upload, "Open for applications"); `/candidates` is the review queue.

## Conventions

- Backends are Java + LangChain4j. Pick Java for new backend work unless told otherwise; the two modules deliberately share one stack. Package roots differ: `dev.voiceagent.brain` and `dev.hrai.jobposting`.
- External systems sit behind a small interface with a safe default implementation (`EmailSender` → `LoggingEmailSender`). Follow that pattern for new integrations, including the planned HR-system client.
- Real secrets live in gitignored `.env` files; the committed `.env.example` files list every variable.
