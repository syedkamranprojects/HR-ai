# hr-employee-assistant: analysis and development plan

Status: planned, no code yet. Key decisions recorded on 2026-11-28; remaining
open decisions are listed at the end.

## Vision

A mobile app (chat and voice) for employees, backed by the same company RAG
built for the onboarding agent, so they can ask what is going on in the
company: events (a cricket match), newly introduced policies, and so on. Later
phases add the internal portal as an automatic source and connect the HR system
for actions such as applying for leave or a Provident Fund loan.

## Decisions made

| Topic | Decision |
|---|---|
| Knowledge for phase 1 | The portal information already provided for the onboarding agent, plus HR uploads |
| Portal integration (crawler) | Later phase |
| HR system integration | Later phase, once the HR system provides an API |
| Mobile | React Native, Android first |
| Production LLM | Claude |
| Hosting | On-premises |

## What this really is

1. **Knowledge service**: the RAG, upgraded to handle changing content, with HR uploads feeding it.
2. **Assistant API**: the brain: chat, voice, tools, auth.
3. **Mobile app**: chat, voice and a feed.
4. **Later: ingestion from the portal** (crawler).
5. **Later: HR-system integration** (leave, PF loan and similar).

```
                         ┌────────────────── on-premises ──────────────────┐
HR admin UI ───────────► knowledge-service ─► Qdrant ◄── assistant-api ◄───┼── Android app
Portal (later) ─crawl──►  (ingest + search)   Ollama       │        │      │   (chat, voice, feed)
HR system (later) ◄────── HrSystemClient ──────────────────┘        │      │
                         └──────────────────────────────────────────┼──────┘
                                                                    ▼
                                                    Claude (cloud API, outbound HTTPS)
```

## On-premises with Claude

- **Claude does not run on our servers.** The documented routes (Claude API,
  Claude Platform on AWS, Amazon Bedrock, Google Vertex AI, Microsoft Foundry)
  are all cloud services. Documents, vector store, embeddings, logs and the app
  backend stay on-prem; each question, plus the passages retrieved for it,
  leaves the network. This needs company sign-off and outbound HTTPS.
- **Data residency.** On the Claude API the inference geography setting offers
  only `us` or `global`. If data must stay in a particular region, check the
  cloud providers' regional offerings before choosing a route.
- **Embeddings stay local** (Ollama `nomic-embed-text`, as today).
- **Provider swap.** Keep the model behind configuration. Evaluate LangChain4j's
  Anthropic integration against the official Anthropic Java SDK in a short spike:
  some current Claude models reject forced tool choice and sampling parameters,
  so verify streaming, tool use and structured output before committing.
- **Model choice (open).** Prices per million tokens, input / output, as of
  2026-11: Opus 5.5 `claude-opus-5-5` $4 / $20; Sonnet 5.5 `claude-sonnet-5-5`
  $2 / $10; Haiku 5.5 `claude-haiku-5-5` $0.10 / $0.50 (prompts up to 100K
  tokens). Start evaluation on Opus 5.5 and compare the others on the same eval
  set. Use prompt caching for the stable system prompt and tool definitions.
- **Voice is the conflict.** LiveKit Cloud and Deepgram / Cartesia /
  Speechmatics, as used today, are cloud services. Either accept that audio
  leaves the network, or evaluate self-hosted LiveKit plus self-hosted speech
  models. Decide before the voice milestone.
- **Phones must reach the backend**, through a VPN or a published HTTPS endpoint.

## What the existing code tells us

- **The onboarding `KnowledgeBase` can't be shared as-is.** It deletes and
  recreates its Qdrant collection on every startup
  (`on-boarding-agent/brain/.../rag/KnowledgeBase.java`). A shared, continuously
  updated KB needs a persistent collection with upsert and delete by document.
  Onboarding has to change too.
- **There is no metadata.** The payload is text only: no dates, sources, expiry
  or audience, all of which events and announcements need.
- **Retrieval quality is already shaky.** Our own eval found a dress-code query
  pulling a payroll chunk, and "what time should I arrive" looping 5 searches.
  Chunks are 500 characters with no heading context. A bigger KB makes this
  worse unless we add hybrid search (vector plus keyword), heading-aware chunks
  and possibly reranking.
- **The development LLM (Groq free tier) cannot carry production load**; its
  8000 tokens-per-minute cap broke at one user. Check the rate limits of the
  Claude account before the pilot.
- **`TurnLog` writes raw input, output and tool results to the log.** It needs
  redaction and a retention policy before real employees use it.

## Design decisions

1. **"What's happening" is a query, not a similarity search.** "Any events this
   week?" is a date filter. Documents carry `doc_type` (policy, announcement,
   event, faq), `published_at`, `event_date`, `valid_until`, `source` and
   `audience`. The agent gets structured tools (`getUpcomingEvents`,
   `getLatestAnnouncements`) alongside `searchKnowledge`. Expired events drop
   out automatically, and answers cite their source.
2. **Not everything goes through the LLM.** The app has a Feed screen
   (announcements and events straight from the API). Chat and voice are the
   convenient layer over the same endpoints: more reliable and cheaper.
3. **Identity comes from the token, never the model.** The employee identity
   passed to tools is taken from the validated sign-in token, never from a
   model-supplied argument. Restricted content is filtered by `audience` at
   retrieval.
4. **Uploaded (and later crawled) text is untrusted input.** It goes into the
   prompt as delimited data.
5. **Mobile voice reuses what we have.** Text chat streams over HTTPS from the
   assistant API (no LiveKit needed). Voice reuses the Python glue with a
   different persona, subject to the on-premises decision above.

### Held for later phases

- **The model never executes writes.** For leave and PF loan the model proposes,
  the backend returns a confirmation card with a short-lived signed token, and
  only the employee's tap calls the HR system. Voice can propose but cannot
  confirm. Loans also need biometric re-auth. Eligibility and approval stay in
  the HR system, with idempotency keys and an audit log. Personal data such as
  leave balances is fetched live and never embedded in the vector store.
- **`HrSystemClient` is an interface**, like `EmailSender`: a mock first, then a
  REST or MCP implementation matching the API the HR system provides.
- **Crawler.** Prefer an API, RSS or sitemap over HTML scraping. Content hashes
  for change detection, PDF and DOCX parsing (Tika), boilerplate removal,
  tombstoning of removed pages, per-source schedule and run history.
  HR-uploaded content outranks crawled content when they conflict.

## Proposed layout

```
hr-employee-assistant/
  knowledge-service/   Java: ingest + search API (crawler added later)
  assistant-api/       Java: agent, tools, auth, chat stream, feed, LiveKit token
  voice-glue/          Python: LiveKit agent for this persona
  admin-ui/            React: HR upload, compose announcement/event
  mobile/              React Native, Android first (Expo dev build)
```

## Milestones

### Phase 1

| # | Milestone | Outcome |
|---|---|---|
| 0 | Remaining decisions, scaffold, **KB schema and persistence** (stop wiping on boot, also fix onboarding) | Shared KB contract |
| 1 | Knowledge service plus HR admin UI (upload, compose event/announcement, expiry), existing portal content loaded, hybrid search, heading-aware chunks | HR can publish; search is good |
| 2 | Assistant API (text) on Claude: persona, knowledge tools, citations, sign-in, redacted logging, **eval set from the real KB** | Trustworthy answers via curl |
| 3 | Android app v1: sign-in, streaming chat, Feed | **MVP: employees ask about policies and happenings** |
| 4 | Voice: glue persona, mobile voice UI (push-to-talk first), quotas, languages | Voice chat |
| 5 | On-prem deployment, security and injection tests, groundedness evals, load test, pilot group | Production-ready |

Milestones 0-3 are the MVP.

### Later phases (each waits on something outside this project)

| # | Milestone | Waits on |
|---|---|---|
| 6 | Portal crawler: source config, authenticated fetch, change detection, scheduler, status page | Portal access from IT |
| 7 | HR actions: read tools (balance, status), confirmed writes, audit | The HR system's API |

## Top risks

- **Data leaving the network.** Claude, and possibly speech services, are
  outside the on-prem boundary. Without sign-off the design changes.
- **Cost.** Claude usage scales per question; voice adds a per-minute cost.
- **Stale or conflicting knowledge.** Until the crawler exists, freshness depends
  on HR uploading. Expiry dates and citations help.
- **Mobile voice complexity.** LiveKit needs native modules, so Expo Go will not
  work; we need a dev build.
- **Urdu quality.** The onboarding agent answers in English only; employees may
  not.

## Open decisions

1. How do employees sign in (Azure AD, Google, other, or accounts we manage)?
   Needed for milestone 2.
2. Is it approved for questions and retrieved passages to be sent to Claude, and
   by which route (Claude API or a cloud provider)?
3. How do phones reach the on-prem backend: VPN or a public HTTPS endpoint?
4. Languages: English only, or Urdu and English?
5. Roughly how many employees will use it?
6. Which Claude model (decide from the eval in milestone 2)?
7. Voice: cloud speech services acceptable, or must audio stay on-prem?
