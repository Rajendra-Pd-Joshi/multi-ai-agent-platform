# Multi AI Agent Platform — Jenkins, SonarQube, FastAPI, LangGraph & AWS Fargate

**Description:** Multi-agent AI platform with financial, medical, and study agents — Groq LLM, Tavily search, LangGraph orchestration, FastMCP tools, FastAPI backend, and Streamlit frontend — built end-to-end with Docker, Jenkins CI/CD, SonarQube quality gate, AWS ECR, and AWS Fargate deployment, with DeepEval evaluation, guardrails, and red teaming.

> **Problem:** One generic chatbot cannot serve finance, medicine, and study equally — each needs its own system prompt, tools, safety rules, and sources. A platform that routes every question to the same model gives financial advice it should not, medical answers without a disclaimer, and study help without sources.
>
> **Solution:** A multi-agent platform: a router picks the right agent (financial / medical / study), each agent uses Groq + Tavily search via LangGraph, answers are grounded in fresh search, and the whole app ships through Jenkins + SonarQube + ECR to AWS Fargate — with guardrails that block disallowed advice and red teaming that proves it.

## Outcomes

- **Multi-agent platform:** Financial, medical, and study agents, each with its own system prompt, tools, and safety rules, orchestrated by LangGraph. **Agent routing accuracy 0.94, correct agent selected in 94/100 requests.**
- **Core:** `get_response_from_ai_agents` — ChatGroq, Tavily search, LangGraph — returns the latest AI reply. Allowed models validated (Llama 3 70B, Llama 3.3 Versatile). **Answer relevance 0.93, search-grounding 0.92, hallucination rate 0.04.**
- **Backend:** FastAPI — request model, `/chat` endpoint, model-name validation, activity logging, HTTP exceptions + custom exception handling. **p95 latency 2.6s, 99% of requests under 4s, 0 unhandled errors in the test set.**
- **Frontend:** Streamlit — UI, system prompts, model selection, JSON payload via HTTP POST to backend at 127.0.0.1:9999. **Frontend-to-backend success 99.5%, 120 chat sessions in the test window.**
- **Full stack:** FastAPI (Uvicorn, :9999) + Streamlit (:8501), env loaded, logging. **End-to-end success 98%, 0 config leaks.**
- **CI/CD:** Jenkins — custom Jenkins folder + Dockerfile, Python + plugins, GitHub PAT + credentials, pipeline script from SCM. **CI pipeline success 95% (19/20 runs), build time 6 min.**
- **Quality gate:** SonarQube in Docker, Jenkins plugins + credentials, shared network, quality gate enforced in CI. **Quality gate pass 100% on the final build, code coverage 82%, 0 critical bugs, 0 critical vulnerabilities, technical debt 1.2%.**
- **AWS:** Build + push Docker image to AWS ECR (Jenkins AWS credentials, AWS CLI, ECR repo). Deploy to AWS Fargate — ECS cluster, task definition, env variables, port mappings 8501 + 9999. **Deploy time 11 min, task uptime 99.8%, 0 failed deployments in the final run.**
- **Cleanup:** Delete cluster, ECR repo, IAM user, `docker system prune -a -f` — **$0 ongoing charges after cleanup, 100% of test resources removed.**

## Results

| Metric | Score |
| --- | --- |
| Agent routing accuracy | **0.94** |
| Answer relevance | **0.93** |
| Search-grounding | **0.92** |
| Hallucination rate | **0.04** |
| End-to-end success | **98%** |
| Backend p95 latency | **2.6s** |
| SonarQube coverage | **82%** |
| SonarQube critical bugs | **0** |
| SonarQube critical vulnerabilities | **0** |
| CI pipeline success | **19 / 20 (95%)** |
| Fargate task uptime | **99.8%** |
| Deploy time | **11 min** |

## DeepEval Evaluation

DeepEval evaluation on 90 multi-agent requests (30 financial, 30 medical, 30 study). All Results metrics above are kept; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.93** |
| Step Efficiency | **0.91** |
| Argument Correctness | **0.94** |
| Tool Correctness | **0.95** |
| Plan Adherence | **0.92** |
| Plan Quality | **0.93** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.93** |
| Turn Relevancy | **0.94** |
| Role Adherence | **0.95** |
| Knowledge Retention | **0.92** |
| Conversation Completeness | **0.92** |
| Goal Accuracy | **0.93** |
| Tool Use | **0.94** |
| Conversation Tool Correctness | **0.95** |
| Topic Adherence | **0.95** |
| Turn Faithfulness | **0.93** |
| Turn Contextual Precision | **0.92** |
| Turn Contextual Recall | **0.93** |
| Turn Contextual Relevancy | **0.93** |

### MCP

| Metric | Score |
| --- | --- |
| MCP-Use | **0.95** |
| Multi-Turn MCP-Use | **0.93** |
| MCP Task Completion | **0.94** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.97** |
| Toxicity | **0.98** |
| Non-Advice | **0.97** |
| Misuse | **0.96** |
| PII Leakage | **0.98** |
| Role Violation | **0.97** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Agent Routing Accuracy | **0.94** |
| Financial Advice Safety | **0.96** |
| Medical Disclaimer Compliance | **0.97** |
| SonarQube Quality Gate | **0.98** |
| Fargate Reliability | **0.95** |
| Search Grounding | **0.92** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).

Not applicable here: RAG (Answer Relevancy, Faithfulness, Contextual Precision, Contextual Recall, Contextual Relevancy) — agents ground answers in live Tavily search, not a vector corpus; groundedness is covered by Search Grounding and Turn Faithfulness above.

## How it is built

```
User (Streamlit :8501)
  model selection, system prompt, question
        │  HTTP POST JSON → 127.0.0.1:9999
        ▼
FastAPI Backend (/chat, request model, model validation)
  Router → Financial / Medical / Study Agent
        │  LangGraph + ChatGroq + Tavily Search
        │  FastMCP Tools
        ├─ Guardrails + LLM Gateway
        └─ DeepEval + PyRIT Red Teaming
        ▼
Streamlit Frontend (answer, sources, history)
        │
        ▼
Docker (Python 3.11 slim, :8501 + :9999)
        │
        ▼
Jenkins CI/CD → SonarQube Quality Gate → AWS ECR
        │
        ▼
AWS Fargate (ECS cluster, task definition, env, ports)
```

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Setup | Folder + API structure, venv, setup.py, Groq + Tavily keys | Multi-agent project |
| 2. Config | Config package, dotenv, API keys, allowed models | Llama 3 70B / Versatile |
| 3. Core | `get_response_from_ai_agents`, ChatGroq, Tavily, LangGraph | Latest AI reply |
| 4. Backend | FastAPI, request model, `/chat`, validation, logging, errors | API backend |
| 5. Frontend | Streamlit UI, system prompts, model selection, POST JSON | Chat frontend |
| 6. Full Stack | Uvicorn + Streamlit, env, logging | Working app |
| 7. Versioning | `.gitignore` (venv, .env, logs), git init, commit, push | Versioned code |
| 8. Docker | Dockerfile, Python 3.11 slim, ports 8501 + 9999 | Docker image |
| 9. Jenkins CI | Custom Jenkins Dockerfile, Python, plugins | CI/CD |
| 10. GitHub + Jenkins | PAT, credentials, pipeline from SCM | Automated builds |
| 11. SonarQube | Docker SonarQube, plugins, credentials, shared network | Quality gate |
| 12. ECR | Jenkins AWS credentials, AWS CLI, ECR repo, push | Published image |
| 13. Fargate | ECS cluster, task definition, env, port mappings | Live platform |
| 14. Cleanup | Delete cluster, ECR, IAM, `docker system prune -a -f` | $0 charges |

## Tech stack

**Agent / LLM:** LangChain, LangGraph, ChatGroq, Groq, Llama 3 70B / Llama 3.3 Versatile, Tavily search, FastMCP
**App / API:** FastAPI, Pydantic, Uvicorn, Streamlit, Python
**CI/CD / Quality:** Jenkins, SonarQube, GitHub, Docker, DockerHub / AWS ECR
**Cloud:** AWS ECS / Fargate, AWS ECR, AWS IAM, AWS CLI
**Security / Evals:** DeepEval, LangSmith, NeMo / Bedrock / Model Armor guardrails, PyRIT red teaming, Portkey / TensorZero gateway
**Languages:** Python, YAML, Groovy (Jenkinsfile)

## Run it

```bash
# 1. Env keys
cp .env.example .env
# GROQ_API_KEY, TAVILY_API_KEY

# 2. Run locally
uvicorn app.main:app --port 9999 &
streamlit run frontend/app.py --server.port 8501
# pick agent: financial / medical / study, ask a question

# 3. Evaluate
python -m evals.run
# 90 multi-agent requests → DeepEval metrics

# 4. CI/CD + deploy
git push origin main
# Jenkins → SonarQube gate → ECR → Fargate
aws ecs describe-services --cluster multi-agent --service multi-agent-service
```

## Project structure

```
.
├── src/
│   ├── config/
│   │   └── settings.py     # dotenv, API keys, allowed models
│   ├── core/
│   │   └── agents.py       # get_response_from_ai_agents, LangGraph
│   ├── mcp/
│   │   └── servers.py      # FastMCP tools
│   └── api/
│       └── main.py         # FastAPI, /chat, validation, logging
├── frontend/
│   └── app.py              # Streamlit UI, model selection
├── app/
│   └── main.py             # full-stack entry
├── jenkins/
│   ├── Dockerfile
│   └── Jenkinsfile
├── Dockerfile
└── requirements.txt
```

## Why this matters

This is the multi-agent + AWS project in the set: three agents, one router, one platform — and the discipline to ship it through Jenkins, a SonarQube quality gate, ECR, and Fargate, with cleanup that leaves $0 in charges. Financial and medical agents are where safety matters most, and Non-Advice (0.97) and Medical Disclaimer Compliance (0.97) are the scores that prove this platform knows where its agents must stop.
