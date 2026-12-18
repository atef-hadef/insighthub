# ENTERPRISE AI & DATA INTELLIGENCE PLATFORM — Blueprint (Draft v2)

> **Status:** Draft lel ni9ach. Ma famma 7atta star code. Kol 9arar kbir maktoub "mo9tara7" w yestanna l mowef9a mte3ek 3abr ADR.
> **Lougha:** char7 b tounsi (lettres latines), w l mots techniques b l English.
> **Decisions accepted:** ADR-001 Modular Monolith ✅

---

## 0. 9bal kol chay: kelma sari7a 3al scope

L liste mte3ek fiha akther men 50 technology. Hedha mouch mochkla, ama lazem nkounou sor7in:

- Projet kima hedha, m3a t3allom 7a9i9i, ya5ou **ta9riban 9 7atta 12 chhar** ken tekhdem **10-15 se3a fel jem3a** (hedha assumption, 9olli ken l wa9t mte3ek mokhtalef).
- **A5tar risk** mouch l technique. Howa enek twalli testanna l AI bech y9arrar fi blastek. Dhaka 3lech kol phase fiha exercices "bla AI".
- Mouch kol technology testa7a9 nafs l 3om9. N9asmouhom 3la 3 niveaux:
  - **Core (lazem tet9enha):** Python, SQL/PostgreSQL, Git, FastAPI, Docker, Testing, Pandas, scikit-learn, RAG, CI/CD, AWS basics.
  - **Working (tekhdem biha w tefhemha):** Redis, XGBoost, PyTorch, LangGraph, Terraform, React/TypeScript, Observability.
  - **Awareness (ta3ref wa9tech testa3melha):** Kubernetes, Distributed Systems l mt9adma.

🔑 **Tachbih:** kima tebni dar. L asasat (Python, SQL, Git) lazem tkoun s7i7a 100%. L décor (Kubernetes) tnajjem tzidou mba3d.

---

## 1. Product Specification

### L produit fi 3 stoura
**"InsightHub"** (esm mou9a99at): platform SaaS lel charikat sghira w moutawassta. L charika t7ot l data mte3ha (fichiers CSV/Excel, database) w l documents mte3ha (PDF, contrats, procédures). L platform ta3tiha: dashboards, tawa9o3at b Machine Learning, w AI Assistant yjeweb 3la as2ela 3al data w l documents m3a ba3dhhom.

### Mithel 7a9i9i (user story)
Charikat tawzi3 fi Sfax:
1. L modir yerfa3 fichier l mabi3at (`sales.csv`) w fichiers l clients.
2. L platform tnadhef l data w ta3mel dashboard: mabi3at bel chhar, a7sen produits.
3. L ML ytawa9a3: "chkoun mel clients bech yemchi (churn)?" w "9addech bech nbi3ou l chhar l jey?"
4. Yerfa3 l PDF mta3 conditions de vente, w yes2el l Assistant: *"3lech l mabi3at ta7et fi mars, w chnoua t9oul l contrats 3al remises?"*
5. L Agent ya9ra l SQL, ya9ra l documents (RAG), w yjeweb m3a les sources.

### L users (Personas)
| Persona | Chnoua y7eb |
|---|---|
| **Admin mta3 l charika** | yzid users, yet7akem fel permissions |
| **Analyst** | yerfa3 data, ychouf dashboards, ydarreb models |
| **Business user** | yes2el l Assistant w ychouf l nata2ej |
| **Platform admin (enti)** | yra9eb l platform lkol, l cost, l errors |

### Multi-tenant
**Multi-tenant** ma3neha: barcha charikat yesta3mlou nafs l application, ama kol charika ma tchoufch l data mta3 l okhra.
🔑 **Tachbih:** 3mara fiha barcha appartements. Nafs l bina, ama kol wa7ed 3andou mefte7 dar'ou bark.

---

## 2. Functional Requirements (chnoua ya3mel l system)

| ID | Requirement | Phase |
|---|---|---|
| FR-01 | Tasjil charika (tenant) + users + login (JWT) | 2 |
| FR-02 | Roles: admin / analyst / viewer (RBAC) | 2 |
| FR-03 | Raf3 fichiers CSV/Excel + validation | 4 |
| FR-04 | ETL: tandhif, ta7wil, takhzin fi PostgreSQL | 4 |
| FR-05 | Data quality report (nulls, duplicates, outliers) | 4 |
| FR-06 | Analytics API: KPIs, aggregations, statistics | 5 |
| FR-07 | Tadrib model ML (churn / forecast) + nata2ej evaluation | 6 |
| FR-08 | Prediction API + historique mta3 l predictions | 6 |
| FR-09 | Text classification b Deep Learning (mathalan tasnif réclamations) | 7 |
| FR-10 | Raf3 documents (PDF/DOCX) + indexing (embeddings) | 8 |
| FR-11 | Q&A 3al documents m3a citations (RAG) | 8 |
| FR-12 | AI Agent yjamma3 SQL + RAG + ML fi jweb wa7ed | 9 |
| FR-13 | Frontend: login, upload, dashboards, chat | 10 |
| FR-14 | Audit log: chkoun 3mal chnoua w wa9tech | 3 / 13 |
| FR-15 | Usage & cost tracking l kol tenant (tokens, storage) | 13 |

## 3. Non-Functional Requirements (kifech yekhdem l system)

**Non-Functional** = mouch "chnoua ya3mel", ama "9addech ykoun sri3, secure, stable".

| ID | Requirement | Target |
|---|---|---|
| NFR-01 Performance | API 3adiya | p95 < 300ms |
| NFR-02 Performance | Jweb l AI Assistant | awel token < 3s |
| NFR-03 Scalability | 3adad tenants | 100 tenant, 10 users fi nafs l wa9t l kol wa7ed |
| NFR-04 Security | 3azl l data bin tenants | 0 tasrib — test automatique |
| NFR-05 Security | Secrets | 7atta secret fi Git (scan fi CI) |
| NFR-06 Reliability | Availability | 99.5% (projet t3allom, mouch bank) |
| NFR-07 Quality | Test coverage | ≥ 80% 3al domain w l services |
| NFR-08 Cost | Facture AWS | < 50$/chhar fel dev (budget alarm) |
| NFR-09 Observability | Kol request | 3andou logs + trace id |
| NFR-10 Maintainability | Code style | ruff + mypy yet3addew fi CI |

---

## 4. System Architecture

### L 9arar l akbar: Modular Monolith (ADR-001 ✅ accepted)
- **Monolith** = application wa7da.
- **Microservices** = barcha applications sghar y7kiw m3a ba3dhhom 3abr l network.
- **Modular Monolith** = application wa7da, ama m9assma mel dakhel l modules nodhaf, kol module 3andou 7doudou.

🔑 **Tachbih:** Microservices kima 10 restaurants sghar, kol wa7ed 3andou kojina w caisse. Modular monolith kima restaurant wa7ed kbir, ama fih a9sam wadh7a (pizza, grill, pâtisserie). L team sghira (enti + AI), l restaurant l wa7ed as-hel barcha.

Nzidou **worker** wa7ed separé lel jobs tqal (ETL, training, indexing). Hedha howa l "distributed" l ma39oul.

```
                ┌──────────────┐
   Browser ───▶ │ React + TS   │
                └──────┬───────┘
                       │ HTTPS (REST + streaming)
                ┌──────▼──────────────────────────────┐
                │  FastAPI (Modular Monolith)          │
                │  ┌──────┐┌──────┐┌─────────┐┌──────┐│
                │  │ auth ││ data ││analytics││  ml  ││
                │  └──────┘└──────┘└─────────┘└──────┘│
                │  ┌──────┐┌────────┐┌─────────────┐  │
                │  │ rag  ││ agents ││observability│  │
                │  └──────┘└────────┘└─────────────┘  │
                └──┬─────────┬──────────┬─────────┬───┘
                   │         │          │         │
          ┌────────▼──┐ ┌────▼───┐ ┌────▼────┐ ┌──▼──────────┐
          │PostgreSQL │ │ Redis  │ │ S3/MinIO│ │ LLM API     │
          │+ pgvector │ │cache + │ │ files   │ │ (Claude...) │
          └────────▲──┘ │queue   │ └────▲────┘ └─────────────┘
                   │    └───┬────┘      │
                   │   ┌────▼───────────┐│
                   └───┤ Worker         ├┘
                       │ ETL/train/index│
                       └────────────────┘
```

### Clean Architecture dakhel kol module
```
module/
  domain/         ← l 9wa3ed mta3 l business (ma ya3ref 7atta framework)
  application/    ← use cases (chnoua l system ya3mel)
  infrastructure/ ← DB, S3, LLM (tafasil technique)
  api/            ← FastAPI routes
```
L 9a3da dhahbiya: **l dependencies yemchiw lel dakhel**. L `domain` ma ya3refch FastAPI wala PostgreSQL.
🔑 **Tachbih:** tabbekh (domain) ya3ref l wasfa. Ma yhemmouch l kojina b gaz wala b kahraba (infrastructure).

---

## 5. Technology Stack (mo9tara7, m3a 3lech)

| Layer | Technology mo9tara7a | 3lech | L badil | Wa9tech l badil a7sen |
|---|---|---|---|---|
| Language | Python 3.12 | l ecosystem AI/Data lkol | — | — |
| Env/packages | **uv** | sri3, lockfile wadh7 | Poetry, pip | projet 9dim yesta3mel Poetry |
| API | **FastAPI** | async, Pydantic, docs automatique | Django | t7eb admin jahez w ORM mdammaj |
| Validation | **Pydantic v2** | ythabbet fel data eli dakhla | dataclasses | ma t7tajch validation |
| ORM | **SQLAlchemy 2 + Alembic** | standard, migrations | SQLModel | projet sghir barcha |
| DB | **PostgreSQL 16** | relational + JSON + pgvector | MySQL | — |
| Vector DB | **pgvector** (ADR-004) | nafs l DB, a9al ta39id | Qdrant, Pinecone | malayin vectors |
| Cache/Queue | **Redis** | cache + queue fi outil wa7ed | RabbitMQ | routing m3a99ad lel messages |
| Background jobs | **ARQ wala Celery** (ADR-005) | jobs tqal barra l request | — | — |
| Data | Pandas, NumPy (+ Polars ba3d) | standard | Polars | data kbira barcha |
| ML | scikit-learn, XGBoost | tabular data | LightGBM | — |
| DL | PyTorch + HF Transformers | standard fel recherche w l industrie | TensorFlow | — |
| Experiment tracking | **MLflow** | registry + tracking | W&B | team tedfa3 SaaS |
| LLM | Claude API (ADR-006) | quality + tool use | OpenAI, local (Ollama) | privacy / offline |
| Agents | **LangGraph** (ADR-008) | graph wadh7, state, control | code yadawi | agent bsit barcha |
| Frontend | React + TypeScript + Vite | standard | Streamlit | demo sri3 bark |
| Containers | Docker + Compose | nafs l env fi kol blasa | — | — |
| CI/CD | GitHub Actions | mdammaj m3a GitHub | GitLab CI | — |
| Cloud | **AWS** | l akther matlouba fel marché | Azure | client yesta3mel Microsoft |
| Compute | **ECS Fargate** (ADR-009) | containers bla servers | EKS (Kubernetes) | team kbira, barcha services |
| IaC | Terraform | standard, multi-cloud | AWS CDK | t7eb tekteb l infra b Python |
| Observability | structlog + OpenTelemetry + Prometheus/Grafana (local) + CloudWatch | logs/metrics/traces | Datadog | budget mawjoud |
| Quality | ruff, mypy, pytest, pre-commit | — | — | — |

---

## 6. Database Architecture (brouillon)

Kol table fiha `tenant_id` (ella `tenants`) — hedha howa 3azl l charikat.

```
tenants(id, name, plan, created_at)
users(id, tenant_id, email, password_hash, role, created_at)
audit_logs(id, tenant_id, user_id, action, entity, entity_id, at)

datasets(id, tenant_id, name, source_type, status, row_count, schema_json, s3_key)
ingestion_jobs(id, tenant_id, dataset_id, status, error, started_at, finished_at)
data_quality_reports(id, dataset_id, report_json, created_at)
records_<domain>  ← l data ndhifa (mathalan sales_facts, customers)

ml_models(id, tenant_id, name, task, mlflow_run_id, metrics_json, status)
predictions(id, tenant_id, model_id, input_json, output_json, created_at)

documents(id, tenant_id, filename, s3_key, status, created_at)
chunks(id, tenant_id, document_id, content, embedding vector(N), metadata_json)

conversations(id, tenant_id, user_id, created_at)
messages(id, conversation_id, role, content, tool_calls_json, tokens_in, tokens_out)
usage_events(id, tenant_id, kind, quantity, cost_usd, at)
```

9rarat lel ni9ach: Row-Level Security fi PostgreSQL wala filter fel code? (ADR-003). UUID wala integer IDs?

---

## 7. Application Modules

| Module | Dawrou | Phase |
|---|---|---|
| `core` | config, logging, errors, DB session | 0-1 |
| `auth` | tenants, users, JWT, RBAC | 2 |
| `data` | upload, ETL, quality | 4 |
| `analytics` | KPIs, statistics | 5 |
| `ml` | training, registry, prediction | 6-7 |
| `rag` | documents, chunking, embeddings, retrieval | 8 |
| `agents` | LangGraph, tools, conversations | 9 |
| `observability` | metrics, tracing, usage/cost | 13 |
| `web` (frontend) | React app | 10 |
| `infra` | Docker, Terraform, CI | 0, 11, 12 |

---

## 8-10. Phases + Curriculum + Technology-to-learning mapping

Kol phase fiha: **chnoua nebniw / 3lech / chnoua tet3allem / l technologies / l docs / micro-tasks / kifech n9aymou**.

> **Molahdha mouhimma 3al micro-tasks:** na3tik tawwa l liste mta3 kol phase. L carte kemla (Objective, Files, Dependencies, Acceptance criteria, Tests) nekteb'ouha **fi bdeyet kol phase**, mouch tawwa. 3lech? Khater plan mfassal l 12 chhar ywalli 9dim ba3d chahrin. Hedha ysammiwh **just-in-time planning**. Mithel carte kemla mawjoud fi Phase 0.

### Phase 0 — Foundations: Git, Linux, Python env (2-3 jem3at)
- **Nebniw:** repo fergha ama professionnel: structure, tools, awel CI.
- **3lech:** kol chay yetbna fou9ou. Repo khayeb = projet khayeb.
- **Tet3allem:** Git (commit, branch, merge, PR), Linux terminal basics, uv, ruff, pytest, pre-commit, GitHub Actions (awel pipeline).
- **Docs:** git-scm.com/doc (Pro Git book ch.1-3), docs.astral.sh/uv, docs.astral.sh/ruff, docs.pytest.org, docs.github.com/actions
- **Micro-tasks:**
  - P0-01 GitHub repo + README + .gitignore + branch protection
  - P0-02 Python project b uv + structure `src/`
  - P0-03 ruff + mypy + pre-commit
  - P0-04 awel test + pytest
  - P0-05 awel GitHub Actions workflow (lint + test)
  - P0-06 awel PR kemel: branch → commit → PR → review → merge
  - P0-07 `PROJECT_MAP.md` + `docs/adr/` (ADR-001 deja mawjoud)

**Mithel carte kemla — P0-05:**
| | |
|---|---|
| Objective | Kol push ychaghel lint + tests automatiquement |
| Explanation | CI = "mra9eb" ythabbet fel code 9bal ma yod5ol lel `main` |
| Files | `.github/workflows/ci.yml` |
| Dependencies | P0-03, P0-04 |
| Expected result | ✅ a5dhar fi GitHub 3la kol PR |
| Acceptance criteria | (1) ydour 3al push w PR (2) yfachel ken test fachel (3) < 2 d9aye9 |
| Tests | Na3mlou PR fih test mkasser 3amdan → lazem ywalli a7mar |

- **Ta9yim:** ta3mel PR wa7dek bla AI; tfasser l far9 bin `merge` w `rebase`; tsalla7 CI mkasser.

### Phase 1 — Python Engineering + OOP + SOLID + Clean Architecture (3-4 jem3at)
- **Nebniw:** module `core` + domain mta3 `Tenant`, `User`, `Dataset` (bla DB).
- **3lech:** 9bal l frameworks, lazem tefhem kifech tnadhem l code.
- **Tet3allem:** classes, dataclasses, type hints, exceptions, SOLID, Repository pattern, Dependency Injection, Advanced Python (generators, context managers, decorators, async basics).
- **Docs:** docs.python.org/3/tutorial, docs.python.org/3/library/typing.html, docs.python.org/3/library/asyncio.html
- **Micro-tasks:** P1-01 config b pydantic-settings · P1-02 logging structuré · P1-03 domain entities · P1-04 custom exceptions · P1-05 Repository interface + implementation in-memory · P1-06 use case "create tenant" + tests
- **Ta9yim:** na3tik code fih violation mta3 SOLID, tal9aha w tfasserha.

### Phase 2 — API Engineering: FastAPI + Auth (3-4 jem3at)
- **Nebniw:** module `auth`: register tenant, login, JWT, roles.
- **Tet3allem:** HTTP, REST, status codes, Pydantic, FastAPI dependencies, JWT, password hashing, RBAC, OpenAPI.
- **Docs:** fastapi.tiangolo.com (Tutorial + Security), docs.pydantic.dev, owasp.org/www-project-top-ten
- **Micro-tasks:** P2-01 FastAPI app + health endpoint · P2-02 schemas · P2-03 register · P2-04 password hashing · P2-05 login + JWT · P2-06 dependency `get_current_user` · P2-07 RBAC · P2-08 test: tenant A ma ychoufch tenant B
- **Ta9yim:** tfasser chnoua ysir l request mel browser 7atta l response; tal9a bug sécurité m7atout 3amdan.

### Phase 3 — SQL, PostgreSQL, Redis, Docker Compose (4 jem3at)
- **Nebniw:** nbadlou l repository in-memory b PostgreSQL, migrations, cache.
- **Tet3allem:** SQL (JOIN, GROUP BY, window functions, CTE, indexes, EXPLAIN), transactions, SQLAlchemy 2, Alembic, Redis, Docker, Docker Compose.
- **Docs:** postgresql.org/docs/current/tutorial.html, docs.sqlalchemy.org/en/20/tutorial, alembic.sqlalchemy.org, redis.io/docs, docs.docker.com/get-started, docs.docker.com/compose
- **Micro-tasks:** P3-01 Dockerfile lel API · P3-02 docker-compose (api + postgres + redis) · P3-03 SQLAlchemy models · P3-04 awel Alembic migration · P3-05 SQL repository · P3-06 integration tests b DB 7a9i9iya · P3-07 Redis cache + TTL · P3-08 audit log · P3-09 **SQL katas** (10 queries wa7dek)
- **Ta9yim:** tekteb 10 SQL queries bla AI; tfasser nat'ijet `EXPLAIN`; tsalla7 container ma y9oumch.

### Phase 4 — Data Engineering: ETL Pipelines (4 jem3at)
- **Nebniw:** upload CSV → validation → cleaning → PostgreSQL, fi background worker.
- **Tet3allem:** ETL, Pandas, NumPy, data validation (Pandera), idempotency, background jobs, object storage (MinIO local = S3).
- **Docs:** pandas.pydata.org/docs/user_guide, numpy.org/doc/stable/user, pandera.readthedocs.io, arq-docs.helpmanual.io wala docs.celeryq.dev, min.io/docs
- **Micro-tasks:** P4-01 upload endpoint + S3 · P4-02 worker setup · P4-03 extract · P4-04 validate (schema) · P4-05 transform/clean · P4-06 load (bulk insert) · P4-07 data quality report · P4-08 retry + idempotency · P4-09 job status API
- **Ta9yim:** na3tik CSV "mwassakh", t9olli chnouma l machakel 9bal ma tchaghel l code.

### Phase 5 — Statistics & Analytics (2-3 jem3at)
- **Nebniw:** Analytics API: KPIs, trends, distributions, correlations.
- **Tet3allem:** descriptive stats, distributions, hypothesis testing, correlation vs causation, SQL analytics vs Pandas (wa9tech hedha w wa9tech hedhak).
- **Docs:** docs.scipy.org/doc/scipy/reference/stats.html, pandas.pydata.org/docs
- **Micro-tasks:** P5-01 KPI service · P5-02 time-series aggregation · P5-03 outlier detection · P5-04 endpoint A/B-style test · P5-05 caching lel queries tqal
- **Ta9yim:** tfasser p-value b kalamek; t9oul wa9tech l mean yekdheb.

### Phase 6 — Machine Learning + MLOps basics (4-5 jem3at)
- **Nebniw:** churn model + sales forecast, training fel worker, registry, prediction API.
- **Tet3allem:** train/test split, data leakage, feature engineering, pipelines, cross-validation, metrics (precision/recall/AUC/MAE), XGBoost, MLflow, model versioning.
- **Docs:** scikit-learn.org/stable/user_guide.html, xgboost.readthedocs.io, mlflow.org/docs/latest
- **Micro-tasks:** P6-01 baseline model · P6-02 sklearn Pipeline · P6-03 cross-validation · P6-04 XGBoost + comparaison · P6-05 MLflow tracking · P6-06 model registry · P6-07 prediction API · P6-08 data drift check bsit
- **Ta9yim:** tekhtar l metric s7i7a l churn w tbarrer; tal9a data leakage m7atout 3amdan.

### Phase 7 — Deep Learning: PyTorch + Transformers (4 jem3at)
- **Nebniw:** classifier lel réclamations (texte → catégorie). Lowel NN bsit, mba3d fine-tuning l transformer sghir.
- **Tet3allem:** tensors, autograd, training loop, overfitting, embeddings, attention (l fekra), fine-tuning, cost CPU vs GPU.
- **Docs:** pytorch.org/tutorials/beginner/basics, huggingface.co/docs/transformers
- **Micro-tasks:** P7-01 notebook tensors + autograd · P7-02 MLP mel sfer · P7-03 training loop + validation · P7-04 tokenization · P7-05 fine-tune model kima DistilBERT · P7-06 comparaison m3a TF-IDF + LogisticRegression · P7-07 serving
- **Ta9yim:** tfasser training loop star b star; t9arrar: nest7a99ou deep learning houni wala le?

### Phase 8 — LLM Engineering + RAG + Advanced RAG (5 jem3at)
- **Nebniw:** upload documents → chunks → embeddings → pgvector → Q&A m3a citations.
- **Tet3allem:** LLM APIs, prompting, tokens w l cost, embeddings, chunking, vector search, hybrid search (BM25 + vectors), reranking, **RAG evaluation**, streaming.
- **Docs:** docs.claude.com (Messages API, tool use, prompt caching), github.com/pgvector/pgvector, sbert.net
- **Micro-tasks:** P8-01 LLM client + timeouts/retries · P8-02 document parsing · P8-03 chunking · P8-04 embeddings + pgvector · P8-05 retrieval · P8-06 generation + citations · P8-07 evaluation set (30 sou2el) · P8-08 hybrid search · P8-09 reranking · P8-10 cost tracking
- **Ta9yim:** t9is bel ar9am wach l reranking 7assen wala le; tfasser 3lech l RAG yhallouss (hallucination).

### Phase 9 — AI Agents + Multi-Agent (LangGraph) (4 jem3at)
- **Nebniw:** Assistant ykhtar wa7dou: SQL tool, RAG tool, ML prediction tool.
- **Tet3allem:** tool calling, state, graphs, routing, guardrails (SQL read-only!), human-in-the-loop, multi-agent (supervisor pattern), evaluation mta3 agents.
- **Docs:** langchain-ai.github.io/langgraph, docs.claude.com (tool use)
- **Micro-tasks:** P9-01 agent bsit bla framework (bech tefhem) · P9-02 nafsou b LangGraph · P9-03 SQL tool secure · P9-04 RAG tool · P9-05 ML tool · P9-06 conversation memory · P9-07 supervisor multi-agent · P9-08 guardrails + tests
- **Ta9yim:** tersem l graph b idek 9bal l code; tal9a kifech user ynajjem ykhasser l SQL tool (prompt injection).

### Phase 10 — Frontend: React + TypeScript (3-4 jem3at)
- **Nebniw:** login, upload, dashboards, chat m3a streaming.
- **Tet3allem:** components, state, hooks, TypeScript types, API client, auth fel frontend.
- **Docs:** react.dev/learn, typescriptlang.org/docs/handbook, vite.dev/guide
- **Micro-tasks:** P10-01 setup Vite · P10-02 API client typé · P10-03 login · P10-04 page upload · P10-05 dashboard charts · P10-06 chat + streaming
- **Ta9yim:** tetba3 click fel UI 7atta l DB.

### Phase 11 — CI/CD mt9addem (2 jem3at)
- **Nebniw:** pipeline kemel: lint → tests → build image → security scan → push lel registry → deploy.
- **Tet3allem:** CI vs CD, environments, secrets fi GitHub, caching, Docker image tags, rollback.
- **Docs:** docs.github.com/actions, docs.docker.com/build
- **Micro-tasks:** P11-01 matrix tests + services (postgres) · P11-02 build + push image · P11-03 secret scan + dependency scan · P11-04 deploy job (staging) · P11-05 manual approval lel prod
- **Ta9yim:** nkassrou l pipeline 3amdan w enti tsalla7ou.

### Phase 12 — AWS + Terraform (5 jem3at)
- **Nebniw:** l platform lkol 3la AWS b l code.
- **Tet3allem:** IAM (least privilege), VPC/subnets/security groups (networking), RDS, ElastiCache, S3, ECR, ECS Fargate, ALB, CloudWatch, Secrets Manager, Terraform (state, modules, plan/apply), **cost control**.
- **Docs:** docs.aws.amazon.com (user guides mta3 IAM, VPC, ECS, RDS), developer.hashicorp.com/terraform/tutorials/aws-get-started, registry.terraform.io/providers/hashicorp/aws
- **Micro-tasks:** P12-01 AWS account + MFA + budget alarm (**awel 7aja**) · P12-02 Terraform state backend · P12-03 VPC · P12-04 RDS · P12-05 S3 + ECR · P12-06 ECS service · P12-07 ALB + HTTPS · P12-08 secrets · P12-09 CI deploy l AWS · P12-10 exercice `terraform destroy`
- **Ta9yim:** tersem l network diagram wa7dek; tfasser 3lech l DB fi private subnet.

### Phase 13 — Observability, Security, Performance, LLMOps (3-4 jem3at)
- **Tet3allem:** logs/metrics/traces, OpenTelemetry, dashboards, alerts, load testing (Locust), profiling, OWASP, rate limiting, LLM monitoring (latency, cost, quality), prompt versioning.
- **Docs:** opentelemetry.io/docs/languages/python, prometheus.io/docs, grafana.com/docs, docs.locust.io, owasp.org
- **Micro-tasks:** P13-01 tracing · P13-02 metrics · P13-03 dashboard + alerts · P13-04 load test + optimisation · P13-05 rate limiting · P13-06 security review · P13-07 dashboard LLM cost/quality
- **Ta9yim:** "l API walet bati2a" — tal9a l sabab b les traces.

### Phase 14 — Kubernetes fundamentals (2 jem3at, awareness)
- **Nebniw:** nafs l application 3la cluster local (kind).
- **Tet3allem:** Pod, Deployment, Service, ConfigMap, Secret, wa9tech K8s yest7a9 w wa9tech le.
- **Docs:** kubernetes.io/docs/tutorials/kubernetes-basics, kind.sigs.k8s.io
- **Ta9yim:** tfasser 3lech khtarna ECS mouch EKS.

**Capstone:** tekhtar feature jdida, tekteb l spec, l plan, l micro-tasks, w t9oud Claude Code bech yebniha — w ana n9ayem l 9iyada mte3ek.

---

## 11-12. Dependencies bin l phases

```
P0 ─▶ P1 ─▶ P2 ─▶ P3 ─▶ P4 ─▶ P5 ─▶ P6 ─▶ P7
                     │            │
                     │            └────────▶ P8 ─▶ P9 ─▶ P10
                     └─▶ P11 (CI ykbar m3a kol phase men P0)
P3 + P11 ─▶ P12 ─▶ P13 ─▶ P14
```
Molahdha: P7 (Deep Learning) w P8 (RAG) ynajjmou ytbaddlou fel tartib ken t7eb tousel lel LLM asra3.

---

## 13. Official documentation — tari9et l 9raya

Nt3allmek 9a3da **"3 passes"**:
1. **Pass 1 (10 d9aye9):** ta9ra les titres w l "Quickstart" bark. L hadaf: chnoua l outil hedha ya3mel?
2. **Pass 2:** ta9ra l section eli t7tajha tawwa, w tjarreb l mithel.
3. **Pass 3:** l "API Reference" — ki t7taj tafsila mo7addada.

Dima thabbet: **version** mta3 l docs = l version installée 3andek (`uv pip show fastapi`).

---

## 14. Testing Strategy

| Type | Chnoua ythabbet | Outil | Wa9tech |
|---|---|---|---|
| Unit | function/class wa7dha | pytest | kol micro-task |
| Integration | API + DB 7a9i9iya | pytest + testcontainers/compose | men P3 |
| Contract/API | l schemas ma yetkassrouch | pytest + OpenAPI | men P2 |
| Data tests | jawdet l data | Pandera | P4 |
| ML tests | metric ≥ threshold, no leakage | pytest | P6 |
| LLM/RAG evals | jawdet l ajwiba 3la eval set | script + LLM-as-judge | P8-9 |
| Security | tenant isolation, injection | pytest + bandit + gitleaks | dima |
| Load | performance | Locust | P13 |
| E2E | user journey kemel | Playwright | P10 |

9a3da: **Tests first** — l acceptance criteria ywalliw tests fechlin 9bal l code.

## 15. GitHub Workflow

- `main` m7miya: ma famma 7atta push direct.
- Kol micro-task = **branch**: `feat/P2-05-login-jwt`
- **Conventional commits:** `feat:`, `fix:`, `test:`, `docs:`, `refactor:`
- Kol branch = **PR** sghir (< 400 star), fih: chnoua, 3lech, kifech tthabbet.
- **Code review:** enti traja3 kol PR b checklist (logic, tests, security, naming) 9bal l merge.
- CI lazem ykoun a5dhar 9bal l merge.
- Releases b les tags: `v0.1.0`...

## 16-17. DevOps, Cloud & Deployment Architecture

**Environments:** `local` (Docker Compose) → `staging` (AWS, sghir, ytaffa bel lil) → `prod` (AWS).

```
Internet ─▶ Route53 ─▶ ALB (HTTPS)
                         │
            ┌────────────┴─── VPC ─────────────────────┐
            │ Public subnets: ALB, NAT                  │
            │ Private subnets:                          │
            │   ECS Fargate: api, worker, frontend      │
            │   RDS PostgreSQL (+pgvector)              │
            │   ElastiCache Redis                       │
            └───────────────────────────────────────────┘
   S3 (files) · ECR (images) · Secrets Manager · CloudWatch
   GitHub Actions ──(OIDC, no static keys)──▶ AWS
```
**Cost guardrails:** budget alarm 20$/50$, staging ytaffa, a5ghar instances, `terraform destroy` ki ma testa3melch.

---

## 18-19. Learning Assessment + Mastery Criteria

### 6 dimensions (kima talabt)
Concept · Code · Architecture · Problem-solving · Debugging · Decision-making

### L niveaux (l kol dimension)
| Level | L ma3na | Kifech nthabtouh |
|---|---|---|
| 0 | ma na3refch | — |
| 1 | sma3t biha, na3ref l ta3rif | quiz sghir |
| 2 | nefhem l code ki na9rah | tfasser l code star b star |
| 3 | nbaddel w nsalla7 bla AI | bug m7atout 3amdan + ta3dil sghir wa7dek |
| 4 | n9arrar w n3allem ghiri | tekteb ADR + tfasser l junior |

### Adawet l ta9yim
- **Teach-back:** ba3d kol micro-task, tfasserli fi 2-3 jmal.
- **Predict:** "chnoua ysir ken...?" 9bal ma nchaghlou.
- **Bug hunt:** n7ot bug 3amdan, tal9ah.
- **Solo kata:** exercice sghir kol jem3a **bla AI**.
- **ADR defense:** tdefe3 3la 9arar.
- **Phase review:** fi ekher kol phase, score 3al 6 dimensions.

### Mastery = Level 3 3al Core technologies
Task ma tet7sebch "mastered" ki l code yekhdem bark. Tet7seb ki: tfasser 3lech + tsalla7 bug wa7dek + tjeweb 3al sou2el "wa9tech ma nesta3melhech?".

### Historique
| Date | Dimension | Level | Sabab |
|---|---|---|---|
| 2026-12-17 | Decision-making | 2 | ADR-001: choix s7i7, ama l justification ma 7atetch l context (team, cost, risk) |
| 2026-12-17 | Decision-making | 2+ | ADR-002: 7att l context (developer wa7ed, architecture deja m9assma). Na9es: l contre mta3 l choix (CI, secrets fi repo public) |

---

## 20. Risk Analysis

| Risk | L i7timal | L athar | L 7al |
|---|---|---|---|
| Scope kbir barcha → ta3b w in9ita3 | 3ali | 3ali | phases sghar, kol phase ta3ti 7aja tekhdem w tnajjem twarriha (portfolio) |
| Twalli ta3temed 3al AI akther | 3ali | 3ali | solo katas, bug hunts, teach-back ijbari |
| Facture AWS | moutawasset | 3ali | budget alarm fi P12-01, staging ytaffa, destroy |
| Secret yetsarreb l GitHub | moutawasset | 3ali | gitleaks fi pre-commit w CI |
| Cost mta3 LLM API | moutawasset | moutawasset | limits, caching, models sghar fel dev |
| Docs/versions yetbadlou | moutawasset | moutawasset | nthabtou les versions, na9raw l docs mta3 l version |
| Overengineering | 3ali | moutawasset | ADR l kol technology jdida: "3lech n7tajouha tawwa?" |
| Sou3oubet l lougha fel docs | 3ali | moutawasset | na9raw m3a ba3dhna, nfasser b tounsi, glossary |

---

## ADRs eli lazem n9arrrouhom (bel tartib)

| ADR | L 9arar | Wa9tech | Status |
|---|---|---|---|
| ADR-001 | Modular Monolith vs Microservices | tawwa | ✅ Accepted |
| ADR-002 | Monorepo (backend + frontend + infra) vs barcha repos | Phase 0 | ✅ Accepted |
| ADR-003 | Tenant isolation: RLS vs application filter | Phase 2-3 | ⏳ |
| ADR-004 | Vector store: pgvector vs Qdrant | Phase 8 | ⏳ |
| ADR-005 | Background jobs: ARQ vs Celery | Phase 4 | ⏳ |
| ADR-006 | LLM provider + model selection | Phase 8 | ⏳ |
| ADR-007 | Embedding model | Phase 8 | ⏳ |
| ADR-008 | Agent framework: LangGraph vs code yadawi | Phase 9 | ⏳ |
| ADR-009 | Compute: ECS Fargate vs EKS vs EC2 | Phase 12 | ⏳ |
