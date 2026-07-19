<div align="center">

# FastAPI Complete Production Handbook

## Zero-to-Mastery Guide for Designing, Building, Testing, Securing, and Operating Production APIs

**For backend developers, software engineers, AI engineers, technical leads, and students**

**Edition:** 2026 Engineering Edition  
**Technical baseline:** Python 3.11+, FastAPI with Pydantic v2-era APIs, SQLAlchemy 2.x, ASGI deployment

---

A practical engineering reference for building FastAPI systems that remain understandable, secure, observable, testable, and scalable after the first demo becomes a production service.

</div>

---

> **Scope note**  
> This handbook teaches FastAPI as an application platform, not merely as a routing library. It covers HTTP design, validation, dependency injection, architecture, databases, security, testing, containers, CI/CD, observability, scaling, reliability, and enterprise patterns.

> **Version note**  
> The ecosystem evolves. Prefer stable releases, pin dependencies, review changelogs before upgrades, and validate every production change in a staging environment.

---

# Table of Contents

- [How to Use This Handbook](#how-to-use-this-handbook)
- [Part I — Orientation and Fundamentals](#part-i--orientation-and-fundamentals)
  - [1. FastAPI in the Modern Python Stack](#1-fastapi-in-the-modern-python-stack)
  - [2. Development Environment and Toolchain](#2-development-environment-and-toolchain)
  - [3. HTTP, ASGI, and the Request Lifecycle](#3-http-asgi-and-the-request-lifecycle)
  - [4. Your First Structured FastAPI Application](#4-your-first-structured-fastapi-application)
  - [5. Request Inputs and Validation](#5-request-inputs-and-validation)
  - [6. Response Models, Serialization, and Errors](#6-response-models-serialization-and-errors)
  - [7. Dependency Injection](#7-dependency-injection)
  - [8. Concurrency: `async`, Threads, and Processes](#8-concurrency-async-threads-and-processes)
- [Part II — Core FastAPI Engineering](#part-ii--core-fastapi-engineering)
  - [9. Routers, Middleware, and Application Composition](#9-routers-middleware-and-application-composition)
  - [10. Lifespan, Resource Management, and Background Work](#10-lifespan-resource-management-and-background-work)
  - [11. Authentication and Authorization](#11-authentication-and-authorization)
  - [12. Relational Databases with SQLAlchemy 2.x](#12-relational-databases-with-sqlalchemy-2x)
  - [13. API Design, Versioning, Pagination, and Idempotency](#13-api-design-versioning-pagination-and-idempotency)
  - [14. Files, Streaming, WebSockets, and Server-Sent Events](#14-files-streaming-websockets-and-server-sent-events)
- [Part III — Professional Engineering Practices](#part-iii--professional-engineering-practices)
  - [15. Production Project Architecture](#15-production-project-architecture)
  - [16. Configuration and Secrets Management](#16-configuration-and-secrets-management)
  - [17. Error Strategy and API Problem Details](#17-error-strategy-and-api-problem-details)
  - [18. Logging, Metrics, Tracing, and Auditability](#18-logging-metrics-tracing-and-auditability)
  - [19. Testing Strategy](#19-testing-strategy)
  - [20. Code Quality, Typing, and Engineering Workflow](#20-code-quality-typing-and-engineering-workflow)
  - [21. Performance Engineering](#21-performance-engineering)
- [Part IV — Production Engineering](#part-iv--production-engineering)
  - [22. Containerization with Docker](#22-containerization-with-docker)
  - [23. Deployment Architecture](#23-deployment-architecture)
  - [24. CI/CD and Release Engineering](#24-cicd-and-release-engineering)
  - [25. Scaling and Kubernetes Patterns](#25-scaling-and-kubernetes-patterns)
  - [26. Reliability, Backups, and Disaster Recovery](#26-reliability-backups-and-disaster-recovery)
  - [27. Production Security](#27-production-security)
  - [28. Troubleshooting Runbook](#28-troubleshooting-runbook)
- [Part V — Advanced and Enterprise Topics](#part-v--advanced-and-enterprise-topics)
  - [29. FastAPI Internals and Extension Points](#29-fastapi-internals-and-extension-points)
  - [30. Caching, Queues, and Event-Driven Systems](#30-caching-queues-and-event-driven-systems)
  - [31. Multi-Tenancy and Enterprise Boundaries](#31-multi-tenancy-and-enterprise-boundaries)
  - [32. Large-Scale System Design Trade-offs](#32-large-scale-system-design-trade-offs)
- [Part VI — Real-World Reference Architecture](#part-vi--real-world-reference-architecture)
  - [33. Project: Production Order Management API](#33-project-production-order-management-api)
- [Part VII — Career and Daily Reference](#part-vii--career-and-daily-reference)
  - [34. Interview Preparation](#34-interview-preparation)
  - [35. FastAPI Cheat Sheets](#35-fastapi-cheat-sheets)
  - [36. Learning Roadmap](#36-learning-roadmap)
- [Appendices](#appendices)
  - [Appendix A — Reference `pyproject.toml`](#appendix-a--reference-pyprojecttoml)
  - [Appendix B — Reference Docker Assets](#appendix-b--reference-docker-assets)
  - [Appendix C — Reference CI Pipeline](#appendix-c--reference-ci-pipeline)
  - [Appendix D — Engineering Review Checklists](#appendix-d--engineering-review-checklists)
  - [Appendix E — Official Documentation References](#appendix-e--official-documentation-references)

---

# How to Use This Handbook

This book supports three reading modes:

| Reader | Recommended path | Outcome |
|---|---|---|
| Beginner | Parts I → II → selected chapters in III | Build correct APIs with a solid mental model |
| Intermediate engineer | Parts II → III → IV | Apply professional architecture and production practices |
| Senior/lead engineer | Parts III → VI, then use Part VII as reference | Make system-level trade-offs and review production designs |

Each chapter uses four recurring callouts:

> 💡 **Pro Tip:** A technique that improves engineering quality or developer effectiveness.

> ⚠️ **Common Mistake:** A failure mode that appears frequently in real projects.

> 🚀 **Production Note:** Operational implications beyond local development.

> 📌 **Remember:** A compact principle worth retaining.

---

# Part I — Orientation and Fundamentals

# 1. FastAPI in the Modern Python Stack

## 1.1 What is FastAPI?

FastAPI is an ASGI web framework for building HTTP APIs in Python using standard type annotations. It combines:

- **Starlette** for the web and ASGI layer.
- **Pydantic** for validation, parsing, serialization, and JSON Schema.
- **OpenAPI** for machine-readable API contracts and interactive documentation.
- **Python typing** for editor assistance and static analysis.
- **Dependency injection** for request-scoped composition.

A minimal application is small:

```python
from fastapi import FastAPI

app = FastAPI()


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

But production FastAPI is not “just decorators.” A service also needs configuration, data access, authentication, telemetry, tests, deployment automation, failure handling, and operational ownership.

## 1.2 Why does FastAPI exist?

Traditional Python web development often required separate solutions for request parsing, schema validation, API documentation, and serialization. FastAPI unifies these concerns around type declarations.

Consider this signature:

```python
from typing import Annotated

from fastapi import Query


async def list_products(
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
) -> list[dict[str, object]]:
    ...
```

The declaration simultaneously provides:

1. Runtime validation.
2. Editor and type-checker information.
3. OpenAPI schema metadata.
4. Interactive documentation behavior.
5. A clear contract for maintainers.

This “one declaration, multiple outputs” design is a major reason FastAPI is productive.

## 1.3 Where is it used?

FastAPI is a strong fit for:

- REST and JSON APIs.
- Internal microservices.
- AI/ML inference gateways.
- Data platform services.
- Backend-for-frontend services.
- Authentication and integration services.
- Webhooks and event ingestion.
- Real-time systems using WebSockets or server-sent events.
- Control-plane APIs for infrastructure and automation.

It is less suitable when the main requirement is a full server-rendered content management platform with an integrated ORM, admin panel, and batteries-included conventions. Framework selection should follow product constraints, not fashion.

## 1.4 Career relevance

FastAPI knowledge signals more than framework syntax when paired with:

- HTTP semantics.
- Asynchronous programming.
- Data modeling.
- SQL and transactions.
- Distributed systems.
- Security engineering.
- Observability.
- Containers and cloud platforms.
- Automated testing.

A senior FastAPI engineer is expected to explain why an API behaves correctly under concurrency, retries, partial failure, and deployment—not merely how to register a route.

## 1.5 The production stack

A typical production request travels through several layers:

```text
Client
  │ HTTPS
  ▼
CDN / WAF / Load Balancer
  │
  ▼
Ingress / Reverse Proxy
  │ ASGI request
  ▼
Uvicorn worker process
  │
  ▼
FastAPI middleware
  │
  ▼
Router → dependencies → endpoint
  │
  ├── Database
  ├── Cache
  ├── Message broker
  └── External services
  │
  ▼
Pydantic response serialization
  │
  ▼
HTTP response + logs + metrics + traces
```

> 📌 **Remember:** FastAPI is one component in a production system. Most reliability failures occur at component boundaries.

---

# 2. Development Environment and Toolchain

## 2.1 Supported baseline

For new services, use a currently supported Python release. This handbook assumes Python 3.11 or newer, allowing modern syntax such as:

```python
str | None
list[str]
dict[str, int]
```

Choose a package workflow your organization can operate consistently. Common options include `uv`, `pip` with lock tooling, Poetry, or PDM. The key requirements are:

- Reproducible dependency resolution.
- A committed lock file.
- Separate runtime and development dependencies.
- Automated vulnerability and update review.
- No unbounded production dependency ranges.

## 2.2 Create the project

Example using `uv`:

```bash
uv init fastapi-handbook-api
cd fastapi-handbook-api
uv add "fastapi[standard]" pydantic-settings
uv add --dev pytest pytest-asyncio httpx ruff mypy
```

Equivalent virtual-environment workflow:

```bash
python -m venv .venv
source .venv/bin/activate       # Linux/macOS
# .venv\Scripts\activate        # Windows PowerShell
python -m pip install --upgrade pip
pip install "fastapi[standard]" pydantic-settings
```

## 2.3 Recommended tool categories

| Concern | Typical tools | Purpose |
|---|---|---|
| Web framework | FastAPI | Routing, validation integration, OpenAPI |
| ASGI server | Uvicorn | Runs the ASGI application |
| Validation | Pydantic | Typed input/output models |
| Settings | pydantic-settings | Environment-driven configuration |
| Database | SQLAlchemy + Alembic | ORM/data access and migrations |
| Testing | pytest + HTTPX | Unit, integration, and API tests |
| Lint/format | Ruff | Fast formatting and linting |
| Type checking | mypy or Pyright | Static contract checking |
| Security scanning | pip-audit, Dependabot/Renovate, container scanner | Dependency and image risk detection |
| Observability | OpenTelemetry, Prometheus client, structured logging | Metrics, traces, logs |

## 2.4 Run locally

Development mode:

```bash
fastapi dev app/main.py
```

Direct Uvicorn command:

```bash
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Production command inside a container or process supervisor:

```bash
fastapi run app/main.py --host 0.0.0.0 --port 8000
```

Do not use auto-reload in production. Reload mode monitors files, spawns subprocesses, and is designed for development.

## 2.5 A minimal project layout

```text
fastapi-handbook-api/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── api.py
│   ├── schemas.py
│   └── settings.py
├── tests/
│   └── test_health.py
├── pyproject.toml
├── README.md
└── .env.example
```

`app/main.py`:

```python
from fastapi import FastAPI

from app.api import router


def create_app() -> FastAPI:
    app = FastAPI(title="Handbook API", version="1.0.0")
    app.include_router(router)
    return app


app = create_app()
```

`app/api.py`:

```python
from fastapi import APIRouter

router = APIRouter()


@router.get("/health", tags=["operations"])
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

## 2.6 Environment hygiene

Commit:

- `.env.example` containing safe placeholder values.
- Lock files.
- Migration scripts.
- Tool configuration.

Never commit:

- `.env` with real credentials.
- Private keys.
- Cloud service-account files.
- Local database dumps with user data.
- IDE-specific secrets.

> 💡 **Pro Tip:** Make the correct development workflow one command, such as `make dev`, `just dev`, or `task dev`. Consistency removes onboarding friction.

> ⚠️ **Common Mistake:** Allowing every engineer to use a different Python and dependency version. “It works on my machine” is usually a reproducibility defect.

---

# 3. HTTP, ASGI, and the Request Lifecycle

## 3.1 HTTP is the real interface

FastAPI is an HTTP framework. Framework knowledge cannot replace HTTP knowledge.

An HTTP request contains:

- Method: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, and others.
- URL and path.
- Query string.
- Headers.
- Optional body.
- Connection and protocol metadata.

An HTTP response contains:

- Status code.
- Headers.
- Optional body.

Correct API design uses HTTP semantics intentionally.

| Method | Typical meaning | Idempotent by specification? | Common success code |
|---|---|---:|---:|
| GET | Read a representation | Yes | 200 |
| POST | Create or execute an action | No, unless designed | 201 / 202 / 200 |
| PUT | Replace resource state | Yes | 200 / 204 |
| PATCH | Partially update | Depends on operation | 200 / 204 |
| DELETE | Remove resource | Yes in intended effect | 204 / 200 |

Idempotent means repeating the same request has the same intended effect, not necessarily that the response bytes are identical.

## 3.2 WSGI versus ASGI

WSGI was designed for synchronous request/response applications. ASGI supports asynchronous execution and protocols beyond basic HTTP, including WebSockets and lifespan events.

Conceptually, an ASGI application is an async callable:

```python
async def app(scope, receive, send):
    ...
```

- `scope` describes the connection.
- `receive` obtains events from the server.
- `send` emits response events.

FastAPI builds on Starlette, which implements the ASGI application behavior. Uvicorn is an ASGI server that accepts network traffic and invokes the application.

## 3.3 Request lifecycle

Simplified lifecycle:

```text
Socket accepted
    ↓
Proxy headers interpreted
    ↓
ASGI scope created
    ↓
Middleware enters (outer → inner)
    ↓
Route matching
    ↓
Dependency graph resolved
    ↓
Request data parsed and validated
    ↓
Endpoint executed
    ↓
Response model validates/serializes output
    ↓
Middleware exits (inner → outer)
    ↓
ASGI response events sent
```

This ordering matters. Authentication middleware, correlation IDs, exception handlers, database sessions, and logging all depend on lifecycle placement.

## 3.4 Status-code discipline

Use status codes as part of the API contract:

- `200 OK`: successful read or action with a response body.
- `201 Created`: resource created; ideally include a `Location` header.
- `202 Accepted`: work accepted but not yet completed.
- `204 No Content`: successful response without a body.
- `400 Bad Request`: malformed or semantically invalid request not covered by a more specific code.
- `401 Unauthorized`: authentication required or failed.
- `403 Forbidden`: authenticated principal lacks permission.
- `404 Not Found`: resource does not exist or is intentionally concealed.
- `409 Conflict`: state conflict, duplicate, or failed concurrency condition.
- `412 Precondition Failed`: conditional request failed.
- `422 Unprocessable Content`: syntactically valid but validation failed; FastAPI uses this for request validation by default.
- `429 Too Many Requests`: rate limit exceeded.
- `500 Internal Server Error`: unexpected server defect.
- `503 Service Unavailable`: temporarily unavailable or unready dependency.

## 3.5 Headers that matter in production

- `Authorization`: bearer tokens or other credentials.
- `Content-Type`: media type of the request body.
- `Accept`: desired response representation.
- `Cache-Control`: caching rules.
- `ETag` / `If-Match`: optimistic concurrency and conditional requests.
- `Idempotency-Key`: deduplicate retried write requests.
- `X-Request-ID` or `traceparent`: request correlation.
- `Retry-After`: rate-limit or temporary-unavailability guidance.
- `Forwarded` / `X-Forwarded-*`: original client/protocol information from trusted proxies.

> 🚀 **Production Note:** Never trust forwarded headers from arbitrary clients. Configure trusted proxy boundaries so attackers cannot spoof client IP or HTTPS state.

## 3.6 API contract thinking

An endpoint contract includes more than a URL:

```text
method + path
request headers
request schema
authentication requirements
authorization rule
success status and schema
error statuses and schemas
idempotency behavior
rate-limit behavior
side effects
observability expectations
```

> 📌 **Remember:** Your client integrates with HTTP behavior, not with your Python function.

---

# 4. Your First Structured FastAPI Application

## Topic: Application factory

### What is it?

An application factory is a function that creates and configures a `FastAPI` instance.

### Why does it matter?

It improves testability, enables environment-specific configuration, and prevents uncontrolled module-level side effects.

### How it works

The module exposes both a factory and a conventional `app` object for the ASGI server.

### Example

```python
from fastapi import FastAPI


def create_app() -> FastAPI:
    app = FastAPI(
        title="Inventory API",
        version="1.0.0",
        docs_url="/docs",
        redoc_url="/redoc",
    )

    @app.get("/health")
    async def health() -> dict[str, str]:
        return {"status": "ok"}

    return app


app = create_app()
```

### Best practices

- Keep expensive resource creation in lifespan, not import time.
- Register routers, handlers, and middleware in explicit functions.
- Make configuration injection possible in tests.
- Keep `main.py` as composition code, not business logic.

### Common mistakes

- Opening database connections during module import.
- Starting threads during import.
- Putting all routes in `main.py`.
- Reading mutable global state from multiple workers.

## Topic: Path operations

### What is it?

A path operation connects an HTTP method and path to a Python callable.

### Example

```python
from uuid import UUID

from fastapi import FastAPI, status
from pydantic import BaseModel, Field

app = FastAPI()


class ProductCreate(BaseModel):
    name: str = Field(min_length=1, max_length=120)
    price_cents: int = Field(gt=0)


class ProductRead(BaseModel):
    id: UUID
    name: str
    price_cents: int


@app.post(
    "/products",
    response_model=ProductRead,
    status_code=status.HTTP_201_CREATED,
)
async def create_product(payload: ProductCreate) -> ProductRead:
    return ProductRead(
        id=UUID("5ce2f56f-0664-4de5-8fbb-a56bcf36b764"),
        **payload.model_dump(),
    )
```

### How route matching works

Routes are evaluated according to the router’s registered path structure. Static routes should not be accidentally shadowed by dynamic routes.

```python
@app.get("/users/me")
async def read_current_user(): ...


@app.get("/users/{user_id}")
async def read_user(user_id: str): ...
```

Registering semantically specific paths clearly avoids confusion.

## Topic: OpenAPI documentation

FastAPI derives OpenAPI operations from route declarations and Pydantic schemas.

Useful metadata:

```python
@app.get(
    "/products/{product_id}",
    response_model=ProductRead,
    summary="Get a product",
    description="Returns the active product visible to the authenticated tenant.",
    tags=["products"],
    responses={404: {"description": "Product not found"}},
)
async def get_product(product_id: UUID) -> ProductRead:
    ...
```

Treat generated documentation as a deliverable:

- Add examples.
- Document errors.
- Use meaningful operation IDs when generating clients.
- Avoid exposing internal endpoints in public schemas.
- Validate the OpenAPI document in CI.

> ⚠️ **Common Mistake:** Assuming generated documentation is automatically good documentation. The schema is only as clear as the names, descriptions, examples, and error models you provide.

---

# 5. Request Inputs and Validation

## 5.1 Path parameters

### What are they?

Values embedded in the URL path, normally identifying a resource.

```python
from uuid import UUID

from fastapi import FastAPI

app = FastAPI()


@app.get("/orders/{order_id}")
async def get_order(order_id: UUID) -> dict[str, str]:
    return {"order_id": str(order_id)}
```

FastAPI converts the string path segment to a `UUID` or returns a validation error.

### Best practices

- Use stable identifiers.
- Validate identifier types.
- Avoid exposing sequential identifiers when enumeration creates risk.
- Keep paths noun-oriented: `/orders/{id}` rather than `/getOrder/{id}`.

## 5.2 Query parameters

Query parameters control filtering, sorting, pagination, or optional behavior.

```python
from typing import Annotated, Literal

from fastapi import Query


@app.get("/orders")
async def list_orders(
    status: Literal["pending", "paid", "shipped"] | None = None,
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    cursor: str | None = None,
) -> dict[str, object]:
    return {"status": status, "limit": limit, "cursor": cursor}
```

### Common mistakes

- Allowing unbounded page sizes.
- Accepting arbitrary sort fields and creating SQL injection risks through string interpolation.
- Using query parameters for secrets.
- Encoding complex commands into a `GET` request.

## 5.3 Headers and cookies

```python
from typing import Annotated

from fastapi import Header


@app.get("/context")
async def read_context(
    request_id: Annotated[str | None, Header(alias="X-Request-ID")] = None,
    user_agent: Annotated[str | None, Header()] = None,
) -> dict[str, str | None]:
    return {"request_id": request_id, "user_agent": user_agent}
```

Cookies are appropriate for browser session patterns but require careful CSRF controls. Bearer tokens in headers are common for APIs, but storage and browser threat models must be considered.

## 5.4 Request bodies with Pydantic

### What is it?

A Pydantic model declares the expected JSON structure and constraints.

```python
from decimal import Decimal
from typing import Annotated

from pydantic import BaseModel, Field, StringConstraints, model_validator

Sku = Annotated[
    str,
    StringConstraints(strip_whitespace=True, min_length=3, max_length=40),
]


class LineItemCreate(BaseModel):
    sku: Sku
    quantity: int = Field(ge=1, le=10_000)
    unit_price: Decimal = Field(gt=0, decimal_places=2)


class OrderCreate(BaseModel):
    customer_id: str
    items: list[LineItemCreate] = Field(min_length=1, max_length=100)

    @model_validator(mode="after")
    def validate_total_quantity(self) -> "OrderCreate":
        total = sum(item.quantity for item in self.items)
        if total > 20_000:
            raise ValueError("total quantity exceeds order limit")
        return self
```

### How it works internally

Pydantic compiles a validation schema from type annotations and field metadata. Input data is parsed into a model whose output fields satisfy the declared types and constraints. Default behavior may coerce compatible inputs; strict types can be used when coercion is undesirable.

### When to use strict validation

Use stricter behavior for values where coercion can hide errors:

```python
from pydantic import BaseModel, ConfigDict, StrictBool


class FeatureFlagUpdate(BaseModel):
    model_config = ConfigDict(extra="forbid")

    enabled: StrictBool
```

`extra="forbid"` rejects undeclared keys, which is valuable for write models because misspelled fields otherwise may be silently ignored.

## 5.5 Input, domain, and output models

Do not force one model to represent every layer.

```python
class UserCreate(BaseModel):
    email: str
    password: str


class UserRecord(BaseModel):
    id: str
    email: str
    password_hash: str


class UserRead(BaseModel):
    id: str
    email: str
```

Reasons to separate models:

- Prevent secret leakage.
- Express different required fields.
- Decouple database representation from public API.
- Support computed output fields.
- Allow API evolution without rewriting persistence objects.

## 5.6 Partial updates

A PATCH model uses optional fields, then distinguishes “not provided” from “provided as null.”

```python
from pydantic import BaseModel, ConfigDict


class ProductPatch(BaseModel):
    model_config = ConfigDict(extra="forbid")

    name: str | None = None
    description: str | None = None


async def apply_patch(payload: ProductPatch) -> dict[str, object]:
    changes = payload.model_dump(exclude_unset=True)
    return changes
```

`exclude_unset=True` is essential. Without it, every omitted field may appear as `None`, unintentionally clearing data.

## 5.7 Validation boundaries

Validate at every trust boundary:

```text
Untrusted HTTP input
        ↓ Pydantic request model
Application command
        ↓ domain invariants
Persistence adapter
        ↓ database constraints
External API response
        ↓ external-response model
Public HTTP response
        ↓ response model
```

Database constraints remain necessary. Application validation cannot prevent race conditions or writes from other applications.

> 💡 **Pro Tip:** Use Pydantic for transport contracts, domain code for business invariants, and the database for durable integrity.

> ⚠️ **Common Mistake:** Treating Pydantic models as the entire domain model. Validation schemas describe data shape; they do not automatically create a well-designed business model.

---

# 6. Response Models, Serialization, and Errors

## 6.1 Response models

### What are they?

Response models define the public output contract. FastAPI uses them for validation, serialization, OpenAPI generation, and output filtering.

```python
from datetime import datetime
from uuid import UUID

from pydantic import BaseModel, ConfigDict


class ProductRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    name: str
    created_at: datetime


@app.get("/products/{product_id}", response_model=ProductRead)
async def get_product(product_id: UUID):
    return await repository.get(product_id)
```

`from_attributes=True` allows model construction from object attributes, including many ORM objects.

### Why do they matter?

They form a security boundary. Returning an ORM object directly without a constrained response schema risks exposing fields such as password hashes, internal flags, or tenant identifiers.

## 6.2 Serialization

Pydantic serializes supported Python values into JSON-compatible representations. Use explicit serializers for contract-specific behavior.

```python
from datetime import datetime, timezone
from pydantic import BaseModel, field_serializer


class EventRead(BaseModel):
    occurred_at: datetime

    @field_serializer("occurred_at")
    def serialize_occurred_at(self, value: datetime) -> str:
        normalized = value.astimezone(timezone.utc)
        return normalized.isoformat().replace("+00:00", "Z")
```

### Practical serialization rules

- Use UTC internally for timestamps.
- Define currency as integer minor units or carefully constrained decimals.
- Never serialize floating-point money.
- Standardize enums and casing.
- Do not depend on accidental ORM serialization.
- Keep public field names stable.

## 6.3 Returning a `Response` directly

Use a response class when you need precise control:

```python
from fastapi.responses import JSONResponse


@app.get("/legacy")
async def legacy() -> JSONResponse:
    return JSONResponse(
        status_code=200,
        content={"status": "ok"},
        headers={"Cache-Control": "no-store"},
    )
```

When returning a response directly, you are responsible for content correctness and may bypass normal response-model serialization.

## 6.4 Basic error handling

```python
from fastapi import HTTPException, status


@app.get("/products/{product_id}")
async def get_product(product_id: str):
    product = await repository.get(product_id)
    if product is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Product not found",
        )
    return product
```

This is suitable for simple APIs. Larger systems benefit from domain exceptions and centralized translation.

## 6.5 Domain exception translation

```python
class ProductNotFoundError(Exception):
    def __init__(self, product_id: str) -> None:
        self.product_id = product_id


class ProductService:
    async def get(self, product_id: str):
        product = await self.repository.get(product_id)
        if product is None:
            raise ProductNotFoundError(product_id)
        return product
```

HTTP layer:

```python
from fastapi import Request
from fastapi.responses import JSONResponse


@app.exception_handler(ProductNotFoundError)
async def product_not_found_handler(
    request: Request,
    exc: ProductNotFoundError,
) -> JSONResponse:
    return JSONResponse(
        status_code=404,
        content={
            "type": "https://example.com/problems/product-not-found",
            "title": "Product not found",
            "status": 404,
            "detail": f"Product {exc.product_id} does not exist",
            "instance": str(request.url.path),
        },
    )
```

This keeps business logic independent of FastAPI and HTTP.

## 6.6 Error-response principles

A good error response is:

- Stable enough for clients to parse.
- Safe for external exposure.
- Specific enough for diagnosis.
- Correlated with server logs.
- Consistent across endpoints.

Example:

```json
{
  "type": "https://api.example.com/problems/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "Requested quantity exceeds currently available stock.",
  "instance": "/v1/orders",
  "code": "INVENTORY_INSUFFICIENT",
  "request_id": "01J2R4K8F0JY7G4N4D7FZC8K7Q"
}
```

Never return stack traces, SQL strings, internal hostnames, secret values, or raw upstream error bodies to public clients.

> 🚀 **Production Note:** Log the internal exception once, with request and trace identifiers. Returning a safe external error and logging the detailed internal error are separate concerns.

> 📌 **Remember:** A response model protects the output boundary; an error model protects the failure boundary.

---
# 7. Dependency Injection

## 7.1 What is dependency injection?

Dependency injection allows a path operation to declare required collaborators while FastAPI resolves and supplies them.

```python
from typing import Annotated

from fastapi import Depends, FastAPI

app = FastAPI()


def get_region() -> str:
    return "ap-south-1"


@app.get("/region")
async def read_region(
    region: Annotated[str, Depends(get_region)],
) -> dict[str, str]:
    return {"region": region}
```

Dependencies can depend on other dependencies, creating a directed graph that FastAPI resolves per request.

## 7.2 Why does it matter?

Dependency injection centralizes cross-cutting request concerns:

- Authentication and authorization.
- Database sessions.
- Request context.
- Tenant resolution.
- Feature flags.
- Service composition.
- Input normalization.
- Rate-limit checks.

It also enables test overrides without monkey-patching internal implementation details.

## 7.3 How dependency resolution works

Conceptually:

```text
Endpoint
├── current_user
│   ├── bearer_token
│   └── user_repository
│       └── database_session
└── order_service
    ├── order_repository
    │   └── database_session  ─┐
    └── event_publisher        │ shared per request when cached
                               ┘
```

By default, a dependency result is cached within a request. If the same dependency is required more than once, FastAPI normally calls it once and reuses the result.

```python
Depends(get_session, use_cache=False)
```

Disable caching only when each injection truly requires a fresh result.

## 7.4 Resource dependencies with `yield`

Use `yield` for setup and cleanup:

```python
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker

SessionFactory = async_sessionmaker(..., expire_on_commit=False)


async def get_session() -> AsyncIterator[AsyncSession]:
    async with SessionFactory() as session:
        yield session


SessionDep = Annotated[AsyncSession, Depends(get_session)]
```

Code before `yield` performs setup. Code after `yield` performs cleanup, comparable to an async context manager.

### Transaction-scoped dependency

```python
async def get_transactional_session() -> AsyncIterator[AsyncSession]:
    async with SessionFactory() as session:
        async with session.begin():
            yield session
```

This automatically commits if the request path completes and rolls back on exception. However, transaction ownership must match the application use case. A request may contain multiple business operations, external calls, or streaming responses; a blanket request transaction is not always correct.

## 7.5 Class-based and parameterized dependencies

```python
from fastapi import HTTPException, status


class RequireRole:
    def __init__(self, role: str) -> None:
        self.role = role

    async def __call__(self, user: "CurrentUserDep") -> None:
        if self.role not in user.roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Insufficient permission",
            )


require_admin = RequireRole("admin")
```

Router use:

```python
@router.delete(
    "/users/{user_id}",
    dependencies=[Depends(require_admin)],
    status_code=204,
)
async def delete_user(user_id: str) -> None:
    ...
```

Use decorator-level dependencies when the dependency enforces a condition but its returned value is not needed in the function body.

## 7.6 Service composition

```python
class OrderService:
    def __init__(
        self,
        order_repository: "OrderRepository",
        inventory_gateway: "InventoryGateway",
    ) -> None:
        self.order_repository = order_repository
        self.inventory_gateway = inventory_gateway


async def get_order_service(
    session: SessionDep,
) -> OrderService:
    return OrderService(
        order_repository=SqlAlchemyOrderRepository(session),
        inventory_gateway=HttpInventoryGateway(...),
    )


OrderServiceDep = Annotated[OrderService, Depends(get_order_service)]
```

Dependencies should assemble objects. Business rules should remain inside application or domain services.

## 7.7 Testing overrides

```python
from fastapi.testclient import TestClient


def override_order_service() -> FakeOrderService:
    return FakeOrderService()


app.dependency_overrides[get_order_service] = override_order_service

with TestClient(app) as client:
    response = client.get("/orders/123")
    assert response.status_code == 200

app.dependency_overrides.clear()
```

Prefer a fixture that clears overrides automatically.

### Best practices

- Keep dependencies small and named by responsibility.
- Use `Annotated` aliases to reduce repeated signatures.
- Avoid hiding expensive network calls in surprising dependencies.
- Keep dependency graphs acyclic and understandable.
- Use explicit scopes: application lifespan versus request dependency.
- Override at architectural boundaries in tests.

### Common mistakes

- Putting all business logic inside dependency functions.
- Creating a new HTTP client on every request.
- Creating database engines per request.
- Catching every exception inside a dependency and returning `None`.
- Using global mutable singletons for request-specific state.

> 📌 **Remember:** FastAPI dependencies are a composition mechanism, not a replacement for application architecture.

---

# 8. Concurrency: `async`, Threads, and Processes

## 8.1 What concurrency problem does FastAPI solve?

Web services spend substantial time waiting for I/O:

- Database responses.
- Network calls.
- Object storage.
- Message brokers.
- Client upload/download.

Asynchronous I/O allows one worker thread to progress other requests while one coroutine waits.

## 8.2 Choosing `async def` or `def`

Use `async def` when the code calls awaitable, non-blocking libraries:

```python
@router.get("/rates")
async def rates(client: "AsyncClientDep") -> dict[str, float]:
    response = await client.get("https://rates.internal/v1/latest")
    return response.json()
```

Use `def` when the endpoint calls blocking libraries and you want FastAPI/Starlette to run the function in a thread pool:

```python
@router.get("/legacy-report")
def legacy_report() -> dict[str, object]:
    return blocking_reporting_sdk.generate()
```

Do not call blocking I/O directly inside `async def`:

```python
# Incorrect: blocks the event loop.
@router.get("/bad")
async def bad():
    time.sleep(2)
    return {"ok": True}
```

Correct alternatives:

```python
import asyncio


@router.get("/good")
async def good():
    await asyncio.sleep(2)
    return {"ok": True}
```

or explicitly offload a blocking function:

```python
from starlette.concurrency import run_in_threadpool


@router.get("/offloaded")
async def offloaded():
    result = await run_in_threadpool(blocking_reporting_sdk.generate)
    return result
```

## 8.3 Concurrency is not parallelism

- **Concurrency:** multiple tasks make progress during overlapping time.
- **Parallelism:** multiple computations execute simultaneously, usually on multiple CPU cores.

Async is excellent for I/O-bound work. It does not make CPU-heavy work parallel.

CPU-heavy examples:

- Image transformation.
- Large data compression.
- Cryptographic bulk operations.
- Model inference without an optimized serving runtime.
- Large PDF generation.

Move long CPU-bound tasks to:

- A process pool for bounded local work.
- A task queue worker.
- A dedicated compute or inference service.
- A platform designed for the workload.

## 8.4 Worker processes

One Uvicorn process generally uses one event loop and one Python process. Multiple worker processes use multiple CPU cores and isolate failures.

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

Trade-offs:

- More workers increase throughput only until CPU, memory, database connections, or upstream dependencies become the bottleneck.
- Each process has independent memory.
- Each process creates its own connection pools and clients.
- In-memory state is not shared.

If one worker caches a value in a dictionary, other workers do not see it.

## 8.5 Cancellation and timeouts

Clients can disconnect while work is in progress. Upstream requests can hang. Every remote call should have a timeout budget.

```python
import httpx

client = httpx.AsyncClient(
    timeout=httpx.Timeout(connect=2.0, read=5.0, write=5.0, pool=1.0),
    limits=httpx.Limits(max_connections=100, max_keepalive_connections=20),
)
```

Timeouts should be layered:

```text
Client deadline:           10.0 s
Gateway timeout:            9.5 s
Service request budget:     9.0 s
Database statement timeout: 3.0 s
Upstream HTTP timeout:      2.0 s
```

A lower layer must not routinely outlive the caller’s deadline.

## 8.6 Avoid unbounded concurrency

Creating thousands of tasks can overload downstream systems:

```python
# Dangerous for a large input list.
results = await asyncio.gather(*(fetch(item) for item in items))
```

Bound concurrency:

```python
import asyncio

semaphore = asyncio.Semaphore(20)


async def limited_fetch(item: str):
    async with semaphore:
        return await fetch(item)


results = await asyncio.gather(*(limited_fetch(item) for item in items))
```

## 8.7 Thread-safety and async-safety

A library may be:

- Safe for multiple threads.
- Safe for multiple async tasks.
- Neither.
- Safe only when each task gets a separate instance.

Database sessions are usually not safe to share concurrently. A SQLAlchemy `AsyncSession` represents mutable transactional state; use one session per independent transaction/task.

> ⚠️ **Common Mistake:** Adding more workers while ignoring database pool multiplication. Four containers × four workers × ten connections can create 160 potential database connections.

> 🚀 **Production Note:** Optimize the entire queueing system. Worker count, pool sizes, upstream limits, timeouts, retries, and autoscaling must be designed together.

---

# Part II — Core FastAPI Engineering

# 9. Routers, Middleware, and Application Composition

## 9.1 `APIRouter`

Routers group related operations and metadata.

```python
from fastapi import APIRouter

router = APIRouter(
    prefix="/v1/products",
    tags=["products"],
)


@router.get("")
async def list_products():
    ...


@router.get("/{product_id}")
async def get_product(product_id: str):
    ...
```

Include it in application composition:

```python
app.include_router(products.router)
app.include_router(orders.router)
app.include_router(operations.router, include_in_schema=False)
```

### Router design guidance

Group by cohesive capability, not by HTTP verb:

```text
api/routes/products.py      # good
api/routes/get_routes.py    # poor
```

Avoid routers that become thin names for the entire application. Feature boundaries should remain independently understandable.

## 9.2 Middleware

Middleware surrounds every matching request and response.

```python
import time
from uuid import uuid4

from fastapi import Request


@app.middleware("http")
async def request_context_middleware(request: Request, call_next):
    request_id = request.headers.get("X-Request-ID", str(uuid4()))
    start = time.perf_counter()

    response = await call_next(request)

    duration_ms = (time.perf_counter() - start) * 1000
    response.headers["X-Request-ID"] = request_id
    response.headers["Server-Timing"] = f"app;dur={duration_ms:.2f}"
    return response
```

Good middleware use cases:

- Request IDs.
- Access logging.
- Distributed tracing instrumentation.
- Security headers.
- CORS.
- Response compression.
- Trusted-host validation.

Poor middleware use cases:

- Route-specific business rules.
- Complex authorization requiring endpoint semantics.
- Opening a transaction for every request without exception.
- Reading and rewriting large bodies unnecessarily.

## 9.3 Middleware ordering

Middleware is nested. Last-added middleware is typically outermost in the stack, so verify actual behavior with tests.

Example desired ordering:

```text
Error boundary
  → Request ID
    → Access log / tracing
      → CORS / security
        → Application routes
```

The request ID should exist before an error is logged. CORS headers may need to appear even on error responses.

## 9.4 CORS

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://app.example.com"],
    allow_credentials=True,
    allow_methods=["GET", "POST", "PATCH", "DELETE"],
    allow_headers=["Authorization", "Content-Type", "Idempotency-Key"],
)
```

Avoid `allow_origins=["*"]` with credentials. CORS is a browser security policy, not an API authentication mechanism. Non-browser clients can call the API regardless of CORS.

## 9.5 Mounted applications

Mount a separate ASGI application when it has an independent route tree or behavior:

```python
from fastapi.staticfiles import StaticFiles

app.mount("/static", StaticFiles(directory="static"), name="static")
```

Sub-applications have separate OpenAPI schemas and may have lifespan nuances. Use routers for most application modularity; use mounts for genuine application boundaries.

---

# 10. Lifespan, Resource Management, and Background Work

## 10.1 Lifespan

Lifespan is the recommended pattern for application startup and shutdown resources.

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

import httpx
from fastapi import FastAPI


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    app.state.http_client = httpx.AsyncClient(timeout=5.0)
    try:
        yield
    finally:
        await app.state.http_client.aclose()


app = FastAPI(lifespan=lifespan)
```

Use lifespan for process-scoped resources:

- HTTP client pools.
- Database engines.
- ML model loading.
- Broker connections.
- Telemetry exporters.
- Scheduled in-process maintenance tasks, when appropriate.

Do not use lifespan to run schema migrations independently in every replica. Multiple replicas can race. Migrations belong in a controlled release step or one-off job.

## 10.2 `app.state` versus dependencies

`app.state` can hold process-scoped resources, but route code should normally access them through a dependency:

```python
from typing import Annotated

import httpx
from fastapi import Depends, Request


def get_http_client(request: Request) -> httpx.AsyncClient:
    return request.app.state.http_client


HttpClientDep = Annotated[httpx.AsyncClient, Depends(get_http_client)]
```

This keeps endpoint signatures testable and avoids direct framework-state access throughout the codebase.

## 10.3 FastAPI background tasks

```python
from fastapi import BackgroundTasks


def write_audit_record(order_id: str) -> None:
    ...


@router.post("/orders")
async def create_order(
    payload: OrderCreate,
    background_tasks: BackgroundTasks,
):
    order = await service.create(payload)
    background_tasks.add_task(write_audit_record, order.id)
    return order
```

Background tasks run after the response is sent, in the application process.

Use them for:

- Small, non-critical post-response actions.
- Work that can safely be lost if the process terminates.
- Short tasks with bounded resource usage.

Do not use them for:

- Payments.
- Durable email delivery requirements.
- Long-running jobs.
- Large file processing.
- Work needing retries, scheduling, or observability.

Use a durable queue for critical work.

## 10.4 Resource ownership table

| Resource | Recommended scope | Creation point | Cleanup point |
|---|---|---|---|
| Database engine | Process | Lifespan | Lifespan shutdown |
| Database session | Request/transaction | Dependency | Dependency finalizer |
| HTTP client | Process | Lifespan | Lifespan shutdown |
| Current user | Request | Dependency | Automatic |
| Service object | Request or lightweight transient | Dependency | Automatic |
| ML model | Process | Lifespan | Lifespan shutdown |
| Durable job | External worker | Queue consumer | Worker lifecycle |

> ⚠️ **Common Mistake:** Creating `httpx.AsyncClient()` inside every endpoint call. This prevents connection reuse and increases latency and socket pressure.

---

# 11. Authentication and Authorization

## 11.1 Separate the concepts

- **Authentication:** Who is the principal?
- **Authorization:** What is the principal allowed to do?
- **Accounting/audit:** What action occurred, and under whose authority?

A valid token does not imply permission for every resource.

## 11.2 Common authentication models

| Model | Suitable for | Important concern |
|---|---|---|
| Server session cookie | Browser applications | CSRF, secure cookie flags, session store |
| OAuth 2.0/OIDC access token | User-facing APIs and SSO | Issuer, audience, expiry, scopes, key rotation |
| API key | Service or developer integrations | Rotation, hashing at rest, rate limits |
| mTLS | High-trust service-to-service | Certificate lifecycle and identity mapping |
| Signed webhook | Inbound third-party events | Timestamp, replay protection, raw-body verification |

Do not invent a custom token protocol when a standard identity system is available.

## 11.3 Bearer-token dependency

```python
from typing import Annotated

from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer


oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/v1/auth/token")


async def get_current_principal(
    token: Annotated[str, Depends(oauth2_scheme)],
) -> "Principal":
    try:
        claims = token_verifier.verify(
            token,
            issuer=settings.oidc_issuer,
            audience=settings.oidc_audience,
        )
    except TokenVerificationError as exc:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials",
            headers={"WWW-Authenticate": "Bearer"},
        ) from exc

    return Principal.from_claims(claims)
```

A verifier should validate at minimum:

- Signature.
- Allowed algorithm.
- Issuer (`iss`).
- Audience (`aud`).
- Expiration (`exp`).
- Not-before (`nbf`) when used.
- Key identity and rotation rules.

Never decode a JWT and trust the claims without signature verification.

## 11.4 Password handling

If the application owns passwords:

- Use a modern password-hashing function such as Argon2id with reviewed parameters.
- Store only hashes, never reversible encryption.
- Apply rate limits and lockout/risk controls.
- Support password reset without revealing account existence.
- Rehash on successful login when parameters become outdated.
- Prefer managed identity where appropriate.

## 11.5 Object-level authorization

A role check is not enough:

```python
async def get_visible_order(
    order_id: UUID,
    principal: PrincipalDep,
    service: OrderServiceDep,
) -> Order:
    order = await service.get(order_id)
    if order.tenant_id != principal.tenant_id:
        raise OrderNotFoundError(order_id)
    return order
```

Returning `404` rather than `403` can prevent resource-existence disclosure, depending on policy.

Authorization layers:

1. Endpoint/action permission.
2. Tenant boundary.
3. Resource ownership or relationship.
4. Field-level restrictions.
5. State-dependent policy.

## 11.6 Scope-based authorization

```python
from fastapi import Security
from fastapi.security import SecurityScopes


async def require_scoped_principal(
    security_scopes: SecurityScopes,
    token: Annotated[str, Depends(oauth2_scheme)],
) -> Principal:
    principal = verify_token(token)
    missing = set(security_scopes.scopes) - principal.scopes
    if missing:
        raise HTTPException(status_code=403, detail="Insufficient scope")
    return principal


@router.get("/reports")
async def reports(
    principal: Annotated[
        Principal,
        Security(require_scoped_principal, scopes=["reports:read"]),
    ],
):
    ...
```

## 11.7 CSRF and cookies

When credentials are automatically attached by browsers, state-changing requests need CSRF protection. Typical controls include:

- `SameSite` cookies.
- CSRF tokens.
- Origin/referer validation.
- No state changes over `GET`.

Cookie flags:

```text
Secure; HttpOnly; SameSite=Lax; Path=/
```

Choose `SameSite` behavior based on actual cross-site requirements.

## 11.8 Webhook verification

Verify the signature over the exact raw body before JSON parsing changes representation:

```python
import hashlib
import hmac

from fastapi import Header, HTTPException, Request


@router.post("/webhooks/payment")
async def payment_webhook(
    request: Request,
    signature: Annotated[str, Header(alias="X-Signature")],
):
    body = await request.body()
    expected = hmac.new(
        settings.webhook_secret.get_secret_value().encode(),
        body,
        hashlib.sha256,
    ).hexdigest()

    if not hmac.compare_digest(signature, expected):
        raise HTTPException(status_code=401, detail="Invalid signature")
```

Also verify timestamps and persist event IDs to prevent replay.

> 🚀 **Production Note:** Authorization should be testable as policy. Create a permission matrix and test both allowed and denied paths.

---

# 12. Relational Databases with SQLAlchemy 2.x

## 12.1 Database architecture

```text
Endpoint
   ↓
Application service
   ↓
Repository / query service
   ↓
SQLAlchemy Session
   ↓
Connection pool
   ↓
PostgreSQL
```

The endpoint should not contain complex query construction, transaction policy, and response mapping all at once.

## 12.2 Async engine and session factory

```python
from sqlalchemy.ext.asyncio import (
    AsyncEngine,
    AsyncSession,
    async_sessionmaker,
    create_async_engine,
)


def create_engine(database_url: str) -> AsyncEngine:
    return create_async_engine(
        database_url,
        pool_pre_ping=True,
        pool_size=10,
        max_overflow=20,
        pool_recycle=1800,
    )


engine = create_engine(settings.database_url)
SessionFactory = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
    autoflush=False,
)
```

Pool settings are workload- and platform-specific. Serverless or proxy-based architectures may require different pooling behavior.

## 12.3 Declarative models

```python
from datetime import datetime
from uuid import UUID, uuid4

from sqlalchemy import DateTime, String, func
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    pass


class ProductRow(Base):
    __tablename__ = "products"

    id: Mapped[UUID] = mapped_column(primary_key=True, default=uuid4)
    tenant_id: Mapped[UUID] = mapped_column(index=True)
    name: Mapped[str] = mapped_column(String(120))
    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        server_default=func.now(),
    )
```

Use database-generated defaults when every writer needs the same invariant. Use application defaults when the value must exist before insertion.

## 12.4 SQLAlchemy 2.x query style

```python
from sqlalchemy import select


async def get_product(
    session: AsyncSession,
    tenant_id: UUID,
    product_id: UUID,
) -> ProductRow | None:
    statement = select(ProductRow).where(
        ProductRow.id == product_id,
        ProductRow.tenant_id == tenant_id,
    )
    return await session.scalar(statement)
```

List query:

```python
statement = (
    select(ProductRow)
    .where(ProductRow.tenant_id == tenant_id)
    .order_by(ProductRow.created_at.desc(), ProductRow.id.desc())
    .limit(limit)
)
rows = (await session.scalars(statement)).all()
```

## 12.5 Transaction boundaries

Application service:

```python
class OrderService:
    async def create_order(
        self,
        command: CreateOrder,
        session: AsyncSession,
    ) -> Order:
        async with session.begin():
            order = OrderRow(...)
            session.add(order)
            await session.flush()
            session.add(OutboxEventRow.from_order_created(order))

        return map_order(order)
```

A transaction should protect one coherent consistency boundary. Do not hold a database transaction open while waiting on a slow external API unless the design explicitly requires it; this consumes connections and increases lock duration.

## 12.6 Avoid implicit I/O in async ORM code

Lazy relationship loading can trigger hidden queries. In async code it can also fail when implicit I/O is attempted outside the correct context.

Prefer explicit eager loading:

```python
from sqlalchemy.orm import selectinload

statement = (
    select(OrderRow)
    .options(selectinload(OrderRow.items))
    .where(OrderRow.id == order_id)
)
```

Or write explicit query services returning DTOs for read-heavy endpoints.

## 12.7 N+1 query problem

```text
1 query: load 100 orders
100 queries: load items for each order
Total: 101 queries
```

Detect with query logging and tracing. Fix using eager loading, joins, batched queries, or purpose-built projections.

## 12.8 Integrity and race conditions

Application check:

```python
if await email_exists(email):
    raise DuplicateEmailError()
```

This is not enough. Two requests can pass simultaneously. Add a unique database constraint and translate the resulting integrity error.

```python
from sqlalchemy import UniqueConstraint

__table_args__ = (
    UniqueConstraint("tenant_id", "email", name="uq_users_tenant_email"),
)
```

## 12.9 Optimistic concurrency

Add a version field:

```sql
UPDATE products
SET name = :name, version = version + 1
WHERE id = :id AND version = :expected_version;
```

If zero rows update, the client modified stale state. Return `409 Conflict` or `412 Precondition Failed`, depending on the API contract.

HTTP can expose this using `ETag` and `If-Match`.

## 12.10 Migrations with Alembic

Rules:

- Every schema change is a migration.
- Review generated SQL.
- Test upgrade from a realistic previous schema.
- Define downgrade policy explicitly.
- Separate backward-compatible expand and contract phases.
- Do not assume DDL is instant on large tables.

Expand/contract example:

```text
Release A: add nullable new column
Release B: dual-write old and new columns; backfill
Release C: read new column; monitor
Release D: stop writing old column
Release E: remove old column
```

## 12.11 Repository trade-offs

Repositories are useful when they:

- Define a meaningful persistence boundary.
- Make domain/application code independent from SQLAlchemy.
- Encapsulate reusable query rules.
- Enable replacement or isolated testing.

They are harmful when they become generic wrappers such as `get_all`, `save`, and `delete` that hide SQL capabilities while adding no domain meaning.

> 💡 **Pro Tip:** Use repositories for aggregate-oriented writes and query services for optimized reads. One abstraction does not need to serve both patterns.

> ⚠️ **Common Mistake:** Returning ORM rows after the session has closed while response serialization attempts to lazy-load relationships.

---

# 13. API Design, Versioning, Pagination, and Idempotency

## 13.1 Resource-oriented design

Prefer:

```text
POST   /v1/orders
GET    /v1/orders/{order_id}
PATCH  /v1/orders/{order_id}
POST   /v1/orders/{order_id}/cancellations
```

Avoid RPC-like names unless the action does not map cleanly to a resource:

```text
POST /v1/createOrder
POST /v1/cancelOrder
```

A cancellation can itself be a resource with audit state and idempotency.

## 13.2 Versioning

Common strategies:

| Strategy | Example | Strength | Weakness |
|---|---|---|---|
| Path | `/v1/orders` | Visible, easy routing | URL changes |
| Header/media type | `Accept: application/vnd.example.v1+json` | Clean resource URL | Harder tooling and debugging |
| Query | `/orders?version=1` | Simple prototype | Weak cache and contract semantics |

Path versioning is often the operationally simplest.

A version should change for breaking contract changes, not every internal refactor. Additive fields are often backward compatible, but clients may use strict decoders—know your consumers.

## 13.3 Offset pagination

```python
@app.get("/products")
async def products(offset: int = 0, limit: int = 20):
    ...
```

Advantages:

- Simple.
- Supports jumping to a page.

Weaknesses:

- Becomes slow at large offsets.
- Results shift under concurrent inserts/deletes.
- Counting may be expensive.

## 13.4 Cursor pagination

```text
GET /v1/orders?limit=50&after=eyJjcmVhdGVkX2F0IjoiLi4uIiwiaWQiOiIuLi4ifQ
```

Query condition for descending order:

```sql
WHERE (created_at, id) < (:cursor_created_at, :cursor_id)
ORDER BY created_at DESC, id DESC
LIMIT :limit_plus_one
```

Cursor requirements:

- Stable, deterministic ordering.
- Tie-breaker field such as ID.
- Opaque, validated cursor encoding.
- Filter parameters bound to the cursor or revalidated.

Response:

```json
{
  "items": [],
  "page": {
    "next_cursor": "...",
    "has_more": true
  }
}
```

## 13.5 Idempotency keys

For retryable creation or payment requests:

```text
POST /v1/payments
Idempotency-Key: 9db6398d-33fa-488c-8f26-d6b5b01fd1ae
```

Server behavior:

1. Atomically reserve `(principal, endpoint, key)`.
2. Store a request fingerprint.
3. Process the request once.
4. Store status, headers, and response body.
5. Replay the stored response for identical retries.
6. Reject the same key with a different payload.

The idempotency record must be durable enough for the business risk.

## 13.6 Filtering and sorting

Whitelist fields:

```python
SortField = Literal["created_at", "name", "price"]
SortDirection = Literal["asc", "desc"]
```

Map input to SQLAlchemy columns:

```python
sort_columns = {
    "created_at": ProductRow.created_at,
    "name": ProductRow.name,
    "price": ProductRow.price_cents,
}
column = sort_columns[sort_field]
```

Never concatenate untrusted sort or filter text into raw SQL.

## 13.7 Bulk APIs

Decide and document:

- Maximum batch size.
- Atomic versus partial success.
- Per-item error format.
- Ordering guarantees.
- Idempotency behavior.
- Timeout and asynchronous processing policy.

For large batches, return `202 Accepted` with a job resource.

## 13.8 Deprecation

A production deprecation process includes:

- Announcement date.
- Replacement contract.
- Telemetry showing remaining consumers.
- `Deprecation` and `Sunset` headers when appropriate.
- SDK updates.
- A removal date and owner.

> 📌 **Remember:** Backward compatibility is an operational capability supported by telemetry, not merely a coding preference.

---

# 14. Files, Streaming, WebSockets, and Server-Sent Events

## 14.1 File uploads

```python
from fastapi import File, UploadFile


@router.post("/documents")
async def upload_document(
    file: UploadFile = File(...),
) -> dict[str, str]:
    if file.content_type not in {"application/pdf", "text/plain"}:
        raise HTTPException(status_code=415, detail="Unsupported media type")

    content = await file.read(1024 * 1024 + 1)
    if len(content) > 1024 * 1024:
        raise HTTPException(status_code=413, detail="File too large")

    return {"filename": file.filename or "unnamed"}
```

For large uploads:

- Stream rather than reading into memory.
- Enforce limits at proxy and application layers.
- Generate server-side object keys; do not trust filenames as paths.
- Scan untrusted files.
- Store in object storage, not container filesystems.
- Consider presigned direct uploads.

Content type is client-provided and not sufficient for security validation.

## 14.2 Streaming responses

```python
from collections.abc import AsyncIterator
from fastapi.responses import StreamingResponse


async def generate_csv() -> AsyncIterator[bytes]:
    yield b"id,name\n"
    async for row in repository.iter_rows():
        yield f"{row.id},{row.name}\n".encode()


@router.get("/exports/products.csv")
async def export_products() -> StreamingResponse:
    return StreamingResponse(generate_csv(), media_type="text/csv")
```

Streaming concerns:

- The response may begin before an error occurs.
- Request-scoped dependencies must remain alive for the stream duration.
- Slow clients create backpressure.
- Proxies may buffer responses.
- Transactions should not remain open for a long export.

Use an asynchronous export job for very large datasets.

## 14.3 Server-Sent Events

SSE is a one-way server-to-browser event stream over HTTP. Good for notifications, progress, and live dashboards where clients do not need bidirectional messaging.

Conceptual format:

```text
id: 42
event: order.updated
data: {"order_id":"123","status":"shipped"}

```

Design for:

- Reconnection.
- Event IDs and replay.
- Heartbeats.
- Proxy idle timeouts.
- Per-user connection limits.
- Authentication lifetime.

## 14.4 WebSockets

```python
from fastapi import WebSocket, WebSocketDisconnect


@app.websocket("/ws/notifications")
async def notifications(websocket: WebSocket) -> None:
    principal = await authenticate_websocket(websocket)
    await websocket.accept()

    try:
        while True:
            message = await websocket.receive_json()
            await handle_message(principal, message)
    except WebSocketDisconnect:
        await connection_registry.remove(principal.id, websocket)
```

Production concerns:

- Load balancer support and idle timeout.
- Connection limits and memory usage.
- Authentication during handshake and reauthorization.
- Message-size limits.
- Backpressure and slow consumers.
- Cross-replica broadcast through Redis, NATS, or another broker.
- Graceful shutdown and reconnect behavior.

An in-memory connection registry works only inside one process. Distributed fan-out requires an external coordination mechanism.

## 14.5 Choosing the interface

| Requirement | Preferred interface |
|---|---|
| Normal request/response | REST/HTTP |
| Large response generated incrementally | Streaming response |
| Server-to-client browser updates | SSE |
| Bidirectional low-latency messages | WebSocket |
| Durable long-running work | Job resource + queue |
| Large direct file transfer | Object storage + signed URL |

> 🚀 **Production Note:** Real-time connections change scaling economics. Capacity is measured in concurrent connections, message rates, and fan-out—not only requests per second.

---
# Part III — Professional Engineering Practices

# 15. Production Project Architecture

## 15.1 Architectural goals

A production architecture should make these questions easy to answer:

- Where does HTTP-specific code live?
- Where are business rules enforced?
- Where are transactions controlled?
- How are external systems accessed?
- How are dependencies composed?
- How can the core behavior be tested without a running server?
- Which module owns each concept?

The goal is not maximum abstraction. The goal is controlled coupling.

## 15.2 Recommended feature-oriented structure

```text
app/
├── main.py                     # application factory and composition
├── bootstrap.py                # resource construction
├── core/
│   ├── config.py               # settings
│   ├── errors.py               # shared error contracts
│   ├── logging.py              # logging setup
│   ├── security.py             # shared security primitives
│   └── telemetry.py            # metrics/tracing setup
├── api/
│   ├── dependencies.py         # HTTP/request dependencies
│   ├── error_handlers.py       # exception → HTTP mapping
│   ├── middleware.py
│   ├── router.py               # top-level API router
│   └── routes/
│       ├── health.py
│       ├── orders.py
│       └── products.py
├── modules/
│   ├── orders/
│   │   ├── domain.py           # entities, value objects, domain errors
│   │   ├── commands.py         # application input DTOs
│   │   ├── service.py          # use cases
│   │   ├── ports.py            # protocols/interfaces
│   │   ├── repository.py       # SQLAlchemy adapter
│   │   ├── models.py           # ORM rows
│   │   ├── schemas.py          # public Pydantic schemas
│   │   └── queries.py          # optimized reads
│   └── products/
│       └── ...
├── infrastructure/
│   ├── database.py
│   ├── http.py
│   ├── messaging.py
│   └── cache.py
└── migrations/

tests/
├── unit/
├── integration/
├── contract/
└── end_to_end/
```

This layout combines horizontal platform concerns with vertical business modules.

## 15.3 Layer responsibilities

| Layer | Responsibilities | Should not own |
|---|---|---|
| API/transport | HTTP parsing, auth dependencies, response mapping | Core business rules |
| Application | Use-case orchestration, transaction intent, authorization coordination | Framework request objects |
| Domain | Business invariants, entities, value objects | HTTP, SQLAlchemy, cloud SDKs |
| Infrastructure | SQL, queues, caches, external API adapters | Product policy |
| Composition | Construct concrete objects and register routes | Business decisions |

Small applications can use fewer layers. Preserve boundaries conceptually even when files are combined.

## 15.4 Thin endpoints

Poor endpoint:

```python
@router.post("/orders")
async def create_order(payload: OrderCreate, session: SessionDep):
    customer = await session.get(CustomerRow, payload.customer_id)
    if not customer:
        raise HTTPException(404, "Customer not found")

    total = 0
    rows = []
    for item in payload.items:
        product = await session.get(ProductRow, item.product_id)
        if product.stock < item.quantity:
            raise HTTPException(409, "Insufficient stock")
        product.stock -= item.quantity
        total += product.price_cents * item.quantity
        rows.append(OrderItemRow(...))

    order = OrderRow(...)
    session.add(order)
    await session.commit()
    return order
```

Better endpoint:

```python
@router.post("/orders", response_model=OrderRead, status_code=201)
async def create_order(
    payload: OrderCreate,
    principal: PrincipalDep,
    service: OrderServiceDep,
) -> OrderRead:
    command = CreateOrder(
        tenant_id=principal.tenant_id,
        customer_id=payload.customer_id,
        items=[CreateOrderItem(**item.model_dump()) for item in payload.items],
    )
    order = await service.create(command)
    return OrderRead.model_validate(order)
```

The endpoint performs transport mapping. The service owns behavior.

## 15.5 Ports and adapters

Define required behavior with protocols:

```python
from typing import Protocol
from uuid import UUID


class OrderRepository(Protocol):
    async def get(self, tenant_id: UUID, order_id: UUID) -> "Order | None": ...
    async def add(self, order: "Order") -> None: ...


class EventPublisher(Protocol):
    async def publish(self, event: "DomainEvent") -> None: ...
```

Concrete infrastructure implements these protocols. This creates an inward dependency direction:

```text
FastAPI/SQLAlchemy/Redis adapters
               ↓ implement
Application and domain ports
```

## 15.6 Design patterns that fit FastAPI

### Service layer

Encapsulates use cases and business orchestration.

### Repository

Encapsulates domain-oriented persistence behavior.

### Unit of Work

Coordinates transactions and repositories:

```python
class UnitOfWork(Protocol):
    orders: OrderRepository
    products: ProductRepository

    async def __aenter__(self) -> "UnitOfWork": ...
    async def __aexit__(self, exc_type, exc, tb) -> None: ...
    async def commit(self) -> None: ...
```

### Adapter

Converts external service behavior into an application-defined interface.

### Strategy

Selects a policy such as pricing, routing, or tenant-specific rules.

### Outbox

Atomically stores state changes and events in one database transaction, then publishes later.

### CQRS-lite

Uses rich domain workflows for writes and optimized projections for reads, without building two entirely separate systems.

## 15.7 Naming conventions

Use names that reveal intent:

| Weak | Better |
|---|---|
| `data` | `order_payload`, `claims`, `product_rows` |
| `utils.py` | `pagination.py`, `token_verification.py` |
| `manager.py` | `OrderService`, `ConnectionRegistry` |
| `process()` | `reserve_inventory()` |
| `BaseSchema` everywhere | `OrderCreate`, `OrderRead`, `OrderPatch` |

Avoid catch-all modules such as `helpers.py`, `common.py`, and `utils.py` unless their scope remains narrow and explicit.

## 15.8 Dependency direction rule

A robust system generally follows:

```text
Transport → Application → Domain
Infrastructure ────────────┘
```

The domain should not import FastAPI, SQLAlchemy sessions, or HTTP clients.

> 💡 **Pro Tip:** Start with modules and clear names. Add abstraction only when it removes real duplication or stabilizes a meaningful boundary.

> ⚠️ **Common Mistake:** Reproducing enterprise architecture ceremony in a five-endpoint service. Complexity must earn its maintenance cost.

---

# 16. Configuration and Secrets Management

## 16.1 Configuration principles

Configuration varies by deployment; code behavior should not require editing source files.

Good configuration is:

- Typed.
- Validated at startup.
- Environment-driven.
- Safe to log in redacted form.
- Immutable during normal process execution.
- Documented with defaults and ownership.

## 16.2 Pydantic settings

```python
from functools import lru_cache
from typing import Literal

from pydantic import AnyHttpUrl, Field, SecretStr, model_validator
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        env_prefix="APP_",
        env_nested_delimiter="__",
        extra="ignore",
    )

    environment: Literal["local", "test", "staging", "production"] = "local"
    service_name: str = "orders-api"
    log_level: Literal["DEBUG", "INFO", "WARNING", "ERROR"] = "INFO"

    database_url: SecretStr
    oidc_issuer: AnyHttpUrl
    oidc_audience: str
    cors_origins: list[AnyHttpUrl] = Field(default_factory=list)

    @model_validator(mode="after")
    def validate_production(self) -> "Settings":
        if self.environment == "production" and not self.cors_origins:
            raise ValueError("production requires explicit CORS origins")
        return self


@lru_cache
def get_settings() -> Settings:
    return Settings()  # type: ignore[call-arg]
```

The `type: ignore` may be needed because static checkers cannot know that values come from the environment.

## 16.3 Configuration categories

| Category | Example | Storage |
|---|---|---|
| Non-secret deploy config | log level, public URL, feature mode | Environment/config map |
| Secret | DB password, signing key, API token | Secret manager |
| Dynamic product config | pricing rule, tenant flag | Database/config service |
| Build metadata | commit SHA, image digest | Build-time label/env |
| Operational limit | timeout, pool size, batch size | Validated deploy config |

Do not store rapidly changing product state in environment variables. Environment variables normally require a redeploy or restart.

## 16.4 Secret handling

Use managed secret stores when possible:

- Cloud secret manager.
- Vault.
- Kubernetes secrets backed by encryption and appropriate access controls.
- Workload identity instead of static credentials.

Rules:

- Never log secret values.
- Rotate secrets.
- Scope credentials to the least privilege.
- Prefer short-lived credentials.
- Remove unused secrets.
- Track access and ownership.

## 16.5 Fail fast

Invalid critical configuration should prevent startup:

```text
Bad: service starts, then every request fails because DATABASE_URL is absent.
Good: startup validation fails and the deployment remains unready.
```

Validate:

- URLs.
- Mutually exclusive options.
- Production-only requirements.
- Timeout relationships.
- Key material format.
- Required feature dependencies.

## 16.6 Settings injection

```python
from typing import Annotated
from fastapi import Depends

SettingsDep = Annotated[Settings, Depends(get_settings)]
```

For highly testable application services, pass only needed values rather than the entire settings object.

```python
mailer = Mailer(
    base_url=settings.mail_base_url,
    token=settings.mail_token.get_secret_value(),
)
```

This prevents configuration from becoming an uncontrolled global service locator.

## 16.7 Feature flags

Flags should have:

- An owner.
- Purpose.
- Default.
- Targeting rules.
- Expiration date.
- Metrics.
- Safe failure mode.

Do not leave permanent `if feature_flag:` branches without cleanup.

> 🚀 **Production Note:** Configuration is an API between application developers and platform operators. Validate and version it with the same discipline as external APIs.

---

# 17. Error Strategy and API Problem Details

## 17.1 Error taxonomy

Classify failures:

| Category | Example | Client status | Retry? |
|---|---|---:|---|
| Validation | malformed field | 422 | No, fix request |
| Authentication | invalid token | 401 | After reauthentication |
| Authorization | missing permission | 403 | Not without policy change |
| Not found | missing resource | 404 | Usually no |
| Conflict | duplicate or stale version | 409 | Sometimes after refresh |
| Rate limit | too many requests | 429 | Yes, after delay |
| Upstream transient | dependency timeout | 502/503/504 | Often, with policy |
| Internal defect | unhandled exception | 500 | Client retry may worsen load |

The retry decision depends on idempotency and failure phase.

## 17.2 Domain exceptions

```python
class DomainError(Exception):
    code = "DOMAIN_ERROR"


class InsufficientStockError(DomainError):
    code = "INVENTORY_INSUFFICIENT"

    def __init__(self, sku: str, requested: int, available: int) -> None:
        self.sku = sku
        self.requested = requested
        self.available = available
        super().__init__(f"insufficient stock for {sku}")
```

The domain exception contains business facts, not HTTP responses.

## 17.3 Central error mapping

```python
from dataclasses import dataclass
from fastapi import Request
from fastapi.responses import JSONResponse


@dataclass(frozen=True)
class ErrorMapping:
    status: int
    title: str
    problem_type: str


ERROR_MAPPINGS = {
    InsufficientStockError: ErrorMapping(
        status=409,
        title="Insufficient stock",
        problem_type="https://api.example.com/problems/insufficient-stock",
    ),
}


@app.exception_handler(DomainError)
async def handle_domain_error(request: Request, exc: DomainError) -> JSONResponse:
    mapping = ERROR_MAPPINGS.get(type(exc))
    if mapping is None:
        mapping = ErrorMapping(400, "Business rule rejected", "about:blank")

    request_id = getattr(request.state, "request_id", None)
    return JSONResponse(
        status_code=mapping.status,
        content={
            "type": mapping.problem_type,
            "title": mapping.title,
            "status": mapping.status,
            "code": exc.code,
            "instance": request.url.path,
            "request_id": request_id,
        },
    )
```

## 17.4 Request-validation errors

You can standardize FastAPI validation errors, but preserve field-level detail.

```python
from fastapi.exceptions import RequestValidationError


@app.exception_handler(RequestValidationError)
async def validation_error_handler(
    request: Request,
    exc: RequestValidationError,
) -> JSONResponse:
    errors = [
        {
            "location": list(error["loc"]),
            "message": error["msg"],
            "type": error["type"],
        }
        for error in exc.errors()
    ]
    return JSONResponse(
        status_code=422,
        content={
            "type": "https://api.example.com/problems/validation-error",
            "title": "Request validation failed",
            "status": 422,
            "errors": errors,
        },
    )
```

Avoid blindly returning `exc.errors()` if the error context might include unsafe values. Review and sanitize output.

## 17.5 Upstream error translation

Do not expose an upstream API’s raw error contract directly. Translate it into your service contract.

```text
Payment gateway timeout
   ↓ adapter raises PaymentGatewayUnavailable
Application decides operation outcome
   ↓ API maps to 503 with stable code
Client sees your contract, not vendor details
```

Log vendor request IDs for support correlation.

## 17.6 Logging errors once

A common anti-pattern logs the same exception at every layer, creating four stack traces for one failure.

Recommended approach:

- Lower layers add context through typed exceptions.
- The top-level error boundary logs unexpected exceptions once.
- Expected business errors are logged at an appropriate level, often INFO or WARNING without full stack traces.
- The response includes a request ID, not internal diagnostics.

## 17.7 Failure-safe behavior

When an error handler itself fails, the service should still return a generic 500. Keep handlers simple, avoid remote calls, and ensure logging can tolerate missing request context.

> 📌 **Remember:** Error contracts are part of API compatibility. Changing error codes or field structure can break clients even when success responses remain unchanged.

---

# 18. Logging, Metrics, Tracing, and Auditability

## 18.1 The three observability signals

- **Logs:** discrete structured events with context.
- **Metrics:** aggregated numeric time series.
- **Traces:** request paths across components and time.

Use all three. Logs alone are expensive for trend detection; metrics alone lack event detail; traces alone do not replace audit records.

## 18.2 Structured logging

Prefer JSON in production:

```json
{
  "timestamp": "2026-07-19T12:30:10.042Z",
  "level": "INFO",
  "service": "orders-api",
  "environment": "production",
  "message": "request completed",
  "request_id": "01J...",
  "trace_id": "8d2...",
  "method": "POST",
  "route": "/v1/orders",
  "status_code": 201,
  "duration_ms": 83.4,
  "tenant_id": "t_123"
}
```

Use stable field names across services.

## 18.3 Request IDs and trace IDs

- Accept a valid incoming request ID only according to policy, or generate one.
- Return it in the response.
- Put it into logging context.
- Propagate tracing headers to downstream services.

Do not use request IDs as security tokens. They are correlation identifiers.

## 18.4 Log levels

| Level | Use |
|---|---|
| DEBUG | Local diagnostic detail; usually disabled in production |
| INFO | Normal lifecycle and business milestones |
| WARNING | Recoverable anomaly or expected degradation |
| ERROR | Request or operation failed unexpectedly |
| CRITICAL | Process or system cannot continue safely |

A 404 for a nonexistent public resource usually is not an ERROR. A database connection failure usually is.

## 18.5 What not to log

- Passwords.
- Access or refresh tokens.
- Session cookies.
- Authorization headers.
- Full credit-card data.
- Private keys.
- Sensitive request bodies.
- Personal data without necessity and retention controls.

Implement field-based redaction and test it.

## 18.6 RED metrics

For request-driven services, track:

- **Rate:** requests per second.
- **Errors:** error rate, preferably by status class and route.
- **Duration:** latency distributions.

Key labels:

- Route template, not raw path.
- Method.
- Status class/code.
- Service and environment.

Never label metrics with user IDs, request IDs, or raw URLs. High-cardinality labels can overload the monitoring system.

## 18.7 Histograms and percentiles

Average latency hides tail behavior. Track p50, p90, p95, and p99 from histogram data.

```text
p50 = normal user experience
p95 = degraded common tail
p99 = extreme tail and potential saturation
```

Choose histogram buckets based on service-level objectives.

## 18.8 Distributed tracing

A trace might contain:

```text
POST /v1/orders                       186 ms
├── auth.verify_token                  3 ms
├── db.load_customer                  12 ms
├── inventory.reserve                92 ms
│   └── HTTP POST inventory-service   89 ms
├── db.insert_order                   31 ms
└── outbox.insert                      8 ms
```

Trace attributes should include safe, low-cardinality context. Use baggage sparingly.

## 18.9 Health endpoints

Separate liveness and readiness:

```python
@router.get("/live", include_in_schema=False)
async def live() -> dict[str, str]:
    return {"status": "alive"}


@router.get("/ready", include_in_schema=False)
async def ready(checks: ReadinessChecksDep) -> dict[str, str]:
    await checks.verify()
    return {"status": "ready"}
```

- **Liveness:** Is the process responsive enough to remain running?
- **Readiness:** Can the instance safely receive traffic?
- **Startup probe:** Has a slow-starting application completed initialization?

Do not make liveness fail whenever the database has a brief issue; this can restart every replica and amplify the outage.

## 18.10 Audit logs

Audit logs answer:

- Who acted?
- What action occurred?
- On which resource?
- Under what tenant/organization?
- When?
- What was the outcome?
- From which relevant source context?

Audit records should be tamper-resistant, access-controlled, and retained according to policy. They are not the same as debug logs.

> 🚀 **Production Note:** Instrument critical dependencies separately. A route latency metric cannot explain whether time was spent in SQL, an upstream API, serialization, or queueing.

---

# 19. Testing Strategy

## 19.1 Test pyramid adapted for FastAPI

```text
          Few end-to-end tests
       Contract and component tests
    Integration tests with real dependencies
Many fast unit tests for domain/application logic
```

The exact shape depends on risk. Payment and identity systems need deeper integration and contract testing than a simple internal catalog service.

## 19.2 Unit tests

Test domain behavior without FastAPI:

```python
import pytest


def test_order_rejects_non_positive_quantity() -> None:
    with pytest.raises(InvalidQuantityError):
        Order.create_item(sku="ABC", quantity=0, unit_price_cents=100)
```

Unit tests should be:

- Fast.
- Deterministic.
- Independent.
- Focused on behavior.

Avoid mocking every internal method. Test public behavior and replace actual boundaries.

## 19.3 API tests with `TestClient`

```python
from fastapi.testclient import TestClient


def test_health(app) -> None:
    with TestClient(app) as client:
        response = client.get("/health")

    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

Using `TestClient` as a context manager runs lifespan behavior.

## 19.4 Async API tests

```python
import pytest
from httpx import ASGITransport, AsyncClient


@pytest.mark.anyio
async def test_create_product(app) -> None:
    transport = ASGITransport(app=app)
    async with AsyncClient(
        transport=transport,
        base_url="http://test",
    ) as client:
        response = await client.post(
            "/v1/products",
            json={"name": "Bearing", "price_cents": 1250},
        )

    assert response.status_code == 201
```

Depending on the HTTPX transport and test setup, manage application lifespan explicitly or use an appropriate lifespan manager.

## 19.5 Dependency overrides fixture

```python
import pytest


@pytest.fixture

def app_with_fake_service(app):
    fake = FakeOrderService()
    app.dependency_overrides[get_order_service] = lambda: fake
    try:
        yield app, fake
    finally:
        app.dependency_overrides.clear()
```

Clear overrides to prevent test leakage.

## 19.6 Database integration tests

Preferred properties:

- Use the same database engine family as production.
- Run migrations.
- Isolate tests with transactions, schemas, or disposable databases.
- Avoid sharing test state.
- Test constraints and concurrency behavior.

SQLite is useful for some tests but does not faithfully reproduce PostgreSQL types, locking, constraints, and SQL behavior.

### Transaction rollback fixture

A common pattern starts a transaction per test and rolls it back. This is fast, but be careful when the application creates separate connections or commits nested transactions. Disposable database containers may offer higher fidelity.

## 19.7 Contract tests

Contract tests validate boundaries:

- OpenAPI schema remains compatible.
- Outbound client requests match provider expectations.
- Inbound webhooks verify against recorded examples.
- Message schemas remain compatible.

Use consumer-driven contracts where organizational boundaries justify the overhead.

## 19.8 Security tests

Include tests for:

- Missing, invalid, expired, and wrong-audience tokens.
- Horizontal privilege escalation.
- Cross-tenant access.
- Role and scope denial.
- Mass assignment.
- Rate limiting.
- Oversized payloads.
- Injection attempts.
- Unsafe file uploads.
- CORS and cookie behavior.

## 19.9 Concurrency tests

Test race-prone behavior:

- Duplicate idempotency keys.
- Inventory reservation.
- Unique account creation.
- Optimistic-lock conflicts.
- Concurrent job claiming.

A unit test cannot prove database concurrency behavior. Use real concurrent transactions.

## 19.10 Performance tests

Define:

- Request mix.
- Payload sizes.
- Concurrency.
- Test duration.
- Warm-up.
- Target latency percentiles.
- Error budget.
- Dependency behavior.

Measure under production-like conditions. A “hello world” benchmark says little about ORM queries, authentication, and serialization.

## 19.11 Test data

Use factories with meaningful defaults:

```python
from dataclasses import replace


def an_order(**overrides) -> Order:
    base = Order(...)
    return replace(base, **overrides)
```

Avoid unreadable fixtures containing dozens of irrelevant fields.

## 19.12 What to test at each boundary

| Boundary | High-value tests |
|---|---|
| Pydantic schema | constraints, aliases, omitted/null semantics |
| Domain | invariants and state transitions |
| Repository | SQL, constraints, mapping, transactions |
| API | auth, status codes, headers, response schema |
| External adapter | timeout, retry translation, malformed responses |
| Deployment | startup, readiness, migration compatibility |

> 💡 **Pro Tip:** A failed test should identify the broken contract. Tests that assert implementation details create expensive refactoring noise.

---

# 20. Code Quality, Typing, and Engineering Workflow

## 20.1 Static typing

Type the important boundaries:

- Function inputs and outputs.
- Domain entities.
- Service interfaces.
- Repository protocols.
- External adapter models.
- Configuration.

```python
async def create_order(command: CreateOrder) -> Order:
    ...
```

Avoid broad `Any` propagation. Use `Any` deliberately only at dynamic boundaries, then validate and narrow quickly.

## 20.2 Pydantic is not a static type checker

Pydantic validates runtime data. mypy or Pyright checks code paths before execution. Use both.

```text
External JSON → Pydantic runtime validation
Internal Python code → static type checking
Database → constraints and typed mapping
```

## 20.3 Linting and formatting

A typical automated workflow:

```bash
ruff format --check .
ruff check .
mypy app
pytest
```

Run locally through pre-commit and in CI. CI remains the final authority.

## 20.4 Import discipline

Prevent circular imports by maintaining dependency direction. Common causes:

- Schemas import services while services import schemas.
- ORM models import API modules.
- `__init__.py` re-exports everything.
- A central “container” module imports every feature and is imported back by features.

Composition should occur at the edge, usually in `main.py`, `bootstrap.py`, or dependency modules.

## 20.5 Code review checklist

Review behavior, not only syntax:

- Is the HTTP contract intentional?
- Are failure and retry semantics clear?
- Is authorization enforced at resource level?
- Is the transaction boundary correct?
- Can a client retry safely?
- Are timeouts configured?
- Are logs and metrics useful and safe?
- Are database constraints present?
- Does the change remain compatible during rolling deployment?

## 20.6 Dependency management

- Pin and lock dependencies.
- Use automated update pull requests.
- Read migration notes for FastAPI, Pydantic, Starlette, HTTPX, SQLAlchemy, and Uvicorn.
- Test the complete resolved environment.
- Generate a software bill of materials when required.
- Scan direct and transitive dependencies.

Avoid importing internal or undocumented APIs from framework dependencies. FastAPI, Starlette, and Pydantic evolve independently.

## 20.7 Documentation as code

Keep near the repository:

- Architecture decision records.
- Local development instructions.
- Environment variable reference.
- API compatibility policy.
- Runbooks.
- Migration and release procedures.
- Data classification rules.

An ADR should capture context, decision, alternatives, and consequences.

## 20.8 Engineering workflow

A mature change path:

```text
Issue/design note
   ↓
Schema and API contract review
   ↓
Implementation + migrations
   ↓
Unit/integration/security tests
   ↓
Static checks and build
   ↓
Preview/staging deployment
   ↓
Observability verification
   ↓
Progressive production rollout
   ↓
Post-deployment validation
```

> 📌 **Remember:** “Clean code” is code whose behavior, ownership, and failure modes are easy for another engineer to understand.

---

# 21. Performance Engineering

## 21.1 Start with measurement

Do not optimize because a pattern “looks slow.” Measure:

- End-to-end latency.
- CPU and memory.
- Event-loop lag.
- Database query count and duration.
- Connection pool wait time.
- Upstream latency.
- Serialization time.
- Queue length.
- Error rate under load.

## 21.2 Latency budget

Example 250 ms p95 budget:

```text
Gateway and network          25 ms
Authentication                5 ms
Application logic            10 ms
Database                     80 ms
Upstream dependency          90 ms
Serialization                10 ms
Safety margin                30 ms
-------------------------------
Total                       250 ms
```

Without a budget, every layer consumes “a little more” until the SLO is missed.

## 21.3 Database optimization order

1. Remove N+1 queries.
2. Add or fix indexes.
3. Fetch only required columns.
4. Avoid unnecessary counts.
5. Use keyset pagination.
6. Reduce transaction duration.
7. Batch writes appropriately.
8. Tune pool size based on database capacity.
9. Cache only after query behavior is understood.

Use query plans. An index is not automatically used and can slow writes.

## 21.4 Serialization costs

Large nested Pydantic models can become significant. Techniques:

- Return only fields the client needs.
- Avoid deeply nested expansion by default.
- Paginate collections.
- Use streaming for large exports.
- Benchmark alternative response encoders only after measuring.
- Avoid converting data through multiple redundant model layers on hot paths.

Correctness and contract safety remain more important than micro-optimizing serialization.

## 21.5 Connection pooling

Pool configuration is a queueing decision.

Too small:

- Requests wait for connections.
- Latency rises before database CPU is saturated.

Too large:

- Database overload.
- Context switching.
- Memory pressure.
- Too many connections across replicas.

Calculate globally:

```text
max_connections_per_pool
× workers_per_replica
× maximum_replicas
+ migration/admin connections
≤ database safe connection budget
```

A connection proxy or pooler can help, but transaction semantics and prepared statements must be understood.

## 21.6 Caching

Cache when:

- Reads are frequent.
- Data changes less frequently.
- Staleness is acceptable and defined.
- The key is stable.
- Invalidation is manageable.

Cache layers:

- Client/CDN HTTP cache.
- Reverse-proxy cache.
- Application distributed cache.
- Process-local cache.
- Database buffer cache.

HTTP caching example:

```python
response.headers["Cache-Control"] = "public, max-age=60, stale-while-revalidate=30"
response.headers["ETag"] = etag
```

Never cache personalized data under a shared key.

## 21.7 Compression

Compression helps text responses but consumes CPU and can add latency for small payloads. It may be more efficient at the ingress, CDN, or proxy. Avoid recompressing already compressed media.

## 21.8 Async performance traps

- Blocking calls inside `async def`.
- Unbounded `gather`.
- Creating clients repeatedly.
- Holding locks across `await` unnecessarily.
- Large synchronous JSON transformations.
- Hidden ORM lazy loads.
- Excessive thread-pool use.

## 21.9 Worker tuning

Tune empirically. Consider:

- CPU utilization.
- Memory per worker.
- Event-loop lag.
- Database connection budget.
- Request duration.
- Container CPU limits.
- Startup time.

For Kubernetes, one worker per container is often operationally simple because the orchestrator performs replication. Multiple workers can still be valid when container sizing and memory economics support them.

## 21.10 Load shedding

When overloaded, rejecting some work can protect the system:

- Rate limits.
- Bounded queues.
- Admission control.
- Concurrency limits.
- Fast timeout responses.
- Circuit breakers.
- Priority classes.

An overloaded service that accepts unlimited work often fails slowly and universally.

> ⚠️ **Common Mistake:** Benchmarking with a mocked database, then assuming the result predicts production throughput.

> 🚀 **Production Note:** Optimize for stable tail latency and recovery under overload, not only maximum throughput in a perfect test.

---
# Part IV — Production Engineering

# 22. Containerization with Docker

## 22.1 Why containerize FastAPI?

Containers package the application, Python runtime, native libraries, and startup command into a deployable unit. They improve reproducibility but do not automatically make an application secure, observable, or stateless.

A good FastAPI image should be:

- Reproducible.
- Minimal enough to reduce attack surface.
- Non-root.
- Fast to build through layer caching.
- Explicit about its startup command.
- Free of development tools and secrets.
- Compatible with graceful shutdown.

## 22.2 Production Dockerfile

Example using `uv` and a multi-stage build:

```dockerfile
# syntax=docker/dockerfile:1.7

FROM python:3.12-slim AS builder

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy

WORKDIR /app

COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv
COPY pyproject.toml uv.lock ./

RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --no-install-project

COPY app ./app
COPY README.md ./

RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev

FROM python:3.12-slim AS runtime

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

RUN groupadd --system app && useradd --system --gid app app

WORKDIR /app

COPY --from=builder --chown=app:app /app /app

USER app

EXPOSE 8000

CMD ["fastapi", "run", "app/main.py", "--host", "0.0.0.0", "--port", "8000"]
```

Pin the `uv` image by digest in high-assurance environments rather than using `latest`.

## 22.3 Build cache strategy

Copy dependency manifests before source code:

```text
COPY pyproject.toml uv.lock
RUN install dependencies
COPY application source
```

Source changes then reuse the dependency layer.

Do not copy the entire repository before dependency installation unless necessary. A README edit should not force a full dependency rebuild.

## 22.4 `.dockerignore`

```text
.git
.github
.venv
__pycache__
.pytest_cache
.mypy_cache
.ruff_cache
.env
.env.*
tests
coverage.xml
htmlcov
*.sqlite3
*.log
```

Do not accidentally exclude files required for the build, such as migration scripts or package metadata.

## 22.5 Non-root execution

Running as root increases impact if the application is compromised. A non-root user should own only necessary files. A production container normally should not need to write into the application directory.

Use writable ephemeral directories deliberately:

```dockerfile
ENV TMPDIR=/tmp/app
RUN mkdir -p /tmp/app && chown app:app /tmp/app
```

Prefer read-only root filesystems when the platform supports them.

## 22.6 Container health checks

Platform-native probes are often preferable to Dockerfile `HEALTHCHECK`, especially in Kubernetes. If used:

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/live')"
```

This example adds no extra `curl` package, but production platforms should generally call service probes externally.

## 22.7 One process or multiple workers?

Container strategies:

### One worker per container

```dockerfile
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Advantages:

- Simple process model.
- Orchestrator controls replication.
- Straightforward resource accounting.
- Cleaner graceful termination.

### Multiple workers per container

```dockerfile
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4"]
```

Advantages:

- Uses multiple cores inside a larger container.
- Can reduce per-container overhead.

Trade-offs:

- Multiplies memory and connection pools.
- More complex health and shutdown behavior.
- Autoscaler sees container-level, not worker-level, saturation.

## 22.8 Docker Compose for local development

```yaml
services:
  api:
    build:
      context: .
      target: runtime
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    ports:
      - "8000:8000"
    env_file:
      - .env
    volumes:
      - ./app:/app/app
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: local-only-password
    ports:
      - "5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 3s
      timeout: 3s
      retries: 20
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

`depends_on` does not replace application retry behavior for transient startup ordering.

## 22.9 Image supply-chain practices

- Pin base images by digest for reproducibility.
- Scan images for known vulnerabilities.
- Generate SBOMs.
- Sign images where required.
- Use a trusted registry.
- Rebuild regularly to receive base-image patches.
- Remove compilers and package managers from runtime images when practical.
- Record source commit and build metadata in OCI labels.

Example labels:

```dockerfile
ARG VCS_REF
ARG BUILD_DATE
LABEL org.opencontainers.image.revision=$VCS_REF \
      org.opencontainers.image.created=$BUILD_DATE \
      org.opencontainers.image.source="https://example.com/org/orders-api"
```

> ⚠️ **Common Mistake:** Copying `.env` into the image. Image layers persist and can be inspected even if the file is deleted in a later layer.

---

# 23. Deployment Architecture

## 23.1 Minimum production topology

```text
Internet
   ↓
DNS
   ↓
CDN / WAF / DDoS protection
   ↓
TLS load balancer / ingress
   ↓
FastAPI replicas
   ├── PostgreSQL
   ├── Redis
   ├── Message broker
   ├── Object storage
   └── External APIs

Telemetry from all components
   ↓
Logs / metrics / traces / alerting
```

Not every service needs every component. Each dependency creates operational cost and new failure modes.

## 23.2 TLS termination and proxy awareness

TLS often terminates at a load balancer. The application receives HTTP from a trusted internal network and uses forwarded headers to understand the original scheme and host.

Configure the ASGI server and proxy trust correctly. Otherwise:

- Redirects may generate `http://` URLs.
- Client IPs may be incorrect.
- Security logic may misinterpret the connection.
- Attackers may spoof headers.

Only trust proxy headers from known proxies.

## 23.3 Stateless application instances

A horizontally scalable FastAPI instance should not rely on local persistent state.

Do not store durable data in:

- Module-level dictionaries.
- Container local files.
- Process memory sessions.
- In-process job queues.

Use shared systems:

- Database for durable state.
- Redis for distributed ephemeral state.
- Object storage for files.
- Broker for work queues.

Process-local caches are acceptable only when staleness and inconsistency are safe.

## 23.4 Health and rollout behavior

Deployment sequence:

```text
Container starts
   ↓
Lifespan initializes resources
   ↓
Startup probe succeeds
   ↓
Readiness becomes healthy
   ↓
Load balancer sends traffic
   ↓
Termination requested
   ↓
Readiness becomes false
   ↓
Traffic drains
   ↓
In-flight requests finish within grace period
   ↓
Lifespan shutdown closes resources
```

The termination grace period must exceed expected request duration, or long requests will be cut off.

## 23.5 Database migrations

Migration strategies:

### Release job before deployment

```text
Build image → run migration job → deploy application
```

Good when migrations are backward compatible with currently running code.

### Expand and contract

Required for zero-downtime breaking schema changes.

### Init container

Sometimes used, but dangerous when every replica attempts migration. Use leader election or a dedicated job instead.

Never run uncontrolled migrations at application startup in every replica.

## 23.6 Deployment strategies

| Strategy | Description | Best use |
|---|---|---|
| Rolling | Replace instances gradually | Routine compatible changes |
| Blue-green | Run old and new environments; switch traffic | Fast rollback, infrastructure capacity available |
| Canary | Send small traffic percentage to new version | Risk reduction with strong telemetry |
| Recreate | Stop old, start new | Non-critical systems allowing downtime |

Canary requires meaningful comparison metrics and compatible database behavior. A canary that shares a destructively migrated database cannot be rolled back safely.

## 23.7 Serverless considerations

FastAPI can run on serverless container platforms, but assess:

- Cold-start time.
- Lifespan initialization cost.
- Connection pooling behavior.
- Request duration limits.
- Concurrency per instance.
- Background work termination.
- Ephemeral filesystem.
- WebSocket support.

Load large ML models or establish heavy resources only where startup economics make sense.

## 23.8 Reverse proxy timeouts

Align:

- Client timeout.
- CDN timeout.
- Load balancer timeout.
- Ingress timeout.
- ASGI graceful timeout.
- Upstream dependency timeout.

A 60-second application timeout is irrelevant if the load balancer closes at 30 seconds.

## 23.9 Environment separation

At minimum:

- Local.
- CI/test.
- Staging or pre-production.
- Production.

Separate credentials and preferably separate data stores. Staging should test deployment behavior, migrations, identity integration, and telemetry—not merely serve as another developer sandbox.

> 📌 **Remember:** A deployable application is not necessarily an operable service. Operations require ownership, telemetry, runbooks, alerting, and recovery procedures.

---

# 24. CI/CD and Release Engineering

## 24.1 Pipeline goals

A CI/CD pipeline should establish:

1. Source quality.
2. Dependency integrity.
3. Test evidence.
4. Reproducible artifact creation.
5. Security checks.
6. Controlled promotion.
7. Traceability from source to deployment.
8. Safe rollback or roll-forward.

## 24.2 Suggested CI stages

```text
Checkout
  ↓
Install locked dependencies
  ↓
Format and lint checks
  ↓
Static type check
  ↓
Unit tests
  ↓
Integration tests with PostgreSQL/Redis
  ↓
OpenAPI compatibility check
  ↓
Dependency and secret scanning
  ↓
Build container once
  ↓
Container scan + SBOM + signature
  ↓
Publish immutable image digest
```

Build once, promote the same image digest across environments. Rebuilding for production can produce a different artifact.

## 24.3 Example GitHub Actions workflow

```yaml
name: ci

on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_DB: app_test
          POSTGRES_USER: app
          POSTGRES_PASSWORD: app
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U app -d app_test"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 20

    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v6
        with:
          enable-cache: true
      - run: uv sync --frozen
      - run: uv run ruff format --check .
      - run: uv run ruff check .
      - run: uv run mypy app
      - run: uv run alembic upgrade head
        env:
          APP_DATABASE_URL: postgresql+asyncpg://app:app@localhost:5432/app_test
      - run: uv run pytest --cov=app --cov-report=xml
        env:
          APP_ENVIRONMENT: test
          APP_DATABASE_URL: postgresql+asyncpg://app:app@localhost:5432/app_test
```

Pin actions to full commit SHAs in environments with stricter supply-chain requirements.

## 24.4 OpenAPI compatibility checks

Store or generate a baseline schema and detect breaking changes:

- Removed path or operation.
- Removed response status.
- New required request field.
- Narrowed enum.
- Changed field type.
- Removed response field.

Review every reported difference. Some tools over-report or under-report semantic breaks.

## 24.5 Release metadata

Expose safe build information:

```python
class BuildInfo(BaseModel):
    version: str
    commit_sha: str
    build_time: datetime


@router.get("/version", include_in_schema=False)
async def version(settings: SettingsDep) -> BuildInfo:
    return BuildInfo(
        version=settings.version,
        commit_sha=settings.commit_sha,
        build_time=settings.build_time,
    )
```

Do not expose sensitive environment configuration.

## 24.6 Database-compatible releases

A rolling deployment temporarily runs two versions. Therefore:

- New code must tolerate the old schema during migration rollout.
- Old code must tolerate additive schema changes.
- Messages/events may be produced and consumed by mixed versions.
- Cache formats must be compatible or versioned.

## 24.7 Progressive delivery

Canary criteria might include:

- Error rate not significantly higher.
- p95 latency within threshold.
- No increase in database saturation.
- Business success metrics stable.
- No new high-severity logs.

Automated rollback should not react to noisy, low-sample metrics without guardrails.

## 24.8 Rollback versus roll-forward

Rollback is easy only when:

- Database changes are compatible.
- Message schemas remain compatible.
- No irreversible external side effects occurred.
- Old code understands new data.

In many production incidents, a fast corrective roll-forward is safer than rollback. Plan both.

## 24.9 Deployment verification

After deployment:

- Confirm desired image digest.
- Confirm migrations.
- Check readiness.
- Execute smoke tests.
- Review error rate and latency.
- Check downstream dependency health.
- Validate one key business transaction.
- Record deployment event in observability systems.

> 🚀 **Production Note:** The pipeline should provide evidence, not just automation. Every production artifact should be traceable to source, tests, dependency lock, and deployment record.

---

# 25. Scaling and Kubernetes Patterns

## 25.1 Scaling dimensions

Scale can mean:

- More requests per second.
- More concurrent long-lived connections.
- Larger payloads.
- More tenants.
- More data.
- More background jobs.
- More geographic regions.

Each dimension stresses different resources.

## 25.2 Horizontal scaling

Add replicas behind a load balancer:

```text
Ingress
├── api pod 1
├── api pod 2
├── api pod 3
└── api pod 4
```

Prerequisites:

- Stateless instances.
- Shared durable stores.
- Idempotent or carefully designed retries.
- Connection capacity.
- Distributed coordination for locks or fan-out where required.

## 25.3 Resource requests and limits

Kubernetes scheduling uses requests; runtime enforcement uses limits.

```yaml
resources:
  requests:
    cpu: "250m"
    memory: "256Mi"
  limits:
    cpu: "1000m"
    memory: "512Mi"
```

Too-low memory limits cause OOM kills. CPU limits can introduce throttling and tail latency. Measure actual profiles and leave startup/headroom capacity.

## 25.4 Deployment example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: orders-api
  template:
    metadata:
      labels:
        app: orders-api
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: api
          image: registry.example.com/orders-api@sha256:...
          ports:
            - containerPort: 8000
          envFrom:
            - configMapRef:
                name: orders-api
            - secretRef:
                name: orders-api
          readinessProbe:
            httpGet:
              path: /ready
              port: 8000
            periodSeconds: 5
            timeoutSeconds: 2
            failureThreshold: 3
          livenessProbe:
            httpGet:
              path: /live
              port: 8000
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          startupProbe:
            httpGet:
              path: /live
              port: 8000
            periodSeconds: 2
            failureThreshold: 30
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              memory: 512Mi
          securityContext:
            runAsNonRoot: true
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
```

The exact probes and resource values require testing.

## 25.5 Horizontal Pod Autoscaler

CPU-based HPA works for CPU-correlated workloads. API saturation may correlate better with:

- Requests per second.
- In-flight requests.
- Queue length.
- Event-loop lag.
- Custom latency/saturation metrics.

Autoscaling is delayed. Maintain enough baseline capacity to survive traffic increases during scale-out.

## 25.6 Pod disruption budget

A disruption budget prevents voluntary operations from removing too many replicas:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: orders-api
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: orders-api
```

It does not protect against involuntary node failures and must be compatible with cluster maintenance capacity.

## 25.7 Graceful shutdown

On `SIGTERM`:

1. Mark the instance unready.
2. Allow endpoint removal to propagate.
3. Stop accepting new requests.
4. Finish in-flight requests within a grace period.
5. Close pools and clients.
6. Exit.

A `preStop` delay is sometimes used to allow load-balancer propagation, but should not replace correct server shutdown and readiness behavior.

## 25.8 Database connections at scale

Suppose:

```text
20 maximum pods
× 2 workers per pod
× pool_size 10
= 400 base connections
```

Add overflow and operational tools, and the database may be overwhelmed. Pool budget must be a cluster-level design.

## 25.9 WebSocket scaling

For WebSockets:

- Connections remain pinned to a pod during their lifetime.
- New connection distribution may become uneven.
- Autoscaling on CPU may not reflect connection memory.
- Broadcast requires a broker.
- Draining must ask clients to reconnect.
- Sticky sessions do not remove the need for distributed state.

## 25.10 Multi-region scaling

Multi-region adds:

- Data consistency trade-offs.
- Global routing.
- Replication lag.
- Region failover.
- Idempotency across regions.
- Key and secret distribution.
- Cross-region event ordering.

Do not deploy active-active merely for architectural prestige. It has substantial correctness and operational costs.

> ⚠️ **Common Mistake:** Autoscaling application pods while a fixed database is already saturated. More replicas can increase pressure and worsen the incident.

---

# 26. Reliability, Backups, and Disaster Recovery

## 26.1 Reliability vocabulary

- **SLI:** Measured indicator, such as successful-request ratio or p95 latency.
- **SLO:** Target for the SLI, such as 99.9% successful requests over 30 days.
- **SLA:** External agreement, often with remedies.
- **Error budget:** Allowed unreliability under the SLO.
- **RTO:** Maximum acceptable recovery time.
- **RPO:** Maximum acceptable data-loss window.

## 26.2 Define service-level indicators

Availability SLI example:

```text
successful eligible requests / total eligible requests
```

Decide whether client errors count. Usually 4xx caused by client behavior do not count against service availability, while misclassified server failures should not be hidden as 4xx.

Latency SLI example:

```text
percentage of eligible requests completed under 300 ms
```

## 26.3 Timeouts

Every remote interaction needs a timeout. A missing timeout is an unbounded resource claim.

Timeout types:

- Connection timeout.
- Pool acquisition timeout.
- Read timeout.
- Write timeout.
- Total operation deadline.
- Database statement timeout.
- Lock timeout.

## 26.4 Retries

Retry only when:

- The failure is likely transient.
- The operation is idempotent or protected by an idempotency mechanism.
- There is remaining deadline budget.
- Retries are bounded.
- Backoff and jitter are applied.

Exponential backoff with jitter:

```python
import asyncio
import random


async def with_retry(operation, attempts: int = 3):
    for attempt in range(attempts):
        try:
            return await operation()
        except TransientError:
            if attempt == attempts - 1:
                raise
            base = 0.1 * (2**attempt)
            await asyncio.sleep(base + random.uniform(0, base))
```

Prefer well-tested retry libraries for complex policies. Ensure exceptions are classified correctly.

## 26.5 Retry storms

When every layer retries three times:

```text
Gateway: 3 attempts
Service A: 3 attempts each
Service B: 3 attempts each
Maximum downstream calls: 27
```

Centralize retry responsibility and propagate deadlines.

## 26.6 Circuit breakers

A circuit breaker stops calls to an unhealthy dependency temporarily:

```text
Closed → failures exceed threshold → Open
Open → fail fast during cool-down
Open → probe allowed → Half-open
Half-open → success → Closed
Half-open → failure → Open
```

Circuit breakers protect capacity but do not repair dependencies. They require careful thresholds and observability.

## 26.7 Bulkheads

Separate resource pools so one dependency cannot consume all capacity:

- Separate HTTP connection pools.
- Separate worker queues.
- Concurrency limits per integration.
- Priority classes.
- Separate services for expensive workloads.

## 26.8 Idempotency and exactly-once myths

Distributed systems rarely provide true end-to-end exactly-once processing. Design for at-least-once delivery with idempotent consumers.

Consumer pattern:

1. Receive event with unique ID.
2. Atomically check/store processed ID with state change.
3. Acknowledge after commit.
4. Duplicate delivery becomes a no-op.

## 26.9 Outbox pattern

Problem:

```text
Commit order to DB succeeds
Publish OrderCreated fails
System state and events diverge
```

Outbox solution:

```text
One DB transaction:
  insert order
  insert outbox event

Publisher process:
  claim unpublished outbox rows
  publish event
  mark published
```

Consumers remain idempotent because publishing can duplicate.

## 26.10 Backup strategy

A backup strategy includes:

- Automated snapshots or base backups.
- Point-in-time recovery logs.
- Encryption.
- Cross-account or cross-region copies where required.
- Retention schedule.
- Access control.
- Restore testing.
- Documented ownership.

A backup that has never been restored is an unverified hypothesis.

## 26.11 Recovery testing

Conduct restore drills:

```text
Select recovery point
  ↓
Provision isolated database
  ↓
Restore backup + replay logs
  ↓
Run integrity checks
  ↓
Start application against restored copy
  ↓
Validate critical workflows
  ↓
Measure actual RTO and RPO
```

## 26.12 Graceful degradation

Examples:

- Recommendation service unavailable → return products without recommendations.
- Analytics event publishing unavailable → store in outbox.
- Non-critical profile image unavailable → return placeholder.
- Core payment authorization unavailable → fail safely; do not pretend success.

Define which dependencies are critical per endpoint.

## 26.13 Chaos and fault testing

Inject:

- Database latency.
- HTTP timeouts.
- Broker unavailability.
- DNS failures.
- Pod termination.
- Partial packet loss.
- Expired credentials.

Verify timeouts, retries, alerts, and recovery. Begin in test environments and use controlled production experiments only with mature safeguards.

> 📌 **Remember:** Reliability is the ability to deliver correct behavior during failure, not the absence of failure.

---

# 27. Production Security

## 27.1 Threat-model the service

Identify:

- Assets: data, credentials, operations, availability.
- Actors: users, admins, services, attackers, insiders.
- Entry points: APIs, webhooks, files, queues, admin endpoints.
- Trust boundaries: internet, proxy, service network, database.
- Abuse cases: enumeration, replay, privilege escalation, injection, resource exhaustion.

Security controls should map to explicit threats.

## 27.2 Input security

- Constrain field lengths and collection sizes.
- Reject unexpected fields for sensitive write models.
- Enforce content types.
- Limit request body size at proxy and application layers.
- Validate URLs to reduce SSRF.
- Sanitize filenames and never construct paths directly from them.
- Parameterize SQL.
- Treat external API responses as untrusted.

## 27.3 SSRF protection

If users submit URLs:

- Allowlist schemes (`https`).
- Resolve and block private, loopback, link-local, and metadata-service ranges.
- Revalidate after redirects.
- Limit redirect count.
- Apply DNS rebinding defenses.
- Use network egress controls.
- Set strict timeouts and response-size limits.

String checks alone are insufficient.

## 27.4 SQL injection

SQLAlchemy expressions parameterize values:

```python
select(UserRow).where(UserRow.email == email)
```

Unsafe:

```python
text(f"SELECT * FROM users ORDER BY {user_supplied_sort}")
```

Identifiers cannot be safely parameterized like values; map them through an allowlist.

## 27.5 Mass assignment

Do not apply arbitrary input dictionaries to ORM objects:

```python
# Dangerous if payload includes is_admin, tenant_id, or balance.
for key, value in payload.model_dump().items():
    setattr(user, key, value)
```

Define specific update models and map allowed fields explicitly.

## 27.6 Security headers

Common browser-facing headers:

- `Strict-Transport-Security`.
- `X-Content-Type-Options: nosniff`.
- `Content-Security-Policy` for HTML content.
- `Referrer-Policy`.
- Frame restrictions through CSP or `X-Frame-Options`.

An API returning only JSON may need fewer browser-content controls, but HSTS and MIME discipline still matter at the edge.

## 27.7 Rate limiting

Rate-limit dimensions:

- IP address.
- Principal/API key.
- Tenant.
- Endpoint cost.
- Authentication failures.
- Concurrent requests.

A distributed system needs a shared limiter or edge enforcement. Return `429` and a useful `Retry-After` when possible.

Avoid trusting client IP from untrusted forwarded headers.

## 27.8 Denial-of-service controls

- Body-size limits.
- Header-size and count limits.
- Upload limits.
- Request timeouts.
- Concurrency limits.
- Pagination limits.
- Regex safety.
- Bounded decompression.
- Queue limits.
- WAF/DDoS protection.
- Separate expensive endpoints.

Validation itself can be expensive when an attacker sends deeply nested or huge payloads.

## 27.9 API documentation exposure

Interactive docs are useful but may expose operation names and schemas. Options:

- Public APIs: publish intentional documentation.
- Internal APIs: restrict docs by network or authentication.
- Production: disable default docs and host a reviewed static schema separately.

Do not assume hiding docs secures an otherwise exposed endpoint.

## 27.10 Secret and key rotation

Support overlap during rotation:

```text
Verifier accepts old and new public keys
Issuer begins signing with new key
Old tokens expire
Old key removed
```

For API keys, store hashes where possible and show plaintext only at creation.

## 27.11 Dependency and supply-chain security

- Lock dependencies.
- Scan packages and images.
- Review maintainer and package-name changes.
- Protect CI credentials.
- Restrict pull-request workflows from untrusted forks.
- Use provenance/signatures when available.
- Minimize third-party packages.
- Monitor advisories.

## 27.12 Data protection

- Encrypt in transit and at rest.
- Classify data.
- Minimize collection.
- Define retention and deletion.
- Limit field exposure by response model.
- Restrict database roles.
- Mask sensitive values in non-production environments.
- Audit privileged access.

## 27.13 Security review questions

- Can user A access user B’s resource by changing an ID?
- Can a tenant ID be supplied by the client and trusted?
- Are authorization checks applied after loading the resource?
- Can retries duplicate financial actions?
- Are tokens validated for issuer and audience?
- Can a file name escape the intended directory?
- Can a URL fetch reach cloud metadata services?
- Do errors reveal account existence?
- Are admin endpoints isolated?

> ⚠️ **Common Mistake:** Treating input validation as authorization. A valid UUID can still identify another tenant’s record.

---

# 28. Troubleshooting Runbook

## 28.1 Troubleshooting method

Use a disciplined loop:

1. Define the symptom precisely.
2. Determine scope and start time.
3. Check recent changes.
4. Inspect RED metrics and saturation.
5. Follow traces for affected requests.
6. Inspect structured logs by trace/request ID.
7. Compare healthy and unhealthy instances.
8. Mitigate before deep diagnosis when impact is severe.
9. Verify recovery.
10. Capture evidence for post-incident analysis.

## 28.2 Service will not start

Check:

- Configuration validation error.
- Import error or circular import.
- Missing dependency.
- Port conflict.
- Database DNS/connectivity.
- Migration failure.
- Lifespan resource initialization.
- File permissions under non-root user.
- Native library compatibility.

Commands:

```bash
python -c "from app.main import app; print(app.title)"
fastapi run app/main.py --host 0.0.0.0 --port 8000
python -m compileall app
```

In a container:

```bash
docker run --rm --entrypoint python IMAGE -c "from app.main import app; print(app)"
```

## 28.3 Readiness fails but liveness succeeds

Likely causes:

- Database unavailable.
- Required broker unavailable.
- Expired credentials.
- Dependency check timeout.
- Startup initialization incomplete.
- Readiness endpoint performs an overly expensive query.

Readiness checks should be fast and bounded.

## 28.4 High latency

Break down:

```text
Queue wait
+ middleware
+ authentication
+ database pool wait
+ SQL execution
+ upstream calls
+ application CPU
+ serialization
+ network
```

Check:

- p95/p99 by route.
- Database pool acquisition duration.
- Slow-query log and query plans.
- Upstream latency and retry count.
- CPU throttling.
- Event-loop lag.
- Garbage collection and memory pressure.
- Payload size.
- Lock contention.

## 28.5 High 500 rate

Group by exception type and deployment version. Determine:

- One route or all routes?
- One tenant or all tenants?
- One replica or all replicas?
- Started after a deploy or dependency incident?
- Schema mismatch during rolling deploy?
- Invalid response model output?

FastAPI may return a 500 when returned data does not satisfy the declared response model. This is an application defect, not a client validation error.

## 28.6 422 validation errors unexpectedly increased

Check:

- Recent schema changes.
- New required fields.
- Alias changes.
- Strict-mode changes.
- Client version distribution.
- Proxy content-type changes.
- Pydantic/FastAPI upgrades.

Sample safely without logging sensitive bodies.

## 28.7 Database connection exhaustion

Symptoms:

- Pool timeouts.
- Rising latency.
- Database reports too many clients.

Check:

- Replica and worker count changes.
- Pool size and overflow.
- Sessions not closed.
- Long transactions.
- Slow queries holding connections.
- Background tasks sharing sessions incorrectly.
- Streaming responses retaining request sessions.

Mitigation:

- Reduce traffic or replica concurrency.
- Fix leaks.
- Kill pathological queries carefully.
- Lower pool multiplication.
- Add capacity only after understanding the bottleneck.

## 28.8 Event loop blocked

Symptoms:

- All async endpoints pause.
- Low database latency but high application latency.
- Event-loop lag metric rises.
- CPU may spike or remain moderate.

Find:

- `time.sleep` in async code.
- Synchronous HTTP clients.
- Blocking SDKs.
- Large compression or JSON operations.
- CPU-heavy loops.
- Synchronous file I/O.

Move blocking work to a thread pool or dedicated worker, and bound concurrency.

## 28.9 Memory growth

Investigate:

- Unbounded caches.
- Accumulating background tasks.
- WebSocket connection registry leaks.
- Large responses retained in memory.
- Reading uploads fully.
- ORM identity-map growth in long-lived sessions.
- Trace/log buffering.
- Native library leaks.

Compare heap profiles and object counts over time. A worker recycle can mitigate but should not replace root-cause correction.

## 28.10 Duplicate processing

Check:

- Client retries.
- Load balancer retries.
- Queue redelivery.
- Missing idempotency keys.
- Acknowledgement before/after transaction timing.
- Outbox publisher behavior.
- Non-unique job claims.

Design duplicate tolerance rather than assuming delivery is exactly once.

## 28.11 CORS failures

Browser console often shows a CORS error when the underlying request failed differently. Check:

- Exact origin including scheme and port.
- Preflight `OPTIONS` response.
- Allowed headers and methods.
- Credential mode.
- Error responses include CORS headers.
- Reverse proxy handles `OPTIONS` correctly.

Test with browser developer tools; `curl` does not enforce browser CORS policy.

## 28.12 502/503/504 differentiation

- `502 Bad Gateway`: proxy received an invalid/failed upstream response.
- `503 Service Unavailable`: no healthy upstream or service explicitly unavailable.
- `504 Gateway Timeout`: proxy timed out waiting for upstream.

Correlate load balancer logs with application access logs. If no application log exists, the request may not have reached the app.

## 28.13 Incident command checklist

```text
[ ] Assign incident lead
[ ] State customer impact
[ ] Freeze unrelated changes
[ ] Record timeline
[ ] Identify recent deploy/config change
[ ] Apply lowest-risk mitigation
[ ] Communicate status
[ ] Verify metrics recovered
[ ] Preserve logs/traces
[ ] Create follow-up actions with owners
```

> 💡 **Pro Tip:** During an incident, prefer reversible mitigations with observable outcomes. Avoid performing multiple untracked changes simultaneously.

---
# Part V — Advanced and Enterprise Topics

# 29. FastAPI Internals and Extension Points

## 29.1 Framework stack

FastAPI sits on a layered runtime:

```text
Your endpoint functions and dependencies
            ↓
FastAPI routing, validation integration, OpenAPI
            ↓
Starlette routing, requests, responses, middleware, WebSockets
            ↓
ASGI protocol
            ↓
Uvicorn server and event loop implementation
            ↓
Operating system sockets
```

Pydantic operates alongside this path to validate and serialize data.

Understanding these boundaries helps diagnose behavior. A routing issue may come from Starlette semantics; a server timeout may come from Uvicorn or the proxy; a model issue may come from Pydantic.

## 29.2 Route construction

At startup/import composition time, FastAPI inspects endpoint signatures:

1. Determines path, query, header, cookie, body, and dependency parameters.
2. Builds a dependency graph.
3. Creates Pydantic-compatible field/schema structures.
4. Registers an `APIRoute` with Starlette.
5. Adds OpenAPI metadata.

At request time, the route:

1. Parses the request.
2. Resolves dependencies.
3. Runs validation.
4. Calls the endpoint.
5. Serializes and validates the response.
6. Executes dependency cleanup.

Heavy signature and schema setup occurs before normal request processing, which is one reason import/startup errors should be caught in CI.

## 29.3 Dependency caching internals

FastAPI caches dependency values per request based on dependency identity and parameterization. This supports shared sessions or principals across nested dependencies. Cleanup for `yield` dependencies is registered and executed after endpoint processing according to the dependency lifecycle.

Be careful when:

- A dependency returns mutable state used by concurrent subtasks.
- A streaming response outlives normal endpoint execution.
- A dependency is configured with `use_cache=False`.
- Cleanup depends on response completion.

## 29.4 Custom `APIRoute`

A custom route class can add behavior around selected routes. Example: capture request-processing time.

```python
import time
from collections.abc import Callable

from fastapi import Request, Response
from fastapi.routing import APIRoute


class TimedRoute(APIRoute):
    def get_route_handler(self) -> Callable:
        original_handler = super().get_route_handler()

        async def timed_handler(request: Request) -> Response:
            start = time.perf_counter()
            response = await original_handler(request)
            elapsed = time.perf_counter() - start
            response.headers["X-Process-Time"] = f"{elapsed:.6f}"
            return response

        return timed_handler


router = APIRouter(route_class=TimedRoute)
```

Use custom route classes when behavior is route-aware and middleware is too broad. Keep them small; they depend on framework internals more closely than ordinary endpoint code.

## 29.5 Custom OpenAPI

Use custom OpenAPI generation for:

- Security schemes.
- Vendor extensions.
- Branding.
- Conditional route visibility.
- Shared error schemas.

```python
from fastapi.openapi.utils import get_openapi


def custom_openapi() -> dict:
    if app.openapi_schema:
        return app.openapi_schema

    schema = get_openapi(
        title=app.title,
        version=app.version,
        routes=app.routes,
    )
    schema["info"]["x-service-owner"] = "platform-api"
    app.openapi_schema = schema
    return schema


app.openapi = custom_openapi
```

Cache the generated schema. Validate modifications against the OpenAPI specification.

## 29.6 Direct `Request` access

Use `Request` when you need raw transport information:

```python
from fastapi import Request


@router.post("/signed-webhook")
async def signed_webhook(request: Request):
    raw_body = await request.body()
    ...
```

Direct access bypasses some automatic validation and documentation. Prefer declarative parameters unless raw access is necessary.

## 29.7 Response classes

Useful response classes include:

- `JSONResponse`.
- `ORJSONResponse` when installed and justified.
- `PlainTextResponse`.
- `HTMLResponse`.
- `FileResponse`.
- `StreamingResponse`.
- `RedirectResponse`.

Set a default response class only after testing compatibility with all return types and serialization requirements.

## 29.8 Pydantic advanced patterns

### Discriminated unions

```python
from typing import Annotated, Literal
from pydantic import BaseModel, Field


class CardPayment(BaseModel):
    type: Literal["card"]
    payment_method_id: str


class BankTransfer(BaseModel):
    type: Literal["bank_transfer"]
    bank_account_id: str


Payment = Annotated[
    CardPayment | BankTransfer,
    Field(discriminator="type"),
]
```

This produces clear validation and OpenAPI schemas for polymorphic requests.

### Generic response envelopes

```python
from typing import Generic, TypeVar
from pydantic import BaseModel

T = TypeVar("T")


class Page(BaseModel, Generic[T]):
    items: list[T]
    next_cursor: str | None
```

Avoid enveloping every response automatically if it adds no value. Standard HTTP status and headers already provide metadata channels.

## 29.9 Custom middleware versus dependencies versus routes

| Need | Best mechanism |
|---|---|
| Every request, protocol-level | Middleware |
| Selected endpoint precondition/value | Dependency |
| Route-aware wrapper behavior | Custom `APIRoute` |
| Application startup/shutdown | Lifespan |
| Error-to-response translation | Exception handler |
| Business rule | Application/domain service |

> ⚠️ **Common Mistake:** Solving every cross-cutting concern with middleware. Middleware lacks the typed, route-specific context available to dependencies.

---

# 30. Caching, Queues, and Event-Driven Systems

## 30.1 Cache-aside pattern

```python
async def get_product(product_id: UUID) -> ProductRead:
    key = f"product:v2:{product_id}"
    cached = await cache.get(key)
    if cached is not None:
        return ProductRead.model_validate_json(cached)

    product = await repository.get(product_id)
    if product is None:
        raise ProductNotFoundError(product_id)

    result = ProductRead.model_validate(product)
    await cache.set(key, result.model_dump_json(), ttl=60)
    return result
```

Challenges:

- Stale data.
- Cache stampede.
- Invalidation.
- Serialization-version compatibility.
- Negative caching.
- Tenant key isolation.

## 30.2 Cache stampede protection

When a popular key expires, many requests may recompute it. Options:

- Randomized TTL jitter.
- Single-flight locking.
- Stale-while-revalidate.
- Proactive refresh.
- Request coalescing.

A distributed lock must have expiry and ownership safety. Do not assume a simple `SETNX` solves every failure mode.

## 30.3 Cache invalidation

Strategies:

- Short TTL and tolerate staleness.
- Explicit delete after successful write.
- Versioned keys.
- Event-driven invalidation.
- Write-through cache.

Order matters:

```text
Database commit succeeds
Cache delete fails
→ stale value remains
```

A durable invalidation event or short TTL can reduce risk. Design based on consistency requirements.

## 30.4 Background queues

Typical flow:

```text
FastAPI endpoint
  ↓ validates and authorizes
Database transaction
  ↓ writes job/outbox
Message broker
  ↓
Worker process
  ↓ executes task
Job status/result store
  ↓
Client polls or receives event
```

Queue systems may include Celery, Dramatiq, RQ, Arq, Taskiq, cloud queues, Kafka, RabbitMQ, NATS, or platform-specific job services. Select based on semantics, operations, throughput, scheduling, and ecosystem—not popularity alone.

## 30.5 Job resource design

```http
POST /v1/reports
→ 202 Accepted
Location: /v1/jobs/01J...
```

```json
{
  "id": "01J...",
  "status": "queued",
  "created_at": "...",
  "progress": 0
}
```

State machine:

```text
queued → running → succeeded
              └→ failed
queued/running → cancelled
```

Define retention and result-expiration rules.

## 30.6 Delivery semantics

- **At-most-once:** May lose messages, no duplicates.
- **At-least-once:** No loss under normal guarantees, duplicates possible.
- **Exactly-once:** Usually limited to a specific subsystem and set of assumptions.

Most business consumers should be idempotent.

## 30.7 Event schema design

Example event envelope:

```json
{
  "id": "01J...",
  "type": "order.created.v1",
  "source": "orders-api",
  "occurred_at": "2026-07-19T12:30:00Z",
  "tenant_id": "t_123",
  "correlation_id": "01J...",
  "data": {
    "order_id": "o_456",
    "total_cents": 12000
  }
}
```

Include:

- Unique event ID.
- Versioned type.
- Timestamp.
- Source.
- Correlation/causation metadata.
- Stable business payload.

Do not publish raw ORM rows or internal implementation fields.

## 30.8 Event evolution

Prefer additive changes. For breaking changes:

- Publish a new event type/version.
- Support old consumers during migration.
- Measure consumer adoption.
- Document semantic meaning, not only JSON shape.

Events are long-lived contracts and often harder to change than HTTP endpoints.

## 30.9 Saga patterns

A distributed workflow may span inventory, payment, and shipping:

```text
Create order
  ↓ reserve inventory
  ↓ authorize payment
  ↓ arrange shipment
```

If payment fails after inventory reservation, a compensating action releases inventory. This is not a database rollback; it is a new business action.

Two styles:

- **Orchestration:** A coordinator tells participants what to do.
- **Choreography:** Services react to events.

Orchestration makes workflow state visible. Choreography reduces central control but can become difficult to understand.

## 30.10 Dead-letter handling

Failed messages need:

- Bounded retries.
- Dead-letter storage.
- Failure reason.
- Alerting thresholds.
- Replay tooling.
- Idempotent reprocessing.
- Ownership.

A dead-letter queue without review and replay procedures is only hidden data loss.

> 🚀 **Production Note:** Put transaction and message-delivery semantics in architecture diagrams. “We publish an event” is incomplete without failure and duplicate behavior.

---

# 31. Multi-Tenancy and Enterprise Boundaries

## 31.1 Tenant isolation models

| Model | Isolation | Cost | Complexity |
|---|---|---|---|
| Shared tables with `tenant_id` | Logical | Low | Authorization/query discipline |
| Separate schema per tenant | Stronger logical | Medium | Migration and connection complexity |
| Separate database per tenant | Strong | High | Fleet operations and routing |
| Separate deployment/account | Highest | Highest | Operational duplication |

Choose based on regulation, scale, noisy-neighbor risk, customer requirements, and operational capability.

## 31.2 Tenant resolution

Resolve the tenant from a trusted identity claim, API key binding, or controlled hostname mapping. Do not trust a body field such as:

```json
{"tenant_id": "someone-else"}
```

Dependency:

```python
async def get_tenant_context(principal: PrincipalDep) -> TenantContext:
    return TenantContext(tenant_id=principal.tenant_id)
```

## 31.3 Query scoping

Every tenant-owned query must include tenant scope:

```python
select(OrderRow).where(
    OrderRow.tenant_id == tenant_id,
    OrderRow.id == order_id,
)
```

Defense-in-depth options:

- Repository APIs require `tenant_id`.
- Composite unique constraints include `tenant_id`.
- PostgreSQL row-level security.
- Separate schemas/databases.
- Automated cross-tenant security tests.

Global IDs do not remove the need for tenant filtering.

## 31.4 Row-level security

PostgreSQL RLS can enforce tenant policies in the database. Benefits:

- Protects against missed filters.
- Applies across application query paths.

Costs:

- Session context must be set correctly.
- Connection pool reuse requires careful reset.
- Debugging and migration complexity.
- Admin and background-job policy design.

RLS is a powerful defense, not a substitute for application authorization.

## 31.5 Tenant-specific configuration

Avoid loading every tenant’s full configuration into process memory. Use:

- Cached lookup by tenant.
- Versioned configuration.
- Safe defaults.
- Invalidations on change.
- Per-tenant limits.

Do not let configuration differences fork the entire codebase. Prefer policy objects and feature flags with lifecycle management.

## 31.6 Noisy-neighbor controls

- Per-tenant rate limits.
- Queue quotas.
- Storage quotas.
- Query cost controls.
- Dedicated partitions or compute for large tenants.
- Fair scheduling.
- Tenant-level metrics with controlled cardinality.

A single tenant should not exhaust shared pools.

## 31.7 Enterprise identity

Common requirements:

- OIDC/SAML federation.
- Organization membership.
- SCIM provisioning.
- Role and group mapping.
- Just-in-time provisioning.
- MFA policies.
- Session revocation.
- Audit exports.

Keep identity-provider-specific claims behind an adapter that produces a stable internal principal.

## 31.8 Data residency and regional routing

Enterprise systems may require tenant data to remain in a region. This affects:

- Database placement.
- Object storage.
- Logs and traces.
- Backups.
- Queue replication.
- Support access.
- Disaster recovery.

Routing must not accidentally send requests or telemetry across prohibited boundaries.

## 31.9 Administrative operations

Admin endpoints should have:

- Separate authorization policies.
- Strong authentication.
- Audit logging.
- Rate limits.
- Explicit reason/ticket fields for sensitive actions.
- Optional separate network exposure.
- Dual control for high-risk operations.

> 📌 **Remember:** Multi-tenancy is primarily an isolation problem. Adding `tenant_id` columns is only the beginning.

---

# 32. Large-Scale System Design Trade-offs

## 32.1 Modular monolith versus microservices

A modular monolith is often the best starting point:

```text
One deployment
├── Orders module
├── Products module
├── Billing module
└── Shared database with enforced module boundaries
```

Benefits:

- Simple transactions.
- Easy local development.
- Lower operational cost.
- Straightforward debugging.

Microservices are justified when independent scaling, ownership, release cadence, data boundaries, or reliability isolation outweigh distributed-system cost.

## 32.2 Signs a boundary may deserve extraction

- Different scaling profile.
- Independent team ownership.
- Strict security or compliance boundary.
- Distinct data lifecycle.
- Frequent release conflict.
- Need for specialized runtime.
- Reliability isolation requirement.

Avoid extracting services solely because a code module is large.

## 32.3 Synchronous versus asynchronous integration

### Synchronous HTTP

Use when the caller needs an immediate answer.

Strengths:

- Simple mental model.
- Immediate error response.
- Easy debugging.

Weaknesses:

- Temporal coupling.
- Cascading latency/failure.
- Retry complexity.

### Asynchronous messaging

Use when immediate completion is unnecessary or decoupling is valuable.

Strengths:

- Buffering.
- Decoupled availability.
- Fan-out.

Weaknesses:

- Eventual consistency.
- Duplicate handling.
- Harder tracing and debugging.

## 32.4 API gateway and backend-for-frontend

An API gateway can provide:

- TLS termination.
- Authentication enforcement.
- Rate limiting.
- Routing.
- Request-size limits.
- WAF controls.

Do not put all business orchestration into the gateway.

A backend-for-frontend can shape data for a specific client, reducing chatty calls. It should not become an unowned duplicate domain layer.

## 32.5 Read replicas

Read replicas can scale reads, but replication lag creates stale results. Never route a read-after-write workflow to a lagging replica unless the user experience tolerates it.

Strategies:

- Primary stickiness after writes.
- Version/timestamp checks.
- Read from primary for critical state.
- Event-driven projections with explicit eventual consistency.

## 32.6 Sharding

Sharding partitions data across databases. Choose a shard key that:

- Distributes load.
- Supports common queries.
- Minimizes cross-shard operations.
- Remains stable.

Tenant ID is often useful in B2B systems. Cross-tenant analytics then requires separate pipelines.

Sharding adds routing, resharding, backup, migration, and transaction complexity. Delay it until evidence requires it.

## 32.7 Data consistency models

- **Strong consistency:** Reads observe committed writes according to system guarantees.
- **Eventual consistency:** Replicas/projections converge later.
- **Read-your-writes:** A client sees its own updates.
- **Monotonic reads:** A client does not move backward in observed state.

Document consistency per API. “Eventually consistent” should include expected time and conflict behavior.

## 32.8 Backpressure

Backpressure communicates or enforces that consumers cannot accept unlimited work.

Mechanisms:

- Bounded queues.
- `429` responses.
- Concurrency semaphores.
- Broker consumer prefetch limits.
- Streaming flow control.
- Autoscaling with queue depth.
- Load shedding.

Without backpressure, queues move from memory to database to network until the whole system saturates.

## 32.9 Cost architecture

Cost drivers:

- Always-on replica baseline.
- Database tier and connections.
- Egress.
- Log volume.
- Trace sampling.
- Cache memory.
- Queue retention.
- Cross-region replication.
- Build and test minutes.

Performance optimizations can raise cost. A senior design considers cost per request and operational labor, not only latency.

## 32.10 Decision framework

For each architectural choice, document:

```text
Context
Constraints
Options
Chosen option
Why
Trade-offs
Failure modes
Migration path
Signals that require revisiting
```

> 💡 **Pro Tip:** Prefer architectures with reversible decisions. Delay expensive one-way commitments until constraints are proven.

---
# Part VI — Real-World Reference Architecture

# 33. Project: Production Order Management API

## 33.1 Project brief

Build a multi-tenant order management service for a B2B commerce platform.

### Functional requirements

- Create and retrieve orders.
- Reserve inventory.
- Support idempotent order creation.
- Cancel eligible orders.
- Expose cursor-paginated order lists.
- Publish order lifecycle events.
- Authenticate through OIDC bearer tokens.
- Enforce tenant isolation and role permissions.
- Generate asynchronous CSV exports.
- Maintain an audit trail.

### Non-functional requirements

- 99.9% monthly availability objective.
- p95 read latency below 250 ms under normal load.
- No duplicate orders from client retries.
- No cross-tenant access.
- Zero-downtime routine deployments.
- Point-in-time database recovery.
- Structured logs, metrics, and distributed traces.
- Horizontally scalable API and worker processes.

## 33.2 Context diagram

```text
                        ┌────────────────────┐
                        │ Web / Mobile / ERP │
                        └─────────┬──────────┘
                                  │ HTTPS + OIDC token
                                  ▼
                        ┌────────────────────┐
                        │ Gateway / WAF      │
                        └─────────┬──────────┘
                                  │
                                  ▼
┌─────────────────┐     ┌────────────────────┐     ┌─────────────────┐
│ Identity        │◄────│ FastAPI Orders API │────►│ Inventory API   │
│ Provider        │ JWKS│                    │ HTTP│                 │
└─────────────────┘     └───┬────────┬───────┘     └─────────────────┘
                            │        │
                       SQL  │        │ outbox/jobs
                            ▼        ▼
                     ┌──────────┐  ┌──────────────┐
                     │PostgreSQL│  │ Broker/Queue │
                     └──────────┘  └──────┬───────┘
                                         │
                                         ▼
                                  ┌──────────────┐
                                  │ Worker       │
                                  │ exports/events│
                                  └──────┬───────┘
                                         │
                                         ▼
                                  ┌──────────────┐
                                  │Object Storage│
                                  └──────────────┘
```

## 33.3 Component responsibilities

| Component | Responsibility |
|---|---|
| Gateway/WAF | TLS, body limits, coarse rate limiting, threat filtering |
| Orders API | HTTP contract, authorization, use-case orchestration |
| PostgreSQL | Orders, line items, idempotency records, outbox, jobs, audit facts |
| Inventory API | Inventory ownership and reservation |
| Broker | Durable asynchronous delivery |
| Worker | Outbox publishing, export generation, retryable jobs |
| Object storage | Durable generated files |
| OIDC provider | Authentication and token issuance |

## 33.4 Core domain model

```text
Order
├── id
├── tenant_id
├── customer_id
├── status: pending | confirmed | cancelled
├── version
├── total_cents
├── created_at
└── items[]
    ├── sku
    ├── quantity
    └── unit_price_cents
```

State transitions:

```text
pending ──confirm──► confirmed
   │
   └──cancel──────► cancelled

confirmed ──cancel only if policy permits──► cancelled
```

Domain entity sketch:

```python
from dataclasses import dataclass, field
from enum import StrEnum
from uuid import UUID, uuid4


class OrderStatus(StrEnum):
    PENDING = "pending"
    CONFIRMED = "confirmed"
    CANCELLED = "cancelled"


@dataclass(frozen=True)
class OrderItem:
    sku: str
    quantity: int
    unit_price_cents: int

    def __post_init__(self) -> None:
        if self.quantity <= 0:
            raise InvalidQuantityError(self.quantity)
        if self.unit_price_cents < 0:
            raise InvalidPriceError(self.unit_price_cents)

    @property
    def subtotal_cents(self) -> int:
        return self.quantity * self.unit_price_cents


@dataclass
class Order:
    tenant_id: UUID
    customer_id: UUID
    items: list[OrderItem]
    id: UUID = field(default_factory=uuid4)
    status: OrderStatus = OrderStatus.PENDING
    version: int = 1
    events: list[object] = field(default_factory=list, repr=False)

    @property
    def total_cents(self) -> int:
        return sum(item.subtotal_cents for item in self.items)

    def confirm(self) -> None:
        if self.status is not OrderStatus.PENDING:
            raise InvalidOrderTransitionError(self.status, "confirmed")
        self.status = OrderStatus.CONFIRMED
        self.version += 1
        self.events.append(OrderConfirmed(order_id=self.id))

    def cancel(self) -> None:
        if self.status is OrderStatus.CANCELLED:
            return
        self.status = OrderStatus.CANCELLED
        self.version += 1
        self.events.append(OrderCancelled(order_id=self.id))
```

The domain object does not import FastAPI or SQLAlchemy.

## 33.5 API contract

| Method | Path | Purpose | Success |
|---|---|---|---:|
| POST | `/v1/orders` | Create an order idempotently | 201 |
| GET | `/v1/orders/{id}` | Read one visible order | 200 |
| GET | `/v1/orders` | Cursor-paginated list | 200 |
| POST | `/v1/orders/{id}/cancellations` | Cancel an order | 201/200 |
| POST | `/v1/order-exports` | Start export job | 202 |
| GET | `/v1/jobs/{id}` | Read job status | 200 |
| GET | `/live` | Liveness | 200 |
| GET | `/ready` | Readiness | 200/503 |

## 33.6 Pydantic schemas

```python
from datetime import datetime
from typing import Annotated
from uuid import UUID

from pydantic import BaseModel, ConfigDict, Field, StringConstraints

Sku = Annotated[
    str,
    StringConstraints(
        strip_whitespace=True,
        to_upper=True,
        pattern=r"^[A-Z0-9][A-Z0-9._-]{2,39}$",
    ),
]


class OrderItemCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")

    sku: Sku
    quantity: int = Field(ge=1, le=10_000)


class OrderCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")

    customer_id: UUID
    items: list[OrderItemCreate] = Field(min_length=1, max_length=100)


class OrderItemRead(BaseModel):
    sku: str
    quantity: int
    unit_price_cents: int
    subtotal_cents: int


class OrderRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    customer_id: UUID
    status: OrderStatus
    total_cents: int
    version: int
    created_at: datetime
    items: list[OrderItemRead]


class OrderPage(BaseModel):
    items: list[OrderRead]
    next_cursor: str | None
```

## 33.7 Folder structure

```text
app/
├── main.py
├── bootstrap.py
├── core/
│   ├── config.py
│   ├── errors.py
│   ├── logging.py
│   ├── security.py
│   └── telemetry.py
├── api/
│   ├── dependencies.py
│   ├── error_handlers.py
│   ├── middleware.py
│   ├── router.py
│   └── routes/
│       ├── operations.py
│       ├── orders.py
│       └── jobs.py
├── modules/
│   ├── orders/
│   │   ├── domain.py
│   │   ├── events.py
│   │   ├── commands.py
│   │   ├── service.py
│   │   ├── ports.py
│   │   ├── schemas.py
│   │   ├── models.py
│   │   ├── repository.py
│   │   └── queries.py
│   ├── idempotency/
│   │   ├── models.py
│   │   └── service.py
│   ├── jobs/
│   │   ├── models.py
│   │   ├── service.py
│   │   └── worker.py
│   └── outbox/
│       ├── models.py
│       └── publisher.py
├── infrastructure/
│   ├── database.py
│   ├── cache.py
│   ├── messaging.py
│   ├── object_storage.py
│   └── inventory_client.py
└── migrations/

tests/
├── unit/modules/orders/
├── integration/repositories/
├── integration/api/
├── contract/inventory/
└── end_to_end/
```

## 33.8 Create-order data flow

```text
1. Gateway validates coarse limits
2. FastAPI authenticates token
3. Dependency resolves principal and tenant
4. Request body validates as OrderCreate
5. Idempotency service reserves key
6. Order service loads product prices / reserves inventory
7. Transaction inserts order + items + outbox event
8. Idempotency record stores response
9. API returns 201
10. Outbox publisher emits order.created.v1
```

Detailed sequence:

```text
Client      API       Idempotency      Inventory      PostgreSQL      Outbox Worker
  │          │             │               │               │              │
  │ POST     │             │               │               │              │
  ├─────────►│             │               │               │              │
  │          ├─reserve────►│               │               │              │
  │          │◄─new────────┤               │               │              │
  │          ├────────────reserve─────────►│               │              │
  │          │◄────────price/reservation───┤               │              │
  │          ├────────transaction insert─────────────────►│              │
  │          │◄──────────────commit───────────────────────┤              │
  │          ├─store response►│                            │              │
  │◄──201────┤             │                               │              │
  │          │             │                               │◄─poll/claim──┤
  │          │             │                               ├──event──────►│
```

## 33.9 Idempotency implementation

Database table:

```sql
CREATE TABLE idempotency_records (
    tenant_id UUID NOT NULL,
    key TEXT NOT NULL,
    endpoint TEXT NOT NULL,
    request_hash TEXT NOT NULL,
    state TEXT NOT NULL,
    status_code INTEGER,
    response_headers JSONB,
    response_body JSONB,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at TIMESTAMPTZ NOT NULL,
    PRIMARY KEY (tenant_id, endpoint, key)
);
```

Algorithm:

```python
class IdempotencyService:
    async def begin(
        self,
        tenant_id: UUID,
        endpoint: str,
        key: str,
        request_hash: str,
    ) -> IdempotencyDecision:
        # INSERT ... ON CONFLICT and lock/read existing record.
        ...
```

Possible decisions:

- `PROCEED`: caller owns new processing.
- `REPLAY`: return stored response.
- `IN_PROGRESS`: another request is still processing; return conflict or wait briefly.
- `MISMATCH`: same key, different request fingerprint; return 409.

The response should be stored atomically enough to avoid creating the order but losing the idempotency result. One approach places both records in the same database transaction where feasible.

## 33.10 Application service

```python
from dataclasses import dataclass
from uuid import UUID


@dataclass(frozen=True)
class CreateOrderItem:
    sku: str
    quantity: int


@dataclass(frozen=True)
class CreateOrder:
    tenant_id: UUID
    customer_id: UUID
    items: list[CreateOrderItem]


class OrderService:
    def __init__(
        self,
        uow_factory: "UnitOfWorkFactory",
        inventory: "InventoryGateway",
    ) -> None:
        self.uow_factory = uow_factory
        self.inventory = inventory

    async def create(self, command: CreateOrder) -> Order:
        priced_items = await self.inventory.reserve(
            tenant_id=command.tenant_id,
            items=command.items,
        )

        order = Order(
            tenant_id=command.tenant_id,
            customer_id=command.customer_id,
            items=[
                OrderItem(
                    sku=item.sku,
                    quantity=item.quantity,
                    unit_price_cents=item.unit_price_cents,
                )
                for item in priced_items
            ],
        )
        order.events.append(OrderCreated.from_order(order))

        try:
            async with self.uow_factory() as uow:
                await uow.orders.add(order)
                await uow.outbox.add_all(order.events)
                await uow.commit()
        except Exception:
            # A durable compensation command may be required; direct release
            # depends on the inventory reservation protocol.
            await self.inventory.release_best_effort(order.id)
            raise

        return order
```

This simplified flow exposes an important distributed transaction problem. Better inventory designs may use reservation IDs with expiry, a saga, or event-driven confirmation rather than a best-effort immediate compensation.

## 33.11 Inventory integration trade-off

### Option A: synchronous reservation before order commit

Advantages:

- Immediate response.
- Simple client contract.

Risks:

- Inventory succeeds but order commit fails.
- Holds API latency to dependency latency.
- Requires compensation/idempotency.

### Option B: create pending order, reserve asynchronously

Advantages:

- Decoupled availability.
- Durable workflow.

Risks:

- Eventual outcome.
- Client must understand pending/failed states.
- More workflow infrastructure.

For high-volume commerce, Option B is often more resilient. For a simpler internal B2B workflow with reliable inventory and strict response needs, Option A may be acceptable with strong idempotency and compensation.

## 33.12 Repository mapping

```python
class SqlAlchemyOrderRepository:
    def __init__(self, session: AsyncSession) -> None:
        self.session = session

    async def add(self, order: Order) -> None:
        row = OrderRow(
            id=order.id,
            tenant_id=order.tenant_id,
            customer_id=order.customer_id,
            status=order.status,
            total_cents=order.total_cents,
            version=order.version,
            items=[
                OrderItemRow(
                    sku=item.sku,
                    quantity=item.quantity,
                    unit_price_cents=item.unit_price_cents,
                )
                for item in order.items
            ],
        )
        self.session.add(row)

    async def get(self, tenant_id: UUID, order_id: UUID) -> Order | None:
        statement = (
            select(OrderRow)
            .options(selectinload(OrderRow.items))
            .where(
                OrderRow.tenant_id == tenant_id,
                OrderRow.id == order_id,
            )
        )
        row = await self.session.scalar(statement)
        return map_to_domain(row) if row else None
```

## 33.13 Endpoint implementation

```python
from typing import Annotated

from fastapi import APIRouter, Header, status

router = APIRouter(prefix="/v1/orders", tags=["orders"])


@router.post("", response_model=OrderRead, status_code=status.HTTP_201_CREATED)
async def create_order(
    payload: OrderCreate,
    idempotency_key: Annotated[str, Header(alias="Idempotency-Key")],
    principal: PrincipalDep,
    service: OrderServiceDep,
    idempotency: IdempotencyServiceDep,
) -> OrderRead:
    fingerprint = request_fingerprint(payload)
    decision = await idempotency.begin(
        tenant_id=principal.tenant_id,
        endpoint="POST:/v1/orders",
        key=idempotency_key,
        request_hash=fingerprint,
    )

    if decision.is_replay:
        return OrderRead.model_validate(decision.response_body)
    if decision.is_mismatch:
        raise IdempotencyKeyMismatchError(idempotency_key)
    if decision.is_in_progress:
        raise RequestAlreadyInProgressError(idempotency_key)

    command = CreateOrder(
        tenant_id=principal.tenant_id,
        customer_id=payload.customer_id,
        items=[CreateOrderItem(**item.model_dump()) for item in payload.items],
    )
    order = await service.create(command)
    response = OrderRead.model_validate(order)
    await idempotency.complete(decision.record_id, 201, response.model_dump(mode="json"))
    return response
```

In a strict design, order insertion and idempotency completion should share a transaction. The example separates them for readability; production implementation must close the crash window.

## 33.14 Cursor query service

```python
@dataclass(frozen=True)
class OrderCursor:
    created_at: datetime
    order_id: UUID


class OrderQueryService:
    async def list_orders(
        self,
        tenant_id: UUID,
        limit: int,
        after: OrderCursor | None,
    ) -> tuple[list[OrderRead], OrderCursor | None]:
        statement = select(OrderRow).where(OrderRow.tenant_id == tenant_id)

        if after:
            statement = statement.where(
                tuple_(OrderRow.created_at, OrderRow.id)
                < tuple_(after.created_at, after.order_id)
            )

        statement = statement.order_by(
            OrderRow.created_at.desc(),
            OrderRow.id.desc(),
        ).limit(limit + 1)

        rows = list((await self.session.scalars(statement)).all())
        has_more = len(rows) > limit
        visible = rows[:limit]
        next_cursor = (
            OrderCursor(visible[-1].created_at, visible[-1].id)
            if has_more and visible
            else None
        )
        return [map_read_model(row) for row in visible], next_cursor
```

The cursor should be encoded and signed or validated to prevent tampering.

## 33.15 Export workflow

```text
POST /v1/order-exports
  ↓ validate filters and permission
Insert job row: queued
Insert outbox message: export.requested.v1
  ↓
Worker claims job
Streams query in batches
Writes CSV multipart upload to object storage
Marks job succeeded with object key
  ↓
GET /v1/jobs/{id}
Returns short-lived signed download URL
```

Do not generate a million-row CSV inside a normal request transaction.

## 33.16 Observability design

### Metrics

- `http_server_requests_total{route,method,status}`.
- `http_server_request_duration_seconds` histogram.
- `db_pool_wait_seconds`.
- `inventory_requests_total{outcome}`.
- `idempotency_decisions_total{decision}`.
- `outbox_backlog`.
- `job_duration_seconds{type,outcome}`.
- `order_creation_total{outcome}`.

### Trace spans

```text
POST /v1/orders
├── auth.verify
├── idempotency.reserve
├── inventory.reserve
├── db.transaction
│   ├── order.insert
│   └── outbox.insert
└── idempotency.complete
```

### Logs

Log state transitions and failures, not every line item payload. Include tenant ID only if policy allows and avoid sensitive customer fields.

## 33.17 Security controls

- Token issuer/audience/signature validation.
- `orders:create`, `orders:read`, and `orders:cancel` scopes.
- Tenant ID derived from principal.
- Request size and item-count limits.
- Idempotency key length/format limits.
- No arbitrary sort SQL.
- Object storage URLs short-lived and tenant-bound.
- Audit record for cancellation and export requests.
- Database role cannot manage schema.
- Worker identity separate from API identity.

## 33.18 Deployment model

```text
Kubernetes namespace: orders-prod
├── orders-api Deployment (3–20 replicas)
├── orders-worker Deployment (2–20 replicas)
├── migration Job per release
├── Service + Ingress
├── ConfigMap + external secret references
├── HPA for API (RPS/CPU)
├── HPA for workers (queue depth)
├── PodDisruptionBudget
└── NetworkPolicy
```

Use managed PostgreSQL, broker, and object storage when the organization benefits from reduced operational burden.

## 33.19 Development workflow

```text
1. Pull latest main
2. Start dependencies with Docker Compose
3. Run migrations
4. Implement domain/application behavior first
5. Add repository integration
6. Add API mapping
7. Add unit + integration + security tests
8. Regenerate/check OpenAPI
9. Run lint, type check, and tests
10. Open review with migration and rollout notes
```

## 33.20 Release plan for a new required field

Suppose `purchase_order_number` becomes required.

Safe rollout:

1. Add nullable database column.
2. Add optional API field and begin writing it.
3. Backfill or define legacy behavior.
4. Measure clients sending the field.
5. Announce requirement/deprecation.
6. Make API field required in a new major version or after compatibility window.
7. Add database `NOT NULL` only when all writers comply.

## 33.21 Failure-mode review

| Failure | Expected behavior |
|---|---|
| Client retries POST after timeout | Same idempotent response; no duplicate order |
| Inventory times out | Bounded retry if safe; stable 503 or pending workflow |
| DB commit fails | No success response; reservation compensated or expires |
| Outbox broker unavailable | Order commit succeeds; backlog grows; publisher retries |
| One API pod dies | Load balancer routes to healthy replicas |
| Worker processes event twice | Consumer deduplicates by event ID |
| Cross-tenant ID requested | 404 or policy-defined denial; audit if suspicious |
| Export too large | Async job, bounded batches, object storage |
| Database restore needed | Restore drill follows tested RTO/RPO procedure |

## 33.22 Definition of done

A feature is not complete until:

- Contract and error behavior are documented.
- Authorization is tested.
- Transaction and retry semantics are reviewed.
- Migrations are backward compatible.
- Logs/metrics/traces support diagnosis.
- Load and failure behavior are understood.
- Runbook is updated.
- Rollout and rollback/roll-forward plans exist.

> 📌 **Remember:** The reference architecture is a decision template, not a universal blueprint. Remove components that do not solve a real requirement.

---
# Part VII — Career and Daily Reference

# 34. Interview Preparation

## 34.1 Important concepts to master

A strong FastAPI interview discussion should cover:

- ASGI and request lifecycle.
- `async def` versus `def`.
- Pydantic input/output models.
- Dependency injection and `yield` cleanup.
- Lifespan resources.
- Authentication versus authorization.
- SQLAlchemy sessions and transaction boundaries.
- Response models as security boundaries.
- Testing with dependency overrides and real databases.
- Worker processes and connection pools.
- Containers, health probes, and graceful shutdown.
- Timeouts, retries, idempotency, and backpressure.
- Logs, metrics, traces, and SLOs.
- Backward-compatible migrations and rolling deployments.

## 34.2 Frequently asked questions

### Q1. What is FastAPI?

FastAPI is an ASGI framework for Python APIs. It integrates Python type annotations with Pydantic validation and serialization, Starlette’s web capabilities, and automatic OpenAPI generation.

### Q2. Why is FastAPI considered high-performance?

It uses an ASGI stack and efficient validation/serialization components. More importantly, async I/O lets a worker handle other tasks while waiting on I/O. Real performance still depends on database queries, external calls, serialization, and deployment configuration.

### Q3. What is ASGI?

ASGI is an asynchronous server/application interface supporting HTTP, WebSockets, and lifespan events. The ASGI server receives network traffic and invokes the application using event-based `scope`, `receive`, and `send` callables.

### Q4. When should an endpoint use `async def`?

Use it when calling async-compatible libraries with `await`. Do not place blocking I/O or CPU-heavy work directly in the event loop. A synchronous endpoint can be appropriate for blocking libraries because Starlette runs it in a thread pool.

### Q5. What happens if `time.sleep()` is called inside `async def`?

It blocks the event-loop thread, preventing unrelated coroutines in that worker from progressing. Use `await asyncio.sleep()` for async waiting or offload blocking work.

### Q6. What is FastAPI dependency injection?

A system where functions or callables declare dependencies using `Depends` or `Security`. FastAPI resolves a dependency graph, validates dependency parameters, caches results per request by default, and handles cleanup for `yield` dependencies.

### Q7. Why use `Annotated`?

`Annotated` combines a Python type with FastAPI metadata cleanly and enables reusable aliases such as `SessionDep` or `PrincipalDep`.

### Q8. What is the difference between lifespan and startup events?

Lifespan uses an async context manager to combine startup and shutdown resource management. It is the recommended modern pattern and makes ownership/cleanup explicit.

### Q9. Why separate request and response models?

Inputs and outputs have different security and lifecycle requirements. Separate models prevent secret leakage, allow distinct required fields, and decouple public contracts from persistence structures.

### Q10. What does `response_model` do?

It documents, validates, serializes, and filters output according to the declared schema. Filtering is important for preventing accidental field exposure.

### Q11. How are validation errors handled?

FastAPI parses inputs according to declared types and Pydantic models. Invalid request data normally returns a structured 422 response. Teams can register a custom `RequestValidationError` handler for a standardized contract.

### Q12. How do you manage a database session?

Create the engine and session factory once per process, then create a session per request or transaction through a `yield` dependency. Do not share one mutable session across concurrent requests.

### Q13. Is an `AsyncSession` safe to share between tasks?

No. It represents mutable transactional state. Use a separate session for each independent concurrent transaction.

### Q14. How do you prevent N+1 queries?

Use explicit eager loading such as `selectinload`, purpose-built joins/projections, or batched queries. Detect it through query logging, tracing, and integration tests.

### Q15. How should transactions be scoped?

Around one coherent consistency boundary. Avoid keeping transactions open across slow remote calls unless required. Make commit/rollback ownership explicit in the application service or unit of work.

### Q16. How do you test FastAPI dependencies?

Use `app.dependency_overrides` to replace boundary dependencies. Clear overrides after each test. For persistence behavior, use integration tests with the production database engine family.

### Q17. `TestClient` or HTTPX `AsyncClient`?

`TestClient` is convenient for synchronous tests. `AsyncClient` with ASGI transport is useful when the test or dependencies are async. Lifespan must be managed correctly in either setup.

### Q18. How do multiple workers affect state?

Each worker is a separate process with independent memory, event loop, caches, and connection pools. In-memory state is not shared. Durable or distributed state belongs in external systems.

### Q19. What is the best worker count?

There is no universal formula. Measure CPU, memory, event-loop lag, request mix, and database connection capacity. In orchestrated environments, one worker per container is often simple, but multiple workers can be appropriate.

### Q20. How do you handle long-running work?

Return a job resource, persist the work request, send it to a durable queue, process it in workers, and expose status/result retrieval. In-process background tasks are not suitable for critical long jobs.

### Q21. How do you secure JWT authentication?

Verify signature, allowed algorithms, issuer, audience, expiry, and key rotation. Do not trust decoded claims without verification. Then apply separate resource-level authorization.

### Q22. What is horizontal privilege escalation?

A user changes an identifier to access another user’s or tenant’s resource. Prevent it by scoping every resource query and authorization decision to the trusted principal/tenant context.

### Q23. How do you implement idempotent POST?

Require an idempotency key, atomically reserve it with a request fingerprint, execute once, store the result, replay identical retries, and reject key reuse with a different payload.

### Q24. What is graceful shutdown?

Stop receiving new traffic, let in-flight requests finish within a deadline, close clients and pools, and exit. Readiness, proxy draining, server signal handling, and platform grace periods must be aligned.

### Q25. How do you avoid breaking clients?

Use additive API evolution, compatibility checks, explicit versioning for breaking changes, deprecation telemetry, expand/contract database migrations, and mixed-version rollout testing.

## 34.3 Scenario-based questions

### Scenario 1: The API is fast locally but slow in production

Strong discussion points:

- Compare p95/p99, not only averages.
- Break down traces into pool wait, SQL, upstream, serialization, and queueing.
- Check proxy and network latency.
- Inspect CPU throttling and event-loop lag.
- Check N+1 queries and production data volume.
- Compare connection-pool configuration and replicas.
- Reproduce with a production-like load profile.

### Scenario 2: Duplicate payments appear after client timeouts

Strong discussion points:

- Network timeout does not prove server failure.
- Require idempotency keys.
- Persist request fingerprint and outcome.
- Make payment-provider call itself idempotent.
- Store provider transaction ID uniquely.
- Reconcile uncertain outcomes.
- Never fix only by increasing timeout.

### Scenario 3: Database reports too many connections after scaling

Strong discussion points:

- Pool size multiplies by workers and replicas.
- Include overflow and migration/admin clients.
- Reduce per-worker pool, use one worker per pod, or use a pooler.
- Investigate connection leaks and long transactions.
- Autoscaling must respect downstream capacity.

### Scenario 4: A route occasionally returns 500 after the session closes

Strong discussion points:

- ORM object is being serialized after session cleanup.
- Lazy relationship access triggers I/O.
- Eager-load required relationships.
- Map to a DTO/response model before closing the session.
- Avoid returning persistence objects as uncontrolled public contracts.

### Scenario 5: A background email sometimes disappears

Strong discussion points:

- FastAPI `BackgroundTasks` is process-local and not durable.
- Process termination can lose the task.
- Persist an outbox/job and process through a durable worker.
- Add retries, dead-letter handling, and delivery observability.

### Scenario 6: One tenant can see another tenant’s order

Strong discussion points:

- Critical authorization incident.
- Contain and audit immediately.
- Scope repository queries by trusted tenant context.
- Add database constraints/RLS where appropriate.
- Add negative cross-tenant tests.
- Review logs and notify according to incident policy.

### Scenario 7: Kubernetes keeps restarting all pods during a database incident

Strong discussion points:

- Liveness probe incorrectly depends on database health.
- A transient dependency failure triggers restart storms.
- Liveness should test process health; readiness can reflect dependency ability.
- Add bounded timeouts and avoid synchronized probe load.

### Scenario 8: A new release fails during rolling deployment

Strong discussion points:

- Old and new versions coexist.
- Check schema, message, cache, and configuration compatibility.
- Use expand/contract migrations.
- Build once and identify exact image digest.
- Canary with telemetry.
- Decide rollback versus roll-forward based on data compatibility.

### Scenario 9: CPU is low but latency is high

Strong discussion points:

- Waiting on database pool, locks, upstream I/O, or queue.
- Event-loop blocked by synchronous I/O can sometimes show moderate CPU.
- Inspect saturation metrics and traces.
- Check timeouts/retries and connection exhaustion.

### Scenario 10: Design a large CSV export

Strong discussion points:

- Create asynchronous job.
- Stream database rows in batches outside a long transaction.
- Write multipart to object storage.
- Track status and progress.
- Return short-lived signed URL.
- Apply tenant authorization, quotas, retention, and audit logging.

## 34.4 Senior engineer discussion points

A senior candidate should discuss trade-offs rather than recite defaults:

- Why a modular monolith may be safer than early microservices.
- Why response filtering is a security control.
- Why retries can amplify outages.
- Why async does not solve CPU-bound work.
- Why database constraints are still required after Pydantic validation.
- Why readiness and liveness must differ.
- Why idempotency is a persistence problem, not only a header.
- Why event delivery requires duplicate handling.
- Why rollback may be impossible after incompatible data changes.
- How SLOs influence architecture and alerting.

## 34.5 Practical interview exercise

**Prompt:** Build `POST /v1/accounts` with email uniqueness, secure password storage, validation, tests, and production considerations.

Expected solution outline:

1. `AccountCreate` and `AccountRead` models; no password in output.
2. Normalize email according to defined policy.
3. Hash password with a modern password-hashing library.
4. Unique database constraint on normalized email.
5. Translate integrity error to 409 without account leakage beyond policy.
6. Service owns transaction.
7. Tests for valid create, duplicate race, invalid input, and secret omission.
8. Rate limits and abuse prevention.
9. Structured audit/security event without password data.
10. Backward-compatible migration and deployment plan.

> 💡 **Pro Tip:** In interviews, state assumptions explicitly and identify where business policy changes the technical answer.

---

# 35. FastAPI Cheat Sheets

## 35.1 Installation and run commands

```bash
# Create environment and install
uv init
uv add "fastapi[standard]" pydantic-settings
uv add sqlalchemy asyncpg alembic
uv add --dev pytest pytest-asyncio httpx ruff mypy

# Development
fastapi dev app/main.py
uvicorn app.main:app --reload

# Production
fastapi run app/main.py --host 0.0.0.0 --port 8000
uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4

# Quality
ruff format .
ruff check .
mypy app
pytest -q
pytest --cov=app

# Database
alembic revision --autogenerate -m "add orders"
alembic upgrade head
alembic downgrade -1
alembic current
alembic history
```

## 35.2 Minimal application

```python
from fastapi import FastAPI

app = FastAPI(title="API", version="1.0.0")


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}
```

## 35.3 Router

```python
from fastapi import APIRouter

router = APIRouter(prefix="/v1/items", tags=["items"])


@router.get("")
async def list_items(): ...


@router.get("/{item_id}")
async def get_item(item_id: str): ...


# main.py
app.include_router(router)
```

## 35.4 Parameter patterns

```python
from typing import Annotated, Literal
from fastapi import Header, Path, Query


@router.get("/{item_id}")
async def get_item(
    item_id: Annotated[int, Path(gt=0)],
    limit: Annotated[int, Query(ge=1, le=100)] = 20,
    sort: Literal["created_at", "name"] = "created_at",
    request_id: Annotated[str | None, Header(alias="X-Request-ID")] = None,
):
    ...
```

## 35.5 Pydantic model patterns

```python
from pydantic import BaseModel, ConfigDict, Field, field_validator


class ItemCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")

    name: str = Field(min_length=1, max_length=120)
    quantity: int = Field(ge=1)

    @field_validator("name")
    @classmethod
    def normalize_name(cls, value: str) -> str:
        return " ".join(value.split())


class ItemRead(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: str
    name: str
    quantity: int
```

## 35.6 Partial update

```python
class ItemPatch(BaseModel):
    model_config = ConfigDict(extra="forbid")

    name: str | None = None
    quantity: int | None = Field(default=None, ge=1)


changes = payload.model_dump(exclude_unset=True)
```

## 35.7 Dependency pattern

```python
from collections.abc import AsyncIterator
from typing import Annotated

from fastapi import Depends


async def get_session() -> AsyncIterator[AsyncSession]:
    async with SessionFactory() as session:
        yield session


SessionDep = Annotated[AsyncSession, Depends(get_session)]
```

## 35.8 Lifespan pattern

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager

from fastapi import FastAPI


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    app.state.client = create_client()
    try:
        yield
    finally:
        await app.state.client.aclose()


app = FastAPI(lifespan=lifespan)
```

## 35.9 Error pattern

```python
from fastapi import HTTPException, status

raise HTTPException(
    status_code=status.HTTP_404_NOT_FOUND,
    detail="Resource not found",
)
```

Central handler:

```python
@app.exception_handler(DomainError)
async def handle_domain_error(request: Request, exc: DomainError):
    return JSONResponse(
        status_code=409,
        content={
            "title": "Conflict",
            "status": 409,
            "code": exc.code,
            "request_id": request.state.request_id,
        },
    )
```

## 35.10 Security dependency

```python
from fastapi.security import OAuth2PasswordBearer

oauth2 = OAuth2PasswordBearer(tokenUrl="/v1/auth/token")


async def get_principal(
    token: Annotated[str, Depends(oauth2)],
) -> Principal:
    return verifier.verify(token)


PrincipalDep = Annotated[Principal, Depends(get_principal)]
```

## 35.11 SQLAlchemy async patterns

```python
engine = create_async_engine(
    settings.database_url,
    pool_pre_ping=True,
)
SessionFactory = async_sessionmaker(engine, expire_on_commit=False)
```

```python
statement = select(ItemRow).where(
    ItemRow.tenant_id == tenant_id,
    ItemRow.id == item_id,
)
item = await session.scalar(statement)
```

```python
async with session.begin():
    session.add(row)
    await session.flush()
```

```python
statement = select(OrderRow).options(selectinload(OrderRow.items))
```

## 35.12 Testing patterns

```python
from fastapi.testclient import TestClient

with TestClient(app) as client:
    response = client.get("/health")
    assert response.status_code == 200
```

```python
@pytest.mark.anyio
async def test_async(app):
    async with AsyncClient(
        transport=ASGITransport(app=app),
        base_url="http://test",
    ) as client:
        response = await client.get("/health")
```

```python
app.dependency_overrides[get_service] = lambda: fake_service
try:
    ...
finally:
    app.dependency_overrides.clear()
```

## 35.13 Status-code reference

| Code | Meaning | Typical FastAPI use |
|---:|---|---|
| 200 | OK | Successful read/action |
| 201 | Created | New resource |
| 202 | Accepted | Async job accepted |
| 204 | No Content | Successful delete/update without body |
| 400 | Bad Request | Semantic request problem |
| 401 | Unauthorized | Missing/invalid authentication |
| 403 | Forbidden | Insufficient authorization |
| 404 | Not Found | Resource unavailable/not visible |
| 409 | Conflict | Duplicate/state conflict |
| 412 | Precondition Failed | ETag/version precondition failed |
| 413 | Content Too Large | Upload/body too large |
| 415 | Unsupported Media Type | Invalid content type |
| 422 | Unprocessable Content | Request validation failure |
| 429 | Too Many Requests | Rate limited |
| 500 | Internal Server Error | Unexpected defect |
| 502 | Bad Gateway | Invalid upstream response |
| 503 | Service Unavailable | Temporary dependency/service failure |
| 504 | Gateway Timeout | Upstream deadline exceeded at gateway |

## 35.14 HTTP design reference

```text
GET    /resources              list
POST   /resources              create
GET    /resources/{id}         retrieve
PUT    /resources/{id}         replace
PATCH  /resources/{id}         partial update
DELETE /resources/{id}         delete
POST   /resources/{id}/actions create action sub-resource when useful
```

Use nouns, stable identifiers, bounded pagination, consistent errors, and documented idempotency.

## 35.15 Production checklist

```text
[ ] App factory and lifespan resources
[ ] Typed validated settings
[ ] Non-root container
[ ] Locked dependencies
[ ] Authentication and object-level authorization
[ ] Input, output, and error models
[ ] Database constraints and migrations
[ ] Explicit transaction ownership
[ ] Timeouts on all remote calls
[ ] Retry policy only for safe operations
[ ] Idempotency for retried writes
[ ] Structured logs with request/trace ID
[ ] RED metrics and dependency spans
[ ] Liveness, readiness, startup probes
[ ] Unit, integration, contract, security tests
[ ] Graceful shutdown
[ ] Backups and tested restore
[ ] Runbook and ownership
```

## 35.16 Debugging tips

| Symptom | First checks |
|---|---|
| 422 | Request schema, aliases, content type, omitted vs null |
| 500 during response | Response-model mismatch, ORM lazy load, serialization |
| Slow async app | Blocking calls, pool wait, upstream timeout, event-loop lag |
| Too many DB connections | Replicas × workers × pool size, leaks, long transactions |
| CORS error | Exact origin, preflight, credentials, error middleware |
| Duplicate writes | Retries, missing idempotency, queue redelivery |
| Memory growth | caches, uploads, WebSockets, long-lived sessions, tasks |
| Readiness flaps | slow/unbounded dependency checks, pool exhaustion |
| 502/504 | proxy logs, app access logs, timeout alignment |
| Works locally only | config, proxy headers, filesystem, database differences |

## 35.17 Architectural decision quick guide

| Problem | Default starting point |
|---|---|
| Small CRUD API | Feature modules + service + SQLAlchemy |
| Durable background work | Queue + worker + job resource |
| Critical event publication | Transactional outbox |
| High-volume reads | Query service + indexes + cache only if measured |
| Multi-tenant B2B | Trusted tenant context + scoped queries + isolation tests |
| Large files | Object storage signed URLs |
| Real-time one-way updates | SSE |
| Bidirectional messaging | WebSockets + distributed broker |
| Breaking schema change | Expand/contract migration |
| Retryable financial POST | Durable idempotency key |

---

# 36. Learning Roadmap

## Beginner → Build correct APIs

### Learn

- Python functions, classes, exceptions, context managers, and type hints.
- Virtual environments and dependency management.
- HTTP methods, status codes, headers, JSON, and REST fundamentals.
- FastAPI routes and automatic docs.
- Pydantic request/response models.
- Path, query, header, and body parameters.
- Basic errors and testing.

### Build

1. **Todo API**
   - CRUD operations.
   - Pydantic validation.
   - In-memory repository.
   - Unit and API tests.

2. **Book Catalog API**
   - Filtering and pagination.
   - Separate input/output models.
   - Consistent errors.

### Master before advancing

- Explain why a response model is useful.
- Understand `async def` at a conceptual level.
- Write tests for success and failure cases.
- Use Git and a reproducible environment.

## Intermediate → Build maintainable services

### Learn

- `APIRouter` and feature modules.
- Dependency injection.
- Lifespan resource management.
- SQLAlchemy 2.x and Alembic.
- Transactions and database constraints.
- Authentication and resource authorization.
- Configuration with Pydantic settings.
- Structured logging.
- Docker.

### Build

1. **Inventory API**
   - PostgreSQL.
   - Cursor pagination.
   - Role-based authorization.
   - Migrations.
   - Docker Compose.

2. **Webhook Receiver**
   - Raw-body signature verification.
   - Replay protection.
   - Idempotent event processing.
   - Failure metrics.

### Master before advancing

- Separate transport, service, and persistence concerns.
- Identify N+1 queries.
- Define transaction boundaries.
- Explain worker-process state isolation.
- Deploy a container with health probes.

## Advanced → Build resilient distributed systems

### Learn

- Timeouts, retries, circuit breakers, and bulkheads.
- Idempotency and optimistic concurrency.
- Queues, outbox, and event schemas.
- Caching and invalidation.
- OpenTelemetry and SLOs.
- Kubernetes scaling and graceful shutdown.
- Security threat modeling.
- Contract testing and API evolution.

### Build

1. **Order Processing Platform**
   - Inventory integration.
   - Idempotent creation.
   - Transactional outbox.
   - Durable workers.
   - Full observability.

2. **AI Inference Gateway**
   - Request validation.
   - Model lifespan loading.
   - Concurrency limits.
   - Streaming output.
   - Timeouts and GPU/worker separation.
   - Usage metering and tenant quotas.

### Master before advancing

- Diagnose tail latency with traces.
- Design for duplicate delivery.
- Perform expand/contract migrations.
- Define SLOs and actionable alerts.
- Explain when not to use microservices.

## Expert → Lead production systems

### Learn

- Capacity planning and queueing behavior.
- Multi-region and data consistency trade-offs.
- Multi-tenancy isolation models.
- Disaster recovery and restore testing.
- Supply-chain security.
- Cost architecture.
- Incident command and post-incident learning.
- Organizational API governance.

### Build or lead

1. **Multi-tenant enterprise platform**
   - Federated identity.
   - Per-tenant limits and policies.
   - Regional data controls.
   - Audit exports.
   - Progressive delivery.

2. **Platform reference service template**
   - Standard CI/CD.
   - Logging/metrics/tracing.
   - Secure defaults.
   - Dependency update automation.
   - Architecture guardrails.

### Expert outcomes

- Make explicit trade-offs under incomplete information.
- Create paved roads without preventing product flexibility.
- Balance reliability, security, delivery speed, and cost.
- Mentor engineers in system behavior, not only framework syntax.
- Own production outcomes and recovery.

## Suggested 16-week plan

| Weeks | Focus | Deliverable |
|---:|---|---|
| 1–2 | Python typing + HTTP | Typed CLI and HTTP notes |
| 3–4 | FastAPI fundamentals | Catalog API |
| 5–6 | Pydantic + errors + tests | Contract-tested CRUD service |
| 7–8 | SQLAlchemy + migrations | PostgreSQL-backed API |
| 9 | Authentication/authorization | Tenant-safe protected routes |
| 10 | Architecture + configuration | Feature-oriented refactor |
| 11 | Docker + CI | Reproducible image and pipeline |
| 12 | Observability | Logs, metrics, traces |
| 13 | Performance | Load test and query optimization report |
| 14 | Queues + outbox | Durable background workflow |
| 15 | Kubernetes/reliability | Probes, scaling, graceful shutdown |
| 16 | Capstone | Production design review and runbook |

## Daily reference practice

Use a deliberate loop:

```text
Read one concept
  ↓
Implement a minimal example
  ↓
Write a failure test
  ↓
Observe it under logs/traces
  ↓
Explain the trade-off in your own words
```

> 📌 **Remember:** Framework mastery comes from understanding boundaries: HTTP, event loop, validation, transaction, process, container, and distributed system.

---

# Appendices

# Appendix A — Reference `pyproject.toml`

The following is a starting point. Review current versions and organizational policy before use.

```toml
[project]
name = "orders-api"
version = "0.1.0"
description = "Production FastAPI service"
readme = "README.md"
requires-python = ">=3.12"
dependencies = [
  "alembic>=1.13,<2",
  "asyncpg>=0.29,<1",
  "fastapi[standard]>=0.115,<1",
  "httpx>=0.27,<1",
  "pydantic-settings>=2.5,<3",
  "sqlalchemy[asyncio]>=2.0,<3",
  "structlog>=24,<26",
]

[dependency-groups]
dev = [
  "mypy>=1.11,<2",
  "pytest>=8,<9",
  "pytest-asyncio>=0.24,<1",
  "pytest-cov>=5,<7",
  "ruff>=0.8,<1",
  "testcontainers[postgres]>=4,<5",
]

[tool.ruff]
line-length = 100
target-version = "py312"

[tool.ruff.lint]
select = [
  "E",    # pycodestyle errors
  "F",    # Pyflakes
  "I",    # import sorting
  "B",    # bugbear
  "UP",   # pyupgrade
  "SIM",  # simplifications
  "ASYNC",# async correctness checks
  "RUF",  # Ruff-specific rules
]
ignore = []

[tool.ruff.format]
quote-style = "double"
indent-style = "space"

[tool.mypy]
python_version = "3.12"
strict = true
plugins = ["pydantic.mypy"]
warn_unreachable = true

[[tool.mypy.overrides]]
module = ["tests.*"]
disallow_untyped_defs = false

[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "-ra --strict-markers --strict-config"
asyncio_mode = "auto"

[tool.coverage.run]
branch = true
source = ["app"]

[tool.coverage.report]
show_missing = true
skip_covered = true
fail_under = 85
```

Version constraints above are illustrative rather than a promise of compatibility. A committed lock file is the deployment source of truth.

## Suggested scripts through a `Makefile`

```makefile
.PHONY: dev test lint format typecheck check migrate

dev:
	uv run fastapi dev app/main.py

test:
	uv run pytest

lint:
	uv run ruff check .

format:
	uv run ruff format .

typecheck:
	uv run mypy app

check:
	uv run ruff format --check .
	uv run ruff check .
	uv run mypy app
	uv run pytest

migrate:
	uv run alembic upgrade head
```

---

# Appendix B — Reference Docker Assets

## Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.7
FROM python:3.12-slim AS builder

ENV UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy

WORKDIR /app
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv
COPY pyproject.toml uv.lock ./

RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev --no-install-project

COPY app ./app
COPY migrations ./migrations
COPY alembic.ini README.md ./

RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev

FROM python:3.12-slim AS runtime

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

RUN groupadd --system app && useradd --system --gid app app
WORKDIR /app
COPY --from=builder --chown=app:app /app /app

USER app
EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

## `.dockerignore`

```text
.git
.github
.venv
.env
.env.*
__pycache__
*.py[cod]
.pytest_cache
.mypy_cache
.ruff_cache
.coverage
htmlcov
build
dist
tests
*.log
```

## Compose file

```yaml
services:
  api:
    build: .
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    ports:
      - "8000:8000"
    env_file: .env
    volumes:
      - ./app:/app/app
      - ./migrations:/app/migrations
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy

  db:
    image: postgres:17
    environment:
      POSTGRES_DB: orders
      POSTGRES_USER: orders
      POSTGRES_PASSWORD: orders
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U orders -d orders"]
      interval: 3s
      timeout: 3s
      retries: 20
    volumes:
      - postgres-data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 3s
      timeout: 3s
      retries: 20
    volumes:
      - redis-data:/data

volumes:
  postgres-data:
  redis-data:
```

---

# Appendix C — Reference CI Pipeline

```yaml
name: verify

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  verify:
    runs-on: ubuntu-latest
    timeout-minutes: 20

    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_DB: app_test
          POSTGRES_USER: app
          POSTGRES_PASSWORD: app
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U app -d app_test"
          --health-interval 5s
          --health-timeout 5s
          --health-retries 20

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Install uv
        uses: astral-sh/setup-uv@v6
        with:
          enable-cache: true

      - name: Sync locked dependencies
        run: uv sync --frozen

      - name: Verify formatting
        run: uv run ruff format --check .

      - name: Lint
        run: uv run ruff check .

      - name: Type check
        run: uv run mypy app

      - name: Run migrations
        run: uv run alembic upgrade head
        env:
          APP_ENVIRONMENT: test
          APP_DATABASE_URL: postgresql+asyncpg://app:app@localhost:5432/app_test

      - name: Test
        run: uv run pytest --cov=app --cov-report=xml
        env:
          APP_ENVIRONMENT: test
          APP_DATABASE_URL: postgresql+asyncpg://app:app@localhost:5432/app_test

      - name: Build image
        run: docker build --tag orders-api:${{ github.sha }} .

      - name: Smoke test image
        run: |
          docker run --rm \
            --network host \
            -e APP_ENVIRONMENT=test \
            -e APP_DATABASE_URL=postgresql+asyncpg://app:app@localhost:5432/app_test \
            orders-api:${{ github.sha }} \
            python -c "from app.main import app; print(app.title)"
```

Production pipelines should additionally handle artifact signing, SBOM generation, image scanning, registry publishing, deployment permissions, environment protection, and progressive rollout.

---

# Appendix D — Engineering Review Checklists

## D.1 New endpoint checklist

```text
[ ] Resource and HTTP method are semantically correct
[ ] Input schema has bounds and rejects unsafe extras where appropriate
[ ] Output schema excludes internal/sensitive fields
[ ] Authentication requirement is explicit
[ ] Tenant/resource authorization is enforced
[ ] Success and error status codes are documented
[ ] Retry/idempotency behavior is defined
[ ] Transaction boundary is explicit
[ ] Remote calls have timeouts
[ ] Logs/metrics/traces cover failure diagnosis
[ ] Unit and API tests include denied/error cases
[ ] OpenAPI output is reviewed
```

## D.2 Database change checklist

```text
[ ] Migration reviewed manually
[ ] Existing data behavior defined
[ ] Lock duration and table size considered
[ ] Backward compatibility supports rolling deployment
[ ] Index creation strategy considered
[ ] Database constraint matches business integrity
[ ] Backfill is resumable and observable
[ ] Rollback/roll-forward approach documented
[ ] Restore and replication impact considered
```

## D.3 External integration checklist

```text
[ ] Connect/read/write/pool timeouts configured
[ ] Authentication/credential rotation supported
[ ] Request and response schemas validated
[ ] Retryable errors classified
[ ] Operation idempotency understood
[ ] Circuit/concurrency protection considered
[ ] Vendor request IDs logged safely
[ ] Rate limits and quotas monitored
[ ] Mock and contract tests exist
[ ] Degraded behavior is defined
```

## D.4 Production-readiness checklist

```text
[ ] Named service owner and escalation path
[ ] SLOs and alert rules
[ ] Dashboards for RED and dependencies
[ ] Structured logs and trace propagation
[ ] Liveness/readiness/startup probes
[ ] Capacity and connection budgets
[ ] Secure non-root image and locked dependencies
[ ] Secret management and rotation
[ ] Backup policy and restore test
[ ] Incident runbook
[ ] Deployment, rollback, and migration procedures
[ ] Data retention and privacy controls
[ ] Load and failure testing evidence
```

## D.5 Security review checklist

```text
[ ] Threat model updated
[ ] Authentication validates issuer, audience, signature, and expiry
[ ] Object-level and tenant-level authorization tested
[ ] Sensitive fields excluded from responses and logs
[ ] Request/body/upload limits enforced
[ ] SQL and sort/filter inputs parameterized/allowlisted
[ ] SSRF controls for outbound URLs
[ ] Rate limits and abuse controls
[ ] Webhook signature and replay protection
[ ] Dependency/image scans reviewed
[ ] Admin operations audited and restricted
```

---

# Appendix E — Official Documentation References

Use official documentation as the source of truth for current behavior and release changes.

- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [FastAPI dependencies](https://fastapi.tiangolo.com/tutorial/dependencies/)
- [FastAPI response models](https://fastapi.tiangolo.com/tutorial/response-model/)
- [FastAPI concurrency and async](https://fastapi.tiangolo.com/async/)
- [FastAPI lifespan events](https://fastapi.tiangolo.com/advanced/events/)
- [FastAPI testing](https://fastapi.tiangolo.com/tutorial/testing/)
- [FastAPI async tests](https://fastapi.tiangolo.com/advanced/async-tests/)
- [FastAPI security](https://fastapi.tiangolo.com/tutorial/security/)
- [FastAPI deployment concepts](https://fastapi.tiangolo.com/deployment/concepts/)
- [FastAPI server workers](https://fastapi.tiangolo.com/deployment/server-workers/)
- [FastAPI containers and Docker](https://fastapi.tiangolo.com/deployment/docker/)
- [FastAPI CLI](https://fastapi.tiangolo.com/fastapi-cli/)
- [Pydantic documentation](https://docs.pydantic.dev/)
- [Pydantic models](https://docs.pydantic.dev/latest/concepts/models/)
- [Pydantic settings](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)
- [SQLAlchemy documentation](https://docs.sqlalchemy.org/)
- [SQLAlchemy asyncio](https://docs.sqlalchemy.org/en/latest/orm/extensions/asyncio.html)
- [SQLAlchemy session basics](https://docs.sqlalchemy.org/en/latest/orm/session_basics.html)
- [Alembic documentation](https://alembic.sqlalchemy.org/)
- [Uvicorn documentation](https://www.uvicorn.org/)
- [Starlette documentation](https://www.starlette.io/)
- [OpenAPI specification](https://spec.openapis.org/oas/latest.html)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)

---

# Closing Principles

1. **Design the HTTP contract before decorating the function.**
2. **Treat input and output models as security boundaries.**
3. **Keep business behavior independent from the web framework.**
4. **Own transaction, timeout, retry, and idempotency semantics explicitly.**
5. **Assume processes, containers, networks, and dependencies will fail.**
6. **Use observability to explain system behavior, not merely to collect data.**
7. **Make every deployment compatible with the versions running beside it.**
8. **Prefer measured simplicity over fashionable complexity.**
9. **Backups require restore tests; alerts require response procedures.**
10. **Production quality is a system property, not a framework feature.**

---

<div align="center">

**End of Handbook**

*FastAPI Complete Production Handbook — Zero-to-Mastery Guide*

</div>
