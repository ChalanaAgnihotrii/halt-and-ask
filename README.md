# halt-and-ask

**A CRM agent that knows when to stop and ask a person.**

> **Status: in development.** The architecture and evaluation plan are written. Implementation starts in late December 2026. There is no working release and there are no measured results yet. Everything marked *planned* below is a design, not a finished feature.

## The problem

AI agents can already read a CRM. The harder question is whether you can trust one. In the [CRMArena-Pro benchmark](https://arxiv.org/html/2505.18878v1), leading models completed about 58% of single-turn CRM tasks and about 35% of multi-turn tasks, and most refused almost no requests for confidential data.

An agent that is wrong, confident and allowed to edit records is a business risk. halt-and-ask is designed around the moments when an agent should stop.

## When it stops

| Moment | What the agent does | Status |
|---|---|---|
| The request asks for data this person may not see | Refuses and says what it can do instead | Planned, release 1 |
| The answer is not supported by the evidence found | Escalates to a person | Planned, release 1 |
| The task would change a record | Drafts the change and waits for approval | Planned, release 1 |
| A trained model predicts the answer is probably wrong | Escalates to a person | Planned, release 2 |

## Architecture (planned)

```mermaid
flowchart TD
    U[Employee or customer] --> AF[Agentforce agent]
    AF --> API[FastAPI service]
    API --> G[LangGraph agent]
    G --> P[Permission checks]
    P --> Q[Typed query tools]
    P --> R[Hybrid RAG search]
    Q --> SF[(Salesforce, live demo)]
    Q --> PG[(Postgres, tests)]
    R --> V[(pgvector)]
    G --> E{Safe and supported?}
    E -->|Yes, read only| A[Answer with citations]
    E -->|No| H[Person takes over]
    E -->|Would change data| L[LWC approval screen]
    L -->|Approved| W[Write once to Salesforce]
```

More detail: [docs/architecture.md](docs/architecture.md)

## Technology (planned)

| Part | Tools |
|---|---|
| Agent and API | Python, LangGraph, FastAPI, Pydantic |
| Retrieval (RAG) | Postgres, pgvector, FastEmbed, reciprocal rank fusion |
| Machine learning | scikit-learn, XGBoost, probability calibration |
| Salesforce | Agentforce, Lightning Web Components, Apex, Salesforce MCP |
| Evaluation and MLOps | CRMArena-Pro, MLflow, Docker, GitHub Actions |

## How it will be measured

Tuning uses consumer (B2C) tasks only. Results will be reported on 200 held-out business (B2B) tasks, comparing a basic tool-calling agent with two versions of this one. Every score will be published with its margin of error, including results that are disappointing. See [docs/evaluation.md](docs/evaluation.md).

**Results:** none yet. This section will be filled in with measured values only.

## Roadmap

- [x] Architecture and evaluation plan
- [ ] **Release 1, planned January 2027:** cited answers, refusals, approved case updates, rule-based escalation
- [ ] **Release 2, planned February 2027:** trained escalation model, multi-turn conversations, comparison with a standard Agentforce agent

Full list: [docs/roadmap.md](docs/roadmap.md)

## Repository layout

Folders hold a short note about their purpose until code lands.

```text
app/          FastAPI routes and settings
agent/        LangGraph workflow, nodes and prompts
tools/        typed query contract, SQL and Salesforce backends
rag/          chunking, indexing and hybrid search
models/       one client interface for every language model
escalation/   features, training and calibration
evals/        task splits, runner, graders and results
salesforce/   LWC approval screen, Apex and permission sets
demo/         synthetic demo company
tests/        unit, permission, prompt-injection and replay tests
docs/         architecture, evaluation, roadmap and decisions
```

## Data and related work

- [CRMArena-Pro](https://huggingface.co/datasets/Salesforce/CRMArenaPro) is licensed CC BY-NC 4.0. Its records are used for evaluation only and will not be committed here. The public demo will use synthetic data.
- [crm-agent-routing](https://github.com/AdarshKirito/crm-agent-routing) is a similar open project on the same benchmark. This project focuses on calibrated escalation, human-approved writes, one query contract for tests and live Salesforce, and a comparison with Agentforce.

## Author

Chalana Agnihotri: [LinkedIn](https://www.linkedin.com/in/chalanaagnihotri), [GitHub](https://github.com/ChalanaAgnihotrii)
