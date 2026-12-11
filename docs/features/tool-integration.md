# Tool Integration

Mium's primary and foundational tool is **Ontul** — the CCL stack's distributed data engine. The `Tool` SPI provides a clean abstraction, but today Ontul is the only shipped tool and the reason Mium exists. Without an Ontul connection, the agent has nothing to query.

## Tool SPI

The `Tool` interface defines how external systems are exposed to the LLM:

- **Metadata** — tool name and capabilities surfaced to the agent loop.
- **`sqlReference()`** — a structured description of the tool's SQL dialect, available catalogs, and conventions, injected into the LLM system prompt so the model can produce valid invocations without trial and error.
- **Execution** — the actual call into the external system, using credentials decrypted from the user's ConnectionStore entry.

## Built-in Tool

### Ontul

Mium ships with one built-in tool: **Ontul**, the Cloud Chef Labs SQL engine. The agent connects via Arrow Flight SQL using the user's access-key credentials and supports:

- SQL queries against any registered Ontul catalog
- **The semantic layer** — semantic views and their metrics, dimensions and join
  paths; metric search that resolves plain English ("revenue") to a metric name;
  retrievers; and the ontology's object and link types. Read over Ontul's REST API
  under the user's own Ontul credentials, and injected into the system prompt
  ahead of the raw tables. Every read carries Ontul's derived `effectiveStatus`,
  which is what Mium's trust indicator is built on. This is what the model is
  aimed at; see [Grounded Answers](grounded-answers.md)
- **Certification** — `POST .../{fqn}/certify` and `.../decertify` on each
  definition kind. Registration deliberately ignores `status`, `certifiedBy` and
  `certifiedAt`, so a client cannot certify its own work or sign in someone
  else's name. `tests/seed-ontology.sh` registers and then certifies for exactly
  this reason
- Schema browsing (`SHOW CATALOGS`, `SHOW SCHEMAS`, `SHOW TABLES`, `DESCRIBE`)
- **Data quality** (Ontul 1.1.0, Iceberg tables only) — rules that belong to a
  table, checks that judge one snapshot against them, and a publish gate. See
  [Data Quality](#data-quality) below
- Catalog management — `list_catalogs`, `register_catalog` (create only), `update_catalog` (replace the config; a secret sent as `***` keeps its stored value), `unregister_catalog`, plus a generic `ontul_admin` passthrough to the Ontul Admin REST API. Credentials in these configs and responses are shown and stored as `***` (see [Secrets in Chat](chat-memory.md#secrets-in-chat))
- Full job lifecycle — submit batch / streaming jobs, poll status, stream logs, kill, list active and historical jobs (see [Job Lifecycle](job-lifecycle.md)). Job types are the `OntulJobType` enum values `BATCH`, `STREAMING`, `CLASS`, `PYTHON`
- Dependency upload for `CLASS` / `PYTHON` jobs (`uploadDep`, `listServerDeps`, auto-deps)
- Retrieval-grounded code generation (see below)

### SQL the Agent Is Told to Write

`sqlReference()` for Ontul lists what the engine accepts and, for everything it
rejects, the rewrite to use instead. Ontul validates every plan before it runs,
so a construct outside the list fails rather than degrading. The list follows
Ontul 1.1.0:

| Area | What the agent writes |
|---|---|
| Queries | `SELECT`, `DISTINCT`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, `OFFSET`, `UNION ALL`, CTEs and derived tables. `LIMIT` and `OFFSET` are written as inline numbers, not parameters. |
| Joins | `INNER`, `LEFT`, `RIGHT` and `FULL`, each with exactly one equality in `ON`; further conditions go in `WHERE`. No `CROSS JOIN`. |
| Aggregates | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`. `COUNT(DISTINCT x)` is rewritten as a `GROUP BY` followed by a count. |
| Window functions | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `PERCENT_RANK`, `CUME_DIST`, `NTILE`, `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, `NTH_VALUE`, and the five aggregates, with `OVER (PARTITION BY ... ORDER BY ... [ROWS | RANGE frame])`. |
| Dates | `DATE '...'` and `TIMESTAMP '...'` literals compared directly with a column, `EXTRACT`, `YEAR` / `MONTH` / `DAYOFMONTH` / `HOUR`, `x + INTERVAL '3' DAY`, `CURRENT_DATE`, `CURRENT_TIMESTAMP`. |
| Not available | Subqueries in `SELECT` or `WHERE`, `EXISTS`, `IN (SELECT ...)`, `INTERSECT`, `EXCEPT`, de-duplicating `UNION`, `FILTER (WHERE ...)`, `GROUPING SETS` / `CUBE` / `ROLLUP`. The prompt names a join, CTE or `CASE WHEN` rewrite for each. |

Writes are offered only for Iceberg catalogs, and only when the user asked to
change data:

- `CREATE TABLE ... AS SELECT`, `INSERT INTO`, `DELETE FROM ... WHERE`.
- `UPDATE ... SET col = <value>` — the value is a literal or an expression over
  the same row (arithmetic, string, date and conditional functions, `CASE`,
  other columns of the row). A subquery, an aggregate or a window function is
  not allowed in a `SET` value. When Ontul answers *Assign literal values
  instead*, the user has a column mask or a row filter on that table and may
  only assign literals; the agent says so and does not route around it.
- `MERGE INTO ... USING ... ON ...` with `WHEN MATCHED THEN UPDATE SET | DELETE`
  and `WHEN NOT MATCHED THEN INSERT`. A `SET` value in a `MERGE` is a literal or
  a column reference, never an expression — a computed value is produced in the
  `USING` query and assigned as a column.
- The single-equality join rule does not apply to `DELETE` / `UPDATE` / `MERGE`
  predicates.

A new table is Iceberg **format-version 3**. When the user says an engine that
cannot read v3 will read the table, the agent creates it as v2
(`TBLPROPERTIES ('format-version'='2')`). Once a v3 table has had a `DELETE`,
`UPDATE` or `MERGE`, an engine older than Trino 484 can no longer read it; the
agent mentions this when the user says another engine reads the table and asks
for a row-level change.

### Data Quality

With Ontul 1.1.0 the agent can manage data quality for Iceberg tables, through
Ontul's `/admin/dq/*` REST endpoints or the equivalent SQL procedures:

| Operation | SQL form |
|---|---|
| Add or change a rule | `CALL dq.add_rule(table => '<fqn>', rule_name => '...', ...)` |
| Drop a rule | `CALL dq.drop_rule(table => '<fqn>', rule_name => '...')` |
| Run the checks | `CALL dq.run(table => '<fqn>', wait => 'true')` |
| Look up a run | `CALL dq.run_status(run_id => '...')` |
| Publish a branch only if no blocking rule fails | `CALL dq.publish_if_passed(table => '<fqn>', branch => '...')` |
| Profile the columns | `CALL dq.profile(table => '<fqn>')` |
| Read history | `SELECT ... FROM dq.rules`, `dq.runs`, `dq.results` |

Rule types are `sql` (an expression), `not_null`, `unique`, `range`,
`accepted_values`, `freshness` and `row_count`. A rule's severity is `fail`
(blocks a publish) or `warn` (reported only). A run ends as `PASSED`, `WARNED`,
`FAILED` or `ERROR`; `ERROR` means a rule could not be evaluated, and it blocks
a publish like a failure.

The agent is instructed to profile a table before proposing `range` or
`accepted_values` rules, and to show a rule to the user before adding it. Like
every other Ontul call, these run under the asking user's own Ontul credential,
so what a user may do is decided by Ontul.

### Catalog S3 Credentials

Ontul 1.1.0 lets each Iceberg catalog choose how its S3 credentials are obtained,
with the catalog key `s3.credentials`:

| Value | Meaning |
|---|---|
| `static` | Fixed keys from the catalog config (`s3.accessKey` / `s3.secretKey`). |
| `vended` | The REST catalog (Polaris) issues temporary credentials per table. Fixed keys are not needed. |

When the key is left out, Ontul's server default `ontul.iceberg.s3.credentials`
applies, so when a user names a mode ("use STS", "use vended credentials", "use
fixed keys") the agent writes `s3.credentials` explicitly when it registers or
updates the catalog. With `vended` it does not ask for S3 keys, and keeps them if
the user gives them anyway. `vended` is for Iceberg only: a Lance catalog takes
fixed keys, and the agent says so instead of sending `vended` there.

The catalog value is only the default. One SQL session can choose with
`SET ontul.iceberg.s3.credentials = 'vended'` (or `'static'`), and a job with the
SDK option described under [Code Generation](#code-generation). The order is: the
job's choice, then the catalog's `s3.credentials`, then the Ontul server default,
then `static`.

`vended` reads as the user who submitted the work, so Polaris needs Ontul's
permission extension and a table policy for that user. Tables with column, row or
masking policies need `static`.

`s3.credentials` names a mode, not a secret: Mium does not mask its value in chat,
history or logs (it did before 1.1.0, which hid the word `vended` from the whole
conversation).

### Code Generation

`generate_code` produces Ontul SDK source grounded in real few-shot examples and the connected schema:

- A curated example index (`OntulExampleIndex`) holds Ontul SDK samples (`batch-dataframe.java`, `streaming-windowed.java`, `class-submit.java`, `remote-query.java`, `python-map.py`, `remote-query.py`) bundled under `mium-tools/.../resources/ontul-examples/`.
- Retrieval is three-tier: persistent vector search (namespace `ontul-codegen-examples`), then in-memory embeddings, then a tag-overlap fallback — so codegen still works without an embedding backend.
- Per-job S3 credentials (Ontul 1.1.0) are written only when the user asks for them: Java `OntulSession.builder()...s3Credentials("vended")`, Python `OntulSession(s3_credentials="vended")` (or `"static"`). Without it a job follows the catalog's setting. The Ontul SDK also reads `ONTUL_JOB_S3_CREDENTIALS` (and, in Java, the system property `ontul.job.s3.credentials`).
- The router (`OntulRouteResult`) can classify a request as `CODE`, `CLARIFY` (ask the user a question first), or `META` (e.g. fall through to `list_jobs`), and a fix-it loop can repair generated code from a reported error (`/api/jobs/codegen-fix`).

## How a Tool Call Flows

1. When a chat session starts, the agent loop assembles the system prompt from
   Ontul's semantic definitions relevant to the question plus `sqlReference()`
   from the tools available to the user.
2. The LLM sees the tool descriptions and emits a strict-JSON action that names the SQL or job operation it wants to run.
3. The agent loop dispatches the call. For `query` actions, it executes against the connected Ontul cluster directly; for job actions it calls the matching Ontul Admin REST endpoint.
4. The agent loop can offload entire LLM iterations to a Worker via `EXECUTE_AGENT` for parallelism, or dispatch only the tool call via `EXECUTE_TOOL`. Worker execution falls back to the master if no Worker is ready. Note the `EXECUTE_TOOL` worker path handles only `query` / `listTables` / `describeTable`; job-lifecycle actions always run on the master through the Ontul Admin REST client.
5. Results are returned to the LLM for interpretation and a user-facing response.

## Per-User Credential Isolation

Tools use credentials from the calling user's ConnectionStore entry, which means:

- Each user configures their own access to external systems.
- Credentials are envelope-encrypted at rest via KMS; raw values never appear in logs.
- The tool's own access control decides what data the user can touch — Mium does NOT federate IAM with external systems.

## Adding New Tools

New tools are implemented by:

1. Implementing the `Tool` interface.
2. Providing `sqlReference()` (or equivalent capability description) for the LLM system prompt.
3. Registering the tool so the agent loop can find it.
4. Defining a `tool=...` value in the ConnectionStore so users can register credentials.

The tool system is designed to be extensible — additional CCL stack tools and external systems can plug in without touching the agent loop.
