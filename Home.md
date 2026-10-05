# Research Discovery Explorer

**Project wiki · Updated 5 October 2026**

*Exploring research expertise through structured data and semantic search.*

Research Discovery Explorer helps people find researchers by interests, expertise, keywords and publications, then explore connections across disciplines. It combines a React interface, a Python API, a PostgreSQL database and pgvector semantic retrieval.

> **Data and image provenance:** All profiles and publications are fictional. The five screenshots below come from the explicitly labelled offline preview captured during implementation. They illustrate the interface, not live PostgreSQL retrieval or semantic similarity scores. No private university data, code or branding is used.

## At a glance

| Area | Implementation |
| --- | --- |
| Dataset | 48 fictional researchers, 12 departments, 6 themes, 144 publications |
| Main task | Discover expertise and compare keyword search with semantic search |
| Interface | React, TypeScript, Vite, native HTML controls and Recharts |
| API | Python, FastAPI and Pydantic |
| Persistence | PostgreSQL 16, SQLAlchemy, Alembic and pgvector |
| Embeddings | `sentence-transformers/all-MiniLM-L6-v2`, 384 dimensions, CPU inference |
| Delivery | Docker Compose, dependency lockfiles and GitHub Actions |
| Access | Read-only demonstration; no accounts, analytics or chatbot |

## Application tour

### Home: start with a question or theme

The home page introduces the search methods, offers example topics and links to cross-disciplinary research themes. Dataset counts describe the demonstration, not institutional performance.


<img width="1902" height="870" alt="image" src="https://github.com/user-attachments/assets/4e9f86f8-afb7-4bcf-a93a-09e7dc293b22" />


*Home screen, offline preview. The visual identity is independent of any university.*

### Find Researchers: inspect the evidence

Results show the researcher’s name, department, biography, expertise, keywords and a relevant publication. Filters narrow results by department, research theme, expertise area and keyword. Query and filter choices are preserved in the URL.

The screenshot shows four fictional profiles for **“historical archives”**. Offline preview matching is a simple all-term substring check, ordered alphabetically; its displayed relevance label should not be treated as evidence of PostgreSQL ranking.
<img width="1887" height="857" alt="image" src="https://github.com/user-attachments/assets/9f88eb5f-a950-4a3a-b0ef-9f7e732a9cfd" />


*Find Researchers, offline preview. Semantic scores appear only when the backend performs vector retrieval.*

### Researcher profiles: understand a possible match

Opening a result shows the complete biography, expertise, keywords, themes and publications. When arriving from semantic search, **About this match** displays profile similarity and separately scored related concepts. These associations are discovery aids, not causal explanations of the model or measures of researcher quality. A profile screenshot is not included in the current image set.

### Explore: see the research landscape

Explore summarises researchers by department, researchers by theme, common expertise and publications by year. Users can switch between the top ten expertise areas and all areas. Every chart has a data-table alternative.

<img width="1897" height="872" alt="image" src="https://github.com/user-attachments/assets/09579c50-522e-4bea-8b20-bd8fc793c7af" />


*Explore screen, offline preview. Researchers can belong to multiple themes and expertise areas, so category totals can exceed the number of people.*

### Research Network: follow shared interests

Choose a theme to see its researchers and connected expertise. The diagram displays up to six expertise areas for readability; the accompanying table lists all relationships for the selected theme. Node position and distance have no statistical meaning.

![Research Network linking the Language and archives theme to researchers and expertise, with a complete relationship table](../screenshots/network.png)

*Research Network, offline preview. Text, node shapes and line styles supplement colour.*

### Mobile: browse on a smaller screen

Search, theme cards and supporting content adapt to a narrow viewport. This image is an earlier implementation snapshot; subsequent adjustments made mobile navigation wrap onto multiple lines.

![Full mobile home page showing search, counts, vertically stacked theme cards and explanatory content](../screenshots/mobile.png)

*Mobile home screen, offline preview. A separate text directory also provides complete research content without JavaScript.*

## Discovery workflow

1. Open **Find Researchers** and enter a topic such as `historical archives`.
2. Choose **Keyword search** for matching terminology or **Semantic search** for related meaning. Semantic search requires the backend and completed embeddings.
3. Apply filters, open a profile and read its biography and publications.
4. Keep the query, change the search method and submit again to compare results.
5. Use **Explore** for aggregate patterns and **Research Network** for shared interests.

For a semantic example, try `AI methods for analysing historical documents`. The intended benefit is finding related expertise such as natural language processing and archival analysis even when the wording differs. Always read the returned evidence.

## Search methodology

| | Keyword search | Semantic search |
| --- | --- | --- |
| Input | Terms and phrases | A topic, question or description |
| Representation | PostgreSQL English full-text document | 384-dimensional vector |
| Retrieval | `websearch_to_tsquery` and `ts_rank_cd` | pgvector cosine distance |
| Useful for | Specific terminology, names and titles | Related concepts and alternative descriptions |
| Limitations | Vocabulary mismatch and language-specific stemming | Model bias and unexpected associations |

Profile text combines biography, expertise, keywords, themes, department, name and publication text. Long documents are split into 220-token chunks. Normalised chunk vectors are averaged and normalised again to represent the profile.

The pinned model revision is `c9745ed1d9f207416be6d2e6f8de32d1f16199bf`. Each stored embedding records its model, revision, content/preprocessing hash and generation time. A refresh service updates changed profiles; search requests do not re-encode the whole dataset.

At this scale, pgvector uses an exact cosine scan. HNSW indexing is deferred until benchmarks justify it. Similarity is `1 − cosine_distance`, ranges from −1 to 1, and is neither a probability nor a quality measure. All eligible profiles are ranked without an unvalidated minimum relevance threshold.

## Architecture and data

```text
React + TypeScript browser interface
                 |
          same-origin /api
       Nginx reverse proxy in Docker
                 |
         FastAPI / Pydantic routes
                 |
      Search and indexing services
          |                  |
 SQLAlchemy repository   CPU embedding model
          |
 PostgreSQL 16 + pgvector
```

The backend separates routes, schemas, business logic, embeddings and database access. The frontend separates pages, reusable components, loading hooks and API services. Chart code is loaded separately from the core discovery interface.

Distinct tables represent researchers, departments, expertise, keywords, themes, publications and embeddings. Join tables capture shared taxonomy concepts. A derived search document and GIN index support keyword retrieval while the canonical records remain normalised. Alembic manages schema migrations.

| Location | Responsibility |
| --- | --- |
| `backend/app/api/` | HTTP routes and validated inputs |
| `backend/app/schemas/` | Typed API response models |
| `backend/app/models/` | Relational mappings |
| `backend/app/repositories/` | Database filtering and retrieval |
| `backend/app/services/` | Search, embedding generation and refresh |
| `backend/migrations/` | Database migration history |
| `frontend/src/` | Interface and API client |
| `data/researchers.json` | Versioned synthetic source dataset |
| `scripts/` | Deterministic dataset and text-directory generators |

## Setup

### Full stack with Docker

Use a working Docker Engine/Desktop installation with Compose v2. Initial images and model downloads require internet access, and CPU inference needs sufficient memory. The first startup can take several minutes.

From the project root in PowerShell:

```powershell
Copy-Item .env.example .env
```

Edit `.env`, replacing `POSTGRES_PASSWORD` with a locally generated, URL-safe password. Do not commit that file. Then run:

```sh
docker compose up --build
```

Open **http://localhost:8080**. Startup applies migrations, seeds an empty database and generates embeddings. Database and model volumes persist between restarts. `docker compose logs backend` provides startup diagnostics; `docker compose down` stops services while preserving volumes.

### Offline interface preview

This mode supports browsing, simple keyword matching, profiles, statistics and the network. It does not generate semantic scores.

```sh
cd frontend
npm ci
npm run dev:demo
```

Open **http://localhost:4173** once the server starts. These localhost addresses refer to the machine running the app; they are not published websites.

### Local backend development

Use Python 3.11, Node 22 LTS and PostgreSQL with pgvector. From the project root:

```sh
pip install uv==0.12.22
cd backend
uv sync --frozen --extra dev
```

Set `DATABASE_URL` to your PostgreSQL connection URL, then run:

```sh
uv run --no-sync alembic upgrade head
uv run --no-sync python -m app.db.seed
uv run --no-sync uvicorn app.main:app --reload --no-access-log
```

In another terminal, run `npm ci` and `npm run dev` in `frontend`. Vite proxies `/api` to port 8000. See the [project README](../../README.md) for environment details.

## API reference

| Endpoint | Purpose |
| --- | --- |
| `GET /api/health` | Database connectivity and indexed-profile count |
| `GET /api/researchers` | Filtered, paginated profile browsing |
| `GET /api/researchers/{id}` | Complete researcher profile |
| `GET /api/departments` | Department vocabulary |
| `GET /api/themes` | Research themes and descriptions |
| `GET /api/expertise` | Expertise vocabulary |
| `GET /api/keywords` | Keyword vocabulary |
| `GET /api/search/keyword?q=...` | Full-text retrieval |
| `GET /api/search/semantic?q=...` | Ranked vector retrieval |
| `GET /api/statistics/overview` | Totals and chart data |
| `GET /api/statistics/themes` | Researchers grouped by theme |
| `GET /api/statistics/departments` | Researchers grouped by department |

Search supports numeric `department`, `theme`, `expertise` and `keyword` filters plus `limit` and `offset`. Queries are limited to 500 characters. Page size is 1–60, defaulting to 12. An incomplete semantic index returns an explanatory 503 response.

Swagger is available at **http://localhost:8000/docs** with the local backend. The Compose frontend forwards `/api`, not the Swagger page.

## Accessibility, ethics and security

The app uses semantic landmarks, a skip link, labelled native controls, visible focus, responsive layouts and search status announcements. Charts and the network have table alternatives. A generated HTML directory preserves research content without JavaScript.

The target is WCAG 2.2 AA principles. Automated checks do not establish conformance: manual screen-reader, zoom, forced-colour and participant testing remain release work.

All data is synthetic. Embeddings can reflect training-data biases, underrepresent topics and return errors. Similarity should support research judgement, never replace it or evaluate a person’s merit.

No accounts, analytics or contact forms are present. Queries are processed locally, but can remain in browser URLs/history and a bounded memory cache. Do not enter confidential information. Application access logs are disabled; operators must also review external proxy logs. Fonts are local; initial dependency/model downloads contact public registries.

Security measures include validated inputs, parameterised ORM expressions, restricted CORS, body-size limits, HTTP headers, Nginx throttling, environment-based secrets and non-root application containers. Public hosting still requires operational hardening and review.

## Verification status

This table records observed implementation checks. It is not a new certification of the full stack as of this wiki update.

| Check | Observed status |
| --- | --- |
| Frontend component tests | 9 passed |
| Backend unit tests | 5 passed in the observed run |
| Real-model smoke test | A related-versus-unrelated concept comparison passed; not a retrieval benchmark |
| Browser tests | 3 passed: discovery journey, accessibility scans, keyboard access and mobile reflow |
| Automated accessibility | No violations reported for configured axe WCAG tags across eight tested routes in the passing run |
| Lint, typing and frontend build | Successful runs were observed; subsequent changes still require release checks |
| Dependency reports | Final saved reports have no reported findings for audited packages; Python audit skipped the local project and CPU-specific PyTorch distribution |
| PostgreSQL/pgvector integration and Docker startup | Tests/configuration exist; local execution was not completed because Docker Engine was unavailable |
| Public deployment and manual accessibility audit | Not completed |

Run frontend checks from `frontend`:

```sh
npm run lint
npm run typecheck
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

Run backend checks from `backend` after dependency setup:

```sh
uv run --no-sync ruff check .
uv run --no-sync mypy app
uv run --no-sync pytest -m "not integration"
```

Database tests need a disposable migrated PostgreSQL database and `RUN_INTEGRATION=1`. The optional model check also needs `RUN_MODEL_TESTS=1`. See [testing guidance](../testing.md) before running integration tests.

GitHub Actions is configured for code checks, tests, dependency scans and container builds. Configuration alone does not establish that a remote run passed. Automatic deployment is not configured.

## Maintenance and next steps

Regenerate fictional data and the static directory from the repository root:

```sh
node scripts/generate-data.mjs
node scripts/generate-directory.mjs
```

Refresh embeddings after trusted profile edits with `python -m app.services.indexing` in the configured backend environment. Seeding does not overwrite an existing database. Profile edits should refresh search content and embeddings in the same transaction.

Release priorities are completing PostgreSQL/Compose verification, exercising the full semantic browser flow, refreshing screenshots after UI changes, reviewing skipped audit packages and manual accessibility testing. Further work includes judged retrieval evaluation, multilingual/bias assessment, co-authorship modelling and benchmark-led scaling.

## Further documentation

- [Project overview and setup](../../README.md)
- [Architecture](../architecture.md)
- [Data model](../data-model.md)
- [Accessibility](../accessibility.md)
- [Security](../security.md)
- [Ethics and privacy](../ethics.md)
- [Testing](../testing.md)
- [ADR-001: PostgreSQL](../adr/ADR-001-use-postgresql.md)
- [ADR-002: pgvector](../adr/ADR-002-use-pgvector.md)
- [ADR-003: Semantic and keyword search](../adr/ADR-003-semantic-and-keyword-search.md)
- [ADR-004: Embedding model](../adr/ADR-004-embedding-model.md)
- [ADR-005: Frontend architecture](../adr/ADR-005-frontend-architecture.md)

This Markdown page can be imported into a wiki platform. Upload the five files from `docs/screenshots/` and adjust image links if the platform stores attachments separately.
![alt](url)