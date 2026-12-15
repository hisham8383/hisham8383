# Hi, I'm Hisham Alhussain

Solution architect and engineer in Saudi Arabia. I build LLM agents that do real
work in Arabic and English, and I've spent the last few years taking AI and data
systems from prototype to production.

## What I'm working on

**[whatsapp-ai-agent](https://github.com/hisham8383/whatsapp-ai-agent)**: a
bilingual (Arabic/English) agent that runs a business's WhatsApp number like a
front desk. It answers questions, books and reschedules appointments, sends
reminders and hands off to staff.

- Claude API with tool use and prompt caching, FastAPI, PostgreSQL
- Booking guardrails enforced in code, not only in the prompt
- An eval gate of 46 scripted conversations (23 Arabic, 23 English), each run
  3 times: 138/138 passing
- Exactly-once reminder sending, tested with two concurrent schedulers
- 292 unit and integration tests, `mypy --strict` clean

## Work at past employers

This was built for my employers, so the code isn't public. My site describes
each project at a high level.

**NEOM (2021 to 2026), on Palantir Foundry**

- **[ESRA](https://www.hisham-alhussain.dev/work/esra)**, Environmental
  Sustainability and Reporting Application (led and built): replaced manual
  review of contractors' monthly environmental Excel submissions with a guided
  flow that validates data at upload. Reporting time went from about 4 weeks to
  about 1 hour, and it became the standard procedure for all 800 contractors.
  Ontology, data pipelines, Python and PySpark transforms, Workshop and Slate
  apps, and a custom front end.
- **[Tender360](https://www.hisham-alhussain.dev/work/tender360)**, AI tender
  summaries for the Deputy CEO's Office: LLM-generated executive summaries of
  tender documents so the tender committee can review tenders quickly. I
  chunked and indexed the documents for search, ran Llama on Groq, designed the
  prompts, and validated summaries against the sources with rule checks, alerts
  and human review, tracking accuracy and hallucination rates.
- **[EnviroGPT](https://www.hisham-alhussain.dev/work/envirogpt)**, the
  environment team's generative-AI assistant: designed the chunking and
  indexing of environmental documents and regulations for a RAG pipeline, chose
  Llama on Groq for fast, low-cost inference, built the validation layer, and
  evaluated answers against a test set written by the environment team. It
  became the team's central source for environmental queries, cutting the time
  spent by about 90%.

**EPAM (2026)**

- **HR agent:** DevOps and deployment lead; I developed the agent's
  speech-to-text feature.

## Elsewhere

- Site and case studies: [hisham-alhussain.dev](https://www.hisham-alhussain.dev)
- Stack in these repos: Python, TypeScript, FastAPI, Next.js, PostgreSQL,
  Docker, Kubernetes and Google Cloud
