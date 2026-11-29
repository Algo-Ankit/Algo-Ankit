<p align="center">
  <a href="https://algo-ankit.vercel.app">
    <img src="./banner.svg" alt="Ankit Anand Singh (Algo Ankit) | AI and Backend Systems Engineer" width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://algo-ankit.vercel.app"><img src="https://img.shields.io/badge/Portfolio_%C2%B7_algo--ankit.vercel.app-FF6A13?style=flat-square&logo=vercel&logoColor=FFFFFF" alt="Portfolio: algo-ankit.vercel.app" /></a>
  <a href="https://www.linkedin.com/in/ankit-anand-singh-27076b262/"><img src="https://img.shields.io/badge/LinkedIn-15171A?style=flat-square&logo=linkedin&logoColor=E9E6DF" alt="LinkedIn" /></a>
  <a href="https://x.com/AlgoAnkit"><img src="https://img.shields.io/badge/X_%28%40AlgoAnkit%29-15171A?style=flat-square&logo=x&logoColor=E9E6DF" alt="X (@AlgoAnkit)" /></a>
  <a href="mailto:ankitanandat@gmail.com"><img src="https://img.shields.io/badge/Email-15171A?style=flat-square&logo=gmail&logoColor=E9E6DF" alt="Email" /></a>
</p>

NIT Jaipur graduate in Gurgaon building LLM systems where a wrong answer has a price: regulatory Q&A, trading infrastructure, and small-business agents. Currently running answer-quality evals for Niyam and building a private AI-agent startup for small shops; open to AI engineering roles and contract work via the [Ankit Anand Singh (Algo Ankit) Portfolio](https://algo-ankit.vercel.app).

### Selected Work

| Project | System | Evidence |
|---|---|---|
| [**Niyam**](https://github.com/Algo-Ankit/Niyam) | F-1 OPT work-rules assistant over 8 CFR 214.2(f); deadlines computed in code, paragraphs cited | `hit@1 0.857 vs 0.086 keyword · 108 tests · mypy --strict` ([results](https://github.com/Algo-Ankit/Niyam/blob/main/RESULTS.md)) |
| [**AlphaSwarm**](https://github.com/Algo-Ankit/AlphaSwarm) | Multi-tenant LLM strategy builder with RestrictedPython sandbox and 9-check risk gate | `117 tests (28 sandbox) · CI` ([arch](https://github.com/Algo-Ankit/AlphaSwarm/blob/main/ARCHITECTURE.md) · [math](https://github.com/Algo-Ankit/AlphaSwarm/blob/main/docs/QUANT_MATH.md)) |
| [**agent-towhatsapp**](https://github.com/Algo-Ankit/agent-towhatsapp) | WhatsApp Cloud API inventory & support bridge holding risky edits for owner "YES" | `Raw-body HMAC check · retry de-dupe · demo-grade` |
| [**TradeProject**](https://github.com/Algo-Ankit/TradeProject) | Event-driven NSE India research stack (OFI, VPIN, Black-Scholes Greeks, Kalman pairs) | `Deflated Sharpe · 45 tests · paper only` |
| [**claude-code-local-models-runtime**](https://github.com/Algo-Ankit/claude-code-local-models-runtime) | Isolated Claude Code wrapper for local Ollama models with GPU cleanup | `32K ctx · VRAM sizing for 6-16 GB GPUs` |

### System Architectures

<details>
<summary><strong>Niyam</strong> · F-1 OPT work-rules assistant (8 CFR 214.2(f) RAG + deterministic date engine)</summary>

- **Engineering:** Models extract typed `StudentFacts` and draft explanations from retrieved provisions only; deterministic code computes all dates and unemployment day counts, while an output gate verifies citations and dates (`hit@1` `0.857` vector vs `0.086` keyword on a 35-question split; reranking lifts `0.900` to `0.983` on a 60-question dev split, marginal bootstrap CI).
- **Known limits:** The output check validates citations and dates rather than sentence-level grounding; eval splits are author-written, and whole-pipeline evals are built but not yet run.

```mermaid
flowchart LR
    Q["Student question<br/>plain words"]

    subgraph LLM1["Model: extract"]
        EX["Fact extraction<br/>typed StudentFacts"]
    end

    subgraph RULES["Deterministic core"]
        RULE{"Rules engine<br/>deadlines · day counts"}
    end

    subgraph RET["Retrieval"]
        VEC[("pgvector<br/>181 CFR provisions")]
        RR["Reranker<br/>top 10 to top 5"]
    end

    subgraph LLM2["Model: explain"]
        EXP["Explanation<br/>from given provisions only"]
    end

    GATE{"Output check<br/>citations and dates must match"}
    OUT["Cited answer"]

    Q --> EX
    EX --> RULE
    Q --> VEC
    VEC --> RR
    RR --> EXP
    RULE -->|"findings + citations"| EXP
    EXP --> GATE
    GATE -->|"pass"| OUT
    GATE -.->|"reject"| EXP

    classDef entry fill:#15171A,stroke:#E9E6DF,color:#E9E6DF
    classDef model fill:#1E2025,stroke:#8B8F96,color:#E9E6DF
    classDef gate fill:#FF6A13,stroke:#FF6A13,color:#0A0B0D
    classDef store fill:#15171A,stroke:#2B2E33,color:#E9E6DF
    classDef out fill:#15171A,stroke:#E3B23C,color:#E3B23C
    class Q entry
    class EX,EXP model
    class RULE,GATE gate
    class VEC,RR store
    class OUT out
```

</details>

<details>
<summary><strong>AlphaSwarm</strong> · Multi-tenant LLM trading platform (RestrictedPython sandbox + 9-check risk gate)</summary>

- **Engineering:** `verify_order_intent()` enforces 9 checks (including a 3% gap-safety margin with no live tick) across the backtester, live executor, and Celery workers; backtests cap fills at 10% volume, model sqrt impact, fill gapped stops adversely, accrue short-borrow cost, and compute true downside RMS Sortino.
- **Known limits:** Tenant isolation is enforced by repository convention rather than database-level RLS, and there is no public demo yet.

```mermaid
flowchart LR
    UI["Next.js 14 Terminal<br/>candles · indicators · live PnL"]

    subgraph CONTROL["Control Plane"]
        API["FastAPI<br/>RS256 JWT · tenant scoped"]
        VAULT["Credential Vault<br/>HKDF + Fernet envelope"]
    end

    subgraph AGENT["Agent Layer"]
        LLM["Strategy Builder<br/>Microsoft Agent Framework · BYOK"]
        SBX["RestrictedPython Sandbox<br/>SIGALRM timeout · escape guards"]
    end

    subgraph EXEC["Execution Plane"]
        CELERY["Celery Workers<br/>pg advisory locks"]
        BT["Backtester<br/>participation cap · sqrt impact"]
        RISK{"Risk Gate<br/>verify_order_intent"}
    end

    subgraph DATA["Data Plane"]
        PG[("PostgreSQL 16")]
        RD[("Redis 7")]
    end

    BROKER["Your Own Broker<br/>Upstox · Alpaca"]

    UI -->|"plain English"| API
    API --> LLM
    LLM -->|"generated Python"| SBX
    SBX -->|"validated"| BT
    BT -.->|"same gate"| RISK
    API --> CELERY
    CELERY --> RISK
    RISK -->|"approved orders only"| BROKER
    VAULT -.->|"decrypt on use"| BROKER
    CELERY --> PG
    CELERY <--> RD

    classDef entry fill:#15171A,stroke:#E9E6DF,color:#E9E6DF
    classDef model fill:#1E2025,stroke:#8B8F96,color:#E9E6DF
    classDef gate fill:#FF6A13,stroke:#FF6A13,color:#0A0B0D
    classDef store fill:#15171A,stroke:#2B2E33,color:#E9E6DF
    classDef out fill:#15171A,stroke:#E3B23C,color:#E3B23C
    class UI entry
    class LLM model
    class SBX,RISK gate
    class API,VAULT,CELERY,BT,PG,RD store
    class BROKER out
```

</details>

<details>
<summary><strong>agent-towhatsapp</strong> · WhatsApp shop inventory & support bridge (raw-body HMAC + owner confirmation gate)</summary>

- **Engineering:** Validates `X-Hub-Signature-256` against the raw request body (returning `401` before JSON parsing) and acknowledges webhooks immediately while processing in the background with message-ID de-duplication to prevent Meta retries.
- **Known limits:** Routing is keyword-based, media messages are acknowledged without processing, and there are no automated tests yet.

```mermaid
flowchart LR
    META["WhatsApp Cloud API<br/>POST /webhook"]

    subgraph EDGE["Webhook edge"]
        SIG{"Signature check<br/>X-Hub-Signature-256"}
        DEDUPE["Message-ID de-dupe<br/>ack fast, work later"]
    end

    subgraph CORE["Handlers"]
        ROUTER{"Keyword router"}
        INV["Inventory handler"]
        SUP["Support handler"]
    end

    PEND[("Pending confirmations<br/>price · zero stock")]
    SEND["Reply via<br/>WhatsApp send API"]

    META --> SIG
    SIG --> DEDUPE
    DEDUPE --> ROUTER
    ROUTER -->|"stock / price"| INV
    ROUTER -->|"everything else"| SUP
    ROUTER -->|"YES / NO"| PEND
    INV -->|"risky change"| PEND
    INV --> SEND
    SUP --> SEND
    PEND -->|"confirmed"| SEND

    classDef entry fill:#15171A,stroke:#E9E6DF,color:#E9E6DF
    classDef model fill:#1E2025,stroke:#8B8F96,color:#E9E6DF
    classDef gate fill:#FF6A13,stroke:#FF6A13,color:#0A0B0D
    classDef store fill:#15171A,stroke:#2B2E33,color:#E9E6DF
    classDef out fill:#15171A,stroke:#E3B23C,color:#E3B23C
    class META entry
    class ROUTER,INV,SUP model
    class SIG gate
    class DEDUPE,PEND store
    class SEND out
```

</details>

<details>
<summary><strong>TradeProject</strong> · Event-driven NSE India research stack (VPIN, OFI, Greeks, Kalman, Deflated Sharpe)</summary>

- **Engineering:** Asyncio feed, tick validator, ClickHouse tick store, microstructure features (50-bucket VPIN, OFI, Newton-IV Black-Scholes Greeks, Kalman pairs hedge ratio), sqrt-impact depth-capped backtester, and walk-forward Deflated Sharpe validation run end to end (45 tests).
- **Known limits:** Early stage (~7 commits, no CI yet, paper only); the 5% daily drawdown kill switch and order manager are built and unit-tested but not yet wired into a live order path.

```mermaid
flowchart LR
    FEED["Zerodha / Shoonya<br/>WebSocket feeds"]
    VAL{"Tick validator<br/>stale · crossed · 5% jump"}
    BUS["Event bus<br/>asyncio"]

    subgraph FEAT["Features"]
        VPIN["VPIN<br/>50 volume buckets"]
        OFI["Order-flow imbalance"]
        GRK["Black-Scholes Greeks<br/>Newton IV"]
    end

    STRAT["Pairs strategy<br/>Kalman hedge ratio"]

    subgraph RESEARCH["Research loop"]
        CH[("ClickHouse ticks")]
        BT["Backtester<br/>sqrt impact · depth-capped fills"]
        DSR["Walk-forward +<br/>Deflated Sharpe"]
    end

    subgraph LIVE["Built, not yet wired"]
        KILL{"Kill switch<br/>5% daily drawdown"}
        EXEC["Order manager"]
    end

    FEED --> VAL
    VAL --> BUS
    BUS --> VPIN
    BUS --> OFI
    BUS --> GRK
    VPIN --> STRAT
    OFI --> STRAT
    GRK --> STRAT
    CH --> BT
    STRAT --> BT
    BT --> DSR
    STRAT -.-> KILL
    KILL -.-> EXEC

    classDef entry fill:#15171A,stroke:#E9E6DF,color:#E9E6DF
    classDef model fill:#1E2025,stroke:#8B8F96,color:#E9E6DF
    classDef gate fill:#FF6A13,stroke:#FF6A13,color:#0A0B0D
    classDef store fill:#15171A,stroke:#2B2E33,color:#E9E6DF
    classDef out fill:#15171A,stroke:#E3B23C,color:#E3B23C
    class FEED entry
    class VPIN,OFI,GRK,STRAT model
    class VAL,KILL gate
    class BUS,CH,BT store
    class DSR,EXEC out
```

</details>

<details>
<summary><strong>claude-code-local-models-runtime</strong> · Isolated Claude Code wrapper for local Ollama (32K ctx + VRAM cleanup)</summary>

- **Engineering:** Launches Claude Code (`--fast` / `--heavy`) inside a scoped env and separate config directory talking to Ollama `:11434` (Anthropic-compatible API, 32K ctx, q8 KV cache), then unsets env and stops Ollama via exit trap.
- **Known limits:** Requires local Ollama and 6-16 GB class GPU VRAM sizing; throughput and context remain bounded by single-GPU hardware.

```mermaid
flowchart LR
    USER["claude-local<br/>--fast / --heavy"]
    WRAP{"Wrapper script<br/>scoped env · separate config dir"}
    CC["Claude Code CLI"]
    OLL[("Ollama :11434<br/>32K ctx · q8 KV cache")]
    CLEAN["On exit<br/>unset env · ollama stop"]

    USER --> WRAP
    WRAP --> CC
    CC <-->|"Anthropic-compatible API"| OLL
    WRAP -.->|"finally / trap"| CLEAN

    classDef entry fill:#15171A,stroke:#E9E6DF,color:#E9E6DF
    classDef model fill:#1E2025,stroke:#8B8F96,color:#E9E6DF
    classDef gate fill:#FF6A13,stroke:#FF6A13,color:#0A0B0D
    classDef store fill:#15171A,stroke:#2B2E33,color:#E9E6DF
    classDef out fill:#15171A,stroke:#E3B23C,color:#E3B23C
    class USER entry
    class CC model
    class WRAP gate
    class OLL store
    class CLEAN out
```

</details>

---

<sub>
<strong>Stack:</strong> Python · TypeScript · C++ | FastAPI · Celery · Next.js · Astro | PostgreSQL · pgvector · Redis | Gemini · Ollama · Docker · GitHub Actions<br/>
<strong>C++ CP:</strong> <a href="https://github.com/Algo-Ankit/Leetcode_Solutions">LeetCode</a> · <a href="https://github.com/Algo-Ankit/DSA">DSA</a> | Reach out via <a href="https://www.linkedin.com/in/ankit-anand-singh-27076b262/">LinkedIn</a> or <a href="mailto:ankitanandat@gmail.com">ankitanandat@gmail.com</a>
</sub>
