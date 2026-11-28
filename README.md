# any-name-ai-api-testing

API regression for the public [Swagger Petstore v3](https://petstore3.swagger.io/) (`https://petstore3.swagger.io/api/v3`), built from its [OpenAPI spec](https://petstore3.swagger.io/api/v3/openapi.json).

## What it checks

`collections/petstore-collection.json` is a Postman v2.1 collection that runs a full CRUD cycle on `/pet`:

| # | Request | Expected |
|---|---------|----------|
| 1 | `POST /pet` — create pet | 200, Pet schema, body equals what was sent |
| 2 | `GET /pet/{petId}` | 200, Pet schema, same data |
| 3 | `PUT /pet` — change name, status, tags | 200, Pet schema, updated data |
| 4 | `GET /pet/{petId}` | 200, update persisted |
| 5 | `DELETE /pet/{petId}` | 200 (Pet deleted) |
| 6 | `GET /pet/{petId}` | 404 (Pet not found) |

- `baseUrl` is a collection variable, so you can point it at another environment.
- `petId` and the pet name are generated uniquely in the pre-request script of step 1; there is no hard-coded test data.
- The collection deletes the pet it created (step 5) and clears its run variables at the end.

## How to run

### Postman
Import `collections/petstore-collection.json` and run it with the Collection Runner.

### Command line (Newman)
Requires Node.js 18+.

```bash
npx newman run collections/petstore-collection.json \
  --reporters cli,junit,json \
  --reporter-junit-export results/junit.xml \
  --reporter-json-export results/run.json
```

For an HTML report:

```bash
npx -p newman -p newman-reporter-htmlextra newman run collections/petstore-collection.json \
  --reporters cli,htmlextra \
  --reporter-htmlextra-export reports/index.html
```

To use another server: `--env-var baseUrl=https://your-host/api/v3`.

## CI (GitHub Actions)

Workflow `.github/workflows/newman.yml` — **Any Name API regression (Newman)**:

- Runs on push to `main` when `collections/**` or the workflow changes, and manually via **Actions → Run workflow**.
- Node 20, `newman@6`, reporters `cli`, `json` and `htmlextra`.
- Artifacts on every run: `newman-report` (JSON) and `newman-html-report` (HTML).
- On `main` the `deploy-report` job publishes the HTML report to GitHub Pages, also when assertions fail, so the latest report is always online.

GitHub Pages must be enabled with source **GitHub Actions** (Settings → Pages). For a private repository this needs a paid GitHub plan; on the free plan the repository has to be public.

## Layout

```
collections/   Postman collections
results/       raw run output (git-ignored)
reports/       HTML reports (git-ignored)
```

Note: the public Petstore is a shared demo server and is sometimes slow or reset; a rare failure there is not necessarily a regression.
