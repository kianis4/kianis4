<h1 align="center">Suleyman Kiani</h1>

<p align="center"><b>Applied AI Engineer · Forward-deployed · LLM agents in production, evals, MCP &amp; RAG</b></p>

<p align="center">
I put LLM agents into production inside a real business and measure whether they work. That means error analysis on live traffic, CI that refuses a change without a passing eval run, and outcome metrics defined strictly enough to trust.
</p>

<p align="center">
  <a href="https://suleyman.io">Website</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/suleyman-kiani">LinkedIn</a> &nbsp;·&nbsp;
  <a href="mailto:suley.kiani@outlook.com">Email</a>
</p>

---

### Now: Applied AI Engineer at LaunchGood

Forward-deployed with LaunchGood's business teams since October 2026, deciding with each team what is worth automating and then building it.

- **Aya.** Sole engineer on an AI support agent live in 350+ fundraising-partner WhatsApp groups. It answers from the help centre, routes work to account managers, files tickets and edits live campaigns at a fundraiser's request. Around GivingTuesday the share of requests it closed with no staff involvement nearly doubled, **14% to 27%**.
- **Evals and observability.** CI blocks any model, prompt, routing or knowledge change until that exact configuration has a passing eval run. Langfuse tracing over OpenTelemetry, PostHog outcome events, and Datadog metrics and alerts.
- **MCP server.** Top contributor to the MCP server LaunchGood's agents use (**63 of 94** merged PRs), plus a staff-only server where every write is previewed, confirmed and idempotent.
- **LaunchGood Memory.** Company-wide RAG over the help centre, Notion, Slack and Linear: Voyage embeddings in pgvector plus Postgres full-text search, combined with reciprocal rank fusion, reranked and served to agents over MCP.

Company code is private; happy to walk through the architecture.

<img src="assets/ship-agent.svg" alt="How I ship an agent to production: a user message is routed by intent and model tier to an agent turn that reasons and acts with tools, including hybrid retrieval, with a fallback cascade to a stronger model. The turn ends in an answer, a route to a person, a ticket, or a change request handled by a write path in code with human approval for sensitive actions. Every change passes an eval-gated release, and observed live traffic feeds error analysis and new eval cases back into the eval run." width="100%">

<details><summary>References for the diagram</summary>

1. Erik S. and Barry Zhang (2024). [Building effective agents](https://www.anthropic.com/research/building-effective-agents). Anthropic Research.
2. Chen, L. et al. (2023). [FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance](https://arxiv.org/abs/2305.05176). arXiv:2305.05176 (preprint).
3. Yao, S. et al. (2022). [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629). arXiv:2210.03629 (ICLR camera-ready version).
4. Model Context Protocol (2026). [Specification, version 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28). modelcontextprotocol.io.
5. Cormack, G. V. et al. (2009). [Reciprocal rank fusion outperforms Condorcet and individual rank learning methods](https://dl.acm.org/doi/10.1145/1571941.1572114). SIGIR 2009.
6. Nogueira, R. and Cho, K. (2019). [Passage Re-ranking with BERT](https://arxiv.org/abs/1901.04085). arXiv:1901.04085 (preprint).
7. OWASP Gen AI Security Project (2025). [LLM06:2025 Excessive Agency](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/). OWASP Top 10 for LLM Applications.
8. Zheng, L. et al. (2023). [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685). NeurIPS 2023 Datasets and Benchmarks.
9. Shankar, S. et al. (2024). [Who Validates the Validators? Aligning LLM-Assisted Evaluation of LLM Outputs with Human Preferences](https://arxiv.org/abs/2404.12272). UIST 2024.
10. OpenTelemetry (n.d.). [Generative AI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai). GitHub.

</details>

### Also building

- **Incite** (by SKomp Studio): a white-label, multi-tenant booking-and-payments platform I built solo. Its launch tenant, Solstice Pilates, runs its entire business on it, with **$100K+ CAD** processed to date. Money paths are idempotent and tenant-isolated, and the repo is branch-protected by 8 required CI checks, including Playwright suites, migration checks and Gitleaks secret scanning. Live at [skomp.studio](https://skomp.studio).
- **Applify AI**: a resume-tailoring SaaS. Generation runs on a durable Inngest and OpenAI pipeline with schema-validated output and a self-correcting page-fit loop; billing is Stripe with idempotent webhooks. Live at [applify-ai.com](https://applify-ai.com).
- **Personal Agentic OS**: a self-hosted multi-agent platform with 60+ scheduled automations. Email-triggered workers run sandboxed behind fail-closed security gates. An overnight pipeline builds and verifies on its own, and a local RAG stack runs on my own GPU.
- **suleyman.io**: my site. It has an in-browser terminal REPL and live Spotify and GitHub integrations, and the resume is generated from a database through versioned LaTeX.

### Selected work

- **[Zakat-Eligibility Triage](https://github.com/kianis4/zakat-eligibility-triage)**: an eligibility-triage agent for crowdfunding campaigns, scored by a harness I built for it. 18 hand-labelled campaigns, an LLM judge blind to the labels, and a human call recorded on every case, so no verdict ships unreviewed. 97.2% category agreement and 83.3% escalation agreement, behind 442 unit tests. [Live demo](https://zakat-eligibility-triage.vercel.app).
- **[Mike Ross AI](https://github.com/kianis4/Delta-Hacks-12)**: an agentic RAG assistant for Canadian law with schema-enforced, quote-grounded citations. Built at DeltaHacks 12. Demo at [mike-ross.ca](https://www.mike-ross.ca/).
- **[load-balancer](https://github.com/kianis4/load-balancer)**: a multi-strategy TCP load balancer in Python with round-robin and least-connections routing, active health checks, and automatic failover.

### Tech I work with

**AI &amp; agents:** Claude (Anthropic SDK) · tool use · structured outputs · Model Context Protocol (servers and clients) · RAG · hybrid retrieval (pgvector, full-text, rank fusion, Voyage reranking) · prompt caching · human-in-the-loop approval · LangGraph · n8n
**Evaluation:** eval-gated CI · error analysis · replay testing · LLM-as-judge · Wilson and Clopper-Pearson intervals · McNemar tests · red-team sets
**Observability:** Langfuse (OpenTelemetry) · Datadog · PostHog
**Languages:** TypeScript · Python · SQL · Swift · Java · C
**Backend:** Node.js · Hono · Zod · FastAPI · Prisma · PostgreSQL · Redis Streams · Slack Bolt · OAuth 2.1 with PKCE
**Web &amp; mobile:** Next.js · React · Tailwind · SwiftUI · SwiftData
**Cloud &amp; DevOps:** Docker · Kubernetes (ArgoCD) · GitHub Actions · AWS · Vercel · DigitalOcean · Linux · systemd
**Payments:** Square · Stripe

### Currently

Finishing an MEng in Computing &amp; Software at McMaster University, where my research project (accepted by both supervisors) is a fail-closed verification gate for an AI study tool, with Z3/SMT checks and a TLA+ model-checked release protocol.

Outside engineering, I coach mixed martial arts.

<p align="center">
  <a href="https://suleyman.io">suleyman.io</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/suleyman-kiani">linkedin.com/in/suleyman-kiani</a> &nbsp;·&nbsp;
  <a href="mailto:suley.kiani@outlook.com">suley.kiani@outlook.com</a> &nbsp;·&nbsp;
  <a href="mailto:kianis4@mcmaster.ca">kianis4@mcmaster.ca</a>
</p>
