# Stickystein

Ask questions about indexed PDFs. Stickystein stores page chunks in PostgreSQL with pgvector and combines lexical and vector retrieval. When retrieval finds passages, the app generates an answer with citations to them. It does not verify source claims.

The app has no sign-in flow and all browsers share one public user. Do not expose it to untrusted users.

## Run a local smoke test

Install [Bun](https://bun.sh) and PostgreSQL with [pgvector](https://github.com/pgvector/pgvector). Use a disposable database and a text PDF with selectable text. Mock providers skip external calls but do not test answer or semantic search quality.

1. In a clean checkout, install dependencies and create `.env`.

   ```bash
   bun install
   cp -n .env.example .env
   ```

2. Set these entries in `.env`. Use your own `DATABASE_URL` in place of the local example.

   ```dotenv
   DATABASE_URL=postgres://127.0.0.1:5432/stickystein
   PDF_DATA_DIR=data
   LLM_PROVIDER=mock
   EMBEDDING_PROVIDER=mock
   EMBEDDING_DIMENSIONS=128
   ```

   Keep other settings from [`.env.example`](./.env.example). The database user must be able to create the pgvector extension and tables.

3. Add the PDF.

   ```bash
   mkdir -p data
   cp /path/to/document.pdf data/
   ```

4. Create the schema, check prerequisites, and index the PDF.

   ```bash
   bun run db:migrate
   bun run index:check
   bun run index:corpus
   ```

   Unchanged documents already marked ready are skipped.

5. Start the app and open <http://127.0.0.1:3000>. Confirm the document appears under **Indexed PDFs**. Ask about a distinctive phrase. If retrieval finds passages, the answer begins with `Mock grounded answer` and cites them.

   ```bash
   bun run dev --hostname 127.0.0.1
   ```

6. Check the web process independently of the database and providers.

   ```bash
   curl --fail http://127.0.0.1:3000/api/health
   ```

   The response contains `"service":"e-files-rag"`. This endpoint does not check database or provider health.

## Configure providers

Remote chat and embedding providers receive PDF passages and your questions. Use them only if you can share that data.

For chat, set `LLM_PROVIDER=openai-compatible` and configure `LLM_API_KEY`, `LLM_BASE_URL`, and `LLM_MODEL`. For embeddings, set `EMBEDDING_PROVIDER=openai-compatible` and its matching values. Store machine-specific overrides in `.env.local`. Git ignores both environment files.

To use Ollama embeddings, start its server in one terminal:

```bash
ollama serve
```

If `.env.local` already exists, merge the example settings by hand. Otherwise, copy the example. Pull the model in another terminal:

```bash
cp -n .env.local.example .env.local
ollama pull qwen3-embedding:8b
```

The [local override](./.env.local.example) selects `qwen3-embedding:8b`, batch size 4, a longer timeout, and mock chat. Configure `LLM_*` for generated answers.

The schema stores 128-dimensional vectors. Use one vector space for indexing and queries. Matching dimensions do not make models compatible. When switching away from mock embeddings, use a new database or fully reindex every document.

`bun run index:compat` checks up to five stored `VOL00010` chunks against fresh embeddings. It reports cosine similarity without writes. Its hard-coded filter ignores other volumes.

Production requires `DATABASE_URL` and a `BETTER_AUTH_SECRET` of at least 32 characters.

## Routine commands

| Command | Purpose |
| --- | --- |
| `bun run db:migrate:status` | List applied and pending migrations. |
| `bun run smoke:llm` | Check chat. Mock mode exits after identifying the provider. |
| `bun run index:local` | Check prerequisites, apply migrations, and index the corpus. This writes to the database. |
| `bun run index:status` | Show counts for `VOL00009` and `VOL00010` only. |
| `bun run index:compare` | Call both providers hard-coded in `scripts/compare-embedding-providers.ts`. |
| `bun run worker` | Consume queued indexing jobs until stopped. |

The `POST /api/index/run` endpoint enqueues jobs and requires an `x-admin-token` matching `ADMIN_INGEST_TOKEN`. Run one worker in a separate process to consume them. `index:corpus` indexes directly without the worker.

The optional scraper in `scripts/scrape_e.js` downloads DOJ Data Sets 9 and 10. It needs Playwright, which is not declared in `package.json`. Read its output and concurrency options before use. Do not commit credentials or corpus files.

## Verify changes

Run the unit suite:

```bash
bun run test:unit
```

Integration tests can apply migrations to `DATABASE_URL`. The PDF parsing test requires a text PDF under `data/`. Use the disposable database and add the fixture before running the complete check:

```bash
bun run check
```

The check runs lint, TypeScript checks, and all tests. Narrower suites include `bun run test:integration`, `bun run test:e2e`, `bun run lint`, `bun run typecheck`, and `bun run build`. The e2e suite checks server-side rendering without a browser.
