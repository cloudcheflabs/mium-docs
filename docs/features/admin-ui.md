# Admin UI

Mium ships a built-in React web application for chatting with LLMs, managing per-user settings, and administering the cluster. By default the UI is served by the master at the **root path `/`**, with the REST API under `/api/*` and auth under `/auth/*`. The whole surface is re-prefixed only when `mium.admin.context.path` is set (e.g. to `/admin`, in which case the Vite bundle must be rebuilt with `VITE_BASE_PATH=/admin`).

## Technology Stack

- React 18 with TypeScript
- Vite build system
- Tailwind CSS
- Recharts for metrics visualization
- React Router DOM

## Pages

### Chat (default home)

The primary interface for interacting with LLMs:

- Conversational chat with tool-calling, chart rendering, and result-payload export buttons (CSV / Markdown / XLSX / PDF / PPTX rendered client-side).
- Create, rename, and delete chat sessions; resume any past conversation with full context.
- The session list in the sidebar is paged (30 per page) and has a search box that filters by title. The Analyze and Dev sidebars work the same way.

Routes: `/`, `/c/:sessionId`. The Settings entry point lives in the user footer at the bottom-left of the chat sidebar.

### Analyze workspace

The workspace for asking questions of data. Routes: `/analyze`,
`/analyze/c/:sessionId`.

It is **answer-first**: the assistant's conclusion is the primary output, with a
trust bar beneath it saying which semantic views, ontology entities and metrics
the answer used and whether Ontul certifies them — with *Certification out of
date* and Ontul's own reason when a definition has changed since it was signed
off (see [Grounded Answers](grounded-answers.md)). The
SQL is one click away and stays editable and runnable — an analyst who wants to
take over should not have to leave the page — but it is the receipt, not the
product. A single-value result is rendered as a headline figure rather than a
one-cell table.

Alongside the answer:

- **Definition browser** on the left, open by default: semantic views, metrics,
  entities, relationships and retrievers, read from `/api/semantic/*`. A user who
  cannot see what is defined has to guess what the data covers.
- **Starter questions**, generated from the certified definitions, so every
  opening suggestion has an answer waiting rather than pointing at a raw table
  the model is told not to use.
- **Follow-ups**, derived from the columns that actually came back, so no
  suggestion leads to a dead end.
- **Was this right?** beneath every answer — one click to report a wrong answer,
  and for curators, one click to verify a correct one. See
  [Verified Answers](verified-answers.md).

The raw catalog tree (`/api/catalog/connections`, `/api/catalog/tables`,
`/api/catalog/columns`) remains available for browsing physical tables.

### Dev workspace

A notebook-style workspace for generating and running Ontul jobs and remote
Java/Python code cells, backed by the `/api/jobs/*` REST surface (`submit`,
`list`, `status`, `logs`, `kill`, `codegen`, `codegen-fix`). Routes: `/dev`,
`/dev/c/:sessionId`. See [Job Lifecycle](job-lifecycle.md).

Each prompt is echoed as an **Asked** block above its result, so a session reads
as a transcript rather than replacing itself; every past question can be copied
or reused with one click, and the prompt box sits below the results where the
next question is written.

### Settings — Your Account

- **Profile** — display name, contact, locale.
- **LLM Backends** — register Anthropic Claude or Ollama connections.
- **Tool Connections** — register Ontul (Arrow Flight access keys) and S3-compatible (ShannonStore / MinIO / AWS S3) connections.
- **Storage** — view and wipe your own stored data (memory / prompt / embedding), backed by `DELETE /api/storage/me`.
- **Password** — change your password.

### Settings — Administration (admin-only)

- **Dashboard** — cluster metrics and health (CPU, heap, thread count per node) plus worker status, charted with Recharts.
- **Topology** — live view of the cluster: the Masters (leader / follower, ready state), the Workers, and
  the **ZooKeeper** ensemble — every server in `mium.zk.connect` with its server id (`myid`), role (leader, follower,
  observer, standalone), Online / Offline status, version, connections, latency, znode count and zxid,
  plus the answering Master's own ZooKeeper session. Duplicate, mismatched or unknown server ids are
  shown as red warning lines above the server table. Per-node log viewer and the maintenance-mode
  switch live here too. See [Monitoring → ZooKeeper](../operations/monitoring.md#zookeeper).
- **IAM** — users, groups, policies, companies, organizations; visual policy editor; access-key issuance.
- **Security & KMS** — list, create, and rotate envelope-encryption keys.
- **Single Sign-On** — configure OIDC, SAML 2.0 and LDAP / Active Directory on tabs of
  their own. Every value is a named field; nothing asks for JSON. Secrets (OIDC client
  secret, LDAP bind password, SAML SP private key) are never read back — each shows only
  whether it is set, and typing replaces it. The SAML tab is an exchange of documents:
  download this cluster's SP metadata for the provider, paste the provider's to have the
  entity ID, sign-on URL and certificate read out of it, and generate an SP keypair when
  encrypted assertions or signed requests are required. Each provider has a **test**
  button, so a mistake surfaces before anyone tries to log in with it.
  See [Single Sign-On](sso.md).
- **Temp File Storage** — configure the S3-compatible object store used for server-side export ciphertext (endpoint, region, bucket, path-style, ConnectionStore id); "Test connection" probe (`/api/settings/tempfile/test`).
- **Embedding** — configure the embedding backend/models (`/api/settings/embedding`).
- **Verified Answers** — the review queue for reported answers and the library of
  verified question/SQL pairs. See [Verified Answers](verified-answers.md).
- **Instructions** — plain-language house rules added to every prompt, workspace-wide
  and per connection. See [Instructions](instructions.md).
- **Benchmarks** — questions with a known-correct answer, run on demand and scored,
  with the history of past runs. See [Benchmarks](benchmarks.md).
- **Backup & Restore** — configure and run backups, browse and restore snapshots
  (`/api/backup/*`). See [Backup & Restore](backup-restore.md).

## Paged lists

Lists that grow with use are shown a page at a time, so a long-lived installation
does not load everything at once. Each has a *Showing a–b of n* line with
Previous / Next; the pager is hidden while everything fits on one page.

| List | Page size | Notes |
|---|---|---|
| Session sidebar (Chat, Analyze, Dev) | 30 | Search by title; searching returns to the first page. |
| Dev workspace job list | 10 | Running jobs are always shown; finished jobs are paged. |
| Verified Answers | 20 | Each tab is paged separately; switching tabs returns to the first page. |
| Benchmark history | 8 | |
| Backups and backup history | 10 | |
| IAM users, groups, policies | 20 | Sorted by name, with a search box. |
| Catalog tree tables | 100 per schema | A filter box narrows the tables and opens the schemas that match. |

The REST endpoints behind these lists follow one convention. A request that
carries `offset` or `limit` is answered as a page:

```json
{ "items": [ ... ], "total": 137, "offset": 20, "limit": 20 }
```

`total` counts the rows the caller is allowed to see after any filter, not the
whole table. A request with neither parameter gets the same response as in
earlier releases, so existing clients are unaffected. The page size defaults to
`mium.admin.list.page.size.default` and is capped at
`mium.admin.list.page.size.max`.

| Endpoint | Paged form |
|---|---|
| `GET /api/chat/sessions` | `offset`, `limit`, and `q` to search titles |
| `GET /api/jobs/list` | `items` is one page of finished jobs and `total` counts them; running jobs are returned alongside in `active` |
| `GET /api/verified` | per `status` |
| `GET /api/benchmarks/runs` | finished runs, without the per-case results |
| `GET /api/backup/history`, `GET /api/backup/list` | |

The IAM lists and the catalog tree are paged in the browser.

## Opening the console over plain http

Most installations open the console as `http://<host>:<port>` — plain http on a
host name. Browsers treat that as a *non-secure context* and withhold some APIs
there (`navigator.clipboard`, `crypto.randomUUID`). The console does not depend
on them:

- **Every Copy button works** — chat messages, code blocks, result SQL,
  Copy CSV / Copy MD, the Analyze SQL editor, the Dev cell's question,
  `submit.sh`, job logs and errors, and the STS credentials. It uses the
  Clipboard API where the browser offers it and a fallback otherwise.
- **"Copied" means copied.** If the browser refuses the copy, the button says
  *Copy failed - select the text and press Ctrl+C* instead of pretending.
- **Errors are shown, not swallowed.** If a click runs into an unexpected
  error, a red bar at the top of the page shows the message (dismiss with ×),
  rather than the button appearing to do nothing.

Serving the console over https is still recommended for production; it is not
required for any console feature.

## REST API

Every operation in the UI is also reachable on the Admin HTTP server (default port 8090). By default endpoints are mounted under `/api/*` with auth under `/auth/*` (a `/admin` prefix applies only when `mium.admin.context.path` is set):

- **Auth** — `/auth/login`, `/auth/refresh`, `/auth/change-password`, `/auth/whoami`
- **IAM** — `/api/iam/users`, `/api/iam/users/me`, `/api/iam/groups`, `/api/iam/policies`, `/api/iam/add-user-to-group`, `/api/iam/remove-user-from-group`, `/api/iam/attach-group-policy`, `/api/iam/detach-group-policy`, `/api/iam/keys`, `/api/iam/download-key`, `/api/iam/companies` (read-only), `/api/iam/orgs` (read-only)
- **STS** — `/api/sts/sessions`, `/api/sts/assume-role`, `/api/sts/sessions/clear`, `/api/sts/sessions/download`
- **Connections** — `/api/connections`
- **Topology & monitoring** — `/api/nodes/masters`, `/api/nodes/workers`, `/api/nodes/zookeeper`, `/api/leader`, `/api/monitoring/metrics`, `/api/logs/tail`
- **KMS** — `/api/kms/list`, `/api/kms/status/{keyId}`, `/api/kms/create`, `/api/kms/rotate/{keyId}`
- **Chat** — `/api/chat`, `/api/chat/sessions`, `/api/chat/sessions/all`, `/api/chat/sessions/messages`, `/api/chat/sessions/rename`
- **Catalog** — `/api/catalog/connections`, `/api/catalog/tables`, `/api/catalog/columns`
- **Jobs** — `/api/jobs/submit`, `/api/jobs/status`, `/api/jobs/logs`, `/api/jobs/list`, `/api/jobs/kill`, `/api/jobs/codegen`, `/api/jobs/codegen-fix`
- **Server-side Export** — `/api/export`, `/api/export/download`
- **Storage** — `/api/storage/me`, `/api/storage/purge`
- **Settings** — `/api/settings/tempfile`, `/api/settings/tempfile/test`, `/api/settings/embedding`
- **Semantic layer** — `/api/semantic/views`, `/api/semantic/views/detail`, `/api/semantic/metrics/search`, `/api/semantic/object-types`, `/api/semantic/link-types`, `/api/semantic/retrievers` (read-through to Ontul under the user's credentials)
- **Verified answers** — `/api/verified/report`, `/api/verified/verify`, `/api/verified`, `DELETE /api/verified`
- **Instructions** — `/api/instructions`, `/api/instructions/all`, `PUT /api/instructions`
- **Benchmarks** — `/api/benchmarks`, `/api/benchmarks/run`, `/api/benchmarks/runs`
- **Backup** — `/api/backup/config`, `/api/backup/run`, `/api/backup/history`, `/api/backup/list`, `/api/backup/restore`
- **Monitoring** — `/api/nodes/masters`, `/api/nodes/workers`, `/api/leader`, `/api/monitoring/metrics`, `/api/logs/tail`

## Metrics & Observability

Mium collects per-node JVM metrics (CPU, heap, threads) and aggregates them centrally for the Dashboard. The Master **polls** each node's JVM metrics over the internal NIO protocol (a `METRICS_REQ` pull), rather than nodes pushing. Logs from any node are tailable in real time, no SSH required.
