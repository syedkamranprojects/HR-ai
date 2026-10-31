# hr-employee-assistant: analysis and development plan

Status: planned, no code yet. Open decisions are listed at the end.

## Vision

A mobile app (chat and voice) for employees, backed by the same company RAG
built for the onboarding agent, so they can ask what is going on in the
company: events (a cricket match), newly introduced policies, anything on the
internal portal. Later it also connects to the HR application (API or MCP) for
actions such as applying for leave or a Provident Fund loan.

Knowledge reaches the RAG from two sources: a scheduled crawler of the internal
portal, and HR uploads.

## What this really is

One app, but five parts, and the app is the smallest:

1. **Ingestion**: portal crawler plus HR uploads, both writing into one knowledge base.
2. **Knowledge service**: the RAG, upgraded to handle changing content.
3. **Assistant API**: the brain: chat, voice, tools, auth.
4. **HR-system integration**: leave, PF loan and similar actions.
5. **Mobile app**: chat, voice and a feed.

```
Portal ──crawler──┐
                  ├─► knowledge-service ─► Qdrant ◄── assistant-api ◄── mobile app
HR admin UI ──────┘   (ingest + search)               │  │              (chat, voice, feed)
                                                      │  └─ LiveKit + voice glue
                                                      └─ HrSystemClient ─► HR app (API/MCP)
```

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
- **Groq's 8000 TPM cap broke us at one user.** Production needs a paid tier or
  another provider.
- **`TurnLog` writes raw input, output and tool results to the log.** Fine for
  onboarding; not once leave and loan data flows through. It needs redaction
  and a retention policy.

## Design decisions

1. **"What's happening" is a query, not a similarity search.** "Any events this
   week?" is a date filter. Documents carry `doc_type` (policy, announcement,
   event, faq), `published_at`, `event_date`, `valid_until`, `source` and
   `audience`. The agent gets structured tools (`getUpcomingEvents`,
   `getLatestAnnouncements`) alongside `searchKnowledge`. Expired events drop
   out automatically, and answers cite their source.
2. **Not everything goes through the LLM.** The app has a Feed screen
   (announcements and events straight from the API) and plain forms for leave
   and loan. Chat and voice are the convenient layer over the same endpoints:
   more reliable and cheaper.
3. **The model never executes writes.** For leave and PF loan:
   - The model proposes, and the backend returns a confirmation card with a
     short-lived signed token.
   - The employee taps Confirm in the app, and only then does the backend call
     the HR system.
   - This is also the structural defence against prompt injection from crawled
     pages.
   - Voice can propose but cannot confirm. Loans also need biometric re-auth.
   - Eligibility and approval stay in the HR system. We add idempotency keys
     and an audit log.
4. **Identity comes from the token, never the model.** The employee ID passed
   to tools is taken from the validated SSO token (OIDC), never from a
   model-supplied argument. Restricted content is filtered by `audience` at
   retrieval. Personal data (leave balances) is fetched live through tools and
   never embedded in the vector store.
5. **Crawled and uploaded text is untrusted input.** It goes into the prompt as
   delimited data, and decision 3 means a poisoned page cannot trigger an
   action.
6. **`HrSystemClient` is an interface**, like `EmailSender`: `MockHrSystemClient`
   first, then a REST or MCP implementation once the real system is known. Build
   our own MCP server only if several agents need the same actions.
7. **Crawler details.** Prefer an API, RSS or sitemap over HTML scraping. Use
   content hashes for change detection. Parse PDF and DOCX attachments (Tika).
   Remove nav and boilerplate. Tombstone pages that disappear. Keep a per-source
   schedule and run history. HR-uploaded content outranks crawled content when
   they conflict.
8. **Mobile voice reuses what we have.** Text chat streams over HTTPS from the
   same OpenAI-compatible endpoint (no LiveKit needed). Voice reuses the Python
   glue with a different persona; the Deepgram / Speechmatics / Cartesia switch
   already exists.

## Proposed layout

```
hr-employee-assistant/
  knowledge-service/   Java: ingest + search API, crawler, parsers, scheduler
  assistant-api/       Java: agent, tools, auth, chat stream, feed, confirm-action, LiveKit token
  voice-glue/          Python: LiveKit agent for this persona
  admin-ui/            React: HR upload, compose announcement/event, crawl status
  mobile/              React Native (Expo dev build)
```

## Milestones

| # | Milestone | Outcome |
|---|---|---|
| 0 | Decisions, scaffold, **KB schema and persistence** (stop wiping on boot, also fix onboarding) | Shared KB contract |
| 1 | Knowledge service plus HR admin UI (upload, compose event/announcement, expiry), hybrid search, heading-aware chunks | HR can publish; search is good |
| 2 | Assistant API (text): persona, knowledge tools, citations, OIDC, redacted logging, **eval set from the real KB** | Trustworthy answers via curl |
| 3 | Mobile v1: login, streaming chat, Feed | **MVP: employees ask about policies and happenings** |
| 4 | Crawler: source config, authenticated fetch, change detection, scheduler, status page | Portal content flows in daily |
| 5 | HR actions: mock client, read tools (balance, status), then confirmed writes and audit, then real adapter | Leave and PF loan from the app |
| 6 | Voice: glue persona, mobile voice UI (push-to-talk first), quotas, Urdu/English | Voice chat |
| 7 | Hardening: security and injection tests, LLM-judge groundedness evals, load test, pilot group | Production-ready |

Milestones 0-3 are the MVP. The crawler and the HR system integration depend on
other people's access, so they come after it. Milestones 4 and 5 can run in
parallel, and 6 slots in anywhere after 2.

## Top risks

- **Intranet access.** The crawler needs a service account and probably runs
  inside the company network or VPN. That needs IT's approval.
- **HR system API availability.** Milestone 5 is blocked without it; the mock
  lets us build everything else.
- **Cost and privacy.** Internal documents go to an external LLM, which needs
  company sign-off. Voice cost scales per minute.
- **Stale or conflicting knowledge.** Mitigated by expiry, source ranking and
  citations.
- **Mobile voice complexity.** LiveKit needs native modules, so Expo Go will not
  work; we need a dev build.
- **Urdu quality.** The onboarding agent answers in English only; employees may
  not.

## Open decisions

1. What is the internal portal (SharePoint, Confluence, WordPress, custom) and
   how is it authenticated? Can IT provide a service account, API or RSS?
2. What is the HR system, and does it expose a REST API or an MCP server? How do
   leave and PF loan requests work today?
3. Which identity provider do employees use (Azure AD, Google, other)?
4. Mobile framework: React Native (recommended, fits our React code) or Flutter?
   iOS and Android, or Android first?
5. Languages: English only, or Urdu and English?
6. Production LLM provider and any data-residency limits. Roughly how many
   employees?
7. Hosting: on-prem or cloud, VPN-only or publicly reachable?
