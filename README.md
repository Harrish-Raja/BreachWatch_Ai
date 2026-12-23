<div align="center">

# 🛡️ BreachWatch AI

**Incident triage and breach reporting, with a human in the loop**

Classical ML scores the incident. Retrieval reads the rules. LLM agents explain the result.<br>
A Data Protection Officer makes the decision.

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-agent_workflow-1C3C3C)
![Gemini](https://img.shields.io/badge/Gemini-LLM-8E75B2)
![scikit-learn](https://img.shields.io/badge/scikit--learn-3_models-F7931E?logo=scikitlearn&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-vector_search-4B8BBE)
![FastAPI](https://img.shields.io/badge/FastAPI-REST_API-009688?logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-dashboard-FF4B4B?logo=streamlit&logoColor=white)

[Architecture](#architecture) · [Agent workflow](#agent-workflow) · [Models](#models) · [Retrieval](#retrieval) · [Quick start](#quick-start) · [API](#api)

</div>

---

## Overview

After a security incident, several reporting clocks can run at once. Each has its own regulator, time limit and starting moment. BreachWatch AI works out which ones apply, how long is left, and whether containment can finish in time. It then prepares an assessment for a Data Protection Officer (DPO).

The project is built for a fictional company, Merrowfield Digital, and comes with a queue of 350 open incidents.

| Capability | How it works |
|---|---|
| **Harm scoring** | Gradient boosting estimates the probability of high risk to the people affected |
| **Attack identification** | A text classifier reads the analyst notes and names one of 8 attack types |
| **Effort estimation** | A regression model predicts the containment hours needed |
| **Reporting deadlines** | Time limits are read from the procedure PDFs, then calculated in code |
| **Assessment** | Five LLM agents explain the findings and recommend an action |
| **Human approval** | The workflow pauses until the DPO decides, and its state survives a restart |
| **Response chat** | Answers come from the company's documents, with sources, or are refused |

### Design principles

1. **Facts come from code, not from the LLM.** Models, documents and rules produce every score, deadline and time. The agents are told to quote them and never recalculate.
2. **Nothing is drafted for a regulator or customer without a person.** The graph stops at an explicit approval step.
3. **Every LLM call is accounted for.** Each one is logged with its agent, model, prompt size, response size and latency, and compared with a fixed call budget.
4. **Refusing beats guessing.** The chat declines when the closest passage is not relevant enough.

---

## Architecture

```mermaid
flowchart LR
    subgraph build["Build steps"]
        CSV["Raw incident CSVs"] --> CLEAN["Data pipeline"]
        CLEAN --> TRAIN["Model training"]
        PDF["16 PDF documents"] --> INDEX["Chunk and embed"]
    end

    subgraph stores["Stored artefacts"]
        MODELS[("3 ML models")]
        CHROMA[("ChromaDB index")]
        SQLITE[("SQLite records and checkpoints")]
    end

    subgraph serve["Services"]
        UI["Streamlit dashboard :8080"] --> API["FastAPI service :8081"]
        API --> GRAPH["LangGraph workflow"]
        API --> CHAT["Response chat"]
    end

    TRAIN --> MODELS
    INDEX --> CHROMA
    MODELS --> GRAPH
    CHROMA --> GRAPH
    CHROMA --> CHAT
    GRAPH <--> SQLITE
    CHAT <--> SQLITE
    GRAPH --> LLM["Gemini"]
    CHAT --> LLM
```

---

## Agent workflow

A LangGraph state machine with ten nodes. Its state is checkpointed to SQLite, so an assessment waiting for the DPO resumes where it stopped without repeating any agent.

```mermaid
flowchart TD
    S([Analyst request]) --> A["Load incident context<br/>harm, attack and campaign facts"]
    A --> B["Plan assessment<br/>agent 1"]
    B --> C["Assess harm<br/>agent 2"]
    C --> D["Identify attack<br/>agent 3"]
    D --> E["Check reporting duties<br/>agent 4, uses retrieval"]
    E --> F["Write assessment<br/>agent 5"]
    F --> G{{"DPO decision<br/>workflow pauses"}}
    G -->|Record only| J["Record outcome"]
    G -->|Notify regulator| I["Draft regulator filing<br/>LLM agent"]
    G -->|Notify regulator and customers| H["Draft customer notice<br/>LLM agent"]
    H --> I
    I --> J
    J --> K([Done])

    classDef gate fill:#b45309,stroke:#78350f,color:#ffffff
    class G gate
```

| DPO decision | LLM calls in total | Result |
|---|:---:|---|
| Record only | 5 | Decision recorded |
| Notify regulator | 6 | + regulator filing drafted |
| Notify regulator and customers | 7 | + customer notice drafted, with internal identifiers removed |

> [!NOTE]
> The app drafts and records these documents. It does not send anything to a real regulator or customer.

**Handling Gemini failures:** each request has a 20-second limit. Timeouts and temporary errors (429, 500, 502, 503, 504) are tried up to three times. Replies must follow a fixed layout of labelled fields, which is parsed before use.

---

## Models

Scores are on held-out evaluation data, and are written to `output/model_metrics.json` by the training step.

| Task | Algorithm | Metric | Score | Minimum required | Train-eval gap |
|---|---|---|:---:|:---:|:---:|
| Harm probability | `HistGradientBoostingClassifier` | ROC AUC | **0.885** | 0.75 | 0.026 |
| Containment effort | `HistGradientBoostingRegressor` on log hours | R² | **0.731** | 0.55 | 0.054 |
| Attack type | Word and character TF-IDF with `LinearSVC` | Macro F1 | **0.881** | 0.75 | 0.033 |

- **Harm:** probabilities become bands at 0.60 (high) and 0.30 (medium). At the default 0.5 cut-off, precision is 0.66 and recall is 0.46, so the score supports the DPO's judgement and does not replace it.
- **Effort:** the mean absolute error is 5.0 hours, against 11.7 for the baseline. Estimates are multiplied by 1.5 when sensitive data is involved.
- **Attack:** each analyst note is classified separately. The most common type wins, and the level of agreement between notes is reported.

<details>
<summary><b>Attack type F1 by class</b></summary>

<br>

| Attack type | F1 |
|---|:---:|
| Misdirected disclosure | 0.904 |
| Phishing and credential compromise | 0.903 |
| Other malware | 0.901 |
| Cloud misconfiguration | 0.888 |
| Lost or stolen device | 0.879 |
| Insider misuse | 0.871 |
| Denial of service | 0.861 |
| Ransomware | 0.842 |

</details>

<details>
<summary><b>Rows kept after cleaning</b></summary>

<br>

| Dataset | Received | Kept |
|---|---:|---:|
| Security incidents (train) | 30,728 | 29,715 |
| Security incidents (eval) | 8,613 | 8,308 |
| Containment effort (train) | 29,710 | 28,611 |
| Containment effort (eval) | 6,132 | 5,913 |
| Analyst notes | 34,685 | 32,405 |

</details>

---

## Retrieval

The 16 procedures, policies, standards and playbooks become 143 searchable passages.

| Stage | Choice |
|---|---|
| Splitting | By numbered section, then whole sentences: about 700 characters with 120 overlap |
| Embedding | `all-MiniLM-L6-v2`, running locally on CPU |
| Store | ChromaDB with cosine distance |
| Chat search | Two queries, the question alone and the question with recent history, with results merged by distance |
| Relevance check | Refuses when the closest passage is further than 0.6 |
| Memory | The user's last 3 exchanges, read from the database |

The chat makes one LLM call per question. **Incident status answers come straight from the database**, not from LLM text. Customer communications staff only see an incident once its customer notice has been published.

### Reporting deadlines

These limits are read from the company's own procedure documents, not hard-coded. Each procedure is searched only within its own document, so one rule's deadline cannot be applied to another.

| Procedure | Report | Due |
|---|---|---|
| EU personal data breach | Lead supervisory authority notification | 72 hours from awareness |
| Significant incident | Early warning | 24 hours from awareness |
| Significant incident | Incident notification | 72 hours from awareness |
| Significant incident | Final report | 1 month after the notification is filed |
| India cyber incident | CERT-In report | 6 hours from the first alert |

> [!IMPORTANT]
> These are rules from a fictional company's documents. This is a demonstration project, not legal advice.

---

## Quick start

**You need:** Python 3.12 and a [Gemini API key](https://aistudio.google.com/apikey). Commands are for PowerShell.

**1. Install**

```powershell
git clone https://github.com/Harrish-Raja/BreachWatch_Ai.git
cd BreachWatch_Ai
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Open `.env` and add your Gemini API key.

**2. Build the database, models and index (first time only)**

```powershell
.venv\Scripts\python run_database_setup.py
.venv\Scripts\python run_data_pipeline.py
.venv\Scripts\python run_model_training.py
.venv\Scripts\python run_knowledge_indexing.py
```

**3. Start the app, using two terminals**

```powershell
.venv\Scripts\python -m uvicorn api.routes:service_application --host localhost --port 8081
```

```powershell
.venv\Scripts\python -m streamlit run run_dashboard.py --server.port 8080 --server.address localhost
```

Open **http://localhost:8080** and sign in with a demo account:

| Username | Password | Access |
|---|---|---|
| `ines` | `11111111` | Data Protection Officer: everything, including decisions |
| `priya` | `22222222` | Security Analyst: queue, assessments, audit trail and chat |
| `ananya` | `33333333` | Customer Communications Agent: chat only |

> [!WARNING]
> These are public demo accounts. Change them in `config/config.py` before putting the app on a network.

<details>
<summary><b>Run with Docker instead</b></summary>

<br>

Create `.env` as above, then:

```bash
docker compose up -d --build
```

The first start also builds the models and index, so it takes longer. Data is kept in Docker volumes. By default both ports are open to your network; set `API_BIND=127.0.0.1` in `.env` to keep the API private.

</details>

### Try it

1. Open an incident from the **Incident queue**, then go to **Incident detail → Assess**.
2. Ask: *"Which reports are due, to whom, and by when? Do customers need to be told?"*
3. Sign in as the DPO and record a decision in the **Decision queue**.
4. In **Response chat**, ask: *"Within how many hours must a cyber incident in India be reported?"*

---

## API

Interactive docs are at **http://localhost:8081/docs**. Apart from sign-in, requests need the `X-Session-Token` header.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/signin` | Sign in and get a session token |
| `POST` | `/auth/signout` | End the session |
| `GET` | `/queue` | Open incidents, nearest deadline first |
| `GET` | `/queue/{incident_reference}` | Harm, attack, deadlines and effort for one incident |
| `POST` | `/assessments` | Run the five-agent assessment |
| `GET` | `/incidents` | Assessments by status |
| `POST` | `/incidents/{assessment_id}/decision` | Record the DPO's decision and resume the workflow |
| `GET` | `/incidents/{assessment_id}/calls` | LLM calls, latency and call budget |
| `POST` | `/chat/ask` | Ask the response assistant |
| `GET` | `/chat/turns` | Your own chat history |
| `GET` | `/audit/chat-turns` | Recent chat history for all users |

**Access control:** permissions are checked by role on every protected request. Passwords are stored as salted PBKDF2-SHA256 hashes (200,000 rounds).

---

## Tests

50 tests cover data cleaning, model quality, retrieval, deadlines, the agent workflow, access control and chat.

```powershell
.venv\Scripts\python -m pytest tests.py -v
```

Finish the build steps first. The agent and chat tests call Gemini, so they need a valid key and use some of your quota.

---

## Project structure

```text
├── agentic/          LangGraph workflow, agent prompts and Gemini client
├── api/              FastAPI routes and schemas
├── access/           Password hashing and role permissions
├── chat/             Response assistant, memory and incident status
├── config/           All settings, thresholds and messages
├── dashboard/        Streamlit pages
├── data/             Raw CSVs, open incidents and PDF documents
├── data_pipeline/    Cleaning, features and quality report
├── knowledge/        PDF extraction, chunking, vector index and deadline reading
├── modeling/         Training and evaluation of the three models
├── persistence/      SQLAlchemy tables and queries
├── tools/            Facts used by the agents: predictions, deadlines and retrieval
├── run_*.py          Entry points for each build step and service
└── tests.py          Test suite
```

`database/`, `output/` and `processed/` are created by the build steps and are not committed. Never commit `.env`, because it holds your API key.
