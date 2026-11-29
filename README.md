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

Workflow `.github/workflows/newman.yml` — **Any Name API regression (Newman)**, jobs `jira-gate` → `newman` → `publish-report`.

### When it runs

| Trigger | Jira check | Regression |
|---|---|---|
| Push to `main` touching `collections/**` or the workflow | no | always |
| Manual **Actions → Run workflow**, `jira_gate` off (default) | no | always |
| Manual **Run workflow** with `jira_gate` on | yes | only if Jira has matching tickets |
| Schedule: every Monday 07:00 UTC (`0 7 * * 1`) | yes | only if Jira has matching tickets |

Note: GitHub runs schedules from the default branch only, may start them a few minutes late, and disables them in a repository with no activity for 60 days.

### Jira gate

The `jira-gate` job decides whether the weekly run is needed:

1. Fails with an explicit error if the `JIRA_EMAIL` or `JIRA_API_TOKEN` secret is missing, so a scheduled run never gets skipped silently.
2. Checks the login with `GET /rest/api/3/myself` and fails unless it gets HTTP 200 with a real `accountId`. Without this, bad credentials could look like success: Jira can answer anonymously with 200 and 0 tickets.
3. Searches with `GET /rest/api/3/search/jql` and writes the found tickets, with links, to the run summary.
4. No tickets: the gate passes and `newman` is skipped. Tickets found: `newman` runs.

Default JQL (label and status spelling checked in Jira on KAN-4):

```
project = KAN AND labels = "api-regression" AND status = "Ready for QA" ORDER BY key ASC
```

Optional repository **variables** (Settings → Secrets and variables → Actions → Variables): `JIRA_JQL` to override the query, `JIRA_BASE_URL` (default `https://mediamars.atlassian.net`).

Required repository **secrets**:

| Secret | Value |
|---|---|
| `JIRA_EMAIL` | email of the Atlassian account that created the API token |
| `JIRA_API_TOKEN` | API token from <https://id.atlassian.com/manage-profile/security/api-tokens> |

```bash
gh secret set JIRA_EMAIL --repo PetrikV28/any-name
gh secret set JIRA_API_TOKEN --repo PetrikV28/any-name
```

(`gh` asks for the value interactively, so it does not end up in shell history.)

To test the gate without waiting for Monday: **Actions → Any Name API regression (Newman) → Run workflow**, tick `jira_gate`.

### Regression and report

- Node 20, `newman@6`, reporters `cli`, `json` and `htmlextra`.
- Artifacts whenever newman ran: `newman-report` (JSON) and `newman-html-report` (HTML).
- On `main` the `publish-report` job publishes the HTML report to GitHub Pages, also when assertions fail, but only if newman really ran. When the gate skips or stops the regression, the previous report stays online.

GitHub Pages must be enabled with source **GitHub Actions** (Settings → Pages). For a private repository this needs a paid GitHub plan; on the free plan the repository has to be public.

## Layout

```
collections/   Postman collections
results/       raw run output (git-ignored)
reports/       HTML reports (git-ignored)
```

Note: the public Petstore is a shared demo server and is sometimes slow or reset; a rare failure there is not necessarily a regression.
