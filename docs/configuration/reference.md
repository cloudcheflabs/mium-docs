# Configuration Reference

All Mium settings live in `conf/mium.properties`. Keys can be overridden in three ways, in precedence order:

1. **System property** — `-Dmium.master.admin.port=9090` on the JVM command line.
2. **Environment variable** — replace `.` with `_` and uppercase: `mium.master.admin.port` → `MIUM_MASTER_ADMIN_PORT`.
3. **`conf/mium.properties`** — the file shipped with the distribution.

The same order applies to every key in this reference. As of 1.1.0 this includes keys that earlier releases read only as a system property — `mium.protocol.internal.*`, `mium.maven.repo`, `mium.catalog.deny.*`, `mium.python.*`, `mium.export.scratchdir`, `mium.admin.ui.dir` and `mium.ontul.sdk.*` now also work from `conf/mium.properties`. The exception is the [logging](#logging) keys, which logback reads before the file is loaded.

1.1.0 also moved operating values that used to be fixed in code — timeouts, retry counts, pool sizes, page sizes, default endpoints — into `mium.properties`. Every default is the value the code used before, so an existing installation behaves the same until a key is changed.

Property values can reference other keys with `${...}`:

```properties
mium.kms.rocksdb.path = ${mium.base.data.dir}/kms
```

## Base

| Key | Default | Description |
|---|---|---|
| `mium.base.data.dir` | `./data` | Root directory for the embedded RocksDB stores (KMS, IAM, ConnectionStore). All other RocksDB paths are derived from this. |
| `mium.home` | (set by launcher) | Package install root. The launcher scripts inject this automatically. |

## ZooKeeper

| Key | Default | Description |
|---|---|---|
| `mium.zk.connect` | `localhost:2181` | ZooKeeper connect string. Comma-separated list for an ensemble. |
| `mium.zk.root` | `/mium` | Root ZK path under which Mium creates its `masters/`, `workers/`, and readiness znodes. |
| `mium.zk.session.timeout.ms` | `30000` | ZK session timeout. Determines failover bound. |
| `mium.zk.connect.timeout.ms` | `10000` | Initial ZK connect timeout. |
| `mium.zk.retry.base.sleep.ms` | `1000` | Base sleep of the Curator retry policy for ZooKeeper operations (exponential backoff). |
| `mium.zk.retry.max` | `5` | Maximum retries of one ZooKeeper operation. |
| `mium.zk.topology.probe.timeout.ms` | `2000` | Socket connect + read timeout of the Topology page's `srvr` / `conf` probe of each ZooKeeper server (`conf` reads the server id, see [Monitoring → ZooKeeper](../operations/monitoring.md#zookeeper)). A server that does not answer in time is shown DOWN. |

## Metrics

| Key | Default | Description |
|---|---|---|
| `mium.metrics.collect.interval.seconds` | `10` | How often each Master snapshots CPU, heap and thread count of itself and of every other node (over the internal NIO plane) for the Dashboard and `GET /api/monitoring/metrics`. |
| `mium.metrics.rpc.timeout.ms` | `5000` | How long a Master waits for another node's metrics snapshot. |
| `mium.metrics.retention.seconds` | `3600` | How long snapshots are kept in Master memory — the Dashboard's history window. Memory grows with nodes × (retention / interval). |

## Master

| Key | Default | Description |
|---|---|---|
| `mium.master.host` | `0.0.0.0` | Bind address for the Master HTTP and NIO listeners. |
| `mium.master.advertised.host` | _(resolved)_ | The address peers and Workers connect to — **not** the bind address above, since `0.0.0.0` is a wildcard and not somewhere anything can dial. Left unset, resolved to this machine's hostname, then to its first non-loopback interface. Set it on a multi-NIC host, or where the other nodes' DNS resolves this host differently. Each node logs what it advertises at startup. |
| `mium.master.admin.port` | `8090` | Admin HTTP port (Admin UI + REST API). |
| `mium.master.internal.port` | `19099` | Master internal NIO port (Master ↔ Master sync, Worker → Master heartbeat). |
| `mium.admin.context.path` | (empty) | URL prefix the entire HTTP surface is mounted under. Default empty = root: UI at `http://host:port/`, REST at `/api/*`. Set to e.g. `/admin` or `/mium` when fronting Mium with a path-based reverse proxy. The Admin UI bundle must be rebuilt with a matching `VITE_BASE_PATH`. |
| `mium.admin.ui.dir` | `${mium.home}/admin-ui` | Override the path the Master serves the Admin UI bundle from. |
| `mium.admin.http.max.body.bytes` | `8388608` | Largest request body the admin HTTP server accepts, in bytes. |
| `mium.master.internal.handler.threads` | `4` | Handler threads of the Master's internal (node-to-node) server. |

### Paged lists

| Key | Default | Description |
|---|---|---|
| `mium.admin.list.page.size.default` | `50` | Page size of a paged list request (chat sessions, jobs, verified answers, benchmark history, backups) that asks for a page without naming a size. |
| `mium.admin.list.page.size.max` | `500` | Largest page any request receives. A request with neither `offset` nor `limit` is answered unpaged, as before. See [Admin UI → Paged lists](../features/admin-ui.md#paged-lists). |

### Log tail

| Key | Default | Description |
|---|---|---|
| `mium.log.tail.default.lines` | `200` | Lines returned by the log viewer when the request names no count. |
| `mium.log.tail.rpc.timeout.ms` | `10000` | How long a Master waits for another node's log tail. |

## Worker

| Key | Default | Description |
|---|---|---|
| `mium.worker.host` | `0.0.0.0` | Bind address for the Worker NIO listener. |
| `mium.worker.advertised.host` | _(resolved)_ | The address the Masters connect to in order to dispatch work. Same rules as `mium.master.advertised.host`. |
| `mium.worker.internal.port` | `19098` | Worker NIO port (receives `EXECUTE_AGENT` / `EXECUTE_TOOL` / `EXECUTE_EXPORT` from Masters). |
| `mium.worker.internal.handler.threads` | `2` | Handler threads of the Worker's internal server. One thread is held for the whole length of an agent turn, so this is also how many turns one Worker runs at the same time. |

## Master ↔ Worker Dispatch

How long a Master waits for a Worker, and the deadlines of the internal protocol.

| Key | Default | Description |
|---|---|---|
| `mium.dispatch.agent.timeout.ms` | _(follows `mium.agent.loop.timeout.ms`)_ | Wait for an agent turn dispatched to a Worker. Unset, it follows the agent loop timeout. |
| `mium.dispatch.embed.timeout.ms` | `120000` | Wait for an embedding request dispatched to a Worker. |
| `mium.dispatch.export.timeout.ms` | `60000` | Wait for an export render. Keep it above `mium.export.render.timeout.ms`, or the Master stops waiting first. |
| `mium.protocol.internal.connect.timeout.seconds` | `10` | Connect deadline of the internal protocol. |
| `mium.protocol.internal.write.timeout.seconds` | `10` | Write deadline of the internal protocol. |
| `mium.protocol.internal.request.timeout.ms` | `30000` | Timeout of an internal request that names none. |
| `mium.protocol.internal.max.frame.bytes` | `134217728` | Largest internal frame accepted, in bytes. A length outside 0..this (an HTTP request or a port scan reads as a huge length) closes that connection without allocating it. See [Hardening → Network surface](../security/hardening.md#4-lock-down-network-surface). |
| `mium.protocol.internal.require.encrypted` | `true` | Refuse any internal request that did not arrive sealed with the cluster key, except the key-bootstrap exchange and empty heartbeats. Turn off only to diagnose. |

## License

| Key | Default | Description |
|---|---|---|
| `mium.license.key` | _(empty)_ | A license key to apply at start. Applied when it is genuine and newer (by issue time) than the installed one; a key that is not is logged and ignored. Keys can also be entered under **Settings → License**. See [License](../features/license.md). |
| `mium.license.check.interval.seconds` | `60` | How often the Masters re-read the license state, apply `mium.license.key` and log the daily warning. |
| `mium.license.cache.ttl.ms` | `5000` | How long one Master caches the license state between reads. |
| `mium.license.lastseen.persist.minutes` | `10` | How often the leader records the cluster's clock in the license record, so turning the system clock back does not extend a license. |

## Cluster Housekeeping

| Key | Default | Description |
|---|---|---|
| `mium.cluster.selfheal.pull.initial.delay.seconds` | `3` | Delay before a follower or Worker first re-pulls KMS / IAM / connections from the leader. |
| `mium.cluster.selfheal.pull.interval.seconds` | `30` | Interval of that re-pull — a safety net behind change notifications. |
| `mium.cluster.catchup.attempts` | `30` | Attempts a node makes to catch up from the leader after re-registering in ZooKeeper. |
| `mium.cluster.catchup.interval.ms` | `1000` | Pause between those attempts. |
| `mium.cluster.ready.poll.interval.ms` | `2000` | How often the leader re-evaluates cluster readiness. |
| `mium.cluster.rpc.timeout.ms` | `5000` | Timeout of a node-to-node pull or session push. |
| `mium.cluster.notify.timeout.ms` | `2000` | Timeout of a change notification. Short on purpose: a missed one is repaired by the self-heal pull. |
| `mium.store.refresh.on.miss.cooldown.ms` | `300` | A store that misses a key asks the leader again at most once per this interval. |
| `mium.settings.cache.ttl.ms` | `1000` | How long administrator settings kept in NeorunBase (SSO, embedding, maintenance mode) are cached on each node — the delay before a change is seen cluster-wide. |

## KMS

| Key | Default | Description |
|---|---|---|
| `mium.kms.enabled` | `true` | Toggle envelope encryption. Turning this off is **not** supported in production — most stores assume encryption is available. |
| `mium.kms.rocksdb.path` | `${mium.base.data.dir}/kms` | RocksDB path for the encrypted KEK bundle. |
| `mium.kms.master.key.env` | `MIUM_MASTER_KEY` | Name of the environment variable that holds the 32+ char master secret. |
| `mium.kms.pbkdf2.iterations` | `200000` | PBKDF2-SHA256 iteration count for deriving the root KEK from the master secret. |

## IAM

| Key | Default | Description |
|---|---|---|
| `mium.iam.rocksdb.path` | `${mium.base.data.dir}/iam` | RocksDB path for users, groups, policies, companies, organizations. |
| `mium.iam.admin.user` | `admin` | Bootstrap admin username. Created only if the IAM store is empty. |
| `mium.iam.admin.password` | `admin` | Bootstrap admin password. **Rotate immediately after first login.** |
| `mium.jwt.ttl.seconds` | `86400` | JWT bearer token lifetime. The browser auto-refreshes via `/auth/refresh` before expiry. |
| `mium.iam.policy.pattern.cache.max.size` | `10000` | Compiled IAM resource patterns kept in memory. |
| `mium.iam.audit.dir` | `${mium.base.data.dir}/iam-audit` | Where IAM audit records are written. |
| `mium.sts.default.duration.seconds` | `3600` | Lifetime of temporary credentials when the request names none. |

## ConnectionStore

| Key | Default | Description |
|---|---|---|
| `mium.connection.rocksdb.path` | `${mium.base.data.dir}/connections` | RocksDB path for per-user encrypted connection records (LLM keys, Ontul access keys, S3 access keys). |

## NeorunBase (Memory / Prompt / Embedding)

| Key | Default | Description |
|---|---|---|
| `mium.neorunbase.jdbc.url` | `jdbc:postgresql://localhost:5432/neorunbase?preferQueryMode=simple` | NeorunBase JDBC URL. **Required** — the platform refuses to start if this is unreachable. |
| `mium.neorunbase.username` | `admin` | NeorunBase username. |
| `mium.neorunbase.password` | (empty) | NeorunBase password. |
| `mium.neorunbase.schema` | `mium` | Schema in which Mium auto-creates `mium_chat_session`, `mium_chat_message`, `mium_prompt`, `mium_embedding`. |
| `mium.neorunbase.pool.max.size` | `8` | Maximum connections in the NeorunBase pool of one node. |
| `mium.neorunbase.pool.min.idle` | `1` | Idle connections kept open. |
| `mium.neorunbase.pool.connection.timeout.ms` | `30000` | How long a caller waits for a connection from the pool. |

Mium 1.1.0 requires NeorunBase 1.1.0 or later — see [Storage Backends](../features/storage-backends.md#working-within-neorunbases-sql-surface).

The embedding model and its vector dimension are not set in this file. They are an administrator setting (**Settings → Embedding**), stored in NeorunBase and applied without a restart; the defaults are `BAAI/bge-m3` (1024) for text and `clip-ViT-B-32` (512) for images. `mium.embedding.dim` appeared in earlier versions of the file, but nothing reads it.

## Embedding (Semantic Recall)

Off by default: the Python daemons hold several GB of RAM, and most deployments have not sized worker nodes for that. The SPI is a no-op until it is turned on. The model can also be changed at runtime from **Settings → Embedding**, which overrides these bootstrap values.

| Key | Default | Description |
|---|---|---|
| `mium.embedding.enabled` | `false` | Wire `NeorunBaseEmbeddingStore` + `WorkerEmbeddingBackend` into `EmbeddingResources`. |
| `mium.embedding.clip.enabled` | `false` | Also wire a CLIP backend for image embedding. Independent of the text backend, so a text-only deployment does not pay CLIP's memory cost. Requires `mium.embedding.enabled=true`. |
| `mium.embedding.python` | `python3` | Interpreter the Worker execs for the daemons. Point at a venv (`/opt/mium/embed-venv/bin/python`) when the system Python is not the one carrying the libraries. |
| `mium.embedding.daemon.ready.timeout.ms` | `300000` | How long a daemon may take to load its model before it is declared failed. The first start downloads the model, which is the slow case. |
| `mium.embedding.daemon.request.timeout.ms` | `60000` | One embedding request to a running daemon. |
| `mium.embedding.hf.home` | (empty) | `HF_HOME` for the daemons — the HuggingFace cache directory. Point it at a mounted volume so a container restart does not re-download the weights (bge-m3 is ~2.2 GB, CLIP ~600 MB). Empty = the daemon's default `~/.cache/huggingface`. |

## Agent Loop

A turn is a small investigation, not a single translation: asked whether a Kafka connector is registered, the honest sequence is to list the connections, look, and only then answer. These two knobs bound how far the agent may go before handing control back.

| Key | Default | Description |
|---|---|---|
| `mium.agent.max.iterations` | `8` | Maximum steps in one turn. Each step is one LLM call plus one tool dispatch, and each sees the previous result. Four is usually enough (look up, narrow, act, report); the rest is room for the turns that check their work. |
| `mium.agent.loop.timeout.ms` | `120000` | Wall-clock ceiling for the whole turn across all steps. A runaway loop is worse than an incomplete answer, but the bound has to leave room for the steps above. |
| `mium.agent.timeout.ms` | `120000` | Timeout of one LLM call inside a turn. |
| `mium.agent.max.tokens` | `8192` | Output-token ceiling for one agent step. Too low and the reply is cut before its JSON closes, which surfaces as an "unparseable" answer. |
| `mium.agent.history.max` | `20` | Messages of conversation history sent to the model with each step. Older messages stay stored and are simply not sent. |
| `mium.agent.query.retry.backoff.ms` | `1500` | Pause before the single retry of an Ontul query that failed transiently. |
| `mium.agent.schema.describe.max` | `30` | Raw tables whose columns are described into the Analyze / Chat prompt. A context budget. |
| `mium.agent.catalog.tables.max` | `80` | Raw tables listed by name in the Analyze / Chat prompt. A context budget. |
| `mium.chat.recall.top.k` | `5` | Semantic recall: how many earlier messages are recalled into a chat turn. |
| `mium.chat.recall.excerpt.max.chars` | `200` | How much of each recalled message is quoted. |

## Develop Schema Context

How much raw schema the Develop code router is shown. Analyze is answered from the semantic layer alone; Develop cannot be, because the table a job is built against is usually the new one with no view over it yet. See [Job Lifecycle](../features/job-lifecycle.md).

| Key | Default | Description |
|---|---|---|
| `mium.dev.schema.tables.max` | `120` | Table names listed. One round trip covers all of them, so this is a context budget rather than a latency one. |
| `mium.dev.schema.describe.max` | `6` | Tables whose columns are filled in — only those the prompt actually names, because each is its own `DESCRIBE` round trip against the cluster. |

## LLM / Embedding HTTP

Defaults `LlmBackendFactory` hands every backend (Anthropic, Ollama, Ollama-embed, …). A per-call `LlmRequest.timeoutMs` still wins when set.

| Key | Default | Description |
|---|---|---|
| `mium.llm.http.connect.timeout.ms` | `10000` | TCP connect timeout to the LLM endpoint. |
| `mium.llm.http.request.timeout.ms` | `60000` | Per-request timeout for a chat completion. |
| `mium.llm.embedding.request.timeout.ms` | `60000` | Separate timeout for embedding calls, which are batchy and not driven by `LlmRequest`. |

### LLM provider defaults

Used only when a connection (**Settings → LLM Backends**) does not name its own endpoint or model. Point the endpoint at an internal gateway on sites without direct internet access.

| Key | Default | Description |
|---|---|---|
| `mium.llm.anthropic.endpoint` | `https://api.anthropic.com/v1` | Anthropic endpoint. |
| `mium.llm.anthropic.default.model` | `claude-sonnet-5` | Model used when an Anthropic connection names none. |
| `mium.llm.ollama.endpoint` | `http://localhost:11434` | Ollama endpoint. |
| `mium.llm.ollama.default.model` | `llama3.2` | Model used when an Ollama connection names none. |

## Ontul Client

| Key | Default | Description |
|---|---|---|
| `mium.ontul.query.max.rows` | `1000` | Rows materialised from one query when the caller sets no limit. Queries run on a Worker when one is ready, so set it in the Workers' `conf/mium.properties` as well as the Masters'. |
| `mium.ontul.query.fetch.size` | `256` | JDBC fetch size used to read them. |
| `mium.ontul.admin.connect.timeout.ms` | `10000` | Connect timeout to the Ontul admin REST API (catalogs, jobs, governed objects, data quality). |
| `mium.ontul.admin.request.timeout.ms` | `30000` | Request timeout of an Ontul admin REST call. |
| `mium.ontul.admin.default.port` | `8080` | Admin REST port assumed when an Ontul connection does not carry one (a connection's `metadata.adminPort` wins). |
| `mium.ontul.flight.default.port` | `47470` | Flight SQL port handed to remote jobs when the JDBC URL has none. |
| `mium.ontul.sdk.java.dir` | `$MIUM_HOME/ontul-sdk/java` | Ontul Java SDK handed to remote jobs. |
| `mium.ontul.sdk.python.dir` | `$MIUM_HOME/ontul-sdk/python` | Ontul Python SDK handed to remote jobs. |

## Remote Jobs (Develop)

`REMOTE_JAVA` and `REMOTE_PYTHON` cells of the Dev workspace run as subprocesses of the Master. See [Job Lifecycle](../features/job-lifecycle.md#remote-jobs).

| Key | Default | Description |
|---|---|---|
| `mium.remote.job.java.home` | _(unset)_ | JDK used to compile and run a remote Java job. Unset = `JAVA_HOME`, then `PATH`. |
| `mium.remote.job.work.dir` | _(unset)_ | Scratch directory for job sources, classes and pip targets. Unset = a fresh directory under `java.io.tmpdir`. |
| `mium.remote.job.pip` | `pip` | `pip` executable used for a Python job's requirements. |
| `mium.remote.job.log.max.lines` | `10000` | Log lines kept in memory per job. Older lines are dropped; line numbers stay absolute, so a reader keeps receiving new lines past this limit. |
| `mium.remote.job.kill.grace.seconds` | `3` | How long a killed job is given to exit before it is terminated forcibly. |
| `mium.remote.job.finished.retention.minutes` | `1440` | How long a finished remote job stays in the Master's memory for the Dev job list. `0` turns the age rule off. |
| `mium.remote.job.finished.max` | `200` | Finished remote jobs kept. A finished job is forgotten once it is older than the retention or once more than this many newer finished jobs exist. Running jobs are never dropped. |
| `mium.maven.repo` | `https://repo1.maven.org/maven2` | Repository for Maven dependencies declared by a job. Set an internal mirror on air-gapped sites. |
| `mium.maven.cache.dir` | `${user.home}/.mium-deps/maven` | Local cache of downloaded jars. |
| `mium.maven.connect.timeout.ms` | `15000` | Connect timeout of a dependency download. |
| `mium.maven.read.timeout.ms` | `120000` | Read timeout of a dependency download. |

## Python (Exports, Remote Python Jobs)

| Key | Default | Description |
|---|---|---|
| `mium.python.exe` | `python3` | Python interpreter. Unset = `python3` on `PATH`. |
| `mium.python.libs` | `$MIUM_HOME/lib/python` | Directory of the bundled Python wheels. |
| `mium.python.scripts` | `$MIUM_HOME/python` | Directory of the export scripts. |
| `mium.export.scratchdir` | `$MIUM_HOME/data/render` | Scratch directory of a report render. |
| `mium.export.render.timeout.ms` | `60000` | One report render (Excel / PDF) on a Worker. |

## Master-to-Master Admin Proxy

A non-leader master forwards write-side admin calls to the current leader. The connect timeout is short by design — master nodes share a LAN; the request timeout covers the slowest synchronous IAM / Connection admin call.

| Key | Default | Description |
|---|---|---|
| `mium.admin.proxy.connect.timeout.ms` | `2000` | Connect timeout to the leader. |
| `mium.admin.proxy.request.timeout.ms` | `10000` | Request timeout for the proxied call. |

## Local Admin Socket (Password Recovery)

A Unix domain socket the master binds for local administrative recovery — see [Admin Password Recovery](../features/admin-password-recovery.md). The socket file's mode-600 permission is the **only** authentication: any process able to connect already shares the master process's filesystem identity.

| Key | Default | Description |
|---|---|---|
| `mium.admin.socket.enabled` | `true` | Bind the socket. Set `false` to remove the local recovery path entirely. |
| `mium.admin.socket.path` | `${mium.base.data.dir}/admin.sock` | Where the socket is bound. Must be on a local filesystem that supports Unix domain sockets — not NFS. Recreated on every master start. |
| `mium.admin.socket.marker.file` | `master.socket` | File, under the data dir, into which the master records the path it actually bound. Re-deriving that path from this file is unreliable: `mium.base.data.dir` can be overridden with `-D` at launch, and nothing else records which value the live process used. Removed on shutdown. |

## Governance Surfaces

| Key | Default | Description |
|---|---|---|
| `mium.instructions.max.chars` | `4000` | Cap on the workspace instruction text injected into every prompt. Text past the limit is dropped with a line saying so, rather than ending mid-rule — a half-written rule is worse than a missing one, because the model still tries to follow it. |
| `mium.verified.list.max` | `200` | Verified pairs returned in one listing. This is the analyst's review queue, not an export. |
| `mium.benchmark.history.max` | `50` | Past benchmark runs shown in the history. Runs are retained regardless; this only bounds what the screen asks for. |
| `mium.benchmark.numeric.tolerance` | `1e-9` | Relative tolerance when comparing a benchmark's numeric answer to its expected value. Two engines summing the same column in a different grouping order disagree in the last bits, and failing on that would make the suite noise. Much larger starts hiding real disagreements — a wrong filter moves a total by orders of magnitude more than this. |

## Authentication — Password Storage

| Key | Default | Description |
|---|---|---|
| `mium.auth.password.hash.iterations` | `200000` | PBKDF2-HMAC-SHA256 iterations used when a local password is written. Mium has always hashed passwords with a per-user salt, so this is a cost knob rather than a migration. The count travels with each stored hash, so raising it does **not** invalidate existing passwords. |

## Single Sign-On (OIDC / SAML / LDAP)

Every setting below can also be managed from the console under **Settings → Single
Sign-On**, which stores it in the `mium_settings` row and applies it on every node
without a restart. **Stored settings win over the properties file**: the file brings
a cluster up, and the console is how it is changed afterwards — if the file won, a
console change would be reverted by the next restart, silently. See
[Single Sign-On](../features/sso.md).

### Identity mapping (all three providers)

| Key | Default | Description |
|---|---|---|
| `mium.sso.group.mappings` | (empty) | `idpGroup:miumGroup` pairs, comma-separated. Empty means provider group names are used as they are. **Once set the mapping is exhaustive** — a group not named here is dropped, so creating a group at the provider cannot grant access on this cluster by itself. |
| `mium.sso.allow.unmapped.groups` | `false` | Whether an identity whose groups all map to nothing may still sign in. Off deliberately: such a session has no policies and is denied every action, so admitting it produces someone signed in who can do nothing. The directory endpoint reports that case as `403`, separately from a wrong password's `401`. |
| `mium.sso.federated.session.seconds` | `3600` | Lifetime of a federated session — the record that lets masters and workers resolve a federated caller's groups by name. It bounds how long access outlives a revocation at the provider, which this cluster is not told about. A federated session cannot be refreshed, for the same reason. |

### OpenID Connect

| Key | Default | Description |
|---|---|---|
| `mium.sso.oidc.enabled` | `false` | Enable the OIDC provider. |
| `mium.sso.oidc.issuer` | (empty) | Issuer URL. Endpoints and the signing key set are read from its discovery document, so they are not configured individually. |
| `mium.sso.oidc.client.id` | (empty) | Client id registered at the provider. |
| `mium.sso.oidc.client.secret` | (empty) | Client secret. Credential — never read back by the console. |
| `mium.sso.oidc.redirect.uri` | `http://localhost:8080/auth/sso/oidc/callback` | Must match the redirect URI registered at the provider exactly, and must be the address browsers reach — the load balancer's, not one master's. |
| `mium.sso.oidc.scopes` | `openid profile email` | Scopes requested. Deliberately excludes `groups`: it is not a standard scope, and a provider that does not define it rejects the whole authorization request with `invalid_scope`. |
| `mium.sso.oidc.username.claim` | `preferred_username` | Claim holding the login name. |
| `mium.sso.oidc.groups.claim` | `groups` | Claim holding group membership. The provider must be configured to include it. |
| `mium.sso.oidc.audience` | (empty) | Expected audience. Empty falls back to the client id. A token issued for another application is refused even though it is genuine and correctly signed. |

### SAML 2.0

| Key | Default | Description |
|---|---|---|
| `mium.sso.saml.enabled` | `false` | Enable the SAML provider. |
| `mium.sso.saml.idp.entity.id` | (empty) | Identity provider entity ID. Read automatically when the provider's metadata is imported from the console. |
| `mium.sso.saml.idp.sso.url` | (empty) | IdP single sign-on URL. |
| `mium.sso.saml.idp.certificate` | (empty) | Base64 IdP signing certificate. Every assertion's signature is verified against it. |
| `mium.sso.saml.sp.entity.id` | `mium` | This cluster's entity ID, as it appears in the SP metadata the provider imports. |
| `mium.sso.saml.sp.acs.url` | `http://localhost:8080/auth/sso/saml/acs` | Assertion consumer URL. As with the OIDC redirect, this must be the address browsers reach. |
| `mium.sso.saml.nameid.format` | (empty) | Requested NameID format. Empty omits the request entirely and lets the provider issue what it is configured for — naming one breaks more integrations than it fixes. |
| `mium.sso.saml.sign.requests` | `false` | Sign authentication requests. Needs an SP keypair, generated from the console; re-import the SP metadata at the provider afterwards so it picks up the certificate. |
| `mium.sso.saml.username.attribute` | `uid` | Assertion attribute holding the login name. |
| `mium.sso.saml.groups.attribute` | `groups` | Assertion attribute holding group membership. |

### LDAP / Active Directory

| Key | Default | Description |
|---|---|---|
| `mium.sso.ldap.enabled` | `false` | Enable the directory provider. With it on, a directory password works on the ordinary login form as well as at `/auth/sso/ldap/login`. |
| `mium.sso.ldap.url` | `ldap://ldap.example.com:389` | Directory URL. Use `ldaps://` or enable StartTLS — otherwise the bind password crosses the network in the clear. |
| `mium.sso.ldap.bind.dn` | (empty) | Service account that searches for user entries. Authentication is search then bind: the user's DN cannot be constructed, since Active Directory puts people under `CN=John Doe,OU=Staff,…` where neither component is the login name. |
| `mium.sso.ldap.bind.password` | (empty) | Service account password. Credential. |
| `mium.sso.ldap.user.base.dn` | (empty) | Subtree searched for user entries. |
| `mium.sso.ldap.user.filter` | `(uid={0})` | Filter locating the user; `{0}` is the login name, escaped per RFC 4515 before substitution. Active Directory usually wants `(sAMAccountName={0})`. |
| `mium.sso.ldap.group.base.dn` | (empty) | Subtree searched for groups. |
| `mium.sso.ldap.group.filter` | `(member={0})` | Filter locating groups containing the user; `{0}` is the user's DN. Membership is read both from this search **and** from the user's `memberOf`, because directories disagree about which side records it. |
| `mium.sso.ldap.group.name.attribute` | `cn` | Attribute holding the group name. |
| `mium.sso.ldap.starttls` | `false` | Upgrade a plain `ldap://` connection with StartTLS. |

## Retention

All TTLs default to `0` = sweep disabled. Operators opt in with explicit non-zero values. The sweep cadence is `mium.retention.sweep.interval.seconds`.

| Key | Default | Description |
|---|---|---|
| `mium.memory.ttl.days` | `0` | Days to keep chat sessions. `0` disables the sweep. |
| `mium.prompt.ttl.days` | `0` | Days to keep saved prompts. |
| `mium.embedding.ttl.days` | `0` | Days to keep embeddings. |
| `mium.memory.user.maxSessions` | `0` | Max chat sessions per user. `0` = unlimited. Oldest sessions are evicted past this cap. |
| `mium.prompt.user.maxPrompts` | `0` | Max saved prompts per user. `0` = unlimited. |
| `mium.memory.session.maxTurns` | `200` | Hard cap on turns per chat session before `MemoryCompactor` summarises older turns. |
| `mium.prompt.body.maxBytes` | `65536` | Max prompt body size at write time (64 KiB). |
| `mium.retention.sweep.interval.seconds` | `3600` | How often the leader runs the retention sweep. Paused entirely while the cluster is in [maintenance mode](../features/cluster-maintenance.md), so the sweep cannot delete data a restore has just brought back. |
| `mium.cluster.maintenance.retry.after.seconds` | `30` | How long a client is told to wait (`Retry-After`, seconds) before retrying a write that a maintenance window refused. The window itself is a runtime switch stored in the `mium_settings` table, not a property &mdash; toggle it from **Nodes** in the Admin UI or `POST /api/admin/maintenance`. |

## Server-Side Export (S3 Temp Files)

The export pipeline (XLSX / PDF / PPTX) runs on Workers, ciphertext is uploaded to an S3-compatible bucket, and the Master streams it back to the user at download time. Credentials live in the ConnectionStore — `mium.properties` only carries the bucket coordinates.

| Key | Default | Description |
|---|---|---|
| `mium.tempfile.filename.prefix` | `mium-export` | Object key prefix in the bucket. |
| `mium.tempfile.kms.key.id` | `mium-tempfile` | KMS key id used for envelope encryption. |
| `mium.tempfile.s3.connection` | `s3-default` | ConnectionStore id (`tool=s3`, `authType=access_key`) holding bucket access key + secret. |
| `mium.tempfile.s3.endpoint` | `http://localhost:8000` | S3 endpoint. ShannonStore's default is `:8000`; AWS S3 is `https://s3.<region>.amazonaws.com`. |
| `mium.tempfile.s3.region` | `us-east-1` | S3 region. |
| `mium.tempfile.s3.bucket` | `mium-tempfile` | Bucket name. Auto-created on first use if the credentials allow it. |
| `mium.tempfile.s3.path.style` | `true` | Use path-style addressing (`endpoint/bucket/key`) instead of virtual-hosted (`bucket.endpoint/key`). MinIO and ShannonStore require path-style. |
| `mium.tempfile.ttl.days` | `10` | Days a rendered export survives before the leader sweep deletes it. `0` disables the sweep — use S3 lifecycle rules instead. |

## Catalog Filtering (Ontul)

When the agent introspects an Ontul connection's catalog, these properties hide system / sample catalogs and schemas from the LLM context.

| Key | Default | Description |
|---|---|---|
| `mium.catalog.deny.catalogs` | `tpch,tpcds,system,information_schema` | Comma-separated catalog names hidden from the agent and from the catalog browser. Read by the Master. |
| `mium.catalog.deny.schemas` | `information_schema` | Comma-separated schema names hidden from the agent. |

## Logging

| Key | Default | Description |
|---|---|---|
| `mium.log.path` | `logs` | Log directory. Relative paths resolve under `MIUM_HOME`. |
| `mium.log.output.name` | `<service>-<port>.out` (set by launcher) | File the launcher redirects stdout to. Logback writes to stdout only — the `.out` file is the authoritative log on disk. |
| `mium.log.level` | `INFO` | Log level. |
| `mium.log.mode` | `ASYNC_FILE` | Logback appender. |

These four keys are read by logback before `conf/mium.properties` is loaded, so they take effect only as a `-D` flag (for example in `conf/jvm.conf`) or an environment variable (`MIUM_LOG_PATH`), not from the properties file.

## JVM Options (`conf/jvm.conf`)

`conf/jvm.conf` is a flat list of JVM options, one per line. Lines starting with `#` are comments. The launcher reads the file at start time and prepends every entry to the JVM command line. The same file applies to both Master and Worker — for per-role overrides set `JAVA_OPTS` in the environment.

A safe baseline:

```
-Xms4g
-Xmx4g
-XX:MaxDirectMemorySize=4g
-XX:+UseG1GC
-XX:+UseStringDeduplication
-XX:+OptimizeStringConcat
--add-opens=java.base/java.nio=ALL-UNNAMED
-Dio.netty.noPreferDirect=true
```

The `--add-opens` line is required on Java 17+ for Apache Arrow to access internal `java.nio` modules.
