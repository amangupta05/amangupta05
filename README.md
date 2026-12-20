<h1 align="center">Hi, I'm Aman</h1>

<p align="center">
  <strong>Forward Deployed AI Engineer</strong> · LLM Systems, Agents & MCP · Delhi NCR, India
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/aman-gupta05/">LinkedIn</a> ·
  <a href="mailto:amangupta200151@gmail.com">Email</a>
</p>

---

I build AI systems that are allowed to change things in production, and I sit with the customers who use them.

Right now that means two things at [Atom11](https://www.atom11.co/): **Ask Neo**, a text-to-SQL analyst over 158M+ rows, and an **MCP platform** where customers approve changes to their live accounts from inside Claude and ChatGPT.

## The problem I find most interesting

Letting an LLM read data is easy. Letting it write is where the engineering starts. Every write on our platform goes through the same path:

```mermaid
flowchart LR
    A[Assistant proposes] --> B[Policy checks]
    B --> C[Customer sees a preview diff]
    C -->|approves| D[Recheck live values]
    D --> E[Execute]
    E --> F[Read back and audit]
    F --> G[Undo stays available]
    C -->|declines| H[Cancelled, nothing changes]
```

That path now covers **58 production action types**, from a single edit to creating a whole campaign. In one measured week, users confirmed **998 batches** across **78 accounts** and applied **9,400+ changes**. 99.7% of those confirmations passed the post-write audit.

## Things production taught me

- **Undo is not the mirror image of do.** We capped how far one change could move a value. Then I found that reversing a 50% cut needs a 100% increase, so the cap blocked our own undo. Undo is now exempt from relative caps.
- **"Last updated" rarely means what you think.** A customer's pause requests kept getting rejected as stale. The timestamp recorded the last *change*, not the last *sync*. I replaced it with a freshness check based on the agreed sync schedule and merged the fix the same day.
- **Unit tests don't catch wrong answers.** Text-to-SQL went from **16/38 to 36/38** on a fixed evaluation set only after I replaced free-form SQL with typed query plans and checked every answer against an independent database query. Those checks caught five classes of silent errors.
- **Time zones will find you.** I traced a scheduler outage to an infinite loop that triggered at a daylight saving change.
- **The best evaluation cases come from customers.** 100+ of ours started as real conversations and account managers' playbooks.

## How I work

- I start from the customer's problem: discovery calls, onboarding, and debugging on their live accounts.
- I don't trust a number until something independent agrees with it.
- A human approves anything that changes state, and sees exactly what will change first.
- I build with Claude Code, Codex and Cursor, then review everything, often with a second model as an adversarial reviewer.

## Where I've been

| When | Where | What |
| --- | --- | --- |
| Apr 2026 – now | **Atom11** · Forward Deployed AI Engineer | Lead Ask Neo and the MCP platform. Own roadmap and architecture, run customer discovery and onboarding, trained and managed two interns. Demoed the connector to 50+ advertisers at the 2026 Amazon Ads summit in New Delhi. |
| Dec 2023 – Jan 2026 | **UnitedHealth Group** · Gen AI / ML Engineer | Architected a production clinical RAG system on Azure OpenAI: query accuracy up 24%, manual review time down 38%, hallucination rate down 27%. Defined HIPAA guardrails with clinicians and security teams. |
| Sep 2021 – Dec 2022 | **Accenture** · ML Engineer | Cut ETL time by 45% on a multi-TB Delta Lake. Built a churn model (F1 up 19%) and the Airflow and MLflow pipelines around it. |

**Education:** M.S. in Machine Learning, Stevens Institute of Technology (2024, GPA 3.80) · B.Tech in Computer Science, UIET Kurukshetra University (2022)

**Certifications:** Azure AI Engineer Associate · AWS Certified Data Engineer Associate

## Toolbox

**LLM systems:** text-to-SQL, RAG, MCP servers (read and write), tool calling, policy engines, structured outputs, prompt caching, OpenAI API, Anthropic Claude, LangGraph

**Evaluation and observability:** database-oracle verification, offline and online evals, LLM judges, Langfuse, CloudWatch, Azure Monitor, cost and latency telemetry

**Backend and data:** Python, SQL, Django, Celery, PostgreSQL, AWS Athena, Redis/Valkey, Databricks, PySpark, Delta Lake, Azure OpenAI, Azure AI Search, Docker, Airflow, MLflow

**Safety and governance:** OAuth scopes, tenant isolation, idempotency, audit trails, PHI/HIPAA, SQL safety

## Talk to me about

MCP servers that write, human approval for agents, evaluating text-to-SQL, or what forward deployed engineering looks like day to day. Most of my work lives in private repositories, so the fastest way to see it is to ask: [LinkedIn](https://www.linkedin.com/in/aman-gupta05/) or [email](mailto:amangupta200151@gmail.com).
