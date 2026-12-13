# FastAPI Zero to Advanced

![Status](https://img.shields.io/badge/status-in%20development-orange)
![Python](https://img.shields.io/badge/python-3.10%2B-blue)
![FastAPI](https://img.shields.io/badge/framework-FastAPI-009688)
![Pydantic](https://img.shields.io/badge/validation-Pydantic%20v2-e92063)
![Type](https://img.shields.io/badge/type-educational-informational)

A structured, hands-on learning repository that takes you from your first FastAPI endpoint to production-level backend engineering.

Every topic is designed to answer four questions: **what** the concept is, **why** it exists, **how** it works internally, and **how** to use it in a real project. The goal is understanding, not memorizing syntax.

> **Project status:** This repository is under active development. Modules and projects are marked **Planned**, **In progress**, or **Complete** in the [status tables](#detailed-table-of-contents). Nothing is described as finished until it exists in the repository.

---

## Table of Contents

- [About This Repository](#about-this-repository)
- [Who This Is For](#who-this-is-for)
- [Learning Philosophy](#learning-philosophy)
- [Prerequisites](#prerequisites)
- [90-Day Learning Roadmap](#90-day-learning-roadmap)
- [Detailed Table of Contents](#detailed-table-of-contents)
- [Repository Structure](#repository-structure)
- [Documentation Standards](#documentation-standards)
- [Practical Projects](#practical-projects)
- [Technologies and Tools](#technologies-and-tools)
- [Getting Started](#getting-started)
- [Learning Progress Tracker](#learning-progress-tracker)
- [Daily Learning Workflow](#daily-learning-workflow)
- [How to Contribute](#how-to-contribute)
- [Useful Resources](#useful-resources)
- [License and Disclaimer](#license-and-disclaimer)
- [Final Note](#final-note)

---

## About This Repository

### Why this repository exists

Most FastAPI material falls into two groups: short tutorials that stop at "Hello World", and large codebases with no explanation of why they are built the way they are. This repository sits between them. It builds knowledge in order, and each step explains the reasoning behind the code.

### Why learn FastAPI

FastAPI is a modern Python web framework for building APIs. It is widely used because it combines several things that used to require separate tools:

- **Type-hint-driven development.** Standard Python type hints define request and response contracts.
- **Automatic validation.** Input parsing and validation are handled by [Pydantic](https://docs.pydantic.dev/latest/) (v2).
- **Automatic documentation.** An OpenAPI schema and interactive Swagger UI are generated from your code.
- **ASGI foundation.** FastAPI builds on [Starlette](https://www.starlette.io/), an ASGI toolkit, which supports both synchronous and asynchronous endpoints as well as WebSockets.
- **Good fit for modern backends.** It is commonly used for microservices, data and ML serving, and AI/LLM application backends.

### What makes this repository different

- **Internals are explained**, not only used: how routing matches a request, how dependencies are resolved, how validation runs, and what the event loop does.
- **Concepts connect to production.** Beginner topics such as path parameters lead directly to topics such as layered architecture, testing strategy, and deployment.
- **Mistakes are documented.** Each topic lists common errors and the reasons they happen.
- **Honest scope.** Examples are labeled as learning examples. Production readiness requires security review, testing, and operational work, and this repository teaches how to do that work instead of claiming it is already done.

### Why internal logic matters

Syntax can be looked up in seconds. What cannot be looked up is the mental model that lets you debug a blocked event loop, explain why a dependency runs once per request, or decide whether a task belongs in `BackgroundTasks` or a distributed queue. Those skills are what this repository trains.

---

## Who This Is For

| Audience | What they gain |
|---|---|
| Python beginners | A clear path into backend development with FastAPI |
| Developers moving from Flask or Django | A mapping from familiar concepts to FastAPI's approach (ASGI, dependency injection, type-driven validation) |
| Backend developers | Deeper API design, security, testing, and architecture skills |
| Interview candidates | Concept explanations and exercises for Python backend interviews |
| AI/ML and GenAI engineers | The backend foundations needed to serve models and LLM-based applications |
| Developers targeting production | Patterns for configuration, testing, containerization, and observability |

---

## Learning Philosophy

Each topic follows the same eight-step cycle:

1. **Understand the concept.** What is it?
2. **Understand why it is needed.** What problem does it solve?
3. **Understand how it works internally.** What happens between the request and the response?
4. **Implement it** using Python and FastAPI.
5. **Execute and test** the implementation.
6. **Document the results** in your own words.
7. **Practice** with exercises.
8. **Apply it** in a real-world project.

```mermaid
flowchart LR
    A[Concept] --> B[Why it is needed]
    B --> C[Internal working]
    C --> D[Implementation]
    D --> E[Run and test]
    E --> F[Document]
    F --> G[Exercises]
    G --> H[Apply in a project]
    H -.->|revisit gaps| A
```

Reading alone is not enough. Code that you have not run, broken, and fixed is not yet understood. Treat every example as something to modify and test, not just read.

---

## Prerequisites

### Recommended before starting

| Topic | What you should be comfortable with |
|---|---|
| Python fundamentals | Variables, control flow, collections, modules, exceptions |
| Functions and OOP | Functions, classes, inheritance, dunder methods |
| Type hints | `list[int]`, `dict[str, int]`, `Optional` / `X \| None`, `Annotated` |
| Virtual environments | Creating and activating a venv, installing packages with `pip` |
| HTTP fundamentals | Methods, status codes, headers, request and response bodies |
| JSON | Structure, serialization, and deserialization |
| Git and GitHub basics | Clone, commit, branch, push, pull request |

### Can be learned alongside the roadmap

| Topic | Where it is first needed |
|---|---|
| `async` / `await` fundamentals | Introduced gradually; covered in depth in Module 08 |
| Basic SQL | Needed from Module 05 (Database Integration) |

Module 00 revisits these prerequisites with a backend focus, so gaps can be filled there.

---

## 90-Day Learning Roadmap

The roadmap is designed as a 90-day plan at roughly one focused session per day. The pace is a guideline. Take longer where a topic needs it.

| Module | Topic | Estimated Period | Level |
|---|---|---|---|
| 00 | Python and Backend Prerequisites | Days 1–7 | Beginner |
| 01 | Introduction to FastAPI | Days 8–12 | Beginner |
| 02 | HTTP Methods and Routing | Days 13–18 | Beginner |
| 03 | Pydantic and Data Validation | Days 19–24 | Beginner |
| 04 | Dependency Injection | Days 25–29 | Intermediate |
| 05 | Database Integration | Days 30–38 | Intermediate |
| 06 | Authentication and Security | Days 39–46 | Intermediate |
| 07 | Advanced FastAPI Features | Days 47–52 | Intermediate |
| 08 | Asynchronous Programming and Performance | Days 53–59 | Advanced |
| 09 | Testing and Debugging | Days 60–66 | Advanced |
| 10 | Production-Ready Architecture | Days 67–74 | Advanced |
| 11 | Redis, Queues and Distributed Systems | Days 75–80 | Advanced |
| 12 | Docker, Deployment and DevOps | Days 81–85 | Advanced |
| 13 | Advanced Production Engineering | Days 86–90 | Advanced |

### Module 00: Python and Backend Prerequisites (Days 1–7)

- **Learning objectives:** Close any gaps in the Python and web fundamentals that FastAPI assumes.
- **Important concepts:** Type hints, dataclasses, virtual environments, packaging basics, how HTTP request/response works, JSON, introduction to `async`/`await`, Git workflow.
- **Practical goals:** Set up a clean project environment, write a small typed Python utility, make HTTP requests with `httpx`, and publish a first commit.

### Module 01: Introduction to FastAPI (Days 8–12)

- **Learning objectives:** Understand what FastAPI is, how it relates to Starlette and Pydantic, and how a request flows through an ASGI application.
- **Important concepts:** ASGI vs WSGI, the role of Uvicorn, the `FastAPI` application object, path operation functions, automatic OpenAPI and Swagger UI, the FastAPI CLI.
- **Practical goals:** Build and run a first API, explore `/docs` and `/redoc`, and trace a request from the server to your function.

### Module 02: HTTP Methods and Routing (Days 13–18)

- **Learning objectives:** Design clear, REST-style routes and handle input from every part of a request.
- **Important concepts:** GET, POST, PUT, PATCH, DELETE; path, query, header, cookie, and body parameters; status codes; response models; `APIRouter`; route ordering and matching.
- **Practical goals:** Build a CRUD API with in-memory storage, organized with routers and correct status codes.

### Module 03: Pydantic and Data Validation (Days 19–24)

- **Learning objectives:** Use Pydantic v2 to enforce data contracts, and understand how validation and serialization work.
- **Important concepts:** `BaseModel`, `Field`, `field_validator` and `model_validator`, `model_dump` and `model_validate`, `ConfigDict`, nested models, separating input, output, and database models, `pydantic-settings` for configuration.
- **Practical goals:** Define request and response schemas, add custom validation, and handle validation errors deliberately.

### Module 04: Dependency Injection (Days 25–29)

- **Learning objectives:** Understand how FastAPI resolves dependencies and why this keeps code reusable and testable.
- **Important concepts:** `Depends`, `Annotated` dependencies, sub-dependencies, dependencies with `yield` for resource cleanup, caching of dependencies per request, router-level and application-level dependencies.
- **Practical goals:** Build reusable dependencies for pagination, configuration, and a database session.

### Module 05: Database Integration (Days 30–38)

- **Learning objectives:** Persist data reliably and manage schema changes.
- **Important concepts:** SQL refresher, SQLAlchemy 2.0 ORM, sessions and transactions, relationships, migrations with Alembic, SQLite for learning and PostgreSQL for realistic setups, the repository pattern, N+1 queries.
- **Practical goals:** Replace in-memory storage with a real database, write migrations, and implement relationships and pagination.

### Module 06: Authentication and Security (Days 39–46)

- **Learning objectives:** Implement authentication and authorization correctly, and understand the difference between the two.
- **Important concepts:** Authentication (who are you?) vs authorization (what may you do?), password hashing with a maintained library, OAuth2 password flow and bearer tokens, JWT structure and validation, token expiry and refresh strategy, role-based access control (RBAC), CORS, secrets management through environment variables, never hard-coding secrets.
- **Practical goals:** Build a login flow, protect routes, and enforce role-based permissions.

### Module 07: Advanced FastAPI Features (Days 47–52)

- **Learning objectives:** Use the framework's extension points confidently.
- **Important concepts:** Lifespan events, middleware, custom exception handlers, `BackgroundTasks`, file uploads, WebSockets, streaming responses, custom response classes, OpenAPI customization, API versioning.
- **Practical goals:** Add middleware, handle errors consistently, and build a basic WebSocket endpoint.

### Module 08: Asynchronous Programming and Performance (Days 53–59)

- **Learning objectives:** Know when `async def` helps, when it does not, and how to avoid blocking the event loop.
- **Important concepts:** The event loop, coroutines, concurrency vs parallelism, I/O-bound vs CPU-bound work, `async def` vs `def` endpoints and the threadpool, async database drivers, `httpx.AsyncClient`, profiling and load testing.
- **Practical goals:** Reproduce a blocked event loop, fix it, and measure the difference.

> Async is not a speed switch. It improves how an application handles many concurrent I/O-bound operations. It does not make CPU-bound work faster, and a single blocking call inside an `async def` endpoint can stall every other request on that worker.

### Module 09: Testing and Debugging (Days 60–66)

- **Learning objectives:** Build a reliable test suite and debug with a method instead of guesswork.
- **Important concepts:** Unit vs integration tests, pytest fixtures, `TestClient`, `dependency_overrides`, test databases, mocking external services, coverage, linting with Ruff, structured logging, debugging techniques.
- **Practical goals:** Reach meaningful coverage on an earlier project and set up automated linting and tests.

### Module 10: Production-Ready Architecture (Days 67–74)

- **Learning objectives:** Organize a codebase so that it scales with features and team size.
- **Important concepts:** Layered architecture (routers, services, repositories, models), configuration management, error-handling strategy, logging, API design conventions, project layout for larger applications.
- **Practical goals:** Refactor a small API into a layered structure with clear boundaries.

```mermaid
flowchart TD
    Client[Client] --> Router[Router layer: HTTP and validation]
    Router --> Service[Service layer: business logic]
    Service --> Repo[Repository layer: data access]
    Repo --> DB[(Database)]
    Router -. depends on .-> Deps[Dependencies: auth, settings, sessions]
```

### Module 11: Redis, Queues and Distributed Systems (Days 75–80)

- **Learning objectives:** Move work out of the request cycle and understand the trade-offs of distributed components.
- **Important concepts:** Caching strategies with Redis, rate limiting, message queues, Celery workers and brokers, retries and idempotency, **`BackgroundTasks` vs Celery** (in-process and best-effort vs durable and distributed), eventual consistency.
- **Practical goals:** Add caching to an endpoint and process a long-running job through a queue.

### Module 12: Docker, Deployment and DevOps (Days 81–85)

- **Learning objectives:** Package and ship an application reproducibly.
- **Important concepts:** Dockerfile best practices, multi-stage builds, Docker Compose for multi-service setups, environment-based configuration, Nginx as a reverse proxy, running Uvicorn behind a proxy, CI/CD with GitHub Actions.
- **Practical goals:** Containerize an API with its database, and build a CI pipeline that runs linting and tests.

### Module 13: Advanced Production Engineering (Days 86–90)

- **Learning objectives:** Make a service observable, resilient, and maintainable.
- **Important concepts:** Metrics, tracing, and logging with Prometheus, Grafana, and OpenTelemetry; health checks; graceful shutdown; security hardening; performance tuning; integrating LLM APIs and retrieval-augmented generation (RAG) into a backend.
- **Practical goals:** Add monitoring to a service and design a backend for an AI-powered application.

---

## Detailed Table of Contents

Module directories are linked **only after they exist** in the repository. Until then, entries are marked as planned.

| Module | Directory | Status |
|---|---|---|
| 00 – Python and Backend Prerequisites | `00-prerequisites/` | Planned |
| 01 – Introduction to FastAPI | `01-introduction/` | Planned |
| 02 – HTTP Methods and Routing | `02-routing/` | Planned |
| 03 – Pydantic and Data Validation | `03-pydantic/` | Planned |
| 04 – Dependency Injection | `04-dependency-injection/` | Planned |
| 05 – Database Integration | `05-databases/` | Planned |
| 06 – Authentication and Security | `06-authentication/` | Planned |
| 07 – Advanced FastAPI Features | `07-advanced-features/` | Planned |
| 08 – Asynchronous Programming and Performance | `08-async-performance/` | Planned |
| 09 – Testing and Debugging | `09-testing/` | Planned |
| 10 – Production-Ready Architecture | `10-architecture/` | Planned |
| 11 – Redis, Queues and Distributed Systems | `11-redis-queues/` | Planned |
| 12 – Docker, Deployment and DevOps | `12-docker-deployment/` | Planned |
| 13 – Advanced Production Engineering | `13-production-engineering/` | Planned |

> **Maintainer note:** When a module is added, change its status to **In progress** or **Complete** and turn the directory name into a relative link, for example `[01-introduction/](01-introduction/)`.

---

## Repository Structure

This is the **intended** structure. Not every directory or file exists yet; see the status table above for what is available.

```text
fastapi-zero-to-advanced/
│
├── README.md
├── PROGRESS.md
├── CONTRIBUTING.md
├── LICENSE
│
├── 00-prerequisites/
├── 01-introduction/
├── 02-routing/
├── 03-pydantic/
├── 04-dependency-injection/
├── 05-databases/
├── 06-authentication/
├── 07-advanced-features/
├── 08-async-performance/
├── 09-testing/
├── 10-architecture/
├── 11-redis-queues/
├── 12-docker-deployment/
├── 13-production-engineering/
│
├── projects/
└── resources/
```

| Path | Purpose |
|---|---|
| `README.md` | Project overview, roadmap, and navigation (this file) |
| `PROGRESS.md` | Personal learning checklist for tracking completed topics |
| `CONTRIBUTING.md` | Contribution guidelines and code and documentation standards |
| `LICENSE` | The repository's license terms |
| `00-prerequisites/` … `13-production-engineering/` | One directory per module, each containing topic notes, runnable examples, and exercises |
| `projects/` | Larger, multi-topic projects that combine concepts from several modules |
| `resources/` | Cheat sheets, diagrams, interview notes, and curated reference material |

---

## Documentation Standards

Wherever applicable, every topic follows this structure:

1. **Introduction:** what the topic is and where it fits.
2. **Concept explanation:** the idea in plain language.
3. **Why the concept is needed:** the problem it solves.
4. **Internal working:** what happens under the hood.
5. **Important technical details:** limits, defaults, and edge cases.
6. **Code implementation:** complete, runnable examples.
7. **Line-by-line code explanation:** what each part does and why.
8. **Expected output:** what you should see when it runs.
9. **Real-world use cases:** where the concept appears in production systems.
10. **Common mistakes:** frequent errors and their causes.
11. **Best practices:** recommended patterns.
12. **Exercises:** practice tasks of increasing difficulty.
13. **References:** official documentation and further reading.

Code examples use current FastAPI conventions and Pydantic v2 APIs. Where an older pattern is explained for context (for example, when reading legacy code), it is labeled as such and is not presented as a recommendation.

---

## Practical Projects

All projects are **Planned**. Each will be linked from this table once it exists in `projects/`.

| # | Project | Difficulty | Technologies | Learning outcomes | Status |
|---|---|---|---|---|---|
| 1 | Student Management API | Beginner | FastAPI, Pydantic, SQLite, SQLAlchemy | CRUD design, schemas, routing, basic persistence | Planned |
| 2 | Employee Management API | Beginner–Intermediate | FastAPI, SQLAlchemy, Alembic, PostgreSQL | Relationships, migrations, pagination, filtering | Planned |
| 3 | JWT Authentication Service | Intermediate | FastAPI, OAuth2, JWT, RBAC, password hashing | Login flow, token handling, role-based authorization | Planned |
| 4 | Real-Time Chat API | Intermediate | FastAPI, WebSockets, Redis | Connection management, pub/sub, real-time messaging | Planned |
| 5 | API Testing Framework | Intermediate | pytest, HTTPX, coverage tools | Fixtures, dependency overrides, test isolation, CI | Planned |
| 6 | Asynchronous Job Processing API | Advanced | FastAPI, Redis, Celery | Queues, retries, job status tracking, idempotency | Planned |
| 7 | Dockerized Backend Application | Advanced | Docker, Docker Compose, Nginx, GitHub Actions | Containerization, reverse proxy, CI/CD pipelines | Planned |
| 8 | Enterprise AI Backend with RAG | Advanced | FastAPI, LLM APIs, vector database, PostgreSQL | Retrieval pipelines, streaming responses, AI backend design | Planned |

---

## Technologies and Tools

Technologies are split into **core** (used throughout the main roadmap) and **optional advanced** (introduced in later modules or in specific projects).

### Backend

| Technology | Role | Category |
|---|---|---|
| Python | Language | Core |
| FastAPI | Web framework | Core |
| Starlette | ASGI toolkit that FastAPI builds on | Core |
| Pydantic | Data validation and serialization | Core |
| Uvicorn | ASGI server | Core |

### Database

| Technology | Role | Category |
|---|---|---|
| SQLite | Simple local database for learning | Core |
| PostgreSQL | Production-grade relational database | Core |
| SQLAlchemy | ORM and SQL toolkit | Core |
| Alembic | Database migrations | Core |

### Authentication and Security

| Technology | Role | Category |
|---|---|---|
| JWT | Signed tokens for stateless authentication | Core |
| OAuth2 | Authorization framework (password and bearer flows) | Core |
| RBAC | Role-based access control | Core |

### Async and Background Processing

| Technology | Role | Category |
|---|---|---|
| asyncio | Python's asynchronous runtime | Core |
| HTTPX | Sync and async HTTP client | Core |
| Redis | Cache, broker, and pub/sub | Optional advanced |
| Celery | Distributed task queue | Optional advanced |

### Testing and Quality

| Technology | Role | Category |
|---|---|---|
| pytest | Test framework | Core |
| HTTPX | Client used for API and async testing | Core |
| Ruff | Linting and formatting | Core |
| Coverage tools | Test coverage measurement | Core |

### DevOps

| Technology | Role | Category |
|---|---|---|
| Git and GitHub | Version control and collaboration | Core |
| Docker | Containerization | Core |
| Docker Compose | Multi-container local environments | Core |
| Nginx | Reverse proxy | Optional advanced |
| GitHub Actions | CI/CD | Optional advanced |

### Monitoring

| Technology | Role | Category |
|---|---|---|
| Prometheus | Metrics collection | Optional advanced |
| Grafana | Dashboards and visualization | Optional advanced |
| OpenTelemetry | Tracing and telemetry standard | Optional advanced |

### AI Integration

| Technology | Role | Category |
|---|---|---|
| LLM APIs | Language model access from backend services | Optional advanced |
| RAG | Retrieval-augmented generation pattern | Optional advanced |
| Vector databases | Similarity search for embeddings | Optional advanced |

---

## Getting Started

> Each module may have its own dependencies. Always check for a `requirements.txt` or `pyproject.toml` inside the module or project directory you are working in.

### 1. Clone the repository

Replace the placeholder with the actual repository URL.

```bash
git clone https://github.com/<your-username>/fastapi-zero-to-advanced.git
cd fastapi-zero-to-advanced
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

**Windows (Command Prompt):**

```bat
.venv\Scripts\activate.bat
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

If the module or project you are working on contains a `requirements.txt`:

```bash
pip install -r requirements.txt
```

If it contains a `pyproject.toml`, follow the installation instructions in that directory's README. For a minimal FastAPI setup, which includes the FastAPI CLI and Uvicorn, you can install:

```bash
pip install "fastapi[standard]"
```

### 5. Run an example

From inside the directory of an example that contains a `main.py` exposing an `app` object:

```bash
fastapi dev main.py
```

Alternatively, run it directly with Uvicorn:

```bash
uvicorn main:app --reload
```

The `--reload` option and `fastapi dev` are intended for development only.

### 6. Open Swagger UI

With the server running on the default address:

| Interface | URL |
|---|---|
| Swagger UI | http://127.0.0.1:8000/docs |
| ReDoc | http://127.0.0.1:8000/redoc |
| OpenAPI schema | http://127.0.0.1:8000/openapi.json |

---

## Learning Progress Tracker

Use `PROGRESS.md` to track your own progress through the roadmap. Copy the file, tick items as you complete them, and commit the changes to keep a visible history of your learning.

Example:

```markdown
## Module 01: Introduction to FastAPI

- [x] What is FastAPI, and how does it relate to Starlette and Pydantic
- [x] ASGI vs WSGI
- [x] First application and Swagger UI
- [ ] Request lifecycle walkthrough
- [ ] Module 01 exercises
```

---

## Daily Learning Workflow

A consistent routine matters more than long, irregular sessions.

```mermaid
flowchart LR
    A[Study one concept] --> B[Read the documentation]
    B --> C[Implement the code]
    C --> D[Test the code]
    D --> E[Understand the internal logic]
    E --> F[Write documentation]
    F --> G[Solve exercises]
    G --> H[Commit and push]
```

1. **Study one concept.** Keep the scope small enough to finish in one session.
2. **Read the documentation.** Start with the official docs listed in [Useful Resources](#useful-resources).
3. **Implement the code.** Type it yourself instead of copying.
4. **Test the code.** Run it, send requests, and try invalid input.
5. **Understand the internal logic.** Be able to explain what happens at each step.
6. **Write documentation.** Summarize the concept in your own words.
7. **Solve exercises.** Apply the idea in a slightly different context.
8. **Commit and push to GitHub.** Use clear, descriptive commit messages.

---

## How to Contribute

Contributions are welcome, including from people who are new to open source. Corrections, clearer explanations, and additional exercises are all valuable.

1. **Fork** the repository.
2. **Create a branch** with a descriptive name:

   ```bash
   git checkout -b docs/clarify-dependency-injection
   ```

3. **Make your changes**, following the standards below.
4. **Commit** with a clear message and **push** your branch.
5. **Open a pull request** describing what changed and why.

**Reporting issues:** Open a GitHub issue for incorrect explanations, broken examples, outdated information, or unclear sections. Include the file path, what you expected, and what you observed.

**Documentation improvements:** Fixes to typos, structure, and explanations are welcome, and are a good starting point for first-time contributors.

**Code quality expectations:**

- Code runs as documented, on a supported Python version.
- Examples use current FastAPI and Pydantic v2 APIs.
- Code is formatted and linted with Ruff.
- Type hints are used consistently.
- No secrets, credentials, or personal data are committed.
- Explanations are accurate and avoid unsupported performance or security claims.

Detailed guidelines will be provided in `CONTRIBUTING.md` (planned).

---

## Useful Resources

| Resource | Link |
|---|---|
| FastAPI | https://fastapi.tiangolo.com/ |
| Python | https://docs.python.org/3/ |
| Pydantic | https://docs.pydantic.dev/latest/ |
| SQLAlchemy | https://docs.sqlalchemy.org/en/20/ |
| Alembic | https://alembic.sqlalchemy.org/en/latest/ |
| pytest | https://docs.pytest.org/en/stable/ |
| Redis | https://redis.io/docs/latest/ |
| Docker | https://docs.docker.com/ |
| GitHub Actions | https://docs.github.com/en/actions |

---

## License and Disclaimer

### License

License terms are defined in the repository's `LICENSE` file. Refer to that file for the authoritative terms. This README does not state which license applies.

### Disclaimer

This is an **educational project**. The examples are written to teach concepts and are intentionally simplified in places. Before using any code in a production system, review it, adapt it to your requirements, and subject it to proper security review, testing, and operational checks. In particular, never store secrets such as keys, passwords, or tokens in source code; use environment variables or a dedicated secrets manager.

---

## Final Note

Backend engineering is learned by building, breaking, and fixing real systems. Work through the modules in order, run every example, question why each piece exists, and build the projects. If you find a mistake or a way to explain something better, please contribute it.
