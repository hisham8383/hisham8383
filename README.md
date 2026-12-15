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

## AI work at past employers

These were built for employers, so the code isn't public. The case studies on
my site describe them at a high level.

- **EnviroGPT, NEOM (2024 to 2026):** a retrieval-augmented chatbot that answers
  environment teams' questions from NEOM's own documentation.
  [Case study](https://www.hisham-alhussain.dev/work/envirogpt)
- **HR agent, EPAM (2026):** DevOps and deployment lead; I developed the
  agent's speech-to-text feature.

## Elsewhere

- Site and case studies: [hisham-alhussain.dev](https://www.hisham-alhussain.dev)
- Stack in these repos: Python, TypeScript, FastAPI, Next.js, PostgreSQL,
  Docker, Kubernetes and Google Cloud
