
# Takeshi Suzuki

### Human judgment. Machine execution. Continuous feedback.

I'm a software engineer and product builder. I turn ideas into working products by combining AI agents, disciplined engineering, and end-to-end ownership.

## My Engineering Control Room

```mermaid
flowchart TD
    H["HUMAN CONTROL PLANE<br/>Goals · Architecture · Judgment"]
    H --> A["AI EXECUTION LAYER<br/>Design · Code · Test · Review · Document"]
    A --> N["CODEBASE NERVOUS SYSTEM<br/>Types · Tests · CI/CD · Logs · Metrics"]
    N --> P["PRODUCTION"]
    P --> F["LEARN & IMPROVE<br/>Product · Prompts · Agents · Tooling"]
    F -.-> H

    style H fill:#172554,stroke:#60a5fa,color:#ffffff
    style A fill:#1e293b,stroke:#94a3b8,color:#ffffff
    style N fill:#1e293b,stroke:#22d3ee,color:#ffffff
    style P fill:#052e16,stroke:#4ade80,color:#ffffff
    style F fill:#2e1065,stroke:#a78bfa,color:#ffffff
```

I don't just automate development. I engineer the development process itself.

## Selected Builds

| Project | What I built | Engineering evidence |
| :--- | :--- | :--- |
| **LuckyPlan** · [Backend](https://github.com/takeshi-su57/lucky-plan-be) · [Frontend](https://github.com/takeshi-su57/lucky-plan-fe) | Distributed quantitative research and trading infrastructure | 8 documented chain IDs, 3 perpetual protocol families, distributed evaluator workers |
| **[Resume Operator](https://github.com/takeshi-su57/resume-operator)** | AI-native document automation with human-in-the-loop workflows | 344 documented tests, 4 LLM provider options, shared CLI and desktop engine |

## Operating Principles

- **Define:** One measurable goal. An explicit "not now" list.
- **Delegate:** Agents handle execution. I own the decisions.
- **Verify:** Fast feedback. Automated checks. Evidence over assumptions.
- **Own:** Discovery → Architecture → Build → Deploy → Iterate.
- **Compound:** Every build improves the product and the system that builds it.

**My engineering playbook:** [AI_ENGINEERING.md](https://github.com/takeshi-su57/resume-operator/blob/main/AI_ENGINEERING.md) · [AGENTS.md](https://github.com/takeshi-su57/lucky-plan-be/blob/v3/AGENTS.md)

<details>
<summary>Technology stack</summary>

| Layer | Technologies |
| :--- | :--- |
| Frontend | TypeScript · React · Next.js |
| Backend | Node.js · NestJS · Python · FastAPI |
| Data | PostgreSQL · Redis · GraphQL |
| Infrastructure | Docker · Kubernetes · CI/CD |
| AI Engineering | LLM Agents · LangGraph · Tool Calling |
| Desktop | Rust · Tauri |

</details>

---

<div align="center">

**Learn fast. Build relentlessly. Improve continuously.**

![](https://komarev.com/ghpvc/?username=takeshi-su57&color=blue)

</div>
