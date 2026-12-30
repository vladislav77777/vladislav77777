## Hi, I'm Vladislav 👋

**Senior Software AI Engineer · Multi-agent systems and distributed systems**

I’ve spent **5+ years** building systems for banking and mobility. At Maxim Technology, I led a **10-person engineering team** on a platform handling **15–20k requests per second** at peak. I designed its event-driven architecture so pricing, dispatch and payments could scale independently.

I design AI systems for payment investigations and incident response. I define what agents can decide, which rules the underlying services enforce and when a human takes over. I also set up evaluations to catch incorrect tool calls and unsupported conclusions before release.

[Website](https://vladislav77777.github.io/) · [CV](https://docs.google.com/document/d/1ZM2YSbOvwWmTIithJWUtnGCOxsbTnSilHBRI3RVyMA4/edit?tab=t.0) · [LinkedIn](https://www.linkedin.com/in/grigorev-vladislove)

---

## Experience

### Maxim Technology · Software Engineer / Tech Lead
**Aug 2023 – Present**

- Led a **10-person engineering team** responsible for ride pricing, order distribution, and real-time decision-making across a global mobility platform handling **15–20k RPS** and **$12M+ in monthly transactions**.
- Designed and implemented a distributed dynamic pricing engine incorporating real-time demand, driver availability, geospatial data, and historical ride patterns.
- Architected an event-driven platform for real-time processing of ride lifecycle events, enabling independent scaling of pricing, dispatch, and payment services.
- Introduced LLM-powered agents for payment investigations, operational incident analysis, and automated reconciliation across internal financial systems.
- Built a RAG-based internal engineering assistant integrating technical documentation, service dependencies, and historical incidents to accelerate production troubleshooting.
- Led the migration of business-critical services from a monolithic architecture to independently deployable microservices, introducing resilience patterns, distributed tracing, and automated recovery.
- Owned technical roadmaps, architectural decisions, engineering standards, and production reliability across multiple backend services.
- Established evaluation pipelines for AI agents, including regression testing, tool-call validation, hallucination detection, and human-in-the-loop approval workflows.

**Tech stack** · Python, Java, Go, FastAPI, LangGraph, LangChain, Temporal, PostgreSQL, Redis, Kafka, Elasticsearch, Kubernetes, AWS, Prometheus, Grafana.

### Allica Bank · Software Engineer
**Feb 2021 – Jul 2023**

- Built payment processing services and banking integrations handling up to **12,000 transaction requests per day**.
- Hardened banking API integrations against upstream failures with input validation, timeouts, retries, and circuit breakers.
- Traced payment requests across distributed services using Jaeger and shared trace IDs. Used Prometheus and Grafana to investigate incidents.
- Introduced Avro schemas and Schema Registry compatibility checks to catch breaking changes before deploying new versions of banking services.

**Tech stack** · Avro, Schema Registry, Prometheus, Grafana, Jaeger.

---

## Selected projects

[![Watch Trace Ledger in 40 seconds](images/trace-ledger.svg)](https://vladislav77777.github.io/trace-ledger/video.html)

**Trace Ledger** · Temporal · PostgreSQL · Python · FastAPI · Java · React

A €765 payout is missing. Five agents investigate the transfer. When the bank lookup fails, Temporal retries it without repeating the wallet or document checks. The bank settled €756, so the operator escalates the €9 difference.

**[Try the demo](https://vladislav77777.github.io/trace-ledger/)** · [Watch Temporal recovery (40s)](https://vladislav77777.github.io/trace-ledger/video.html) · [Source code](https://github.com/vladislav77777/trace-ledger) · [Architecture](https://github.com/vladislav77777/trace-ledger#architecture)

[![Watch Fleet Sourcing in 51 seconds](images/fleet-sourcing.svg)](https://vladislav77777.github.io/fleet-sourcing/video.html)

**Fleet Sourcing** · Medusa · PydanticAI · Temporal · PostgreSQL · FastAPI · Next.js

Berlin needs 118 brake kits in five days. When the supplier withdraws, Temporal keeps the stock and quote checks. The agents split the order between two suppliers and ask the buyer to approve the new price and delivery date.

**[Try the demo](https://vladislav77777.github.io/fleet-sourcing/)** · [Watch Temporal recovery (51s)](https://vladislav77777.github.io/fleet-sourcing/video.html) · [Source code](https://github.com/vladislav77777/fleet-sourcing) · [Architecture](https://github.com/vladislav77777/fleet-sourcing#architecture)

---

## AI engineering stack

| Area | Tools and techniques |
| --- | --- |
| Models and inference | OpenAI API, Anthropic API, Qwen, llama.cpp |
| Agent workflows | LangGraph, LangChain, PydanticAI, Temporal, MCP, tool calling, structured outputs |
| Retrieval | RAG, embeddings, vector search, pgvector, Elasticsearch |
| Evaluation and tracing | LLM evaluations, regression tests, LangSmith, Jaeger, Prometheus, Grafana |
| APIs and services | Python, FastAPI, Pydantic, TypeScript, Java, Spring Boot, Go |
| Data and deployment | PostgreSQL, Redis, Kafka, Docker, Kubernetes, AWS, CI/CD |

---

## 🎓 Education

**Innopolis University**<br>
Bachelor's Degree in Computer Science (Software Engineering)

---

## 🌐 Get in touch

- [Website](https://vladislav77777.github.io/)
- [CV](https://docs.google.com/document/d/1ZM2YSbOvwWmTIithJWUtnGCOxsbTnSilHBRI3RVyMA4/edit?tab=t.0)
- [LinkedIn](https://www.linkedin.com/in/grigorev-vladislove)
- [Telegram](https://t.me/vladislove_xxx)
- [Email](mailto:vgrigorev2004s@gmail.com)

## 📊 GitHub Stats

<p align="center">
  <img src="https://streak-stats.demolab.com?user=vladislav77777&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" />
</p>

